# Low-Level Firmware Learning Guide

이 문서는 `JC4880P443C_I_W` 보드에서 Arduino, LVGL, BSP, 고수준 ESP-IDF driver에 기대지 않고 펌웨어 밑단을 공부하기 위한 학습 가이드입니다.

목표는 곧바로 제품용 firmware를 만드는 것이 아니라, ESP32-P4의 boot flow, memory map, register access, interrupt, peripheral bring-up을 직접 다루며 하드웨어가 어떻게 동작하는지 이해하는 것입니다.

## 범위와 기준

### 사용하지 않는 것

| 항목 | 이유 |
|---|---|
| Arduino | 빠른 실험에는 좋지만 register-level 동작이 가려짐 |
| LVGL | LCD 기본 bring-up 이후에 붙여야 display path를 분리해서 이해할 수 있음 |
| BSP board API | 핀맵과 peripheral 초기화가 추상화되어 학습 포인트가 사라짐 |
| 고수준 ESP-IDF peripheral driver | 초기 학습 단계에서는 GPIO/UART/I2C/timer register 동작을 직접 볼 필요가 있음 |

### 사용해도 되는 것

| 항목 | 용도 |
|---|---|
| ESP-IDF toolchain | RISC-V compiler, CMake, linker, flash image 생성 |
| Espressif bootloader | 초기에는 boot ROM 이후 전체 image format을 직접 구현하지 않기 위함 |
| `esptool.py` / `idf.py flash` | flashing과 serial monitor |
| ESP-IDF headers | register base, bit field, SoC memory map 확인용 |
| ESP-IDF examples/components | 구현 복사 대상이 아니라 reference driver 분석용 |

학습은 두 트랙으로 나눕니다.

| 트랙 | 설명 | 시작 난이도 |
|---|---|---|
| IDF-hosted low-level | ESP-IDF project 안에서 `app_main()`만 사용하고, driver API 대신 register를 직접 제어 | 낮음 |
| freestanding app | custom startup, linker script, trap vector, runtime init을 직접 구성 | 높음 |

처음 6주 정도는 IDF-hosted low-level로 시작하고, UART/timer/I2C가 안정화된 뒤 freestanding app으로 옮기는 것을 권장합니다.

## 보드 기준값

이 학습 가이드는 다음 값을 전제로 합니다. 전체 값은 [09_board_constants.md](09_board_constants.md)를 기준으로 유지합니다.

| 항목 | 값 |
|---|---|
| Main SoC | ESP32-P4, ESP-IDF target `esp32p4` |
| Flash / PSRAM | 16 MB flash, 32 MB class PSRAM |
| Shared I2C | SDA `GPIO7`, SCL `GPIO8` |
| I2C devices | ES8311 `0x18`, OV02C10 SCCB `0x36`, GT911 `0x5D` |
| LCD reset / backlight | reset `GPIO5`, backlight `GPIO23` |
| GT911 reset / interrupt | reset `GPIO22`, interrupt `GPIO21` |
| RS485 UART | UART1 TX `GPIO26`, RX `GPIO27`, 115200 baud first |
| Camera PID | OV02C10 PID `0x5602` |
| Wireless | ESP32-C6 hosted/remote path, not ESP32-P4 native Wi-Fi |

주의할 점:

- `GPIO34`-`GPIO38`은 strapping 관련 핀이므로 reset 주변에서 외부 회로 영향을 피합니다.
- `GPIO26`은 RS485 TX와 일부 앱의 LED 용도가 충돌합니다. RS485 실험 중에는 LED blink 용도로 쓰지 않습니다.
- TF card power는 working BSP path 기준 internal LDO channel 4로 봅니다. `GPIO45`를 TF power enable로 단정하지 않습니다.
- LCD는 DSI DPHY LDO channel 3 at 2500 mV가 필요합니다.

## 학습 로드맵

### 1주차: 환경과 부트 흐름

목표:

- ESP32-P4 boot ROM, 2nd-stage bootloader, app image, partition table의 역할을 구분합니다.
- serial boot log를 읽고 reset 원인, flash mode, PSRAM 초기화 상태를 기록합니다.
- `idf.py set-target esp32p4`, build, flash, monitor 흐름을 익힙니다.

실습:

1. 빈 ESP-IDF project를 만들고 `app_main()`에서 직접 로그 한 줄만 출력합니다.
2. build output의 `.elf`, `.bin`, `.map`, `partition-table.bin`, `bootloader.bin` 위치를 정리합니다.
3. `partitions.csv`를 단순 factory layout으로 두고 flash offset을 기록합니다.
4. reset 버튼과 boot 버튼 동작을 boot log 기준으로 확인합니다.

완료 기준:

- reset 후 boot log가 매번 읽을 수 있게 출력됩니다.
- app image가 어느 offset에 flash되는지 설명할 수 있습니다.
- factory image at `0x0` restore와 development image flashing의 차이를 구분할 수 있습니다.

### 2주차: C bare-metal 기본기

목표:

- `volatile`, memory-mapped I/O, register mask, alignment, section, stack의 의미를 익힙니다.
- compiler가 최적화할 수 있는 코드와 하면 안 되는 코드를 구분합니다.
- map file을 보고 함수와 데이터가 어느 memory section에 배치되는지 확인합니다.

실습:

1. `REG32(addr)` 같은 최소 register access helper를 만듭니다.
2. register read/modify/write helper를 만들고 atomic하지 않은 구간을 표시합니다.
3. `static`, `const`, stack local, global 변수가 map file에서 어디로 가는지 비교합니다.
4. `panic_halt()`를 만들고 무한 루프에서 CPU를 멈추는 최소 failure path를 둡니다.

권장 코드 형태:

```c
#define REG32(addr) (*(volatile uint32_t *)(addr))

static inline void reg_set_bits(uint32_t addr, uint32_t mask)
{
    REG32(addr) = REG32(addr) | mask;
}

static inline void reg_clear_bits(uint32_t addr, uint32_t mask)
{
    REG32(addr) = REG32(addr) & ~mask;
}
```

완료 기준:

- `volatile`이 빠지면 어떤 문제가 생기는지 assembly 또는 map/listing으로 확인합니다.
- read/modify/write가 interrupt와 경쟁할 수 있음을 설명할 수 있습니다.

### 3주차: GPIO 직접 제어

목표:

- IO MUX, GPIO matrix, input enable, output enable, pull-up/down을 register 관점에서 이해합니다.
- ESP-IDF GPIO API 없이 핀 하나를 output으로 설정하고 값을 바꿉니다.
- boot button 입력을 polling으로 읽습니다.

실습:

1. ESP-IDF GPIO driver 호출 없이 `GPIO23` backlight enable/disable을 실험합니다.
2. `GPIO35` boot button 입력 상태를 polling해서 UART로 출력합니다.
3. pull-up/down 설정 전후의 입력값을 비교합니다.
4. 가능하면 logic analyzer나 oscilloscope로 실제 pin level을 확인합니다.

완료 기준:

- `GPIO23` 출력값 변화가 실제 backlight 또는 핀 레벨 변화로 확인됩니다.
- `GPIO35` 입력이 reset strap 역할과 일반 입력 역할을 구분해서 설명됩니다.
- reserved/conflict pin을 임의 GPIO 실험에 쓰지 않습니다.

### 4주차: UART polling driver

목표:

- `printf` 없이 UART FIFO에 직접 쓰는 blocking logger를 만듭니다.
- 모든 이후 실험의 debug 출력 기반을 마련합니다.
- UART clock, baud rate divider, FIFO status, TX/RX enable의 관계를 이해합니다.

실습:

1. UART0 또는 현재 monitor path에 맞는 UART peripheral을 polling TX로 초기화합니다.
2. `uart_putc()`, `uart_puts()`, `uart_put_hex32()`, `uart_dump()`를 만듭니다.
3. RX polling을 추가해 single-character command shell을 만듭니다.
4. error path에서 `panic_halt(reason)`이 UART로 마지막 메시지를 출력하게 합니다.

완료 기준:

- reset 직후 동일한 banner가 출력됩니다.
- `printf`를 제거해도 hex dump와 상태 출력이 가능합니다.
- UART FIFO full 상태를 기다리는 코드가 있습니다.

### 5주차: Timer와 interrupt

목표:

- busy-wait delay와 hardware timer interrupt의 차이를 이해합니다.
- RISC-V trap entry, interrupt enable, critical section의 최소 구조를 파악합니다.
- driver polling loop를 timer 기반 state machine으로 바꿀 준비를 합니다.

실습:

1. cycle counter 또는 hardware timer로 microsecond/millisecond delay를 만듭니다.
2. timer interrupt를 enable하고 tick counter를 증가시킵니다.
3. interrupt handler에서 긴 작업을 하지 않고 flag만 세우는 구조를 적용합니다.
4. register read/modify/write 구간에 critical section이 필요한 경우를 정리합니다.

완료 기준:

- busy-wait blink와 timer tick 기반 blink를 구분해 구현합니다.
- interrupt handler가 재진입, 공유 변수, `volatile` 문제를 어떻게 유발하는지 설명할 수 있습니다.

### 6주차: Bit-bang I2C

목표:

- SDA/SCL open-drain, pull-up, start, stop, ACK/NACK, clock stretching을 이해합니다.
- hardware I2C driver 전에 protocol 자체를 눈으로 확인합니다.

실습:

1. `GPIO7` SDA, `GPIO8` SCL을 open-drain처럼 제어하는 bit-bang I2C를 만듭니다.
2. 100 kHz보다 낮은 속도에서 start, address write, ACK read, stop만 구현합니다.
3. bus scan을 만들어 `0x18`, `0x36`, `0x5D` ACK를 확인합니다.
4. logic analyzer로 waveform을 캡처해 start/stop timing을 표시합니다.

완료 기준:

- I2C scan에서 ES8311 `0x18`, OV02C10 SCCB `0x36`, GT911 `0x5D`가 보입니다.
- ACK와 NACK를 UART 로그와 waveform으로 동시에 확인합니다.
- bus stuck low 상황에서 recovery clock을 넣는 방법을 설명할 수 있습니다.

### 7주차: Hardware I2C와 GT911

목표:

- bit-bang I2C를 hardware I2C register driver로 바꿉니다.
- shared I2C bus를 중복 초기화하지 않는 구조를 만듭니다.
- GT911 raw touch coordinate read를 구현합니다.

실습:

1. hardware I2C command/FIFO/status register를 사용해 byte write/read transaction을 만듭니다.
2. `i2c_scan()` 결과가 bit-bang scan과 같은지 비교합니다.
3. GT911에서 touch status와 coordinate register를 읽습니다.
4. 네 모서리를 터치해 raw coordinate와 display orientation 관계를 기록합니다.

완료 기준:

- hardware I2C scan이 안정적으로 반복됩니다.
- GT911 좌표가 네 모서리에서 일관되게 나옵니다.
- I2C device별 read/write address와 7-bit address 표기가 혼동되지 않습니다.

### 8주차: RS485 UART와 주변장치 확장

목표:

- UART1 TX `GPIO26`, RX `GPIO27`을 사용해 RS485 송수신을 검증합니다.
- 자동 방향 제어 회로의 turnaround timing을 실측합니다.
- 이후 SDMMC, I2S/ES8311, ADC 중 하나를 선택해 register-level 분석을 시작합니다.

실습:

1. UART1 polling TX/RX를 만들고 USB-RS485 adapter와 115200 baud로 통신합니다.
2. 송신 직후 수신 전환 timing을 oscilloscope 또는 logic analyzer로 확인합니다.
3. ES8311은 먼저 I2C register read/write만 구현해 codec ID/config 접근을 확인합니다.
4. SDMMC/I2S는 바로 완전 구현하려 하지 말고 ESP-IDF driver call graph와 register 설정 순서를 분석합니다.

완료 기준:

- RS485 A/B polarity와 baud 설정을 실측 기준으로 확인합니다.
- `GPIO26`을 LED와 RS485에 동시에 쓰지 않는 설계 규칙을 문서화합니다.
- 다음 peripheral로 SDMMC 또는 I2S 중 하나를 선택하고 reference driver 분석 노트를 남깁니다.

### 9-10주차: LCD DSI/ST7701S 분석

목표:

- ST7701S panel init table, MIPI-DSI host, DPI timing, DPHY power sequence를 분리해서 이해합니다.
- LVGL 없이 solid color 또는 color bar만 표시합니다.
- LCD bring-up 실패 원인을 power, reset, init sequence, timing, framebuffer로 나눠 진단합니다.

실습:

1. ESP-IDF `esp_lcd_st7701` component와 보드 BSP의 panel init sequence를 읽습니다.
2. DPHY LDO channel 3 at 2500 mV, reset `GPIO5`, backlight `GPIO23` 순서를 정리합니다.
3. 480x800 RGB565, 34 MHz DPI timing을 기준으로 framebuffer layout을 계산합니다.
4. red, green, blue, white, black color bar를 순서대로 표시합니다.

완료 기준:

- backlight만 켜진 black screen과 panel initialized black screen을 구분할 수 있습니다.
- color bar orientation이 display native 480x800 portrait 기준으로 설명됩니다.
- LVGL 없이 framebuffer flush 경로를 최소 형태로 확인합니다.

### 11주차 이후: Camera, wireless, framework 구조 비교

목표:

- OV02C10 MIPI-CSI와 ESP32-C6 hosted wireless를 최종 고급 과제로 다룹니다.
- 직접 구현 범위와 framework에 맡겨야 할 범위를 현실적으로 구분합니다.
- FreeRTOS/ESP-IDF driver가 어떤 문제를 해결하는지 low-level 경험과 연결합니다.

실습:

1. OV02C10 SCCB에서 PID high/low register를 읽어 `0x5602`를 확인합니다.
2. 1-lane 1288x728 RAW10 mode부터 분석하고 1920x1080은 나중으로 둡니다.
3. ESP32-C6 firmware image와 P4 hosted/remote Wi-Fi path를 별도 생명주기로 정리합니다.
4. 직접 만든 GPIO/UART/I2C/timer 코드와 ESP-IDF driver 구조를 비교합니다.

완료 기준:

- camera path는 sensor config, CSI receiver, ISP/PPA, LCD display 단계로 나눠 설명됩니다.
- wireless는 ESP32-P4 native Wi-Fi가 아니라 C6 hosted 구조로 설명됩니다.
- low-level driver와 production framework 사이의 tradeoff를 구체적으로 말할 수 있습니다.

## 산출물 구조

학습 repo를 별도로 만든다면 다음처럼 단순하게 시작합니다.

```text
jc4880-lowlevel-labs/
  README.md
  notes/
    01_boot_flow.md
    02_memory_map.md
    03_gpio.md
    04_uart.md
    05_timer_interrupt.md
    06_i2c.md
    07_touch_rs485.md
    08_lcd.md
  labs/
    01_boot_log/
    02_register_access/
    03_gpio_backlight_button/
    04_uart_polling/
    05_timer_interrupt/
    06_i2c_bitbang_scan/
    07_i2c_hw_gt911/
    08_rs485_uart/
    09_lcd_colorbar/
  references/
    register_notes.md
    measurement_log.md
```

각 lab에는 최소한 다음을 남깁니다.

| 파일 | 내용 |
|---|---|
| `README.md` | 목표, 사용 핀, 실행 방법, 기대 로그 |
| `register_notes.md` | 사용한 register 주소, bit 의미, reference source |
| `measurement_log.md` | logic analyzer/oscilloscope 결과, 실패와 수정 |
| `main.c` 또는 equivalent source | 해당 주차의 최소 구현 |

## 테스트 체크리스트

| 단계 | 확인 항목 |
|---|---|
| Boot | reset 후 UART boot/app log가 항상 읽힘 |
| Memory | map file에서 text/data/bss/stack 위치를 설명 가능 |
| GPIO | `GPIO23` output, `GPIO35` input을 실측 확인 |
| UART | `putc`, `puts`, `hex32`, RX polling command 동작 |
| Timer | busy-wait와 timer interrupt 기반 tick 모두 검증 |
| I2C bit-bang | `0x18`, `0x36`, `0x5D` ACK 확인 |
| I2C hardware | bit-bang scan과 같은 결과 반복 |
| Touch | GT911 raw coordinate가 네 모서리에서 일관됨 |
| RS485 | USB-RS485 adapter와 115200 baud 송수신 |
| LCD | LVGL 없이 red/green/blue/white/black color bar 표시 |
| Camera | OV02C10 PID `0x5602` 확인 |
| Wireless | ESP32-C6 hosted/remote 구조와 firmware 분리 확인 |

## 실패 분석 기준

| 증상 | 먼저 볼 것 |
|---|---|
| serial log 없음 | USB port, 5 V supply, boot strap, monitor baud |
| app 진입 전 reset | partition offset, flash image, PSRAM config, panic log |
| GPIO 변화 없음 | IO MUX, output enable, reserved pin 여부, bootloader가 바꾼 초기값 |
| UART 글자 깨짐 | baud divider, source clock, monitor baud, pin mux |
| timer tick 불안정 | interrupt enable 순서, shared variable `volatile`, handler 작업량 |
| I2C scan empty | SDA/SCL pin mux, pull-up, bus stuck low, address 표기 |
| GT911 좌표 이상 | reset/interrupt sequence, orientation, 7-bit address |
| RS485 수신 없음 | TX/RX pin, A/B polarity, auto direction timing, remote baud |
| LCD black | DPHY LDO, reset GPIO5, backlight GPIO23, ST7701 init table, DPI timing |
| camera PID 실패 | SCCB addr `0x36`, shared I2C state, sensor power/reset, XCLK |

## 권장 reference 순서

1. [01_hardware_overview.md](01_hardware_overview.md) - 보드 구조와 전원
2. [02_pinmap_and_connectors.md](02_pinmap_and_connectors.md) - 핀맵과 connector
3. [09_board_constants.md](09_board_constants.md) - 실험에 쓸 고정 핀/주소
4. [07_flash_and_factory_images.md](07_flash_and_factory_images.md) - flash image와 partition
5. [10_firmware_blueprint.md](10_firmware_blueprint.md) - ESP-IDF project skeleton
6. [ESP-IDF Programming Guide for ESP32-P4](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/index.html) - toolchain, build, flash, API reference 입구
7. [ESP32-P4 Get Started](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/get-started/index.html) - 환경 설치와 첫 build/flash 절차
8. [ESP32-P4 Hardware Reference](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/hw-reference/index.html) - Technical Reference Manual, datasheet, hardware design guideline 링크
9. ESP-IDF component source - production driver가 어떤 초기화 순서를 쓰는지 비교

## 학습 원칙

- 한 번에 하나의 peripheral만 켭니다.
- high-level driver가 이미 되는 동작도 처음에는 waveform과 register log로 확인합니다.
- 보드 고유 핀맵은 [09_board_constants.md](09_board_constants.md) 하나를 기준으로 삼습니다.
- LCD, camera, wireless처럼 복잡한 블록은 "직접 구현"보다 "초기화 순서와 data path를 설명할 수 있음"을 1차 목표로 둡니다.
- 실험이 성공해도 register 주소, bit 의미, 실측값, 실패했던 원인을 반드시 노트에 남깁니다.

# Pinmap And Connectors

이 문서의 핀맵은 회로도 이미지, Arduino 예제, ESP-IDF BSP, xiaozhi board port를 대조한 값입니다.

## Canonical Pin Table

| 기능                        | 신호               | GPIO / 값 | 근거                                            |
| --------------------------- | ------------------ | --------: | ----------------------------------------------- |
| Shared I2C                  | SDA                |     GPIO7 | Arduino pins, BSP, xiaozhi                      |
| Shared I2C                  | SCL                |     GPIO8 | Arduino pins, BSP, xiaozhi                      |
| LCD reset                   | `PIN_NUM_LCD_RST`  |     GPIO5 | ST7701 driver, xiaozhi config                   |
| LCD backlight               | `PIN_NUM_BK_LIGHT` |    GPIO23 | ST7701 driver, xiaozhi config, USB&IO schematic |
| DSI DPHY power              | LDO channel        |         3 | ST7701 driver, BSP                              |
| DSI DPHY voltage            | LDO voltage        |   2500 mV | ST7701 driver, BSP                              |
| Touch                       | GT911 I2C addr     |      0x5D | `esp_lcd_touch_gt911.h`                         |
| Touch reset                 | `LCD_TOUCH_RST`    |    GPIO22 | xiaozhi config, LCD&CSI schematic               |
| Touch interrupt             | `LCD_TOUCH_INT`    |    GPIO21 | xiaozhi config, LCD&CSI schematic               |
| Audio codec                 | ES8311 addr        |      0x18 | Arduino mp3 example                             |
| Audio I2S                   | MCLK               |    GPIO13 | Arduino/BSP/xiaozhi                             |
| Audio I2S                   | BCLK/SCLK          |    GPIO12 | Arduino/BSP/xiaozhi                             |
| Audio I2S                   | LRCK/WS            |    GPIO10 | Arduino/BSP/xiaozhi                             |
| Audio I2S                   | DOUT to codec      |     GPIO9 | Arduino/BSP/xiaozhi                             |
| Audio I2S                   | DIN from codec     |    GPIO48 | Arduino/BSP/xiaozhi                             |
| Audio amp                   | PA control         |    GPIO11 | Arduino/BSP/xiaozhi                             |
| TF card                     | SD D0              |    GPIO39 | Arduino mp3, BSP                                |
| TF card                     | SD D1              |    GPIO40 | Arduino mp3, BSP                                |
| TF card                     | SD D2              |    GPIO41 | Arduino mp3, BSP                                |
| TF card                     | SD D3              |    GPIO42 | Arduino mp3, BSP                                |
| TF card                     | SD CMD             |    GPIO44 | Arduino mp3, BSP                                |
| TF card                     | SD CLK             |    GPIO43 | Arduino mp3, BSP                                |
| RS485                       | UART1 TX           |    GPIO26 | RS485 example, schematic                        |
| RS485                       | UART1 RX           |    GPIO27 | RS485 example, schematic                        |
| Builtin LED in xiaozhi port | LED                |    GPIO26 | xiaozhi config                                  |
| Boot button                 | BOOTMODE           |    GPIO35 | xiaozhi config, schematic                       |
| UART0 header                | TXD                |    GPIO37 | schematic                                       |
| UART0 header                | RXD                |    GPIO38 | schematic                                       |
| ADC example                 | ADC2 CH4           |    GPIO53 | Arduino adc example + ESP32-P4 GPIO map         |

## Shared I2C Bus

`GPIO7/GPIO8`는 여러 장치가 공유합니다.

| Device       | Address | Note                                       |
| ------------ | ------: | ------------------------------------------ |
| GT911 touch  |  `0x5D` | 7-bit address from ESP LCD touch config    |
| ES8311 codec |  `0x18` | Arduino mp3 example                        |
| OV02C10 SCCB |  `0x36` | 7-bit address, datasheet 8-bit `0x6C >> 1` |

ESP-IDF BSP는 `bsp_i2c_init()`에서 이 bus handle을 만들고 touch/codec에서 재사용합니다. Camera example은 별도 SCCB init을 할 수 있지만, Brookesia camera app은 BSP I2C handle을 재사용하는 흐름이 있습니다.

## LCD / Touch Connector

`references/5-Schematic/2_LCD&CSI.png` 기준 LCD FPC에는 다음 신호가 보입니다.

| 종류      | 신호                                                     |
| --------- | -------------------------------------------------------- |
| Power     | `ESP_3V3`, `GND`                                         |
| Backlight | `LEDK`, `LEDA`                                           |
| MIPI DSI  | `DSI_A_DATA0_P/N`, `DSI_A_DATA1_P/N`, `DSI_A_CLK_P/N`    |
| Touch     | `TOUCH_RST`, `TOUCH_INT`, `RTC_DAT/SDA1`, `RTC_CLK/SCL1` |
| Other     | `TE`, `GPIO5`                                            |

회로도에서 `RTC_DAT/SDA1`, `RTC_CLK/SCL1`은 각각 `GPIO7/GPIO8`의 I2C net으로 연결됩니다. xiaozhi port와 회로도 기준 touch reset은 `GPIO22`, interrupt는 `GPIO21`입니다. 반면 common BSP와 일부 LVGL 예제는 RST/INT를 `GPIO_NUM_NC`로 두고 I2C polling 위주로 초기화합니다.

## CSI Camera Connector

`references/5-Schematic/2_LCD&CSI.png` 기준 CSI FPC에는 다음 신호가 보입니다.

| 종류      | 신호                                                  |
| --------- | ----------------------------------------------------- |
| MIPI CSI  | `CSI_A_DATA0_P/N`, `CSI_A_DATA1_P/N`, `CSI_A_CLK_P/N` |
| SCCB/I2C  | `I2C_SCL`, `I2C_SDA`                                  |
| Control   | `CSI_IO0`, `CSI_IO1`                                  |
| Power/GND | `ESP_3V3`, `GND`                                      |

`CSI_IO0`은 회로도에서 10 k pull-up이 보입니다. ESP-IDF video examples는 reset/pwdn을 `-1`로 설정하므로, 현재 예제는 카메라 reset/powerdown GPIO를 직접 제어하지 않습니다.

주의: `CSI_IO0/CSI_IO1`이 ESP32-P4 GPIO 몇 번으로 연결되는지는 이 회로도 이미지에서 직접 확인되지 않았습니다. reset/pwdn 제어를 추가할 때는 FPC pin과 SoC net을 실측으로 확인해야 합니다.

## JP1 Expansion Header

`references/5-Schematic/4_USB&IO.png`의 `Expand IO` 블록에서 읽은 2 x 13 header입니다. 이미지상 라벨이 없는 핀은 blank로 둡니다.

| Pin | Net          | Pin | Net          |
| --: | ------------ | --: | ------------ |
|   1 | `VCC3V3`     |   2 | `VCC3V3`     |
|   3 | `GND`        |   4 | `GND`        |
|   5 | `GPIO52`     |   6 | `GPIO33`     |
|   7 | `GPIO51`     |   8 | `GPIO31`     |
|   9 | `GPIO50`     |  10 | `GPIO30`     |
|  11 | `GPIO49`     |  12 | `GPIO29`     |
|  13 | `GPIO35`     |  14 | `GND`        |
|  15 | `GPIO34`     |  16 | `VCC3V3`     |
|  17 | `GPIO32`     |  18 | `C6_U0RXD`   |
|  19 | `GPIO28`     |  20 | `C6_U0TXD`   |
|  21 | `ES_I2C_SDA` |  22 | `C6_IO9`     |
|  23 | `ES_I2C_SCL` |  24 | `C6_CHIP_PU` |
|  25 | blank/verify |  26 | blank/verify |

주의:

- GPIO34-GPIO38은 ESP32-P4 strapping pin입니다. JP1에 나온 GPIO34/GPIO35는 부팅 상태에 영향을 줄 수 있습니다.
- `C6_U0RXD`, `C6_U0TXD`, `C6_IO9`, `C6_CHIP_PU`는 ESP32-C6 펌웨어 업데이트와 복구에 중요할 수 있습니다.
- `GPIO49`-`GPIO52`, `GPIO28`-`GPIO31`, `GPIO34`, `GPIO35`는 회로도상 RMII/LAN 관련 net에도 배정되어 있습니다. 이 헤더를 범용 GPIO로 쓰면 Ethernet 확장 가능성과 충돌할 수 있습니다.

## CN3 I2C Expansion

회로도 `6_CODEC&TFCARD.png`에는 I2C 확장 커넥터 CN3가 있습니다.

| Pin | Net          |
| --: | ------------ |
|   1 | `GND`        |
|   2 | `ESP_3V3`    |
|   3 | `ES_I2C_SCL` |
|   4 | `ES_I2C_SDA` |

이 커넥터는 board shared I2C bus에 그대로 붙습니다. 외부 센서 추가 시 `0x18`, `0x36`, `0x5D`와 address가 겹치지 않아야 합니다.

## UART0 Header

`CN2 MX1.25 4P`는 UART0와 전원을 노출합니다.

| Pin | Net                               |
| --: | --------------------------------- |
|   1 | `VIN`                             |
|   2 | `TX0_BOOT` / `UART0_TXD` / GPIO37 |
|   3 | `RX0` / `UART0_RXD` / GPIO38      |
|   4 | `GND`                             |

## USB

회로도에는 full-speed USB와 high-speed USB가 분리되어 있습니다.

| 회로도 블록    | Net                      |
| -------------- | ------------------------ |
| Full Speed USB | `USB1P1_P`, `USB1P1_N`   |
| High speed USB | `ESP_USB_P`, `ESP_USB_N` |

Burn operation 자료는 P4 굽기 시 `USB2` 포트를 선택하라고 적습니다. Flash Download Tool 스크린샷은 `LoadMode USB`, chip type `ESP32-P4`입니다.

## RS485

RS485 블록은 `MAX485`와 `74LVC1G132` 회로가 있고, 커넥터에는 `A0/B0` 라인이 나갑니다.

확정 가능한 펌웨어 값:

- UART port: `UART1`
- TX: `GPIO26`
- RX: `GPIO27`
- baud: 115200 in examples
- ESP-IDF mode: `UART_MODE_RS485_HALF_DUPLEX`

주의:

- 예제는 RTS를 `UART_PIN_NO_CHANGE`로 둡니다.
- 회로도에는 `TX1_1` 기반 74LVC1G132 + S8550 회로가 있어 DE/RE가 자동 방향 제어되는 구조로 보입니다.
- IDF의 `UART_MODE_RS485_HALF_DUPLEX`를 쓰더라도 RTS가 `UART_PIN_NO_CHANGE`이므로, 실제 방향 전환은 보드 회로가 담당한다고 보고 검증해야 합니다.
- 직접 Modbus/RS485 stack을 작성할 때는 `EN`과 A/B 동작을 오실로스코프로 검증해야 합니다.

## RMII / LAN Nets

회로도에는 다음 RMII 관련 net도 보입니다. 현재 자료에는 Ethernet connector나 PHY bring-up 예제는 없으므로, 펌웨어 1차 목표에서는 reserved로 두는 것이 안전합니다.

| RMII signal | GPIO/net |
| ----------- | -------- |
| TXD1        | GPIO35   |
| TXD0        | GPIO34   |
| MDC         | GPIO31   |
| RXD1        | GPIO30   |
| RXD0        | GPIO29   |
| RXDV        | GPIO28   |
| MDIO        | GPIO52   |
| PHY_RSTN    | GPIO51   |
| CLK         | GPIO50   |
| TXEN        | GPIO49   |

## Pin Conflicts To Avoid

|   GPIO | Conflict                                                                                                   |
| -----: | ---------------------------------------------------------------------------------------------------------- |
| GPIO26 | RS485 TX와 xiaozhi `BUILTIN_LED_GPIO`가 겹칩니다. RS485 사용 시 LED 용도로 토글하면 안 됩니다.             |
| GPIO35 | Boot button/strapping과 RMII TXD1, JP1 노출이 겹칩니다. 부팅 중 외부 회로가 low로 당기지 않게 해야 합니다. |
| GPIO45 | TF power 제어 후보처럼 보이지만 R10 `NC`라 펌웨어에서 전원 제어 GPIO로 쓰지 않습니다.                      |

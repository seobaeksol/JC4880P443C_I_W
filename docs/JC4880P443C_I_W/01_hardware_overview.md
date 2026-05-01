# Hardware Overview

## 제품

| 항목                     | 값                                                 |
| ------------------------ | -------------------------------------------------- |
| Product                  | 4.3 inch ESP32-P4 module                           |
| SKU                      | `JC4880P443C_I_W`: capacitive touch, without shell |
| SKU with shell           | `JC4880P443C_I_W_Y`: capacitive touch, with shell  |
| Display                  | 4.3 inch IPS TFT                                   |
| Resolution               | 480 x 800                                          |
| Display driver           | ST7701S                                            |
| Touch                    | Capacitive touch, GT911 계열 코드 사용             |
| Operating voltage        | 5 V                                                |
| Typical current          | about 320 mA in specification                      |
| Required flashing supply | 600 mA 이상 권장                                   |
| Flash                    | 16 MB, factory P4 image header 기준                |
| PSRAM                    | 32 MB, board label/spec 기준                       |

근거:

- Product specification PDF: `references/2-Specification/JC4880P443C_I_W Specifications-EN-V1.0.pdf`
- Burn instruction: `references/8-Burn operation/烧录说明：Burning instructions.txt`
- Factory bin analysis and flash logs: `references/8-Burn operation/Burn files/*`, `references/8-Burn operation/flash_download_tool_3.9.9/.../logs/*.txt`

## SoC 구조

이 보드는 ESP32-P4를 메인 MCU로 사용하고, 무선은 ESP32-C6 보조 SoC를 통해 제공되는 구조로 보는 것이 맞습니다.

제품 사양서에는 Wi-Fi/Bluetooth가 통합된 것처럼 쓰여 있지만, 사용자 매뉴얼은 ESP32-P4 자체에는 Wi-Fi/Bluetooth가 없고 ESP-Hosted로 ESP32-C6 wireless SoC에 SDIO/SPI/UART로 연결한다고 설명합니다. 보드 라벨에도 `WIFI: ESP32-C6`가 표시됩니다.

개발상 의미:

- ESP32-P4 firmware와 ESP32-C6 firmware를 별도 생명주기로 관리해야 합니다.
- P4에서 Wi-Fi API를 바로 쓸 수 있더라도 내부적으로 hosted/remote path가 필요할 수 있습니다.
- factory images에도 P4용 bin과 C6용 bin이 분리되어 있습니다.

## ESP32-P4 관련 주의

Espressif 공식 문서 기준 ESP32-P4는 GPIO0-GPIO54의 55개 GPIO를 가지며, GPIO34-GPIO38은 strapping pin입니다. GPIO24/GPIO25는 USB Serial/JTAG 기본 핀입니다. 하드웨어 설계 가이드에서는 ESP32-P4가 MIPI DSI와 MIPI CSI를 포함한다고 설명합니다.

이 보드에서는 다음 전용/고속 인터페이스가 중요합니다.

| 인터페이스     | 사용처                      |
| -------------- | --------------------------- |
| MIPI-DSI       | ST7701S LCD                 |
| MIPI-CSI       | OV02C10 camera              |
| USB high-speed | P4 flashing/USB             |
| USB full-speed | USB1P/USB1N path            |
| SDMMC slot     | TF card                     |
| I2S            | ES8311 audio codec          |
| I2C            | GT911, ES8311, OV02C10 SCCB |
| UART1          | RS485                       |

## 전원과 배터리

사양서 기준 보드 입력은 5 V이고, 약 320 mA 소비로 표시됩니다. 굽기 지침에는 개발 보드 전류 600 mA 이상을 보장하라고 되어 있으므로, 펌웨어 개발과 카메라/LCD 동시 동작 테스트에는 5 V 1 A 이상 여유 전원을 권장합니다.

회로도에는 다음 전원 계통이 보입니다.

| 전원/신호                   | 용도                                                                |
| --------------------------- | ------------------------------------------------------------------- |
| `USB5V_IN`                  | USB/VIN 입력, RS485 전원, IP5306 입력                               |
| `VOUT-BAT`                  | IP5306 출력, 배터리/시스템 전원, backlight boost와 speaker amp 입력 |
| `VCC5V`                     | `VOUT-BAT`에서 R22 경유, 3.3 V buck 입력                            |
| `VCC3V3`, `ESP_3V3`, `VDDA` | TLV62569 buck 출력, SoC/peripheral 3.3 V                            |
| `Codec_3V3`                 | VCC3V3에서 R9 0 ohm 경유, ES8311 codec 전원                         |
| `TF_VCC`                    | ESP32-P4 internal LDO channel 4 기반 TF card 전원                   |
| MIPI DPHY LDO channel 3     | DSI PHY 2.5 V                                                       |
| Backlight boost             | MP3202, `LCD_PWM` = GPIO23                                          |

배터리 충전 IC, 충전 전류, 배터리 잔량 공식은 PDF만으로 확정되지 않습니다. Arduino `adc_test`는 ADC2 CH4를 읽어 2250-2450 mV를 0-100%로 매핑하지만, 이 값은 예제 수준으로 보아야 합니다.

TF card 전원은 BSP 코드에서 on-chip LDO 기반 power control을 사용합니다. 회로도에는 GPIO45가 Q1 gate 제어 후보로 보이지만 R10이 `NC`라서, 현재 보드에서는 GPIO45를 TF 전원 제어 GPIO로 단정하면 안 됩니다.

## 물리 인터페이스

사양서 이미지와 회로도 기준 주요 인터페이스:

- Microphone
- MX1.25 2P speaker
- MX1.25 2P lithium battery
- Full-speed Type-C
- High-speed Type-C
- 2 x 13 2.54 mm expansion header
- MX1.25 4P UART0
- Camera interface
- MX1.25 4P UART
- MX1.25 4P RS485
- HS1.0 2P I2C
- TF card slot

회로도상 CN3 I2C 확장 커넥터는 `GND`, `ESP_3V3`, `ES_I2C_SCL`, `ES_I2C_SDA`를 제공합니다. 이 bus는 touch/codec/camera SCCB와 공유되므로 외부 장치 추가 시 address conflict와 pull-up 강도를 확인해야 합니다.

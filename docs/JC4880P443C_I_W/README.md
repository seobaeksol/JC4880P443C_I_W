# JC4880P443C_I_W Development Guide

이 문서는 `JC4880P443C_I_W` 펌웨어를 처음부터 개발할 수 있도록 정리한 self-contained 개발 가이드입니다. 보드 고유 핀맵, 전원, 주변장치 설정, 플래싱 절차, bring-up 순서를 문서 세트 안에 완결된 형태로 정리했습니다.

보드명은 `JC4880P443C_I_W`로 통일합니다.

## 읽는 순서

1. [01_hardware_overview.md](01_hardware_overview.md) - 보드 개요, 전원, 주요 IC
2. [02_pinmap_and_connectors.md](02_pinmap_and_connectors.md) - GPIO, 커넥터, 주변장치 핀맵
3. [03_display_touch.md](03_display_touch.md) - ST7701S MIPI-DSI LCD와 GT911 터치
4. [04_audio_storage_rs485.md](04_audio_storage_rs485.md) - ES8311 오디오, TF card, RS485, ADC
5. [05_camera_csi.md](05_camera_csi.md) - OV02C10 MIPI-CSI 카메라와 ESP-IDF video pipeline
6. [06_firmware_development.md](06_firmware_development.md) - Arduino/ESP-IDF 구조와 bring-up 순서
7. [07_flash_and_factory_images.md](07_flash_and_factory_images.md) - 플래싱, factory bin, 파티션
8. [08_wireless_c6_hosted.md](08_wireless_c6_hosted.md) - ESP32-C6 hosted wireless 구조
9. [09_board_constants.md](09_board_constants.md) - 복사해 쓸 수 있는 board constants
10. [10_firmware_blueprint.md](10_firmware_blueprint.md) - 새 ESP-IDF 프로젝트 청사진
11. [11_low_level_firmware_learning_guide.md](11_low_level_firmware_learning_guide.md) - 프레임워크 없이 밑단부터 공부하는 low-level 학습 가이드
12. [90_validation_and_known_issues.md](90_validation_and_known_issues.md) - 검증과 주의점

## 가장 중요한 결론

| 항목                      | 개발 기준값                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| Main SoC                  | ESP32-P4, RISC-V dual-core, ESP-IDF target `esp32p4`                                               |
| Wireless                  | ESP32-P4 내장 무선이 아니라 ESP32-C6 보조 무선 SoC + `esp_wifi_remote`/`esp_hosted` 구조로 봐야 함 |
| Flash / PSRAM             | P4 factory images 기준 Flash 16 MB, PSRAM 32 MB                                                    |
| Display                   | 4.3 inch 480x800 IPS TFT, ST7701S, MIPI-DSI/DPI, RGB565 실사용                                     |
| Touch                     | GT911 capacitive touch, I2C address `0x5D`, shared I2C `GPIO7/GPIO8`                               |
| Display reset / backlight | LCD reset `GPIO5`, backlight `GPIO23`                                                              |
| DSI DPHY power            | internal LDO channel 3, 2500 mV                                                                    |
| Shared I2C                | SDA `GPIO7`, SCL `GPIO8`, codec/touch/camera SCCB에서 사용                                         |
| Audio                     | ES8311, I2S MCLK `13`, BCLK `12`, WS `10`, DOUT `9`, DIN `48`, PA `11`, I2C addr `0x18`            |
| TF card                   | SDMMC D0 `39`, D1 `40`, D2 `41`, D3 `42`, CMD `44`, CLK `43`                                       |
| RS485                     | UART1 TX `GPIO26`, RX `GPIO27`, 115200 baud 예제, 보드 회로는 자동 방향 제어 구조                  |
| Camera                    | OV02C10, SCCB 7-bit addr `0x36`, MIPI-CSI 1/2 lane physically routed                               |

## 개발 방향

바닥부터 펌웨어를 만든다면 ESP-IDF를 기준으로 시작하는 것을 권장합니다. Arduino 스타일의 빠른 확인 코드는 bring-up에는 유용하지만, 전체 보드 제어와 camera/video/wireless 통합에는 ESP-IDF 컴포넌트 구조가 더 적합합니다.

새 프로젝트에 바로 필요한 값은 [09_board_constants.md](09_board_constants.md)와 [10_firmware_blueprint.md](10_firmware_blueprint.md)에 모았습니다. 핀맵, LCD timing, partition, sdkconfig, component dependency, bring-up 순서를 그대로 프로젝트에 옮길 수 있습니다.

Arduino/LVGL/BSP 없이 register-level부터 공부하려면 [11_low_level_firmware_learning_guide.md](11_low_level_firmware_learning_guide.md)를 함께 보세요. ESP-IDF toolchain은 사용하되 GPIO, UART, timer, I2C, interrupt를 직접 구현하는 학습 순서를 정리했습니다.

권장 bring-up 순서:

1. Serial boot log 확인
2. I2C bus scan: GT911 `0x5D`, ES8311 `0x18`, OV02C10 SCCB `0x36`
3. ST7701S panel init과 backlight
4. LVGL 최소 화면
5. Touch 좌표 검증
6. TF card mount
7. ES8311 playback/record
8. OV02C10 V4L2 capture
9. ESP32-C6 wireless path 확인
10. 최종 앱 구조 정리

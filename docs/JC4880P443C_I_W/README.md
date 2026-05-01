# JC4880P443C_I_W Development Reference

이 문서는 `references/` 아래의 `JC4880P443C_I_W` 관련 PDF, 회로도 이미지, Arduino 예제, ESP-IDF 예제, 플래싱 자료를 분석해 만든 펌웨어 개발용 레퍼런스입니다.

요청문에 나온 `JC4480P443C_I_W` 표기는 자료 폴더와 파일명 기준으로 `JC4880P443C_I_W`의 오타로 판단했습니다.

## 읽는 순서

1. [00_source_map.md](00_source_map.md) - 원자료 인벤토리와 신뢰도 기준
2. [01_hardware_overview.md](01_hardware_overview.md) - 보드 개요, 전원, 주요 IC
3. [02_pinmap_and_connectors.md](02_pinmap_and_connectors.md) - GPIO, 커넥터, 주변장치 핀맵
4. [03_display_touch.md](03_display_touch.md) - ST7701S MIPI-DSI LCD와 GT911 터치
5. [04_audio_storage_rs485.md](04_audio_storage_rs485.md) - ES8311 오디오, TF card, RS485, ADC
6. [05_camera_csi.md](05_camera_csi.md) - OV02C10 MIPI-CSI 카메라와 ESP-IDF video pipeline
7. [06_firmware_development.md](06_firmware_development.md) - Arduino/ESP-IDF 구조와 bring-up 순서
8. [07_flash_and_factory_images.md](07_flash_and_factory_images.md) - 플래싱, factory bin, 파티션
9. [08_wireless_c6_hosted.md](08_wireless_c6_hosted.md) - ESP32-C6 hosted wireless 구조
10. [90_validation_and_known_issues.md](90_validation_and_known_issues.md) - 원자료 대조 결과와 주의점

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

바닥부터 펌웨어를 만든다면 ESP-IDF를 기준으로 시작하는 것을 권장합니다. Arduino 예제는 빠른 확인에는 좋지만, LCD reset/backlight 값이 `pins_config.h`와 드라이버 내부에서 다르게 정의되는 등 하드코딩이 섞여 있습니다. ESP-IDF 쪽은 BSP, 파티션, camera/video, Brookesia/xiaozhi 예제가 더 직접적인 근거를 제공합니다.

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

## 외부 공식 참고자료

- [ESP32-P4 GPIO and RTC GPIO - ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/gpio.html)
- [ESP32-P4 Hardware Design Guidelines - Schematic Checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32p4/schematic-checklist-esp32p4.html)
- [MIPI DSI Interfaced LCD - ESP32-P4](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/lcd/dsi_lcd.html)
- [Image Signal Processor - ESP32-P4](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/api-reference/peripherals/isp.html)

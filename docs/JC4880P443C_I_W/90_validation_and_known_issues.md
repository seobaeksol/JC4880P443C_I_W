# Validation And Known Issues

## 검증 방식

이 문서는 다음 방식으로 대조했습니다.

- PDF text extraction with `pdftotext`
- 회로도 PNG 직접 확인
- Arduino/ESP-IDF source line inspection
- Flash Download Tool config/log 확인
- Factory bin metadata and hash extraction by subagent
- Espressif official ESP32-P4 docs로 일반 SoC 제한사항 확인

## Cross-check Results

| 항목            | 결과                                                                      |
| --------------- | ------------------------------------------------------------------------- |
| 모델명          | 모든 주요 자료는 `JC4880P443C_I_W` 계열                                   |
| LCD             | 사양서 480x800 ST7701S와 코드 480x800 ST7701 MIPI path 일치               |
| LCD reset       | `pins_config.h`는 불일치하지만 driver/BSP/xiaozhi/회로도 쪽 GPIO5로 수렴  |
| Backlight       | driver/BSP/xiaozhi/회로도 쪽 GPIO23으로 수렴                              |
| Touch I2C       | Arduino/BSP/xiaozhi 모두 GPIO7/GPIO8                                      |
| Touch address   | GT911 driver macro `0x5D`                                                 |
| Audio pins      | Arduino mp3, BSP, xiaozhi config가 일치                                   |
| SD pins         | Arduino mp3, BSP가 일치                                                   |
| RS485 pins      | Kconfig/sdkconfig/echo example/schematic에서 TX26/RX27 확인               |
| RS485 direction | schematic에서 `TX1_1` 기반 자동 방향 제어 회로 확인, 예제 RTS는 unused    |
| Camera SCCB     | sdkconfig and driver: SCL8/SDA7, addr 0x36                                |
| Camera lanes    | physical 2-lane routed, examples select 1-lane or 2-lane depending config |
| Flash           | Burn Tool config/log and bin analysis align on P4 merged bin at 0x0       |

## Known Issues From References

| Severity | Issue                                             | Impact                              | Recommendation                                                         |
| -------- | ------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------- |
| High     | ESP32-P4 wireless wording conflict                | P4 내장 Wi-Fi로 잘못 설계할 수 있음 | ESP32-C6 hosted/remote 구조로 설계                                     |
| High     | LCD reset/backlight `pins_config.h` mismatch      | LCD init 실패 가능                  | reset GPIO5, backlight GPIO23 기준                                     |
| High     | Camera lane selection differs by `sdkconfig`      | CSI init 실패 가능                  | 실제 project `sdkconfig`를 기준으로 문서화                             |
| Medium   | v9 touch wrapper has 800x1280 constants           | 좌표 오동작 가능                    | active init path 확인, 480x800으로 고정                                |
| Medium   | `adc_test.ino` missing `TAG`                      | Arduino build failure 가능          | `static const char *TAG = "adc_test";` 추가                            |
| Medium   | `lvgl_demo_v9/main.c` missing semicolon candidate | IDF build failure 가능              | 빌드 전 syntax 확인                                                    |
| Medium   | RS485 RTS unused but EN net exists                | half-duplex timing 불명확           | EN/A/B scope 검증                                                      |
| Medium   | xiaozhi built-in LED uses GPIO26                  | RS485 TX와 충돌                     | RS485 사용 앱에서는 LED 토글 금지                                      |
| Medium   | TF card GPIO45 power-control ambiguity            | SD mount 실패 원인 오판 가능        | LDO channel 4 기준, GPIO45는 회로/실측 전까지 power enable로 쓰지 않음 |
| Low      | User manual intro mentions `JC1060P470`           | template typo                       | JC4880 context only use                                                |

## Values That Still Need Hardware Measurement

| 항목                              | 이유                                                               |
| --------------------------------- | ------------------------------------------------------------------ |
| Battery ADC scaling               | 회로도/예제만으로 정확한 분압비와 배터리 곡선 불충분               |
| RS485 EN timing                   | 예제 RTS 미사용, 회로 로직 추정 필요                               |
| C6 flashing path                  | P4 burn log만 있고 C6 burn log는 없음                              |
| Camera reset/pwdn physical role   | CSI_IO0/CSI_IO1은 보이나 예제는 reset/pwdn `-1`                    |
| LCD brightness polarity/PWM curve | GPIO23 confirmed, duty-to-luminance는 실측 필요                    |
| CN3 external I2C loading          | shared bus pull-up/address conflict는 외부 장치 구성에 따라 달라짐 |

## Recommended Regression Tests

1. Build minimal ESP-IDF project with I2C scan.
2. Build LCD solid color test and verify red/green/blue orientation.
3. Build LVGL touch calibration page and record corner coordinates.
4. Mount TF card and run 100 MB read/write loop.
5. Play audio and record microphone simultaneously.
6. Run RS485 send/receive against USB-RS485 adapter.
7. Read OV02C10 PID and capture one frame.
8. Restore factory P4 image, verify boot, then restore development image.

## Source Links

Primary local source locations:

- `references/2-Specification/JC4880P443C_I_W Specifications-EN-V1.0.pdf`
- `references/6-User_Manual/Getting started JC4880P443C_I_W.pdf`
- `references/5-Schematic/`
- `references/1-Demo/arduino_examples/`
- `references/1-Demo/idf_examples/ESP-IDF/`
- `references/4-Driver_IC_Data_Sheet/OV02C10_CSP_DS_2.01_Waching.pdf`
- `references/8-Burn operation/`

Official external sources checked:

- ESP32-P4 GPIO and RTC GPIO, ESP-IDF Programming Guide
- ESP32-P4 Hardware Design Guidelines, schematic checklist
- ESP32-P4 MIPI DSI LCD API guide
- ESP32-P4 ISP API guide

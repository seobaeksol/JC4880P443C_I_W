# Validation And Known Issues

## Cross-Check Results

| 항목 | 결과 |
|---|---|
| 모델명 | `JC4880P443C_I_W`로 통일 |
| LCD | 480x800 ST7701S, MIPI-DSI/DPI path |
| LCD reset | GPIO5 |
| Backlight | GPIO23 |
| Touch I2C | GPIO7/GPIO8 |
| Touch address | GT911 `0x5D` |
| Audio pins | ES8311 I2S/I2C pin set 일관 |
| SD pins | SDMMC D0-D3/CMD/CLK pin set 일관 |
| RS485 pins | UART1 TX26/RX27 |
| RS485 direction | `TX1_1` 기반 자동 방향 제어 회로 |
| Camera SCCB | SCL8/SDA7, address `0x36` |
| Camera lanes | physical 2-lane routed, firmware는 1-lane부터 시작 권장 |
| Flash | P4 merged factory bin은 `0x0`, development build는 active partition table 기준 |

## Known Issues

| Severity | Issue | Impact | Recommendation |
|---|---|---|---|
| High | ESP32-P4 wireless wording conflict | P4 내장 Wi-Fi로 잘못 설계할 수 있음 | ESP32-C6 hosted/remote 구조로 설계 |
| High | LCD reset/backlight mismatch in lightweight examples | LCD init 실패 가능 | reset GPIO5, backlight GPIO23 기준 |
| High | Camera lane selection must match sensor mode | CSI init 실패 가능 | 1-lane 1288x728 RAW10부터 bring-up |
| Medium | v9 touch wrapper has 800x1280 constants | 좌표 오동작 가능 | active init path를 480x800으로 고정 |
| Medium | `adc_test.ino` missing `TAG` | Arduino build failure 가능 | `static const char *TAG = "adc_test";` 추가 |
| Medium | `lvgl_demo_v9/main.c` missing semicolon candidate | IDF build failure 가능 | 빌드 전 syntax 확인 |
| Medium | RS485 RTS unused but EN net exists | half-duplex timing 불명확 | EN/A/B scope 검증 |
| Medium | xiaozhi built-in LED uses GPIO26 | RS485 TX와 충돌 | RS485 사용 앱에서는 LED 토글 금지 |
| Medium | TF card GPIO45 power-control ambiguity | SD mount 실패 원인 오판 가능 | LDO channel 4 기준, GPIO45는 power enable로 쓰지 않음 |
| Low | Board naming typo risk | 잘못된 SKU명으로 문서/코드가 갈라질 수 있음 | `JC4880P443C_I_W`로 통일 |

## Hardware Measurements

These are physical measurements that no static document can replace.

| 항목 | 이유 |
|---|---|
| Battery ADC scaling | 정확한 분압비와 배터리 곡선은 보드 실측 필요 |
| RS485 EN timing | 자동 방향 제어 turn-around timing은 scope 확인 필요 |
| C6 flashing path | C6 복구/업데이트 경로는 실제 jig와 boot strap 확인 필요 |
| Camera reset/pwdn physical role | firmware 기본값은 `-1`, 제어선 추가 시 FPC net 실측 필요 |
| LCD brightness polarity/PWM curve | GPIO23은 확정, duty-to-luminance는 실측 필요 |
| CN3 external I2C loading | 외부 장치 address conflict와 pull-up 강도는 구성별로 달라짐 |

## Recommended Regression Tests

1. Build minimal ESP-IDF project with I2C scan.
2. Build LCD solid color test and verify red/green/blue orientation.
3. Build LVGL touch calibration page and record corner coordinates.
4. Mount TF card and run 100 MB read/write loop.
5. Play audio and record microphone simultaneously.
6. Run RS485 send/receive against USB-RS485 adapter.
7. Read OV02C10 PID and capture one frame.
8. Restore factory P4 image, verify boot, then restore development image.

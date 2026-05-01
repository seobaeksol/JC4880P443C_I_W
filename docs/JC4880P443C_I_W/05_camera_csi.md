# Camera And MIPI CSI

## OV02C10 Summary

| 항목                      | 값                    |
| ------------------------- | --------------------- |
| Sensor                    | OV02C10               |
| Optical format            | 1/7.25 inch           |
| Active array              | 1920 x 1080           |
| Pixel size                | 1.116 um              |
| Output                    | RAW8/RAW10, MIPI CSI  |
| MIPI lanes                | 1 or 2 lane supported |
| Typical XVCLK             | 24 MHz                |
| XVCLK range               | 6-27 MHz              |
| AVDD                      | 2.8 V nominal         |
| DVDD                      | 1.2 V nominal         |
| DOVDD                     | 1.8 V nominal         |
| SCCB 8-bit address        | `0x6C` when SID=0     |
| SCCB 7-bit driver address | `0x36`                |
| PID                       | `0x5602`              |
| PID registers             | `0x300a`, `0x300b`    |

OV02C10 datasheet의 SCCB address `0x6C`는 8-bit 표기입니다. ESP-IDF driver는 7-bit 주소 `0x36`을 사용합니다.

## CSI Connector

회로도 `2_LCD&CSI.png`에서 CSI FPC는 다음 differential pair를 라우팅합니다.

| Pair        | Signals                          |
| ----------- | -------------------------------- |
| Data lane 0 | `CSI_A_DATA0_P`, `CSI_A_DATA0_N` |
| Data lane 1 | `CSI_A_DATA1_P`, `CSI_A_DATA1_N` |
| Clock lane  | `CSI_A_CLK_P`, `CSI_A_CLK_N`     |

따라서 보드는 물리적으로 2-lane CSI를 지원하도록 배선되어 있습니다.

Control/I2C:

| Signal    | Note                  |
| --------- | --------------------- |
| `I2C_SCL` | shared I2C, GPIO8     |
| `I2C_SDA` | shared I2C, GPIO7     |
| `CSI_IO0` | 10 k pull-up observed |
| `CSI_IO1` | routed to connector   |

ESP-IDF examples는 reset/pwdn pin을 `-1`로 두므로, 현재 예제는 XSHUTDN/PWDN을 직접 GPIO로 제어하지 않습니다.

## Sensor Power/Reset Sequence

Datasheet 기준 개발 시 지켜야 할 사항:

1. AVDD/DVDD/DOVDD 안정화
2. XVCLK 공급
3. XSHUTDN rising
4. 최소 5 ms 대기
5. 첫 SCCB 접근 전 XVCLK 8192 cycle 확보

Power-down은 software standby 후 XSHUTDN low를 권장합니다.

Software reset:

- Register `0x0103[0] = 1`

Stream control in driver:

- MIPI control: `0x4800`
- Stream on/off: `0x0100`

## ESP-IDF Sensor Driver

Driver path:

`references/1-Demo/idf_examples/components/espressif__esp_cam_sensor/sensors/ov02c10`

지원 format table:

| Index | Format |  Resolution | Lane | FPS |   XCLK |
| ----: | ------ | ----------: | ---: | --: | -----: |
|     0 | RAW10  |  1288 x 728 |    1 |  30 | 24 MHz |
|     1 | RAW10  | 1920 x 1080 |    1 |  30 | 24 MHz |
|     2 | RAW10  | 1920 x 1080 |    2 |  30 | 24 MHz |

`video_lcd_display/sdkconfig.defaults`는 2-lane 1920x1080을 켜지만, 실제 `video_lcd_display/sdkconfig`는 1-lane 1920x1080을 선택합니다. `esp_brookesia_phone/sdkconfig`는 1-lane 1288x728을 선택합니다. 처음부터 개발할 때는 `sdkconfig.defaults`보다 실제 빌드 대상 `sdkconfig`를 반드시 확인해야 합니다.

## ESP-IDF Video Pipeline

`video_lcd_display` example flow:

1. LCD init
2. PPA client init
3. `app_video_main(NULL)`
4. `esp_video_init()`
5. V4L2 device open: `ESP_VIDEO_MIPI_CSI_DEVICE_NAME`
6. `VIDIOC_QUERYCAP`
7. `VIDIOC_G_FMT`
8. 필요 시 `VIDIOC_S_FMT`
9. buffer setup: `REQBUFS`, `QUERYBUF`, `QBUF`
10. frame callback 등록
11. stream task: `STREAMON -> DQBUF -> callback -> QBUF`
12. callback에서 PPA scale/rotate/mirror 후 LCD draw

Brookesia camera app flow:

1. BSP I2C handle 재사용
2. video init
3. RGB565 open
4. PSRAM buffer allocation
5. PPA/AI detection pipeline 생성
6. LVGL canvas 갱신
7. face/person detection box/keypoint draw

## Bring-up Checklist

1. I2C scan에서 `0x36` 응답 확인
2. PID read: `0x300a/0x300b` -> `0x5602`
3. 1-lane 1288x728 RAW10부터 시작
4. V4L2 device open과 `VIDIOC_G_FMT` 로그 확인
5. PSRAM buffer alignment 확인
6. ISP/PPA 없이 raw frame capture 확인
7. LCD display와 동시에 PPA rotate/scale 확인
8. 필요 시 2-lane 1920x1080으로 전환

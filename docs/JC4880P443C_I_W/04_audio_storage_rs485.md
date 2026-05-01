# Audio, Storage, RS485, ADC

## ES8311 Audio

| 항목          |     값 |
| ------------- | -----: |
| Codec         | ES8311 |
| I2C address   | `0x18` |
| I2C SDA       |  GPIO7 |
| I2C SCL       |  GPIO8 |
| I2S MCLK      | GPIO13 |
| I2S BCLK/SCLK | GPIO12 |
| I2S LRCK/WS   | GPIO10 |
| I2S DOUT      |  GPIO9 |
| I2S DIN       | GPIO48 |
| PA control    | GPIO11 |

Arduino `mp3_player.ino`는 `AudioBoard(AudioDriverES8311, ...)`와 `ESP32-audioI2S`를 사용합니다. SD card의 `/music/` 폴더를 읽어 첫 파일을 재생하고, EOF callback에서 다음 파일로 순환합니다.

회로도 기준 audio block:

| Block                  | Part / Net                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| Codec                  | `ES8311-S`                                                                                 |
| Microphone             | `MSM381A3729H9CP`, `ADC_MICBIAS12`, `ADC_MIC1_P/N`                                         |
| Speaker amp            | `NS4150`, input `DAC_OUT_P/N`, output `SPEAKER_P/N`                                        |
| Amp enable             | `PA_CTRL` = GPIO11                                                                         |
| Codec input label note | 회로도에 `ES7210_SDOUT` label이 보이지만 실제 codec block은 ES8311 `ASDOUT` 경로로 봐야 함 |

ESP-IDF common BSP는 다음 구조입니다.

- `bsp_audio_init()`에서 I2S TX/RX channel 생성
- ES8311 I2C control interface 생성
- I2S data interface 생성
- `bsp_audio_codec_speaker_init()`
- `bsp_audio_codec_microphone_init()`

`bsp_extra`는 `esp-audio-player`와 file iterator를 얹어 파일 재생 편의 API를 제공합니다.

## Audio Bring-up

1. I2C scan에서 ES8311 `0x18` 확인
2. PA pin `GPIO11`을 output으로 설정
3. I2S를 16-bit, 44.1 kHz 또는 프로젝트 기본 sample rate로 시작
4. codec open
5. 작은 sine wave 또는 WAV/MP3 파일 재생
6. microphone path는 `GPIO48` DIN 입력과 gain 설정 확인

주의:

- xiaozhi board config는 input/output sample rate를 16 kHz로 정의합니다.
- Arduino mp3 example은 44.1 kHz 설정을 사용합니다.
- 앱 목적에 따라 codec sample rate를 명확히 고정해야 합니다.

## TF Card / SDMMC

| 신호   |   GPIO |
| ------ | -----: |
| SD D0  | GPIO39 |
| SD D1  | GPIO40 |
| SD D2  | GPIO41 |
| SD D3  | GPIO42 |
| SD CMD | GPIO44 |
| SD CLK | GPIO43 |

Arduino는 `SD_MMC.setPins(SD_CLK, SD_CMD, SD_D0, SD_D1, SD_D2, SD_D3)`를 사용합니다.

ESP-IDF BSP는 SDMMC slot0, 4-bit width, high speed를 사용하고, LDO channel 4 기반 power control을 구성합니다.

회로도에서는 `TF_VCC`가 `ESP_LDO_VO4`에서 AO3401 Q1을 거쳐 공급됩니다. GPIO45 제어 옵션이 보이지만 R10이 `NC`라 현재 보드에서 GPIO45를 TF power enable로 단정하지 않습니다.

Bring-up:

1. 1-bit mode로 먼저 mount 테스트 가능
2. 이후 4-bit mode로 전환
3. FATFS mount 후 파일 list
4. 큰 파일 sequential read 속도 측정
5. LCD/camera 동작 중 SD read/write가 DMA/PSRAM과 충돌하지 않는지 확인

## RS485

| 항목             |                            값 |
| ---------------- | ----------------------------: |
| Transceiver      |                   MAX485 계열 |
| UART port        |                         UART1 |
| TX               |                        GPIO26 |
| RX               |                        GPIO27 |
| Baud in examples |                        115200 |
| ESP-IDF mode     | `UART_MODE_RS485_HALF_DUPLEX` |
| RTS in example   |          `UART_PIN_NO_CHANGE` |

회로도에는 `MAX485`, `EN`, `TX1`, `RX1`, `TX1_1`, `A0`, `B0` net이 보입니다. 예제는 RTS를 쓰지 않으므로 DE/RE는 외부 로직으로 처리되거나 보드 회로에 묶인 것으로 보입니다.

회로도 확대 판독 기준으로는 `TX1_1` 기반 74LVC1G132 + S8550 회로가 MAX485의 `DE`/`/RE`를 자동 방향 제어하는 구조입니다. 따라서 ESP-IDF 예제의 `UART_MODE_RS485_HALF_DUPLEX`는 UART driver framing에는 의미가 있지만, DE pin을 직접 toggling하는 구조는 아닙니다.

Bring-up:

1. UART1 TX/RX loopback부터 확인
2. MAX485 A/B 라인 termination/ESD 확인
3. 송신 중 `EN`과 A/B 라인을 scope로 확인
4. 수신 idle state와 bias resistor 확인
5. Modbus RTU 사용 시 3.5T gap과 turnaround timing 측정

## ADC / Battery Example

Arduino `adc_test.ino`는 다음을 사용합니다.

| 항목                  | 값                              |
| --------------------- | ------------------------------- |
| ADC unit              | ADC_UNIT_2                      |
| ADC channel           | ADC_CHANNEL_4                   |
| ESP32-P4 GPIO mapping | GPIO53                          |
| attenuation           | 12 dB                           |
| sample count          | 500                             |
| battery mapping       | 2250 mV to 2450 mV -> 0 to 100% |

주의:

- `adc_test.ino`에는 `ESP_LOGI(TAG, ...)`가 있지만 `TAG` 정의가 없어 독립 빌드 시 수정이 필요할 수 있습니다.
- 2250-2450 mV mapping은 예제값입니다. 실제 배터리 분압비와 충전 회로를 회로도/실측으로 검증해야 합니다.

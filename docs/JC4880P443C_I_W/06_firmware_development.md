# Firmware Development

## 권장 기준

처음부터 펌웨어를 작성한다면 ESP-IDF 기준으로 bring-up하는 것을 권장합니다.

이유:

- LCD, touch, audio, SD, camera, hosted wireless 구조를 각각 컴포넌트화하기 쉽습니다.
- factory images와 IDF examples가 ESP-IDF 5.4-5.5 계열을 기준으로 합니다.
- OV02C10 camera pipeline은 ESP-IDF `esp_video`, V4L2, ISP/PPA 기반입니다.
- Arduino 예제는 빠른 확인용으로 좋지만 하드코딩과 불일치가 일부 있습니다.

## Arduino Reference

| 예제                  | 목적                            | 주요 버전/설정                   |
| --------------------- | ------------------------------- | -------------------------------- |
| `lvgl_demo_v8`        | LVGL v8 widgets/music demo      | Arduino ESP32 v3.2, LVGL 8.4.0   |
| `Wifi_scan`           | Wi-Fi scan UI                   | Arduino ESP32 v3.2.1             |
| `lvgl_v9_sw_rotation` | LVGL v9 rotation/avoid tearing  | Arduino ESP32 v3.2.1, LVGL 9.2.2 |
| `mp3_player`          | SD card MP3 playback via ES8311 | Arduino audio libraries          |
| `adc_test`            | ADC battery sample              | ADC2 CH4                         |

Arduino IDE 설정 이미지 기준:

| 항목         | 값                                |
| ------------ | --------------------------------- |
| Board        | ESP32P4 Dev Module                |
| CPU          | 360 MHz                           |
| Flash        | 80 MHz, QIO, 16 MB                |
| Partition    | 16M Flash (3MB APP / 9.9MB FATFS) |
| PSRAM        | Enabled                           |
| Upload       | UART0 / Hardware CDC              |
| Upload speed | 921600                            |
| USB mode     | USB-OTG (TinyUSB)                 |

주의:

- User manual에는 Arduino IDE 2.3.4 이상, board manager URL `https://espressif.github.io/arduino-esp32/package_esp32_dev_index.json`, board `ESP32P4 Dev Module`, programmer `esptool`이 적혀 있습니다.
- `lvgl_demo_v8/pins_config.h`는 LCD reset/backlight를 `-1`로 두지만 실제 driver는 reset `GPIO5`, backlight `GPIO23`을 사용합니다.

## ESP-IDF Project Families

| Project                                                   | 역할                                         |
| --------------------------------------------------------- | -------------------------------------------- |
| `common_components/espressif__esp32_p4_function_ev_board` | BSP base: I2C, LCD, touch, SD, SPIFFS, audio |
| `common_components/espressif__esp_lcd_st7701`             | ST7701 panel driver                          |
| `common_components/bsp_extra`                             | audio player/file iterator convenience       |
| `lvgl_demo_v8`                                            | LVGL v8 demo                                 |
| `lvgl_demo_v9`                                            | LVGL v9 demo                                 |
| `lvgl_sw_rotation`                                        | LVGL v9 direct mode/rotation/avoid tearing   |
| `video_lcd_display`                                       | OV02C10 camera -> PPA -> LCD                 |
| `uart_send_rs485`                                         | UART1 RS485 send example                     |
| `esp_brookesia_phone`                                     | full UI/app shell, camera/audio/storage apps |
| `xiaozhi-esp32/main/boards/guition-jc4880p443`            | JC4880P443 board port for xiaozhi            |

## Component Dependencies

Core dependencies seen in examples:

- `espressif/esp_lcd_touch_gt911`
- `espressif/esp_lcd_st7701`
- `espressif/esp_lvgl_port`
- `lvgl/lvgl`
- `espressif/esp_codec_dev`
- `espressif/esp_video`
- `espressif/esp_cam_sensor`
- `espressif/esp_ipa`
- `espressif/esp_h264`
- `esp_wifi_remote`
- `esp_hosted`

Version hints:

| Context                               | Version               |
| ------------------------------------- | --------------------- |
| `video_lcd_display/dependencies.lock` | IDF 5.4.1             |
| factory P4 images                     | IDF 5.5 / 5.5.1-dirty |
| C6 network adapter images             | IDF 5.4.2 / 5.5       |
| xiaozhi bin                           | app 2.0.4             |

Wireless-related component versions observed in `xiaozhi-esp32/dependencies.lock`:

| Component                   | Version |
| --------------------------- | ------- |
| `espressif/esp_hosted`      | 2.0.17  |
| `espressif/esp_wifi_remote` | 1.1.0~1 |

## Recommended From-Scratch Bring-up

### Phase 1: Minimal board

1. Create ESP-IDF project with target `esp32p4`
2. Set flash 16 MB, DIO, 80 MHz
3. Enable PSRAM 200 MHz
4. Print boot log at 115200
5. Confirm reset button and boot button behavior

### Phase 2: I2C

1. Init I2C on `GPIO7/GPIO8`
2. Scan for `0x18`, `0x36`, `0x5D`
3. Keep one shared bus handle
4. Avoid creating duplicate I2C drivers in independent components

### Phase 3: Display

1. Enable DPHY LDO channel 3 at 2500 mV
2. Init DSI bus and DBI IO
3. Use ST7701 custom init table
4. Use 480x800 RGB565, 34 MHz DPI timing
5. Turn on backlight `GPIO23`
6. Draw solid colors before LVGL

### Phase 4: LVGL and touch

1. Start with LVGL v8 or v9, not both
2. Allocate display buffers in PSRAM
3. Register flush callback
4. Init GT911 at `0x5D`
5. Validate mirror/swap with corner touches

### Phase 5: Storage/audio

1. Mount TF card on SDMMC pins
2. Play a WAV/MP3 from `/music`
3. Init ES8311 on I2C `0x18`
4. Verify PA pin `GPIO11`
5. Record short sample from DIN `GPIO48`

### Phase 6: Camera

1. Read OV02C10 PID `0x5602`
2. Start with 1-lane 1288x728 RAW10
3. Open V4L2 MIPI CSI device
4. Allocate aligned PSRAM buffers
5. Display frame through PPA to LCD
6. Move to 1920x1080 only after stable low-res capture

### Phase 7: Wireless

1. Confirm ESP32-C6 firmware version and boot path
2. Identify P4-C6 transport used by target app
3. Keep C6 factory image separate
4. Add recovery path for C6 via exposed UART pins if needed
5. Treat P4 Wi-Fi APIs as remote/hosted until proven otherwise

## Known Build Issues In References

| File                                                             | Issue                                                                 |
| ---------------------------------------------------------------- | --------------------------------------------------------------------- |
| `arduino_examples/adc_test/adc_test.ino`                         | `ESP_LOGI(TAG, ...)` uses undefined `TAG`                             |
| `idf_examples/ESP-IDF/lvgl_demo_v9/main/main.c`                  | `static lv_obj_t *fft_value[80]` appears to miss semicolon            |
| `arduino_examples/lvgl_v9_sw_rotation/src/touch/gt911_touch.cpp` | wrapper has 800x1280 coordinate constants, but main path uses 480x800 |

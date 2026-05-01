# Firmware Blueprint

This is a from-scratch ESP-IDF project plan for `JC4880P443C_I_W`.

## Project Skeleton

```text
jc4880-fw/
  CMakeLists.txt
  sdkconfig.defaults
  partitions.csv
  main/
    CMakeLists.txt
    app_main.c
  components/
    board_jc4880/
      CMakeLists.txt
      include/board_jc4880.h
      board_i2c.c
      board_lcd.c
      board_touch.c
      board_audio.c
      board_sd.c
      board_camera.c
      board_rs485.c
```

Use [09_board_constants.md](09_board_constants.md) to create `board_jc4880.h`.

Root `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(jc4880_fw)
```

`main/CMakeLists.txt`:

```cmake
idf_component_register(SRCS "app_main.c" INCLUDE_DIRS ".")
```

`components/board_jc4880/CMakeLists.txt`:

```cmake
idf_component_register(
    SRCS
        "board_i2c.c"
        "board_lcd.c"
        "board_touch.c"
        "board_audio.c"
        "board_sd.c"
        "board_camera.c"
        "board_rs485.c"
    INCLUDE_DIRS "include"
    REQUIRES
        driver
        esp_lcd
        esp_lcd_st7701
        esp_lcd_touch_gt911
        esp_codec_dev
        fatfs
        sdmmc
        esp_video
        esp_cam_sensor
)
```

## Minimal `idf_component.yml`

```yaml
dependencies:
  espressif/esp_lcd_st7701: "*"
  espressif/esp_lcd_touch_gt911: "^1"
  espressif/esp_lvgl_port: "*"
  lvgl/lvgl: "~9.2.2"
  espressif/esp_codec_dev: "~1.3.2"
  espressif/esp_video: "*"
  espressif/esp_cam_sensor: "*"
  espressif/esp_wifi_remote: "*"
  espressif/esp_hosted: "*"
  idf:
    version: ">=5.4.0"
```

For a first LCD-only build, keep only `esp_lcd_st7701`, `esp_lcd_touch_gt911`, `esp_lvgl_port`, and `lvgl`. Add camera/audio/wireless after the board boots cleanly.

## Baseline `sdkconfig.defaults`

```ini
CONFIG_IDF_TARGET="esp32p4"
CONFIG_ESPTOOLPY_FLASHMODE_QIO=y
CONFIG_ESPTOOLPY_FLASHFREQ_80M=y
CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions.csv"
CONFIG_PARTITION_TABLE_OFFSET=0x8000

CONFIG_SPIRAM=y
CONFIG_SPIRAM_SPEED_200M=y
CONFIG_SPIRAM_XIP_FROM_PSRAM=y
CONFIG_CACHE_L2_CACHE_256KB=y
CONFIG_CACHE_L2_CACHE_LINE_128B=y

CONFIG_FREERTOS_HZ=1000
CONFIG_ESP_MAIN_TASK_STACK_SIZE=10240
CONFIG_COMPILER_OPTIMIZATION_PERF=y
CONFIG_IDF_EXPERIMENTAL_FEATURES=y

CONFIG_LV_MEM_CUSTOM=y
CONFIG_LV_MEMCPY_MEMSET_STD=y
CONFIG_LV_DISP_DEF_REFR_PERIOD=15
CONFIG_LV_ATTRIBUTE_FAST_MEM_USE_IRAM=y

CONFIG_EXAMPLE_MIPI_CSI_SCCB_I2C_SCL_PIN=8
CONFIG_EXAMPLE_MIPI_CSI_SCCB_I2C_SDA_PIN=7
CONFIG_EXAMPLE_MIPI_CSI_SCCB_I2C_FREQ=100000
CONFIG_CAMERA_OV02C10=y
```

Add camera mode only when enabling camera:

```ini
CONFIG_CAMERA_OV02C10_MIPI_RAW10_1288x728_30FPS=y
CONFIG_ESP_VIDEO_ENABLE_MIPI_CSI_VIDEO_DEVICE=y
CONFIG_ESP_VIDEO_ENABLE_ISP_PIPELINE_CONTROLLER=y
```

## Partition Table

Simple non-OTA bring-up:

```csv
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x6000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 8M,
storage,  data, spiffs,  ,        7M,
```

OTA/app-shell style:

```csv
# Name,   Type, SubType, Offset,   Size, Flags
nvs,      data, nvs,     0x9000,   0x4000,
otadata,  data, ota,     0xd000,   0x2000,
phy_init, data, phy,     0xf000,   0x1000,
model,    data, spiffs,  0x10000,  0xF0000,
ota_0,    app,  ota_0,   0x100000, 6M,
ota_1,    app,  ota_1,   0x700000, 6M,
```

Do not mix these tables with factory merged image offsets. Factory restore writes a merged bin at `0x0`; development flashing should use the active IDF partition table.

## Bring-up Order

1. Build empty `app_main`, print chip/flash/PSRAM info.
2. Initialize shared I2C on GPIO7/GPIO8 and scan for `0x18`, `0x36`, `0x5D`.
3. Enable DSI PHY LDO channel 3 at 2500 mV.
4. Initialize ST7701 DSI/DPI with 480x800 RGB565 timing and draw solid colors.
5. Enable backlight GPIO23 only after the panel init succeeds.
6. Initialize GT911 and print raw touch points before LVGL.
7. Add LVGL with PSRAM buffers and a single screen.
8. Mount SDMMC slot0 using LDO channel 4 and 4-bit mode.
9. Initialize ES8311, PA GPIO11, and play a generated sine wave.
10. Read OV02C10 PID `0x5602`, then capture 1-lane 1288x728 RAW10.
11. Add RS485 UART1 TX26/RX27 and validate A/B waveforms.
12. Add ESP32-C6 hosted wireless last.

## First `app_main` Shape

```c
void app_main(void)
{
    board_log_chip_info();
    board_i2c_init();
    board_i2c_scan();

    board_lcd_power_init();
    board_lcd_init();
    board_lcd_draw_color_bars();

    board_touch_init();
    board_touch_log_points();

    // Add the remaining peripherals one at a time.
}
```

## Failure Triage

| Symptom | First checks |
|---|---|
| No serial boot | USB port, 5 V supply over 600 mA, BOOT GPIO35 not held low |
| I2C scan empty | GPIO7/GPIO8 pin mux, one I2C driver only, 100 kHz first |
| LCD black | DPHY LDO channel 3, reset GPIO5, backlight GPIO23, ST7701 init table |
| Touch mirrored | GT911 `swap_xy/mirror_x/mirror_y`, LVGL rotation |
| SD mount fails | LDO channel 4, 1-bit mode first, card format, avoid GPIO45 power assumptions |
| Audio silent | ES8311 `0x18`, MCLK/BCLK/WS, PA GPIO11 |
| Camera no PID | SCCB `0x36`, XCLK, reset/pwdn set to `-1`, 1-lane first |
| RS485 receives nothing | TX26/RX27, auto direction circuit, A/B polarity |
| Wi-Fi API fails | C6 firmware present, `esp_wifi_remote`/`esp_hosted` transport config |

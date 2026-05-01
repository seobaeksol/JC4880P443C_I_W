# Display And Touch

## LCD Summary

| 항목                     | 값                  |
| ------------------------ | ------------------- |
| Panel                    | 4.3 inch IPS TFT    |
| Controller               | ST7701S             |
| Resolution               | 480 x 800           |
| Interface                | MIPI-DSI + DPI path |
| DSI lanes                | 2 data lanes        |
| Pixel format in examples | RGB565              |
| Bits per pixel           | 16                  |
| Backlight                | GPIO23              |
| Reset                    | GPIO5               |
| DPHY LDO                 | channel 3, 2500 mV  |

중요: 이 보드의 실사용 예제는 ST7701S를 parallel RGB GPIO로 구동하지 않습니다. `esp_lcd_st7701` 컴포넌트 안에 RGB external example이 있지만, JC4880P443 보드용 Arduino/IDF/xiaozhi 코드는 MIPI-DSI/DPI를 사용합니다.

## MIPI-DSI / DPI Timing

Arduino와 IDF의 JC4880P443 경로에서 공통적으로 쓰는 timing:

| 항목                     |                   값 |
| ------------------------ | -------------------: |
| DSI lane count           |                    2 |
| Arduino lane bit rate    |             500 Mbps |
| xiaozhi lane bit rate    |             500 Mbps |
| common BSP lane bit rate | 750 Mbps in one path |
| DPI clock                |               34 MHz |
| h_size                   |                  480 |
| v_size                   |                  800 |
| hsync pulse              |                   12 |
| hsync back porch         |                   42 |
| hsync front porch        |                   42 |
| vsync pulse              |                    2 |
| vsync back porch         |                    8 |
| vsync front porch        |                  166 |
| DMA2D                    |              enabled |

Refresh rate estimate with this timing is about 48.4 Hz:

```text
34,000,000 / (480 + 12 + 42 + 42) / (800 + 2 + 8 + 166) = 48.4 Hz
```

Equivalent ESP-IDF config shape:

```c
esp_lcd_dsi_bus_config_t dsi_bus_config = {
    .bus_id = 0,
    .num_data_lanes = 2,
    .phy_clk_src = MIPI_DSI_PHY_CLK_SRC_DEFAULT,
    .lane_bit_rate_mbps = 500,
};

esp_lcd_dbi_io_config_t dbi_config = {
    .virtual_channel = 0,
    .lcd_cmd_bits = 8,
    .lcd_param_bits = 8,
};

esp_lcd_dpi_panel_config_t dpi_config = {
    .dpi_clk_src = MIPI_DSI_DPI_CLK_SRC_DEFAULT,
    .dpi_clock_freq_mhz = 34,
    .virtual_channel = 0,
    .pixel_format = LCD_COLOR_PIXEL_FORMAT_RGB565,
    .num_fbs = 1,
    .video_timing = {
        .h_size = 480,
        .v_size = 800,
        .hsync_pulse_width = 12,
        .hsync_back_porch = 42,
        .hsync_front_porch = 42,
        .vsync_pulse_width = 2,
        .vsync_back_porch = 8,
        .vsync_front_porch = 166,
    },
    .flags.use_dma2d = true,
};
```

## ST7701 Init Flow

권장 초기화 순서:

1. MIPI DPHY LDO channel 3을 2500 mV로 enable
2. Backlight GPIO/PWM init, 초기 duty 0
3. MIPI DSI bus 생성
4. DBI IO 생성, command/parameter 8 bit
5. DPI panel config 생성
6. `st7701_vendor_config_t`에 `init_cmds`와 MIPI config 지정
7. `esp_lcd_new_panel_st7701()`
8. `esp_lcd_panel_reset()`
9. `esp_lcd_panel_init()`
10. Backlight on

Working board firmware paths follow this flow.

## ST7701 Init Commands

실제 보드용 init command는 `0xFF`, `0xEF`, `0xC0`, `0xC1`, `0xC2`, gamma/power 관련 `0xB0/0xB1/0xE*`, sleep out `0x11`, display on `0x29`로 구성됩니다.

마지막 두 단계:

| Command | 의미       |  Delay |
| ------- | ---------- | -----: |
| `0x11`  | Sleep Out  | 120 ms |
| `0x29`  | Display On |  20 ms |

보드용 ST7701 init command table:

| Cmd | Data | Delay ms |
|---:|---|---:|
| `0xFF` | `77 01 00 00 13` | 0 |
| `0xEF` | `08` | 0 |
| `0xFF` | `77 01 00 00 10` | 0 |
| `0xC0` | `63 00` | 0 |
| `0xC1` | `0D 02` | 0 |
| `0xC2` | `10 08` | 0 |
| `0xCC` | `10` | 0 |
| `0xB0` | `80 09 53 0C D0 07 0C 09 09 28 06 D4 13 69 2B 71` | 0 |
| `0xB1` | `80 94 5A 10 D3 06 0A 08 08 25 03 D3 12 66 6A 0D` | 0 |
| `0xFF` | `77 01 00 00 11` | 0 |
| `0xB0` | `5D` | 0 |
| `0xB1` | `58` | 0 |
| `0xB2` | `87` | 0 |
| `0xB3` | `80` | 0 |
| `0xB5` | `4E` | 0 |
| `0xB7` | `85` | 0 |
| `0xB8` | `21` | 0 |
| `0xB9` | `10 1F` | 0 |
| `0xBB` | `03` | 0 |
| `0xBC` | `00` | 0 |
| `0xC1` | `78` | 0 |
| `0xC2` | `78` | 0 |
| `0xD0` | `88` | 0 |
| `0xE0` | `00 3A 02` | 0 |
| `0xE1` | `04 A0 00 A0 05 A0 00 A0 00 40 40` | 0 |
| `0xE2` | `30 00 40 40 32 A0 00 A0 00 A0 00 A0 00` | 0 |
| `0xE3` | `00 00 33 33` | 0 |
| `0xE4` | `44 44` | 0 |
| `0xE5` | `09 2E A0 A0 0B 30 A0 A0 05 2A A0 A0 07 2C A0 A0` | 0 |
| `0xE6` | `00 00 33 33` | 0 |
| `0xE7` | `44 44` | 0 |
| `0xE8` | `08 2D A0 A0 0A 2F A0 A0 04 29 A0 A0 06 2B A0 A0` | 0 |
| `0xEB` | `00 00 4E 4E 00 00 00` | 0 |
| `0xEC` | `08 01` | 0 |
| `0xED` | `B0 2B 98 A4 56 7F FF FF FF FF F7 65 4A 89 B2 0B` | 0 |
| `0xEF` | `08 08 08 45 3F 54` | 0 |
| `0xFF` | `77 01 00 00 00` | 0 |
| `0x11` | `00` | 120 |
| `0x29` | `00` | 20 |

Do not enable the commented `0x3A 0x66` path unless you intentionally switch the panel path to 18-bit color; the working board paths use RGB565 through the DPI path.

## LVGL v8 Strategy

Arduino v8 예제 흐름:

1. `Serial.begin(115200)`
2. I2C1 bus 생성: SDA `GPIO7`, SCL `GPIO8`
3. `lcd.begin()`
4. `touch.begin()`
5. `lv_init()`
6. PSRAM에 full-screen double buffer 2개 할당
7. `lv_disp_draw_buf_init(..., LCD_H_RES * LCD_V_RES)`
8. `lv_disp_drv_t`에 flush callback 등록
9. `lv_indev_drv_t`에 touch callback 등록
10. DPI `on_color_trans_done`에서 `lv_disp_flush_ready()`
11. `loop()`에서 `lv_timer_handler()` + `delay(5)`

특징:

- 단순하고 bring-up에 적합합니다.
- full-screen buffer 2개라 PSRAM이 필요합니다.
- 별도 tick timer 없이 loop delay 기반입니다.

## LVGL v9 / Rotation Strategy

v9 sw rotation 예제는 FreeRTOS task, esp_timer tick, mutex, direct mode, avoid tearing을 사용합니다.

주요 설정:

| 항목            |        값 |
| --------------- | --------: |
| LVGL tick       |      2 ms |
| task min delay  |      5 ms |
| task max delay  |    500 ms |
| task priority   |         4 |
| task stack      |      6 KB |
| avoid tear      |   enabled |
| avoid tear mode |         3 |
| rotation        | 90 degree |
| PPA rotation    |   enabled |

주의: 일부 v9 touch C++ wrapper에는 800x1280 좌표 상한이 남아 있지만, v9 main path는 해당 wrapper가 아니라 C 코드에서 직접 GT911을 초기화합니다.

## Touch Summary

| 항목                                | 값                            |
| ----------------------------------- | ----------------------------- |
| Controller                          | GT911                         |
| I2C addr                            | `0x5D`                        |
| I2C bus                             | SDA `GPIO7`, SCL `GPIO8`      |
| I2C speed                           | 100 kHz in examples           |
| Coordinate                          | 480 x 800                     |
| RST/INT in Arduino basic examples   | `-1` / `-1`                   |
| RST/INT in xiaozhi + schematic      | `GPIO22` / `GPIO21`           |
| RST/INT in common BSP/LVGL examples | `GPIO_NUM_NC` / `GPIO_NUM_NC` |

IDF xiaozhi port touch flags:

| Flag       | Value                        |
| ---------- | ---------------------------- |
| `swap_xy`  | 0                            |
| `mirror_x` | 0 or 1 depending config path |
| `mirror_y` | 1 in JC4880P443 path         |

Recommended explicit GT911 config for this board:

```c
esp_lcd_touch_config_t tp_cfg = {
    .x_max = 480,
    .y_max = 800,
    .rst_gpio_num = GPIO_NUM_22,
    .int_gpio_num = GPIO_NUM_21,
    .levels = {
        .reset = 0,
        .interrupt = 0,
    },
    .flags = {
        .swap_xy = 0,
        .mirror_x = 0,
        .mirror_y = 1,
    },
};
```

Bring-up check:

- I2C scan에서 `0x5D` 확인
- RST/INT를 쓰는 firmware path라면 `GPIO22/GPIO21`, polling-only path라면 `GPIO_NUM_NC`로 명확히 고정
- raw touch 좌표를 serial에 출력
- 좌상단/우하단 터치로 mirror/swap 확인
- LVGL rotation 적용 후 좌표 방향 다시 검증

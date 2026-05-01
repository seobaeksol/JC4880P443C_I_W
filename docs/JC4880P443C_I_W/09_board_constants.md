# Board Constants

This file is the canonical constant set for a new ESP-IDF project. Copy these values into a board component and keep application code dependent on this single layer.

## Identity

| Item | Value |
|---|---|
| Board | `JC4880P443C_I_W` |
| Target | `esp32p4` |
| Main flash | 16 MB |
| PSRAM | 32 MB class, enable 200 MHz PSRAM |
| Display native orientation | 480 x 800 portrait |
| Wireless | external ESP32-C6 hosted/remote |

## C Header Baseline

```c
#pragma once

#include "driver/gpio.h"
#include "driver/i2c_master.h"
#include "driver/uart.h"
#include "esp_adc/adc_oneshot.h"
#include "esp_lcd_types.h"

#define JC4880_LCD_H_RES                  480
#define JC4880_LCD_V_RES                  800
#define JC4880_LCD_BITS_PER_PIXEL         16
#define JC4880_LCD_RST_GPIO               GPIO_NUM_5
#define JC4880_LCD_BACKLIGHT_GPIO         GPIO_NUM_23
#define JC4880_LCD_BACKLIGHT_ON_LEVEL     1
#define JC4880_LCD_BACKLIGHT_OFF_LEVEL    0
#define JC4880_LCD_DSI_LANE_NUM           2
#define JC4880_LCD_DSI_LANE_BITRATE_MBPS  500
#define JC4880_LCD_DPHY_LDO_CHAN          3
#define JC4880_LCD_DPHY_LDO_MV            2500

#define JC4880_LCD_DPI_CLK_MHZ            34
#define JC4880_LCD_HSYNC_PULSE            12
#define JC4880_LCD_HSYNC_BACK_PORCH       42
#define JC4880_LCD_HSYNC_FRONT_PORCH      42
#define JC4880_LCD_VSYNC_PULSE            2
#define JC4880_LCD_VSYNC_BACK_PORCH       8
#define JC4880_LCD_VSYNC_FRONT_PORCH      166

#define JC4880_I2C_PORT                   I2C_NUM_1
#define JC4880_I2C_SDA_GPIO               GPIO_NUM_7
#define JC4880_I2C_SCL_GPIO               GPIO_NUM_8
#define JC4880_I2C_FREQ_HZ                100000

#define JC4880_GT911_ADDR                 0x5D
#define JC4880_GT911_RST_GPIO             GPIO_NUM_22
#define JC4880_GT911_INT_GPIO             GPIO_NUM_21

#define JC4880_ES8311_ADDR                0x18
#define JC4880_I2S_MCLK_GPIO              GPIO_NUM_13
#define JC4880_I2S_BCLK_GPIO              GPIO_NUM_12
#define JC4880_I2S_WS_GPIO                GPIO_NUM_10
#define JC4880_I2S_DOUT_GPIO              GPIO_NUM_9
#define JC4880_I2S_DIN_GPIO               GPIO_NUM_48
#define JC4880_AUDIO_PA_GPIO              GPIO_NUM_11

#define JC4880_SD_D0_GPIO                 GPIO_NUM_39
#define JC4880_SD_D1_GPIO                 GPIO_NUM_40
#define JC4880_SD_D2_GPIO                 GPIO_NUM_41
#define JC4880_SD_D3_GPIO                 GPIO_NUM_42
#define JC4880_SD_CLK_GPIO                GPIO_NUM_43
#define JC4880_SD_CMD_GPIO                GPIO_NUM_44
#define JC4880_SD_LDO_CHAN                4

#define JC4880_RS485_UART_NUM             UART_NUM_1
#define JC4880_RS485_TX_GPIO              GPIO_NUM_26
#define JC4880_RS485_RX_GPIO              GPIO_NUM_27
#define JC4880_RS485_BAUD                 115200

#define JC4880_BOOT_BUTTON_GPIO           GPIO_NUM_35
#define JC4880_XIAOZHI_LED_GPIO           GPIO_NUM_26

#define JC4880_ADC_BAT_UNIT               ADC_UNIT_2
#define JC4880_ADC_BAT_CHANNEL            ADC_CHANNEL_4
#define JC4880_ADC_BAT_GPIO               GPIO_NUM_53
#define JC4880_ADC_BAT_ATTEN              ADC_ATTEN_DB_12

#define JC4880_OV02C10_SCCB_ADDR          0x36
#define JC4880_OV02C10_PID                0x5602
#define JC4880_OV02C10_PID_HIGH_REG       0x300A
#define JC4880_OV02C10_PID_LOW_REG        0x300B
```

I2C controller number is a firmware choice. The electrical pins are fixed at GPIO7/GPIO8; use one controller and share its handle across touch, codec, and camera SCCB instead of creating independent drivers on the same pins.

## Connector Nets

| Connector | Pin/Signal | Net |
|---|---|---|
| LCD FPC | DSI data | `DSI_A_DATA0_P/N`, `DSI_A_DATA1_P/N` |
| LCD FPC | DSI clock | `DSI_A_CLK_P/N` |
| LCD FPC | Touch | `TOUCH_RST`, `TOUCH_INT`, `RTC_DAT/SDA1`, `RTC_CLK/SCL1` |
| CSI FPC | CSI data | `CSI_A_DATA0_P/N`, `CSI_A_DATA1_P/N` |
| CSI FPC | CSI clock | `CSI_A_CLK_P/N` |
| CSI FPC | SCCB | `I2C_SCL`, `I2C_SDA` |
| CN2 | UART0 | `UART0_TXD` GPIO37, `UART0_RXD` GPIO38 |
| CN3 | I2C expansion | `ESP_3V3`, `GND`, `ES_I2C_SCL`, `ES_I2C_SDA` |
| JP1 | C6 recovery | `C6_U0RXD`, `C6_U0TXD`, `C6_IO9`, `C6_CHIP_PU` |

## Reserved Or Conflict Pins

| GPIO | Rule |
|---:|---|
| GPIO26 | RS485 TX and xiaozhi LED share this pin. Do not blink it if RS485 is enabled. |
| GPIO34/GPIO35 | Strapping/RMII-related. Keep external circuits high impedance during reset. |
| GPIO45 | Do not use as TF power enable. TF power is internal LDO channel 4 in the working BSP path. |
| GPIO49-GPIO52, GPIO28-GPIO31, GPIO34-GPIO35 | Treat as reserved if future RMII/LAN support matters. |


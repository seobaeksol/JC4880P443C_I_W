# Wireless Via ESP32-C6

## Conclusion

`JC4880P443C_I_W`에서 wireless를 ESP32-P4 내장 기능처럼 설계하면 안 됩니다. 사용자 매뉴얼은 ESP32-P4 자체에는 Wi-Fi/Bluetooth가 없고, ESP-Hosted로 ESP32-C6 wireless SoC에 SDIO/SPI/UART interface를 통해 연결한다고 설명합니다. 제품 사양서의 "integrated Wi-Fi and Bluetooth" 표현은 보드 전체 기능 설명으로만 취급하는 것이 안전합니다.

## Firmware Architecture

| Role                 | Target           | Notes                                              |
| -------------------- | ---------------- | -------------------------------------------------- |
| Main application     | ESP32-P4         | LCD, touch, camera, audio, storage, UI, app logic  |
| Wireless coprocessor | ESP32-C6         | Wi-Fi/Bluetooth radio and network adapter firmware |
| Host-side components | ESP32-P4 project | `esp_wifi_remote`, `esp_hosted`                    |
| C6 firmware images   | ESP32-C6         | `network_adapter` factory images in burn files     |

Observed component references:

| Source                                       | Components                                          |
| -------------------------------------------- | --------------------------------------------------- |
| `esp_brookesia_phone/main/idf_component.yml` | `espressif/esp_wifi_remote`, `espressif/esp_hosted` |
| `xiaozhi-esp32/main/idf_component.yml`       | `espressif/esp_wifi_remote` for `esp32p4`           |
| `xiaozhi-esp32/dependencies.lock`            | `esp_hosted` 2.0.17, `esp_wifi_remote` 1.1.0~1      |

## Factory Images

The burn folder contains separate C6 images:

| File                       | Target   | Project/App                            | IDF    |
| -------------------------- | -------- | -------------------------------------- | ------ |
| `C6-JC4880P443-2.1.10.bin` | ESP32-C6 | `network_adapter`, app `1`             | v5.4.2 |
| `JC-C6-slave_v2.3.2.bin`   | ESP32-C6 | `network_adapter`, app `f0a63f7-dirty` | v5.5   |

Keep P4 and C6 firmware versioning separate. A P4 app update should not silently overwrite the C6 image unless the update flow explicitly supports it.

## Recovery And Connector Access

JP1 exposes C6-related nets:

| JP1 pin | Net          |
| ------: | ------------ |
|      18 | `C6_U0RXD`   |
|      20 | `C6_U0TXD`   |
|      22 | `C6_IO9`     |
|      24 | `C6_CHIP_PU` |

These nets are the likely recovery/debug path for ESP32-C6 firmware. Before designing an updater, confirm boot strapping and serial flashing procedure on the actual board.

## From-Scratch Bring-up

1. Bring up P4 without networking first.
2. Flash or preserve a known-good C6 `network_adapter` image.
3. Add `esp_wifi_remote` and `esp_hosted` to the P4 IDF project.
4. Confirm which transport is enabled by the selected example or sdkconfig.
5. Run a minimal Wi-Fi scan or station connect test.
6. Add a recovery mode that can leave C6 firmware untouched if host-side networking fails.

## Open Verification Items

| Item                                 | Why it matters                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| Actual P4-C6 transport on this board | Manual allows SDIO/SPI/UART generally; board-specific source/config must choose one    |
| C6 flashing offset/procedure         | Burn logs inspected so far prove P4 factory burn, not full C6 recovery flow            |
| Bluetooth exposure                   | Materials emphasize wireless SoC, but app examples focus on Wi-Fi/network adapter path |

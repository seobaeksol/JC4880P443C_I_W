# Flash And Factory Images

## Burn Operation Summary

Factory burn은 ESP32-P4 Flash Download Tool 기준입니다.

| 항목                   | 값                                    |
| ---------------------- | ------------------------------------- |
| Tool                   | ESP32P4 Flash Download Tool v3.9.9 R2 |
| ChipType               | ESP32-P4                              |
| WorkMode               | Develop                               |
| LoadMode               | USB                                   |
| Required port          | USB2 port according to instruction    |
| Baud in screenshot/log | 115200                                |
| File offset            | `0x00` for merged factory bin         |
| Verify                 | enabled in config/log                 |
| Power                  | 600 mA 이상                           |

`spi_download.conf`는 `flash_size=keep`, `flash_freq=keep`, `flash_mode=keep`로 되어 있습니다. GUI의 SPI speed/mode 선택보다 bin header를 유지하는 설정으로 보는 것이 안전합니다.

## Burn Files

| File                               | Target   |   Size | SHA256                                                             |
| ---------------------------------- | -------- | -----: | ------------------------------------------------------------------ |
| `P4-JC4880P443-V1.4.bin`           | ESP32-P4 |  13 MB | `e0ef17fb19f6256d326b4f388ff25f93eb93745d509ab5c4b4734b0a7d941037` |
| `P4-JC4880P443-V1.7.bin`           | ESP32-P4 |  13 MB | `62e2c523086618f3dc5b425cc0e73a0ed09920fd6bb5967c5d8fe213607d23e5` |
| `P4-JC4880P443-V1.8.bin`           | ESP32-P4 |  13 MB | `0b1308fa726c3a6f20dde4d472c8f24d713a8b6a79df3a6c7b22a75c59bef38d` |
| `JC4880P443C_I_W_xiaozhi2.0.4.bin` | ESP32-P4 | 9.5 MB | `b12e316fe8edebba91322f8664b50515caa84baaa0c04bd9901574ecad3db0d8` |
| `C6-JC4880P443-2.1.10.bin`         | ESP32-C6 | 1.4 MB | `7b68c4cff6e3cf288896a89b4a09379396f62c6bfbfbdc3984b9e142cfb4db0c` |
| `JC-C6-slave_v2.3.2.bin`           | ESP32-C6 | 1.1 MB | `f9ec1205c5fa1e497032dedcee33d2ab9560bd2768fc1ea06acb6d8e2773f80c` |

Subagent analysis extracted these image headers:

| File                               | Project/App                            | ESP-IDF      | Flash header       |
| ---------------------------------- | -------------------------------------- | ------------ | ------------------ |
| `P4-JC4880P443-V1.4.bin`           | `esp_brookesia_demo`, app `1.0.1`      | v5.5         | 16 MB, 80 MHz, DIO |
| `P4-JC4880P443-V1.7.bin`           | `esp_brookesia_demo`, app `1.0.1`      | v5.5         | 16 MB, 80 MHz, DIO |
| `P4-JC4880P443-V1.8.bin`           | `esp_brookesia_demo`, app `1.0.1`      | v5.5.1-dirty | 16 MB, 80 MHz, DIO |
| `JC4880P443C_I_W_xiaozhi2.0.4.bin` | `xiaozhi`, app `2.0.4`                 | v5.5.1-dirty | 16 MB, 80 MHz, DIO |
| `C6-JC4880P443-2.1.10.bin`         | `network_adapter`, app `1`             | v5.4.2       | 4 MB, 80 MHz, DIO  |
| `JC-C6-slave_v2.3.2.bin`           | `network_adapter`, app `f0a63f7-dirty` | v5.5         | 4 MB, 80 MHz, DIO  |

## Factory Image Layout

Merged P4 factory images are flashed at offset `0x0` by Flash Download Tool. Internally, P4 images use bootloader at `0x2000` and partition table at `0x8000`.

P4 `V1.4`:

| Partition |     Offset |       Size |
| --------- | ---------: | ---------: |
| nvs       |   `0x9000` |   `0x6000` |
| phy       |   `0xf000` |   `0x1000` |
| factory   |  `0x10000` | `0x700000` |
| storage   | `0x710000` | `0x600000` |

P4 `V1.7` / `V1.8`:

| Partition |     Offset |       Size |
| --------- | ---------: | ---------: |
| nvs       |   `0xb000` |   `0x6000` |
| phy       |  `0x11000` |   `0x1000` |
| factory   |  `0x20000` | `0x700000` |
| storage   | `0x720000` | `0x600000` |

`xiaozhi2.0.4`:

| Partition |     Offset |
| --------- | ---------: |
| nvs       |   `0x9000` |
| otadata   |   `0xd000` |
| phy       |   `0xf000` |
| ota_0     |  `0x20000` |
| ota_1     | `0x410000` |
| assets    | `0x800000` |

C6 common:

| Partition       |     Offset |
| --------------- | ---------: |
| bootloader      |      `0x0` |
| partition table |   `0x8000` |
| nvs             |   `0x9000` |
| otadata         |   `0xd000` |
| phy             |   `0xf000` |
| ota_0           |  `0x10000` |
| ota_1           | `0x190000` |

## Development Flashing

For ESP-IDF development, prefer normal IDF flashing:

```bash
idf.py set-target esp32p4
idf.py build
idf.py -p /dev/cu.usbmodemXXXX flash monitor
```

Use factory Flash Download Tool only when:

- Restoring vendor image
- Writing a merged factory bin at `0x0`
- Reproducing vendor burn process on Windows

For separate IDF artifacts on P4:

| Artifact        |                                    Typical offset |
| --------------- | ------------------------------------------------: |
| bootloader      |                                          `0x2000` |
| partition table |                                          `0x8000` |
| app             | `0x10000` or `0x20000`, depending partition table |

Do not mix partition offsets from different factory versions.

Factory restore with esptool-style command:

```bash
esptool.py --chip esp32p4 -p /dev/cu.usbmodemXXXX -b 115200 write_flash 0x0 P4-JC4880P443-V1.8.bin
```

Use the vendor Flash Download Tool or an equivalent merged-bin write at `0x0`. For normal development builds, use `idf.py flash` so bootloader, partition table, and app offsets follow the active partition table.

## Flashing Checklist

1. Supply at least 600 mA, preferably 5 V 1 A.
2. Use USB2 port for P4 burn, per vendor instruction.
3. For factory restore, select ESP32-P4, LoadMode USB.
4. Use one merged P4 bin at offset `0x0`.
5. Keep flash mode/frequency/size from bin header.
6. Enable verify/MD5.
7. After burn, press RST or power-cycle.
8. Keep C6 firmware as separate ESP32-C6 image.
9. Before flashing C6, verify `C6_U0RXD`, `C6_U0TXD`, `C6_IO9`, `C6_CHIP_PU` access path.

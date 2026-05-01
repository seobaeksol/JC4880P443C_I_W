# Source Map

## 분석 범위

`references/`에는 총 5,798개 파일이 있고, 주요 폴더 크기는 다음과 같습니다.

| 경로                                          |   크기 | 내용                                   |
| --------------------------------------------- | -----: | -------------------------------------- |
| `references/1-Demo`                           | 537 MB | Arduino/ESP-IDF 예제, 컴포넌트, assets |
| `references/8-Burn operation`                 | 115 MB | Flash Download Tool, factory bin, 로그 |
| `references/4-Driver_IC_Data_Sheet`           | 6.7 MB | ESP32-P4, OV02C10 datasheet            |
| `references/7-Character&Picture_Molding_Tool` | 3.7 MB | Windows utility archives               |
| `references/6-User_Manual`                    | 2.5 MB | Arduino getting started PDF            |
| `references/5-Schematic`                      | 1.7 MB | 회로도 PDF/PNG                         |
| `references/2-Specification`                  | 568 KB | 제품 사양서                            |
| `references/3-Structure_Diagram`              | 240 KB | 외형/구조 이미지와 PDF                 |

파일 유형 상위:

| 확장자  | 개수 |
| ------- | ---: |
| `.c`    | 1346 |
| `.h`    | 1282 |
| `.png`  | 1123 |
| `.md`   |  181 |
| `.cc`   |  162 |
| `.txt`  |  136 |
| `.cpp`  |  128 |
| `.bin`  |  127 |
| `.json` |  119 |
| `.yml`  |   96 |
| `.pdf`  |    7 |

## 1차 근거 자료

| 자료                                                                         | 용도                                                     |
| ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| `references/2-Specification/JC4880P443C_I_W Specifications-EN-V1.0.pdf`      | 제품 스펙, 모델명, LCD, 전원, 인터페이스 개요            |
| `references/6-User_Manual/Getting started JC4880P443C_I_W.pdf`               | Arduino IDE 설치, 보드 선택, 업로드 흐름                 |
| `references/5-Schematic/*.png`, `references/5-Schematic/JC4880P443_V1.0.pdf` | 핀맵, 커넥터, 전원, LCD/CSI, USB, RS485, audio/TF        |
| `references/1-Demo/arduino_examples/*`                                       | Arduino 기준 초기화 코드와 예제 동작                     |
| `references/1-Demo/idf_examples/ESP-IDF/*`                                   | ESP-IDF BSP, LVGL, camera, RS485, Brookesia/xiaozhi 예제 |
| `references/4-Driver_IC_Data_Sheet/OV02C10_CSP_DS_2.01_Waching.pdf`          | OV02C10 전원, SCCB, MIPI, timing                         |
| `references/8-Burn operation/*`                                              | 플래싱 절차, factory image, flash logs                   |

## 신뢰도 기준

문서 내 값은 아래 우선순위로 판단했습니다.

1. 회로도와 실제 보드별 코드가 일치하는 값
2. 보드별 ESP-IDF/Arduino 코드의 하드코딩 값
3. factory image/flash log에서 추출한 값
4. 제품 사양서와 사용자 매뉴얼
5. 일반 Espressif 공식 문서

사양서나 README가 예제 코드와 다르면, 실제 펌웨어 구현에는 코드/회로도 값을 우선합니다.

## 주요 불일치

| 항목                  | 자료별 차이                                                                                                     | 개발 기준                                                                         |
| --------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 모델명                | 사용자 요청 `JC4480...`, 자료명 `JC4880...`                                                                     | `JC4880P443C_I_W`                                                                 |
| 무선 기능             | 사양서에는 ESP32-P4 통합 Wi-Fi/Bluetooth처럼 표현, 매뉴얼은 ESP32-P4 자체 무선 없음 및 ESP32-C6 연동이라고 설명 | ESP32-C6 보조 SoC 구조                                                            |
| LCD reset/backlight   | Arduino `pins_config.h`는 `-1`, 드라이버는 reset `GPIO5`, backlight `GPIO23`                                    | reset `GPIO5`, backlight `GPIO23`                                                 |
| Touch RST/INT         | Arduino/common BSP 일부 경로는 `-1`/`GPIO_NUM_NC`, xiaozhi/회로도는 RST `GPIO22`, INT `GPIO21`                  | RST/INT를 사용하는 path는 `GPIO22/GPIO21`, polling-only path는 `NC`로 명확히 고정 |
| Camera lane           | `sdkconfig.defaults`는 OV02C10 2-lane 1920x1080, 실제 `sdkconfig`는 예제별 1-lane 선택                          | 실제 프로젝트 `sdkconfig` 확인 필수                                               |
| LVGL v9 touch wrapper | 일부 C++ wrapper는 800x1280 좌표 상한                                                                           | v9 main path는 C API로 직접 GT911 init, LCD 480x800 기준                          |

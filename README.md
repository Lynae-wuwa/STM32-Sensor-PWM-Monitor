# STM32 Sensor PWM Monitor

STM32로 반도체 설비의 센서 입력을 모의 취득하고, 입력값에 따라 냉각 명령 PWM 및 경고 LED를 제어하며 UART로 상태를 전송하는 시스템이다. 실제 센서·모터 대신 AD2 Wavegen 또는 Proteus 가변저항을 사용해 신호 수준의 제어를 검증하였다.

## 1. 시스템 구성 및 동작

![시스템 블록도](schematic/01_system_block.png)

TIM3의 Update TRGO가 ADC1을 1 ms 간격으로 트리거한다. DMA1 Channel 1이 변환 결과를 두 개의 16-bit 버퍼 요소에 순환 저장하며, Half/Full 완료 콜백은 최신 샘플과 COUNT를 갱신하고 PB0를 토글한다. 메인 루프는 최신 ADC 값으로 전압과 TIM1 CCR을 계산하고 PA5 경고 LED를 제어한다. USART2는 약 200 ms 간격으로 ADC, 전압, PWM 명령값, 경고 상태, COUNT를 출력한다. UART 폴링 전송 중에도 하드웨어 트리거와 DMA 취득은 계속되지만 메인 루프의 출력 갱신은 지연될 수 있다.

## 2. 사양 및 설정

| 항목 | 실보드 Nucleo-F103RB | Proteus STM32F103C8 |
|---|---|---|
| 빌드 대상 | `nucleo_f103rb` | `bluepill_f103c8` |
| SYSCLK | 72 MHz (HSE 8 MHz bypass ×9) | 64 MHz (HSI 8 MHz /2 ×16) |
| APB1 / APB2 | 36 / 72 MHz | 32 / 64 MHz |
| ADC1 (필수) | PA0, IN0, 12-bit, 1 kHz, 1채널, 55.5 cycles | 동일 |
| ADC 클럭 | 12 MHz | 약 10.667 MHz |
| TIM3 TRGO | PSC=71, ARR=999, Update | PSC=63, ARR=999, Update |
| PWM (필수) | TIM1 CH1 PA8, 20 kHz, PSC=0, ARR=3599 | TIM1 CH1 PA8, 20 kHz, PSC=0, ARR=3199 |
| 초기 CCR / 극성 | 360 / HIGH | 320 / LOW |
| CCR 명령 비율 | 10–90% | 10–90% |
| UART (필수) | USART2 PA2/PA3, 115200 bps, 8N1 | 동일 |
| GPIO (후보 ①) | PA5 경고 LED, PB0 샘플링 확인 | 동일 |
| DMA (후보 ③) | DMA1 Ch1, circular, halfword, 메모리 증가, 2요소 | 동일 |
| DMA IRQ | 우선순위 1, subpriority 0 | 동일 |
| 경고 임계값 | ADC 코드 3103 이상 (약 2.5 V) | 동일 |

72 MHz 초기 C8 구현에서 UART 미출력 문제가 발생하여 정상 동작한 수업 예제의 HSI 64 MHz 구성으로 시뮬레이션 펌웨어를 재구현하였다. 타이머 분주 값을 다시 계산하여 1 kHz 및 20 kHz 요구사양을 유지하였다. 클럭만이 UART 문제의 원인이었는지는 확인하지 못하였다. Proteus PWM 파형의 반전 관찰 후 C8 펌웨어의 극성을 LOW로 변경하여 가상 오실로스코프에서 명령 비율과 일치하는 파형을 확인하였다. 이는 Proteus에서 확인한 경험적 조치이며, 일반적인 STM32 PWM1 active-low 출력의 High 듀티는 CCR 비율의 보수이다. 실보드의 HIGH 극성 설정은 유지하였다.

## 3. 연결 구성

![실보드 배선도](schematic/02_realboard_wiring.png)

![Proteus 회로 연결도](schematic/03_proteus_wiring.png)

| 핀 | 신호 |
|---|---|
| PA0 | ADC1_IN0, AD2 W1 또는 RV1 와이퍼 |
| PA8 | TIM1_CH1, PWM, AD2 CH1+ / Proteus CH A |
| PB0 | DMA 완료 토글, AD2 CH2+ / Proteus CH B |
| PA5 | 경고 LED, Nucleo LD2 / Proteus IO13 |
| PA2 | USART2_TX, ST-LINK VCP / 가상 터미널 RXD |
| PA3 | USART2_RX, ST-LINK VCP / 가상 터미널 TXD |

AD2와 Nucleo의 GND를 연결하고 ADC 입력은 0–3.3 V 범위를 유지한다. 계측 시 Scope CH1−, CH2−는 공통 GND에 연결한다. UART 로직 분석은 타깃 PA2 TX와 연결된 ST-LINK RX 측 신호를 측정하였다. 실제 부하를 구동하지 않는다.

## 4. 빌드 및 실행

VS Code와 PlatformIO IDE(ST STM32 플랫폼, STM32Cube HAL)로 저장소 루트에서 다음 명령을 실행한다. `pio`가 PATH에 없다면 PlatformIO Terminal을 이용한다.

```sh
pio run -d firmware/F103RB
pio run -d proteus
```

실보드는 ST-LINK를 통해 업로드하고 모니터의 COM 포트는 PC 환경에 맞춰 선택한다.

```sh
pio run -d firmware/F103RB -t upload
cd firmware/F103RB
pio device monitor -b 115200
```

Proteus는 `proteus/STM32F103R_ArduinoPinmap.pdsprj`를 열고 STM32F103C8의 Program File을 `.pio/build/bluepill_f103c8/firmware.elf`로 지정한다(회로 파일 기준 상대경로). 빌드 산출물은 Git에서 제외하므로 새 환경에서는 빌드 후 실행한다. RV1을 조절하여 ADC·PWM 명령값·STATUS·LED 변화를 확인한다.

## 5. 검증 결과 요약

| 항목 | 계산값 | 실보드 계측 | Proteus 관찰 |
|---|---|---|---|
| PWM 주파수 | 20 kHz | 20.000 kHz | 약 20 kHz |
| PWM 주기 | 50 µs | 50.001 µs | 약 50 µs |
| PB0 토글 주파수 | 500 Hz | 499.99 Hz | 약 500 Hz |
| PB0 주기 | 2 ms | 2.0000 ms | 약 2 ms |
| USART2 | 115200 bps, 8N1 | 문자 디코딩 및 PC 터미널 정상 | 가상 터미널 정상 |
| Flash 사용량 | — | 10,992 B / 128 KiB | 10,848 B / 64 KiB |
| RAM 사용량 | — | 504 B / 20 KiB | 504 B / 20 KiB |

Proteus 값은 오실로스코프 눈금 판독 기준이다. 실보드·C8 구동은 학교에서 검증하였으며 통합 후 집에서 두 빌드에 성공하였다. 통합 후 실제 구동을 다시 검증한 것은 아니다.

## 6. 저장소 구조

```text
firmware/F103RB/          실보드용 코드와 CubeMX 설정
firmware/F103C8/          초기 C8 구현 및 UART 디버깅 기록 (최종용 아님)
proteus/                  최종 C8 소스, 회로, PlatformIO 설정
  STM32_SIM_C8_Config.ioc  최종 설정 재현용 (CubeMX 화면 검증)
  ADC_DMA_TimTrigger.ioc  원본 예제 기반 설정 (참고용)
schematic/                시스템 블록도 및 배선도 (PNG, SVG)
docs/                     자원 배분표, 설정 비교 및 측정 근거
```

최종 C8 펌웨어는 수업 예제 기반의 수동 수정 코드이다. `STM32_SIM_C8_Config.ioc`는 주요 설정을 재현하기 위한 별도 파일이며 CubeMX 화면에서 확인했으나 코드 자동 재생성·구동 검증은 하지 않았다. USER CODE 영역 밖의 수동 구현이 있으므로 기존 `Core` 폴더에서 Generate Code를 실행하지 않는다. 기존 MSP가 사용하지 않는 PA1까지 아날로그 입력으로 초기화하는 차이가 있다. 남아 있는 RB용 링커 스크립트는 원본 참고 파일이며 C8 PlatformIO 빌드는 보드 기본 링커 설정을 사용한다.

## 7. 시연 동영상

[STM32 Sensor PWM Monitor 시연 영상](https://www.youtube.com/watch?v=dz4RQUFoshU)

- 공개 방식: 전체 공개
- 영상 길이: 4분 28초
- Proteus 시뮬레이션 및 Nucleo-F103RB 실보드 구동
- Analog Discovery 2를 이용한 ADC, PWM, UART 검증

## 8. 참고 자료

- [수업 예제 저장소](https://github.com/sckim/Stm32NucleoF103RB) — `Examples/03_ADC/04_ADC_DMA_TimTrigger` 기반
- STM32F103x8/xB 데이터시트, STM32F1 RM0008 레퍼런스 매뉴얼
- Nucleo-64 UM1724, Analog Discovery 2 WaveForms

원본 코드 및 ST 드라이버의 저작권 표시와 라이선스를 유지한다.

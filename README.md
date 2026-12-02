# STM32 Sensor PWM Monitor

## 1. 프로젝트 개요
STM32를 이용한 반도체 설비 모의 상태 감시 및 PWM 제어 시스템이다.
AD2에서 발생시킨 아날로그 전압을 ADC와 DMA를 이용하여
취득하고, 입력 전압에 따라 PWM 듀티비를 제어한다.
설정된 기준 전압 이상에서는 LED를 점등하고,
측정 결과와 상태 정보를 UART로 출력한다.

## 2. 시스템 사양

| 항목 | 설정 |
|---|---|
| 실보드 | NUCLEO-F103RB |
| 시뮬레이션 | STM32F103C8 |
| SYSCLK | 72 MHz |
| ADC Sampling | 1 kHz, 1 Channel |
| PWM Frequency | 20 kHz |
| PWM Duty | 10~90% |
| UART | 115200 bps, 8N1 |
| DMA | Circular Mode |
| Alarm Threshold | 약 2.5 V |

## 3. 사용 주변장치

- ADC: 아날로그 센서 모의 전압 취득
- PWM: 입력 전압에 따른 제어 신호 출력
- UART: 측정 데이터 및 상태 출력
- GPIO: 경고 LED 및 샘플링 측정 신호 출력
- DMA: ADC 변환 데이터 자동 전송

## 4. 시스템 동작 흐름

AD2 → ADC → DMA → STM32 데이터 처리
→ PWM 제어 / GPIO 경고 / UART 출력

## 5. 핀 구성

| Pin | Function |
|---|---|
| PA0 | ADC1_IN0 |
| PA2 | USART2_TX |
| PA3 | USART2_RX |
| PA5 | Alarm LED |
| PA8 | TIM1_CH1 PWM |
| PB0 | ADC Sampling Monitor |

## 6. 개발 환경

- STM32CubeMX
- Visual Studio Code
- PlatformIO
- STM32 HAL Driver
- Proteus
- Analog Discovery 2

## 7. 프로젝트 구조

- firmware/F103RB: 실보드용 펌웨어
- firmware/F103C8: 시뮬레이션용 펌웨어
- proteus: Proteus 회로
- schematic: 시스템 회로 및 연결 구성도

## 8. 개발 진행 상태

- [x] F103RB 펌웨어 구현 및 Build
- [x] F103C8 펌웨어 구현 및 Build
- [ ] Proteus 시뮬레이션 검증
- [ ] 실보드 동작 검증
- [ ] AD2 측정 및 디버깅
- [ ] 시연 영상 제작

## 9. 시연 영상

실보드 및 시뮬레이션 검증 후 추가 예정.

## 10. 참고 자료

- https://github.com/sckim/Stm32NucleoF103RB
- STM32F103 Datasheet
- STM32 Reference Manual RM0008

교수님 제공 ADC DMA 타이머 트리거 예제를 기반으로
PWM 제어, 이상 상태 감지 및 측정 기능을 추가하였다.
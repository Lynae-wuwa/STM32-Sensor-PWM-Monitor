# 시스템 설계 및 자원 배분 (보고서 2장 참고)

## 주변장치 자원 배분

| 구분 | 장치/자원 | 핀 | 역할 | 선정 근거 |
|---|---|---|---|---|
| 필수 | ADC1 IN0 | PA0 | 12-bit 모의 센서 입력 취득 | 아날로그 신호를 디지털 데이터로 변환 |
| 필수 | TIM1 CH1 | PA8 | PWM 20 kHz | 하드웨어 타이머로 안정적인 제어 파형 생성 |
| 필수 | USART2 | PA2, PA3 | 상태 출력 115200 8N1 | 실시간 모니터링 및 디버깅 |
| 후보 ① | GPIO | PA5, PB0 | 경고 LED 및 샘플링 계측용 토글 | 임계값 검증 및 ADC 주기 계측 |
| 후보 ③ | DMA1 Channel1 | 내부 | 2개 halfword circular 버퍼 | ADC 결과 자동 전송 및 CPU 개입 감소 |
| 보조 | TIM3 | 내부 TRGO | 1 kHz ADC 변환 트리거 | 소프트웨어 지연에 의존하지 않는 샘플링 |
| 보조 | NVIC | 내부 | DMA1 Ch1 IRQ, 우선순위 1 / 0 | Half/Full 완료 콜백 실행 |

후보 GPIO와 DMA 두 종류를 선정하여 필수 장치 3종 포함 총 5종을 유기적으로 연결한다. TIM3 및 NVIC는 보조 자원이며 후보 장치 수에 중복 산입하지 않는다.

## 설정 비교

| 설정 | RB | C8 |
|---|---|---|
| MCU | STM32F103RBT6, LQFP64 | STM32F103C8T6 대상, LQFP48 |
| HSI/HSE 및 PLL | HSE bypass 8 MHz, ×9 | HSI 8 MHz, /2, ×16 |
| SYSCLK/HCLK | 72 MHz | 64 MHz |
| PCLK1/PCLK2 | 36/72 MHz | 32/64 MHz |
| TIM3/TIM1 입력 클럭 | 72/72 MHz | 64/64 MHz |
| ADC clock | 12 MHz (PCLK2/6) | 10.6667 MHz (PCLK2/6) |
| ADC1 | IN0, rank 1, 55.5 cycles, scan/continuous/discontinuous disabled | 동일 |
| ADC trigger | TIM3 TRGO Update | 동일 |
| DMA | ADC1, DMA1 Ch1, circular, medium, halfword, periph fixed, memory increment | 동일 |
| TIM3 PSC/ARR | 71/999 | 63/999 |
| TIM1 PSC/ARR/CCR 초기 | 0/3599/360 | 0/3199/320 |
| TIM1 PWM mode / polarity | PWM1 / HIGH | PWM1 / LOW |
| PA8 AF push-pull speed | LOW | HIGH |
| PA5, PB0 | GPIO output push-pull, low speed | 동일 |
| USART2 | 115200 8N1, TX/RX, no flow control | 동일 |
| 사용하지 않는 PA1 | ADC MSP 초기화 없음 | 기존 MSP에서 아날로그 모드 초기화, 실제 변환 없음 |
| MCU 실행 방식 | ST-LINK 실보드 | Proteus 가상 모델 + C8 ELF |

## 계산 요약 (보고서 3장에 전개)

- TIM3: RB 72 MHz/(72×1000)=1 kHz; C8 64 MHz/(64×1000)=1 kHz. 샘플 1 ms마다 PB0가 토글되어 한 주기는 2 ms, 500 Hz.
- TIM1: RB 72 MHz/3600=20 kHz; C8 64 MHz/3200=20 kHz. 주기 50 µs. 분해능 RB 1/3600(약 11.81 bit), C8 1/3200(약 11.64 bit).
- ADC 변환 시간: (55.5+12.5)/fADC. RB 약 5.667 µs, C8 약 6.375 µs. 1 ms 샘플링 주기 이내.
- 표시 전압: V(mV)=round(raw×3300/4095). 실제 기준전압 변동에 따른 차이는 가능. ADC 3103은 명목상 약 2.501 V. 이산 코드 임계값으로 동작.
- CCR: N=ARR+1, CCR= N/10 + round(raw×(8N/10)/4095). 명령 비율=100×CCR/N. C8의 active-low 설정과 관찰된 시뮬레이션 High 듀티의 차이를 구분하여 설명한다.
- UART 비트 시간=1/115200≈8.681 µs, 8N1 프레임은 10 bit로 약 86.806 µs. APB1 기준 BRR 근사값 RB 313(0x139), C8 278(0x116); 실제 레지스터를 읽어 측정한 값이 아닌 이론 설정 근사값.

## 그림 사용 위치

| 파일 | 보고서 배치 |
|---|---|
| schematic/01_system_block.png | 2장 시스템 데이터 흐름 |
| schematic/02_realboard_wiring.png | 2장 실보드/AD2 배선 구성 |
| schematic/03_proteus_wiring.png | 2장 시뮬레이션 연결 또는 6장 |

SVG는 확대 및 편집용이며 PNG는 문서 삽입용이다. 도식은 실제 코드를 바탕으로 재작성한 개념·배선 구성도이며 실험 사진이나 실제 PCB 회로도는 아니다.

## 검증 범위 및 남은 작업

학교에서 검증한 소스 및 회로는 변경하지 않았다. 통합본의 집 빌드 성공 이후 재구동 검증은 하지 않았다. 새 C8 IOC의 주요 설정은 CubeMX 화면에서 확인되었지만 자동 코드 재생성과 완전한 정합성은 검증되지 않았다. 실제 사용한 수동 구현 코드와 차이가 있는 부분을 본문에 명시한다. GitHub의 영상 링크·공개 방식은 업로드 후 입력한다. 원본 예제의 공개 재배포 범위 및 개인 정보 검사를 마친 후 GitHub push를 진행한다.

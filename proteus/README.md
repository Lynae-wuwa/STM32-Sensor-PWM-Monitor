# Proteus C8 최종 시뮬레이션

수업 예제 `Examples/03_ADC/04_ADC_DMA_TimTrigger`의 Proteus 회로를 활용하여 ADC1 1채널, TIM1 PWM, PA5 경고 LED 및 PB0 샘플링 확인 신호를 구현하였다. MCU 모델은 STM32F103C8이며 최종 빌드 대상은 `bluepill_f103c8`이다.

이 폴더에서 `pio run`을 실행하고 `STM32F103R_ArduinoPinmap.pdsprj`의 Program File을 `.pio/build/bluepill_f103c8/firmware.elf`로 설정한다. OSC Frequency=0, Clock Scale=8 Times, OSC32 Frequency=0으로 검증된 기존 회로 설정을 유지한다. SYSCLK는 펌웨어에서 HSI/2×16=64 MHz로 설정한다.

- RV1 → PA0: 모의 센서 입력
- CH A ← PA8: PWM 20 kHz
- CH B ← PB0: ADC 완료 토글 약 500 Hz
- CH C ← PA5: 경고 LED 제어
- CH D ← PA2: UART TX
- Virtual Terminal: USART2 115200 bps, 8N1

`STM32_SIM_C8_Config.ioc`는 실제 펌웨어의 주요 주변장치 설정을 재현하기 위한 검토본이다. CubeMX에서 MCU, 클럭, ADC, TIM1, TIM3, DMA, UART, NVIC 설정을 확인하였다. `ADC_DMA_TimTrigger.ioc` 및 RB용 링커 스크립트는 원본 예제 참고 파일이며 최종 C8 동작 코드 생성에 사용하지 않는다. 현재 수동 구현 코드의 USER CODE 영역 밖 변경사항이 있으므로 기존 폴더에서 Generate Code를 하지 않는다. 재생성된 코드의 빌드·구동 검증은 별도로 필요하다.

기존 MSP는 PA1도 아날로그 입력으로 초기화하지만 실제 변환은 PA0의 ADC1_IN0만 수행한다. TIM1의 LOW 극성은 Proteus에서 관찰된 반전 파형을 보정하기 위해 채택했으며 실보드 설정과 다르다. 해당 현상의 내부 원인은 확인되지 않았다.

원본: https://github.com/sckim/Stm32NucleoF103RB

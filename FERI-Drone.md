This page contains resources for connecting the STM32F411 board to motors and other peripherals included in [Nailim/feriCopterV1](https://github.com/Nailim/feriCopterV1) and additional information on forking and customizing [T-13/betaflight/feri](https://github.com/T-13/betaflight/tree/feri) branch for different tasks in student Drone project of year 2018 at [FERI](https://feri.um.si/).

**TODO (write on this page):**
- Connections
  - Motor pin connections
  - Receiver pin connections
  - List of used pins (can't be used for customization)
    - UART, I2C, SPI, ADC, TIM etc.
- Building (Linux and Windows)
  - Clone, setup (sdk), make, flash
- Customization
  - Adding custom peripheral
    - Driver
  - Reading sensor data betaflight already uses
  - Main locations for adding custom code within betaflight loop
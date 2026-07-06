# STM32 Timer Project (10µs & 100µs Delays)

This repository contains an STM32 micro-controller project designed to generate precise microsecond delays using hardware timers. It configures a timer to handle timing critical tasks at intervals of 10 microseconds (us) and 100 microseconds (us).

## Hardware Details
* **Microcontroller:** STM32F103C8T6 (Blue Pill)
* **IDE:** STM32CubeIDE v1.19.0
* **Framework:** STM32Cube HAL (Hardware Abstraction Layer)

## Project Features
* Precise hardware timer configuration.
* Optimized delay generation or periodic interrupts for timing-sensitive sensor data processing.
* Configured using STM32CubeMX device configuration tool.

## Directory Structure
* `Core/Src/`: Contains the main application source code (`main.c`, `stm32f1xx_it.c`).
* `Core/Inc/`: Project header files.
* `Drivers/`: STM32F1xx HAL and CMSIS driver files.

## How to Run
1. Open **PICSimLab**.
2. Select the **STM32F103C8T6 (Blue pill)** board from the board menu.
3. Go to `File` -> `Load Bin`.
4. Browse to the project's build directory (e.g., /Debug), select the `.bin` file, and click **Open**.

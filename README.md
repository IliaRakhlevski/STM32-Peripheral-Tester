# STM32 Peripheral Tester

[![CI](https://github.com/IliaRakhlevski/STM32-Peripheral-Tester/actions/workflows/ci.yml/badge.svg)](https://github.com/IliaRakhlevski/STM32-Peripheral-Tester/actions/workflows/ci.yml)

*Course project · Embedded Systems (ARM) · [Real Time College](https://rt-ed.co.il/) · 2026*

The project implements an automated hardware validation system for the STM32F756ZG Nucleo development board. A Linux UDP server generates test commands, sends them to the STM32 board over Ethernet, collects execution results, and displays real-time statistics.
The STM32 firmware executes independent peripheral tests for UART, SPI, I²C, ADC, and Timer modules under FreeRTOS. Multiple tests can run concurrently, demonstrating parallel peripheral verification using a client-server architecture.

---

## Technology Stack

### Programming Language
- C

### Hardware
- STM32 Nucleo-F756ZG

### Frameworks & Libraries
- STM32Cube HAL
- FreeRTOS
- lwIP

### Development Environment
- STM32CubeIDE
- STM32CubeMX
- Visual Studio Code

<br>

## Features

- Parallel execution of independent peripheral tests
- FreeRTOS-based firmware architecture
- UDP communication over Ethernet
- Interrupt (IT) and DMA operating modes
- Automatic PASS/FAIL verification
- Random test data generation
- CRC verification for large data packets
- Runtime execution statistics
- SQLite database for test result tracking

<br>

## Architecture

The system follows a client-server architecture: the Linux server generates UDP test commands, while the STM32 firmware dispatches them to independent peripheral test modules and sends the results back.

![Architecture](docs/images/architecture.png)

<br>

## Hardware Setup

The project was validated on an STM32 Nucleo-F756ZG development board. The peripherals are interconnected using jumper wires to enable UART, SPI, I²C, ADC, and timer self-tests.

![Hardware Setup](docs/images/running_system.jpg)

<br>

## Configuration

The firmware is configured at compile time. Hardware setup (pins, clocks, DMA streams, interrupts) is done in STM32CubeMX and generated into `Core/`, while all application code lives in `App/`, so regenerating the CubeMX code does not overwrite it.

### Operating Mode (IT / DMA)

The transfer mode of each communication peripheral is selected independently in `App/Inc/app_config.h`:

```c
#define APP_UART_TEST_MODE    APP_UART_TEST_MODE_IT
#define APP_SPI_TEST_MODE     APP_SPI_TEST_MODE_DMA
#define APP_I2C_TEST_MODE     APP_I2C_TEST_MODE_DMA
```

Changing a single line switches a peripheral between interrupt (`..._MODE_IT`) and DMA (`..._MODE_DMA`) mode. An invalid value stops the build with `#error`.

### Peripheral Instances

Each test module defines the hardware instances it uses at the top of its source file, so a test can be moved to another peripheral by changing one macro (after enabling that peripheral in CubeMX):

| Test | Macros | Default |
|------|--------|---------|
| UART | `APP_UART_TEST_A_UART`, `APP_UART_TEST_B_UART` | `huart4`, `huart5` |
| SPI | `APP_SPI_TEST_MASTER_SPI`, `APP_SPI_TEST_SLAVE_SPI` | `hspi1`, `hspi2` |
| I²C | `APP_I2C_TEST_MASTER_I2C`, `APP_I2C_TEST_SLAVE_I2C` | `hi2c1`, `hi2c2` |
| ADC | `APP_ADC_TEST_ADC`, `APP_ADC_TEST_DAC` | `hadc1`, `hdac` |
| Timer | `APP_TIMER_TEST_HW_TIMER` | `htim2` |

Test parameters such as timeouts, ADC tolerance and timer accuracy limits are defined as macros in the same files.

### Adding a Peripheral Test

All test modules follow the same structure: `init()` creates the module's queue and task, `send_command()` places a command in the queue, and the task runs the test and posts the result to the common response queue. To add a new test:

1. Create a module in `App/` following this structure.
2. Add a peripheral identifier to `app_protocol_peripheral_t` in `app_protocol.h`.
3. Add a `case` for it in the dispatcher (`app_dispatcher.c`).
4. Call the module's `init()` at startup in `freertos.c`.
5. On the server side, add the identifier to `STM32_Server/app_protocol.h`, its name to `app_protocol.c` and the peripheral list in `command_generator.c`.

The network layer, queues and response handling need no changes.

<br>

## Example Execution

The Linux server continuously generates test commands and sends them to the STM32 board. The firmware executes the requested peripheral tests and returns PASS/FAIL responses through UDP while printing diagnostic information to the serial console.

![Execution Start](docs/images/start_running.png)

The application prints a final execution summary including the total number of executed tests, passed tests, failed tests, pending responses, and the overall success rate.

![Execution Summary](docs/images/end_running_summary.png)

<br>

## Test Results Database

All executed tests are automatically stored in an SQLite database.

Each record contains:

- Test ID
- Peripheral under test
- Number of iterations
- Payload size
- Start timestamp
- Completion timestamp
- Test result (PASS / FAIL)

This allows:
- reviewing historical test results;
- filtering tests by peripheral;
- analyzing execution time;
- collecting long-term reliability statistics.

The SQLite database stores the following information for every executed test:

| Field | Description |
|-------|-------------|
| test_id | Unique test identifier |
| peripheral | Tested peripheral (UART, SPI, I²C, ADC, TIMER) |
| iterations | Number of iterations |
| payload_len | Payload size in bytes |
| sent_time | Command transmission timestamp |
| received_time | Response reception timestamp |
| result | PASS / FAIL |
| status | Response state (pending, received, failed) |

<br>

![SQLite Database](docs/images/results_database.png)

<br>

## Build

### STM32 Firmware

Open the `STM32PeripheralTester` project in **STM32CubeIDE**, select the desired build configuration (**Debug** or **Release**), then build, flash, and run the firmware.

### Linux Server

Build the Linux application:

```bash
cd STM32_Server
make
```

The executable `stm32_server` will be generated in the same directory.

Open the STM32 serial console:

```bash
sudo minicom -D /dev/ttyACM0 -b 115200
```

Run the server:

```bash
./stm32_server
```


## Author

Ilia Rakhlevski

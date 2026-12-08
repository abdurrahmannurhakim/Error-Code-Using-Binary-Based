# Error Code Using Binary-Based

A deterministic, memory-efficient **bitmask / binary-based error reporting framework** designed for resource-constrained embedded systems and industrial instrumentation. Instead of overwriting single scalar error codes, each individual fault condition is mapped to a dedicated bit position within an integer status word (`uint8_t`, `uint16_t`, or `uint32_t`), enabling simultaneous multi-fault tracking, fast bitwise evaluation, and compact telemetry transmission.

## Overview

In bare-metal firmware and industrial field devices (such as Modbus RTU slaves, HART transmitters, or sensor nodes), multiple hardware and protocol anomalies can occur concurrently. Traditional `enum`-based error codes only report the first or last triggered fault, masking underlying root causes. 

Using a **binary bitfield approach**, $N$ independent error states fit inside an $N$-bit register:
* **Concurrent Fault Visibility:** Multiple active errors coexist without overwriting one another.
* **O(1) Bitwise Operations:** Setting, clearing, and inspecting faults execute in a single CPU cycle using standard bitwise operators (`|`, `&`, `~`, `^`).
* **Compact Telemetry Payload:** Transmitting a single 16-bit or 32-bit register over UART, SPI, CAN, or Modbus carries the complete diagnostic state of the device.

## Bit Mapping Architecture

| Bit Position | Hex Mask | Binary Representation (`16-bit`) | Fault Identifier | Description |
| :---: | :---: | :---: | :--- | :--- |
| **Bit 0** | `0x0001` | `0000 0000 0000 0001` | `ERR_SENSOR_TIMEOUT` | Sensor communication or conversion timeout |
| **Bit 1** | `0x0002` | `0000 0000 0000 0010` | `ERR_ADC_OVERRANGE` | Input signal exceeds calibrated upper/lower bounds |
| **Bit 2** | `0x0004` | `0000 0000 0000 0100` | `ERR_EEPROM_CRC` | Non-volatile memory checksum / CRC verification failed |
| **Bit 3** | `0x0008` | `0000 0000 0000 1000` | `ERR_COMM_FRAME` | Bus framing, parity, or protocol validation error |
| **Bit 4** | `0x0010` | `0000 0000 0001 0000` | `ERR_SUPPLY_VOLTAGE` | Supply rail under-voltage or brown-out warning |
| **Bit 5..15** | `0x0020..0x8000` | `...` | `ERR_RESERVED_X` | Expandable application-specific fault flags |

> **Example Composite Fault:**  
> If both `ERR_SENSOR_TIMEOUT` (`0x0001`) and `ERR_EEPROM_CRC` (`0x0004`) are active simultaneously, the combined error register evaluates to **`0x0005`** (`0b0000_0000_0000_0101`).

## Core Bitwise Operations

```c
#include <stdint.h>
#include <stdbool.h>

/* Bitmask definitions */
#define ERR_NONE            (0x0000U)
#define ERR_SENSOR_TIMEOUT  (1U << 0)
#define ERR_ADC_OVERRANGE   (1U << 1)
#define ERR_EEPROM_CRC      (1U << 2)
#define ERR_COMM_FRAME      (1U << 3)

static volatile uint16_t g_error_flags = ERR_NONE;

/* Set a specific error flag */
static inline void error_set(uint16_t err_mask) {
    g_error_flags |= err_mask;
}

/* Clear a specific error flag */
static inline void error_clear(uint16_t err_mask) {
    g_error_flags &= (uint16_t)(~err_mask);
}

/* Check if a specific error flag is active */
static inline bool error_is_set(uint16_t err_mask) {
    return ((g_error_flags & err_mask) != 0U);
}

/* Clear all active error flags */
static inline void error_clear_all(void) {
    g_error_flags = ERR_NONE;
}

# STM32, Application MCU & TI BLE Selection Matrix

A practical engineering reference for comparing common microcontroller and Bluetooth Low Energy (BLE) families during new-product selection, cost-down reviews, or shortage substitution screening.

> **Engineering boundary**: Comparisons below summarize architectural trade-offs for initial screening only. Never treat any alternative or family migration as an automatic drop-in without verifying exact pinout, flash/RAM footprint, errata, clock tree, peripheral registers, and thermal/EMI limits against official manufacturer datasheets.

---

## 1. STM32 Core Family Comparison (`F030` vs `F103` vs `F411` vs `F407`)

| Attribute | STM32F030 | STM32F103 | STM32F411 | STM32F407 |
| :--- | :--- | :--- | :--- | :--- |
| **CPU Core** | Arm Cortex-M0 | Arm Cortex-M3 | Arm Cortex-M4 (with FPU & DSP) | Arm Cortex-M4 (with FPU & DSP) |
| **Max Clock** | Up to 48 MHz | Up to 72 MHz | Up to 100 MHz | Up to 168 MHz |
| **Hardware FPU** | No | No | Single-precision FPU | Single-precision FPU |
| **Typical Interfaces** | UART, SPI, I2C, basic timers, ADC | UART, SPI, I2C, USB FS / CAN (variant-dependent) | USB OTG FS, SPI/I2S, I2C, USART, SDIO (no Ethernet/CAN/FSMC) | Ethernet MAC, CAN, FSMC, USB OTG FS/HS, DCMI, DAC, rich timers |
| **Typical Use Case** | Cost-sensitive control, simple IO expansion, appliance sub-controllers | Legacy industrial modules, motor control, mainstream general embedded | Compact DSP/sensor fusion, audio/USB devices, tighter power budgets | Industrial gateways, PLC/control boards, multi-interface & FSMC displays |
| **Primary Migration Risk** | No FPU/USB/CAN; lower timer/ADC capability | Legacy peripheral library (SPL vs HAL); shared USB/CAN SRAM on F103C8/CB | Lacks CAN, Ethernet, DAC, and FSMC found on F407 | Higher BOM cost, power draw, and larger packages (LQFP64–176 / BGA) |

### Pairwise Comparison Deep-Dives
- Overview: [How to Choose STM32F103, STM32F030, STM32F407 and STM32F411](https://www.riseic.com/stm32-selection-guide)
- Entry vs mainstream: [STM32F103 vs STM32F030](https://www.riseic.com/stm32f103-vs-stm32f030) · [STM32F030 vs STM32F407](https://www.riseic.com/stm32f030-vs-stm32f407)
- Cortex-M3 to Cortex-M4 upgrades: [STM32F103 vs STM32F411](https://www.riseic.com/stm32f103-vs-stm32f411) · [STM32F103 vs STM32F407](https://www.riseic.com/stm32f103-vs-stm32f407)
- Within Cortex-M4 line: [STM32F407 vs STM32F411](https://www.riseic.com/stm32f407-vs-stm32f411)

---

## 2. Evaluating `STM32F103C8T6` Alternates & `GD32F103` Cross-References

When screening candidate substitutes for `STM32F103C8T6` (including `GD32F103` variants), run this validation gate before approving any production swap:

1. **Exact Package & Pin-Function Match**: Verify `LQFP48` vs `UFQFPN48` footprint, power/ground decoupling pins, `VBAT`, `BOOT0/1`, and oscillator load capacitance.
2. **Flash & Clock-Tree Timing**: Check flash wait states, PLL startup timing, and zero-wait execution differences—especially when migrating firmware compiled for ST flash timing onto GD32 silicon.
3. **Peripheral & Register Edge Cases**: Re-test USB/CAN coexistence, DMA channel behavior, ADC sampling accuracy, I2C errata workarounds, and brown-out/watchdog thresholds.
4. **Toolchain, Debug & Compliance**: Confirm SWD/JTAG programmer scripts, factory bootloader behavior, and whether EMC/CE/FCC/UL recertification is triggered by a silicon change.

- Detailed guides: [STM32F103 vs GD32F103 Review](https://www.riseic.com/stm32f103-vs-gd32f103) · [STM32F103C8T6 Alternatives Checklist](https://www.riseic.com/stm32f103c8t6-alternatives) · [Cross-Reference Methodology](https://www.riseic.com/cross-reference-methodology)

---

## 3. Application-Driven MCU Selection Checklists

| Application Track | Non-Negotiable Hardware Checks | Reference Guide |
| :--- | :--- | :--- |
| **Industrial Control** | Temperature grade (`-40°C to +85°C` vs `+105°C`), CAN/RS-485/Ethernet availability, hardware watchdog, PWM dead-time timers, long-term supply stability | [Industrial Control MCU Selection Guide](https://www.riseic.com/industrial-control-mcu-selection) |
| **HMI & Display Systems** | External memory interface (FSMC/FMC/OctoSPI), display controller (LTDC/MIPI/parallel RGB), internal SRAM framebuffer sizing, DMA2D/graphics acceleration | [HMI & Display MCU Selection Guide](https://www.riseic.com/hmi-display-mcu-selection) |
| **Low-Power IoT Nodes** | Sleep/Stop/Standby µA draw, wakeup latency, RTC & low-power UART/ADC retention, minimum operating voltage (1.8 V vs 3.3 V battery curve) | [Low-Power IoT MCU Selection Guide](https://www.riseic.com/low-power-iot-mcu-selection) |

---

## 4. TI BLE Selection: `CC2640R2F` vs `CC2541`

`CC2640R2F` and `CC2541` are **not pin-compatible and not firmware-compatible**. Treat them as distinct architectures:

| Dimension | TI `CC2541` (e.g., `CC2541F256RHAR`) | TI `CC2640R2F` (e.g., `CC2640R2FRHBR` / `RGZR`) |
| :--- | :--- | :--- |
| **Core Architecture** | Legacy 8051 core | Arm Cortex-M3 (app) + Cortex-M0 (RF core) |
| **Package Footprints** | 40-pin QFN (`RHA`, 6 × 6 mm) | 32-pin QFN (`RSM` 4×4 mm, `RHB` 5×5 mm) or 48-pin QFN (`RGZ` 7×7 mm) |
| **Toolchain & Stack** | Legacy 8051 BLE stack (IAR 8051) | TI SimpleLink SDK (CCS / IAR Arm) |
| **Sourcing & Lifecycle Note** | Primarily legacy maintenance builds; confirm suffix and reel format carefully | Verify exact package (`RSM`/`RHB`/`RGZ`) and RF matching network per package size |

- Full guides: [CC2640R2FRHBR vs CC2541F256RHAR BLE Selection Guide](https://www.riseic.com/ble-selection-guide) · [TI CC Ordering Code Guide](https://www.riseic.com/ti-cc-ordering-code-guide)

---

*Maintained by [RISEIC (Hong Kong Chenshengwei Electronics)](https://www.riseic.com) · [Browse All Sourcing & Selection Guides](https://www.riseic.com/guides)*

# High-Risk MCU, FPGA, Wireless & Discrete Ordering-Code Verification Notes

Many sourcing failures happen when a quote matches the base part family but misses a single suffix character. Below are practical checks for frequently sourced component families.

## 1. STMicroelectronics STM32 (Example: `STM32F103C8T6`)

| Segment | Example | Meaning | Sourcing Risk if Mismatched |
| :--- | :---: | :--- | :--- |
| Pin count | `C` | 48 pins | PCB footprint incompatible |
| Flash size | `8` | 64 KB Flash | Firmware binary overflow if smaller (`6` = 32 KB) |
| Package | `T` | LQFP | Cannot mount QFN (`U`) or BGA (`H`) on LQFP pads |
| Temp grade | `6` | -40°C to +85°C | Industrial/hot enclosures may require `7` (-40°C to +105°C) |
| Packing | `TR` | Tape & Reel | Omitted = Tray; verify SMT feeder compatibility |

- Reference: [STM32 Ordering Code Guide](https://www.riseic.com/stm32-ordering-code-guide) · [STM32 Selection Guide](https://www.riseic.com/stm32-selection-guide) · [STM32F103C8T6 Alternatives Checklist](https://www.riseic.com/stm32f103c8t6-alternatives)

## 2. Texas Instruments C2000 DSP (Example: `TMS320F28335PGFA`)

- **`PGF`**: 176-pin LQFP (24 × 24 mm, MSL-3). Do **not** confuse with `ZJZ` (176-ball nFBGA) or `PTP` (HLQFP).
- **`A`**: -40°C to +85°C industrial temperature grade (vs. `S`/`Q` extended/automotive grades).
- **Packing & MSL**: Verify JEDEC tray integrity, dry-pack seal, desiccant, and HIC card before reflow.
- Reference: [Buying the TMS320F28335PGFA for an Industrial Control Board](https://www.riseic.com/tms320f28335pgfa-sourcing-guide)

## 3. Texas Instruments CC Wireless / BLE (Examples: `CC2640R2FRHBR`, `CC2640R2FRGZR`, `CC2541F256RHAR`)

- **Package code determines both footprint and GPIO/RF layout**: `RSM` (4×4 mm 32-QFN), `RHB` (5×5 mm 32-QFN), `RGZ` (7×7 mm 48-QFN), and `RHA` (6×6 mm 40-QFN for CC2541) are **not interchangeable**.
- **Packing suffix**: Confirm trailing `R` (large Tape & Reel) vs. `T` (small Tape & Reel) to avoid SMT feeder or MOQ surprises.
- **RF/Antenna Note**: Switching package variants requires checking internal vs. external bias and single-ended vs. differential RF matching components.
- Reference: [TI CC Ordering Code Guide](https://www.riseic.com/ti-cc-ordering-code-guide) · [CC2640R2FRHBR vs CC2541F256RHAR BLE Selection Guide](https://www.riseic.com/ble-selection-guide)

## 4. Intel / Altera Arria 10 SoC (Example: `10AS016C3U19I2LG`)

- Confirm every field: device density (`016`), transceiver count/grade (`C3`), package (`U19` = 484-pin UBGA), temperature grade (`I` = industrial), speed grade (`2`), power option (`L`), and RoHS (`G`).
- A single speed-grade or power-suffix mismatch can fail timing closure or power-rail sequencing.
- Reference: [10AS016C3U19I2LG Ordering Code Verification Guide](https://www.riseic.com/10as016c3u19i2lg-arria10-soc-guide)

## 5. Altera Legacy MAX 7000B CPLD (Example: `EPM7032BLC44-5`)

- Distinguish `LC44` (44-pin PLCC), `TC44` (44-pin TQFP, commercial temp), `TI44` (44-pin TQFP, industrial temp), and `UC49` (49-pin UBGA).
- Verify speed grade (`-5`, `-7`, `-10`) and confirm devices are blank/unprogrammed unless explicitly specified otherwise.
- Reference: [EPM7032B CPLD Sourcing Guide](https://www.riseic.com/epm7032b-cpld-sourcing-guide)

## 6. Ultra-Small Discretes (Example: onsemi `BAS70SL`)

- Confirm exact `SOD-923F` footprint and diode orientation/polarity marking—standard `BAS70` variants exist in SOT-23, SOT-323, and SOD-323 with completely different footprints and dual-diode configurations (`-04`, `-05`, `-06`).
- Reference: [BAS70SL SOD-923F Verification Guide](https://www.riseic.com/bas70sl-sod923f-verification-guide)

---

*Always confirm final ordering suffixes against the current manufacturer datasheet before PO release. Maintained by [RISEIC (Hong Kong Chenshengwei Electronics)](https://www.riseic.com).*

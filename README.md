# Electronic Component Sourcing & Verification Checklists

Open-source, datasheet-grounded checklists, MCU/BLE selection matrices, ordering-code verification notes, and RFQ templates for hardware engineers, OEM buyers, and EMS procurement teams working across Europe, North America, the Middle East, and Asia.

Maintained by **[RISEIC (Hong Kong Chenshengwei Electronics Co., Limited)](https://www.riseic.com)** — an independent, non-franchised electronic components distributor headquartered in Mong Kok, Kowloon, Hong Kong (HK BR No. 81186895).

---

## What's Inside

| File | Purpose | Best Used When |
| :--- | :--- | :--- |
| [`bom-rfq-checklist.md`](./bom-rfq-checklist.md) | Pre-submission BOM & RFQ checklist covering MPN completeness, MSL/packaging, and international export/customs fields | Preparing a multi-line BOM for authorized or independent distributor quoting |
| [`stm32-and-mcu-selection-matrix.md`](./stm32-and-mcu-selection-matrix.md) | Engineering comparison matrix for STM32F030/F103/F407/F411, STM32 vs GD32 risk boundaries, application-driven MCU selection, and TI BLE (CC2640R2F vs CC2541) | Selecting a new MCU, qualifying a shortage alternate, or migrating legacy boards |
| [`mcu-fpga-suffix-decoder.md`](./mcu-fpga-suffix-decoder.md) | Ordering-code suffix verification notes for STM32, TI C2000 & CC wireless, Intel/Altera Arria 10 & MAX 7000B CPLD, and ultra-small discretes (BAS70SL) | Catching package, speed-grade, temperature, or reel-packing mismatches before PO release |
| [`counterfeit-inspection-matrix.md`](./counterfeit-inspection-matrix.md) | Risk-based inspection matrix: what visual, acetone, X-ray, XRF, curve tracing, functional sampling, and decapsulation can and cannot establish | Defining lot-specific test plans for open-market or EOL/obsolete purchases |
| [`obsolete-eol-decision-tree.md`](./obsolete-eol-decision-tree.md) | Step-by-step workflow for NRND, EOL, LTB, open-market sourcing, and board redesign decisions | Responding to a manufacturer PCN/PDN or sudden allocation |
| [`templates/bom-submission-template.csv`](./templates/bom-submission-template.csv) | Clean CSV BOM template ready for EMS & independent distributor quoting | Standardizing internal BOM exports (prevents Excel MPN truncation) |
| [`templates/rfq-inspection-spec-template.md`](./templates/rfq-inspection-spec-template.md) | Copy-and-paste English RFQ & lot-acceptance specification template (Email / WhatsApp ready) | Requesting written lot terms, MSL verification, and inspection scope from suppliers |

---

## Quick Decision Map (Symptom → Tool → Full Guide)

| Procurement / Engineering Problem | Start With File | Full Source-Backed Guide |
| :--- | :--- | :--- |
| Suppliers return wrong packages or slow quotes | [`bom-rfq-checklist.md`](./bom-rfq-checklist.md) | [BOM Sourcing Guide](https://www.riseic.com/bom-sourcing-guide) · [BOM Quote Checklist](https://www.riseic.com/bom-quote-checklist) |
| Critical part marked NRND / EOL / Obsolete | [`obsolete-eol-decision-tree.md`](./obsolete-eol-decision-tree.md) | [Obsolete Components Guide](https://www.riseic.com/obsolete-components) |
| Evaluating an independent-market lot for counterfeit risk | [`counterfeit-inspection-matrix.md`](./counterfeit-inspection-matrix.md) | [Counterfeit Detection Guide](https://www.riseic.com/counterfeit-detection) |
| Screening a cross-reference / alternate candidate | [`stm32-and-mcu-selection-matrix.md`](./stm32-and-mcu-selection-matrix.md) | [Cross-Reference Methodology](https://www.riseic.com/cross-reference-methodology) |
| Decoding exact MCU / FPGA / CPLD / DSP / BLE suffixes | [`mcu-fpga-suffix-decoder.md`](./mcu-fpga-suffix-decoder.md) | [STM32](https://www.riseic.com/stm32-ordering-code-guide) · [TI CC](https://www.riseic.com/ti-cc-ordering-code-guide) · [Arria 10](https://www.riseic.com/10as016c3u19i2lg-arria10-soc-guide) · [EPM7032B](https://www.riseic.com/epm7032b-cpld-sourcing-guide) · [TMS320F28335](https://www.riseic.com/tms320f28335pgfa-sourcing-guide) |

---

## Complete Source-Backed Guide Library

For full datasheet-referenced breakdowns, review dates, and primary manufacturer citations, browse the **[RISEIC Component Procurement & Selection Guides Hub](https://www.riseic.com/guides)**:

### 1. BOM Procurement, Obsolescence & Counterfeit Risk Control
- [BOM Sourcing and Risk Management Guide](https://www.riseic.com/bom-sourcing-guide)
- [BOM Quote Preparation Checklist](https://www.riseic.com/bom-quote-checklist)
- [Obsolete Electronic Components: A Risk-Based Sourcing Guide](https://www.riseic.com/obsolete-components)
- [Counterfeit Electronic Components Detection Guide](https://www.riseic.com/counterfeit-detection)
- [Electronic Component Cross-Reference Methodology](https://www.riseic.com/cross-reference-methodology)
- [Content, Sources & Corrections Policy](https://www.riseic.com/content-policy)

### 2. MCU, STM32 & BLE Architecture Selection & Comparisons
- [How to Choose STM32F103, STM32F030, STM32F407 and STM32F411](https://www.riseic.com/stm32-selection-guide)
- [STM32 Ordering Code Guide](https://www.riseic.com/stm32-ordering-code-guide)
- [STM32F103C8T6 Alternatives: Engineering Validation Checklist](https://www.riseic.com/stm32f103c8t6-alternatives)
- [STM32F103 vs STM32F030 Comparison Guide](https://www.riseic.com/stm32f103-vs-stm32f030)
- [STM32F103 vs STM32F407 Comparison Guide](https://www.riseic.com/stm32f103-vs-stm32f407)
- [STM32F103 vs STM32F411 Comparison Guide](https://www.riseic.com/stm32f103-vs-stm32f411)
- [STM32F030 vs STM32F407 Comparison Guide](https://www.riseic.com/stm32f030-vs-stm32f407)
- [STM32F407 vs STM32F411 Comparison Guide](https://www.riseic.com/stm32f407-vs-stm32f411)
- [STM32F103 vs GD32F103 Risk & Migration Review](https://www.riseic.com/stm32f103-vs-gd32f103)
- [Industrial Control MCU Selection Guide](https://www.riseic.com/industrial-control-mcu-selection)
- [HMI & Display MCU Selection Guide](https://www.riseic.com/hmi-display-mcu-selection)
- [Low-Power IoT MCU Selection Guide](https://www.riseic.com/low-power-iot-mcu-selection)
- [CC2640R2FRHBR vs CC2541F256RHAR BLE Selection Guide](https://www.riseic.com/ble-selection-guide)
- [TI CC Wireless Ordering Code Guide](https://www.riseic.com/ti-cc-ordering-code-guide)

### 3. High-Value FPGA, CPLD, DSP & Discrete Verification Guides
- [Intel / Altera Arria 10 SoC `10AS016C3U19I2LG` Verification Guide](https://www.riseic.com/10as016c3u19i2lg-arria10-soc-guide)
- [Altera MAX 7000B `EPM7032B` CPLD Sourcing Guide](https://www.riseic.com/epm7032b-cpld-sourcing-guide)
- [TI C2000 `TMS320F28335PGFA` Industrial DSP Sourcing Guide](https://www.riseic.com/tms320f28335pgfa-sourcing-guide)
- [onsemi `BAS70SL` SOD-923F Discrete Verification Guide](https://www.riseic.com/bas70sl-sod923f-verification-guide)

---

## Evidence & Engineering Boundaries

- **Manufacturer documentation is authoritative**: Always verify final electrical limits, pinouts, errata, and lifecycle status against the official manufacturer datasheet and PCN/PDN.
- **Cross-references are candidates, not automatic drop-ins**: Same package and family name do not establish compatibility without electrical, timing, firmware, and thermal validation.
- **Inspection reduces risk; it is not a universal guarantee**: Sampling plans, reference units, and acceptance criteria must be agreed per lot before order placement.
- **Commercial terms are confirmed per order**: Availability, quantity, pricing, lead time, and inspection scope are confirmed only in a written quotation for a specific requirement.

---

## Contact, BOM Review & Factual Corrections

- **Organization**: RISEIC — Hong Kong Chenshengwei Electronics Co., Limited (HK BR No. 81186895)
- **Office**: Unit 1618A, 16/F, Pioneer Centre, 750 Nathan Road, Mong Kok, Kowloon, Hong Kong
- **Website**: [https://www.riseic.com](https://www.riseic.com) · [BOM Sourcing Desk](https://www.riseic.com/bom) · [Traceable Inspection](https://www.riseic.com/quality)
- **Email**: [Echan@riseic.com](mailto:Echan@riseic.com) · **WhatsApp / Phone**: +852 9814 9072

Released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license. Attribution to RISEIC with a link to the relevant guide is welcome. Found an error or want to suggest an ordering-code pitfall? Open a GitHub Issue or email us.

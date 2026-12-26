# Electronic Component Sourcing & Verification Checklists

Open-source, datasheet-grounded checklists and templates for hardware engineers, OEM buyers, and EMS procurement teams working with bills of materials (BOMs), obsolete/EOL semiconductors, ordering-code suffixes, and open-market component verification.

Maintained by **[RISEIC (Hong Kong Chenshengwei Electronics Co., Limited)](https://www.riseic.com)** — an independent, non-franchised electronic components distributor headquartered in Mong Kok, Kowloon, Hong Kong (HK BR No. 81186895).

## What's Inside

| File | Purpose |
| :--- | :--- |
| [`bom-rfq-checklist.md`](./bom-rfq-checklist.md) | Pre-submission BOM & RFQ checklist to eliminate suffix ambiguity and avoid quote delays |
| [`mcu-fpga-suffix-decoder.md`](./mcu-fpga-suffix-decoder.md) | Practical ordering-code verification notes for STM32, TI C2000/CC, Intel Arria 10, Altera MAX, and discrete diodes |
| [`counterfeit-inspection-matrix.md`](./counterfeit-inspection-matrix.md) | Risk-based inspection matrix: what visual, X-ray, XRF, curve tracing, functional test, and decap can and cannot establish |
| [`obsolete-eol-decision-tree.md`](./obsolete-eol-decision-tree.md) | Step-by-step workflow for NRND, EOL, LTB, open-market sourcing, and redesign decisions |
| [`templates/bom-submission-template.csv`](./templates/bom-submission-template.csv) | Clean CSV BOM template ready for EMS & independent distributor quoting |

## Evidence & Engineering Boundaries

- **Manufacturer documentation is authoritative**: Always verify final electrical limits, pinouts, errata, and lifecycle status against the official manufacturer datasheet and PCN/PDN.
- **Cross-references are candidates, not automatic drop-ins**: Same package and family name do not establish compatibility without electrical, timing, firmware, and thermal validation.
- **Inspection reduces risk; it is not a universal guarantee**: Sampling plans, reference units, and acceptance criteria must be agreed per lot before order placement.

## Full Source-Backed Guides

For expanded technical guides with primary manufacturer citations, visit the [RISEIC Procurement & Selection Library](https://www.riseic.com/guides):

- [BOM Sourcing and Risk Management Guide](https://www.riseic.com/bom-sourcing-guide)
- [Obsolete Electronic Components: A Risk-Based Sourcing Guide](https://www.riseic.com/obsolete-components)
- [Counterfeit Electronic Components Detection Guide](https://www.riseic.com/counterfeit-detection)
- [Electronic Component Cross-Reference Methodology](https://www.riseic.com/cross-reference-methodology)
- [Content, Sources & Corrections Policy](https://www.riseic.com/content-policy)

## Contact & Corrections

- **Organization**: RISEIC — Hong Kong Chenshengwei Electronics Co., Limited (HK BR No. 81186895)
- **Office**: Unit 1618A, 16/F, Pioneer Centre, 750 Nathan Road, Mong Kok, Kowloon, Hong Kong
- **Website**: https://www.riseic.com
- **Email**: [Echan@riseic.com](mailto:Echan@riseic.com) · **WhatsApp / Phone**: +852 9814 9072

Released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license. Found an error or want to suggest an ordering-code pitfall? Open a GitHub Issue or email us.

# BOM & RFQ Preparation Checklist

Incomplete part numbers are the #1 cause of mismatched quotes, wrong packages on the SMT line, and delayed builds. Use this checklist before sending a BOM to authorized or independent distributors.

## 1. Mandatory Per-Line Fields

- [ ] **Complete Manufacturer Part Number (MPN)** — include density, package, temperature grade, speed grade, and packing suffix (e.g., `TMS320F28335PGFA`, not `TMS320F28335`).
- [ ] **Manufacturer Name** — avoids ambiguity on generic logic/discrete codes (e.g., `BAS70`, `LM358`, `74HC595`).
- [ ] **Exact Target Quantity** — separate prototype/evaluation samples from pilot or mass-production volume.
- [ ] **Required Delivery Date & Destination Country** — clarifies export documentation, customs requirements, and carrier options (especially for EU, North America, and Middle East shipments).

## 2. High-Value Risk Controls (Strongly Recommended)

- [ ] **Approved Alternates / AVL Column** — mark whether alternates are allowed, engineering-review-only, or strictly disallowed (single-source).
- [ ] **Packaging Format** — Tape & Reel (full reel vs. cut tape), JEDEC Tray, or Tube (critical for pick-and-place feeders and MSL handling).
- [ ] **Date-Code & MSL Constraints** — specify maximum acceptable date code or bake/dry-pack requirements for MSL-3+ QFPs and BGAs.
- [ ] **Compliance & Customs Docs** — note RoHS/REACH declarations, Country of Origin (CoO), or commercial invoice formatting required by your import broker.
- [ ] **Target Price (optional)** — flags unrealistic spot-market outliers early.
- [ ] **Verification Scope** — specify whether baseline visual/lot checks suffice or whether high-risk lines require X-ray, XRF, curve tracing, or third-party lab testing.

## 3. Common BOM Pitfalls to Catch Before Quoting

1. **Truncated Excel leading zeros or scientific notation** (e.g., `05-25699-00` or `1E05` corrupted by Excel auto-formatting). Store MPN columns as **Text**.
2. **Mixing RoHS (Pb-free) and non-RoHS suffixes** on legacy parts.
3. **Treating catalog quantities as confirmed stock** — always require written confirmation of availability, lot condition, lead time, and validity window before issuing a PO.

---

*Full guides: [RISEIC BOM Sourcing and Risk Management Guide](https://www.riseic.com/bom-sourcing-guide) · [BOM Quote Checklist](https://www.riseic.com/bom-quote-checklist) · [Upload a BOM for manual review](https://www.riseic.com/bom)*

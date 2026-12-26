# Risk-Based Counterfeit Electronic Component Inspection Matrix

No single inspection method proves every characteristic of every unit in a lot. Effective verification matches inspection depth to **component value, source traceability, lifecycle status, and application criticality**.

| Verification Stage | What It Can Support | What It Cannot Prove Alone | Typical Trigger |
| :--- | :--- | :--- | :--- |
| **1. Documentation & Provenance Review** | Chain-of-custody clarity, manufacturer PCN/PDN alignment, date-code plausibility | Physical authenticity of parts inside the package | Mandatory baseline for every order |
| **2. Visual, Marking & Packaging Inspection** | Label consistency, MSL/dry-pack condition, resurfacing/blacktopping signs, pin coplanarity, uniform laser/ink marking | Internal silicon die identity or electrical parameters | Standard baseline for all independent-market lots |
| **3. Acetone / Solvent Resistance Test** | Detects remarked ink or overcoat layers on plastic packages | Laser-remarked counterfeits or pulled genuine parts with intact original markings | Suspected remarking on high-risk ICs |
| **4. X-Ray (Radiography)** | Die presence, die size/orientation, lead-frame and bond-wire consistency across samples or vs. known-good reference | Full electrical functionality, firmware integrity, or provenance | High-value FPGAs, MCUs, power ICs, obsolete parts |
| **5. XRF (Lead Finish / RoHS Material Check)** | Verifies solder-finish elemental composition (Sn/Pb vs. RoHS Pb-free) | Die authenticity or electrical performance | RoHS/automotive/aerospace compliance or suspected re-tinning |
| **6. Curve Tracing / Electrical & Functional Sampling** | Pin-level I-V characteristics, DC leakage, or functional pass/fail on sampled units | Guarantee for unsampled units or full datasheet AC/temp-corner limits | High-risk open-market lots, mission-critical industrial/medical boards |
| **7. Decapsulation (Destructive Die Analysis)** | Internal die geometry, manufacturer die markings, wire-bond quality on destroyed sample | Condition of remaining unsampled units in mixed lots | Severe risk lots or dispute investigation |

## Key Purchasing Controls

1. Define the **exact test methods, sample size, reference standard, and acceptance/rejection criteria** in writing before placing a PO.
2. Require **lot-tied photographic and laboratory records**—never rely on generic site-wide quality badges.
3. For critical builds, specify independent third-party laboratory testing (e.g., AS6171 / IDEA-STD-1010 aligned test plans).

---

*Full methodology: [RISEIC Counterfeit Detection Guide](https://www.riseic.com/counterfeit-detection) · [Traceable Inspection Workflow](https://www.riseic.com/quality)*

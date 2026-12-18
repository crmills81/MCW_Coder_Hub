---
tags:
  - irf-pai
  - inpatient-rehabilitation
  - pmr-coding
  - cms
  - fy2027
  - fy2026
  - case-mix-group
  - 60-percent-rule
aliases:
  - IRF-PAI v4.4
  - IRF-PAI Manual v4.4
  - IRF-PAI v4.2
  - Inpatient Rehab Assessment Instrument
  - IRF PPS Coding Manual
  - IRF-PAI Manual Version 4.4
created: 2025-01-20
updated: 2026-12-17
source: https://www.cms.gov/medicare/quality/inpatient-rehabilitation-facility/irf-pai-and-irf-qrp-manual
version: "4.4 (effective 10/1/2026 for FY 2027)"
effective_date: 2026-10-01
expiration_date: 2027-09-30
applicable_to: All IRF patients regardless of payer
---

# IRF-PAI Manual Version 4.4 — FY 2027
*Inpatient Rehabilitation Facility Patient Assessment Instrument*

> [!INFO] Document Scope & Regulatory Versioning
> The IRF-PAI is the federally mandated assessment instrument used to collect clinical, demographic, and functional data for **quality measure calculation** under the IRF Quality Reporting Program (QRP) and **payment determination** under the IRF Prospective Payment System (PPS).
> **Regulatory Milestone**: CMS finalized **IRF-PAI Version 4.4** under the FY 2027 IRF Prospective Payment System Final Rule (CMS-1809-F). Version 4.4 is **effective October 1, 2026** for all patient admissions and discharges occurring in **FY 2027** (October 1, 2026 – September 30, 2027).
> *Note on Version Numbering*: CMS did **not** publish a Version 4.3; the manual transitioned directly from Version 4.2 (and its 1/1/2026 errata) to **Version 4.4**.

---

## 🚀 Key Transitions: Version 4.2 → Version 4.4 Summary

The table below summarizes the key item-level modifications between IRF-PAI v4.2 and v4.4 effective October 1, 2026:

| Item / Field | v4.2 Status | v4.4 Status / Action | Operational Impact & Rationale |
| :--- | :--- | :--- | :--- |
| **Item 8** *(Gender)* | Collected at admission | **Replaced by Item A0810 (Sex)** | Standardized across PAC settings (`1 = Male`, `2 = Female`). Aligns with Post-Acute Care SPADEs. |
| **Item 14** *(Admission Class)* | Collected at admission | **Deleted / Retired** | Item 14 is permanently removed from the assessment instrument to reduce administrative burden. |
| **Item A1250** *(Transportation)* | Admission & discharge | **Replaced by Item A1255** | Converted to an **Admission-only** item; restructured to capture lack of transportation keeping patient from care. |
| **Section R** *(SDOH Items)* | Mandatory collection | **Items R0310, R0320A/B, R0330 Phased Out** | Collection of Living Situation (`R0310`), Food (`R0320A/B`), and Utilities (`R0330`) is discontinued for admissions on or after 10/1/2026. |
| **Items J1750, J1800, J1900** | Errata effective 1/1/2026 | **Permanently Codified in v4.4** | Formal incorporation of the broadened "Major Injury" threshold (fractures, joint dislocations, intracranial injury) for Falls with Major Injury measure. |
| **COVID-19 HCP Measure** | Removed FY 2026 | **Confirmed Phased Out** | Healthcare Personnel COVID-19 vaccination reporting remains retired from IRF QRP. |

---

## 🔑 Core Framework: Dual Payment/Reporting Systems

### IRF PPS vs. IRF QRP: Two Parallel Tracks
```markdown
┌────────────────────────────────────────────────────────┐
│        IRF PROSPECTIVE PAYMENT SYSTEM (PPS)            │
├────────────────────────────────────────────────────────┤
│ • Determines CMG (Case-Mix Group) payment tier         │
│ • Key Calculation Drivers:                             │
│   - Section GG Functional Abilities (Self-care/Mobility)│
│   - Section I Active Diagnoses (First 10 Comorbidities)│
│   - Age, Impairment Group Code (IGC), Cognitive Score  │
│ • Base Rate FY 2027: Updates base rate from FY26       │
│   ($19,371) per CMS-1809-F market basket adjustments   │
│ • Formula: Payment = Base Rate × CMG Weight × Wage/Tier│
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│         IRF QUALITY REPORTING PROGRAM (QRP)            │
├────────────────────────────────────────────────────────┤
│ • Core Quality Measures: Pressure injury, falls with   │
│   major injury, functional change/discharge score      │
│ • Data Submission Engines: iQIES and CDC NHSN          │
│ • Mandatory Completeness Thresholds:                   │
│   - 95% threshold on IRF-PAI quality items             │
│   - 100% threshold on NHSN infection reporting         │
│ • Non-Compliance Penalty: 2% reduction to Annual       │
│   Increase Factor (AIF) conversion rate                │
└────────────────────────────────────────────────────────┘
```

> [!WARNING] Critical Comorbidity Sequencing Rule
> **IRF-PAI comorbidity sequencing diverges sharply from acute care MS-DRG logic**. Under IRF PPS regulations (42 CFR § 412.620), only comorbid conditions sequenced in the **first 10 positions** of Item I (*Active Diagnoses*) are processed by the CMS Grouper to assign the CMG payment tier (Tier 1, Tier 2, or Tier 3). Any tier-qualifying condition sequenced in position 11 or higher generates **$0** in payment adjustment.

---

## 📋 IRF-PAI v4.4 Section Overview

| Section | Title | Primary Coding Focus | Operational / CC Relevance |
| :---: | :--- | :--- | :--- |
| **A** | **Administrative Information** | Demographics, payer, **new Item A0810 (Sex)**, **new Item A1255 (Transportation)** | Governs data completeness and patient identification; Item 14 removed. |
| **B** | Hearing, Speech, Vision | Sensory deficits impacting rehabilitation therapy | Documents communication barriers; supports cognitive and functional scoring. |
| **C** | Cognitive Patterns | BIMS (Brief Interview for Mental Status), delirium signs | Cognitive impairment alters CMG assignment and rehab length-of-stay expectations. |
| **D** | Mood | PHQ-2 to 9 screening, social isolation indicators | Mood disorders document psychiatric complexity and therapy participation barriers. |
| **GG** | **Functional Abilities & Goals** | Baseline and discharge scoring for self-care & mobility | **PRIMARY DRIVER OF CMG ASSIGNMENT**. Scored 01–06 (plus activity not attempted codes). |
| **H** | Bladder and Bowel | Continence status and bowel/bladder management devices | Neurogenic bladder/bowel dysfunction qualifies for comorbid tier adjustments. |
| **I** | **Active Diagnoses** | **Etiologic diagnoses and active comorbidities (ICD-10-CM)** | **PRIMARY DRIVER OF TIER ASSIGNMENT**. Strictly limited to first 10 secondary positions. |
| **J** | **Health Conditions** | Pain assessment, falls history, **falls with injury (J1750–J1900)** | Captures falls with major injury for IRF QRP quality metrics; post-operative status. |
| **K** | Swallowing/Nutritional Status | Swallowing disorders, parenteral/enteral feeding, diet | Severe malnutrition ([[E43]]) qualifies as a high-impact Tier 1 comorbidity. |
| **M** | Skin Conditions | Pressure injury staging, unstageable lesions, deep tissue injury | Stage 3, Stage 4, and unstageable pressure injuries trigger quality penalties & CC status. |
| **N** | Medications | High-risk medications (anticoagulants, antiplatelets, insulin) | Documents medical complexity and drug safety monitoring. |
| **O** | Special Treatments & Procedures | Dialysis, mechanical ventilation, IV medications, oxygen | Triggers medical complexity adjustments; ESRD dialysis qualifies for Tier 1. |
| **Z** | Assessment Administration | Clinician attestation, certification signatures, dates | Mandatory legal compliance; submission invalid without valid clinician signatures. |

---

## 🎯 Section I: Active Diagnoses & Comorbidity Tier Rules

### Purpose & Clinical Intent
Section I identifies diagnoses that:
1. Are **active** during the patient's IRF stay (evaluated, monitored, treated, or managed by the clinical team), and
2. Directly influence the patient's functional recovery or increase the risk for pressure injury development.

### CMG Comorbidity Tier Payment Mechanism
```mermaid
graph TD
    A[Item I: Active Diagnoses] --> B{Documented & Active<br/>in IRF Record?}
    B -->|No| C[Exclude from IRF-PAI]
    B -->|Yes| D{Matches CMS IRF<br/>Comorbidity Table?}
    D -->|No| E[Non-Tier Comorbidity: $0 Impact]
    D -->|Yes| F{Sequenced in Positions<br/>1 through 10 of Item I?}
    F -->|No: Position 11+| G[Lost Adjustment: $0 Impact]
    F -->|Yes: Positions 1-10| H{Highest Tier Assigned}
    H -->|Tier 1| I[Tier 1: Highest Payment Adjustment]
    H -->|Tier 2| J[Tier 2: Intermediate Payment Adjustment]
    H -->|Tier 3| K[Tier 3: Standard Comorbidity Adjustment]
```

### Comorbidity Tiers Reference
CMS establishes relative payment tier multipliers that adjust the base CMG rate. The highest tier present among the first 10 qualifying diagnoses determines the encounter's tier assignment:

| Tier | Clinical Rationale & Examples | Representative ICD-10-CM Codes | Directional Payment Uplift |
| :---: | :--- | :--- | :--- |
| **Tier 1** *(Highest)* | • End-Stage Renal Disease on chronic hemodialysis<br>• Severe protein-calorie malnutrition<br>• Metastatic bone/visceral malignancy<br>• Severe COPD with chronic hypercapnic respiratory failure | [[N18.6]], [[E43]], [[C79.51]], [[J44.1]] + [[J96.10]] | +$2,500 to $4,200+ |
| **Tier 2** *(Moderate)* | • Parkinson disease with systemic complications<br>• Severe recurrent major depressive disorder<br>• Rheumatoid arthritis with systemic/organ involvement<br>• Chronic osteomyelitis | [[G20]], [[F33.2]], [[M05.9]], [[M86.172]] | +$1,200 to $2,500 |
| **Tier 3** *(Standard)* | • Hypertensive heart & chronic kidney disease (Stage 1–4)<br>• Type 2 diabetes with diabetic peripheral angiopathy/neuropathy<br>• Osteoporosis with current pathological fracture | [[I13.9]], [[E11.40]], [[E11.52]], [[M80.08XA]] | +$450 to $1,200 |

> [!TIP] Comorbidity Optimization Strategy
> Because only **one tier adjustment** is applied per case (taking the highest qualifying tier) and only the **first 10 secondary diagnosis slots** count, always sequence:
> 1. Any confirmed **Tier 1** conditions first.
> 2. Any confirmed **Tier 2** conditions second.
> 3. Any confirmed **Tier 3** conditions third.
> 4. Non-tier clinical conditions and historical secondary diagnoses last.
> Cross-reference with [[Complications and Comorbidities]] for FY 2027 code updates.

---

## ⚙️ The 60% Rule & Presumptive Compliance

### Statutory Mandate (42 CFR § 412.29)
To maintain status and receive payment under the IRF Prospective Payment System, at least **60%** of an IRF’s total inpatient patient census (across all payers) must carry a principal diagnosis or secondary comorbidity matching one of **13 CMS-specified condition categories**:

1. Stroke ([[I69.351]], [[I69.151]])
2. Spinal cord injury ([[G82.50]], [[G83.4]])
3. Congenital deformity
4. Amputation ([[Z89.512]])
5. Major multiple trauma
6. Fracture of femur / hip ([[M84.451A]])
7. Brain injury (TBI / non-traumatic)
8. Neurological disorders (Multiple Sclerosis [[G35.D]], Parkinson disease [[G20]], ALS, motor neuron disease)
9. Burns
10. Active polyarticular rheumatoid arthritis, systemic vasculitis, or scleroderma (meeting functional severity criteria)
11. Severe advanced osteoarthritis involving ≥2 major weight-bearing joints
12. Systemic vasculitides with joint inflammation
13. Severe knee or hip joint replacement (bilateral, BMI ≥ 50, or age ≥ 85)

### Compliance Verification Methodologies

| Method | Mechanism | Data Pipeline | Audit Threshold |
| :--- | :--- | :--- | :--- |
| **Presumptive Methodology** | Automated software screen of ICD-10-CM codes reported on the IRF-PAI (Item I) and UB-04 claim. | Electronic claim and IRF-PAI data via iQIES | If ≥ 60.0% of cases qualify automatically, facility passes presumptive review. |
| **Medical Review Methodology** | Detailed medical chart review conducted by Medicare Administrative Contractors (MACs) for facilities falling under 60% presumptively. | Complete multidisciplinary clinical record, therapy notes, H&P | Focuses on whether documentation demonstrates requirement for intensive, multidisciplinary rehabilitation services. |

---

## 📅 Assessment & Submission Timelines (v4.4)

### Admission Assessment Schedule
- **Assessment Reference Date (ARD - Item 13):** Must be set on **Day 3** of the IRF stay (counting admission day as Day 1). For stays lasting fewer than 3 calendar days, the ARD is the day of discharge.
- **Section GG Baseline Performance Window:** Days 1, 2, and 3 of the stay. Evaluates usual functional performance prior to intervention.
- **IRF-PAI Completion Deadline:** By calendar **Day 4** of the stay.
- **Data Encoding Deadline:** By calendar **Day 10** of the stay.
- **Data Transmission:** Transmitted electronically via iQIES in tandem with discharge assessment data.

### Discharge Assessment Schedule
- **Discharge Assessment Reference Date:** The calendar day the patient is discharged from the IRF.
- **Discharge Completion Deadline:** Discharge Date + **4 calendar days** (e.g., discharge on October 10 → completed by October 14).
- **Discharge Encoding Deadline:** Discharge Date + **10 calendar days** (e.g., discharge on October 10 → encoded by October 20).
- **Data Transmission Deadline:** Discharge Date + **16 calendar days** (e.g., discharge on October 10 → transmitted via iQIES by October 26).
- **Statutory Late Penalty Threshold:** Discharge Date + **27 calendar days**. Submission on Day 28 or later triggers mandatory late submission penalties.

### Interrupted Stay Policy
- **Definition:** An interrupted stay occurs when an IRF patient is discharged from the IRF to an acute care hospital, SNF, or home and returns to the **same IRF within 3 consecutive calendar days** (prior to midnight of the third day).
- **IRF-PAI Action:** 
  - Stays of ≤ 3 days away: Treated as a **single continuing episode**. No discharge IRF-PAI is completed for the departure; no new admission IRF-PAI is completed on return.
  - Stays of > 3 days away: Requires completion of a formal **Discharge IRF-PAI** for the initial stay and a brand new **Admission IRF-PAI** upon re-admission.

---

## 🔍 High-Yield Clinical Scenarios (v4.4 Application)

### Scenario 1: Post-Ischemic Stroke with Multidisciplinary Comorbidities
```markdown
Clinical Summary:
A 74-year-old female admitted for comprehensive inpatient rehabilitation 5 days post-acute 
left MCA ischemic cerebral infarction.
Documented Active Conditions:
• Right dominant hemiplegia / hemiparesis (I69.351) — Principal rehabilitation impairment
• Expressive aphasia (I69.320) — Active therapy target
• Severe protein-calorie malnutrition (E43) — Provider documentation confirms BMI 16.8, severe loss
• Chronic Kidney Disease, Stage 4 (N18.4) with Hypertensive CKD (I12.9) — Tier 3 comorbidity
• History of transient ischemic attack 4 years ago (Z86.73) — Historical, inactive

v4.4 Operational Actions:
1. Record Item A0810 (Sex) = 2 (Female). Do not attempt to code retired Item 8.
2. Confirm Item 14 is absent from instrument.
3. Complete Item A1255 (Transportation) on admission.
4. Item I Sequencing Strategy:
   - Position 1: I69.351 (Etiologic impairment diagnosis — driving RIC 01 Stroke)
   - Position 2: E43 (Tier 1 comorbidity — guarantees encounter receives Tier 1 CMG uplift)
   - Position 3: I69.320 (Secondary stroke deficit supporting speech-language pathology)
   - Position 4: I12.9 + N18.4 (Tier 3 comorbidity — secondary backup)
   - Do NOT sequence Z86.73 in the first 10 positions (historical condition with $0 tier value).

Outcome: Highest tier (Tier 1) assigned, driving maximum CMG reimbursement.
```

### Scenario 2: Spinal Cord Injury with Major Inpatient Fall
```markdown
Clinical Summary:
A 58-year-old male with complete T8 paraplegia (G82.20) admitted for mobility and self-care training.
Course of Stay:
• Developed Stage 3 ischial pressure injury on Day 8 (L89.313, POA = N).
• Unassisted wheelchair transfer attempt on Day 14 resulted in fall with displaced left femoral 
  shaft fracture requiring orthopedic surgical fixation (S72.302A).

v4.4 Quality & Safety Coding:
1. Item J1800 (Any falls since admission) = 1 (Yes).
2. Item J1900C (Falls with Major Injury) = 1 (Fracture meets the codified Major Injury definition).
3. Item M0350 (Presence of pressure injury at discharge) = 1 (Yes); M0360C = 1 (Stage 3).
4. POA Indicator Validation:
   - Pressure injury L89.313 must carry POA = N on the UB-04 claim.
   - Triggers facility-level internal quality review and potential HAC penalties.

Outcome: Correct FMI quality measure reporting prevents QRP validation audit discrepancies.
```

### Scenario 3: Complex Bilateral Arthroplasty with SDOH Transition
```markdown
Clinical Summary:
An 86-year-old male admitted post-staged bilateral total knee arthroplasty with severe 
osteoarthritis, morbid obesity (BMI 48), and advanced COPD with acute exacerbation.

v4.4 Regulatory Coding:
1. 60% Rule Compliance: Patient qualifies under Condition Category 13 (bilateral total joint 
   replacement and age ≥ 85). Presumptive compliance satisfied.
2. Section R Handling: For admissions on or after October 1, 2026, leave retired items R0310, 
   R0320A/B, and R0330 blank (phased out by CMS).
3. Active Diagnoses Sequencing:
   - Etiologic Code: Z96.651, Z96.652 (Joint replacement status) with M17.11, M17.12
   - Position 2: J44.1 (COPD with acute exacerbation) — Tier 1 comorbidity
4. Functional Scoring (Section GG):
   - Scored on Days 1-3 baseline. Scoring cannot default to acute hospital records; 
     must reflect direct IRF multidisciplinary therapy assessment.
```

---

## ⚠️ Critical IRF-PAI Coding Pitfalls & Audit Triggers

| Failure Mode | Regulatory & Financial Consequence | Audit Prevention Strategy |
| :--- | :--- | :--- |
| **Tier Comorbidity Sequenced > Slot 10** | **Total loss of CMG tier payment**. CMS Grouper strictly truncates tier lookup at position 10. | Institute an automated claim scrubber rule that flags Tier 1/2/3 codes sequenced in position 11+. |
| **Reporting Inactive Historical Conditions in Item I** | Audit vulnerability under MAC medical review; overpayment demand if condition is deemed non-active. | Apply strict UHDDS criteria: condition must be evaluated, monitored, or treated during the current stay. |
| **Using Retired v4.2 Items in v4.4** | Electronic submission rejection in iQIES; schema validation failure. | Update EHR templates: purge Item 8, remove Item 14, implement A0810, and switch to admission-only A1255. |
| **Section R Submission Post-10/1/2026** | Data payload errors or unnecessary administrative workflow burden. | Disable prompts for R0310, R0320A/B, and R0330 for admissions starting FY 2027. |
| **Misapplying Pre-2026 Fall Definitions in J1900** | Quality reporting discrepancy on the Falls with Major Injury (FMI) QRP metric. | Ensure clinical staff use the permanent v4.4 definition: fractures, dislocations, and head trauma = major injury. |
| **Incomplete Section GG Baseline Documentation** | Inability to compute CMG; default assignment to lowest-weighted Case-Mix Group. | Mandate full multidisciplinary completion of self-care and mobility items by Day 3 of admission. |
| **Presumptive Compliance Drift (< 60.0%)** | Revocation of IRF provider status; retro-reimbursement recalculated under acute IPPS DRG rates. | Continuously monitor monthly presumptive percentage; review admissions for specific 60% qualifying ICD-10-CM codes. |

---

## 🔗 Related Vault References
- [[00 Preparing for the 2027 Coding Updates]] — Comprehensive overview of FY 2027 regulatory transitions
- [[Complications and Comorbidities]] — Full CC/MCC and IRF comorbidity tier tables
- [[CMS MS-DRG Definitions Manual v43.0]] — Acute inpatient grouper logic and CC/MCC distinctions
- [[ICD-10-CM Official Guidelines FY 2026]] — Core diagnostic coding conventions and sequencing guidelines
- [[POA Reporting Quick Reference]] — Present-on-admission documentation rules and HAC penalties
- [[ADL Data CC-MCC Checklist]] — Comorbidity review and query triggers
- [[Fractures]] — Traumatic vs. pathological fracture sequencing rules in PM&R
- [[G81.94]] — Hemiplegia documentation and IRF Impairment Group Code (IGC) mapping
- [[I69.351]] — Monoplegia/hemiplegia following cerebral infarction

---

## 📚 Official Regulatory Sources
- **CMS IRF-PAI Manual v4.4 (Effective October 1, 2026):** Centers for Medicare & Medicaid Services, Quality Reporting Center.
- **FY 2027 IRF Prospective Payment System Final Rule (CMS-1809-F):** CMS Inpatient Rehabilitation Facility PPS.
- **CMS IRF QRP Measure Specifications & Technical Manual:** iQIES Data Submission Protocols.
- **42 CFR § 412.29 & § 412.30:** Federal Regulations governing Inpatient Rehabilitation Facility 60% Rule compliance.
- **CMS Presumptive Compliance Code List:** Diagnostic criteria for automated 60% rule calculation.

> [!ABSTRACT] Operational Summary
> IRF-PAI Version 4.4 governs all IRF encounters for **FY 2027** (effective October 1, 2026). Key operational imperatives: (1) Transition administrative intake from Item 8 to **Item A0810 (Sex)** and retire **Item 14**; (2) Capture **Item A1255 (Transportation)** at admission only; (3) Discontinue collecting **Section R SDOH** items (R0310, R0320A/B, R0330); (4) Enforce the **Top-10 Sequencing Rule** for active comorbidities in Section I to capture Tier 1, 2, or 3 payment uplift; and (5) Maintain **Section GG** and **J1750–J1900** accuracy to safeguard QRP annual payment updates and prevent 2% AIF penalties.

---
*Last synced: 2026-12-17*  
*Regulatory cycle: FY 2027 (October 1, 2026 – September 30, 2027)*

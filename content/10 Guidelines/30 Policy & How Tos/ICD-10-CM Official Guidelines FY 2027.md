---
tags:
  - icd-10-cm
  - coding-guidelines
  - inpatient-coding
  - outpatient-coding
  - fy2027
  - reference
aliases:
  - ICD-10-CM Guidelines 2027
  - Coding Guidelines FY27
  - Cooperating Parties Guidelines
  - ICD-10-CM Official Guidelines FY 2027
  - ICD-10-CM Guidelines 2025
created: 2025-01-20
updated: 2026-12-17
source: https://www.cms.gov/files/document/fy-2027-icd-10-cm-coding-guidelines.pdf
version: FY 2027
effective_date: 2026-10-01
expiration_date: 2027-09-30
approved_by:
  - AHA
  - AHIMA
  - CMS
  - NCHS
---

# ICD-10-CM Official Guidelines for Coding and Reporting — FY 2027
*Approved by the Cooperating Parties: AHA, AHIMA, CMS, NCHS*
*(Effective October 1, 2026 – September 30, 2027)*

> [!INFO] Authority & Scope
> These guidelines are official under **HIPAA** and must be followed for all healthcare settings when assigning **ICD-10-CM diagnosis codes**. They complement—but do not override—the conventions and instructions in the **ICD-10-CM Tabular List and Alphabetic Index**. Adherence is legally mandated for both inpatient (facility) and outpatient (professional fee) reporting.

---

## 📚 Document Structure

```markdown
Section I: Conventions, General Guidelines & Chapter-Specific Guidelines
├── A. Conventions for ICD-10-CM
│   ├── Alphabetic Index vs. Tabular List usage
│   ├── Format, placeholders (X), 7th characters
│   ├── Abbreviations (NEC, NOS), punctuation, Excludes notes (Excludes1 vs. Excludes2)
│   └── Etiology/manifestation conventions & "With" presumption rules
├── B. General Coding Guidelines  
│   ├── Code selection, specificity hierarchy, signs/symptoms
│   ├── Acute vs. chronic sequencing, combination codes, sequela rules
│   ├── Laterality, documentation by non-physician clinicians (Section I.B.14)
│   └── Impending/threatened, borderline, and multiple site reporting
└── C. Chapter-Specific Guidelines (Chapters 1–22)
    ├── Ch 1: Infectious & parasitic (HIV, Sepsis/Septic Shock, COVID-19, MRSA)
    ├── Ch 2: Neoplasms (Primary vs. secondary, Z51.- sequencing, remission, Excludes1 updates)
    ├── Ch 3: Blood & blood-forming organs (Qualitative platelet defects D69.11/D69.19)
    ├── Ch 4: Endocrine, nutritional & metabolic (Diabetes presymptomatic/remission, postprocedural hypoglycemia E89.83-)
    ├── Ch 5–8: Mental health (Substance remission/hierarchy), Nervous system (G89 pain), Eye & Ear
    ├── Ch 9: Circulatory (Hypertension combination rules, cardiomyopathy I42.-, arrhythmias, STEMI/NSTEMI)
    ├── Ch 10–14: Respiratory (Odontogenic sinusitis J34.83-, VAP), Skin (L89 ulcer staging), Musculoskeletal, Genitourinary (CKD stages)
    ├── Ch 15: Obstetrics (Trimester assignment, ectopic pregnancy O00.-, vanishing twin O31.4-, unbundled delivery)
    ├── Ch 16: Perinatal conditions (P00-P96, birth status Z38, newborn sepsis)
    ├── Ch 17: Congenital malformations & genetic disorders (Q00-QA1 expanded scope, Lynch/BRCA QA1.-)
    ├── Ch 18–20: Symptoms/signs (R00-R99), Injury/poisoning (7th chars, toxic effects T52-T65), External causes
    ├── Ch 21: Z Codes (DES exposures Z84.A/Z91.B, BMI splits Z68.18/Z68.19, gender transition history, SDOH)
    └── Ch 22: Special purpose codes (U07.0 vaping, U07.1 COVID-19, U09.9 post-COVID)

Section II: Selection of Principal Diagnosis (Non-Outpatient / Inpatient UHDDS)
Section III: Reporting Additional Diagnoses (Inpatient UHDDS Criteria)  
Section IV: Outpatient Coding & Reporting Guidelines (First-Listed Selection & Uncertain Dx Rules)
Appendix I: Present on Admission (POA) Reporting Guidelines & HAC Payment Interaction
```

---

## 🔑 Section I.A: Core Conventions (Must-Know)

### 1. Alphabetic Index → Tabular List Workflow
```markdown
✅ ALWAYS:
1. Locate main term in Alphabetic Index (Disease, Injury, Neoplasm Table, or Table of Drugs/Chemicals).
2. Verify code in Tabular List.
3. Confirm full character count (3 to 7 characters + mandatory 7th character if required).
4. Review all instructional notes (Includes, Excludes1, Excludes2, Code first, Use additional code, Code also).

❌ NEVER:
- Code directly from the Alphabetic Index without Tabular verification (causes invalid character/modifier errors).
- Assign non-billable 3-, 4-, or 5-character category headers.
```

### 2. Excludes Notes: Critical Distinction
| Type | Meaning | Can Codes Be Reported Together? | FY 2027 Regulatory Alert |
| :--- | :--- | :---: | :--- |
| **Excludes1** | "**NOT CODED HERE!**"<br>Mutually exclusive conditions; cannot occur together. | ❌ **No**<br>*(Exception: Unrelated conditions per documented provider evidence)* | **Carcinoma in situ of breast (`D05.-`) vs. Malignant neoplasm of breast (`C50.-`):** The instruction under `D05.-` was updated from Excludes2 to **Excludes1**. They can no longer be coded together for the same breast; assign only `C50.-`. |
| **Excludes2** | "**Not included here**"<br>Condition is separate and not part of the code, but may coexist. | ✅ **Yes**<br>*(If clinical documentation supports both)* | Preserves dual reporting for unrelated anatomical conditions (e.g., psychogenic dysmenorrhea [[F45.8]] and sleep bruxism [[G47.63]]). |

> [!EXAMPLE] Excludes1 Application in Practice
> - **Category [[D69]] vs. [[M31.19]]:** Thrombotic thrombocytopenic purpura (TTP) is classified to [[M31.19]] in Chapter 11/13 and carries an Excludes1 edit under category [[D69]] (Purpura and other hemorrhagic conditions). Never report generic thrombocytopenia [[D69.6]] alongside [[M31.19]].

### 3. "With" / "In" Presumption Rule
```markdown
When "with", "in", or "due to" appears in:
• Code title
• Alphabetic Index entry (listed immediately under the main term, not in alphabetical order)
• Tabular List instructional note

→ The classification PRESUMES a causal clinical relationship.
→ Code as related EVEN IN THE ABSENCE of provider documentation explicitly linking them.

EXCEPTIONS:
• Documentation explicitly states the conditions are unrelated.
• A specific guideline requires explicit documented linkage (e.g., sepsis and acute organ dysfunction).
```

### 4. Placeholder "X" and 7th Characters
```markdown
• Placeholder "X": Serves as a 5th or 6th character placeholder to allow future expansion while forcing the 7th character into the mandatory 7th position.
  Example: Poisoning by accidental aspirin overdose, initial encounter → T39.011A
  If the code has fewer than 6 characters: T36.0X5A (X fills position 5; 7th character "A" occupies position 7).
```

---

## ⚙️ Section I.B: General Coding Guidelines (High-Yield)

### Specificity Hierarchy
```markdown
1. Code to the HIGHEST number of characters available (up to 7 characters).
2. Code to the HIGHEST level of clinical specificity documented in the medical record.
3. Fall back to "unspecified" ONLY when the documentation lacks clinical detail and queries cannot resolve the ambiguity.

✅ Documented: "Type 2 diabetes mellitus with mild nonproliferative diabetic retinopathy with macular edema, right eye"
→ E11.3211 (7 characters)

❌ Documented: "Diabetes with eye problems"
→ E11.9 + H53.9 (Unspecified) — Trigger a CDI query for specific manifestation and laterality.
```

### Documentation by Clinicians Other Than the Patient's Provider (Section I.B.14)
Code assignment is fundamentally based on documentation from the patient's legally accountable provider (physician, PA, NP). However, **Section I.B.14 allows specific exceptions** where code assignment may be based on documentation by other healthcare team members (dietitians, wound nurses, EMTs, case managers):
- **Body Mass Index (BMI)** (Category `Z68.-`) — Associated obesity or malnutrition must still be diagnosed by the provider.
- **Depth of non-pressure chronic ulcers** (Category `L97.-`).
- **Pressure ulcer stage** (Category `L89.-`).
- **Coma scale (Glasgow Coma Scale)** (Subcategories `R40.21-` to `R40.24-`).
- **NIH Stroke Scale (NIHSS)** (Subcategory `R29.7-`).
- **Social Determinants of Health (SDOH)** (Categories `Z55`–`Z65`).
- **Laterality** (When provider specifies condition but omitted left/right).
- **Blood alcohol level** (Category `Y90.-`).
- **Underimmunization status** (Category `Z28.3-`).
- **Firearm injury intent**.

> [!WARNING] Provider Linkage Prerequisite
> Non-physician documentation justifies only the *secondary descriptor* (e.g., nurse staging a pressure ulcer as Stage 3, or dietitian recording BMI 42.1). The underlying medical diagnosis (e.g., "Pressure ulcer of sacrum" or "Morbid obesity") **must be explicitly documented by the provider**.

---

## 🎯 Section I.C: Chapter-Specific Highlights (FY 2027 Coding Updates)

### Chapter 1: Certain Infectious & Parasitic Diseases (A00–B99), U07.1, U09.9
```markdown
SEPSIS & SEVERE SEPSIS SEQUENCING:
1. Code the underlying systemic infection FIRST (e.g., A41.9 Sepsis, unspecified; A40.0 Streptococcal sepsis).
2. Code severe sepsis SECOND: R65.20 (without septic shock) or R65.21 (with septic shock) — NEVER principal.
3. Code associated acute organ dysfunction(s) as secondary diagnoses (e.g., J96.00 Acute respiratory failure, N17.9 Acute kidney injury).

CRITICAL CLINICAL RULES:
• "Urosepsis" is a deprecated, non-specific term with NO default code in ICD-10-CM. Query provider for sepsis vs. UTI.
• Septic Shock (R65.21 or postprocedural T81.12-) represents acute circulatory failure; underlying infection is principal.
• COVID-19 (U07.1): Report only confirmed cases (provider statement sufficient; positive lab not required).
  - Sequencing: U07.1 is principal, followed by acute manifestations (J12.82 COVID-19 pneumonia, J96.0- respiratory failure).
  - Post-COVID Condition: Report specific manifestation + U09.9 (Post COVID-19 condition, unspecified).
```

### Chapter 2: Neoplasms (C00–D49)
```markdown
PRIMARY VS. SECONDARY MALIGNANCY SEQUENCING:
• Admission for treatment of primary site → Code primary malignancy as principal diagnosis.
• Admission directed toward metastatic secondary site only → Code secondary site as principal; primary as secondary.
• Surgical excision followed by adjunct chemo/radiation during same stay → Code neoplasm as principal.
• Admission solely for chemotherapy, immunotherapy, or radiation therapy:
  - Sequence Z51.0 (Radiation), Z51.11 (Chemotherapy), or Z51.12 (Immunotherapy) as PRINCIPAL.
  - Secondary diagnosis: The active neoplasm being treated.

FY 2027 NEOPLASM & GENETIC EXPANSIONS:
• Excludes1 Alert: Category D05.- (Carcinoma in situ of breast) now Excludes1 C50.- (Malignant neoplasm of breast).
• Expanded Metastatic Sites:
  - C78.31 Secondary malignant neoplasm of larynx
  - C78.32 Secondary malignant neoplasm of pharynx
  - C79.83 Secondary malignant neoplasm of oral cavity
• Remission vs. History: Leukemia (C91-C95) requires a 5th character (0 = failed/not in remission, 1 = in remission, 2 = in relapse).
  Personal history (Z85.6) carries an Excludes1 against leukemia in remission and is reported only when treatment is complete and cured.
• Extranodal Lymphoma: Solid organ metastases from lymphoid malignancies use extranodal codes (e.g., C83.398), not secondary solid organ codes.
```

### Chapter 3: Diseases of Blood & Blood-Forming Organs (D50–D89)
```markdown
QUALITATIVE PLATELET DEFECTS (FY 2027 RESTRUCTURE):
Legacy code D69.1 was deleted and expanded into two discrete billable categories:
• D69.11 Glanzmann thrombasthenia (includes Glanzmann's disease, hereditary hemorrhagic thrombasthenia).
• D69.19 Other qualitative platelet defects (includes Bernard-Soulier giant platelet syndrome, grey platelet syndrome, thrombocytopathy).

HEPARIN-INDUCED THROMBOCYTOPENIA (HIT):
• Subcategory D75.82 requires 6th-character specificity (D75.821, D75.822, D75.828, D75.829) + adverse effect code (T45.515-).
```

### Chapter 4: Endocrine, Nutritional, and Metabolic Diseases (E00–E89)
```markdown
DIABETES MELLITUS GUIDELINES:
• Default Type: If type is not specified in the record, default is E11.- (Type 2 diabetes mellitus).
• Insulin Use: For type 2 patients using long-term insulin, report E11.- + Z79.4 (Long term use of insulin).
  Do NOT assign Z79.4 if insulin is temporarily administered during an acute stay.
• Presymptomatic Type 1 DM: Report subcategory E10.A- for early-stage disease prior to clinical symptom onset.
• Type 2 in Remission: Report code E11.A only when provider explicitly documents "in remission" (not "resolved").

POSTPROCEDURAL HYPOGLYCEMIA (NEW FY 2027 SUBCATEGORY E89.83-):
• E89.830 Post bariatric hypoglycemia (includes "Use Additional" code for hypoglycemia level).
• E89.838 Other postprocedural hypoglycemia.
```

### Chapter 9: Diseases of the Circulatory System (I00–I99)
```markdown
HYPERTENSION COMBINATION RULES (PRESUMED CAUSAL RELATIONSHIPS):
• Hypertensive Heart Disease → Category I11.- (Presumes link between HTN and heart failure I50.- or cardiomegaly I51.7).
• Hypertensive Chronic Kidney Disease → Category I12.- (Presumes link between HTN and CKD N18.-).
• Hypertensive Heart AND Chronic Kidney Disease → Category I13.- (Mandatory combination code; subsumes I11 and I12).
• Resistant Hypertension: Report I1A.0 as a secondary code when provider documents treatment-resistant hypertension.

CARDIAC CODING REVISIONS (FY 2027):
• Dilated Cardiomyopathy (I42.0) expanded to:
  - I42.00 Dilated cardiomyopathy, unspecified
  - I42.01 Familial-genetic dilated cardiomyopathy
  - I42.09 Other dilated cardiomyopathy
• Arrhythmogenic Cardiomyopathy: I42.81.
• Specified Arrhythmias: I47.22 (CPVT), I49.81 (Brugada syndrome), I49.82 (Ventricular bigeminy).
• Acute Myocardial Infarction:
  - Type 1 STEMI/NSTEMI: I21.0–I21.4 (active for up to 4 weeks; past 4 weeks without care maps to old MI I25.2).
  - Type 2 AMI (Demand ischemia / ischemic imbalance): Code I21.A1; sequence underlying causal condition first.
  - Microvascular Dysfunction: Code I21.B (MINOCA with microvascular disease).
```

### Chapter 15: Pregnancy, Childbirth, and the Puerperium (O00–O9A)
```markdown
OBSTETRIC CODING RULES:
• Chapter 15 codes take sequencing priority over all other chapters (unless provider documents pregnancy is incidental → Z33.1).
• Final Character indicates Trimester: Trimester is based on gestational age at admission/encounter, not discharge.
• Uncomplicated Normal Delivery: Code O80 is strictly reserved for full-term single liveborn (Z37.0) with zero complications.

FY 2027 OBSTETRICAL EXPANSIONS:
• Ectopic Pregnancies: 56 new codes identifying site and coexisting intrauterine pregnancy:
  - O00.12- Interstitial ectopic pregnancy without intrauterine pregnancy
  - O00.13- Interstitial ectopic pregnancy with intrauterine pregnancy
  - O00.3- Cesarean scar ectopic pregnancy
  - O00.4- Cervical ectopic pregnancy
  - O00.5- Cornual ectopic pregnancy
• Continuing Pregnancy After Vanishing Twin: Subcategory O31.4- (requires 7th character for fetus).
• Inpatient ProFee Alignment: Correlates with 2027 CPT maternal unbundling (vaginal delivery 59431/59432, cesarean 59502/59503, laceration repairs 59433/59434).
```

### Chapter 17: Congenital Malformations, Deformations, Chromosomal Abnormalities, and Genetic Disorders (Q00–QA1)
```markdown
EXPANDED SCOPE & CATEGORY QA1:
The chapter title and guideline scope have been formally expanded to encompass "and genetic disorders" (Q00–QA1):
• QA1 Genetic disorders associated with neoplasms, not elsewhere classified.
  - QA1.7 Inherited neoplasm predisposition syndromes involving multiple systems, not elsewhere classified.
    • QA1.71 Lynch syndrome
    • QA1.790 Familial cancer syndrome with pathogenic BRCA1 mutation
    • QA1.791 Familial cancer syndrome with pathogenic BRCA2 mutation
    • QA1.792 Li-Fraumeni syndrome
    • QA1.798 Other inherited neoplasm predisposition syndrome of multiple systems
• Q87.A Loeys-Dietz syndrome.
• Guideline Rule: Genetic disorder codes may be assigned as principal or secondary diagnoses and reported across the patient's lifetime.
```

### Chapter 21: Factors Influencing Health Status (Z00–Z99)
```markdown
NEW FY 2027 HIGH-YIELD Z CODES & GUIDELINES:
1. Diethylstilbestrol (DES) Exposure Rules:
   • Z84.A Family history of exposure to DES: Assigned when a family member (e.g., maternal grandmother) was exposed, increasing patient risk.
   • Z91.B Personal risk factor of exposure to DES: Assigned when the patient was directly exposed in utero.
2. Body Mass Index (BMI) Adult Granularity:
   • Z68.18 Body mass index (BMI) 18.4 or less, adult (severe underweight).
   • Z68.19 Body mass index (BMI) 18.5–19.9, adult.
3. Gender Transition & Detransition History:
   • Subcategory Z87.890 expanded:
     - Z87.8901 Personal history of social gender transition
     - Z87.8902 Personal history of medical gender transition
     - Z87.8903 Personal history of surgical gender transition
     - Z87.8904 Personal history of intersex surgery
     - Z87.8909 Personal history of unspecified gender transition
     - Z87.893 Personal history of gender detransition
4. Environmental & Infectious Exposures:
   • Z77.013 Gadolinium exposure | Z77.32 Burn pit exposure | Z77.33 Agent Orange | Z77.4- Blast overpressure.
   • Z86.17 Personal history of Clostridioides difficile infection.
```

---

## 🏥 Sections II & III: Inpatient UHDDS Diagnosis Selection

### Principal Diagnosis Definition (Section II)
> *"That condition established after study to be chiefly responsible for occasioning the admission of the patient to the hospital for care."* (UHDDS Item #11-a).

#### Inpatient Sequencing Decision Matrix
| Clinical Scenario | Principal Diagnosis Selection |
| :--- | :--- |
| **Symptom followed by confirmed definitive diagnosis** | Code the confirmed definitive diagnosis; do NOT code the symptom. |
| **Two or more interrelated conditions equally meeting criteria** | Either condition may be sequenced first, unless tabular or chapter guidelines direct otherwise. |
| **Two or more comparative or contrasting conditions ("either/or")** | Code both as confirmed; sequence based on circumstances of admission. |
| **Uncertain diagnosis at discharge ("probable", "suspected", "rule out")** | **Inpatient Only:** Code as if established/confirmed (Section II.H). |
| **Admission from Outpatient Surgery due to Complication** | Assign the **complication** as principal diagnosis. If no complication, code the surgical reason. |
| **Admission from Observation Unit** | Assign the medical condition that led to the acute inpatient admission. |

### Additional Diagnoses Criteria (Section III)
Under UHDDS Item #11-b, report all coexisting conditions that affect patient care by requiring:
```markdown
✅ Clinical evaluation
✅ Therapeutic treatment
✅ Diagnostic procedures
✅ Extended length of hospital stay
✅ Increased nursing care and/or monitoring

❌ EXCLUDE:
• Historical conditions with no current clinical bearing (except relevant Z-history codes).
• Incidental abnormal lab/imaging findings without documented clinical significance or management.
```

---

## 🚑 Section IV: Outpatient Coding & Reporting Guidelines

### Critical Outpatient vs. Inpatient Distinctions
```markdown
1. Uncertain Diagnoses Prohibition (Section IV.H):
   • Inpatient: "Probable," "suspected," or "rule out" conditions ARE coded as confirmed.
   • Outpatient: NEVER code uncertain diagnoses as confirmed. Code to the highest degree of certainty: signs, symptoms, abnormal findings, or chief complaint.

2. First-Listed Diagnosis (Section IV.A):
   • "First-listed diagnosis" replaces "principal diagnosis."
   • Sequence the diagnosis, condition, or symptom chiefly responsible for the outpatient service rendered.

3. Diagnostic Services Only (Section IV.K):
   • For encounters solely for diagnostic tests (imaging, lab), sequence the sign, symptom, or reason for test first.
   • If a definitive diagnosis is established in the final physician interpretation at the time of coding, code the confirmed diagnosis (do not code related signs/symptoms).

4. Therapeutic Services Only (Section IV.L):
   • Sequence the condition/problem for which therapeutic service is performed first (except chemo/radiation → Z51.- first).
```

---

## 📋 Appendix I: Present on Admission (POA) Reporting Guidelines

### POA Assignment Logic & Value Reference
| Value | Definition | Payment Impact (HAC / CC / MCC) |
| :---: | :--- | :--- |
| **Y** | Present at the time the order for inpatient admission occurs. | Full CC/MCC reimbursement tier applied. |
| **N** | Not present at admission (developed during stay). | If on CMS HAC list: CC/MCC tier stripped; hospital absorbs cost. |
| **U** | Documentation insufficient to determine POA status. | Treated as "N" by CMS payment grouper. |
| **W** | Clinically undetermined (physician unable to determine). | Treated as "Y" by CMS payment grouper. |
| **Exempt (1)** | Diagnosis is on CDC/CMS POA Exempt List (e.g., congenital Q00-QA1, external causes). | Left blank on UB-04 institutional claim form. |

> [!TIP] POA Inpatient Outpatient Distinction
> Any condition that develops while a patient is in the Emergency Department, Observation Unit, or Outpatient Surgery **prior to the written inpatient admission order** is classified as **Present on Admission (POA = "Y")**.

---

## 🔍 Clinical Documentation Improvement (CDI) & Query Essentials

### Legitimate Query Triggers Under Official Guidelines
```markdown
✅ Conflicting clinical documentation across providers (e.g., attending vs. consultant).
✅ Diagnostic statement present without supporting clinical evidence or therapeutic action.
✅ Unspecified codes where documentation suggests higher severity affecting CC/MCC or DRG assignment.
✅ Ambiguity regarding whether acute organ dysfunction is linked to sepsis vs. another chronic condition.
✅ Borderline diagnoses or uncertain conditions at discharge on inpatient claims.
```

### Compliant Query Framework
```markdown
Subject: Clinical Validation Query — [Patient MRN] — [Condition Under Review]

Clinical Findings in Record:
• Pertinent Labs / Vitals: [e.g., WBC 18.2, Lactate 3.1, Cr 2.4 (baseline 0.9), BP 82/50 post-bolus]
• Provider Notes: [Quote attending progress note and consultant assessment]

Coding & Regulatory Reference:
• Per ICD-10-CM Official Guidelines Section I.C.1.d and Section III, diagnostic statements must reflect clinical significance and specific etiology.

Query Request:
Based on the clinical indicators documented above, please clarify your clinical impression:
[ ] Condition Confirmed (Specify type/severity: _____________________)
[ ] Condition Ruled Out
[ ] Present on Admission (POA: Yes [ ]  No [ ])
[ ] Other Clinical Etiology: _____________________

Provider Signature/Credentials: _________________________ Date/Time: ______________
```

---

## 🔗 Related Vault Notes
- [[00 Preparing for the 2027 Coding Updates]]
- [[Defining the Medicare Severity Diagnosis Related Groups (MS-DRGs), Version 43.0]]
- [[Complications and Comorbidities]]
- [[IRF-PAI Manual v4.4]]
- [[POA Reporting Quick Reference]]
- [[CDI Query Templates]]
- [[CC-MCC Reference]]

---

## 📚 Official Resources
- [FY 2027 ICD-10-CM Official Guidelines for Coding and Reporting (PDF)](https://www.cms.gov/files/document/fy-2027-icd-10-cm-coding-guidelines.pdf)
- [CDC / NCHS ICD-10-CM FY 2027 Code Set & Tables](https://www.cdc.gov/nchs/icd/icd-10-cm/files.html)
- [CMS IPPS Final Rule FY 2027 Home Page](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps)
- [AHA Coding Clinic for ICD-10-CM/PCS](https://www.ahacentraloffice.org/) — Official Cooperating Party Advice

---
*Last synced: 2026-12-17*  
*Regulatory Baseline: FY 2027 ICD-10-CM (Effective Oct 1, 2026 – Sep 30, 2027)*

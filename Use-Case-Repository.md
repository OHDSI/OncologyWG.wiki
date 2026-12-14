**Use Case Repository**

Maintained by the OHDSI Oncology Workgroup 

This page catalogs the research use cases collected by the workgroup, the data elements each one requires, and the resulting prioritization of the vocabulary, the development of tools and/or conventions work.

**Regulatory indications.** Alongside the community use cases, we mapped every FDA (2000 to 2026) and EMA oncology indication to the data elements needed to identify its patients, and checked each element against the OnRamp. See [Regulatory indications vs OnRamp](Regulatory-Indications) for the summary and the [interactive explorer](https://ohdsi.github.io/OncologyWG/regulatory-indications/).

**Contribute** a new use case adding your use case to this list: [Oncology WG Use Case Repository](https://ohdsiorg.sharepoint.com/:x:/s/Workgroup-Oncology/IQCpENjR4O8qRqgXsRSObOivAQQHIXe3Kf3dkHlkCIMCb8o?e=C3kyVn).

---

## Contents

- [Use case descriptions](#use-case-descriptions) — all 132 research questions, numbered.
- [Data element matrix](#data-element-matrix) — which data elements each use case requires.
- [Priority heatmap](#priority-heatmap) — aggregate prioritization of data elements across all 132 use cases.

---

## Use case descriptions

All **use cases** in the order they appear in the master spreadsheet. Use the table to look up the full text of any use case referenced by `#N` in the matrix below.

| # | Use case |
|---:|:---|
| 1 | Estimate overall survival from the time of diagnosis of cancer in patients diagnosed with top 10 most common cancers cancers  by age, sex, calendar year and disease extent |
| 2 | Incidence and relative survival by stage at diagnosis for the top 10 common cancers |
| 3 | Time to initial cancer treatment and association with survival over time |
| 4 | Natural history of bladder cancer by stage |
| 5 | Treatment patterns of patients with metastatic bladder cancer with or without liver metastasis |
| 6 | PFS, OS and time to treatment discontinuation in patients with metastatic bladder cancer who received a caroplaitn-based treatment in the 1st line. |
| 7 | Recurrence rate in patients with hepatocellular carcinoma undergoing liver resection |
| 8 | Real-world progression free survival in patinets with MET exon 14 skipping mutation lung cancer treated with capmatenib |
| 9 | Describing the genomic landscape in lung cancer |
| 10 | Describe the prevalence of genomic alterations in STK11, KRAS, KEAP1 among patients with locally advanced and metastatic NSCLC (stage IIIb, IIIc and IV) |
| 11 | Evaluate the association between these alterations and clinical outcomes  among patients with locally advanced and metastatic NSCLC (stage IIIb, IIIc and IV) |
| 12 | Characterize the prevalence of co-occurring mutations in STK11 and KRAS, STK11 and KEAP1 and KEAP1 and KRAS and their association with clinical outcomes  among patients with locally advanced and metastatic NSCLC (stage IIIb, IIIc and IV) |
| 13 | Assess the association between translocation of chromosomes 4 and 14 and overall survival and progression free survival in patients diagnosed with Multiple Myeloma |
| 14 | Describe the association between presence or absence of Q121 translocation or insertion of 1P (Chromosome 14) and overall survival and progression free survival in high-risk patients with Multiple Myeloma |
| 15 | Identification of treatment regimens using Hemonc, describing treatment patterns, treatment dosing and scheduling and cycles |
| 16 | Describe the uptake of immune checkpoint inhibitors (can be another treatment regimens but need to be specified) in clinical practice and its impact on clinical outcomes in patients with NSCLC, melanoma and urothelial cancers (anything else) |
| 17 | Risk of infusion reaction to systemic anti-cancer therapies |
| 18 | Comparative effectiveness of adhering to the administration rules vs deviations |
| 19 | Characterizing patients with relapse refractory MM |
| 20 | Real world effectiveness of nivolumab in patients with advanced renal cell carcinoma by statin use- reproduing the paper |
| 21 | Risk of CRC in patients who had another early onset cancer such as breast. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6595931/. |
| 22 | Time trends of cancer incidence and survival |
| 23 | A deep learning algorithm to predict risk of pancreatic cancer from disease trajectories (https://www.nature.com/articles/s41591-023-02332-5) |
| 24 | Head and neck cancers and in particular toxicities associated with radiation therapy in these patients. |
| 25 | Characterization of  toxicities associated with radiation therapy in patients with head and neck cancers |
| 26 | Impact of COVID19 on Patients with Cancer Receiving Immune Checkpoint Inhibitors  https://meridian.allenpress.com/innovationsjournals-JIPO/article/4/2/35/465082/Impact-of-COVID19-on-Patients-with-Cancer |
| 27 | Toxicity profile of monoclonal antibodies versus ADC in the real world setting |
| 28 | Comparative effectiveness and safety of Lutetium177 with Vipivotide Tetraxetan compared with Vipivotide Tetraxetan |
| 29 | Comparative risk of neuropathy associated with abraxane compared with nab-paclitaxel |
| 30 | Utilization of tumor sequencing by disease status (historically used for metastatic, but has been moving earlier by disease type) |
| 31 | Utilization of tumor sequencoing by race, perhaps over time |
| 32 | Adherence to prostate cancer clinical practice guidelines in the real world |
| 33 | Exploring adherence to guideline recommended  treatments for differnet cancers |
| 34 | Development of life expectancy models for breast and prostate cancer |
| 35 | Incidence and prevalence of cancers by stage |
| 36 | Patient characterisation, treatments and survival patients with MM |
| 37 | Effectiveness of Human Papillomavirus Vaccines HPV to prevent cervical cancer |
| 38 | Frailty and polypharmacy among adults with selected cancers at the time of diagnosis |
| 39 | Overall survival in patients with locally advanced or metastatic non-small cell lung cancer treated with selected immunotherapies as first line of treatment |
| 40 | Prevalence of rare blood cancers in Europe |
| 41 | Surgery waiting time in breast, esophageal and colorectal cancer |
| 42 | Distinguishing watchful waiting from active surveillance in patients with prostate cancer |
| 43 | Characterization of treatment patterns and outcomes in patinets with mHSPC |
| 44 | Health care quality metrics for cancer diagnosis, treatment and outcome |
| 45 | Applicability of RCT recommendations fin the real world in patinets with newly diagnosed prostate cancer |
| 46 | Characterization of genomic profle of NSCLC patients |
| 47 | Identification of dose reductions by comparision of planned vs actual chemotherapy (the dosing software has both, and dose reductions are good proxies for A.E.) - this extends use case 15 to have planned and actual locations in the CDM |
| 48 | Identification of dose reductions by comparision of planned vs actual radiotherapy (the dosing software has both, and dose reductions are good proxies for A.E.) |
| 49 | Tracking of metastasis specific treatments and response |
| 50 | Codes and activity tracking for radioligand delivery (its a 4th treatement modality) |
| 51 | Tracking of cancer diagnosis pathway performance including patients who got "all clear", e.g. times from referral to Dx or all clear, from Dx to 1st Dx, different intensities of investigation  or work-up |
| 52 | To track which results were reported to a patient on a large panel test (vs found but not reported), and so understand variability in pathology behaviours (the real world version of 10 to 15) |
| 53 | Outcomes in the frail who do not get biopsy (and so have no cell-type / full Dx) - 510% total load, and related perhaps to 39 |
| 54 | What is the incidence and prevalence of FGFR2 fusions and IDH1 mutations in cholangiocarcinoma? |
| 55 | What's the treatment pattern of Relapsed Refractory patients with Mantle Cell Lymphoma with BTK mutations in the real world? |
| 56 | What are the patient characteristics and the overall survival of patients with NTRK fusions versus without? https://www.sciencedirect.com/science/article/pii/S2468294222001149?via%3Dihub |
| 57 | What's the natural history of disease of NSCLC patients with mutations in DCD27? |
| 58 | What the overall/progression-free survival of platinum or radiotherapy resistant NSCLC patients with high TMB versus low TMB? |
| 59 | How does a difference in evidence level cut-offs for reported genetic variants affect cancer outcomes in the real-world? |
| 60 | How does a) NGS Sequencing run quality b) TMB definition c) MSI definition d) genomic coverage (e.g. above vs below 150x) affect care quality /cancer outcomes in the real world? |
| 61 | Real-world ctDNA in pateints with NSCLC |
| 62 | Testing patterns and prevalence of PIK3CA, AKT1, and PTEN alterations among patients with HR+/HER2- metastatic breast cancer |
| 63 | Impact of supportive care / allied-health interventions on survival (e.g. dietetics interventions to improve outcomes in H&N cancer) |
| 64 | Use of neoadjuvant therapy for different cancers |
| 65 | Characterize Germline testing and treatment patterns and outcomes |
| 66 | Impact of appropriate & timely action in response to PROMs |
| 67 | Effectiveness of service-delivery quality metrics for lung-cancer multidisciplinary teams |
| 68 | Equitable access to care e.g. telehealth, distance to radiotherapy resources, differences in treatment practice |
| 69 | Predicting risk of recurrence and mortality among patients diagnosed with triple-negative breast cancer |
| 70 | Predictor of immunotherapy outcomes from clinical lab measurements |
| 71 | Real-World Assessment of Peri-operative Systemic Therapies for Resectable Non-Small Cell Lung Cancer |
| 72 | Identifying risk factors for delayed chemoradiation in patients with glioblastoma |
| 73 | Association of Prior Immune Checkpoint Inhibitor and Liver Toxicity in Non-small Cell Lung Cancer Patients Receiving BRAF, MET, KRAS G12C or HER2-directed Therapy |
| 74 | Characteristics, treatment and outcomes of Acute leukemia/MDS in patients with Li-Fraumeni Syndrome (germline TP53 mutation) |
| 75 | Characteristics, treatment and outcomes of Acute leukemia/MDS with TP53 somatic mutations |
| 76 | Characteristics, treatment and outcomes of VEXAS syndrome patients treated in Fred Hutch |
| 77 | Skin punch biopsy findings in leukemia/MDS/TP53 patients including Sweet’s syndrome, aka acute febrile neutrophilic dermatosis, Leukemia cutis (extra medullary disease), Drug reaction, Infection, Other |
| 78 | Characteristics, treatment and outcomes of Acute leukemia/MDS with post-transplant extramedullary relapse |
| 79 | Characteristics, treatment and outcomes of Acute leukemia/MDS with CNS disease |
| 80 | Clinical characteristics and outcomes of patients with Therapy-related ALL? |
| 81 | Frequency of cytopenias and clonal hematopoiesis after auto-HCT or CAR-T in patinets with mhyeloid malignancies |
| 82 | Among patients initially diagnosed with AML who relapsed, how many had new phenotypes or mutational signatures at relapse that are inconsistent with clonal evolution and suggest a therapy-related leukemia? |
| 83 | Among patients with MGUS or MM, what is the incidence of subsequent AML, MDS, or ALL? |
| 84 | Characteristics, treatments and outcomes of ALL/MDS patinets with plasma cell disorder and those without plasma cell disorder |
| 85 | Rate of autoimmune disorder prior to diagnosis and/or treatment of ALL/AML and MDS |
| 86 | Rate of autoimmune disorder after diagnosis of ALL/AML and MDS |
| 87 | Rate of autoimmune disorder recurrence after treatment of ALL/AML and MDS |
| 88 | Barriers to PROMs engagement in myeloma |
| 89 | Can pre-existing liver fibrosis or cirrhosis affects outcomes after alloHCT? |
| 90 | Effectiveness and safety of different cytoreduction strategies (hydroxyurea, cytarabine, leukapheresis) in reducing early complications and improving short-term outcomes |
| 91 | Clinical characteristics and outcomes of AML patients with non-canonical FLT3 mutations |
| 92 | Association between time to alloHCT (or omission of alloHCT) and overall survival or relapse risk in patinets with AML or high-grade myeloid neoplsms. |
| 93 | Does a bundled intervention of extended CHG use and enhanced education on oral and line care reduce the incidence of gram-positive bacteremias |
| 94 | Do the number of consolidation cycles pre-transplant impact outcomes? |
| 95 | Prevalece and impact of financial toxicity among patients undergoing treatment for hematologic malignancies, and how does it affect adherence, quality of life, and outcomes |
| 96 | Real-world incidence of cytarabine-associated pneumonitis |
| 97 | How does management with insulin drips affect  outcomes—such as infection rates, length of stay, hypoglycemia events, and chemotherapy completion—compared to subcutaneous insulin regimens? |
| 98 | Frequency and side effects associated with Granulocyte infusions: |
| 99 | MRD (Minimal Residual Disease) detection approaches (flow, NGS, cytogenetics, PCR) |
| 100 | Association between performance status and outcomes in leukemia patinets |
| 101 | How many patients with myeloma are treated internally at center x (i.e., receive their treatments from the center)? |
| 102 | How many patients have newly/recently diagnosed myeloma? |
| 103 | How many patients have relapsed/refractory myeloma? |
| 104 | How many patients with myeloma have received 1, 2, or 3+ prior lines of therapy? |
| 105 | How many patients with myeloma have received BCMA-directed therapy (i.e., cilta-cel, ide-cel, teclistamab, elranatamab, etc)? |
| 106 | How long ago did patients with myeloma receive BCMA-directed therapy? |
| 107 | How many patients with myeloma have received GPRC5D-directed therapy (i.e., arlo-cel, talquetamab)? |
| 108 | How many patients with myeloma have undergone an autologous stem cell transplant? |
| 109 | How many patients with myeloma have undergone an allogeneic stem cell transplant? |
| 110 | How many patients with myeloma have received CAR-T therapy? |
| 111 | How many patients with myeloma have received bispecific antibody therapy? |
| 112 | Antibiotics exposure prior to and concomitantly with checkpoint inhibitors (CPI) association with effectiveness (PFS, OS) of CPI treatment in patients with relapsed/refractory classical Hodgkin Lymphoma (R/R cHL) who undergo autoSCT. |
| 113 | Barriers to PROMs engagement in myeloma |
| 114 | Quality of life in patients with aggressive lymphoma (mantle cell lymphoma) receiving hematopoietic stem cell transplantin all and subgroups based on clinical factors, e.g., number of prior lines of therapy, rituximab maintenance |
| 115 | Alterations in CD79b in lymphomas and correlation with outcomes in patients treated with anti-CD79b antibody (Polatuzumab) |
| 116 | Scanning beam proton therapy vs photon IMRT for Stage III lung cancer: updated comparison of dosimetry, toxicity, and outcomes |
| 117 | Effectiveness and safety of pralatrexate in T-cell lymphoma patients |
| 118 | Identifying porphyria patients |
| 119 | Identifying patients starting myeloma therapy (bispecific antibodies or CAR-T) |
| 120 | Identification of clinical trials patients and informtion on palliative care frequency and providers after randomization |
| 121 | Race and ethnicity of the patient populatron by disease group |
| 122 | Management and Outcomes of patients with Chronic Myeloid Leukemia in Blast phase |
| 123 | Epidemiology of infections among BMT patients |
| 124 | Safety evaluation of outpatient ifosfamide regimens in sarcoma patients |
| 125 | Genomic and Microenvironmental Biomarkers to Predict Response to Low-Dose Radiation Therapy in Follicular Lymphoma |
| 126 | Idnetifying patients with CLL/SLL, WM, MCL, MZL - routine assessment of potential trial eligible patients |
| 127 | Impact of bringing CYP2C19 pharmacogenetic testing in-house on antiplatelet prescriptions and incidence of atherothrombotic events for patients on clopidogrel. |
| 128 | PSMA PET/CT in prostate cancer patients with biochemical recurrence after prostatectomy |
| 129 | Evaluate Clinical Outcomes with High Dose IL-2 for metastatic Renal Cell Carcinoma |
| 130 | EGFR TKI switching after osimertinib-induced pneumonitis |
| 131 | DDR Mutations in Biliary Tract Cancer and outcome associated with Second-Line Irinotecan- vs Oxaliplatin-Based Chemotherapy |
| 132 | Identifying stage II/III colorectal cancer survivors for enrollment in a trial |

[↑ Back to top](#use-case-repository)

---

## Data element matrix

Each row is one of the 132 use cases (referenced by `#`). Each column is a candidate data element from the MAIN sheet.

| Symbol | Meaning |
|:---:|:---|
| ✓ | Required |
| ◐ | Partially required |
| – | Not needed |

Column headers are abbreviated — full names are listed below the table.

| # | Base Dx | Mets | Stage | Grade | LN | Others | -Omics | Drug | RT | Surg | Extent | Dynamic | Tx | OvDx | Death | Comorb | Labs |
|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | ✓ | – | ✓ | – | – | – | – | – | – | – | ✓ | – | – | ✓ | ✓ | ◐ | – |
| 2 | ✓ | – | ✓ | – | – | – | – | – | – | – | – | – | – | – | ✓ | ◐ | – |
| 3 | ✓ | – | – | – | – | – | – | ✓ | – | ✓ | – | – | – | – | ✓ | ◐ | – |
| 4 | ✓ | – | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 5 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | ◐ | – | ✓ | ◐ | – |
| 6 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 7 | ✓ | – | – | – | – | – | – | – | – | ✓ | – | ✓ | ◐ | – | – | ◐ | – |
| 8 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 9 | ✓ | – | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 10 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 11 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 12 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 13 | ✓ | – | – | – | – | – | ✓ | – | – | – | – | ✓ | – | ✓ | ✓ | ◐ | – |
| 14 | ✓ | – | – | – | – | – | ✓ | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 15 | – | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 16 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 17 | – | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 18 | – | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 19 | ✓ | – | – | – | – | – | – | ✓ | – | ✓ | – | ✓ | ◐ | ✓ | – | ◐ | – |
| 20 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 21 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – | – | ✓ | ◐ | – |
| 22 | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | ◐ | – |
| 23 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | ✓ | ✓ | – | – | ✓ | ◐ | – |
| 24 | ✓ | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ◐ | – |
| 25 | ✓ | – | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ◐ | – |
| 26 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 27 | – | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 28 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 29 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | – | ◐ | – | ✓ | ◐ | – |
| 30 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | ✓ | – | – | – | – | ◐ | – |
| 31 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 32 | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | ✓ | – | ✓ | – | ◐ | – | ✓ | ◐ | – |
| 33 | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | ✓ | ✓ | ✓ | – | ◐ | – | ✓ | ◐ | – |
| 34 | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 35 | ✓ | – | ✓ | – | – | – | – | – | – | – | – | ✓ | – | – | ✓ | ◐ | – |
| 36 | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | ✓ | ◐ | – |
| 37 | ✓ | – | ✓ | – | – | – | – | – | – | – | – | ✓ | – | ✓ | ✓ | ◐ | – |
| 38 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | ✓ | ✓ | – | – | ◐ | – | ✓ | ◐ | – |
| 39 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 40 | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – | – | ◐ | – |
| 41 | ✓ | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | ✓ | – | – | ◐ | – | – | ◐ | – |
| 42 | ✓ | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | ✓ | ✓ | – | ◐ | – | – | ◐ | – |
| 43 | ✓ | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | ✓ | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 44 | ✓ | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | ✓ | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 45 | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | – | ✓ | – | ✓ | ◐ | – | – | ◐ | – |
| 46 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 47 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | ◐ | – | – | ◐ | – |
| 48 | ✓ | – | – | – | – | – | – | – | ✓ | – | – | – | ◐ | – | – | ◐ | – |
| 49 | ✓ | ✓ | – | – | – | – | – | ✓ | ✓ | ✓ | – | – | ◐ | – | – | ◐ | – |
| 50 | – | – | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ◐ | – |
| 51 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 52 | ✓ | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 53 | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | ◐ | – |
| 54 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 55 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | – | ◐ | – | ✓ | ◐ | – |
| 56 | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 57 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 58 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 59 | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 60 | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | ◐ | – |
| 61 | ✓ | ✓ | ✓ | – | – | – | ✓ | – | – | – | – | ✓ | – | – | – | ◐ | – |
| 62 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | – | ◐ | – | ✓ | ◐ | – |
| 63 | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | ◐ | – | ✓ | ◐ | – |
| 64 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | – | – | ◐ | – |
| 65 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | ✓ | ◐ | – | ✓ | ◐ | – |
| 66 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | – |
| 67 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | – |
| 68 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | – |
| 69 | ◐ | ✓ | ✓ | – | ✓ | – | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | – |
| 70 | – | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 71 | ✓ | ✓ | ✓ | – | ✓ | – | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | ✓ | – |
| 72 | ✓ | – | – | ✓ | – | – | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | – |
| 73 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | – | – | – | – | ✓ | – |
| 74 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 75 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 76 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 77 | ✓ | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | ✓ | – |
| 78 | ✓ | – | – | – | ✓ | – | ✓ | ✓ | ✓ | – | – | ✓ | – | – | – | ✓ | – |
| 79 | ✓ | – | – | – | – | – | ✓ | ✓ | ✓ | – | – | ✓ | – | – | – | ✓ | – |
| 80 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | ✓ | – | – | ✓ | – | – | ✓ | ✓ | – |
| 81 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 82 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 83 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 84 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 85 | ✓ | – | – | – | – | – | ◐ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 86 | ✓ | – | – | – | – | – | ◐ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 87 | ✓ | – | – | – | – | – | ◐ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 88 | ✓ | – | ◐ | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 89 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 90 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 91 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 92 | ✓ | – | – | – | ◐ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 93 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 94 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 95 | ◐ | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | ✓ | ✓ | – |
| 96 | ✓ | – | – | – | – | – | – | ✓ | ✓ | – | – | – | – | – | – | ✓ | – |
| 97 | ◐ | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | ✓ | – |
| 98 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | ✓ | – |
| 99 | ✓ | – | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | – | – |
| 100 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | ✓ | – | – | – | ✓ | – |
| 101 | ✓ | – | ◐ | – | – | – | ◐ | – | – | – | – | – | – | – | – | ✓ | – |
| 102 | ✓ | – | – | – | – | – | ◐ | – | – | – | – | – | – | ✓ | – | – | – |
| 103 | ✓ | – | – | – | – | – | ◐ | ✓ | – | – | – | ✓ | – | – | – | – | – |
| 104 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 105 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 106 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 107 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 108 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 109 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 110 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 111 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | – | – | – | – | – | – | – |
| 112 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | – | – | ✓ | ✓ | – | – | ✓ | – | – |
| 113 | ✓ | – | ◐ | – | – | – | – | – | – | – | – | – | – | – | – | ✓ | – |
| 114 | ✓ | – | ✓ | – | ✓ | – | ✓ | ✓ | – | – | – | – | – | – | – | ✓ | – |
| 115 | ✓ | – | ✓ | – | ✓ | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 116 | ✓ | ✓ | ✓ | – | – | – | – | – | ✓ | – | ✓ | ✓ | – | – | ✓ | – | – |
| 117 | ✓ | – | ✓ | – | ✓ | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 118 | – | – | – | – | – | – | ✓ | – | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 119 | ✓ | – | ◐ | – | – | – | ◐ | ✓ | ✓ | – | – | ✓ | – | – | ✓ | – | – |
| 120 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 121 | ◐ | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 122 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| 123 | ✓ | – | – | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 124 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 125 | ✓ | – | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | – | – | ✓ | – | – | ✓ | – | – |
| 126 | ✓ | – | – | – | – | – | ✓ | ✓ | – | – | – | – | – | – | – | – | – |
| 127 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 128 | ✓ | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | ✓ | – | – | – | ✓ | – |
| 129 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 130 | ✓ | ✓ | ✓ | – | – | – | – | ✓ | – | – | – | – | – | – | – | – | – |
| 131 | ✓ | ✓ | ✓ | – | – | – | ✓ | ✓ | – | – | – | ✓ | – | – | ✓ | – | – |
| 132 | ✓ | – | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – | – |

**Column key:**

- **Base Dx** — Base Dx
- **Mets** — Metastasis
- **Stage** — Stage
- **Grade** — Grade
- **LN** — Lymph nodes
- **Others** — Others
- **-Omics** — -Omics
- **Drug** — Drug treatments
- **RT** — Procedures-radiation
- **Surg** — Procedures-surgery
- **Extent** — Extent
- **Dynamic** — Dynamic
- **Tx** — Treatment
- **OvDx** — Overarching Dx
- **Death** — Death
- **Comorb** — Other Conditions
- **Labs** — Lab tests

[↑ Back to top](#use-case-repository)

---

## Priority heatmap

The chart below shows the **proportion of the 132 use cases that need each data element**. 

<img width="785" height="666" alt="priority-heatmap" src="https://github.com/user-attachments/assets/f4b569cd-7d23-47f2-ad4b-5f19b400f53b" />

### How to read this

The color of each bar shows **how frequently that data element is needed across the 132 use cases**. We use this distribution to **prioritize what a dataset needs to have in order to be considered fit-for-purpose for oncology RWE**.

This is a **living analysis**. As more use cases are added and as the mix shifts toward different research questions with different data requirements, the relative priorities will move. The page will be refreshed periodically to reflect the current state of the repository.


[↑ Back to top](#use-case-repository)

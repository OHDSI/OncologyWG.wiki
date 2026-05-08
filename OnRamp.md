## Purpose of this document

The process of converting data to the OMOP CDM is thoroughly outlined in <a href="https://book.ohdsi.org">book.ohdsi.org</a> and precise instructions are given at <a href="https://ohdsi.github.io/CommonDataModel/">ohdsi.github.io/CommonDataModel</a>. While all standard rules still apply to cancer data, there are several additional instructions and conventions to be followed to ensure high-quality cancer real world data (RWD).

-> This document provides a summary of these standards for the ETL developer.

A corresponding guide exists for researchers.

---

## Difference between ETLing general patient and cancer data

Oncology is a branch of medicine that focuses on cancer, or malignant neoplasm, which is a disease in which some of the body's cells grow uncontrollably and can spread to other parts of the body.

-> This guideline does not apply to benign tumors (those which do not invade other tissue or spread) or borderline tumors.

While the OMOP CDM aims to model the whole patient experience during illness and interactions with the healthcare system, studying cancer demands an even higher level of standardization, including:

- Accurate cancer diagnoses
- Disease progression (disease dynamic attributes)
- Diagnostic findings
- Specific cancer treatments
- Treatment outcomes

While not part of cancer data directly, risk factors and comorbidities are also essential for cancer research and require a high quality of capture.

The first part of this document explains how you should represent data in the OMOP CDM, serving as a guide to the target model. The second part covers some common situations found in source data.

---

## General instructions

This guide builds on the general instructions of how to build an OMOP CDM Version 5.4, and all rules apply. But you must make special additional considerations for the `CONDITION_OCCURRENCE`, `MEASUREMENT`, `PROCEDURE_OCCURRENCE` and `EPISODE` tables.

For each table, only fields requiring further attention are discussed. Do not interpret that any fields not discussed in this guide can be omitted from the model.

-> Cancer is a dynamic disease, but relevant time frames are days, weeks and months, not minutes and hours. Therefore, fill the generic datetime with the equivalent of date fields.

Type Concepts are discussed in Section Data Sources. Generally, refrain from writing records with flavors of NULL (e.g. "N/A", "Not recorded", "Unknown"). If you are not sure about a particular record contact `oncology@ohdsi.org` or inquire through a post in the OHDSI Forum.

---

## Conditions

Generally, conditions are fully pre-coordinated concepts of the Condition domain, combining different attributes such as signs, symptoms, cause, severity, temporal context (acute or chronic), pathological process, finding site etc.

-> Conditions are precoordinated combinations of histology and primary topography.

Histology is also called "morphology", and topography is also called "finding site" or "topology".

-> Not all combinations of histology and topography are biologically possible.

When cancers spread (metastasize), they can manifest in many different topographies, usually called metastases or secondary malignant neoplasms.

-> Condition topographies are only those of the primary cancer.

For the correct representation of metastases see below.

---

<table>
<tr>
<td>
<h3>ETL guideline for Conditions</h3>
When writing CONDITION_OCCURRENCE records, you will come across the following mapping scenarios for the condition_concept_id field:

<ol>
<li><b>Map to cancer condition</b><br>
If your data have source codes or unstructured free text fields, try mapping them to proper cancer conditions (those with histology and topography), before you revert to one-legged or shallow concepts.</li>

<li><b>Combine histology and topography concepts to proper cancer condition</b><br>
In many source data, histology and topography records are provided separately and no proper cancer diagnosis is given. In these cases, it is up to you to generate the condition concepts by combining the components.</li>

<li><b>Split extra attributes from conditions beyond histology and topography</b><br>
Many source data contain condition concepts or free diagnosis text listing more attributes than histology and topography. You must split them off and write only the proper cancer condition concept.</li>
</ol>
</td>
</tr>
</table>

---

## Notes on GitHub compatibility

The imperative guidance statements beginning with the arrow symbol are kept inline using normal Markdown text:

```text
-> Conditions are precoordinated combinations of histology and primary topography.
```

ASCII-safe arrows are used to avoid GitHub encoding problems.

Only the original one-cell Word tables (typically beginning with "ETL guideline for ...") are converted into boxed HTML table sections.

---

## Observations

Observations have no special relevance to cancer, except that they contain concepts denoting histology and topography (see above).

Topography of cancers are often defined from surgical specimen, which can be recorded in the `SPECIMEN` table. For recording topography information, do not use this mechanism.

**-> Histology and Topography concepts must be recorded in the SNOMED or ICDO3 vocabularies.**

Histology concepts have domain `Observation` and concept classes `Morph Abnormality` and `ICDO Histology`, respectively. Topography concepts have domain `Spec Anatomical Site` and concept classes `Body Structure` and `ICDO Topography`, respectively.

<table>
<tr>
<td>
<h3>ETL guideline for Observations</h3>

In your source data, you will find histology or topography information:

<ul>
<li>As a direct histology or topography record</li>
<li>As part of the cancer condition record</li>
<li>Inside some unstructured text containing a surgery, imaging or pathology report</li>
</ul>

**-> Do not derive histology and topography information from Cancer Condition records in the source.**

However, if you have this information in the source, duplication with Condition is no problem.

Map histology and topography information to the most granular concepts and record it in the `OBSERVATION` table.

**-> Do not record topography information in the `SPECIMEN` table.**
</td>
</tr>
</table>

---

## Measurements

Cancers are not a single disease. They are very different with respect to prognosis, treatment and outcomes, which all depend on their attributes called "cancer modifiers". These must be recorded in the `MEASUREMENT` table.

Cancer modifiers are often documented during diagnostic processes (such as imaging, pathology, or biomarker tests) and may be recorded separately from the primary cancer diagnosis.

**-> A link between a cancer modifier and its primary condition record is optional.**

---

## Metastases

Metastasis refers to the spread of cancer; once it is discovered, it becomes the main factor affecting both the treatment approach and disease prognosis.

**-> Do not record absence of metastasis until the first occurrence. Do record absence of metastases after the first occurrence.**

Metastases can be recorded as specific concepts, or as part of a stage.

**-> Do not infer Metastasis records from Stages. Do not resolve contradictions between Metastasis and Stage records.**

Only use information from the source data.

**-> Metastases must be recorded in the Cancer Modifier vocabulary.**

<table>
<tr>
<td>
<h3>ETL guideline for Metastases</h3>

In your source data, you will find metastasis information:

<ul>
<li>As a direct metastasis record</li>
<li>As a separate diagnosis record</li>
<li>Inside unstructured surgery, imaging or pathology reports</li>
<li>As part of a complex cancer diagnosis</li>
</ul>

Map this information to the most granular Cancer Modifier concept of concept class `Metastasis` and record it in the `measurement_concept_id` field of the `MEASUREMENT` table.

Use `Positive`, `Negative` or `Equivocal` in `value_as_concept_id`.

The first record in the patient must be a positive record.

Do not write negative or equivocal metastasis records before a prior positive record exists.
</td>
</tr>
</table>

---

## Procedures, including Drug Treatments

Procedures are records of activities or processes ordered by, or carried out by, a healthcare provider on the patient with a diagnostic or therapeutic purpose.

**-> Diagnostic procedures in cancer are handled no differently than in the general OMOP CDM.**

There are several therapeutic procedures, or treatments, in cancer.

**-> There is no standard method to infer that a surgery is treating a cancer condition.**

**-> At present, we do not have a system for recording detailed radiation field and dose information.**

Drug therapy consists of chemotherapy, targeted therapy, immunotherapy and hormone therapy.

**-> Drug classifications must be recorded as Procedures.**

Investigational therapies are given as part of clinical trials.

**-> Treatments administered as part of clinical trials without detail must be recorded as Procedures.**

<table>
<tr>
<td>
<h3>ETL guideline for Procedures</h3>

Write Procedure records according to the general OMOP CDM instructions.

Special cancer therapy should be handled as follows:

<ul>
<li>Record bone marrow transplantation as `Transplantation of bone marrow` and its descendants.</li>
<li>For drug therapy, use `Chemotherapy`, `Immunological therapy`, `Targeted chemotherapy for cancer`, `Hormone therapy` or descendants.</li>
<li>If the source contains administration of individual drugs, record them in `DRUG_EXPOSURE`.</li>
<li>For patients participating in clinical trials without specific treatment information, record `Clinical drug trial`.</li>
</ul>
</td>
</tr>
</table>

---

## Episodes

Episodes aggregate lower-level clinical events into higher-level abstractions representing clinically and analytically relevant disease phases, outcomes and treatments.

**-> Episodes must be recorded in the Episode vocabulary.**

There are four types of Episodes:

- Disease Episodes
- Disease Dynamic Episodes
- Disease Extent Episodes
- Treatment Episodes

<table>
<tr>
<td>
<h3>ETL guideline for Disease Episode</h3>

Place the concept `Disease Episode` into `episode_concept_id`.

Copy the `condition_start_date` field of the first `CONDITION_OCCURRENCE` record into `episode_start_date`.

Connect the first occurrence record to this Episode through a record in the `EPISODE_EVENT` table.

Leave `episode_parent_id` and `episode_number` as `NULL`.
</td>
</tr>
</table>

<table>
<tr>
<td>
<h3>ETL guideline for Treatment Episode</h3>

Start creating Treatment Episodes after all OMOP event tables and Disease Episodes are in place.

**-> Precise Episode start and end dates are very important for many cancer use cases.**

For `Cancer Surgery`, `Cancer Radiotherapy` and `Cancer Drug Treatment` Episodes, copy the content of the `procedure_concept_id` field.

For `Treatment Regimen` and `Treatment Cycle` Episodes use concepts from the HemOnc vocabulary and Regimen class.

**-> Surgery, Radiotherapy and Drug Treatment Episodes can overlap with each other and with Regimen and Cycle Episodes. Regimen Episodes must not overlap with each other.**

**-> A Regimen must contain all its cycles. There must not be Cycle Episodes free floating or stretching beyond the start and end date of a Regimen Episode.**
</td>
</tr>
</table>
 
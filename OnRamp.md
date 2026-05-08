# ETLer

## Purpose of this document

The process of converting data to the OMOP CDM is thoroughly outlined in `book.ohdsi.org` and precise instructions are given at `ohdsi.github.io/CommonDataModel`. While all standard rules still apply to cancer data, there are several additional instructions and conventions to be followed to ensure high-quality cancer real world data (RWD).

ΓåÆ This document provides a summary of these standards for the ETL developer.

A corresponding guide exists for researchers.

---

## Difference between ETLing general patient and cancer data

Oncology is a branch of medicine that focuses on cancer, or malignant neoplasm, which is a disease in which some of the bodyΓÇÖs cells grow uncontrollably and can spread to other parts of the body.

ΓåÆ This guideline does not apply to benign tumors (those which do not invade other tissue or spread) or borderline tumors.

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

ΓåÆ Cancer is a dynamic disease, but relevant time frames are days, weeks and months, not minutes and hours. Therefore, fill the generic datetime with the equivalent of date fields.

Type Concepts are discussed in Section Data Sources. Generally, refrain from writing records with flavors of NULL (e.g. "N/A", "Not recorded", "Unknown"). If you are not sure about a particular record contact `oncology@ohdsi.org` or inquire through a post in the OHDSI Forum.

---

## Conditions

Generally, conditions are fully pre-coordinated concepts of the Condition domain, combining different attributes such as signs, symptoms, cause, severity, temporal context (acute or chronic), pathological process, finding site etc.

<table>
<tr>
<td>
Conditions are precoordinated combinations of histology and primary topography.
</td>
</tr>
</table>

Histology is also called "morphology", and topography is also called "finding site" or "topology".

<table>
<tr>
<td>
Not all combinations of histology and topography are biologically possible.
</td>
</tr>
</table>

When cancers spread (metastasize), they can manifest in many different topographies, usually called metastases or secondary malignant neoplasms.

<table>
<tr>
<td>
Condition topographies are only those of the primary cancer.
</td>
</tr>
</table>

For the correct representation of metastases see below.

---

## ETL guideline for Conditions

<table>
<tr>
<td>
<b>ETL guideline for Conditions</b><br><br>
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
ΓåÆ Conditions are precoordinated combinations of histology and primary topography.
```

GitHub supports Unicode arrows correctly, so there is no need to convert these into HTML.

Only the original one-cell Word tables (typically beginning with "ETL guideline for ...") are converted into boxed HTML table sections.
 
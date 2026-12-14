# Regulatory indications vs OnRamp

**Explorer:** https://ohdsi.github.io/OncologyWG/regulatory-indications/

*Work in progress.*

## Why this matters

Regulatory indications provide a way to systematically assess the clinical data requirements for oncology research. Each indication defines a patient population based on cancer type, stage or extent of disease, biomarkers, prior treatments, and other eligibility criteria. To identify these populations in OMOP-based research, the relevant clinical characteristics need to be represented in the CDM.

We reviewed FDA oncology indications from 2000 to 2026 and EMA oncology indications, identified the data elements needed to define each patient population, and assessed whether they can be represented using the current OMOP CDM and Oncology OnRamp conventions.

The goal is to identify gaps in the current conventions and help prioritize areas for further development.

## What is counted

- **FDA:** 656 indications from oncology and hematologic malignancy approval notices, January 2000 to December 2026. Conversions from accelerated to regular approval (37) are excluded because they do not define new patient populations.
- **EMA:** 629 indications from centrally authorised oncology products (EPAR data and SmPCs).

## How ready is OMOP?

Each required data element was assessed using the six OnRamp statuses: Available, Derivable in analysis, Partial, Convention needed, Not available, and Not relevant.

Based on these assessments, indications were grouped into three categories:

- **Ready now:** All required data elements can be represented using existing OMOP conventions.
- **Ready with work:** No required elements are classified as unavailable, but at least one requires derivation during analysis, is partially represented, or needs an additional convention.
- **Not yet possible:** At least one required element cannot currently be represented using the assessed OMOP conventions.

| | Ready now | Ready with work | Not yet possible |
|---|---|---|---|
| FDA | 60/656 (9%) | 468/656 (71%) | 128/656 (20%) |
| EMA | 87/629 (14%) | 525/629 (83%) | 17/629 (3%) |

Only 9% of FDA and 14% of EMA indications have all required data elements represented under the current conventions. For most indications, additional derivation or convention development is needed.

**These categories assess the ability to represent the required information in OMOP, not whether that information is available or sufficiently complete in a particular database.** Data availability, quality, and fitness for use need to be assessed separately.

## Where are the gaps?

![Which data elements can OMOP represent for regulatory indications?](https://ohdsi.github.io/OncologyWG/regulatory-indications/figures/readiness-by-group.png)

The [explorer](https://ohdsi.github.io/OncologyWG/regulatory-indications/) provides the details behind this figure, including the data elements required for each indication, their OnRamp status, elements that cannot currently be represented, and areas requiring additional conventions. It also shows approval pathways over time and, for each biomarker requirement, the measurement, cutoff, test, and specific gaps in OMOP representation.

These findings can help the Oncology WG identify and prioritize gaps in existing conventions and track progress as the OnRamp and OMOP standards are updated.

## Sources

- FDA oncology and hematologic malignancy approval notifications
- FDA list of authorized companion diagnostic devices
- EMA medicines data (EPAR) and product SmPCs
- OHDSI Oncology [OnRamp](https://github.com/OHDSI/OncologyWG/wiki/OnRamp)

Questions, corrections, and suggestions can be discussed during Oncology WG meetings or submitted as issues in this repository.

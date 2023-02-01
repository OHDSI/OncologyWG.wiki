# Oncology in OMOP
OMOP does not have a formal concept of "module", but we use the term to refer to a collection of resources that are necessary to ingest, represent, and analyze oncology-specific data.

## Oncology-Pertinent OMOP Resources
### OMOP Vocabularies

* [OMOP Genomic](https://athena.ohdsi.org/search-terms/terms?vocabulary=OMOP+Genomic)
* [Cancer Modifier](https://athena.ohdsi.org/search-terms/terms?vocabulary=Cancer+Modifier)
* [ICDO3](https://athena.ohdsi.org/search-terms/terms?vocabulary=ICDO3)

### Oncology-specific ETL Resources

* EHR ETL
  > EHR-specific ETL code to ingest data from EHR Oncology modules
  * EPIC Beacon
  * Cerner Oncology
* NAACCR Cancer Registry ETL
  > Maps NAACCR-compliant registry reporting files to OMOP using cancer-pertinent vocabularies and conventions
* Regimen Finder
  > Operates on populated DRUG-EXPOSURE table containing anti-neoplastic drugs to construct treatment episodes in the EPISODE and EPISODE_EVENT tables

### OMOP Oncology Mapping Conventions

# Oncology Data Features

Oncology data differs from non-oncology healthcare data in several ways, which surface in the three high-level oncology data "buckets": diagnosis, treatment, and outcomes.

## Diagnosis

Cancer diagnosis is a complex concept that includes many data fields. These include:
* separate clinical and pathological staging of
  * tumor extent
  * lymph node involvement
  * metastatic status
* "group stage" derived from the former using cancer-type-specific algorithms
* body site
* tumor histology
* proteomic, genetic, and genomic biomarkers

In addition, cancer is unlike chronic disease in that it is episodic. A cancer patient can experience discrete episodes of initial diagnosis/active disease; remission; progression; recurrence; and metastasis. Common questions in cancer research require ascertainment of these episodes to inform such questions as time to progression.

Oncology use cases were a key driver of the adoption of the EPISODE and EPISODE_EVENT tables in the OMOP CDM. One use is the representation of cancer episodes, as described above, with defined start and end dates and 

OMOP Oncology can map this data from an EHR like other conditions represented by ICD or similar codes. However, EHR diagnosis codes do not represent the richness of diagnosis described above. The gold standard for oncology diagnosis data is the cancer registry. Thus OMOP Oncology provides ETL tools for both EHR data and cancer registry data.

Cancer registry data tools are initially focused on the [NAACCR](https://www.naaccr.org/) (North American Association of Central Cancer Registries) data standard, which in turn relies on [ICD-O-3](https://www.who.int/standards/classifications/other-classifications/international-classification-of-diseases-for-oncology) (International Classification of Diseases for Oncology, 3rd Edition). ICD-O-3 is represented in the OMOP vocabularies "ICDO3" ([Athena link](https://athena.ohdsi.org/search-terms/terms?vocabulary=ICDO3)) and "Cancer Modifier" ([Athena link](https://athena.ohdsi.org/search-terms/terms?vocabulary=Cancer+Modifier)).

The OMOP approach for treatment data is:

1. Ingest EHR diagnosis data using the usual OMOP conventions
2. If available, ingest cancer registry data
3. Identify and create cancer EPISODEs in the EPISODE table

## Treatment

Cancer treatment is also significantly different from treatment for acute or chronic disease and thus requires special representation in OMOP.  Cancer treatment typically consists of one or more of medication, radiation, and surgery. Cancer medications are typically administered as regimens of multiple drugs, often with different schedules per drug over multiple cycles.

The OMOP approach for treatment data is:

1. Ingest cancer-related medication events into DRUG_EXPOSURE
2. Identify regimens and create EPISODEs and EPISODE_EVENTS
3. Associate treatment EPISODES with cancer EPISODES

## Outcome



Current draft:
[documentation Onc V 1.1.docx](https://github.com/OHDSI/OncologyWG/files/10065569/documentation.Onc.V.1.1.docx)

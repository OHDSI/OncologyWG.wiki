

## Oncology WG

###   Problem Space, Goal

In a typical observational study, definition of study population (cohort), exposures and outcomes are usually based on diagnostic codes in addition to drug exposure, procedure occurrence or lab measurements. For cancer studies, this information is typically not sufficient, as more details are required for the proper identification of the study population, treatment and subsequent outcomes. 

Appropriate characterization of cancer requires details such as anatomical site, morphology, local penetration, affected lymph nodes, metastatic spread, biomarkers and disease staging and grading. In a typical observational data sources the necessary level of detail is not regularly present. Patient results from diagnostic procedures are collected but may not be available within the given data source or what is collected cannot appropriately serve as a surrogate for the above attributes. Correct identification of cancer treatment regimens also tends to be more complex compared to other disease modalities within observational data. Most cancer treatments are administered in chemotherapy regimens with complex dosing and scheduling in multiple cycles and are often combined with targeted therapies, immunotherapies, surgery or radiotherapy. None of these attributes follow standard definition to be applied to observational data, as most regimens are personalized to the individual patient need, making a priori standardized definitions more complex. Additionally, clinically relevant information on disease, treatment and outcomes that appropriately reflects a patient’s journey including information on time of diagnosis, response to treatments, time to treatment failure, disease progression, recurrence and (disease free and overall) survival requires data abstraction and is rarely available in the source data and has not been traditionally supported in OMOP CDM.

Oncology Module of the OMOP CDM aims to provide foundation for representing cancer data at the levels of granularity and abstraction required to support observational cancer research. 

The Module has been tested in EHR and Cancer Registry data against a number of typical use cases. (link to testing)

(Placeholder) 
MISSION: Extend OMOP CDM/Vocabulary and OHDSI analytic platform to support observational cancer research.

###   Subgroups & Meeting Schedule


subgroup|schedule|meeting details|meeting notes
:------------------|:--------------------------|:------------|:--------------------
|Development|Wed 10AM EST|[link](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:oncology:development_schedule)|[link](Development-Subgroup-Meeting-Notes)
|CDM/Vocabulary|Thu 10AM EST|[link](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:oncology:vocabulary_schedule)|[link](CDM-Vocabulary-Subgroup-Meeting)
|Outreach/Research|Tue 10PM EST (1st & 3rd)|[link](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:oncology:outreach_schedule)|[link](Outreach-Research-Subgroup-Meeting-Notes)
|Genomic|Fri 9AM EST|[link](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:oncology:genomic_schedule)|[link](Genomic-Subgroup-Meeting-Notes)

###   Roadmap


// TODO: Description of what we've accomplished and plan to accomplish, specify what we are currently working on. (Another table here?)

***

## Contents


#### [CDM Extension ](CDM-Extension)

*  [Installation](CDM-Extension-Installation)

*  [Data Model](CDM-Extension#Data-Model)
    * [Cancer Representation](CancerModelsRepresentation)
    * [CONCEPT_NUMERIC](Concept_Numeric)
    * [MEASUREMENT](Measurement)
    * [EPISODE](Episode)
    * [EPISODE_EVENT](Episode_event)
 
*  [Vocabularies](Vocabularies)
    * [ICD-O](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:icdo3)
    * [NAACCR](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:NAACCR)
    * [HemOnc](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:HemOnc)
    * [_CAP_](CAP)




#### [ETL](ETL)
*  [Developer Guidelines](Developer-Guidelines)
    * [??]()
    * [Derivation of Episodes]()
      * [Chemotherapy Regimen]()
      * [Treatment Courses]()
      * [Disease Episodes]()

*  [NAACCR ETL](NAACCR-ETL)
    * [Crosswalk to OMOP](naaccr-crosswalk)
    * [Walkthrough](NAACCR-ETL#Walkthrough)

#### [Analysis](Analysis)
#### [Data Quality](Data-Quality)

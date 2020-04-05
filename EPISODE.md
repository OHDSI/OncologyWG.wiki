The EPISODE table aggregates lower-level clinical events (VISIT_OCCURRENCE, DRUG_EXPOSURE, PROCEDURE_OCCURRENCE, DEVICE_EXPOSURE) into a higher-level abstraction representing clinically and analytically relevant disease phases/outcomes and treatments.  The [EPISODE_EVENT](https://github.com/OHDSI/OncologyWG/wiki/EPISODE_EVENT) table connects qualifying clinical events (VISIT_OCCURRENCE, DRUG_EXPOSURE, PROCEDURE_OCCURRENCE, DEVICE_EXPOSURE) to the appropriate EPISODE entry. 

Field Name| Required| Datatype| Field Description
:------------------|:--------------------------|:------------|:--------------------
episode_id|Yes|bigint|A unique identifier for each Episode event.
person_id|Yes|bigint| A foreign key identifier to the Person who is experiencing the episode. The demographic details of that Person are stored in the PERSON table.
episode_concept_id|Yes|integer|A foreign key that refers to a Standard Concept identifier in the Standardized Vocabularies belonging to the 'Episode' domain.
episode_start_datetime|Yes|datetime|The date and time when the Episode begins.
episode_end_datetime|No|datetime|The date when the instance of the Episode is considered to have ended.
episode_parent_id|No|bigint|A foreign key that refers to a parent Episode entry representing an entire episode if the episode spans multiple cycles.
episode_number|No|integer|An ordinal count for an Episode that spans multiple times.
episode_object_concept_id|Yes|integer|A foreign key that refers to a concept identifier in the Standardized Vocabularies describing the disease, treatment, or other abstraction that the episode describes.  Episode entries from the 'Disease Episode' concept class should have an episode_object_concept_id that comes from the Condition domain.  Episode entries from the 'Treatment Episode' concept class should have an episode_object_concept_id that comes from the 'Procedure' or 'Regimen' domain.
episode_type_concept_id|Yes|integer|A foreign key to the predefined Concept identifier in the Standardized Vocabularies reflecting the source data from which the Episode was recorded, the level of standardization, and the type of occurrence. These belong to the 'Episode Type' vocabulary.
episode_source_value|No|varchar(50)|The source code for the Episdoe as it appears in the source data. This code is mapped to a Standard Condition Concept in the Standardized Vocabularies and the original code is stored here for reference.
episode_source_concept_id|No|integer|A foreign key to an Episode Concept that refers to the code used in the source.

### Conventions

No.| Convention Description|
------------------|--------------------------|
1|Valid Episode Concepts belong to the 'Episode' domain.|
1|
Standard Visit Concepts are defined hierarchically, rolling up into 12 top concepts:

    581478 "Ambulance Visit"
    38004193 "Case Management Visit"
    262 "Emergency Room and Inpatient Visit"
    9203 "Emergency Room Visit"
    581476 "Home Visit"
    38004311 "Inpatient Hospice"
    9201 "Inpatient Visit"
    32036 "Laboratory Visit"
    42898160 "Non-hospital institution Visit"
    9202 "Outpatient Visit"

Note that there is a combined "ER and Inpatient Visit" because it is close to impossible to separate the two in many EHR system.
|
2|The relationship between a disease episode and treatment episodes can be represented by the self-referencing foreign key column EPISODE.episode_parent_id.|
3|A treatment EPISODE can be delivered at regular intervals, cycles or fractions.  The parent-child relationship between a treatment episode and its constituent treatment cycles can be represented by the self-referencing foreign key column EPISODE.episode_parent_id. |
4|Some episodes may not have links to any underlying clinical events. For such episodes, the EPISODE_EVENT table is not populated.|




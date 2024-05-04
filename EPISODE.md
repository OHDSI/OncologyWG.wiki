**Table description**
The EPISODE table aggregates lower-level clinical events (CONDITION_OCCURRENCE, DRUG_EXPOSURE, PROCEDURE_OCCURRENCE, DEVICE_EXPOSURE) into a higher-level abstraction representing clinically and analytically relevant disease phases/outcomes and treatments.  The [EPISODE_EVENT](https://github.com/OHDSI/OncologyWG/wiki/EPISODE_EVENT) table connects qualifying clinical events (CONDITION_OCCURRENCE, DRUG_EXPOSURE, PROCEDURE_OCCURRENCE, DEVICE_EXPOSURE) to the appropriate EPISODE entry. 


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
_**Disease Episodes**_
**Episode of care:**
Describes anything related to the disease and spans all events related to a primary cancer diagnosis. Episode of care starts at day of the first recorded condition except unconfirmed rule out diagnosis. No end date is necessary for episode of care unless the patient dies. In that case, date of death will be the used as episode end date. Episode of care is the Parent Episode for the other Disease Episodes such as Disease Extent and Disease Dynamic and is always present. Use [Disease Episode](https://athena.ohdsi.org/search-terms/terms/32533) for episode_concept_id. For episode_object_concept_id, we recommend rolling up diagnosis information to the level of SNOMED that corresponds to ICD-10 categories. 

**Dynamic Episode**
A Disease Dynamic episode describes represents a period of time of consistent status of cancer. These should be either taken from the source or abstracted from the charts. We recommend the following convention and definitions for each Dynamic Episode: 
Disease Dynamic episode starts at day of Cancer Modifier indicating a material change in the disease status or Surgery. When the disease dynamic starts with surgery, the dynamic will be set to "remission", surgery report indicates otherwise.
The episode_concept_id should be populated with a value from the [Disease Dynamic Concept Class](https://athena.ohdsi.org/search-terms/terms?conceptClass=Disease+Dynamic). Disease Dynamic episode ends at the start date of a new Disease Dynamic or Treatment Episode. If the Treatment Episode starts the same day as the Dynamic Episode, the Dynamic Disease episode is one day long. If the patient dies, date of death will be used as Dynamic Disease episode_end_date. 	

**Extent Episode**
Disease Extent describes how far the cancer has spread. Similar to Disease Dynamic episodes, Extent episodes should be either taken from the source or abstracted from the charts. We recommend the following convention and definitions for each Dynamic Episode:
Disease Extent episode starts at day of Cancer Modifier indicating a new disease extent: 
1. Metastatic Extent starts at the first occurrence of a metastasis, distant lymph node or staging/grading Cancer Modifier indicating metastatic disease. 
1. Invasive Extent starts at the first occurrence of invasion/extension, local lymph node or staging/grading Cancer Modifier indicating invasive disease. 
1. Confined Extent starts at the first occurrence of Cancer Modifier that does not indicate the start of the other two extents. 	
Disease Extent episode ends at the start of a different disease extent episode. If the patient dies, date of death will be used as Disease Extent Episode end date. 	
The episode_concept_id should be populated with a value from the [Disease Extent Concept Class](https://athena.ohdsi.org/search-terms/terms?conceptClass=Disease+Extent).

_**Treatment Episode**_
Treatment episode starts (i) at start of Drug Exposure, or (ii) at day of Procedure Occurrence and ends (i) at end of Drug Exposure, or (ii) at day of Procedure Occurrence. @@Conventions on how to populate episode_concept_id and episode_object_concept_id and will be available soon.@@

***



No.| Convention Description|
------------------|--------------------------|
1|Valid Episode Concepts belong to the 'Episode' domain.|
2|Standard Episode Concepts are categorized by concept class:<br><ul><li>Disease Episode<ul><li>32528 "Disease First Occurrence"</li><li>32529 "Disease Recurrence"</li><li>32530 "Disease Remission"</li><li>32677 "Disease Progression"</li></ul></li><li>Treatment Episode<ul><li>32531 "Treatment Regimen"</li><li>32532 "Treatment Cycle"</li></ul><li>Episode of Care<ul><li>32533 "Episode of Care"</li></ul>|
3|The relationship between a disease episode and treatment episodes can be represented by the self-referencing foreign key column EPISODE.episode_parent_id.|
4|A treatment EPISODE can be delivered at regular intervals, cycles or fractions.  The parent-child relationship between a treatment episode and its constituent treatment cycles can be represented by the self-referencing foreign key column EPISODE.episode_parent_id. |
5|Some episodes may not have links to any underlying clinical events. For such episodes, the EPISODE_EVENT table is not populated.|


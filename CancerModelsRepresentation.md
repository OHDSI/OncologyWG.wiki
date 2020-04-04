### Representation of Cancer Diagnosis

The **Cancer Diagnostic Model in the OMOP vocabulary** is comprised of:
* **Cancer diagnosis** (condition), a combination of histology (morphology) and topography (anatomic site). 
* **Diagnostic schema**, a group of cancer diagnoses with similar diagnostic features.
* **Diagnostic modifiers**, a set of diagnostic features that define a group of cancer diagnoses. These include stage, grade, laterality, genomic biomarkers, and other attributes. 

![CancerRepresenation](https://user-images.githubusercontent.com/57408355/76053847-9c1c5380-5f3c-11ea-8ac2-4efbcc4ee66e.png)

//Links to various schemas and their attributes and diagnoses 

***

### **Cancer Diagnosis representation in the OMOP CDM:**

* **Cancer diagnosis** is stored in the Condition_Occurrence table
* **Diagnostic modifiers** are stored in the Measurement table. They are explicitly linked to the cancer diagnosis record in the Condition_Occurrence via modifier_of_event_id and modifier_of_field_concept_id fields: modifier_of_event_id contains value of the respective condition_occurrence_id. Modifier_of_field_concept_id contains concept for the condition_occurrence_id field (1147127).

![CancerDxRepresentation](https://user-images.githubusercontent.com/57408355/76053733-2912dd00-5f3c-11ea-9ae5-0e3d95aef79d.png)

![CancerDxOMOPexample](https://user-images.githubusercontent.com/57408355/76053666-f8cb3e80-5f3b-11ea-895a-f4375686b43f.png)


ETL instructions are available here: [Oncology ETL](https://github.com/OHDSI/OncologyWG/wiki/ETL)

***

### **Representation of Cancer Treatments**
//ADD Details

### **Representation of Disease and Treatment Episodes**
Clinically and analytically relevant representation of cancer diagnoses, treatments, and outcomes requires data abstraction. Examples include 'Disease First Occurrence', 'Disease Recurrence', 'Treatment Regimen, and 'Treatment Cycle'.



Disease Remission

![CancerRepresentation](https://user-images.githubusercontent.com/57408355/76054020-354b6a00-5f3d-11ea-8107-ec3ce45370f0.png)

* **Disease and treatment episodes** are represented in the Episode table described below:

Field Name| Required| Datatype| Field Description
:------------------|:--------------------------|:------------|:--------------------
episode_id|Yes|bigint|A unique identifier for each Episode event
person_id|Yes|bigint| foreign key identifier to the Person who is experiencing the episode. The demographic details of that Person are stored in the PERSON table.
episode_concept_id|Yes|integer|A foreign key that refers to a Standard Concept identifier in the Standardized Vocabularies belonging to the 'Episode' domain.
episode_start_datetime|Yes|datetime|The date and time when the Episode begins.
episode_end_datetime|No|datetime|The date when the instance of the Episode is considered to have ended.
episode_parent_id|No|bigint|A foreign key that refers to a parent Episode entry representing an entire episode if the episode spans multiple cycles.
episode_number|No|integer|An ordinal count for an Episode that spans multiple times.
episode_object_concept_id|Yes|integer|A foreign key that refers to a concept identifier in the Standardized Vocabularies describing the disease, treatment, or other abstraction that the episode describes.  Episode entries from the 'Disease Episode' concept class should have an episode_object_concept_id that comes from the Condition domain.  Episode entries from the 'Treatment Episode' concept class should have an episode_object_concept_id that some from the 'Procedure' or 'Regimen' domain.
episode_type_concept_id|Yes|integer|A foreign key to the predefined Concept identifier in the Standardized Vocabularies reflecting the source data from which the Episode was recorded, the level of standardization, and the type of occurrence. These belong to the 'Episode Type' vocabulary
episode_source_value|No|varchar(50)|The source code for the Episode as it appears in the source data. This code is mapped to a Standard Condition Concept in the Standardized Vocabularies and the original code is stored here for reference.
episode_source_concept_id|No|integer|A foreign key to a Episode Concept that refers to the code used in the source.


***
//Detailed explanation of concepts, parent episode, episode number.

![trtEpisode](https://user-images.githubusercontent.com/57408355/76054102-82c7d700-5f3d-11ea-988b-82fec7919989.png)

* **Episode modifiers**
Episode modifiers are very similar to condition and procedure modifiers. For example, ‘First disease occurrence’ of ‘Carcinoma of breast’ will have stage, grade, and other attributes of the ‘Carcinoma of breast’. However, these will be clean modifiers.
 
* **Connection between episodes and lower level events** (e.g. conditions, procedures, drugs) are represented in the linking Episode_Event table. In this table: event_id contains value of the respective lower level event (e.g. condition_occurrence_id) and ;episode_event_field_concept_id field contains concept for the corresponding field (e.g. concept ID 1147127 for ‘condition_occurrence_id field’).

![EpisodeLowerlever](https://user-images.githubusercontent.com/57408355/76054164-c0c4fb00-5f3d-11ea-9a36-b873ed92cb94.png)

* **Episode derivation** may be accomplished by
  * Direct extraction from the source data (e.g. first disease occurrence extracted from Tumor Registry)  
  * Algorithmic derivation from the lower level events (e.g. conditions, procedures, drugs) post ETL into OMOP CDM

//TO DO Link to Extraction of First Disease Occurrence and First Treatment Course from Tumor Registry

//TO DO Link to Derivation of chemotherapy regimens


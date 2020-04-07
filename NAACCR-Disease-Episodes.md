### Derivation of Episodes
Episodes are clinically and analytically relevant episodes of disease and treatment. Examples include first 'Disease Fkirst Ocurrence', 'Disease Remission', 'Disease Progression', stable disease,  treatment cycle, treatment regimen. Disease and treatment episodes are represented in the Episode table (link to the table). If known, connection between disease/treatment episodes and lower level events (conditions, procedures, drugs) can be stored in the Episode_Event table (link to the table). More details are available here: https://github.com/OHDSI/OncologyWG/wiki/CancerModelsRepresentation.

Episodes can be derived algorithmically pre- or post-ETL or extracted from the source data directly (e.g. Tumor Registry). Currently available is post-ETL derivation of first disease occurrence and first treatment and algorithmic derivation of chemotherapy regimens from individual medication records. They are described in this section.
We seek data scientists and developers to develop advanced tools for derivation of disease and treatment episodes and outcomes from lower-level events.

### Derivation of Disease Episodes
Derivation of the first disease occurrence depends on the data source. The algorithm described below is for post-ETL derivation from the US Tumor Registries given that the first occurrence is explicitly marked as such. 

1. Add an Episode record from Condition_Occurrence based on the First Occurrence modifier

   a) Link patient’s **_Condition_Occurrence_** record and to the **_Measurement_** record with

      **_Measurement_Concept_ID_** = **_32528_** (_‘First disease occurrence’_) and 

      **_Measurement_Type_Concept_ID_**  = (_‘Tumor registry’_)


![1a](https://user-images.githubusercontent.com/57408355/76823443-9f3ffb00-67ea-11ea-8254-78be564fda99.png)
   
   b) Add an **_Episode_** record and populate it from the following fields from the **_Condition_Occurrence_** record identified in Step 1a:

   i. **_condition_person_ID_** -> **_episode_person_ID_** 
  
   ii. **_condition_start_datetime_** -> **_episode_start_datetime_**
   
   iii. **_condition_concept_id_** -> **_episode_object_concept_id_**
   
   iv. **_condition_type_concept_id_** -> **_episode_type_concept_id_**
    
   v. **_32528_** _(‘Disease First Occurrence’)_ -> **_episode_concept_id_**
   
   vi. **_1_** -> **_episode_number_**


![1b](https://user-images.githubusercontent.com/57408355/76823442-9f3ffb00-67ea-11ea-8fff-c038d0a693cc.png)

2. Add an **_Episode_Event_** record to connect **_Episode_** and **_Condition_Occurrence_** records from Step 1 and populate it as follows:

   i. **_episode_id_** -> **_episode_id_**

   ii. **_condition_occurrence_ID_** -> **_episode_event_event_id_**

   iii. and **_‘1147127’_** that is a concept for _'condition_occurrence.condition_occurrence_id'_ -> **_episode_event_field_concept_id_**

![2](https://user-images.githubusercontent.com/57408355/76823440-9ea76480-67ea-11ea-9b0c-6c2b63333f87.png)

3. Add a set of “clean” **_Episode_** modifiers into **_Measurement_** table based on the **_Condition_Occurrence_** modifiers. There should be only one diagnostic modifier of a kind associated with a disease episode. If there are multiple modifiers (e.g. repeated measurements of the same modifier) associated with a condition occurrence, only one modifiers should be selected. It could be based on the most recent date, data source, or other information. 

   a) Link patient’s **_Episode_Event_**, **_Episode_**, **_Condition_Occurrence_** and **_Measurement_** records 

![3a](https://user-images.githubusercontent.com/57408355/76823444-9f3ffb00-67ea-11ea-8d2b-6b2829cf9270.png)

   b) Add new Measurement records with only one modifier of a kind from the existing condition Measurement records and copy all the respective fields except for:

   i. **_episode_id_** -> **_modifier_of_event_id_**
   
   ii. and **_‘TBD’_** that is a concept for _'episode.episode_id'_ -> **_modifier_field_concept_id_**

![3b](https://user-images.githubusercontent.com/57408355/76823438-9e0ece00-67ea-11ea-959b-612e2e8c9819.png)

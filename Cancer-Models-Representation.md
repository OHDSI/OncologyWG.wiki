### Representation of Cancer Diagnosis

The **Cancer Diagnostic Model in the OMOP vocabulary** is comprised of:
* **Cancer diagnosis**: a condition that is a combination of histology (morphology) and topography (anatomic site). 
* **Diagnostic schema**: a group of cancer diagnoses with similar diagnostic features.
* **Diagnostic modifiers**: a set of diagnostic features that define a group of cancer diagnoses. These include stage, grade, laterality, genomic biomarkers, and other attributes. 

![CancerRepresenation](https://user-images.githubusercontent.com/57408355/76053847-9c1c5380-5f3c-11ea-8ac2-4efbcc4ee66e.png)

//Links to various schemas and their attributes and diagnoses 

***

### **Cancer Diagnosis representation in the OMOP CDM**

* **Cancer diagnosis** is stored in the CONDITION_OCCURRENCE table.
* **Diagnostic modifiers** are stored in the MEASUREMENT table. They are explicitly linked to the cancer diagnosis record in CONDITION_OCCURRENCE via the columns MEASUREMENT.modifier_of_event_id and MEASUREMENT.modifier_of_field_concept_id: MEASUREMENT.modifier_of_event_id contains value of the respective condition_occurrence_id. MEASUREMENT.modifier_of_field_concept_id contains the concept for the condition_occurrence_id field (1147127).

![CancerDxRepresentation](https://user-images.githubusercontent.com/57408355/76053733-2912dd00-5f3c-11ea-9ae5-0e3d95aef79d.png)

![CancerDxOMOPexample](https://user-images.githubusercontent.com/57408355/76053666-f8cb3e80-5f3b-11ea-895a-f4375686b43f.png)

***

### **Representation of Cancer Treatments**

The **Cancer Treatment Model in the OMOP vocabulary** is comprised of:
* **Cancer treatments**: a higher-level procedure or regimen concept that raises above the transactional and observational details of treatment planning, treatment delivery, and treatment billing.  Cancer treatment concepts attempt to capture the overall modality of a therapeutic or diagnostic intervention.  
* **Treatment modifiers**: a set of features that refine the description of a cancer treatment. These include: 
'Number of Fractions', 'Radiation Primary Treatment Volume', 'Total Dose' and other attributes of a radiation therapy treatment; 'Lymph nodes examined', 'Surgical Margins' and other attributes of a surgery.


the number of fractions, anatomical target and the total dose in cGy for a radiation therapy treatment; the extent of resection, surgical margins, and the number of regional lymph nodes examined for a surgical treatment.

***

### **Cancer Treatment representation in the OMOP CDM**

* **Cancer treatment** is stored in the PROCEDURE_OCCURRENCE and EPISODE table.
* **Treatment modifiers** are stored in the MEASUREMENT table. They are explicitly linked to the cancer treatment record in PROCEDURE_OCCURRENCE via the columns MEASUREMENT.modifier_of_event_id and MEASUREMENT.modifier_of_field_concept_id: MEASUREMENT.modifier_of_event_id contains value of the respective procedure_occurrence_id. MEASUREMENT.modifier_of_field_concept_id contains the concept for the procedure_occurrence_id field (1147084).

***

### **Representation of Disease and Treatment Episodes**
Clinically and analytically relevant representation of cancer diagnoses, treatments, and outcomes requires data abstraction. Examples include 'Disease First Occurrence', 'Disease Recurrence', 'Disease Remission', 'Disease Progression', 'Treatment Regimen', and 'Treatment Cycle'.

![CancerRepresentation](https://user-images.githubusercontent.com/57408355/76054020-354b6a00-5f3d-11ea-8107-ec3ce45370f0.png)

* **Disease and treatment episodes** are represented in the EPISODE table.  [See the definition of the EPISODE table here.](https://github.com/OHDSI/OncologyWG/wiki/Episode)
* Standard Episode Concepts are categorized by concept class:
  * Disease Episode
    * 32528 "Disease First Occurrence"
    * 32529 "Disease Recurrence"
    * 32530 "Disease Remission"
    * 32677 "Disease Progression"
  * Treatment Episode
    * 32531 "Treatment Regimen"
    * 32532 "Treatment Cycle"
* The EPISODE.episode_object_id column refers to a concept identifier in the Standardized Vocabularies describing the disease, treatment, or other abstraction that the episode describes.  Episode entries from the 'Disease Episode' concept class should have an episode_object_concept_id that comes from the Condition domain.  Episode entries from the 'Treatment Episode' concept class should have an episode_object_concept_id that comes from the 'Procedure' or 'Regimen' domain.
* The relationship between a disease episode and treatment episodes can be represented by the self-referencing foreign key column EPISODE.episode_parent_id.  This allows for the attribution of cancer treatment to a cancer diagnosis to help support the use case of calculating time from diagnosis to treatment.
* The relationship between a 'Disease First Occurrence' disease episode and a subsequent 'Disease Progression' episode can be represented by the self-referencing foreign key column EPISODE.episode_parent_id.  This enables support for the use case of calculating interval time to progression.
* A treatment EPISODE can be delivered at regular intervals, cycles or fractions.  The parent-child relationship between a treatment episode and its constituent treatment cycles can be represented by the self-referencing foreign key column EPISODE.episode_parent_id.

![trtEpisode](https://user-images.githubusercontent.com/57408355/76054102-82c7d700-5f3d-11ea-988b-82fec7919989.png)

* **Episode modifiers**
Episode modifiers are very similar to condition and procedure modifiers. For example, a ‘Disease First Occurrence’ of ‘Carcinoma of breast’ can have stage, grade, and other attributes of the ‘Carcinoma of breast’.  A 'Treatment Regimen' of 'External beam, NOS' can have 'Number of Fractions', 'Radiation Primary Treatment Volume', 'Total Dose' and other attributes of 'External beam, NOS'.

* **Connection between episodes and lower-level events** (e.g. conditions, procedures, drugs) are represented in the linking Episode_Event table. In this table: event_id contains value of the respective lower level event (e.g. condition_occurrence_id) and ;episode_event_field_concept_id field contains concept for the corresponding field (e.g. concept ID 1147127 for ‘condition_occurrence_id field’).

![EpisodeLowerlever](https://user-images.githubusercontent.com/57408355/76054164-c0c4fb00-5f3d-11ea-9a36-b873ed92cb94.png)

* **Episode population** may be accomplished by multiple strategies
  * **Directly from Tumor Registries**:  ETL Disease Episodes, Disease Episode Modifiers, Treatment Episodes and Treatment Episode Modifiers directly from tumor registry data.  Tumor registries natively capture many of the abstractions and detailed modifiers that the Oncology CDM Extension strives to instantiate.  A standard ETL has been written capable of ETLing NAACCR-formated tumor registry data.  [See the documentation of the NAACCR ETL here](https://github.com/OHDSI/OncologyWG/wiki/Oncology-CDM-Extension-Installation/)
  * **Directly from non-registry sources**: ETL Disease Episodes, Disease Episode Modifiers, Treatment Episodes and Treatment Episode Modifiers directly from EHR systems, ancillary clinical systems, Oncology Analytic Platforms and custom clinical data repositories.  Some Oncology EMRs (Elekta MOSAIQ, Flatiron OncoEMR), the Oncology modules of standard EMRs (EPIC Beacon), ancillary clinical system (Pathology LIMS capturing CAP Cancer checklists via mTuitive CAP eFRM/xPert for Pathology),Oncology Analytic platforms (Flatiron OncoAnalytics) and custom clinical data repositories natively capture and/or curate the abstractions and detailed modifiers that the Oncology CDM Extension strives to instantiate.
  * **Indirectly via Algorithmic Derivation:**  Run algorithms on top of the OMOP standardized clinical data tables. For example, machine learning, rules-based compendium-aided temporal logic, and natural language processing.  ETL Disease Episodes, Disease Episode Modifiers, Treatment Episodes and Treatment Episode Modifiers from the outputs of the algorithms.

  * Direct extraction from the source data (e.g. first disease occurrence extracted from Tumor Registry)  
  * Algorithmic derivation from the lower-level events (e.g. conditions, procedures, drugs) post ETL into OMOP CDM

//TO DO Link to Extraction of First Disease Occurrence and First Treatment Course from Tumor Registry

//TO DO Link to Derivation of chemotherapy regimens


**Cancer Diagnosis Model** is a combination of Base Diagnosis and Diagnostic Modifiers

**Base Diagnosis** is stored in condition_occurrence table as any other condition in OMOP and are a combination of Histology + Anatomic Site. The concepts in this table come from the ‘Condition’ Domain. The Vocabulary used is a combination of SNOMED and OMOP generated concepts. SNOMED was not granular enough, so we augmented with ICDO3 which is the golden standard for representing cancer diagnosis. 

Diagnostic Modifiers -> are stored in the Measurement table from a vocabulary called ‘Cancer Modifier’. As any other Measurement record, they may be represented by one concept or a pair of concepts. There are different kinds including Topography, Staging, Grading etc.
There is a way to establish a 1-many relationship between Base Diagnosis and Diagnostic Modifiers using Measurement table.

Cancer Treatments -> There are 2 types of cancer treatment (1) Composite (high level) representing treatment abstractions such as Regimens, Cycles, Treatment Courses or (2) Individual Treatments such as Medication or Procedures. High level cancer treatments are covered in Episodes while the low level treatments are recorded in drug_exposure or procedure_occurrence tables with domains being ‘Drug’ and ‘Procedure’ respectively.

Cancer Episode Model -> Episodes are continuous periods of diseases and treatments that have a distinct clinical meaning and are composed of multiple events. For example, ‘Progressive Disease’ Episode is a continuous period of disease when cancer was growing. ‘Treatment Regimen’ is a continuous period in which the treatment was administered. We need these to address use cases such as Overall and Progression Free Survival, Time to Progression and Response to Treatment. We get them directly from sources like the Tumor Registry or Clinical Data. Most of the times they are algorithmically derived from EHR (Electronic Health Records).

EPISODE Table
  
For a Disease Episode, to describe the remission of Bladder Cancer, the episode_concept_id field will contain the Concept ID for ‘Remission’. The episode_object_concept_id contains the Concept ID for Bladder Cancer. Together they form a sentence of the type ‘Remission of Bladder Cancer’.

For a treatment plan of a 12 month course of intervescial installation of epirubicin, the episode_concept_id will contain the Concept_ID for ‘Treatment Regimen’ and the episode_object_concept_id describes the value of the Treatment Regime which in this case will be the Concept ID of Epirubicin Monotheraphy. Together they mean ‘Treatment Regimen of Epirubicin Monotheraphy’.

To nest Treatment Episodes, we will be using the episode_parent_id field. In this case of the Treatment Episodes we’re representing Treatment Regimens and Treatment Cycles. The episode_parent_id field of the Treatment Cycle records will have the same value as the episode_id field of the Treatment Regimen record. So in this case the episode records that represent the Treatment Cycle will be considered childern of the episode record that represents the Treatment Regimen record. The episode_concept_id of the Treatment Cycle records will be the Concept_ID of ‘Treatemtn Cycle’ which is 32532. While the episode_object_concept_id of the Treatment Cycle records will be the same as the episode_object_concept_id of the Treatment Regime record which in this case is ‘Epirubicin Monotheraphy’.

To nest Disease Episodes, we will be using the episode_parent_id field. The parent episode is the overarching disease episode is a parent of the 3 extent of disease episodes -> confined disease, invasive disease and metastatic disease. The episode_parent_id of the disease extent episodes will be the same as the episode_concept_id of the overarching disease episode record.

Types of Disease Episodes -> In OMOP CDM they are parent episodes and children episodes. We may or may not have childern Episodes but we always have a parent Episode.
There are 3 types of Disease Episodes 

<table>
 <tr>
  <td>Name</td>
  <td>episode_concept_id</td> 
  <td>Description</td> 
  <td>Rule</td>
 </tr>
 <tr>
  <td>Episode of care</td>
  <td>32533</td> 
  <td>Overarching disease episode</td> 
  <td>Starts from the initial diagnosis and ends at the time of death or the time of most recent follow-up. We always need to have the parent episode.</td>
 </tr>
 <tr>
  <td>Confined Disease</td>
  <td>32942</td> 
  <td>Disease Extent</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier. They always end with next start of next Extent Episode.</td>
 </tr>
 <tr>
  <td>Invasive Disease</td>
  <td>32943</td> 
  <td>Disease Extent</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier. They always end with next start of next Extent Episode.</td>
 </tr>
<tr>
  <td>Metastatic Disease</td>
  <td>32944</td> 
  <td>Disease Extent</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier. They always end with next start of next Extent Episode.</td>
 </tr>
<tr>
  <td>Remission</td>
  <td>32945</td> 
  <td>Disease Dynamic</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier or surgery. They always end with next treatment episode or new evidence.</td>
 </tr>
<tr>
  <td>Partial Remission</td>
  <td>32949</td> 
  <td>Disease Dynamic</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier or surgery. They always end with next treatment episode or new evidence.</td>
 </tr>
<tr>
  <td>Complete Remission</td>
  <td>32945</td> 
  <td>Disease Dynamic</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier or surgery. They always end with next treatment episode or new evidence.</td>
 </tr>
<tr>
  <td>Stable Disease</td>
  <td>32948</td> 
  <td>Disease Dynamic</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier or surgery. They always end with next treatment episode or new evidence.</td>
 </tr>
<tr>
  <td>Progression</td>
  <td>32949</td> 
  <td>Disease Dynamic</td> 
  <td>Start with evidence. In this case evidence is either diagnostic modifier or surgery. They always end with next treatment episode or new evidence.</td>
 </tr>
<table>


Episodes are composed of two concepts (1) episode concept -> Defines the kind of epi Disease progression or treatment regimen (2) episode object -> describing nature of the episode these are concepts from Condition, Procedure and Drug domain. 
Here are some examples:
















Let’s look at the below example. The start of the patient’s journey is on Oct 11th, when the disease was confined. Then on Feb 15 of 2016, after the 2nd surgery it was determined that the disease spread to the surrounding organs. This event constitutes the end of the confined disease episode and the beginning of the invasive disease episode. The metastatic disease was detected on Feb 2nd 2017 when the CT scan indicated metastasis to the Lung, Right Lumbar Muscle and Right Adrenal Gland which indicated the end of the disease invasive episode and the beginning of the metastatic disease episode. Metastatic disease ended with death of the patients.
















Disease Dynamic Episodes are more complex especially given the number of events that occur during the course of the patient’s disease. 
In the diagram below, the first episode of Progression starts with the evidence of the initial diagnosis. It ends with the next Treatment. This follows the rule that the episode ends either with new evidence or a surgery.
The episode of Remission starts immediately following surgery and ends at the beginning of the next treatment which is the start of the regimen Epirubicin Chemotheraphy. For about 12 months, between December 5th 2015 till the evidence of no sign of tumor which was on December 10th 2015, we don’t know anything about the Disease Dynamic until we have a scan which indicated no sign of tumor. This is when the known period of complete remission started. The period of complete remission starts with no sign of tumor till the next scan where there is an indication that the bladder tumor is back.


### Crosswalk between NAACCR and OMOP

1. Populate Condition record in **Condition_Occurrence**

   a) **Person_ID** code from **NAACCR_Data_Points** populates **condition_person_ID** field.

![1a](https://user-images.githubusercontent.com/57408355/76042856-e7763800-5f23-11ea-9c59-13ba36e84801.png)
***

   b) Take the patient’s record from **NAACCR_Data_Points** for the date of diagnosis (**NAACCR_Item_Number**= 390) and copy **NAACCR_item_value**. This value will populate **condition_start_date_time**.

![1b](https://user-images.githubusercontent.com/57408355/76042857-e80ece80-5f23-11ea-8773-d83f8ade8f98.png)
***

   c) Then, copy **histology_site**. This value will populate **condition_source_value**.
![1c](https://user-images.githubusercontent.com/57408355/76042858-e80ece80-5f23-11ea-8984-340035df6a20.png)
***

   d) Find the **Concept_ID** for **histology_site** value in the Concept table in the NAACCR vocabulary. This **concept_ID** will populate **condition_source_concept_ID**.

![1d](https://user-images.githubusercontent.com/57408355/76042860-e80ece80-5f23-11ea-9fb8-5bf0ab3745c4.png)
***

   e) Map the value of **condition_source_concept_ID** to the corresponding standard concept in the **Concept_Relationship** table using maps to relationship. Resulting **concept _ID** value will populate **condition_concept_ID**.

![1e](https://user-images.githubusercontent.com/57408355/76042861-e80ece80-5f23-11ea-9e80-15d65a36f1e8.png)
***

   f) Put the value of **35941507 (‘Tumor registry’)** in **condition_type_concept_ID**.

![1f](https://user-images.githubusercontent.com/57408355/76042862-e80ece80-5f23-11ea-8567-1671ac2fc0c2.png)

***

2. Populate Modifier record in **Measurement** for values as concepts
  
   a) Take values from the following fields from the **Condition_Occurrence** record created in Step 1 and populate Measurement fields:
      i.	**condition_person_ID** -> **measurement_person_ID**
      ii.	**condition_recurrence_ID** -> **modifier_of_event_id**
      iii.	and **‘1147127’** that is a concept for _'condition_occurrence.condition_occurrence_id'_ -> **modifier_field_concept_id**

![2a](https://user-images.githubusercontent.com/57408355/76044007-14781a00-5f27-11ea-8f8d-9cea3e9912e7.png)
***

   b) Find NAACCR date item associated with the NAACCR item in question (e.g. Laterality) in the **Concept_Relationship** table using **Variable has date** relationship. Then, extract NAACCR value for this NAACCR date item. This value will populate **measurement_start_date**.

![2b](https://user-images.githubusercontent.com/57408355/76044009-14781a00-5f27-11ea-9ad9-79449715815e.png)
***
   c) Take the patient’s record from **NAACCR_Data_Points** for a particular modifier and copy **NAACCR_item_number** value. For example, ‘Laterality’ (NAACCR_item_number = 410). This value will populate **measurement_source_value**.

![2c](https://user-images.githubusercontent.com/57408355/76044010-1510b080-5f27-11ea-9633-f054177dab65.png)
***

   d) Then, copy **NAACCR_item_value**. This value will populate **value_source_value**. For example, 1 for ‘Right: origin of primary’.

![2d](https://user-images.githubusercontent.com/57408355/76044011-1510b080-5f27-11ea-8990-3cd8ef3b8e2b.png)
***

   e) Take the value of **condition_source_concept_ID** from the **Condition_Occurrence** record (step 1) and find the corresponding NAACCR schema **concept_ID** for this diagnosis in the **Concept_Relationship** table using **ICD-O to schema** relationship. 

In some instances, NAACCR items and values are schema specific. To ensure that their corresponding OMOP concepts are properly identified, schema specific searches need to be used.

![2e](https://user-images.githubusercontent.com/57408355/76044012-1510b080-5f27-11ea-9025-04f1c4e80d97.png)
***

   f) Find OMOP **concept_ID** for **NAACCR_item_number** value (e.g. 410) in the Concept table in NAACCR vocabulary. This concept_ID will populate **measurement_source_concept_ID**. 

![2f](https://user-images.githubusercontent.com/57408355/76044015-1510b080-5f27-11ea-9435-e4e33215e5c9.png)
***

   g) Map the value of **measurement_source_concept_ID** to the corresponding standard concept in the **Concept_Relationship** table using maps to relationship. Resulting **concept _ID** value will populate **measurement_concept_ID**. 

![2g](https://user-images.githubusercontent.com/57408355/76044017-1510b080-5f27-11ea-96ce-6d7fc8c17d0c.png)
***

   h) Find OMOP **concept_ID** for the NAACCR permissible value of “Right: origin of primary” by **concept_code** that is concatenation of **NAACCR_item_number** and **NAACCR_item_value** of “410@1”. This concept will populate **value_as_concept_id**.

In some instances, NAACCR permissible values are schema specific. To ensure that their corresponding OMOP concepts are properly identified, schema specific searches need to be used.

![2h](https://user-images.githubusercontent.com/57408355/76044018-15a94700-5f27-11ea-9456-3591d45be250.png)

***

3. Populate Modifier record in **Measurement** for values as numbers

Numeric NAACCR items can be identified in **Concept_Relationship** by connecting respective OMOP concept ID to _**‘Numeric’**_ (concept ID **_32676_**) using  **_‘has type’_** relationship.

The same steps for populating numeric values as 2a-2g should be performed. The following steps are different. 

Numeric NAACCR items often contain a mix of different value types including discrete value codes, numeric values or numeric value ranges.

Different scenarios are represented in Table below:

Scenario|NAACCR Values|Description
:----------|:--------------|:-----------------------------
1|001-988|001 - 988 millimeters (mm) (Exact size to nearest mm)
2|989|989 mm or larger 
3|991|Described as "less than 1 centimeter (cm)" 
4|992|Described as "less than 2 cm," or "greater than 1 cm," or "between 1 cm and 2 cm" 


   a) In scenario 1, NAACCR_item_value is a true number that will populate value_as_number

Numeric NAACCR items may have units. Unit concept is found in Concept_Relationship by connecting respective OMOP concept ID using  ‘has units’ relationship. This concept_id will populate unit_concept_id.



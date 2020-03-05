### Crosswalk between NAACCR and OMOP

1. Populate Condition record in **Condition_Occurrence**

   a) **Person_ID** code from **NAACCR_Data_Points** populates **condition_person_ID** field.

![1a](https://user-images.githubusercontent.com/57408355/76014596-e4f5ed00-5ee7-11ea-99af-07670ee557f7.png)
***

   b) Take the patient’s record from **NAACCR_Data_Points** for the date of diagnosis (**NAACCR_Item_Number**= 390) and copy **NAACCR_item_value**. This value will populate **condition_start_date_time**.

![1b](https://user-images.githubusercontent.com/57408355/76015236-ee338980-5ee8-11ea-8da7-084dfb99328d.png)
***

   c) Then, copy **histology_site**. This value will populate **condition_source_value**.
![1c](https://user-images.githubusercontent.com/57408355/76014599-e4f5ed00-5ee7-11ea-9324-8944cf9e856e.png)
***

   d) Find the **Concept_ID** for **histology_site** value in the Concept table in the NAACCR vocabulary. This **concept_ID** will populate **condition_source_concept_ID**.

![1d](https://user-images.githubusercontent.com/57408355/76014600-e58e8380-5ee7-11ea-929e-7c59c61c60fd.png)
***

   e) Map the value of **condition_source_concept_ID** to the corresponding standard concept in the **Concept_Relationship** table using maps to relationship. Resulting **concept _ID** value will populate **condition_concept_ID**.

![1e](https://user-images.githubusercontent.com/57408355/76014601-e58e8380-5ee7-11ea-81b5-9cfed87cae09.png)
***

   f) Put the value of **35941507 (‘Tumor registry’)** in **condition_type_concept_ID**.

![1f](https://user-images.githubusercontent.com/57408355/76014603-e58e8380-5ee7-11ea-9782-204f34cb7af2.png)

***

2. Populate Modifier record in **Measurement** for values as concepts
  
   a) Take values from the following fields from the **Condition_Occurrence** record created in Step 1 and populate Measurement fields:
      i.	**condition_person_ID** -> **measurement_person_ID**
      ii.	**condition_recurrence_ID** -> **modifier_of_event_id**
      iii.	and **‘1147127’** that is a concept for _'condition_occurrence.condition_occurrence_id'_ -> **modifier_field_concept_id**

![2a](https://user-images.githubusercontent.com/57408355/76015088-b298bf80-5ee8-11ea-97a5-e15be988f729.png)
***

   b) Find NAACCR date item associated with the NAACCR item in question (e.g. Laterality) in the **Concept_Relationship** table using **Variable has date** relationship. Then, extract NAACCR value for this NAACCR date item. This value will populate **measurement_start_date**.

![2b](https://user-images.githubusercontent.com/57408355/76014605-e6271a00-5ee7-11ea-9609-8255956f07a3.png)
***
   c) Take the patient’s record from **NAACCR_Data_Points** for a particular modifier and copy **NAACCR_item_number** value. For example, ‘Laterality’ (NAACCR_item_number = 410). This value will populate **measurement_source_value**.

![2c](https://user-images.githubusercontent.com/57408355/76014606-e6271a00-5ee7-11ea-9fbb-47ca4322c95d.png)
***

   d) Then, copy **NAACCR_item_value**. This value will populate **value_source_value**. For example, 1 for ‘Right: origin of primary’.

![2d](https://user-images.githubusercontent.com/57408355/76011973-7878ef00-5ee3-11ea-904a-dba2bdedd205.png)
***

   e) Take the value of **condition_source_concept_ID** from the **Condition_Occurrence** record (step 1) and find the corresponding NAACCR schema **concept_ID** for this diagnosis in the **Concept_Relationship** table using **ICD-O to schema** relationship. 

In some instances, NAACCR items and values are schema specific. To ensure that their corresponding OMOP concepts are properly identified, schema specific searches need to be used.

![2e](https://user-images.githubusercontent.com/57408355/76014608-e6271a00-5ee7-11ea-8061-52441e015c2f.png)
***

   f) Find OMOP **concept_ID** for **NAACCR_item_number** value (e.g. 410) in the Concept table in NAACCR vocabulary. This concept_ID will populate **measurement_source_concept_ID**. 

![2f](https://user-images.githubusercontent.com/57408355/76014609-e6271a00-5ee7-11ea-85e3-bd126355d039.png)
***

   g) Map the value of **measurement_source_concept_ID** to the corresponding standard concept in the **Concept_Relationship** table using maps to relationship. Resulting **concept _ID** value will populate **measurement_concept_ID**. 

![2g](https://user-images.githubusercontent.com/57408355/76014610-e6bfb080-5ee7-11ea-85f3-365a6365751a.png)
***

   h) Find OMOP **concept_ID** for the NAACCR permissible value of “Right: origin of primary” by **concept_code** that is concatenation of **NAACCR_item_number** and **NAACCR_item_value** of “410@1”. This concept will populate **value_as_concept_id**.

In some instances, NAACCR permissible values are schema specific. To ensure that their corresponding OMOP concepts are properly identified, schema specific searches need to be used.

![2h](https://user-images.githubusercontent.com/57408355/76014611-e6bfb080-5ee7-11ea-951c-b42c233c031c.png)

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



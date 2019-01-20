This document details instructions for mapping and ETLing NAACCR treatment data into the OMOP CDM.  NAACCR treatment data will be stored differently within various tumor registry software systems.  The document assumes an idealized, generic tumor registry system.  The hope is that instructions specific to actual tumor registry systems will be drafted as they are encountered by the OHDSI community.

The document only currently provides an example of ETLing NAACCR treatment data with no attempt to make connections to lower level clinical events. Thus, no insertions into the EPISODE_EVENT table.  Further vocabulary work will be necessary be able to provide such examples.

# Patient Identity

The insertion of any NAACCR treatment data will require the mapping of patient identity from NAACCR to the OMOP PERSON table.  How this is achieved will be unique to each institution's OMOP instance.  However, in most cases NAACCR Item #2300 'Medical Record Number' will be used to map from a tumor registry patient to an OMOP Person entry.  For the purposes of this document, we will assume this mapping has occurred and been placed into a @person_id variable.

# Chemotherapy Treatment Data
Chemotherapy treatment data in NAACCR is stored in the following NAACCR items (grouped by OMOP destination table):

## Episode
* NAACCR Item #1390 'RX Summ--Chemo'
* NAACCR Item #1220 'RX Date Chemo'

Here are the steps to map these NAACCR items into the OMOP EPISODE table.

1.  Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1390'
```
2. Extract the value into @naaccr_item_1390_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1390 'RX Summ--Chemo'.

3. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Chemotherapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1390_' || @naaccr_item_1390_value
```
4. Not all possible values of NAACCR Item #1390 'RX Summ--Chemo' map to a standard Treatment concept ('Chemotherapy').  Some of NAACCR Item #1390's possible values represent the absence of a Chemotherapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

5. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1220 'RX Date Chemo'.

6. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
7. Execute the following SQL to insert an entry into the OMOP EPISODE table:

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @next_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1390_value
                         , @episode_source_concept_id
                        );
```

# Hormone Therapy Treatment Data
Hormone therapy treatment data in NAACCR is stored in the following NAACCR items (grouped by OMOP destination table):

## Episode
* NAACCR Item #1400 'RX Summ--Hormone'
* NAACCR Item #1230 'RX Date Hormone'

Here are the steps to map these NAACCR items into the OMOP EPISODE table.

1.  Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1390'
```
2. Extract the value into @naaccr_item_1400_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1400 'RX Summ--Hormone'.

3. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Hormone therapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1400_' || @naaccr_item_1400_value
```
4. Not all possible values of NAACCR Item #1400 'RX Summ--Hormone' map to a standard Treatment concept (' 	Hormone therapy').  Some of NAACCR Item #1400's possible values represent the absence of a Hormone therapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

5. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1230 'RX Date Hormone'.

6. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
7. Execute the following SQL to insert an entry into the OMOP EPISODE table:

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @next_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1400_value
                         , @episode_source_concept_id
                        );
```
# Immunological Therapy Treatment Data
Immunological therapy treatment data in NAACCR is stored in the following NAACCR items (grouped by OMOP destination table):

## Episode
* NAACCR Item #1410 'RX Summ--BRM'
* NAACCR Item #1240 'RX Date BRM'

Here are the steps to map these NAACCR items into the OMOP EPISODE table.

1.  Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1410'
```
2. Extract the value into @naaccr_item_1410_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1410 'RX Summ--BRM'.

3. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept (' 	Hormone therapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1410_' || @naaccr_item_1410_value
```
4. Not all possible values of NAACCR Item #1410 'RX Summ--BRM' map to a standard Treatment concept ('Hormone therapy').  Some of NAACCR Item #1410's possible values represent the absence of a Immunological therapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

5. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1240 'RX Date BRM'.

6. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
7. Execute the following SQL to insert an entry into the OMOP EPISODE table:

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @next_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1410_value
                         , @episode_source_concept_id
                        );
```
# Radiotherapy Treatment Data
Radiotherapy treatment data in NAACCR is stored in the following NAACCR items (grouped by OMOP destination table):

## Episode
* NAACCR Item #1506 'Phase I Radiation Treatment Modality'
* NAACCR Item #1516 'Phase II Radiation Treatment Modality'
* NAACCR Item #1526 'Phase III Radiation Treatment Modality'
* NAACCR Item #1210 'RX Date Radiation'
* NAACCR Item #3220 'RX Date Rad Ended'

## Measurement
* NAACCR Item #1501 'Phase I Dose per Fraction'
* NAACCR Item #1502 'Phase I Radiation External Beam Planning Tech'
* NAACCR Item #1503 'Phase I Number of Fractions'
* NAACCR Item #1504 'Phase I Radiation Primary Treatment Volume'
* NAACCR Item #1505 'Phase I Radiation to Draining Lymph Nodes'
* NAACCR Item #1507 'Phase I Total Dose'
* NAACCR Item #1511 'Phase II Dose per Fraction'
* NAACCR Item #1512 'Phase II Radiation External Beam Planning Tech'
* NAACCR Item #1513 'Phase II Number of Fractions'
* NAACCR Item #1514 'Phase II Radiation Primary Treatment Volume'
* NAACCR Item #1515 'Phase II Radiation to Draining Lymph Nodes'
* NAACCR Item #1517 'Phase II Total Dose'
* NAACCR Item #1521 'Phase II Dose per Fraction'
* NAACCR Item #1522 'Phase II Radiation External Beam Planning Tech'
* NAACCR Item #1513 'Phase II Number of Fractions'
* NAACCR Item #1524 'Phase II Radiation Primary Treatment Volume'
* NAACCR Item #1525 'Phase II Radiation to Draining Lymph Nodes'
* NAACCR Item #1527 'Phase II Total Dose'
* NAACCR Item #1533 'Number of Phases of Rad Treatment to this Volume'
* NAACCR Item #1533 'Total Dose'

Because NAACCR breaks down the tracking of radiotherapy treatment into 3 phases, we will need to create parent/child relationship entries within the EPISODE table to represent each phase.  We will create a top-level entry in the EPISODE table that spans all phases and represents the entire radiotherapy treatment.  This top-level entry will be the parent of all radiotherapy phases.   Here are the steps to map these NAACCR items into the OMOP EPISODE and MEASUREMENT tables.

1.  Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1506'
```
2. Extract the value into @naaccr_item_1506_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1506 'Phase I Radiation Treatment Modality'.

3. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Radiothearpy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1506_' || @naaccr_item_1506_value
```
4. Not all possible values of NAACCR Item #1506 'Phase I Radiation Treatment Modality' map to a standard Treatment concept ('Radiotherapy').  Some of NAACCR Item #1506's possible values represent the absence of  radiotherapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

5. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1210 'RX Date Radiation'.

6. Extract the value into @episode_end_date variable from the column in the table in your tumor registry mapped to NAACCR Item #3220 'RX Date Rad Ended'.

7. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
8. Execute the following SQL to insert an entry into the OMOP EPISODE table:

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_end_date
                         , episode_end_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @episode_end_date
                         , @episode_end_date
                         , @next_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1506_value
                         , @episode_source_concept_id
                        );
```
9. To insert modifier attribute NAACCR Item #1532 'Number of Phases of Rad Treatment to this Volume' for the EPISODE entry inserted in step 8, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Number of Phases of Rad Treatment to this Volume') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1532'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1532'
```
10. Extract the value into @naaccr_item_1532_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1532 'Number of Phases of Rad Treatment to this Volume'.

11. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1532_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1532_' || @naaccr_item_1532_value
```
12. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
13. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1532_value
                        );
```

14. To insert modifier attribute NAACCR Item #1533 'Total Dose' for the EPISODE entry inserted in step 8, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Total Dose') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1533'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1533'
```
15. Extract the value into @naaccr_item_1533_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1532 'Total Dose'.

16. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
17. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
18. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1533_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1533_value
                        );
```

19. If more than one phase of radiotherapy treatment is represented in NAACCR, we will need to create child entries in the EPISODE table to represent each phase.  First we will create an entry in the EPISODE table to represent Phase 1 of the radiotherapy treatment and make it a child of the EPISODE entry created in step 8.
Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1506'
```
20. Extract the value into @naaccr_item_1506_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1506 'Phase I Radiation Treatment Modality'.

21. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Radiotherapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1506_' || @naaccr_item_1506_value
```
22. Not all possible values of NAACCR Item #1506 'Phase I Radiation Treatment Modality' map to a standard Treatment concept ('Radiotherapy').  Some of NAACCR Item #1506's possible values represent the absence of  radiotherapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

23. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1210 'RX Date Radiation'.

24. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
25. Execute the following SQL to insert an entry into the OMOP EPISODE table (@prior_episode_id should be set to the value inserted into the 'episode_id' column in step 8):

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @prior_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1506_value
                         , @episode_source_concept_id
                        );
```

26. To insert modifier attribute NAACCR Item #1501 'Phase I Dose per Fraction' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Dose per Fraction') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1501'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1501'
```
27. Extract the value into @naaccr_item_1501_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1501 'Phase I Dose per Fraction'.

28. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
29. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
30. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1501_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1501_value
                        );
```
31. To insert modifier attribute NAACCR Item #1502 'Phase I Radiation External Beam Planning Tech' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Radiation External Beam Planning Tech') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1502'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1502'
```
32. Extract the value into @naaccr_item_1502_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1502 'Phase I Radiation External Beam Planning Tech'.

33. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1502_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1502_' || @naaccr_item_1502_value
```
34. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
35. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1502_value
                        );
```
36. To insert modifier attribute NAACCR Item #1503 'Phase I Number of Fractions' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Number of Fractions') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1503'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1503'
```
37. Extract the value into @naaccr_item_1503_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1503 'Phase I Number of Fractions'.

38. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
39. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1503_value
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1503_value
                        );
```

40. To insert modifier attribute NAACCR Item #1504 'Phase I Radiation Primary Treatment Volume' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Radiation Primary Treatment Volume') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1504'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1504'
```
41. Extract the value into @naaccr_item_1504_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1504 'Phase I Radiation Primary Treatment Volume'.

42. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1504_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1504_' || @naaccr_item_1504_value
```
43. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
44. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1504_value
                        );
```
45. To insert modifier attribute NAACCR Item #1505 'Phase I Radiation to Draining Lymph Nodes' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Radiation to Draining Lymph Nodes') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1505'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1505'
```
46. Extract the value into @naaccr_item_1505_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1505 'Phase I Radiation to Draining Lymph Nodes'.

47. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1505_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1505_' || @naaccr_item_1505_value
```
48. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
49. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1505_value
                        );
```

50. To insert modifier attribute NAACCR Item #1507 'Phase I Total Dose' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Total Dose') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1507'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1507'
```
51. Extract the value into @naaccr_item_1507_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1507 'Phase I Total Dose'.

52. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
53. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
54. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1507_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1507_value
                        );
```
55. If a phase II of radiotherapy treatment is represented in NAACCR, we will need to create child entry in the EPISODE table to represent it.  First we will create an entry in the EPISODE table to represent phase II of the radiotherapy treatment and make it a child of the EPISODE entry created in step 8.
Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1516'
```
56. Extract the value into @naaccr_item_1516_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1516 'Phase II Radiation Treatment Modality'.

57. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Radiotherapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1516_' || @naaccr_item_1516_value
```
58. Not all possible values of NAACCR Item #1516 'Phase II Radiation Treatment Modality' map to a standard Treatment concept ('Radiotherapy').  Some of NAACCR Item #1516's possible values represent the absence of  radiotherapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

59. NAACCR does not contain sufficient data items to be able to track the start or end of a phase II of radiotherapy if a phase III phase is also is tracked.  So we will leave the episode_start_date, episode_start_datetime, episode_end_date and episode_end_datetime null if a phase III is tracked.  Otherwise,
Extract the value into @episode_end_date variable from the column in the table in your tumor registry mapped to NAACCR Item #3220 'RX Date Rad Ended'.

60. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
61. Execute the following SQL to insert an entry into the OMOP EPISODE table (@prior_episode_id should be set to the value inserted into the 'episode_id' column in step 8):

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_end_date
                         , episode_end_datetime                        
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_end_date
                         , @episode_end_date
                         , @prior_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1516_value
                         , @episode_source_concept_id
                        );
```

62. To insert modifier attribute NAACCR Item #1511 'Phase II Dose per Fraction' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Dose per Fraction') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1511'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1511'
```
63. Extract the value into @naaccr_item_1511_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1511 'Phase II Dose per Fraction'.

64. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
65. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
66. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1511_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1511_value
                        );
```
67. To insert modifier attribute NAACCR Item #1512 'Phase II Radiation External Beam Planning Tech' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Radiation External Beam Planning Tech') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1512'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1512'
```
68. Extract the value into @naaccr_item_1512_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1512 'Phase II Radiation External Beam Planning Tech'.

69. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1512_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1512_' || @naaccr_item_1512_value
```
70. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
71. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1512_value
                        );
```
72. To insert modifier attribute NAACCR Item #1513 'Phase II` Number of Fractions' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Number of Fractions') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1513'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1513'
```
73. Extract the value into @naaccr_item_1513_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1503 'Phase II Number of Fractions'.

74. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
75. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1513_value
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1513_value
                        );
```

76. To insert modifier attribute NAACCR Item #1514 'Phase II Radiation Primary Treatment Volume' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Radiation Primary Treatment Volume') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1514'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1514'
```
77. Extract the value into @naaccr_item_1514_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1514 'Phase II Radiation Primary Treatment Volume'.

78. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1514_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1514_' || @naaccr_item_1514_value
```
79. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
80. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1514_value
                        );
```
81. To insert modifier attribute NAACCR Item #1515 'Phase II Radiation to Draining Lymph Nodes' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Radiation to Draining Lymph Nodes') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1515'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1515'
```
82. Extract the value into @naaccr_item_1515_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1515 'Phase II Radiation to Draining Lymph Nodes'.

83. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1515_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1515_' || @naaccr_item_1515_value
```
84. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
85. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1515_value
                        );
```

86. To insert modifier attribute NAACCR Item #1517 'Phase II Total Dose' for the EPISODE entry inserted in step 61, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase II Total Dose') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1517'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1517'
```
87. Extract the value into @naaccr_item_1517_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1517 'Phase II Total Dose'.

88. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
89. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
90. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1517_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1517_value
                        );
```
91. If a phase III of radiotherapy treatment is represented in NAACCR, we will need to create child entry in the EPISODE table to represent it.  First we will create an entry in the EPISODE table to represent phase III of the radiotherapy treatment and make it a child of the EPISODE entry created in step 8.
Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1526'
```
92. Extract the value into @naaccr_item_1526_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1526 'Phase III Radiation Treatment Modality'.

93. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Radiotherapy') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2           ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Treatment'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Treatment'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1526_' || @naaccr_item_1526_value
```
94. Not all possible values of NAACCR Item #1526 'Phase IIII Radiation Treatment Modality' map to a standard Treatment concept ('Radiotherapy').  Some of NAACCR Item #15@6's possible values represent the absence of  radiotherapy treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

95. Extract the value into @episode_end_date variable from the column in the table in your tumor registry mapped to NAACCR Item #3220 'RX Date Rad Ended'.

96. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
97. Execute the following SQL to insert an entry into the OMOP EPISODE table (@prior_episode_id should be set to the value inserted into the 'episode_id' column in step 8):

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_end_date
                         , episode_end_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_end_date
                         , @episode_end_date
                         , @prior_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1526_value
                         , @episode_source_concept_id
                        );
```

98. To insert modifier attribute NAACCR Item #1521 'Phase III Dose per Fraction' for the EPISODE entry inserted in step 25, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Dose per Fraction') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1521'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1521'
```
99. Extract the value into @naaccr_item_1521_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1521 'Phase III Dose per Fraction'.

100. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
101. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
102. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1521_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1521_value
                        );
```
103. To insert modifier attribute NAACCR Item #1522 'Phase III Radiation External Beam Planning Tech' for the EPISODE entry inserted in step 97, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase III Radiation External Beam Planning Tech') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1522'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1522'
```
104. Extract the value into @naaccr_item_1522_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1522 'Phase III Radiation External Beam Planning Tech'.

105. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1522_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1522_' || @naaccr_item_1522_value
```
106. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
107. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1522_value
                        );
```
108. To insert modifier attribute NAACCR Item #1523 'Phase III Number of Fractions' for the EPISODE entry inserted in step 97, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase III Number of Fractions') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1523'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1523'
```
109. Extract the value into @naaccr_item_1523_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1523 'Phase III Number of Fractions'.

110. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
111. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1523_value
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1523_value
                        );
```

112. To insert modifier attribute NAACCR Item #1524 'Phase III Radiation Primary Treatment Volume' for the EPISODE entry inserted in step 97, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase III Radiation Primary Treatment Volume') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1524'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1524'
```
113. Extract the value into @naaccr_item_1524_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1524 'Phase III Radiation Primary Treatment Volume'.

114. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1524_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1524_' || @naaccr_item_1524_value
```
115. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
116. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1524_value
                        );
```
117. To insert modifier attribute NAACCR Item #1525 'Phase III Radiation to Draining Lymph Nodes' for the EPISODE entry inserted in step 97, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase III Radiation to Draining Lymph Nodes') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1525'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1525'
```
118. Extract the value into @naaccr_item_1525_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1525 'Phase III Radiation to Draining Lymph Nodes'.

119. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1525_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1525_' || @naaccr_item_1525_value
```
120. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
121. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1525_value
                        );
```

122. To insert modifier attribute NAACCR Item #1527 'Phase I Total Dose' for the EPISODE entry inserted in step 97, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Phase I Total Dose') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1527'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1527'
```
123. Extract the value into @naaccr_item_1527_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1527 'Phase III Total Dose'.

124. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
125. Extract the appropriate value into an @unit_concept_id variable.

```SQL
    SELECT @unit_concept_id = concept_id
    FROM concept
    WHERE domain_id = 'Unit'
    AND concept_name = 'cGy'
```
126. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_number
                         , unit_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @naaccr_item_1527_value
                         , @unit_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1527_value
                        );
```

# Surgery Treatment Data
Surgery treatment data in NAACCR/SEER is stored in the following NAACCR items (grouped by OMOP destination table):

## Episode
* NAACCR Item #1290 'RX Summ--Surg Prim Site'
* NAACCR Item #1200 'RX Date Surgery'

## Measurement
* NAACCR Item #1320 'RX Summ--Surgical Margins'
* NAACCR Item #3180 'RX Date Surg Disch'
* NAACCR Item #3190 'Readm Same Hosp 30 Days'

NAACCR/SEER use different sets of surgery codes for different 'sites'.  NAACCR/SEER calls these sets of surgery codes 'Site-Specific Surgery Codes'.  NAACCR/SEER defines a 'site' by a list of ICDO3 topography codes.  See here for SEER's crosswalk from surgery sites to ICDO3 topography codes: https://seer.cancer.gov/manuals/2018/appendixc.html. Unfortunately, NAACCR/SEER reuses the same numeric codes across different sites. Code '50' for the Prostate Site (ICDO3 topography code C61.9) means 'Radical prostatectomy, NOS; total prostatectomy, NOS'.  However, code '50' for the Breast Site (C50.0, C50.1, C50.2, C50.3, C50.4, C50.5, C50.6, C50.7, C50.9) means 'Modified radical mastectomy'.  Consequently, in order to map NAACCR/SEER surgery data into the OMOP CDM, we will need to take into account the ICDO3 topography code of the surgery's tumor.   This is accomplished by the OMOP vocabulary encoding the ICDO3 topography code into the 'concept_code' column of the CONCEPT table for NAACCR surgery code entries.  For example, this one entry for the Prostate Site for code '50' 'Radical prostatectomy, NOS; total prostatectomy, NOS':

* '1290_Prostate_50'

And these 9 entries for the Breast Site for code '50' 'Modified radical mastectomy' : 

* '1290_Breast_50'
* '1290_Breast_50',
* '1290_Breast_50',
* '1290_Breast_50'
* '1290_Breast_50' 
* '1290_Breast_50' 
* '1290_Breast_50' 
* '1290_Breast_50' 
* '1290_Breast_50' 

Here are the steps to map these NAACCR items into the OMOP EPISODE and MEASUREMENT tables (this example will be for mapping for the Breast Site code 41 'Total (simple) mastectomy WITHOUT removal of uninvolved contralateral breast' for ICDO3 topography code C50.1 'Central portion of breast').

1.  Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Episode concept ('Treatment Regimen') into an @episode_concept_id variable:

```SQL
    SELECT @episode_concept_id = c1.concept_id
    FROM concept c1 JOIN concept_relationship     ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2               ON concept_relationship.concept_id_2 = c2.concept_id
    WHERE c1.domain_id = 'Episode'
    AND concept_relationship.relationship_id = 'Maps to'
    AND c2.domain_id = 'Episode'
    AND c2.vocabulary_id = 'NAACCR'
    AND c2.concept_code ='1290'

```
2. Extract the value into @naaccr_item_1290_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1290 'RX Summ--Surg Prim Site'.

3. Extract the value into @naaccr_item_400_value variable from the column in the table in your tumor registry mapped to NAACCR Item #400 'Primary Site' for the surgery mapped in step 2.  In NAACCR/SEER, each treatment will be associated with an ICDO3 site (NAACCR Item #400 'Primary Site') and histology (NAACCR Item #522 'Histologic Type ICD-O-3').

4. Using the NAACCR item code extracted into @naaccr_item_1290_value variable and the ICD03 topography extracted into @naaccr_item_400_value variable, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Treatment concept ('Total (simple) mastectomy WITHOUT removal of uninvolved contralateral breast') into an @episode_object_concept_id variable and an @episode_source_concept_id variable:

```SQL
    SELECT   @episode_object_concept_id = c1.concept_id
           , @episode_source_concept_id = c2.concept_id
    FROM concept c1 JOIN concept_relationship     ON c1.concept_id = concept_relationship.concept_id_1
                    JOIN concept c2               ON concept_relationship.concept_id_2 = c2.concept_id                
    WHERE c1.domain_id = 'Treatment'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1290_%%_' || @naaccr_item_1290_value
    AND concept_relationship.relationship_id = 'Has Topography ICDO'
    AND c2.vocabulary_id = 'ICDO3'
    AND c2.concept_class_id = 'ICDO Topography'
    AND c2.concept_code = @naaccr_item_400_value

```
5. Not all possible values of NAACCR Item #1290 'RX Summ--Surg Prim Site' map to a standard Treatment concept ('Total (simple) mastectomy WITHOUT removal of uninvolved contralateral breast').  Some of NAACCR Item #1290's possible values represent the absence of a Surgery treatment.  Absence of data is not represented within OMOP.
  * If a standard Treatment concept cannot be mapped, then stop.  No entry should be inserted into the EPISODE table.
  * If a standard Treatment concept can be mapped, then proceed.

6. Extract the value into @episode_start_date variable from the column in the table in your tumor registry mapped to NAACCR Item #1200 'RX Date Surgery'.

7. Extract the appropriate value into an @episode_concept_type_id variable.

```SQL
    SELECT @episode_concept_type_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Episode Type'
    AND concept_name = 'Pre-made treatment abstraction with no clinical events connections.'
```
8. Execute the following SQL to insert an entry into the OMOP EPISODE table:

```SQL
     INSERT INTO EPISODE(
                           episode_id
                         , person_id
                         , episode_concept_id
                         , episode_start_date
                         , episode_start_datetime
                         , episode_parent_id
                         , episode_type_concept_id
                         , episode_source_value
                         , episode_source_concept_id
                        )
     VALUES             (
                           @next_episode_id
                         , @person_id
                         , @episode_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @next_episode_id
                         , @episode_type_concept_id
                         , @naaccr_item_1290_value
                         , @episode_source_concept_id
                        );
```

9. To insert modifier attribute NAACCR Item #1320 'RX Summ--Surgical Margins' for the EPISODE entry inserted in step 8, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('RX Summ--Surgical Margins') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '1320'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '1320'
```
10. Extract the value into @naaccr_item_1320_value variable from the column in the table in your tumor registry mapped to NAACCR Item #1320 'RX Summ--Surgical Margins'.

11. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_1320_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '1320_' || @naaccr_item_1320_value
```
12. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
13. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_1320_value
                        );
```

14. To insert modifier attribute NAACCR Item #3180 'RX Date Surg Disch' for the EPISODE entry inserted in step 8, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('RX Date Surg Disch') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '3180'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '3180'
```
15. Extract the value into @naaccr_item_3180_value variable from the column in the table in your tumor registry mapped to NAACCR Item #3180 'RX Date Surg Disch'.

16. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
17. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @naaccr_item_3180_value
                         , @naaccr_item_3180_value
                         , @measurement_type_concept_id
                         , @naaccr_item_3180_value
                         , @measurement_source_concept_id
                         , @naaccr_item_3180_value
                        );
```


18. To insert modifier attribute NAACCR Item #3190 'Readm Same Hosp 30 Days' for the EPISODE entry inserted in step 8, execute the following SQL against the OMOP vocabulary tables to retrieve a standard Measurement concept ('Readm Same Hosp 30 Days') into a @measurement_concept_id variable, a @measurement_source_value variable and a @measurement_source_concept_id variable:

```SQL
    SELECT  @measurement_concept_id = c1.concept_id
          , @measurement_source_value = '3190'
          , @measurement_source_concept_id = c1.concept_id
    FROM concept c1
    WHERE c1.domain_id = 'Measurement'
    AND c1.vocabulary_id = 'NAACCR'
    AND c2.concept_code = '3190'
```
19. Extract the value into @naaccr_item_3190_value variable from the column in the table in your tumor registry mapped to NAACCR Item #3190 'Readm Same Hosp 30 Days'.

20. Execute the following SQL against the OMOP vocabulary tables to retrieve a standard Meas Value concept into a @value_as_concept_id variable and a @value_source_value variable:

```SQL
    SELECT   @value_as_concept_id = c1.concept_id
           , @value_source_value = @naaccr_item_3190_value
    FROM concept c1
    WHERE c1.domain_id = 'Meas Value'
    AND c1.vocabulary_id = 'NAACCR'
    AND c1.concept_code = '3190_' || @naaccr_item_3190_value
```
21. Extract the appropriate value into a @measurement_type_concept_id variable:

```SQL
    SELECT @measurement_type_concept_id = concept_id
    FROM concept
    WHERE vocabulary_id = 'Meas Type'
    AND concept_name = 'Tumor Registry'
```
22. Execute the following SQL to insert an entry into the OMOP MEASUREMENT table:

```SQL
     INSERT INTO MEASUREMENT(
                           measurement_id
                         , person_id
                         , measurement_concept_id
                         , measurement_date
                         , measurement_datetime
                         , measurement_type_concept_id
                         , value_as_concept_id
                         , measurement_source_value
                         , measurement_source_concept_id
                         , value_source_value
                        )
     VALUES             (
                           @next_measurement_id
                         , @person_id
                         , @measurement_concept_id
                         , @episode_start_date
                         , @episode_start_date
                         , @measurement_type_concept_id
                         , @value_as_concept_id
                         , @measurement_source_value
                         , @measurement_source_concept_id
                         , @naaccr_item_3190_value
                        );
```

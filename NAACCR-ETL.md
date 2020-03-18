
### Introduction

This section provides a crosswalk documentation and ETL codes for data transformation from US tumor registry into OMOP

## Contents

[Crosswalk To OMOP](NAACCR-ETL#Crosswalk-To-OMOP)
  * [Clinical Events](naaccr-crosswalk#Crosswalk-between-NAACCR-and-OMOP)
  * [Disease Episodes](DiseaseEpisodes#Derivation-of-Disease-Episodes)
  * [Treatment Episodes](TreatmentEpisodes)
 
[Walkthrough](NAACCR-ETL#Walkthrough)
  * [Requirements](NAACCR-ETL#requirements)
  * [Prepare Database](NAACCR-ETL#prepare-database)
  * [Format Source Data](NAACCR-ETL#format-source-data)
  * [SQL ETL](NAACCR-ETL#sql-etl)
  * [Unit Testing](NAACCR-ETL#unit-testing)

***

### Walkthrough

// TODO

#### Requirements
1. OHDSI CDM v5.31 instaled | [link](https://github.com/OHDSI/CommonDataModel/releases/tag/v5.3.1)
2. Oncology Module CDM Extension installed | [link](https://github.com/OHDSI/OncologyWG/wiki/CDM-Extension)
####  Prepare database
1. Create NAACCR_DATA_POINTS table | [link](https://github.com/OHDSI/OncologyWG/blob/master/etl/naaccr_etl_input_format_ddl.sql)
2. Create CDM_SOURCE_PROVENANCE table | [link](https://github.com/OHDSI/OncologyWG/blob/master/etl/cdm_source_provenance.sql)
####  Format source data
// TODO : description (or link to) of two step process, eav / naaccr_data_points usage, etc

Currently there are two supported methods:
1. Using NAACCR fixed-width flat file format as source
    - We've provided an R package to parse NAACCR v15-18 and ingest it into your database | [link](https://github.com/OHDSI/OncologyWG/tree/master/NaaccrParser)
2. Using EHR data
    - (TODO) If using METRIQ data model, contact Michael Gurley to pursue get access... (?)

#### SQL ETL
// TODO: short description 

SQL script, organized by DBMS type, to convert NAACCR_DATA_POINTS into OHDSI CDM 5.31 | [link](https://github.com/OHDSI/OncologyWG/tree/master/etl)

#### Unit Testing
// TODO: short description 

Unit testing for the SQL ETL using Ruby On Rails | [link](https://github.com/OHDSI/OncologyWG/tree/master/etl/naaccr-etl)


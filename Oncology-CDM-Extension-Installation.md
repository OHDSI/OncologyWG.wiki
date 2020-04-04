This page covers how to install the Oncology CDM Extension.  The Oncology CDM Extension has **not** yet been incorporated into an official OMOP CDM release.  Consequently, the installation of the Oncology CDM Extension requires additional steps beyond simply installing the OMOP CDM.  The Oncology CDM Extension currently supports OMOP CDM v5.31 and the following database platforms: PostgreSQL, SQL Server, Oracle and Redshift.

#### Step 1: Compile the OMOP CDM v5.31 Tables  
Compile the OMOP CDM v5.31 Data Model Tables from the  [OHDSI/CommonDataModel](https://github.com/OHDSI/CommonDataModel) Github repository.  Find the DDL relevant to your database platform (PostgreSQL, SQL Server, Oracle and Redshift).  [See the OMOP CDM v5.31 release here.](https://github.com/OHDSI/CommonDataModel/releases/tag/v5.3.1)  Do not yet compile the constraints and indexes.  Do not yet load the vocabulary tables.  We will do these in subsequent steps.

#### Step 2: Compile the Oncology CDM Extension Tables  
* The Oncology CDM Extension DDL lives in the [OncologyWG](https://github.com/OHDSI/OncologyWG) Github repository.  Find the DDL relevant to your database platform (PostgreSQL, Sql Server, Oracle and Redshift).  [See DDL folder here.](https://github.com/OHDSI/OncologyWG/tree/master/ddl)
* For example, for the PostgreSQL database platform, execute this DDL srcipt. [See PostgreSQL DDL script here.](https://github.com/OHDSI/OncologyWG/blob/master/ddl/PostgreSQL/OMOP%20CDM%20postgresql%20ddl%20Oncology%20Module.txt)

#### Load the OMOP Vocabulary Tables.
1. Populate CDM vocabulary tables with, at minimum, the most recent version of the following vocabularies: SNOMED, ICDO3, HemOnc, RxNorm, NAACCR, and Episode Type.
1. ATHENA is the recommended approach for navigating and downloading OHDSI vocabularies | [link](http://athena.ohdsi.org/) 
1. Vocabulary ingestion scripts are organized by database platform in the CommonDataModel Github repository.| [link](https://github.com/OHDSI/CommonDataModel)


2. Compile constraints | [link]()
3. Compile indexes | [link]()




#### Install vocabularies

#### Patch vocabularies
// TODO, description about this being a temporary fix 
1. Insert metadata concepts | [link]()
2. Insert concept_numeric data | [link]()
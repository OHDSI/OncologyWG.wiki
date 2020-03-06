Main content regarding ICD-O vocabulary can be found on [main project's wiki](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:vocabulary:icdo3).

This article describes ongoing plans and changes to improve ICDO3 vocabulary in scope of Oncology CDM Extension

### Problems of current ICD-O Vocabulary implementation in OMOP CDM.
1. Unstable list of valid precoordinated combinations.
2. Manually curated list of mappings from attributes to SNOMED CT terms leads to faulty standardization
3. Historical replacements of obsolete ICD-O terms are not being processed, leading to dublication of terms
4. Hierarchical levels of Topography and Histology attributes are not implemented.

### Proposed solutions, being worked upon at the moment:
1. Formulate a script package for automated hierarchy generation for user supplied combinations that can be run completely user side; streamline the process for ingestion of user's provided lists
2. Source mappings of attributes from SNOMED CT and Nebraska Lexicon (**highest priority**)
3. Maintain term replacement list, update it from ICD-O source website. Manage deprecation and replacement mapping in OMOP CDM (**highest priority**)
4. Implement Hierarchical levels for Histology; build and support combinations with hierarchical levels of ICD Topography.

### SNOMED Extension
Eventually ICD-O vocabulary eventually will be implemented as a source to formulate logical extension of SNOMED vocabulary. Until that, it is supported as a standalone vocabulary.
**Meeting Date: 10/23/2019**

Attendees: Michael Gurley <m-gurley@northwestern.edu>; Robert Miller <rmiller1@tuftsmedicalcenter.org>; Anastasios Siapos <anastasios.siapos@iqvia.com>; yili.zhang@northwestern.edu; nicolas.niklas@iqvia.com; Yang, Qi <Qi.Yang@us.imshealth.com>; Reich, Christian <CReich@us.imshealth.com>; awilliams15@tuftsmedicalcenter.org

Key Points: 
1. Team discussed the milestone 'Running an Oncology Drug Regimen Extraction Challenge'. Anastasios walked the team through the Oncology Regimen Algorithm Packet that he has created. The packets can be found in the link [OncoRegimenFinder Packets ](https://github.com/OHDSI/OncologyWG/tree/master/OncoRegimenFinderV3)https://github.com/OHDSI/OncologyWG/tree/master/OncoRegimenFinderV3
2. The regimen algorithm is needed if we want to ETL EHR data into Episode tables then we need to algorithmically derive regimen so it's important to have a well defined structure.
3. The current algorithm is using the Hemonc.org temporal characteristics like schedule, dosing through a separate structure outside of the OMOP vocabulary. 
4. There is documentation on how to run the scripts. Anastasios will document steps to test the algorithm. 
5. MSKCC is in the process of converting Medications data to OMOP (timeframe is 2 months), they should be able to run the algorithm and validate it against their data.
6. Jeremy can be utilized to establish validation process/strategy. Our validation process would help informing him where the gaps are. So not only validating how well it works, also validate where it fails. Essentially, identifying the limitations for further improvement. 
7. There is a task to incorporate temporal aspects of hemo.org vocabulary to OMOP vocabulary, this needs to be done so competing algorithms could potentially use it.
8. Chan offered up his strategist to help with the validation process by running the algorithm on their data. Plan is to run it on colon cancer regimen. Phase 1 is identifying the ingredients correctly. Phase 2 (Anastasios project) will produce # of the cycles.
9. Chan, Michael (Northwestern data), Robert (TUFTS), Columbia are potential data partners that could run existing algorithm against their data.
10. For the vocabulary effort, Rimma will need the disambiguate scripts (Ambiguous schemas and variables that disambiguate) for validation on a subset of the tables. After the validation on a small set of tables, the remainder tables will be populated. Dima will need the links to the scripts. There is [issue # 113](https://github.com/OHDSI/OncologyWG/issues/113) https://github.com/OHDSI/OncologyWG/issues/113 that's associate with this topic. Michael's SQL is referenced in the task. Robert will add his script to the task



****Meeting Date: 10/17/2019***

Attendees: Michael Gurley <m-gurley@northwestern.edu>; Robert Miller <rmiller1@tuftsmedicalcenter.org>; Anastasios Siapos <anastasios.siapos@iqvia.com>; yili.zhang@northwestern.edu; nicolas.niklas@iqvia.com; Yang, Qi <Qi.Yang@us.imshealth.com>; Reich, Christian <CReich@us.imshealth.com>; awilliams15@tuftsmedicalcenter.org

Key Points: 
1. The next immediate goals are to (1) fix bugs identified in the first version of the Oncology CDM extension (2) ETL changes to incorporate NAACCR vocabulary (3) re-run ETL for additional use cases and with additional data partners (4) Running the 'Oncology Drug Regimen Extraction Challenge’ with additional data. 
2. Group went through the tasks assigned to Milestone #1 - Rerun symposium plots with expanded participation and identified high priority tasks and assignments. Issues have been updated with this information.
3. For the task [#114](//github.com/user/project/issues/114) - Polish symposium analytical packages, Andrew and Chan will work with Martin and also consult with Kristin.
4. Obtaining NAACCR data was identified as being of high priority for the Outreach/Research group discussion.
5. Following tasks were identified for future sprints (1) [#22](//github.com/user/project/issues/22), [#152](//github.com/user/project/issues/152), [#11](//github.com/user/project/issues/111).
6. For the milestone -> Running an 'Oncology Drug Regimen Extraction Challenge’, Robert will run the OncoRegimenFinder script that Anastasios created with the Tufts data.
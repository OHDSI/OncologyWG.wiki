## Outreach Meeting Notes 6/16/2020

1. Algorithm development project (Robert M) -> Deriving Progression/Recurrence/Response/and other Episodes from EHR data 

What do we need:

There is a need to identify cancer recurrence for the Oncology model. In most current cancer research settings, cancer recurrence/progression/metastasis data is manually curated by humans reading notes, looking at imaging exams reports/actual images and clinic progress notes and inspecting discrete variables in an EHR. The algorithm needs to bring in NLP over text reports Or even machine learning over Dicom. 

Need a tool that incorporates an inferential engine that runs on cancer EHR and writes out results such as -> For patient A, from this date to this date -> initial diagnosis, from this date to this date -> first line of treatment, from this date to this date -> remission, from this date to this date -> recurrence etc write this out in a table. The whole pathway of the cancer. Anyone that has the data will run this and get an abstraction of data in the pathway.

An OMOP instance that informs about the patients that had cancer diagnosis on this date is available thru tumor registry loading and we want the algorithm to tell us when they had subsequent episode from that first occurrence. 

Why do we need this:

Recurrence is a critical endpoint for cancer patients and a key driver of the burden of disease yet information on recurrence and disease progression is not included in cancer registries. To answer the question, “Can rich clinical and administrative data be mined to identify recurrence events in an automated and scalable manner?” requires defining recurrence, identifying types of predictors that might be informative, sourcing the relevant data streams, and developing a prediction algorithm that has adequate predictive performance. The question of what constitutes adequate predictive performance is crucially linked to the way the predictions are ultimately going to be integrated into an existing registry infrastructure.

How can we do this:

Develop an algorithm to identify patients with cancer recurrence using some ground truth (Data points will emerge from the work. Need to identify which patient the cancer recurred thru chart abstraction or some pre-existing chart abstracted data that has already done the work to time or recurrence for a cancer. NU does not have this. Best to start from scratch and do the chart abstraction from ground up for one type of cancer).

The algorithm would run against an OMOP instance. Output insertions into an OMOP instance the cancer recurrence and time. Time intervals/eras. Use the cohorts identified in #1 to work on problem of assigning a date to the recurrence. 

Next Steps:

To obtain curated (chart abstracted) data from NU or Tufts, a project protocol suitable to be submitted to an IRB will need to be drafted. Michael and Andrew: talk to Firas at NU about doing this jointly.
Funding to support the chart abstraction and to create gold standards to compare Robert's output against. Access to data is going to cost money -> NU needs funding to develop cohorts because they don’t have a mega OMOP instance. Also need funding for chart abstraction set of patients that have their cancer recurrence to be algorithmic-ally derived. The data development is just as important as developing the algorithm.

Phase 1

> Re-engage with Ruth as she is eager to make active use of OMOP and evidence that can be generated from OMOP. 

> From NCI’s perspective, Donna will help advise us on the rules to submit a proposal and find the appropriate team that she can help us connect with for the potential application related to recurrence work at SEER. 

> Robert will come up with requirements based on the above discussion and get a sign-off on the requirements.

> Robert will speak with Makabi and to check if they have funding opportunities for this.


## Outreach Meeting Notes 5/5/2020

### JCO CCI Special Edition Paper publication -> Rimma to setup meeting to discuss this further. Due in July.
1. Background/Problem Statement (Challenges related to research across diff assets, there is no standard to get insight out of patients, review of different classification systems, how our Oncology harmonization efforts are going to be used by the OHDSI community to do open science research in accordance with what NIH- FAIR—Findable, Accessible, Interoperable, Reusable guidelines)
2. Normalizing ICO-SNOMED
3. Normalizing CAP in terms of classification
4. Integrating NAACCR, challenges and next steps
5. Data model for Oncology (Episodes and connection between cancer diagnosis and modifiers)

### Sync up on discussion/follow-up items with Jeremy and Donna 

1. Long-term -> Any elements of CANMed that are valuable will be incorporated in Hemonc.org in the future. CANMed is the Drug part of OROT. It has the curation of cancer indication for organ. It has curation of 95% certainty of a cancer drug treatment, this is what HemOnc.org does not have. So far, we have manual curated drugs for active treatments. 

2. Medium-term -> If Jeremy can provide a list of OncoTree mappings (Ontology system created by 3 institutions), Rimma can provide high level classification which can be mapped to SNOMED.

3. Short-term -> Donna curate the list of ATC/ Hemonc.org agents is the best we can do. 

4. Hemonc.org’s disease indications mapping to SNOMED, Jeremy explained that indications are done at a much higher level than diagnoses. Therefore, it does not make sense to map to ICDO -> Do we need anything from Jeremy? 

5. Per Christian -> The steps in sequential order are as below:

6. Get standard concepts for Genomic Aberrations (point mutations, insertions, deletions, and copy-number variations.)

7. Get standard concepts for Staging

8. Get standard concepts for Tumor Attributes

9. Map NAACR, CAP, AJCC into these

10. OROT -> Surgery and Radiotherapy old version. Need new version from Valentina.

11. Incorporate high group therapy mappings for Radiotherapy and Surgeries into OMOP vocabulary

12. Definitions of active treatment by CCC19 (Treatment is active) -> 3 months prior to COVID diagnosis on cancer-directed drugs, radiotherapy, surgery, or BMT

13. Definitions of Active/Non-Active Cancer -> Remission/No Evidence/Active Cancer Responding/ Active Cancer Stable/ Active Cancer Worsening/ Active Cancer Unknown 

14. Inclusion of cancer diagnosis (Disease is active) -> 3 year back is too short, at least 5 years

### Discuss Nebraska Lexicon funding and next steps to help them complete the mapping

1. On-hold for now since Nebraska Lexicon is busy with COVID issues

### Status on CAP license -> Christian to reach out for license. Has requested feedback from Mik and Michael on their assessment of mapping of histology. 




## Meeting Notes 2/4

1)	EU Oncology Workshop
a.	First goal with the EU Oncology Workshop is to orient the participants towards an introduction of OHDSI. Benefits of a common data model and vocabulary. How can the CDM be leveraged in the Oncology space. 
b.	Further down the line we can prepare to talk about the comparison between registries used in EU/Korea and NAACCR/SEER. How much can be leveraged from the work that’s already been done in NAACCR.
c.	Prepare some use cases to show in the workshop -> National Cancer registries (EU/Korea/US) need to start to understand how surveillance epidemiology can benefit from the international contrast.
2)	Focused discussion with Donna
a.	Understand and define what we’re going to do with SEER, their analytical goals, the capacity to what OHDSI would bring to what SEER is able to do and extending the registry work that we’ve done in NAACCR to SEER databases and the strategy for that. Give Donna some sense of the capacity of linking between EHR and registry as well as tackling issues around recurrence within the OHDSI community. 
3)	We’ve been taking individual institutions who have a mix of EHR and Tumor Registry data and converting their tumor registry to Oncology. SEER is the collection of all the submissions of all the institutions into one national database. By converting their nationalized database to the OMOP CDM, they could take their entire pool of cancer database and compare it to other national registries like Netherlands, Norway etc. 
4)	Documentation
a.	NAACCR mapping to OMOP -> Rimma
b.	Derivation of episodes (Treatment Courses and Disease Episodes) -> Rimma
c.	Chemotherapy Regimen ->?? (Need assignment)
d.	SQL ETL section, Unit Testing -> Development Subgroup (Need assignment) # No code just references to the code
e.	Analysis section ->?? (Need assignment)
f.	Tutorial -> Slide deck that would go through the above sections, describe what the model is, what the vocabulary is and explain them in detail with the above.
g.	ETA for completion of documentation and slide deck is 3/6. Review with Chan to ensure his needs for the EU Oncology workshop are met.
5)	Add an effort to highlight/understand/discuss factors that distinguishes the OHDSI Oncology efforts from what other organizations (Trinetics/other efforts) are doing to get Oncology data to support large scale Oncology research. This could be a good review paper and opportunity for a student (informatics) to work on.   
6)	Andrew, Christian and Rimma are invited to publish in the journal of cancer informatics. This is going to be done under the category of using classification systems. Deadline is in May 2020.
7)	Prep for AMIA
a.	In the context of standardizing to SNOMED the Nebraska protocols and talk about incorporating Nebraska mapping into OHDSI. Work being done at MSK to standardize pathology report.
b.	Submit a panel proposal on the topic of standardization of cancer data solutions.  Present our solution and invite competitors (mCode, Gini – Jeremy, FDA - Mitra) to present theirs. Deadline to submit the panel proposal is March 11. We need to get other people as well to agree to participant in this panel discussion. 


**Meeting Date: 11/5/2019**

Attendees: Michael Gurley <m-gurley@northwestern.edu>; Robert Miller <rmiller1@tuftsmedicalcenter.org>; Anastasios Siapos <anastasios.siapos@iqvia.com>; Reich, Christian <CReich@us.imshealth.com>; awilliams15@tuftsmedicalcenter.org; Rimma Belenkaya <rimma.belenkaya@gmail.com>; Leanne Goldstein <goldstein.leanne@gmail.com>;Shaadi Mehr <mehrs@themmrf.org>

1) For [Issue 178](https://github.com/OHDSI/OncologyWG/issues/178), [Issue 153](https://github.com/OHDSI/OncologyWG/issues/153), [Issue 154](https://github.com/OHDSI/OncologyWG/issues/154) -> Christian will meet with Andrew this week and come up with a plan and next steps on engagement efforts with the standards organizations. The plan is to reach out to them by the middle of November.
2) [Issue 155](https://github.com/OHDSI/OncologyWG/issues/155) -> Rimma will reach out to IMO again post recent meeting cancellation and try to setup another session with them. The goal is to see if they will do the vocabulary work for the NAACCR standard.
3) [Issue 180](https://github.com/OHDSI/OncologyWG/issues/180) -> This is lower priority compared to above issues. Meera is currently evaluating their model to see if it will work for other registries and genomic.
4) [Issue 192](https://github.com/OHDSI/OncologyWG/issues/192) -> This issue has a pre-requisite [Issue 179](https://github.com/OHDSI/OncologyWG/issues/179). Rimma and Dima will meet to discuss [Issue 179](https://github.com/OHDSI/OncologyWG/issues/179) in the coming weeks.
5) [Issue 182](https://github.com/OHDSI/OncologyWG/issues/182) -> Meeting has been scheduled for Monday 11/11 to discuss the 8th edition of the staging system. 

Next steps:
1) Andrew and Christian to meet this week or next to discuss a plan to engage with NAACCR, SEER, CAP and Nebraska Lexicon.
2) Rimma and Dima to meet to discuss steps for the evaluation of Nebraska Lexicon
3) Shilpa to create forum post for soliciting use cases for Oncology CDM and Drug Regimen Algorithm
4) Shilpa will work with Christian and Andrew to solicit update on progress of data source outreach efforts


**Meeting Date: 10/22/2019**

Attendees: Michael Gurley <m-gurley@northwestern.edu>; Robert Miller <rmiller1@tuftsmedicalcenter.org>; Anastasios Siapos <anastasios.siapos@iqvia.com>; Reich, Christian <CReich@us.imshealth.com>; awilliams15@tuftsmedicalcenter.org; Rimma Belenkaya <rimma.belenkaya@gmail.com>

1) Outreach/Research - Andrew to reach out to SEER to understand the NAACCR-SEER relationship and how we can leverage them to map NAACCR to the standard vocabulary (Andrew to work with Eric Durman)

2) Outreach - Andrew to reach out to NAACCR in the next month and find out if they have any mapping plans and figure out if there is a possibility to piggy back on it.

3) CDM/Vocabulary - Evaluation of Nebraska Lexicon to identify gaps, propose a solution that will work for them (Possibly Michael).

4) Outreach/Research - Reach out to CAP and Campbells (Nebraska Lexicon), share our proposal with them (based on our evaluation in #3) to expedite their mapping efforts and formalize our relationships. (Rimma and Christian will drive this effort)

5) Outreach/Research - Rimma will do an evaluation of the MCOD model, look at their clinical and genomic data mode, identify what's useful for us. At the same time, we have to make friends with them, propose to execute their model with our use cases with retrospective data, developer a crosswalk for interoperability. (Rimma and Christian possibly to work with MCOD?)

6) Outreach/Research - Rimma will arrange a meeting with IMO (include Christian; 2nd week of November) to discuss our proposal with them and recruit them to do vocabulary mapping work for us.

** Meeting Notes 2/4.20 **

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

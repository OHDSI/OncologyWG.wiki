
**Meeting Notes : 11/15/2019
  
Attendees: Meera Patel, Seojeong Shin, Michael Gurley, Seng Chan You, Asieh Golozar <asieh.golozar@gmail.com>, watsona1@mskcc.org, Gaentzsch, Ricarda <rgaentzsch@uk.imshealth.com>

1) With the ultimate goal being to standardize genomic data to enhance clinical decision-making in cancer, Meera presented a use case from her organization to walk through the challenges, vocabulary standardization areas and next steps.

2) Standardizing genomic data requires getting the molecular signature of the somatic variance of the solid tumor.

3) Tumor cohorting as it exists at MSKCC:
(a) Germline mutations (BRCA) > Need to distinguishing between germline mutations and somatic mutations. Chan confirmed that his model does include this status.
(b) Receptor status of the tumor: ER/HER/PR status guides treatment selection because the drugs bind to these receptors to take effect. Chan will verify if the model can represent the receptor status on the variant level.
(c) Metastasis versus primary versus local versus distal recurrence so far (Descriptive statistics of actionable mutations. These are included since clinical manifestation to know for the use case) > This is represented by the Oncology model. 

4) Based on the above, the goal is to figure out the representation of BCRA, ER/HER/PR statuses in the new Genomic model. This would require joining the Genomic data with Oncology model to tie it to the clinical aspects of the decision making.

5) Cohort further to get the molecular signatures:
(a) gene - Represent gene names instead of codes. 
(b) locus - Challenges with standardizing this information. We need to know what the ranges mean.
nucleotide
(c) AA - Chan has the rules for this signature in their model. This was not created for OHDSI but for another organization. (http://varnomen.hgvs.org/, https://github.com/biocommons/hgvs) 
(d) Nucleotide and Aberration_Type - Chan has figured out how to standardize this in the model. The sequence ontology system was used to generate the hierarchy (http://www.sequenceontology.org/browser/obob.cgi). Need to investigate Aberration_Type since it differs among institutions. This is a known challenge. 
(d) fold_change - This represents the exponential changes in QPCR when representing quantities between baselines. This may not be of value for our use case.

Meera will place the spreadsheet with the molecular signatures on the Git.

6) Need vocabulary team to evaluate the above rules for standardization.

1. First require ensuring that these values are standard vocabulary so requires assessing coverage
2. assessing what is important to include as part of the molecular signature
3. Assessing how this fits into the model

Other factors to consider:
MSI
Tumor mutational burden

outcomes:
Focus on validated outcomes

treatment response and performance (ie adverse effects)
-surgical
-neoadjuvant
-adjuvant
Risk for recurrence
Progression

foundational work for even greater granularity
pharmacogenomics
immunogenomics



-Assessing coverage with TCGA vocabulary
-representation of ER


Useful link
https://www.youtube.com/watch?v=oU8gvqHGXRc

http://www.sequenceontology.org/browser/obob.cgi





**Meeting Notes : 11/01/2019
  
Attendees: Meera Patel, Shaadi Mehr, Andrew Williams, Seojeong Shin, Christian Reich, Michael Gurley, Seng Chan You  
  
Key Points:  
* Shaadi shared the CoMMpass open-source Multiple Myeloma dataset (https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/study.cgi?study_id=phs000748.v1.p1) as an example of the type of genomics data that is available for use case development  
* Shaadi will be sharing Multiple Myeloma use cases once it is approved by her organization's leadership 
* Chan will reach out to TCGA to get approval to share the TCGA data for the group to explore in its use to standardize each institution's vocabularies. Michael mentioned that since most institutions use the same subset of vendors (Archer, Guardant, Tempus, Foundation Medicine, etc...) that there will be significant overlap in the format and other conventions that each of our institutional data can be found in.
* The following resources were shared for exploration:  Biothings: https://biothings.io/explorer/, http://www.cbioportal.org/,  GA4GH: https://www.ga4gh.org/community/  
  
Actionable Steps for next meeting:   
* Meera to prepare a brief overview of mCode and how it compares to our G-CDM model 
* Chan to share the TCGA data, but this may need to be tabled for subsequent meetings if the group doesn't get approval to share it by next week.  
* Use cases: Shaadi will share MMRF use cases once she receives approval, Meera will be sharing Breast Cancer use cases once she gets a greater understanding and what type of data is available at her institution and the level of granularity that is possible based on this data . 
* Update Data Source wiki accordingly   
  
**Meeting Notes : 10/25/2019

Attendees: Meera Patel <PatelM9@mskcc.org>; Seng Chan You <applegna@gmail.com>; awilliams15@tuftsmedicalcenter.org; Michael J Gurley <m-gurley@northwestern.edu>; Christian Reich <reich@ohdsi.org>

Key Points: 

1. The team decided to start with the 2 tasks in parallel in order to establish the scope of the next phase of the Genomic extension efforts (a) [Issue 172](https://github.com/OHDSI/OncologyWG/issues/172) (b) [Issue 174](https://github.com/OHDSI/OncologyWG/issues/174)
2. For issue 172 -> we have a use case from Meera's organization as well as Shaddi's organization. Issue 171 will be used to capture additional use cases from the OHDSI community.
3. The use cases will help us determine what type of studies are of interest to the research community, what we need to focus our attention on and what kind of data we will need to execute the research study. 
4. As a starting point a basic use case we could start with is writing a query for sites that have genomic data, give us the frequency of cancer types for which genomic tests are ordered. 
5. Meera also suggested a typical use case from MSKCC, for breast cancer capture the genomic markers that are routinely taken.
6. For issue 174 - > the goal is to do a descriptive analysis of the data we have so far (Northwestern, MSKCC etc) and the additional data we will obtain from the OHDSI community in order to determine what kind of data (survey the data) we have to run the studies. 
7. A repo is being created to capture some of the key data description attributes like Data/Population characterization, registry, site name, EHR, Trial etc have been identified as fields of interest. The repo will be published on the OHDSI website along with a link to Chan's paper to provide information to the participants interested in lending their data or use cases to the Genomic project.
8. [Issue 171](https://github.com/OHDSI/OncologyWG/issues/171) will be published out to the OHDSI community to gather additional use cases besides the ones mentioned in #4 and #5 above.
 

**Meeting Notes : 10/18/2019

Attendees: Meera Patel <PatelM9@mskcc.org>; Seng Chan You <applegna@gmail.com>; Shaadi Mehr <mehrs@themmrf.org>; Asieh Golozar <asieh.golozar@gmail.com>; rmiller1@tuftsmedicalcenter.org; awilliams15@tuftsmedicalcenter.org; Michael J Gurley <m-gurley@northwestern.edu>; rwpark99@gmail.com; lucid90sj@gmail.com; Denys denys.kaduk@odysseusinc.com


Key Points: 
1.	Chan walked through what has been accomplished so far with the Genomic extension of the CDM model (G-CDM).
2.	Goal of the meeting was to solicit participation to run use cases/research questions against the Genomic Common Data Model (G-CDM).
3.	Team has decided to explore the below tasks as next steps:
•	Create a list of genomic terms to come up with a mapping strategy and centralize existing standard genomic vocabularies
•	Articulate a minimum of 3 genomics use cases framed as high-level research questions
•	Fine tune the model based on the output of running additional use cases
4.	Shaadi has some research questions for which she needs approval from her organizations Chief Medical Office before she can bring them to the subgroup

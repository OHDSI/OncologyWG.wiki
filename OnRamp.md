# Difference between ETLing general patient and cancer data?
Oncology is a branch of medicine that focuses on cancer, or malignant neoplasm, which is a disease in which some of the body's cells grow uncontrollably and can spread to other parts of the body.

**→ This guideline does not apply to benign tumors (those which do not invade other tissue or spread) or borderline tumors.**

While the OMOP CDM aims to model the whole patient experience during illness and interactions with the healthcare system, studying cancer demands an even higher level of standardization, including:
-   Accurate cancer diagnoses
-   Disease progression (disease dynamic attributes)
-   Diagnostic findings
-   Specific cancer treatments
-   Treatment outcomes
While not part of cancer data directly, risk factors and comorbidities are also essential for cancer research and require a high quality of capture.

<table>
  <tr>
    <td>

<h2>ETL guideline for Conditions</h2>

<p>
When writing <code>CONDITION_OCCURRENCE</code> records, you will come across the following mapping scenarios for the <code>condition_concept_id</code> field:
</p>

<p><strong>1. Map to cancer condition</strong></p>
  <p>
    If your data have source codes or unstructured free text fields, try mapping them to proper cancer conditions (those with histology and topography) before reverting to one-legged or shallow concepts.
  </p>
  <p>
    If you must choose between a malignant and a primary malignant concept of the same histology and topography, pick the malignant and ignore the primary malignant version.
  </p>
  <p>
    If different records of the same cancer contain concepts of different granularity depth (e.g. sometimes “Acinar cell carcinoma of body of pancreas” and sometimes “Malignant tumor of pancreas”), do not try to harmonize them.
  </p>


<p><strong>2. Combine histology and topography concepts to proper cancer condition</strong></p>
    In many source data, histology and topography records are provided separately and no proper cancer diagnosis is given.
</p>
<ul>
  <li>
    If you have ICDO3 histology and topography records only, concatenate their concept codes with a dash and look up the resulting condition concept (e.g. <em>8550/3</em> + <em>C25.1</em> → <em>8550/3-C25.1</em>).
  </li>
  <li>
    If ICDO3 condition concepts contain a <code>NULL</code> concept code, extract the histology or topography component and combine as above.
  </li>
  <li>
    If you have mixed SNOMED and ICDO3 concepts (or SNOMED only), use the provided combination table.
  </li>
  <li>
    If no valid concept can be found, the combination is not valid and nothing should be written out.
  </li>
</ul>

<p><strong>3. Split extra attributes beyond histology and topography</strong></p>
  <p>
    Source conditions may contain attributes beyond histology and topography (e.g. therapy-associated, recurrence, comorbid conditions).
  </p>
  <p>
    These attributes must be split off and written as Cancer Modifiers, Episodes, or other Conditions.
  </p>
  <p>
    Only the proper cancer condition should be recorded in <code>CONDITION_OCCURRENCE</code>.
  </p>
    </td>
  </tr>
</table>

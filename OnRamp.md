<table>
  <tr>
    <td>

<h2>ETL guideline for Conditions</h2>

<p>
When writing <code>CONDITION_OCCURRENCE</code> records, you will come across the following mapping scenarios for the <code>condition_concept_id</code> field:
</p>

<p><strong>1. Map to cancer condition</strong></p>
<ul>
  <li>
    If your data have source codes or unstructured free text fields, try mapping them to proper cancer conditions (those with histology and topography) before reverting to one-legged or shallow concepts.
  </li>
  <li>
    If you must choose between a malignant and a primary malignant concept of the same histology and topography, pick the malignant and ignore the primary malignant version.
  </li>
  <li>
    If different records of the same cancer contain concepts of different granularity depth (e.g. sometimes “Acinar cell carcinoma of body of pancreas” and sometimes “Malignant tumor of pancreas”), do not try to harmonize them.
  </li>
</ul>

<p><strong>2. Combine histology and topography concepts to proper cancer condition</strong></p>
<ul>
  <li>
    In many source data, histology and topography records are provided separately and no proper cancer diagnosis is given.
  </li>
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
<ul>
  <li>
    Source conditions may contain attributes beyond histology and topography (e.g. therapy-associated, recurrence, comorbid conditions).
  </li>
  <li>
    These attributes must be split off and written as Cancer Modifiers, Episodes, or other Conditions.
  </li>
  <li>
    Only the proper cancer condition should be recorded in <code>CONDITION_OCCURRENCE</code>.
  </li>
</ul>

    </td>
  </tr>
</table>

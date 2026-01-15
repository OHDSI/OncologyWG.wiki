<table>
  <tr>
    <td>

<h2>ETL guideline for Conditions</h2>

<p>
When writing <code>CONDITION_OCCURRENCE</code> records, you will come across the following mapping scenarios for the <code>condition_concept_id</code> field:
</p>

<ol>
  <li>
    <strong>Map to cancer condition</strong><br>
    If your data have source codes or unstructured free text fields, try mapping them to proper cancer conditions (those with histology and topography), before you revert to one-legged or shallow concepts. If you must choose between a malignant and a primary malignant concept of the same histology and topography, pick the malignant and ignore the primary malignant version. If different records of the same cancer contain concepts of different granularity depth (e.g. sometimes as Acinar cell carcinoma of body of pancreas and sometimes as Malignant tumor of pancreas), do not worry and do not try to harmonize.
  </li>

  <li>
    <strong>Combine histology and topography concepts to proper cancer condition</strong>
    <p>
      In many source data, histology and topography records are provided separately and no proper cancer diagnosis is given. Alternatively, histology concepts are given as one-legged conditions, and topography concepts are provided as shallow concepts, or a combination of the above.
    </p>
    <p>
      If you have ICDO3 histology and topography records only, concatenate their concept codes with a dash and look up the condition concept. Example: histology <em>8550/3</em> and topography <em>C25.1</em> → <em>8550/3-C25.1</em>.
    </p>
    <p>
      If you have mixed SNOMED and ICDO3 (or SNOMED only), use the provided combination table.
    </p>
    <p>
      If no valid concept can be found, do not write out a condition.
    </p>
  </li>

  <li>
    <strong>Split extra attributes beyond histology and topography</strong><br>
    Additional attributes (e.g. therapy-associated, recurrence, comorbid conditions) must be split off and recorded separately as Cancer Modifiers, Episodes, or other Conditions. Only the proper cancer condition should remain in <code>CONDITION_OCCURRENCE</code>.
  </li>
</ol>

    </td>
  </tr>
</table>

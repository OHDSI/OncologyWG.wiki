The EPISODE_EVENT table connects qualifying clinical events (VISIT_OCCURRENCE, DRUG_EXPOSURE, PROCEDURE_OCCURRENCE, DEVICE_EXPOSURE) to the appropriate EPISODE entry.  The EPISODE_EVENT table supports the linkage of an EPISODE abstraction to the low-level clinical events that implement the EPISODE abstraction.

Field|Required|Type|Description
:------------------|:--------|:------------|:----------------------------------
|episode_id|Yes|bigint|A foreign key identifier to the Episode that the Episode Event belongs to.|
|event_id|Yes|bigint|A foreign key identifier to the underlying event (condition, procedure, measurement, etc.) record in a respective table for which an episode is recorded.|
|episode_event_field_concept_id|Yes|int|A foreign key identifier to the standardized concept corresponding to the table primary key column (condition_occurrence.condition_occurrence_id, procedure_occurrence.procedure_occurrence_id, measurment.measurment_id etc.) where the underlying event is stored.|


### Conventions

No.| Convention Description|
------------------|--------------------------|
1|Some episodes may not have links to any underlying clinical events. For such episodes, the EPISODE_EVENT table is not populated.|
[Treatment Episode:](https://github.com/OHDSI/OncologyWG/tree/master/OncoRegimenFinderV3) This package identifies oncology regimens. The first step is to identify all patients who have been exposed with an Antineoplastic Agent (ATC code). Second step is to collapse the antineoplastic agents into regimens when there is a date difference less that @date_lag_input(30days is used as standard).


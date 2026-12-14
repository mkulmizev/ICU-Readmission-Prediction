# INFO 324 Project: 30 Day ICU Readmission Predictions

## Setup Details:

1. Clone this folder into your INFO324 folder (where you did all of the coding work for this class), as I used the .yml file for this class for the environment.

2. Create a seperate folder inside your INFO324 folder called 'data', and place all the required csv files in there. These are the MIMIC tables that I used:

- PATIENTS
- ADMISSIONS
- DIAGNOSES_ICD
- PROCEDURES_ICD
- LABEVENTS

I also used these dictionary tables to convert the diagnosis/procedure/labe event identifiers into readable names for the final model's feature importance chart:

- D_LABITEMS
- D_ICD_DIAGNOSES
- D_ICD_PROCEDURES

None of the outputs contain raw MIMIC data.
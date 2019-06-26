This page is the starting page for the work the group is doing on making a data model for the Minimal Data Elements list of ASTRO that conforms to OBO foundry principles.

# Minimal Data Elements

## Treatment Course Data Elements 

| Data Element | Definition | Detail |
| ------------ | ---------- | ------ |
| Diagnosis | Identify disease(s) relevant to treatment | ICD-10 |
| Modality | Radiation type - Records the list of all modalities used during treatment course (Check all that apply) | List provided |
| Technique|Treatment delivery method - Records the list of all techniques used during treatment course (Check all that apply)|List provided|
|Number of fractions planned|Records the total number of treatments prescribed in a treatment|| 
|Number of fractions delivered|Records the total number of treatments delivered in a treatment course||
|Start date of treatment|Indicates the date on which the patient commences course of delivered radiation treatment|MMDDYYYY|
|End date of treatment|Indicates the date on which the patient ends/completes a course of delivered radiation treatment|	MMDDYYYY|

## Prescribed Dose Level Data Elements

| Data Element | Definition | Detail |
| ------------ | ---------- | ------ |
|Anatomic site of each prescribed dose level|Indicates the primary anatomic site(s) targets for each dose level|Reference the Standards for Oncology Registry Entry|
|Total dose planned for each prescribed dose level|Dose prescribed to each dose level|cGy|
|Total dose delivered for each prescribed dose level|Dose delivered to each dose level|cGy|

# Links
* [MDE - ASTRO](https://www.astro.org/Patient-Care-and-Research/Clinical-Practice-Statements/Minimum-Data-Element)
* [Bona et al paper on "Ontology-Enhanced Representations of Non-image Data in The Cancer Imaging Archive"](http://ceur-ws.org/Vol-2285/ICBO_2018_paper_37.pdf)
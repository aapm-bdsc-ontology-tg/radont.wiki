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

## Anatomic site
The STandards for Oncology Registry Entry (STORE) primary site are _"The instructions for coding primary site are found in the “Topography” section of the ICD-O-3 “Coding Guidelines for Topography and Morphology” (ICD-O-3 pp. 23–26)."_
Now if one looks at the mentioned Topography section of ICD-O-3 a problem occurs because _"The topography code indicates the site of origin of  a  neoplasm;  in  other  words,  where  the  tumor  arose"_ 
This is NOT what we mean by site I think, the site of a bone metastasis of breast cancer origin is the bone and not the breast. 

# Links
* [MDE - ASTRO](https://www.astro.org/Patient-Care-and-Research/Clinical-Practice-Statements/Minimum-Data-Element)
* [STandards for Oncology Registry Entry (STORE)](https://www.facs.org/quality-programs/cancer/ncdb/registrymanuals/cocmanuals)
* [Bona et al paper on "Ontology-Enhanced Representations of Non-image Data in The Cancer Imaging Archive"](http://ceur-ws.org/Vol-2285/ICBO_2018_paper_37.pdf)

***
Here is a quick effort to show show how we can match the ontology to the ASTRO's MDE and an example patient from our database. (I make no claim of accuracy or even intelligibility)

* Play with a sample case:
* Patient: MOSAIQ:PATIENT
* Patient name: Tom Bayes
* Site: pelvis
* Total dose: 25 Gy
* Fraction dose: 5 Gy
* No. of Fractions: Total dose / fraction dose
* Modality: EBRT-photons, 10 MV
* Technique: VMAT
* Device: Alki
* Image guidance: CBCT

***

* MOSAIQ:  name space of UW's OIS
* foaf:  name space of friends of a friend ontology
* ICD10: name space for tumor diagnoses
* anat: name space for yet to be decided anatomy ontology
* SOO:  name space of some other ontology which we haven't decided on yet
* rto: our ontology

***

* <MOSAIQ:PATIENT> rdf#type <rto:patient>
* <MOSAIQ:PATIENT> foaf#name "Tom Bayes"
* <MOSAIQ:site> rdf#type <rto:treatment_site>
* <MOSAIQ:Rx total dose> rdf#type <rto:total_radiation_dose_objective>
* <MOSAIQ:Rx fraction dose> rdf#type <rto:fractional_radiation_dose_objective>
* <MOSAIQ:machine> rdf#type <rto:radiation_therapy_device>
* <MOSAIQ:modality> rdf#type <rto:x_ray>
* <MOSAIQ:???> rdf#type <rto:modality_specification>        % Mosaiq does not have a field that matches ASTRO MDE definition of "modality
* <MOSAIQ:technique> rdf#type <rto:technique_specification>
* <MOSAIQ:technique> rto#has_part   <MOSAIQ:machine>
* <MOSAIQ:technique> rto#has_part <MOSAIQ:inverse_planned_specification>
* <MOSAIQ:plan.pdf> rdf#type <rto:radiation_therapy_plan_specification>
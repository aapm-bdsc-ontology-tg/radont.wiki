Attending: Mark Phillips

* RADONT vs OROO:  One question: will OROO ever be put into Turtle or RDF format?

 Mark noted that OROO looks a lot like a relational database.  For example, the Patient class has relationships such as 
* > RadationTherapyCourse	ChildClassOf	Patient	Many to One
* > Prescription	        ChildClassOf	Patient	Many to One
* > DiagnosisAndStaging	ChildClassOf	Patient	Many to One
* > TreatedPlan	        ChildClassOf	Patient	Many to One
* > TreatmentSession	ChildClassOf	Patient	Many to One

Patient then has attributes (Patient, MRN, Anonymized Patient Identifier, Data Set Identifier, Date of Birth, Year of Birth, Date of Death, Age At Date of Death, Cause of Death, Cause of Death Attributable to Treatment, Sex at Birth, Race, Ethnicity)

Do we want to include time and then make these different dates as subclasses? as properties? or can we do it somehow as just an individual?

In our ontology, we do not have the view that details of the treatment are actually subclass of a patient, which we view as a "Homo sapiens" with a role of "patient". What is the difference between attributes and these childless relations?

Radiation Therapy Prescriptions: 
Attributes: (DateOfRecord, AgeAtRecord, Name of Radiation Therapy Prescription, Target Volume-Dose Pair, Number of Treatment Sessions, Number of Sessions Per Day, Number of Sessions Per Week, Is Course Cumulative Prescription)


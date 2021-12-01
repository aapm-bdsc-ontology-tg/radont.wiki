Attending: Mark Phillips, Andre Dekker, Chuck Mayo, Jonathan Bon a

* Birthdate: should we even include such a basic things?  Could say that a person occupies a temporal region and the boundary is the birthdate.  In any case we still have to tell people how to deal with it--BFO compliant way.  www.ebi.ac.uk/efo/EFO_0004950
purl.obolibrary.org/obo/RO_0002223
* Related question: how do we instantiate weight? 
obi-ontology.org/docs/data-intro/
* Latest mCode definitions:
https://build.fhir.org/ig/HL7/fhir-mCODE-ig/branches/modality-technique/StructureDefinition-mcode-radiotherapy-modality-and-technique.html
* Discussion about how to find data that  match, e.g. IMRT.  Consensus that some concepts such as modality and technique are too contentious or not stable enough for us to include.  Rather, we make sure that we include the core elements, such as dynamic MLC and arcs, that everyone agrees could be part of some class, and then let inferencing build a triple with that class.  How do we do that?  Andre gives three ways (take example of two institutions defining IMRT with different number of control points):

    1. Inferencing realtime: design an institution specific ontology that includes the specification of 30 C.P. for IMRT.  Then let the inference engine map all treatments that include this element into the Institution:IMRT whenever a query comes in;
    2.  Let SPARQL do it.  Write a query that includes the necessary specifications.  Problem is that this is time-consuming and prone to error.
    3.  Like (1) but do the inferencing upfront and add the class Institution:IMRT in the stored triples.  

* Agreed that since there is no OBO ontology with abbreviation RTO, we will define ours as Radiation Therapy Ontology (RTO).  (There is a paper describing railroad infrastructure called Rail Topology Ontology which we will ignore)
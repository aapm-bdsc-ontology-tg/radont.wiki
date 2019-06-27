Below is a Google drawing which can be edited at the following [Google Drawing Link](https://docs.google.com/drawings/d/1MEPRt9TBTIfvdMIDd931bQJcVpDsaYKPohcATd8xwXw/edit?usp=sharing): 

![](https://docs.google.com/drawings/d/e/2PACX-1vQuffILnfxnbsI5sJP8AFBTO68Muv7RD06oNZFpMdqL4lL0kAEWachRMFw8GByXboZ5smMe8ua3CV4r/pub?w=960&h=720)

# Notes
* Bona et al uses IAO:Identifier but that is deprecated. Using NCIT:Identifier instead, with the caveat that the OBO version of NCIT is seen as experimental...
* Bona et al states _"Note that an OWL reasoner could infer more specific types for these instances from the assertions in Figure 2, and from logical definitions in the Disease Ontology, concluding e.g. that the instance of cancer inhering in the patient’s lung is an instance of lung cancer."_ but this is not true imo. The disease ontology states the e.g. the equivalent class of doid:"Prostate Cancer" is doid:Cancer ro:"located in" some uberon:"Prostate". 
Below is a Google drawing which can be edited at the following [Google Drawing Link](https://docs.google.com/drawings/d/1MEPRt9TBTIfvdMIDd931bQJcVpDsaYKPohcATd8xwXw/edit?usp=sharing): 

![](https://docs.google.com/drawings/d/e/2PACX-1vQuffILnfxnbsI5sJP8AFBTO68Muv7RD06oNZFpMdqL4lL0kAEWachRMFw8GByXboZ5smMe8ua3CV4r/pub?w=960&h=720)

# Notes
* Bona et al uses IAO:Identifier but that is deprecated. Using NCIT:Identifier instead, with the caveat that the OBO version of NCIT is seen as experimental...
* Bona et al states _"Note that an OWL reasoner could infer more specific types for these instances from the assertions in Figure 2, and from logical definitions in the Disease Ontology, concluding e.g. that the instance of cancer inhering in the patient’s lung is an instance of lung cancer."_ but this is not true imo. 
The disease ontology states for prostate cancer as the equivalent class
`cancer and (located in some prostate gland)`
Two comments on that

  * To use this reasoning from doid we should use the `ro:located in` property and not the `ro: inheres in` property that Bona et al suggested. 

  * I don't like this reasoning as a prostate cancer which has metastasized to spine, is still a prostate cancer even if it is not located in the prostate (indeed the prostate might no longer be present at all) and it is not a bone cancer even if it is located in the bone. Furthermore located in has independent continuant as its domain and its range. Inheres in assumes its domain is a dependent continuant, which is probably more correct for disorders. 
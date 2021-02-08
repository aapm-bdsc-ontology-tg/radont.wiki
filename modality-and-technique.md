Trying to make sense of modality and technique.  Background is (a) we really don't want to get too far into the weeds because we feel that these are contingent on developing equipment and different institutions, but (b) we don't have much choice if we want to be seen as relevant to the general community.  My current compromise is to define then, use axioms to include the elements that ASTRO uses to define them both, and plan on relying on the data for each instance to allow for a treatment to be identified by technique and modality if so wished.  ASTRO has now more or less defined modality as [external vs brachy plus the type of radiation].  Techniques is a list of approximately a dozen different techniques.  I have tried to extract the elements that are used to define these techniques (see below) but this needs work.  In addition, not all of these elements are currently in our ontology so they would have to be added if not.

I have put modality and technique under IAO classes and am relying on property "has participant" to connect an actual RT process and these classes.  (In the master file part of this GitHub, you can see three .png images: ontology1, method and technique. Here I will show a little bit)
> continuant
> > generically dependent continuant
> > > information content entity
> > > > directive information entity
> > > > > action specification
> > > > > > modality_specification

> > > > > > technique_specification

For modality, the axioms are as follows (again, in main directory you can see a protege screenshot and you can download radiant_PM.owl)
* 'has part' exactly 1 technique_specification
* 'has part' min 1 'subatomic particle'
* 'participates in' some 'radiation therapy procedure'

Similarly for technique, though for that the list is a little longer and is more equipment oriented.
* 'has part' exactly 1 'radiation therapy device'
* 'has part' exactly 1 'radiation therapy plan specification'
* 'has part' exactly 1 'subatomic particle'
* 'has part' min 1 dose_rate
* 'has part' some collimator
* 'participates in' some 'radiation therapy procedure'
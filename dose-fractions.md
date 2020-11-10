Here are some of the comments and arguments regarding the classes relating to dose fractions.

# Mark (28 Oct 20)
> Action specification vs objective specification:  Mark said that action specification fits the concept
of therapy plan well since the plan specifies the actions to be taken.  He was in favor of calling the planned dose an objective specification since it fits the definition of that entity pretty precisely.  Jonathan could accept this.

> dose: spent a lot of time on this one.  Planned dose vs delivered dose vs measured dose.  Planned and
measured doses are more or less straightforward. Difficult one is delivered dose.  Jonathan argued for calling it a calculation.  However, Mark argued that that does not capture the important details.  His narrative is that our notion of “delivered dose” is
an inference from the calculated dose using a robust model and an observation of our action of carrying out the radiation therapy session, i.e. we see that the monitor units, localization, etc meet our planned actions and the model gives us confidence that
a given amount of energy was absorbed by the body.  Problem with calculation is that if it isn’t delivered properly, e.g. to the arm rather than the abdomen, a different amount of energy will be absorbed.  Also not a measured datum since we don’t measure it.

# Chuck (28 Oct 20)
Hi Mark,
 
You may be overthinking it.
 
Delivered dose is the information on which we all take action as part of routine treatment and subsequent re-treatment.
 
It’s not a part of anyone’s reality to be able to take routine clinical action based measurements of doses to tissues. Also planned doses (i.e. we planned to deliver 35 fractions of Plan A) vs delivered doses (in actually we were only able to deliver 33 fractions of Plan A) doesn’t often propagate to outcomes.
 
Deformation and adaptive radiation therapy matter, but don’t we think of those as attributes the delivered dose reported (i.e. we’ll still be talking about the 1st order measure of 180 cGy in 25 fractions, but the deformation attribution will introduce a perturbation on the delivered dose. ) ?


# Mark (28 Oct 20)
I think we need to keep the distinction between planned dose and delivered dose.  Otherwise, one cannot distinguish the plan from the treatment.

I did have a class "radiation_absorbed_dose" as a subclass of a disposition.  Here is my definition and my reasoning for putting it this particular branch of the ontology:

definition "The amount of energy that is transferred from a collection of subatomic particles to some material object. [MP 8/4/20][Note, I originally classified this as a \"quality\" but disposition seems a bit closer--up for debate. MP]"

rdfs:comment "Rationale for this subclass (from Arp):
\"A realizable entity is thus defined as a specifically dependent continuant that has at least one independent continuant entity as its bearer, and whose instances canbe realized (...) in associated processes of specific correlated types in which the bearer participate.
   Examples of realizable entity include...., the disposition of a portion of blood to coagulate, the disposition of a portion of metal to conduct electricity...\"

and a few pages later:
\"A disposition is a realizable entity in virtue of which a process of a certain kind occurs (or can occur) in the independent continuant in which the disposition inheres.  This process is called the realization of the disposition.  The trigger might consist in the objects being placed in a certain external influence...\"

In my thinking the independent continuant is the collection of fundamental particles (x-rays, protons, electrons) that when encountering a material object, penetrate it and deposit energy.

# Andre (4 Nov 20)
I think you nailed it here Mark – for me this is a clear distinction between the two concepts including the fraction/total dose

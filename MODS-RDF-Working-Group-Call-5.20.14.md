MODS/RDF Working Group Conference Call 
May 20, 2014

**Present:** Melanie Wacker, Kathryn Pope, Amy Nurnberger, Brian Luna Lucero, Simone Sacchi, Christina Harlow, Jeff Mixter, Rebecca Guenther, Rob Hilliker, Nancy Fallgren, Ray Denenberg, Tracy Meehleib

**Minutes:** Brian Luna Lucero

###1. Vocabulary term as object of a triple. 
**Melanie:** This relates to many other possible properties. Consensus here will help elsewhere. In general, the comments on GitHub are in favor of one property.

**Rob:** Would we split literals and URIs?

**Ray:** What would be the range of a single property?

**Melanie:** Jeff said that we don’t need to define a range.

**Jeff:** Right, we could suggest but not define the range in order to avoid duplication of elements.

**Melanie:** It was also suggested on GitHub that we could use a stylesheet that uses a URI if there is a vocabulary and a blank node if there is none. Does anyone want two properties?

**Ray:** I am not in favor or against, but we should align with BIBFRAME wherever possible. The argument for a defined range is that you should have some predictability, but that hasn’t been borne out.

**Rob:** It sounds like we are all comfortable with a single property.

**Melanie:** Should we declare a range or should we let a stylesheet decide on URI or blank node?

**Ray:** Blank nodes suggest multiple properties. What are they?

**Rebecca:** Language was the example given.

**Jeff:** A stylesheet could look for element strings and test them against a vocabulary then convert it to a property. If the element wasn’t present in a vocabulary, it would create a blank node with a label.

**Simone:** What about records in other languages using vocabularies in other languages?

**Rebecca:** There are well defined vocabularies that have been used for languages.

**Melanie:** We can go with this method for now and test it against use cases.

**Rob:** Kevin Ford suggested that the best path is to begin collecting sample records and experimenting on the outcome of xslt transformations. These tests would surface issues that we haven’t considered.

**Ray:** On the issue of efficiency: I don’t think that relates to the stylesheet. We are trying to come up with an ontology first and then create a stylesheet that supports the ontology. We shouldn’t test stylesheets before the ontology is ready.

**Melanie:** Should we decide this for all properties or on a case by case basis?

**Rebecca:** How many elements fall into this situation?

**Melanie:** I went through the whole ontology and there are quite a few.

**Simone:** We should have a general strategy that is agnostic to property and deal with exceptions as they arise. 

**Melanie:** One issue was classification. The MODS XML guidelines allows to either code only the classification or classification plus book number which is technically more a shelf location.

**Rob:** If you have a situation where two things look like a URI and literal of the same thing, but they really aren’t, that would cause a problem.

**Melanie:** Does anyone have a suggestion for dealing with classification?

**Rob:** There’s data in both. My comment was that you don’t want to imply that they are equivalent when they are not. Where in MODS/RDF does classification go?

**Ray:** It is a top level element.

**Rebecca:** We don’t distinguish between classifications and classifications with call numbers.

**Rob:** Do we have a way to go from one element to another?

**Ray:** It might not be feasible to make the ontology work for all existing records. We should consider it to be for new cataloging.

**Rebecca:** Maybe we should just call them literals and move on. That’s the safer choice.

**Melanie:** We should be allowing for literals and URIs.

**Rebecca:** Maybe it can be discussed later on.

**Simone:** It may not be optimal, but it is moving in the right direction.

###Elements  for abstract, accessCondition, tableOfContents
**Melanie:** Should we carry over type elements? The current MODS/RDF ignores type altogether.

**Ray:** If you define three properties (TOC, TOC incomplete, TOC partial), what do you lose? You gain the comfort of covering the issue, but is it worth the agony?

**Rob:** Identifying complete and incomplete notation could be very useful for LOD.

**Ray:** We could generalize from all cases.

**Rob:** What’s the reason for testing cases that aren’t used much?

**Melanie:** It’s better if people have something to react to. Agree that it is important to indicate if the contents is complete. Carry over as subproperties?

**Melanie:** Abstracts indicators that come from MARC seem to be related. Agree with Rob that suggested values don’t seem to be very useful and Review is a different thing altogether. Maybe that should be a related item?

**Amy:** Reviews should not be the same as abstracts.

**Rebecca:** Conversion from MARC translates right value.

**Melanie:** We can look at sample data and see what makes sense.

**Melanie:** Access condition: We don’t want to lose the granularity. We should consider extensibility.

**Rebecca:** We are bringing the type values across.

**Rob:** Other than PREMIS, copyright data has not been converted

**Ray:** We could represent the whole thing in an RDF namespace.

###OriginInfo - EventType
**Melanie:** Edition, issuance and frequency should be their own properties and removed from originInfo. How do we handle the remaining events?

**Ray:** You could have a production event property that would include an agent name and place. 
 
**Melanie:** Which properties are common and which apply to separate classes? What about copyrightDate?

**Rebecca:** CopyrightDate and DateValid could be separate.

**Simone:** Will we always know what an event is about?

**Ray:** The stylesheet should check on the version. If worse comes to worse, we can collapse the information and record everything there.  

**Melanie:** The majority of records will not specify an event type. What should we default to?

**Rebecca:** Date of publication.

**Amy:** I am seeing other applications where it could be important.

**Rebecca:** There could be a creation event.

**Simone:** Are we constraining ourselves? We shouldn’t add classes later on. It’s not very extensible. We are enforcing a hierarchy of classes.

**Melanie:** It seems most are leaning toward this, but we need to work on details.

###Scheduling
**Melanie:** Should we have a monthly call on a Monday afternoon rather than irregular calls? The discussions during the calls seem to be the most productive. 

**Rob:** Monthly is doable, but please continue to send out goals to keep the momentum going.

###Summary of Recommendations (all pending tests of sample records)
*  a. Vocabulary term as object of a triple: Single property. Stylesheet should check if a vocabulary is provided and if so coin a URI based on the data and it there is no vocabulary create a blank node with a label.
*  b. Classification: Allow for literals and URIs.Will revisit later on.
*  c. Abstract: Type values will not be carried over into MODS/RDF.
*  d. tableOfContents: Create subproperties for contents, incomplete contents, partial contents
*  e. accessCondition: Retain suggested type values “restrictions on access” and “use and reproduction”
*  f.edition, issuance, and frequency will be removed from other originInfo elements and carried forward as separate properties.
*  g. OriginInfo: Agreement to create property event with subproperties for typical events such as publication, manufacture, etc. When event type is not indicated in source data the default event will be publication.
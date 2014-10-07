# MODS-RDF working group call October 3, 2014

**Present:** Melanie Wacker, Ray Denenberg, Rebecca Guenther, Kathryn Pope, Brian Luna Lucero, Christina Harlow, Jeff Mixter, Rob Hilliker, Tracy Meehleib, Myung-Ja Han

Minutes: Brian

## adminMetadata
https://github.com/blunalucero/MODS-RDF/issues/20

**Melanie:** We haven't addressed adminMetadata or recordInfo. I think everything had been brought over to MODS/RDF, but I didn't see language of cataloging.   
**Ray:** If so, that wasn't intentional.  
**Melanie:** We will check the stylesheet to see if it was omitted.  
**Ray:** One or two of you who feels these elements are necessary should identify which to keep and bring that back to the group.  
**Melanie:** My feeling is that we can retain the way it is handled in current MODS/RDF.  
**Rob:** It could be enriched with a stable url pointing to a version of the record. That would provide a bit of provenance.  
**Melanie:** These would all be strings except marcorg and language codes.  
**Jeff:** We would want to make sure there is nothing in it that we want to realign to another standard later.   
**Ray:** Bibframe is using the same fields as MODS in an annotation.  
**Jeff:** My concern with bringing the administrative metadata wholesale is a possible conflation of the description of the record with the description of the work.  
**Melanie:** We would be using a single property for these allowing for both strings and URIs.   

## displayLabel
https://github.com/blunalucero/MODS-RDF/issues/21

**Melanie:** Many institutions have stuffed things in there that don't fit elsewhere, should we account for that.  
**Ray:** We should not carry these kludges over to RDF. There is still the issue of what we want to carry over when the element is used properly. At the very least, when the object of the property is a literal, you don't want to impose a display label on it. That would create a blank node that is a burden.  
All agreed that it is an unnecessary field and users will find local solutions for display when those are needed.

## relatedItem
https://github.com/blunalucero/MODS-RDF/issues/19

**Ray:** We could use a property where the object is a blank node that points to the objects of the relationship and a string. This would take care of situations where there isn't a defined relationship available and users want to define it with a string.  
**Rebecca:** Bibframe is using MODS/RDF for relationships that are not defined in Bibframe.  
**Jeff:** Is there really any useful relationship that isn't covered by established vocabularies?  
**Ray:** A string is useful for institutions that can't coin URIs. It may not be useful on the wider web. If it is useful, we should provide the option.  
**Jeff:** I think we should err on the side of friendliness to the linked web.  
**Ray:** Let's go with a controlled list and the ability to add from other vocabularies and leave the third case out for now. We might revisit it later if there is a need.  

## authorities
https://github.com/blunalucero/MODS-RDF/issues/5

**Jeff:** *Recaps recent exchange on referring to authority for a person.* There is no reason to create a new entity if you have nothing unique to add to their description. We should allow for local URIs, but also allow for an owl:SameAs link to an authority file.   
**Ray:** This changes the use of "name" in MODS XML to a property of a person. We would have to move the MODS name over as a string.  
**Rob:** For an example we can look at the LOD representations of dissertations at Oregon State. When do we cross the threshold from bibliographic information to information about the person and his or her relationships to works and other people?  
**Melanie:** Is this something we can all agree on?  

## properties from other vocabularies

**Melanie:** This brings up the big question of how much we want to use other vocabularies for properties. How far do we want to go on that route? If we use other vocabularies, then someone will have to create a list of properties and where they come from.   
**Ray:** The issue is having control over the definition of properties in your vocabulary.  
**Rob:** It depends on the source you are taking from and it's reliability.  
**Jeff:** It doesn't matter. If there is a more popular namespace for a term, people will start using it.  
**Melanie:** We will keep the properties we have defined but allow for addition of others not covered by MODS/RDF.

Next call tentatively scheduled for Nov. 7th

**Present:** Melanie Wacker, Kathryn Pope, Brian Luna Lucero, Simone Sacchi, Christina Harlow, Jeff Mixter, Rob Hilliker, Ray Denenberg, Tracy Meehleib

Minutes: Brian

###targetAudience
https://github.com/blunalucero/MODS-RDF/issues/8
**Melanie:** targetAudience will be treated as a simple triple with a single property. Since nobody has any concerns, that is what we will do.


###Physical Description 
https://github.com/blunalucero/MODS-RDF/issues/18
**Melanie:** Elimination of the physical description wrapper. We will treat as direct properties, not use sub elements


### Enumerated types for titleInfo (issue 9)
https://github.com/blunalucero/MODS-RDF/issues/9
**Ray:** You noted that MODS is bound to MADS. I don't know if we agreed to continue that. In this revised ontology for authorities and titles, we would be able to link out to any ontology. I would retain titleUniform and titlePrincipal. I suggest allowing replication of all the information inline and not pointing to an external file. I can't see any reason not to allow properties for the other title types.

**Melanie:** We would be allowing for either alternative (MADS or other ontology)?

**Ray:** Yes, we should keep it flexible.

**Jeff:** We don't want a property that can take a URI or a string.

**Ray:** I thought we had agreed on a single property.

**Jeff:** So it would be acceptable to put a URI in a field where another institution might put a string? It would be a nightmare for an aggregator pulling across institutions. Do you plan on publishing this as an OWL ontology or an RDFS vocabulary? If it is RDFS, we can worry about it from a modeling standpoint. If it is OWL, we need to readdress this issue. An OWL object needs to have a URI or be a blank node.

**Ray:** We need somebody to speak up for the other side of the argument.

**Jeff:** if you had a URI there, what valuable information would you get from the URI? I argue that you won't get much of value.

**Ray:** I am not sure that we still have dual properties in Bibframe. 

**Jeff:** The topic we discussed previous was vocabulary term as the object of a triple. But a title is not a vocabulary term, it is a property.

**Rob:** RelatedItem, all the types got translated to separate properties.

** Ray:**Title and relatedItem are really different issues.

** Melanie:** I will break it up into separate issues on GitHub (done, mw 7/21/2014)

**Ray:** What about extensibility?

**Rob:** The title is different because a number of the types are covered by MADS.

**Ray:** We don't want to tie this ontology so tightly to MADS.

**Simone:** If we want a URI as an object, what would the URI denote?

**Ray:** It would be a node. Somewhere later in the description you would have an RDF about= with the same URI.

**Simone:** What would be in the class for the URI?

**Ray:** It would be what is in MODS

**Simone:** I feel there is no way to have anything but a string. If we used a URI, it would be a URI denoting a string, not a relationship between two objects.

**Jeff:** That hits the nail on the head. It needs a domain and range and the range needs a class. I think the development of Uniform Titles into LD objects is reflective of old thinking.

**Melanie:** You can include a URI pointing to LC NAF in MODS.

**Ray:** Would we want to consider a wrapper approach similar to bibframe authority? The URI could be a property.

**Jeff:** That will result in a proliferation of blank nodes. There is little of value in the URIs. It argues for a simple approach, meaning a literal. The only shortcoming would be if you have systems that require an understanding of provenance.

**Ray:** Could this be solved with two different properties?

**Jeff:** In MARC, there are markers that indicate the vocabulary from which that term came. 
  
**Simone:** An easy way around would be to have a Class = Title to which we could attach properties.

**Jeff:** The issue there is if you have a class for title with a property that indicates a URI, that class is not a blank node.

**Ray:** But it doesn't have to be a blank node.

**Jeff:** Then you would have to create a locally maintained URI for every system to dereference.

**Simone:** We need a Title class. 

**Ray:** Uniform, alternative, principal title would have Class=Title as their range.

**Jeff:** We would be creating a slightly closed world.

###Authority
**Melanie:** Should we use the direct approach or the bibframe approach? Kevin Ford came up with a new model

**Ray:** Not a new model but a suggestion to redefine key terms that satisfy everyone. The main stumbling block has been that VIAF resource can't be the object of VIAF "has authority". The former definition of an authority was confusing. New definition- Authority represents a key concept or thing. Person would be a person, real or fictional. Does that satisfy the issue.

**Jeff:** Was there any discussion on the direct or indirect approach. It seems unnecessary to create an authority class that has a VIAF URI for the "has authority"

**Ray:** That's the discussion we had about title. We decided on an indirect approach.

**Jeff:** but people are different than titles. There is valuable information in URIs representing people.

**Ray:** If someone wants to add local information, then that level of abstraction is not unneccessary.

**Jeff:** Should not use "has authority" but OWL 'same as" to add to descriptions. This will resolve the problems that other layers of abstraction would bring up. 

**Simone:** Are we mixing "has authority" and "has source"

**Ray:** Change "has authority" to "has authoritative description"

**Jeff:** VIAF uses FOAF focus to link to LC. It sound like the "has authority" is doing the same thing.

**Simone:** We should figure out what things we should have as an object of this class and figure the issue out from there.

**Jeff:** If the record adds nothing to the description it should point to an authority. Should we create a MODS Person class?

**Ray:** I you have the property "creator" are you saying it shouldn't have a range? If it goes to an external URI, you can say it has range, Class=person.

###To-Dos
Jeff will draft OWL examples showing a MODS person class (sent to MODS RDF list 7/18/2014)



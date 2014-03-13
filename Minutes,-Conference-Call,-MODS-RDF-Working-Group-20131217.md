# MODS/RDF Meeting Notes
_*All comments are paraphrased, with a variable degree of accuracy*_

**_20131217_**

Attendees: Rebecca Guenther, Declan Fleming, Robert Hilliker, Bridget Almas, Nate Trail, Jeff Mixter, Esme Cowles, Myung-ja Ha, Ray Denenberg, Amber Billey, Melanie Wacker, Kathryn Pope, Brian Luna Lucero, Amy Nurnberger

## Summary
Full notes available below.

### Goals
The goals as stated by the group for the MODS/RDF project remain in general agreement with those stated on the [wikischolars page](http://modsrdf.wikischolars.columbia.edu/): " the development of a MODS/RDF ontology that will allow MODS/XML users to express their existing MODS records in RDF - interoperably - that is, according to an agreed-upon ontology."

### Discussion
There was much discussion around the acceptability of reusing previously developed vocabularies, and the delicate balance between interoperability and control. The general resolution was that we are starting with MODS, but are free to consider properties from other schema/ontologies, but adoption from other vocabularies should be on a case-by-case basis.

An important point on this same topic was that MODS was chosen for a reason in most cases, and we should be careful when borrowing vocabularies that the inherent specificity in MODS not be obscured by more general vocabulary semantics.

As part of this discussion, the decision was made to establish a working group (WG) for considering each MODS element, and the appropriate extent of its RDF representation. It is important that this group represent a variety of perspectives. Volunteers for this WG include: Jeff Mixter, Melanie Wacker, Robert Hilliker, Myung-ja Ha, Someone from Tufts (Bridget Almas volunteered you), and you?

### Relating to other projects
* Jeff Mixter discussed his work with VRA-Core4
* Myung-ja Ha discussed her work using MODS & schema.org

### Work-flow, going forward
* General consensus on using Github
* An agreement to maintain a monthly call-in meeting schedule
* A comment that most work will need to be conducted on the listserv
     * A second comment that people should please use the listserv rather than personal emails (please!)


### To-dos
* [ ] Brian Luna Lucero will send out a github link to group
* [ ] WG & its Volunteers: Jeff Mixter, Melanie Wacker, Robert Hilliker, Myung-ja Ha, Someone from Tufts (Bridget Almas volunteered you)
* [ ] Melanie Wacker will send out WG Volunteer call
* [ ] Topic list should be started e.g. Type, Title, updated with latest thinking. Melanie Wacker can assign people to write on different topics e.g. MODS origin info. This can be started on Github
* [ ] Send out volunteer topic list call
* [ ] Add use cases to Github in XML e.g. Sample MODS records, where the record is extracted to the level of the use the record is meant to represent
* [ ] Volunteer prompt to submit use-cases

---
## Full notes
### Goals
* The previously stated goals: an easy way to roll MODS into RDF
* Interoperability with other schemas

### Relating to other projects
* See email Amy Nurnberger had sent recently
* Jeff Mixter's project: VRA-Core4 has a flat XML schema. VRA has an OWL ontology instead of an RDFS ontology. It was primarily borrowed from schema.org. These assertions line up with RDF quite well, and could be used to carry this work further.
* Myung-ja Ha: @Jeff Did you create any new classes?
* Jeff Mixter: 166 terms in total, 127 new properties. 35 of all properties mapped directly to schema.org or FOAF. 78% are subproperties of schema.org. 121/127 are object properties.
* Robert Hilliker: How does MODS differ from VRA in that respect?
* Jeff Mixter: Not appreciably. It is really an issue of intent.

### How to approach the work? Github?
* Jeff Mixter: good experience with Github
* Brian Luna Lucero: There is a space on Github,
* General agreement with Github
* [ ] Brian Luna Lucero will send out a link to group

### Work-flow, going forward
**Step 1 is a philosophical step of confirming we are in agreement**
* Robert Hilliker: Interoperability is a primary goal. 
     * Schema.org is doing good work. This is the type of interoperability we should attempt to achieve
* Ray Denenberg: With regards to schema.org, there is some resistance when considering the bibframe work. 
     * schema.org does not meet the needs of the community we are trying to serve; it is simplistic.
* Ray Denenberg: With regards to multiple vocabularies, there is a balance between interoperability and control
* Robert Hilliker: Will bibframe subsume or supersede the work done with MODS/RDF that has its own ontology?
* Nate Trail: Bibframe is overarching & intended to cut across several communities. It is possible that MODS/RDF could be an adoption of bibframe.
* Melanie Wacker: would it be useful to look at how MODS/RDF & bibframe map?
* Ray Denenberg: MODS/RDF was started before bibframe, but when bibframe was started many of the MODS/RDF decisions were revisited. 
     * With that perspective (of having done bibframe), we would do MODS/RDF differently now. The documents sent out reflect that perspective. 
     * MODS/RDF should not recreate bibframe, but the decision framework used in bibframe should be taken into account when thinking about MODS/RDF
* Melanie Wacker: So, reuse vocabularies or not?
* Jeff Mixter: This may be more a question of structure. 
     * e.g., Does it have to be SKOS concept, or could VIAF type alternative be used?
* Ray Denenberg: The treating authorities paper gives some ideas on this question [please take a look at this]
* Jeff Mixter: That seems to be an appropriate way to address it within the library community, but it may not be a widely understood concept in the broader semantic web context
* Esme Cowles: This really goes back to the question of modeling languages. It is necessary to make choices with regards to who they want to be interoperable with, and balance the broader interoperability opportunities.
* Melanie Wacker: Expansion on the idea of the abstraction layer would be helpful
* ??????: Abstraction layer, maybe authority wrapper. [This explanation brings in the concepts of blank node, wrapping a label where a label doesn't need to be parsed. The contrast to this is the direct approach, but the direct approach was rejected by bibframe b/c of lack of flexibility]
* Melanie Wacker: Philosophical summary: We are starting with MODS, but are free to consider properties from other schemas/ontologies.
* All: Adoption from other vocabularies should be on a case-by-case basis

### Myung-ja Ha's project on combining MODS/RDF & schema.org

    Myung-ja Ha: There were time restrictions, which is why we looked at other schemas. We wanted to make our data available on the web. We ended up just using schema.org for that reason, and are happy with the results. It is more about the idea of how we are going to use the RDF data - is RDF a data exchange or sharing the resources with the web. We went with sharing the resources rather than engaging in a data exchange. Because schema.org only was used, it is a simplified representation of the MODS data.

### Melanie Wacker: Workflow moving forward - Should we set a timeline for comments?
* Ray Denenberg: We have two different types in this group. 
     * 1) Those interested in RDF, ontologies, vocabulary, etc. 
     * 2) Those interested in what information we are trying to represent i.e., what is there in MODS we want to represent in RDF. 
     * These are 2 components of the work that needs to be done. It is unclear if there is anyone other than Ray Denenberg, Rebecca Guenther, Melanie Wacker who is in group 2...
* Jeff Mixter: This may be overly generalized. My interest is driven by models & use-cases.
* Rebecca Guenther: My experience in looking at how you can connect to more general vocabs is that frequently the semantics are different from the very specific vocabularies that are used in MODS. B/c of this it works better to relate the schema through sub-properties - because of the semantics mismatches.
* Bridget Almas: From the Perseus perspective, we have lots of MODS data that we would like to make available through RDF. We need to look at why we chose MODS, and what information what might be lost in the conversion to RDF.
* Ray Denenberg: To refocus on the 2nd of those two groups - The LC MODS/RDF development effort involved hours of conversation on every singly MODS element, sub-elements, wrappers, attributes, and considering if they required RDF representation, rather than plain XML, or the possibility of conflation...What I suggested before & now is that we go through that same exercise again. Consider each element and the information in each element & determine what needs to be retained in the MODS/RDF effort. Perhaps a sub-group
* Melanie Wacker: There are valuable viewpoints that should be considered in this conversation, and members of both groups should be part of the conversation
* Robert Hilliker: I am bringing the mindset of trying to consume the available information in a functional way; to take the information out of the silos and make it widely usable.

### Checklist
* [ ] Working Group (WG) Volunteers: Jeff Mixter, Melanie Wacker, Robert Hilliker, Myung-ja Ha, Someone from Tufts (Bridget Almas volunteered you)
* [ ] Send out WG Volunteer call
* [ ] Topic list should be started 
     * e.g. Type, Title, updated with latest thinking. 
     * Melanie can assign people to write on different topics e.g. MODS origin info. 
     * This can be started on Github
* [ ] Send out volunteer topic list
* [ ] Add use cases to Github in XML 
     * e.g. Sample MODS records, where the record is extracted to the level of the use the record is meant to represent
* [ ] Volunteer prompt to submit use-cases

### Call frequency
* Calls will only be useful as long as there is intensive email conversation in between them
* Once a month
* Melanie Wacker: Hopefully this call makes people more comfortable with posting to the list, instead of sending to me personally

### Future calls
* Alternatives to Skype to be discussed offline 
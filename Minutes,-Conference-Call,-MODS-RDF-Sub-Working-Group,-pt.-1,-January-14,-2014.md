Present: MJ Han, Rob Hilliker, Jeff Mixter, Melanie Wacker

1) Upload current MODS RDF stylesheet and ontology to Github. Melanie will check with Ray.
Note: Done. Both the stylesheet and the ontology will be made available on Github.

2) MJ noted that the updated stylesheet includes the old URI, which only resolves to "Page not found"
Note: Corrected.

3) Github usage:

3.1)Use cases (in MODS/XML or MODS/RDF) illustrating particular issues should be uploaded to the main Github page with a title noting the issue no. and a link to the issue.

3.2) The group preferred using in Github wiki instead of the wikischolars page, so that all information would be available at the same place. Contents should be moved from the old wiki to the new.

4) New topics added:

4.1) Relationship to MADS/RDF: Addressed indirectly within some of the existing topics, but the group felt it would be useful to also address this explicitly.

4.2) Duplicate elements such as genre as a top level element and a subelement in under subject.

4.3) RelatedItem: Should this section focus on expressing relationships to other element sets rather than wrapping another element set into the existing one? Jeff noted that related descriptions could be created on the fly.

4.4) Everybody is encouraged to add new issues/topics any time as encountered.

5) It was noted that some differences in opinion on what needs to be brought over from MODS XML is based on whether one is interested in converting MARC records vs. descriptions created for digital objects.

6) Note: The group discussed the usefulness of the note element in a linked data environment. It was agreed that the work of this group should also result in some guidance on how to make data more useful in RDF rather than simply bringing it over. However, for MODS users who are simply interested in converting the data into RDF the property note will need to be retained, but without the type attributes.

7) Jeff will provide snippets of his solutions used in VRA/RDF for some of the issues on the topic list.

8) Assignments:
All participants on the call volunteered to be principally responsible for two topics on the list. If others are interested in one of the topics already assigned, they can either volunteer to work on it as well or contribute by using the comment feature on GitHub and/or adding use cases.

MJ: Nos. 12 and 6 (Principal Name, Principal title, and Name/Title ; Vocabulary term as object of a triple: Should MODS RDF use the same property for expressing a vocabulary term as literal or URI?)

Rob: Nos. 8 and 9 (Type attributes for abstract, accessCondition, tableOfContents, and targetAudience ; Enumerated types for titleInfo and relatedItem)

Jeff: Nos. 2 and 5 (Defining properties for roles ; Authorities: Should MODS RDF adopt the BIBFRAME approach (abstraction layer)?)
Jeff asked to collaborate with somebody who is familiar and in favor of the BIBFRAME approach (Ray or Rebecca?)

Melanie: Nos. 10 and 3 (Superfluous Wrappers or Top Level Elements ; Type attributes for note)

Assignments will be noted on GitHub.
(MW/RG)
Proposal for the representation of note types in RDF 
Sources consulted:
* MODS note type list (http://www.loc.gov/standards/mods/mods-notes.html)
* BIBFRAME
* RDA to MODS mapping table

The following note types should be carried over into MODS RDF and expressed as properties. These types a) appear to be essential and b) and have no other home in RDF 

* Acquisition (MODS; BF: immediateAcquisition) 
* Citation/reference (MODS, BF: preferredCitation) 
* Credits (MODS: creation/production credits; BF:creditsNote) 
* Performers (MODS; BF: performerNote) 
* Ownership (MODS; BF:custodialHistory) 
* Statement of responsibility (MODS; BF:responsibilityStatement) 
* Thesis (MODS; BF: dissertationNote)
* Funding (MODS)
* Exhibitions (MODS)
* Medium of performance (MODS; BF: musicMediumNote (Literal), musicMedium (URI))

Also considered were the note types used under physicalDescription. 
Only the general note should be carried over into MODS RDF, but none of the note types.
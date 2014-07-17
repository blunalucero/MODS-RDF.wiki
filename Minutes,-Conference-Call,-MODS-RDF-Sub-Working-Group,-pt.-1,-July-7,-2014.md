Present: Amy, Christina, Melanie, MJ Han, Ray, Rebecca

1) targetAudience: Was added to topic 8 (Type attributes), but does not have a type attribute. Target Audience values now available on id.loc.gov. Group suggestion: Treat as simple triple, single property

2) The group recommended to eliminate the wrapper for physicalDescription. Form, reformattingQuality, internetMediaType, extent, and digitalOrigin should be treated as direct properties as they are in the current MODS RDF draft.

3) Enumerated types for titleInfo and relatedItem (#9): LC MODS RDF is tightly bound to MADS. Agreed to not bring name/title concept over in previous discussions, but how to handle uniform titles? 
In BIBFRAME, the uniform title would get translated into the work record.
The uniform titles encoded in MODS XML may also have accompanying authorityURI (pointing to the source) and valueURI attributes. Have those been used? Relatively new, maybe a question to MODS list.
Unresolved question: If there are both a URI and a text string in the source data, should only the URI be carried over? What about the label?

4) Authorities: The elephant in the room. So far has been discussed as either BIBFRAME or direct approach. Maybe a variation of the BIBFRAME model that addresses our concerns could be a third option?

 
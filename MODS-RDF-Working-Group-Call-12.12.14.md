# MODS-RDF working group call December 12, 2014

**Present:** Melanie Wacker, Ray Denenberg, Rebecca Guenther, Brian Luna Lucero, Myung-Ja Han, Amy Nurnberger, Christina Harlow, Martha Tenney, Peter Eichman, Bria Parker, Jeff Mixter  

Minutes: Brian & Christina

##Subject  
**Melanie:** We haven't dealt with authorities for subjects. I would like to have the ability to link out to authority files as we are doing with names. Bibframe uses the hasAuthority relationship. Would we want to model it the same as Bibframe or more like the way we are using names.  
**Jeff:** If you had a simple property and linked it out to an authority URI, it [subjects] should work the way names do. I don't see a reason to cache the string locally. To do that, you would have to create your own entity. That works if you are in a siloed dataset, but not if you are sharing data. Problems may arise when using LCSH combinations that aren't authorized and don't have URIs.  
**Ray**: In LC-MODS/RDF, we have property subjectTopic and then the object of that is MADS.
**Rebecca:** Does MADS RDF solve the subject problem?  
**Ray:** That is one way to address it, but I don't think we should make MADS RDF mandatory.  
**Myung-Ja:** MADS/RDF can help - if complex subject, there is way to handle it in MADS/RDF. In our library, we render complex categories as strings and use a collection of subjects to also describe other topics, geographics, etc.    
**Ray:** Problem occurs when you don’t have a URI that combines subjects.
**Myung-Ja:** If we cannot find URI for string for complex subjects, then we use strings as label, then URI can be used for each component, and they are under that complex subject.
**Melanie:** Is that data you made available in your catalog data dump? So we can see this?
**Myung-Ja:** Yes. What Jeff and Ray said makes sense. But we can use the simple subject URIs.
**Ray:** if all else fails, use the MADS URI. But with one property or many properties? Say subject:About or subject:Geographic, subject:Title, etc. Advantage of having one is simplicity, but I don’t know.
**Jeff:** subject:about, then the subproperties will be best approach
**Melanie:** Does that sound workable to everybody? (General agreement)  

##Cartographics  
**Ray:** You don't want cartographics to be a simple subject, you want it combined with something else. It should be a top-level property. Rebecca suggested that cartographic should be stand-alone, top level property.
**Rebecca:** Can we make it a property and specify whether it relates to subject or some other aspect?  
**Ray, Melanie:** It could occur as a top-level element and could be represented in a subject (both places) to be able to represent, for example, coordinates of the resource itself or of the subject of the resource.

##Genre  
**Melanie:** It shows up in two different places in in MODS- Top Level Element, and part of complex subjects. Should we model it like we are modeling simple subjects?  
**Rebecca:** If it is about something, that should be a subject-topic while if it is something that should be genre.  
**Melanie:** back in the day, MARC didn’t distinguish between subfield x and subfield v in subjects.
**Ray:** So there should be no such element "subject-genre" - genre can't be the only or the first under a subject.
**Rebecca:** It is tied to the rules of thesauri and vocabularies.

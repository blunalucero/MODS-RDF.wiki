# MODS-RDF working group call December 12, 2014

**Present:** Melanie Wacker, Ray Denenberg, Rebecca Guenther, Brian Luna Lucero, Myung-Ja Han, Amy Nurnberger, Christina Harlow, Martha Tinney, Peter, Christina Harlow, Jeff Mixter  

Minutes: Brian  

##Subject  
**Melanie:** We haven't dealt with authorities for subjects. I would like to have the ability to link out to authority files as we are doing with names. Bibframe uses the hasAuthority relationship. Would we want to model it the same as Bibframe or more like the way we are using names.  
**Jeff:** If you had a simple property and linked it out to an authority URI, it should work the way names do. I don't see a reason to cache the string locally. To do that, you would have to create your own entity. That works if you are in a siloed dataset, but not if you are sharing data. Problems may arise when using LCSH combinations that aren't authorized and don't have URIs.  
**Rebecca:** Does MADS RDF solve the subject problem?  
**Ray:** I don't think we should make MADS RDF mandatory.  
**Myung-Ja:** In our library, we render complex categories as strings and use a collection of subjects to also describe other topics, geographics, etc.    
**Melanie:** Does that sound workable to everybody? (General agreement)  

##Cartographics  
**Ray:** You don't want cartographics to be a simple subject, you want it combined with something else. It should be a top-level property.  
**Rebecca:** Can we make it a property and specify whether it relates to subject or some other aspect?  
**Ray:** It could occur as an element and could be represented in a subject.  

##Genre  
**Melanie:** It shows up in two different places in in MODS- Top Level Element, and part of complex subjects. Should we model it like we are modeling simple subjects?  
**Rebecca:** If it is about something, that should be a subject-topic while if it is something that should be genre.  
**Ray:** So there should be no such element "subject-genre".  

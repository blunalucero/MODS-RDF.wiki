# MODS-RDF working group call November 7, 2014

**Present:** Melanie Wacker, Ray Denenberg, Rebecca Guenther, Brian Luna Lucero,  Jeff Mixter, Tracy Meehleib, Myung-Ja Han, Amy Nurnberger, Simone Sacchi

Minutes: Brian


## Holdings (continued from last call)
https://github.com/blunalucero/MODS-RDF/issues/22

**Melanie:** MJ pointed out that they are capturing copy number and barcode information in their records in Illinois.  
**Ray:** It's not a good approach to use all vocabulary from one namespace and only a couple from another namespace.  
**Jeff:** I agree, it would be best to have one namespace. Otherwise, it will cause confusion for users.  
**Ray:** Would adding new elements to MODS resolve the problem for the vocabulary?  
**Rebecca:** Copy number has to be recorded with other information. Barcode is another identifier. It makes sense to leave those out of MODS/RDF if they don't fit.  
**Melanie:** are we fine defining our own vocabulary for holdings?  
**Rebecca:** It would be better to compare to some other schemas.


**Melanie:** In MODS/RDF, we are dropping Location attributes. Is everyone okay with that?  
**Melanie:** we are using it in object descriptions a lot. Of course, it is the only URL we are recording so we don't need a disambiguation.  
**Rebecca:** Those attributes had a very specific usage for cataloging cultural objects.  
**Ray:** In the future, if someone requests it, we can add these features. I am against overloading the schema with things that we in this group don't see a use for.


## hierarchicalGeographic
https://github.com/blunalucero/MODS-RDF/issues/23

**Melanie:** Would the best outcome be if MADS RDF is updated to parity with MODS 3.6 or should we handle this in MODS RDF separately?  
**Ray:** hierarchicalGeographic is a subject and is treated as an authority so it relies on an external namespace like MADS RDF.  
**Rebecca:** So we need to updates MADS RDF.  
**Ray:** We can't analyze all the changes that need to be made to bring MADS up to date. We could issue an update that only covers hierarchicalGeographic, but I doubt we want to do that.


## part
https://github.com/blunalucero/MODS-RDF/issues/24

**Ray:** In our example, we have a general part type and three details. What is that trying to tell us?  
**Melanie:** These examples are describing individual issues.  
**Rebecca:** Sometimes they would create a record describing a page. It went along with an effort to create technical metadata for pages. We put it under relatedItem so that it could be cited.  
**Melanie:** It seems like this case is too specific.  
**Rebecca:** Maybe we don't need to think about it.  
**Melanie:** We will leave it as is.

## Classification
https://github.com/blunalucero/MODS-RDF/issues/15

**Ray:** Maybe we should consider these as classes rather than properties. Thats a discussion that has been going on around Bibframe.  
**Simone:** I agree with the first model on GitHub. It scales better.  
**Ray:** If we include a class and a subclass, it will tip consumers off to characteristics of elements.  
**Jeff:** All the items at id.loc.gov has been modeled as SKOS and MADS.  
**Rebecca:** I think the first approach is better too.  
**Ray:** If you have a particular scheme and you want to represent it as a class, there are ways of doing that. On the other hand, if you create a blank node with a string, you are no worse off if no one else understands it.  
**Melanie:** Creating own classes makes sense to me. Do we agree that the first example given by Ray is the right one?  
**Jeff:** I think the general approach is the way to go. We have to be carful about how it is implemented. There is a discussion whether "classification" belongs in an RDF ontology. It might be better to find a string label in an existing namespace.  
**Myung-Ja:** Yes, I think that makes sense. classification is used for shelving purposes.  
**Jeff:** Creating a new class rather than a string is the way to move forward.  
**Simone:** Should we use the label hasclassification instead of classification.  
**Ray:** We shouldn't use those verbs gratuitously when the use is clear.  
**Rebecca:** We set up some naming conventions that favored shorter labels in Bibframe.  
**Melanie:** I suggest that we update the stylesheet so that we can start transforming records to see if they come out the way they want. Christina and Jeff will work on updates.
*****
Topics not discussed (*Should MODS RDF parse out subTitle, partNumber, partName, and nonSort?* and *Updating stylesheet/testing data*) will be addressed in next call on 11/14.
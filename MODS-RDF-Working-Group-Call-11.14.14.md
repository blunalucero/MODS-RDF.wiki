Present: Melanie Wacker, Amy Nurnberger, Tracy Meehleib, Rob Hilliker, Ray Denenberg, Brian Luna Lucero, Myung-Ja Han, Catherine ?, Simone Sacchi, Christina Harlow

_Minutes: Christina Harlow_

Reviewing the Notes from last meeting (11/7/2014):

##Holdings:
* Rob: Discussion and resolution seems good.

## Hierarchical Geographic:
* Rob: the group should wait on updates to MADS-RDF and let this issue be handled there
* Melanie: agrees, although we recognize that an update to MADS/RDF may take some time
* Rob: That is okay, and agreement that MADS-RDF is where solution to this discussion should happen.

## Parts:
* Melanie: There were so few use cases for this that we decided to leave as is. People who have the ability to use this should do so.
* Rob: as Rebecca pointed out and as he has seen, for example at Princeton for certain special collections, they break it down to recto/verso of page. This seems excessive, but if you have something of high value, you might want or need that level of detail. With this in mind, Rob agrees with previous notes and discussion.

## Breaking out the title:

* Ray: I posted suggestion on how to handle this last week.
* Melanie: Initially, the discussion was on whether it is worthwhile to break out the title/subtitle, or to leave this as one string.
    *  A pro is to have that level of granularity, but is there ever a use case for displaying separated sub-title?
    *  The discussion of a part name, part number is a separate issue [discussed below].
* Ray: He suggests that we include the property title, journal of library metadata, then create a separate sub-property for other or alternate titles, as well as for titles for sorting.
    * This solution addresses the non-sort issue discussed several months ago:
        * If we just include the non-sort characters and do not distinguish them, it messes up filing.
        * However, in the literal title, you want to include the non-sort characters.
        * Suggestion is to then represent the title without distinguishing non-sort characters. The title is represented together with the subtitle.
        * Then, we have another property that you would use for sorting/filing, in which we omit the non-sort characters, but still include the volume, issue, and date of publication, because they may be useful for sorting.
* Melanie: likes Ray’s idea of having two titles:
* She wonders: if we think of transforming current MODS/XML records, one may have used the name part element to capture ‘vol 14, issue 3’, for example. If we have no subproperties for subtitles, parts, or numbers - Melanie wants to know what the name of the subproperty would be.
* Rob: looking at an example in Academic Commons that has this structure including related item, title host, part, volume and issue, as well as extent note/fields - he asks if we should then mimic that same structure at top level or no?
* Ray: Asks if this is a question for converting existing MODS records or for new MODS/RDF?
    *  And if this is for existing records conversion, we just have to admit that the stylesheet isn’t always going to be right.
    *  Rob: This is more a question of consistency between how we handle things at the related item level and at the top level.
        * The way it stands now, you can repeat anything at the top level and then repeat (again) at the related item level.
        * We’re taking something at the related item level and repeated in top level.
        * So, how we handle this for related items should be how we then handle this for the Academic Commons example - not at the related item level but at the top level.
         * However, Rob likes idea of a separate title for sort, and he thinks it should happen at both the top level and the related item level.
    * Melanie: Points out that related item would point to separate description set, to a different record.
        * Rob: Agrees.
        * Melanie: So we have relationships, but don’t have to worry about structure, because they’d be the same for the two related records.
* Melanie: So everyone agrees on separate title and title for sort proposal. How do we feel about the other subproperties proposed?
    * There is a larger question of converting legacy versus original MODS work going forward.
    * Ray: Someone is going have to write some pretty good XSLT
    * Rob: The XSLT is going to be a template, with customization for local practices.
    * Melanie: How many specific subproperties do we need? The parts will not always be a volume or issue.
        * Rob: He suggests that we have part type and number structure to handle that.
        * Ray: That way, you can have a part type ‘issue’, a part type ‘volume’, a part number ‘one’, etc…
        * Rob: He has a link to a MODS record in Academic Commons now with this exact format. This has the virtue of following existing practices, so we’re not breaking with that.
    * Ray: How would date of publication fit in?
        * Rob: He doesn’t think that is provided here.
        * Ray: It could be a standalone property. But are there really enough of these to warrant a structure?
    * Melanie: In talking about top level part, should that be useful for this? Does this top level part already provide for that type of information? Are we duplicating properties that are already in a second place?
        * Rob: under top level element part, we have sub-element details, extent, date, text; details has number, capture, title as subelements.
        * Ray: There is some confusion about what part is used for, and is this an appropriate use for part?
        * Rob: It may be used as top level element to designate physical part, or under related Item for designation of a part within a host parent item. It is the structural part of a resource rather than an intellectual part.
        * Ray: Maybe that is the appropriate place to deal with it then, and date, volume, issue would fit in there.
        * Melanie: looking at last week’s example, for part title, uses were part-name.
        * Rob: Under element description type, the suggested values include part… this works exactly with what we are trying to address, and date is part of that.
        * Rob: This is exactly the kind of use case for this in a particular Monitor-Journals [?] project, to handle parsing of articles in different issues, volumes, so on, so it is used in exactly the same way that it is described.
        * Ray agrees.
    * Melanie: Are there any use cases that wouldn’t fit into this part structure?
        * Specific book with just an introduction digitized/described?
        * In this case it would be the title of work, then part name ‘introduction’.
        * Rob: Yes, that would work, because of type ‘section’.
        * You could even consider things like paragraphs, where it wouldn’t have a name but be numbered. He thinks it is pretty flexible the way it is laid out currently.
    * Melanie: So then we would recommend that if you want to break out part title/name, part number, type - you map those out to part properties.
        * Rob: is it part date or just date?
        * Date is a/the date relevant to the part described.
        * Melanie: It sounds like it is well covered.
        * Rob: The question then is does that follow the naming structure that becomes part:date? Otherwise, one loses the hierarchical association suggested by everything being part this, part that.
    * MJ: How part name and part number are associated with a resource is totally different than how those things are associated with related items.
        * Melanie: So the part date would then work?
        * Ray: Expresses confusion. We starting discussing making a new structure called part, then …
        * Rob: We agreed that we need part:type, part:name, part:number. The question now is what about part:date? Or is it just date?
        * Ray: Date is an element within part.
        * Rob, Melanie: Yes.
        * Ray: So I’d think it’d go there, because there are other dates - this isn’t really originInfo dates, or date of publication, but a date loosely associated with title, so when you want to construct this title for sort, you’d probably want to take it out of this and put it at the end of the title.
    * Rob: It is letting you have multiple parts to a separate title, each of which would have its own enumeration, etc. So in order to render it properly, you’ll need to know that this date goes with this part.
        * Melanie: The structure would provide for that.
        * Ray: It is good to have examples, especially with multiple parts.
        * MJ: Don’t we already have part:date as a property?
        * Melanie: Yes, it is already there, but want do we call it to make sure that it is defined properly is the question. But, yes, we are all agreed that it should go in there. So we agree on the concept.
        * Rob: And we all agree that an important addition is title for sorting.

## Melanie: Going back to subtitle discussion:

* Ray: We don’t have an example, but he thinks the idea is to stick the subtitle in with title.
    * Melanie: For that, the only issue was then you can’t take it apart for display. But, no one could come up with use case where you would want to take it apart.
    * Ray: Just to be clear: subtitle would occur both in title and title for sort - both?
    * Melanie: Yes
* MJ: Asks about translated, alternative title types?
    * Ray: These would be separate properties, and they wouldn’t need corresponding title for sort.
    * MJ: Separate properties, agrees.

## Identifiers:

* Melanie: Ray posted this morning a suggestion on identifiers.
* Ray: We’re doing a lot of rethinking with BIBFRAME based on discussion about whether typing should be via property of class.
    * In BIBFRAME, vocabulary right now has lot of properties, but not a lot of classes. (In reality, there are lots of both, but far more properties.)
    * The thinking is that a lot of things distinguished by properties should be distinguished by class instead.
    * One reason for this is that it makes it easier for that particular resource to be a stand-alone resource.
        * Example includes classification - which are not identifiers, but Ray thinks we should extend this idea to identifiers.
        * So for classification, instead of using lcc class as a property (in which case you might say this ABF classification and value), instead use the property and just call it ‘classification’.
        * An example is work with properties ‘classification’, then a resource is said to be a LCC class - so it is RDF class - then it has the value. [I tried to catch this discussion as best as I could, but refer to Ray’s original ticket]
        * The point being that a particular resource compares what type of classification it is within the resource itself, so if it is reused outside of BIBFRAME, it can convey that information, where if you convey through BF property, can only be revealed in context of BF.
        * As standalone resource, it conveys its type.
    * Ray’s Suggestion: Lets take a similar approach to identifiers, where the property is identifier. Instead of using the vocabulary term as property, just have one property identifier, and the resource takes on that class.
    * Example is in Ray’s [GitHub issue](https://github.com/blunalucero/MODS-RDF/issues/25)
        * Class is ISSN/ISBN
        * With identifiers there actually is a vocabulary, don’t necessarily have a URI for them, maybe case isn’t as strong for ids.
* Melanie: So this version wouldn’t make a differentiation between no vocabulary and vocabulary?
    * Ray: Yes. In this example, it would say a xyz identifier type, xyz: some id schema. The point is that the first line says it is a mods identifier. That way, if you don’t know external namespace, you still know it is an identifier.
    * Now how do you go about coining that class: the opinion in BF is that anyone can do it - anyone has access to coining a URI. He is not sure that is really true, but everyone thinks it.
* Melanie: She does like this approach, as it stays consistent with what is suggested for classification. It is little at odds in distinction between known and unknown vocabularies, however.
    * Ray: The vocab for identifiers schema would still be used, but they would become classes instead of properties.
* Melanie: any other feelings?
    * … [no response from group]
    * Rob: He understand the logic and think it bears out, but one question is are we the ones that should be defining these classes - for example, we’re not in charge of administrating the isbn system.
    * Ray: No. In his example, it shouldn’t say mods-rdf:isbn, instead it should say id.loc.gov/.../id for isbn, then someone could substitute their fave schema.
* **Melanie: Is this our identifier solution? [no comment] Approved.**

## Melanie: Looking through mapping, vocab, xml - seems we have discussed all xml elements, sub elements, etc

* Yet, while authorities and names have been discussed, subjects and genres were mentioned only in passing. Do we feel like the structure we put in place for names and authorities would work for all of those authority types? Because, other than that, we are now up to adjusting the stylesheet and running examples to see if theory works in practice
* Simone: Is there any reason to take different approach when authority is not a name authority, but is some other kind of authority?
* Ray: Yes, because have constructed subjects.
* Melanie: Should we provide the ability to break up subject strings into elements, as you can do in MODS now?
* Ray: In MODs, you can have a subject, and under that subject you can have different areas - topics can have components that are all separate subject headings, but one MODS subject… It is much easier to think about names. Although sometimes he wonders if we really need to treat these complex subjects? Do we need to tag each component of a subject as to what its type is? 
* Simone: If you are appending to an authority, this is not necessary in MODS-RDF because you might get that information already from the authority URI.
* Melanie: There are some use cases - people are breaking more strings into components to support faceted interfaces, so we need to support that granularity.
* Ray: Have we treated genre, top level genre?
* Melanie: No, but it would be treated same as subject authority.
* Ray: Distinguishing genre as a top level element from subject:genre - in the first case, have we treated this, or would we use the vocabulary and construct it the same way as in MODS/XML, LC-RDF? Genre can also be a part of a subject, a component of topic.
* Simone: What is genre essentially, other than a type of resource? Genre at the top level? What does that element describe?
    * Ray: Genre is a class. If the work is fiction, instead of saying mods:resources genre property fiction, you can define genre to be a class, mods:resource a fiction.
    * Rob: Genre makes sense as a class, but looking now at id.loc.gov, we’ve also got a controlled vocabulary with identifiers, so it becomes an easy best practice to suggest a genre. There are also genre vocabularies available.
    * Melanie: I will take up this issue.
    * Ray: It is tempting to just say MADS-RDF handles all this and lets go with that.
    * Melanie: But that would create an inline...
    * Ray: No, not necessarily.
    * Melanie: She is concerned about URIs sitting now in MODS XML that we have to bring over.

## Melanie: To-Do

* Will be posting issue on GitHub for authority genre and subjects - the broader discussion, whether to break up or not subject string, not break up, although she has a feeling that we will have to given current discovery interfaces.

## XSLT

* Last week Christina and Jeff volunteered to work on the new XSLT.
* Rob, Jeff want to have best practices document to go along with this.
* Melanie, MJ, Rob will record best practices - legacy data can be handled this way, that way, etc. - as this would be valuable to record.
* Melanie: Sample records would be helpful. Melanie will put out the call for folks to share records.

Melanie to-do: Post two last issues, schedule follow up call.
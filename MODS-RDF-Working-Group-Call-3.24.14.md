
Present: Ray, Rebecca, Jeff, Melanie, Simone, Brian, Amy, Kathryn
Minutes: Kathryn

1. Authories: Should we go with BIBFRAME (BF) model or have direct properties?

Jeff: Ray's update outlined how BF connecting authorities to bibliographic descriptions. I have discussed with Ray via email.  

Comes down to a question of modeling. My preference is for a direct link.

BF will make sense to librarian, as it is more in line with traditional cataloging practices. But what about people outside libraries?

Ray: Direct approach is not going to be available to everyone. If you receive BF "record" and all it has is a link in it, there will be many cases when client doesn't have capability to follow link.

With BF approach, person could decide whether it is even relevant to follow link.

Rebecca: With locally established authority list, not forcing people to use a certain one. They may not have URI.

Ray: If BF had taken direct approach, it would have just required link to some authority, but could be any authority.

Melanie: Could literal be used as well for direct approach, if you don't have authority or URL to map to?

Ray: If you are provider, say, and you can provide label but don’t have a link? It is an option with BF approach, but not with direct approach. With BF approach you are forced to supply blank node, with direct approach you can get around it.

Melanie: We may have a lot of people who do not have URIs in their legacy data.

Jeff: Blank nodes are dangerous, makes us rely on string values and this can be difficult for authority control.

Ray asks Jeff for examples. Jeff will email use cases to list and post on GitHub.

Ray: At LC, we agreed that if enough people objected to exclusion of direct approach in BF, we could change it. I would like to see MODS RDF as close to BF as is practical to do, though it doesn't have to be exactly the same approach. If we think BF should change we should take to BF list. If Jeff wanted to initiate discussion of authorities on BF list, I think that would be a good idea.

Jeff: Not trying to be confrontational. But I think we need to have that discussion on direct vs. not approach, just so we can discuss the general modeling.

Ray: Re: BF, we decided that for every object whose range we think of as an authority, it should be labeled bf:authority. If we allowed alternative of direct approach, you wouldn't have that uniformity. You couldn't say object of a property which is supposed to be an authority is bf:authority.

Ray: If we were to adopt BF approach, then would we adopt BF authority and use that namespace or would we replicate the namespace?

Melanie: We may encounter case where it might be possible to use another namespace.

Ray: There are good arguments on both sides. I am in the camp of trying not to reuse namespaces if not necessary.

Jeff: Reusing wherever possible is a good idea.  

Amy joins call.

Melanie: I am hearing that people on the call feel that if we use the BF approach, we should reuse the BF namespace.

All: In agreement.

2. Note Types Proposal

Jeff: Looks fine to me but not my area.

Melanie: Tried to think of specialized communities that need particular info. Some of these do have BF equivalents, but funding and exhibitions don't. So should we use BF property or use MODS/RDF namespace for that?

Rebecca: Isn't that question going to come up a lot? I don't know if we are ready to decide this.

Ray: How stable are these in BF? This is a question.

Rebecca: We might want to wait on deciding this. It may be that there would be an argument to adding funding and exhibitions to BF.

Melanie: We need to make sure that the semantics are identical when re-using properties from a different namespace.

Ray: I don't think choosing BF authority determines everything we do in MODS/RDF.

Rebecca: We are just starting mapping MODS XML to BIBFRAME. So we might need to see if semantics are the same before we make these decisions.

Melanie: I will send out a message to the list that that the Note Types proposal is approved, for now. We will of course need to ask for comments from larger MODS list.


3. Wrappers

Melanie: Tried to come up with use cases where eliminating physicalDescription and originInfo would be a problem.

Group agrees that there are no obvious use cases for retaining physicalDescription.

Jeff leaves call.

4. OriginInfo

Melanie: How does originInfo relate to 264 expressing different roles, e.g. publisher, manufacturer, etc?

Rebecca: @eventType was added to MODS 3.5 to indicate production vs. publication

Ray: We don't want to remove the wrapper, but let's not call it originInfo. What about “event”?

Rebecca: originInfo without event type is unspecified. Do we need to accommodate this? It will be in a lot of MODS records b/c wasn't introduced until recently.

Ray: We fall back to best we can do if user didn't take advantage of all latest MODS enhancements.

Rebecca: So unspecified or default as publisher?

Ray: We don't want to remove wrapper.

Rebecca: But we want to remove elements from wrapper that were just thrown in for convenience

Ray: Could make a class "event" with properties event type, place, etc. In current MODS/RDF: we just called it class=originInfo which has all properties in there. No conversion. Not terribly useful.

Simone: What about having a superclass "event" and then have subclasses for the particular types of events we need to specialize. The advantages are to have a shared number of properties at the event level and more specialized ones associated with the subclasses. The disadvantage might be that we must individuate these subclasses ahead (this, however, does not preclude further specialization through extension.)

Melanie: OK, agreement that we remove event type properties that don't belong and have a class “event.”

5. relatedItem and other issues

Brian: This morning I summarized what's in current MODS/RDF. But there is the use case we are facing: relating a scholarly article to the dataset on which informs it.

Ray: Is this within the scope of MODS RDF? Is our work focused on existing MODS or original cataloguing using MODS/RDF? We are currently coming up with extensive BF model for relationships (See data source property in BF).

Melanie: So we should keep eye on how MODS relationships would translate to BF…

Simone: There is nothing in MODS rights now that expresses this kind of relationship (dataset to paper). This is common case right now.

Ray: We can add to MODS. Need to propose on MODS list.

Melanie: We'll do that.

Melanie: We need to determine when we start making changes to stylesheet. And second: how do we best record decisions?

Ray: Stylesheet: idea is that you would take existing stylesheet to use as basis. Columbia can do that whenever you want. Just fork off a new stylesheet.

Melanie: We need to indicate stylesheet is in process.

Ray: When I look at GitHub comments, I can't figure out sequencing of comments. They don't seem to be in order they were made. Can we tag comments with data/time stamp?

Melanie: We could all add date and time to our posts as a best practice.

Brian: Makes sense to use GitHub for documentation as this is a working document.


Melanie: Next Sub-Working Group call will be scheduled one month from now.
### This is what an indirect approach would look like using BIBFRAMEs indirect approach Model.  Note this is a very simplified example.

What if VIAF was modeled as BIBFRAME?:

@prefix bf: <http://bibframe.org/vocab/> .
@prefix schema: <http://schema.org/> .

<http://viaf.org/viaf/71392434>
a bf:Resource;
	* VIAF can't be a bf:Authority because it declares multiple bf:labels.
	* VIAF can't be a bf:Person either because all bf:People are also bf:Authorities (rdfs:subClassOf)

	* VIAF doesn't have any single authorizedAccessPoints...
	bf:label "Huxley, Aldous, 1894-1963";
	bf:label "Huxley, Aldous (Aldous Leonard), 1894-1963";
	bf:label "Huxley, Aldous";
	bf:label "Huxley, Aldous Leonard, 1894-1963";

* VIAF won't declare any bf:authoritizedAccessPoint/bf:hasAuthority because there are competing choices even on a per language basis (i.e. Getty ULAN label vs. LC LCNAF label) 
* In theory VIAF could declare bf:referenceAuthority except for the fact that the domain on bf:referenceAuthority is bf:Authority, which doesn't allow multiple bf:labels

* VIAF can't declare bf:referenceAuthority <http://id.loc.gov/authorities/names/n80057246>;
* VIAF can't declare bf:referenceAuthority <http://data.bnf.fr/ark:/12148/cb11908111q>;
* ...
	.

 What VIAF does today:

<http://viaf.org/viaf/71392434>
	a schema:Person;
	* VIAF doesn't have any single “authorizedAccessPoint”...
	schema:name "Huxley, Aldous, 1894-1963";
	schema:name "Huxley, Aldous (Aldous Leonard), 1894-1963";
	schema:name "Huxley, Aldous";
	schema:name "Huxley, Aldous Leonard, 1894-1963";

	* Links to bf:Authority
* These things can have authoritizedAccessPoints
	madsrdf:isIdentifiedByAuthority <http://id.loc.gov/authorities/names/n80057246>;	madsrdf:isIdentifiedByAuthority <...>;

	* open-world and repeatable
	owl:sameAs <http://dbpedia.org/resource/Aldous_Huxley> ;
owl:sameAs <http://data.bnf.fr/ark:/12148/cb11908111q#foaf:Person> ; 
	.

Observations:

* This is why VIAF was designed as a hub and spoke model (http://outgoing.typepad.com/outgoing/2011/04/changes-to-viafs-rdf.html)
* At the center of the hub is a foaf:Person entity.  The spokes represent all of the various authority files (modeled as skos:Concepts).  The spokes are connected to the hub via the foaf:Focus property. 
* The point above speaks to the broader issue of multi-lingual support.  The indirect method seems to imply that for any given dataset only one ‘authority file’ will be referenced. As is stands only one “bf:label” property or one “bf:authorizedAccessPoint” is allowed per bf:Person.  This type of modeling is particularly problematic and insufficient for data aggregators.
* Many of these problems could be solved if blank nodes were not required. Below is an altered example from the current authorities documentation http://www.loc.gov/bibframe/docs/bibframe-authorities.html: 

<bf:Work>
    <bf:title>Collage</bf:title>
    <bf:creator rdf:resource="http://dbpedia.org/resource/Bruno_Bartoletti"/>
</bf:Work>
<!-- BIBFRAME Authority -->
<bf:Person rdf:about="http://dbpedia.org/resource/Bruno_Bartoletti">
    <bf:authorizedAccessPoint>Bartolozzi, Bruno</bf:authorizedAccessPoint>
    <bf:hasAuthority rdf:resource=”http://id.loc.gov/authorities/names/n80103954”/>
</bf:Person>

* This minor change would make is much easier for data aggregators to consume the data and would also allow libraries to describe resources that do not currently exist in authority files.
* In some situations, there are ways to logically combine bf:creators but it would require custom code and custom reasoners. People outside the library domain and even data aggregators in the library domain will not waste time with this.  They want to be able to use standard RDF tools/services that use understood and popular vocabularies.  
* Since the bf:Person is a sub-class of bf:Agent which itself is a sub-class of bf:Authority, a reasoner would infer that “Aldous Huxley” is an Authority.  He is NOT, he is a Person.
This is particularly problematic when using VIAF URIs because if they are dereferenced in a browser it will indicate that the thing being described is a foaf:Person (i.e. a real-world entity).  To this end, VIAF is not an authority reference. Rather it describes real-world things.
As seen in the first modeling example, VIAF does not fit within the BIBFRAME paradigm
* This model still seems to rely primarily on strings to identify things.  Again, this seems to run askew to the principles of Linked Data.  In Linked Data a “authorized access point” would be synonymous with a URI, therefore it makes sense to just use a URI as the subject (eliminate the Blank Node) and list the person’s name as a name (or if preferred a label). 
* The current model seems to imply that creators have to come from an existing authority file.  In principle this seems to make sense but it simply does not work in the real world.  People should be able to use non-Authority URIs to describe things (i.e. from Freebase, DBpedia, GeoNames, VIAF, etc.).


### This is the method that I would suggest and that I prefer.  It is more closely aligned to what BIBFRAME calls the “direct approach”:
	
<http://www.worldcat.org/oclc/167970>
	a bf:Work;							
	bf:title "Brave New World";			
	bf:creator <http://viaf.org/viaf/71392434>;	 
	.
Observations:
* I am still uncomfortable with the fact that that range of bf:creator is bf:Authority. This will seem very odd to anyone outside of the library domain who tries to consume and use the ontology.
* As noted in the last meeting there is a concern that most libraries do not have URIs for entities.  If people want to use Linked Data the answer is simple – make them.  It is not terribly hard, I do this all the time with legacy data that have no identifiers what so ever. Even a URI such as http://exampleLibrary.org/resource/Jeff_Mixter is better than a simple string ‘Jeff Mixter’. 
At a later date URIs can be ‘cleaned up’ and merged if it is found that duplicates were made 
For example, if both http://exampleLibrary.org/resource/Jeff_Mixter and http://exampleLibrary.org/resource/Jeffrey_Mixter were coined and it was later determined that they were the same person.  A simple owl:sameAs relationship could be used to effectively merge the entities.
* If a Library wanted to get a specific label into their data from a preferred authority, a very simple SPARQL query can be constructed to return the preferred label from a VIAF Entity:
      SELECT ?bnfLabel
      FROM <http://viaf.org/viaf/102333412/rdf.xml>
      WHERE
      {
      ?s <http://www.w3.org/2004/02/skos/core#inScheme> <http://viaf.org/authorityScheme/BNF>;
      <http://www.w3.org/2004/02/skos/core#prefLabel> ?bnfLabel .
      }

Go to http://sparql.org/sparql.html to test it


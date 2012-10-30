# Related Work Open Ends

# String matching

We extract reference strings from the arxiv tex source files.

### Example ref strings:

1. J. Lawrence, M. Ashley, The DeRham isomorphism revisited, Journal of Algebraic Geometry, 1983.
2. N. Nisan and A. Wigderson.  Hardness vs randomness.  em Journal of Computer and System Sciences , 49:149--167, 1994.
3. A. Pavan.  Comparison of reductions and completeness notions.  em SIGACT News , 34(2):27--41, June 2003.
4. J. Lawrence, M. Ashley, A. Tokovinin, T. Travouillon, Exceptional astronomical seeing conditions above Dome C in Antarctica , Nature , 431 , pp. 278-281, 2004.
5. F. Abe em et al. (The CDF Collaboration), Phys. Rev. D  54 , 735 (1996).
6. B. Abbott em et al. (The D0 Collaboration), Phys. Rev. Lett.  82 , 4975 (1999).
7. et al.(1999) Reimers , Hagen , Hopp reimersetal99-1 Reimers , D., Hagen , H. J., Hopp , U., 1999, A A, 343, 157
8. et al.(2008) Rubin , Williams , Bolte , Koester rubinetal08-1 Rubin , K. H. R., Williams , K. A., Bolte , M., Koester , D., 2008, AJ, 135, 2163
9. et al.(2009) Salaris , Serenelli , Weiss , Miller Bertolami salarisetal09-1 Salaris , M., Serenelli , A., Weiss , A., Miller Bertolami , M., 2009, ApJ, 692, 1013
10. S. Typel, Phys. Rev. C  71 , 064301 (2005).
11. H. R. Jaqaman, Phys. Rev. C  38 , 1418 (1988).
12. H. Takemoto, it et al. , Phys. Rev. C  69 , 035802 (2004).
13. V. Baran, it et al. , Phys. Rept.  410 , 335 (2005).

In this string the following interesting information is contained:

* Authors
* Title
* Journal name
* Volume
* Pages
* Year
* Id's like DOI, arixv-id

We want to extract this semantic information in a relieable way. 


### Observations

* Year: _The last 4 digit number with values between 1850 and 2012_ matches in all examples the year of publication.
* First author: _The first capitailzed word with more than one/two letters_ matches in all example the first author.  
  Furthermore we might lookup this word in a db of author names to see if it makes sense.
* Arxiv id's are easy to match using a regular expression.
* It is hard to distinguish the beginning of the title form the last author field (e.g. Example 1)
* Journal seems hard, too

## Current Algorithm

Currently we use the following algorithm to match a reference string (S) against our meta database.

1. Predict year using the above heuristic
2. Predict sir name of first author using the above heuristic
3. Lookup all meta records $(R_i)$ in database with matching year and first author
4. For all $i$ compare the title of $R_i$ to the initial the ref string $(S)$:  
   If more than 70% of the title words are contained in $S$ we have a match.
   
This algorithm is very simple, yet gives pretty good results.

### Drawbacks

We are throwing away a lot of information:

* If the paper is not on the arxiv we do nothing with it
* Additional id's like DOI is lost
* Journal information is lost

### Ideas/TODOs

Sorted by difficulty.

* Latex clean up. There are still some Latex formatting strings in
  there. Also Latex symbols like \"a are not converted into unicode.

* Write regular expressios to find additional ID's in string

* Use __bigger meta database__ to compare ref strings:  
  There are very big bibliogrpahic book databases available.
  
* Match journal names against a Journal name data base.  
  This gives us very valuable additional meta information about the cited paper,
  which is not contained in the arxiv data.
  
* Cluster reference strings: While ref strings are certainly not
  unique, we could try to find similar looking ones.  
  
  Strategies:
  * Break strings into words and look for large intersection
  * Use context information which we already generated, like other
    citations by the same paper, to enhance prediction.


# Semantification

We are looking forward import data from several other sources like
pubmed central and dblp to our website. This requires us to make
our internal data representation more consistent. 

At the moment we use a hands on database layout which is taylored
to suit the data extracted from arxiv. 

Our goal is to publish all our data as linked open data/RDF and it
seems very reasonable to use an internal representation which follows
the same paradigms.  Ideally we want our graph database to represent a
subgraph of the semantic web. Of course, we have to make certain
tradeoffs to imporve performance.

### Requirements

* Fully semantic structure of the data.  
  All fields represent URI, which follow an explicit set of ontologies.
  
* Integration with currently used standards.  We do not want to
  reinvent the wheel. If there are good standards in use we will
  follow them as well, or at least offer a convenient export feature.
  
* Performance. We need to be prepared for traffic. Querries for the
  front end need to work within <50 ms. Performance drivers are:
  * Size of the node properties
  * Number of relations at node
  
* User generated content. Users on the site shall be able to interact
  with the website in many different ways: cleanup our database, add
  metadata, ressources and comments, etc.  
  We want to store this data in a semantic way to make it easily
  accessible for data mining and give it back to the community.

* Usage data. We will record click streams and page impressions within
  our database, and probably want this to be semantic, too.

* Data mining. We will find similar papers and authors and display
  them to the user. The database needs to store this data as
  well. Furthermore it needs to allow the generation of it with a
  reasonable performance.

### Todos

* Best Practice. Who has published reference data as RDF. What did they use?

* Bibliographic Onotologies. Which ontologies do exists for reference
  and citation data.  Dublin Core, Shottons SPAR ontologies.

* UGC ontologies. How do we store user generated content: 
  * add resources like pdfs
  * cleanup of abstract, references
  * manual matches of references

* '_same as_' Problem: If two papers/authors are marked to be the same
   by a user.  How do we do the merging?
 
* Comments and Discussion features

* Additional Document store?  How bad is data (like abstracts) which
  is stored in the nodes?  Is it useful to have an additional document
  sore which takes care of abstracts, and discussion threads?
  
  


## Current db layout
We use a graph database laytout which looks as follows:


    PAPER <---[type]-- P1  <--[ref]-->  P2  
                       |               |  
                       |[author]       |[author] 
                       v               v  
    AUTHOR <--[type]-- A1              A2


This diagramm is ment to represent nodes `PAPER, AUTHOR, P1, P2, A1,
P2` connected by relationships of type `type, author and ref`.

### Internal struncture:

* Paper nodes (`P1, P2`) have properties:
  * title
  * abstract
  * date (YYYY-MM-DD, or YYYY, YYYY-MM if data not available)
  * source_url (e.g. 'http://arxiv.org/abs/1001.1032' )
  * source_id (e.g. 'arxiv:1001.1032')
  * unknown_references
  * arxiv_meta_dict (containing the raw metadata as harvested from arxiv)

* Author nodes (`A1,A2`) have properties:
  * name (e.g. 'Knuth, Daniel-William')

* Reference relation: (`P1 ---> P2`) have properties:
  * ref_string (e.g. 'Knuth, D., A remark on ... ')

* Type relation (`P1 ---> PAPER`, `A1---> AUTHOR` ) has no internal
    structure


## Suggestions for next version:

### Paradigms
* Follow well known ontology for basic metadata e.g. 'dc'
* Big meta nodes, like `AUTHOR, PAPER` are problematic for performance. 
  We can eliminate them by using a type property with with an index.
* Focus on front end. Everything which is not directly needed has to go.

### Layout
* Paper nodes:
  * dc:title
  * dc:date
  * dc:identifier = [ list of id's ]
  * rw:type = 'rw:paper'
  * rw:search_keys = [ 'list of words under which ' ]

* Author nodes:
  * dc:name = 'Sir name, Given names'
  
  
# Import

These are two related tasks:

1. Bulk import from new sources
2. Continuesly updating the db with new papers from knwon sources

### Bulk import
Bulk import works currently well for the arxiv. 
Moreover, the import scripts from pumbed central is already pretty far advanced.

These scripts are, however still pretty hands one. More structure and
abstraction would be great. There is partial progress in creating a python classes
`Paper`, `Author` and `Reference` which should be able to parse data from several sources
and produce output in several different formats:
*  property dictionary for neo4j
*  rdf/xml export

Morover Reference objects should have a method `match(db)` which tries to match
the ref-string against a metadatabase.

It would be great to have some input by an experienced software
developer how to desing a reliable, extensible interface for these operations.


### Continues Updates

The basic workflow here, shoud be:

1. Monitor RSS feeds of data sources
2. On the arrival of new papers, download raw data: metadata/sources
3. Process data: Translate meta fields to our file format, match references (e.g. import to Paper/Reference/Author objects)
4. Import to neo4j database

### Questions

* Redundancy: How do we check if content is already in the db?
* System architecture: When do the RSS scrapers run? How do we
  automate the import. Currently we have 7 seperate steps for
  importing the bulk data. This process has to be simplified
  and automated.
  
  I would love to see parallel computing and ZeroMQ used here.
  
  
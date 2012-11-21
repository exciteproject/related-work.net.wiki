# Improvements
## Data model

We currently use a neo4j graph database with a very simple design,
which is oriented at the arxiv meta data. We want to redesign our
data structures in order to support the following features:

* Sematic Data Model  
  All db-entries should have URIs and follow a defined ontology. This
  includes user generated data like comments, likes, bookmarks etc.
  In particular it should be easy to export the reference/author data
  into the SPAR ontologies.

* High performance  
  Usual querries from a webinterface are answered within a few msec.
  
* Future proof  
  Easy import of data from new sources. Easy extensions of the data
  model to import new entity types e.g. books. 
  No apparent scaling limits.
  
The neo4j database scales up to 32bn nodes/relations and has very
competitive preformance measures when called from the JAVA api. We
want to avoid performance sacrifices by unncessarily complex layout or
large amounts of data stored in the nodes/relations.

## Bulk import 

### Arxiv 
The metadata and reference extraction is in pretty good
shape. Structural improvements are possible but require work.

* Extend matching algorithm to Meta databases.  
  We have large bibliographic databases available. A matching of the
  reference strings would be very desireable.

* Cluster unmatched references. (very hard)  
  Find reference strings that refer to the same paper.

* Email Matching.  
  We have extraced 1m email addresses from the Arxiv sources, and want
  to map them to the authors. This enables us to identify authors wich
  changed thier name, and reveals information about their affiliation.
  
* Clenaup Latex symbols. (easy)  
  Sometimes some Latex markup survives to the extraction process.
  

### Pubmed Central
The PubMedCentral (PMC) dataset contains metadata, reference and
fulltext infromation if ca. 400.000 articles which are extensively
marked up in XML.

Currently we only extract:
* Basic meta information (author, title, abstract,...), and
* References to other PMC articles.

Alex Dutton has written scripts which can do much more
* Full extraction of metadata
* Full extraction of references
* Reconciling of references with the same doi
* RDF export of the whole dataset

It would be great to have Alex's scripts working for us.


### CrossRef
We want to import data from here in the near future. E.g. from nature
and science. However, nothing has happend, yet.

Tasks:
* Get information about the internal/supported data structures at CrossRef
* Write import scripts


### Other Publishers
* Define exchange format
* Write import scripts


## Continues import

The website should be continuesly updated, when new papers are published.

* Monitor sources for new articles  
  Scrape RSS feeds of Arxiv, Pubmed and others as they are integrated.
  
* Automated download of articles

* Import preparation  
  Matching of reference data, cleanup of sources

* Import in our database  
  Make sure we have no double entries and we stay consitent.

This task is tricky since it involves many different processes which
have to be very relieable and have to talk to each other. 


## Front End

We are in the process of redesinging our front end using Googles' GWTP
framework. There are a ton of open ends here which are documented
[[else where in the wiki|UserInterface]].
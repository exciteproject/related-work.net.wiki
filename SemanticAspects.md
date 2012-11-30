we should also use the review ontology
http://vocab.org/review/terms.html#

# Arxiv Metadata format:


We download all metadata as described in
<http://arxiv.org/help/oa/index> in the _oai\_dc_ format.

The schema is defined in <http://www.openarchives.org/OAI/2.0/oai_dc.xsd>:
<pre><code>
&lt;schema targetNamespace="http://www.openarchives.org/OAI/2.0/oai_dc/" 
        xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/" 
        xmlns:dc="http://purl.org/dc/elements/1.1/" 
        xmlns="http://www.w3.org/2001/XMLSchema" 
        elementFormDefault="qualified" attributeFormDefault="unqualified"&gt;
&lt;annotation&gt;
  &lt;documentation&gt; 
    XML Schema 2002-03-18 by Pete Johnston.
    Adjusted for usage in the OAI-PMH.
    Schema imports the Dublin Core elements from the DCMI schema for unqualified Dublin Core.
    2002-12-19 updated to use simpledc20021212.xsd (instead of simpledc20020312.xsd)
  &lt;/documentation&gt;
&lt;/annotation&gt;

&lt;import namespace="http://purl.org/dc/elements/1.1/" 
        schemaLocation="http://dublincore.org/schemas/xmls/simpledc20021212.xsd"/&gt;
	
&lt;element name="dc" type="oai_dc:oai_dcType"/&gt;

&lt;complexType name="oai_dcType"&gt;
  &lt;choice minOccurs="0" maxOccurs="unbounded"&gt;
    &lt;element ref="dc:title"/&gt;
    &lt;element ref="dc:creator"/&gt;
    &lt;element ref="dc:subject"/&gt;
    &lt;element ref="dc:description"/&gt;
    &lt;element ref="dc:publisher"/&gt;
    &lt;element ref="dc:contributor"/&gt;
    &lt;element ref="dc:date"/&gt;
    &lt;element ref="dc:type"/&gt;
    &lt;element ref="dc:format"/&gt;
    &lt;element ref="dc:identifier"/&gt;
    &lt;element ref="dc:source"/&gt;
    &lt;element ref="dc:language"/&gt;
    &lt;element ref="dc:relation"/&gt;
    &lt;element ref="dc:coverage"/&gt;
    &lt;element ref="dc:rights"/&gt;
  &lt;/choice&gt;
&lt;/complexType&gt;
&lt;/schema&gt;
</code></pre>

This roughly says the fields:

    dc:title, dc:creator, ..., dc:rights

have to be set, and they are imported from the dc ontology.

The schema file for dc can be found at: <http://dublincore.org/schemas/xmls/simpledc20021212.xsd>
This page gives an introduction on how to use the DBpedia Spotlight Web Service. The available service endpoints are listed below and described in more details in the [User's Manual](User's-manual).
  * [http://spotlight.dbpedia.org/rest/spot](Spotting) : takes text as input and recognizes entities/concepts to annotate. Several spotting techniques are available, such as dictionary lookup and Named Entity Recognition (NER) as described [here](Spotting). 
  * http://spotlight.dbpedia.org/rest/disambiguate : takes spotted text input, where entities/concepts have already been recognized and marked as wiki markup or xml. Chooses an identifier for each recognized entity/concept given the context. More info [here](Disambiguation).
  * http://spotlight.dbpedia.org/rest/annotate : runs spotting and disambiguation. Takes text as input, recognizes entities/concepts to annotate and chooses an identifier for each recognized entity/concept given the context. More info [here](Annotation).
  * http://spotlight.dbpedia.org/rest/candidates : similar to annotate, but returns a ranked list of candidates instead of deciding on one.

The WADL (Web Application Description Language) file describing our endpoint is available at: http://spotlight.dbpedia.org/rest/application.wadl

**Example 1: Simple request**

  * **text**= "President Obama called Wednesday on Congress to extend a tax break for students included in last year's economic stimulus package, arguing that the policy provides more generous assistance."
  * **confidence** = 0.2; **support**=20
  * whitelist all types.

<pre>
curl http://spotlight.dbpedia.org/rest/annotate \
  --data-urlencode "text=President Obama called Wednesday on Congress to extend a tax break
  for students included in last year's economic stimulus package, arguing
  that the policy provides more generous assistance." \
  --data "confidence=0.2" \
  --data "support=20"
</pre>

**Example 2: Using SPARQL for filtering**

This example demonstrates how to keep the annotations constrained to only politicians related to Chicago.

  * **text**= "President Obama called Wednesday on Congress to extend a tax break for students included in last year's economic stimulus package, arguing that the policy provides more generous assistance."
  * **confidence** = 0.2; **support**=20
  * whitelist **sparql** = SELECT DISTINCT ?politician WHERE { ?politician a <http://dbpedia.org/ontology/OfficeHolder> . ?politician ?related <http://dbpedia.org/resource/Chicago> }

<pre>
curl http://spotlight.dbpedia.org/rest/annotate \
  --data-urlencode "text=President Obama called Wednesday on Congress to extend a tax break
  for students included in last year's economic stimulus package, arguing
  that the policy provides more generous assistance." \
  --data "confidence=0.2" \
  --data "support=20" \
 --data-urlencode "sparql=SELECT DISTINCT ?x WHERE { ?x a <http://dbpedia.org/ontology/OfficeHolder> . ?x ?related <http://dbpedia.org/resource/Chicago> . }"
</pre>

**Notice**: Due to system resources restrictions, for this demo we only use the first 2000 results returned for each query (default for the public DBpedia SPARQL endpoint). However you are welcome to download the software+data and install in your server for real world use cases.

**Attention**: Make sure to encode your SPARQL query before adding it as the value of the //&sparql// parameter - see [java.net.URLEncoder.encode()](http://download.oracle.com/javase/6/docs/api/java/net/URLEncoder.html).

## Content Negotiation

You can request different types of output by setting the ```Accept``` [request header](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields).
For example, in order to request JSON output, you can add ```Accept: application/json``` to the request headers. 

One example using cURL:

    curl "http://spotlight.dbpedia.org/rest/annotate?text=President%20Michelle%20Obama%20called%20Thursday%20on%20Congress%20to%20extend%20a%20tax%20break%20for%20students%20included%20in%20last%20year%27s%20economic%20stimulus%20package,%20arguing%20that%20the%20policy%20provides%20more%20generous%20assistance.&confidence=0.2&support=20" -H "Accept:application/json"

The content types we currently support are:
  * "text/html"
  * "application/xhtml+xml"
  * "text/xml"
  * "application/json"

The application/xhtml+xml comes with embedded RDFa that you can give to the [RDFa Distiller](http://www.w3.org/2007/08/pyRdfa/) and get RDF triples in Turtle, RDF+XML, etc. as output.
Additionally the Web service supports the [NLP2RDF](http://nlp2rdf.org/) Interchange Format which is provided by these content types:
  * "text/plain" (N-Triples)
  * "text/turtle"
  * "application/rdf+xml" 

If your input text is long, you may prefer using POST instead of GET. 

    curl -i -X POST \
       -H "Accept:application/json" \
       -H "content-type:application/x-www-form-urlencoded" \
       -d "disambiguator=Document&confidence=-1&support=-1&text=President%20Obama%20called%20Wednesday%20on%20Congress%20to%20extend%20a%20tax%20break%20for%20students%20included%20in%20last%20year%27s%20economic%20stimulus%20package" \
       http://spotlight.dbpedia.org/dev/rest/annotate/

Please note that you *must* use content-type ```application/x-www-form-urlencoded``` for POST requests.
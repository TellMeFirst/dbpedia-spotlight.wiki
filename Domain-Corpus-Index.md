The _Domain Corpus Index_ contains a subset of the DBpedia entities that are indexed in the [_Corpus Index_](https://github.com/tellmefirst/dbpedia-spotlight/wiki/Corpus-Index).

The Domain Corpus Index can be useful in order to classify documents related to a specific domain (cinema, literature, tourism, ecc.).

Then, in this section I will explain how to configure the TellMeFirst Index Builder in order to create an index useful for your target domain.

## Same fields of the Corpus Index
The Lucene Documents of the _Domain Corpus Index_ are the same of the Lucene Documents of the _Corpus Index_:

* URI: the DBpedia entity URI;
* URI COUNT: number of times that an entity appears as a [wikilink] (http://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Linking) within the Wikipedia corpus;
* TITLE: title of the Wikipedia page identified by a URI;
* TYPE: ontology class of the entity (each entity can have more than one TYPE);
* IMAGE: image url retrieved from the property [foaf:depiction](http://xmlns.com/foaf/0.1/depiction) of the DBpedia entity. For instance, the foaf:depiction value of [Giacomo Leopardi](http://dbpedia.org/page/Giacomo_Leopardi) is [http://upload.wikimedia.org/wikipedia/commons/c/c6/Leopardi,_Giacomo_%281798-1837%29_-_ritr._A_Ferrazzi,_Recanati,_casa_Leopardi.jpg](http://upload.wikimedia.org/wikipedia/commons/c/c6/Leopardi,_Giacomo_%281798-1837%29_-_ritr._A_Ferrazzi,_Recanati,_casa_Leopardi.jpg);
* CONTEXT: paragraph of Wikpedia that contains the specific entity in the form of wikilink.

Obviously, the number of entities indexed in the Domain Corpus Index will be lower than the number of entities of the Corpus Index, because they cover a specific domain. In order to generate this index, you should start following the instructions available in the [Download DBpedia and Wikipedia datasets](https://github.com/tellmefirst/dbpedia-spotlight/wiki/Corpus-Index#download-dbpedia-and-wikipedia-datasets) section.

In this documentation I will describe the components (configuration properties and scripts) that you should define in order to create a domain index for classifying your documents.

## SPARQL queries configuration
A suitable method to identify the DBpedia entities that belong to a specific domain is performing _ad hoc_ SPARQL queries. These queries exploit the ontology classes used in DBpedia (e.g., YAGO and UMBEL) to describe the features of an entity.

You need to specify the SPARQL queries in a JSON configuration file for each language in the following directories:

```
/dbpedia-spotlight/conf/external/domain.en.json
``` 

```
/dbpedia-spotlight/conf/external/domain.en.json
``` 

You can change the location of these JSONs in the properties files available here:

```
/dbpedia-spotlight/conf/indexing.tmf.domain.en.properties
``` 

```
/dbpedia-spotlight/conf/indexing.tmf.domain.it.properties
``` 

The property that you need to update is:

```
tellmefirst.domain.conf
``` 

The JSON file has the following structure (the SPARQL queries available below cover the tourism domain):

``` javascript
[{
	"description": "Get all places from DBpedia",
	"endpoint": "http://dbpedia.org/sparql",
	"query": "SELECT DISTINCT ?entity WHERE { ?entity a <http://dbpedia.org/ontology/Place>} LIMIT 10000",
	"domain": "POIs",
	"language": "en",
	"baseuri": "http://dbpedia.org/resource/"
}, {
	"description": "Get all spatial things from DBpedia",
	"endpoint": "http://dbpedia.org/sparql",
	"query": "SELECT DISTINCT ?entity WHERE { ?entity a <http://www.w3.org/2003/01/geo/wgs84_pos#SpatialThing>} LIMIT 10000",
	"domain": "POIs",
	"language": "en",
	"baseuri": "http://dbpedia.org/resource/"
}]
``` 

The JSON file to configure the SPARQL queries is composed by different fields:

* the description of results obtained through the query;
* the endpoint to perform the query;
* the actual query;
* the domain covered by the query;
* the language of resources obtained through the query;
* the base uri of resources obtained through the query.

In the repository you have an example of this JSON file to cover the tourism domain in [English](https://github.com/TellMeFirst/dbpedia-spotlight/blob/master/conf/external/domain-en.json) and in [Italian](https://github.com/TellMeFirst/dbpedia-spotlight/blob/master/conf/external/domain-it.json).

## Domain Services configuration
SPARQL queries represent a fundamental tool to cut your graph and identify entities that belong to a specific domain. Nevertheless, SPARQL queries have limits related to the ontologies used in the knowledge base: it is not always possible identify entities that may potentially be included in the chosen domain.

For these reasons, a good strategy is to identify services and mechanisms that wrap complex SPARQL queries, neighbor algorithms based on different metrics, ecc. in order to integrate the results obtained through the SPARQL queries setted up by the user.

A first implementation of the domain service exploits the Linked Data Recommender developed by the [SoftEng group of the Politecnico di Torino](http://softeng.polito.it/).

## Triplestore set up (Blazegraph)
TODO

## Data processing description (scripts for building the Domain Corpus Index)
TODO
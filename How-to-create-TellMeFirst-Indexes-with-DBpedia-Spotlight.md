[TellMeFirst](https://github.com/TellMeFirst/tellmefirst) is a tool for classifying and enriching textual documents via Linked Open Data. TellMeFirst takes advantage of the DBpedia Spotlight indexes builder to create the indexes used by its classification system. In this section we are going to explain how to use the customized code of the DBpedia Spotlight project in order to create the TellMeFirst indexes.

## TellMeFirst Indexes
TellMeFirst exploits 3 [Lucene](http://lucene.apache.org/core/) Indexes for each language (English and Italian): (i) the _Corpus Index_ necessary to the classification stage of documents, (ii) the _Knowledge Base Index_ and (iii) the _Residual Knowledge Base Index_ that provide support to the image retrieval system at the enrichment stage.

The Lucene Documents of the Corpus Index consist of the following Lucene Fields:
* **URI**: the DBpedia entity URI;
* **URI COUNT**: the number of times in which an entity appears as a [wikilink] (http://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Linking) within Wikipedia;
* **TITLE**: title of the Wikipedia page identified by URI;
* **TYPE**: the ontology resource type of the entity (each entity can have more than one TYPE);
* **IMAGE**: url of the image retrieved from the property [foaf:depiction](http://xmlns.com/foaf/0.1/depiction) of the DBpedia entity. For instance, the foaf:depiction value of [Giacomo Leopardi](http://dbpedia.org/page/Giacomo_Leopardi) is http://upload.wikimedia.org/wikipedia/commons/c/c6/Leopardi,_Giacomo_%281798-1837%29_-_ritr._A_Ferrazzi,_Recanati,_casa_Leopardi.jpg;
* **CONTEXT**: paragraph of Wikpedia that contains the specific entity in the form of wikilink. The Lucene Field URI COUNT defines the number of the CONTEXT within the Lucene Document.

The Lucene Documents in the Knowledge Base Index and the Residual Knowledge Base Index consist of the following Lucene Fields:
* **URI**: the DBpedia entity URI;
* **KB**:
    * in the case of the Knowledge Base Index, KB stores the entities that appear as wikilink more than once in the Wikipedia page identified by the Lucene Field URI;
    * in the case of the Residual Knowledge Base Index, KB stores the entities that appear as wikilink only once in the Wikipedia page identified by the Lucene Field URI.

## Build TellMeFirst Indexes
### Corpus Index
Indexes used within the classification system of TellMeFirst are built from the datasets of the version 3.9 of DBpedia. These datasets can be downloaded at http://downloads.dbpedia.org/3.9/en/ (for the English language) and http://downloads.dbpedia.org/3.9/it/ (for the Italian language).

Therefore, the first step is to download the following files:
* [DBpedia Labels](http://downloads.dbpedia.org/3.9/en/labels_en.nt.bz2): used to have a complete set of all DBpedia URIs.
* [DBpedia Redirects](http://downloads.dbpedia.org/3.9/en/redirects_en.nt.bz2): used to identify the original URI of the DBpedia entity, excluding the Wikipedia redirection pages.
* [DBpedia Disambiguation](http://downloads.dbpedia.org/3.9/en/disambiguations_en.nt.bz2): used to generate bad URIs.
* [DBpedia Ontology Types](http://downloads.dbpedia.org/3.9/en/instance_types_en.nt.bz2): used to create type-specific datasets useful for the enrichment stage of TellMeFirst.
* [DBpedia Interlanguage](http://downloads.dbpedia.org/3.9/it/interlanguage_links_it.nt.bz2) (only for italian index): used in the enrichment stage. In order to retrieve new information from other Linked Data repositories, you need to use English URIs.
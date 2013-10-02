
DBpedia Spotlight's Rel8 shows you DBpedia resources that are distributionally similar to a given seed resource.

## Summary

DBpedia Spotlight models DBpedia resources based on their distributional similarity. Calling the ```/related/``` endpoint of DBpedia Spotlight will retrieve related tags for the URI passed in the ```?uri=``` parameter

Testing the deployed demo

     curl -H "application/json" "http://spotlight.dbpedia.org/related/?uri=Berlin"

Getting the code 

     https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Installation
    
Starting the server

     mvn scala:run -DmainClass="org.dbpedia.spotlight.web.rest.RelatedResources"

Using the server

     curl -H "application/json" "http://localhost:2222/related/?uri=Berlin"

## How does it work?

Suggestion of related concepts is done via <a href="http://wiki.dbpedia.org/Downloads37#wikipediapagelinks">DBpedia's wikiPageLinks</a> and using <a href="http://wiki.dbpedia.org/spotlight/isem2011">DBpedia Spotlight's notion of resource relatedness</a>. For each of the URIs you have selected in step 1, we find all concepts linked to them via DBpedia properties. We add to that any other concepts that are "topically similar" according to DBpedia Spotlight. The wikiPageLinks dataset was loaded into a <a href="http://virtuoso.openlinksw.com">Virtuoso triple store</a>, in order to provide the "expand" functionality.

## Known uses 

DBpedia Spotlight's Rel8 has been used in the [DBpedia Spotlight GSoC Searcher](https://github.com/dbpedia-spotlight/gsoc-searcher) in the [2012](http://dbpedia-spotlight.github.io/gsoc-searcher/) and [2013](http://dbpedia-spotlight.github.io/gsoc-searcher/) editions.


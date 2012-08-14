If you are interested in collaborating with DBpedia Spotlight's page describes some project ideas on which we'd like to work with you

  * Project Ideas for the ISSLOD 2011
    * Description: http://pablomendes.wordpress.com/2011/09/13/lod2-indian-summer-school-project-ideas/
    * Project sizes: 3-5 days, part-time
  * Project Ideas that we suggested for the Google Summer of Code 2012:
    * Description: http://wiki.dbpedia.org/spotlight/gsoc2012/ideas/
    * Project sizes: 3 months
  * Project Ideas for the AISLOD 2012
    * Description: (see below)
    * Project sizes: 2 days, part-time

# Project Ideas for the AISLOD 2012

## facetnator

Given a list of textual HTML elements (e.g. news articles), automatically organize them by topic, by person mentioned, etc. -- providing a menu of facets to browse through them

## rel8

Given one URI, provides a list of other related URIs based on DBpedia Spotlight's definition of semantic relatedness (similar contexts), also try to use SPARQL queries to obtain more info such as type, links to other entities, categories, etc.

## Bits and pieces that are already done

Testing the deployed demo

     curl -H "application/json" "http://spotlight.dbpedia.org/related/?uri=Berlin"

Getting the code 


Starting the server

      mvn scala:run -DmainClass="org.dbpedia.spotlight.web.rest.RelatedResources"

Using the server

      curl -H "application/json" "http://localhost:2222/related/?uri=Berlin"

Using the sparql endpoint with GSoC projects

The command below uses cURL to execute a SPARQL query that retrieves all GSoC projects tagged with the string "css".

    curl http://spotlight.dbpedia.org/sparql/ -d "query=select * where { ?s  <http://spotlight.dbpedia.org/gsoc/vocab#taggedString> \"css\"@en } limit 5"

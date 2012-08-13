If you are interested in collaborating with DBpedia Spotlight's page describes some project ideas on which we'd like to work with you

  * Project Ideas for the ISSLOD 2011
    * Description: http://pablomendes.wordpress.com/2011/09/13/lod2-indian-summer-school-project-ideas/
    * Project sizes: 3-5 days, part-time
  * Project Ideas that we suggested for the Google Summer of Code 2012:
    * Description: http://wiki.dbpedia.org/spotlight/gsoc2012/ideas/
    * Project sizes: 3 months
  * Project Ideas for the AISLOD 2012
    * Description: (see below)
    * Project sizes: 3-4 days, part-time

# Project Ideas for the AISLOD 2012

  0. Testing the deployed demo

     curl -H "application/json" "http://spotlight.dbpedia.org/related/?uri=Berlin"

  1. Getting the code 


  2. Starting the server

    mvn scala:run -DmainClass="org.dbpedia.spotlight.web.rest.RelatedResources"

  3. Using the server

     curl -H "application/json" "http://localhost:2222/related/?uri=Berlin"


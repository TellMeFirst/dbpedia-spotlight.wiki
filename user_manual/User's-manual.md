**DBpedia Spotlight** is a tool for annotating mentions of DBpedia concepts in plain text.

We offer three basic functions: Annotate, Disambiguate and Candidates (Best K). They can be accessed from a Scala/Java API, REST Web Service and from a user interface on the Web (HTML/Javascript). For the Scala/Java API, there are a number of configuration parameters that can be used to instruct the annotation and disambiguation functions. The classes DefaultAnnotator, DefaultDisambiguator and DefaultParagraphDisambiguator offer the configuration that we found to provide the best results. The configuration interface offers ways to control the quality of the output of the two above tasks.

## Architecture / Endpoints

DBpedia Spotlight has two approaches:

 - Lucene (+ Lingpipe) as described in [DBpedia Spotlight: Shedding Light on the Web of
Documents] (http://www.wiwiss.fu-berlin.de/en/institute/pwo/bizer/research/publications/Mendes-Jakob-GarciaSilva-Bizer-DBpediaSpotlight-ISEM2011.pdf).

      * **Endpoints**: 
               
                 * English - http://spotlight.dbpedia.org/rest/ 

 - Statiscal(JDBM) as described in [Improving Efﬁciency and Accuracy in
Multilingual Entity Extraction](http://jodaiber.de/doc/entity.pdf)

      * **Endpoints**:  
 
                * English - http://spotlight.sztaki.hu:2222/rest 
                * Dutch - http://nl.dbpedia.org/spotlight/rest
                * French - http://spotlight.sztaki.hu:2225/rest
                * German - http://de.dbpedia.org/spotlight/rest
                * Hungarian - http://spotlight.sztaki.hu:2229/rest
                * Italian - http://spotlight.sztaki.hu:2230/rest
                * Portuguese - http://spotlight.sztaki.hu:2228/rest
                * Rusian - http://spotlight.sztaki.hu:2227/rest
                * Spanish - http://spotlight.sztaki.hu:2231/rest
                * Turkish - http://spotlight.sztaki.hu:2235/rest

## Programmatic usage

If you want to use DBpedia Spotlight in your Java/Scala code, take a look at core/SpotlightFactory to see how you can create your objects, and then look at rest/Candidates.java to see how you can wire them together.

## Online Usage

### Web Application
The Web Application is located at <http://dbpedia-spotlight.github.io/demo/>.

### Web Service
The Web Service is explained in detail at [Web Service](Web-service "Web service").

## Text size limits

![Text size limits for Spotlight Lucene (English) Server](https://raw.github.com/accardoso/test-files-spotlight/master/Results/TextSizeTest_LuceneEng_Results.jpg)
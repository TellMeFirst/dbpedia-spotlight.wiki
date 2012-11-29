## Obtaining the data

1. Download DBpedia data.

         $ mkdir -p /data/spotlight/import/
         $ cd /data/spotlight/import/
         
         $ wget http://downloads.dbpedia.org/3.8/nl/labels_nl.nt.bz2
         $ wget http://downloads.dbpedia.org/3.8/nl/redirects_nl.nt.bz2
         $ wget 

2. Download the Wikipedia dump:

         $ cd /data/spotlight/import/
         $ wget http://dumps.wikimedia.org/nlwiki/latest/nlwiki-latest-pages-articles.xml.bz2
  
## Processing the data

For more details on Hadoop-based indexing, see [Indexing with Pignlproc and Hadoop](Indexing-with-Pignlproc-and-Hadoop), which also contains all required versions.


### Prerequisites

For this part, you need Apache Hadoop and Apache Pig. If you don't have Hadoop and Pig installed, we recommend the following tutorials for setting up Hadoop. 
The indexing can also be run on a single machine, in this case it is enough to download Apache Pig and run it in local mode.

- [single-node cluster](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/)
- [multi-node cluster](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)

and for Apache Pig:

- [Apache Pig Quick Setup](http://pig.apache.org/docs/r0.10.0/start.html#Pig+Setup) 


### PigNLProc

1. Check out and build our version of pignlproc:

        $ git clone git://github.com/dbpedia-spotlight/pignlproc.git


    Note: There are redirect definitions for most languages that have a local Wikipedia, if you are unsure if your language is among those, check the that the language is supported in the method `getRedirectPatterns` in `src/main/java/pignlproc/markup/AnnotatingMarkupParser.java`.

2. Build PigNLProc:

        $ mvn assembly:assembly

    If you run into problems, it may be necessary to run the assembly step without tests:

         $ mvn assembly:assembly -Dmaven.test.skip=true

3. Adapt `token_counts.pig.params` to your language. We will demonstrate this on the example of Dutch:
    
         INPUT=/data/spotlight/import/nlwiki-latest-pages-articles.xml.bz2

         [...]
         
         #Lucene Analyzer to use (language-specific)
         LANG=nl
         ANALYZER_NAME=DutchAnalyzer

         [...]

         OUTPUT_DIR=/data/spotlight/out/nl_001

         [...]

         STOPLIST_NAME=stopwords.nl.list
         STOPLIST_PATH=/data/spotlight/import

         PIGNLPROC_JAR=/home/jodaiber/Desktop/spotlight-nl/data/pignlproc/target/pignlproc-0.1.0-SNAPSHOT.jar

4. Run Apache Pig:

         $ pig -x local -m token_counts.pig.params examples/indexing/token_counts.pig
         $ pig -x local -m name_and_entity_counts.pig.params examples/indexing/name_and_entity_counts.pig

5. Move the results of both jobs, so that you have the following files:

         $ ls /data/spotlight/processed/pig




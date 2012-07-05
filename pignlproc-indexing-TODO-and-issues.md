This page was created to track the TODO list for Hadoop indexing using Apache Pig, and to document known issues.

## TODO   
- Refactor scripts to eliminate duplicate code (making use of macros & imports where possible), and eliminate any non-essential scripts from repo     
- Create default config file to simplify indexing for new users      
- Allow user-provided language argument to specify the correct analyzer for the given language, optionally including a user-provided Stoplist.     
*Note → for consistency, the parameter should probably be the _exact_ Analyzer name (eg. ‘EnglishAnalyzer’) as used in org.apache.lucene.analysis - otherwise we’ll need to implement rather messy heuristics to figure out which analyzer the user wants.    
        → the Lucene mailing list probably has some good advice on this
* Resolve redirects
* Extract the paragraph on a page X as context for concept X
* Compute total (Wikipedia-wide) token counts
* Attempt to make context window size flexible
* Parse bullet points as context on disambiguation pages

## Issues


--> The calculation of 'keyphraseness' in [nerd-stats.pig](https://github.com/chrishokamp/pignlproc/blob/master/examples/nerd-stats/nerd-stats.pig) is currently rather inefficient, because generating the Ngrams requires parsing through each article multiple times to generate all possible surface forms up to MAX_NGRAM_LENGTH. A better way could be to store each surface form observed as anchor text, then then count the total number of times each string occurred in a second run through the data. This approach could cause memory issues, however, because the set of surface forms is very large (currently 7,154,437 in index).    
* see [NGramGenerator.java](https://github.com/chrishokamp/pignlproc/blob/master/src/main/java/pignlproc/helpers/NGramGenerator.java) as well 


--> The page titles that pignlproc produces do not match the DBpedia URI encoding scheme [3]. When we compare URIs of the dataset just mentioned with the Wikipedia page titles, we will fail. We will have to encode the latter 
* [see WikiUtil.scala](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/138aea041928/core/src/main/scala/org/dbpedia/extraction/util/WikiUtil.scala#l49).    
 
--> Disambiguation pages are included in the sf → {(URI)} index

Notes on compression:
-- using compression in intermediary files --> the following options generally work, and may substantially decrease the space taken up by the intermediate output of mappers, but may also significantly slow down clusters where gzip decompression is a bottleneck:   
SET mapred.output.compress true;     
SET mapred.output.compression.codec org.apache.hadoop.io.compress.GzipCodec;    
SET pig.tmpfilecompression true;     
SET pig.tmpfilecompression.codec gz;      


## Long Term
For disambiguation methods taking into account the position of the surrounding words, it would be good to
  1. include the average distance of the context word to the surface form (for each entity)     
  2. just save the complete sentence (in the way that ExtractOccsFromWikipedia does).     





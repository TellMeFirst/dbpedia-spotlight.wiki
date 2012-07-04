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


The calculation of 'keyphraseness' in [nerd-stats.pig](https://github.com/chrishokamp/pignlproc/blob/master/examples/nerd-stats/nerd-stats.pig) is currently rather inefficient, because generating the Ngrams requires parsing through each article multiple times to generate all possible surface forms up to MAX_NGRAM_LENGTH. A better way could be to store each surface form observed as anchor text, then then count the total number of times each string occurred in a second run through the data. This approach could cause memory issues, however, because the set of surface forms is very large (currently 7,154,437 in index).    
* see [NGramGenerator.java](https://github.com/chrishokamp/pignlproc/blob/master/src/main/java/pignlproc/helpers/NGramGenerator.java) as well 
 
Disambiguation pages are included in the sf → {(URI)} index





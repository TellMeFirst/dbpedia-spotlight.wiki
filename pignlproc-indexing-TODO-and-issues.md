This page was created to track the TODO list for Hadoop indexing using Apache Pig, and to document known issues.

## TODO   


## Issues
The calculation of 'keyphraseness' in [nerd-stats.pig](https://github.com/chrishokamp/pignlproc/blob/master/examples/nerd-stats/nerd-stats.pig) is currently rather inefficient, because generating the Ngrams requires parsing through each article multiple times to generate all possible surface forms up to MAX_NGRAM_LENGTH. A better way could be to store each surface form observed as anchor text, then then count the total number of times each string occurred in a second run through the data. This approach could cause memory issues, however, because the set of surface forms is very large (currently 7,154,437 in index).    
* see [NGramGenerator.java](https://github.com/chrishokamp/pignlproc/blob/master/src/main/java/pignlproc/helpers/NGramGenerator.java) as well 
 
Disambiguation pages are included in the sf → {(URI)} index





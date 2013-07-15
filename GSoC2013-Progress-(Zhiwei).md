##About
Github Link:[github](https://github.com/caizhiwei/dbpedia-spotlight)

Proposal Link: [gsoc](http://zhiwei-cai.blogspot.com/2013/05/project-project-name-input-formats.html)


###Project Short Description
  My project is a combination of two parts, Generalize input formats and add support for Google mention corpus and Efficient graph-based disambiguation and general performance improvements. 
  The first part of the project aims to support more input format for training the model, which may improve Spotlight performance and widen usage range. The second part of the project is about integration and optimization of the graph-based disambiguation. Graph-based disambiguation is implemented last year but still not integrate with Spotlight master branch so we haven't take the advantages of graph-base disambiguation . In this part, I will integrate graph-base disambiguation with DB-backed back-end. 

###Steps to run my code:

1. Get my code [here](https://github.com/caizhiwei/pignlproc/tree/wiki-link).

2. Compile and get a jar.
`mvn assembly:assembly -Dmaven.test.skip=true`

3. Get part of [dataSet](http://iesl.cs.umass.edu/downloads/wiki-link/context-only/) or use my created small dataset in src/test/resources/wikilink-small.
Put them into HDFS and edit wikilink.pig.param to point to the folder containing .gz files.

4. `cd example/index`
`pig -m wikilink.pig.params wikilink.pig`

5. The ouput is a TSV file containing five field (anchorText,wikiUrl,context,begin,end).


##Progress
###Applying Period(April 10-May 3)
1.Set up development environment for Spotlight and pignlproc with intellij.

2.Created SpotlightModel using both pignlproc and lucene. Ran Spotlight to annotate some text. Figured out the code structure of pignlproc and Spotlight.

3.Ran Graph-based Disambiguation Model in Hector's repository. Figured out the code structure of Graph-based Disambiguation.

4.Extended DBpediaResourceSource and CandidateMapSource to get uriCount and candidateMap from Wiki-link data.


###Community Bonding Period(May 27-June 16)

1.Read documents about Hadoop.

2.Set up a cluster of 3 small computer with hadoop.(June 5th)

3.Read documents about PigLatin and UDF.(June 11th)

4.Read some documents about RDF.
Todo: try to transform output format of nerd-stats.pig to RDF.
Considering using Apache Jena.

###Coding Period(June 17-Now)
Branch: https://github.com/caizhiwei/pignlproc/tree/wiki-link

June 17-18
* Fugure out the structure of LoadFunc and FileInputFormat.
* Implement a skeleton of WikilinkLoader and WikilinkInputFormat.

June 19-20

* The APIs provided by UMass may not works in hadoop since they only support iteration reading from local file. Try to read inside the wiki-link code and find a way to read in hadoop FS.
* Solve some compatibility between Scala code(provided by UMass) and java.

June 21

Implement a rougth version of LoadFunc and InputFormat for wiki-link Dataset.

June 24-27

Prepare for final exam this week. I will try to keep on progress using this weekend.

June 28

* Extract context in sentence format.
* Write testing code for WikiLinkInputFormat and WikiLinkLoader.

June 29

Simple processing code for wiki-link in pigLatin.

https://github.com/caizhiwei/pignlproc/blob/wiki-link/examples/indexing/wikilink.pig

idAndMentions contains two field (docId,mentions) and mentions is a dataBag containing tuples in three fields (anchorText,wikiUrl,context).

July 1-5
* Add position of mention
* Deal with redirect
* transform the URIs into DBpedia URIs format
* trying to find a way to normalize the intermediate data.

July 8-12
* try contact Sameer who maintain wiki-link dataset, and he finally distributed [the first part full dataset](http://iesl.cs.umass.edu/downloads/wiki-link/full-content/part1/) in my request. The size of first part is about 100G and total size is about 180G.
* look into the full dataset and see if there is a way to cut down the size and discuss with Sameer.
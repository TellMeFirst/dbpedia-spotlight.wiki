If you are going to develop with the DBpedia Spotlight team, it is important that you do the "everybody should do" tasks, and at least one of the "would be cool to have" tasks.

## Everybody should do 

### Documentation
The best warm up task is to polish the user documentation. Read it up, ask questions, add the answers to these questions to the documentation so that the next guy doesn't have to ask them. We are slowly moving our documentation from [the old wiki](http://wiki.dbpedia.org/spotlight) to the [new wiki on Github](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki). Please get the content from there, put in a new page here, save. Go back there, delete the old content and only leave a link to the new page here. Then polish the content here to contain what you looked for, didn't find and had to figure out by yourself. Fix typos (we type fast!), rephrase confusing sentences.

### Build from source
Download the latest code, build and try to run the software. Add to the documentation any error messages that you may find, or any information that we may have forgotten to add. Try first to run the server with files offered for download, instead of running the indexing process from scratch, because that can take a while.

### Learn Scala, Basic Functional and Solid OO Programming 
You will quickly fall in love with the elegance of Scala's functional programming combined with object-oriented programming. We don't need to be the most idiomatic Scala programmers, but you'll quickly notice that [some patterns just stick with you](http://www.codecommit.com/blog/scala/defining-scala-design-idioms). You should invest at least an hour a day during the "community bonding period" to learn Scala. See, for example, the [Scala School](http://twitter.github.com/scala_school/) by the Twitter folks. We learned the language while building DBpedia Spotlight, so you can do it too.

## Would be cool to have

Look for tasks in our [**issue tracker**](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/), assign yourself, if nobody already is, and start discussing/working on the issue.

Here are some additional ideas:
* Design some "powered by dbpedia spotlight" logos. Size suggestions: 80x20 ([example](http://assets.okfn.org/images/ok_buttons/ok_80x15_blue.png)), 200x80, 140x56, 100x40, and 70x28 ([example](http://www.python.org/community/logos/))
* Create/enhance step-by-step instructions to configure dev environment on [IntelliJ](Setting-up-IntelliJ-IDEA), [Eclipse](Setting-up-Eclipse), [TypeSafe Scala-IDE](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/109), or whatever is your favourite IDE.
* Run indexing for one or two entity types or categories (small data set).
* Run indexing for [another language besides English](Internationalization) (as long as you have working knowledge of that language)

Earn major props if you build test cases for ongoing issues, or others that you may find for yourself:
* https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/136
* https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/39

Other small tasks that we'd be very glad to receive as contributions:
- Code to read from [Google's 40M mentions corpus](http://googleresearch.blogspot.nl/2013/03/learning-from-big-data-40-million.html) and set up a Nutch job to crawl the corresponding pages. Run a test crawl of 100 pages (just need to cut one of the files to contain 100 URL entries along with mentions).
- Code to read from [Google's 40M mentions corpus](http://googleresearch.blogspot.nl/2013/03/learning-from-big-data-40-million.html) and a directory of HTML pages and produce occurrence TSV files such as the ones output by DBpedia Spotlight.

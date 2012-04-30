If you are going to develop with the DBpedia Spotlight team, it is important that you do the "everybody should do" tasks, and at least one of the "would be cool to have" tasks.

## Everybody should do 

### Documentation
The best warm up task is to polish the user documentation. Read it up, ask questions, add the answers to these questions to the documentation so that the next guy doesn't have to ask them. We are slowly moving our documentation from [the old wiki](http://wiki.dbpedia.org/spotlight) to the [new wiki on Github](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki). Please get the content from there, put in a new page here, save. Go back there, delete the old content and only leave a link to the new page here. Then polish the content here to contain what you looked for, didn't find and had to figure out by yourself. Fix typos (we type fast!), rephrase confusing sentences.

### Build from source
Download the latest code, build and try to run the software. Add to the documentation any error messages that you may find, or any information that we may have forgotten to add. Try first to run the server with files offered for download, instead of running the indexing process from scratch, because that can take a while.

### Learn Scala, Basic Functional and Solid OO Programming 
You will quickly fall in love with the elegance of Scala's functional programming combined with object-oriented programming. We don't need to be the most idiomatic Scala programmers, but you'll quickly notice that [some patterns just stick with you](http://www.codecommit.com/blog/scala/defining-scala-design-idioms). You should invest at least an hour a day during the "community bonding period" to learn Scala. See, for example, the [Scala School](http://twitter.github.com/scala_school/) by the Twitter folks. We learned the language while building DBpedia Spotlight, so you can do it too.

## Would be cool to have

Look for tasks in our [bugtracker](https://sourceforge.net/tracker/?group_id=399595&atid=1657035).

As of April 2012, here are some ideas:
* Design some "powered by dbpedia spotlight" logos. Size suggestions: 80x20 ([example](http://assets.okfn.org/images/ok_buttons/ok_80x15_blue.png)), 200x80, 140x56, 100x40, and 70x28 ([example](http://www.python.org/community/logos/))
* Create/enhance step-by-step instructions to configure dev environment on [IntelliJ](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Setting-up-IntelliJ-IDEA), [Eclipse](Setting-up-Eclipse), or whatever is your favorite IDE.
* Package Server to run from command line without parameters by taking [config file from jar](https://sourceforge.net/tracker/?func=detail&aid=3508751&group_id=399595&atid=1657035)
* Create new data splitters for indexing: [Test/Train](https://sourceforge.net/tracker/?func=detail&aid=3520352&group_id=399595&atid=1657035), [By Type](https://sourceforge.net/tracker/?func=detail&aid=3520353&group_id=399595&atid=1657035), [By Category](https://sourceforge.net/tracker/?func=detail&aid=3520354&group_id=399595&atid=1657035).
* Run indexing for one or two entity types or categories (small data set).
* Run indexing for another language besides English (as long as you have working knowledge of that language)
* Port to latest Maven, remove warnings
* Based on existing /annotate and /candidates endpoints, create also a /spot endpoint
* Enable a public [Maven repository at Sonatype](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide) (free for open source projects)
* Setup the [Maven Release Plugin](http://maven.apache.org/plugins/maven-release-plugin/)
  * [release:prepare](http://maven.apache.org/plugins/maven-release-plugin/examples/prepare-release.html)
  * and maybe [release:perform](http://maven.apache.org/plugins/maven-release-plugin/examples/perform-release.html) (we have to think together if this one is useful)
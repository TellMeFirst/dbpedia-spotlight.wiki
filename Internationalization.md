Initial guidelines were provided on [Semantic Web Answers](http://answers.semanticweb.com/questions/4075/dbpedia-spotlight-in-other-languages). We will expand them here as we go. For more details on how to run each step of DBpedia Spotlight's data generation, see the [[Data Generation Manual]] and the latest version of [index.sh](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/bin/index.sh)

Finally, if you plan to change the source code, please consider sending us a pull request so that you can be acknowledged as awesome contributor! It will also help other people trying to do the same, and give them the chance to find things that you haven't found yet.

## List of language-dependent classes

  * org.dbpedia.spotlight.spot.opennlp.* - use POS tagging, chunking, NER, etc.
  * org.dbpedia.spotlight.tagging.* - perform POS tagging
  * org.dbpedia.spotlight.spot.cooccurrence.* - rely on training on a large corpus (we currently only did for EN)
  * org.dbpedia.spotlight.spot.AtLeastOneNounSelector - uses Part-of-Speech (POS) tagging
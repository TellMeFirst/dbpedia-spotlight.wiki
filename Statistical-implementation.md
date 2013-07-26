Our latest implementation is based on statistical methods and is available in a number of languages. Data collection can be performed on a Hadoop cluster using our version of [PigNLProc](https://github.com/dbpedia-spotlight/pignlproc). More details on the indexing process of this implementation can be found [here](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Internationalization-%28DB-backed-core%29) and a fully automated indexing tool can be found [here](https://github.com/dbpedia-spotlight/model-quickstarter). 

### Open issues and questions

There are still several open issues with this implementation, see the open issues listed in our [Issue tracker](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues?direction=desc&labels=Statistical+backend&sort=created&state=open).

**Q:** Can the memory footprint be reduced? **A:** The memory footprint of this implementation is mainly due to context words, there are three ways to reduce it: 1. use disk-based context instead of memory-based context lookup (see Issue [#187](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/187)) 2. do not consider context (en_small.tar.gz) 3. Prune context data (see Issue [#167](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/167)).

**Q:** I want to pass a parameter to show more or fewer entities depending on their score. **A:** See Issue [#188](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues/188)


### Downloads

[Download page](http://spotlight.sztaki.hu/downloads/)

You can also use Spotlight out of the box on a Linux machine by following [this guide](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Debian-Package-Installation:-How-To).

For the memory requirements of the models, see our [paper](http://jodaiber.de/doc/entity.pdf). As the English model is fairly big, `en_small.tar.gz` is a low-memory alternative for the English model that does not consider context words and hence will provide lower accuracy.

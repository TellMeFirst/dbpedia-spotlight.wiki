##About
Name: Wei Wang

Github Link:[github](https://github.com/forrestgithub/dbpedia-spotlight)

Blog Link: [blog](http://cswangwei.blogspot.sg/)

Proposal Link: [gsoc](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/wangwei/1)

###Project Short Description
In this project, I am going to implement the entity-topic model[1] for entity linking. This model combines entity mention's context consistency and document's topic coherence. Specifically, it models the generation of a document by sampling its words and mentions from a probabilistic model. For example, to generate an entity mention of a document, we firstly sample a topic for this entity from the document's topic distribution. Then, we sample an entity from the topic's entity distribution. Finally, we sample a mention from the entity's mention distribution. Both learning and inference of this model are conducted through Gibbs sampling. 

[1]Xianpei Han, Le Sun: An Entity-Topic Model for Entity Linking. EMNLP-CoNLL 2012: 105-115

##Progress

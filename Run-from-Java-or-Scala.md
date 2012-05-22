
This is how to use DBpedia Spotlight from your code.

## Running a local installation

### From Scala

You can use our factory that builds objects for you based on the configuration file.
```
val text = new Text("Observations with NASA's Chandra X-ray Observatory have provided the first X-ray evidence of a supernova shock wave breaking through a cocoon of gas")
val configuration = new SpotlightConfiguration("conf/server.properties")
val factory = new SpotlightFactory(configuration)
val disambiguator = new ParagraphDisambiguatorJ(new TwoStepDisambiguator(factory.candidateSearcher, factory.contextSearcher))
val spotter = factory.spotter()
val annotator = new DefaultParagraphAnnotator(spotter, disambiguator);
println(annotator.annotate(text))
```

## Calling our Web Service

### From Java

See: [DBpediaSpotlightClient](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/eval/src/main/java/org/dbpedia/spotlight/evaluation/external/DBpediaSpotlightClient.java)
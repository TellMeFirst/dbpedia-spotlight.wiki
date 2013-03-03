SpotXml is how we call the XML format generated as output by /candidates and parsed as input by [SpotXmlParser](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/core/src/main/scala/org/dbpedia/spotlight/spot/SpotXmlParser.scala).

```xml

<annotation text="John Smith represents the intersection between research and innovation from the business world and us.">
<surfaceForm name="John Smith" offset="0" nerType="http://dbpedia.org/ontology/Person"/>
</annotation>

```

If you want to run Phrase Spotting on your own, and send over your spots for us to disambiguate, you can encode them in this XML format and use the parameter ```&spotter=SpotXmlParser``` when sending the input to us.

TODO: Expand this entry.


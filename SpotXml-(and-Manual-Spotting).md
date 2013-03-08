SpotXml is how we call the XML format generated as output by /candidates and parsed as input by [SpotXmlParser](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/core/src/main/scala/org/dbpedia/spotlight/spot/SpotXmlParser.scala).

```xml

<annotation text="John Smith represents the intersection between research and innovation from the business world and us.">
<surfaceForm name="John Smith" offset="0" nerType="http://dbpedia.org/ontology/Person"/>
</annotation>

```

**Manual Spotting**

***

If you want to run Phrase Spotting on your own, and send over your spots for us to disambiguate, you can encode them in this XML format and use the parameter ```&spotter=SpotXmlParser``` when sending the input to us.

For example in ths text "President Obama on Monday will call for a new minimum tax rate for individuals making more than $1 million a year to ensure that they pay at least the same percentage of their earnings as other taxpayers, according to administration officials.", you want only the word Monday to be disambiguated, your API access should look like:

```xml

http://spotlight.dbpedia.org/rest/annotate?spotter=SpotXmlParser&text=<annotation text="President Obama on Monday will call for a new minimum tax rate for individuals making more than $1 million a year to ensure that they pay at least the same percentage of their earnings as other taxpayers, according to administration officials."> <surfaceForm name="Monday" offset="19"/> </annotation>

```

TODO: Expand this entry.

We call **Spotting** or **Phrase Recognition** the task of selecting, from some textual document given as input, phrases that should be annotated by the system. This is closely related to Keyphrase Extraction and Named Entity Recognition, for instance. In Keyphrase Extraction, the system tries to guess the "important" phrases, according to some definition of importance. Meanwhile, in Named Entity Recognition, the system focuses on specific entity types (commonly Person, Location and Organization), and the notion of importance is usually irrelevant. We describe some of these and several other strategies for phrase recognition below.

## Summary

Endpoint:
* http://spotlight.dbpedia.org/rest/spot

Example GET URL:

[http://spotlight.dbpedia.org/rest/spot?text=Brazilian%20oil%20giant...](http://spotlight.dbpedia.org/rest/spot?text=Brazilian%20oil%20giant%20Petrobras%20and%20U.S.%20oilfield%20service%20company%20Halliburton%20have%20signed%20a%20technological%20cooperation%20agreement,%20Petrobras%20announced%20Monday.%20The%20two%20companies%20agreed%20on%20three%20projects:%20studies%20on%20contamination%20of%20fluids%20in%20oil%20wells,%20laboratory%20simulation%20of%20well%20production,%20and%20research%20on%20solidification%20of%20salt%20and%20carbon%20dioxide%20formations,%20said%20Petrobras.%20Twelve%20other%20projects%20are%20still%20under%20negotiation.)

Example with cURL:

```
curl -G -H "Accept: text/xml" "http://spotlight.dbpedia.org/rest/spot" \
--data-urlencode "text=Brazilian oil giant Petrobras and U.S. oilfield service company Halliburton have signed a technological cooperation agreement, Petrobras announced Monday. The two companies agreed on three projects: studies on contamination of fluids in oil wells, laboratory simulation of well production, and research on solidification of salt and carbon dioxide formations, said Petrobras. Twelve other projects are still under negotiation."

```

Example output:
```
<annotation text="Brazilian oil giant Petrobras and U.S. oilfield service company Halliburton have signed a technological cooperation agreement, Petrobras announced Monday. The two companies agreed on three projects: studies on contamination of fluids in oil wells, laboratory simulation of well production, and research on solidification of salt and carbon dioxide formations, said Petrobras. Twelve other projects are still under negotiation.">
<surfaceForm name="oil" offset="10"/>
<surfaceForm name="company" offset="56"/>
<surfaceForm name="Halliburton" offset="64"/>
<surfaceForm name="oil" offset="237"/>
<surfaceForm name="other" offset="383"/>
</annotation>
```

## Parameters

You can change the strategy using for spotting by changing the value of the ```&spotter=``` parameter passed to our web service. Supported spotters:
* ```Default```, picks the first spotter informed in the configuration file
* ```LingPipeSpotter```, uses a dictionary of known names to spot
* ```AtLeastOneNounSelector```, uses the dictionary and removes spots that do not contain a noun
* ```CoOccurrenceBasedSelector```, uses the dictionary and removes spots that "look like" a non-entity (as trained by feature co-occurrence statistics)
* ```NESpotter```, uses the OpenNLP default models for Named Entity Recognition (NER)
* ```KeyphraseSpotter```, uses the Kea default models for Keyphrase Extraction
* ```WikiMarkupSpotter```, assumes that another tool has performed spotting and encoded the spots as WikiMarkup
* ```SpotXmlParser```, assumes that another tool has performed spotting and encoded the spots as [[SpotXml]].

See: [org.dbpedia.spotlight.model.SpotterConfiguration.SpotterPolicy](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/core/src/main/java/org/dbpedia/spotlight/model/SpotterConfiguration.java)

If no value is specified in the ```&spotter=``` parameter, the first spotter in the list of loaded spotters in the configuration file is used. For instance, if server.properties contains this line:

    org.dbpedia.spotlight.spot.spotters = LingPipeSpotter,WikiMarkupSpotter,NESpotter

...then requests made with no &spotter parameter will use LingPipeSpotter as default.

Output types:
* text/xml
* application/json

## Custom Spotting

If you want to run Phrase Recognition on your own, and send over your spots for us to disambiguate, you can encode them in [SpotXml] and use the parameter ```&spotter=SpotXmlParser``` when sending the input to us.

For example, consider the text below:   
> President Obama on Monday will call for a new minimum tax rate for individuals making more than  million a year to ensure that they pay at least the same percentage of their earnings as other taxpayers, according to administration officials.

If you want only the word Monday to be disambiguated, you can send the following request:

```xml

http://spotlight.dbpedia.org/rest/annotate?spotter=SpotXmlParser&text=<annotation text="President Obama on Monday will call for a new minimum tax rate for individuals making more than $1 million a year to ensure that they pay at least the same percentage of their earnings as other taxpayers, according to administration officials."> <surfaceForm name="Monday" offset="19"/> </annotation>

```

## Citation

The publication below describes and evaluates some of the phrase recognition implementations in DBpedia Spotlight:

```bibtex
@InProceedings{MENDES12.545,
  author = {Pablo N. Mendes and Joachim Daiber and Rohana Rajapakse and Felix Sasaki and Christian Bizer},
  title = {Evaluating the Impact of Phrase Recognition on Concept Tagging},
  booktitle = {Proceedings of the Eight International Conference on Language Resources and Evaluation (LREC'12)},
  year = {2012},
  month = {may},
  date = {23-25},
  address = {Istanbul, Turkey},
  editor = {Nicoletta Calzolari (Conference Chair) and Khalid Choukri and Thierry Declerck and Mehmet Uğur Doğan and Bente Maegaard and Joseph Mariani and Jan Odijk and Stelios Piperidis},
  publisher = {European Language Resources Association (ELRA)},
  isbn = {978-2-9517408-7-7},
  language = {english}
 }
```
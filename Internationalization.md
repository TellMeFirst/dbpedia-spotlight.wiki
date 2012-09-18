Author: Sandro Coelho(sandro.coelho@ice.ufjf.br)

##1. Getting Files

Before start building indexes and Spotters training operations, you need to get the following files for your target language.

1 - Latest DBpedia files, listed below.

    - labels_XX.nt.bz2;
    - redirects_XX.nt.bz2;
    - disambiguations_XX.nt.bz2;
    - instance_types_XX.nt.bz2.

Replace XX to your i18n language code. For English, EN. E.g labels_en.nt.bz2. For Portuguese ,PT etc).
Link: http://downloads.dbpedia.org/

2 - Latest Wikipedia dump (XXwiki-latest-pages-articles.xml.bz2 file).
Link: http://en.wikipedia.org/wiki/Wikipedia:Database_download

3 - A dictionary (already built) for LingPipe Spotter. This file will be replaced to a new one generated in your language.
Link: http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control/data/usr/share/dbpedia-spotlight/spotter.dict

4 - A small index already built that will also be replaced too
Link: http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control
/data/usr/share/dbpedia-spotlight/index.tgz

5 -  A Hidden Markov Model file available at the follow link.
Link: http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control/data/usr/share/dbpedia-spotlight/pos-en-general-brown.HiddenMarkovModel

6 - CoOccurrenceBasedSelector files
Link: http://spotlight.dbpedia.org/download/release-0.5/spot_selector.tgz

7 - Apache OpenNLP models

    - xx-chunker.bin;
    - xx-ner-location.bin;
    - xx-ner-organization.bin;
    - xx-ner-person.bin;
    - xx-ner-pos-maxent.bin;
    - xx-sent.bin;
    - xx-token.bin;

Important note: not all files above will be available in your language (How to build procedures are not covered in this tutorial).
At first, you can download equivalent files generated in English and rename to your language code. E.g.: es-token.bin is not available. Please download the en-token.bin and rename it to es-token.bin.
Link: http://opennlp.sourceforge.net/models-1.5/

8 - Finally, get a stopword file (stopwords.txt). At the link you have good examples that you can use. The file should contain one word per line.

 Link:http://svn.tartarus.org/snowball/trunk/website/algorithms/

**Note:** below folders are suggestions. You can customize according to your operation system and personal preferences. As an example, let’s building  an index and training LingPipeSpotter in Spanish using Linux
after getting all files, create a folder named as /usr/local/spotlight/dbpedia_data and subfolders /usr/local/spotlight/dbpedia_data/es, /usr/local/spotlight/dbpedia_data/es/data, /usr/local/spotlight/dbpedia_data/es/data/opennlp,  /usr/local/spotlight/dbpedia_data/es/data/opennlp/spanish and /usr/local/spotlight/dbpedia_data/es/data/output in /usr/local/spotlight/. 

mkdir /usr/local/spotlight/dbpedia_data

mkdir /usr/local/spotlight/dbpedia_data/es   

mkdir /usr/local/spotlight/dbpedia_data/es/data

mkdir /usr/local/spotlight/dbpedia_data/es/data/opennlp

mkdir /usr/local/spotlight/dbpedia_data/es/data/opennlp/spanish 

mkdir /usr/local/spotlight/dbpedia_data/es/data/output

Make a copy of the following files in the folder /usr/local/spotlight/dbpedia_data/es/data:
- eswiki-latest-pages-articles.xml;
- pos-en-general-brown.HiddenMarkovModel;
- spotter.dict
- stopwords.es.list

Create a new file called blackListedUriPattens.es.list to put instructions (a pattern) that will guide DBPedia Spotlight to remove undesired pages and articles (E.g. Disambiguation pages). In Spanish the line would look like this:

.+(desambiguación)$

Create a folder to store DBPedia files (labels_XX.nt.bz2, redirects_XX.nt.bz2, disambiguations_XX.nt.bz2, instance_types_XX.nt.bz2). I suggest you put this new folder in /usr/local/spotlight/dbpedia_data/es and named as with a DBPedia version.

E.g:  /usr/local/spotlight/dbpedia_data/es/data/3.8

Unpack the files index.tgz and spot_selectior.tgz inside the folder /usr/local/spotlight/dbpedia_data/es/data.

Make a copy of the downloaded files (list below) from http://opennlp.sourceforge.net/models-1.5/. to the folder /usr/local/spotlight/dbpedia_data/es/data/opennlp/spanish. These files need to be available in two formats (bin and zip). To create the zip files, just copy the bin files and rename it.

After the above steps, your folder/files structure should be similar to that shown below:
 <p align="center">
![dbpedia folder](http://dl.dropbox.com/u/99877231/dbpedia/dbpdia_folder.png)
</p>
Get the <a href="https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/conf/indexing.properties" target="_blank"> indexing.properties file </a> from DBPedia Spotlight CONF folder and set the properties to your target language, files/folders structure. <a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/indexing.es.properties" target="_blank">Here </a> you have an example of how would this file to Spanish language and folder/files structure.
The file was saved with the name indexing.es.properties in /usr/local/spotlight/dbpedia_data/es folder.

##2. Lucene's Analyzers
According Lucene in Action book<a href="http://www.amazon.com/Lucene-Action-Second-Edition-Covers/dp/1933988177/ref=sr_1_1?ie=UTF8&qid=1347968964&sr=8-1&keywords=Lucene+in+Action%2C+Second+Edition">[1]</a>
:  "Analysis, in Lucene, is the process of converting field text into its most fundamental indexed representation, terms. These terms are used to determine what documents match a query during searching. For example, if you indexed this sentence in a field the terms might start with for and example, and so on, as separate terms in sequence. An analyzer is an encapsulation of the analysis process. An analyzer tokenizes text by performing any number of operations on it, which could include extracting words, discarding punctuation, removing accents from characters, lowercasing (also called normalizing), removing common words, reducing words to a root form (stemming), or changing words into the basic form (lemmatization). This process is also called tokenization, and the chunks of text pulled from a stream of text are called tokens. Tokens, combined with their associated field name, are terms"

DBPedia Spotlight is using Lucene's Analyzers to support index building and search operations. Therefore you need choose an appropriate analyzer and set it on org.dbpedia.spotlight.lucene.analyzer property in indexing and server files. The following table below will help you on this task
<p align="center">

<table>
<caption>Lucene's Analyzers</caption>

<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ar/ArabicAnalyzer.html"  target="_blank">org.apache.lucene.analysis.ar.ArabicAnalyzer</a></td> <td><a href="http://en.wikipedia.org/wiki/Arabic_language" target="_blank">Arabic</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/hy/ArmenianAnalyzer.html" target="_blank">org.apache.lucene.analysis.hy.ArmenianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Armenian_language" target="_blank">Armenian </a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/eu/BasqueAnalyzer.html" target="_blank">org.apache.lucene.analysis.eu.BasqueAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Basque_language" target="_blank">Basque</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/br/BrazilianAnalyzer.html" target="_blank">org.apache.lucene.analysis.br.BrazilianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Brazilian_Portuguese" target="_blank">Brazilian Portuguese</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/bg/BulgarianAnalyzer.html" target="_blank">org.apache.lucene.analysis.bg.BulgarianAnalyzer</a></td><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/bg/BulgarianAnalyzer.html" target="_blank">Bulgarian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ca/CatalanAnalyzer.html" target="_blank">org.apache.lucene.analysis.ca.CatalanAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Catalan_language" target="_blank">Catalan</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/cjk/CJKAnalyzer.html" target="_blank">org.apache.lucene.analysis.cjk.CJKAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Chinese_language" target="_blank">Chinese</a>, <a href="http://en.wikipedia.org/wiki/Japanese_language" target="_blank">Japanese</a> and <a href="http://en.wikipedia.org/wiki/Korean_language" target="_blank">Korean. </a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/standard/ClassicAnalyzer.html" target="_blank">org.apache.lucene.analysis.standard.ClassicAnalyzer</a></td><td> ClassicAnalyzer is same as StandardAnalyzer</td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/da/DanishAnalyzer.html" target="_blank">org.apache.lucene.analysis.da.DanishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Danish_language" target="_blank">Danish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/en/EnglishAnalyzer.html" target="_blank">org.apache.lucene.analysis.en.EnglishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/English_language" target="_blank">English</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/fi/FinnishAnalyzer.html" target="_blank">org.apache.lucene.analysis.fi.FinnishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Finnish_language" target="_blank">Finnish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/fr/FrenchAnalyzer.html" target="_blank">org.apache.lucene.analysis.fr.FrenchAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/French_language" target="_blank">French</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/gl/GalicianAnalyzer.html" target="_blank">org.apache.lucene.analysis.gl.GalicianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Galician_language" target="_blank">Galician</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/de/GermanAnalyzer.html" target="_blank">org.apache.lucene.analysis.de.GermanAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/German_language" target="_blank">German</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/el/GreekAnalyzer.html" target="_blank">org.apache.lucene.analysis.el.GreekAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Greek_language" target="_blank">Greek</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/hi/HindiAnalyzer.html" target="_blank">org.apache.lucene.analysis.hi.HindiAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Hindi_language" target="_blank">Hindi</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/hu/HungarianAnalyzer.html" target="_blank">org.apache.lucene.analysis.hu.HungarianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Hungarian_language" target="_blank">Hungarian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/id/IndonesianAnalyzer.html" target="_blank">org.apache.lucene.analysis.id.IndonesianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Indonesian_language" target="_blank">Indonesian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ga/IrishAnalyzer.html" target="_blank">org.apache.lucene.analysis.ga.IrishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Irish_language" target="_blank">Irish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ja/JapaneseAnalyzer.html" target="_blank">org.apache.lucene.analysis.ja.JapaneseAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Japanese_language" target="_blank">Japanese</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/lv/LatvianAnalyzer.html" target="_blank">org.apache.lucene.analysis.lv.LatvianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Latvian_language" target="_blank">Latvian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/no/NorwegianAnalyzer.html" target="_blank">org.apache.lucene.analysis.no.NorwegianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Norwegian_language" target="_blank">Norwegian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/fa/PersianAnalyzer.html" target="_blank">org.apache.lucene.analysis.fa.PersianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Persian_language" target="_blank">Persian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/pl/PolishAnalyzer.html" target="_blank">org.apache.lucene.analysis.pl.PolishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Polish_language" target="_blank">Polish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/pt/PortugueseAnalyzer.html" target="_blank">org.apache.lucene.analysis.pt.PortugueseAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Portuguese_language" target="_blank">Portuguese</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ro/RomanianAnalyzer.html" target="_blank">org.apache.lucene.analysis.ro.RomanianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Romanian_language" target="_blank">Romanian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/ru/RussianAnalyzer.html" target="_blank">org.apache.lucene.analysis.ru.RussianAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Russian_language" target="_blank">Russian</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/es/SpanishAnalyzer.html" target="_blank">org.apache.lucene.analysis.es.SpanishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Spanish_language" target="_blank">Spanish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/standard/StandardAnalyzer.html" target="_blank">org.apache.lucene.analysis.standard.StandardAnalyzer</a></td><td><a href="" target="_blank">-</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/StopAnalyzer.html" target="_blank">org.apache.lucene.analysis.StopAnalyzer</a></td><td><a href="" target="_blank">-</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/sv/SwedishAnalyzer.html" target="_blank">org.apache.lucene.analysis.sv.SwedishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Swedish_language" target="_blank">Swedish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/tr/TurkishAnalyzer.html" target="_blank">org.apache.lucene.analysis.tr.TurkishAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Turkish_language" target="_blank">Turkish</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/th/ThaiAnalyzer.html" target="_blank">org.apache.lucene.analysis.th.ThaiAnalyzer</a></td><td><a href="http://en.wikipedia.org/wiki/Thai_language" target="_blank">Thai</a></td></tr>
<tr><td><a href="http://lucene.apache.org/core/3_6_0/api/all/org/apache/lucene/analysis/standard/UAX29URLEmailAnalyzer.html" target="_blank">org.apache.lucene.analysis.standard.UAX29URLEmailAnalyzer</a></td><td>A standard analyzer that recognizes URLs and emails</td></tr>
</table>

</p>
## 3. Building indexes

We are ready to run the script available at https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/bin/index.sh, reproduced  <a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/example_index.sh">here</a>(with some modifications).


## 4. Training the Spotters

##4.1 – LingPipe

Before use a spotter, you need training it. Please, run the follow command to training your LingPipe spotter:

`mvn scala:run -DmainClass= org.dbpedia.spotlight.spot.lingpipe.IndexLingPipeSpotter  "-DaddArgs=$INDEX_CONFIG_FILE"`

At the end, you have a new surfaceForms.tsv.SpotterDictionary file stored in output folder(/usr/local/spotlight/dbpedia_data/es/data/output). Make a copy to /usr/local/spotlight/dbpedia_data/es/data/spotter.dict, replacing the spotter.dict file.


## 5. Configuring the server


After executing all tasks above, it is possible run[1] the Server to checking the results. At this point the last task is configure <a href="https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/conf/server.properties">server.properties</a> available in CONF folder on DBPedia Spotlight. 

<a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/server.es.properties">Here </a> you have an example for the current folders/files structure and language (Spanish).

This file was saved as server.es.properties at /usr/local/spotlight/dbpedia_data/es


[1] - `mvn scala:run -DmainClass= org.dbpedia.spotlight.web.rest.Server "-DaddArgs=/usr/local/spotlight/dbpedia_data/es/server.es.properties"`


## 6. Further Information

Please feel free to subscribe and e-mail [dpb-spotlight-users](https://lists.sourceforge.net/lists/admindb/dbp-spotlight-users) (cc. Sandro) if you have found errors or need more information.

***

**Finally, if you plan to change the source code, please consider sending us a pull request so that you can be acknowledged as awesome contributor! It will also help other people trying to do the same, and give them the chance to find things that you haven't found yet.**
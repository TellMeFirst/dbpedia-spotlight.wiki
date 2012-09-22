Authors: 
* Sandro Coelho ([@sandroacoelho](https://github.com/sandroacoelho))
* Pablo Mendes ([@pablomendes](https://github.com/pablomendes))

**TODO**: Move files from dropbox to github

## Summary

You only need to add your language-specific config to download.sh and indexing.properties, close your eyes, execute the commands and hope for the best.

In one shot:
```
git clone https://github.com/dbpedia-spotlight/dbpedia-spotlight.git
cd dbpedia-spotlight/
mvn install
cd bin/
./download.sh
./index.sh
```

The script [download.sh](https://raw.github.com/dbpedia-spotlight/dbpedia-spotlight/master/bin/download.sh) will download all necessary files. By default all files will be downloaded to `/usr/local/spotlight`. The default language is Portuguese. You should edit your copy of download.sh for your language and chosen destination. Edit at least:

    export lang_i18n=ca
    export language=catalan

The script [index.sh](https://raw.github.com/dbpedia-spotlight/dbpedia-spotlight/master/bin/index.sh) again assumes Portuguese and `/usr/local/spotlight` and conducts the indexing process automatically in one shot. Make sure to edit `conf/indexing.properties` for your language and chosen destination. All properties MUST be consistently pointing to the same language:

    # Language-specific config
    # --------------
    org.dbpedia.spotlight.language = Catalan
    org.dbpedia.spotlight.lucene.analyzer = org.apache.lucene.analysis.ca.CatalanAnalyzer
    ...
    # Internationalization (i18n) support -- work in progress
    org.dbpedia.spotlight.default_namespace = http://ca.dbpedia.org/resource/
    # Stop word list
    org.dbpedia.spotlight.data.stopWords.catalan = /var/local/spotlight/dbpedia_data/stopwords.ca.list
    ...
    # URI patterns that should not be indexed. e.g. List_of_*
    org.dbpedia.spotlight.data.badURIs.catalan = /var/local/spotlight/dbpedia_data/blacklistedURIPatterns.ca.list

In the remainder of this guide we will describe the process step-by-step.

##1. Obtaining Data

Before start building indexes and Spotters training operations, you need to get the following files for your target language. 

0 - Let's use the variable ```$lang``` to represent your i18n language code -- e.g. "en" for English, "pt" for Portuguese, etc.

Example command line:
```
export lang=en
```

1 - Get latest DBpedia files containing labels, redirects, disambiguations and instance_types from http://downloads.dbpedia.org/

```
wget http://downloads.dbpedia.org/3.8/$lang/labels_$lang.nt.bz2;
wget http://downloads.dbpedia.org/3.8/$lang/redirects_$lang.nt.bz2;
wget http://downloads.dbpedia.org/3.8/$lang/disambiguations_$lang.nt.bz2;
wget http://downloads.dbpedia.org/3.8/$lang/instance_types_$lang.nt.bz2.
```

2 - Get the latest Wikipedia dump (XXwiki-latest-pages-articles.xml.bz2 file).
Link: http://en.wikipedia.org/wiki/Wikipedia:Database_download

```
wget "http://dumps.wikimedia.org/"$lang"wiki/latest/"$lang"wiki-latest-pages-articles.xml.bz2"
```

3 - A dictionary (already built) for LingPipe Spotter. This file will later be replaced by a new one generated in your language.

```
wget http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control/data/usr/share/dbpedia-spotlight/spotter.dict
```

4 - A small index (also already built) that will also later be replaced.

```
wget http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control
/data/usr/share/dbpedia-spotlight/index.tgz
```

5 - A Hidden Markov Model file used for POS tagging.

```
wget http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5/dist/src/deb/control/data/usr/share/dbpedia-spotlight/pos-en-general-brown.HiddenMarkovModel
```

6 - Models for enabling the CoOccurrenceBasedSelector (in English) -- can be skipped if you remove CoOccurrenceBasedSelector from your config file
Link: http://spotlight.dbpedia.org/download/release-0.5/spot_selector.tgz

7 - Apache OpenNLP models for tokenization, sentence splitting, noun phrase chunking and named entity recognition from http://opennlp.sourceforge.net/models-1.5

```

wget http://opennlp.sourceforge.net/models-1.5/$lang-chunker.bin;
wget http://opennlp.sourceforge.net/models-1.5/$lang-ner-location.bin
wget http://opennlp.sourceforge.net/models-1.5/$lang-ner-organization.bin;
wget http://opennlp.sourceforge.net/models-1.5/$lang-ner-person.bin;
wget http://opennlp.sourceforge.net/models-1.5/$lang-ner-pos-maxent.bin;
wget http://opennlp.sourceforge.net/models-1.5/$lang-sent.bin;
wget http://opennlp.sourceforge.net/models-1.5/$lang-token.bin;
```

**Important note**: not all files above will be available in your language. We do not cover in this tutorial how to build OpenNLP models for your language. You will need to consult their manuals for that.

At first, you can download equivalent files generated in English and rename to your language code. E.g.: es-token.bin is not available. Please download the en-token.bin and rename it to es-token.bin.
Link: http://opennlp.sourceforge.net/models-1.5/

8 - Finally, get a stopword file (stopwords.txt). The file should contain one word per line.

You can use the files available from the Snowball project as starting points:
http://svn.tartarus.org/snowball/trunk/website/algorithms/

##2. Configuring Language-specific Tokenization

According [Lucene in Action](http://www.amazon.com/Lucene-Action-Second-Edition-Covers/dp/1933988177/ref=sr_1_1?ie=UTF8&qid=1347968964&sr=8-1&keywords=Lucene+in+Action%2C+Second+Edition) book:
> Analysis, in Lucene, is the process of converting field text into its most fundamental indexed representation, terms. These terms are used to determine what documents match a query during searching. For example, if you indexed this sentence in a field the terms might start with for and example, and so on, as separate terms in sequence. An analyzer is an encapsulation of the analysis process. An analyzer tokenizes text by performing any number of operations on it, which could include extracting words, discarding punctuation, removing accents from characters, lowercasing (also called normalizing), removing common words, reducing words to a root form (stemming), or changing words into the basic form (lemmatization). This process is also called tokenization, and the chunks of text pulled from a stream of text are called tokens. Tokens, combined with their associated field name, are terms

DBpedia Spotlight is using Lucene's Analyzers to support index building and search operations. Therefore you need choose an appropriate analyzer and set it on `org.dbpedia.spotlight.lucene.analyzer` property in indexing and server files. The table below lists the available analyzers as of version 3.6.0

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

**TODO**: incorporate modifications as needed to the copy in github

### Training the Spotters

Before using a spotter, you need to train it. For the LingPipeSpotter, it is just a matter of building a spotter dictionary. For that, you can run:

`mvn scala:run -DmainClass=org.dbpedia.spotlight.spot.lingpipe.IndexLingPipeSpotter  "-DaddArgs=$INDEX_CONFIG_FILE"`

It will read the file `output/surfaceForms.tsv` (or whatever TSV file specified in the `org.dbpedia.spotlight.data.surfaceForms` parameter) and produce a dictionary (called `output/surfaceForms.tsv.spotterDictionary`). Make a copy to `/usr/local/spotlight/dbpedia_data/es/data/spotter.dict`, replacing the spotter.dict file.

## 4. Configuring the server

After executing all tasks above, it is possible run [1] the Server for checking the results. At this point the last task is to configure <a href="https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/conf/server.properties">server.properties</a> available in the `conf` folder of DBpedia Spotlight's distribution. 

<a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/server.es.properties">Here</a> you have an example for the current folders/files structure and language (Spanish).

This file was saved as server.es.properties at /usr/local/spotlight/dbpedia_data/es

[1] - `mvn scala:run -DmainClass=org.dbpedia.spotlight.web.rest.Server "-DaddArgs=/usr/local/spotlight/dbpedia_data/es/server.es.properties"`

## 5. An Example with Spanish

**Note:** the folder organization below is only a suggestion. You can customize according to your operation system and personal preferences. As an example, let's run indexing in Spanish using Linux.

After getting all files, create a folder named as /usr/local/spotlight/dbpedia_data and subfolders /usr/local/spotlight/dbpedia_data/es, /usr/local/spotlight/dbpedia_data/es/data, /usr/local/spotlight/dbpedia_data/es/data/opennlp,  /usr/local/spotlight/dbpedia_data/es/data/opennlp/spanish and /usr/local/spotlight/dbpedia_data/es/data/output in /usr/local/spotlight/. 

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

Create a new file called blackListedUriPattens.es.list to put instructions (one regex pattern per line) that will guide DBpedia Spotlight to remove pages and articles that should not be considered valid resources for annotation (e.g. Disambiguation pages). In Spanish the line would look like this:

    .+(desambiguación)$

Create a folder to store DBpedia files (labels_XX.nt.bz2, redirects_XX.nt.bz2, disambiguations_XX.nt.bz2, instance_types_XX.nt.bz2). I suggest you put this new folder in /usr/local/spotlight/dbpedia_data/es and named as with a DBpedia version.

E.g:  /usr/local/spotlight/dbpedia_data/es/data/3.8

Unpack the files index.tgz and spot_selector.tgz inside the folder /usr/local/spotlight/dbpedia_data/es/data.

Make a copy of the downloaded files (list below) from http://opennlp.sourceforge.net/models-1.5/. to the folder /usr/local/spotlight/dbpedia_data/es/data/opennlp/spanish.

After the above steps, your folder/files structure should be similar to that shown below:
 <p align="center">
![dbpedia folder](http://dl.dropbox.com/u/99877231/dbpedia/dbpdia_folder.png)
</p>

**TODO**: Upload this image to GitHub.

Get the <a href="https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/conf/indexing.properties" target="_blank"> indexing.properties file </a> from DBpedia Spotlight `conf` folder and set the properties to your target language, files/folders structure. <a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/indexing.es.properties" target="_blank">Here</a> you have an example of how would this file to Spanish language and folder/files structure.
The file was saved with the name indexing.es.properties in /usr/local/spotlight/dbpedia_data/es folder.

### Inspecting output files

When you run index.sh, several files will be produced in the output directory.

#### TSV files

    $ ll /var/local/spotlight/dbpedia_data/data/output/
    -rw-r--r-- 1 conceptURIs.list
    -rw-r--r-- 1 conceptURIs.list.NOT
    -rw-r--r-- 1 occs.tsv
    -rw-r--r-- 1 redirects_tc.tsv
    -rw-r--r-- 1 surfaceForms.tsv

The size of the files varies from language to language. None of them are expected to be empty.

The **conceptURIs.list** file contains a list of URIs that we consider "valid", that is, those that denote entities and concepts (excluding redirects, disambiguation pages, etc.)

    $ head /var/local/spotlight/dbpedia_data/data/output/conceptURIs.list
    Abadia
    Adam
    Addicció
    Abril

The **conceptURIs.list.NOT** file contains the complement of conceptURIs.list.NOT, i.e. a list of invalid URIs (redirects, disambiguation pages, etc.) which were detected with the help of blacklistedURIs.list

    $ head /var/local/spotlight/dbpedia_data/data/output/conceptURIs.list.NOT
    Abadessa
    Addicte
    Aixecament_de_pesos
    Anys_90
    Amphibia
    Alguer

The **surfaceForms.tsv** contains a candidate map: from surface form (a phrase) to a URI (a unique identifier). Each file should have 2 tab-separated fields.

    $ head /var/local/spotlight/dbpedia_data/data/output/surfaceForms.tsv
    Abadia  Abadia
    Adam    Adam
    Addicció        Addicció
    Abril   Abril
    Adagi   Adagi

The **redirects_tc.tsv** contains a URI map: from "alias" URI to a valid URI. Each file should have 2 tab-separated fields.

    $ head /var/local/spotlight/dbpedia_data/data/output/redirects_tc.tsv
    Martin_van_Buren        Martin_Van_Buren
    Abarkubadh      Abarqobad
    Sepia_subulata  Calamarsó
    Sishu   Quatre_Llibres
    Santa_Maria_de_Montserrat       Monestir_de_Montserrat

The **occs.tsv** file contains a tab-separated collection of occurrences of URIs in conceptURIs.list in Wikipedia. Each occurrence is roughly the size of a paragraph and contains the fields
    <occId, URI, surfaceForm, text, offset> 

Showing two example occurrences:

```
$ head /var/local/spotlight/dbpedia_data/data/output/occs.tsv

%C3%80bac-p1l1  Decimal decimal  marcant el nombre 37.925 Un àbac (del llatí abăcus, i grec άβαξ-ακος, que significa "taula") és una eina per al càlcul manual d'operacions aritmètiques, que consisteix en un marc amb filferros paral·lels per on es fan córrer boles. S'hi poden representar nombres enters o decimals. Per a representar un nombre es fa servir la base decimal on cada fil de boles representa les unitats, desenes, centenes, etcètera.   332

%C3%80bac-p1l3  Nombre_decimal  decimals         marcant el nombre 37.925 Un àbac (del llatí abăcus, i grec άβαξ-ακος, que significa "taula") és una eina per al càlcul manual d'operacions aritmètiques, que consisteix en un marc amb filferros paral·lels per on es fan córrer boles. S'hi poden representar nombres enters o decimals. Per a representar un nombre es fa servir la base decimal on cada fil de boles representa les unitats, desenes, centenes, etcètera.   273
```

#### Binary files

* Lucene index should be inspected using Luke
* surfaceForms.spotterDictionary should be inspected using (need a class for this)

## 6. Further Information

Please feel free to subscribe and ask questions to our mailing list [dpb-spotlight-users](https://lists.sourceforge.net/lists/admindb/dbp-spotlight-users) (cc. Sandro) if you have found errors or need more information about this guide.

***

**Finally, if you plan to change the source code, please consider sending us a pull request so that you can be acknowledged as awesome contributor! It will also help other people trying to do the same, and give them the chance to find things that you haven't found yet.**
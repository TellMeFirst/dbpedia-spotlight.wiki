Initial guidelines were provided on [Semantic Web Answers](http://answers.semanticweb.com/questions/4075 /dbpedia-spotlight-in-other-languages). We will expand them here as we go. For more details on how to run each step of DBpedia Spotlight's data generation, see the [[Data Generation Manual]] and the latest version of [index.sh](https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/bin/index.sh)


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

mkdir /usr/local/spotlight/dbpedia_data/es/opennlp/spanish 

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



## 3. Building indexes

We are ready to run the script available at https://github.com/dbpedia-spotlight/dbpedia-spotlight/blob/master/bin/index.sh. <a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/example_index.sh">[1]</a>


## 4. Training the Spotters

##4.1 – LingPipe

Before use a spotter, you need training it. Please, run the follow command to training your LingPipe spotter:

`mvn scala:run -DmainClass= org.dbpedia.spotlight.spot.lingpipe.IndexLingPipeSpotter  "-DaddArgs=$INDEX_CONFIG_FILE"`

At the end, you have a new surfaceForms.tsv.SpotterDictionary file stored in output folder(/usr/local/spotlight/dbpedia_data/es/data/output). Make a copy to /usr/local/spotlight/dbpedia_data/es/data/spotter.dict, replacing the spotter.dict file.


## 5. Configuring the server


After executing all tasks above, it is possible run the Server to checking the results. At this point the last task is configure server.properties available in CONF folder on DBPedia Spotlight. 

<a href="http://dl.dropbox.com/u/99877231/dbpedia/conf/server.es.properties">Here </a> you have an example for the current folders/files structure and language (Spanish).

This file was saved as server.es.properties at /usr/local/spotlight/dbpedia_data/es






***

**Finally, if you plan to change the source code, please consider sending us a pull request so that you can be acknowledged as awesome contributor! It will also help other people trying to do the same, and give them the chance to find things that you haven't found yet.**

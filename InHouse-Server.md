This page describes how to run DBpedia Spotlight in your own server

Shortcuts to the repository:
<pre>
DOWNLOAD_URL=http://sourceforge.net/projects/dbp-spotlight/files/DBpedia%20Spotlight
SVN_URL=http://dbp-spotlight.svn.sourceforge.net/viewvc/dbp-spotlight/tags/release-0.5
</pre>

Download DBpedia Spotlight jar:
<pre>
wget $DOWNLOAD_URL/dbpedia-spotlight-0.5-jar-with-dependencies.jar/download \ 
     --output-document=dbpedia-spotlight-0.5.jar
</pre>

Download a default configuration file:
<pre>
wget $SVN_URL/conf/server.properties.default --output-document=server.properties
</pre>

Download necessary data files:
<pre>
  # Download tiny spotter dictionary
  wget $SVN_URL/dist/src/deb/control/data/usr/share/dbpedia-spotlight/spotter.dict \
       --output-document=spotter.dict
  # Download tiny idnex
  wget $SVN_URL/dist/src/deb/control/data/usr/share/dbpedia-spotlight/index.tgz \
       --output-document=index.tgz
  tar zxvf index.tgz
  # Download pos tagger model
  wget $SVN_URL/dist/src/deb/control/data/usr/share/dbpedia-spotlight/pos-en-general-brown.HiddenMarkovModel \
       --output-document=pos-en-general-brown.HiddenMarkovModel
  # Run the Server class in the jar
  java -cp dbpedia-spotlight-0.5.jar org.dbpedia.spotlight.web.rest.Server server.properties
</pre>

The files you've downloaded above contain only a very small subset of the DBpedia resources. They are used to demonstrate DBpedia Spotlight in a lightweight environment. Please see our [downloads page](http://dbpedia.org/spotlight/downloads) for more information on other alternatives that are more useful in real world scenarios.
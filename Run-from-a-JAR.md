This page describes how to run DBpedia Spotlight in your own server. We assume that you are running these commands on a bash command line (Linux) and have wget, curl and java installed.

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

The files you've downloaded above contain only a very small subset of the DBpedia resources. They are used to demonstrate DBpedia Spotlight in a lightweight environment. Please see our [[Downloads]] for more information on other alternatives that are more useful in real world scenarios.

If you are using the largest spotter dict, you may need to increase the java heap space -- e.g. -Xmx10G in your command line.

## Test your installation

In order to test your new installation, run:
<pre>
curl http://localhost:2222/rest/annotate \
  --data-urlencode "text=President Obama called Wednesday on Congress to extend a tax break
  for students included in last year's economic stimulus package, arguing
  that the policy provides more generous assistance." \
  --data "confidence=0.2" \
  --data "support=20"
</pre>

Now you can study more about how to call your newly installed [Web Service](Web-service), which parameters are accepted, etc. [here](Web-service).
This page describes how to run DBpedia Spotlight in your own server by using a pre-packaged JAR. We assume that you are running these commands on a bash command line (Linux) and have wget, curl and java installed.

Requirements
* Java 1.6+
* RAM of appropriate size for the spotter lexicon you need

## Quickstart

The commands below will help you to obtain a pre-packaged lightweight deployment to get you started.

    wget http://spotlight.dbpedia.org/download/release-0.6/dbpedia-spotlight-quickstart-0.6.5.zip
    unzip dbpedia-spotlight-quickstart-0.6.5.zip
    cd dbpedia-spotlight-quickstart-0.6.5/
    ./run.sh

Older jars are downloadable from: https://github.com/dbpedia-spotlight/dbpedia-spotlight/downloads

## Test your installation

In order to test your new installation, run:
<pre>
curl http://localhost:2222/rest/annotate \
  -H "Accept: text/xml" \
  --data-urlencode "text=Brazilian state-run giant oil company Petrobras signed a three-year technology and research cooperation agreement with oil service provider Halliburton." \
  --data "confidence=0" \
  --data "support=0"
</pre>

The expected output is:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Annotation text="Brazilian state-run giant oil company Petrobras signed a three-year technology and research cooperation agreement with oil service provider Halliburton." confidence="0.0" support="0" types="" sparql="" policy="whitelist">
<Resources>
<Resource URI="http://dbpedia.org/resource/Oil" support="803" types="" surfaceForm="oil" offset="26" similarityScore="0.15887564420700073" percentageOfSecondRank="0.4260831775459005"/>
<Resource URI="http://dbpedia.org/resource/Company" support="427" types="" surfaceForm="company" offset="30" similarityScore="0.1529768407344818" percentageOfSecondRank="0.6243390626744211"/>
<Resource URI="http://dbpedia.org/resource/Oil" support="803" types="" surfaceForm="oil" offset="119" similarityScore="0.15887564420700073" percentageOfSecondRank="0.4260831775459005"/>
</Resources>
</Annotation>
```

Now you can study more about how to call your newly installed [Web Service](Web-service), which parameters are accepted, etc. [here](Web-service).

## Upgrade your models

The files you've downloaded above contain only a very small subset of the DBpedia resources. They are used to demonstrate DBpedia Spotlight in a lightweight environment. Please see our [[Downloads]] for more information on other alternatives that are more useful in real world scenarios. See below one example.

First rename your small model files:

    mv data/index data/index-small
    mv data/spotter.dict data/spotter-small.dict

Now obtain new copies with larger models:

    cd data
    wget http://spotlight.dbpedia.org/download/release-0.5/context-index-compact.tgz
    tar zxvf context-index-compact.tgz
    mv index-withSF-withTypes-compressed index
    wget http://spotlight.dbpedia.org/download/release-0.4/surface_forms-Wikipedia-TitRedDis.uriThresh75.tsv.spotterDictionary.gz
    gunzip surface_forms-Wikipedia-TitRedDis.uriThresh75.tsv.spotterDictionary.gz
    mv surface_forms-Wikipedia-TitRedDis.uriThresh75.tsv.spotterDictionary spotter.dict

If you are using the largest spotter dict, you may need to increase the java heap space -- e.g. -Xmx10G in your command line.
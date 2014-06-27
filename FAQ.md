# FAQ - Statistical Version

## Why to move to the Statistical Version?

The statistical version :
 - it's faster and simpler
 - performs well on a lot of test sets. ( Lucene still seems to be better on specific datasets)
 - There are models for other languages ( Dutch, German, Spanish...)
 - Uses much less RAM

## Spotlight 0.6 vs Spotlight 0.7

There are two statistical versions (0.6 & 0.7).

### 0.6
 - It's the first version to introduce the statistical models
 - It uses less memory than the Lucene version. 

Just as an example, a production server using the big english model, while also handling a few hundreds of transactions requieres at least a max heap of: `15360M`.
The Memory footprint depends on the language model being used.

If you are using this version, you will need the following files:

 - [Models for 0.6](http://spotlight.sztaki.hu/downloads/version-0.1/)
 - [Spotlight 0.6 jar](http://spotlight.sztaki.hu/downloads/version-0.1/dbpedia-spotlight.jar)
 - [Spotlight 0.6 deb](http://spotlight.sztaki.hu/downloads/version-0.1/dbpedia-spotlight-0.6.deb)

### 0.7
- Introduced some changes in the way the counts are stored in order to save a significant amount of memory
- It uses a FSA to match surface forms
- It handles lowercases and variations of surface Forms better by introducing a new store, and allowing non exact matches
- It requires Java 8

Just as an example, a production server using the big english model, while also handling a few hundreds of transactions requires a heap between 7G and 9G. The Memory footprint depends on the language model being used.

If you are using this version, you will need the following files:

 - [Models for 0.7](http://spotlight.sztaki.hu/downloads/)
 - [Spotlight 0.7 jar](http://spotlight.sztaki.hu/downloads/dbpedia-spotlight-0.7.jar)

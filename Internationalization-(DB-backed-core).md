
## Obtaining the data

1. Download DBpedia data.
  - *-labels.tql.gz
  - *-redirects.tql.gz
  - *-disambiguations.tql.gz
2. Download the Wikipedia dump.
  
## Processing the data

### Prerequisites

For this part, you need Apache Hadoop and Apache Pig.
If you don't have Hadoop and Pig installed, we recommend the following tutorials for setting up Hadoop:

- [single-node cluster](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/)
- [multi-node cluster](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)

Now, install Apache Pig:

- [Apache Pig Quick Setup](http://pig.apache.org/docs/r0.10.0/start.html#Pig+Setup) 


TODO: versions?

### PigNLProc

1. Check out and build our version of pignlproc:

        $ git clone git://github.com/dbpedia-spotlight/pignlproc.git
        $ mvn assembly:assembly

    If you run into problems, it may be necessary to run the assembly step without tests:

         $ mvn assembly:assembly -Dmaven.test.skip=true

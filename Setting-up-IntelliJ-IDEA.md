for developing DBpedia Spotlight.

## Download IDEA
from http://www.jetbrains.com/idea/download/index.html

(The guide below was created using version 11.1.1 of IDEA.)

## Install the Scala Plugin
On the start screen (when all projects are closed), on the top right corner:

Open Plugin Manager > Browse repositories > search for Scala > right-click on Scala > Download and install > Restart

## Set up Maven
Please install Maven2, as we haven't really tested with anything after that.
You will need to set up M2_HOME, etc.

On Ubuntu:
```
sudo apt-get install maven2
export M2_HOME=/usr/share/maven2
export MAVEN_HOME=/usr/share/maven2
```
## Checkout Code
VCS > Checkout from version control > Git > git@github.com:dbpedia-spotlight/main.git

## Create project
File > New project... > Import project from external model > Maven > Root directory: $PATH_TO_DBPEDIA_SPOTLIGHT_CODE

Tick "Import maven projects automatically"

Next > Next > Finish

## Next steps
IntelliJ should handle all Maven dependencies correctly. If it does not, [build the project with Maven](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Build-from-Source-with-Maven) outside of IDEA.

for developing DBpedia Spotlight.

## Download Eclipse
Download Eclipse with scala worksheet and all the necessary plug-ins pre-installed, here: http://scala-ide.org/download/current.html

## Set up Maven
The Eclipse version you downloaded already has an embeded maven installation. However, if its version is not the one required to build Spotlight's source code, you must download and install Maven 3. After that, open Eclipse, and set which Maven you will use at Window > Preferences > Maven > Installations > Add. Here, you must select the Maven 3 root directory (the one downloaded and installed by you). There is no need to set any environment variables.

## Importing the Project
After downloading Spotlight's source code, the project must be imported into Eclipse. This can be done by clicking File > Import > Maven > Existing Maven Projects, and by selecting the Spotlight project's root directory. This should load the whole project.

## Building the Project
To build the project, right-click the 'spotlight' package, and click Run As > Maven Install. It should resolve all Maven dependencies. In case it does not, the project ought to be built with Maven, outside Eclipse. If you don't know how to do that, you can learn here: https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Build-from-Source-with-Maven
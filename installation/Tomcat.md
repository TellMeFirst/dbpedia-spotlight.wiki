Before to install DBpedia Spotlight in your Tomcat server, make sure that you have configured the JVM memory parameters properly. Basically you must to define the heap size used by the JVM in catalina.sh script (/usr/share/tomcat{version}/bin/catalina.sh). However it is interesting know how to tuning the server. [Here](http://www.tomcatexpert.com/blog/2011/11/22/performance-tuning-jvm-running-tomcat) you have a good guide that explains how to do it.

Our WAR package includes the DBpedia Spotlight core, a [WEB demo application](http://dbpedia-spotlight.github.io/demo/) and the index. Together in one package, you have a complete solution for automatically annotating mentions of DBpedia resources. However this results in a very huge war file. If you are planning to use the Tomcat Web Application Manager to deploy DBpedia Spotlight in your server, please check/review the `max-file-size` and `max-request-size` properties at `/usr/share/tomcat{version}-admin/manager/WEB-INF/web.xml`. By default, Tomcat does not accept files larger than 50 mb.

After doing the deploy








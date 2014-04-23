0) Download the DBpedia Spotlight Debian Package clicking [here](http://spotlight.sztaki.hu/downloads/version-0.1/dbpedia-spotlight-0.6.deb) or via wget http://spotlight.sztaki.hu/downloads/version-0.1/dbpedia-spotlight-0.6.deb

1) Type  dpkg -i dbpedia-spotlight-0.6.deb on terminal (you must have admin rights)


2) Type the i18n language code that you would like to use with DBpedia Spotlight

| Available languages |
| -------------|
| da - Danish|
| de - German|
|en - English|
|es - Spanish|
|fr - French|
|hu - Hungarian|
|it - Italian|
|pt - Portuguese|
|ru - Russian|
|sv - Swedish|
|tr - Turkish|

3) Type the maximum amount of memory that you want to reserve for this Spotlight instance (E.g: 8g, 14g)

4) Finally, type the port that you want to use with this Spotlight instance: (E.g: 2222, 8080)

Now you can start your server via /usr/bin/dbpedia-spotlight-[language]

You should also know:
- All DBpedia Spotlight logs are stored in /var/log/;
- You can edit the line command generated during the installation process to modify memory parameters, logs etc. 
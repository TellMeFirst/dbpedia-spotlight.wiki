## Netbeans installation instructions

In this installation, I used Netbeans to modify both java and scala code, build individual modules (Core, Evaluation, Indexing, RESTful API), and to package Spotlight as a standalone jar.

Note: Netbeans seem to yet to handle java and scala together (at least in this scenario. If any of you found solutions please tell us) so don't bother on the error messages/indicators that the IDE displays. 

### Requirements (What I used in my setup)
1. Java 1.6.0 
2. Netbeans IDE 7.2.1
3. Maven 3 (some documents suggests Maven2 but in my case, there was an error when I used Maven2)
4. Maven installed to netbeans (http://wiki.netbeans.org/Maven)

### Procedures
1. Checkout the latest mavenized project from spotlight repository (https://github.com/dbpedia-spotlight/dbpedia-spotlight/).
2. From netbeans, choose File -> New Project -> Maven -> Project with existing Pom
3. Navigate to the Spotlight root directory and open the root project
4. Once the root and dependency projects are open, you can now start doing your own stuff and remember to use maven in building your projects (ie. (project) -> right click -> Custom -> Goals..) 
5.  And oh, you can also use this approach to run the test cases. Happy Coding!

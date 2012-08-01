## Training

The concept of training our system for the [trec kba task 2012](http://trec-kba.org/kba-ccr-2012.shtml) is shown in this [flowchart](http://www.lucidchart.com/invitations/accept/5012b27d-af6c-465d-8346-03840abf350f).

## Results
- first training results will follow shortly  

### Live training of topical classifier
Task: Given a set of resource annotations of a text and a set of central (target) entities (resources) the text is about, the main task of training here is to infer topics the text is about. 
 
#### First approach: Just consider resource annotations
In this approach only annotated resources were considered, leaving aside the target entities and predictions from the current topical classifier. Topics were inferred utilizing topical priors of resources (i.e. p(resource|topic)) which were already given by simply counting their occurrences in the splitted occurrences files, that were produced during indexing.  

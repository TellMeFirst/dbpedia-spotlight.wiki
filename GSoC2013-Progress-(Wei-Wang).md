##About
Name: Wei Wang

Mentor: Dirk

Github Link:[github](https://github.com/forrestgithub/dbpedia-spotlight)

Proposal Link: [gsoc](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/wangwei/1)

###Project Short Description
In this project, I am going to implement the entity-topic model[1] for entity linking. This model combines entity mention's context consistency and document's topic coherence. Specifically, it models the generation of a document by sampling its words and mentions from a probabilistic model. For example, to generate an entity mention of a document, we firstly sample a topic for this entity from the document's topic distribution. Then, we sample an entity from the topic's entity distribution. Finally, we sample a mention from the entity's mention distribution. Both learning and inference of this model are conducted through Gibbs sampling. 

[1]Xianpei Han, Le Sun: An Entity-Topic Model for Entity Linking. EMNLP-CoNLL 2012: 105-115

##Progress

###June 2, 2013

* Set up IntelliJ. 
* Build dbpedia-spotlight from source inside IntelliJ.
* Create dbpedia-spotlight model ([DB backed core](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Internationalization-(DB-backed-core))
* Reading code about DBTwoStepDisambiguation.

###June 7, 2013

* Contact with the author of [1]; get details on implementations of the model
* Figure out necessary data structures

        let d be a document, d_m be a mention in document d, d_w be a word in document d
        *assignment for document d:     
        ta[d,d_m]//topic assignment for mention d_m
        ea[d,d_m]//entity assignment for mention d_m; in training, 
                  initialized according to entity-mention distribution derived from Wikipedia's link anchors
        aa[d,d_w]//entity assignment for word d_w; initialized to nearest entity in training

        *count for document d:    
        Ct[d,t]//document's topic(t) count
        Ce[d,e]//document's entity(e) count
        Ca[d,e]//document's word count for entity e

        *global count:     
        Cte[t,e]//topic*entity count matrix
        Cem[e,m]//entity*name(mention) count matrix
        Cew[e,w]//entity*context word count matrix


###June 14,2013

* Prepare training dataset and testing dataset. I used the Dutch Wikipedia. 20% articles are selected as the testing dataset randomly. The rest is the training dataset.

* Figure out the work flow of the training algorithm, as is shown in the following pseudo code:

        Step 1:
            use pignlproc to collect surface forms from training dataset to create spotter model; 
      
        Step 2:
            //initialize assignments
            let D=training dataset; spotter=spotModel;
            foreach article d in D:
                M=spotter.detectMentions(d)
                foreach mention m in d:
                    ta[d,d_m]=t=sampleRandom(T)//randomly select a topic id from [0,T)
                    Ct[d,t]++                    
                    ea[d,d_m]=e=sampleFromDistribution(m)//sample an entity from m's entity distribution
                    Ce[d,e]++

                    Cte[t,e]++
                    Cem[e,m]++
                foreach word w in d:
                    aa[d,d_w]=e=getNearestEntity(w)
                    Ca[d,e]++
                    Cew[e,w]++
              
        Step 3:
            //gibbs sampling
            for step=0;step<STEP;step++
                foreach article d in D:
                    M=spotter.detectMentions(d)
                    foreach mention m in d:
                        ta[d,d_m]=t=GibbsSampleMentionTopic()//sample the topic for each mention according to [1]
                        update Ct[d,t]
                    
                        ea[d,d_m]=e=GibbsSampleMentionEntity()//sample the entity for each mention according to [1]
                        update Ce[d,e]

                        update Cte[t,e] and Cem[e,m]
                    foreach word w in d:
                        aa[d,d_w]=e=GibbsSampleWordEntity()//sample the entity for each word according to [1]
                        update Ca[d,e],Cew[e,w]

        Step 4:
            //store global knowledge(distributions)
            calculate and store entity distribution for each topic from Cte[,]
            calculate and store mention distribution for each entity from Cem[,]
            calculate and store context word distribution for each entity from Cew[,]

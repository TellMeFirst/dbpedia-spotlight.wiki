Splitting the extracted occs file (Lucene based core) into topical splits is easy. First you have to define topics. This is done in the topic description file([example](https://github.com/D9891/dbpedia-spotlight/blob/topical/conf/topic_descriptions.xml)), which is structured as follows. Note, that you currently do not have to assign mediatopics.
    <topics>
    
      <!-- Arts and entertainment-->
    
      <topic name="tvseries_animation_cartoon">  <!-- renamed from animation_cartoon because many tv series occurred-->
        <iptc mediatopic="20000003"/>
        <iptc mediatopic="20000004"/>
        <categories>Animation,Cartooning</categories>
      </topic>
    
      <topic name="cinema">
        <iptc mediatopic="20000005"/>
        <categories>Film</categories>
      </topic>
    
    
      <topic name="literature">
        <iptc mediatopic="20000013"/>
        <categories>Literature</categories>
      </topic>
    ...
    </topics>

Choosing the existing wikipedia categories for each topic should be done with care and for every topic there should be some representative categories. They are used in a first step to create an initial split, i.e. each occurence of a resource which is a member of one of these assigned categories is initially assigned to the respective topic.
After the topic description file has been created, splitting can already be started with the following command in module "topical" ([class](https://github.com/D9891/dbpedia-spotlight/blob/topical/topical/src/main/scala/org/dbpedia/spotlight/topical/index/SplitOccsSemiSupervised.scala)).

    mvn scala:run -Xmx4g -DmainClass=org.dbpedia.spotlight.topical.index.SplitOccsSemiSupervised "-DaddArgs=conf/indexing.properties /path/to/sortedOccs /path/to/some/tmp_dir assigning_threshold iterations outputDir(same_partition_as_tmp)"    

The only interesting parameters are assigning threshold and iterations. The assigning threshold is something like the minimal confidence with which we consider a prediction of the classifier reliable. Tests on the initial split have shown, that 0.3 is a good threshold. Here are some example thresholds with their respective percentage of examples scored above this threshold and the corresponding accuracy:
    
    threshold - percentage of examples - accuracy on those examples    
    0.01 - 1.0 - 0.66  
    0.1 - 0.97 - 0.67  
    0.2 - 0.73 - 0.74  
    0.3 - 0.52- 0.8   
    0.4 - 0.38 - 0.85 
    0.5 - 0.29 - 0.89 

The number of iterations can be low, e.g. 1 or 2. If it is one, then we use only the classifier trained on the initial split for splitting. So 2 is maybe the better option since the initial split is biased. After the first iteration. Splitting will be done incrementally, i.e. that the algorithm only tries to assign unassigned occurrences with the newly trained classifier, keeping the previously assigned occurrences.
After the occs have been split into the output directory, one or more of them (by merging) can be used to build a spotlight model that will only annotate topically related terms. The duration of this process is about 9 hours for 2 iterations with threshold 0.3 with the example topic description file on a single core i7. Unfortunately this algorithm has not been parallelized yet.
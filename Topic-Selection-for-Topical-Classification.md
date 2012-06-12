## Introduction
As part of my GSOC project "Topical Classification for DBpedia Spotlight" I had to solve the not so trivial task of selecting main topics based on their content and the problem of assigning dbpedia categories to each of those topics to split the wikipedia's whole content just into a few topics. With this page I would like to summarize my approaches and present some results.

## Wikipedia's Main Topic Classification
I started as simple as possible taking advantage of wikipedia's given [main topic categorization](http://en.wikipedia.org/wiki/Category:Main_topic_classifications). I used those categories as my main topics and decided to run through wikipedias hierarchy assigning to each category the topic label for which the corresponding main category is closest.    
The results were ok for this simple approach, but the problems in the corpus could not be overseen. Categories like People that can possibly overlap with each topic should be chosen to be a topic, they are rather entity types. Other topics like Politics and Society overlap do also overlap too much too much. In this case it would be better to find Politics and Society (and possibly other Categories) under one topic or even in a topical hierarchy.

#### Confusion Matrix

| a | b| c| d| e| f| g| h| i| j| k| l| m| n| o| p| q| r| s| t| u| v| <-- classified as |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
 6738 |  24 |  181 |  135 |  12 |  19 |  314 |  519 |  12 |  229 |  63 |  32 |  33 |  227 |  35 |  31 |  21 |  75 |  166 |  57 |  8 |  80 |    a = http://dbpedia.org/resource/Category:Agriculture |
   8 |  5172 |  45 |  9 |  5 |  731 |  33 |  2 |  0 |  0 |  6 |  2439 |  12 |  7 |  110 |  1 |  36 |  57 |  7 |  73 |  175 |  89 |    b = http://dbpedia.org/resource/Category:Arts | 
   70 |  93 |  6925 |  117 |  26 |  44 |  274 |  45 |  0 |  88 |  51 |  72 |  101 |  521 |  76 |  204 |  4 |  40 |  131 |  47 |  14 |  16 |    c = http://dbpedia.org/resource/Category:Belief | 
   115 |  417 |  182 |  5853 |  18 |  88 |  399 |  74 |  3 |  102 |  155 |  150 |  62 |  219 |  187 |  93 |  56 |  95 |  105 |  72 |  23 |  500 |    d = http://dbpedia.org/resource/Category:Business | 
   50 |  169 |  229 |  286 |  5686 |  154 |  79 |  30 |  1 |  20 |  559 |  89 |  73 |  463 |  164 |  22 |  75 |  205 |  251 |  110 |  69 |  251 |    e = http://dbpedia.org/resource/Category:Chronology | 
   50 |  2447 |  173 |  88 |  50 |  2797 |  141 |  101 |  0 |  4 |  107 |  1190 |  130 |  173 |  229 |  10 |  249 |  409 |  208 |  29 |  286 |  172 |    f = http://dbpedia.org/resource/Category:Culture | 
   73 |  104 |  596 |  125 |  9 |  35 |  6490 |  65 |  4 |  122 |  140 |  61 |  156 |  339 |  50 |  65 |  38 |  174 |  254 |  57 |  51 |  51 |    g = http://dbpedia.org/resource/Category:Education | 
   391 |  49 |  447 |  189 |  11 |  25 |  358 |  6311 |  9 |  283 |  23 |  24 |  67 |  278 |  27 |  60 |  51 |  45 |  111 |  104 |  17 |  130 |    h = http://dbpedia.org/resource/Category:Environment | 
   133 |  2 |  313 |  33 |  33 |  10 |  777 |  729 |  5984 |  28 |  30 |  5 |  413 |  197 |  3 |  93 |  32 |  38 |  77 |  30 |  6 |  38 |    i = http://dbpedia.org/resource/Category:Geography | 
   403 |  114 |  482 |  180 |  41 |  57 |  481 |  274 |  3 |  5016 |  88 |  53 |  79 |  444 |  151 |  42 |  28 |  276 |  539 |  115 |  38 |  114 |    j = http://dbpedia.org/resource/Category:Health | 
   50 |  262 |  120 |  104 |  268 |  316 |  179 |  76 |  36 |  20 |  5447 |  138 |  40 |  609 |  192 |  13 |  121 |  161 |  330 |  405 |  86 |  79 |    k = http://dbpedia.org/resource/Category:History | 
   22 |  5526 |  116 |  62 |  32 |  594 |  92 |  60 |  0 |  10 |  20 |  1500 |  64 |  49 |  119 |  0 |  218 |  150 |  45 |  45 |  140 |  120 |    l = http://dbpedia.org/resource/Category:Humanities | 
   41 |  142 |  629 |  116 |  17 |  67 |  554 |  59 |  18 |  79 |  35 |  122 |  6219 |  181 |  105 |  265 |  19 |  103 |  107 |  34 |  29 |  19 |    m = http://dbpedia.org/resource/Category:Language | 
   47 |  22 |  355 |  121 |  73 |  23 |  355 |  79 |  0 |  69 |  32 |  12 |  42 |  7017 |  36 |  10 |  4 |  146 |  468 |  30 |  13 |  46 |    n = http://dbpedia.org/resource/Category:Law | 
   177 |  953 |  217 |  35 |  77 |  100 |  63 |  67 |  0 |  134 |  130 |  106 |  42 |  235 |  5496 |  19 |  118 |  420 |  288 |  170 |  88 |  82 |    o = http://dbpedia.org/resource/Category:Life | 
   20 |  84 |  404 |  117 |  12 |  22 |  519 |  25 |  1 |  50 |  32 |  66 |  118 |  44 |  56 |  7153 |  3 |  69 |  68 |  31 |  16 |  7 |    p = http://dbpedia.org/resource/Category:Mathematics | 
   95 |  138 |  126 |  237 |  72 |  298 |  167 |  252 |  18 |  17 |  190 |  92 |  59 |  310 |  161 |  23 |  5263 |  370 |  96 |  88 |  224 |  685 |    q = http://dbpedia.org/resource/Category:Nature | 
   20 |  183 |  170 |  70 |  115 |  196 |  151 |  21 |  2 |  49 |  136 |  67 |  63 |  346 |  202 |  83 |  16 |  5435 |  817 |  101 |  731 |  25 |    r = http://dbpedia.org/resource/Category:People | 
   32 |  46 |  389 |  64 |  88 |  33 |  248 |  63 |  4 |  80 |  68 |  36 |  28 |  829 |  39 |  4 |  28 |  403 |  6253 |  60 |  119 |  55 |    s = http://dbpedia.org/resource/Category:Politics | 
   80 |  417 |  328 |  258 |  13 |  52 |  190 |  119 |  3 |  148 |  115 |  79 |  112 |  228 |  199 |  234 |  31 |  193 |  142 |  5925 |  12 |  107 |    t = http://dbpedia.org/resource/Category:Science | 
   56 |  1272 |  122 |  46 |  63 |  590 |  204 |  75 |  2 |  16 |  108 |  782 |  97 |  240 |  256 |  4 |  336 |  1024 |  492 |  50 |  3053 |  97 |    u = http://dbpedia.org/resource/Category:Society | 
   134 |  52 |  162 |  537 |  92 |  55 |  478 |  318 |  13 |  127 |  89 |  51 |  141 |  242 |  147 |  144 |  389 |  122 |  136 |  210 |  33 |  5355 |    v = http://dbpedia.org/resource/Category:Technology |

## Wikipedia's Content Portals
[Wikipedia's content portals](http://en.wikipedia.org/wiki/Portal:Contents/Portals) are an approach of manually cluster content related categories under one portal. So those portals seemed to have all the necessary prerequisites of overcoming previous problems. The difference in my approach nhow wsa, that multiple main categories could be chosen for one topic (e.g. geography_places=Geography,Places).  
Results got better as expected, but still their were a lot of misclassifications (which is not the best measure to estimate performance, because a text can discuss multiple topics at once), although the confusion was less trivial than before.

#### Confusion Matrix

| a | b | c | d | e | f | g | h | i | j | k | <-- classified as |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| 2802 | 94 | 189 | 217 | 64 | 56 | 3 | 550 | 132 | 707 | 141 |    a = culture_arts   |
| 565 | 1762 | 249 | 688 | 94 | 203 | 8 | 133 | 280 | 654 | 385 |    b = geography_places   |
| 353 | 56 | 2740 | 127 | 215 | 288 | 36 | 201 | 299 | 371 | 307 |    c = health_fitness   |
| 254 | 738 | 248 | 1943 | 86 | 156 | 0 | 115 | 304 | 831 | 241 |    d = history_events   |
| 257 | 55 | 217 | 22 | 3381 | 143 | 94 | 205 | 347 | 73 | 265 |    e = mathematics_logics   |
| 363 | 49 | 341 | 86 | 443 | 2443 | 111 | 250 | 314 | 145 | 446 |    f = natural_physical_science|
| 86 | 17 | 142 | 306 | 17 | 110 | 3552 | 18 | 71 | 384 | 331 |    g = others|
| 1447 | 52 | 235 | 37 | 241 | 122 | 5 | 2010 | 584 | 26 | 216 |    h = philosophy_and_thinking|
| 112 | 67 | 231 | 35 | 187 | 77 | 8 | 197 | 3793 | 26 | 189 |    i = religion_belief|
| 315 | 200 | 244 | 416 | 127 | 60 | 14 | 135 | 286 | 3116 | 182 |    j = society|
| 101 | 65 | 239 | 46 | 262 | 175 | 37 | 111 | 276 | 86 | 3646 |    k = technology_applied_sciences|

## Clustering
Because everything else was not as satisfying as hoped, I decided to give clustering over wikipedia categories a try. Clustering over dbpedia categories should implicitly flatten my hierarchy to a few main topics. All I would have to do was to assign labels too each cluster found (Note: several clusters can be combined to one, if the given label was the same).  
What I actually did to extract a category corpus was the following. For each occ in from extracted occs, I took all categories of the mentioned resource and appended the context to the categories content. Like this I managed to extract for each dbpedia category a (huge) context string consisting of all occurences the category was indirectly mentioned in. After wordvector calculation and some cleaning, I managed to cluster the word vectors for each category with [LDA](http://en.wikipedia.org/wiki/Latent_Dirichlet_allocation). I utilized vowpal wabbit as library because it implements the fastest lda algorithm (online lda) there is in c++. Clustering took just a few hours on my laptop. I decided to calculate 50 clusters, where some of these can easily be merged afterwards.  
The results I found seem promising. I prepared my results by defining a preselection of interesting categories. Keywords are extracted from the clusters typical categories. Results can be read as follows:  
`(probability for cluster i for **category**,  mean probability from **subcategories** for cluster i)  **Category**         (probability distribution of **category** over all clusters)      (mean probability distribution of **subcategories** of this category)` 
   
    (0.83,0.24)        Musical_improvisation        ( 43:0.83 )        
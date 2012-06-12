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
The results I found seem promising. I prepared my results by defining a preselection of interesting categories. Keywords are extracted from the clusters typical categories.  
**Results of 100 clusters can be found after the first clustering with 50 clusters.**  
  
    
| Name |0|1|2|3|4|5|6|7|8|9|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk |Sports| Other |Sports| Sports| Nature, Biology | Sports | Fiction | Geography |Education| History |  
  
| Name |10|11|12|13|14|15|16|17|18|19|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Astronomy | Natural sciences | Geography| ??? | History | Other | Sports | Science, Philosophy (more??) | Business, Law, Military| Automobiles |  
    
| Name |20|21|22|23|24|25|26|27|28|29|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Poetry | Military | History | Mathematics and Computer Science| Military | Television | Language | Gaming | Geography | Sports |    
    
| Name |30|31|32|33|34|35|36|37|38|39|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Business | Music ? | Fiction | Geography ? | Music | Geography??, Other?? | Military?, History | Asia(is this useful), Other | Film | History |    
    
| Name |40|41|42|43|44|45|46|47|48|49|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Poetry | Music | ??? | Music | Fiction | Sports | Sports | Politics | Natural sciences | Architecture, Arts? |  
   
| Name | Missing topics | Comments |
| --- | --- | ---: |
| Dirk | Arts (nearly), Culture, Technology, Religion | split Sports to several topics (e.g. football, rugby, cricket etc. ??),  Astronomy as topic?|  

Results can be read as follows:  
`(probability for cluster i for **category**,  mean probability from **subcategories** for cluster i)  **Category**         (probability distribution of **category** over all clusters)      (mean probability distribution of **subcategories** of this category)` 
   
    ============Cluster 0============   
    20 best categories   
    (0.96,0.92)        Cricket_lists        ( 0:0.96 )        (  0:0.92 13:0.01 26:0.02 28:0.05 )   
    (0.97,0.89)        Cricket_awards_and_rankings        ( 0:0.97 )        (  0:0.89 13:0.02 18:0.02 29:0.01 40:0.02 )   
    (0.83,0.92)        Cricket_controversies        ( 0:0.83 18:0.12 )        (  0:0.92 13:0.07 )   
    (0.75,0.46)        Australian_rules_football_awards        ( 0:0.75 46:0.14 )        (  0:0.46 20:0.03 28:0.03 29:0.04 32:0.06 36:0.02 40:0.05 42:0.05 46:0.18 47:0.05 )   
    (0.97,0.16)        Sports_positions        ( 0:0.97 )        (  0:0.16 3:0.17 8:0.02 16:0.05 26:0.01 42:0.06 45:0.22 46:0.08 )   
    (0.62,0.51)        Rugby_union_controversies        ( 0:0.62 42:0.32 )        (  0:0.51 5:0.02 16:0.06 42:0.4 )   
    (0.38,0.65)        Australian_rules_football_museums_and_halls_of_fame        ( 0:0.38 28:0.11 46:0.5 )        (  0:0.65 32:0.04 40:0.12 42:0.04 45:0.02 46:0.13 )   
    (0.54,0.49)        Cricket_records_and_statistics        ( 0:0.54 45:0.45 )        (  0:0.49 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.02 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (1.0,0.0)        Wales_Minor_Counties_cricketers        ( 0:1.0 )        (  )   
    (0.99,0.0)        NBC_Denis_Compton_Award_recipients        ( 0:0.99 )        (  )   
    (0.99,0.0)        Cricket_umpires        ( 0:0.99 )        (  )   
    (0.99,0.0)        Sports_venues_in_Stoke-on-Trent        ( 0:0.99 )        (  )   
    (0.99,0.0)        Cricket_umpiring        ( 0:0.99 )        (  )   
    (0.99,0.0)        Cricket_in_Wales        ( 0:0.99 )        (  )   
    (0.98,0.0)        Cricket_in_Australia        ( 0:0.98 )        (  )   
    (0.97,0.0)        Cricket_in_England        ( 0:0.97 )        (  )   
    (0.96,0.0)        Test_cricket_records        ( 0:0.96 )        (  )   
    (0.96,0.0)        Sports_rivalries        ( 0:0.96 )        (  )   
    (0.95,0.0)        Recurring_events_established_in_1882        ( 0:0.95 )        (  )   
    (0.94,0.0)        National_sports_teams_of_the_West_Indies        ( 0:0.94 )        (  )   
       
    Best topcats   
       
    Keywords   
    sport:85.0 rugbi:48.0 cricket:43.0 footbal:40.0 union:27.0 leagu:22.0 venu:19.0 australian:17.0 associ:16.0 award:13.0 rule:11.0 team:11.0 hall:10.0 fame:10.0 nation:9.0    
       
    ============Cluster 1============   
    20 best categories   
    (0.44,0.0)        Greek_musicians        ( 1:0.44 31:0.24 43:0.23 )        (  )   
    (0.39,0.0)        Chutney_musicians        ( 1:0.39 13:0.12 28:0.13 )        (  )   
    (0.35,0.0)        Greek_translators        ( 1:0.35 20:0.3 39:0.14 )        (  )   
    (0.33,0.0)        Bosnia_and_Herzegovina_musicians        ( 1:0.33 16:0.12 43:0.39 )        (  )   
    (0.33,0.0)        Book_publishing_companies_of_Belgium        ( 1:0.33 9:0.19 20:0.39 )        (  )   
    (0.31,0.0)        Comics_by_Morris        ( 1:0.31 20:0.1 38:0.37 )        (  )   
    (0.3,0.0)        French_screenwriters        ( 1:0.3 9:0.19 38:0.35 )        (  )   
       
    Best topcats   
       
    Keywords   
    musician:3.0 greek:2.0 translat:1.0 herzegovina:1.0 publish:1.0 comic:1.0 screenwrit:1.0 morri:1.0 chutnei:1.0 bosnia:1.0 book:1.0 compani:1.0 belgium:1.0 french:1.0    
       
    ============Cluster 2============   
    20 best categories   
    (0.76,0.96)        Ice_hockey_statistics        ( 2:0.76 )        (  2:0.96 29:0.03 )   
    (0.89,0.39)        Ice_hockey_trophies_and_awards        ( 2:0.89 )        (  0:0.01 1:0.01 2:0.39 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.02 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.92,0.26)        Ice_hockey_related_lists        ( 2:0.92 )        (  0:0.02 1:0.02 2:0.26 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.56,0.59)        Canadian_football_trophies_and_awards        ( 2:0.56 46:0.39 )        (  2:0.59 3:0.12 46:0.25 )   
    (0.76,0.3)        Lacrosse_trophies_and_awards        ( 2:0.76 29:0.15 )        (  0:0.01 1:0.01 2:0.3 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.04 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.02 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.03 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.15 47:0.01 48:0.01 49:0.01 )   
    (0.57,0.47)        Sports_labor_disputes        ( 2:0.57 3:0.27 )        (  0:0.12 2:0.47 3:0.02 18:0.03 25:0.02 45:0.33 )   
    (0.99,0.0)        American_Hockey_League_trophies_and_awards        ( 2:0.99 )        (  )   
    (0.99,0.0)        Canadian_Hockey_League_trophies_and_awards        ( 2:0.99 )        (  )   
    (0.99,0.0)        Ice_hockey_players_with_retired_numbers        ( 2:0.99 )        (  )   
    (0.99,0.0)        Ice_hockey_captaincy        ( 2:0.99 )        (  )   
    (0.74,0.24)        Ice_hockey_rules        ( 2:0.74 )        (  0:0.17 2:0.24 3:0.14 18:0.2 27:0.01 45:0.12 48:0.12 )   
    (0.97,0.0)        International_Hockey_League_%281945%E2%80%932001%29_trophies        ( 2:0.97 )        (  )   
    (0.97,0.0)        Lists_of_National_Hockey_League_players        ( 2:0.97 )        (  )   
    (0.96,0.0)        National_Hockey_League_statistical_records        ( 2:0.96 )        (  )   
    (0.96,0.0)        National_Hockey_League_lists        ( 2:0.96 )        (  )   
    (0.96,0.0)        Ice_hockey_people        ( 2:0.96 )        (  )   
    (0.94,0.0)        Ice_hockey_strategy        ( 2:0.94 )        (  )   
    (0.94,0.0)        Canadian_sports_magazines        ( 2:0.94 )        (  )   
    (0.92,0.0)        SM-liiga_trophies_and_awards        ( 2:0.92 )        (  )   
    (0.92,0.0)        Sport_in_Western_Canada        ( 2:0.92 )        (  )   
       
    Best topcats   
       
    Keywords   
    hockei:49.0 sport:25.0 leagu:16.0 award:15.0 nation:13.0 trophi:12.0 canada:12.0 lacross:10.0 canadian:9.0 hall:9.0 fame:9.0 chess:8.0 footbal:6.0 unit:6.0 golf:5.0    
       
    ============Cluster 3============   
    20 best categories   
    (0.61,0.4)        Boxing_awards        ( 3:0.61 20:0.1 29:0.24 )        (  3:0.4 20:0.03 22:0.02 29:0.21 32:0.01 40:0.05 45:0.04 46:0.16 49:0.05 )   
    (0.99,0.0)        Scheduled_mixed_martial_arts_events        ( 3:0.99 )        (  )   
    (0.99,0.0)        Sports_in_California        ( 3:0.99 )        (  )   
    (0.48,0.51)        Basketball_terminology        ( 3:0.48 46:0.32 )        (  3:0.51 8:0.01 18:0.07 26:0.01 46:0.36 )   
    (0.98,0.0)        Mixed_martial_arts_in_the_United_States        ( 3:0.98 )        (  )   
    (0.32,0.66)        Boxing_terminology        ( 3:0.32 29:0.18 )        (  0:0.08 3:0.66 18:0.01 22:0.03 29:0.16 )   
    (0.96,0.0)        Mixed_martial_arts_in_the_United_Kingdom        ( 3:0.96 )        (  )   
    (0.95,0.0)        Mixed_martial_arts_events        ( 3:0.95 )        (  )   
    (0.94,0.0)        Sports_in_Hawaii        ( 3:0.94 )        (  )   
    (0.92,0.0)        History_of_boxing        ( 3:0.92 )        (  )   
    (0.9,0.0)        National_Basketball_Association_rivalries        ( 3:0.9 )        (  )   
    (0.89,0.0)        Sports_in_Mississippi        ( 3:0.89 )        (  )   
    (0.89,0.0)        Mixed_martial_arts_in_Japan        ( 3:0.89 44:0.11 )        (  )   
    (0.88,0.0)        Mixed_martial_arts_in_Brazil        ( 3:0.88 )        (  )   
    (0.81,0.0)        Sports_in_Connecticut        ( 3:0.81 )        (  )   
    (0.8,0.0)        Sports_in_New_Jersey        ( 3:0.8 5:0.15 )        (  )   
    (0.78,0.0)        Boxing_magazines        ( 3:0.78 20:0.15 )        (  )   
    (0.78,0.0)        Boxing_in_the_United_States        ( 3:0.78 18:0.11 )        (  )   
    (0.77,0.0)        Boxing_rules_and_regulations        ( 0:0.11 3:0.77 )        (  )   
    (0.76,0.0)        Mixed_martial_arts_people        ( 3:0.76 )        (  )   
       
    Best topcats   
       
    Keywords   
    basketb:36.0 venu:30.0 sport:25.0 box:14.0 unit:12.0 art:12.0 martial:12.0 nation:11.0 associ:10.0 mix:10.0 award:10.0 music:8.0 state:8.0 kickbox:8.0 organ:5.0    
       
    ============Cluster 4============   
    20 best categories   
    (0.59,0.6)        Ornithology_lists        ( 4:0.59 11:0.36 )        (  4:0.6 11:0.35 36:0.03 39:0.01 )   
    (0.98,0.0)        Natural_history_of_Bermuda        ( 4:0.98 )        (  )   
    (0.9,0.0)        Cave_birds        ( 4:0.9 )        (  )   
    (0.9,0.0)        Brood_parasites        ( 4:0.9 )        (  )   
    (0.77,0.0)        Falconry        ( 4:0.77 )        (  )   
    (0.77,0.0)        Controversial_bird_taxa        ( 4:0.77 11:0.14 )        (  )   
    (0.77,0.0)        Substances_used_in_homeopathy        ( 4:0.77 11:0.14 )        (  )   
    (0.73,0.0)        Coprophagous_animals        ( 4:0.73 11:0.17 )        (  )   
    (0.67,0.0)        Natural_monuments_of_Japan        ( 4:0.67 )        (  )   
    (0.62,0.0)        Animals_described_in_1834        ( 4:0.62 11:0.16 15:0.2 )        (  )   
    (0.62,0.0)        Urban_animals        ( 4:0.62 11:0.3 )        (  )   
    (0.6,0.0)        Lists_of_prehistoric_birds        ( 4:0.6 11:0.35 )        (  )   
    (0.57,0.0)        Carnivorous_animals        ( 4:0.57 11:0.43 )        (  )   
    (0.41,0.0)        Scavengers        ( 4:0.41 11:0.41 )        (  )   
    (0.27,0.1)        Lists_of_birds        ( 4:0.27 11:0.54 28:0.15 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.1 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.07 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.35,0.0)        Invasive_animal_species        ( 4:0.35 11:0.49 )        (  )   
    (0.32,0.0)        Domesticated_birds        ( 4:0.32 11:0.15 48:0.3 )        (  )   
    (0.32,0.0)        Tool-using_species        ( 4:0.32 11:0.34 )        (  6:0.17 11:0.3 17:0.11 18:0.11 23:0.02 25:0.01 26:0.02 28:0.03 38:0.01 48:0.18 )   
       
    Best topcats   
       
    Keywords   
    anim:5.0 bird:5.0 list:3.0 natur:2.0 speci:2.0 japan:1.0 cave:1.0 controversi:1.0 tool:1.0 domest:1.0 carnivor:1.0 substanc:1.0 falconri:1.0 bermuda:1.0 scaveng:1.0    
       
    ============Cluster 5============   
    20 best categories   
    (0.86,0.99)        Penske        ( 5:0.86 19:0.14 )        (  5:0.99 )   
    (0.9,0.85)        Auto_racing_trophies_and_awards        ( 5:0.9 )        (  0:0.02 5:0.85 46:0.04 49:0.04 )   
    (0.78,0.54)        Horse_racing_museums_and_halls_of_fame        ( 5:0.78 49:0.12 )        (  5:0.54 9:0.02 24:0.01 32:0.01 36:0.03 38:0.02 40:0.03 45:0.02 46:0.01 49:0.01 )   
    (0.86,0.45)        Horse_racing_awards        ( 5:0.86 )        (  2:0.02 5:0.45 9:0.01 12:0.01 14:0.01 20:0.02 22:0.01 24:0.01 28:0.01 30:0.01 32:0.02 34:0.01 36:0.03 38:0.02 40:0.01 41:0.01 42:0.01 45:0.02 46:0.01 49:0.02 )   
    (0.69,0.48)        Auto_racing_by_type        ( 5:0.69 19:0.16 )        (  0:0.01 5:0.48 6:0.02 8:0.02 12:0.02 19:0.13 23:0.02 25:0.03 27:0.03 28:0.01 29:0.03 49:0.02 )   
    (0.8,0.35)        Auto_races        ( 5:0.8 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.35 6:0.01 7:0.01 8:0.01 9:0.01 10:0.02 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.03 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.02 29:0.02 30:0.01 31:0.01 32:0.01 33:0.03 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.03 )   
    (0.99,0.0)        NASCAR_trophies_and_awards        ( 5:0.99 )        (  )   
    (0.99,0.0)        Lists_of_auto_racing_people        ( 5:0.99 )        (  )   
    (0.99,0.0)        Penske_Racing        ( 5:0.99 )        (  )   
    (0.99,0.0)        NASCAR_controversies        ( 5:0.99 )        (  )   
    (0.99,0.0)        NASCAR_terminology        ( 5:0.99 )        (  )   
    (0.98,0.0)        Motorcycle_sport        ( 5:0.98 )        (  )   
    (0.97,0.0)        Defunct_NASCAR_teams        ( 5:0.97 )        (  )   
    (0.97,0.0)        Formula_One_related_lists        ( 5:0.97 )        (  )   
    (0.97,0.0)        Horse_racing_in_France        ( 5:0.97 )        (  )   
    (0.96,0.0)        Endurance_motor_racing        ( 5:0.96 )        (  )   
    (0.96,0.0)        McLaren_Autosport_BRDC_Award_nominees        ( 5:0.96 )        (  )   
    (0.95,0.0)        Meydan_Racecourse        ( 5:0.95 )        (  )   
    (0.94,0.0)        Sport_deaths_in_South_Africa        ( 5:0.94 )        (  )   
    (0.94,0.0)        Doping_cases_in_auto_racing        ( 5:0.94 )        (  )   
       
    Best topcats   
       
    Keywords   
    race:66.0 sport:39.0 event:28.0 establish:24.0 recur:24.0 hor:21.0 cycl:13.0 car:13.0 auto:13.0 unit:11.0 death:10.0 motorsport:10.0 winner:10.0 motorcycl:9.0 award:9.0    
       
    ============Cluster 6============   
    20 best categories   
    (0.9,0.99)        Intercompany_crossovers        ( 6:0.9 )        (  6:0.99 )   
    (0.88,0.71)        Fictional_dimensions        ( 6:0.88 )        (  6:0.71 8:0.01 20:0.04 )   
    (0.82,0.67)        Fictional_scientists        ( 6:0.82 )        (  2:0.01 6:0.67 17:0.01 20:0.02 25:0.02 32:0.09 38:0.01 40:0.01 )   
    (0.84,0.61)        Fictional_war_veterans        ( 6:0.84 )        (  6:0.61 20:0.02 25:0.04 27:0.04 32:0.25 38:0.02 )   
    (0.74,0.67)        Fictional_robots        ( 6:0.74 )        (  6:0.67 21:0.01 25:0.03 27:0.07 32:0.01 38:0.03 44:0.03 )   
    (0.88,0.39)        Fictional_vehicles        ( 6:0.88 )        (  6:0.39 19:0.03 20:0.01 21:0.01 23:0.01 24:0.02 25:0.04 27:0.02 32:0.02 33:0.02 36:0.02 38:0.06 41:0.01 43:0.01 )   
    (0.45,0.78)        Silver_ages        ( 6:0.45 20:0.2 26:0.22 39:0.12 )        (  6:0.78 20:0.21 )   
    (0.83,0.35)        Film_characters        ( 6:0.83 )        (  6:0.35 20:0.05 25:0.02 27:0.02 31:0.02 32:0.08 38:0.16 )   
    (1.0,0.0)        DC_Comics_robots        ( 6:1.0 )        (  )   
    (1.0,0.0)        Fictional_Holocaust_survivors        ( 6:1.0 )        (  )   
    (1.0,0.0)        Thor_%28Marvel_Comics%29        ( 6:1.0 )        (  )   
    (1.0,0.0)        Fictional_roboticists        ( 6:1.0 )        (  )   
    (0.99,0.0)        Marvel_Comics_angels        ( 6:0.99 )        (  )   
    (0.99,0.0)        DC_Comics_demons        ( 6:0.99 )        (  )   
    (0.99,0.0)        Fictional_competitive_swimmers        ( 6:0.99 )        (  )   
    (0.99,0.0)        Spider-Man:_The_Animated_Series_episodes        ( 6:0.99 )        (  )   
    (0.99,0.0)        1950s_comics        ( 6:0.99 )        (  )   
    (0.99,0.0)        Characters_created_by_David_Michelinie        ( 6:0.99 )        (  )   
    (0.99,0.0)        TransMetals_II        ( 6:0.99 )        (  )   
    (0.99,0.0)        Transmetals        ( 6:0.99 )        (  )   
       
    Best topcats   
    (0.24,0.0)        Fiction        ( 6:0.24 20:0.3 38:0.12 )        (  )   
       
    Keywords   
    fiction:298.0 comic:100.0 charact:78.0 novel:46.0 seri:38.0 episod:31.0 film:26.0 star:24.0 book:21.0 war:20.0 list:17.0 trek:16.0 locat:15.0 televi:13.0 tale:13.0    
       
    ============Cluster 7============   
    20 best categories   
    (1.0,0.0)        Regions_of_Slovakia        ( 7:1.0 )        (  )   
    (0.99,0.0)        Subdivisions_of_Bosnia_and_Herzegovina        ( 7:0.99 )        (  )   
    (0.99,0.0)        Regions_of_the_Czech_Republic        ( 7:0.99 )        (  )   
    (0.99,0.0)        Geography_of_Slovakia        ( 7:0.99 )        (  )   
    (0.98,0.0)        Subdivisions_of_Estonia        ( 7:0.98 )        (  )   
    (0.97,0.0)        Administrative_divisions_of_the_federal_subjects_of_Russia        ( 7:0.97 )        (  )   
    (0.97,0.0)        Subdivisions_of_Madagascar        ( 7:0.97 )        (  )   
    (0.96,0.0)        Fourth-level_administrative_country_subdivisions        ( 7:0.96 )        (  )   
    (0.96,0.0)        1266_establishments        ( 7:0.96 )        (  )   
    (0.95,0.0)        Geography_of_Estonia        ( 7:0.95 )        (  )   
    (0.94,0.0)        Subdivisions_of_Mali        ( 7:0.94 )        (  )   
    (0.93,0.0)        Geography_of_the_Czech_Republic        ( 7:0.93 )        (  )   
    (0.93,0.0)        France-related_lists        ( 7:0.93 )        (  )   
    (0.92,0.0)        Districts_of_Latvia        ( 7:0.92 )        (  )   
    (0.91,0.0)        Municipalities_by_country        ( 7:0.91 )        (  )   
    (0.89,0.0)        Subdivisions_of_France        ( 7:0.89 )        (  )   
    (0.87,0.0)        Provinces_of_Greece        ( 7:0.87 39:0.11 )        (  )   
    (0.86,0.0)        Geography_of_Kyrgyzstan        ( 7:0.86 )        (  )   
    (0.85,0.0)        Regions_of_Mali        ( 7:0.85 28:0.12 )        (  )   
    (0.85,0.0)        Former_federal_subjects_of_Russia        ( 7:0.85 )        (  )   
       
    Best topcats   
       
    Keywords   
    subdivi:58.0 list:38.0 relat:31.0 geographi:27.0 region:27.0 countri:20.0 histori:13.0 former:11.0 herzegovina:10.0 poland:10.0 bosnia:10.0 peopl:9.0 societi:8.0 republ:8.0 park:7.0    
       
    ============Cluster 8============   
    20 best categories   
    (0.99,0.87)        Optometry_schools        ( 8:0.99 )        (  8:0.87 33:0.05 36:0.05 )   
    (0.59,0.9)        Management_education        ( 8:0.59 18:0.33 )        (  8:0.9 9:0.02 13:0.01 17:0.01 19:0.05 )   
    (0.83,0.66)        Alternative_schools        ( 8:0.83 )        (  8:0.66 12:0.02 13:0.01 17:0.02 18:0.02 23:0.01 29:0.01 35:0.01 49:0.03 )   
    (0.62,0.73)        Association_of_Independent_Technological_Universities        ( 8:0.62 )        (  2:0.04 3:0.01 8:0.73 20:0.03 30:0.02 49:0.16 )   
    (0.38,0.95)        Public_health_education        ( 8:0.38 18:0.43 48:0.13 )        (  8:0.95 49:0.04 )   
    (0.59,0.62)        ETH_Institutes        ( 8:0.59 17:0.33 )        (  7:0.01 8:0.62 17:0.36 )   
    (0.64,0.56)        Deaf_education        ( 8:0.64 26:0.21 )        (  8:0.56 9:0.03 12:0.01 18:0.02 20:0.04 26:0.23 30:0.03 46:0.01 48:0.01 49:0.03 )   
    (0.84,0.36)        Osteopathic_medicine        ( 8:0.84 )        (  8:0.36 12:0.02 17:0.01 20:0.02 23:0.01 30:0.03 32:0.03 36:0.03 38:0.01 46:0.11 48:0.08 )   
    (0.55,0.63)        School_qualifications        ( 8:0.55 18:0.16 26:0.18 )        (  8:0.63 13:0.03 18:0.01 23:0.04 26:0.06 28:0.03 )   
    (0.61,0.55)        University_and_college_admissions        ( 8:0.61 18:0.23 23:0.14 )        (  0:0.03 8:0.55 18:0.29 20:0.06 30:0.04 )   
    (0.46,0.7)        Applied_learning        ( 8:0.46 17:0.14 18:0.11 23:0.25 )        (  8:0.7 14:0.02 17:0.05 18:0.05 20:0.11 33:0.03 47:0.03 )   
    (0.64,0.52)        Music_education_organizations        ( 8:0.64 31:0.27 )        (  8:0.52 31:0.4 36:0.02 43:0.05 )   
    (0.61,0.46)        Education-related_professional_associations        ( 8:0.61 18:0.28 )        (  8:0.46 18:0.07 20:0.03 30:0.02 31:0.01 36:0.02 42:0.01 47:0.08 )   
    (0.55,0.52)        Educational_qualifications_in_the_United_Kingdom        ( 8:0.55 18:0.1 26:0.15 )        (  8:0.52 23:0.17 26:0.2 33:0.02 36:0.07 )   
    (0.74,0.33)        Social_sciences_organizations        ( 8:0.74 17:0.11 )        (  8:0.33 17:0.17 18:0.11 20:0.05 23:0.01 25:0.01 26:0.04 33:0.03 35:0.02 36:0.02 47:0.02 49:0.02 )   
    (0.82,0.21)        Business_schools        ( 8:0.82 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.21 9:0.02 10:0.02 11:0.02 12:0.02 13:0.03 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.67,0.35)        Engineering_universities_and_colleges        ( 8:0.67 )        (  0:0.01 8:0.35 9:0.03 13:0.03 16:0.01 17:0.02 19:0.01 21:0.02 23:0.01 24:0.01 25:0.01 28:0.02 33:0.07 36:0.02 37:0.01 44:0.03 48:0.01 49:0.02 )   
    (0.73,0.27)        Mathematics_organizations        ( 8:0.73 17:0.22 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.27 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.14 18:0.03 19:0.01 20:0.01 21:0.01 22:0.01 23:0.05 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.02 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.04 48:0.01 49:0.01 )   
    (0.5,0.5)        Educational_charities        ( 8:0.5 18:0.24 20:0.12 )        (  8:0.5 13:0.03 18:0.29 20:0.02 33:0.05 36:0.07 )   
    (0.66,0.33)        Science_education        ( 8:0.66 17:0.12 )        (  8:0.33 13:0.02 17:0.14 18:0.03 20:0.05 23:0.05 25:0.08 33:0.02 36:0.02 48:0.01 49:0.07 )   
       
    Best topcats   
    (0.5,0.0)        Education        ( 8:0.5 18:0.33 23:0.11 )        (  )   
    (0.19,0.1)        Natural_sciences        ( 8:0.19 17:0.36 23:0.16 48:0.21 )        (  8:0.1 11:0.03 12:0.02 17:0.19 18:0.04 23:0.06 24:0.01 26:0.03 28:0.01 35:0.01 48:0.17 49:0.01 )   
    (0.19,0.08)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.19,0.07)        Social_sciences        ( 8:0.19 17:0.32 18:0.24 26:0.16 )        (  6:0.01 7:0.01 8:0.07 17:0.17 18:0.17 20:0.05 21:0.02 23:0.04 26:0.08 39:0.03 42:0.04 48:0.04 49:0.02 )   
    (0.07,0.07)        Business        ( 18:0.68 )        (  8:0.07 12:0.01 17:0.01 18:0.27 19:0.17 20:0.03 23:0.12 25:0.01 30:0.01 33:0.01 38:0.02 46:0.01 47:0.01 49:0.04 )   
    (0.12,0.0)        Health        ( 8:0.12 18:0.24 48:0.56 )        (  )   
    (0.1,0.0)        Technology        ( 8:0.1 17:0.14 18:0.14 19:0.12 23:0.47 )        (  )   
    (0.07,0.03)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
       
    Keywords   
    educ:203.0 school:118.0 organ:92.0 institut:85.0 unit:77.0 scienc:66.0 state:63.0 research:62.0 univ:55.0 colleg:48.0 technolog:44.0 societi:37.0 associ:35.0 health:26.0 base:26.0    
       
    ============Cluster 9============   
    20 best categories   
    (0.73,0.37)        1632        ( 9:0.73 36:0.16 )        (  0:0.02 9:0.37 14:0.05 21:0.5 35:0.04 )   
    (0.99,0.0)        580s_establishments        ( 9:0.99 )        (  )   
    (0.98,0.0)        Quadratura_painters        ( 9:0.98 )        (  )   
    (0.61,0.36)        1631        ( 9:0.61 36:0.28 )        (  9:0.36 14:0.1 21:0.5 35:0.01 )   
    (0.96,0.0)        3rd-century_establishments        ( 9:0.96 )        (  )   
    (0.96,0.0)        Romanesque_Road        ( 9:0.96 )        (  )   
    (0.78,0.1)        1568        ( 9:0.78 36:0.14 )        (  9:0.1 14:0.27 21:0.27 36:0.34 )   
    (0.87,0.0)        Painters_of_ruins        ( 9:0.87 )        (  )   
    (0.81,0.04)        1677        ( 9:0.81 36:0.15 )        (  9:0.04 14:0.17 21:0.61 35:0.15 37:0.02 )   
    (0.81,0.02)        1548        ( 9:0.81 36:0.11 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.8,0.02)        1734        ( 9:0.8 36:0.14 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.82,0.0)        1753        ( 9:0.82 36:0.11 )        (  )   
    (0.8,0.0)        1766        ( 9:0.8 36:0.16 )        (  )   
    (0.77,0.02)        1564        ( 9:0.77 20:0.11 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.78,0.0)        1736        ( 9:0.78 36:0.12 )        (  )   
    (0.73,0.03)        1672        ( 9:0.73 36:0.17 )        (  9:0.03 21:0.6 24:0.02 35:0.13 36:0.2 )   
    (0.76,0.0)        1737        ( 9:0.76 36:0.15 )        (  )   
    (0.76,0.0)        French_book_and_manuscript_collectors        ( 9:0.76 14:0.13 )        (  )   
    (0.76,0.0)        Prix_de_Rome_for_sculpture        ( 9:0.76 49:0.14 )        (  )   
    (0.76,0.0)        1637        ( 9:0.76 36:0.17 )        (  )   
       
    Best topcats   
       
    Keywords   
    french:26.0 histori:25.0 art:20.0 romanian:18.0 militari:16.0 italian:16.0 german:14.0 germani:13.0 franc:13.0 architect:13.0 writer:12.0 austrian:11.0 peopl:10.0 renaiss:10.0 architectur:10.0    
       
    ============Cluster 10============   
    20 best categories   
    (0.92,0.16)        Science_and_technology_in_Slovenia        ( 10:0.92 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.16 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (1.0,0.0)        Near-Earth_object_tracking        ( 10:1.0 )        (  )   
    (1.0,0.0)        Asteroid_surveys        ( 10:1.0 )        (  )   
    (1.0,0.0)        Astronomical_observatories_in_Slovenia        ( 10:1.0 )        (  )   
    (1.0,0.0)        Discoveries_by_Kin_Endate        ( 10:1.0 )        (  )   
    (1.0,0.0)        Astronomical_observatories_in_the_Czech_Republic        ( 10:1.0 )        (  )   
    (0.99,0.0)        Discoveries_by_Henri_Debehogne        ( 10:0.99 )        (  )   
    (0.99,0.0)        French_Polynesian_sportspeople        ( 10:0.99 )        (  )   
    (0.99,0.0)        Astronomical_observatories_in_Ukraine        ( 10:0.99 )        (  )   
    (0.99,0.0)        Astronomical_surveys        ( 10:0.99 )        (  )   
    (0.99,0.0)        Astronomical_observatories_in_Hungary        ( 10:0.99 )        (  )   
    (0.99,0.0)        Astronomical_observatories_in_China        ( 10:0.99 )        (  )   
    (0.99,0.0)        Astronomical_observatories_in_Japan        ( 10:0.99 )        (  )   
    (0.98,0.0)        Discoveries_by_Robert_H._McNaught        ( 10:0.98 )        (  )   
    (0.98,0.0)        Discoveries_by_Freimut_B%C3%B6rngen        ( 10:0.98 )        (  )   
    (0.98,0.0)        Discoveries_by_Lyudmila_Zhuravlyova        ( 10:0.98 )        (  )   
    (0.98,0.0)        Discoveries_by_Paul_G._Comba        ( 10:0.98 )        (  )   
    (0.98,0.0)        Astronomical_observatories_built_in_the_Soviet_Union        ( 10:0.98 )        (  )   
    (0.98,0.0)        Discoveries_by_Kazuro_Watanabe        ( 10:0.98 )        (  )   
    (0.97,0.0)        Discoveries_by_Lyudmila_Chernykh        ( 10:0.97 )        (  )   
       
    Best topcats   
       
    Keywords   
    discoveri:30.0 astronom:19.0 observatori:18.0 tenni:8.0 sport:5.0 scienc:4.0 sportspeopl:3.0 august:3.0 establish:2.0 survei:2.0 houten:2.0 event:2.0 organi:2.0 tournament:2.0 helin:2.0    
       
    ============Cluster 11============   
    20 best categories   
    (0.73,0.93)        Zoological_nomenclature        ( 11:0.73 )        (  11:0.93 23:0.01 42:0.04 )   
    (0.68,0.48)        Megafauna        ( 11:0.68 )        (  4:0.02 6:0.1 11:0.48 12:0.02 18:0.04 24:0.01 26:0.02 28:0.02 38:0.01 39:0.06 48:0.02 49:0.02 )   
    (0.73,0.39)        Botanical_nomenclature        ( 11:0.73 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.02 9:0.02 10:0.01 11:0.39 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.02 18:0.02 19:0.01 20:0.01 21:0.01 22:0.01 23:0.03 24:0.01 25:0.01 26:0.02 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.02 49:0.03 )   
    (0.46,0.64)        Plant_reproduction        ( 11:0.46 48:0.48 )        (  11:0.64 18:0.02 48:0.32 )   
    (0.25,0.78)        Biodiversity_databases        ( 8:0.11 11:0.25 17:0.15 23:0.43 )        (  11:0.78 17:0.02 18:0.02 23:0.11 42:0.02 49:0.03 )   
    (0.65,0.37)        Biology_terminology        ( 11:0.65 48:0.16 )        (  4:0.02 11:0.37 12:0.01 17:0.02 18:0.04 23:0.04 26:0.05 28:0.01 39:0.01 48:0.29 )   
    (0.37,0.63)        Pests        ( 11:0.37 48:0.58 )        (  6:0.03 11:0.63 18:0.04 19:0.02 26:0.03 48:0.23 )   
    (0.99,0.0)        Groundcovers        ( 11:0.99 )        (  )   
    (0.99,0.0)        Succulent_plants        ( 11:0.99 )        (  )   
    (0.99,0.0)        Molluscs        ( 11:0.99 )        (  )   
    (0.98,0.0)        Tumbleweeds        ( 11:0.98 )        (  )   
    (0.98,0.0)        Bird_food_plants        ( 11:0.98 )        (  )   
    (0.98,0.0)        Night-blooming_plants        ( 11:0.98 )        (  )   
    (0.98,0.0)        Cave_organisms        ( 11:0.98 )        (  )   
    (0.98,0.0)        Bats        ( 11:0.98 )        (  )   
    (0.97,0.0)        Angiosperms        ( 11:0.97 )        (  )   
    (0.97,0.0)        Grasses        ( 11:0.97 )        (  )   
    (0.97,0.0)        Spring_ephemerals        ( 11:0.97 )        (  )   
    (0.96,0.0)        Natural_history_of_Venezuela        ( 11:0.96 )        (  )   
    (0.96,0.0)        Lawn_grasses        ( 11:0.96 )        (  )   
       
    Best topcats   
       
    Keywords   
    plant:42.0 anim:24.0 speci:20.0 list:19.0 extinct:14.0 natur:12.0 conserv:12.0 forest:11.0 botanist:11.0 ecolog:11.0 histori:10.0 biologi:9.0 activ:9.0 america:8.0 fossil:8.0    
       
    ============Cluster 12============   
    20 best categories   
    (0.99,0.0)        National_Scenic_Areas        ( 12:0.99 )        (  )   
    (0.97,0.0)        Protected_areas_established_in_1921        ( 12:0.97 )        (  )   
    (0.96,0.0)        Protected_areas_established_in_1902        ( 12:0.96 )        (  )   
    (0.95,0.0)        Protected_areas_established_in_1905        ( 12:0.95 )        (  )   
    (0.95,0.0)        Protected_areas_established_in_1943        ( 12:0.95 )        (  )   
    (0.94,0.0)        Protected_areas_established_in_1949        ( 12:0.94 )        (  )   
    (0.94,0.0)        Protected_areas_established_in_1923        ( 12:0.94 )        (  )   
    (0.94,0.0)        Protected_areas_established_in_1908        ( 12:0.94 )        (  )   
    (0.94,0.0)        Colorado_River_Storage_Project        ( 12:0.94 )        (  )   
    (0.94,0.0)        Protected_areas_established_in_1945        ( 12:0.94 )        (  )   
    (0.94,0.0)        Protected_areas_established_in_1903        ( 12:0.94 )        (  )   
    (0.93,0.0)        Protected_areas_established_in_1944        ( 12:0.93 )        (  )   
    (0.93,0.0)        Protected_areas_established_in_1909        ( 12:0.93 )        (  )   
    (0.93,0.0)        Protected_areas_established_in_1933        ( 12:0.93 )        (  )   
    (0.93,0.0)        Former_rivers        ( 12:0.93 )        (  )   
    (0.92,0.0)        Protected_areas_established_in_1922        ( 12:0.92 )        (  )   
    (0.91,0.0)        Monadnocks        ( 12:0.91 )        (  )   
    (0.91,0.0)        IUCN_Category_Ib        ( 12:0.91 )        (  )   
    (0.91,0.0)        State_parks        ( 12:0.91 )        (  )   
    (0.9,0.0)        Protected_areas_established_in_1929        ( 12:0.9 )        (  )   
       
    Best topcats   
       
    Keywords   
    area:111.0 protect:105.0 establish:102.0 state:44.0 unit:37.0 nation:32.0 list:25.0 park:23.0 lake:11.0 north:11.0 reserv:10.0 river:10.0 america:9.0 biospher:9.0 geographi:9.0    
       
    ============Cluster 13============   
    20 best categories   
    (0.7,0.72)        Sikh_places        ( 13:0.7 )        (  13:0.72 39:0.14 49:0.12 )   
    (0.4,0.95)        Hindu_temple_architecture        ( 13:0.4 39:0.31 49:0.28 )        (  13:0.95 43:0.03 )   
    (0.51,0.62)        Indic_literature_societies        ( 13:0.51 20:0.39 )        (  8:0.05 13:0.62 20:0.31 )   
    (0.57,0.54)        Ramayana        ( 13:0.57 20:0.1 39:0.31 )        (  13:0.54 14:0.06 18:0.02 20:0.1 26:0.01 37:0.02 38:0.03 39:0.17 49:0.01 )   
    (0.47,0.64)        Telugu_literature        ( 13:0.47 20:0.43 )        (  13:0.64 20:0.29 29:0.04 38:0.03 )   
    (0.98,0.0)        Divisional_Secretariats_of_Sri_Lanka        ( 13:0.98 )        (  )   
    (0.98,0.0)        Hindu_surnames        ( 13:0.98 )        (  )   
    (0.47,0.51)        Bhakti_movement        ( 13:0.47 39:0.35 )        (  13:0.51 18:0.01 20:0.03 26:0.01 39:0.25 )   
    (0.95,0.0)        Demographics_of_Pakistan        ( 13:0.95 )        (  )   
    (0.95,0.0)        Hindu_cave_temples        ( 13:0.95 )        (  )   
    (0.94,0.0)        Social_groups_of_Sri_Lanka        ( 13:0.94 )        (  )   
    (0.93,0.0)        Sikh_Gems        ( 13:0.93 )        (  )   
    (0.92,0.0)        Chishti_Order        ( 13:0.92 )        (  )   
    (0.91,0.0)        Indian_families        ( 13:0.91 )        (  )   
    (0.6,0.31)        Hindu_temples        ( 13:0.6 39:0.27 49:0.13 )        (  0:0.01 1:0.01 2:0.01 3:0.02 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.31 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.06 40:0.01 41:0.01 42:0.01 43:0.02 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.07 )   
    (0.89,0.0)        Pashto_poets        ( 13:0.89 )        (  )   
    (0.88,0.0)        Gard%C4%93z%C4%AB_Sadaat        ( 13:0.88 )        (  )   
    (0.49,0.36)        Kannada_literature        ( 13:0.49 20:0.24 26:0.1 39:0.16 )        (  8:0.02 13:0.36 17:0.01 20:0.22 26:0.02 39:0.02 )   
    (0.84,0.0)        Sindhi-language_poets        ( 13:0.84 20:0.11 )        (  )   
    (0.66,0.18)        Religious_groups        ( 13:0.66 17:0.12 39:0.13 )        (  8:0.02 13:0.18 14:0.01 17:0.02 18:0.14 20:0.02 21:0.02 26:0.04 28:0.01 35:0.07 38:0.02 39:0.11 43:0.01 47:0.01 49:0.01 )   
       
    Best topcats   
       
    Keywords   
    india:53.0 indian:53.0 peopl:41.0 poet:38.0 writer:37.0 literatur:37.0 hindu:35.0 islam:29.0 histori:28.0 sri:26.0 languag:25.0 pakistan:25.0 pakistani:20.0 militari:18.0 relat:18.0    
       
    ============Cluster 14============   
    20 best categories   
    (1.0,0.0)        1201_disestablishments        ( 14:1.0 )        (  )   
    (1.0,0.0)        History_of_France_by_location        ( 14:1.0 )        (  )   
    (1.0,0.0)        11th-century_conflicts        ( 14:1.0 )        (  )   
    (1.0,0.0)        10th-century_disestablishments        ( 14:1.0 )        (  )   
    (0.99,0.0)        Visigothic_Hispania        ( 14:0.99 )        (  )   
    (0.99,0.0)        History_of_C%C3%B3rdoba,_Spain        ( 14:0.99 )        (  )   
    (0.99,0.0)        933_births        ( 14:0.99 )        (  )   
    (0.99,0.0)        5th-century_Arian_Christians        ( 14:0.99 )        (  )   
    (0.99,0.0)        Burgundians        ( 14:0.99 )        (  )   
    (0.97,0.0)        History_of_the_Byzantine_Empire        ( 14:0.97 )        (  )   
    (0.97,0.0)        Gepids        ( 14:0.97 )        (  )   
    (0.97,0.0)        13th_century_in_the_Byzantine_Empire        ( 14:0.97 )        (  )   
    (0.96,0.0)        Sueves        ( 14:0.96 )        (  )   
    (0.95,0.0)        14th-century_disestablishments        ( 14:0.95 )        (  )   
    (0.95,0.0)        History_of_Asturias        ( 14:0.95 )        (  )   
    (0.95,0.0)        Conflicts_in_1071        ( 14:0.95 )        (  )   
    (0.65,0.31)        National_histories        ( 14:0.65 39:0.12 )        (  7:0.03 13:0.07 14:0.31 18:0.14 21:0.07 24:0.07 26:0.04 35:0.03 37:0.08 39:0.09 47:0.03 49:0.02 )   
    (0.95,0.0)        4_BC        ( 14:0.95 )        (  )   
    (0.95,0.0)        843        ( 14:0.95 )        (  )   
    (0.94,0.0)        880s_establishments        ( 14:0.94 )        (  )   
       
    Best topcats   
       
    Keywords   
    histori:117.0 centuri:59.0 conflict:45.0 peopl:33.0 empir:24.0 militari:20.0 war:18.0 involv:16.0 ancient:14.0 ottoman:14.0 establish:13.0 byzantin:13.0 disestablish:12.0 mediev:11.0 former:10.0    
       
    ============Cluster 15============   
    20 best categories   
    (1.0,0.0)        Tavricheskaya_Art_School_alumni        ( 15:1.0 )        (  )   
    (0.75,0.0)        Space_lists        ( 15:0.75 24:0.23 )        (  )   
    (0.61,0.0)        Sport_in_Dagestan        ( 15:0.61 16:0.32 )        (  )   
    (0.47,0.0)        Landscape_artists        ( 9:0.13 15:0.47 40:0.12 )        (  )   
    (0.42,0.0)        FC_Dinamo_Sokhumi_players        ( 15:0.42 16:0.57 )        (  )   
    (0.17,0.25)        Constructivist_architecture        ( 15:0.17 49:0.7 )        (  9:0.02 15:0.25 17:0.14 19:0.02 20:0.06 49:0.49 )   
    (0.41,0.0)        Military_satellites        ( 15:0.41 24:0.55 )        (  )   
    (0.41,0.0)        Footballers_from_Abkhazia        ( 15:0.41 16:0.58 )        (  )   
    (0.38,0.0)        Ukrainian_architects        ( 15:0.38 49:0.48 )        (  )   
    (0.38,0.0)        Scientists_from_Georgia_%28country%29        ( 15:0.38 17:0.46 )        (  )   
    (0.21,0.14)        Azerbaijani_literature        ( 13:0.25 15:0.21 20:0.38 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.03 9:0.01 10:0.01 11:0.01 12:0.01 13:0.09 14:0.01 15:0.14 16:0.01 17:0.02 18:0.01 19:0.01 20:0.22 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.03 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.04 48:0.01 49:0.01 )   
    (0.31,0.0)        Plesetsk_Cosmodrome        ( 15:0.31 24:0.66 )        (  )   
       
    Best topcats   
       
    Keywords   
    from:2.0 sport:1.0 constructivist:1.0 tavricheskaya:1.0 militari:1.0 georgia:1.0 sokhumi:1.0 literatur:1.0 dagestan:1.0 space:1.0 alumni:1.0 school:1.0 countri:1.0 azerbaijani:1.0 footbal:1.0    
       
    ============Cluster 16============   
    20 best categories   
    (0.99,0.07)        Sport_in_Cyprus        ( 16:0.99 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.07 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.63,0.42)        Sport_in_Tehran        ( 13:0.26 16:0.63 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.1 14:0.01 15:0.01 16:0.42 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.71,0.3)        Association_football-related_lists        ( 16:0.71 29:0.16 )        (  0:0.18 3:0.05 7:0.02 16:0.3 19:0.01 22:0.04 23:0.01 28:0.02 29:0.07 46:0.01 47:0.01 49:0.03 )   
    (1.0,0.0)        Sport_in_Nicosia        ( 16:1.0 )        (  )   
    (0.99,0.0)        AC_Omonia        ( 16:0.99 )        (  )   
    (0.99,0.0)        Olympiakos_Nicosia        ( 16:0.99 )        (  )   
    (0.99,0.0)        PFC_Levski_Sofia        ( 16:0.99 )        (  )   
    (0.99,0.0)        Slavia_Sofia        ( 16:0.99 )        (  )   
    (0.98,0.0)        FC_Dinamo_Bucure%C5%9Fti        ( 16:0.98 )        (  )   
    (0.98,0.0)        Steaua_Bucure%C5%9Fti        ( 16:0.98 )        (  )   
    (0.98,0.0)        Football_in_Monaco        ( 16:0.98 )        (  )   
    (0.97,0.0)        Lokomotiv_Sofia        ( 16:0.97 )        (  )   
    (0.45,0.47)        Association_football_terminology        ( 0:0.29 16:0.45 )        (  0:0.25 3:0.19 16:0.47 22:0.03 26:0.04 45:0.01 )   
    (0.91,0.0)        Levski_Sofia        ( 16:0.91 )        (  )   
    (0.91,0.0)        Al-Ittihad_Tripoli_players        ( 16:0.91 )        (  )   
    (0.9,0.0)        Sports_teams_in_Portugal        ( 16:0.9 )        (  )   
    (0.9,0.0)        2012_disestablishments        ( 16:0.9 )        (  )   
    (0.89,0.0)        Sport_in_Bucharest        ( 16:0.89 )        (  )   
    (0.86,0.0)        Sport_in_Tirana        ( 7:0.13 16:0.86 )        (  )   
    (0.86,0.0)        Sport_in_N%C3%A4rke        ( 16:0.86 )        (  )   
       
    Best topcats   
       
    Keywords   
    sport:118.0 footbal:41.0 associ:26.0 team:21.0 nation:18.0 club:9.0 bodi:6.0 germani:6.0 award:6.0 govern:6.0 list:6.0 trophi:5.0 basketb:5.0 venu:4.0 peopl:4.0    
       
    ============Cluster 17============   
    20 best categories   
    (1.0,0.98)        Logical_positivism        ( 17:1.0 )        (  9:0.02 17:0.98 )   
    (0.78,0.84)        Evolutionary_psychology        ( 17:0.78 48:0.1 )        (  17:0.84 20:0.1 32:0.03 )   
    (0.76,0.78)        Postmodern_theory        ( 17:0.76 20:0.11 )        (  8:0.01 17:0.78 18:0.03 20:0.11 23:0.04 26:0.02 )   
    (0.88,0.54)        Positivism        ( 17:0.88 )        (  3:0.05 9:0.02 17:0.54 18:0.12 20:0.08 22:0.03 30:0.01 36:0.06 47:0.08 )   
    (0.54,0.83)        Philosophy_education        ( 8:0.35 17:0.54 )        (  8:0.02 17:0.83 20:0.08 30:0.03 36:0.01 47:0.01 )   
    (0.81,0.5)        Science_studies        ( 17:0.81 )        (  8:0.11 17:0.5 18:0.13 20:0.04 23:0.13 36:0.02 39:0.01 48:0.02 )   
    (0.8,0.49)        Philosophy_by_field        ( 17:0.8 )        (  6:0.02 8:0.02 13:0.01 17:0.49 18:0.1 20:0.02 23:0.06 26:0.04 31:0.01 39:0.09 48:0.01 )   
    (0.71,0.57)        Chemistry_awards        ( 17:0.71 )        (  8:0.06 17:0.57 19:0.01 23:0.02 30:0.04 36:0.04 40:0.06 48:0.04 )   
    (0.62,0.65)        Biology_theories        ( 17:0.62 48:0.36 )        (  11:0.13 17:0.65 20:0.05 36:0.03 39:0.03 48:0.1 )   
    (0.78,0.47)        Philosophy_by_era        ( 17:0.78 39:0.18 )        (  8:0.01 9:0.01 17:0.47 20:0.01 26:0.02 36:0.02 39:0.1 )   
    (0.76,0.49)        Metaphilosophy        ( 13:0.17 17:0.76 )        (  13:0.02 17:0.49 18:0.03 23:0.17 26:0.01 39:0.08 49:0.02 )   
    (0.83,0.39)        Psychological_schools        ( 17:0.83 48:0.12 )        (  6:0.02 8:0.03 17:0.39 18:0.04 20:0.02 23:0.04 39:0.01 41:0.01 48:0.08 )   
    (0.73,0.48)        Physics_awards        ( 17:0.73 )        (  3:0.01 8:0.01 9:0.01 17:0.48 23:0.05 30:0.02 32:0.01 36:0.01 40:0.05 48:0.01 )   
    (0.74,0.46)        Mathematics_literature        ( 17:0.74 23:0.2 )        (  9:0.01 13:0.01 17:0.46 20:0.05 23:0.21 39:0.1 )   
    (0.68,0.51)        Philosophy_of_mathematics        ( 17:0.68 23:0.24 )        (  17:0.51 23:0.06 31:0.02 39:0.17 )   
    (0.36,0.82)        Geography_awards_and_competitions        ( 8:0.36 17:0.36 29:0.19 )        (  7:0.03 8:0.05 17:0.82 20:0.02 40:0.04 )   
    (0.76,0.4)        Physical_chemists        ( 17:0.76 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.03 9:0.02 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.4 18:0.01 19:0.03 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.02 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.02 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.05 49:0.01 )   
    (0.45,0.7)        Cultural_anthropologists        ( 8:0.14 17:0.45 20:0.34 )        (  8:0.14 17:0.7 18:0.02 20:0.1 39:0.01 )   
    (0.69,0.45)        Jewish_scientists        ( 17:0.69 )        (  8:0.01 14:0.01 17:0.45 20:0.03 22:0.01 35:0.14 36:0.01 39:0.04 )   
    (0.7,0.43)        Africana_philosophy        ( 17:0.7 20:0.23 )        (  13:0.01 14:0.01 17:0.43 20:0.4 28:0.13 )   
       
    Best topcats   
    (0.43,0.22)        Thought        ( 17:0.43 18:0.31 23:0.14 )        (  6:0.03 8:0.01 17:0.22 18:0.16 20:0.04 23:0.14 26:0.04 37:0.02 39:0.06 41:0.01 48:0.05 )   
    (0.61,0.0)        Abstraction        ( 17:0.61 23:0.26 )        (  )   
    (0.59,0.0)        Science        ( 17:0.59 23:0.18 48:0.11 )        (  )   
    (0.36,0.19)        Natural_sciences        ( 8:0.19 17:0.36 23:0.16 48:0.21 )        (  8:0.1 11:0.03 12:0.02 17:0.19 18:0.04 23:0.06 24:0.01 26:0.03 28:0.01 35:0.01 48:0.17 49:0.01 )   
    (0.22,0.33)        Philosophy        ( 17:0.22 18:0.7 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.33 18:0.05 19:0.01 20:0.02 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.03 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.09 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.32,0.17)        Social_sciences        ( 8:0.19 17:0.32 18:0.24 26:0.16 )        (  6:0.01 7:0.01 8:0.07 17:0.17 18:0.17 20:0.05 21:0.02 23:0.04 26:0.08 39:0.03 42:0.04 48:0.04 49:0.02 )   
    (0.4,0.0)        History        ( 17:0.4 18:0.15 39:0.23 )        (  )   
    (0.27,0.12)        Religion        ( 17:0.27 39:0.59 )        (  6:0.02 8:0.03 13:0.05 14:0.02 17:0.12 18:0.1 20:0.03 26:0.04 35:0.01 37:0.01 39:0.3 47:0.01 48:0.01 )   
    (0.35,0.0)        Physics        ( 17:0.35 23:0.5 )        (  )   
    (0.3,0.0)        Mathematics        ( 17:0.3 23:0.69 )        (  )   
    (0.26,0.0)        Biology        ( 17:0.26 48:0.42 )        (  )   
    (0.24,0.0)        Belief        ( 17:0.24 18:0.28 39:0.43 )        (  )   
    (0.17,0.0)        Chemistry        ( 17:0.17 48:0.68 )        (  )   
    (0.05,0.11)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.14,0.0)        Technology        ( 8:0.1 17:0.14 18:0.14 19:0.12 23:0.47 )        (  )   
    (0.05,0.06)        Culture        ( 18:0.81 )        (  6:0.02 8:0.04 11:0.01 12:0.01 17:0.06 18:0.15 19:0.02 20:0.09 23:0.01 25:0.01 26:0.12 37:0.01 38:0.01 39:0.08 43:0.01 47:0.02 48:0.06 49:0.04 )   
       
    Keywords   
    scienc:98.0 philosoph:92.0 scientist:69.0 philosophi:64.0 mathematician:60.0 theori:51.0 book:42.0 histori:41.0 laureat:39.0 theorist:39.0 research:38.0 psycholog:37.0 historian:36.0 mathemat:34.0 journal:34.0    
       
    ============Cluster 18============   
    20 best categories   
    (0.92,0.73)        Human_rights_instruments        ( 18:0.92 )        (  18:0.73 21:0.02 28:0.01 30:0.04 47:0.03 )   
    (0.74,0.8)        Fair_trade        ( 18:0.74 19:0.19 )        (  8:0.03 18:0.8 19:0.07 28:0.02 41:0.01 43:0.04 )   
    (0.89,0.64)        Economic_policy        ( 18:0.89 )        (  8:0.02 17:0.02 18:0.64 19:0.07 21:0.01 23:0.05 30:0.03 33:0.02 37:0.03 47:0.1 )   
    (0.8,0.69)        Foreign_direct_investment        ( 18:0.8 19:0.19 )        (  7:0.16 8:0.01 18:0.69 19:0.04 24:0.03 28:0.03 33:0.02 47:0.02 )   
    (0.83,0.64)        Health_law_in_the_United_Kingdom        ( 18:0.83 33:0.13 )        (  8:0.17 18:0.64 36:0.05 47:0.03 48:0.09 )   
    (0.9,0.57)        Human_rights_by_issue        ( 18:0.9 )        (  8:0.03 17:0.01 18:0.57 20:0.03 21:0.02 23:0.04 26:0.04 30:0.01 47:0.02 48:0.03 49:0.01 )   
    (0.83,0.62)        Social_programs        ( 18:0.83 )        (  8:0.1 17:0.01 18:0.62 23:0.01 33:0.01 47:0.03 48:0.04 49:0.06 )   
    (0.78,0.63)        Sex_crimes        ( 18:0.78 )        (  6:0.01 8:0.01 9:0.04 14:0.02 18:0.63 20:0.06 38:0.02 39:0.01 48:0.04 )   
    (0.6,0.78)        Causes_of_war        ( 18:0.6 21:0.3 )        (  18:0.78 20:0.06 21:0.04 30:0.09 47:0.02 )   
    (0.89,0.48)        Crisis        ( 18:0.89 )        (  12:0.02 18:0.48 19:0.22 23:0.03 30:0.02 40:0.01 48:0.1 49:0.05 )   
    (0.66,0.69)        Healthcare_law        ( 18:0.66 48:0.24 )        (  8:0.1 18:0.69 19:0.01 23:0.03 30:0.04 48:0.1 )   
    (0.83,0.49)        Working_conditions        ( 18:0.83 )        (  14:0.02 18:0.49 19:0.1 21:0.02 22:0.02 23:0.07 25:0.01 26:0.02 35:0.02 39:0.06 48:0.1 )   
    (0.72,0.54)        Human_rights_abuses        ( 18:0.72 )        (  6:0.01 7:0.01 9:0.02 13:0.02 17:0.01 18:0.54 20:0.03 21:0.09 22:0.02 24:0.01 26:0.02 28:0.02 30:0.02 35:0.01 38:0.02 39:0.02 47:0.02 )   
    (0.71,0.55)        Social_issues        ( 18:0.71 )        (  6:0.01 8:0.04 13:0.02 17:0.02 18:0.55 19:0.05 20:0.03 21:0.02 23:0.02 25:0.01 26:0.01 29:0.01 38:0.01 39:0.01 47:0.03 48:0.05 49:0.01 )   
    (0.79,0.46)        Free_market        ( 17:0.11 18:0.79 )        (  8:0.02 17:0.31 18:0.46 20:0.01 37:0.1 47:0.07 )   
    (0.7,0.55)        Employment        ( 18:0.7 )        (  8:0.04 17:0.02 18:0.55 19:0.07 20:0.03 23:0.04 26:0.02 30:0.02 39:0.01 47:0.02 48:0.03 49:0.01 )   
    (0.86,0.37)        Former_communist_economies        ( 18:0.86 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.02 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.05 16:0.01 17:0.02 18:0.37 19:0.01 20:0.02 21:0.02 22:0.01 23:0.01 24:0.01 25:0.01 26:0.03 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.03 48:0.01 49:0.02 )   
    (0.72,0.5)        Organizations_awarded_Nobel_Prizes        ( 18:0.72 )        (  8:0.02 17:0.1 18:0.5 20:0.02 23:0.03 48:0.32 )   
    (0.74,0.45)        Globalism        ( 18:0.74 )        (  8:0.06 9:0.01 17:0.07 18:0.45 20:0.07 25:0.08 30:0.11 32:0.03 47:0.1 )   
    (0.72,0.47)        Laws_of_war        ( 18:0.72 21:0.2 )        (  7:0.02 9:0.01 14:0.01 18:0.47 20:0.02 21:0.32 24:0.06 30:0.01 37:0.02 47:0.02 )   
       
    Best topcats   
    (0.81,0.15)        Culture        ( 18:0.81 )        (  6:0.02 8:0.04 11:0.01 12:0.01 17:0.06 18:0.15 19:0.02 20:0.09 23:0.01 25:0.01 26:0.12 37:0.01 38:0.01 39:0.08 43:0.01 47:0.02 48:0.06 49:0.04 )   
    (0.68,0.27)        Business        ( 18:0.68 )        (  8:0.07 12:0.01 17:0.01 18:0.27 19:0.17 20:0.03 23:0.12 25:0.01 30:0.01 33:0.01 38:0.02 46:0.01 47:0.01 49:0.04 )   
    (0.79,0.0)        Society        ( 18:0.79 )        (  )   
    (0.7,0.05)        Philosophy        ( 17:0.22 18:0.7 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.33 18:0.05 19:0.01 20:0.02 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.03 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.09 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.47,0.18)        Military        ( 18:0.47 21:0.48 )        (  7:0.01 8:0.02 9:0.02 16:0.03 17:0.01 18:0.18 20:0.03 21:0.27 23:0.02 24:0.03 26:0.01 28:0.02 29:0.02 30:0.01 31:0.02 33:0.01 36:0.01 39:0.02 43:0.02 47:0.02 48:0.01 49:0.03 )   
    (0.31,0.16)        Thought        ( 17:0.43 18:0.31 23:0.14 )        (  6:0.03 8:0.01 17:0.22 18:0.16 20:0.04 23:0.14 26:0.04 37:0.02 39:0.06 41:0.01 48:0.05 )   
    (0.24,0.17)        Social_sciences        ( 8:0.19 17:0.32 18:0.24 26:0.16 )        (  6:0.01 7:0.01 8:0.07 17:0.17 18:0.17 20:0.05 21:0.02 23:0.04 26:0.08 39:0.03 42:0.04 48:0.04 49:0.02 )   
    (0.29,0.11)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.33,0.0)        Education        ( 8:0.5 18:0.33 23:0.11 )        (  )   
    (0.29,0.0)        Nature        ( 18:0.29 39:0.21 48:0.2 49:0.11 )        (  )   
    (0.28,0.0)        Belief        ( 17:0.24 18:0.28 39:0.43 )        (  )   
    (0.26,0.0)        Arts        ( 18:0.26 20:0.18 49:0.2 )        (  )   
    (0.24,0.0)        Health        ( 8:0.12 18:0.24 48:0.56 )        (  )   
    (0.19,0.0)        Architecture        ( 18:0.19 23:0.18 49:0.45 )        (  )   
    (0.06,0.1)        Religion        ( 17:0.27 39:0.59 )        (  6:0.02 8:0.03 13:0.05 14:0.02 17:0.12 18:0.1 20:0.03 26:0.04 35:0.01 37:0.01 39:0.3 47:0.01 48:0.01 )   
    (0.15,0.0)        History        ( 17:0.4 18:0.15 39:0.23 )        (  )   
    (0.1,0.05)        Automobiles        ( 18:0.1 19:0.63 )        (  0:0.01 5:0.08 6:0.01 8:0.01 12:0.01 13:0.01 18:0.05 19:0.34 20:0.02 23:0.02 24:0.01 25:0.02 26:0.01 27:0.01 29:0.01 32:0.02 33:0.02 38:0.01 41:0.01 43:0.01 45:0.01 47:0.01 48:0.02 49:0.02 )   
    (0.14,0.0)        Technology        ( 8:0.1 17:0.14 18:0.14 19:0.12 23:0.47 )        (  )   
    (0.09,0.03)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
    (0.07,0.04)        Natural_sciences        ( 8:0.19 17:0.36 23:0.16 48:0.21 )        (  8:0.1 11:0.03 12:0.02 17:0.19 18:0.04 23:0.06 24:0.01 26:0.03 28:0.01 35:0.01 48:0.17 49:0.01 )   
       
    Keywords   
    organ:176.0 unit:121.0 polit:121.0 law:115.0 histori:100.0 econom:99.0 state:92.0 right:70.0 intern:54.0 health:53.0 human:52.0 relat:50.0 war:49.0 militari:48.0 crime:45.0    
       
    ============Cluster 19============   
    20 best categories   
    (0.99,0.92)        Executive_cars        ( 19:0.99 )        (  5:0.08 19:0.92 )   
    (0.92,0.97)        SUVs        ( 19:0.92 )        (  19:0.97 )   
    (0.91,0.98)        Automotive_transmission_technologies        ( 19:0.91 )        (  19:0.98 23:0.02 )   
    (0.86,0.99)        Station_wagons        ( 19:0.86 )        (  19:0.99 )   
    (0.86,0.99)        2010s_automobiles        ( 19:0.86 )        (  19:0.99 )   
    (0.98,0.87)        Automobile_layouts        ( 19:0.98 )        (  5:0.07 6:0.01 19:0.87 )   
    (0.91,0.9)        Compact_executive_cars        ( 19:0.91 )        (  3:0.02 5:0.08 19:0.9 )   
    (0.84,0.95)        2000s_automobiles        ( 19:0.84 )        (  5:0.04 19:0.95 )   
    (0.84,0.94)        1980s_automobiles        ( 19:0.84 )        (  3:0.01 5:0.04 19:0.94 )   
    (0.83,0.95)        1970s_automobiles        ( 19:0.83 )        (  5:0.05 19:0.95 )   
    (0.96,0.81)        Kit_cars        ( 19:0.96 )        (  1:0.01 5:0.12 6:0.01 19:0.81 40:0.02 )   
    (0.88,0.87)        Hatchbacks        ( 19:0.88 )        (  3:0.01 5:0.11 19:0.87 )   
    (0.82,0.92)        1960s_automobiles        ( 19:0.82 )        (  5:0.07 19:0.92 )   
    (0.86,0.89)        Sedans        ( 19:0.86 )        (  3:0.01 5:0.1 19:0.89 )   
    (0.82,0.88)        Convertibles        ( 19:0.82 )        (  5:0.1 6:0.01 19:0.88 )   
    (0.79,0.89)        Automotive_steering_technologies        ( 19:0.79 23:0.15 )        (  5:0.1 19:0.89 )   
    (0.84,0.83)        1950s_automobiles        ( 19:0.84 )        (  5:0.06 19:0.83 )   
    (0.99,0.66)        City_cars        ( 19:0.99 )        (  19:0.66 44:0.01 )   
    (0.91,0.65)        Three-wheeled_motor_vehicles        ( 19:0.91 )        (  13:0.03 19:0.65 33:0.3 )   
    (0.87,0.64)        Pickup_trucks        ( 19:0.87 )        (  6:0.02 19:0.64 44:0.02 )   
       
    Best topcats   
    (0.63,0.34)        Automobiles        ( 18:0.1 19:0.63 )        (  0:0.01 5:0.08 6:0.01 8:0.01 12:0.01 13:0.01 18:0.05 19:0.34 20:0.02 23:0.02 24:0.01 25:0.02 26:0.01 27:0.01 29:0.01 32:0.02 33:0.02 38:0.01 41:0.01 43:0.01 45:0.01 47:0.01 48:0.02 49:0.02 )   
    (0.1,0.17)        Business        ( 18:0.68 )        (  8:0.07 12:0.01 17:0.01 18:0.27 19:0.17 20:0.03 23:0.12 25:0.01 30:0.01 33:0.01 38:0.02 46:0.01 47:0.01 49:0.04 )   
    (0.08,0.05)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.12,0.0)        Technology        ( 8:0.1 17:0.14 18:0.14 19:0.12 23:0.47 )        (  )   
       
    Keywords   
    compani:256.0 vehicl:192.0 engin:68.0 introduc:60.0 car:52.0 manufactur:52.0 list:44.0 automobil:41.0 introduct:39.0 unit:36.0 technolog:35.0 brand:33.0 base:31.0 exchang:30.0 stock:28.0    
       
    ============Cluster 20============   
    20 best categories   
    (0.93,0.83)        Biography_awards        ( 20:0.93 )        (  20:0.83 30:0.11 31:0.02 40:0.03 )   
    (0.79,0.81)        Fantasy_fiction_magazines        ( 6:0.19 20:0.79 )        (  6:0.04 20:0.81 38:0.13 )   
    (0.88,0.69)        Literary_awards_honoring_women        ( 20:0.88 )        (  8:0.08 20:0.69 31:0.01 32:0.04 36:0.15 )   
    (0.92,0.61)        Fiction_magazines        ( 20:0.92 )        (  6:0.19 20:0.61 38:0.01 )   
    (0.75,0.74)        Fantasy_anthologies        ( 6:0.18 20:0.75 )        (  6:0.22 20:0.74 27:0.02 )   
    (0.81,0.65)        American_poetry        ( 20:0.81 40:0.11 )        (  1:0.02 6:0.02 8:0.01 12:0.01 20:0.65 30:0.01 39:0.02 40:0.16 41:0.03 49:0.01 )   
    (0.56,0.88)        Poetry_anthologies        ( 20:0.56 39:0.19 )        (  20:0.88 40:0.11 )   
    (0.72,0.71)        Artist%27s_books_and_multiples        ( 20:0.72 31:0.1 )        (  6:0.25 20:0.71 27:0.04 )   
    (0.9,0.52)        Children%27s_literature        ( 20:0.9 )        (  6:0.05 13:0.01 15:0.01 20:0.52 25:0.03 26:0.01 32:0.02 36:0.01 38:0.08 40:0.02 41:0.02 44:0.02 )   
    (0.65,0.77)        Novelettes        ( 6:0.24 20:0.65 )        (  3:0.01 6:0.07 20:0.77 38:0.07 40:0.03 49:0.02 )   
    (0.9,0.52)        Travel_writing        ( 20:0.9 )        (  12:0.01 13:0.02 14:0.08 20:0.52 24:0.02 26:0.03 28:0.06 36:0.01 38:0.01 39:0.17 )   
    (0.83,0.5)        History_publications        ( 20:0.83 )        (  8:0.03 9:0.01 14:0.02 17:0.09 20:0.5 21:0.02 26:0.02 36:0.02 39:0.06 42:0.01 49:0.01 )   
    (0.85,0.45)        Print_editors        ( 20:0.85 )        (  6:0.08 8:0.05 17:0.05 18:0.02 20:0.45 26:0.06 30:0.01 35:0.01 36:0.04 39:0.02 40:0.05 45:0.01 47:0.01 )   
    (0.82,0.47)        Fantasy_books        ( 20:0.82 27:0.13 )        (  6:0.16 20:0.47 27:0.07 38:0.03 40:0.03 41:0.01 44:0.01 )   
    (0.82,0.44)        Poets_Laureate        ( 20:0.82 36:0.12 )        (  2:0.04 14:0.02 20:0.44 26:0.01 36:0.25 39:0.03 40:0.15 43:0.02 )   
    (0.63,0.61)        Epistolary_novels        ( 20:0.63 38:0.13 )        (  6:0.04 11:0.02 20:0.61 32:0.11 38:0.15 40:0.04 )   
    (0.85,0.39)        Literature_about_literature        ( 6:0.12 20:0.85 )        (  3:0.01 6:0.06 8:0.01 9:0.01 12:0.03 13:0.01 17:0.03 20:0.39 23:0.02 25:0.01 26:0.04 31:0.02 36:0.01 38:0.01 39:0.03 44:0.01 )   
    (0.83,0.38)        Humorous_poems        ( 20:0.83 )        (  20:0.38 31:0.01 36:0.01 39:0.58 )   
    (0.84,0.35)        Literary_agents        ( 20:0.84 )        (  8:0.02 18:0.04 19:0.04 20:0.35 25:0.06 30:0.07 32:0.22 43:0.15 45:0.04 )   
    (0.7,0.48)        Web_fiction        ( 20:0.7 23:0.23 )        (  6:0.14 8:0.02 17:0.02 20:0.48 23:0.19 25:0.03 27:0.04 32:0.04 )   
       
    Best topcats   
    (0.81,0.0)        Poetry        ( 20:0.81 26:0.11 )        (  )   
    (0.34,0.29)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
    (0.33,0.13)        Film        ( 20:0.33 38:0.44 )        (  8:0.01 17:0.01 18:0.05 19:0.03 20:0.13 23:0.04 25:0.07 26:0.01 27:0.02 32:0.01 38:0.3 40:0.01 43:0.02 49:0.06 )   
    (0.3,0.0)        Fiction        ( 6:0.24 20:0.3 38:0.12 )        (  )   
    (0.18,0.0)        Arts        ( 18:0.26 20:0.18 49:0.2 )        (  )   
    (0.04,0.09)        Culture        ( 18:0.81 )        (  6:0.02 8:0.04 11:0.01 12:0.01 17:0.06 18:0.15 19:0.02 20:0.09 23:0.01 25:0.01 26:0.12 37:0.01 38:0.01 39:0.08 43:0.01 47:0.02 48:0.06 49:0.04 )   
       
    Keywords   
    novel:272.0 writer:250.0 book:178.0 fiction:163.0 literatur:137.0 poet:126.0 award:124.0 magazin:88.0 literari:73.0 american:72.0 art:70.0 winner:68.0 stori:66.0 poetri:65.0 short:61.0    
       
    ============Cluster 21============   
    20 best categories   
    (0.88,0.3)        Military_theory        ( 21:0.88 )        (  9:0.05 17:0.13 18:0.11 20:0.06 21:0.3 23:0.08 24:0.19 37:0.02 39:0.03 )   
    (0.71,0.44)        Military_of_Germany        ( 18:0.16 21:0.71 )        (  3:0.01 7:0.01 9:0.07 17:0.01 18:0.05 19:0.05 21:0.44 24:0.08 26:0.01 47:0.02 )   
    (0.81,0.29)        Military_units_and_formations        ( 21:0.81 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.02 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.03 19:0.02 20:0.01 21:0.29 22:0.01 23:0.01 24:0.02 25:0.01 26:0.02 27:0.01 28:0.02 29:0.01 30:0.02 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.02 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.02 )   
    (0.86,0.19)        Warriors        ( 21:0.86 )        (  6:0.04 7:0.02 9:0.05 13:0.02 14:0.18 15:0.01 18:0.05 20:0.02 21:0.19 24:0.02 26:0.03 28:0.01 35:0.01 36:0.08 39:0.1 )   
    (0.74,0.28)        Military_of_Italy        ( 21:0.74 )        (  7:0.01 9:0.1 14:0.01 16:0.01 17:0.03 18:0.03 19:0.06 20:0.02 21:0.28 22:0.01 24:0.06 26:0.01 29:0.02 37:0.01 39:0.02 47:0.01 )   
    (0.66,0.35)        Military_operations_by_type        ( 18:0.31 21:0.66 )        (  18:0.34 21:0.35 24:0.18 28:0.03 35:0.02 47:0.02 )   
    (0.62,0.37)        Military_geography        ( 17:0.17 18:0.12 21:0.62 )        (  18:0.11 21:0.37 23:0.08 24:0.26 28:0.05 33:0.02 35:0.04 )   
    (0.98,0.0)        Military_operations_of_the_Iraq_War        ( 21:0.98 )        (  )   
    (0.97,0.0)        World_War_I_mines        ( 21:0.97 )        (  )   
    (0.5,0.47)        Military_tactics        ( 18:0.32 21:0.5 )        (  6:0.03 13:0.01 18:0.12 19:0.02 21:0.47 23:0.04 24:0.17 37:0.01 39:0.01 48:0.01 )   
    (0.96,0.0)        Military_ranks_of_Switzerland        ( 21:0.96 )        (  )   
    (0.54,0.42)        Military_lists        ( 18:0.42 21:0.54 )        (  0:0.02 7:0.01 9:0.01 19:0.05 20:0.02 21:0.42 24:0.04 28:0.02 30:0.02 36:0.01 37:0.01 41:0.02 47:0.01 49:0.03 )   
    (0.95,0.0)        Orders_of_battle        ( 21:0.95 )        (  )   
    (0.69,0.26)        Types_of_military_forces        ( 18:0.2 21:0.69 )        (  12:0.01 18:0.08 21:0.26 23:0.02 24:0.37 49:0.02 )   
    (0.94,0.0)        Military_ranks_of_Denmark        ( 21:0.94 )        (  )   
    (0.94,0.0)        Military_ranks_of_Norway        ( 21:0.94 )        (  )   
    (0.94,0.0)        Military_ranks_of_Austria        ( 21:0.94 )        (  )   
    (0.94,0.0)        Military_of_Prussia        ( 21:0.94 )        (  )   
    (0.94,0.0)        Military_awards_and_decorations_of_Germany        ( 21:0.94 )        (  )   
    (0.93,0.0)        World_War_I_sites        ( 21:0.93 )        (  )   
       
    Best topcats   
    (0.48,0.27)        Military        ( 18:0.47 21:0.48 )        (  7:0.01 8:0.02 9:0.02 16:0.03 17:0.01 18:0.18 20:0.03 21:0.27 23:0.02 24:0.03 26:0.01 28:0.02 29:0.02 30:0.01 31:0.02 33:0.01 36:0.01 39:0.02 43:0.02 47:0.02 48:0.01 49:0.03 )   
       
    Keywords   
    militari:374.0 war:198.0 involv:130.0 histori:114.0 unit:73.0 forc:71.0 air:49.0 conflict:43.0 armi:38.0 world:38.0 oper:33.0 decor:31.0 state:31.0 personnel:25.0 format:24.0    
       
    ============Cluster 22============   
    20 best categories   
    (0.71,0.0)        Chilean_historians        ( 22:0.71 )        (  )   
    (0.69,0.0)        Patrons_of_the_Brazilian_Academy_of_Letters        ( 20:0.27 22:0.69 )        (  )   
    (0.66,0.0)        Puerto_Rican_historians        ( 20:0.13 22:0.66 47:0.17 )        (  )   
    (0.65,0.0)        Explorers_of_Argentina        ( 22:0.65 28:0.13 39:0.12 )        (  )   
    (0.64,0.0)        Miss_Latin_America        ( 22:0.64 29:0.34 )        (  )   
    (0.63,0.0)        El_Salvador-related_lists        ( 7:0.25 22:0.63 )        (  )   
    (0.63,0.0)        Chilean_writers        ( 20:0.3 22:0.63 )        (  )   
    (0.62,0.0)        Metropolitan_areas_of_Chile        ( 21:0.11 22:0.62 )        (  )   
    (0.6,0.0)        Nueva_canci%C3%B3n_musicians        ( 22:0.6 43:0.2 )        (  )   
    (0.6,0.0)        Politics_of_Uruguay        ( 22:0.6 47:0.39 )        (  )   
    (0.58,0.0)        Immigration_to_Puerto_Rico        ( 22:0.58 26:0.22 )        (  )   
    (0.58,0.0)        Chilean_people        ( 22:0.58 )        (  )   
    (0.57,0.0)        Education_and_Culture_Ministers_of_Uruguay        ( 22:0.57 47:0.41 )        (  )   
    (0.56,0.0)        Bolivia-related_lists        ( 22:0.56 47:0.32 )        (  )   
    (0.55,0.0)        Brazilian_translators        ( 20:0.43 22:0.55 )        (  )   
    (0.55,0.0)        Argentina_geography-related_lists        ( 7:0.37 22:0.55 )        (  )   
    (0.55,0.0)        Regions_of_Argentina        ( 11:0.12 12:0.11 22:0.55 )        (  )   
    (0.55,0.0)        Ecuador-related_lists        ( 7:0.11 22:0.55 47:0.29 )        (  )   
    (0.54,0.0)        Forts_in_Chile        ( 12:0.17 21:0.18 22:0.54 )        (  )   
    (0.53,0.0)        Subdivisions_of_Argentina        ( 7:0.28 22:0.53 )        (  )   
       
    Best topcats   
       
    Keywords   
    writer:23.0 relat:23.0 list:23.0 histori:18.0 militari:15.0 puerto:15.0 sport:14.0 poet:14.0 brazil:14.0 argentina:13.0 peopl:12.0 brazilian:11.0 chilean:11.0 mexican:11.0 argentin:11.0    
       
    ============Cluster 23============   
    20 best categories   
    (0.99,0.96)        Scheduling_%28computing%29        ( 23:0.99 )        (  18:0.01 23:0.96 33:0.02 )   
    (0.96,0.98)        Unified_Modeling_Language        ( 23:0.96 )        (  23:0.98 )   
    (0.92,0.91)        Linear_programming        ( 23:0.92 )        (  23:0.91 39:0.04 48:0.03 )   
    (0.96,0.87)        Numerical_analysis        ( 23:0.96 )        (  17:0.05 23:0.87 48:0.01 )   
    (0.93,0.88)        Digital_photography        ( 23:0.93 )        (  19:0.03 20:0.02 23:0.88 27:0.02 49:0.02 )   
    (0.83,0.96)        Conservation_laws        ( 23:0.83 48:0.11 )        (  23:0.96 47:0.01 48:0.01 )   
    (0.99,0.78)        Mathematical_relations        ( 23:0.99 )        (  17:0.04 23:0.78 47:0.01 )   
    (0.93,0.82)        Knowledge_engineering        ( 23:0.93 )        (  17:0.09 18:0.04 23:0.82 26:0.03 )   
    (0.99,0.75)        Data_structures        ( 23:0.99 )        (  11:0.01 23:0.75 27:0.01 )   
    (0.98,0.75)        Numbers        ( 23:0.98 )        (  18:0.07 19:0.02 23:0.75 26:0.01 39:0.03 47:0.01 )   
    (0.87,0.86)        Standard_Model        ( 17:0.12 23:0.87 )        (  17:0.12 23:0.86 48:0.02 )   
    (0.91,0.81)        Wireless_tuning_and_filtering        ( 23:0.91 )        (  12:0.01 19:0.02 23:0.81 24:0.03 25:0.09 43:0.02 )   
    (0.76,0.96)        Oscillation        ( 23:0.76 48:0.19 )        (  23:0.96 34:0.01 48:0.02 )   
    (0.99,0.7)        Mathematical_concepts        ( 23:0.99 )        (  17:0.06 23:0.7 )   
    (0.98,0.71)        Computer_architecture        ( 23:0.98 )        (  18:0.02 19:0.02 23:0.71 27:0.07 )   
    (0.99,0.69)        Programming_language_theory        ( 23:0.99 )        (  17:0.06 20:0.01 23:0.69 26:0.01 32:0.01 )   
    (0.93,0.75)        Technical_communication_tools        ( 23:0.93 )        (  20:0.02 23:0.75 27:0.02 )   
    (0.89,0.78)        Computer_systems        ( 23:0.89 )        (  18:0.02 19:0.07 23:0.78 24:0.02 25:0.02 27:0.06 )   
    (0.94,0.73)        Queueing_theory        ( 23:0.94 )        (  8:0.01 17:0.16 18:0.01 23:0.73 48:0.07 )   
    (0.86,0.79)        Mathematical_constants        ( 23:0.86 )        (  17:0.15 20:0.01 23:0.79 39:0.04 )   
       
    Best topcats   
    (0.69,0.0)        Mathematics        ( 17:0.3 23:0.69 )        (  )   
    (0.5,0.0)        Physics        ( 17:0.35 23:0.5 )        (  )   
    (0.22,0.25)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.47,0.0)        Technology        ( 8:0.1 17:0.14 18:0.14 19:0.12 23:0.47 )        (  )   
    (0.14,0.14)        Thought        ( 17:0.43 18:0.31 23:0.14 )        (  6:0.03 8:0.01 17:0.22 18:0.16 20:0.04 23:0.14 26:0.04 37:0.02 39:0.06 41:0.01 48:0.05 )   
    (0.26,0.0)        Abstraction        ( 17:0.61 23:0.26 )        (  )   
    (0.16,0.06)        Natural_sciences        ( 8:0.19 17:0.36 23:0.16 48:0.21 )        (  8:0.1 11:0.03 12:0.02 17:0.19 18:0.04 23:0.06 24:0.01 26:0.03 28:0.01 35:0.01 48:0.17 49:0.01 )   
    (0.08,0.12)        Business        ( 18:0.68 )        (  8:0.07 12:0.01 17:0.01 18:0.27 19:0.17 20:0.03 23:0.12 25:0.01 30:0.01 33:0.01 38:0.02 46:0.01 47:0.01 49:0.04 )   
    (0.18,0.0)        Architecture        ( 18:0.19 23:0.18 49:0.45 )        (  )   
    (0.18,0.0)        Science        ( 17:0.59 23:0.18 48:0.11 )        (  )   
    (0.11,0.0)        Education        ( 8:0.5 18:0.33 23:0.11 )        (  )   
       
    Keywords   
    comput:142.0 softwar:110.0 theori:87.0 system:73.0 technolog:70.0 mathemat:58.0 physic:49.0 statist:48.0 constel:47.0 scienc:46.0 languag:43.0 program:40.0 manag:37.0 analysi:36.0 engin:35.0    
       
    ============Cluster 24============   
    20 best categories   
    (0.82,0.97)        Missing_ships        ( 24:0.82 )        (  21:0.01 24:0.97 )   
    (0.65,0.77)        Boeing_mergers_and_acquisitions        ( 19:0.29 24:0.65 )        (  19:0.18 21:0.04 24:0.77 )   
    (0.63,0.75)        Rocket_launch_sites        ( 24:0.63 )        (  12:0.01 15:0.15 23:0.04 24:0.75 28:0.01 49:0.01 )   
    (0.89,0.24)        Polar_exploration        ( 24:0.89 )        (  8:0.01 12:0.03 15:0.03 17:0.02 18:0.02 20:0.02 24:0.24 28:0.05 33:0.03 35:0.31 36:0.04 )   
    (0.65,0.36)        Cancelled_aircraft_projects        ( 19:0.34 24:0.65 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.11 20:0.01 21:0.01 22:0.01 23:0.01 24:0.36 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.99,0.0)        Transportation_in_Guam        ( 24:0.99 )        (  )   
    (0.99,0.0)        Geography_of_Guam        ( 24:0.99 )        (  )   
    (0.55,0.44)        Vortices        ( 24:0.55 48:0.24 )        (  6:0.03 12:0.08 17:0.01 18:0.02 23:0.13 24:0.44 28:0.03 33:0.04 39:0.03 48:0.17 )   
    (0.97,0.0)        Transport_operations        ( 24:0.97 )        (  )   
    (0.97,0.0)        Missing_submarines_of_World_War_II        ( 24:0.97 )        (  )   
    (0.59,0.38)        Commercial_spaceflight        ( 19:0.27 24:0.59 )        (  6:0.01 8:0.01 15:0.03 18:0.02 19:0.16 20:0.02 23:0.13 24:0.38 48:0.01 )   
    (0.36,0.6)        Armed_forces_diving        ( 18:0.17 21:0.39 24:0.36 )        (  21:0.33 23:0.02 24:0.6 29:0.02 )   
    (0.95,0.0)        In-flight_airliner_depressurization        ( 24:0.95 )        (  )   
    (0.94,0.0)        Lists_of_shipwrecks_by_year        ( 24:0.94 )        (  )   
    (0.63,0.31)        Airships        ( 19:0.12 24:0.63 )        (  9:0.03 10:0.01 17:0.02 19:0.07 20:0.01 21:0.03 22:0.04 23:0.03 24:0.31 27:0.01 30:0.01 33:0.01 35:0.01 40:0.01 43:0.01 48:0.07 49:0.02 )   
    (0.94,0.0)        British_submarine_accidents        ( 24:0.94 )        (  )   
    (0.93,0.0)        Weather_ships        ( 24:0.93 )        (  )   
    (0.92,0.0)        Lost_nuclear_submarines        ( 24:0.92 )        (  )   
    (0.92,0.0)        United_States_submarine_accidents        ( 24:0.92 )        (  )   
    (0.63,0.29)        Museum_ships        ( 24:0.63 49:0.33 )        (  9:0.01 12:0.01 18:0.01 20:0.01 21:0.02 24:0.29 26:0.02 28:0.03 33:0.01 35:0.04 36:0.06 38:0.01 39:0.08 49:0.13 )   
       
    Best topcats   
       
    Keywords   
    militari:57.0 air:46.0 forc:46.0 navi:41.0 unit:34.0 ship:31.0 space:29.0 state:25.0 aviat:25.0 histori:20.0 aircraft:18.0 war:16.0 incid:16.0 accid:16.0 weapon:15.0    
       
    ============Cluster 25============   
    20 best categories   
    (0.72,0.77)        Forensic_science_in_popular_culture        ( 25:0.72 38:0.17 )        (  17:0.02 20:0.12 25:0.77 48:0.06 )   
    (0.76,0.56)        Television_series_by_studio        ( 25:0.76 38:0.1 )        (  6:0.06 20:0.02 25:0.56 27:0.01 32:0.06 36:0.01 38:0.13 41:0.02 )   
    (0.81,0.47)        Business-related_television_series        ( 25:0.81 )        (  8:0.01 18:0.02 19:0.02 20:0.05 25:0.47 30:0.01 32:0.02 37:0.01 41:0.01 43:0.02 45:0.01 46:0.02 )   
    (0.55,0.65)        Movie_channels        ( 25:0.55 38:0.17 )        (  2:0.01 13:0.08 18:0.02 20:0.04 25:0.65 26:0.03 28:0.02 32:0.02 38:0.08 )   
    (0.66,0.47)        Game_shows        ( 25:0.66 )        (  0:0.04 8:0.01 13:0.01 20:0.03 25:0.47 26:0.01 27:0.02 29:0.02 32:0.07 38:0.02 41:0.03 43:0.02 )   
    (0.49,0.58)        English-language_television_series        ( 25:0.49 32:0.18 38:0.13 )        (  20:0.01 25:0.58 32:0.21 38:0.18 )   
    (0.78,0.29)        Infotainment        ( 20:0.19 25:0.78 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.02 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.02 19:0.01 20:0.04 21:0.01 22:0.01 23:0.01 24:0.01 25:0.29 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.03 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.02 42:0.01 43:0.01 44:0.01 45:0.01 46:0.02 47:0.01 48:0.01 49:0.02 )   
    (0.98,0.0)        Style_Network_shows        ( 25:0.98 )        (  )   
    (0.98,0.0)        Television_news_music_packages        ( 25:0.98 )        (  )   
    (0.96,0.02)        Health_information_television_series        ( 25:0.96 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.97,0.0)        Baywatch        ( 25:0.97 )        (  )   
    (0.97,0.0)        Fictional_television_stations        ( 25:0.97 )        (  )   
    (0.96,0.0)        Radio_syndication        ( 25:0.96 )        (  )   
    (0.96,0.0)        Are_You_Smarter_Than_a_5th_Grader%3F        ( 25:0.96 )        (  )   
    (0.96,0.0)        Fox_Business_Network_programs        ( 25:0.96 )        (  )   
    (0.95,0.0)        Television_series_canceled_after_one_episode        ( 25:0.95 )        (  )   
    (0.95,0.0)        Lists_of_television_series_by_network        ( 25:0.95 )        (  )   
    (0.95,0.0)        Wheel_of_Fortune_%28franchise%29        ( 25:0.95 )        (  )   
    (0.95,0.0)        Phone-in_quiz_shows        ( 25:0.95 )        (  )   
    (0.94,0.0)        Cory_in_the_House        ( 25:0.94 )        (  )   
       
    Best topcats   
       
    Keywords   
    televi:240.0 seri:210.0 show:72.0 fiction:44.0 network:36.0 media:31.0 program:29.0 channel:24.0 episod:24.0 radio:20.0 product:17.0 list:16.0 film:14.0 anim:14.0 compani:13.0    
       
    ============Cluster 26============   
    20 best categories   
    (0.9,0.7)        Lexicology        ( 26:0.9 )        (  17:0.02 18:0.01 20:0.01 23:0.15 26:0.7 39:0.07 )   
    (0.86,0.68)        Phonology        ( 26:0.86 )        (  17:0.04 20:0.02 26:0.68 41:0.06 43:0.02 48:0.07 )   
    (0.81,0.72)        Vowel_harmony_languages        ( 26:0.81 )        (  7:0.02 13:0.11 14:0.02 20:0.02 26:0.72 37:0.07 38:0.03 )   
    (0.77,0.66)        Phonetics        ( 26:0.77 )        (  17:0.03 18:0.01 20:0.04 23:0.04 26:0.66 34:0.01 37:0.04 43:0.08 48:0.03 )   
    (0.91,0.52)        Languages        ( 26:0.91 )        (  7:0.01 11:0.01 12:0.01 13:0.02 17:0.01 18:0.01 20:0.01 23:0.02 26:0.52 28:0.01 35:0.01 37:0.01 39:0.04 )   
    (0.94,0.3)        Linguistics_publications        ( 26:0.94 )        (  8:0.04 17:0.38 20:0.23 26:0.3 39:0.02 )   
    (0.63,0.55)        Syntax        ( 23:0.3 26:0.63 )        (  17:0.1 18:0.01 23:0.25 26:0.55 )   
    (0.95,0.19)        Lexis        ( 26:0.95 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.11 24:0.01 25:0.01 26:0.19 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.02 38:0.01 39:0.11 40:0.01 41:0.01 42:0.01 43:0.01 44:0.03 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.69,0.41)        Medieval_languages        ( 26:0.69 39:0.21 )        (  13:0.01 14:0.06 26:0.41 31:0.01 33:0.02 35:0.01 39:0.2 )   
    (0.24,0.83)        Augmentative_and_alternative_communication        ( 20:0.19 23:0.44 26:0.24 )        (  8:0.01 18:0.09 26:0.83 48:0.05 )   
    (0.76,0.27)        Transliteration        ( 23:0.1 26:0.76 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.06 8:0.02 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.03 19:0.01 20:0.03 21:0.01 22:0.01 23:0.09 24:0.01 25:0.02 26:0.27 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.02 38:0.01 39:0.03 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.03 49:0.01 )   
    (0.58,0.44)        Poetic_devices        ( 20:0.14 26:0.58 43:0.11 )        (  6:0.02 17:0.02 18:0.03 20:0.27 23:0.04 26:0.44 39:0.1 41:0.03 43:0.03 )   
    (1.0,0.0)        Loanwords        ( 26:1.0 )        (  )   
    (1.0,0.0)        Language_phonologies        ( 26:1.0 )        (  )   
    (0.99,0.0)        Grammars_of_specific_languages        ( 26:0.99 )        (  )   
    (0.99,0.0)        Lists_of_English_words_of_foreign_origin        ( 26:0.99 )        (  )   
    (0.99,0.0)        Digraphs        ( 26:0.99 )        (  )   
    (0.99,0.0)        Language_contact        ( 26:0.99 )        (  )   
    (0.99,0.0)        Sprachbund        ( 26:0.99 )        (  )   
    (0.99,0.0)        Morphonology        ( 26:0.99 )        (  )   
       
    Best topcats   
    (0.21,0.06)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
    (0.16,0.08)        Social_sciences        ( 8:0.19 17:0.32 18:0.24 26:0.16 )        (  6:0.01 7:0.01 8:0.07 17:0.17 18:0.17 20:0.05 21:0.02 23:0.04 26:0.08 39:0.03 42:0.04 48:0.04 49:0.02 )   
    (0.03,0.12)        Culture        ( 18:0.81 )        (  6:0.02 8:0.04 11:0.01 12:0.01 17:0.06 18:0.15 19:0.02 20:0.09 23:0.01 25:0.01 26:0.12 37:0.01 38:0.01 39:0.08 43:0.01 47:0.02 48:0.06 49:0.04 )   
    (0.07,0.04)        Religion        ( 17:0.27 39:0.59 )        (  6:0.02 8:0.03 13:0.05 14:0.02 17:0.12 18:0.1 20:0.03 26:0.04 35:0.01 37:0.01 39:0.3 47:0.01 48:0.01 )   
    (0.11,0.0)        Poetry        ( 20:0.81 26:0.11 )        (  )   
    (0.06,0.04)        Thought        ( 17:0.43 18:0.31 23:0.14 )        (  6:0.03 8:0.01 17:0.22 18:0.16 20:0.04 23:0.14 26:0.04 37:0.02 39:0.06 41:0.01 48:0.05 )   
       
    Keywords   
    languag:361.0 ethnic:108.0 group:96.0 peopl:43.0 cultur:31.0 linguist:28.0 literatur:20.0 societi:19.0 write:15.0 system:14.0 histori:13.0 endang:12.0 america:10.0 countri:10.0 educ:9.0    
       
    ============Cluster 27============   
    20 best categories   
    (0.79,0.9)        Multiplayer_games        ( 27:0.79 )        (  6:0.02 18:0.01 21:0.01 23:0.03 27:0.9 )   
    (0.8,0.77)        Role-playing_game_systems        ( 27:0.8 )        (  6:0.06 20:0.12 23:0.02 27:0.77 )   
    (0.6,0.75)        Video_game_design        ( 23:0.3 27:0.6 )        (  6:0.02 18:0.03 20:0.08 23:0.08 27:0.75 )   
    (0.85,0.44)        Arcade_games        ( 27:0.85 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.02 20:0.01 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.01 27:0.44 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.8,0.43)        Business_simulation_games        ( 27:0.8 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.07 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.03 25:0.01 26:0.01 27:0.43 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.77,0.43)        Tabletop_games        ( 27:0.77 )        (  0:0.03 6:0.01 18:0.02 19:0.01 20:0.04 21:0.02 23:0.04 25:0.02 26:0.02 27:0.43 38:0.01 39:0.01 41:0.02 48:0.03 49:0.01 )   
    (0.59,0.61)        Video_game_organizations        ( 18:0.15 27:0.59 )        (  3:0.01 18:0.07 19:0.03 20:0.03 23:0.01 27:0.61 )   
    (0.65,0.54)        Video_game_gameplay        ( 23:0.16 27:0.65 )        (  6:0.04 18:0.02 23:0.15 27:0.54 48:0.01 )   
    (0.66,0.49)        Game_manufacturers        ( 20:0.14 27:0.66 )        (  3:0.01 6:0.02 12:0.01 19:0.03 20:0.1 21:0.03 27:0.49 )   
    (0.74,0.31)        Role-playing_games        ( 20:0.14 27:0.74 )        (  0:0.01 1:0.02 2:0.01 3:0.01 4:0.01 5:0.01 6:0.03 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.02 19:0.01 20:0.1 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.01 27:0.31 28:0.01 29:0.01 30:0.01 31:0.01 32:0.02 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.02 39:0.01 40:0.02 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (1.0,0.0)        Head-to-head_arcade_games        ( 27:1.0 )        (  )   
    (1.0,0.0)        Cancelled_Sega_Saturn_games        ( 27:1.0 )        (  )   
    (1.0,0.0)        Video_games_with_user-generated_gameplay_content        ( 27:1.0 )        (  )   
    (0.99,0.0)        PlayChoice-10_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Cancelled_Game_Boy_Advance_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Cancelled_Game_Boy_Color_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Cancelled_Atari_Jaguar_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Inactive_massively_multiplayer_online_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Cancelled_Mac_OS_games        ( 27:0.99 )        (  )   
    (0.99,0.0)        Sega_divisions_and_subsidiaries        ( 27:0.99 )        (  )   
       
    Best topcats   
    (0.67,0.0)        Gaming        ( 27:0.67 )        (  )   
       
    Keywords   
    game:310.0 video:139.0 cancel:30.0 develop:24.0 introduct:17.0 plai:15.0 role:14.0 fiction:14.0 set:12.0 board:11.0 toi:11.0 compani:10.0 sport:9.0 card:9.0 design:9.0    
       
    ============Cluster 28============   
    20 best categories   
    (0.62,0.62)        Bantu_countries_and_territories        ( 18:0.19 28:0.62 )        (  11:0.06 18:0.2 26:0.03 28:0.62 47:0.02 )   
    (0.92,0.0)        Geography_of_New_Caledonia        ( 28:0.92 )        (  )   
    (0.91,0.0)        Regions_of_Mauritania        ( 28:0.91 )        (  )   
    (0.14,0.76)        Historical_continents        ( 11:0.34 28:0.14 48:0.34 )        (  11:0.12 24:0.03 28:0.76 35:0.01 36:0.01 48:0.06 )   
    (0.9,0.0)        Geography_of_the_Democratic_Republic_of_the_Congo        ( 28:0.9 )        (  )   
    (0.85,0.0)        Niue        ( 28:0.85 47:0.13 )        (  )   
    (0.84,0.0)        Regional_capitals_in_Guinea        ( 28:0.84 )        (  )   
    (0.83,0.0)        Former_federations        ( 28:0.83 )        (  )   
    (0.83,0.0)        Landforms_of_Africa        ( 28:0.83 )        (  )   
    (0.83,0.0)        Cook_Islands        ( 28:0.83 )        (  )   
    (0.82,0.0)        Geography_of_Nigeria        ( 28:0.82 )        (  )   
    (0.81,0.0)        Regional_capitals_in_Mauritania        ( 28:0.81 )        (  )   
    (0.81,0.0)        Biosphere_reserves_of_Yemen        ( 28:0.81 )        (  )   
    (0.78,0.0)        Botswana-related_lists        ( 28:0.78 47:0.13 )        (  )   
    (0.78,0.0)        Capitals_of_Botswanan_districts        ( 28:0.78 )        (  )   
    (0.78,0.0)        Antigua_and_Barbuda        ( 28:0.78 47:0.1 )        (  )   
    (0.77,0.0)        Geography_of_Senegal        ( 26:0.1 28:0.77 )        (  )   
    (0.73,0.05)        Sport_in_Dakar        ( 16:0.18 28:0.73 )        (  5:0.74 19:0.09 21:0.03 22:0.02 27:0.01 28:0.05 29:0.05 )   
    (0.77,0.0)        Double-named_places_in_New_Zealand        ( 28:0.77 33:0.12 )        (  )   
    (0.77,0.0)        Education_in_S%C3%A3o_Tom%C3%A9_and_Pr%C3%ADncipe        ( 28:0.77 47:0.14 )        (  )   
       
    Best topcats   
       
    Keywords   
    list:88.0 histori:69.0 relat:67.0 countri:33.0 africa:29.0 geographi:28.0 australia:27.0 ethnic:27.0 group:25.0 island:23.0 region:23.0 polit:23.0 nation:21.0 south:21.0 peopl:20.0    
       
    ============Cluster 29============   
    20 best categories   
    (0.91,0.88)        Swimming_records        ( 29:0.91 )        (  1:0.03 29:0.88 32:0.04 )   
    (0.88,0.7)        Figure_skating_organisations        ( 29:0.88 )        (  0:0.05 2:0.06 3:0.01 8:0.03 15:0.03 16:0.05 18:0.04 29:0.7 )   
    (0.75,0.62)        Events_in_athletics_%28track_and_field%29        ( 29:0.75 )        (  0:0.01 3:0.01 8:0.03 29:0.62 46:0.02 )   
    (0.79,0.27)        Athletics_organisations        ( 18:0.16 29:0.79 )        (  0:0.04 1:0.01 2:0.01 3:0.03 4:0.01 5:0.01 6:0.01 7:0.01 8:0.04 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.1 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.04 27:0.01 28:0.02 29:0.27 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.03 48:0.01 49:0.02 )   
    (0.46,0.56)        Olympic_sports        ( 2:0.14 29:0.46 )        (  0:0.04 2:0.02 3:0.01 5:0.02 8:0.02 12:0.01 16:0.02 18:0.03 19:0.01 26:0.02 29:0.56 42:0.01 46:0.01 48:0.02 49:0.03 )   
    (0.51,0.5)        Endurance_sports        ( 5:0.24 29:0.51 )        (  0:0.02 5:0.19 8:0.01 12:0.05 18:0.01 19:0.01 29:0.5 33:0.01 39:0.01 49:0.04 )   
    (0.99,0.0)        Nordic_combined        ( 29:0.99 )        (  )   
    (0.99,0.0)        Finland_at_the_Olympics        ( 29:0.99 )        (  )   
    (0.99,0.0)        Figure_skating_in_Sweden        ( 29:0.99 )        (  )   
    (0.98,0.0)        World_Youth_Championships_in_Athletics        ( 29:0.98 )        (  )   
    (0.98,0.0)        Austria_at_the_Olympics        ( 29:0.98 )        (  )   
    (0.98,0.0)        Figure_skating_in_Switzerland        ( 29:0.98 )        (  )   
    (0.98,0.0)        Figure_skating_in_Italy        ( 29:0.98 )        (  )   
    (0.97,0.0)        Figure_skating_in_West_Germany        ( 29:0.97 )        (  )   
    (0.97,0.0)        Figure_skating_lists        ( 29:0.97 )        (  )   
    (0.97,0.0)        World_records_in_swimming        ( 29:0.97 )        (  )   
    (0.97,0.0)        Canoeing_at_the_Olympics        ( 29:0.97 )        (  )   
    (0.97,0.0)        Handball_competitions        ( 29:0.97 )        (  )   
    (0.97,0.0)        Skeleton_racing        ( 29:0.97 )        (  )   
    (0.96,0.0)        100_metres        ( 29:0.96 )        (  )   
       
    Best topcats   
       
    Keywords   
    sport:121.0 olymp:67.0 game:41.0 skate:27.0 event:26.0 competit:24.0 unit:24.0 athlet:23.0 nation:19.0 state:19.0 figur:19.0 team:19.0 field:18.0 chess:18.0 ski:16.0    
       
    ============Cluster 30============   
    20 best categories   
    (0.16,0.98)        Small_Business_Administration        ( 8:0.13 18:0.44 19:0.25 30:0.16 )        (  30:0.98 )   
    (0.98,0.0)        Small_Business_Administration_personnel        ( 30:0.98 )        (  )   
    (0.93,0.0)        Funeral_directors        ( 30:0.93 )        (  )   
    (0.92,0.0)        General_Land_Office_Commissioners        ( 30:0.92 )        (  )   
    (0.89,0.0)        Lottery_winners        ( 30:0.89 )        (  )   
    (0.87,0.0)        Federalist_Papers_by_Alexander_Hamilton        ( 30:0.87 )        (  )   
    (0.85,0.0)        Secretaries        ( 30:0.85 )        (  )   
    (0.84,0.0)        Defunct_United_States_courts        ( 18:0.15 30:0.84 )        (  )   
    (0.84,0.0)        Johnson_family_%28Lyndon%29        ( 30:0.84 )        (  )   
    (0.83,0.0)        Gambling_regulators        ( 30:0.83 47:0.12 )        (  )   
    (0.82,0.0)        Business_educators        ( 8:0.11 30:0.82 )        (  )   
    (0.81,0.0)        Signers_of_the_United_States_Constitution        ( 30:0.81 36:0.11 )        (  )   
    (0.81,0.0)        Presidential_Scholars        ( 30:0.81 )        (  )   
    (0.8,0.0)        Comptrollers_in_the_United_States        ( 18:0.13 30:0.8 )        (  )   
    (0.78,0.0)        United_States_Secretaries_of_Health_and_Human_Services        ( 30:0.78 )        (  )   
    (0.77,0.0)        United_States_presidential_inaugurations        ( 30:0.77 )        (  )   
    (0.77,0.0)        Warren_Commission        ( 18:0.17 30:0.77 )        (  )   
    (0.77,0.0)        Judicial_districts        ( 18:0.19 30:0.77 )        (  )   
    (0.76,0.0)        Truman_Scholars        ( 30:0.76 )        (  )   
    (0.75,0.0)        Chief_justices_by_country        ( 30:0.75 )        (  )   
       
    Best topcats   
       
    Keywords   
    unit:29.0 state:28.0 peopl:15.0 famili:15.0 american:15.0 law:9.0 businesspeopl:9.0 militari:6.0 histori:6.0 busi:6.0 personnel:5.0 industri:5.0 educ:4.0 legal:4.0 court:4.0    
       
    ============Cluster 31============   
    20 best categories   
    (0.95,0.38)        Goethe%27s_Faust        ( 31:0.95 )        (  6:0.37 31:0.38 38:0.1 39:0.12 )   
    (0.56,0.63)        Music_societies        ( 8:0.36 31:0.56 )        (  9:0.18 31:0.63 36:0.19 )   
    (0.31,0.87)        Timbre        ( 23:0.36 31:0.31 34:0.12 48:0.11 )        (  7:0.04 23:0.06 31:0.87 )   
    (1.0,0.0)        Burgtheater_world_premieres        ( 31:1.0 )        (  )   
    (1.0,0.0)        Berlin_State_Opera_world_premieres        ( 31:1.0 )        (  )   
    (1.0,0.0)        Classical_music_riots        ( 31:1.0 )        (  )   
    (1.0,0.0)        Th%C3%A9%C3%A2tre_Lyrique_world_premieres        ( 31:1.0 )        (  )   
    (1.0,0.0)        Twelve_tone_compositions        ( 31:1.0 )        (  )   
    (1.0,0.0)        La_Fenice_world_premieres        ( 31:1.0 )        (  )   
    (1.0,0.0)        Music_in_Munich        ( 31:1.0 )        (  )   
    (0.99,0.0)        Musical_compositions_completed_by_others        ( 31:0.99 )        (  )   
    (0.99,0.0)        Operas_based_on_the_Bible        ( 31:0.99 )        (  )   
    (0.99,0.0)        Compositions_by_Hector_Berlioz        ( 31:0.99 )        (  )   
    (0.99,0.0)        Clavichordists        ( 31:0.99 )        (  )   
    (0.99,0.0)        Fiction_set_in_Roman_Gaul        ( 31:0.99 )        (  )   
    (0.99,0.0)        Op%C3%A9ra_de_Monte-Carlo_world_premieres        ( 31:0.99 )        (  )   
    (0.99,0.0)        Fortepiano_players        ( 31:0.99 )        (  )   
    (0.99,0.0)        Metropolitan_Opera_world_premieres        ( 31:0.99 )        (  )   
    (0.99,0.0)        Ballets_by_Th%C3%A9ophile_Gautier        ( 31:0.99 )        (  )   
    (0.99,0.0)        Claviorganum_players        ( 31:0.99 )        (  )   
       
    Best topcats   
       
    Keywords   
    music:116.0 opera:43.0 plai:35.0 musician:30.0 theatr:23.0 classic:20.0 cultur:17.0 compo:16.0 premier:14.0 danc:14.0 centuri:14.0 world:14.0 work:13.0 fiction:13.0 languag:12.0    
       
    ============Cluster 32============   
    20 best categories   
    (0.93,0.0)        Fictional_tour_guides        ( 32:0.93 )        (  )   
    (0.9,0.0)        Private_Practice_characters        ( 32:0.9 )        (  )   
    (0.89,0.0)        The_Bold_and_the_Beautiful        ( 32:0.89 )        (  )   
    (0.31,0.51)        Fictional_businesspeople        ( 6:0.58 32:0.31 )        (  6:0.38 18:0.03 25:0.02 32:0.51 40:0.01 )   
    (0.81,0.0)        Grey%27s_Anatomy_characters        ( 32:0.81 )        (  )   
    (0.81,0.0)        Peyton_Place_characters        ( 20:0.11 32:0.81 )        (  )   
    (0.78,0.0)        The_Groundlings        ( 25:0.1 32:0.78 )        (  )   
    (0.77,0.0)        The_Voices_members        ( 25:0.19 32:0.77 )        (  )   
    (0.76,0.0)        Women_comedians        ( 32:0.76 )        (  )   
    (0.76,0.0)        Female_television_directors        ( 32:0.76 38:0.12 )        (  )   
    (0.75,0.0)        Male_comedians        ( 32:0.75 36:0.12 )        (  )   
    (0.75,0.0)        Fictional_hoteliers        ( 32:0.75 )        (  )   
    (0.71,0.0)        Mark_Twain_Prize_recipients        ( 32:0.71 )        (  )   
    (0.71,0.0)        People_with_Marfan_syndrome        ( 32:0.71 43:0.2 )        (  )   
    (0.7,0.0)        The_Janice_Dickinson_Modeling_Agency        ( 25:0.28 32:0.7 )        (  )   
    (0.7,0.0)        LGBT_comedians        ( 25:0.12 32:0.7 )        (  )   
    (0.69,0.0)        Fictional_football_%28Australian_rules%29_players        ( 6:0.24 32:0.69 )        (  )   
    (0.69,0.0)        Grey%27s_Anatomy_episodes        ( 25:0.26 32:0.69 )        (  )   
    (0.69,0.0)        Ta%C3%ADno_people        ( 20:0.17 32:0.69 )        (  )   
    (0.69,0.0)        ER_%28TV_series%29_characters        ( 6:0.14 32:0.69 )        (  )   
       
    Best topcats   
       
    Keywords   
    fiction:38.0 member:17.0 peopl:14.0 charact:13.0 actor:9.0 winner:8.0 film:7.0 episod:7.0 award:7.0 comedian:7.0 writer:6.0 televi:6.0 women:6.0 associ:4.0 war:4.0    
       
    ============Cluster 33============   
    20 best categories   
    (0.98,0.0)        Visitor_attractions_in_Rochdale        ( 33:0.98 )        (  )   
    (0.96,0.0)        Toll_roads_in_the_United_Kingdom        ( 33:0.96 )        (  )   
    (0.95,0.0)        Transport_in_Scotland        ( 33:0.95 )        (  )   
    (0.94,0.0)        Eco-towns        ( 33:0.94 )        (  )   
    (0.94,0.0)        Lists_of_roads_in_the_United_Kingdom        ( 33:0.94 )        (  )   
    (0.93,0.0)        Sites_of_Special_Scientific_Interest_in_Scotland        ( 33:0.93 )        (  )   
    (0.93,0.0)        Calor_Village_of_the_Year        ( 33:0.93 )        (  )   
    (0.91,0.0)        Silurian_volcanism        ( 33:0.91 )        (  )   
    (0.9,0.0)        Heritage_railways        ( 33:0.9 )        (  )   
    (0.89,0.0)        City_farms_in_the_United_Kingdom        ( 33:0.89 )        (  )   
    (0.88,0.0)        East_Midlands_Airport        ( 33:0.88 )        (  )   
    (0.47,0.41)        Public_transport        ( 18:0.28 33:0.47 )        (  7:0.01 8:0.02 12:0.05 18:0.03 19:0.05 23:0.04 33:0.41 35:0.01 49:0.07 )   
    (0.87,0.0)        Swing_bridges        ( 33:0.87 )        (  )   
    (0.86,0.0)        Lee_Valley_Park        ( 33:0.86 )        (  )   
    (0.86,0.0)        Visitor_attractions_in_Bolton        ( 33:0.86 49:0.1 )        (  )   
    (0.86,0.0)        Ancient_dykes        ( 33:0.86 )        (  )   
    (0.85,0.0)        Hills        ( 33:0.85 )        (  )   
    (0.58,0.28)        Artificial_landforms        ( 33:0.58 49:0.35 )        (  7:0.02 12:0.14 18:0.01 19:0.02 20:0.02 23:0.01 24:0.1 28:0.02 33:0.28 35:0.04 39:0.04 40:0.01 48:0.04 49:0.11 )   
    (0.85,0.0)        Visitor_attractions_in_Kingston_upon_Hull        ( 33:0.85 49:0.12 )        (  )   
    (0.83,0.0)        Ironbridge_Gorge        ( 33:0.83 )        (  )   
       
    Best topcats   
       
    Keywords   
    transport:40.0 unit:24.0 kingdom:24.0 list:15.0 bridg:13.0 attract:13.0 visitor:13.0 area:11.0 scotland:11.0 railwai:10.0 establish:9.0 rail:9.0 system:9.0 build:9.0 london:8.0    
       
    ============Cluster 34============   
    20 best categories   
    (0.9,0.94)        Amplified_instruments        ( 34:0.9 )        (  19:0.02 23:0.02 34:0.94 43:0.02 )   
    (0.99,0.52)        Session_musicians        ( 34:0.99 )        (  1:0.01 31:0.01 32:0.01 34:0.52 40:0.01 41:0.02 43:0.03 )   
    (0.78,0.62)        Accompaniment        ( 34:0.78 43:0.1 )        (  1:0.02 31:0.01 34:0.62 43:0.32 )   
    (0.54,0.67)        Blind_musicians        ( 34:0.54 41:0.18 )        (  20:0.05 34:0.67 41:0.21 43:0.02 49:0.01 )   
    (0.72,0.44)        Electronic_music_instruments        ( 23:0.15 34:0.72 43:0.11 )        (  19:0.01 23:0.23 34:0.44 43:0.15 )   
    (1.0,0.0)        New_York_Jazz_Quartet_members        ( 34:1.0 )        (  )   
    (1.0,0.0)        Contemporary_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        Inner_City_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        HighNote_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        TCB_Band_members        ( 34:1.0 )        (  )   
    (1.0,0.0)        New_Grass_Revival_members        ( 34:1.0 )        (  )   
    (1.0,0.0)        Postcards_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        Landmark_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        Percussion_music        ( 34:1.0 )        (  )   
    (1.0,0.0)        Skye_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        The_Muscle_Shoals_Rhythm_Section_members        ( 34:1.0 )        (  )   
    (1.0,0.0)        Art_Ensemble_of_Chicago_members        ( 34:1.0 )        (  )   
    (1.0,0.0)        Galaxy_Records_artists        ( 34:1.0 )        (  )   
    (1.0,0.0)        Welsh_session_musicians        ( 34:1.0 )        (  )   
    (0.99,0.0)        The_Desert_Rose_Band_members        ( 34:0.99 )        (  )   
       
    Best topcats   
       
    Keywords   
    member:504.0 artist:167.0 record:147.0 band:86.0 music:51.0 musician:49.0 instrument:24.0 player:23.0 jazz:14.0 song:11.0 session:10.0 peopl:9.0 lyric:9.0 blue:9.0 american:9.0    
       
    ============Cluster 35============   
    20 best categories   
    (0.96,0.0)        Belgium_and_the_Antarctic        ( 35:0.96 )        (  )   
    (0.91,0.0)        Germany_and_the_Antarctic        ( 35:0.91 )        (  )   
    (0.87,0.0)        Nunataks        ( 35:0.87 )        (  )   
    (0.85,0.0)        Soviet_Antarctic_expeditions        ( 35:0.85 )        (  )   
    (0.83,0.02)        History_of_mountaineering        ( 35:0.83 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.84,0.0)        Sweden_and_the_Antarctic        ( 35:0.84 )        (  )   
    (0.82,0.0)        Names_of_places_in_Antarctica        ( 28:0.16 35:0.82 )        (  )   
    (0.81,0.0)        France_and_the_Antarctic        ( 28:0.13 35:0.81 )        (  )   
    (0.81,0.0)        Bulgaria_and_the_Antarctic        ( 28:0.13 35:0.81 )        (  )   
    (0.8,0.0)        ASA_Filmudlejning_films        ( 35:0.8 38:0.17 )        (  )   
    (0.79,0.0)        Ice_shelves        ( 24:0.15 35:0.79 )        (  )   
    (0.76,0.0)        Exploration_of_Antarctica        ( 35:0.76 )        (  )   
    (0.73,0.0)        Buildings_and_structures_in_Antarctica        ( 24:0.2 35:0.73 )        (  )   
    (0.72,0.0)        Kollelim        ( 8:0.25 35:0.72 )        (  )   
    (0.72,0.0)        Australia_and_the_Antarctic        ( 28:0.17 35:0.72 )        (  )   
    (0.71,0.0)        Dutch_geographers        ( 35:0.71 )        (  )   
    (0.7,0.0)        History_of_Antarctica        ( 24:0.19 35:0.7 )        (  )   
    (0.7,0.0)        Protected_areas_of_Antarctica        ( 28:0.18 35:0.7 )        (  )   
    (0.68,0.0)        Antarctic_expeditions        ( 24:0.12 35:0.68 )        (  )   
    (0.67,0.0)        Antarctic_agencies        ( 28:0.12 35:0.67 )        (  )   
       
    Best topcats   
       
    Keywords   
    jewish:26.0 norwegian:15.0 antarct:15.0 israel:15.0 isra:14.0 histori:12.0 prize:11.0 antarctica:11.0 mountain:10.0 volcan:8.0 death:7.0 dutch:7.0 writer:7.0 explor:7.0 winner:7.0    
       
    ============Cluster 36============   
    20 best categories   
    (0.52,0.52)        Stuart_Scotland        ( 18:0.22 36:0.52 )        (  9:0.02 14:0.15 18:0.07 21:0.11 33:0.02 36:0.52 39:0.06 42:0.01 )   
    (0.99,0.0)        16th-century_soldiers        ( 36:0.99 )        (  )   
    (0.98,0.0)        English_subscribers_to_the_Solemn_League_and_Covenant_1643        ( 36:0.98 )        (  )   
    (0.98,0.0)        17th-century_soldiers        ( 36:0.98 )        (  )   
    (0.97,0.0)        British_genealogists        ( 36:0.97 )        (  )   
    (0.96,0.0)        Viscountcies        ( 36:0.96 )        (  )   
    (0.95,0.0)        Peerages_of_the_United_Kingdom        ( 36:0.95 )        (  )   
    (0.39,0.56)        Dissenting_academies        ( 8:0.54 36:0.39 )        (  8:0.09 20:0.23 36:0.56 39:0.09 )   
    (0.95,0.0)        Clerks_of_the_Closet        ( 36:0.95 )        (  )   
    (0.48,0.45)        Stuart_England        ( 18:0.23 36:0.48 39:0.11 )        (  9:0.02 14:0.03 18:0.12 20:0.04 21:0.06 33:0.03 36:0.45 39:0.07 47:0.03 49:0.06 )   
    (0.92,0.0)        English_genealogists        ( 36:0.92 )        (  )   
    (0.9,0.0)        Signatories_to_the_Declaration_of_Arbroath        ( 36:0.9 )        (  )   
    (0.88,0.0)        Cavaliers        ( 36:0.88 )        (  )   
    (0.85,0.0)        Lord_Lieutenancies_of_England        ( 33:0.12 36:0.85 )        (  )   
    (0.84,0.0)        Lord_Lieutenancies_of_Scotland        ( 33:0.15 36:0.84 )        (  )   
    (0.84,0.0)        Scottish_genealogists        ( 20:0.15 36:0.84 )        (  )   
    (0.84,0.0)        Offices_of_arms        ( 36:0.84 )        (  )   
    (0.83,0.0)        Order_of_the_Thistle        ( 36:0.83 )        (  )   
    (0.82,0.0)        17th-century_academics        ( 36:0.82 )        (  )   
    (0.59,0.22)        English_society        ( 20:0.3 36:0.59 )        (  0:0.05 8:0.04 9:0.01 12:0.02 14:0.04 17:0.01 18:0.05 20:0.03 26:0.02 30:0.01 32:0.01 33:0.05 34:0.01 35:0.02 36:0.22 38:0.02 39:0.08 41:0.01 43:0.02 47:0.03 49:0.04 )   
       
    Best topcats   
       
    Keywords   
    centuri:29.0 scottish:24.0 english:24.0 peopl:19.0 conflict:19.0 british:19.0 england:15.0 welsh:14.0 scotland:14.0 unit:13.0 kingdom:13.0 poet:10.0 architect:8.0 royal:8.0 writer:7.0    
       
    ============Cluster 37============   
    20 best categories   
    (0.62,0.43)        Chinese_people_in_history        ( 37:0.62 )        (  9:0.02 14:0.04 18:0.03 20:0.01 21:0.04 36:0.02 37:0.43 39:0.01 47:0.02 )   
    (0.93,0.0)        Pipa_players        ( 37:0.93 )        (  )   
    (0.89,0.0)        The_Legend_of_the_Condor_Heroes        ( 37:0.89 )        (  )   
    (0.89,0.0)        The_Celestial_Masters        ( 37:0.89 )        (  )   
    (0.87,0.0)        Jiedushi        ( 14:0.12 37:0.87 )        (  )   
    (0.86,0.0)        The_Return_of_the_Condor_Heroes        ( 37:0.86 )        (  )   
    (0.86,0.0)        Manchu_statesmen        ( 37:0.86 )        (  )   
    (0.84,0.0)        Jin_Yong_characters        ( 37:0.84 )        (  )   
    (0.83,0.0)        Chinese_nobility        ( 14:0.11 37:0.83 )        (  )   
    (0.8,0.0)        Korean_poets        ( 20:0.19 37:0.8 )        (  )   
    (0.8,0.0)        690s_establishments        ( 14:0.19 37:0.8 )        (  )   
    (0.8,0.0)        920s_disestablishments        ( 14:0.19 37:0.8 )        (  )   
    (0.76,0.0)        Chinese_poets        ( 20:0.19 37:0.76 )        (  )   
    (0.75,0.0)        Years_in_Singapore        ( 29:0.1 37:0.75 )        (  )   
    (0.75,0.0)        Regents_of_China        ( 18:0.14 37:0.75 )        (  )   
    (0.73,0.0)        Tang_Dynasty_poets        ( 37:0.73 )        (  )   
    (0.72,0.0)        Women_leaders_of_China        ( 18:0.11 37:0.72 )        (  )   
    (0.72,0.0)        7th-century_historians        ( 37:0.72 39:0.14 )        (  )   
    (0.71,0.0)        Tibet-related_lists        ( 14:0.21 37:0.71 )        (  )   
    (0.71,0.0)        Places_of_worship_in_Hong_Kong        ( 37:0.71 49:0.17 )        (  )   
       
    Best topcats   
       
    Keywords   
    chine:43.0 china:41.0 peopl:24.0 kong:23.0 hong:23.0 militari:18.0 histori:17.0 vietnam:15.0 writer:15.0 korean:14.0 korea:13.0 republ:13.0 poet:12.0 south:11.0 centuri:11.0    
       
    ============Cluster 38============   
    20 best categories   
    (0.87,0.77)        Films_about_films        ( 20:0.11 38:0.87 )        (  20:0.14 25:0.04 38:0.77 43:0.04 )   
    (0.62,0.84)        Sequel_films        ( 6:0.15 38:0.62 )        (  6:0.03 20:0.08 25:0.01 38:0.84 43:0.02 45:0.02 )   
    (0.7,0.69)        Films_about_nuclear_war_and_weapons        ( 38:0.7 )        (  6:0.03 17:0.01 18:0.02 20:0.04 21:0.03 24:0.05 25:0.01 30:0.01 32:0.01 38:0.69 44:0.06 )   
    (0.86,0.47)        Film_serials        ( 38:0.86 )        (  6:0.14 8:0.01 20:0.02 24:0.01 25:0.02 28:0.02 32:0.04 38:0.47 40:0.08 )   
    (0.76,0.54)        Films_about_space_programs        ( 20:0.11 38:0.76 )        (  6:0.01 17:0.07 20:0.08 23:0.02 24:0.09 25:0.14 38:0.54 43:0.02 )   
    (0.9,0.31)        Film_award_winners        ( 38:0.9 )        (  1:0.02 6:0.01 9:0.01 13:0.04 16:0.02 18:0.01 20:0.06 22:0.02 31:0.02 32:0.14 34:0.01 35:0.01 37:0.02 38:0.31 40:0.02 41:0.03 43:0.02 )   
    (0.79,0.41)        Australian_Film_Institute        ( 38:0.79 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.04 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.04 26:0.01 27:0.01 28:0.03 29:0.01 30:0.01 31:0.01 32:0.02 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.41 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.71,0.48)        Film_series        ( 6:0.11 38:0.71 )        (  6:0.08 20:0.05 25:0.03 27:0.02 32:0.02 35:0.01 37:0.02 38:0.48 41:0.01 43:0.01 44:0.04 )   
    (0.61,0.55)        Films_by_type        ( 20:0.15 25:0.11 38:0.61 )        (  6:0.07 20:0.04 25:0.03 27:0.02 32:0.02 38:0.55 40:0.03 43:0.02 )   
    (0.81,0.32)        Lists_of_films_by_award        ( 38:0.81 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.16 21:0.01 22:0.03 23:0.01 24:0.01 25:0.01 26:0.02 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.32 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.71,0.4)        Midnight_movie        ( 20:0.17 38:0.71 )        (  6:0.02 18:0.02 20:0.05 25:0.43 32:0.05 38:0.4 43:0.02 46:0.01 )   
    (0.62,0.46)        Films_by_source        ( 20:0.37 38:0.62 )        (  6:0.04 18:0.01 20:0.08 25:0.02 27:0.01 32:0.02 38:0.46 39:0.02 40:0.01 44:0.01 )   
    (0.36,0.7)        Adaptations_of_Les_Mis%C3%A9rables        ( 31:0.43 38:0.36 )        (  1:0.06 9:0.14 31:0.05 32:0.05 38:0.7 )   
    (0.75,0.26)        Japan_Academy_Prize        ( 38:0.75 44:0.15 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.04 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.26 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.22 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.99,0.0)        The_Hunchback_of_Notre-Dame_films        ( 38:0.99 )        (  )   
    (0.99,0.0)        Films_produced_by_John_Wayne        ( 38:0.99 )        (  )   
    (0.99,0.0)        Films_about_health_care        ( 38:0.99 )        (  )   
    (0.98,0.0)        Screenplays_by_Nathanael_West        ( 38:0.98 )        (  )   
    (0.98,0.0)        Circus_films        ( 38:0.98 )        (  )   
    (0.98,0.0)        Screenplays_by_Raymond_Chandler        ( 38:0.98 )        (  )   
       
    Best topcats   
    (0.44,0.3)        Film        ( 20:0.33 38:0.44 )        (  8:0.01 17:0.01 18:0.05 19:0.03 20:0.13 23:0.04 25:0.07 26:0.01 27:0.02 32:0.01 38:0.3 40:0.01 43:0.02 49:0.06 )   
    (0.12,0.0)        Fiction        ( 6:0.24 20:0.3 38:0.12 )        (  )   
    (0.09,0.02)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
       
    Keywords   
    film:800.0 about:100.0 fiction:81.0 award:80.0 plai:65.0 novel:52.0 documentari:51.0 festiv:42.0 screenplai:40.0 seri:35.0 televi:35.0 set:35.0 cinema:33.0 base:27.0 pictur:27.0    
       
    ============Cluster 39============   
    20 best categories   
    (0.96,0.97)        Etruscan_religion        ( 39:0.96 )        (  26:0.02 39:0.97 )   
    (0.98,0.93)        Coptic_literature        ( 39:0.98 )        (  6:0.05 39:0.93 )   
    (0.83,0.87)        Health_gods        ( 39:0.83 )        (  6:0.02 8:0.03 21:0.03 39:0.87 48:0.01 49:0.04 )   
    (0.96,0.73)        Ancient_Semitic_religions        ( 39:0.96 )        (  6:0.07 13:0.02 20:0.05 26:0.05 38:0.03 39:0.73 )   
    (0.86,0.77)        Deities_by_gender        ( 39:0.86 )        (  6:0.06 8:0.04 13:0.01 17:0.04 20:0.01 26:0.01 37:0.02 39:0.77 44:0.02 )   
    (0.8,0.8)        Nature_goddesses        ( 6:0.14 39:0.8 )        (  6:0.08 26:0.02 38:0.01 39:0.8 48:0.05 )   
    (0.82,0.76)        Iliad        ( 20:0.12 39:0.82 )        (  6:0.08 7:0.03 14:0.06 21:0.03 39:0.76 )   
    (0.72,0.84)        Papal_encyclicals        ( 18:0.17 39:0.72 )        (  9:0.05 18:0.09 39:0.84 )   
    (0.78,0.76)        Liturgical_calendar        ( 39:0.78 )        (  9:0.02 18:0.03 25:0.02 36:0.03 38:0.01 39:0.76 43:0.01 49:0.03 )   
    (0.84,0.67)        Mount_Athos        ( 39:0.84 )        (  7:0.02 9:0.01 14:0.07 15:0.01 17:0.01 26:0.03 39:0.67 )   
    (0.65,0.76)        Old_Norse_poetry        ( 26:0.21 39:0.65 )        (  6:0.07 20:0.07 26:0.02 35:0.06 39:0.76 )   
    (0.8,0.61)        Nature_gods        ( 6:0.11 39:0.8 )        (  6:0.05 13:0.25 20:0.02 31:0.02 38:0.03 39:0.61 )   
    (0.84,0.54)        Gnosticism        ( 39:0.84 )        (  6:0.02 9:0.01 13:0.01 14:0.01 15:0.01 17:0.04 20:0.02 37:0.01 39:0.54 )   
    (0.85,0.47)        Classical_geography        ( 39:0.85 )        (  7:0.05 12:0.02 14:0.17 18:0.02 21:0.02 24:0.01 26:0.03 28:0.03 39:0.47 )   
    (0.61,0.67)        Old_English_poetry        ( 20:0.21 26:0.12 39:0.61 )        (  14:0.12 20:0.07 26:0.09 36:0.02 39:0.67 )   
    (0.86,0.41)        Roman_era_poets        ( 20:0.12 39:0.86 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.1 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.02 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.41 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.42,0.84)        44_BC        ( 14:0.56 39:0.42 )        (  14:0.05 21:0.08 30:0.02 39:0.84 )   
    (0.65,0.59)        Christian_philosophy        ( 17:0.2 18:0.13 39:0.65 )        (  8:0.05 9:0.02 17:0.18 18:0.07 20:0.03 26:0.01 36:0.01 39:0.59 )   
    (0.96,0.27)        Syriac_literature        ( 39:0.96 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.02 9:0.02 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.04 18:0.01 19:0.01 20:0.03 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.02 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.02 36:0.02 37:0.01 38:0.01 39:0.27 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.54,0.67)        479_BC        ( 21:0.34 39:0.54 )        (  0:0.01 14:0.09 21:0.22 39:0.67 )   
       
    Best topcats   
    (0.59,0.3)        Religion        ( 17:0.27 39:0.59 )        (  6:0.02 8:0.03 13:0.05 14:0.02 17:0.12 18:0.1 20:0.03 26:0.04 35:0.01 37:0.01 39:0.3 47:0.01 48:0.01 )   
    (0.88,0.0)        Chronology        ( 39:0.88 )        (  )   
    (0.43,0.0)        Belief        ( 17:0.24 18:0.28 39:0.43 )        (  )   
    (0.23,0.0)        History        ( 17:0.4 18:0.15 39:0.23 )        (  )   
    (0.21,0.0)        Nature        ( 18:0.29 39:0.21 48:0.2 49:0.11 )        (  )   
    (0.07,0.05)        Literature        ( 20:0.34 26:0.21 )        (  6:0.05 8:0.03 9:0.01 13:0.01 14:0.02 17:0.04 18:0.03 20:0.29 23:0.02 26:0.06 27:0.01 31:0.01 35:0.01 36:0.03 38:0.02 39:0.05 40:0.01 43:0.01 48:0.01 49:0.02 )   
    (0.03,0.09)        Philosophy        ( 17:0.22 18:0.7 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.33 18:0.05 19:0.01 20:0.02 21:0.01 22:0.01 23:0.02 24:0.01 25:0.01 26:0.03 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.09 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
       
    Keywords   
    ancient:142.0 centuri:125.0 christian:114.0 religion:86.0 roman:76.0 religi:68.0 greek:68.0 histori:64.0 archaeolog:63.0 literatur:52.0 mytholog:47.0 jewish:44.0 text:44.0 peopl:42.0 philosoph:40.0    
       
    ============Cluster 40============   
    20 best categories   
    (0.21,0.56)        Abstract_expressionism        ( 17:0.18 20:0.24 40:0.21 49:0.32 )        (  9:0.04 17:0.05 20:0.13 31:0.03 40:0.56 43:0.01 49:0.17 )   
    (0.56,0.0)        Abstract_expressionist_artists        ( 20:0.13 40:0.56 49:0.17 )        (  )   
    (0.48,0.0)        Songs_with_lyrics_by_Carolyn_Leigh        ( 40:0.48 41:0.51 )        (  )   
    (0.46,0.0)        Occupational_surnames        ( 26:0.25 36:0.24 40:0.46 )        (  )   
    (0.46,0.0)        American_Poets_Laureate        ( 20:0.46 40:0.46 )        (  )   
    (0.44,0.0)        Iowa_Writers%27_Workshop_faculty        ( 20:0.47 40:0.44 )        (  )   
    (0.44,0.0)        World_War_II_poets        ( 20:0.31 36:0.23 40:0.44 )        (  )   
    (0.43,0.0)        Cholmondeley_Award_winners        ( 20:0.39 36:0.15 40:0.43 )        (  )   
    (0.4,0.02)        Formalist_poets        ( 20:0.44 40:0.4 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.42,0.0)        Songs_with_lyrics_by_Howard_Dietz        ( 40:0.42 41:0.57 )        (  )   
    (0.41,0.0)        American_poets        ( 20:0.35 40:0.41 )        (  )   
    (0.38,0.02)        Women_poets        ( 20:0.37 36:0.18 40:0.38 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.02 )   
    (0.4,0.0)        Film_writers        ( 20:0.2 38:0.28 40:0.4 41:0.11 )        (  )   
    (0.39,0.0)        Iowa_Writers%27_Workshop_alumni        ( 20:0.42 40:0.39 )        (  )   
    (0.39,0.0)        American_short_story_writers        ( 20:0.38 40:0.39 )        (  )   
    (0.39,0.0)        Songs_with_lyrics_by_Johnny_Mercer        ( 40:0.39 41:0.54 )        (  )   
    (0.38,0.0)        World_federalists        ( 20:0.13 30:0.1 38:0.11 40:0.38 41:0.1 )        (  )   
    (0.38,0.0)        Fawlty_Towers_episodes        ( 25:0.2 32:0.34 40:0.38 )        (  )   
    (0.37,0.0)        Film_serial_actors        ( 32:0.33 38:0.2 40:0.37 )        (  )   
    (0.37,0.0)        American_dramatists_and_playwrights        ( 20:0.19 32:0.18 38:0.12 40:0.37 )        (  )   
       
    Best topcats   
       
    Keywords   
    writer:15.0 song:13.0 lyric:12.0 poet:9.0 american:8.0 women:5.0 award:5.0 film:4.0 fiction:4.0 workshop:3.0 author:3.0 win:3.0 artist:3.0 winner:3.0 novelist:3.0    
       
    ============Cluster 41============   
    20 best categories   
    (0.46,0.88)        Pseudonymous_musicians        ( 34:0.17 41:0.46 43:0.22 )        (  18:0.02 32:0.02 41:0.88 43:0.03 )   
    (0.83,0.41)        Songs_from_films        ( 38:0.11 41:0.83 )        (  6:0.01 9:0.01 31:0.02 32:0.01 34:0.02 38:0.11 40:0.03 41:0.41 )   
    (0.51,0.53)        Street_dance        ( 41:0.51 43:0.22 49:0.12 )        (  6:0.04 26:0.04 29:0.01 31:0.06 38:0.01 41:0.53 43:0.18 48:0.03 49:0.08 )   
    (1.0,0.0)        Suave_House_Records_artists        ( 41:1.0 )        (  )   
    (1.0,0.0)        Desert_Storm_Records_artists        ( 41:1.0 )        (  )   
    (1.0,0.0)        Songs_with_lyrics_by_John_Bettis        ( 41:1.0 )        (  )   
    (0.99,0.0)        D-Block_Records_members        ( 41:0.99 )        (  )   
    (0.99,0.0)        Cashville_Records_artists        ( 41:0.99 )        (  )   
    (0.99,0.0)        Songs_from_Saturday_Night_Fever        ( 41:0.99 )        (  )   
    (0.98,0.0)        So_So_Def_artists        ( 41:0.98 )        (  )   
    (0.98,0.0)        Songs_from_Footloose        ( 41:0.98 )        (  )   
    (0.98,0.0)        State_Property_members        ( 41:0.98 )        (  )   
    (0.98,0.0)        Terror_Squad_members        ( 41:0.98 )        (  )   
    (0.98,0.0)        G-Unit_members        ( 41:0.98 )        (  )   
    (0.98,0.0)        D.I.T.C._members        ( 41:0.98 )        (  )   
    (0.98,0.0)        St._Lunatics_members        ( 41:0.98 )        (  )   
    (0.97,0.0)        Songs_with_lyrics_by_Gerry_Goffin        ( 41:0.97 )        (  )   
    (0.97,0.0)        Songs_with_lyrics_by_Doc_Pomus        ( 41:0.97 )        (  )   
    (0.97,0.0)        Ruff_Ryders_artists        ( 41:0.97 )        (  )   
    (0.97,0.0)        Outlawz_members        ( 41:0.97 )        (  )   
       
    Best topcats   
       
    Keywords   
    song:145.0 member:111.0 artist:95.0 record:77.0 lyric:73.0 music:41.0 musician:23.0 album:18.0 from:16.0 languag:12.0 entertain:10.0 award:10.0 peopl:9.0 film:8.0 about:8.0    
       
    ============Cluster 42============   
    20 best categories   
    (0.59,0.57)        Sports_originating_in_Ireland        ( 0:0.23 29:0.11 42:0.59 )        (  0:0.25 8:0.02 18:0.02 26:0.01 29:0.1 42:0.57 )   
    (0.98,0.0)        Population_density        ( 42:0.98 )        (  )   
    (0.94,0.0)        Income        ( 42:0.94 )        (  )   
    (0.92,0.0)        Population_ecology        ( 42:0.92 )        (  )   
    (0.9,0.0)        Race_in_the_United_States        ( 42:0.9 )        (  )   
    (0.88,0.0)        Geography        ( 42:0.88 )        (  )   
    (0.83,0.0)        Australian_rules_football_grounds        ( 0:0.1 42:0.83 )        (  )   
    (0.54,0.28)        Sport_in_Dublin_%28city%29        ( 3:0.1 8:0.15 42:0.54 )        (  0:0.21 3:0.02 8:0.06 16:0.01 18:0.01 29:0.01 33:0.01 36:0.01 40:0.02 42:0.28 49:0.01 )   
    (0.8,0.0)        Sports_venues_in_Melbourne        ( 42:0.8 )        (  )   
    (0.73,0.0)        Landmarks_in_Hobart        ( 42:0.73 )        (  )   
    (0.72,0.0)        Rugby_league_in_Ireland        ( 0:0.28 42:0.72 )        (  )   
    (0.32,0.4)        Rugby_union_controversies        ( 0:0.62 42:0.32 )        (  0:0.51 5:0.02 16:0.06 42:0.4 )   
    (0.7,0.0)        Hurling_referees        ( 0:0.25 42:0.7 )        (  )   
    (0.65,0.02)        Demography        ( 18:0.14 42:0.65 )        (  0:0.01 6:0.02 7:0.03 8:0.03 11:0.02 12:0.02 17:0.06 18:0.27 20:0.03 23:0.02 26:0.12 28:0.01 33:0.01 39:0.04 42:0.02 48:0.08 49:0.02 )   
    (0.56,0.1)        Traditional_sports        ( 0:0.13 42:0.56 )        (  0:0.07 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.02 9:0.01 10:0.01 11:0.01 12:0.01 13:0.05 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.03 27:0.04 28:0.01 29:0.09 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.09 40:0.01 41:0.01 42:0.1 43:0.01 44:0.01 45:0.01 46:0.03 47:0.01 48:0.02 49:0.06 )   
    (0.63,0.0)        Camogie        ( 29:0.24 42:0.63 )        (  )   
    (0.62,0.0)        Rugby_league_in_Scotland        ( 0:0.34 42:0.62 )        (  )   
    (0.6,0.0)        Sport_at_Trinity_College,_Dublin        ( 8:0.22 42:0.6 )        (  )   
    (0.33,0.27)        Rugby_union_related_lists        ( 0:0.62 42:0.33 )        (  0:0.22 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.27 43:0.01 44:0.01 45:0.01 46:0.04 47:0.01 48:0.01 49:0.01 )   
    (0.58,0.0)        Lists_of_rugby_league_footballers        ( 0:0.38 42:0.58 )        (  )   
       
    Best topcats   
    (0.88,0.0)        Geography        ( 42:0.88 )        (  )   
       
    Keywords   
    rugbi:27.0 union:15.0 ireland:13.0 sport:12.0 leagu:11.0 irish:9.0 citi:7.0 venu:5.0 dublin:4.0 footbal:4.0 govern:4.0 list:4.0 bodi:3.0 nation:3.0 gaelic:3.0    
       
    ============Cluster 43============   
    20 best categories   
    (0.59,0.64)        Musical_subcultures        ( 18:0.13 43:0.59 )        (  6:0.01 18:0.05 20:0.04 26:0.01 27:0.02 34:0.03 41:0.02 43:0.64 49:0.03 )   
    (0.98,0.23)        Instrumental_and_vocal_genres        ( 43:0.98 )        (  8:0.02 18:0.01 20:0.01 21:0.04 23:0.02 26:0.03 29:0.02 31:0.1 34:0.33 38:0.01 41:0.13 43:0.23 48:0.02 )   
    (0.73,0.42)        Recorded_music        ( 41:0.14 43:0.73 )        (  3:0.02 20:0.02 25:0.1 26:0.01 31:0.16 34:0.04 41:0.2 43:0.42 )   
    (0.8,0.32)        Sociological_genres_of_music        ( 43:0.8 )        (  8:0.02 18:0.02 20:0.05 21:0.02 22:0.02 24:0.02 25:0.02 26:0.04 29:0.01 31:0.07 32:0.01 34:0.08 39:0.02 40:0.02 41:0.06 43:0.32 49:0.01 )   
    (0.79,0.29)        Record_labels        ( 43:0.79 )        (  0:0.01 1:0.01 2:0.01 3:0.02 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.02 19:0.02 20:0.02 21:0.01 22:0.01 23:0.01 24:0.01 25:0.02 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.03 32:0.01 33:0.01 34:0.03 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.05 42:0.01 43:0.29 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.83,0.24)        Musical_improvisation        ( 43:0.83 )        (  1:0.02 9:0.02 17:0.01 18:0.01 20:0.02 23:0.03 31:0.33 34:0.28 43:0.24 44:0.02 )   
    (0.43,0.58)        Music_production        ( 34:0.37 43:0.43 )        (  19:0.02 20:0.03 25:0.02 31:0.01 34:0.22 41:0.07 43:0.58 49:0.02 )   
    (0.99,0.0)        Dub_music        ( 43:0.99 )        (  )   
    (0.99,0.0)        Ska        ( 43:0.99 )        (  )   
    (0.99,0.0)        Fiddler_Records_artists        ( 43:0.99 )        (  )   
    (0.99,0.0)        Eulogy_Records_artists        ( 43:0.99 )        (  )   
    (0.4,0.59)        Anarchist_musicians        ( 20:0.18 34:0.33 43:0.4 )        (  17:0.01 20:0.15 34:0.22 43:0.59 )   
    (0.99,0.0)        Ruthless_Records_%28Chicago%29_artists        ( 43:0.99 )        (  )   
    (0.99,0.0)        Emo        ( 43:0.99 )        (  )   
    (0.98,0.0)        Contemporary_folk_subgenres        ( 43:0.98 )        (  )   
    (0.98,0.0)        DRT_Entertainment_artists        ( 43:0.98 )        (  )   
    (0.97,0.0)        Playground_Music_Scandinavia_artists        ( 43:0.97 )        (  )   
    (0.97,0.0)        Black_Market_Activities_artists        ( 43:0.97 )        (  )   
    (0.95,0.0)        Bieler_Bros._Records_artists        ( 43:0.95 )        (  )   
    (0.95,0.0)        Nitro_Records_artists        ( 43:0.95 )        (  )   
       
    Best topcats   
       
    Keywords   
    member:368.0 music:186.0 artist:164.0 record:137.0 musician:66.0 band:54.0 album:28.0 languag:16.0 from:16.0 label:15.0 list:13.0 rock:12.0 japan:11.0 song:11.0 american:11.0    
       
    ============Cluster 44============   
    20 best categories   
    (0.96,0.3)        Sports_anime_and_manga        ( 44:0.96 )        (  0:0.01 1:0.01 2:0.01 3:0.02 4:0.01 5:0.02 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.02 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.02 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.3 45:0.02 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (0.74,0.36)        Visual_novels        ( 27:0.19 44:0.74 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.02 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.02 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.1 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.02 44:0.36 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 )   
    (1.0,0.0)        Occult_detective_anime_and_manga        ( 44:1.0 )        (  )   
    (0.99,0.0)        Western_%28genre%29_anime_and_manga        ( 44:0.99 )        (  )   
    (0.99,0.0)        ASCII_Media_Works_games        ( 44:0.99 )        (  )   
    (0.97,0.0)        Works_by_Fujihiko_Hosono        ( 44:0.97 )        (  )   
    (0.97,0.0)        Maria-sama_ga_Miteru        ( 44:0.97 )        (  )   
    (0.97,0.0)        Negima        ( 44:0.97 )        (  )   
    (0.97,0.0)        Works_by_Rumiko_Takahashi        ( 44:0.97 )        (  )   
    (0.97,0.0)        Rurouni_Kenshin        ( 44:0.97 )        (  )   
    (0.97,0.0)        Medical_anime_and_manga        ( 44:0.97 )        (  )   
    (0.96,0.0)        Ecchi_anime_and_manga        ( 44:0.96 )        (  )   
    (0.96,0.0)        Parody_anime_and_manga        ( 44:0.96 )        (  )   
    (0.96,0.0)        Baseball_anime_and_manga        ( 44:0.96 )        (  )   
    (0.96,0.0)        Theatre-themed_anime_and_manga        ( 44:0.96 )        (  )   
    (0.96,0.0)        Saiyuki_%28manga%29        ( 44:0.96 )        (  )   
    (0.95,0.0)        Crime_anime_and_manga        ( 44:0.95 )        (  )   
    (0.95,0.0)        MediaWorks_games        ( 44:0.95 )        (  )   
    (0.94,0.0)        Mystery_anime_and_manga        ( 44:0.94 )        (  )   
    (0.94,0.0)        Yuri        ( 44:0.94 )        (  )   
       
    Best topcats   
       
    Keywords   
    japan:32.0 anim:24.0 manga:23.0 member:20.0 film:13.0 seri:6.0 novel:6.0 fiction:6.0 work:5.0 list:5.0 base:4.0 game:4.0 theme:3.0 prize:3.0 relat:3.0    
       
    ============Cluster 45============   
    20 best categories   
    (0.8,0.99)        Baseball_rules        ( 0:0.12 45:0.8 )        (  45:0.99 )   
    (0.78,0.83)        Major_League_Baseball_controversies        ( 18:0.12 45:0.78 )        (  0:0.1 2:0.01 3:0.01 18:0.01 25:0.02 45:0.83 )   
    (0.81,0.79)        Baseball_terminology        ( 45:0.81 )        (  0:0.07 3:0.01 6:0.03 18:0.02 19:0.01 45:0.79 48:0.03 )   
    (0.73,0.75)        Baseball_occupations        ( 45:0.73 )        (  0:0.05 3:0.01 8:0.01 18:0.04 20:0.01 30:0.05 45:0.75 46:0.03 49:0.01 )   
    (0.99,0.0)        Major_League_Baseball_rules        ( 45:0.99 )        (  )   
    (0.99,0.0)        Baseball_players_suspended_for_drug_offenses        ( 45:0.99 )        (  )   
    (0.99,0.0)        Tommy_John_surgery_recipients        ( 45:0.99 )        (  )   
    (0.98,0.0)        Major_League_Baseball_statistics        ( 45:0.98 )        (  )   
    (0.52,0.45)        Baseball_organizations        ( 45:0.52 46:0.18 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.02 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.45 46:0.05 47:0.01 48:0.01 49:0.01 )   
    (0.95,0.0)        Major_League_Baseball_lists        ( 45:0.95 )        (  )   
    (0.92,0.0)        Pitching_statistics        ( 45:0.92 )        (  )   
    (0.9,0.0)        International_League_Hall_of_Fame_inductees        ( 45:0.9 )        (  )   
    (0.88,0.0)        Baseball_leagues        ( 45:0.88 )        (  )   
    (0.88,0.0)        Fielding_statistics        ( 45:0.88 )        (  )   
    (0.87,0.0)        Baseball        ( 45:0.87 )        (  )   
    (0.86,0.0)        Baseball_pitching        ( 45:0.86 )        (  )   
    (0.86,0.0)        Batting_%28baseball%29        ( 45:0.86 )        (  )   
    (0.85,0.0)        Baseball_positions        ( 45:0.85 )        (  )   
    (0.84,0.0)        Major_League_Baseball_trophies_and_awards        ( 45:0.84 )        (  )   
    (0.84,0.0)        Major_League_Baseball_players_with_retired_numbers        ( 45:0.84 )        (  )   
       
    Best topcats   
       
    Keywords   
    baseb:48.0 leagu:14.0 major:11.0 hall:6.0 statist:6.0 fame:6.0 sport:4.0 trophi:3.0 unit:3.0 state:3.0 induct:3.0 award:3.0 cultur:3.0 player:3.0 japan:2.0    
       
    ============Cluster 46============   
    20 best categories   
    (0.93,0.88)        American_football_trophies_and_awards        ( 46:0.93 )        (  3:0.05 8:0.03 30:0.01 46:0.88 )   
    (0.95,0.81)        College_football_controversies        ( 46:0.95 )        (  3:0.13 8:0.02 18:0.03 46:0.81 )   
    (0.76,0.81)        College_basketball_controversies_in_the_United_States        ( 46:0.76 )        (  3:0.13 8:0.02 18:0.03 46:0.81 )   
    (0.85,0.63)        American_football_terminology        ( 46:0.85 )        (  0:0.01 8:0.01 18:0.03 19:0.01 21:0.01 23:0.05 46:0.63 )   
    (0.99,0.34)        American_football_records_and_statistics        ( 46:0.99 )        (  0:0.01 1:0.01 2:0.01 3:0.02 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.34 47:0.01 48:0.01 49:0.01 )   
    (0.32,0.84)        Coaching_awards        ( 2:0.14 3:0.39 45:0.14 46:0.32 )        (  3:0.08 8:0.04 29:0.01 46:0.84 )   
    (0.61,0.41)        Basketball_museums_and_halls_of_fame        ( 3:0.22 46:0.61 )        (  3:0.25 8:0.02 16:0.06 18:0.01 20:0.02 29:0.06 30:0.02 32:0.04 40:0.03 45:0.03 46:0.41 )   
    (0.76,0.25)        Basketball_personnel        ( 0:0.14 46:0.76 )        (  3:0.63 8:0.03 16:0.02 26:0.02 46:0.25 )   
    (0.99,0.0)        National_Football_League_10,000_yard_rushers        ( 46:0.99 )        (  )   
    (0.98,0.0)        College_football_coach_of_the_year_awards_in_the_United_States        ( 46:0.98 )        (  )   
    (0.97,0.0)        Ed_Block_Courage_Award_recipients        ( 46:0.97 )        (  )   
    (0.96,0.0)        College_football_awards        ( 46:0.96 )        (  )   
    (0.96,0.0)        National_Football_League_rivalries        ( 46:0.96 )        (  )   
    (0.95,0.0)        American_football_websites        ( 46:0.95 )        (  )   
    (0.95,0.0)        Sports_museums_in_Ohio        ( 46:0.95 )        (  )   
    (0.95,0.0)        American_football_museums_and_halls_of_fame        ( 46:0.95 )        (  )   
    (0.94,0.0)        History_of_American_football        ( 46:0.94 )        (  )   
    (0.94,0.0)        National_Football_League_lists        ( 46:0.94 )        (  )   
    (0.93,0.0)        Canadian_football_terminology        ( 46:0.93 )        (  )   
    (0.93,0.0)        World_Bowl_MVPs        ( 46:0.93 )        (  )   
       
    Best topcats   
       
    Keywords   
    footbal:50.0 american:32.0 sport:31.0 basketb:31.0 award:29.0 unit:20.0 colleg:20.0 state:19.0 nation:17.0 hall:17.0 fame:17.0 trophi:14.0 leagu:12.0 associ:8.0 museum:8.0    
       
    ============Cluster 47============   
    20 best categories   
    (0.41,0.74)        Engineering_trade_unions        ( 8:0.13 18:0.33 19:0.11 47:0.41 )        (  8:0.03 18:0.11 33:0.11 47:0.74 )   
    (0.93,0.0)        Election_campaign_terms        ( 47:0.93 )        (  )   
    (0.91,0.0)        Party_switching        ( 47:0.91 )        (  )   
    (0.87,0.0)        Christian_political_parties        ( 47:0.87 )        (  )   
    (0.87,0.0)        Communist_Party_of_Great_Britain_breakaway_groups        ( 47:0.87 )        (  )   
    (0.85,0.0)        Australian_Labor_Party_breakaway_groups        ( 28:0.11 47:0.85 )        (  )   
    (0.85,0.0)        Labour_Party_%28UK%29_breakaway_groups        ( 47:0.85 )        (  )   
    (0.85,0.0)        Feminism_in_Sweden        ( 35:0.11 47:0.85 )        (  )   
    (0.83,0.0)        Liberal_Party_%28UK%29_breakaway_groups        ( 36:0.16 47:0.83 )        (  )   
    (0.83,0.0)        Corruption_in_Canada        ( 47:0.83 )        (  )   
    (0.83,0.0)        Snap_elections        ( 47:0.83 )        (  )   
    (0.83,0.0)        Pensioners%27_parties        ( 47:0.83 )        (  )   
    (0.83,0.0)        Non-partisan_elections        ( 28:0.14 47:0.83 )        (  )   
    (0.81,0.0)        Social_Democratic_Federation_breakaway_groups        ( 47:0.81 )        (  )   
    (0.81,0.0)        Banned_political_parties        ( 47:0.81 )        (  )   
    (0.8,0.0)        Politics_of_Abkhazia        ( 47:0.8 )        (  )   
    (0.8,0.0)        Single-candidate_elections        ( 28:0.17 47:0.8 )        (  )   
    (0.79,0.0)        Anti-corruption_parties        ( 3:0.1 47:0.79 )        (  )   
    (0.79,0.0)        Conscription_in_Canada        ( 21:0.15 47:0.79 )        (  )   
    (0.79,0.0)        Mixed_electoral_systems        ( 23:0.18 47:0.79 )        (  )   
       
    Best topcats   
       
    Keywords   
    polit:131.0 list:77.0 relat:76.0 parti:34.0 minist:31.0 militari:19.0 peopl:18.0 personnel:17.0 elect:15.0 defenc:13.0 educ:12.0 countri:10.0 group:10.0 ministri:10.0 republ:10.0    
       
    ============Cluster 48============   
    20 best categories   
    (1.0,0.99)        Catalysts        ( 48:1.0 )        (  48:0.99 )   
    (0.98,0.99)        Membrane_biology        ( 48:0.98 )        (  48:0.99 )   
    (1.0,0.97)        Cell_cultures        ( 48:1.0 )        (  23:0.01 48:0.97 )   
    (0.96,1.0)        Oxidizing_agents        ( 48:0.96 )        (  48:1.0 )   
    (0.97,0.95)        Tissues        ( 48:0.97 )        (  18:0.02 48:0.95 )   
    (0.96,0.97)        Bases        ( 48:0.96 )        (  48:0.97 )   
    (0.96,0.96)        Epigenetics        ( 48:0.96 )        (  11:0.02 48:0.96 )   
    (0.93,0.98)        Fungal_diseases        ( 48:0.93 )        (  11:0.02 48:0.98 )   
    (0.97,0.94)        Chemical_synthesis        ( 48:0.97 )        (  17:0.05 48:0.94 )   
    (0.98,0.92)        Biology_and_pharmacology_of_chemical_elements        ( 48:0.98 )        (  21:0.05 24:0.02 48:0.92 )   
    (0.99,0.9)        Nucleotides        ( 48:0.99 )        (  23:0.09 48:0.9 )   
    (0.92,0.96)        Microbial_growth_and_nutrition        ( 48:0.92 )        (  11:0.01 17:0.02 23:0.01 48:0.96 )   
    (0.9,0.95)        Equilibrium_chemistry        ( 48:0.9 )        (  4:0.01 23:0.03 48:0.95 )   
    (0.87,0.97)        Titration        ( 23:0.11 48:0.87 )        (  4:0.02 48:0.97 )   
    (0.94,0.88)        Animal_physiology        ( 48:0.94 )        (  6:0.02 8:0.02 17:0.01 18:0.01 48:0.88 )   
    (0.88,0.89)        Household_chemicals        ( 48:0.88 )        (  18:0.04 19:0.03 48:0.89 )   
    (0.92,0.82)        Bacteriophages        ( 48:0.92 )        (  8:0.04 11:0.13 48:0.82 )   
    (0.9,0.83)        Corrosion        ( 48:0.9 )        (  19:0.12 23:0.02 24:0.02 48:0.83 )   
    (0.91,0.82)        Mobile_genetic_elements        ( 48:0.91 )        (  23:0.15 26:0.01 48:0.82 )   
    (0.82,0.9)        Surgical_instruments        ( 23:0.12 48:0.82 )        (  23:0.06 29:0.01 48:0.9 )   
       
    Best topcats   
    (0.68,0.0)        Chemistry        ( 17:0.17 48:0.68 )        (  )   
    (0.56,0.0)        Health        ( 8:0.12 18:0.24 48:0.56 )        (  )   
    (0.42,0.0)        Biology        ( 17:0.26 48:0.42 )        (  )   
    (0.21,0.17)        Natural_sciences        ( 8:0.19 17:0.36 23:0.16 48:0.21 )        (  8:0.1 11:0.03 12:0.02 17:0.19 18:0.04 23:0.06 24:0.01 26:0.03 28:0.01 35:0.01 48:0.17 49:0.01 )   
    (0.14,0.17)        Applied_sciences        ( 8:0.19 18:0.29 23:0.22 48:0.14 )        (  8:0.08 11:0.01 17:0.11 18:0.11 19:0.05 20:0.01 21:0.02 23:0.25 24:0.02 26:0.03 39:0.01 48:0.17 49:0.03 )   
    (0.2,0.0)        Nature        ( 18:0.29 39:0.21 48:0.2 49:0.11 )        (  )   
    (0.11,0.0)        Science        ( 17:0.59 23:0.18 48:0.11 )        (  )   
       
    Keywords   
    medic:50.0 disea:48.0 system:48.0 food:47.0 disord:43.0 miner:39.0 cloth:38.0 materi:37.0 chemic:36.0 organ:32.0 medicin:31.0 health:29.0 protein:29.0 equip:28.0 chemistri:28.0    
       
    ============Cluster 49============   
    20 best categories   
    (0.82,0.71)        Victorian_architecture        ( 49:0.82 )        (  12:0.02 26:0.02 28:0.09 33:0.07 36:0.04 39:0.04 49:0.71 )   
    (0.79,0.72)        Private_collections        ( 9:0.17 49:0.79 )        (  8:0.02 9:0.1 20:0.03 33:0.02 36:0.1 49:0.72 )   
    (0.61,0.78)        Architecture_museums        ( 36:0.15 49:0.61 )        (  8:0.03 20:0.05 30:0.03 33:0.01 36:0.07 49:0.78 )   
    (0.75,0.55)        20th-century_architectural_styles        ( 49:0.75 )        (  3:0.01 8:0.01 9:0.02 13:0.01 15:0.01 17:0.05 18:0.02 20:0.03 22:0.02 28:0.01 29:0.01 31:0.03 33:0.01 35:0.01 36:0.02 39:0.01 49:0.55 )   
    (0.58,0.68)        World%27s_Fair_sites        ( 49:0.58 )        (  3:0.01 8:0.02 12:0.07 46:0.2 49:0.68 )   
    (0.65,0.6)        Columns_and_entablature        ( 39:0.21 49:0.65 )        (  23:0.02 33:0.01 39:0.34 49:0.6 )   
    (0.66,0.54)        Roofs        ( 39:0.11 48:0.11 49:0.66 )        (  8:0.02 10:0.13 15:0.07 18:0.01 33:0.02 36:0.01 39:0.02 48:0.11 49:0.54 )   
    (0.7,0.49)        Constructivist_architecture        ( 15:0.17 49:0.7 )        (  9:0.02 15:0.25 17:0.14 19:0.02 20:0.06 49:0.49 )   
    (0.7,0.48)        Historic_preservation        ( 12:0.15 49:0.7 )        (  12:0.04 13:0.01 18:0.02 20:0.02 22:0.02 24:0.1 30:0.06 33:0.02 35:0.02 39:0.03 49:0.48 )   
    (0.86,0.3)        Architects        ( 49:0.86 )        (  6:0.03 8:0.02 9:0.06 13:0.01 17:0.04 18:0.02 19:0.02 20:0.05 22:0.01 24:0.02 30:0.01 31:0.01 32:0.03 33:0.04 36:0.05 39:0.02 40:0.01 49:0.3 )   
    (0.84,0.24)        Shingle_Style_architecture        ( 12:0.12 49:0.84 )        (  0:0.02 1:0.02 2:0.02 3:0.02 4:0.02 5:0.02 6:0.02 7:0.02 8:0.02 9:0.02 10:0.02 11:0.02 12:0.02 13:0.02 14:0.02 15:0.02 16:0.02 17:0.02 18:0.02 19:0.02 20:0.02 21:0.02 22:0.02 23:0.02 24:0.02 25:0.02 26:0.02 27:0.02 28:0.02 29:0.02 30:0.02 31:0.02 32:0.02 33:0.02 34:0.02 35:0.02 36:0.02 37:0.02 38:0.02 39:0.02 40:0.02 41:0.02 42:0.02 43:0.02 44:0.02 45:0.02 46:0.02 47:0.02 48:0.02 49:0.24 )   
    (0.67,0.38)        Historic_districts        ( 35:0.11 49:0.67 )        (  7:0.01 8:0.03 9:0.01 12:0.03 14:0.01 18:0.01 21:0.03 22:0.08 28:0.03 33:0.12 35:0.01 36:0.1 39:0.01 49:0.38 )   
    (0.82,0.19)        Historic_sites        ( 12:0.14 49:0.82 )        (  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.03 10:0.01 11:0.01 12:0.05 13:0.01 14:0.01 15:0.01 16:0.01 17:0.02 18:0.04 19:0.01 20:0.01 21:0.05 22:0.01 23:0.03 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.05 34:0.01 35:0.01 36:0.03 37:0.01 38:0.01 39:0.09 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.19 )   
    (0.57,0.42)        Architectural_theory        ( 17:0.21 23:0.1 49:0.57 )        (  9:0.1 17:0.26 20:0.06 23:0.02 39:0.09 49:0.42 )   
    (0.76,0.22)        Festivals        ( 49:0.76 )        (  0:0.01 5:0.01 8:0.02 9:0.01 13:0.01 18:0.02 20:0.05 24:0.01 25:0.05 26:0.02 28:0.01 29:0.02 31:0.09 33:0.01 35:0.01 36:0.01 37:0.01 38:0.05 39:0.05 41:0.01 43:0.08 48:0.02 49:0.22 )   
    (0.98,0.0)        Former_fire_stations        ( 49:0.98 )        (  )   
    (0.98,0.0)        Art_fair        ( 49:0.98 )        (  )   
    (0.98,0.0)        Cast-iron_architecture        ( 49:0.98 )        (  )   
    (0.97,0.0)        Beaux-Arts_architecture        ( 49:0.97 )        (  )   
    (0.97,0.0)        Art_museums_and_galleries        ( 49:0.97 )        (  )   
       
    Best topcats   
    (0.45,0.0)        Architecture        ( 18:0.19 23:0.18 49:0.45 )        (  )   
    (0.2,0.0)        Arts        ( 18:0.26 20:0.18 49:0.2 )        (  )   
    (0.11,0.0)        Nature        ( 18:0.29 39:0.21 48:0.2 49:0.11 )        (  )   
       
    Keywords   
    architectur:209.0 museum:121.0 art:104.0 unit:103.0 build:97.0 state:87.0 architect:84.0 attract:58.0 visitor:55.0 histor:50.0 nation:42.0 structur:37.0 reviv:34.0 histori:34.0 place:34.0  
  
  
**100 Clusters**

    ============Cluster 0============
    20 best categories
    (0.51,0.0)	Women%27s_gymnastics	( 0:0.51 1:0.27 45:0.13 )	(  )
    (0.5,0.0)	Lists_of_topics_by_region	( 0:0.5 86:0.11 )	(  )
    (0.47,0.0)	College_gymnastics_in_the_United_States	( 0:0.47 1:0.31 45:0.15 )	(  )
    (0.45,0.0)	Lists_of_United_States_state_symbols_by_state	( 0:0.45 23:0.17 )	(  )
    (0.44,0.0)	Michigan_Neighborhood_Enterprise_Zone	( 0:0.44 )	(  )
    (0.37,0.0)	Artificial_whitewater_courses	( 0:0.37 )	(  )
    (0.36,0.0)	School_buildings_in_Oregon	( 0:0.36 23:0.41 42:0.11 )	(  )
    (0.33,0.0)	Lists_of_museums_in_the_United_States	( 0:0.33 23:0.34 )	(  )
    (0.31,0.01)	Lists_of_school_districts	( 0:0.31 42:0.35 )	(  )
    (0.32,0.0)	Isthmuses	( 0:0.32 59:0.12 )	(  )
    (0.31,0.0)	Kountze_family	( 0:0.31 23:0.14 28:0.12 42:0.17 )	(  )
    (0.31,0.0)	Wisconsin_technical_colleges	( 0:0.31 42:0.52 53:0.1 )	(  )
    
    Best topcats
    
    Keywords
    state:5.0 list:4.0 unit:3.0 gymnast:2.0 school:2.0 colleg:2.0 artifici:1.0 museum:1.0 michigan:1.0 cour:1.0 famili:1.0 oregon:1.0 wisconsin:1.0 neighborhood:1.0 isthmu:1.0
    
    ============Cluster 1============
    20 best categories
    (0.68,0.42)	Baseball_organizations	( 1:0.68 )	(  1:0.42 16:0.08 82:0.01 )
    (0.56,0.48)	Baseball_occupations	( 1:0.56 16:0.29 )	(  1:0.48 16:0.33 27:0.02 28:0.02 41:0.03 47:0.01 59:0.02 74:0.01 82:0.04 )
    (0.41,0.62)	Baseball_rules	( 1:0.41 16:0.4 )	(  1:0.62 16:0.37 )
    (0.86,0.15)	Baseball_lists	( 1:0.86 )	(  1:0.15 16:0.12 )
    (0.76,0.22)	Sports_drafts	( 1:0.76 )	(  1:0.22 2:0.03 16:0.03 32:0.03 43:0.24 50:0.02 58:0.05 75:0.02 84:0.04 93:0.02 )
    (0.96,0.0)	Major_League_Baseball_labor_disputes	( 1:0.96 )	(  )
    (0.37,0.59)	Sports_labor_disputes	( 1:0.37 58:0.4 )	(  1:0.59 50:0.06 58:0.3 59:0.02 )
    (0.67,0.25)	Baseball_trophies_and_awards	( 1:0.67 42:0.12 )	(  1:0.25 16:0.17 23:0.01 27:0.04 46:0.01 73:0.02 )
    (0.9,0.0)	Indoor_soccer	( 1:0.9 )	(  )
    (0.87,0.0)	Indoor_football	( 1:0.87 43:0.11 )	(  )
    (0.86,0.0)	Baseball_magazines	( 1:0.86 )	(  )
    (0.85,0.0)	Major_League_Baseball_culture	( 1:0.85 )	(  )
    (0.84,0.0)	Baseball_websites	( 1:0.84 )	(  )
    (0.83,0.0)	Lacrosse_governing_bodies_of_the_United_States	( 1:0.83 73:0.11 )	(  )
    (0.83,0.0)	Baseball_leagues	( 1:0.83 16:0.15 )	(  )
    (0.82,0.0)	Baseball	( 1:0.82 16:0.16 )	(  )
    (0.53,0.29)	Basketball_organizations	( 1:0.53 43:0.22 )	(  1:0.29 31:0.13 34:0.03 43:0.09 45:0.06 50:0.26 84:0.12 )
    (0.48,0.33)	College_sports_trophies_and_awards_in_the_United_States	( 1:0.48 27:0.11 45:0.11 73:0.14 )	(  1:0.33 16:0.03 27:0.02 42:0.03 43:0.25 50:0.03 58:0.02 73:0.05 )
    (0.81,0.0)	Lacrosse_in_the_United_States	( 1:0.81 )	(  )
    (0.81,0.0)	College_baseball_in_the_United_States	( 1:0.81 )	(  )
    
    Best topcats
    
    Keywords
    sport:60.0 baseb:51.0 unit:28.0 state:28.0 footbal:25.0 leagu:25.0 venu:21.0 basketb:21.0 colleg:18.0 award:17.0 nation:16.0 lacross:14.0 american:13.0 trophi:11.0 major:11.0
    
    ============Cluster 2============
    20 best categories
    (0.23,0.29)	Canadian_football_trophies_and_awards	( 1:0.24 2:0.23 43:0.28 50:0.2 )	(  1:0.13 2:0.29 27:0.03 43:0.25 50:0.2 58:0.01 75:0.07 )
    (0.51,0.0)	Molson_family	( 1:0.11 2:0.51 28:0.11 73:0.11 )	(  )
    (0.45,0.0)	Lists_of_populated_places_in_Canada	( 2:0.45 29:0.32 48:0.12 )	(  )
    (0.44,0.0)	Canadian_Football_League_seasons	( 2:0.44 43:0.37 )	(  )
    (0.43,0.0)	Presidents_of_the_Saint-Jean-Baptiste_Society_of_Montreal	( 2:0.43 87:0.15 89:0.3 )	(  )
    (0.39,0.0)	Military_forts_in_Acadia	( 2:0.39 59:0.51 )	(  )
    (0.38,0.0)	CIS_football_trophies_and_awards	( 1:0.21 2:0.38 43:0.11 50:0.27 )	(  )
    (0.38,0.0)	Ch%C3%A2teauesque_architecture_in_Canada	( 2:0.38 23:0.46 )	(  )
    (0.36,0.0)	Orders,_decorations,_and_medals_of_Canada	( 2:0.36 35:0.21 82:0.23 )	(  )
    (0.35,0.0)	Second_Empire_architecture_in_Canada	( 2:0.35 23:0.61 )	(  )
    (0.34,0.0)	Canadian_Football_League_Draft	( 1:0.17 2:0.34 43:0.43 )	(  )
    (0.33,0.0)	Sport_in_Western_Canada	( 1:0.19 2:0.33 50:0.24 58:0.2 )	(  )
    (0.33,0.0)	Scottish_baronial_architecture_in_Canada	( 2:0.33 23:0.47 )	(  )
    (0.32,0.0)	Allan_Cup	( 1:0.14 2:0.32 50:0.22 58:0.25 )	(  )
    (0.31,0.0)	Canadian_Gaelic	( 2:0.31 37:0.16 59:0.2 )	(  )
    (0.31,0.0)	Vocational_education_in_Canada	( 2:0.31 42:0.18 73:0.41 )	(  )
    
    Best topcats
    
    Keywords
    canada:7.0 footbal:4.0 canadian:4.0 architectur:3.0 trophi:2.0 leagu:2.0 award:2.0 scottish:1.0 sport:1.0 jean:1.0 allan:1.0 educ:1.0 famili:1.0 medal:1.0 montreal:1.0
    
    ============Cluster 3============
    20 best categories
    (0.96,0.0)	Professional_wrestling_controversies	( 3:0.96 )	(  )
    (0.92,0.0)	American_Wrestling_Association	( 3:0.92 )	(  )
    (0.9,0.01)	Sport_in_Mexico	( 3:0.9 )	(  0:0.01 1:0.01 2:0.01 3:0.01 4:0.01 5:0.01 6:0.01 7:0.01 8:0.01 9:0.01 10:0.01 11:0.01 12:0.01 13:0.01 14:0.01 15:0.01 16:0.01 17:0.01 18:0.01 19:0.01 20:0.01 21:0.01 22:0.01 23:0.01 24:0.01 25:0.01 26:0.01 27:0.01 28:0.01 29:0.01 30:0.01 31:0.01 32:0.01 33:0.01 34:0.01 35:0.01 36:0.01 37:0.01 38:0.01 39:0.01 40:0.01 41:0.01 42:0.01 43:0.01 44:0.01 45:0.01 46:0.01 47:0.01 48:0.01 49:0.01 50:0.01 51:0.01 52:0.01 53:0.01 54:0.01 55:0.01 56:0.01 57:0.01 58:0.01 59:0.01 60:0.01 61:0.01 62:0.01 63:0.01 64:0.01 65:0.01 66:0.01 67:0.01 68:0.01 69:0.01 70:0.01 71:0.01 72:0.01 73:0.01 74:0.01 75:0.01 76:0.01 77:0.01 78:0.01 79:0.01 80:0.01 81:0.01 82:0.01 83:0.01 84:0.01 85:0.01 86:0.01 87:0.01 88:0.01 89:0.01 90:0.01 91:0.01 92:0.01 93:0.01 94:0.01 95:0.01 96:0.01 97:0.01 98:0.01 99:0.01 )
    (0.91,0.0)	Professional_wrestling_in_Canada	( 3:0.91 )	(  )
    (0.89,0.0)	WrestleMania	( 3:0.89 )	(  )
    (0.86,0.0)	Professional_wrestling_referees	( 3:0.86 )	(  )
    (0.85,0.0)	WWE_webcasts	( 3:0.85 )	(  )
    (0.85,0.0)	History_of_professional_wrestling	( 3:0.85 59:0.1 )	(  )
    (0.84,0.0)	WWE_SmackDown	( 3:0.84 )	(  )
    (0.81,0.0)	Familicides	( 3:0.81 )	(  )
    (0.81,0.0)	WWE_Raw	( 3:0.81 )	(  )
    (0.79,0.0)	Filmed_deaths_from_falls	( 3:0.79 27:0.11 )	(  )
    (0.78,0.0)	Lucha_libre	( 3:0.78 )	(  )
    (0.78,0.0)	Professional_wrestling_halls_of_fame	( 3:0.78 46:0.11 )	(  )
    (0.77,0.0)	WWE_Hall_of_Fame	( 3:0.77 )	(  )
    (0.77,0.0)	Professional_Wrestling_Hall_of_Fame	( 3:0.77 )	(  )
    (0.74,0.0)	Sports_in_North_Carolina	( 3:0.74 )	(  )
    (0.71,0.0)	Professional_wrestling	( 3:0.71 27:0.1 )	(  )
    (0.69,0.0)	Television_series_by_WWE	( 3:0.69 )	(  )
    (0.66,0.0)	Mock_combat	( 3:0.66 )	(  )
    
    Best topcats
    
    Keywords
    wrestl:11.0 profess:8.0 sport:6.0 wwe:6.0 peopl:3.0 box:3.0 hall:3.0 fame:3.0 death:2.0 entertain:2.0 sportspeopl:2.0 nicknam:2.0 compani:2.0 combat:2.0 japan:1.0
    
    ============Cluster 4============
    20 best categories
    (0.62,0.0)	Natural_history_of_Bermuda	( 4:0.62 8:0.33 )	(  )
    (0.56,0.0)	Controversial_bird_taxa	( 4:0.56 8:0.18 21:0.12 )	(  )
    (0.56,0.0)	Cave_birds	( 4:0.56 8:0.32 )	(  )
    (0.45,0.0)	Animals_described_in_1834	( 4:0.45 7:0.1 8:0.16 55:0.21 )	(  )
    (0.44,0.0)	Brood_parasites	( 4:0.44 8:0.42 )	(  )
    
    Best topcats
    
    Keywords
    bird:2.0 natur:1.0 cave:1.0 controversi:1.0 bermuda:1.0 brood:1.0 parasit:1.0 anim:1.0 describ:1.0 histori:1.0 taxa:1.0
    
    ============Cluster 5============
    20 best categories
    (0.64,0.82)	Papal_encyclicals	( 5:0.64 65:0.18 )	(  5:0.82 31:0.07 59:0.02 65:0.02 99:0.01 )
    (0.54,0.55)	Mount_Athos	( 5:0.54 59:0.12 64:0.15 )	(  5:0.55 23:0.01 33:0.04 64:0.05 65:0.01 66:0.02 72:0.06 79:0.03 )
    (0.55,0.44)	Liturgical_calendar	( 5:0.55 72:0.11 74:0.13 )	(  5:0.44 9:0.02 12:0.01 23:0.02 27:0.02 47:0.08 59:0.02 62:0.01 64:0.15 72:0.07 74:0.09 )
    (0.96,0.0)	Works_by_Pope_Benedict_XVI	( 5:0.96 )	(  )
    (0.96,0.0)	431	( 5:0.96 )	(  )
    (0.91,0.0)	381	( 5:0.91 )	(  )
    (0.9,0.0)	Works_by_Pope_Paul_VI	( 5:0.9 )	(  )
    (0.63,0.26)	Saint_Thomas_Christians	( 5:0.63 60:0.1 97:0.21 )	(  5:0.26 9:0.03 20:0.02 27:0.01 36:0.02 41:0.01 42:0.02 60:0.06 73:0.04 82:0.01 87:0.01 95:0.03 97:0.02 )
    (0.89,0.0)	Burials_in_catacombs	( 5:0.89 )	(  )
    (0.88,0.0)	Missals	( 5:0.88 )	(  )
    (0.87,0.0)	5th-century_Christianity	( 5:0.87 )	(  )
    (0.86,0.0)	Apostolic_constitutions	( 5:0.86 31:0.11 )	(  )
    (0.86,0.0)	Lists_of_saints	( 5:0.86 )	(  )
    (0.86,0.0)	Documents_of_the_Second_Vatican_Council	( 5:0.86 )	(  )
    (0.86,0.0)	7th-century_Christianity	( 5:0.86 )	(  )
    (0.85,0.0)	Roman_Catholic_missionary_work	( 5:0.85 )	(  )
    (0.85,0.0)	Startsy	( 5:0.85 )	(  )
    (0.83,0.0)	451	( 5:0.83 64:0.11 )	(  )
    (0.83,0.0)	Hermits	( 5:0.83 72:0.11 )	(  )
    (0.83,0.0)	325	( 5:0.83 )	(  )
    
    Best topcats
    (0.2,0.0)	Belief	( 5:0.2 47:0.14 65:0.48 )	(  )
    (0.09,0.07)	Religion	( 65:0.48 72:0.34 )	(  5:0.07 30:0.01 31:0.02 47:0.04 51:0.02 59:0.06 60:0.05 65:0.16 72:0.16 73:0.03 74:0.03 )
    
    Keywords
    christian:87.0 religi:34.0 centuri:30.0 cathol:24.0 church:19.0 religion:19.0 roman:16.0 saint:14.0 text:14.0 dai:11.0 work:11.0 mormon:9.0 histori:8.0 movement:8.0 pope:8.0
    
    ============Cluster 6============
    20 best categories
    (0.97,0.0)	Sport_in_South_Tyrol	( 6:0.97 )	(  )
    (0.51,0.45)	Golf_awards	( 6:0.51 27:0.16 43:0.15 )	(  1:0.11 6:0.45 23:0.02 27:0.05 43:0.03 46:0.28 73:0.03 87:0.01 )
    (0.93,0.0)	Recurring_events_missing_year_of_establishment	( 6:0.93 )	(  )
    (0.92,0.0)	Women%27s_cycle_racing	( 6:0.92 )	(  )
    (0.89,0.0)	Cyclo-cross	( 6:0.89 )	(  )
    (0.87,0.0)	Cycle_racing_in_the_United_Kingdom	( 6:0.87 )	(  )
    (0.86,0.0)	Sport_in_Lombardy	( 6:0.86 )	(  )
    (0.84,0.0)	Cycling_teams	( 6:0.84 )	(  )
    (0.84,0.0)	Defunct_cycling_teams	( 6:0.84 )	(  )
    (0.83,0.0)	Vuelta_a_Espa%C3%B1a_winners	( 6:0.83 )	(  )
    (0.82,0.0)	Golf_in_Australia	( 6:0.82 )	(  )
    (0.82,0.0)	UCI_America_Tour	( 6:0.82 81:0.13 )	(  )
    (0.81,0.0)	Golf_records_and_rankings	( 6:0.81 27:0.1 )	(  )
    (0.81,0.0)	Giro_d%27Italia_winners	( 6:0.81 )	(  )
    (0.77,0.0)	Cycle_racing_in_Australia	( 6:0.77 84:0.18 )	(  )
    (0.75,0.0)	Union_Cycliste_Internationale	( 6:0.75 31:0.17 )	(  )
    (0.72,0.0)	UCI_World_Champions	( 6:0.72 )	(  )
    (0.71,0.0)	Tour_de_France_winners	( 6:0.71 )	(  )
    (0.71,0.0)	Sport_in_Trentino	( 6:0.71 45:0.21 )	(  )
    (0.68,0.0)	Cycle_racing	( 6:0.68 74:0.11 )	(  )
    
    Best topcats
    
    Keywords
    golf:18.0 cycl:14.0 sport:12.0 race:12.0 event:6.0 unit:6.0 competit:5.0 state:5.0 recur:5.0 motorcycl:5.0 establish:4.0 organ:3.0 organi:3.0 hall:3.0 fame:3.0
    
    ============Cluster 7============
    20 best categories
    (0.97,0.0)	Bats	( 7:0.97 )	(  )
    (0.86,0.0)	Elephant_shrews	( 7:0.86 )	(  )
    (0.83,0.0)	Delphinus_constellation	( 7:0.83 )	(  )
    (0.73,0.0)	Cave_organisms	( 7:0.73 21:0.17 )	(  )
    (0.67,0.0)	Marine_mammals	( 7:0.67 74:0.1 )	(  )
    (0.35,0.32)	Megafauna	( 7:0.35 21:0.12 37:0.13 74:0.23 )	(  7:0.32 8:0.02 17:0.01 21:0.03 27:0.02 37:0.05 47:0.02 48:0.03 54:0.01 59:0.02 72:0.08 74:0.13 78:0.03 )
    (0.65,0.0)	Megafauna_of_Africa	( 7:0.65 74:0.13 )	(  )
    (0.65,0.0)	Natural_history_of_Venezuela	( 7:0.65 74:0.25 )	(  )
    (0.65,0.0)	Pliocene_extinctions	( 7:0.65 74:0.19 )	(  )
    (0.65,0.0)	Extinct_cave_organisms	( 7:0.65 74:0.2 )	(  )
    (0.64,0.0)	EDGE_Species	( 7:0.64 74:0.16 )	(  )
    (0.63,0.0)	White_River_Fauna	( 7:0.63 21:0.12 74:0.17 )	(  )
    (0.56,0.0)	Megafauna_of_South_America	( 7:0.56 74:0.2 )	(  )
    (0.54,0.0)	Predators	( 7:0.54 27:0.12 )	(  )
    (0.52,0.0)	Megafauna_of_Australia	( 7:0.52 74:0.21 )	(  )
    (0.51,0.0)	Paleocene_extinctions	( 7:0.51 21:0.3 )	(  )
    (0.51,0.0)	Miocene_extinctions	( 7:0.51 21:0.19 74:0.22 )	(  )
    (0.46,0.0)	Chimpanzees	( 7:0.46 27:0.13 65:0.12 74:0.12 )	(  )
    (0.22,0.23)	Tool-using_species	( 7:0.22 8:0.27 74:0.2 )	(  7:0.23 17:0.02 22:0.03 27:0.07 47:0.02 48:0.01 54:0.1 59:0.01 65:0.2 72:0.01 74:0.15 78:0.02 91:0.09 )
    (0.45,0.0)	Eocene_extinctions	( 7:0.45 21:0.2 74:0.26 )	(  )
    
    Best topcats
    
    Keywords
    extinct:9.0 megafauna:6.0 anim:6.0 speci:3.0 cave:2.0 organ:2.0 america:2.0 mammal:2.0 natur:1.0 delphinu:1.0 oligocen:1.0 human:1.0 paleocen:1.0 tool:1.0 holocen:1.0
    
    ============Cluster 8============
    20 best categories
    (0.65,0.66)	Ornithology_lists	( 8:0.65 21:0.13 )	(  7:0.08 8:0.66 21:0.12 37:0.08 64:0.01 82:0.03 )
    (0.76,0.0)	Substances_used_in_homeopathy	( 8:0.76 21:0.15 )	(  )
    (0.73,0.0)	Coprophagous_animals	( 8:0.73 21:0.11 )	(  )
    (0.72,0.0)	Falconry	( 8:0.72 74:0.11 )	(  )
    (0.66,0.0)	Natural_monuments_of_Japan	( 8:0.66 )	(  )
    (0.66,0.0)	Lists_of_prehistoric_birds	( 8:0.66 21:0.12 )	(  )
    (0.57,0.0)	Carnivorous_animals	( 7:0.42 8:0.57 )	(  )
    (0.55,0.0)	Urban_animals	( 7:0.2 8:0.55 74:0.1 )	(  )
    (0.42,0.0)	Brood_parasites	( 4:0.44 8:0.42 )	(  )
    (0.41,0.0)	Scavengers	( 7:0.21 8:0.41 74:0.16 )	(  )
    (0.25,0.1)	Lists_of_birds	( 8:0.25 21:0.45 37:0.12 )	(  7:0.02 8:0.1 21:0.03 37:0.02 64:0.01 82:0.01 )
    (0.33,0.0)	Invasive_animal_species	( 7:0.25 8:0.33 21:0.16 )	(  )
    (0.33,0.0)	Natural_history_of_Bermuda	( 4:0.62 8:0.33 )	(  )
    (0.32,0.0)	Cave_birds	( 4:0.56 8:0.32 )	(  )
    
    Best topcats
    
    Keywords
    anim:4.0 bird:3.0 list:3.0 natur:2.0 japan:1.0 cave:1.0 carnivor:1.0 substanc:1.0 falconri:1.0 bermuda:1.0 scaveng:1.0 speci:1.0 inva:1.0 monument:1.0 brood:1.0
    
    ============Cluster 9============
    20 best categories
    (0.52,0.51)	Stuart_Scotland	( 9:0.52 59:0.4 )	(  9:0.51 13:0.01 18:0.01 23:0.01 33:0.06 38:0.02 47:0.03 49:0.02 59:0.24 68:0.03 72:0.02 74:0.02 )
    (0.98,0.0)	16th-century_soldiers	( 9:0.98 )	(  )
    (0.96,0.0)	17th-century_soldiers	( 9:0.96 )	(  )
    (0.95,0.0)	Signatories_to_the_Declaration_of_Arbroath	( 9:0.95 )	(  )
    (0.9,0.0)	Conflicts_in_1536	( 9:0.9 )	(  )
    (0.46,0.43)	Stuart_England	( 9:0.46 47:0.12 59:0.23 )	(  5:0.02 9:0.43 13:0.01 18:0.01 23:0.06 36:0.02 47:0.04 49:0.01 59:0.19 65:0.01 68:0.03 87:0.04 )
    (0.87,0.0)	Marshalsea	( 9:0.87 )	(  )
    (0.83,0.0)	English_subscribers_to_the_Solemn_League_and_Covenant_1643	( 9:0.83 38:0.12 )	(  )
    (0.4,0.41)	Tudor_England	( 9:0.4 59:0.21 74:0.12 )	(  5:0.04 9:0.41 23:0.1 27:0.05 47:0.02 59:0.15 61:0.01 68:0.04 74:0.02 88:0.01 )
    (0.81,0.0)	Conflicts_in_1460	( 9:0.81 13:0.16 )	(  )
    (0.79,0.0)	Conflicts_in_1485	( 9:0.79 13:0.18 )	(  )
    (0.78,0.0)	16th-century_people	( 9:0.78 )	(  )
    (0.76,0.0)	Lutenists	( 9:0.76 59:0.11 )	(  )
    (0.75,0.0)	15th_century_in_England	( 9:0.75 59:0.18 )	(  )
    (0.75,0.0)	16th-century_educators	( 9:0.75 )	(  )
    (0.74,0.0)	Cavaliers	( 9:0.74 38:0.1 )	(  )
    (0.74,0.0)	15th_century_in_Scotland	( 9:0.74 )	(  )
    (0.73,0.0)	Gunpowder_Plot	( 9:0.73 59:0.18 )	(  )
    (0.72,0.0)	Tudor_rebellions	( 9:0.72 59:0.24 )	(  )
    (0.72,0.0)	Real_tennis_players	( 9:0.72 33:0.21 )	(  )
    
    Best topcats
    
    Keywords
    centuri:27.0 conflict:20.0 england:11.0 english:10.0 peopl:7.0 kingdom:7.0 scotland:7.0 scottish:6.0 unit:6.0 tudor:5.0 british:5.0 histor:5.0 royal:4.0 establish:3.0 war:3.0
    
    ============Cluster 10============
    20 best categories
    (0.67,0.8)	Multiplayer_games	( 10:0.67 74:0.12 )	(  10:0.8 26:0.04 47:0.02 59:0.01 74:0.05 78:0.01 )
    (0.77,0.4)	Arcade_games	( 10:0.77 )	(  10:0.4 26:0.01 27:0.02 74:0.02 78:0.02 )
    (0.73,0.36)	Business_simulation_games	( 10:0.73 28:0.11 )	(  7:0.07 10:0.36 37:0.02 61:0.01 71:0.01 78:0.04 )
    (0.44,0.59)	Video_game_design	( 10:0.44 26:0.19 74:0.24 )	(  10:0.59 17:0.01 26:0.03 27:0.07 28:0.02 30:0.02 47:0.03 74:0.16 78:0.02 82:0.02 )
    (0.54,0.44)	Video_game_gameplay	( 10:0.54 74:0.22 )	(  10:0.44 17:0.01 26:0.11 27:0.02 72:0.02 74:0.12 78:0.01 )
    (0.47,0.52)	Video_game_organizations	( 10:0.47 27:0.1 )	(  10:0.52 26:0.02 27:0.03 28:0.06 30:0.04 31:0.04 47:0.01 74:0.02 )
    (0.98,0.0)	Spore_%282008_video_game%29	( 10:0.98 )	(  )
    (0.97,0.0)	Cancelled_ZX_Spectrum_games	( 10:0.97 )	(  )
    (0.51,0.46)	Role-playing_game_systems	( 10:0.51 78:0.22 )	(  10:0.46 26:0.02 27:0.03 30:0.05 36:0.04 50:0.01 54:0.02 72:0.02 74:0.03 78:0.3 )
    (0.97,0.0)	Hideo_Kojima_games	( 10:0.97 )	(  )
    (0.96,0.0)	1990s_in_video_gaming	( 10:0.96 )	(  )
    (0.96,0.0)	Cancelled_arcade_games	( 10:0.96 )	(  )
    (0.96,0.0)	Ed_Logg_games	( 10:0.96 )	(  )
    (0.95,0.0)	Cancelled_Gizmondo_games	( 10:0.95 )	(  )
    (0.95,0.0)	F-Zero	( 10:0.95 )	(  )
    (0.95,0.0)	Parody_video_games	( 10:0.95 )	(  )
    (0.95,0.0)	Video_board_games	( 10:0.95 )	(  )
    (0.94,0.0)	Head-to-head_arcade_games	( 10:0.94 )	(  )
    (0.94,0.0)	Nintendo_Vs._Series_games	( 10:0.94 )	(  )
    (0.94,0.0)	Simulation_video_games	( 10:0.94 )	(  )
    
    Best topcats
    (0.46,0.0)	Gaming	( 10:0.46 27:0.2 )	(  )
    
    Keywords
    game:298.0 video:137.0 cancel:30.0 develop:24.0 introduct:15.0 role:12.0 set:12.0 plai:12.0 board:10.0 sport:9.0 compani:9.0 system:9.0 fiction:8.0 list:8.0 card:7.0
    
    ============Cluster 11============
    20 best categories
    (0.39,0.55)	Blind_musicians	( 11:0.39 25:0.21 )	(  11:0.55 25:0.17 27:0.08 62:0.1 74:0.03 82:0.05 )
    (0.76,0.0)	International_Bluegrass_Music_Hall_of_Honor_inductees	( 11:0.76 )	(  )
    (0.76,0.0)	Songs_with_lyrics_by_Robert_Hunter	( 11:0.76 62:0.16 )	(  )
    (0.74,0.0)	Jewel_Records_artists	( 11:0.74 62:0.11 )	(  )
    (0.74,0.0)	Rising_Tide_Records_artists	( 11:0.74 62:0.2 )	(  )
    (0.74,0.0)	Shasta_Records_artists	( 11:0.74 27:0.14 62:0.1 )	(  )
    (0.71,0.0)	Duke_Records_artists	( 11:0.71 62:0.13 )	(  )
    (0.7,0.0)	Rounder_Records_artists	( 11:0.7 62:0.13 )	(  )
    (0.7,0.0)	The_Four_Tops_members	( 11:0.7 62:0.1 )	(  )
    (0.7,0.0)	Brooks_&_Dunn_members	( 11:0.7 62:0.25 )	(  )
    (0.7,0.0)	Country_Music_Hall_of_Fame_inductees	( 11:0.7 62:0.13 )	(  )
    (0.7,0.0)	Starday_Records_artists	( 11:0.7 62:0.14 )	(  )
    (0.69,0.0)	Sun_Records_artists	( 11:0.69 )	(  )
    (0.69,0.0)	Rebel_Records_artists	( 11:0.69 )	(  )
    (0.69,0.0)	S-K-O_members	( 11:0.69 62:0.3 )	(  )
    (0.68,0.0)	The_Highwaymen_%28country_supergroup%29_members	( 11:0.68 62:0.21 )	(  )
    (0.68,0.0)	Black_Top_Records_artists	( 11:0.68 )	(  )
    (0.68,0.0)	Rockabilly_Hall_of_Fame_inductees	( 11:0.68 62:0.11 )	(  )
    (0.67,0.0)	Tear_Drop_Records_artists	( 11:0.67 62:0.24 )	(  )
    (0.66,0.0)	The_Crickets_members	( 11:0.66 55:0.22 )	(  )
    
    Best topcats
    
    Keywords
    member:133.0 artist:86.0 record:79.0 band:17.0 music:13.0 musician:13.0 famili:7.0 brother:7.0 song:6.0 countri:6.0 hall:6.0 induct:6.0 fame:5.0 lyric:4.0 new:4.0
    
    ============Cluster 12============
    20 best categories
    (0.77,0.18)	News	( 12:0.77 30:0.17 )	(  12:0.18 27:0.09 30:0.12 31:0.07 47:0.05 59:0.03 65:0.01 74:0.02 77:0.08 87:0.02 )
    (0.7,0.23)	Radio	( 0:0.14 12:0.7 )	(  12:0.23 17:0.02 26:0.11 27:0.06 30:0.01 31:0.04 39:0.02 59:0.01 61:0.01 62:0.04 69:0.03 74:0.03 99:0.05 )
    (0.91,0.0)	Digital_television_by_country	( 12:0.91 )	(  )
    (0.82,0.08)	Sports_radio	( 1:0.11 12:0.82 )	(  12:0.08 19:0.1 27:0.05 44:0.01 62:0.04 )
    (0.57,0.32)	Business-related_television_series	( 12:0.57 28:0.1 77:0.22 )	(  1:0.01 12:0.32 27:0.03 28:0.03 30:0.03 62:0.01 77:0.12 82:0.03 )
    (0.87,0.0)	Television_news_music_packages	( 12:0.87 )	(  )
    (0.84,0.0)	CNBC	( 12:0.84 )	(  )
    (0.84,0.0)	Fox_Business_Network_programs	( 12:0.84 )	(  )
    (0.83,0.0)	Fox_Soccer_Channel_shows	( 12:0.83 50:0.13 )	(  )
    (0.83,0.0)	Satellite_radio	( 12:0.83 )	(  )
    (0.27,0.49)	Movie_channels	( 12:0.27 27:0.2 77:0.26 )	(  2:0.02 12:0.49 27:0.09 47:0.03 57:0.01 77:0.12 79:0.01 82:0.02 97:0.12 )
    (0.76,0.0)	Business-related_television_channels	( 12:0.76 28:0.13 )	(  )
    (0.75,0.0)	Movie_channels_in_Canada	( 12:0.75 )	(  )
    (0.74,0.0)	Television_presentation	( 12:0.74 74:0.14 )	(  )
    (0.74,0.0)	Religious_media	( 5:0.13 12:0.74 )	(  )
    (0.73,0.01)	Health_information_television_series	( 12:0.73 77:0.21 )	(  )
    (0.74,0.0)	Radio_stations	( 12:0.74 )	(  )
    (0.72,0.0)	Alternative_radio	( 12:0.72 )	(  )
    (0.72,0.0)	Lists_of_radio_stations	( 12:0.72 22:0.13 )	(  )
    (0.45,0.26)	Bandplans	( 12:0.45 26:0.28 74:0.11 )	(  6:0.03 12:0.26 17:0.02 26:0.14 63:0.1 69:0.22 74:0.07 99:0.12 )
    
    Best topcats
    
    Keywords
    televi:41.0 media:28.0 radio:23.0 show:19.0 network:14.0 channel:13.0 seri:12.0 sport:10.0 broadcast:10.0 program:7.0 compani:7.0 commun:6.0 unit:6.0 new:6.0 station:5.0
    
    ============Cluster 13============
    20 best categories
    (0.95,0.0)	World_War_I_mines	( 13:0.95 )	(  )
    (0.9,0.0)	Military_ranks_of_Switzerland	( 13:0.9 )	(  )
    (0.9,0.0)	World_War_I_sites	( 13:0.9 )	(  )
    (0.9,0.0)	Orders_of_battle	( 13:0.9 )	(  )
    (0.89,0.0)	Military_awards_and_decorations_of_Germany	( 13:0.89 )	(  )
    (0.88,0.01)	Battle_honours	( 13:0.88 )	(  )
    (0.89,0.0)	Military_of_Prussia	( 13:0.89 )	(  )
    (0.89,0.0)	Military_ranks_of_Denmark	( 13:0.89 66:0.1 )	(  )
    (0.89,0.0)	Military_awards_and_decorations_of_Vietnam	( 13:0.89 )	(  )
    (0.89,0.0)	Military_ranks_of_Norway	( 13:0.89 66:0.1 )	(  )
    (0.88,0.0)	Military_ranks_of_Austria	( 13:0.88 66:0.1 )	(  )
    (0.88,0.0)	Military_ranks_of_Sweden	( 13:0.88 )	(  )
    (0.87,0.0)	Military_units_and_formations_of_Italy	( 13:0.87 )	(  )
    (0.87,0.0)	American_Civil_War_orders_of_battle	( 13:0.87 )	(  )
    (0.85,0.0)	Military_awards_and_decorations_of_Italy	( 13:0.85 )	(  )
    (0.84,0.0)	Military_ranks_of_Finland	( 13:0.84 66:0.12 )	(  )
    (0.84,0.0)	Military_awards_and_decorations_of_Poland	( 13:0.84 )	(  )
    (0.84,0.0)	Military_ranks_of_the_Netherlands	( 13:0.84 )	(  )
    (0.83,0.0)	Military_awards_and_decorations_of_South_Africa	( 13:0.83 )	(  )
    (0.82,0.0)	Presidential_unit_citations	( 13:0.82 )	(  )
    
    Best topcats
    (0.24,0.16)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )	(  13:0.16 17:0.01 20:0.02 22:0.01 23:0.02 27:0.02 31:0.11 45:0.01 47:0.04 50:0.02 59:0.11 65:0.01 69:0.06 73:0.01 74:0.04 76:0.01 89:0.02 )
    
    Keywords
    militari:210.0 war:50.0 unit:45.0 armi:32.0 decor:31.0 histori:27.0 involv:24.0 forc:24.0 rank:21.0 format:20.0 award:19.0 state:17.0 special:14.0 list:14.0 order:14.0
    
    ============Cluster 14============
    20 best categories
    (0.91,0.75)	Convenience_foods	( 14:0.91 )	(  14:0.75 27:0.02 28:0.02 47:0.03 74:0.11 )
    (0.52,0.79)	Animal_fats	( 14:0.52 17:0.12 91:0.15 )	(  7:0.05 14:0.79 59:0.01 74:0.14 )
    (0.78,0.33)	Cooking	( 14:0.78 74:0.17 )	(  12:0.03 14:0.33 17:0.01 23:0.02 27:0.06 28:0.02 42:0.02 47:0.01 61:0.01 73:0.03 74:0.15 77:0.02 )
    (0.98,0.0)	Dips	( 14:0.98 )	(  )
    (0.98,0.0)	Puddings	( 14:0.98 )	(  )
    (0.97,0.0)	Dried_foods	( 14:0.97 )	(  )
    (0.97,0.0)	Charcuterie	( 14:0.97 )	(  )
    (0.97,0.0)	Hot_beverages	( 14:0.97 )	(  )
    (0.96,0.0)	Noodles	( 14:0.96 )	(  )
    (0.96,0.0)	Porridges	( 14:0.96 )	(  )
    (0.96,0.0)	Earth_oven	( 14:0.96 )	(  )
    (0.96,0.0)	Pies	( 14:0.96 )	(  )
    (0.96,0.0)	Pickles	( 14:0.96 )	(  )
    (0.96,0.0)	Sauces	( 14:0.96 )	(  )
    (0.96,0.0)	Pancakes	( 14:0.96 )	(  )
    (0.95,0.0)	Cold_beverages	( 14:0.95 )	(  )
    (0.94,0.0)	Holiday_foods	( 14:0.94 )	(  )
    (0.94,0.0)	Sandwiches	( 14:0.94 )	(  )
    (0.94,0.0)	Asian_cuisine	( 14:0.94 )	(  )
    (0.94,0.0)	Appetizers	( 14:0.94 )	(  )
    
    Best topcats
    
    Keywords
    food:42.0 product:10.0 cuisin:9.0 cultur:9.0 beverag:8.0 introduct:7.0 wine:6.0 drink:6.0 brand:6.0 cook:5.0 flavor:5.0 plant:5.0 edibl:5.0 ferment:4.0 base:4.0
    
    ============Cluster 15============
    20 best categories
    (0.66,0.0)	Nagoya_Grampus_Eight	( 15:0.66 50:0.3 )	(  )
    (0.53,0.0)	Sport_in_Gyeongsangnam-do	( 15:0.53 50:0.3 )	(  )
    (0.53,0.0)	Sport_in_Jeju-do	( 15:0.53 50:0.31 83:0.14 )	(  )
    (0.53,0.0)	Sport_in_Jeollanam-do	( 15:0.53 50:0.28 83:0.14 )	(  )
    (0.49,0.0)	Sport_in_Gyeongsangbuk-do	( 15:0.49 50:0.33 83:0.15 )	(  )
    (0.48,0.0)	Transport_in_Hokkaid%C5%8D	( 15:0.48 40:0.5 )	(  )
    (0.48,0.0)	Sport_in_Jeollabuk-do	( 15:0.48 50:0.39 )	(  )
    (0.47,0.0)	Sport_in_Gangwon	( 15:0.47 50:0.38 )	(  )
    (0.46,0.0)	History_of_Bangkok	( 15:0.46 59:0.18 )	(  )
    (0.46,0.0)	Sport_in_Gyeonggi	( 15:0.46 50:0.4 )	(  )
    (0.45,0.0)	National_parks_of_Thailand	( 15:0.45 48:0.43 )	(  )
    (0.43,0.0)	Provincial_capitals_in_Cambodia	( 15:0.43 29:0.14 59:0.22 )	(  )
    (0.42,0.0)	Cities_and_towns_devastated_by_the_2011_T%C5%8Dhoku_earthquake_and_tsunami	( 15:0.42 29:0.11 37:0.19 94:0.18 )	(  )
    (0.41,0.0)	Samsung_Electronics	( 15:0.41 28:0.14 50:0.28 )	(  )
    (0.4,0.0)	Sport_in_Daegu	( 1:0.16 15:0.4 50:0.28 83:0.13 )	(  )
    (0.39,0.01)	Sport_in_Bangkok	( 1:0.14 15:0.39 50:0.33 )	(  )
    (0.31,0.09)	Thai_society	( 15:0.31 31:0.28 72:0.15 )	(  5:0.01 15:0.09 18:0.04 20:0.03 23:0.01 31:0.06 40:0.01 42:0.01 59:0.01 60:0.05 72:0.01 75:0.01 87:0.03 94:0.03 )
    (0.4,0.0)	Spede_Pasanen	( 15:0.4 27:0.25 )	(  )
    (0.39,0.0)	Lists_of_places_in_Japan	( 15:0.39 29:0.26 48:0.13 )	(  )
    (0.38,0.0)	Subdivisions_of_Japan	( 15:0.38 29:0.31 59:0.18 )	(  )
    
    Best topcats
    
    Keywords
    sport:9.0 transport:4.0 japan:3.0 thailand:2.0 thai:2.0 park:2.0 prefectur:2.0 nation:2.0 cambodia:2.0 bangkok:2.0 subdivi:2.0 list:2.0 tokyo:1.0 tenrikyo:1.0 osaka:1.0
    
    ============Cluster 16============
    20 best categories
    (0.52,0.46)	Major_League_Baseball_controversies	( 1:0.27 16:0.52 47:0.1 )	(  1:0.51 16:0.46 )
    (0.92,0.0)	Baseball_players_suspended_for_drug_offenses	( 16:0.92 )	(  )
    (0.45,0.46)	Baseball_terminology	( 1:0.38 16:0.45 )	(  1:0.34 16:0.46 19:0.04 47:0.01 74:0.11 )
    (0.85,0.0)	Tommy_John_surgery_recipients	( 1:0.15 16:0.85 )	(  )
    (0.4,0.37)	Baseball_rules	( 1:0.41 16:0.4 )	(  1:0.62 16:0.37 )
    (0.71,0.0)	Major_League_Baseball_players_with_retired_numbers	( 1:0.12 16:0.71 )	(  )
    (0.69,0.0)	International_League_Hall_of_Fame_inductees	( 1:0.15 16:0.69 )	(  )
    (0.29,0.33)	Baseball_occupations	( 1:0.56 16:0.29 )	(  1:0.48 16:0.33 27:0.02 28:0.02 41:0.03 47:0.01 59:0.02 74:0.01 82:0.04 )
    (0.59,0.0)	Canadian_Baseball_Hall_of_Fame_inductees	( 1:0.15 16:0.59 )	(  )
    (0.53,0.0)	Major_League_Baseball_statistics	( 1:0.43 16:0.53 )	(  )
    (0.5,0.0)	Semi-professional_baseball_players	( 1:0.16 16:0.5 )	(  )
    (0.5,0.0)	Major_League_Baseball_trophies_and_awards	( 1:0.37 16:0.5 27:0.11 )	(  )
    (0.48,0.0)	Baseball_positions	( 1:0.41 16:0.48 )	(  )
    (0.47,0.0)	Batting_%28baseball%29	( 1:0.39 16:0.47 )	(  )
    (0.46,0.0)	Baseball_pitching	( 1:0.44 16:0.46 )	(  )
    (0.43,0.0)	Major_League_Baseball_lists	( 1:0.56 16:0.43 )	(  )
    (0.41,0.0)	Pitching_statistics	( 1:0.53 16:0.41 )	(  )
    (0.41,0.0)	Fielding_statistics	( 1:0.52 16:0.41 )	(  )
    (0.39,0.0)	Baseball_statistics	( 1:0.4 16:0.39 19:0.13 )	(  )
    (0.38,0.0)	Baseball_strategy	( 1:0.48 16:0.38 )	(  )
    
    Best topcats
    
    Keywords
    baseb:21.0 leagu:8.0 major:7.0 hall:4.0 statist:4.0 fame:4.0 induct:3.0 player:3.0 rule:2.0 pitch:2.0 japan:1.0 trophi:1.0 controversi:1.0 posit:1.0 terminolog:1.0
    
    ============Cluster 17============
    20 best categories
    (0.97,0.51)	Resource_economics	( 17:0.97 )	(  14:0.02 17:0.51 21:0.02 31:0.06 65:0.03 99:0.01 )
    (0.88,0.59)	Management_accounting	( 17:0.88 )	(  17:0.59 27:0.02 28:0.03 99:0.02 )
    (0.79,0.58)	Impact_assessment	( 17:0.79 31:0.11 )	(  17:0.58 26:0.01 31:0.17 41:0.01 65:0.14 73:0.03 87:0.01 91:0.01 )
    (0.99,0.35)	Industrial_organization	( 17:0.99 )	(  15:0.01 17:0.35 27:0.02 28:0.1 31:0.05 47:0.02 59:0.03 65:0.01 73:0.03 82:0.01 87:0.02 94:0.02 )
    (0.45,0.88)	Resources	( 17:0.45 26:0.51 )	(  17:0.88 31:0.03 65:0.04 99:0.01 )
    (0.63,0.55)	Environmental_health	( 17:0.63 91:0.16 )	(  17:0.55 23:0.06 26:0.02 39:0.03 69:0.03 74:0.09 91:0.16 99:0.05 )
    (0.68,0.44)	Microeconomics	( 17:0.68 65:0.15 )	(  17:0.44 26:0.01 28:0.02 31:0.02 42:0.01 47:0.01 59:0.01 65:0.16 74:0.01 87:0.01 99:0.06 )
    (0.66,0.44)	Pollution	( 17:0.66 91:0.11 )	(  14:0.02 17:0.44 31:0.01 39:0.02 48:0.03 74:0.06 91:0.14 94:0.01 99:0.1 )
    (0.62,0.48)	Crisis	( 17:0.62 28:0.12 31:0.17 )	(  0:0.01 17:0.48 23:0.02 28:0.13 41:0.01 47:0.1 59:0.11 70:0.02 94:0.01 99:0.03 )
    (0.72,0.38)	Economic_policy	( 17:0.72 31:0.18 )	(  17:0.38 20:0.07 28:0.02 31:0.16 41:0.04 59:0.11 65:0.03 73:0.01 87:0.06 94:0.02 98:0.02 99:0.02 )
    (0.72,0.36)	Waste_management	( 17:0.72 )	(  14:0.02 17:0.36 23:0.02 28:0.04 31:0.03 59:0.02 61:0.05 68:0.02 72:0.02 74:0.04 91:0.04 99:0.01 )
    (0.79,0.27)	Energy_development	( 17:0.79 )	(  17:0.27 28:0.01 31:0.06 39:0.01 59:0.03 73:0.04 91:0.05 99:0.03 )
    (0.78,0.23)	Risk_management	( 17:0.78 )	(  17:0.23 21:0.03 23:0.02 26:0.07 37:0.22 39:0.01 47:0.01 48:0.04 59:0.02 73:0.02 74:0.09 91:0.03 99:0.04 )
    (0.43,0.57)	Forestry_and_the_environment	( 17:0.43 21:0.23 48:0.16 74:0.1 )	(  17:0.57 21:0.18 31:0.06 48:0.08 59:0.01 74:0.07 )
    (0.62,0.37)	Petroleum_technology	( 17:0.62 )	(  14:0.07 17:0.37 37:0.02 39:0.02 61:0.02 74:0.05 91:0.13 94:0.02 99:0.03 )
    (0.99,0.0)	Economics_of_primary_sector_industries	( 17:0.99 )	(  )
    (0.71,0.26)	Sustainable_architecture	( 17:0.71 23:0.14 )	(  17:0.26 23:0.13 26:0.01 31:0.02 48:0.01 74:0.06 99:0.01 )
    (0.97,0.0)	Electricity_economics	( 17:0.97 )	(  )
    (0.56,0.41)	Business_economics	( 17:0.56 28:0.32 )	(  17:0.41 26:0.04 27:0.01 28:0.1 31:0.02 42:0.01 47:0.06 59:0.02 65:0.14 73:0.02 74:0.04 87:0.01 99:0.03 )
    (0.64,0.32)	Health,_education,_and_welfare_economics	( 17:0.64 65:0.15 )	(  17:0.32 31:0.05 42:0.11 47:0.02 65:0.05 87:0.02 91:0.02 )
    
    Best topcats
    (0.38,0.21)	Business	( 17:0.38 28:0.11 31:0.12 )	(  1:0.01 17:0.21 23:0.01 26:0.06 27:0.04 28:0.16 30:0.01 31:0.05 42:0.02 47:0.03 59:0.03 65:0.02 73:0.04 74:0.03 87:0.01 99:0.01 )
    (0.41,0.06)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )	(  17:0.06 21:0.03 37:0.02 47:0.01 48:0.02 65:0.1 73:0.14 74:0.04 79:0.01 91:0.09 99:0.08 )
    (0.31,0.14)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    (0.35,0.0)	Technology	( 17:0.35 26:0.24 65:0.18 )	(  )
    (0.28,0.0)	Architecture	( 17:0.28 23:0.33 74:0.17 )	(  )
    (0.24,0.0)	Health	( 17:0.24 91:0.38 )	(  )
    (0.13,0.08)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )	(  13:0.01 17:0.08 23:0.01 27:0.01 30:0.03 31:0.03 47:0.05 53:0.03 59:0.02 65:0.19 72:0.01 73:0.08 74:0.03 79:0.04 82:0.01 89:0.01 91:0.02 )
    (0.1,0.07)	Thought	( 65:0.59 )	(  17:0.07 26:0.02 27:0.04 31:0.02 42:0.01 47:0.04 59:0.02 65:0.32 72:0.03 74:0.05 91:0.02 98:0.02 99:0.05 )
    (0.13,0.04)	Automobiles	( 17:0.13 39:0.39 74:0.17 )	(  6:0.01 17:0.04 23:0.01 27:0.03 28:0.03 31:0.02 39:0.25 47:0.02 67:0.06 74:0.06 77:0.01 94:0.02 )
    (0.16,0.0)	Nature	( 17:0.16 48:0.2 72:0.22 )	(  )
    (0.13,0.0)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )	(  )
    (0.13,0.0)	Society	( 17:0.13 31:0.31 65:0.29 )	(  )
    
    Keywords
    econom:73.0 energi:40.0 environ:33.0 technolog:27.0 manag:23.0 unit:23.0 financ:23.0 industri:21.0 state:18.0 water:18.0 health:16.0 engin:16.0 organ:15.0 sustain:15.0 develop:13.0
    
    ============Cluster 18============
    20 best categories
    (0.96,0.0)	3rd-century_establishments	( 18:0.96 )	(  )
    (0.96,0.0)	580s_establishments	( 18:0.96 )	(  )
    (0.93,0.0)	Romanesque_Road	( 18:0.93 )	(  )
    (0.89,0.0)	Ottoman_Empire-related_lists	( 18:0.89 )	(  )
    (0.73,0.0)	History_of_the_Electoral_Palatinate	( 18:0.73 33:0.12 59:0.14 )	(  )
    (0.71,0.0)	Swedish_monarchy	( 18:0.71 20:0.19 )	(  )
    (0.62,0.0)	Orders,_decorations,_and_medals_of_Spain	( 13:0.24 18:0.62 )	(  )
    (0.55,0.06)	Danish_society	( 18:0.55 31:0.29 )	(  13:0.03 18:0.06 20:0.01 30:0.01 31:0.02 33:0.03 45:0.01 59:0.03 73:0.03 79:0.03 )
    (0.55,0.0)	Landsknechts	( 13:0.13 18:0.55 59:0.24 )	(  )
    (0.54,0.0)	People_with_hemophilia	( 9:0.17 18:0.54 27:0.12 )	(  )
    (0.53,0.0)	Sweden-related_lists	( 18:0.53 20:0.19 )	(  )
    (0.52,0.0)	Burgundian_Circle	( 18:0.52 33:0.21 59:0.11 )	(  )
    (0.51,0.0)	Dutch_monarchy	( 18:0.51 20:0.36 )	(  )
    (0.51,0.0)	Seventeen_Provinces	( 18:0.51 33:0.2 59:0.13 )	(  )
    (0.49,0.0)	History_of_the_Faroe_Islands	( 18:0.49 59:0.21 72:0.14 )	(  )
    (0.48,0.0)	Politics_of_Sweden	( 18:0.48 59:0.12 87:0.2 )	(  )
    (0.47,0.0)	History_of_Belgium	( 18:0.47 59:0.25 )	(  )
    (0.47,0.0)	Early_Modern_history_by_country	( 18:0.47 33:0.14 59:0.35 )	(  )
    (0.47,0.0)	History_of_Luxembourg	( 18:0.47 33:0.39 59:0.12 )	(  )
    (0.46,0.0)	Frisia	( 18:0.46 33:0.23 59:0.13 )	(  )
    
    Best topcats
    
    Keywords
    histori:15.0 militari:6.0 sweden:5.0 establish:4.0 personnel:4.0 monarchi:4.0 denmark:3.0 swedish:3.0 danish:3.0 empir:3.0 conflict:3.0 royal:3.0 list:3.0 former:2.0 thai:2.0
    
    ============Cluster 19============
    20 best categories
    (0.94,0.95)	Cricket_lists	( 19:0.94 )	(  19:0.95 31:0.03 )
    (0.8,0.91)	Cricket_controversies	( 19:0.8 )	(  19:0.91 27:0.03 82:0.04 95:0.02 )
    (0.85,0.83)	Cricket_awards_and_rankings	( 19:0.85 )	(  19:0.83 47:0.03 50:0.04 74:0.01 82:0.05 )
    (0.57,0.49)	Cricket_records_and_statistics	( 1:0.25 16:0.17 19:0.57 )	(  19:0.49 )
    (0.97,0.0)	Test_cricket_records	( 19:0.97 )	(  )
    (0.96,0.0)	Cricket_umpires	( 19:0.96 )	(  )
    (0.96,0.0)	NBC_Denis_Compton_Award_recipients	( 19:0.96 )	(  )
    (0.95,0.0)	Lists_of_cricketers	( 19:0.95 )	(  )
    (0.94,0.0)	Cricket_in_Wales	( 19:0.94 )	(  )
    (0.92,0.0)	Cricket_umpiring	( 19:0.92 )	(  )
    (0.92,0.0)	National_sports_teams_of_the_West_Indies	( 19:0.92 )	(  )
    (0.91,0.0)	Cricket_in_England	( 19:0.91 )	(  )
    (0.91,0.0)	Sports_positions	( 19:0.91 )	(  1:0.12 16:0.12 43:0.15 50:0.16 74:0.02 75:0.05 84:0.09 )
    (0.91,0.0)	Doping_cases_in_cricket	( 19:0.91 )	(  )
    (0.9,0.0)	Wales_Minor_Counties_cricketers	( 19:0.9 )	(  )
    (0.9,0.0)	Cricket_laws_and_regulations	( 19:0.9 )	(  )
    (0.87,0.0)	Cricket_in_the_West_Indies	( 19:0.87 )	(  )
    (0.86,0.0)	Cricket_in_Zimbabwe	( 19:0.86 50:0.11 )	(  )
    (0.86,0.0)	Cricket_in_South_Africa	( 19:0.86 )	(  )
    (0.84,0.0)	Cricket_captaincy_and_tactics	( 19:0.84 74:0.13 )	(  )
    
    Best topcats
    
    Keywords
    cricket:43.0 sport:16.0 venu:4.0 award:4.0 india:3.0 nation:3.0 recipi:3.0 club:3.0 team:3.0 pakistan:3.0 west:2.0 council:2.0 wale:2.0 rank:2.0 record:2.0
    
    ============Cluster 20============
    20 best categories
    (0.91,0.0)	Politics_of_Abkhazia	( 20:0.91 )	(  )
    (0.86,0.0)	Georgia_%28country%29-related_lists	( 20:0.86 )	(  )
    (0.85,0.0)	People_killed_by_the_Turkish_Armed_Forces	( 20:0.85 )	(  )
    (0.84,0.0)	Politics_of_Finland	( 20:0.84 )	(  )
    (0.83,0.0)	Politics_of_Kyrgyzstan	( 20:0.83 87:0.1 )	(  )
    (0.83,0.0)	Soviet_Union-related_lists	( 20:0.83 )	(  )
    (0.83,0.0)	Ministers_of_National_Education_of_Turkey	( 20:0.83 )	(  )
    (0.82,0.0)	Ingush_people	( 20:0.82 )	(  )
    (0.81,0.0)	Politics_of_Turkmenistan	( 20:0.81 )	(  )
    (0.8,0.0)	Arab_businesspeople	( 20:0.8 )	(  )
    (0.8,0.0)	Politics_of_Kazakhstan	( 20:0.8 )	(  )
    (0.79,0.0)	Cyprus-related_lists	( 20:0.79 )	(  )
    (0.79,0.0)	Politics_of_Estonia	( 20:0.79 87:0.1 )	(  )
    (0.78,0.0)	Malta-related_lists	( 20:0.78 )	(  )
    (0.78,0.0)	Yugoslavia-related_lists	( 20:0.78 )	(  )
    (0.77,0.0)	Swedish_Ministers_for_Education	( 20:0.77 )	(  )
    (0.77,0.0)	Republic_of_Macedonia-related_lists	( 20:0.77 )	(  )
    (0.77,0.0)	Ministers_of_Defence_of_Latvia	( 20:0.77 66:0.2 )	(  )
    (0.75,0.0)	Politics_of_Monaco	( 18:0.2 20:0.75 )	(  )
    (0.75,0.0)	Iceland-related_lists	( 20:0.75 )	(  )
    
    Best topcats
    
    Keywords
    relat:76.0 list:76.0 polit:64.0 militari:26.0 peopl:19.0 personnel:18.0 minist:16.0 countri:11.0 histori:11.0 republ:10.0 georgia:9.0 writer:9.0 defenc:8.0 educ:7.0 soviet:6.0
    
    ============Cluster 21============
    20 best categories
    (0.53,0.67)	Plant_reproduction	( 21:0.53 74:0.27 91:0.12 )	(  14:0.04 17:0.07 21:0.67 74:0.17 91:0.05 )
    (0.98,0.0)	Groundcovers	( 21:0.98 )	(  )
    (0.98,0.0)	Succulent_plants	( 21:0.98 )	(  )
    (0.97,0.0)	Tumbleweeds	( 21:0.97 )	(  )
    (0.96,0.0)	Spring_ephemerals	( 21:0.96 )	(  )
    (0.96,0.0)	Bird_food_plants	( 21:0.96 )	(  )
    (0.96,0.0)	Angiosperms	( 21:0.96 )	(  )
    (0.96,0.0)	Ruderal_species	( 21:0.96 )	(  )
    (0.96,0.0)	Night-blooming_plants	( 21:0.96 )	(  )
    (0.95,0.0)	Grasses	( 21:0.95 )	(  )
    (0.95,0.0)	Lawn_grasses	( 21:0.95 )	(  )
    (0.94,0.0)	Lists_of_Lepidoptera_by_food	( 21:0.94 )	(  )
    (0.94,0.0)	Traditional_Native_American_medical_plants	( 21:0.94 )	(  )
    (0.93,0.0)	Endemic_flora	( 21:0.93 )	(  )
    (0.61,0.31)	Biology_terminology	( 17:0.1 21:0.61 )	(  7:0.01 8:0.02 17:0.05 21:0.31 37:0.02 48:0.02 65:0.03 71:0.02 72:0.02 74:0.22 79:0.01 91:0.09 99:0.02 )
    (0.91,0.0)	Drought-tolerant_plants	( 21:0.91 )	(  )
    (0.9,0.0)	Lawn_weeds	( 21:0.9 )	(  )
    (0.89,0.0)	Galls	( 21:0.89 )	(  )
    (0.5,0.38)	Botanical_nomenclature	( 21:0.5 71:0.12 74:0.2 )	(  17:0.01 21:0.38 23:0.02 26:0.01 30:0.01 71:0.01 73:0.02 74:0.05 )
    (0.87,0.0)	House_plants	( 21:0.87 )	(  )
    
    Best topcats
    
    Keywords
    plant:43.0 speci:13.0 list:11.0 forest:8.0 ecolog:8.0 biologi:7.0 fungi:7.0 pest:6.0 tree:6.0 natur:5.0 garden:5.0 ecoregion:5.0 edibl:5.0 anim:5.0 state:5.0
    
    ============Cluster 22============
    20 best categories
    (0.61,0.6)	Bantu_countries_and_territories	( 22:0.61 )	(  17:0.03 21:0.03 22:0.6 27:0.01 31:0.03 37:0.01 47:0.08 48:0.03 59:0.04 74:0.03 87:0.01 )
    (0.96,0.0)	Divisional_Secretariats_of_Sri_Lanka	( 22:0.96 )	(  )
    (0.78,0.0)	Ghana-related_lists	( 22:0.78 33:0.11 )	(  )
    (0.75,0.0)	Regions_of_Mauritania	( 22:0.75 40:0.14 )	(  )
    (0.74,0.0)	Education_in_S%C3%A3o_Tom%C3%A9_and_Pr%C3%ADncipe	( 20:0.11 22:0.74 )	(  )
    (0.74,0.0)	History_of_Togo	( 22:0.74 59:0.1 )	(  )
    (0.68,0.06)	Sport_in_Dakar	( 22:0.68 50:0.18 89:0.1 )	(  6:0.32 13:0.02 22:0.06 27:0.01 39:0.14 50:0.01 59:0.02 67:0.38 81:0.01 )
    (0.73,0.0)	Trinidad_and_Tobago-related_lists	( 20:0.16 22:0.73 )	(  )
    (0.71,0.0)	History_of_the_Gambia	( 22:0.71 33:0.12 )	(  )
    (0.71,0.0)	Former_federations	( 22:0.71 )	(  )
    (0.71,0.0)	Ethnic_groups_in_Uganda	( 22:0.71 59:0.13 )	(  )
    (0.71,0.0)	Ugandan_monarchies	( 22:0.71 33:0.15 )	(  )
    (0.7,0.0)	Antigua_and_Barbuda	( 22:0.7 )	(  )
    (0.7,0.0)	Botswana-related_lists	( 22:0.7 )	(  )
    (0.69,0.0)	History_of_the_United_Arab_Emirates	( 22:0.69 59:0.25 )	(  )
    (0.68,0.0)	Indexes_of_articles_by_country	( 22:0.68 30:0.18 )	(  )
    (0.66,0.0)	Saint_Vincent_and_the_Grenadines-related_lists	( 20:0.21 22:0.66 )	(  )
    (0.65,0.0)	National_records_in_athletics_%28track_and_field%29	( 22:0.65 45:0.3 )	(  )
    (0.65,0.0)	Ethiopia-related_lists	( 20:0.18 22:0.65 )	(  )
    (0.64,0.0)	Tanzania-related_lists	( 20:0.32 22:0.64 )	(  )
    
    Best topcats
    
    Keywords
    list:77.0 relat:65.0 histori:45.0 countri:34.0 ethnic:24.0 group:23.0 peopl:18.0 capit:16.0 state:16.0 geographi:16.0 region:16.0 polit:15.0 africa:14.0 militari:13.0 member:12.0
    
    ============Cluster 23============
    20 best categories
    (0.8,0.65)	Private_collections	( 23:0.8 )	(  9:0.05 18:0.01 23:0.65 27:0.03 38:0.02 68:0.02 73:0.03 74:0.01 86:0.04 89:0.1 )
    (0.63,0.6)	Victorian_architecture	( 23:0.63 74:0.16 )	(  0:0.01 9:0.02 23:0.6 42:0.01 59:0.03 74:0.1 84:0.08 86:0.02 94:0.04 )
    (0.57,0.64)	Architecture_museums	( 23:0.57 73:0.1 )	(  0:0.05 9:0.02 23:0.64 27:0.04 30:0.02 34:0.04 38:0.01 68:0.01 73:0.05 74:0.03 82:0.02 86:0.02 89:0.03 )
    (0.58,0.58)	Columns_and_entablature	( 23:0.58 74:0.32 )	(  5:0.07 23:0.58 59:0.01 64:0.03 72:0.01 74:0.26 )
    (0.57,0.48)	Roofs	( 23:0.57 74:0.31 )	(  17:0.14 23:0.48 24:0.06 35:0.12 47:0.02 73:0.02 74:0.02 94:0.02 )
    (0.56,0.42)	Historic_preservation	( 23:0.56 )	(  0:0.03 9:0.01 17:0.01 23:0.42 27:0.02 29:0.01 31:0.02 34:0.02 41:0.03 51:0.02 59:0.02 61:0.09 68:0.01 74:0.02 82:0.02 86:0.01 )
    (0.71,0.25)	Architects	( 23:0.71 )	(  9:0.02 17:0.01 23:0.25 27:0.02 28:0.02 30:0.02 31:0.02 32:0.02 38:0.02 54:0.01 61:0.02 65:0.02 66:0.01 68:0.02 73:0.02 74:0.02 81:0.01 82:0.02 89:0.07 94:0.01 96:0.01 )
    (0.78,0.16)	Historic_sites	( 23:0.78 )	(  0:0.02 9:0.02 13:0.01 23:0.16 26:0.03 31:0.02 47:0.01 48:0.04 53:0.01 59:0.07 61:0.01 64:0.03 68:0.03 74:0.03 86:0.01 89:0.01 94:0.01 )
    (0.52,0.42)	20th-century_architectural_styles	( 23:0.52 74:0.19 )	(  23:0.42 27:0.03 28:0.02 34:0.02 40:0.01 45:0.01 47:0.01 50:0.01 65:0.02 66:0.01 73:0.02 74:0.05 81:0.02 82:0.01 89:0.07 )
    (0.58,0.35)	Constructivist_architecture	( 23:0.58 24:0.15 )	(  20:0.01 23:0.35 24:0.23 27:0.02 28:0.03 42:0.01 59:0.04 65:0.02 74:0.03 89:0.19 99:0.01 )
    (0.9,0.0)	Neo-Baroque	( 23:0.9 )	(  )
    (0.58,0.3)	Civilization_museums	( 2:0.21 23:0.58 )	(  0:0.01 2:0.01 5:0.01 9:0.01 18:0.01 23:0.3 30:0.02 37:0.03 38:0.02 45:0.01 47:0.02 59:0.02 64:0.02 72:0.04 73:0.03 74:0.04 86:0.02 89:0.04 )
    (0.65,0.23)	Religious_museums	( 5:0.23 23:0.65 )	(  0:0.02 5:0.15 9:0.05 18:0.02 23:0.23 29:0.02 33:0.01 34:0.01 42:0.02 51:0.09 59:0.02 66:0.03 68:0.04 86:0.02 )
    (0.88,0.0)	Romanesque_Revival_architecture_in_the_United_States	( 23:0.88 )	(  )
    (0.87,0.0)	Historicist_architecture	( 23:0.87 )	(  )
    (0.57,0.3)	Ancient_Greek_architecture	( 23:0.57 74:0.3 )	(  23:0.3 64:0.29 72:0.13 74:0.03 86:0.02 89:0.01 )
    (0.86,0.0)	Art_museums_and_galleries	( 23:0.86 )	(  )
    (0.81,0.05)	Biographical_museums	( 23:0.81 )	(  1:0.04 3:0.01 6:0.02 9:0.02 23:0.05 27:0.04 28:0.02 31:0.01 38:0.01 41:0.04 43:0.01 45:0.05 46:0.07 47:0.02 59:0.02 67:0.01 73:0.02 74:0.01 80:0.01 82:0.03 86:0.01 89:0.04 )
    (0.57,0.28)	Baroque_architecture	( 5:0.19 23:0.57 74:0.12 )	(  5:0.02 9:0.02 18:0.03 23:0.28 59:0.02 68:0.01 74:0.03 79:0.01 89:0.05 )
    (0.6,0.25)	Performing_arts_museums	( 23:0.6 )	(  23:0.25 27:0.13 30:0.01 72:0.02 73:0.01 74:0.01 76:0.04 78:0.02 88:0.05 89:0.01 )
    
    Best topcats
    (0.33,0.0)	Architecture	( 17:0.28 23:0.33 74:0.17 )	(  )
    (0.13,0.0)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )	(  )
    
    Keywords
    architectur:198.0 museum:113.0 build:89.0 architect:85.0 art:66.0 unit:64.0 state:49.0 attract:49.0 visitor:48.0 histor:44.0 nation:36.0 structur:33.0 reviv:31.0 regist:28.0 place:27.0
    
    ============Cluster 24============
    20 best categories
    (1.0,0.0)	Tavricheskaya_Art_School_alumni	( 24:1.0 )	(  )
    (0.45,0.0)	Landscape_artists	( 24:0.45 89:0.28 )	(  )
    (0.15,0.23)	Constructivist_architecture	( 23:0.58 24:0.15 )	(  20:0.01 23:0.35 24:0.23 27:0.02 28:0.03 42:0.01 59:0.04 65:0.02 74:0.03 89:0.19 99:0.01 )
    (0.36,0.0)	Chess_in_the_Soviet_Union	( 6:0.27 24:0.36 50:0.28 )	(  )
    (0.3,0.0)	Soviet_film_editors	( 24:0.3 27:0.59 )	(  )
    
    Best topcats
    
    Keywords
    soviet:2.0 union:1.0 constructivist:1.0 tavricheskaya:1.0 film:1.0 school:1.0 alumni:1.0 landscap:1.0 artist:1.0 art:1.0 architectur:1.0 editor:1.0 chess:1.0
    
    ============Cluster 25============
    20 best categories
    (0.96,0.0)	Cape_Verdean_musicians	( 25:0.96 )	(  )
    (0.94,0.0)	Pablo_Records_artists	( 25:0.94 )	(  )
    (0.94,0.0)	Inner_City_Records_artists	( 25:0.94 )	(  )
    (0.93,0.0)	Landmark_Records_artists	( 25:0.93 )	(  )
    (0.92,0.0)	Xanadu_Records_artists	( 25:0.92 )	(  )
    (0.92,0.0)	Galaxy_Records_artists	( 25:0.92 )	(  )
    (0.91,0.0)	Red_Baron_Records_artists	( 25:0.91 )	(  )
    (0.9,0.0)	Songs_with_lyrics_by_Carolyn_Leigh	( 25:0.9 )	(  )
    (0.9,0.0)	Songs_with_lyrics_by_Eddie_DeLange	( 25:0.9 )	(  )
    (0.9,0.0)	Red_Records_artists	( 25:0.9 )	(  )
    (0.9,0.0)	Duke_Ellington_Orchestra_members	( 25:0.9 )	(  )
    (0.9,0.0)	Cobblestone_Records_artists	( 25:0.9 )	(  )
    (0.9,0.0)	Nessa_Records_artists	( 25:0.9 )	(  )
    (0.9,0.0)	Chiaroscuro_Records_artists	( 25:0.9 )	(  )
    (0.89,0.0)	EmArcy_Records_artists	( 25:0.89 )	(  )
    (0.89,0.0)	SteepleChase_Records_artists	( 25:0.89 )	(  )
    (0.89,0.0)	Black_Saint/Soul_Note_artists	( 25:0.89 )	(  )
    (0.89,0.0)	Timeless_Records_artists	( 25:0.89 )	(  )
    (0.88,0.0)	Candid_Records_artists	( 25:0.88 )	(  )
    (0.88,0.0)	Jazz_musicians_who_committed_suicide	( 25:0.88 )	(  )
    
    Best topcats
    
    Keywords
    artist:78.0 record:69.0 song:58.0 lyric:50.0 member:16.0 jazz:12.0 musician:12.0 music:7.0 orchestra:5.0 peopl:3.0 bandlead:3.0 note:3.0 band:3.0 irv:3.0 from:3.0
    
    ============Cluster 26============
    20 best categories
    (0.97,0.83)	Scheduling_%28computing%29	( 26:0.97 )	(  17:0.04 26:0.83 74:0.05 94:0.01 99:0.02 )
    (0.9,0.74)	Technical_communication_tools	( 26:0.9 )	(  26:0.74 30:0.01 74:0.02 )
    (0.86,0.77)	Unified_Modeling_Language	( 26:0.86 )	(  26:0.77 27:0.01 99:0.18 )
    (0.85,0.69)	Computer_systems	( 26:0.85 )	(  10:0.04 12:0.03 17:0.04 26:0.69 28:0.03 39:0.01 47:0.01 69:0.03 74:0.05 99:0.03 )
    (0.88,0.64)	Computer_architecture	( 26:0.88 )	(  10:0.05 17:0.02 26:0.64 74:0.04 99:0.03 )
    (0.65,0.86)	Digital_photography	( 26:0.65 74:0.21 99:0.11 )	(  23:0.01 26:0.86 27:0.02 30:0.02 74:0.05 )
    (0.73,0.78)	Learning_management_systems	( 26:0.73 42:0.17 )	(  26:0.78 42:0.14 73:0.05 )
    (0.88,0.62)	Computer_backup	( 17:0.11 26:0.88 )	(  17:0.02 26:0.62 )
    (0.53,0.95)	Technology_neologisms	( 12:0.16 26:0.53 )	(  26:0.95 30:0.02 74:0.01 )
    (0.86,0.55)	Management_systems	( 26:0.86 )	(  17:0.11 26:0.55 28:0.22 31:0.01 47:0.05 74:0.02 )
    (0.8,0.59)	Service-oriented_%28business_computing%29	( 26:0.8 )	(  12:0.02 13:0.08 26:0.59 27:0.03 28:0.01 30:0.03 31:0.06 47:0.05 62:0.04 69:0.04 )
    (0.71,0.64)	Computer_folklore	( 26:0.71 72:0.21 )	(  17:0.11 26:0.64 47:0.01 65:0.04 74:0.17 )
    (0.89,0.44)	Software	( 26:0.89 )	(  12:0.01 26:0.44 27:0.01 28:0.03 31:0.02 82:0.01 )
    (0.74,0.58)	Knowledge_engineering	( 26:0.74 65:0.25 )	(  17:0.05 26:0.58 65:0.21 74:0.04 99:0.08 )
    (0.41,0.88)	Nonprofit_technology	( 26:0.41 31:0.31 )	(  26:0.88 28:0.02 31:0.07 73:0.01 )
    (0.81,0.46)	Free_science_software	( 26:0.81 99:0.14 )	(  26:0.46 99:0.04 )
    (0.71,0.55)	Software_engineering	( 17:0.14 26:0.71 )	(  17:0.03 26:0.55 65:0.02 69:0.04 73:0.01 74:0.02 82:0.01 99:0.05 )
    (0.64,0.6)	Computer_security	( 17:0.14 26:0.64 )	(  17:0.07 26:0.6 31:0.1 47:0.04 74:0.01 82:0.01 99:0.01 )
    (0.78,0.45)	Concurrency	( 26:0.78 99:0.16 )	(  17:0.02 26:0.45 27:0.02 47:0.01 65:0.06 74:0.02 96:0.01 99:0.14 )
    (0.75,0.46)	Data_modeling	( 26:0.75 99:0.14 )	(  17:0.01 23:0.02 26:0.46 65:0.03 99:0.09 )
    
    Best topcats
    (0.24,0.0)	Technology	( 17:0.35 26:0.24 65:0.18 )	(  )
    (0.12,0.07)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    
    Keywords
    comput:117.0 softwar:110.0 system:44.0 languag:43.0 technolog:43.0 program:37.0 manag:31.0 compani:26.0 internet:23.0 data:23.0 inform:22.0 network:22.0 telecommun:22.0 digit:21.0 engin:20.0
    
    ============Cluster 27============
    20 best categories
    (0.83,0.43)	Australian_Film_Institute	( 27:0.83 )	(  27:0.43 57:0.02 73:0.02 77:0.01 84:0.04 )
    (0.91,0.23)	Films_by_source	( 27:0.91 )	(  27:0.23 36:0.01 54:0.01 57:0.19 72:0.02 78:0.13 82:0.01 96:0.01 )
    (0.84,0.28)	Japan_Academy_Prize	( 27:0.84 )	(  15:0.03 27:0.28 57:0.02 92:0.18 )
    (0.9,0.19)	Film_award_winners	( 27:0.9 )	(  27:0.19 47:0.01 49:0.01 57:0.17 62:0.02 66:0.01 78:0.02 81:0.02 82:0.03 83:0.01 88:0.03 89:0.02 96:0.09 97:0.02 )
    (0.6,0.44)	Films_about_films	( 27:0.6 57:0.36 )	(  27:0.44 30:0.01 57:0.36 62:0.05 78:0.1 82:0.01 )
    (0.75,0.26)	Theatrical_occupations	( 27:0.75 )	(  9:0.02 27:0.26 32:0.01 36:0.02 47:0.01 57:0.01 59:0.01 65:0.01 72:0.02 76:0.03 82:0.05 88:0.04 89:0.03 96:0.01 97:0.05 )
    (0.68,0.31)	Festivals	( 23:0.11 27:0.68 31:0.13 )	(  12:0.02 14:0.03 23:0.05 27:0.31 36:0.01 47:0.01 59:0.01 62:0.01 63:0.03 68:0.01 72:0.03 73:0.02 74:0.02 76:0.03 )
    (0.84,0.16)	Film_critics_associations	( 27:0.84 30:0.1 )	(  0:0.01 27:0.16 30:0.03 34:0.01 57:0.02 96:0.01 )
    (0.52,0.48)	Theatrical_management	( 27:0.52 82:0.11 )	(  9:0.06 23:0.01 27:0.48 47:0.02 59:0.02 70:0.03 74:0.01 76:0.1 82:0.02 88:0.18 89:0.02 )
    (0.57,0.41)	Lists_of_films_by_award	( 27:0.57 57:0.31 )	(  27:0.41 70:0.03 79:0.02 81:0.03 82:0.02 )
    (0.58,0.39)	Films_about_space_programs	( 27:0.58 57:0.27 )	(  12:0.03 27:0.39 57:0.15 62:0.02 65:0.04 69:0.09 78:0.19 82:0.02 99:0.03 )
    (0.97,0.0)	Documentary_film_awards	( 27:0.97 )	(  )
    (0.96,0.0)	Producers_Guild_of_America_Awards	( 27:0.96 )	(  )
    (0.68,0.26)	Documentary_films_about_health_care	( 27:0.68 )	(  27:0.26 42:0.01 45:0.01 57:0.11 91:0.02 )
    (0.94,0.0)	2009_film_festivals	( 27:0.94 )	(  )
    (0.93,0.0)	2006_film_festivals	( 27:0.93 )	(  )
    (0.92,0.0)	British_film_awards	( 27:0.92 )	(  )
    (0.92,0.0)	2008_film_festivals	( 27:0.92 )	(  )
    (0.92,0.0)	National_Society_of_Film_Critics_Awards	( 27:0.92 )	(  )
    (0.92,0.0)	Awards_for_film_costume_design	( 27:0.92 )	(  )
    
    Best topcats
    (0.44,0.32)	Film	( 27:0.44 57:0.17 )	(  12:0.02 17:0.01 23:0.02 26:0.02 27:0.32 28:0.04 30:0.04 31:0.01 36:0.01 47:0.02 57:0.07 62:0.01 70:0.01 74:0.03 77:0.03 78:0.02 )
    (0.3,0.0)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )	(  )
    (0.17,0.08)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    (0.2,0.0)	Gaming	( 10:0.46 27:0.2 )	(  )
    (0.1,0.0)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )	(  )
    
    Keywords
    film:431.0 award:129.0 plai:99.0 about:81.0 fiction:79.0 festiv:66.0 music:64.0 televi:54.0 documentari:52.0 cultur:52.0 event:46.0 seri:42.0 theatr:40.0 art:39.0 cinema:35.0
    
    ============Cluster 28============
    20 best categories
    (0.59,0.61)	Sales_promotion	( 17:0.17 28:0.59 74:0.11 )	(  10:0.04 12:0.02 14:0.01 17:0.13 26:0.07 27:0.02 28:0.61 30:0.02 74:0.04 )
    (0.37,0.78)	Telemarketing	( 26:0.26 27:0.1 28:0.37 31:0.15 )	(  12:0.14 26:0.04 28:0.78 73:0.02 )
    (0.33,0.81)	Offshoring	( 17:0.46 28:0.33 )	(  26:0.08 28:0.81 31:0.01 60:0.04 73:0.01 )
    (0.47,0.65)	Property_management	( 17:0.35 28:0.47 )	(  1:0.02 16:0.01 23:0.17 28:0.65 86:0.11 )
    (0.76,0.28)	Management_consulting_firms	( 28:0.76 73:0.15 )	(  1:0.01 12:0.02 17:0.02 28:0.28 29:0.01 30:0.01 31:0.01 42:0.01 47:0.01 73:0.03 82:0.01 )
    (0.97,0.0)	Investment_banking	( 28:0.97 )	(  )
    (0.21,0.75)	Outsourcing	( 17:0.32 26:0.24 28:0.21 )	(  17:0.01 26:0.11 28:0.75 42:0.01 60:0.08 73:0.03 )
    (0.93,0.0)	Restructuring	( 28:0.93 )	(  )
    (0.59,0.34)	Technology_companies	( 26:0.36 28:0.59 )	(  17:0.04 23:0.02 26:0.22 28:0.34 30:0.01 39:0.02 74:0.02 91:0.01 99:0.02 )
    (0.54,0.38)	Home_improvement	( 27:0.18 28:0.54 )	(  12:0.06 23:0.06 26:0.02 27:0.06 28:0.38 62:0.01 63:0.07 65:0.02 67:0.04 68:0.01 74:0.05 77:0.14 94:0.03 )
    (0.5,0.4)	Types_of_business_entity	( 17:0.18 28:0.5 )	(  12:0.02 17:0.13 26:0.02 28:0.4 31:0.05 39:0.04 45:0.02 47:0.02 67:0.02 )
    (0.48,0.42)	Automotive_fuel_brands	( 17:0.13 28:0.48 )	(  22:0.02 23:0.17 28:0.42 31:0.02 39:0.03 40:0.03 67:0.16 76:0.01 83:0.03 85:0.07 )
    (0.9,0.0)	Distributors	( 28:0.9 )	(  )
    (0.89,0.0)	Financial_services_companies	( 28:0.89 )	(  )
    (0.88,0.0)	Companies_listed_on_the_Bolsa_de_Valores_y_Productos_de_Asunci%C3%B3n	( 28:0.88 )	(  )
    (0.55,0.33)	Sporting_goods_brands	( 28:0.55 50:0.23 )	(  1:0.07 27:0.13 28:0.33 32:0.03 43:0.01 45:0.02 50:0.04 62:0.04 74:0.09 89:0.01 )
    (0.88,0.0)	Business_process_outsourcing_companies	( 28:0.88 )	(  )
    (0.88,0.0)	Plastics_companies	( 28:0.88 )	(  )
    (0.88,0.0)	HSBC_subsidiaries	( 28:0.88 )	(  )
    (0.85,0.0)	Information_technology_consulting_firms	( 28:0.85 )	(  )
    
    Best topcats
    (0.11,0.16)	Business	( 17:0.38 28:0.11 31:0.12 )	(  1:0.01 17:0.21 23:0.01 26:0.06 27:0.04 28:0.16 30:0.01 31:0.05 42:0.02 47:0.03 59:0.03 65:0.02 73:0.04 74:0.03 87:0.01 99:0.01 )
    (0.08,0.03)	Automobiles	( 17:0.13 39:0.39 74:0.17 )	(  6:0.01 17:0.04 23:0.01 27:0.03 28:0.03 31:0.02 39:0.25 47:0.02 67:0.06 74:0.06 77:0.01 94:0.02 )
    
    Keywords
    compani:240.0 list:42.0 exchang:31.0 stock:30.0 base:29.0 unit:29.0 manufactur:28.0 brand:26.0 busi:21.0 businesspeopl:19.0 state:19.0 financ:16.0 industri:16.0 retail:15.0 firm:13.0
    
    ============Cluster 29============
    20 best categories
    (1.0,0.0)	Regions_of_Slovakia	( 29:1.0 )	(  )
    (0.98,0.0)	Subdivisions_of_Bosnia_and_Herzegovina	( 29:0.98 )	(  )
    (0.97,0.0)	Fourth-level_administrative_country_subdivisions	( 29:0.97 )	(  )
    (0.97,0.0)	Subdivisions_of_Madagascar	( 29:0.97 )	(  )
    (0.96,0.0)	Geography_of_Slovakia	( 29:0.96 )	(  )
    (0.96,0.0)	Regions_of_the_Czech_Republic	( 29:0.96 )	(  )
    (0.96,0.0)	France-related_lists	( 29:0.96 )	(  )
    (0.95,0.0)	Subdivisions_of_Mali	( 29:0.95 )	(  )
    (0.95,0.0)	Municipalities_by_country	( 29:0.95 )	(  )
    (0.93,0.0)	Subdivisions_of_France	( 29:0.93 )	(  )
    (0.9,0.0)	Subdivisions_of_Estonia	( 29:0.9 )	(  )
    (0.89,0.0)	Geography_of_Estonia	( 29:0.89 )	(  )
    (0.89,0.0)	Regions_of_Mali	( 29:0.89 )	(  )
    (0.88,0.0)	Demographics_of_Spain	( 29:0.88 81:0.1 )	(  )
    (0.86,0.0)	Parishes	( 29:0.86 )	(  )
    (0.86,0.0)	Regions_of_Madagascar	( 22:0.1 29:0.86 )	(  )
    (0.86,0.0)	Second-level_administrative_country_subdivisions	( 29:0.86 )	(  )
    (0.85,0.0)	Districts_of_Norway	( 29:0.85 )	(  )
    (0.85,0.0)	Geography_of_the_Czech_Republic	( 29:0.85 )	(  )
    (0.85,0.0)	Country_subdivisions_of_Europe	( 29:0.85 )	(  )
    
    Best topcats
    
    Keywords
    subdivi:56.0 list:33.0 relat:24.0 region:21.0 countri:14.0 geographi:14.0 former:7.0 russia:5.0 switzerland:5.0 administr:5.0 demograph:5.0 finland:5.0 municip:5.0 franc:4.0 spain:4.0
    
    ============Cluster 30============
    20 best categories
    (0.83,0.38)	History_publications	( 30:0.83 )	(  13:0.02 23:0.02 27:0.02 30:0.38 36:0.08 38:0.01 59:0.02 64:0.03 65:0.04 72:0.05 73:0.03 79:0.01 89:0.02 )
    (0.93,0.0)	Journalism_reviews	( 30:0.93 )	(  )
    (0.8,0.0)	History_magazines	( 30:0.8 )	(  )
    (0.34,0.46)	Sexuality_and_computers	( 26:0.35 27:0.16 30:0.34 )	(  10:0.04 12:0.04 26:0.1 27:0.19 28:0.03 30:0.46 32:0.08 63:0.01 69:0.01 )
    (0.46,0.31)	Technology_websites	( 26:0.3 27:0.14 30:0.46 )	(  10:0.17 26:0.39 27:0.06 30:0.31 59:0.01 74:0.04 )
    (0.77,0.0)	Japanese_film_magazines	( 15:0.11 30:0.77 )	(  )
    (0.58,0.19)	Web_fiction	( 26:0.21 30:0.58 36:0.12 )	(  10:0.02 26:0.2 27:0.07 30:0.19 36:0.13 54:0.05 65:0.05 73:0.03 74:0.02 77:0.01 78:0.1 82:0.08 96:0.01 )
    (0.51,0.25)	Chemistry_journals	( 30:0.51 73:0.15 91:0.1 99:0.2 )	(  26:0.02 30:0.25 73:0.08 91:0.09 99:0.08 )
    (0.55,0.2)	Fiction_magazines	( 30:0.55 36:0.39 )	(  30:0.2 36:0.43 54:0.08 74:0.01 77:0.02 78:0.06 )
    (0.74,0.0)	Book_publishing_companies_of_the_Netherlands	( 30:0.74 )	(  )
    (0.73,0.0)	Citation_indices	( 30:0.73 )	(  )
    (0.72,0.0)	Psychology_publications	( 30:0.72 65:0.22 )	(  )
    (0.71,0.0)	Photography_magazines	( 27:0.16 30:0.71 )	(  )
    (0.7,0.0)	Bibliographic_indexes	( 30:0.7 99:0.12 )	(  )
    (0.7,0.0)	Erotica_magazines	( 30:0.7 )	(  )
    (0.69,0.0)	Health_magazines	( 30:0.69 73:0.18 )	(  )
    (0.69,0.0)	Comic_book_collecting	( 30:0.69 54:0.16 )	(  )
    (0.69,0.0)	Aggregation_websites	( 26:0.16 30:0.69 )	(  )
    (0.67,0.0)	Books_critical_of_Scientology	( 30:0.67 )	(  )
    (0.66,0.0)	Visual_arts_publishing_companies	( 30:0.66 )	(  )
    
    Best topcats
    
    Keywords
    magazin:74.0 book:56.0 journal:52.0 publish:33.0 websit:25.0 about:17.0 organ:15.0 media:14.0 compani:14.0 scienc:14.0 newspap:13.0 british:12.0 comic:11.0 public:11.0 literatur:10.0
    
    ============Cluster 31============
    20 best categories
    (0.63,0.59)	Human_rights_instruments	( 31:0.63 47:0.15 59:0.1 )	(  17:0.04 31:0.59 41:0.03 47:0.06 59:0.06 65:0.01 87:0.01 )
    (0.72,0.49)	Health_law_in_the_United_Kingdom	( 17:0.11 31:0.72 68:0.14 )	(  9:0.01 17:0.05 31:0.49 38:0.02 42:0.03 47:0.06 68:0.03 73:0.11 91:0.18 )
    (0.3,0.81)	Foreign_direct_investment	( 17:0.51 28:0.16 31:0.3 )	(  2:0.02 17:0.04 28:0.05 31:0.81 40:0.05 68:0.01 94:0.02 )
    (0.99,0.0)	Immigration-related_organizations	( 31:0.99 )	(  )
    (0.99,0.0)	Organizations_based_in_Greece	( 31:0.99 )	(  )
    (0.99,0.0)	International_Labour_Organization	( 31:0.99 )	(  )
    (0.99,0.0)	Universal_Postal_Union	( 31:0.99 )	(  )
    (0.98,0.0)	Workers%27_rights_organizations	( 31:0.98 )	(  )
    (0.97,0.0)	Telecommunications_for_development	( 31:0.97 )	(  )
    (0.96,0.0)	21st_century_in_law	( 31:0.96 )	(  )
    (0.96,0.0)	Agricultural_organizations	( 31:0.96 )	(  )
    (0.96,0.0)	Organizations_based_in_Czechoslovakia	( 31:0.96 )	(  )
    (0.95,0.0)	International_banking_institutions	( 31:0.95 )	(  )
    (0.95,0.0)	20th_century_in_law	( 31:0.95 )	(  )
    (0.94,0.0)	Food_and_Agriculture_Organization	( 31:0.94 )	(  )
    (0.94,0.0)	Education_in_Haiti	( 31:0.94 )	(  )
    (0.94,0.0)	Red_Cross	( 31:0.94 )	(  )
    (0.93,0.0)	International_factor_movements	( 31:0.93 )	(  )
    (0.93,0.0)	Secretariats_of_international_organisations	( 31:0.93 )	(  )
    (0.93,0.0)	Organisations_based_in_Austria	( 31:0.93 )	(  )
    
    Best topcats
    (0.39,0.04)	Culture	( 31:0.39 47:0.23 65:0.16 )	(  5:0.02 14:0.02 17:0.02 23:0.02 27:0.05 28:0.01 30:0.03 31:0.04 42:0.01 47:0.03 59:0.05 65:0.11 72:0.05 73:0.03 74:0.07 79:0.06 87:0.02 91:0.02 98:0.01 )
    (0.28,0.11)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )	(  13:0.16 17:0.01 20:0.02 22:0.01 23:0.02 27:0.02 31:0.11 45:0.01 47:0.04 50:0.02 59:0.11 65:0.01 69:0.06 73:0.01 74:0.04 76:0.01 89:0.02 )
    (0.31,0.0)	Society	( 17:0.13 31:0.31 65:0.29 )	(  )
    (0.16,0.01)	Philosophy	( 31:0.16 59:0.15 65:0.55 )	(  23:0.01 30:0.01 47:0.01 64:0.01 65:0.39 72:0.03 73:0.01 74:0.01 )
    (0.12,0.05)	Business	( 17:0.38 28:0.11 31:0.12 )	(  1:0.01 17:0.21 23:0.01 26:0.06 27:0.04 28:0.16 30:0.01 31:0.05 42:0.02 47:0.03 59:0.03 65:0.02 73:0.04 74:0.03 87:0.01 99:0.01 )
    (0.11,0.0)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )	(  )
    
    Keywords
    organ:137.0 law:69.0 unit:60.0 right:46.0 intern:40.0 state:36.0 health:35.0 human:31.0 polit:30.0 relat:29.0 base:28.0 organi:26.0 union:23.0 nation:21.0 countri:20.0
    
    ============Cluster 32============
    20 best categories
    (0.83,0.0)	Binibining_Pilipinas	( 32:0.83 )	(  )
    (0.72,0.0)	Pinoy_Big_Brother	( 27:0.12 32:0.72 )	(  )
    (0.65,0.0)	Beauty_pageant_contestants	( 32:0.65 )	(  )
    (0.65,0.0)	Miss_World_by_country	( 32:0.65 34:0.1 )	(  )
    (0.62,0.0)	The_Janice_Dickinson_Modeling_Agency	( 27:0.13 32:0.62 77:0.12 )	(  )
    (0.61,0.0)	Se%C3%B1orita_Panam%C3%A1	( 32:0.61 )	(  )
    (0.61,0.0)	Miss_Earth	( 32:0.61 )	(  )
    (0.61,0.0)	Miss_International_by_country	( 32:0.61 )	(  )
    (0.58,0.0)	Miss_Universe_by_country	( 32:0.58 )	(  )
    (0.56,0.0)	Telefantasya	( 27:0.13 32:0.56 77:0.12 )	(  )
    (0.55,0.0)	Girls%27_Generation_members	( 27:0.16 32:0.55 )	(  )
    (0.53,0.0)	Miss_International	( 32:0.53 )	(  )
    (0.53,0.0)	TVXQ_members	( 32:0.53 62:0.17 )	(  )
    (0.52,0.0)	The_Bold_and_the_Beautiful	( 32:0.52 47:0.11 96:0.19 )	(  )
    (0.52,0.0)	The_Voices_members	( 27:0.25 32:0.52 77:0.18 )	(  )
    (0.5,0.0)	Philippine_television_series	( 12:0.15 32:0.5 77:0.21 )	(  )
    (0.5,0.0)	Kapampangan_people	( 27:0.13 32:0.5 )	(  )
    (0.5,0.0)	Miss_Universe	( 32:0.5 73:0.1 )	(  )
    (0.5,0.0)	Fantaserye	( 32:0.5 77:0.15 78:0.22 )	(  )
    (0.49,0.0)	Recurring_events_established_in_1952	( 27:0.17 32:0.49 )	(  )
    
    Best topcats
    
    Keywords
    member:9.0 miss:8.0 artist:5.0 peopl:4.0 filipino:4.0 model:4.0 beauti:4.0 philippin:4.0 countri:3.0 pageant:3.0 music:2.0 univ:2.0 activist:2.0 seri:2.0 tagalog:2.0
    
    ============Cluster 33============
    20 best categories
    (0.99,0.0)	10th-century_disestablishments	( 33:0.99 )	(  )
    (0.99,0.0)	1201_disestablishments	( 33:0.99 )	(  )
    (0.98,0.0)	History_of_France_by_location	( 33:0.98 )	(  )
    (0.97,0.0)	14th-century_disestablishments	( 33:0.97 )	(  )
    (0.97,0.0)	Visigothic_Hispania	( 33:0.97 )	(  )
    (0.96,0.0)	933_births	( 33:0.96 )	(  )
    (0.95,0.0)	Burgundians	( 33:0.95 )	(  )
    (0.94,0.0)	History_of_C%C3%B3rdoba,_Spain	( 33:0.94 )	(  )
    (0.88,0.0)	10th-century_people	( 33:0.88 )	(  )
    (0.86,0.0)	Medieval_Catalan_and_Occitan_history	( 33:0.86 )	(  )
    (0.85,0.0)	History_of_Asturias	( 33:0.85 )	(  )
    (0.85,0.0)	Danish-speaking_countries	( 20:0.12 33:0.85 )	(  )
    (0.84,0.0)	11th-century_conflicts	( 33:0.84 59:0.14 )	(  )
    (0.82,0.0)	880s_establishments	( 33:0.82 59:0.13 )	(  )
    (0.8,0.0)	History_of_the_Serbs	( 33:0.8 )	(  )
    (0.78,0.0)	Burials_at_churches	( 33:0.78 )	(  )
    (0.78,0.0)	15th-century_disestablishments	( 33:0.78 )	(  )
    (0.77,0.0)	Former_subdivisions_of_Serbia	( 33:0.77 )	(  )
    (0.76,0.0)	Frankish_Papacy	( 5:0.23 33:0.76 )	(  )
    (0.75,0.0)	Regions_of_Georgia_%28country%29	( 33:0.75 )	(  )
    
    Best topcats
    
    Keywords
    histori:36.0 centuri:20.0 conflict:16.0 peopl:11.0 involv:8.0 war:7.0 countri:7.0 empir:7.0 byzantin:7.0 mediev:7.0 establish:6.0 former:6.0 disestablish:6.0 militari:4.0 georgia:4.0
    
    ============Cluster 34============
    20 best categories
    (0.57,0.0)	Properties_of_religious_function_on_the_National_Register_of_Historic_Places_in_California	( 5:0.11 34:0.57 59:0.19 )	(  )
    (0.55,0.0)	Pueblo_great_houses	( 23:0.16 34:0.55 48:0.16 )	(  )
    (0.52,0.0)	Land_law	( 34:0.52 59:0.21 )	(  )
    (0.5,0.0)	Movie_ranches	( 27:0.24 34:0.5 48:0.18 )	(  )
    (0.41,0.01)	Cultural_landscapes	( 23:0.1 34:0.41 48:0.12 59:0.19 )	(  )
    (0.41,0.0)	San_Francisco-related_lists	( 1:0.14 23:0.29 34:0.41 )	(  )
    (0.07,0.33)	World%27s_Fair_sites	( 23:0.29 )	(  1:0.22 23:0.33 27:0.05 34:0.33 42:0.01 94:0.04 )
    (0.38,0.0)	Nude_beaches	( 34:0.38 37:0.11 48:0.21 74:0.12 )	(  )
    (0.38,0.0)	Link%2B_libraries	( 34:0.38 42:0.15 73:0.45 )	(  )
    (0.37,0.0)	American_West_museums_in_Texas	( 23:0.46 34:0.37 )	(  )
    (0.37,0.0)	Hill_lands	( 34:0.37 48:0.46 )	(  )
    (0.37,0.0)	Mexico-related_lists	( 34:0.37 )	(  )
    (0.37,0.0)	Buildings_of_religious_function_on_the_National_Register_of_Historic_Places_in_Texas	( 5:0.25 23:0.33 34:0.37 )	(  )
    (0.37,0.0)	Subdivisions_of_Mexico	( 29:0.44 34:0.37 )	(  )
    (0.36,0.0)	Native_American_pottery	( 23:0.11 32:0.1 34:0.36 74:0.15 )	(  )
    (0.35,0.0)	Urban_planning_in_Mexico	( 29:0.55 34:0.35 )	(  )
    (0.35,0.0)	Catholic_Healthcare_West	( 34:0.35 42:0.48 )	(  )
    (0.35,0.0)	Logging_communities	( 0:0.12 34:0.35 48:0.14 94:0.1 )	(  )
    (0.34,0.0)	Youth_sport	( 0:0.11 1:0.14 27:0.1 34:0.34 )	(  )
    (0.33,0.0)	Biosphere_reserves_of_Mexico	( 34:0.33 37:0.16 48:0.26 )	(  )
    
    Best topcats
    
    Keywords
    mexico:4.0 american:3.0 histor:3.0 west:2.0 religi:2.0 function:2.0 fair:2.0 nation:2.0 california:2.0 texa:2.0 relat:2.0 regist:2.0 land:2.0 cultur:2.0 place:2.0
    
    ============Cluster 35============
    20 best categories
    (0.91,0.15)	Science_and_technology_in_Slovenia	( 35:0.91 )	(  35:0.15 )
    (1.0,0.0)	Near-Earth_object_tracking	( 35:1.0 )	(  )
    (1.0,0.0)	Asteroid_surveys	( 35:1.0 )	(  )
    (0.99,0.0)	Astronomical_observatories_in_Ukraine	( 35:0.99 )	(  )
    (0.99,0.0)	Astronomical_observatories_in_Slovenia	( 35:0.99 )	(  )
    (0.99,0.0)	Astronomical_surveys	( 35:0.99 )	(  )
    (0.99,0.0)	Discoveries_by_Kin_Endate	( 35:0.99 )	(  )
    (0.99,0.0)	Astronomical_observatories_in_the_Czech_Republic	( 35:0.99 )	(  )
    (0.99,0.0)	Astronomical_observatories_in_China	( 35:0.99 )	(  )
    (0.98,0.0)	Astronomical_observatories_in_Japan	( 35:0.98 )	(  )
    (0.98,0.0)	Discoveries_by_Henri_Debehogne	( 35:0.98 )	(  )
    (0.98,0.0)	Astronomical_observatories_built_in_the_Soviet_Union	( 35:0.98 )	(  )
    (0.98,0.0)	Discoveries_by_Seiji_Ueda	( 35:0.98 )	(  )
    (0.98,0.0)	Discoveries_by_Hiroshi_Kaneda	( 35:0.98 )	(  )
    (0.98,0.0)	Astronomical_observatories_in_Hungary	( 35:0.98 )	(  )
    (0.97,0.0)	Discoveries_by_Freimut_B%C3%B6rngen	( 35:0.97 )	(  )
    (0.97,0.0)	Discoveries_by_Eric_Walter_Elst	( 35:0.97 )	(  )
    (0.96,0.0)	Discoveries_by_Lyudmila_Zhuravlyova	( 35:0.96 )	(  )
    (0.96,0.0)	Discoveries_by_Lyudmila_Chernykh	( 35:0.96 )	(  )
    (0.96,0.0)	Discoveries_by_Schelte_J._Bus	( 35:0.96 )	(  )
    
    Best topcats
    
    Keywords
    discoveri:30.0 astronom:19.0 observatori:18.0 scienc:4.0 august:3.0 survei:2.0 houten:2.0 helin:2.0 johann:2.0 slovenia:2.0 eleanor:2.0 technolog:2.0 chernykh:2.0 van:2.0 shoemak:2.0
    
    ============Cluster 36============
    20 best categories
    (0.87,0.87)	Fantasy_anthologies	( 36:0.87 )	(  30:0.04 36:0.87 54:0.03 78:0.04 )
    (0.71,0.75)	Novelettes	( 36:0.71 )	(  11:0.02 23:0.02 27:0.1 36:0.75 78:0.08 )
    (0.65,0.67)	Literary_awards_honoring_women	( 27:0.25 36:0.65 )	(  36:0.67 38:0.04 73:0.15 88:0.09 89:0.02 )
    (0.71,0.57)	Biography_awards	( 27:0.13 36:0.71 )	(  27:0.14 30:0.08 36:0.57 41:0.07 73:0.02 76:0.01 82:0.07 86:0.02 )
    (0.63,0.64)	Fantasy_fiction_magazines	( 30:0.2 36:0.63 )	(  27:0.08 30:0.09 36:0.64 78:0.14 )
    (0.66,0.54)	American_poetry	( 36:0.66 82:0.11 )	(  27:0.05 30:0.02 36:0.54 52:0.04 59:0.01 62:0.04 70:0.05 72:0.07 74:0.02 82:0.04 86:0.02 96:0.02 )
    (0.42,0.73)	Poetry_anthologies	( 36:0.42 72:0.26 98:0.15 )	(  27:0.13 30:0.08 36:0.73 82:0.03 )
    (0.64,0.47)	Fantasy_books	( 27:0.13 36:0.64 72:0.12 )	(  10:0.02 30:0.03 36:0.47 47:0.01 54:0.03 57:0.01 72:0.03 74:0.01 78:0.12 )
    (0.7,0.38)	Cyberpunk_literature	( 36:0.7 )	(  10:0.02 26:0.05 27:0.04 36:0.38 54:0.01 65:0.01 74:0.02 78:0.09 82:0.07 )
    (0.73,0.3)	Canadian_poetry	( 2:0.11 36:0.73 )	(  2:0.06 27:0.03 32:0.01 36:0.3 52:0.02 58:0.01 70:0.01 82:0.06 89:0.01 )
    (0.59,0.44)	Poets_Laureate	( 27:0.17 36:0.59 )	(  2:0.04 9:0.18 33:0.01 36:0.44 38:0.03 47:0.01 62:0.02 70:0.02 72:0.03 73:0.01 74:0.01 82:0.11 88:0.02 )
    (0.62,0.34)	Works_by_Percy_Bysshe_Shelley	( 36:0.62 72:0.16 )	(  9:0.05 29:0.02 36:0.34 65:0.01 72:0.09 )
    (0.95,0.0)	Cthulhu_Mythos_anthologies	( 36:0.95 )	(  )
    (0.94,0.0)	Horror_anthologies	( 36:0.94 )	(  )
    (0.93,0.0)	Scottish_literary_awards	( 36:0.93 )	(  )
    (0.92,0.0)	Horror_short_story_collections	( 36:0.92 )	(  )
    (0.46,0.46)	Epistolary_novels	( 27:0.14 36:0.46 )	(  7:0.01 27:0.18 36:0.46 47:0.02 57:0.05 72:0.04 78:0.03 82:0.02 88:0.13 96:0.02 )
    (0.91,0.0)	Novels_by_Dan_Simmons	( 36:0.91 )	(  )
    (0.9,0.0)	Nehwon	( 36:0.9 )	(  )
    (0.88,0.0)	Science_fiction_anthology_series	( 36:0.88 )	(  )
    
    Best topcats
    (0.33,0.0)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )	(  )
    (0.13,0.12)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    (0.2,0.0)	Fiction	( 36:0.2 47:0.13 )	(  )
    
    Keywords
    novel:253.0 writer:106.0 fiction:106.0 literatur:77.0 award:74.0 book:69.0 stori:62.0 poet:59.0 short:59.0 poetri:54.0 literari:47.0 winner:46.0 american:45.0 translat:32.0 scienc:31.0
    
    ============Cluster 37============
    20 best categories
    (0.66,0.58)	Vortices	( 37:0.66 74:0.17 )	(  0:0.01 17:0.02 37:0.58 48:0.01 65:0.01 72:0.04 74:0.14 99:0.12 )
    (0.35,0.8)	Historical_continents	( 37:0.35 48:0.3 74:0.23 )	(  21:0.05 37:0.8 38:0.01 48:0.01 59:0.01 74:0.02 84:0.07 )
    (0.67,0.32)	Antarctica	( 37:0.67 )	(  13:0.01 37:0.32 48:0.01 61:0.01 69:0.02 73:0.02 99:0.02 )
    (0.98,0.0)	Antarctic_ecozone	( 37:0.98 )	(  )
    (0.98,0.0)	Nunataks	( 37:0.98 )	(  )
    (0.97,0.0)	Ice_shelves	( 37:0.97 )	(  )
    (0.42,0.54)	Weather_hazards	( 17:0.12 37:0.42 74:0.14 )	(  0:0.09 12:0.01 17:0.08 37:0.54 53:0.02 74:0.2 99:0.02 )
    (0.95,0.0)	Seas_of_the_Southern_Ocean	( 37:0.95 )	(  )
    (0.95,0.0)	Names_of_places_in_Antarctica	( 37:0.95 )	(  )
    (0.95,0.0)	Belgium_and_the_Antarctic	( 37:0.95 )	(  )
    (0.94,0.0)	Antarctica-related_lists	( 37:0.94 )	(  )
    (0.93,0.0)	Lists_of_tropical_cyclones	( 37:0.93 )	(  )
    (0.93,0.0)	Sweden_and_the_Antarctic	( 37:0.93 )	(  )
    (0.93,0.0)	Bulgaria_and_the_Antarctic	( 37:0.93 )	(  )
    (0.92,0.0)	Protected_areas_of_Antarctica	( 37:0.92 )	(  )
    (0.91,0.0)	France_and_the_Antarctic	( 37:0.91 )	(  )
    (0.91,0.0)	Southern_Ocean	( 37:0.91 )	(  )
    (0.89,0.0)	Buildings_and_structures_in_Antarctica	( 37:0.89 )	(  )
    (0.88,0.0)	Exploration_of_Antarctica	( 37:0.88 )	(  )
    (0.88,0.0)	Germany_and_the_Antarctic	( 37:0.88 66:0.11 )	(  )
    
    Best topcats
    
    Keywords
    geographi:19.0 island:19.0 explor:17.0 histori:17.0 antarct:16.0 ocean:14.0 antarctica:12.0 list:12.0 unit:10.0 arctic:9.0 australia:9.0 sea:8.0 volcan:7.0 state:7.0 expedit:7.0
    
    ============Cluster 38============
    20 best categories
    (0.83,0.0)	Members_of_the_Faculty_of_Advocates	( 38:0.83 )	(  )
    (0.68,0.0)	Lord_Lieutenancies_of_Scotland	( 38:0.68 68:0.3 )	(  )
    (0.61,0.0)	British_genealogists	( 9:0.34 38:0.61 )	(  )
    (0.55,0.0)	Presidents_of_the_Cambridge_Union_Society	( 38:0.55 )	(  )
    (0.53,0.0)	People_associated_with_the_campaign_for_Welsh_devolution	( 38:0.53 87:0.31 )	(  )
    (0.51,0.0)	Viscountcies	( 9:0.44 38:0.51 )	(  )
    (0.5,0.0)	British_Secretaries_of_State_for_Education	( 38:0.5 47:0.18 )	(  )
    (0.5,0.0)	Order_of_the_Thistle	( 9:0.32 13:0.11 38:0.5 )	(  )
    (0.5,0.0)	Scottish_scientists	( 9:0.15 38:0.5 73:0.11 )	(  )
    (0.49,0.0)	Civil_servants_in_the_Ministry_of_Health_%28United_Kingdom%29	( 38:0.49 73:0.21 82:0.11 )	(  )
    (0.49,0.0)	Welsh-language_writers	( 36:0.18 38:0.49 82:0.12 )	(  )
    (0.49,0.0)	Comptrollers_in_the_United_Kingdom	( 9:0.16 38:0.49 87:0.21 )	(  )
    (0.46,0.0)	Presidents_of_the_Oxford_Union	( 38:0.46 47:0.16 )	(  )
    (0.44,0.0)	People_associated_with_the_campaign_for_Scottish_devolution	( 38:0.44 47:0.16 87:0.18 )	(  )
    (0.44,0.0)	British_railway_entrepreneurs	( 38:0.44 94:0.32 )	(  )
    (0.44,0.0)	People_associated_with_Imperial_College_London	( 38:0.44 62:0.14 )	(  )
    (0.43,0.0)	Red_Clydeside	( 38:0.43 59:0.1 87:0.38 )	(  )
    (0.42,0.0)	Businesspeople_in_coal	( 38:0.42 41:0.34 )	(  )
    (0.41,0.0)	19th-century_businesspeople	( 9:0.17 28:0.17 38:0.41 )	(  )
    (0.41,0.0)	English_genealogists	( 9:0.48 38:0.41 )	(  )
    
    Best topcats
    
    Keywords
    scottish:8.0 british:8.0 peopl:6.0 welsh:6.0 societi:5.0 businesspeopl:4.0 presid:4.0 associ:3.0 historian:3.0 unit:3.0 kingdom:3.0 english:3.0 genealogist:3.0 union:2.0 militari:2.0
    
    ============Cluster 39============
    20 best categories
    (0.94,0.93)	Executive_cars	( 39:0.94 )	(  39:0.93 67:0.06 )
    (0.94,0.9)	Compact_executive_cars	( 39:0.94 )	(  39:0.9 67:0.04 74:0.01 75:0.02 )
    (0.86,0.97)	SUVs	( 39:0.86 )	(  39:0.97 )
    (0.82,0.97)	Station_wagons	( 39:0.82 )	(  39:0.97 74:0.01 )
    (0.82,0.97)	2010s_automobiles	( 39:0.82 )	(  39:0.97 )
    (0.83,0.95)	Automotive_transmission_technologies	( 39:0.83 74:0.12 )	(  39:0.95 74:0.03 )
    (0.81,0.97)	2000s_automobiles	( 39:0.81 )	(  39:0.97 67:0.01 )
    (0.8,0.95)	1980s_automobiles	( 39:0.8 )	(  39:0.95 67:0.02 )
    (0.94,0.81)	Kit_cars	( 39:0.94 )	(  28:0.02 39:0.81 52:0.01 54:0.01 67:0.06 84:0.03 )
    (0.79,0.96)	1970s_automobiles	( 39:0.79 )	(  39:0.96 67:0.02 )
    (0.84,0.88)	Hatchbacks	( 39:0.84 )	(  6:0.02 27:0.02 39:0.88 50:0.02 67:0.04 74:0.01 75:0.01 )
    (0.88,0.82)	Automobile_layouts	( 39:0.88 )	(  27:0.01 39:0.82 47:0.04 67:0.04 74:0.03 )
    (0.77,0.93)	1960s_automobiles	( 39:0.77 )	(  27:0.02 39:0.93 67:0.03 )
    (0.82,0.88)	Sedans	( 39:0.82 )	(  27:0.02 39:0.88 67:0.06 74:0.02 75:0.01 )
    (0.78,0.87)	Convertibles	( 39:0.78 )	(  27:0.02 39:0.87 47:0.01 67:0.05 74:0.03 )
    (0.97,0.65)	City_cars	( 39:0.97 )	(  39:0.65 )
    (0.76,0.83)	1950s_automobiles	( 39:0.76 )	(  27:0.01 39:0.83 67:0.03 )
    (0.66,0.89)	Automotive_steering_technologies	( 39:0.66 74:0.24 )	(  39:0.89 67:0.08 )
    (0.8,0.64)	Pickup_trucks	( 39:0.8 )	(  39:0.64 54:0.02 )
    (0.74,0.7)	Sports_cars	( 39:0.74 67:0.1 )	(  27:0.02 28:0.01 39:0.7 67:0.13 74:0.02 )
    
    Best topcats
    (0.39,0.25)	Automobiles	( 17:0.13 39:0.39 74:0.17 )	(  6:0.01 17:0.04 23:0.01 27:0.03 28:0.03 31:0.02 39:0.25 47:0.02 67:0.06 74:0.06 77:0.01 94:0.02 )
    
    Keywords
    vehicl:187.0 introduc:60.0 engin:51.0 car:45.0 automobil:39.0 automot:18.0 manufactur:16.0 technolog:13.0 motor:11.0 transmiss:11.0 sport:9.0 introduct:9.0 power:8.0 wheel:8.0 drive:8.0
    
    ============Cluster 40============
    20 best categories
    (0.84,0.09)	Lists_of_airports	( 40:0.84 )	(  17:0.06 22:0.15 29:0.02 31:0.01 37:0.02 40:0.09 94:0.02 )
    (0.84,0.0)	Lists_of_airline_destinations	( 40:0.84 )	(  )
    (0.83,0.0)	Airlines_of_defunct_states	( 40:0.83 )	(  )
    (0.77,0.0)	Oneworld_affiliate_members	( 28:0.13 40:0.77 )	(  )
    (0.76,0.0)	Accidents_and_incidents_involving_airliners	( 40:0.76 69:0.14 )	(  )
    (0.75,0.0)	Collapsed_buildings	( 23:0.15 40:0.75 )	(  )
    (0.74,0.0)	1997_in_aviation	( 28:0.13 40:0.74 )	(  )
    (0.73,0.0)	Transport_in_Chiba_Prefecture	( 15:0.21 40:0.73 )	(  )
    (0.63,0.0)	Airliner_accidents_and_incidents_caused_by_mechanical_failure	( 40:0.63 69:0.2 )	(  )
    (0.62,0.0)	Companies_listed_on_the_Stock_Exchange_of_Thailand	( 15:0.16 40:0.62 )	(  )
    (0.61,0.0)	Die_Hard	( 0:0.21 40:0.61 )	(  )
    (0.01,0.59)	No_frills	( 28:0.61 94:0.31 )	(  17:0.04 28:0.15 40:0.59 47:0.03 69:0.02 74:0.05 84:0.02 )
    (0.6,0.0)	In-flight_airliner_depressurization	( 40:0.6 69:0.33 )	(  )
    (0.59,0.0)	Low-cost_airlines	( 28:0.15 40:0.59 )	(  )
    (0.58,0.0)	Companies_listed_on_the_Oslo_Stock_Exchange	( 28:0.2 40:0.58 )	(  )
    (0.55,0.0)	Aviation_accidents_in_major_metropolitan_areas	( 40:0.55 69:0.21 )	(  )
    (0.55,0.0)	Defunct_airports	( 40:0.55 59:0.12 85:0.13 )	(  )
    (0.55,0.0)	Transport_in_Jersey	( 40:0.55 68:0.16 )	(  )
    (0.55,0.0)	Organisations_with_royal_patronage	( 40:0.55 61:0.11 )	(  )
    (0.54,0.0)	In-flight_airliner_structural_failures	( 40:0.54 69:0.29 )	(  )
    
    Best topcats
    
    Keywords
    airlin:9.0 transport:6.0 list:6.0 compani:5.0 aviat:4.0 accid:4.0 incid:3.0 prefectur:3.0 area:3.0 flight:3.0 exchang:2.0 capit:2.0 stock:2.0 metropolitan:2.0 failur:2.0
    
    ============Cluster 41============
    20 best categories
    (0.13,0.84)	Small_Business_Administration	( 28:0.41 31:0.34 41:0.13 )	(  41:0.84 82:0.12 )
    (0.86,0.0)	Federalist_Papers_by_Alexander_Hamilton	( 41:0.86 )	(  )
    (0.84,0.0)	Small_Business_Administration_personnel	( 41:0.84 82:0.12 )	(  )
    (0.82,0.0)	Gambling_regulators	( 41:0.82 )	(  )
    (0.82,0.0)	Lottery_winners	( 41:0.82 )	(  )
    (0.82,0.0)	Defunct_United_States_courts	( 31:0.17 41:0.82 )	(  )
    (0.78,0.0)	General_Land_Office_Commissioners	( 0:0.1 41:0.78 )	(  )
    (0.77,0.0)	Speeches_by_Barack_Obama	( 41:0.77 )	(  )
    (0.77,0.0)	Scholars_of_competition_law	( 41:0.77 65:0.14 )	(  )
    (0.74,0.0)	Judicial_districts	( 31:0.13 41:0.74 )	(  )
    (0.61,0.12)	Comptrollers_by_nationality	( 41:0.61 )	(  9:0.03 17:0.02 28:0.02 31:0.01 38:0.08 41:0.12 53:0.01 82:0.01 87:0.04 )
    (0.72,0.0)	United_States_presidential_inaugurations	( 27:0.11 41:0.72 )	(  )
    (0.71,0.0)	Comptrollers_in_the_United_States	( 41:0.71 )	(  )
    (0.71,0.0)	Funeral_directors	( 41:0.71 82:0.11 )	(  )
    (0.27,0.43)	Defunct_courts	( 31:0.38 41:0.27 59:0.11 )	(  9:0.04 31:0.36 38:0.06 41:0.43 47:0.04 59:0.03 87:0.02 )
    (0.7,0.0)	Chief_justices_by_country	( 41:0.7 )	(  )
    (0.7,0.0)	Warren_Commission	( 41:0.7 )	(  )
    (0.69,0.0)	Johnson_family_%28Lyndon%29	( 41:0.69 )	(  )
    (0.67,0.0)	People_associated_with_renewable_energy	( 41:0.67 87:0.11 )	(  )
    (0.67,0.0)	United_States_Secretaries_of_Health_and_Human_Services	( 31:0.13 41:0.67 82:0.11 )	(  )
    
    Best topcats
    
    Keywords
    unit:23.0 state:22.0 law:7.0 famili:6.0 peopl:5.0 american:5.0 histori:5.0 court:4.0 speech:4.0 administr:4.0 presidenti:4.0 busi:4.0 polit:4.0 human:3.0 personnel:3.0
    
    ============Cluster 42============
    20 best categories
    (0.8,0.64)	Alternative_schools	( 42:0.8 )	(  0:0.01 17:0.01 31:0.02 34:0.02 42:0.64 65:0.01 86:0.01 )
    (0.45,0.61)	School_qualifications	( 42:0.45 73:0.11 )	(  17:0.03 31:0.03 42:0.61 60:0.03 73:0.01 74:0.02 79:0.02 84:0.03 )
    (0.44,0.54)	Educational_qualifications_in_the_United_Kingdom	( 17:0.14 42:0.44 73:0.12 74:0.11 )	(  17:0.19 26:0.02 42:0.54 50:0.02 68:0.09 74:0.09 79:0.04 )
    (0.91,0.0)	Montessori_schools	( 42:0.91 )	(  )
    (0.85,0.0)	Waldorf_schools	( 42:0.85 )	(  )
    (0.84,0.0)	Educational_environment	( 42:0.84 )	(  )
    (0.83,0.0)	Engineering_Colleges_in_England	( 42:0.83 68:0.12 )	(  )
    (0.81,0.0)	Private_and_independent_school_organizations	( 31:0.15 42:0.81 )	(  )
    (0.81,0.0)	Lists_of_schools	( 42:0.81 )	(  )
    (0.37,0.44)	Applied_learning	( 26:0.11 42:0.37 65:0.38 )	(  0:0.02 5:0.02 27:0.08 33:0.01 42:0.44 65:0.13 68:0.01 73:0.18 86:0.05 87:0.04 )
    (0.8,0.0)	Education_in_Jamaica	( 42:0.8 74:0.14 )	(  )
    (0.8,0.0)	Charter_schools	( 42:0.8 )	(  )
    (0.79,0.0)	High_school_diploma	( 42:0.79 )	(  )
    (0.38,0.39)	Student_assessment_and_evaluation	( 17:0.17 42:0.38 74:0.17 )	(  17:0.08 19:0.02 27:0.01 31:0.01 42:0.39 47:0.02 59:0.01 65:0.02 66:0.01 73:0.07 74:0.07 79:0.04 )
    (0.76,0.0)	Blue_Ribbon_schools_in_the_United_States	( 27:0.14 42:0.76 )	(  )
    (0.76,0.0)	Australian_Certificate_of_Education	( 42:0.76 84:0.12 )	(  )
    (0.75,0.0)	Coalition_of_Essential_Schools	( 42:0.75 )	(  )
    (0.75,0.0)	International_Baccalaureate	( 31:0.13 42:0.75 )	(  )
    (0.74,0.0)	School_qualifications_of_India	( 42:0.74 60:0.15 )	(  )
    (0.74,0.0)	Schools_damaged_by_arson	( 42:0.74 68:0.13 )	(  )
    
    Best topcats
    (0.39,0.0)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )	(  )
    
    Keywords
    educ:93.0 school:49.0 unit:18.0 student:10.0 state:10.0 colleg:10.0 kingdom:9.0 england:8.0 associ:6.0 test:6.0 sport:5.0 india:5.0 depart:5.0 qualif:5.0 learn:5.0
    
    ============Cluster 43============
    20 best categories
    (0.72,0.77)	American_football_trophies_and_awards	( 1:0.15 43:0.72 )	(  1:0.07 27:0.02 41:0.01 42:0.02 43:0.77 75:0.03 82:0.03 )
    (0.55,0.73)	College_basketball_controversies_in_the_United_States	( 1:0.26 43:0.55 )	(  0:0.02 1:0.15 27:0.01 43:0.73 47:0.03 82:0.03 )
    (0.71,0.53)	American_football_terminology	( 43:0.71 )	(  0:0.01 1:0.05 43:0.53 47:0.02 74:0.11 )
    (0.51,0.73)	College_football_controversies	( 1:0.39 43:0.51 )	(  0:0.02 1:0.15 27:0.01 43:0.73 47:0.03 82:0.03 )
    (0.57,0.65)	Basketball_terminology	( 1:0.11 43:0.57 )	(  1:0.03 31:0.02 42:0.02 43:0.65 50:0.06 74:0.08 75:0.09 )
    (0.88,0.32)	American_football_records_and_statistics	( 43:0.88 )	(  43:0.32 74:0.01 82:0.01 )
    (0.42,0.71)	Rules_of_basketball	( 1:0.18 43:0.42 74:0.24 )	(  31:0.03 42:0.04 43:0.71 50:0.08 74:0.11 )
    (0.5,0.55)	Basketball_museums_and_halls_of_fame	( 1:0.35 43:0.5 )	(  1:0.11 27:0.01 32:0.03 43:0.55 45:0.04 47:0.02 50:0.01 73:0.01 74:0.01 82:0.09 83:0.04 )
    (0.27,0.76)	Coaching_awards	( 1:0.45 43:0.27 )	(  0:0.02 1:0.11 27:0.05 43:0.76 73:0.01 )
    (0.53,0.45)	Basketball_trophies_and_awards	( 1:0.23 27:0.12 43:0.53 )	(  0:0.01 1:0.11 27:0.03 32:0.05 42:0.02 43:0.45 50:0.04 82:0.02 84:0.03 )
    (0.94,0.0)	National_Football_League_10,000_yard_rushers	( 43:0.94 )	(  )
    (0.93,0.0)	World_Bowl_MVPs	( 43:0.93 )	(  )
    (0.87,0.0)	Ed_Block_Courage_Award_recipients	( 43:0.87 )	(  )
    (0.85,0.0)	College_football_awards	( 43:0.85 )	(  )
    (0.83,0.0)	College_football_coach_of_the_year_awards_in_the_United_States	( 27:0.1 43:0.83 )	(  )
    (0.82,0.0)	National_Football_League_Draft	( 1:0.12 43:0.82 )	(  )
    (0.22,0.58)	Basketball_personnel	( 1:0.63 43:0.22 50:0.11 )	(  1:0.06 43:0.58 50:0.04 74:0.05 75:0.17 )
    (0.79,0.0)	National_Football_League_players_with_retired_numbers	( 43:0.79 )	(  )
    (0.79,0.0)	American_football-related_curses	( 43:0.79 )	(  )
    (0.78,0.0)	Canadian_football_terminology	( 43:0.78 )	(  )
    
    Best topcats
    
    Keywords
    footbal:38.0 basketb:35.0 award:22.0 american:21.0 nation:19.0 leagu:14.0 sport:12.0 colleg:12.0 associ:9.0 hall:9.0 fame:9.0 trophi:8.0 unit:8.0 state:8.0 terminolog:6.0
    
    ============Cluster 44============
    20 best categories
    (0.98,0.0)	Sports_venues_in_Dundee	( 44:0.98 )	(  )
    (0.94,0.0)	Sports_venues_in_Stoke-on-Trent	( 44:0.94 )	(  )
    (0.83,0.0)	Sports_venues_in_Glasgow	( 44:0.83 50:0.15 )	(  )
    (0.81,0.0)	Sports_venues_in_Derby	( 44:0.81 )	(  )
    (0.74,0.0)	Recurring_events_established_in_1871	( 44:0.74 50:0.2 )	(  )
    (0.74,0.0)	Association_football_hooligan_firms	( 44:0.74 )	(  )
    (0.73,0.0)	Sport_in_Edinburgh	( 44:0.73 )	(  )
    (0.72,0.0)	English_football_club_statistics	( 44:0.72 50:0.25 )	(  )
    (0.63,0.0)	Visitor_attractions_in_the_City_of_Sunderland	( 23:0.19 44:0.63 68:0.12 )	(  )
    (0.62,0.0)	Sports_venues_in_Aberdeen	( 19:0.1 44:0.62 )	(  )
    (0.27,0.33)	Association_football_terminology	( 44:0.27 50:0.37 )	(  1:0.03 44:0.33 50:0.32 75:0.12 79:0.02 81:0.03 82:0.03 83:0.03 93:0.05 )
    (0.59,0.0)	Defunct_rugby_league_venues	( 44:0.59 84:0.23 )	(  )
    (0.59,0.0)	Association_football_academies	( 44:0.59 50:0.34 )	(  )
    (0.58,0.0)	Defunct_rugby_league_teams	( 44:0.58 84:0.36 )	(  )
    (0.56,0.0)	Sports_venues_in_London	( 44:0.56 50:0.11 )	(  )
    (0.55,0.0)	Wembley_Stadium_and_Wembley_Arena	( 44:0.55 50:0.17 )	(  )
    (0.53,0.0)	Stadium_disasters	( 44:0.53 50:0.18 59:0.16 )	(  )
    (0.52,0.0)	History_of_association_football_by_club	( 44:0.52 50:0.35 )	(  )
    (0.51,0.0)	Visitor_attractions_in_Portsmouth	( 44:0.51 68:0.18 73:0.15 )	(  )
    (0.49,0.0)	English_football_trophies_and_awards	( 44:0.49 50:0.31 )	(  )
    
    Best topcats
    
    Keywords
    sport:10.0 footbal:10.0 venu:9.0 associ:7.0 attract:3.0 english:3.0 visitor:3.0 club:3.0 defunct:3.0 cardiff:2.0 glasgow:2.0 wemblei:2.0 edinburgh:2.0 leagu:2.0 rugbi:2.0
    
    ============Cluster 45============
    20 best categories
    (0.89,0.86)	Swimming_records	( 45:0.89 )	(  32:0.03 45:0.86 82:0.05 )
    (0.68,0.56)	Events_in_athletics_%28track_and_field%29	( 45:0.68 )	(  1:0.03 27:0.03 42:0.03 45:0.56 50:0.01 )
    (0.61,0.49)	Figure_skating_organisations	( 6:0.12 31:0.19 45:0.61 )	(  1:0.05 2:0.02 6:0.06 19:0.01 31:0.1 42:0.02 45:0.49 50:0.19 86:0.01 )
    (0.98,0.0)	Clubs_and_societies_in_Sweden	( 45:0.98 )	(  )
    (0.98,0.0)	Nordic_combined	( 45:0.98 )	(  )
    (0.95,0.0)	Norway_at_the_Olympics	( 45:0.95 )	(  )
    (0.95,0.0)	Canoeing_at_the_Olympics	( 45:0.95 )	(  )
    (0.95,0.0)	Figure_skating_in_Sweden	( 45:0.95 )	(  )
    (0.95,0.0)	Austria_at_the_Olympics	( 45:0.95 )	(  )
    (0.94,0.0)	World_records_in_swimming	( 45:0.94 )	(  )
    (0.94,0.0)	Orienteering_events	( 45:0.94 )	(  )
    (0.94,0.0)	Finland_at_the_Olympics	( 45:0.94 )	(  )
    (0.92,0.0)	Netherlands_at_the_Olympics	( 45:0.92 )	(  )
    (0.92,0.0)	Athletes_of_Fiamme_Gialle	( 45:0.92 )	(  )
    (0.92,0.0)	Skeleton_racing	( 45:0.92 )	(  )
    (0.92,0.0)	Freestyle_skiing	( 45:0.92 )	(  )
    (0.91,0.0)	Modern_pentathlon	( 45:0.91 )	(  )
    (0.91,0.0)	Sweden_at_the_Olympics	( 45:0.91 )	(  )
    (0.91,0.0)	Athletics_at_the_Universiade	( 45:0.91 )	(  )
    (0.91,0.0)	Hammer_throw	( 45:0.91 )	(  )
    
    Best topcats
    
    Keywords
    sport:61.0 olymp:61.0 game:34.0 skate:25.0 athlet:20.0 figur:19.0 event:16.0 field:15.0 ski:14.0 commonwealth:12.0 track:12.0 competit:11.0 hockei:11.0 world:11.0 nation:10.0
    
    ============Cluster 46============
    20 best categories
    (0.94,0.6)	Horse_racing_museums_and_halls_of_fame	( 46:0.94 )	(  46:0.6 82:0.03 )
    (0.96,0.51)	Horse_racing_awards	( 46:0.96 )	(  16:0.01 46:0.51 82:0.04 )
    (0.99,0.0)	Recurring_events_established_in_1919	( 46:0.99 )	(  )
    (0.99,0.0)	Recurring_events_established_in_1776	( 46:0.99 )	(  )
    (0.99,0.0)	Cartier_Award_winners	( 46:0.99 )	(  )
    (0.98,0.0)	Horse_racing_in_France	( 46:0.98 )	(  )
    (0.98,0.0)	American_horse_racing_awards	( 46:0.98 )	(  )
    (0.98,0.0)	American_Champion_racehorses	( 46:0.98 )	(  )
    (0.98,0.0)	French_Horse_Racing_Hall_of_Fame	( 46:0.98 )	(  )
    (0.97,0.0)	Canadian_Champion_racehorses	( 46:0.97 )	(  )
    (0.97,0.0)	Meydan_Racecourse	( 46:0.97 )	(  )
    (0.96,0.0)	Recurring_events_established_in_1886	( 46:0.96 )	(  )
    (0.96,0.0)	Horse_racing_in_Japan	( 46:0.96 )	(  )
    (0.96,0.0)	Nad_Al_Sheba_Racecourse	( 46:0.96 )	(  )
    (0.94,0.0)	Recurring_events_established_in_1887	( 46:0.94 )	(  )
    (0.94,0.0)	Horse_racing_in_Ireland	( 46:0.94 )	(  )
    (0.93,0.0)	Horse_racing_in_Canada	( 46:0.93 )	(  )
    (0.92,0.0)	Equestrian_museums_in_the_United_States	( 46:0.92 )	(  )
    (0.92,0.0)	Sports_in_Calvados	( 46:0.92 )	(  )
    (0.92,0.0)	Recurring_events_established_in_1877	( 46:0.92 )	(  )
    
    Best topcats
    
    Keywords
    hor:22.0 establish:21.0 event:21.0 recur:20.0 race:18.0 sport:8.0 award:7.0 museum:6.0 equestrian:6.0 hall:6.0 unit:6.0 fame:6.0 state:5.0 winner:5.0 australia:4.0
    
    ============Cluster 47============
    20 best categories
    (0.66,0.39)	Sex_crimes	( 31:0.16 47:0.66 )	(  18:0.04 27:0.08 31:0.18 32:0.01 47:0.39 59:0.05 65:0.02 72:0.01 74:0.01 91:0.03 )
    (0.65,0.26)	Child_sexual_abuse	( 27:0.12 31:0.12 47:0.65 )	(  5:0.04 26:0.01 27:0.06 31:0.12 42:0.01 47:0.26 91:0.01 )
    (0.53,0.24)	Sexual_orientation	( 47:0.53 65:0.17 )	(  27:0.1 30:0.01 31:0.03 47:0.24 65:0.22 72:0.04 74:0.01 82:0.02 87:0.01 91:0.07 )
    (0.62,0.14)	Crime-related_lists	( 47:0.62 59:0.14 )	(  20:0.02 23:0.03 27:0.04 31:0.11 47:0.14 54:0.02 57:0.02 59:0.07 81:0.07 85:0.02 98:0.01 )
    (0.54,0.22)	Sexual_orientation_and_society	( 27:0.14 47:0.54 65:0.12 )	(  5:0.03 27:0.17 30:0.01 31:0.09 47:0.22 51:0.01 57:0.02 65:0.13 72:0.04 74:0.01 87:0.01 )
    (0.51,0.23)	LGBT	( 27:0.1 47:0.51 65:0.16 )	(  27:0.1 30:0.02 31:0.05 42:0.01 47:0.23 65:0.17 72:0.05 74:0.03 87:0.01 91:0.03 )
    (0.61,0.12)	Sexism	( 31:0.1 47:0.61 65:0.11 )	(  1:0.01 13:0.04 27:0.15 31:0.04 42:0.01 45:0.01 47:0.12 49:0.02 51:0.03 59:0.03 62:0.02 65:0.07 69:0.01 72:0.11 )
    (0.72,0.0)	Manslaughter	( 47:0.72 59:0.1 )	(  )
    (0.7,0.0)	Inchoate_offenses	( 31:0.12 47:0.7 )	(  )
    (0.66,0.0)	Rape	( 31:0.11 47:0.66 )	(  )
    (0.65,0.0)	Sentencing_%28law%29	( 31:0.15 47:0.65 )	(  )
    (0.65,0.0)	Child_custody	( 31:0.26 47:0.65 )	(  )
    (0.65,0.0)	Violence_against_women	( 31:0.12 47:0.65 )	(  )
    (0.21,0.43)	Hazardous_motor_vehicle_activities	( 27:0.2 47:0.21 67:0.16 74:0.13 )	(  0:0.01 13:0.02 14:0.01 27:0.12 31:0.05 39:0.05 41:0.02 47:0.43 51:0.07 59:0.07 67:0.03 91:0.04 94:0.02 )
    (0.62,0.0)	Extortion	( 47:0.62 )	(  )
    (0.46,0.16)	Sex_industry	( 27:0.17 47:0.46 74:0.1 )	(  23:0.02 26:0.01 27:0.16 28:0.02 29:0.01 30:0.05 31:0.02 32:0.03 36:0.01 47:0.16 50:0.01 57:0.01 59:0.02 62:0.01 65:0.01 72:0.01 74:0.07 91:0.05 94:0.02 )
    (0.61,0.0)	Law_enforcement_terminology	( 31:0.16 47:0.61 )	(  )
    (0.59,0.02)	Family_therapy	( 31:0.13 47:0.59 )	(  9:0.02 27:0.03 30:0.01 31:0.02 41:0.07 42:0.05 47:0.02 65:0.43 73:0.08 82:0.05 91:0.14 )
    (0.61,0.0)	Domestic_violence	( 27:0.13 31:0.14 47:0.61 )	(  )
    (0.61,0.0)	Sexual_abuse	( 31:0.16 47:0.61 )	(  )
    
    Best topcats
    (0.23,0.03)	Culture	( 31:0.39 47:0.23 65:0.16 )	(  5:0.02 14:0.02 17:0.02 23:0.02 27:0.05 28:0.01 30:0.03 31:0.04 42:0.01 47:0.03 59:0.05 65:0.11 72:0.05 73:0.03 74:0.07 79:0.06 87:0.02 91:0.02 98:0.01 )
    (0.13,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    (0.14,0.0)	Belief	( 5:0.2 47:0.14 65:0.48 )	(  )
    (0.13,0.0)	Fiction	( 36:0.2 47:0.13 )	(  )
    (0.08,0.04)	Thought	( 65:0.59 )	(  17:0.07 26:0.02 27:0.04 31:0.02 42:0.01 47:0.04 59:0.02 65:0.32 72:0.03 74:0.05 91:0.02 98:0.02 99:0.05 )
    (0.07,0.05)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )	(  13:0.01 17:0.08 23:0.01 27:0.01 30:0.03 31:0.03 47:0.05 53:0.03 59:0.02 65:0.19 72:0.01 73:0.08 74:0.03 79:0.04 82:0.01 89:0.01 91:0.02 )
    (0.07,0.03)	Business	( 17:0.38 28:0.11 31:0.12 )	(  1:0.01 17:0.21 23:0.01 26:0.06 27:0.04 28:0.16 30:0.01 31:0.05 42:0.02 47:0.03 59:0.03 65:0.02 73:0.04 74:0.03 87:0.01 99:0.01 )
    
    Keywords
    crime:22.0 law:18.0 sexual:16.0 abu:12.0 sex:12.0 lgbt:12.0 human:11.0 right:11.0 organ:10.0 legal:9.0 child:9.0 relat:8.0 polit:8.0 foren:7.0 techniqu:6.0
    
    ============Cluster 48============
    20 best categories
    (0.64,0.48)	Glacial_landforms	( 48:0.64 74:0.23 )	(  0:0.02 37:0.15 48:0.48 74:0.07 94:0.01 )
    (0.56,0.46)	Aeolian_landforms	( 48:0.56 74:0.28 )	(  17:0.01 21:0.07 22:0.04 29:0.01 34:0.03 37:0.05 48:0.46 51:0.06 59:0.05 60:0.01 68:0.06 74:0.09 84:0.01 )
    (0.67,0.33)	Erosion_landforms	( 48:0.67 74:0.24 )	(  0:0.02 22:0.02 23:0.05 29:0.02 37:0.05 48:0.33 51:0.02 53:0.01 59:0.02 68:0.01 72:0.01 74:0.08 81:0.01 )
    (0.56,0.43)	Slope_landforms	( 48:0.56 74:0.23 )	(  0:0.02 29:0.02 34:0.03 37:0.04 48:0.43 64:0.01 68:0.06 74:0.04 )
    (0.93,0.0)	National_Scenic_Areas	( 48:0.93 )	(  )
    (0.89,0.0)	Protected_areas_established_in_1910	( 48:0.89 )	(  )
    (0.48,0.41)	Fluvial_landforms	( 21:0.1 48:0.48 74:0.14 )	(  0:0.01 17:0.03 21:0.09 22:0.02 23:0.02 29:0.01 34:0.02 37:0.07 48:0.41 51:0.02 59:0.02 64:0.01 74:0.09 94:0.01 98:0.01 )
    (0.87,0.0)	Subglacial_mounds	( 48:0.87 )	(  )
    (0.87,0.0)	IUCN_Category_Ib	( 48:0.87 )	(  )
    (0.86,0.0)	Granite_domes	( 48:0.86 )	(  )
    (0.86,0.0)	Valleys	( 48:0.86 )	(  )
    (0.86,0.0)	Former_rivers	( 48:0.86 )	(  )
    (0.86,0.0)	Protected_areas_established_in_1997	( 48:0.86 )	(  )
    (0.86,0.0)	Cirques	( 48:0.86 )	(  )
    (0.85,0.0)	Protected_areas_established_in_1903	( 48:0.85 )	(  )
    (0.84,0.0)	Protected_areas_established_in_1985	( 48:0.84 )	(  )
    (0.83,0.0)	Protected_areas_established_in_1929	( 48:0.83 )	(  )
    (0.83,0.0)	Protected_areas_established_in_1907	( 48:0.83 )	(  )
    (0.83,0.0)	Protected_areas_established_in_1905	( 48:0.83 )	(  )
    (0.82,0.0)	Protected_areas_established_in_1923	( 48:0.82 )	(  )
    
    Best topcats
    (0.2,0.0)	Nature	( 17:0.16 48:0.2 72:0.22 )	(  )
    
    Keywords
    area:113.0 protect:108.0 establish:103.0 park:41.0 nation:40.0 volcan:19.0 geographi:19.0 site:17.0 reserv:16.0 ramsar:15.0 mountain:14.0 state:13.0 unit:12.0 rock:12.0 biospher:11.0
    
    ============Cluster 49============
    20 best categories
    (0.54,0.52)	Sports_originating_in_Ireland	( 49:0.54 50:0.32 )	(  1:0.03 27:0.01 42:0.02 45:0.02 49:0.52 50:0.32 74:0.05 )
    (0.49,0.24)	Sport_in_Dublin_%28city%29	( 44:0.14 49:0.49 73:0.12 )	(  1:0.01 19:0.01 38:0.01 44:0.1 49:0.24 50:0.12 73:0.05 82:0.01 84:0.05 )
    (0.66,0.0)	Hurling_referees	( 49:0.66 50:0.31 )	(  )
    (0.63,0.0)	Irish_National_Liberation_Army_members	( 49:0.63 87:0.14 )	(  )
    (0.49,0.09)	Traditional_sports	( 1:0.17 49:0.49 50:0.22 )	(  1:0.05 10:0.02 19:0.02 23:0.04 24:0.01 42:0.02 45:0.05 48:0.01 49:0.09 50:0.07 60:0.05 64:0.04 72:0.01 74:0.08 )
    (0.56,0.0)	Camogie_players	( 32:0.22 49:0.56 50:0.13 )	(  )
    (0.39,0.15)	Sport_in_Tehran	( 49:0.39 50:0.5 )	(  49:0.15 50:0.34 83:0.01 )
    (0.52,0.01)	Sport_in_Cork_%28city%29	( 49:0.52 50:0.44 )	(  )
    (0.53,0.0)	Sport_at_Trinity_College,_Dublin	( 49:0.53 73:0.21 )	(  )
    (0.53,0.0)	Hurling	( 49:0.53 50:0.34 )	(  )
    (0.52,0.0)	Gaelic_games	( 49:0.52 50:0.29 )	(  )
    (0.51,0.0)	Prisoners_accorded_Special_Category_Status	( 49:0.51 59:0.12 87:0.14 )	(  )
    (0.51,0.0)	Camogie	( 49:0.51 50:0.34 )	(  )
    (0.51,0.0)	Hadith_collections	( 49:0.51 72:0.3 95:0.13 )	(  )
    (0.51,0.0)	Safavid_architecture	( 23:0.25 49:0.51 95:0.16 )	(  )
    (0.48,0.0)	Moorish_scholars	( 49:0.48 51:0.14 65:0.26 )	(  )
    (0.48,0.0)	Salaf	( 49:0.48 72:0.32 95:0.14 )	(  )
    (0.47,0.0)	Hadith_compilers	( 49:0.47 72:0.24 95:0.2 )	(  )
    (0.47,0.0)	Moroccan_historians	( 22:0.15 36:0.12 49:0.47 95:0.18 )	(  )
    (0.47,0.0)	Official_Irish_Republican_Army_members	( 49:0.47 59:0.14 87:0.26 )	(  )
    
    Best topcats
    
    Keywords
    ireland:14.0 irish:11.0 sport:8.0 citi:8.0 armi:5.0 member:5.0 poet:5.0 mathematician:5.0 dublin:4.0 republican:4.0 hadith:4.0 iranian:3.0 peopl:3.0 gaelic:3.0 shi:3.0
    
    ============Cluster 50============
    20 best categories
    (0.87,0.44)	Association_football-related_lists	( 50:0.87 )	(  1:0.07 22:0.01 23:0.02 29:0.02 44:0.06 50:0.44 84:0.01 )
    (0.56,0.63)	Tournament_systems	( 1:0.17 50:0.56 )	(  1:0.02 6:0.03 24:0.03 45:0.02 50:0.63 74:0.11 80:0.15 )
    (0.81,0.15)	Association_football_trophies_and_awards	( 50:0.81 )	(  1:0.06 23:0.01 27:0.02 44:0.03 45:0.01 46:0.02 50:0.15 83:0.01 93:0.02 )
    (0.96,0.0)	FIFA_World_Cup-related_lists	( 50:0.96 )	(  )
    (0.94,0.0)	Football_in_Monaco	( 50:0.94 )	(  )
    (0.92,0.0)	Association_football_in_Africa	( 50:0.92 )	(  )
    (0.91,0.0)	2012_disestablishments	( 50:0.91 )	(  )
    (0.9,0.0)	Football_in_Paraguay	( 50:0.9 )	(  )
    (0.9,0.0)	National_sports_teams_of_Belgium	( 50:0.9 )	(  )
    (0.88,0.0)	Sports_teams_in_Portugal	( 50:0.88 )	(  )
    (0.62,0.25)	Sport_in_East_Germany	( 45:0.19 50:0.62 66:0.11 )	(  45:0.05 50:0.25 56:0.01 66:0.08 )
    (0.87,0.0)	National_sports_teams_of_Andorra	( 50:0.87 )	(  )
    (0.86,0.0)	Youth_association_football	( 50:0.86 )	(  )
    (0.86,0.0)	Sparta_Prague	( 50:0.86 )	(  )
    (0.86,0.0)	Sports_teams_in_Ecuador	( 50:0.86 81:0.13 )	(  )
    (0.85,0.0)	European_football_trophies_and_awards	( 50:0.85 )	(  )
    (0.5,0.34)	Sport_in_Tehran	( 49:0.39 50:0.5 )	(  49:0.15 50:0.34 83:0.01 )
    (0.83,0.0)	National_sports_teams_of_Yugoslavia	( 50:0.83 66:0.11 )	(  )
    (0.83,0.0)	National_sports_teams_of_Azerbaijan	( 20:0.13 50:0.83 )	(  )
    (0.83,0.0)	Football_in_Yugoslavia	( 50:0.83 66:0.14 )	(  )
    
    Best topcats
    
    Keywords
    sport:155.0 footbal:51.0 team:35.0 associ:31.0 union:29.0 nation:29.0 rugbi:27.0 basketb:17.0 bodi:14.0 govern:14.0 club:12.0 hockei:11.0 award:11.0 venu:10.0 trophi:9.0
    
    ============Cluster 51============
    20 best categories
    (0.81,0.0)	Kollelim	( 42:0.12 51:0.81 )	(  )
    (0.81,0.0)	Musar_movement	( 51:0.81 )	(  )
    (0.68,0.12)	Palestinian_society	( 29:0.14 51:0.68 )	(  20:0.02 22:0.01 31:0.06 47:0.02 51:0.12 59:0.04 87:0.01 )
    (0.5,0.26)	Jewish_society	( 51:0.5 59:0.13 65:0.19 )	(  5:0.04 23:0.05 27:0.08 28:0.01 30:0.05 31:0.07 42:0.01 47:0.01 51:0.26 56:0.01 59:0.08 65:0.03 66:0.02 72:0.03 73:0.04 74:0.02 76:0.02 79:0.02 82:0.01 89:0.01 )
    (0.76,0.0)	Canaanites_%28movement%29	( 51:0.76 89:0.12 )	(  )
    (0.75,0.0)	Jewish_Yemeni_history	( 51:0.75 )	(  )
    (0.39,0.31)	Jewish_educational_organizations	( 31:0.15 51:0.39 73:0.14 )	(  23:0.08 31:0.01 42:0.09 48:0.01 51:0.31 66:0.02 73:0.08 86:0.02 )
    (0.49,0.22)	Jewish_holy_places	( 51:0.49 59:0.19 72:0.31 )	(  5:0.04 23:0.06 29:0.03 33:0.01 47:0.04 51:0.22 56:0.01 59:0.09 64:0.04 72:0.17 74:0.06 )
    (0.71,0.0)	Jews_and_Judaism_in_Yemen	( 51:0.71 59:0.15 )	(  )
    (0.7,0.0)	Jewish_medical_ethics	( 51:0.7 65:0.11 72:0.11 )	(  )
    (0.7,0.0)	Moshavim	( 29:0.1 51:0.7 )	(  )
    (0.68,0.0)	Medieval_Catalan_Jews	( 51:0.68 65:0.11 72:0.17 )	(  )
    (0.39,0.27)	Hebrew_literature	( 36:0.51 51:0.39 )	(  5:0.05 27:0.03 30:0.02 36:0.14 51:0.27 66:0.02 72:0.03 79:0.02 89:0.04 )
    (0.65,0.0)	Jews_and_Judaism	( 51:0.65 65:0.27 )	(  )
    (0.63,0.0)	Israel_Prize_in_Jewish_studies_recipients	( 51:0.63 65:0.11 )	(  )
    (0.63,0.0)	Terrorist_incidents_in_the_1940s	( 13:0.15 51:0.63 59:0.13 )	(  )
    (0.62,0.0)	Youth_villages_in_Israel	( 29:0.13 42:0.2 51:0.62 )	(  )
    (0.62,0.0)	Jewish_terrorism	( 31:0.1 51:0.62 )	(  )
    (0.62,0.0)	Kibbutzim	( 51:0.62 59:0.11 )	(  )
    (0.62,0.0)	Bibliographers_of_Hebrew_literature	( 30:0.12 51:0.62 66:0.12 )	(  )
    
    Best topcats
    
    Keywords
    jewish:59.0 israel:22.0 histori:21.0 isra:19.0 judaism:14.0 jew:10.0 hebrew:9.0 palestinian:8.0 palestin:7.0 prize:6.0 recipi:6.0 organ:5.0 literatur:5.0 synagogu:5.0 religi:4.0
    
    ============Cluster 52============
    20 best categories
    
    Best topcats
    
    Keywords
    
    
    ============Cluster 53============
    20 best categories
    (0.98,0.0)	Population_density	( 53:0.98 )	(  )
    (0.93,0.0)	Population_ecology	( 53:0.93 )	(  )
    (0.91,0.0)	Race_in_the_United_States	( 53:0.91 )	(  )
    (0.89,0.0)	Geography	( 53:0.89 )	(  )
    (0.78,0.0)	National_statistical_services	( 53:0.78 )	(  )
    (0.68,0.02)	Demography	( 53:0.68 )	(  17:0.1 21:0.01 27:0.03 29:0.02 31:0.08 47:0.08 48:0.01 53:0.02 59:0.06 64:0.01 65:0.07 72:0.01 73:0.02 74:0.05 79:0.05 82:0.01 91:0.04 )
    (0.66,0.0)	Demographics_of_the_United_States	( 53:0.66 )	(  )
    (0.55,0.0)	Postal_codes_by_country	( 53:0.55 )	(  )
    (0.53,0.0)	Recurring_events_established_in_1790	( 41:0.12 53:0.53 59:0.16 )	(  )
    (0.5,0.0)	Land_surveying_of_the_United_States	( 0:0.12 53:0.5 )	(  )
    (0.48,0.0)	Units_of_area	( 17:0.12 53:0.48 )	(  )
    (0.46,0.0)	Norwegian_people	( 27:0.12 45:0.12 53:0.46 79:0.2 )	(  )
    (0.4,0.0)	Independent_cities	( 53:0.4 59:0.21 86:0.11 )	(  )
    (0.33,0.0)	Local_government	( 0:0.11 53:0.33 )	(  )
    (0.31,0.01)	African_American_establishments	( 0:0.16 22:0.15 53:0.31 59:0.18 )	(  )
    (0.31,0.01)	Lists_of_places_named_after_people	( 0:0.21 23:0.17 53:0.31 )	(  )
    (0.31,0.0)	Imperial_units	( 17:0.11 53:0.31 74:0.18 )	(  )
    
    Best topcats
    (0.89,0.0)	Geography	( 53:0.89 )	(  )
    
    Keywords
    unit:5.0 state:3.0 establish:2.0 peopl:2.0 popul:2.0 postal:1.0 independ:1.0 name:1.0 survei:1.0 area:1.0 after:1.0 nation:1.0 densiti:1.0 event:1.0 norwegian:1.0
    
    ============Cluster 54============
    20 best categories
    (0.87,0.98)	Intercompany_crossovers	( 54:0.87 )	(  54:0.98 )
    (0.41,0.75)	Silver_ages	( 54:0.41 72:0.19 79:0.15 )	(  27:0.14 30:0.1 54:0.75 )
    (0.69,0.42)	Fictional_scientists	( 54:0.69 )	(  27:0.03 47:0.03 54:0.42 74:0.01 77:0.02 78:0.21 82:0.01 88:0.03 96:0.05 )
    (0.43,0.67)	Fictional_dimensions	( 54:0.43 74:0.12 78:0.26 )	(  27:0.01 30:0.02 54:0.67 74:0.02 )
    (0.79,0.3)	Fictional_vehicles	( 54:0.79 )	(  9:0.01 27:0.03 39:0.02 54:0.3 57:0.01 61:0.01 69:0.01 74:0.02 77:0.03 78:0.1 88:0.01 94:0.02 )
    (0.99,0.0)	Thor_%28Marvel_Comics%29	( 54:0.99 )	(  )
    (0.99,0.0)	Marvel_Comics_angels	( 54:0.99 )	(  )
    (0.99,0.0)	Fictional_roboticists	( 54:0.99 )	(  )
    (0.98,0.0)	1950s_comics	( 54:0.98 )	(  )
    (0.98,0.0)	Marvel_Comics_robots	( 54:0.98 )	(  )
    (0.98,0.0)	DC_Comics_robots	( 54:0.98 )	(  )
    (0.98,0.0)	Amalgam_Comics	( 54:0.98 )	(  )
    (0.97,0.0)	Fictional_Holocaust_survivors	( 54:0.97 )	(  )
    (0.97,0.0)	Characters_created_by_David_Michelinie	( 54:0.97 )	(  )
    (0.97,0.0)	Fictional_paramedics	( 54:0.97 )	(  )
    (0.96,0.0)	Robotic_pterosaurs	( 54:0.96 )	(  )
    (0.95,0.0)	Characters_created_by_Peter_Milligan	( 54:0.95 )	(  )
    (0.95,0.0)	Marvel_Comics_species	( 54:0.95 )	(  )
    (0.95,0.0)	Fictional_motorcycles	( 54:0.95 )	(  )
    (0.95,0.0)	Infinite_Crisis	( 54:0.95 )	(  )
    
    Best topcats
    
    Keywords
    fiction:152.0 comic:88.0 charact:27.0 war:9.0 robot:8.0 marvel:7.0 veteran:7.0 organ:6.0 film:6.0 seri:6.0 episod:5.0 creat:5.0 vampir:4.0 angel:4.0 superhero:4.0
    
    ============Cluster 55============
    20 best categories
    (0.6,0.63)	Amplified_instruments	( 11:0.1 55:0.6 63:0.11 )	(  11:0.11 25:0.01 55:0.63 62:0.03 63:0.06 74:0.08 82:0.06 )
    (0.9,0.0)	Mexican_session_musicians	( 55:0.9 )	(  )
    (0.49,0.37)	Accompaniment	( 55:0.49 63:0.1 74:0.15 )	(  11:0.03 25:0.08 27:0.05 55:0.37 62:0.04 63:0.21 74:0.13 82:0.03 )
    (0.48,0.34)	Electronic_music_instruments	( 55:0.48 63:0.1 74:0.12 )	(  11:0.01 25:0.01 26:0.18 27:0.02 55:0.34 62:0.11 63:0.05 74:0.1 82:0.02 )
    (0.52,0.28)	Session_musicians	( 11:0.13 55:0.52 62:0.12 82:0.11 )	(  11:0.09 25:0.02 27:0.01 55:0.28 62:0.06 63:0.04 82:0.06 88:0.02 )
    (0.73,0.0)	Percussion_music	( 55:0.73 82:0.11 )	(  )
    (0.68,0.0)	Iranian_music	( 55:0.68 )	(  )
    (0.67,0.0)	Europe_%28band%29_members	( 55:0.67 63:0.2 )	(  )
    (0.65,0.0)	Electric_and_electronic_keyboard_instruments	( 55:0.65 )	(  )
    (0.65,0.0)	Macedonian_music	( 55:0.65 62:0.1 )	(  )
    (0.65,0.0)	Woodwind_musicians	( 55:0.65 82:0.12 )	(  )
    (0.65,0.0)	Mozambican_music	( 27:0.1 55:0.65 74:0.17 )	(  )
    (0.64,0.0)	Percussion_instruments	( 55:0.64 )	(  )
    (0.64,0.0)	1931_introductions	( 55:0.64 )	(  )
    (0.63,0.0)	ABC_%28band%29_members	( 55:0.63 62:0.13 82:0.17 )	(  )
    (0.63,0.0)	Average_White_Band_members	( 55:0.63 82:0.11 )	(  )
    (0.63,0.0)	Electric_guitars	( 11:0.11 55:0.63 )	(  )
    (0.61,0.0)	Custom-made_instruments	( 55:0.61 74:0.19 )	(  )
    (0.6,0.0)	Marching_band_instruments	( 27:0.2 55:0.6 74:0.11 )	(  )
    (0.6,0.0)	Southern_Pacific_members	( 11:0.31 55:0.6 )	(  )
    
    Best topcats
    
    Keywords
    member:99.0 band:21.0 instrument:19.0 music:17.0 musician:11.0 session:9.0 player:8.0 electron:3.0 guitar:3.0 white:3.0 electr:3.0 mechan:2.0 air:2.0 introduct:2.0 percuss:2.0
    
    ============Cluster 56============
    20 best categories
    (0.88,0.0)	1266_establishments	( 56:0.88 )	(  )
    (0.67,0.0)	980s_establishments	( 56:0.67 59:0.14 )	(  )
    (0.52,0.0)	Jomsvikings	( 56:0.52 59:0.32 )	(  )
    (0.44,0.0)	History_of_the_Holy_Roman_Empire	( 56:0.44 59:0.41 )	(  )
    (0.4,0.0)	Sport_in_Greater_Poland_Voivodeship	( 50:0.14 56:0.4 66:0.14 )	(  )
    (0.39,0.0)	Subdivisions_of_Poland	( 29:0.11 56:0.39 59:0.37 )	(  )
    (0.38,0.0)	Antimony_minerals	( 56:0.38 74:0.1 91:0.4 )	(  )
    (0.37,0.0)	Members_of_the_Hanseatic_League	( 18:0.12 56:0.37 59:0.13 )	(  )
    (0.36,0.0)	Sport_in_Kuyavian-Pomeranian_Voivodeship	( 50:0.31 56:0.36 83:0.15 )	(  )
    (0.35,0.0)	Cobalt_minerals	( 56:0.35 91:0.5 )	(  )
    (0.33,0.0)	Silver_minerals	( 56:0.33 91:0.36 )	(  )
    (0.31,0.0)	Chromium_minerals	( 48:0.15 56:0.31 74:0.15 91:0.24 )	(  )
    (0.31,0.0)	Former_subdivisions_of_Lithuania	( 33:0.39 56:0.31 59:0.15 )	(  )
    (0.31,0.0)	Nickel_minerals	( 56:0.31 74:0.2 91:0.34 99:0.12 )	(  )
    (0.3,0.0)	Arsenic_minerals	( 56:0.3 74:0.12 91:0.43 )	(  )
    
    Best topcats
    
    Keywords
    miner:6.0 voivodeship:2.0 establish:2.0 sport:2.0 poland:2.0 subdivi:2.0 former:1.0 arsen:1.0 nickel:1.0 pomeranian:1.0 antimoni:1.0 member:1.0 empir:1.0 lithuania:1.0 jomsvik:1.0
    
    ============Cluster 57============
    20 best categories
    (0.58,0.42)	Film_serials	( 27:0.19 57:0.58 78:0.18 )	(  27:0.05 54:0.09 57:0.42 70:0.02 77:0.01 78:0.09 82:0.06 96:0.04 )
    (0.98,0.0)	Path%C3%A9_film_serials	( 57:0.98 )	(  )
    (0.47,0.47)	Sequel_films	( 57:0.47 78:0.21 )	(  16:0.01 27:0.4 57:0.47 78:0.09 )
    (0.54,0.37)	Films_about_nuclear_war_and_weapons	( 27:0.12 57:0.54 )	(  13:0.01 15:0.03 27:0.33 47:0.01 57:0.37 69:0.05 78:0.04 82:0.02 92:0.02 99:0.03 )
    (0.91,0.0)	Essanay_Studios_films	( 57:0.91 )	(  )
    (0.89,0.0)	Mascot_Pictures_film_serials	( 57:0.89 )	(  )
    (0.88,0.0)	Keystone_Studios_films	( 57:0.88 )	(  )
    (0.82,0.0)	Producers_Releasing_Corporation_films	( 27:0.14 57:0.82 )	(  )
    (0.82,0.0)	St_Trinian%27s_films	( 27:0.1 57:0.82 )	(  )
    (0.81,0.0)	Screenplays_by_Anita_Loos	( 27:0.14 57:0.81 )	(  )
    (0.81,0.0)	Path%C3%A9_films	( 27:0.15 57:0.81 )	(  )
    (0.8,0.0)	Screenplays_by_Frank_Launder_and_Sidney_Gilliat	( 57:0.8 )	(  )
    (0.79,0.0)	Silent_films	( 57:0.79 70:0.16 )	(  )
    (0.78,0.0)	Universal_Pictures_film_serials	( 57:0.78 )	(  )
    (0.77,0.0)	Lost_films	( 57:0.77 70:0.14 )	(  )
    (0.77,0.0)	Charlie_Chan_films	( 57:0.77 85:0.12 )	(  )
    (0.76,0.0)	Thriller_films	( 27:0.13 57:0.76 )	(  )
    (0.76,0.0)	Film_noir	( 57:0.76 )	(  )
    (0.76,0.0)	Gainsborough_Pictures_films	( 57:0.76 88:0.2 )	(  )
    (0.75,0.0)	Years_in_film	( 57:0.75 )	(  )
    
    Best topcats
    (0.17,0.07)	Film	( 27:0.44 57:0.17 )	(  12:0.02 17:0.01 23:0.02 26:0.02 27:0.32 28:0.04 30:0.04 31:0.01 36:0.01 47:0.02 57:0.07 62:0.01 70:0.01 74:0.03 77:0.03 78:0.02 )
    
    Keywords
    film:439.0 about:50.0 screenplai:26.0 fiction:22.0 pictur:22.0 set:17.0 product:15.0 entertain:14.0 base:13.0 novel:13.0 shot:12.0 centuri:12.0 american:11.0 work:9.0 direct:9.0
    
    ============Cluster 58============
    20 best categories
    (0.57,0.83)	Ice_hockey_statistics	( 1:0.16 50:0.16 58:0.57 )	(  1:0.04 45:0.02 50:0.06 58:0.83 62:0.02 )
    (0.93,0.0)	Ice_hockey_players_with_retired_numbers	( 58:0.93 )	(  )
    (0.87,0.0)	Lists_of_National_Hockey_League_players	( 58:0.87 )	(  )
    (0.87,0.0)	SM-liiga_trophies_and_awards	( 58:0.87 )	(  )
    (0.83,0.0)	National_Hockey_League_statistical_records	( 58:0.83 )	(  )
    (0.83,0.0)	International_Hockey_League_%281945%E2%80%932001%29_trophies	( 58:0.83 )	(  )
    (0.53,0.27)	Ice_hockey_trophies_and_awards	( 1:0.16 50:0.16 58:0.53 )	(  1:0.05 2:0.03 45:0.01 50:0.05 58:0.27 )
    (0.8,0.0)	Ice_hockey_strategy	( 58:0.8 )	(  )
    (0.79,0.0)	Ice_hockey_people	( 1:0.11 58:0.79 )	(  )
    (0.56,0.22)	Ice_hockey_rules	( 50:0.21 58:0.56 )	(  1:0.13 3:0.09 16:0.05 47:0.1 58:0.22 74:0.3 75:0.05 93:0.05 )
    (0.77,0.0)	Canadian_sports_magazines	( 58:0.77 )	(  )
    (0.74,0.0)	Ice_hockey_coaches	( 1:0.21 58:0.74 )	(  )
    (0.73,0.0)	Ice_hockey_captaincy	( 1:0.16 58:0.73 )	(  )
    (0.72,0.0)	Canadian_Hockey_League_trophies_and_awards	( 50:0.13 58:0.72 )	(  )
    (0.72,0.0)	International_Ice_Hockey_Federation_Hall_of_Fame_inductees	( 58:0.72 )	(  )
    (0.71,0.0)	National_Hockey_League_trophies_and_awards	( 1:0.13 58:0.71 )	(  )
    (0.4,0.3)	Sports_labor_disputes	( 1:0.37 58:0.4 )	(  1:0.59 50:0.06 58:0.3 59:0.02 )
    (0.67,0.0)	Ice_hockey_in_Belarus	( 50:0.16 58:0.67 )	(  )
    (0.66,0.0)	Ice_hockey_in_Latvia	( 50:0.19 58:0.66 )	(  )
    (0.65,0.0)	Hockey_Hall_of_Fame	( 1:0.14 58:0.65 )	(  )
    
    Best topcats
    
    Keywords
    hockei:36.0 sport:12.0 leagu:12.0 nation:9.0 trophi:7.0 hall:7.0 fame:7.0 award:7.0 canada:6.0 canadian:3.0 unit:3.0 induct:3.0 list:3.0 labor:2.0 museum:2.0
    
    ============Cluster 59============
    20 best categories
    (0.52,0.49)	World_War_II_documents	( 59:0.52 66:0.28 )	(  13:0.05 20:0.12 31:0.09 47:0.01 59:0.49 61:0.06 66:0.14 )
    (0.76,0.21)	Empires	( 59:0.76 )	(  13:0.01 17:0.01 18:0.03 20:0.01 22:0.01 28:0.01 33:0.04 47:0.03 48:0.02 54:0.02 59:0.21 64:0.03 74:0.01 78:0.06 81:0.02 98:0.04 )
    (0.49,0.39)	History_of_the_Cherokee	( 48:0.23 53:0.1 59:0.49 )	(  0:0.12 9:0.01 13:0.02 31:0.02 41:0.07 47:0.08 48:0.13 53:0.09 59:0.39 82:0.03 )
    (0.68,0.18)	Causes_of_war	( 31:0.15 59:0.68 )	(  20:0.05 27:0.02 30:0.09 31:0.45 41:0.11 47:0.07 51:0.02 59:0.18 )
    (0.83,0.0)	Military_history_of_the_Caribbean	( 22:0.11 59:0.83 )	(  )
    (0.51,0.31)	Religious_riots	( 59:0.51 95:0.11 )	(  20:0.04 27:0.04 31:0.03 51:0.36 59:0.31 87:0.03 95:0.16 )
    (0.82,0.0)	Massacres	( 59:0.82 )	(  )
    (0.77,0.0)	History_of_Saint_Pierre_and_Miquelon	( 59:0.77 )	(  )
    (0.76,0.0)	Slavery_in_Brazil	( 59:0.76 )	(  )
    (0.76,0.0)	Serfdom	( 59:0.76 )	(  )
    (0.49,0.27)	Declarations_of_independence	( 20:0.15 31:0.11 59:0.49 )	(  9:0.01 18:0.01 20:0.01 23:0.01 27:0.02 31:0.04 41:0.04 47:0.01 51:0.09 59:0.27 64:0.05 86:0.03 87:0.01 )
    (0.44,0.31)	African_diaspora_history	( 41:0.14 47:0.12 59:0.44 )	(  0:0.02 9:0.02 17:0.01 22:0.04 27:0.02 31:0.04 36:0.01 37:0.01 38:0.02 41:0.05 47:0.07 53:0.01 59:0.31 62:0.01 63:0.02 65:0.02 68:0.01 70:0.01 74:0.01 79:0.01 86:0.02 87:0.01 90:0.02 )
    (0.74,0.0)	French_colonial_empire	( 22:0.12 59:0.74 )	(  )
    (0.74,0.0)	Slave_rebellions	( 59:0.74 )	(  )
    (0.73,0.0)	Former_colonies	( 37:0.1 59:0.73 )	(  )
    (0.72,0.0)	History_of_international_relations	( 59:0.72 )	(  )
    (0.72,0.0)	Unfree_labor	( 17:0.12 59:0.72 )	(  )
    (0.71,0.0)	19th-century_disasters	( 49:0.15 59:0.71 )	(  )
    (0.71,0.0)	1670s_conflicts	( 18:0.24 59:0.71 )	(  )
    (0.71,0.0)	Military_history_of_Africa	( 22:0.25 59:0.71 )	(  )
    
    Best topcats
    (0.26,0.11)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )	(  13:0.16 17:0.01 20:0.02 22:0.01 23:0.02 27:0.02 31:0.11 45:0.01 47:0.04 50:0.02 59:0.11 65:0.01 69:0.06 73:0.01 74:0.04 76:0.01 89:0.02 )
    (0.15,0.01)	Philosophy	( 31:0.16 59:0.15 65:0.55 )	(  23:0.01 30:0.01 47:0.01 64:0.01 65:0.39 72:0.03 73:0.01 74:0.01 )
    (0.15,0.0)	History	( 59:0.15 65:0.53 )	(  )
    
    Keywords
    histori:257.0 war:139.0 involv:96.0 conflict:86.0 militari:81.0 ethnic:59.0 group:55.0 centuri:39.0 peopl:29.0 empir:24.0 unit:23.0 societi:21.0 state:21.0 jewish:20.0 nation:17.0
    
    ============Cluster 60============
    20 best categories
    (0.53,0.95)	Hindu_temple_architecture	( 23:0.22 60:0.53 74:0.18 )	(  60:0.95 )
    (0.57,0.81)	Sikh_places	( 59:0.12 60:0.57 95:0.13 )	(  5:0.02 23:0.09 60:0.81 72:0.04 )
    (0.76,0.33)	Hindu_temples	( 23:0.11 60:0.76 )	(  23:0.05 60:0.33 72:0.01 74:0.03 75:0.01 )
    (0.51,0.45)	Ramayana	( 60:0.51 72:0.36 )	(  27:0.09 36:0.04 59:0.02 60:0.45 64:0.04 72:0.19 95:0.06 97:0.03 98:0.02 )
    (0.95,0.0)	Hindu_cave_temples	( 60:0.95 )	(  )
    (0.48,0.46)	Bhakti_movement	( 60:0.48 65:0.1 72:0.25 )	(  5:0.02 36:0.01 49:0.02 59:0.01 60:0.46 65:0.02 72:0.19 95:0.04 97:0.01 )
    (0.94,0.0)	Hindu_surnames	( 60:0.94 )	(  )
    (0.88,0.0)	Jain_community	( 60:0.88 )	(  )
    (0.45,0.42)	Hindu_philosophy	( 60:0.45 65:0.32 72:0.19 )	(  5:0.01 47:0.06 60:0.42 65:0.19 72:0.23 74:0.03 95:0.01 )
    (0.84,0.0)	Social_groups_of_Sri_Lanka	( 60:0.84 95:0.1 )	(  )
    (0.83,0.0)	Jain_monasticism	( 60:0.83 72:0.14 )	(  )
    (0.82,0.01)	Sikh_architecture	( 23:0.14 60:0.82 )	(  )
    (0.81,0.0)	Dardic_peoples	( 60:0.81 )	(  )
    (0.81,0.0)	Gurdwaras	( 60:0.81 )	(  )
    (0.81,0.0)	Gotras	( 60:0.81 72:0.17 )	(  )
    (0.66,0.15)	Religious_groups	( 60:0.66 )	(  5:0.02 27:0.04 31:0.02 47:0.05 51:0.12 59:0.04 60:0.15 65:0.05 72:0.03 74:0.02 79:0.02 95:0.02 )
    (0.79,0.0)	Swaminarayan_temples	( 60:0.79 )	(  )
    (0.78,0.0)	Dom_people	( 60:0.78 79:0.17 )	(  )
    (0.76,0.0)	India-related_lists	( 60:0.76 )	(  )
    (0.76,0.0)	Jammu	( 60:0.76 )	(  )
    
    Best topcats
    
    Keywords
    india:35.0 hindu:32.0 literatur:21.0 indian:18.0 buddhist:15.0 jain:12.0 histori:11.0 sikh:9.0 buddhism:9.0 group:8.0 pakistan:8.0 religion:8.0 peopl:7.0 poet:7.0 templ:7.0
    
    ============Cluster 61============
    20 best categories
    (0.69,0.96)	Missing_ships	( 59:0.15 61:0.69 )	(  61:0.96 66:0.01 )
    (0.96,0.0)	Missing_submarines_of_World_War_II	( 61:0.96 )	(  )
    (0.9,0.0)	British_submarine_accidents	( 61:0.9 )	(  )
    (0.89,0.0)	Transportation_in_Guam	( 61:0.89 )	(  )
    (0.88,0.0)	Transport_operations	( 61:0.88 )	(  )
    (0.87,0.0)	Weather_ships	( 61:0.87 )	(  )
    (0.86,0.0)	Noncombat_internal_explosions_on_warships	( 61:0.86 )	(  )
    (0.83,0.0)	Ships_damaged_by_naval_mines	( 61:0.83 )	(  )
    (0.83,0.0)	Ships_sunk_by_mines	( 61:0.83 )	(  )
    (0.61,0.2)	Museum_ships	( 23:0.33 61:0.61 )	(  9:0.04 18:0.02 23:0.1 27:0.02 37:0.09 59:0.1 61:0.2 64:0.02 72:0.02 74:0.05 86:0.02 )
    (0.8,0.0)	Geography_of_Guam	( 37:0.17 61:0.8 )	(  )
    (0.79,0.0)	United_States_submarine_accidents	( 61:0.79 )	(  )
    (0.79,0.0)	Lost_nuclear_submarines	( 61:0.79 )	(  )
    (0.78,0.0)	Shipwrecks_in_Africa	( 61:0.78 )	(  )
    (0.78,0.0)	Lists_of_shipwrecks_by_year	( 61:0.78 )	(  )
    (0.77,0.0)	Naval_ceremonies	( 61:0.77 )	(  )
    (0.75,0.0)	Naval_operations_and_battles	( 59:0.18 61:0.75 )	(  )
    (0.74,0.0)	Capitals_of_country_subdivisions	( 37:0.1 61:0.74 )	(  )
    (0.73,0.0)	Pacific_War_battlefields	( 37:0.1 61:0.73 )	(  )
    (0.72,0.0)	Naval_weapons	( 61:0.72 74:0.16 )	(  )
    
    Best topcats
    
    Keywords
    navi:36.0 ship:23.0 unit:12.0 militari:11.0 naval:11.0 war:10.0 state:7.0 histori:7.0 royal:7.0 shipwreck:6.0 kingdom:5.0 world:5.0 island:5.0 submarin:4.0 sea:4.0
    
    ============Cluster 62============
    20 best categories
    (0.73,0.4)	Mashup	( 27:0.17 62:0.73 )	(  62:0.4 63:0.05 90:0.05 )
    (0.81,0.2)	Songs	( 62:0.81 )	(  11:0.03 12:0.02 25:0.01 27:0.04 47:0.01 62:0.2 63:0.01 72:0.02 74:0.02 76:0.02 79:0.01 90:0.02 )
    (0.96,0.0)	Music_medleys	( 62:0.96 )	(  )
    (0.5,0.44)	Recorded_music	( 62:0.5 63:0.25 )	(  2:0.01 11:0.02 12:0.1 27:0.08 55:0.02 62:0.44 63:0.07 74:0.03 75:0.02 76:0.13 82:0.01 )
    (0.94,0.0)	Lists_of_songs_by_authors_or_performers	( 62:0.94 )	(  )
    (0.93,0.0)	Lists_of_best_seller_albums	( 62:0.93 )	(  )
    (0.75,0.16)	Lists_of_albums	( 30:0.23 62:0.75 )	(  28:0.01 62:0.16 )
    (0.89,0.0)	Folk_music_discographies	( 62:0.89 )	(  )
    (0.89,0.0)	Sampling_controversies	( 62:0.89 )	(  )
    (0.86,0.0)	Wikipedia_books_on_music	( 62:0.86 )	(  )
    (0.85,0.0)	Dance_music_albums	( 62:0.85 90:0.1 )	(  )
    (0.84,0.01)	Japan_music_stubs	( 62:0.84 92:0.11 )	(  )
    (0.83,0.0)	Record_Store_Day_releases	( 62:0.83 )	(  )
    (0.83,0.0)	Albums_produced_by_Michael_Jackson	( 62:0.83 )	(  )
    (0.82,0.0)	World_music_songs	( 62:0.82 )	(  )
    (0.82,0.0)	John_Lennon_albums	( 62:0.82 )	(  )
    (0.81,0.0)	Japanese_television_drama_theme_songs	( 62:0.81 92:0.12 )	(  )
    (0.81,0.0)	Songs_with_lyrics_by_John_Bettis	( 11:0.17 62:0.81 )	(  )
    (0.8,0.0)	Olympic_theme_songs	( 62:0.8 )	(  )
    (0.8,0.0)	Songs_from_Saturday_Night_Fever	( 11:0.14 62:0.8 )	(  )
    
    Best topcats
    
    Keywords
    song:125.0 music:96.0 member:59.0 lyric:53.0 record:49.0 artist:45.0 album:32.0 languag:20.0 from:17.0 label:15.0 list:14.0 musician:12.0 japan:9.0 film:9.0 industri:9.0
    
    ============Cluster 63============
    20 best categories
    (0.92,0.0)	Forces_of_Satan_Records_artists	( 63:0.92 )	(  )
    (0.89,0.0)	Metal_Blade_Records_artists	( 63:0.89 )	(  )
    (0.88,0.0)	Black_Market_Activities_artists	( 63:0.88 )	(  )
    (0.36,0.52)	Anarchist_musicians	( 27:0.12 62:0.1 63:0.36 82:0.21 )	(  27:0.16 55:0.09 62:0.07 63:0.52 65:0.02 82:0.08 89:0.03 )
    (0.87,0.0)	Earache_Records_artists	( 63:0.87 )	(  )
    (0.86,0.0)	Century_Media_Records_artists	( 63:0.86 )	(  )
    (0.85,0.0)	Southern_Lord_Records_artists	( 63:0.85 )	(  )
    (0.85,0.0)	Relapse_Records_artists	( 63:0.85 )	(  )
    (0.81,0.0)	Ruthless_Records_%28Chicago%29_artists	( 62:0.11 63:0.81 )	(  )
    (0.47,0.33)	Musical_improvisation	( 27:0.17 62:0.13 63:0.47 74:0.17 )	(  25:0.09 26:0.01 27:0.03 47:0.01 52:0.02 55:0.04 63:0.33 74:0.05 76:0.28 82:0.04 89:0.04 92:0.02 )
    (0.4,0.4)	Musical_subcultures	( 27:0.11 47:0.11 63:0.4 74:0.19 )	(  10:0.01 27:0.12 47:0.02 55:0.02 59:0.02 62:0.1 63:0.4 74:0.11 90:0.03 )
    (0.8,0.0)	Kill_Rock_Stars_artists	( 63:0.8 )	(  )
    (0.8,0.0)	Alien8_Recordings_artists	( 63:0.8 )	(  )
    (0.79,0.0)	Murderdolls_members	( 63:0.79 )	(  )
    (0.79,0.0)	Solid_State_Records_artists	( 63:0.79 )	(  )
    (0.79,0.0)	Revelation_Records_artists	( 63:0.79 )	(  )
    (0.78,0.0)	Ska	( 62:0.14 63:0.78 )	(  )
    (0.77,0.0)	Emo	( 62:0.19 63:0.77 )	(  )
    (0.77,0.0)	Dischord_Records_artists	( 63:0.77 )	(  )
    (0.77,0.0)	New_Alliance_Records_artists	( 63:0.77 )	(  )
    
    Best topcats
    
    Keywords
    member:364.0 artist:120.0 record:100.0 music:58.0 band:57.0 musician:20.0 from:15.0 rock:10.0 american:6.0 group:6.0 genr:6.0 king:5.0 black:5.0 electron:4.0 stone:4.0
    
    ============Cluster 64============
    20 best categories
    (0.99,0.85)	44_BC	( 64:0.99 )	(  9:0.02 27:0.04 59:0.06 64:0.85 )
    (0.67,0.7)	479_BC	( 59:0.22 64:0.67 )	(  13:0.04 59:0.22 64:0.7 72:0.01 )
    (0.68,0.56)	History_of_Zoroastrianism	( 59:0.24 64:0.68 )	(  5:0.1 51:0.01 59:0.11 64:0.56 72:0.05 74:0.03 79:0.02 98:0.08 )
    (0.99,0.01)	20_BC	( 64:0.99 )	(  )
    (0.98,0.0)	40_BC	( 64:0.98 )	(  )
    (0.98,0.0)	47_BC	( 64:0.98 )	(  )
    (0.98,0.0)	38_BC	( 64:0.98 )	(  )
    (0.98,0.0)	5th-century_BC_establishments	( 64:0.98 )	(  )
    (0.98,0.0)	Ancient_Egypt-related_lists	( 64:0.98 )	(  )
    (0.97,0.0)	63_BC	( 64:0.97 )	(  )
    (0.97,0.0)	42_BC	( 64:0.97 )	(  )
    (0.97,0.0)	1st-century_BC_establishments	( 64:0.97 )	(  )
    (0.97,0.0)	4_BC	( 64:0.97 )	(  )
    (0.97,0.0)	31_BC	( 64:0.97 )	(  )
    (0.97,0.0)	43_BC	( 64:0.97 )	(  )
    (0.97,0.0)	13_BC	( 64:0.97 )	(  )
    (0.97,0.0)	36_BC	( 64:0.97 )	(  )
    (0.96,0.0)	Ancient_Macedon	( 64:0.96 )	(  )
    (0.95,0.0)	Ancient_Thrace	( 64:0.95 )	(  )
    (0.94,0.0)	222_crimes	( 64:0.94 )	(  )
    
    Best topcats
    (0.61,0.0)	Chronology	( 64:0.61 74:0.18 )	(  )
    
    Keywords
    ancient:95.0 centuri:67.0 roman:44.0 archaeolog:36.0 histori:34.0 greek:28.0 peopl:26.0 greec:21.0 militari:16.0 philosoph:15.0 millennium:14.0 egyptian:13.0 establish:12.0 historian:12.0 conflict:12.0
    
    ============Cluster 65============
    20 best categories
    (0.91,0.78)	Evolutionary_psychology	( 65:0.91 )	(  65:0.78 73:0.03 82:0.17 )
    (0.92,0.75)	Logical_positivism	( 65:0.92 )	(  65:0.75 66:0.12 73:0.01 82:0.03 89:0.05 99:0.04 )
    (0.74,0.83)	Postmodern_theory	( 65:0.74 89:0.11 )	(  17:0.01 27:0.04 65:0.83 73:0.03 89:0.05 )
    (0.9,0.55)	Positivism	( 65:0.9 )	(  9:0.02 31:0.03 32:0.01 38:0.03 41:0.02 47:0.04 65:0.55 66:0.02 75:0.07 81:0.02 87:0.06 89:0.07 )
    (0.92,0.5)	Philosophy_by_era	( 65:0.92 )	(  5:0.02 9:0.02 65:0.5 72:0.03 89:0.02 )
    (0.84,0.56)	Philosophy_by_field	( 65:0.84 )	(  5:0.01 26:0.01 42:0.02 47:0.06 59:0.01 60:0.01 65:0.56 72:0.05 74:0.03 89:0.01 99:0.02 )
    (0.78,0.59)	Metaphilosophy	( 60:0.2 65:0.78 )	(  5:0.01 23:0.01 60:0.03 65:0.59 72:0.02 74:0.02 99:0.12 )
    (0.76,0.58)	Branches_of_philosophy	( 65:0.76 )	(  17:0.03 23:0.01 27:0.01 31:0.02 47:0.12 65:0.58 72:0.02 74:0.04 79:0.01 87:0.02 89:0.01 99:0.04 )
    (0.89,0.43)	Psychological_schools	( 65:0.89 )	(  17:0.01 26:0.01 47:0.02 65:0.43 72:0.02 73:0.02 74:0.02 91:0.04 )
    (0.65,0.66)	Philosophy_of_mind	( 65:0.65 )	(  26:0.03 36:0.01 47:0.02 65:0.66 74:0.03 82:0.01 91:0.02 99:0.02 )
    (0.68,0.63)	Philosophical_theories	( 65:0.68 72:0.19 )	(  23:0.01 27:0.01 47:0.05 59:0.02 60:0.01 65:0.63 72:0.02 74:0.02 89:0.02 99:0.04 )
    (0.82,0.47)	Science_studies	( 65:0.82 )	(  17:0.04 26:0.05 27:0.02 30:0.03 31:0.05 38:0.01 47:0.02 65:0.47 73:0.17 74:0.02 91:0.02 99:0.04 )
    (0.65,0.64)	Biology_theories	( 65:0.65 91:0.25 )	(  7:0.08 9:0.04 21:0.02 38:0.02 59:0.05 65:0.64 74:0.08 91:0.04 )
    (0.89,0.39)	Subfields_of_sociology	( 65:0.89 )	(  5:0.01 13:0.02 17:0.07 20:0.01 26:0.01 31:0.08 47:0.03 59:0.05 65:0.39 72:0.03 73:0.02 91:0.04 )
    (0.74,0.52)	Philosophy_of_mathematics	( 65:0.74 99:0.15 )	(  64:0.02 65:0.52 72:0.08 74:0.02 76:0.01 82:0.02 89:0.02 99:0.06 )
    (0.74,0.51)	Epistemology	( 65:0.74 )	(  17:0.01 26:0.01 38:0.01 47:0.03 65:0.51 72:0.01 73:0.03 74:0.02 82:0.01 89:0.01 91:0.01 99:0.02 )
    (0.86,0.35)	Africana_philosophy	( 65:0.86 )	(  22:0.13 27:0.07 36:0.21 59:0.04 65:0.35 73:0.01 82:0.08 89:0.12 )
    (0.81,0.39)	Arguments	( 65:0.81 99:0.16 )	(  17:0.01 47:0.04 65:0.39 72:0.02 74:0.04 99:0.25 )
    (0.81,0.37)	Types_of_scientific_fallacy	( 65:0.81 )	(  17:0.05 30:0.03 47:0.1 65:0.37 69:0.01 72:0.06 73:0.01 74:0.03 91:0.1 99:0.17 )
    (0.68,0.5)	Concepts_in_metaphysics	( 65:0.68 74:0.1 99:0.14 )	(  17:0.06 26:0.04 27:0.02 47:0.07 54:0.01 64:0.02 65:0.5 69:0.02 72:0.03 74:0.08 78:0.01 99:0.09 )
    
    Best topcats
    (0.55,0.39)	Philosophy	( 31:0.16 59:0.15 65:0.55 )	(  23:0.01 30:0.01 47:0.01 64:0.01 65:0.39 72:0.03 73:0.01 74:0.01 )
    (0.59,0.32)	Thought	( 65:0.59 )	(  17:0.07 26:0.02 27:0.04 31:0.02 42:0.01 47:0.04 59:0.02 65:0.32 72:0.03 74:0.05 91:0.02 98:0.02 99:0.05 )
    (0.74,0.0)	Abstraction	( 65:0.74 )	(  )
    (0.68,0.0)	Science	( 65:0.68 74:0.15 )	(  )
    (0.48,0.16)	Religion	( 65:0.48 72:0.34 )	(  5:0.07 30:0.01 31:0.02 47:0.04 51:0.02 59:0.06 60:0.05 65:0.16 72:0.16 73:0.03 74:0.03 )
    (0.34,0.19)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )	(  13:0.01 17:0.08 23:0.01 27:0.01 30:0.03 31:0.03 47:0.05 53:0.03 59:0.02 65:0.19 72:0.01 73:0.08 74:0.03 79:0.04 82:0.01 89:0.01 91:0.02 )
    (0.53,0.0)	History	( 59:0.15 65:0.53 )	(  )
    (0.48,0.0)	Belief	( 5:0.2 47:0.14 65:0.48 )	(  )
    (0.33,0.1)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )	(  17:0.06 21:0.03 37:0.02 47:0.01 48:0.02 65:0.1 73:0.14 74:0.04 79:0.01 91:0.09 99:0.08 )
    (0.33,0.0)	Mathematics	( 65:0.33 99:0.65 )	(  )
    (0.29,0.0)	Society	( 17:0.13 31:0.31 65:0.29 )	(  )
    (0.16,0.11)	Culture	( 31:0.39 47:0.23 65:0.16 )	(  5:0.02 14:0.02 17:0.02 23:0.02 27:0.05 28:0.01 30:0.03 31:0.04 42:0.01 47:0.03 59:0.05 65:0.11 72:0.05 73:0.03 74:0.07 79:0.06 87:0.02 91:0.02 98:0.01 )
    (0.25,0.0)	Physics	( 65:0.25 99:0.54 )	(  )
    (0.21,0.0)	Biology	( 65:0.21 91:0.3 )	(  )
    (0.08,0.11)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    (0.18,0.0)	Technology	( 17:0.35 26:0.24 65:0.18 )	(  )
    (0.11,0.05)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    (0.15,0.0)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )	(  )
    (0.13,0.0)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )	(  )
    (0.12,0.0)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )	(  )
    (0.08,0.02)	Business	( 17:0.38 28:0.11 31:0.12 )	(  1:0.01 17:0.21 23:0.01 26:0.06 27:0.04 28:0.16 30:0.01 31:0.05 42:0.02 47:0.03 59:0.03 65:0.02 73:0.04 74:0.03 87:0.01 99:0.01 )
    
    Keywords
    philosoph:98.0 philosophi:68.0 theori:55.0 book:49.0 scienc:48.0 psycholog:41.0 histori:29.0 social:28.0 econom:25.0 theorist:25.0 logic:24.0 literatur:24.0 studi:21.0 religion:21.0 ethic:21.0
    
    ============Cluster 66============
    20 best categories
    (0.89,0.0)	Stolpersteine	( 66:0.89 )	(  )
    (0.78,0.0)	Action_T4_personnel	( 66:0.78 )	(  )
    (0.77,0.0)	Demographics_of_Yugoslavia	( 66:0.77 )	(  )
    (0.66,0.1)	Montenegrin_society	( 66:0.66 )	(  5:0.05 27:0.01 29:0.02 33:0.01 47:0.02 48:0.01 59:0.05 66:0.1 74:0.01 79:0.07 98:0.02 )
    (0.76,0.0)	Slovak_poets	( 36:0.12 66:0.76 )	(  )
    (0.75,0.0)	Executed_students	( 66:0.75 )	(  )
    (0.75,0.0)	Reichsbanner_Schwarz-Rot-Gold_members	( 20:0.1 66:0.75 87:0.12 )	(  )
    (0.71,0.0)	Moldovan_writers	( 66:0.71 )	(  )
    (0.71,0.0)	Kyffh%C3%A4userverband_members	( 66:0.71 )	(  )
    (0.68,0.0)	Health_ministers_of_Germany	( 66:0.68 87:0.17 )	(  )
    (0.28,0.39)	History_of_the_Hungarians	( 59:0.25 66:0.28 79:0.1 )	(  5:0.03 29:0.21 53:0.07 59:0.1 66:0.39 79:0.15 87:0.02 )
    (0.66,0.0)	Sobibor_extermination_camp	( 59:0.22 66:0.66 )	(  )
    (0.65,0.0)	Translators_to_German	( 36:0.22 66:0.65 )	(  )
    (0.65,0.0)	Moldovan_media	( 30:0.25 66:0.65 )	(  )
    (0.64,0.0)	Ingeborg_Bachmann_Prize_winners	( 36:0.18 66:0.64 )	(  )
    (0.64,0.0)	Polish_activists	( 20:0.12 66:0.64 )	(  )
    (0.64,0.0)	Members_of_the_Academy_of_Sciences_and_Arts_of_Bosnia_and_Herzegovina	( 20:0.12 66:0.64 )	(  )
    (0.64,0.0)	National_Committee_for_a_Free_Germany_members	( 13:0.29 66:0.64 )	(  )
    (0.63,0.0)	Flossenb%C3%BCrg_concentration_camp	( 13:0.16 59:0.14 66:0.63 )	(  )
    (0.62,0.0)	Slovak_writers	( 36:0.14 66:0.62 )	(  )
    
    Best topcats
    
    Keywords
    peopl:25.0 romanian:22.0 writer:21.0 histori:21.0 polish:17.0 german:16.0 militari:15.0 poet:15.0 camp:13.0 serbian:13.0 member:13.0 germani:12.0 concentr:11.0 historian:11.0 croatian:10.0
    
    ============Cluster 67============
    20 best categories
    (0.86,0.99)	Penske	( 67:0.86 )	(  67:0.99 )
    (0.53,0.78)	Auto_racing_trophies_and_awards	( 6:0.25 67:0.53 )	(  23:0.03 27:0.01 39:0.01 46:0.08 67:0.78 82:0.03 84:0.01 )
    (0.99,0.0)	NASCAR_controversies	( 67:0.99 )	(  )
    (0.99,0.0)	Lists_of_auto_racing_people	( 67:0.99 )	(  )
    (0.99,0.0)	Penske_Racing	( 67:0.99 )	(  )
    (0.98,0.0)	Defunct_NASCAR_teams	( 67:0.98 )	(  )
    (0.96,0.0)	NASCAR_trophies_and_awards	( 67:0.96 )	(  )
    (0.94,0.0)	NASCAR_terminology	( 67:0.94 )	(  )
    (0.55,0.39)	Auto_racing_by_type	( 39:0.12 67:0.55 )	(  0:0.01 1:0.02 3:0.01 6:0.05 10:0.01 27:0.03 39:0.12 46:0.01 50:0.01 67:0.39 73:0.01 74:0.03 78:0.02 84:0.02 99:0.01 )
    (0.93,0.0)	Formula_One_related_lists	( 67:0.93 )	(  )
    (0.93,0.0)	Doping_cases_in_auto_racing	( 67:0.93 )	(  )
    (0.92,0.0)	McLaren_Autosport_BRDC_Award_nominees	( 67:0.92 )	(  )
    (0.87,0.0)	Defunct_auto_racing_series	( 67:0.87 )	(  )
    (0.85,0.0)	Formula_One_scandals	( 67:0.85 )	(  )
    (0.85,0.0)	Formula_Two_constructors	( 67:0.85 )	(  )
    (0.85,0.0)	Formula_racing_series	( 67:0.85 )	(  )
    (0.84,0.0)	Sport_deaths_in_Germany	( 67:0.84 )	(  )
    (0.83,0.0)	Open_wheel_racing_cars	( 67:0.83 )	(  )
    (0.83,0.0)	BRDC_Gold_Star_winners	( 67:0.83 )	(  )
    (0.82,0.0)	Bathurst_1000_winners	( 67:0.82 )	(  )
    
    Best topcats
    
    Keywords
    race:37.0 sport:20.0 auto:13.0 car:12.0 motorsport:10.0 death:9.0 ralli:8.0 peopl:7.0 formula:7.0 seri:7.0 nascar:5.0 unit:4.0 trophi:3.0 terminolog:3.0 motor:3.0
    
    ============Cluster 68============
    20 best categories
    (0.88,0.0)	Calor_Village_of_the_Year	( 68:0.88 )	(  )
    (0.88,0.0)	Sites_of_Special_Scientific_Interest_in_Scotland	( 68:0.88 )	(  )
    (0.84,0.0)	Eco-towns	( 68:0.84 )	(  )
    (0.81,0.0)	City_farms_in_the_United_Kingdom	( 68:0.81 )	(  )
    (0.78,0.0)	Cornish_capitals	( 9:0.1 68:0.78 )	(  )
    (0.75,0.0)	Visitor_attractions_in_Bolton	( 23:0.14 68:0.75 )	(  )
    (0.74,0.0)	Non-Christian_religious_placenames_in_Britain	( 68:0.74 )	(  )
    (0.73,0.0)	Silurian_volcanism	( 48:0.24 68:0.73 )	(  )
    (0.66,0.0)	Industrial_parks_in_the_United_Kingdom	( 28:0.15 68:0.66 69:0.11 )	(  )
    (0.66,0.0)	Commotes	( 33:0.23 68:0.66 )	(  )
    (0.63,0.0)	Lists_of_SSSIs_by_Area_of_Search	( 48:0.16 68:0.63 )	(  )
    (0.63,0.0)	Ancient_dykes	( 48:0.16 68:0.63 )	(  )
    (0.61,0.0)	Holy_wells	( 68:0.61 72:0.1 )	(  )
    (0.61,0.0)	Types_of_subdivision_in_the_United_Kingdom	( 68:0.61 87:0.16 )	(  )
    (0.6,0.0)	Landmarks_in_Wales	( 48:0.12 68:0.6 )	(  )
    (0.59,0.0)	Model_villages	( 23:0.18 68:0.59 )	(  )
    (0.57,0.0)	Smock_mills	( 23:0.24 68:0.57 )	(  )
    (0.56,0.0)	Post_mills	( 23:0.29 68:0.56 )	(  )
    (0.55,0.0)	Peel_Group_assets	( 40:0.21 68:0.55 94:0.13 )	(  )
    (0.55,0.0)	Cantrefs	( 33:0.29 68:0.55 )	(  )
    
    Best topcats
    
    Keywords
    unit:13.0 kingdom:13.0 attract:10.0 visitor:10.0 scotland:7.0 establish:4.0 volcan:4.0 area:4.0 mill:4.0 build:4.0 former:3.0 villag:3.0 park:3.0 museum:3.0 special:3.0
    
    ============Cluster 69============
    20 best categories
    (0.72,0.85)	Boeing_mergers_and_acquisitions	( 28:0.18 69:0.72 )	(  28:0.09 59:0.02 61:0.02 69:0.85 )
    (0.57,0.77)	Rocket_launch_sites	( 69:0.57 99:0.14 )	(  34:0.02 37:0.01 48:0.01 69:0.77 99:0.15 )
    (0.8,0.4)	Cancelled_aircraft_projects	( 39:0.13 69:0.8 )	(  39:0.03 40:0.01 69:0.4 74:0.01 )
    (0.61,0.4)	Commercial_spaceflight	( 28:0.25 69:0.61 )	(  17:0.04 28:0.11 39:0.01 69:0.4 74:0.03 78:0.01 99:0.13 )
    (0.95,0.0)	Abandoned_military_aircraft_projects_of_Germany	( 69:0.95 )	(  )
    (0.95,0.0)	Abandoned_military_aircraft_projects_of_the_Soviet_Union	( 69:0.95 )	(  )
    (0.89,0.0)	Abandoned_military_aircraft_projects_of_the_United_Kingdom	( 69:0.89 )	(  )
    (0.44,0.43)	Aviation_awards	( 27:0.14 69:0.44 73:0.12 )	(  13:0.04 23:0.03 27:0.05 28:0.02 34:0.02 38:0.02 41:0.02 45:0.02 46:0.03 59:0.02 66:0.01 67:0.02 69:0.43 70:0.01 73:0.02 82:0.14 )
    (0.86,0.0)	Iraqi_Air_Force	( 69:0.86 )	(  )
    (0.86,0.0)	McDonnell_Douglas_mergers_and_acquisitions	( 69:0.86 )	(  )
    (0.85,0.0)	NATO_reporting_names	( 69:0.85 )	(  )
    (0.84,0.0)	North_American_Aviation	( 69:0.84 )	(  )
    (0.83,0.0)	Vandenberg_Air_Force_Base	( 69:0.83 )	(  )
    (0.83,0.0)	Aircraft_radars	( 69:0.83 )	(  )
    (0.83,0.0)	Reconnaissance	( 69:0.83 99:0.14 )	(  )
    (0.83,0.0)	Airlifts	( 69:0.83 )	(  )
    (0.83,0.0)	Ejection_seats	( 69:0.83 )	(  )
    (0.82,0.0)	Peruvian_Air_Force	( 69:0.82 81:0.11 )	(  )
    (0.48,0.34)	Flight_training	( 26:0.12 69:0.48 )	(  0:0.04 1:0.03 10:0.2 13:0.01 27:0.03 39:0.02 40:0.02 42:0.02 59:0.03 61:0.01 69:0.34 73:0.1 74:0.06 82:0.05 )
    (0.82,0.0)	Abandoned_military_aircraft_projects_of_the_United_States	( 69:0.82 )	(  )
    
    Best topcats
    (0.06,0.06)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )	(  13:0.16 17:0.01 20:0.02 22:0.01 23:0.02 27:0.02 31:0.11 45:0.01 47:0.04 50:0.02 59:0.11 65:0.01 69:0.06 73:0.01 74:0.04 76:0.01 89:0.02 )
    
    Keywords
    militari:59.0 air:59.0 forc:57.0 space:32.0 unit:19.0 aviat:19.0 aircraft:16.0 oper:13.0 weapon:13.0 state:12.0 program:11.0 compani:11.0 royal:10.0 project:9.0 defenc:9.0
    
    ============Cluster 70============
    20 best categories
    (0.42,0.0)	Silent_film_directors	( 27:0.23 57:0.21 70:0.42 )	(  )
    
    Best topcats
    
    Keywords
    film:1.0 silent:1.0 director:1.0
    
    ============Cluster 71============
    20 best categories
    (0.15,0.83)	Zoological_nomenclature	( 21:0.44 71:0.15 74:0.22 )	(  7:0.02 21:0.03 69:0.01 71:0.83 72:0.06 74:0.02 99:0.01 )
    (0.91,0.0)	Chilean_scientists	( 71:0.91 )	(  )
    (0.9,0.0)	Molluscs	( 71:0.9 )	(  )
    (0.86,0.0)	South_African_taxonomists	( 71:0.86 )	(  )
    (0.85,0.0)	Malacologists	( 71:0.85 )	(  )
    (0.83,0.0)	Animal_taxonomy	( 71:0.83 )	(  )
    (0.78,0.0)	Available_gastropod_names	( 21:0.15 71:0.78 )	(  )
    (0.7,0.0)	Cuban_scientists	( 71:0.7 81:0.14 )	(  )
    (0.68,0.0)	ASA_Filmudlejning_films	( 57:0.23 71:0.68 )	(  )
    (0.67,0.0)	Statistical_data_sets	( 71:0.67 )	(  )
    (0.65,0.0)	Phyla	( 21:0.14 71:0.65 74:0.15 )	(  )
    (0.02,0.59)	Biodiversity_databases	( 17:0.15 21:0.22 26:0.21 30:0.22 )	(  17:0.06 21:0.1 23:0.03 26:0.07 31:0.05 37:0.01 53:0.02 65:0.04 71:0.59 )
    (0.59,0.0)	Fisheries_databases	( 71:0.59 )	(  )
    (0.56,0.0)	Venomous_animals	( 7:0.1 21:0.11 71:0.56 74:0.11 )	(  )
    (0.54,0.0)	Cave_fish	( 21:0.28 71:0.54 )	(  )
    (0.47,0.0)	Botanists_active_in_Central_America	( 21:0.32 71:0.47 )	(  )
    (0.45,0.0)	Biological_systems	( 65:0.29 71:0.45 )	(  17:0.03 21:0.03 74:0.11 91:0.47 99:0.04 )
    (0.4,0.0)	Botanists_active_in_Europe	( 21:0.29 71:0.4 )	(  )
    (0.4,0.0)	Taxon_authorities	( 8:0.16 71:0.4 89:0.2 )	(  )
    (0.39,0.0)	Botanists_active_in_South_America	( 21:0.33 71:0.39 89:0.14 )	(  )
    
    Best topcats
    
    Keywords
    botanist:6.0 activ:5.0 america:2.0 author:2.0 databa:2.0 south:2.0 anim:2.0 scientist:2.0 fellow:1.0 central:1.0 biodiv:1.0 cave:1.0 film:1.0 name:1.0 malacologist:1.0
    
    ============Cluster 72============
    20 best categories
    (0.94,0.97)	Old_Norse_poetry	( 72:0.94 )	(  45:0.01 72:0.97 )
    (0.93,0.72)	Deities_by_gender	( 72:0.93 )	(  5:0.04 59:0.02 60:0.02 65:0.09 72:0.72 73:0.03 74:0.02 98:0.02 )
    (0.84,0.74)	Nature_goddesses	( 72:0.84 )	(  23:0.01 27:0.01 47:0.03 59:0.02 64:0.11 72:0.74 74:0.02 91:0.03 )
    (0.82,0.7)	Ancient_Semitic_religions	( 51:0.16 72:0.82 )	(  5:0.06 22:0.01 36:0.01 37:0.01 51:0.03 64:0.04 65:0.02 72:0.7 74:0.03 78:0.04 )
    (0.83,0.67)	Health_gods	( 72:0.83 )	(  13:0.02 23:0.05 27:0.02 59:0.03 64:0.18 72:0.67 91:0.02 )
    (0.9,0.6)	Old_English_poetry	( 72:0.9 )	(  5:0.2 9:0.01 33:0.09 36:0.02 68:0.01 72:0.6 79:0.04 )
    (0.8,0.68)	Nature_gods	( 72:0.8 )	(  27:0.05 60:0.18 64:0.03 65:0.01 72:0.68 74:0.01 )
    (0.76,0.66)	African_traditional_religions	( 22:0.16 72:0.76 )	(  5:0.02 22:0.09 27:0.03 54:0.02 59:0.02 63:0.01 72:0.66 74:0.04 79:0.02 81:0.01 )
    (0.71,0.7)	Etruscan_religion	( 64:0.26 72:0.71 )	(  64:0.28 72:0.7 )
    (0.79,0.54)	Literary_archetypes	( 65:0.14 72:0.79 )	(  9:0.01 23:0.02 27:0.08 36:0.07 54:0.03 59:0.03 60:0.02 72:0.54 74:0.05 76:0.01 78:0.05 88:0.02 )
    (0.95,0.29)	Icelandic_literature	( 72:0.95 )	(  18:0.01 27:0.02 36:0.03 37:0.01 45:0.02 72:0.29 89:0.01 )
    (0.77,0.44)	Iliad	( 72:0.77 )	(  5:0.16 13:0.01 29:0.01 37:0.01 47:0.03 48:0.01 59:0.11 64:0.17 72:0.44 )
    (0.56,0.61)	Coptic_literature	( 5:0.38 72:0.56 )	(  5:0.33 64:0.03 72:0.61 )
    (0.89,0.18)	Mythology-related_lists	( 72:0.89 )	(  23:0.01 60:0.06 65:0.01 72:0.18 74:0.02 98:0.01 )
    (0.73,0.32)	Proverbs	( 72:0.73 )	(  5:0.01 9:0.03 27:0.11 51:0.03 72:0.32 88:0.17 )
    (0.61,0.41)	Animals_in_religion	( 60:0.13 72:0.61 )	(  5:0.01 7:0.02 14:0.01 46:0.01 60:0.01 64:0.02 72:0.41 78:0.04 )
    (0.23,0.79)	Humorous_poems	( 27:0.12 36:0.44 72:0.23 78:0.1 )	(  27:0.07 36:0.12 72:0.79 )
    (0.52,0.48)	Mythology	( 65:0.17 72:0.52 74:0.13 )	(  27:0.01 36:0.03 47:0.01 54:0.01 59:0.03 64:0.02 65:0.04 72:0.48 74:0.03 78:0.03 )
    (0.98,0.0)	Eddic_poetry	( 72:0.98 )	(  )
    (0.97,0.0)	Skaldic_poetry	( 72:0.97 )	(  )
    
    Best topcats
    (0.34,0.16)	Religion	( 65:0.48 72:0.34 )	(  5:0.07 30:0.01 31:0.02 47:0.04 51:0.02 59:0.06 60:0.05 65:0.16 72:0.16 73:0.03 74:0.03 )
    (0.22,0.0)	Nature	( 17:0.16 48:0.2 72:0.22 )	(  )
    (0.09,0.06)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    (0.12,0.0)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )	(  )
    
    Keywords
    literatur:54.0 mytholog:47.0 religion:40.0 centuri:39.0 ancient:38.0 text:35.0 greek:30.0 christian:29.0 jewish:23.0 book:23.0 poet:21.0 mediev:21.0 poem:21.0 charact:19.0 poetri:18.0
    
    ============Cluster 73============
    20 best categories
    (0.73,0.81)	ETH_Institutes	( 73:0.73 )	(  26:0.01 28:0.01 29:0.03 31:0.03 66:0.05 73:0.81 89:0.04 )
    (0.86,0.64)	Earth_sciences_awards	( 73:0.86 )	(  2:0.05 37:0.04 38:0.16 45:0.08 48:0.02 73:0.64 )
    (0.77,0.66)	Optometry_schools	( 42:0.12 73:0.77 )	(  40:0.02 42:0.14 53:0.02 68:0.13 73:0.66 )
    (0.59,0.61)	Association_of_Independent_Technological_Universities	( 73:0.59 )	(  1:0.05 23:0.06 27:0.03 31:0.02 42:0.02 58:0.03 73:0.61 86:0.13 89:0.01 )
    (0.41,0.71)	Management_education	( 17:0.14 28:0.1 31:0.12 42:0.12 73:0.41 )	(  28:0.16 42:0.08 73:0.71 89:0.01 )
    (0.53,0.57)	Physics_institutes	( 73:0.53 99:0.3 )	(  6:0.01 23:0.02 38:0.11 73:0.57 95:0.02 99:0.24 )
    (0.73,0.3)	Mathematics_organizations	( 31:0.2 73:0.73 )	(  17:0.01 26:0.01 30:0.02 31:0.1 38:0.01 45:0.01 53:0.01 73:0.3 87:0.01 99:0.05 )
    (0.52,0.5)	Genetics_organizations	( 31:0.14 73:0.52 91:0.24 )	(  26:0.03 28:0.04 31:0.03 34:0.02 65:0.02 73:0.5 82:0.01 86:0.02 91:0.32 )
    (0.67,0.35)	Social_sciences_organizations	( 31:0.24 73:0.67 )	(  12:0.01 17:0.01 23:0.02 30:0.05 31:0.11 37:0.03 38:0.01 65:0.09 68:0.02 73:0.35 74:0.02 79:0.03 )
    (0.57,0.43)	Academic_organizations	( 31:0.13 65:0.15 73:0.57 )	(  0:0.03 1:0.01 23:0.01 26:0.01 30:0.04 31:0.04 47:0.01 65:0.06 70:0.02 73:0.43 79:0.02 82:0.02 86:0.02 )
    (0.7,0.29)	Engineering_education	( 17:0.14 73:0.7 )	(  17:0.01 38:0.05 42:0.01 59:0.01 66:0.02 68:0.01 73:0.29 82:0.04 99:0.03 )
    (0.98,0.0)	Fraternal_and_service_organizations_in_Chicago,_Illinois	( 73:0.98 )	(  )
    (0.97,0.0)	Engineering_honor_societies	( 73:0.97 )	(  )
    (0.47,0.5)	Linguistics_organizations	( 65:0.18 73:0.47 79:0.19 )	(  30:0.11 31:0.09 65:0.05 73:0.5 79:0.22 87:0.03 )
    (0.76,0.2)	Engineering_awards	( 73:0.76 )	(  26:0.03 28:0.01 73:0.2 82:0.02 99:0.02 )
    (0.22,0.72)	Public_health_education	( 17:0.11 31:0.27 73:0.22 91:0.14 )	(  0:0.18 1:0.03 42:0.04 73:0.72 )
    (0.58,0.35)	Biology_societies	( 73:0.58 )	(  21:0.11 23:0.01 30:0.03 31:0.05 38:0.04 65:0.01 68:0.01 71:0.04 73:0.35 95:0.01 )
    (0.93,0.0)	International_academies	( 73:0.93 )	(  )
    (0.64,0.29)	Science_education	( 73:0.64 )	(  12:0.02 17:0.03 23:0.05 26:0.03 27:0.04 30:0.03 31:0.01 42:0.09 60:0.02 65:0.05 68:0.02 73:0.29 77:0.04 78:0.02 82:0.01 99:0.04 )
    (0.48,0.44)	Medical_academics	( 73:0.48 82:0.13 95:0.13 )	(  30:0.04 38:0.01 66:0.01 73:0.44 82:0.16 86:0.02 89:0.07 91:0.18 )
    
    Best topcats
    (0.19,0.14)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )	(  17:0.06 21:0.03 37:0.02 47:0.01 48:0.02 65:0.1 73:0.14 74:0.04 79:0.01 91:0.09 99:0.08 )
    (0.2,0.08)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )	(  13:0.01 17:0.08 23:0.01 27:0.01 30:0.03 31:0.03 47:0.05 53:0.03 59:0.02 65:0.19 72:0.01 73:0.08 74:0.03 79:0.04 82:0.01 89:0.01 91:0.02 )
    (0.14,0.07)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    
    Keywords
    educ:90.0 institut:83.0 scienc:71.0 organ:61.0 school:61.0 research:59.0 univ:48.0 societi:40.0 technolog:39.0 award:37.0 unit:34.0 colleg:29.0 associ:25.0 state:25.0 engin:24.0
    
    ============Cluster 74============
    20 best categories
    (0.65,0.55)	Fasteners	( 39:0.11 74:0.65 )	(  11:0.01 14:0.02 26:0.02 39:0.17 74:0.55 94:0.01 99:0.02 )
    (0.72,0.38)	Fibers	( 14:0.17 74:0.72 )	(  7:0.02 14:0.2 17:0.05 21:0.04 23:0.01 28:0.02 39:0.01 48:0.03 56:0.02 59:0.03 74:0.38 91:0.11 )
    (0.62,0.47)	Animal_equipment	( 46:0.1 74:0.62 )	(  7:0.01 14:0.02 17:0.02 21:0.07 23:0.01 26:0.02 46:0.1 54:0.02 57:0.01 74:0.47 )
    (0.42,0.66)	Exercise_equipment	( 74:0.42 )	(  3:0.03 19:0.03 21:0.02 28:0.02 30:0.01 39:0.08 45:0.05 61:0.02 74:0.66 91:0.03 )
    (0.57,0.45)	History_of_fashion	( 74:0.57 )	(  13:0.02 23:0.05 27:0.06 28:0.08 32:0.04 47:0.01 49:0.01 57:0.02 62:0.01 63:0.02 74:0.45 78:0.01 89:0.02 )
    (0.71,0.29)	Bedding	( 14:0.12 28:0.11 74:0.71 )	(  0:0.03 23:0.13 37:0.01 46:0.03 48:0.01 73:0.03 74:0.29 )
    (0.96,0.0)	Parts_of_clothing	( 74:0.96 )	(  )
    (0.49,0.44)	Card_game_terminology	( 10:0.27 50:0.1 74:0.49 )	(  6:0.01 10:0.14 17:0.03 26:0.01 32:0.05 46:0.06 47:0.08 50:0.06 74:0.44 77:0.04 80:0.02 99:0.01 )
    (0.92,0.0)	Notions	( 74:0.92 )	(  )
    (0.56,0.36)	Antipredator_adaptations	( 21:0.26 74:0.56 )	(  4:0.03 7:0.01 21:0.17 65:0.03 74:0.36 91:0.38 )
    (0.9,0.0)	Footwear_accessories	( 74:0.9 )	(  )
    (0.41,0.49)	Cutting_tools	( 39:0.49 74:0.41 )	(  17:0.02 23:0.01 26:0.05 28:0.02 39:0.18 54:0.02 74:0.49 99:0.03 )
    (0.9,0.0)	Clothing_by_function	( 74:0.9 )	(  )
    (0.5,0.39)	Floors	( 23:0.28 74:0.5 )	(  14:0.03 17:0.09 23:0.2 27:0.04 28:0.01 48:0.03 74:0.39 94:0.04 99:0.08 )
    (0.89,0.0)	Necklines	( 74:0.89 )	(  )
    (0.89,0.0)	Fabrics	( 74:0.89 )	(  )
    (0.87,0.0)	Textile_closures	( 74:0.87 )	(  )
    (0.87,0.0)	Belts	( 74:0.87 )	(  )
    (0.86,0.0)	Lace	( 74:0.86 )	(  )
    (0.85,0.0)	Textile_patterns	( 74:0.85 )	(  )
    
    Best topcats
    (0.17,0.06)	Automobiles	( 17:0.13 39:0.39 74:0.17 )	(  6:0.01 17:0.04 23:0.01 27:0.03 28:0.03 31:0.02 39:0.25 47:0.02 67:0.06 74:0.06 77:0.01 94:0.02 )
    (0.19,0.0)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )	(  )
    (0.18,0.0)	Chronology	( 64:0.61 74:0.18 )	(  )
    (0.17,0.0)	Architecture	( 17:0.28 23:0.33 74:0.17 )	(  )
    (0.13,0.04)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )	(  13:0.16 17:0.01 20:0.02 22:0.01 23:0.02 27:0.02 31:0.11 45:0.01 47:0.04 50:0.02 59:0.11 65:0.01 69:0.06 73:0.01 74:0.04 76:0.01 89:0.02 )
    (0.15,0.0)	Science	( 65:0.68 74:0.15 )	(  )
    (0.09,0.03)	Film	( 27:0.44 57:0.17 )	(  12:0.02 17:0.01 23:0.02 26:0.02 27:0.32 28:0.04 30:0.04 31:0.01 36:0.01 47:0.02 57:0.07 62:0.01 70:0.01 74:0.03 77:0.03 78:0.02 )
    (0.02,0.1)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    (0.08,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    
    Keywords
    cloth:50.0 equip:38.0 music:25.0 tool:23.0 art:22.0 fashion:20.0 materi:19.0 histori:18.0 game:17.0 terminolog:15.0 anim:15.0 miner:14.0 rock:13.0 instrument:12.0 weapon:12.0
    
    ============Cluster 75============
    20 best categories
    (0.96,0.0)	Mixed_martial_arts_in_the_United_Kingdom	( 75:0.96 )	(  )
    (0.93,0.0)	Sports_in_California	( 75:0.93 )	(  )
    (0.93,0.0)	Scheduled_mixed_martial_arts_events	( 75:0.93 )	(  )
    (0.91,0.0)	Mixed_martial_arts_in_Japan	( 75:0.91 )	(  )
    (0.91,0.0)	Mixed_martial_arts_events	( 75:0.91 )	(  )
    (0.9,0.0)	Sports_in_Hawaii	( 75:0.9 )	(  )
    (0.89,0.0)	Mixed_martial_arts_in_the_United_States	( 75:0.89 )	(  )
    (0.85,0.0)	Mixed_martial_arts_in_Brazil	( 75:0.85 )	(  )
    (0.8,0.0)	Cannabis_in_Canada	( 75:0.8 87:0.15 )	(  )
    (0.76,0.0)	Sports_in_Mississippi	( 3:0.16 75:0.76 )	(  )
    (0.74,0.0)	Kickboxing_in_the_United_States	( 6:0.11 75:0.74 )	(  )
    (0.7,0.0)	History_of_boxing	( 3:0.1 75:0.7 )	(  )
    (0.2,0.47)	Boxing_terminology	( 3:0.27 74:0.25 75:0.2 )	(  1:0.03 3:0.15 44:0.01 45:0.06 50:0.08 59:0.04 74:0.03 75:0.47 80:0.03 81:0.02 82:0.03 )
    (0.32,0.34)	Boxing_awards	( 3:0.24 27:0.11 75:0.32 )	(  0:0.02 1:0.08 3:0.08 16:0.04 23:0.01 27:0.01 30:0.02 40:0.03 43:0.01 45:0.04 46:0.18 75:0.34 81:0.01 82:0.07 87:0.01 93:0.01 )
    (0.64,0.0)	Mixed_martial_arts_organizations	( 75:0.64 )	(  )
    (0.63,0.0)	Kickboxing_in_Japan	( 75:0.63 )	(  )
    (0.62,0.0)	Kickboxing_in_South_Korea	( 75:0.62 80:0.18 )	(  )
    (0.61,0.0)	Sports_in_New_Jersey	( 46:0.21 75:0.61 )	(  )
    (0.6,0.0)	Kickboxing_in_the_Netherlands	( 50:0.27 75:0.6 )	(  )
    (0.59,0.0)	Sports_in_Connecticut	( 42:0.11 75:0.59 )	(  )
    
    Best topcats
    
    Keywords
    box:12.0 art:12.0 martial:12.0 sport:11.0 mix:10.0 unit:10.0 kickbox:8.0 venu:7.0 state:6.0 music:5.0 organ:4.0 event:3.0 japan:2.0 peopl:2.0 kingdom:2.0
    
    ============Cluster 76============
    20 best categories
    (0.83,0.23)	Goethe%27s_Faust	( 27:0.12 76:0.83 )	(  27:0.2 54:0.11 72:0.41 76:0.23 )
    (0.99,0.0)	Clavichordists	( 76:0.99 )	(  )
    (0.99,0.0)	Fiction_set_in_Roman_Gaul	( 76:0.99 )	(  )
    (0.97,0.0)	Claviorganum_players	( 76:0.97 )	(  )
    (0.97,0.0)	Twelve_tone_compositions	( 76:0.97 )	(  )
    (0.96,0.0)	Fortepiano_players	( 76:0.96 )	(  )
    (0.96,0.0)	Compositions_by_Hector_Berlioz	( 76:0.96 )	(  )
    (0.43,0.53)	Music_societies	( 27:0.12 73:0.28 76:0.43 )	(  9:0.19 76:0.53 81:0.01 89:0.24 )
    (0.96,0.0)	Th%C3%A9%C3%A2tre_Lyrique_world_premieres	( 76:0.96 )	(  )
    (0.96,0.0)	Music_in_Munich	( 76:0.96 )	(  )
    (0.96,0.0)	Libretti_by_Eug%C3%A8ne_Scribe	( 76:0.96 )	(  )
    (0.96,0.0)	Operas_based_on_the_Bible	( 76:0.96 )	(  )
    (0.95,0.0)	Berlin_State_Opera_world_premieres	( 76:0.95 )	(  )
    (0.94,0.0)	Royal_Concertgebouw_Orchestra_chief_conductors	( 76:0.94 )	(  )
    (0.94,0.0)	Ballets_by_Charles_Nuitter	( 76:0.94 )	(  )
    (0.94,0.0)	Burgtheater_world_premieres	( 76:0.94 )	(  )
    (0.94,0.0)	La_Fenice_world_premieres	( 76:0.94 )	(  )
    (0.93,0.0)	Music_in_Cologne	( 76:0.93 )	(  )
    (0.92,0.0)	Teatro_San_Carlo_world_premieres	( 76:0.92 )	(  )
    (0.92,0.0)	Musical_compositions_completed_by_others	( 76:0.92 )	(  )
    
    Best topcats
    
    Keywords
    music:87.0 opera:39.0 musician:23.0 classic:18.0 premier:14.0 compo:14.0 world:14.0 composit:11.0 centuri:11.0 languag:10.0 ballet:10.0 base:9.0 fiction:9.0 conductor:7.0 cultur:7.0
    
    ============Cluster 77============
    20 best categories
    (0.63,0.76)	English-language_television_series	( 77:0.63 )	(  27:0.16 77:0.76 82:0.06 )
    (0.77,0.6)	Forensic_science_in_popular_culture	( 27:0.21 77:0.77 )	(  27:0.14 30:0.05 77:0.6 78:0.09 91:0.04 99:0.02 )
    (0.97,0.0)	Style_Network_shows	( 77:0.97 )	(  )
    (0.88,0.0)	The_Dead_Zone_%28TV_series%29	( 77:0.88 )	(  )
    (0.86,0.0)	Television_series_by_Media_Rights_Capital	( 27:0.11 77:0.86 )	(  )
    (0.85,0.0)	Television_series_by_Alliance_Atlantis	( 77:0.85 )	(  )
    (0.84,0.0)	Television_series_by_Stephen_J._Cannell_Productions	( 77:0.84 )	(  )
    (0.83,0.0)	Baywatch	( 27:0.11 77:0.83 )	(  )
    (0.83,0.0)	Monk	( 27:0.14 77:0.83 )	(  )
    (0.83,0.0)	NCIS_%28TV_series%29	( 27:0.13 77:0.83 )	(  )
    (0.82,0.0)	Television_series_by_Spelling_Television	( 77:0.82 )	(  )
    (0.82,0.0)	Sonny_with_a_Chance	( 77:0.82 )	(  )
    (0.82,0.0)	Gambling_television_programs	( 27:0.16 77:0.82 )	(  )
    (0.81,0.0)	Saved_by_the_Bell	( 27:0.11 77:0.81 )	(  )
    (0.81,0.0)	Television_series_by_Four_Star_Productions	( 77:0.81 )	(  )
    (0.81,0.0)	Oxygen_network_shows	( 77:0.81 )	(  )
    (0.81,0.0)	NBC_Mystery_Movie	( 27:0.17 77:0.81 )	(  )
    (0.81,0.0)	Legal_television_series	( 77:0.81 )	(  )
    (0.8,0.0)	Water_transport_in_fiction	( 27:0.16 77:0.8 )	(  )
    (0.8,0.0)	Teen_sitcoms	( 77:0.8 )	(  )
    
    Best topcats
    
    Keywords
    televi:154.0 seri:152.0 show:47.0 fiction:28.0 episod:26.0 program:21.0 network:17.0 product:17.0 channel:13.0 famili:8.0 film:7.0 entertain:7.0 franchi:7.0 life:7.0 programm:6.0
    
    ============Cluster 78============
    20 best categories
    (0.96,0.0)	Power_Rangers_films	( 78:0.96 )	(  )
    (0.94,0.0)	TaleSpin	( 78:0.94 )	(  )
    (0.93,0.0)	Darkwing_Duck	( 78:0.93 )	(  )
    (0.93,0.0)	Screenplays_by_Brian_Hayles	( 78:0.93 )	(  )
    (0.93,0.0)	Star_Trek:_The_Animated_Series	( 78:0.93 )	(  )
    (0.91,0.0)	Disney_franchises	( 78:0.91 )	(  )
    (0.9,0.0)	Star_Trek_lists	( 78:0.9 )	(  )
    (0.89,0.0)	Crossover_drama_television_series	( 78:0.89 )	(  )
    (0.74,0.14)	Earth_in_fiction	( 54:0.11 78:0.74 )	(  10:0.01 27:0.02 36:0.11 54:0.03 57:0.04 59:0.04 69:0.02 72:0.04 74:0.04 78:0.14 88:0.01 92:0.03 99:0.02 )
    (0.88,0.0)	Woody_Woodpecker	( 78:0.88 )	(  )
    (0.86,0.0)	Films_directed_by_William_Shatner	( 78:0.86 )	(  )
    (0.86,0.0)	Care_Bears	( 78:0.86 )	(  )
    (0.86,0.0)	Daleks	( 78:0.86 )	(  )
    (0.84,0.0)	Scooby-Doo_films	( 78:0.84 )	(  )
    (0.84,0.0)	Fictional_cricketers	( 78:0.84 )	(  )
    (0.84,0.0)	Felix_the_Cat	( 78:0.84 )	(  )
    (0.41,0.42)	Jim_Henson_Company	( 27:0.34 78:0.41 82:0.13 )	(  12:0.03 27:0.13 28:0.01 57:0.04 62:0.02 77:0.09 78:0.42 )
    (0.83,0.0)	The_Jetsons_films	( 78:0.83 )	(  )
    (0.83,0.0)	28th_century	( 10:0.11 78:0.83 )	(  )
    (0.82,0.0)	1950s_in_fiction	( 78:0.82 )	(  )
    
    Best topcats
    
    Keywords
    fiction:139.0 film:113.0 seri:64.0 charact:39.0 televi:36.0 star:30.0 anim:28.0 novel:23.0 game:20.0 book:18.0 trek:17.0 episod:17.0 war:16.0 screenplai:16.0 doctor:14.0
    
    ============Cluster 79============
    20 best categories
    (0.71,0.66)	Vowel_harmony_languages	( 79:0.71 )	(  20:0.01 27:0.04 59:0.01 60:0.05 74:0.02 79:0.66 97:0.07 98:0.09 )
    (0.92,0.25)	Linguistics_publications	( 79:0.92 )	(  30:0.28 36:0.01 65:0.32 72:0.05 73:0.05 79:0.25 )
    (0.73,0.43)	Languages	( 79:0.73 )	(  26:0.01 27:0.01 47:0.01 51:0.01 59:0.01 60:0.01 64:0.02 65:0.01 72:0.03 74:0.04 79:0.43 )
    (0.65,0.48)	Phonology	( 74:0.23 79:0.65 )	(  14:0.03 27:0.02 62:0.05 65:0.04 72:0.03 73:0.01 74:0.16 79:0.48 91:0.03 )
    (0.63,0.48)	Lexicology	( 65:0.13 74:0.18 79:0.63 )	(  26:0.04 59:0.01 64:0.04 65:0.08 72:0.03 74:0.23 79:0.48 99:0.03 )
    (0.57,0.47)	Phonetics	( 74:0.22 79:0.57 )	(  26:0.02 27:0.05 55:0.02 62:0.03 65:0.02 72:0.02 73:0.01 74:0.19 79:0.47 90:0.02 91:0.01 98:0.03 )
    (0.98,0.0)	Lists_of_languages	( 79:0.98 )	(  )
    (0.97,0.0)	Northwest_Caucasian_languages	( 79:0.97 )	(  )
    (0.96,0.0)	Lists_of_English_words_of_foreign_origin	( 79:0.96 )	(  )
    (0.95,0.0)	Mixed_languages	( 79:0.95 )	(  )
    (0.94,0.0)	Language_contact	( 79:0.94 )	(  )
    (0.93,0.0)	Dialects_by_language	( 79:0.93 )	(  )
    (0.93,0.0)	Uralic_languages	( 79:0.93 )	(  )
    (0.93,0.0)	Languages_of_Iceland	( 79:0.93 )	(  )
    (0.92,0.0)	Endangered_Turkic_languages	( 79:0.92 )	(  )
    (0.92,0.0)	Language_isolates	( 79:0.92 )	(  )
    (0.92,0.0)	Semitic_linguistics	( 79:0.92 )	(  )
    (0.91,0.0)	Endangered_Caucasian_languages	( 79:0.91 )	(  )
    (0.9,0.0)	Sprachbund	( 79:0.9 )	(  )
    (0.48,0.42)	Syntax	( 65:0.16 74:0.19 79:0.48 99:0.11 )	(  26:0.08 47:0.01 65:0.15 74:0.11 79:0.42 99:0.11 )
    
    Best topcats
    (0.1,0.04)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )	(  13:0.01 17:0.08 23:0.01 27:0.01 30:0.03 31:0.03 47:0.05 53:0.03 59:0.02 65:0.19 72:0.01 73:0.08 74:0.03 79:0.04 82:0.01 89:0.01 91:0.02 )
    (0.09,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )	(  5:0.01 9:0.02 27:0.08 30:0.05 36:0.12 47:0.03 51:0.01 54:0.01 57:0.01 59:0.01 65:0.05 72:0.06 73:0.03 74:0.03 78:0.02 79:0.03 82:0.01 89:0.01 )
    
    Keywords
    languag:346.0 ethnic:29.0 linguist:26.0 group:24.0 peopl:13.0 endang:12.0 america:9.0 english:9.0 literatur:8.0 european:8.0 grammat:7.0 write:7.0 south:7.0 cultur:7.0 system:7.0
    
    ============Cluster 80============
    20 best categories
    (0.99,0.0)	Serbian_sportspeople	( 80:0.99 )	(  )
    (0.99,0.0)	French_Polynesian_sportspeople	( 80:0.99 )	(  )
    (0.54,0.43)	Tennis_organisations	( 80:0.54 )	(  0:0.05 1:0.04 6:0.24 34:0.01 40:0.05 50:0.06 67:0.01 80:0.43 81:0.02 84:0.02 86:0.03 )
    (0.63,0.25)	Tennis_terminology	( 50:0.11 80:0.63 )	(  6:0.02 10:0.03 12:0.01 13:0.03 14:0.02 19:0.2 26:0.01 43:0.05 74:0.37 80:0.25 )
    (0.78,0.01)	Tennis_records_and_statistics	( 80:0.78 )	(  )
    (0.78,0.0)	Recurring_events_established_in_1881	( 80:0.78 )	(  )
    (0.7,0.0)	Lists_of_tennis_players	( 80:0.7 )	(  )
    (0.68,0.0)	Recurring_events_established_in_1891	( 46:0.11 80:0.68 )	(  )
    (0.65,0.0)	Sport_in_Goa	( 50:0.26 80:0.65 )	(  )
    (0.61,0.0)	Pakistani_sportspeople	( 45:0.15 80:0.61 95:0.19 )	(  )
    (0.6,0.0)	Tennis_tournaments	( 6:0.25 50:0.12 80:0.6 )	(  )
    (0.51,0.0)	Tennis_at_the_Olympics	( 45:0.46 80:0.51 )	(  )
    (0.48,0.0)	Women%27s_sports_organisations	( 1:0.18 80:0.48 )	(  )
    (0.43,0.0)	Grand_Prix_tennis	( 6:0.24 80:0.43 )	(  )
    (0.43,0.0)	Tennis_in_Australia	( 50:0.26 80:0.43 84:0.18 )	(  )
    (0.42,0.0)	Tatar_people	( 59:0.18 79:0.17 80:0.42 )	(  )
    (0.41,0.0)	Darts_tournaments	( 6:0.26 50:0.12 80:0.41 )	(  )
    (0.4,0.01)	Tennis_court_surfaces	( 1:0.11 6:0.1 80:0.4 )	(  )
    (0.41,0.0)	Sport_in_the_United_Kingdom	( 50:0.16 80:0.41 )	(  )
    (0.41,0.0)	Tennis_in_the_United_Kingdom	( 50:0.3 80:0.41 )	(  )
    
    Best topcats
    
    Keywords
    tenni:13.0 sport:6.0 sportspeopl:4.0 event:3.0 organi:3.0 unit:3.0 establish:2.0 badminton:2.0 tournament:2.0 kingdom:2.0 recur:2.0 team:2.0 dart:2.0 indonesia:1.0 grand:1.0
    
    ============Cluster 81============
    20 best categories
    (0.68,0.0)	Patrons_of_the_Brazilian_Academy_of_Letters	( 36:0.19 81:0.68 )	(  )
    (0.63,0.0)	Chilean_writers	( 36:0.16 81:0.63 )	(  )
    (0.63,0.0)	Chilean_historians	( 81:0.63 )	(  )
    (0.58,0.0)	Brazilian_translators	( 36:0.35 81:0.58 )	(  )
    (0.56,0.0)	Nueva_canci%C3%B3n_musicians	( 62:0.11 81:0.56 )	(  )
    (0.55,0.0)	Cam%C3%B5es_Prize_winners	( 36:0.37 81:0.55 )	(  )
    (0.54,0.0)	Puerto_Rican_historians	( 59:0.12 81:0.54 89:0.11 )	(  )
    (0.53,0.0)	Brazilian_poets	( 36:0.15 81:0.53 89:0.1 )	(  )
    (0.5,0.0)	Chilean_people	( 81:0.5 )	(  )
    (0.5,0.0)	Venezuelan_poets	( 36:0.28 81:0.5 )	(  )
    (0.49,0.0)	Venezuelan_writers	( 36:0.27 81:0.49 )	(  )
    (0.49,0.0)	Immigration_to_Puerto_Rico	( 59:0.11 79:0.15 81:0.49 )	(  )
    (0.49,0.0)	Spanish_translators	( 36:0.27 81:0.49 )	(  )
    (0.49,0.0)	Catalan_poets	( 33:0.11 36:0.2 81:0.49 )	(  )
    (0.48,0.0)	Mexican_translators	( 36:0.37 81:0.48 )	(  )
    (0.48,0.0)	Catalan_writers	( 36:0.28 81:0.48 89:0.12 )	(  )
    (0.48,0.0)	Ecuadorian_writers	( 36:0.31 81:0.48 )	(  )
    (0.47,0.0)	Chilean_musicians	( 27:0.15 62:0.17 81:0.47 83:0.1 )	(  )
    (0.46,0.0)	Sport_deaths_in_Spain	( 50:0.25 67:0.11 81:0.46 )	(  )
    (0.45,0.0)	Politics_of_Uruguay	( 20:0.5 81:0.45 )	(  )
    
    Best topcats
    
    Keywords
    writer:17.0 musician:16.0 poet:13.0 argentin:12.0 relat:10.0 puerto:9.0 mexican:9.0 list:9.0 argentina:8.0 brazilian:8.0 chilean:7.0 member:6.0 languag:6.0 portugu:6.0 translat:5.0
    
    ============Cluster 82============
    20 best categories
    (0.23,0.18)	American_social_sciences_writers	( 65:0.21 71:0.16 82:0.23 )	(  12:0.01 17:0.05 27:0.06 28:0.02 30:0.03 36:0.04 41:0.03 65:0.41 73:0.11 82:0.18 86:0.01 )
    (0.41,0.0)	Occupational_surnames	( 70:0.11 79:0.21 82:0.41 )	(  )
    (0.39,0.0)	The_Wiggles_members	( 27:0.14 82:0.39 84:0.22 )	(  )
    (0.39,0.0)	Aquanauts	( 69:0.39 82:0.39 )	(  )
    (0.39,0.0)	Comedy_writers	( 12:0.23 82:0.39 )	(  )
    (0.13,0.24)	Literature_educators	( 36:0.2 65:0.38 73:0.19 82:0.13 )	(  27:0.07 30:0.03 36:0.4 42:0.01 65:0.1 73:0.09 82:0.24 )
    (0.37,0.0)	Physician_astronauts	( 69:0.3 82:0.37 )	(  )
    (0.37,0.0)	People_in_food_and_agriculture_occupations	( 28:0.2 82:0.37 89:0.13 )	(  )
    (0.36,0.0)	Malawian_people	( 27:0.3 82:0.36 88:0.14 )	(  )
    (0.36,0.0)	Games_Workshop_artists	( 30:0.19 36:0.1 54:0.26 82:0.36 )	(  )
    (0.28,0.09)	Women_biologists	( 65:0.2 73:0.17 82:0.28 91:0.1 )	(  7:0.02 9:0.03 21:0.01 27:0.1 36:0.15 38:0.01 48:0.02 68:0.01 71:0.12 73:0.06 78:0.04 82:0.09 88:0.01 89:0.03 )
    (0.2,0.16)	Chemistry_awards	( 73:0.24 82:0.2 89:0.32 )	(  28:0.01 38:0.04 65:0.04 66:0.03 70:0.04 73:0.18 82:0.16 89:0.12 91:0.03 99:0.17 )
    (0.36,0.0)	21st-century_poets	( 36:0.47 82:0.36 )	(  )
    (0.22,0.14)	Medicine_awards	( 73:0.25 82:0.22 89:0.26 )	(  38:0.02 65:0.09 66:0.01 70:0.06 73:0.09 82:0.14 89:0.13 91:0.11 99:0.01 )
    (0.35,0.0)	Prop_comics	( 27:0.4 77:0.14 82:0.35 )	(  )
    (0.26,0.09)	Comedians	( 27:0.4 77:0.12 82:0.26 )	(  9:0.01 11:0.02 12:0.01 25:0.02 27:0.18 47:0.02 54:0.01 57:0.02 62:0.01 70:0.02 72:0.02 74:0.02 77:0.06 78:0.02 82:0.09 88:0.06 96:0.12 97:0.01 )
    (0.35,0.0)	Game_show_announcers	( 12:0.18 27:0.13 77:0.2 82:0.35 )	(  )
    (0.35,0.0)	Fast-food_chain_founders	( 28:0.3 82:0.35 )	(  )
    (0.22,0.13)	American_fiction_writers	( 27:0.24 36:0.34 82:0.22 )	(  25:0.01 27:0.03 32:0.01 36:0.39 47:0.02 52:0.04 54:0.02 57:0.08 70:0.05 77:0.01 78:0.03 82:0.13 88:0.02 96:0.06 )
    (0.35,0.0)	Howard_Hughes_Medical_Investigators	( 73:0.32 82:0.35 91:0.12 )	(  )
    
    Best topcats
    
    Keywords
    peopl:5.0 award:5.0 writer:3.0 poet:3.0 women:3.0 member:2.0 american:2.0 game:2.0 occup:2.0 scienc:2.0 scientist:2.0 food:2.0 comedian:2.0 workshop:1.0 villag:1.0
    
    ============Cluster 83============
    20 best categories
    (0.97,0.0)	Olympiakos_Nicosia	( 83:0.97 )	(  )
    (0.85,0.05)	Sport_in_Cyprus	( 50:0.14 83:0.85 )	(  50:0.02 83:0.05 )
    (0.89,0.0)	Footballers_from_Abkhazia	( 83:0.89 )	(  )
    (0.89,0.0)	Al-Ittihad_Tripoli_players	( 83:0.89 )	(  )
    (0.87,0.0)	FC_Dinamo_Sokhumi_players	( 83:0.87 )	(  )
    (0.86,0.0)	Sport_in_Dagestan	( 83:0.86 )	(  )
    (0.82,0.0)	Slavia_Sofia	( 50:0.16 83:0.82 )	(  )
    (0.75,0.0)	AC_Omonia	( 50:0.23 83:0.75 )	(  )
    (0.7,0.0)	Sport_in_Nicosia	( 50:0.28 83:0.7 )	(  )
    (0.59,0.0)	Lokomotiv_Sofia	( 50:0.35 83:0.59 )	(  )
    (0.47,0.0)	Sport_in_Vojvodina	( 50:0.4 83:0.47 )	(  )
    (0.43,0.0)	Sports_executives_and_administrators	( 45:0.17 50:0.2 83:0.43 )	(  )
    (0.41,0.0)	Arsenal_de_Sarand%C3%AD	( 50:0.4 83:0.41 )	(  )
    (0.39,0.0)	Sport_in_Santa_Fe_Province	( 50:0.36 81:0.21 83:0.39 )	(  )
    (0.36,0.0)	PFC_Levski_Sofia	( 50:0.62 83:0.36 )	(  )
    (0.35,0.0)	Levski_Sofia	( 50:0.57 83:0.35 )	(  )
    (0.34,0.0)	Sportspeople_from_Buenos_Aires	( 50:0.14 80:0.23 81:0.22 83:0.34 )	(  )
    (0.34,0.0)	Guadeloupean_sportspeople	( 50:0.51 83:0.34 )	(  )
    (0.32,0.0)	Sport_in_Buenos_Aires_Province	( 50:0.31 81:0.3 83:0.32 )	(  )
    (0.31,0.0)	Montenegrin_musicians	( 62:0.22 63:0.1 83:0.31 )	(  )
    
    Best topcats
    
    Keywords
    sport:7.0 sofia:4.0 nicosia:2.0 bueno:2.0 sportspeopl:2.0 air:2.0 levski:2.0 provinc:2.0 from:2.0 player:2.0 ossetian:1.0 arsen:1.0 ittihad:1.0 olympiako:1.0 slavia:1.0
    
    ============Cluster 84============
    20 best categories
    (0.64,0.67)	Rugby_union_controversies	( 50:0.16 84:0.64 )	(  46:0.01 50:0.16 84:0.67 93:0.13 )
    (0.58,0.59)	Australian_rules_football_museums_and_halls_of_fame	( 46:0.28 50:0.12 84:0.58 )	(  19:0.02 43:0.02 47:0.02 74:0.02 82:0.2 84:0.59 93:0.09 )
    (0.57,0.5)	Australian_rules_football_awards	( 50:0.19 84:0.57 )	(  20:0.01 27:0.07 38:0.03 43:0.02 45:0.02 46:0.06 50:0.1 82:0.09 84:0.5 87:0.02 88:0.02 93:0.03 )
    (0.96,0.0)	Australian_rules_football_grounds	( 84:0.96 )	(  )
    (0.94,0.0)	Rugby_league_in_Ireland	( 84:0.94 )	(  )
    (0.58,0.33)	Rugby_league_trophies_and_awards	( 50:0.33 84:0.58 )	(  19:0.01 50:0.01 75:0.01 82:0.05 84:0.33 93:0.1 )
    (0.91,0.0)	Lists_of_rugby_league_footballers	( 84:0.91 )	(  )
    (0.9,0.0)	Sports_venues_in_Melbourne	( 84:0.9 )	(  )
    (0.48,0.4)	Rugby_union_related_lists	( 19:0.17 50:0.33 84:0.48 )	(  46:0.02 50:0.08 84:0.4 )
    (0.88,0.0)	Doping_cases_in_rugby_league	( 84:0.88 )	(  )
    (0.87,0.0)	Landmarks_in_Hobart	( 84:0.87 )	(  )
    (0.82,0.0)	Sports_venues_in_Perth,_Western_Australia	( 84:0.82 )	(  )
    (0.8,0.0)	Lists_of_rugby_union_players	( 50:0.16 84:0.8 )	(  )
    (0.78,0.0)	Rugby_league_in_Wales	( 44:0.1 84:0.78 )	(  )
    (0.77,0.0)	Rugby_league_in_England	( 50:0.17 84:0.77 )	(  )
    (0.75,0.0)	Rugby_league_in_Scotland	( 50:0.12 84:0.75 )	(  )
    (0.08,0.66)	Rugby_union_terminology	( 43:0.41 50:0.2 74:0.13 )	(  42:0.01 49:0.01 50:0.29 84:0.66 )
    (0.74,0.0)	Australian_rules_football_clubs	( 50:0.12 84:0.74 )	(  )
    (0.68,0.0)	Rugby_league_in_Australia	( 50:0.21 84:0.68 )	(  )
    (0.47,0.22)	Rugby_union_trophies_and_awards	( 50:0.39 84:0.47 )	(  19:0.01 27:0.02 38:0.01 50:0.04 82:0.05 84:0.22 93:0.16 )
    
    Best topcats
    
    Keywords
    rugbi:43.0 union:23.0 leagu:22.0 sport:20.0 australian:19.0 footbal:16.0 australia:14.0 rule:11.0 new:7.0 award:7.0 hall:6.0 fame:6.0 team:6.0 zealand:6.0 venu:5.0
    
    ============Cluster 85============
    20 best categories
    (0.77,0.0)	The_Legend_of_the_Condor_Heroes	( 85:0.77 )	(  )
    (0.72,0.0)	The_Return_of_the_Condor_Heroes	( 85:0.72 )	(  )
    (0.68,0.0)	Jin_Yong_characters	( 85:0.68 98:0.11 )	(  )
    (0.68,0.0)	Years_in_Singapore	( 85:0.68 )	(  )
    (0.61,0.0)	Electronics_districts	( 23:0.12 85:0.61 94:0.15 )	(  )
    (0.57,0.0)	Places_of_worship_in_Hong_Kong	( 23:0.15 60:0.22 85:0.57 )	(  )
    (0.53,0.0)	Big_Four_%28band%29_members	( 27:0.27 62:0.12 85:0.53 )	(  )
    (0.53,0.0)	Tsim_Sha_Tsui_East	( 23:0.12 85:0.53 94:0.28 )	(  )
    (0.49,0.0)	Grade_II_historic_buildings_in_Hong_Kong	( 23:0.33 42:0.16 85:0.49 )	(  )
    (0.49,0.0)	Once_Upon_a_Time_in_China_series	( 27:0.11 57:0.18 78:0.15 85:0.49 )	(  )
    (0.48,0.0)	Singaporean_philanthropists	( 28:0.11 42:0.17 85:0.48 )	(  )
    (0.48,0.0)	Taiwanese_writers	( 27:0.29 85:0.48 )	(  )
    (0.46,0.0)	F4_%28band%29_members	( 27:0.2 62:0.14 85:0.46 )	(  )
    (0.45,0.0)	Hong_Kong_writers	( 27:0.39 85:0.45 )	(  )
    (0.45,0.0)	Tsim_Sha_Tsui	( 23:0.2 85:0.45 94:0.2 )	(  )
    (0.45,0.0)	Singaporean_businesspeople	( 28:0.23 85:0.45 )	(  )
    (0.45,0.0)	Sports_venues_in_Hong_Kong	( 1:0.24 50:0.16 85:0.45 )	(  )
    (0.43,0.0)	Public_housing_in_Hong_Kong	( 23:0.4 85:0.43 )	(  )
    (0.42,0.0)	Grade_I_historic_buildings_in_Hong_Kong	( 23:0.48 85:0.42 )	(  )
    (0.42,0.0)	Shaw_Studio	( 57:0.33 85:0.42 )	(  )
    
    Best topcats
    
    Keywords
    kong:22.0 hong:22.0 singaporean:7.0 singapor:6.0 member:5.0 writer:4.0 sport:3.0 grade:3.0 businesspeopl:3.0 histor:3.0 build:3.0 venu:2.0 peopl:2.0 philanthropist:2.0 sha:2.0
    
    ============Cluster 86============
    20 best categories
    (0.43,0.0)	F._W._Woolworth_Company_buildings_and_structures	( 23:0.35 73:0.14 86:0.43 )	(  )
    (0.41,0.0)	New_Jersey_Urban_Enterprise_Zones	( 86:0.41 )	(  )
    (0.4,0.0)	Shakers	( 86:0.4 )	(  )
    (0.39,0.0)	Properties_of_religious_function_on_the_National_Register_of_Historic_Places_in_New_Jersey	( 5:0.19 23:0.4 86:0.39 )	(  )
    (0.39,0.0)	Properties_of_religious_function_on_the_National_Register_of_Historic_Places_in_Rhode_Island	( 5:0.27 23:0.28 86:0.39 )	(  )
    (0.37,0.0)	Early_American_industrial_centers	( 86:0.37 )	(  )
    (0.37,0.0)	Ch%C3%A2teauesque_architecture_in_the_United_States	( 0:0.1 23:0.47 86:0.37 )	(  )
    (0.37,0.0)	English_emigration	( 9:0.21 59:0.35 86:0.37 )	(  )
    (0.34,0.0)	Properties_of_religious_function_on_the_National_Register_of_Historic_Places_in_Massachusetts	( 5:0.28 23:0.36 86:0.34 )	(  )
    (0.33,0.0)	1674_disestablishments	( 59:0.53 86:0.33 )	(  )
    (0.33,0.0)	Wilmington_Riverfront	( 1:0.2 48:0.15 86:0.33 )	(  )
    (0.32,0.0)	Lists_of_neighborhoods_in_U.S._cities	( 0:0.24 23:0.12 86:0.32 )	(  )
    (0.31,0.0)	Wall_Street	( 23:0.36 28:0.11 86:0.31 )	(  )
    (0.31,0.0)	American_Revolutionary_War_sites	( 23:0.25 59:0.18 86:0.31 )	(  )
    (0.3,0.0)	Salem_witch_trials	( 9:0.11 27:0.1 86:0.3 )	(  )
    (0.3,0.0)	Transit-oriented_developments	( 86:0.3 94:0.15 )	(  )
    
    Best topcats
    
    Keywords
    religi:3.0 function:3.0 properti:3.0 nation:3.0 regist:3.0 histor:3.0 place:3.0 american:2.0 jersei:2.0 new:2.0 transit:1.0 orient:1.0 wall:1.0 disestablish:1.0 witch:1.0
    
    ============Cluster 87============
    20 best categories
    (0.88,0.0)	Feminism_in_Sweden	( 87:0.88 )	(  )
    (0.87,0.0)	Election_campaign_terms	( 87:0.87 )	(  )
    (0.85,0.0)	National_liberalism	( 87:0.85 )	(  )
    (0.84,0.0)	Party_switching	( 87:0.84 )	(  )
    (0.84,0.0)	Christian_political_parties	( 87:0.84 )	(  )
    (0.83,0.0)	Communist_Party_of_Great_Britain_breakaway_groups	( 87:0.83 )	(  )
    (0.83,0.0)	Mixed_electoral_systems	( 74:0.11 87:0.83 )	(  )
    (0.8,0.0)	Politics_of_the_Netherlands	( 87:0.8 )	(  )
    (0.48,0.31)	Voting_systems	( 41:0.17 74:0.11 87:0.48 )	(  17:0.05 26:0.01 41:0.02 65:0.02 74:0.05 80:0.01 87:0.31 99:0.04 )
    (0.79,0.0)	Anti-corruption_parties	( 87:0.79 )	(  )
    (0.78,0.0)	Pensioners%27_parties	( 87:0.78 )	(  )
    (0.78,0.0)	Non-partisan_elections	( 22:0.14 87:0.78 )	(  )
    (0.77,0.0)	Labour_Party_%28UK%29_breakaway_groups	( 38:0.14 87:0.77 )	(  )
    (0.75,0.0)	Liberal_Party_%28UK%29_breakaway_groups	( 38:0.17 87:0.75 )	(  )
    (0.75,0.0)	Social_Democratic_Federation_breakaway_groups	( 87:0.75 )	(  )
    (0.74,0.0)	Australian_Labor_Party_breakaway_groups	( 84:0.17 87:0.74 )	(  )
    (0.74,0.0)	Liberalism_by_country	( 87:0.74 )	(  )
    (0.74,0.0)	Single-candidate_elections	( 22:0.2 87:0.74 )	(  )
    (0.73,0.0)	Single-party_elections	( 22:0.22 87:0.73 )	(  )
    (0.73,0.0)	Minority_governments	( 87:0.73 )	(  )
    
    Best topcats
    
    Keywords
    polit:59.0 parti:30.0 elect:15.0 elector:8.0 social:8.0 breakawai:8.0 group:8.0 system:7.0 union:5.0 unit:5.0 constitu:4.0 vote:4.0 minist:4.0 campaign:4.0 countri:4.0
    
    ============Cluster 88============
    20 best categories
    (0.71,0.0)	Fawlty_Towers_episodes	( 88:0.71 )	(  )
    (0.62,0.0)	Characters_in_Romeo_and_Juliet	( 9:0.12 72:0.16 88:0.62 )	(  )
    (0.61,0.0)	English_plays	( 27:0.26 88:0.61 )	(  )
    (0.29,0.31)	Adaptations_of_Les_Mis%C3%A9rables	( 27:0.59 88:0.29 )	(  27:0.15 57:0.29 81:0.03 88:0.31 89:0.19 )
    (0.59,0.0)	Plays_by_Anton_Chekhov	( 27:0.37 88:0.59 )	(  )
    (0.57,0.0)	Plays_by_George_Bernard_Shaw	( 27:0.27 88:0.57 )	(  )
    (0.57,0.0)	John_le_Carr%C3%A9	( 36:0.14 88:0.57 )	(  )
    (0.56,0.0)	West_End_plays	( 27:0.2 57:0.1 88:0.56 )	(  )
    (0.54,0.0)	Male_comedians	( 27:0.24 82:0.22 88:0.54 )	(  )
    (0.53,0.0)	British_plays	( 27:0.23 88:0.53 )	(  )
    (0.53,0.0)	Plays_by_Harold_Pinter	( 27:0.4 88:0.53 )	(  )
    (0.53,0.0)	Characters_in_Hamlet	( 27:0.19 88:0.53 )	(  )
    (0.52,0.0)	A_Midsummer_Night%27s_Dream	( 27:0.38 88:0.52 )	(  )
    (0.51,0.0)	Irish_plays	( 27:0.28 88:0.51 )	(  )
    (0.51,0.0)	Plays_by_Tom_Stoppard	( 27:0.41 88:0.51 )	(  )
    (0.51,0.0)	Plays_by_No%C3%ABl_Coward	( 27:0.35 88:0.51 )	(  )
    (0.51,0.0)	Works_about_debt	( 27:0.39 88:0.51 )	(  )
    (0.51,0.0)	Plays_by_Oscar_Wilde	( 27:0.4 88:0.51 )	(  )
    (0.51,0.0)	English_proverbs	( 27:0.31 88:0.51 )	(  )
    (0.5,0.0)	Plays_by_Terence_Rattigan	( 27:0.44 88:0.5 )	(  )
    
    Best topcats
    
    Keywords
    plai:45.0 fiction:7.0 charact:7.0 film:4.0 theatr:4.0 harold:3.0 televi:3.0 screenplai:3.0 english:3.0 shakespearean:3.0 cultur:3.0 pinter:3.0 adapt:3.0 david:2.0 henrik:2.0
    
    ============Cluster 89============
    20 best categories
    (0.66,0.82)	Art_Informel_and_Tachisme	( 74:0.17 89:0.66 )	(  23:0.03 74:0.04 81:0.02 82:0.07 89:0.82 )
    (0.34,0.8)	Botanical_illustrators	( 9:0.12 21:0.14 71:0.11 89:0.34 )	(  0:0.03 9:0.01 21:0.02 23:0.05 27:0.05 38:0.01 89:0.8 )
    (0.55,0.51)	Abstract_expressionism	( 74:0.16 89:0.55 )	(  23:0.03 52:0.03 63:0.02 65:0.01 70:0.08 74:0.07 82:0.18 86:0.02 89:0.51 )
    (0.93,0.0)	Painters_of_ruins	( 89:0.93 )	(  )
    (0.75,0.17)	Abstract_artists	( 89:0.75 )	(  23:0.02 27:0.04 62:0.04 63:0.03 73:0.01 74:0.02 82:0.05 89:0.17 90:0.07 )
    (0.87,0.0)	Members_of_the_Guild_of_Saint_Luke	( 89:0.87 )	(  )
    (0.85,0.0)	Orphism	( 89:0.85 )	(  )
    (0.82,0.0)	Cubist_artists	( 89:0.82 )	(  )
    (0.82,0.0)	Art_Informel_and_Tachisme_painters	( 89:0.82 )	(  )
    (0.8,0.0)	Flower_artists	( 89:0.8 )	(  )
    (0.8,0.0)	Prix_de_Rome_for_sculpture	( 23:0.15 89:0.8 )	(  )
    (0.79,0.0)	Murdered_artists	( 89:0.79 )	(  )
    (0.78,0.0)	Prix_des_Deux_Magots_winners	( 89:0.78 )	(  )
    (0.76,0.0)	Prijs_der_Nederlandse_Letteren_winners	( 36:0.14 89:0.76 )	(  )
    (0.76,0.0)	Artist_families	( 82:0.13 89:0.76 )	(  )
    (0.75,0.0)	1677	( 9:0.13 89:0.75 )	(  13:0.28 18:0.24 45:0.03 59:0.38 61:0.01 98:0.03 )
    (0.75,0.0)	Ark_Prize_of_the_Free_Word_winners	( 89:0.75 )	(  )
    (0.74,0.0)	Collage	( 89:0.74 )	(  )
    (0.74,0.0)	Poets_who_died_in_Nazi_concentration_camps	( 36:0.12 89:0.74 )	(  )
    (0.74,0.0)	Northern_Renaissance	( 74:0.12 89:0.74 )	(  )
    
    Best topcats
    
    Keywords
    french:48.0 art:45.0 writer:23.0 artist:21.0 dutch:16.0 scientist:14.0 winner:13.0 belgian:11.0 poet:11.0 prix:11.0 franc:10.0 inventor:9.0 architectur:9.0 award:9.0 architect:9.0
    
    ============Cluster 90============
    20 best categories
    (0.23,0.77)	Pseudonymous_musicians	( 11:0.25 62:0.13 63:0.19 90:0.23 )	(  27:0.03 47:0.03 62:0.12 74:0.01 82:0.02 90:0.77 )
    (0.92,0.0)	Suave_House_Records_artists	( 90:0.92 )	(  )
    (0.92,0.0)	Terror_Squad_members	( 90:0.92 )	(  )
    (0.91,0.0)	State_Property_members	( 90:0.91 )	(  )
    (0.9,0.0)	D-Block_Records_members	( 90:0.9 )	(  )
    (0.89,0.0)	Desert_Storm_Records_artists	( 90:0.89 )	(  )
    (0.88,0.0)	Ruff_Ryders_artists	( 90:0.88 )	(  )
    (0.87,0.0)	Cashville_Records_artists	( 62:0.12 90:0.87 )	(  )
    (0.86,0.0)	No_Limit_Records_artists	( 90:0.86 )	(  )
    (0.86,0.0)	Outlawz_members	( 62:0.1 90:0.86 )	(  )
    (0.85,0.0)	Bone_Thugs-n-Harmony_members	( 62:0.13 90:0.85 )	(  )
    (0.84,0.0)	So_So_Def_artists	( 62:0.14 90:0.84 )	(  )
    (0.83,0.0)	D.I.T.C._members	( 62:0.12 90:0.83 )	(  )
    (0.82,0.0)	Death_Row_Records_artists	( 90:0.82 )	(  )
    (0.82,0.0)	St._Lunatics_members	( 62:0.12 90:0.82 )	(  )
    (0.82,0.0)	The_Diplomats_members	( 62:0.11 90:0.82 )	(  )
    (0.82,0.0)	G-Unit_members	( 62:0.13 90:0.82 )	(  )
    (0.8,0.0)	Three_6_Mafia_members	( 62:0.15 90:0.8 )	(  )
    (0.8,0.0)	Roc-A-Fella_Records_artists	( 62:0.13 90:0.8 )	(  )
    (0.79,0.0)	Swing_Mob_artists	( 62:0.15 90:0.79 )	(  )
    
    Best topcats
    
    Keywords
    artist:42.0 member:40.0 record:30.0 musician:9.0 hop:7.0 hip:6.0 music:5.0 product:4.0 peopl:3.0 entertain:3.0 boi:3.0 black:3.0 famili:2.0 hill:2.0 song:2.0
    
    ============Cluster 91============
    20 best categories
    (0.94,0.94)	Epigenetics	( 91:0.94 )	(  21:0.02 72:0.02 91:0.94 )
    (0.88,0.98)	Membrane_biology	( 91:0.88 )	(  91:0.98 )
    (0.83,0.93)	Catalysts	( 91:0.83 )	(  56:0.01 74:0.02 91:0.93 99:0.02 )
    (0.95,0.79)	Nucleotides	( 91:0.95 )	(  26:0.02 74:0.09 91:0.79 99:0.1 )
    (0.91,0.82)	Bacteriophages	( 91:0.91 )	(  7:0.09 21:0.02 73:0.04 91:0.82 )
    (0.78,0.89)	Chemical_synthesis	( 91:0.78 )	(  17:0.02 53:0.01 91:0.89 99:0.02 )
    (0.79,0.88)	Cell_cultures	( 74:0.11 91:0.79 )	(  14:0.05 21:0.01 30:0.02 65:0.01 91:0.88 94:0.01 )
    (0.89,0.74)	Mobile_genetic_elements	( 91:0.89 )	(  26:0.04 29:0.01 74:0.1 91:0.74 99:0.07 )
    (0.89,0.74)	RNA	( 91:0.89 )	(  91:0.74 )
    (0.9,0.7)	Fungal_diseases	( 91:0.9 )	(  14:0.26 21:0.02 91:0.7 )
    (0.76,0.81)	Tissues	( 74:0.18 91:0.76 )	(  47:0.02 74:0.12 91:0.81 99:0.01 )
    (0.82,0.74)	Neuroanatomy	( 91:0.82 )	(  65:0.01 74:0.05 91:0.74 99:0.03 )
    (0.76,0.73)	Molecular_biology_techniques	( 91:0.76 )	(  26:0.14 28:0.01 91:0.73 99:0.09 )
    (0.73,0.74)	Electrophysiology	( 91:0.73 99:0.16 )	(  17:0.04 26:0.02 73:0.03 74:0.06 91:0.74 94:0.01 99:0.06 )
    (0.75,0.7)	Cell_biology	( 91:0.75 )	(  73:0.04 74:0.05 82:0.01 91:0.7 99:0.04 )
    (0.68,0.76)	Titration	( 91:0.68 99:0.29 )	(  4:0.07 14:0.07 74:0.07 91:0.76 99:0.02 )
    (0.88,0.55)	Organic_reactions	( 91:0.88 )	(  52:0.01 56:0.05 66:0.01 91:0.55 99:0.03 )
    (0.95,0.48)	Urinary_system	( 91:0.95 )	(  27:0.08 72:0.02 74:0.08 91:0.48 )
    (0.7,0.73)	Animal_physiology	( 74:0.2 91:0.7 )	(  47:0.03 65:0.01 73:0.02 74:0.13 91:0.73 )
    (0.58,0.82)	Bases	( 91:0.58 99:0.13 )	(  14:0.08 28:0.01 56:0.02 74:0.02 91:0.82 99:0.02 )
    
    Best topcats
    (0.43,0.0)	Chemistry	( 91:0.43 99:0.27 )	(  )
    (0.38,0.0)	Health	( 17:0.24 91:0.38 )	(  )
    (0.3,0.0)	Biology	( 65:0.21 91:0.3 )	(  )
    (0.07,0.06)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    (0.02,0.09)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )	(  17:0.06 21:0.03 37:0.02 47:0.01 48:0.02 65:0.1 73:0.14 74:0.04 79:0.01 91:0.09 99:0.08 )
    
    Keywords
    disea:47.0 medic:46.0 disord:43.0 system:41.0 protein:27.0 chemic:26.0 medicin:25.0 organ:24.0 genet:24.0 health:22.0 compound:19.0 chemistri:19.0 cell:18.0 acid:17.0 agent:16.0
    
    ============Cluster 92============
    20 best categories
    (0.93,0.28)	Sports_anime_and_manga	( 92:0.93 )	(  1:0.01 10:0.01 27:0.02 67:0.01 78:0.01 92:0.28 )
    (0.77,0.34)	Visual_novels	( 10:0.13 92:0.77 )	(  10:0.06 27:0.05 62:0.02 78:0.01 92:0.34 )
    (0.99,0.0)	Western_%28genre%29_anime_and_manga	( 92:0.99 )	(  )
    (0.99,0.0)	Occult_detective_anime_and_manga	( 92:0.99 )	(  )
    (0.99,0.0)	ASCII_Media_Works_games	( 92:0.99 )	(  )
    (0.95,0.0)	Mystery_anime_and_manga	( 92:0.95 )	(  )
    (0.94,0.0)	MediaWorks_games	( 92:0.94 )	(  )
    (0.94,0.0)	School_anime_and_manga	( 92:0.94 )	(  )
    (0.94,0.0)	Maria-sama_ga_Miteru	( 92:0.94 )	(  )
    (0.94,0.0)	Negima	( 92:0.94 )	(  )
    (0.93,0.0)	Yuri	( 92:0.93 )	(  )
    (0.93,0.0)	Crime_anime_and_manga	( 92:0.93 )	(  )
    (0.93,0.0)	Ecchi_anime_and_manga	( 92:0.93 )	(  )
    (0.92,0.0)	Parody_anime_and_manga	( 92:0.92 )	(  )
    (0.92,0.0)	Basketball_anime_and_manga	( 92:0.92 )	(  )
    (0.92,0.0)	YuYu_Hakusho	( 92:0.92 )	(  )
    (0.92,0.0)	Theatre-themed_anime_and_manga	( 92:0.92 )	(  )
    (0.91,0.0)	Saiyuki_%28manga%29	( 92:0.91 )	(  )
    (0.91,0.0)	Baseball_anime_and_manga	( 92:0.91 )	(  )
    (0.91,0.0)	Medical_anime_and_manga	( 92:0.91 )	(  )
    
    Best topcats
    
    Keywords
    anim:24.0 manga:23.0 member:20.0 japan:14.0 film:10.0 novel:6.0 fiction:6.0 seri:5.0 work:5.0 base:4.0 game:4.0 theme:3.0 publish:3.0 comic:3.0 visual:3.0
    
    ============Cluster 93============
    20 best categories
    (0.53,0.0)	Football_Hall_of_Fame_%28Australia%29_inductees	( 50:0.17 84:0.2 93:0.53 )	(  )
    (0.15,0.27)	Association_football_museums_and_halls_of_fame	( 1:0.4 46:0.16 50:0.15 93:0.15 )	(  50:0.09 82:0.04 83:0.02 84:0.1 93:0.27 )
    (0.41,0.0)	Elder_rights_activists	( 44:0.16 87:0.11 93:0.41 )	(  )
    (0.39,0.0)	Black_Dutch_people	( 50:0.2 75:0.19 83:0.19 93:0.39 )	(  )
    (0.38,0.0)	BBC_Wales_Sports_Personality_of_the_Year	( 44:0.22 93:0.38 )	(  )
    (0.37,0.0)	Physiotherapists	( 44:0.38 93:0.37 )	(  )
    (0.33,0.0)	Snooker_writers_and_broadcasters	( 80:0.13 82:0.16 93:0.33 )	(  )
    (0.32,0.0)	IRB_Awards_winners	( 84:0.42 93:0.32 )	(  )
    
    Best topcats
    
    Keywords
    footbal:2.0 hall:2.0 fame:2.0 sport:1.0 elder:1.0 associ:1.0 peopl:1.0 museum:1.0 activist:1.0 dutch:1.0 wale:1.0 year:1.0 writer:1.0 broadcast:1.0 physiotherapist:1.0
    
    ============Cluster 94============
    20 best categories
    (0.87,0.0)	Electrification	( 94:0.87 )	(  )
    (0.6,0.27)	Toll_roads	( 94:0.6 )	(  15:0.02 17:0.04 23:0.01 26:0.02 29:0.02 32:0.01 40:0.01 59:0.01 68:0.02 84:0.02 85:0.01 94:0.27 98:0.01 )
    (0.42,0.42)	Public_transport	( 17:0.31 94:0.42 )	(  0:0.02 17:0.03 23:0.01 26:0.03 28:0.02 31:0.01 34:0.01 40:0.02 42:0.01 53:0.01 68:0.02 74:0.02 86:0.03 94:0.42 )
    (0.82,0.0)	Regional_rail_systems	( 94:0.82 )	(  )
    (0.82,0.0)	Rest_areas	( 94:0.82 )	(  )
    (0.82,0.0)	Stations,_terminals_and_stops	( 94:0.82 )	(  )
    (0.82,0.0)	Swing_bridges	( 94:0.82 )	(  )
    (0.81,0.0)	Lists_of_bus_routes	( 94:0.81 )	(  )
    (0.8,0.0)	Defunct_railroads	( 94:0.8 )	(  )
    (0.76,0.0)	Toll_tunnels	( 94:0.76 )	(  )
    (0.76,0.0)	Proposed_public_transport	( 40:0.16 94:0.76 )	(  )
    (0.75,0.0)	Heritage_railways	( 94:0.75 )	(  )
    (0.75,0.0)	Zero-fare_transport_services	( 94:0.75 )	(  )
    (0.75,0.0)	Siemens_Transportation_Systems_projects	( 94:0.75 )	(  )
    (0.74,0.0)	History_of_rail_transport_by_country	( 59:0.16 94:0.74 )	(  )
    (0.74,0.0)	Intermodal_transport	( 94:0.74 )	(  )
    (0.73,0.0)	Expressways_in_Japan	( 15:0.23 94:0.73 )	(  )
    (0.73,0.0)	Expressways_in_China	( 94:0.73 98:0.19 )	(  )
    (0.73,0.0)	Paratransit_services	( 94:0.73 )	(  )
    (0.72,0.0)	Rail_transport-related_lists	( 94:0.72 )	(  )
    
    Best topcats
    
    Keywords
    transport:38.0 bridg:12.0 railwai:11.0 road:10.0 rail:9.0 system:9.0 list:9.0 toll:7.0 unit:6.0 public:6.0 introduct:5.0 tunnel:4.0 subsidiari:4.0 transit:3.0 collect:3.0
    
    ============Cluster 95============
    20 best categories
    (0.72,0.0)	Hindu_political_parties	( 87:0.24 95:0.72 )	(  )
    (0.71,0.0)	Hindutva	( 87:0.17 95:0.71 )	(  )
    (0.69,0.0)	Vangiya_Sahitya_Parishad	( 95:0.69 97:0.14 )	(  )
    (0.68,0.0)	Unani_practitioners	( 73:0.13 95:0.68 )	(  )
    (0.65,0.0)	Muhammad_Iqbal	( 36:0.11 65:0.1 95:0.65 )	(  )
    (0.65,0.0)	Indian_social_workers	( 27:0.12 87:0.11 95:0.65 )	(  )
    (0.65,0.0)	Gard%C4%93z%C4%AB_Sadaat	( 95:0.65 )	(  )
    (0.65,0.0)	Pakistani_political_terms	( 59:0.21 95:0.65 )	(  )
    (0.64,0.0)	Indo-Fijian_writers	( 87:0.25 95:0.64 )	(  )
    (0.63,0.0)	Defence_Ministers_of_Pakistan	( 20:0.28 95:0.63 )	(  )
    (0.63,0.0)	Communist_Party_of_India_breakaway_groups	( 87:0.34 95:0.63 )	(  )
    (0.63,0.0)	Sikh_writers	( 36:0.17 95:0.63 )	(  )
    (0.62,0.0)	Fijian_nobility	( 9:0.16 95:0.62 )	(  )
    (0.6,0.0)	Indian_historians_of_philosophy	( 36:0.22 95:0.6 )	(  )
    (0.6,0.0)	PHF_presidents	( 20:0.18 95:0.6 )	(  )
    (0.58,0.0)	Sanskrit_toponyms	( 60:0.22 95:0.58 )	(  )
    (0.57,0.0)	Sri_Lankan_businesspeople	( 28:0.18 95:0.57 )	(  )
    (0.56,0.0)	Pakistani_philosophers	( 36:0.14 65:0.14 95:0.56 )	(  )
    (0.55,0.0)	Sikh_politics	( 59:0.14 60:0.17 95:0.55 )	(  )
    (0.55,0.0)	Sri_Lankan_poets	( 36:0.16 95:0.55 )	(  )
    
    Best topcats
    
    Keywords
    sri:15.0 militari:12.0 poet:11.0 pakistani:11.0 pakistan:11.0 writer:9.0 lanka:8.0 indian:8.0 lankan:7.0 polit:6.0 bangladeshi:5.0 peopl:5.0 muslim:5.0 afghan:5.0 fijian:5.0
    
    ============Cluster 96============
    20 best categories
    (0.81,0.0)	Fictional_tour_guides	( 96:0.81 )	(  )
    (0.79,0.0)	Private_Practice_characters	( 96:0.79 )	(  )
    (0.58,0.0)	Women_comedians	( 96:0.58 )	(  )
    (0.58,0.0)	Grey%27s_Anatomy_characters	( 96:0.58 )	(  )
    (0.56,0.0)	The_Groundlings	( 77:0.15 96:0.56 )	(  )
    (0.54,0.0)	Female_television_directors	( 27:0.13 77:0.11 82:0.11 96:0.54 )	(  )
    (0.53,0.0)	Saturn_Award_winners	( 57:0.13 96:0.53 )	(  )
    (0.52,0.0)	Independent_Spirit_Award_winners	( 57:0.18 96:0.52 )	(  )
    (0.51,0.0)	Jewish_comedians	( 96:0.51 )	(  )
    (0.47,0.0)	Grey%27s_Anatomy_episodes	( 27:0.1 77:0.33 96:0.47 )	(  )
    (0.47,0.0)	Western_%28genre%29_film_actors	( 57:0.15 70:0.17 96:0.47 )	(  )
    (0.46,0.0)	Outstanding_Performance_by_a_Cast_in_a_Motion_Picture_Screen_Actors_Guild_Award_winners	( 88:0.18 96:0.46 )	(  )
    (0.46,0.0)	Mark_Twain_Prize_recipients	( 27:0.19 77:0.12 82:0.12 96:0.46 )	(  )
    (0.46,0.0)	ER_%28TV_series%29_characters	( 47:0.15 96:0.46 )	(  )
    (0.46,0.0)	The_Sopranos	( 27:0.23 54:0.18 96:0.46 )	(  )
    (0.45,0.0)	Parodies_of_Sarah_Palin	( 3:0.12 27:0.28 77:0.13 96:0.45 )	(  )
    (0.43,0.0)	The_O.C._episodes	( 32:0.15 77:0.19 96:0.43 )	(  )
    (0.42,0.0)	Peyton_Place_characters	( 27:0.31 32:0.15 96:0.42 )	(  )
    (0.42,0.0)	Psych	( 77:0.45 96:0.42 )	(  )
    (0.4,0.0)	Female_film_directors	( 27:0.13 57:0.14 96:0.4 )	(  )
    
    Best topcats
    
    Keywords
    winner:5.0 charact:5.0 fiction:4.0 episod:4.0 award:4.0 women:3.0 guild:2.0 peopl:2.0 actor:2.0 film:2.0 televi:2.0 writer:2.0 anatomi:2.0 grei:2.0 femal:2.0
    
    ============Cluster 97============
    20 best categories
    (0.89,0.0)	Screenplays_by_Sreenivasan	( 97:0.89 )	(  )
    (0.8,0.0)	Screenplays_by_Abrar_Alvi	( 27:0.16 97:0.8 )	(  )
    (0.25,0.55)	Telugu_literature	( 36:0.36 60:0.3 97:0.25 )	(  27:0.03 36:0.17 60:0.17 95:0.05 97:0.55 )
    (0.79,0.0)	Bigg_Boss	( 27:0.18 97:0.79 )	(  )
    (0.77,0.0)	Screenplays_by_Padmarajan	( 27:0.18 97:0.77 )	(  )
    (0.76,0.0)	Indian_film_editors	( 27:0.23 97:0.76 )	(  )
    (0.74,0.0)	Alcohol-related_deaths_in_India	( 27:0.23 97:0.74 )	(  )
    (0.72,0.0)	Indian_biographical_films	( 27:0.23 97:0.72 )	(  )
    (0.71,0.0)	Indian_People%27s_Theatre_Association_people	( 27:0.21 97:0.71 )	(  )
    (0.7,0.0)	Indian_musicians	( 27:0.14 97:0.7 )	(  )
    (0.7,0.0)	DD_National_television_series	( 77:0.13 97:0.7 )	(  )
    (0.7,0.0)	Konkani_people	( 27:0.23 97:0.7 )	(  )
    (0.68,0.0)	Films_featuring_an_item_number	( 27:0.29 97:0.68 )	(  )
    (0.68,0.0)	Recipients_of_the_Ezhuthachan_Award	( 36:0.25 97:0.68 )	(  )
    (0.66,0.0)	Recipients_of_the_Kerala_Sahitya_Akademi_Award	( 36:0.17 97:0.66 )	(  )
    (0.66,0.0)	Recipients_of_the_Sahitya_Akademi_Award_in_Malayalam	( 36:0.22 97:0.66 )	(  )
    (0.65,0.0)	Films_set_in_Lahore	( 27:0.23 97:0.65 )	(  )
    (0.65,0.0)	Star_Plus_television_series	( 12:0.1 27:0.13 77:0.11 97:0.65 )	(  )
    (0.65,0.0)	Doordarshan_television_series	( 27:0.13 97:0.65 )	(  )
    (0.63,0.0)	Playback_singers	( 27:0.29 97:0.63 )	(  )
    
    Best topcats
    
    Keywords
    peopl:16.0 indian:14.0 award:13.0 writer:12.0 recipi:12.0 film:11.0 poet:11.0 seri:9.0 televi:9.0 languag:8.0 akademi:7.0 bengali:6.0 sahitya:6.0 telugu:5.0 musician:5.0
    
    ============Cluster 98============
    20 best categories
    (0.98,0.0)	Jiedushi	( 98:0.98 )	(  )
    (0.98,0.0)	690s_establishments	( 98:0.98 )	(  )
    (0.98,0.0)	920s_disestablishments	( 98:0.98 )	(  )
    (0.97,0.0)	Tibet-related_lists	( 98:0.97 )	(  )
    (0.95,0.0)	Khitan_history	( 98:0.95 )	(  )
    (0.91,0.0)	Liao_Dynasty	( 98:0.91 )	(  )
    (0.91,0.0)	Pipa_players	( 98:0.91 )	(  )
    (0.9,0.0)	Chinese_nobility	( 98:0.9 )	(  )
    (0.89,0.0)	Water_Margin_characters	( 98:0.89 )	(  )
    (0.83,0.0)	7th-century_historians	( 98:0.83 )	(  )
    (0.4,0.43)	Chinese_people_in_history	( 59:0.15 85:0.17 98:0.4 )	(  13:0.02 20:0.01 27:0.01 47:0.01 59:0.05 85:0.03 98:0.43 )
    (0.82,0.0)	The_Celestial_Masters	( 98:0.82 )	(  )
    (0.81,0.0)	Chinese_poets	( 98:0.81 )	(  )
    (0.79,0.0)	Tang_Dynasty_poets	( 98:0.79 )	(  )
    (0.78,0.0)	Regents_of_China	( 98:0.78 )	(  )
    (0.75,0.0)	Japanese_nobility	( 98:0.75 )	(  )
    (0.75,0.0)	Han_Dynasty_poets	( 72:0.17 98:0.75 )	(  )
    (0.74,0.0)	460s_disestablishments	( 59:0.22 98:0.74 )	(  )
    (0.72,0.0)	1180s_conflicts	( 59:0.24 98:0.72 )	(  )
    (0.72,0.0)	G%C3%B6kt%C3%BCrks	( 59:0.11 98:0.72 )	(  )
    
    Best topcats
    
    Keywords
    china:35.0 chine:35.0 peopl:19.0 centuri:15.0 histori:14.0 japan:13.0 republ:11.0 militari:10.0 poet:9.0 dynasti:8.0 text:7.0 writer:6.0 conflict:5.0 war:4.0 write:4.0
    
    ============Cluster 99============
    20 best categories
    (0.96,0.96)	Standard_Model	( 99:0.96 )	(  74:0.03 99:0.96 )
    (0.88,0.97)	Conservation_laws	( 74:0.1 99:0.88 )	(  99:0.97 )
    (0.81,0.99)	Potential	( 91:0.16 99:0.81 )	(  99:0.99 )
    (0.86,0.91)	Unsolved_problems_in_mathematics	( 99:0.86 )	(  65:0.04 99:0.91 )
    (0.8,0.93)	Scattering	( 74:0.13 99:0.8 )	(  74:0.02 91:0.03 99:0.93 )
    (0.95,0.78)	Mathematical_relations	( 99:0.95 )	(  26:0.01 56:0.01 74:0.01 99:0.78 )
    (0.96,0.75)	Electron	( 99:0.96 )	(  17:0.01 63:0.02 74:0.08 91:0.12 99:0.75 )
    (0.91,0.78)	Number_theory	( 99:0.91 )	(  20:0.02 99:0.78 )
    (0.94,0.74)	Mathematical_theorems	( 99:0.94 )	(  99:0.74 )
    (0.94,0.72)	Chemical_physics	( 99:0.94 )	(  14:0.03 74:0.1 91:0.13 99:0.72 )
    (0.91,0.74)	Mathematical_physics	( 99:0.91 )	(  65:0.01 74:0.03 99:0.74 )
    (0.94,0.71)	Mathematical_concepts	( 99:0.94 )	(  65:0.04 99:0.71 )
    (0.93,0.71)	Subatomic_particles	( 99:0.93 )	(  59:0.02 74:0.03 78:0.02 99:0.71 )
    (0.85,0.78)	Quantum_mechanics	( 99:0.85 )	(  65:0.04 74:0.02 99:0.78 )
    (0.99,0.64)	Statistical_theorems	( 99:0.99 )	(  56:0.01 99:0.64 )
    (0.82,0.8)	Linear_programming	( 26:0.11 99:0.82 )	(  74:0.19 99:0.8 )
    (0.8,0.82)	Theoretical_physics	( 99:0.8 )	(  59:0.01 65:0.02 74:0.03 78:0.03 99:0.82 )
    (0.86,0.75)	Numerical_analysis	( 99:0.86 )	(  26:0.12 73:0.01 74:0.01 99:0.75 )
    (0.83,0.77)	Thought_experiments_in_physics	( 99:0.83 )	(  65:0.13 78:0.08 99:0.77 )
    (0.76,0.84)	Mathematical_constants	( 74:0.13 99:0.76 )	(  27:0.03 64:0.02 72:0.01 73:0.01 89:0.03 99:0.84 )
    
    Best topcats
    (0.65,0.0)	Mathematics	( 65:0.33 99:0.65 )	(  )
    (0.54,0.0)	Physics	( 65:0.25 99:0.54 )	(  )
    (0.27,0.0)	Chemistry	( 91:0.43 99:0.27 )	(  )
    (0.01,0.12)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )	(  14:0.02 17:0.14 21:0.01 23:0.02 26:0.07 27:0.01 28:0.01 31:0.02 42:0.02 47:0.02 59:0.01 65:0.11 69:0.02 73:0.07 74:0.1 79:0.01 91:0.06 99:0.12 )
    
    Keywords
    theori:80.0 physic:60.0 mathemat:58.0 constel:47.0 statist:46.0 scienc:25.0 system:25.0 analysi:25.0 comput:24.0 mathematician:22.0 number:22.0 algorithm:22.0 electr:22.0 optic:21.0 quantum:20.0
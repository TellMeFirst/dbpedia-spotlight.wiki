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
** I am currently clustering again, but this time with 100 clusters, I will post the results on 13/06/12.**  
  
    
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
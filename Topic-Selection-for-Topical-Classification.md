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
What I actually did to extract a category corpus was the following. For each occ in from extracted occs, I took all categories of the mentioned resource and appended the context to the categories content. Like this I managed to extract for each dbpedia category a (huge) context string consisting of all occurences the category was indirectly mentioned in. After wordvector calculation and some cleaning, I managed to cluster the word vectors for each category with [LDA](http://en.wikipedia.org/wiki/Latent_Dirichlet_allocation). I utilized vowpal wabbit as library because it implements the fastest lda algorithm (online lda) there is in c++. Clustering took just a few hours on my laptop. I decided to calculate 100 clusters, where some of these can easily be merged afterwards.  
The results I found seem promising. I prepared my results by extracting the best representatives of each cluster. Keywords are extracted from the clusters typical categories.    
    
| Name |0|1|2|3|4|5|6|7|8|9|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Geography, Places  | Sports(American), Football, Baseball | Geography, Places | Sports, Wrestling | Nature, Fauna| Religion, Christianity | Sports, Cycling and golf | Nature, Fauna|  Nature, Fauna| History?(english people and houses) |    
| Pablo | Places | Sports, Baseball, Places, USA | Places, Canada | Sports, Wrestling | Nature, Fauna | Religion, Christianity | Sports, Cycling and golf | Nature, Fauna | Nature, Fauna | England, Society, History |    
  
| Name |10|11|12|13|14|15|16|17|18|19|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Gaming | Music (American) | Television and Radio | Military, War | Food | ?? Japan,Thailand | Sports, Baseball |  | Economy | History?(german people and houses) | Sports, Cricket | 
  
| Name |20|21|22|23|24|25|26|27|28|29|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Politics | Nature, Flora , (Fish) | Geography, Africa | Architecture, Arts, Museums | ??Russian Art, chess | Music, Jazz | Technology, Computers | Film | Business, Economy? | Geography, Places |   
  
| Name |30|31|32|33|34|35|36|37|38|39|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Magazine, Newspaper | International relations, (law?) | filipin and latin american people | History | California, Florida, Mexico | Science, Astronomy | Fiction, Poetry | Geography | British stuff | Automobiles |   
  
| Name |40|41|42|43|44|45|46|47|48|49|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Transportation, Aviation | Law (American) | Education | Sports, American | Sports, Football | Sports, Olympics | Sports, Horse racing | Law, Crime | Geography, Landforms | Irish stuff |   
  
| Name |50|51|52|53|54|55|56|57|58|59|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Sports, Football | Religion(Judaism), Isreal| Other | Geography, Places(America) | Fiction, comics | Music, Artists? | Geography, Places(Poland) | Film | Sports, Hockey | History |  
    
| Name |60|61|62|63|64|65|66|67|68|69|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk |  Geography, Places(India) | Military, navy | Music | Music(Rock) | History | Philosophy, Thought | History(Germany) | Sports(Motorsports) | Geography?, Places(England) | Military, Aviation |   
    
| Name |70|71|72|73|74|75|76|77|78|79|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Other, Film | Nature | Mythology | Education | Clothing | Sports(Boxing) | Music, Opera | Television | Film, Fiction | Language |   
    
| Name |80|81|82|83|84|85|86|87|88|89|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Sports(Tennis) | Latin amrican people | american people | Sports(Soccer) | Sports(Oceanian) | asian stuff, Other |  | Geography, Places(USA) | politics | british people, television | Artists(french, italien), Arts |
    
| Name |90|91|92|93|94|95|96|97|98|99|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| Dirk | Music(Rap) | Chemistry and Biology | Fiction(Japan) | Sports(Soccer) | Transportation | India and Pakistan? | Film(Actors) | Film(Actors,India)? | History(China)? | Mathematics |     
  
  
     
| Name | Missing topics | Comments |
| --- | --- | ---: |
| Dirk |  | |  

Results can be read as follows:  
`(probability for cluster i for **category**,  mean probability from **subcategories** for cluster i)  **Category**         (probability distribution of **category** over all clusters) 
   
**100 Clusters**

    ============Cluster 0============
    20 best categories
    (0.63,0.6)	Populated_places_in_Jefferson_County,_Arkansas	( 0:0.63 53:0.21 )
    (0.61,0.58)	Populated_places_in_Bonneville_County,_Idaho	( 0:0.61 48:0.15 )
    (0.61,0.57)	Quincy,_Illinois_micropolitan_area	( 0:0.61 53:0.21 )
    (0.58,0.59)	Populated_places_in_Sebastian_County,_Arkansas	( 0:0.58 53:0.14 )
    (0.55,0.58)	Populated_places_in_Kootenai_County,_Idaho	( 0:0.55 48:0.12 53:0.17 75:0.11 )
    (0.64,0.45)	Micropolitan_areas_of_South_Dakota	( 0:0.64 53:0.11 )
    (0.58,0.51)	Micropolitan_areas_of_Kansas	( 0:0.58 )
    (0.5,0.57)	Populated_places_in_Allen_County,_Indiana	( 0:0.5 53:0.21 )
    (0.54,0.52)	Populated_places_in_Nez_Perce_County,_Idaho	( 0:0.54 48:0.26 )
    (0.52,0.53)	Populated_places_in_Faulkner_County,_Arkansas	( 0:0.52 53:0.35 )
    (0.46,0.58)	Populated_places_in_Jefferson_County,_Indiana	( 0:0.46 53:0.39 )
    (0.57,0.45)	Micropolitan_areas_of_Illinois	( 0:0.57 53:0.11 )
    (0.5,0.52)	Populated_places_in_Cowlitz_County,_Washington	( 0:0.5 48:0.15 )
    (0.43,0.58)	Populated_places_in_Lawrence_County,_Indiana	( 0:0.43 53:0.4 )
    (0.58,0.43)	Populated_places_in_Benton_County,_Washington	( 0:0.58 )
    (0.5,0.5)	Populated_places_in_Pulaski_County,_Arkansas	( 0:0.5 )
    (0.52,0.47)	Metropolitan_areas_of_Montana	( 0:0.52 48:0.14 )
    (0.64,0.34)	Lincoln_County,_South_Dakota	( 0:0.64 53:0.11 )
    (0.58,0.4)	Micropolitan_areas_of_Arkansas	( 0:0.58 53:0.18 )
    (0.52,0.46)	Iowa_City_metropolitan_area	( 0:0.52 53:0.24 )
    
    Best topcats
    
    Keywords
    counti:1458.0 place:598.0 popul:550.0 illinoi:284.0 state:267.0 area:221.0 ohio:189.0 carolina:183.0 wisconsin:170.0 north:170.0 michigan:165.0 indiana:163.0 oregon:159.0 univ:158.0 washington:145.0 
    
    ============Cluster 1============
    20 best categories
    (0.95,0.92)	Detroit_Tigers_minor_league_affiliates	( 1:0.95 )
    (0.93,0.93)	Baltimore_Orioles_minor_league_affiliates	( 1:0.93 )
    (0.9,0.94)	Minnesota_Twins_minor_league_affiliates	( 1:0.9 )
    (0.88,0.94)	Milwaukee_Brewers_minor_league_affiliates	( 1:0.88 )
    (0.9,0.93)	Washington_Nationals_minor_league_affiliates	( 1:0.9 )
    (0.87,0.94)	Texas_Rangers_minor_league_affiliates	( 1:0.87 )
    (0.84,0.96)	Atlanta_Braves_minor_league_affiliates	( 1:0.84 )
    (0.91,0.88)	Boston_Red_Sox_minor_league_affiliates	( 1:0.91 )
    (0.9,0.89)	Baseball_leagues_in_Florida	( 1:0.9 )
    (0.96,0.82)	Defunct_baseball_leagues_in_the_United_States	( 1:0.96 )
    (0.96,0.83)	American_Association_%2820th_century%29	( 1:0.96 )
    (0.91,0.86)	Chicago_White_Sox_minor_league_affiliates	( 1:0.91 )
    (0.91,0.86)	Cincinnati_Reds_minor_league_affiliates	( 1:0.91 )
    (0.86,0.91)	Toronto_Blue_Jays_minor_league_affiliates	( 1:0.86 )
    (0.94,0.82)	St._Louis_Cardinals_minor_league_affiliates	( 1:0.94 )
    (0.87,0.87)	New_York_Mets_minor_league_affiliates	( 1:0.87 )
    (0.9,0.84)	Former_International_League_teams	( 1:0.9 )
    (0.93,0.8)	Former_Southern_League_baseball_teams	( 1:0.93 )
    (0.83,0.9)	Kansas_City_Royals_minor_league_affiliates	( 0:0.11 1:0.83 )
    (0.83,0.9)	Southern_League_baseball_teams	( 1:0.83 )
    
    Best topcats
    
    Keywords
    leagu:669.0 footbal:607.0 sport:562.0 team:467.0 baseb:393.0 venu:388.0 season:370.0 basketb:348.0 state:249.0 american:223.0 soccer:203.0 unit:195.0 nation:192.0 club:180.0 major:159.0 
    
    ============Cluster 2============
    20 best categories
    (0.69,0.56)	West_Island_municipalities_and_boroughs	( 2:0.69 42:0.12 )
    (0.76,0.46)	Quebec_federal_electoral_districts	( 2:0.76 87:0.17 )
    (0.58,0.63)	Saskatchewan_federal_electoral_districts	( 2:0.58 87:0.35 )
    (0.56,0.58)	Incorporated_places_in_C%C3%B4te-Nord	( 2:0.56 29:0.23 )
    (0.81,0.29)	Salaberry-de-Valleyfield	( 2:0.81 )
    (0.49,0.61)	Incorporated_places_in_Chaudi%C3%A8re-Appalaches	( 2:0.49 29:0.16 89:0.13 )
    (0.75,0.35)	Saint-Georges,_Quebec	( 2:0.75 94:0.11 )
    (0.48,0.61)	Boroughs_of_Montreal	( 2:0.48 94:0.25 )
    (0.67,0.42)	Ontario_provincial_electoral_districts	( 2:0.67 87:0.12 )
    (0.53,0.54)	Former_Montreal_boroughs	( 2:0.53 94:0.34 )
    (0.65,0.42)	Ontario_federal_electoral_districts	( 2:0.65 87:0.16 )
    (0.46,0.61)	Communities_in_Gloucester_County,_New_Brunswick	( 2:0.46 29:0.11 48:0.15 )
    (0.36,0.7)	Municipalities_in_Parry_Sound_District,_Ontario	( 2:0.36 48:0.15 53:0.13 94:0.18 )
    (0.5,0.54)	Municipalities_in_Northumberland_County,_Ontario	( 2:0.5 42:0.32 )
    (0.66,0.36)	Island_of_Montreal_municipalities	( 2:0.66 68:0.11 )
    (0.34,0.68)	Municipalities_in_Muskoka_District,_Ontario	( 2:0.34 48:0.18 53:0.13 94:0.17 )
    (0.74,0.27)	Politics_of_Gatineau	( 2:0.74 87:0.22 )
    (0.52,0.48)	Community_radio_stations_in_Canada	( 2:0.52 12:0.42 )
    (0.54,0.46)	Incorporated_places_in_Mauricie	( 2:0.54 29:0.25 )
    (0.34,0.66)	Populated_places_on_the_Saint_Lawrence_River	( 2:0.34 59:0.1 )
    
    Best topcats
    
    Keywords
    canada:285.0 ontario:205.0 canadian:186.0 quebec:115.0 counti:106.0 columbia:102.0 british:101.0 nova:100.0 scotia:100.0 district:99.0 from:87.0 new:86.0 peopl:77.0 region:75.0 parti:72.0 
    
    ============Cluster 3============
    20 best categories
    (0.98,0.99)	Japanese_promotions_teams_and_stables	( 3:0.98 )
    (0.96,0.97)	Professional_wrestling_match_types	( 3:0.96 )
    (0.94,0.97)	Irish_professional_wrestlers	( 3:0.94 )
    (0.97,0.93)	Wrestling_in_Florida	( 3:0.97 )
    (0.97,0.92)	Tag_team_wrestling_championships	( 3:0.97 )
    (0.94,0.93)	Heavyweight_wrestling_championships	( 3:0.94 )
    (0.9,0.97)	World_Championship_Wrestling_pay-per-view_events	( 3:0.9 )
    (0.96,0.9)	Tough_Enough_contestants	( 3:0.96 )
    (0.94,0.92)	Women%27s_professional_wrestling_championships	( 3:0.94 )
    (0.88,0.97)	Jim_Crockett_Promotions_shows	( 3:0.88 )
    (0.91,0.94)	Mexican_professional_wrestling_promotions	( 3:0.91 )
    (0.92,0.92)	Championship_Wrestling_from_Florida	( 3:0.92 )
    (0.9,0.94)	Wrestling_in_Tennessee	( 3:0.9 )
    (0.85,0.96)	History_of_professional_wrestling	( 3:0.85 59:0.1 )
    (0.86,0.94)	Ring_of_Honor	( 3:0.86 )
    (0.83,0.95)	Jim_Crockett_Promotions	( 3:0.83 )
    (0.91,0.87)	Professional_wrestling_in_Canada	( 3:0.91 )
    (0.85,0.89)	Italian_professional_wrestlers	( 3:0.85 )
    (0.75,0.97)	Continental_Wrestling_Association	( 1:0.15 3:0.75 )
    (0.79,0.94)	Indian_professional_wrestlers	( 3:0.79 97:0.19 )
    
    Best topcats
    
    Keywords
    wrestl:118.0 from:116.0 peopl:103.0 profess:91.0 wrestler:56.0 championship:51.0 american:35.0 counti:33.0 state:32.0 sportspeopl:28.0 promot:24.0 japan:20.0 alumni:20.0 new:20.0 wwe:19.0 
    
    ============Cluster 4============
    20 best categories
    (1.0,0.99)	Birds_of_Belize	( 4:1.0 )
    (0.99,1.0)	Birds_of_the_Amazon_Basin	( 4:0.99 )
    (0.98,1.0)	Birds_of_the_Guianas	( 4:0.98 )
    (0.96,0.99)	Birds_of_Hispaniola	( 4:0.96 )
    (0.92,0.99)	Birds_of_Guatemala	( 4:0.92 )
    (0.92,0.98)	Woodpeckers	( 4:0.92 )
    (0.92,0.97)	Birds_of_Venezuela	( 4:0.92 )
    (0.95,0.93)	Fauna_of_the_Lower_Colorado_River_Valley	( 4:0.95 )
    (0.93,0.95)	Native_birds_of_the_Southwestern_United_States	( 4:0.93 )
    (1.0,0.86)	Birds_of_the_Lesser_Antilles	( 4:1.0 )
    (0.87,0.97)	Birds_of_Central_America	( 4:0.87 8:0.11 )
    (0.93,0.86)	Birds_of_the_Greater_Antilles	( 4:0.93 )
    (0.85,0.87)	Native_birds_of_the_Eastern_United_States	( 4:0.85 8:0.15 )
    (0.71,1.0)	Buntings	( 4:0.71 8:0.28 )
    (0.77,0.9)	Birds_of_the_Caribbean	( 4:0.77 8:0.22 )
    (0.83,0.82)	Birds_of_Mexico	( 4:0.83 8:0.13 )
    (0.78,0.86)	North_American_migratory_birds	( 4:0.78 8:0.21 )
    (0.98,0.66)	Arini	( 4:0.98 )
    (1.0,0.63)	Parulidae	( 4:1.0 )
    (0.97,0.54)	Estrildidae	( 4:0.97 )
    
    Best topcats
    
    Keywords
    bird:164.0 fauna:41.0 anim:29.0 describ:29.0 state:19.0 unit:18.0 nativ:16.0 mexico:15.0 endem:12.0 american:9.0 symbol:9.0 desert:8.0 speci:8.0 north:8.0 island:8.0 
    
    ============Cluster 5============
    20 best categories
    (0.97,0.87)	African_popes	( 5:0.97 )
    (0.77,0.95)	Society_of_St._Pius_X	( 5:0.77 )
    (0.73,0.98)	1st-century_bishops	( 5:0.73 64:0.12 72:0.12 )
    (0.97,0.72)	Congregation_for_Divine_Worship_and_the_Discipline_of_the_Sacraments	( 5:0.97 )
    (0.84,0.84)	Catalan_saints	( 5:0.84 )
    (0.72,0.95)	Tridentine_Mass	( 5:0.72 74:0.17 )
    (0.77,0.9)	3rd-century_bishops	( 5:0.77 64:0.13 )
    (0.85,0.8)	Lists_of_popes,_primates,_and_patriarchs	( 5:0.85 )
    (0.88,0.77)	Dioceses_established_in_the_1st_century	( 5:0.88 )
    (0.88,0.75)	Congregation_for_the_Doctrine_of_the_Faith	( 5:0.88 31:0.11 )
    (0.82,0.82)	Persian_saints	( 5:0.82 )
    (0.9,0.72)	Josephite_sects_in_the_Latter_Day_Saint_movement	( 5:0.9 )
    (0.85,0.77)	Syrian_bishops	( 5:0.85 )
    (0.68,0.94)	2nd-century_bishops	( 5:0.68 72:0.22 )
    (0.77,0.84)	Roman_Catholic_Apostolic_Vicariates	( 5:0.77 )
    (0.77,0.8)	Papal_elections	( 5:0.77 87:0.16 )
    (0.78,0.78)	Portuguese_saints	( 5:0.78 )
    (0.82,0.74)	Syriac_Orthodox_Church_bishops	( 5:0.82 )
    (0.77,0.79)	3rd-century_Christian_saints	( 5:0.77 64:0.11 )
    (0.9,0.64)	Congregation_for_the_Evangelization_of_Peoples	( 5:0.9 )
    
    Best topcats
    (0.2,0.02)	Belief	( 5:0.2 47:0.14 65:0.48 )
    (0.09,0.07)	Religion	( 65:0.48 72:0.34 )
    
    Keywords
    church:487.0 christian:487.0 cathol:444.0 centuri:397.0 roman:380.0 religi:246.0 saint:243.0 establish:235.0 bishop:192.0 organ:177.0 peopl:148.0 from:103.0 dai:102.0 archbishop:97.0 dioc:87.0 
    
    ============Cluster 6============
    20 best categories
    (0.99,0.99)	2010_in_road_cycling	( 6:0.99 )
    (0.99,0.99)	2009_UCI_World_Ranking	( 6:0.99 )
    (0.98,0.98)	Cycle_races_in_Denmark	( 6:0.98 )
    (0.97,0.98)	Cycle_races_in_Australia	( 6:0.97 )
    (0.96,0.99)	2011_in_road_cycling	( 6:0.96 )
    (0.95,0.98)	2008_in_road_cycling	( 6:0.95 )
    (0.92,0.99)	UCI_World_Ranking	( 6:0.92 )
    (0.96,0.95)	Kazakhstani_cyclists	( 6:0.96 )
    (0.91,0.99)	2009_in_road_cycling	( 6:0.91 )
    (0.91,0.99)	2007_in_road_cycling	( 6:0.91 )
    (0.94,0.96)	Cycle_races_in_Poland	( 6:0.94 )
    (0.98,0.89)	British_Tour_de_France_stage_winners	( 6:0.98 )
    (0.99,0.89)	Tour_de_Suisse	( 6:0.99 )
    (0.9,0.97)	Luxembourgian_cyclists	( 6:0.9 )
    (0.99,0.88)	Vuelta_a_Espa%C3%B1a	( 6:0.99 )
    (0.83,0.99)	2006_in_road_cycling	( 6:0.83 81:0.14 )
    (0.94,0.84)	UCI_ProTour	( 6:0.94 )
    (0.84,0.93)	Russian_cyclists	( 6:0.84 )
    (0.9,0.87)	Cycle_races_in_Malaysia	( 6:0.9 )
    (0.97,0.8)	Giro_d%27Italia	( 6:0.97 )
    
    Best topcats
    
    Keywords
    golf:98.0 tour:97.0 cyclist:90.0 golfer:85.0 cycl:78.0 from:76.0 franc:68.0 peopl:64.0 race:62.0 olymp:41.0 event:40.0 winner:39.0 motorcycl:36.0 championship:36.0 sport:34.0 
    
    ============Cluster 7============
    20 best categories
    (0.99,0.99)	Viverrids	( 7:0.99 )
    (0.98,0.99)	Rhinolophidae	( 7:0.98 )
    (0.99,0.98)	Mustelinae	( 7:0.99 )
    (0.98,0.99)	Alcelaphinae	( 7:0.98 )
    (0.98,0.99)	True_antelopes	( 7:0.98 )
    (0.99,0.98)	Vesper_bats	( 7:0.99 )
    (0.98,0.98)	Deomyine_rodents	( 7:0.98 )
    (0.94,0.98)	Mammals_of_Burma	( 7:0.94 )
    (0.94,0.98)	Mammals_of_Vietnam	( 7:0.94 )
    (0.94,0.98)	Mammals_of_Cambodia	( 7:0.94 )
    (0.96,0.96)	Anomaluromorpha	( 7:0.96 )
    (0.92,1.0)	Fauna_of_the_Republic_of_Ireland	( 7:0.92 )
    (0.94,0.97)	Voles_and_lemmings	( 7:0.94 )
    (0.93,0.98)	Mammals_of_Laos	( 7:0.93 )
    (0.94,0.96)	Muridae	( 7:0.94 )
    (0.93,0.96)	Mammals_of_New_Guinea	( 7:0.93 )
    (0.96,0.92)	Mammals_of_South_Asia	( 7:0.96 )
    (0.99,0.88)	Pantherinae	( 7:0.99 )
    (0.91,0.94)	Mammals_of_Thailand	( 7:0.91 )
    (0.9,0.95)	Fauna_of_West_Africa	( 7:0.9 )
    
    Best topcats
    
    Keywords
    mammal:188.0 fauna:127.0 anim:106.0 describ:86.0 reptil:56.0 prehistor:29.0 extinct:26.0 australia:21.0 rodent:19.0 unit:19.0 breed:17.0 dog:16.0 africa:16.0 america:15.0 state:15.0 
    
    ============Cluster 8============
    20 best categories
    (1.0,1.0)	Merginae	( 8:1.0 )
    (1.0,1.0)	Gulls	( 8:1.0 )
    (0.99,0.99)	Oxyurinae	( 8:0.99 )
    (0.98,1.0)	Birds_of_Japan	( 8:0.98 )
    (0.98,0.99)	Aegypiinae	( 8:0.98 )
    (0.98,0.98)	Arctic_birds	( 8:0.98 )
    (0.96,0.99)	Meropidae	( 8:0.96 )
    (0.99,0.96)	Birds_of_Korea	( 8:0.99 )
    (0.96,0.99)	Vanellinae	( 8:0.96 )
    (0.99,0.95)	Birds_of_Eurasia	( 8:0.99 )
    (0.96,0.94)	Birds_of_Southeast_Asia	( 8:0.96 )
    (1.0,0.87)	Scolopacidae	( 8:1.0 )
    (0.94,0.9)	Birds_of_Asia	( 8:0.94 )
    (0.95,0.86)	Birds_of_Tasmania	( 8:0.95 )
    (0.84,0.96)	Waterfowl	( 8:0.84 21:0.12 )
    (0.95,0.76)	Birds_of_New_Guinea	( 8:0.95 )
    (0.94,0.78)	Sternidae	( 8:0.94 )
    (1.0,0.68)	Wading_birds	( 8:1.0 )
    (1.0,0.67)	Shorebirds	( 8:1.0 )
    (0.96,0.69)	Ardeidae	( 8:0.96 )
    
    Best topcats
    
    Keywords
    bird:150.0 anim:72.0 describ:63.0 fauna:43.0 island:33.0 new:10.0 nation:8.0 speci:8.0 nativ:8.0 unit:8.0 symbol:8.0 south:7.0 western:7.0 state:7.0 australia:6.0 
    
    ============Cluster 9============
    20 best categories
    (0.99,0.98)	Earls_of_Norfolk	( 9:0.99 )
    (0.96,0.97)	Dukes_of_Buckingham	( 9:0.96 )
    (0.91,0.99)	People_executed_under_the_Plantagenets	( 9:0.91 )
    (0.89,0.99)	House_of_York	( 9:0.89 )
    (0.97,0.91)	Barons_Russel	( 9:0.97 )
    (0.96,0.9)	Earls_of_Rutland_%281525%29	( 9:0.96 )
    (0.93,0.9)	Manners_family	( 9:0.93 )
    (0.85,0.99)	Lord_High_Treasurers	( 9:0.85 38:0.1 )
    (0.99,0.83)	Beaufort_family	( 9:0.99 )
    (0.96,0.86)	Earls_or_mormaers_of_Lennox	( 9:0.96 )
    (0.87,0.94)	Clan_Scott	( 9:0.87 )
    (0.84,0.96)	Seymour_family	( 9:0.84 38:0.14 )
    (0.78,0.99)	House_of_Lancaster	( 9:0.78 )
    (0.88,0.87)	Women_of_the_Tudor_period	( 9:0.88 )
    (0.76,0.98)	English_admirals	( 9:0.76 61:0.1 )
    (0.97,0.77)	People_from_Woodstock,_Oxfordshire	( 9:0.97 )
    (0.9,0.84)	Howard_family_%28English_aristocracy%29	( 9:0.9 )
    (0.87,0.86)	Popish_Plot	( 9:0.87 )
    (0.99,0.74)	English_duchesses_by_marriage	( 9:0.99 )
    (0.77,0.96)	English_knights	( 9:0.77 )
    
    Best topcats
    
    Keywords
    peopl:298.0 centuri:198.0 english:174.0 england:168.0 from:160.0 famili:106.0 scotland:104.0 hou:100.0 histori:91.0 scottish:89.0 british:88.0 lord:83.0 earl:72.0 duke:72.0 lieuten:64.0 
    
    ============Cluster 10============
    20 best categories
    (0.99,0.99)	NEC_consoles	( 10:0.99 )
    (0.99,0.92)	Falling_block_puzzle_games	( 10:0.99 )
    (0.91,0.97)	Sega_consoles	( 10:0.91 )
    (0.9,0.98)	Karting_games	( 10:0.9 )
    (0.89,0.98)	Mario_platform_games	( 10:0.89 )
    (0.97,0.9)	Nintendo_3DS	( 10:0.97 )
    (0.91,0.95)	Game_Boy_consoles	( 10:0.91 )
    (0.93,0.93)	Insomniac_Games	( 10:0.93 )
    (0.97,0.89)	Hideo_Kojima_games	( 10:0.97 )
    (0.99,0.86)	TurboGrafx-16	( 10:0.99 )
    (0.89,0.96)	Fixed_shooters	( 10:0.89 )
    (0.89,0.96)	Raven_Software_games	( 10:0.89 )
    (0.95,0.89)	Competitive/Cooperative_online_role-playing_games	( 10:0.95 )
    (0.9,0.93)	Artillery_video_games	( 10:0.9 )
    (0.97,0.87)	Forgotten_Realms_video_games	( 10:0.97 )
    (0.92,0.92)	Sega_divisions_and_subsidiaries	( 10:0.92 )
    (0.97,0.86)	Intelligent_Systems_games	( 10:0.97 )
    (0.93,0.9)	Futuristic_racing_games	( 10:0.93 )
    (0.88,0.95)	Fantasy_sports_video_games	( 1:0.1 10:0.88 )
    (0.9,0.92)	Atari_Jaguar_games	( 10:0.9 )
    
    Best topcats
    (0.46,0.13)	Gaming	( 10:0.46 27:0.2 )
    
    Keywords
    game:1220.0 video:497.0 set:103.0 softwar:69.0 compani:59.0 base:51.0 seri:48.0 nintendo:46.0 plai:39.0 role:34.0 develop:33.0 war:32.0 entertain:30.0 cancel:30.0 system:29.0 
    
    ============Cluster 11============
    20 best categories
    (0.73,0.74)	Western_swing_performers	( 11:0.73 )
    (0.73,0.67)	American_country_songwriters	( 11:0.73 62:0.15 )
    (0.6,0.67)	American_country_rock_musicians	( 11:0.6 55:0.15 62:0.12 )
    (0.59,0.66)	Garth_Brooks_songs	( 11:0.59 62:0.39 )
    (0.61,0.6)	American_country_singers	( 11:0.61 62:0.13 )
    (0.62,0.58)	People_from_Pike_County,_Kentucky	( 11:0.62 62:0.27 )
    (0.56,0.62)	Rockabilly_musicians	( 11:0.56 62:0.1 63:0.19 )
    (0.64,0.54)	American_blues_musicians	( 11:0.64 25:0.11 )
    (0.54,0.63)	Grateful_Dead	( 11:0.54 63:0.28 )
    (0.7,0.46)	American_country_musicians	( 11:0.7 62:0.1 )
    (0.54,0.62)	Gospel_music_groups	( 5:0.11 11:0.54 63:0.14 )
    (0.51,0.62)	Eric_Clapton_songs	( 11:0.51 62:0.47 )
    (0.49,0.63)	Musicians_from_Arkansas	( 11:0.49 25:0.14 )
    (0.56,0.55)	People_from_Humphreys_County,_Mississippi	( 11:0.56 43:0.16 62:0.18 )
    (0.53,0.58)	Merle_Haggard_songs	( 11:0.53 62:0.45 )
    (0.55,0.55)	Robert_Johnson_songs	( 11:0.55 62:0.4 )
    (0.55,0.55)	Musicians_from_Oklahoma	( 11:0.55 25:0.13 62:0.1 )
    (0.57,0.53)	Folk_musicians_from_Chicago,_Illinois	( 11:0.57 27:0.18 62:0.12 )
    (0.54,0.54)	Canadian_country_songwriters	( 11:0.54 82:0.24 )
    (0.56,0.52)	American_mandolinists	( 11:0.56 55:0.12 )
    
    Best topcats
    
    Keywords
    song:428.0 from:260.0 peopl:192.0 american:143.0 counti:139.0 member:138.0 musician:131.0 written:129.0 record:107.0 artist:102.0 album:96.0 music:87.0 blue:78.0 singer:56.0 mississippi:54.0 
    
    ============Cluster 12============
    20 best categories
    (0.96,0.75)	Retro_Television_Network	( 12:0.96 )
    (0.85,0.75)	Television_stations_in_New_Zealand	( 12:0.85 84:0.1 )
    (0.83,0.73)	Satellite_radio	( 12:0.83 )
    (0.94,0.62)	Classic_country_radio_stations	( 12:0.94 )
    (0.85,0.71)	The_WB_network_affiliates	( 0:0.11 12:0.85 )
    (0.87,0.66)	HD_Radio	( 12:0.87 )
    (0.78,0.75)	Television_stations_in_British_Columbia	( 2:0.19 12:0.78 )
    (0.79,0.73)	Television_channels_in_Sweden	( 12:0.79 )
    (0.77,0.74)	Defunct_radio_networks_in_the_United_States	( 12:0.77 )
    (0.93,0.58)	CBS_Radio_networks	( 12:0.93 )
    (0.72,0.79)	Alternative_radio	( 12:0.72 )
    (0.83,0.68)	English-language_television_stations_in_the_United_Kingdom	( 12:0.83 77:0.11 )
    (0.75,0.75)	24-hour_television_news_channels_in_the_United_Kingdom	( 12:0.75 )
    (0.81,0.68)	Cable_television_in_Canada	( 12:0.81 )
    (0.84,0.66)	CNBC	( 12:0.84 )
    (0.89,0.6)	Sirius_XM_Radio	( 12:0.89 )
    (0.86,0.62)	Conservative_talk_radio	( 12:0.86 82:0.11 )
    (0.75,0.73)	Television_stations_in_Denmark	( 12:0.75 )
    (0.76,0.72)	Telemundo_network_affiliates	( 12:0.76 34:0.17 )
    (0.72,0.75)	Defunct_Canadian_television_channels	( 12:0.72 )
    
    Best topcats
    
    Keywords
    station:765.0 televi:718.0 radio:635.0 channel:253.0 unit:217.0 media:183.0 state:179.0 establish:170.0 network:155.0 new:136.0 broadcast:134.0 compani:110.0 seri:86.0 canada:68.0 american:64.0 
    
    ============Cluster 13============
    20 best categories
    (0.91,0.97)	Military_units_and_formations_of_France_in_World_War_I	( 13:0.91 )
    (0.93,0.91)	Battle_of_Central_Europe	( 13:0.93 )
    (0.9,0.88)	Divisions_of_the_Indian_Army	( 13:0.9 )
    (0.9,0.88)	British_World_War_II_divisions	( 13:0.9 )
    (0.84,0.93)	Cavalry_regiments_of_the_United_States_Army	( 13:0.84 )
    (0.9,0.86)	Divisions_of_the_United_States_Army	( 13:0.9 )
    (0.85,0.89)	Infantry_divisions_of_Germany	( 13:0.85 )
    (0.92,0.8)	Current_Brigades_of_the_British_Army	( 13:0.92 )
    (0.88,0.82)	Corps_of_the_United_States_Army	( 13:0.88 )
    (0.92,0.77)	Airborne_divisions_of_the_United_States_Army	( 13:0.92 )
    (0.78,0.91)	1914_in_France	( 13:0.78 59:0.11 )
    (0.79,0.85)	Infantry_units_and_formations_of_the_United_States_Marine_Corps	( 13:0.79 61:0.15 )
    (0.83,0.79)	Corps_of_the_British_Army	( 2:0.14 13:0.83 )
    (0.89,0.73)	Maryland_Campaign_of_the_American_Civil_War	( 13:0.89 )
    (0.84,0.77)	Ypres_Salient	( 13:0.84 )
    (0.86,0.76)	Corps_of_Germany_in_World_War_II	( 13:0.86 66:0.1 )
    (0.98,0.62)	Military_units_and_formations_of_the_Crimean_War	( 13:0.98 )
    (0.76,0.84)	History_of_Kharkiv	( 13:0.76 66:0.15 )
    (0.76,0.84)	Military_units_and_formations_of_the_British_Army_in_World_War_II	( 13:0.76 59:0.12 )
    (0.88,0.71)	Pennsylvania_Civil_War_regiments	( 13:0.88 )
    
    Best topcats
    (0.24,0.16)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )
    
    Keywords
    war:957.0 militari:767.0 unit:546.0 world:376.0 battl:305.0 state:289.0 armi:270.0 american:234.0 involv:233.0 civil:185.0 format:184.0 personnel:166.0 histori:152.0 british:142.0 peopl:125.0 
    
    ============Cluster 14============
    20 best categories
    (0.99,0.97)	Tomato_products	( 14:0.99 )
    (0.98,0.97)	Cold_cut	( 14:0.98 )
    (0.97,0.96)	Veal	( 14:0.97 )
    (0.95,0.96)	Eggplants	( 14:0.95 )
    (0.97,0.94)	Macedonian_cuisine	( 14:0.97 )
    (0.97,0.94)	Chinese_condiments	( 14:0.97 )
    (0.97,0.94)	Dried_foods	( 14:0.97 )
    (0.97,0.94)	Charcuterie	( 14:0.97 )
    (0.95,0.95)	Spanish_sausages	( 14:0.95 )
    (0.97,0.93)	Legume_dishes	( 14:0.97 )
    (0.95,0.94)	Tortilla	( 14:0.95 )
    (0.97,0.92)	French_desserts	( 14:0.97 )
    (0.93,0.95)	Fish_dishes	( 14:0.93 )
    (0.93,0.95)	Unleavened_breads	( 14:0.93 )
    (0.94,0.94)	Egg_dishes	( 14:0.94 )
    (0.91,0.95)	Dried_meat	( 14:0.91 )
    (0.95,0.91)	Savoury_pies	( 14:0.95 )
    (0.91,0.94)	Levantine_cuisine	( 14:0.91 )
    (0.91,0.94)	Flatbreads	( 14:0.91 )
    (0.91,0.93)	Afghan_cuisine	( 14:0.91 )
    
    Best topcats
    
    Keywords
    cuisin:219.0 food:110.0 brand:78.0 flora:65.0 wine:49.0 restaur:45.0 unit:38.0 compani:35.0 product:30.0 dish:29.0 origin:28.0 state:26.0 beverag:24.0 name:21.0 beer:20.0 
    
    ============Cluster 15============
    20 best categories
    (0.84,0.84)	Football_clubs_in_Tokyo	( 15:0.84 50:0.14 )
    (0.83,0.8)	Football_leagues_in_Japan	( 15:0.83 50:0.16 )
    (0.46,0.85)	Nippon_Telegraph_and_Telephone	( 15:0.46 26:0.14 28:0.25 )
    (0.79,0.51)	Bay_of_Bangkok	( 15:0.79 )
    (0.77,0.52)	J._League_clubs	( 15:0.77 50:0.2 )
    (0.77,0.51)	Japanese_football_clubs	( 15:0.77 50:0.2 )
    (0.62,0.64)	Cities_in_Miyazaki_Prefecture	( 15:0.62 40:0.11 94:0.12 )
    (0.8,0.41)	Japan_Professional_Football_League	( 15:0.8 50:0.2 )
    (0.89,0.32)	Sport_in_Kanagawa_Prefecture	( 15:0.89 )
    (0.44,0.75)	Emperor%27s_Cup	( 15:0.44 50:0.45 )
    (0.6,0.56)	Cities_in_Kumamoto_Prefecture	( 15:0.6 94:0.18 )
    (0.52,0.63)	Ch%C5%ABgoku_region	( 15:0.52 59:0.13 94:0.11 )
    (0.89,0.24)	Ventforet_Kofu	( 15:0.89 )
    (0.37,0.76)	J._League_Cup	( 15:0.37 50:0.58 )
    (0.69,0.42)	Defunct_football_competitions_in_Japan	( 15:0.69 50:0.3 )
    (0.59,0.51)	Cities_in_Ishikawa_Prefecture	( 15:0.59 )
    (0.59,0.49)	Cities_in_Okayama_Prefecture	( 15:0.59 94:0.11 )
    (0.87,0.21)	Cerezo_Osaka	( 15:0.87 50:0.12 )
    (0.92,0.16)	Shonan_Bellmare	( 15:0.92 )
    (0.52,0.54)	Bridges_in_Thailand	( 15:0.52 94:0.33 )
    
    Best topcats
    
    Keywords
    prefectur:186.0 japan:119.0 citi:61.0 provinc:47.0 thailand:40.0 footbal:38.0 railwai:38.0 municip:37.0 tokyo:35.0 region:35.0 transport:34.0 line:34.0 leagu:33.0 thai:30.0 player:30.0 
    
    ============Cluster 16============
    20 best categories
    (0.93,0.99)	Cleveland_Spiders_players	( 16:0.93 )
    (0.98,0.94)	Tampa_Bay_Rays_coaches	( 16:0.98 )
    (0.93,0.97)	Milwaukee_Brewers_players	( 16:0.93 )
    (0.92,0.97)	St._Louis_Browns_players	( 16:0.92 )
    (0.94,0.95)	Osaka_Kintetsu_Buffaloes_players	( 16:0.94 )
    (0.93,0.96)	Texas_Rangers_players	( 16:0.93 )
    (0.9,0.99)	Texas_Rangers_coaches	( 16:0.9 )
    (0.91,0.97)	Cincinnati_Reds_players	( 16:0.91 )
    (0.94,0.94)	Washington_Nationals_players	( 16:0.94 )
    (0.94,0.94)	Akron_Aeros_players	( 16:0.94 )
    (0.92,0.95)	Louisville_Colonels_players	( 16:0.92 )
    (0.92,0.96)	Cleveland_Indians_players	( 16:0.92 )
    (0.93,0.94)	Tampa_Bay_Rays_players	( 16:0.93 )
    (0.95,0.9)	Los_Angeles_Angels_of_Anaheim_coaches	( 16:0.95 )
    (0.95,0.9)	Major_League_Baseball_infielders	( 16:0.95 )
    (0.9,0.95)	Cincinnati_Reds_coaches	( 16:0.9 )
    (0.88,0.95)	Houston_Astros_coaches	( 16:0.88 )
    (0.91,0.92)	Baltimore_Orioles_players	( 16:0.91 )
    (0.9,0.93)	St._Louis_Cardinals_players	( 16:0.9 )
    (0.88,0.94)	New_York_Yankees_players	( 16:0.88 )
    
    Best topcats
    
    Keywords
    player:1446.0 baseb:398.0 from:254.0 peopl:178.0 leagu:162.0 counti:89.0 manag:84.0 major:74.0 coach:74.0 red:67.0 citi:62.0 state:61.0 sox:59.0 new:55.0 angel:50.0 
    
    ============Cluster 17============
    20 best categories
    (0.91,0.83)	Production_and_organizations	( 17:0.91 )
    (0.78,0.89)	Renewable_resources	( 17:0.78 )
    (0.71,0.95)	Inflation	( 17:0.71 59:0.12 )
    (0.78,0.87)	Production_economics	( 17:0.78 65:0.1 )
    (0.97,0.6)	Electricity_economics	( 17:0.97 )
    (0.78,0.79)	Fundamental_analysis	( 17:0.78 28:0.18 )
    (0.73,0.82)	Economic_efficiency	( 17:0.73 65:0.19 )
    (0.82,0.68)	Basic_financial_concepts	( 17:0.82 )
    (0.73,0.76)	Fixed_income_market	( 17:0.73 28:0.25 )
    (0.97,0.51)	Resource_economics	( 17:0.97 )
    (0.88,0.59)	Management_accounting	( 17:0.88 )
    (0.93,0.53)	Sustainable_energy	( 17:0.93 )
    (0.77,0.67)	Macroeconomic_policy	( 17:0.77 31:0.13 )
    (0.79,0.64)	Renewable_energy_technology	( 17:0.79 )
    (0.78,0.65)	Bioenergy	( 14:0.15 17:0.78 )
    (0.69,0.74)	Income_taxes	( 17:0.69 31:0.1 )
    (0.62,0.81)	Carbon_finance	( 17:0.62 31:0.3 )
    (0.75,0.67)	Fixed_income_securities	( 17:0.75 28:0.24 )
    (0.99,0.43)	Economics_of_primary_sector_industries	( 17:0.99 )
    (0.79,0.61)	Financial_risk	( 17:0.79 28:0.13 )
    
    Best topcats
    (0.38,0.21)	Business	( 17:0.38 28:0.11 31:0.12 )
    (0.35,0.12)	Technology	( 17:0.35 26:0.24 65:0.18 )
    (0.41,0.06)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )
    (0.31,0.14)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.24,0.12)	Health	( 17:0.24 91:0.38 )
    (0.28,0.08)	Architecture	( 17:0.28 23:0.33 74:0.17 )
    (0.16,0.11)	Nature	( 17:0.16 48:0.2 72:0.22 )
    (0.13,0.08)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )
    (0.13,0.07)	Society	( 17:0.13 31:0.31 65:0.29 )
    (0.13,0.05)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    (0.1,0.07)	Thought	( 65:0.59 )
    (0.13,0.04)	Automobiles	( 17:0.13 39:0.39 74:0.17 )
    (0.06,0.07)	Chemistry	( 91:0.43 99:0.27 )
    (0.06,0.06)	Biology	( 65:0.21 91:0.3 )
    
    Keywords
    unit:166.0 state:126.0 econom:102.0 environ:74.0 energi:74.0 power:58.0 law:55.0 nuclear:44.0 economi:42.0 financ:38.0 compani:36.0 kingdom:35.0 technolog:35.0 water:34.0 currenc:33.0 
    
    ============Cluster 18============
    20 best categories
    (1.0,0.99)	House_of_Salm	( 18:1.0 )
    (0.97,0.97)	Dukes_of_Baden	( 18:0.97 )
    (0.93,0.97)	House_of_Schleswig-Holstein-Sonderburg-Beck	( 18:0.93 )
    (0.98,0.91)	Sicilian_princesses	( 18:0.98 )
    (0.98,0.91)	Neapolitan_princesses	( 18:0.98 )
    (0.94,0.95)	Saxon_princes	( 18:0.94 )
    (0.9,0.98)	House_of_Waldeck	( 18:0.9 )
    (0.91,0.96)	Counts_Palatine_of_Neuburg	( 18:0.91 )
    (0.89,0.98)	Counts_of_Oldenburg	( 18:0.89 )
    (0.91,0.95)	Dukes_of_J%C3%BClich	( 18:0.91 )
    (0.88,0.93)	Dukes_of_W%C3%BCrttemberg	( 18:0.88 )
    (0.82,0.99)	Lower_Rhenish-Westphalian_Circle	( 18:0.82 59:0.12 )
    (0.9,0.9)	House_of_Mecklenburg	( 18:0.9 )
    (0.89,0.89)	Princes_of_Cond%C3%A9	( 18:0.89 )
    (0.93,0.85)	Electors_of_Bavaria	( 18:0.93 )
    (0.84,0.93)	Royal_consorts_of_Prussia	( 18:0.84 )
    (0.83,0.93)	Princes_of_Lorraine	( 18:0.83 )
    (0.99,0.78)	Upper_Saxon_Circle	( 18:0.99 )
    (0.77,0.98)	States_and_territories_established_in_1569	( 18:0.77 59:0.16 )
    (0.97,0.78)	House_of_Gl%C3%BCcksburg	( 18:0.97 )
    
    Best topcats
    
    Keywords
    peopl:305.0 order:150.0 from:147.0 hou:142.0 centuri:103.0 war:102.0 princ:102.0 duke:100.0 grand:97.0 princess:66.0 histori:61.0 descent:58.0 burial:56.0 german:54.0 roman:50.0 
    
    ============Cluster 19============
    20 best categories
    (0.94,0.95)	Cricket_lists	( 19:0.94 )
    (0.9,0.96)	Northamptonshire_cricketers	( 19:0.9 )
    (0.89,0.96)	Indian_Premier_League_cricketers	( 19:0.89 )
    (0.89,0.94)	Warwickshire_cricketers	( 19:0.89 )
    (0.89,0.95)	Cricketers_who_have_played_for_more_than_one_international_team	( 19:0.89 )
    (0.86,0.95)	Essex_cricketers	( 19:0.86 )
    (0.85,0.97)	Lancashire_cricketers	( 19:0.85 )
    (0.89,0.91)	English_cricket_in_the_20th_century	( 19:0.89 )
    (0.86,0.94)	Queensland_cricketers	( 19:0.86 )
    (0.9,0.89)	Leicestershire_cricketers	( 19:0.9 )
    (0.85,0.94)	Derbyshire_cricketers	( 19:0.85 )
    (0.97,0.82)	Cricket_scoring	( 19:0.97 )
    (0.87,0.92)	Sri_Lankan_cricketers	( 19:0.87 )
    (0.86,0.93)	The_Invincibles_%28cricket%29	( 19:0.86 )
    (0.89,0.9)	Gloucestershire_cricketers	( 19:0.89 )
    (0.94,0.85)	Derbyshire_County_Cricket_Club	( 19:0.94 )
    (0.84,0.94)	Australian_cricket_captains	( 19:0.84 )
    (0.84,0.94)	Cornwall_County_Cricket_Club	( 19:0.84 )
    (0.93,0.84)	Cricket_administration_in_England	( 19:0.93 )
    (0.82,0.95)	Australia_One_Day_International_cricketers	( 19:0.82 )
    
    Best topcats
    
    Keywords
    cricket:663.0 sport:100.0 peopl:89.0 intern:83.0 from:79.0 england:53.0 club:47.0 south:45.0 team:45.0 australia:37.0 english:37.0 indian:37.0 captain:35.0 test:33.0 counti:32.0 
    
    ============Cluster 20============
    20 best categories
    (0.94,0.98)	Government_ministers_of_Georgia_%28country%29	( 20:0.94 )
    (0.96,0.87)	Communism_in_Albania	( 20:0.96 )
    (0.94,0.88)	Albanian_communists	( 20:0.94 )
    (0.86,0.92)	Leaders_of_political_parties_in_Cyprus	( 20:0.86 )
    (0.88,0.89)	Prime_Ministers_of_the_Russian_Federation	( 20:0.88 )
    (0.89,0.88)	Heads_of_state_of_Tajikistan	( 20:0.89 )
    (0.92,0.82)	Georgian_Communist_Party_politicians	( 20:0.92 )
    (0.91,0.83)	Communism_in_Bulgaria	( 20:0.91 )
    (0.85,0.89)	Estonian_diplomats	( 20:0.85 66:0.12 )
    (0.76,0.97)	Members_of_the_National_Assembly_of_Azerbaijan	( 20:0.76 )
    (0.92,0.8)	Government_ministers_of_Kazakhstan	( 20:0.92 )
    (0.92,0.78)	Chechen_politicians	( 20:0.92 )
    (0.83,0.84)	Secession_in_Russia	( 20:0.83 59:0.11 )
    (0.91,0.75)	People_from_Sukhumi_District	( 20:0.91 )
    (0.86,0.77)	Presidency_of_the_Hellenic_Republic	( 20:0.86 )
    (0.74,0.89)	Finance_ministers_of_Russia	( 20:0.74 24:0.12 )
    (0.66,0.94)	Azerbaijani_communists	( 20:0.66 27:0.15 76:0.12 )
    (0.76,0.77)	Structure_of_the_Communist_Party_of_the_Soviet_Union	( 20:0.76 87:0.17 )
    (0.84,0.69)	Chechen_Republic_of_Ichkeria	( 20:0.84 )
    (0.83,0.7)	People_from_Karagandy_Province	( 20:0.83 )
    
    Best topcats
    
    Keywords
    peopl:645.0 politician:462.0 minist:390.0 parti:326.0 from:317.0 govern:209.0 presid:201.0 polit:169.0 soviet:152.0 member:150.0 order:148.0 prime:144.0 republ:141.0 communist:139.0 union:134.0 
    
    ============Cluster 21============
    20 best categories
    (0.99,0.98)	Eudicot_families	( 21:0.99 )
    (0.99,0.98)	Angiosperm_families	( 21:0.99 )
    (0.98,0.99)	Asterid_families	( 21:0.98 )
    (0.99,0.98)	Flora_of_Siberia	( 21:0.99 )
    (0.99,0.98)	Flora_of_New_Brunswick	( 21:0.99 )
    (0.98,0.98)	Flora_of_Manitoba	( 21:0.98 )
    (0.98,0.98)	Rosaceae	( 21:0.98 )
    (0.96,0.99)	Rosid_families	( 21:0.96 )
    (0.97,0.98)	Flora_of_Maine	( 21:0.97 )
    (0.97,0.98)	Flora_of_South_Dakota	( 21:0.97 )
    (0.97,0.98)	Flora_of_Vermont	( 21:0.97 )
    (0.97,0.98)	Flora_of_Switzerland	( 21:0.97 )
    (0.98,0.97)	Flora_of_Quebec	( 21:0.98 )
    (0.95,0.98)	Flora_of_Connecticut	( 21:0.95 )
    (0.99,0.95)	Flora_of_Western_Canada	( 21:0.99 )
    (0.96,0.98)	Flora_of_Austria	( 21:0.96 )
    (0.97,0.97)	Flora_of_Ohio	( 21:0.97 )
    (0.97,0.96)	Primulaceae	( 21:0.97 )
    (0.98,0.94)	Flora_of_the_Northern_United_States	( 21:0.98 )
    (0.99,0.94)	Flora_of_the_North-Central_United_States	( 21:0.99 )
    
    Best topcats
    (0.1,0.11)	Biology	( 65:0.21 91:0.3 )
    
    Keywords
    flora:342.0 tree:174.0 plant:114.0 fish:70.0 australia:64.0 state:57.0 america:54.0 unit:53.0 natur:43.0 north:40.0 speci:39.0 california:38.0 anim:37.0 genera:36.0 histori:35.0 
    
    ============Cluster 22============
    20 best categories
    (0.65,0.79)	Sokoto_Caliphate	( 18:0.22 22:0.65 )
    (0.8,0.55)	Fula_history	( 22:0.8 )
    (0.61,0.6)	Bantu_countries_and_territories	( 22:0.61 )
    (0.64,0.56)	Populated_places_in_the_Centre_Region	( 22:0.64 40:0.22 )
    (0.56,0.58)	Lamu_District	( 22:0.56 37:0.15 )
    (0.74,0.4)	Sub-regions_of_Uganda	( 22:0.74 33:0.13 )
    (0.57,0.56)	Prefectures_of_Guinea	( 15:0.15 22:0.57 40:0.13 )
    (0.56,0.56)	Sahrawi_Arab_Democratic_Republic	( 20:0.22 22:0.56 59:0.15 )
    (0.56,0.54)	Maputo_City_Province	( 22:0.56 40:0.18 59:0.14 )
    (0.55,0.55)	Populated_places_in_Sokoto_State	( 22:0.55 29:0.1 )
    (0.71,0.38)	Ugandan_monarchies	( 22:0.71 33:0.15 )
    (0.49,0.59)	Government_ministers_of_Sierra_Leone	( 20:0.2 22:0.49 82:0.11 )
    (0.54,0.51)	Populated_places_in_Borno_State	( 22:0.54 40:0.12 59:0.13 )
    (0.5,0.54)	Islands_of_Equatorial_Guinea	( 22:0.5 37:0.25 59:0.12 )
    (0.6,0.43)	People_from_Abu_Dhabi	( 20:0.12 22:0.6 95:0.23 )
    (0.57,0.46)	Kayes	( 22:0.57 29:0.24 33:0.11 )
    (0.51,0.53)	Harari_Region	( 22:0.51 29:0.1 59:0.28 )
    (0.6,0.43)	States_of_Pre-Colonial_Africa	( 18:0.1 22:0.6 33:0.12 59:0.11 )
    (0.5,0.53)	Populated_places_in_the_Mekn%C3%A8s-Tafilalet_Region	( 22:0.5 29:0.12 40:0.1 51:0.1 )
    (0.55,0.47)	South-West_Africa	( 20:0.22 22:0.55 )
    
    Best topcats
    
    Keywords
    africa:162.0 place:150.0 popul:149.0 peopl:128.0 south:128.0 state:128.0 politician:104.0 region:95.0 list:89.0 minist:88.0 govern:83.0 relat:82.0 african:81.0 histori:73.0 nation:65.0 
    
    ============Cluster 23============
    20 best categories
    (0.73,0.84)	Lists_of_museums	( 23:0.73 )
    (0.81,0.74)	Queen_Anne_architecture	( 23:0.81 )
    (0.8,0.65)	Private_collections	( 23:0.8 )
    (0.69,0.74)	Towers_in_Russia	( 23:0.69 24:0.14 )
    (0.68,0.74)	Museums_in_Liverpool	( 23:0.68 68:0.14 )
    (0.64,0.79)	Defunct_museums_in_England	( 23:0.64 68:0.25 )
    (0.67,0.73)	Museums_in_Vienna	( 23:0.67 66:0.15 )
    (0.84,0.57)	French_Renaissance_Revival_architecture	( 23:0.84 )
    (0.66,0.73)	1850_architecture	( 23:0.66 86:0.15 )
    (0.69,0.7)	Art_museums_and_galleries_in_Edinburgh	( 23:0.69 )
    (0.71,0.66)	1865_architecture	( 23:0.71 86:0.11 )
    (0.8,0.56)	Renaissance_architecture_in_England	( 9:0.12 23:0.8 )
    (0.6,0.77)	1895_architecture	( 0:0.11 23:0.6 86:0.14 )
    (0.78,0.58)	Asian_art_museums_in_the_United_States	( 23:0.78 )
    (0.65,0.69)	1882_architecture	( 23:0.65 )
    (0.84,0.5)	Colonial_Revival_Movement	( 23:0.84 )
    (0.6,0.73)	Museums_in_Manchester	( 23:0.6 68:0.29 )
    (0.55,0.77)	1909_architecture	( 23:0.55 )
    (0.62,0.7)	Castles_in_Hungary	( 23:0.62 66:0.21 )
    (0.41,0.91)	English_Landscape_Garden_style	( 9:0.23 23:0.41 68:0.16 74:0.1 )
    
    Best topcats
    (0.33,0.29)	Architecture	( 17:0.28 23:0.33 74:0.17 )
    (0.13,0.07)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )
    (0.05,0.05)	History	( 59:0.15 65:0.53 )
    
    Keywords
    build:838.0 museum:784.0 architectur:643.0 structur:520.0 art:304.0 histor:300.0 nation:279.0 unit:247.0 hou:222.0 state:192.0 regist:187.0 place:187.0 complet:187.0 new:184.0 attract:160.0 
    
    ============Cluster 24============
    20 best categories
    (1.0,1.0)	Members_of_the_Leningrad_Union_of_Artists	( 24:1.0 )
    (1.0,1.0)	Leningrad_School_artists	( 24:1.0 )
    (1.0,1.0)	Socialist_realism	( 24:1.0 )
    (1.0,1.0)	Repin_Institute_of_Arts_alumni	( 24:1.0 )
    (0.99,1.0)	Painters_from_Saint_Petersburg	( 24:0.99 )
    (0.99,1.0)	Soviet_painters	( 24:0.99 )
    (1.0,0.78)	Socialist_realism_artists	( 24:1.0 )
    (0.91,0.69)	Russian_painters	( 24:0.91 )
    (0.99,0.42)	Soviet_art	( 24:0.99 )
    (0.24,1.0)	People%27s_Artists_of_Russia	( 24:0.24 27:0.45 76:0.2 )
    (0.72,0.32)	People_from_Saint_Petersburg	( 24:0.72 )
    (0.03,0.99)	Soviet_fronts	( 13:0.75 66:0.12 )
    (1.0,0.0)	Leningrad_Secondary_Art_School_alumni	( 24:1.0 )
    (1.0,0.0)	Honored_Artists_of_Russian_Federation	( 24:1.0 )
    (1.0,0.0)	Recipients_of_the_Medal_For_the_Victory_Over_Germany_in_the_Great_Patriotic_War_1941%E2%80%931945	( 24:1.0 )
    (1.0,0.0)	Tavricheskaya_Art_School_alumni	( 24:1.0 )
    (1.0,0.0)	Recipients_of_the_Medal_for_the_Defence_of_Leningrad	( 24:1.0 )
    (1.0,0.0)	Russian_watercolorists	( 24:1.0 )
    (1.0,0.0)	People%27s_Artists_of_Russia_%28visual_arts%29	( 24:1.0 )
    (1.0,0.0)	Vera_Mukhina_Institute_alumni	( 24:1.0 )
    
    Best topcats
    
    Keywords
    chess:43.0 russian:33.0 soviet:29.0 peopl:24.0 from:20.0 russia:14.0 player:14.0 artist:13.0 writer:12.0 union:10.0 art:10.0 oblast:9.0 ukrainian:9.0 painter:8.0 recipi:8.0 
    
    ============Cluster 25============
    20 best categories
    (0.89,0.87)	Cool_jazz_saxophonists	( 25:0.89 )
    (0.92,0.82)	Count_Basie_Orchestra_albums	( 25:0.92 )
    (0.87,0.81)	Ella_Fitzgerald_albums	( 25:0.87 62:0.11 )
    (0.75,0.86)	Miles_Davis	( 25:0.75 )
    (0.73,0.86)	Big_band_bandleaders	( 25:0.73 )
    (0.69,0.87)	American_jazz_clarinetists	( 25:0.69 )
    (0.9,0.6)	Count_Basie	( 25:0.9 )
    (0.71,0.79)	Experimental_big_bands	( 25:0.71 63:0.12 )
    (0.76,0.73)	Bossa_nova_songs	( 25:0.76 62:0.14 )
    (0.66,0.8)	Songs_written_by_Johnny_Mercer	( 25:0.66 62:0.3 )
    (0.9,0.52)	Ella_Fitzgerald	( 25:0.9 )
    (0.66,0.74)	Canadian_trumpeters	( 25:0.66 27:0.18 )
    (0.94,0.44)	Cannonball_Adderley_albums	( 25:0.94 )
    (0.82,0.54)	Duke_Ellington	( 25:0.82 )
    (0.74,0.6)	Post-bop_jazz_musicians	( 25:0.74 82:0.11 )
    (0.7,0.64)	American_jazz_saxophonists	( 25:0.7 )
    (0.99,0.33)	Oscar_Peterson_albums	( 25:0.99 )
    (0.8,0.5)	Thelonious_Monk	( 25:0.8 55:0.14 )
    (0.99,0.3)	Hard_bop_albums	( 25:0.99 )
    (0.85,0.44)	Cool_jazz_musicians	( 25:0.85 )
    
    Best topcats
    
    Keywords
    jazz:344.0 song:205.0 album:189.0 from:113.0 record:108.0 musician:96.0 music:94.0 american:89.0 artist:80.0 peopl:75.0 pianist:57.0 saxophonist:53.0 lyric:50.0 guitarist:34.0 trumpet:33.0 
    
    ============Cluster 26============
    20 best categories
    (1.0,0.99)	Linux_database-related_software	( 26:1.0 )
    (0.99,0.99)	Vector_graphics_markup_languages	( 26:0.99 )
    (0.99,0.99)	DEC_Operating_Systems	( 26:0.99 )
    (0.99,1.0)	Linux_programming_tools	( 26:0.99 )
    (0.99,0.99)	Sun_Microsystems_software	( 26:0.99 )
    (0.99,0.99)	Directory_services	( 26:0.99 )
    (0.99,0.99)	Windows_Server	( 26:0.99 )
    (0.99,0.99)	Data_serialization_formats	( 26:0.99 )
    (0.99,0.99)	Freedesktop.org	( 26:0.99 )
    (0.99,0.99)	Gecko-based_software	( 26:0.99 )
    (0.99,0.99)	Network_file_transfer_protocols	( 26:0.99 )
    (0.99,0.99)	Prototype-based_programming_languages	( 26:0.99 )
    (0.99,0.99)	Free_web_browsers	( 26:0.99 )
    (0.99,0.99)	Monolithic_kernels	( 26:0.99 )
    (0.98,0.99)	Free_file_transfer_software	( 26:0.98 )
    (0.99,0.99)	Virtual_machines	( 26:0.99 )
    (0.99,0.99)	Version_control	( 26:0.99 )
    (0.99,0.98)	Integrated_development_environments	( 26:0.99 )
    (0.98,0.99)	FTP_clients	( 26:0.98 )
    (0.98,0.99)	Unix_archivers_and_compression-related_utilities	( 26:0.98 )
    
    Best topcats
    (0.24,0.13)	Technology	( 17:0.35 26:0.24 65:0.18 )
    (0.12,0.07)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.03,0.07)	Abstraction	( 65:0.74 )
    
    Keywords
    softwar:387.0 comput:285.0 compani:140.0 program:126.0 languag:114.0 system:112.0 free:108.0 technolog:85.0 internet:76.0 network:58.0 base:56.0 manag:56.0 window:55.0 electron:52.0 linux:48.0 
    
    ============Cluster 27============
    20 best categories
    (0.92,0.92)	National_Society_of_Film_Critics_Awards	( 27:0.92 )
    (0.91,0.91)	Los_Angeles_Film_Critics_Association_Awards	( 27:0.91 )
    (0.89,0.89)	Kansas_City_Film_Critics_Circle_Awards	( 27:0.89 )
    (0.87,0.9)	Film_festivals_in_Switzerland	( 27:0.87 )
    (0.81,0.81)	Off-Off_Broadway	( 27:0.81 88:0.12 )
    (0.93,0.66)	Directors_Guild_of_America	( 27:0.93 )
    (0.7,0.88)	2011_in_film	( 27:0.7 57:0.26 )
    (0.79,0.77)	2009_television_awards	( 27:0.79 77:0.17 )
    (0.74,0.82)	International_film_awards	( 27:0.74 57:0.17 )
    (0.71,0.82)	Festivals_in_Toronto	( 27:0.71 )
    (0.86,0.65)	LGBT_film_festivals	( 27:0.86 )
    (0.72,0.77)	Fringe_theatre	( 27:0.72 88:0.19 )
    (0.74,0.74)	Las_Vegas_Film_Critics_Society_Awards	( 27:0.74 57:0.13 )
    (0.86,0.62)	Film_festivals_in_Germany	( 27:0.86 )
    (0.87,0.61)	Cinematography_awards	( 27:0.87 )
    (0.7,0.76)	Festivals_in_New_York	( 27:0.7 86:0.17 )
    (0.72,0.72)	Online_Film_Critics_Society_Awards	( 27:0.72 30:0.12 )
    (0.71,0.73)	International_Animated_Film_Association	( 27:0.71 78:0.16 )
    (0.58,0.85)	Festivals_in_Pennsylvania	( 27:0.58 86:0.21 )
    (0.84,0.58)	Karlovy_Vary_International_Film_Festival	( 27:0.84 29:0.11 )
    
    Best topcats
    (0.44,0.32)	Film	( 27:0.44 57:0.17 )
    (0.3,0.08)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )
    (0.17,0.08)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    (0.2,0.04)	Gaming	( 10:0.46 27:0.2 )
    (0.1,0.13)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )
    (0.07,0.09)	Fiction	( 36:0.2 47:0.13 )
    
    Keywords
    film:2392.0 peopl:1003.0 from:715.0 direct:516.0 televi:514.0 award:427.0 music:400.0 set:341.0 american:332.0 british:294.0 plai:258.0 actor:256.0 fiction:253.0 unit:241.0 theatr:237.0 
    
    ============Cluster 28============
    20 best categories
    (0.87,0.97)	Investment_management_companies_of_the_United_Kingdom	( 28:0.87 )
    (0.9,0.87)	Banks_of_the_Netherlands	( 28:0.9 )
    (0.88,0.83)	Business_process_outsourcing_companies	( 28:0.88 )
    (0.85,0.8)	Pharmacies_of_the_United_States	( 28:0.85 )
    (0.75,0.88)	Outsourcing_companies	( 26:0.11 28:0.75 )
    (0.7,0.92)	Retail_companies_of_Sweden	( 28:0.7 32:0.13 )
    (0.82,0.78)	Variety_stores	( 28:0.82 )
    (0.83,0.77)	Investment_trusts_of_the_United_Kingdom	( 28:0.83 )
    (0.82,0.77)	Defunct_telecommunications_companies_of_the_United_States	( 28:0.82 )
    (0.82,0.76)	Real_estate_investment_trusts	( 28:0.82 )
    (0.89,0.66)	Woolworth_companies	( 28:0.89 )
    (0.77,0.77)	Former_mutual_insurance_companies	( 28:0.77 )
    (0.79,0.75)	Banks_of_Singapore	( 28:0.79 85:0.17 )
    (0.73,0.8)	Banks_of_Italy	( 28:0.73 81:0.13 )
    (0.89,0.64)	NYSE_Euronext	( 28:0.89 )
    (0.77,0.76)	Alternative_investment_management_companies	( 17:0.21 28:0.77 )
    (0.72,0.79)	Travel_agencies	( 28:0.72 40:0.19 )
    (0.82,0.69)	Financial_services_companies_based_in_London	( 28:0.82 )
    (0.73,0.78)	Convenience_stores_of_Japan	( 28:0.73 )
    (0.72,0.77)	Mutual_insurance_companies	( 28:0.72 )
    
    Best topcats
    (0.11,0.16)	Business	( 17:0.38 28:0.11 31:0.12 )
    (0.08,0.03)	Automobiles	( 17:0.13 39:0.39 74:0.17 )
    
    Keywords
    compani:1306.0 base:452.0 unit:311.0 establish:211.0 state:185.0 brand:138.0 kingdom:132.0 manufactur:128.0 bank:119.0 retail:81.0 defunct:79.0 economi:78.0 new:77.0 shop:63.0 exchang:61.0 
    
    ============Cluster 29============
    20 best categories
    (0.98,0.97)	Rokycany_District	( 29:0.98 )
    (0.95,0.98)	Strakonice_District	( 29:0.95 )
    (0.93,0.96)	Hodon%C3%ADn_District	( 29:0.93 )
    (1.0,0.88)	Regions_of_Slovakia	( 29:1.0 )
    (0.92,0.95)	Vset%C3%ADn_District	( 29:0.92 )
    (0.99,0.86)	Central_Bohemian_Region	( 29:0.99 )
    (0.91,0.93)	Louny_District	( 29:0.91 )
    (0.88,0.95)	P%C4%8Dinja_District	( 29:0.88 )
    (0.95,0.83)	Districts_of_the_Czech_Republic	( 29:0.95 )
    (0.81,0.93)	Rasina_District	( 29:0.81 66:0.15 )
    (0.96,0.63)	South_Bohemian_Region	( 29:0.96 )
    (0.68,0.9)	Pirot_District	( 29:0.68 66:0.22 )
    (0.9,0.68)	Subdivisions_of_Estonia	( 29:0.9 )
    (0.95,0.62)	Subdivisions_of_Mali	( 29:0.95 )
    (0.97,0.61)	Subdivisions_of_Madagascar	( 29:0.97 )
    (0.66,0.9)	Timo%C4%8Dka_Krajina	( 29:0.66 66:0.19 )
    (0.99,0.54)	Municipalities_of_Bosnia_and_Herzegovina	( 29:0.99 )
    (0.97,0.53)	South_Moravian_Region	( 29:0.97 )
    (0.97,0.49)	Plze%C5%88-North_District	( 29:0.97 )
    (0.96,0.5)	Blansko_District	( 29:0.96 )
    
    Best topcats
    
    Keywords
    place:279.0 popul:276.0 district:263.0 municip:228.0 provinc:162.0 commun:159.0 region:127.0 counti:126.0 villag:79.0 citi:68.0 town:64.0 subdivi:63.0 oblast:51.0 canton:44.0 list:44.0 
    
    ============Cluster 30============
    20 best categories
    (0.66,0.74)	Publishing_companies_of_the_Netherlands	( 30:0.66 73:0.19 )
    (0.64,0.72)	Computer_book_publishing_companies	( 26:0.12 30:0.64 )
    (0.6,0.73)	Bibliometrics	( 30:0.6 65:0.1 )
    (0.7,0.61)	Regnery_Publishing	( 30:0.7 41:0.19 )
    (0.63,0.66)	Alternative_press	( 30:0.63 )
    (0.83,0.43)	Alternative_weekly_newspapers	( 30:0.83 )
    (0.72,0.54)	Cengage_Learning	( 30:0.72 36:0.1 )
    (0.67,0.58)	Elsevier	( 30:0.67 73:0.18 )
    (0.7,0.55)	Companies_based_in_Oxford	( 30:0.7 )
    (0.76,0.47)	British_encyclopedias	( 30:0.76 )
    (0.83,0.38)	History_publications	( 30:0.83 )
    (0.84,0.36)	Publishing_companies_established_in_the_1980s	( 30:0.84 )
    (0.57,0.63)	Political_book_publishing_companies	( 30:0.57 65:0.13 )
    (0.63,0.54)	Newspaper_companies_of_South_Korea	( 15:0.33 30:0.63 )
    (0.81,0.34)	Magazines_by_medium	( 30:0.81 62:0.13 )
    (0.62,0.52)	Publications_established_in_1902	( 30:0.62 )
    (0.53,0.61)	Newspapers_published_in_the_United_Arab_Emirates	( 22:0.29 30:0.53 )
    (0.61,0.53)	Publications_disestablished_in_1998	( 27:0.12 30:0.61 )
    (0.72,0.41)	Publishing_companies_established_in_the_1910s	( 30:0.72 )
    (0.57,0.56)	Newspapers_published_in_Washington_%28state%29	( 0:0.35 30:0.57 )
    
    Best topcats
    
    Keywords
    magazin:335.0 establish:322.0 publish:306.0 public:305.0 newspap:257.0 book:149.0 compani:140.0 journal:124.0 media:95.0 unit:81.0 american:79.0 comic:75.0 disestablish:71.0 british:62.0 new:58.0 
    
    ============Cluster 31============
    20 best categories
    (0.97,0.86)	International_development_multilaterals	( 31:0.97 )
    (0.88,0.91)	International_nuclear_energy_organizations	( 31:0.88 )
    (0.96,0.79)	United_Nations_operations_in_Europe	( 31:0.96 )
    (0.87,0.87)	Supranational_banks	( 31:0.87 )
    (0.82,0.88)	Council_of_Europe_conventions_and_covenants	( 31:0.82 )
    (0.83,0.82)	Treaties_of_Yemen	( 31:0.83 59:0.16 )
    (0.96,0.68)	Treaties_of_the_Federal_Republic_of_Germany	( 31:0.96 )
    (0.67,0.92)	Nuclear_proliferation	( 31:0.67 )
    (0.83,0.76)	United_Nations_specialized_agencies	( 31:0.83 )
    (0.79,0.8)	Treaties_of_Slovakia	( 31:0.79 59:0.16 )
    (0.89,0.69)	Proposed_free_trade_agreements	( 31:0.89 )
    (0.77,0.78)	United_Nations_operations_in_Cyprus	( 31:0.77 )
    (0.77,0.76)	Intellectual_property_treaties	( 31:0.77 )
    (0.84,0.67)	International_diplomatic_organizations	( 31:0.84 )
    (0.96,0.54)	United_Nations_conferences	( 31:0.96 )
    (0.66,0.83)	Drug_policy_organizations_based_in_the_United_States	( 31:0.66 91:0.15 )
    (0.89,0.6)	International_finance_institutions	( 31:0.89 )
    (0.91,0.56)	Regionalism_%28international_relations%29	( 31:0.91 )
    (0.9,0.57)	United_Nations_General_Assembly_subsidiary_organs	( 31:0.9 )
    (0.66,0.8)	Meteorological_societies	( 12:0.18 31:0.66 )
    
    Best topcats
    (0.39,0.04)	Culture	( 31:0.39 47:0.23 65:0.16 )
    (0.31,0.09)	Society	( 17:0.13 31:0.31 65:0.29 )
    (0.28,0.11)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )
    (0.16,0.01)	Philosophy	( 31:0.16 59:0.15 65:0.55 )
    (0.11,0.06)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    (0.12,0.05)	Business	( 17:0.38 28:0.11 31:0.12 )
    (0.02,0.08)	Health	( 17:0.24 91:0.38 )
    
    Keywords
    unit:704.0 state:511.0 law:506.0 organ:411.0 treati:239.0 relat:171.0 establish:159.0 agenc:159.0 nation:153.0 intern:151.0 base:145.0 govern:140.0 kingdom:127.0 union:122.0 case:119.0 
    
    ============Cluster 32============
    20 best categories
    (0.83,0.88)	Binibining_Pilipinas	( 32:0.83 )
    (0.64,0.88)	Winners_of_beauty_pageants_in_the_Philippines	( 27:0.17 32:0.64 )
    (0.67,0.83)	Beauty_pageants_in_the_Philippines	( 32:0.67 )
    (0.71,0.58)	Mexican_beauty_pageant_winners	( 32:0.71 )
    (0.64,0.62)	Venezuelan_beauty_pageant_winners	( 32:0.64 81:0.17 )
    (0.65,0.61)	Venezuelan_female_models	( 32:0.65 81:0.2 )
    (0.66,0.59)	Filipino_people_of_French_descent	( 27:0.23 32:0.66 )
    (0.63,0.61)	Filipino_pop_singers	( 27:0.11 32:0.63 62:0.21 )
    (0.61,0.62)	Miss_Venezuela	( 32:0.61 81:0.19 )
    (0.73,0.5)	Star_Magic	( 32:0.73 )
    (0.61,0.61)	Miss_Earth_delegates	( 22:0.13 32:0.61 )
    (0.53,0.67)	People_from_Cebu	( 27:0.12 32:0.53 41:0.11 )
    (0.69,0.47)	Filipino_actors	( 32:0.69 )
    (0.73,0.41)	People_from_Metro_Manila	( 27:0.11 32:0.73 )
    (0.6,0.52)	Puerto_Rican_beauty_pageant_winners	( 32:0.6 81:0.24 )
    (0.49,0.61)	Recurring_events_established_in_1952	( 27:0.17 32:0.49 )
    (0.67,0.41)	Filipino_television_personalities	( 32:0.67 )
    (0.56,0.52)	Beauty_pageants_in_Puerto_Rico	( 32:0.56 45:0.11 81:0.18 )
    (0.53,0.55)	Trot_singers	( 32:0.53 62:0.15 85:0.1 )
    (0.65,0.43)	Filipino_Protestants	( 27:0.26 32:0.65 )
    
    Best topcats
    
    Keywords
    peopl:109.0 filipino:90.0 miss:89.0 philippin:80.0 actor:79.0 from:72.0 contest:64.0 model:63.0 player:61.0 femal:60.0 singer:49.0 televi:45.0 descent:43.0 film:41.0 univ:40.0 
    
    ============Cluster 33============
    20 best categories
    (0.99,0.99)	Kingdom_of_Sussex	( 33:0.99 )
    (0.96,0.99)	9th-century_Irish_people	( 33:0.96 )
    (0.96,0.99)	Monarchs_of_Deheubarth	( 33:0.96 )
    (0.98,0.95)	House_of_Vlastimirovi%C4%87	( 33:0.98 )
    (0.95,0.98)	8th-century_Irish_people	( 33:0.95 )
    (0.91,0.98)	Lombard_kings	( 33:0.91 )
    (0.96,0.92)	States_and_territories_established_in_the_5th_century	( 33:0.96 )
    (0.97,0.87)	House_of_Flanders	( 33:0.97 )
    (0.93,0.89)	Petty_kingdoms_of_England	( 33:0.93 )
    (0.92,0.89)	Asen_dynasty	( 33:0.92 )
    (0.88,0.88)	10th-century_rulers_in_Europe	( 33:0.88 )
    (0.85,0.9)	11th-century_rulers_in_Europe	( 33:0.85 )
    (0.98,0.74)	States_and_territories_established_in_the_6th_century	( 33:0.98 )
    (0.83,0.88)	Angelid_dynasty	( 33:0.83 )
    (0.92,0.78)	The_Connachta	( 33:0.92 )
    (0.8,0.88)	7th-century_rulers_in_Europe	( 33:0.8 )
    (0.9,0.76)	Northumbrian_monarchs	( 33:0.9 )
    (0.98,0.68)	Bagratid_Dynasty	( 33:0.98 )
    (0.99,0.64)	9th-century_monarchs_in_Europe	( 33:0.99 )
    (0.99,0.61)	Monarchs_of_Kakheti	( 33:0.99 )
    
    Best topcats
    
    Keywords
    centuri:311.0 peopl:217.0 histori:106.0 byzantin:101.0 monarch:96.0 mediev:69.0 from:65.0 hou:61.0 dynasti:53.0 count:51.0 empir:50.0 battl:49.0 crusad:49.0 christian:44.0 involv:44.0 
    
    ============Cluster 34============
    20 best categories
    (0.71,0.78)	Cities_in_Merced_County,_California	( 34:0.71 )
    (0.8,0.62)	Populated_places_in_Marin_County,_California	( 34:0.8 53:0.13 )
    (0.72,0.67)	History_of_San_Luis_Obispo_County,_California	( 23:0.16 34:0.72 )
    (0.74,0.61)	Cities_in_Imperial_County,_California	( 34:0.74 )
    (0.76,0.59)	Parks_in_San_Diego_County,_California	( 34:0.76 48:0.2 )
    (0.64,0.69)	Cities_in_Napa_County,_California	( 34:0.64 )
    (0.7,0.63)	Populated_places_in_San_Diego_County,_California	( 34:0.7 75:0.19 )
    (0.79,0.52)	Census-designated_places_in_Imperial_County,_California	( 34:0.79 48:0.12 )
    (0.63,0.67)	Geography_of_San_Diego,_California	( 34:0.63 48:0.24 )
    (0.67,0.6)	Towns_in_Broward_County,_Florida	( 34:0.67 42:0.14 )
    (0.54,0.71)	Populated_places_in_El_Dorado_County,_California	( 34:0.54 48:0.23 53:0.15 )
    (0.68,0.55)	Populated_places_in_San_Bernardino_County,_California	( 34:0.68 48:0.2 )
    (0.56,0.65)	Populated_places_in_Monterey_County,_California	( 6:0.16 34:0.56 48:0.1 )
    (0.65,0.53)	Buildings_and_structures_in_Santa_Barbara,_California	( 23:0.21 34:0.65 )
    (0.77,0.41)	Geography_of_San_Diego_County,_California	( 34:0.77 48:0.14 )
    (0.66,0.52)	Tewa	( 34:0.66 79:0.11 )
    (0.6,0.56)	Micropolitan_areas_of_Arizona	( 34:0.6 48:0.1 )
    (0.63,0.53)	Populated_places_in_McKinley_County,_New_Mexico	( 34:0.63 53:0.1 86:0.13 )
    (0.51,0.62)	Populated_places_in_Placer_County,_California	( 34:0.51 45:0.27 48:0.12 )
    (0.54,0.58)	History_of_Ventura_County,_California	( 27:0.13 34:0.54 )
    
    Best topcats
    
    Keywords
    california:999.0 counti:971.0 texa:338.0 florida:301.0 place:241.0 san:233.0 mexico:158.0 popul:157.0 area:138.0 arizona:134.0 colorado:124.0 state:106.0 citi:101.0 histori:100.0 new:92.0 
    
    ============Cluster 35============
    20 best categories
    (0.95,0.98)	Asteroid_discoverers	( 35:0.95 )
    (0.91,0.91)	Astronomical_observatories_in_Chile	( 35:0.91 )
    (0.99,0.42)	Astronomical_surveys	( 35:0.99 )
    (0.97,0.31)	Astronomical_observatories_in_California	( 35:0.97 )
    (0.99,0.26)	Buildings_and_structures_in_Pima_County,_Arizona	( 35:0.99 )
    (1.0,0.21)	Education_in_Pima_County,_Arizona	( 35:1.0 )
    (1.0,0.18)	Visitor_attractions_in_Pima_County,_Arizona	( 35:1.0 )
    (0.91,0.15)	Science_and_technology_in_Slovenia	( 35:0.91 )
    (1.0,0.01)	Near-Earth_object_tracking	( 35:1.0 )
    (1.0,0.01)	Asteroid_surveys	( 35:1.0 )
    (1.0,0.01)	Science_museums_in_Arizona	( 35:1.0 )
    (0.99,0.01)	Astronomical_observatories_in_Arizona	( 35:0.99 )
    (1.0,0.0)	Museums_in_Pima_County,_Arizona	( 35:1.0 )
    (1.0,0.0)	California_Institute_of_Technology_buildings_and_structures	( 35:1.0 )
    (1.0,0.0)	University_of_Rijeka_alumni	( 35:1.0 )
    (1.0,0.0)	People_from_Pore%C4%8D	( 35:1.0 )
    (0.99,0.0)	Croatian_astronomers	( 35:0.99 )
    (0.99,0.0)	Astronomical_observatories_in_Ukraine	( 35:0.99 )
    (0.99,0.0)	Astronomical_observatories_in_Slovenia	( 35:0.99 )
    (0.98,0.01)	Astronomical_objects_discovered_in_1992	( 35:0.98 )
    
    Best topcats
    
    Keywords
    astronom:61.0 discoveri:32.0 observatori:25.0 asteroid:24.0 discov:20.0 object:20.0 arizona:18.0 build:15.0 structur:15.0 counti:13.0 peopl:9.0 univ:8.0 scienc:7.0 from:7.0 pima:6.0 
    
    ============Cluster 36============
    20 best categories
    (0.94,0.95)	Horror_anthologies	( 36:0.94 )
    (0.87,0.87)	Fantasy_anthologies	( 36:0.87 )
    (0.85,0.81)	Darkover	( 36:0.85 )
    (0.7,0.87)	Deaf_writers	( 36:0.7 )
    (0.92,0.6)	Horror_short_story_collections	( 36:0.92 )
    (0.64,0.85)	Fiction_anthologies	( 30:0.26 36:0.64 )
    (0.8,0.67)	British_horror_writers	( 36:0.8 82:0.12 )
    (0.73,0.74)	Black_science_fiction_writers	( 36:0.73 82:0.15 )
    (0.71,0.75)	Novelettes	( 36:0.71 )
    (0.72,0.72)	Irish_people_of_Greek_descent	( 15:0.12 36:0.72 )
    (0.63,0.76)	Science_fiction_editors	( 36:0.63 82:0.12 )
    (0.85,0.52)	American_gothic_novels	( 36:0.85 )
    (0.46,0.91)	Sherlock_Holmes_pastiches	( 36:0.46 78:0.35 )
    (0.91,0.46)	Novels_by_Dan_Simmons	( 36:0.91 )
    (0.45,0.91)	1953_books	( 36:0.45 65:0.26 )
    (0.74,0.62)	Short_stories_by_L._Sprague_de_Camp	( 36:0.74 78:0.12 )
    (0.81,0.55)	Weird_Tales	( 30:0.13 36:0.81 )
    (0.6,0.74)	1951_books	( 36:0.6 65:0.13 )
    (0.65,0.67)	Literary_awards_honoring_women	( 27:0.25 36:0.65 )
    (0.43,0.89)	1972_books	( 27:0.11 30:0.19 36:0.43 65:0.12 )
    
    Best topcats
    (0.33,0.24)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )
    (0.2,0.16)	Fiction	( 36:0.2 47:0.13 )
    (0.13,0.12)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    
    Keywords
    novel:579.0 writer:464.0 fiction:248.0 book:240.0 from:207.0 american:193.0 peopl:159.0 stori:159.0 short:150.0 award:113.0 literatur:111.0 poet:109.0 scienc:107.0 british:104.0 set:96.0 
    
    ============Cluster 37============
    20 best categories
    (0.99,0.98)	Peninsulas_of_Graham_Land	( 37:0.99 )
    (0.97,0.97)	Straits_of_Antarctica	( 37:0.97 )
    (0.99,0.92)	Coasts_of_Graham_Land	( 37:0.99 )
    (0.97,0.91)	Mountains_of_Palmer_Land	( 37:0.97 )
    (0.97,0.9)	Glaciers_of_Palmer_Land	( 37:0.97 )
    (0.92,0.94)	Marie_Byrd_Land	( 37:0.92 )
    (0.93,0.92)	Islands_of_Palmer_Land	( 37:0.93 )
    (0.92,0.93)	Alexander_Island	( 37:0.92 )
    (0.91,0.88)	1999_Atlantic_hurricane_season	( 37:0.91 )
    (0.91,0.87)	Mountain_ranges_of_Edith_Ronne_Land	( 37:0.91 )
    (0.94,0.83)	Hurricanes_in_Mexico	( 37:0.94 )
    (0.95,0.82)	Chilean_Antarctica	( 37:0.95 )
    (0.9,0.85)	Seas_of_Greenland	( 37:0.9 )
    (0.93,0.8)	Mountain_ranges_of_Marie_Byrd_Land	( 37:0.93 )
    (0.87,0.85)	Australia_and_the_Antarctic	( 37:0.87 )
    (0.93,0.77)	Lists_of_tropical_cyclones	( 37:0.93 )
    (0.86,0.83)	1912_in_Antarctica	( 37:0.86 )
    (0.92,0.78)	Hurricanes_in_Central_America	( 37:0.92 )
    (0.86,0.83)	1911_in_Antarctica	( 37:0.86 )
    (0.86,0.83)	1913_in_Antarctica	( 37:0.86 )
    
    Best topcats
    
    Keywords
    island:427.0 hurrican:109.0 state:91.0 unit:85.0 landform:83.0 ocean:69.0 new:69.0 natur:68.0 sea:67.0 volcano:66.0 hawaii:64.0 land:64.0 geographi:59.0 place:58.0 region:58.0 
    
    ============Cluster 38============
    20 best categories
    (0.81,0.7)	Conservative_Party_%28UK%29_peers	( 9:0.13 38:0.81 )
    (0.64,0.8)	British_ambassadors_to_Russia	( 9:0.22 38:0.64 59:0.11 )
    (0.71,0.72)	Lords_of_the_Admiralty	( 38:0.71 )
    (0.87,0.52)	Advocates	( 38:0.87 )
    (0.56,0.83)	Welsh_Congregationalists	( 38:0.56 84:0.15 87:0.21 )
    (0.61,0.71)	Scottish_bankers	( 28:0.12 38:0.61 )
    (0.56,0.76)	British_Queen%27s_Counsel	( 38:0.56 47:0.11 )
    (0.81,0.49)	Civil_servants_in_HM_Treasury	( 38:0.81 )
    (0.61,0.68)	British_people_of_the_First_Opium_War	( 38:0.61 59:0.12 85:0.13 )
    (0.52,0.76)	Current_ministerial_offices_in_the_United_Kingdom	( 20:0.1 38:0.52 47:0.12 )
    (0.57,0.68)	Members_of_the_United_Kingdom_Parliament_for_university_constituencies	( 38:0.57 )
    (0.79,0.47)	Civil_servants_in_the_Cabinet_Office	( 38:0.79 )
    (0.4,0.85)	People_from_Darlington	( 38:0.4 44:0.12 82:0.14 )
    (0.51,0.72)	Crossbench_life_peers	( 38:0.51 82:0.13 )
    (0.67,0.55)	Government_ministers_of_the_United_Kingdom	( 31:0.15 38:0.67 87:0.14 )
    (0.39,0.83)	Liberal_Unionist_Party_politicians	( 36:0.33 38:0.39 )
    (0.55,0.67)	Royal_Navy_officers_of_World_War_I	( 38:0.55 61:0.11 )
    (0.45,0.76)	Labour_Party_%28UK%29_life_peers	( 38:0.45 47:0.11 )
    (0.65,0.55)	Royal_Green_Jackets_officers	( 13:0.29 38:0.65 )
    (0.84,0.37)	People_associated_with_the_University_of_Edinburgh	( 38:0.84 73:0.11 )
    
    Best topcats
    
    Keywords
    british:328.0 peopl:296.0 offic:171.0 from:150.0 colleg:145.0 unit:143.0 kingdom:136.0 royal:136.0 scottish:135.0 univ:130.0 war:108.0 member:108.0 oxford:94.0 personnel:82.0 polit:81.0 
    
    ============Cluster 39============
    20 best categories
    (0.99,0.97)	Chrysler_engines	( 39:0.99 )
    (0.97,0.99)	Gasoline_engines	( 39:0.97 )
    (0.96,0.99)	Crossover_SUVs	( 39:0.96 )
    (0.98,0.97)	Kei_cars	( 39:0.98 )
    (0.95,0.99)	Variators	( 39:0.95 )
    (0.98,0.96)	Engine_valvetrain_configurations	( 39:0.98 )
    (0.98,0.95)	Ford_platforms	( 39:0.98 )
    (0.99,0.95)	Chrysler_platforms	( 39:0.99 )
    (0.98,0.94)	Rambler_vehicles	( 39:0.98 )
    (0.95,0.98)	Diesel_engine_technology	( 39:0.95 )
    (0.96,0.95)	Valvetrain	( 39:0.96 )
    (0.95,0.95)	Bertone	( 39:0.95 )
    (0.94,0.93)	Executive_cars	( 39:0.94 )
    (0.9,0.96)	Subcompact_cars	( 39:0.9 )
    (0.94,0.9)	Compact_executive_cars	( 39:0.94 )
    (0.86,0.98)	Saturn_Corporation	( 39:0.86 )
    (0.86,0.97)	SUVs	( 39:0.86 )
    (0.87,0.95)	Compact_cars	( 39:0.87 )
    (0.91,0.91)	Coachbuilders_of_Italy	( 39:0.91 )
    (0.85,0.96)	Front_wheel_drive_vehicles	( 39:0.85 )
    
    Best topcats
    (0.39,0.25)	Automobiles	( 17:0.13 39:0.39 74:0.17 )
    
    Keywords
    vehicl:350.0 manufactur:167.0 engin:148.0 war:125.0 unit:98.0 compani:94.0 car:82.0 tank:81.0 world:78.0 introduc:77.0 weapon:72.0 motor:69.0 locomot:67.0 aircraft:59.0 state:52.0 
    
    ============Cluster 40============
    20 best categories
    (0.93,0.83)	Turkish_Airlines	( 40:0.93 )
    (0.91,0.78)	Airlines_of_Switzerland	( 40:0.91 )
    (0.7,0.85)	Northwest_Airlines	( 28:0.14 40:0.7 )
    (0.74,0.81)	1997_in_aviation	( 28:0.13 40:0.74 )
    (0.73,0.73)	Kuala_Lumpur_International_Airport	( 40:0.73 85:0.14 )
    (0.78,0.67)	Defunct_airlines_of_Switzerland	( 40:0.78 )
    (0.83,0.59)	Airlines_of_Russia	( 40:0.83 )
    (0.89,0.53)	Association_of_European_Airlines	( 40:0.89 )
    (0.94,0.47)	Airlines_of_Turkey	( 40:0.94 )
    (0.65,0.73)	Japan_Airlines	( 15:0.16 28:0.12 40:0.65 )
    (0.66,0.7)	Populated_places_in_the_Red_Sea_Governorate	( 22:0.2 40:0.66 )
    (0.8,0.52)	Airlines_of_Indonesia	( 40:0.8 )
    (0.8,0.53)	Airports_in_Italy	( 40:0.8 )
    (0.45,0.85)	Defunct_airlines_of_the_United_Kingdom	( 28:0.12 40:0.45 69:0.18 )
    (0.81,0.48)	SkyTeam	( 40:0.81 )
    (0.59,0.69)	Low-cost_airlines	( 28:0.15 40:0.59 )
    (0.84,0.43)	Airlines_of_Spain	( 40:0.84 )
    (0.87,0.39)	Airlines_of_Sweden	( 40:0.87 )
    (0.62,0.63)	Airline_trade_associations	( 31:0.13 40:0.62 74:0.13 )
    (0.83,0.41)	Airlines_of_Poland	( 40:0.83 )
    
    Best topcats
    
    Keywords
    airlin:263.0 airport:223.0 transport:137.0 accid:115.0 incid:113.0 popul:109.0 place:109.0 establish:108.0 aviat:91.0 air:79.0 state:70.0 unit:69.0 build:69.0 structur:69.0 compani:63.0 
    
    ============Cluster 41============
    20 best categories
    (0.97,0.94)	Unsuccessful_nominees_to_the_United_States_Supreme_Court	( 41:0.97 )
    (0.94,0.97)	Nominations_to_the_United_States_Supreme_Court	( 41:0.94 )
    (0.96,0.88)	United_States_federal_judges_appointed_by_Barack_Obama	( 41:0.96 )
    (0.9,0.92)	United_States_federal_judges_appointed_by_Harry_S._Truman	( 41:0.9 )
    (0.89,0.91)	United_States_federal_judges_appointed_by_John_F._Kennedy	( 41:0.89 )
    (0.84,0.9)	Ohio_Supreme_Court_justices	( 41:0.84 )
    (0.84,0.88)	Small_Business_Administration_personnel	( 41:0.84 82:0.12 )
    (0.84,0.87)	Hispanic_and_Latino_American_judges	( 41:0.84 )
    (0.84,0.87)	Arkansas_state_court_judges	( 41:0.84 )
    (0.73,0.96)	New_Hampshire_state_court_judges	( 41:0.73 86:0.19 )
    (0.84,0.85)	Fillmore_family	( 41:0.84 )
    (0.77,0.91)	United_States_federal_judges_appointed_by_Richard_Nixon	( 41:0.77 )
    (0.83,0.86)	Whig_Party_%28United_States%29_vice_presidential_nominees	( 41:0.83 86:0.12 )
    (0.73,0.95)	Chester_A._Arthur	( 41:0.73 )
    (0.81,0.86)	United_States_Senate_elections,_2010	( 41:0.81 87:0.13 )
    (0.85,0.82)	Lists_of_United_States_Senators	( 41:0.85 87:0.13 )
    (0.87,0.8)	Maryland_state_courts	( 41:0.87 )
    (0.79,0.87)	United_States_federal_judges_appointed_by_Dwight_D._Eisenhower	( 41:0.79 )
    (0.77,0.86)	Women_in_Oklahoma_politics	( 41:0.77 )
    (0.73,0.9)	Governors_of_Maine	( 41:0.73 )
    
    Best topcats
    
    Keywords
    state:1363.0 unit:1043.0 from:663.0 peopl:611.0 counti:366.0 alumni:343.0 univ:321.0 law:302.0 american:279.0 court:268.0 new:263.0 member:189.0 judg:184.0 hou:163.0 presidenti:158.0 
    
    ============Cluster 42============
    20 best categories
    (0.86,0.92)	Primary_schools_in_New_South_Wales	( 42:0.86 84:0.12 )
    (0.74,0.73)	Quaker_schools_in_the_United_States	( 42:0.74 86:0.2 )
    (0.79,0.67)	Girls%27_schools_in_London	( 42:0.79 68:0.15 )
    (0.73,0.72)	Awards_given_to_schools	( 27:0.12 42:0.73 )
    (0.8,0.64)	Alternative_schools	( 42:0.8 )
    (0.67,0.76)	High_schools_in_South_Australia	( 42:0.67 84:0.21 )
    (0.75,0.64)	School_districts_in_Dallas,_Texas	( 34:0.22 42:0.75 )
    (0.68,0.7)	Schools_in_Sydney	( 42:0.68 84:0.19 )
    (0.84,0.54)	Private_and_independent_school_organisations_in_England	( 42:0.84 )
    (0.68,0.69)	Private_schools_in_Michigan	( 0:0.2 42:0.68 )
    (0.71,0.66)	Private_schools_in_Baltimore_County,_Maryland	( 42:0.71 86:0.16 )
    (0.65,0.72)	High_schools_in_Alameda_County,_California	( 34:0.26 42:0.65 )
    (0.67,0.69)	Schools_in_Gauteng	( 22:0.24 42:0.67 )
    (0.66,0.7)	Secondary_schools_in_Auckland	( 42:0.66 84:0.23 )
    (0.69,0.66)	Private_schools_in_Florida	( 34:0.19 42:0.69 )
    (0.72,0.63)	Toronto_District_School_Board	( 2:0.23 42:0.72 )
    (0.68,0.67)	Standardised_tests_in_the_Caribbean	( 42:0.68 74:0.13 )
    (0.76,0.57)	Schools_in_Wyre	( 9:0.1 42:0.76 )
    (0.7,0.63)	Roman_Catholic_secondary_schools_in_Pennsylvania	( 42:0.7 86:0.14 )
    (0.67,0.65)	Private_schools_in_Washington_%28state%29	( 0:0.24 42:0.67 )
    
    Best topcats
    (0.39,0.21)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    
    Keywords
    school:1053.0 educ:351.0 counti:251.0 high:212.0 new:126.0 district:100.0 unit:82.0 colleg:80.0 state:78.0 cathol:73.0 establish:70.0 privat:70.0 roman:69.0 secondari:68.0 california:68.0 
    
    ============Cluster 43============
    20 best categories
    (0.98,0.98)	Oakland_Raiders_head_coaches	( 43:0.98 )
    (0.97,0.97)	Houston_Texans_coaches	( 43:0.97 )
    (0.96,0.98)	Carolina_Panthers_coaches	( 43:0.96 )
    (0.91,0.98)	Florida_Gators_football_players	( 43:0.91 )
    (0.96,0.91)	People_from_Pulaski_County,_Virginia	( 43:0.96 )
    (0.9,0.97)	Oakland_Raiders_coaches	( 43:0.9 )
    (0.91,0.95)	Baltimore_Ravens_coaches	( 43:0.91 )
    (0.97,0.88)	American_Football_League_coaches	( 43:0.97 )
    (0.85,0.97)	New_York_Jets_head_coaches	( 43:0.85 )
    (0.91,0.91)	Arizona_Cardinals_players	( 43:0.91 )
    (0.85,0.96)	Detroit_Lions_coaches	( 43:0.85 )
    (0.88,0.93)	Players_of_American_football_from_Hawaii	( 43:0.88 )
    (0.89,0.92)	Cleveland_Gladiators_players	( 43:0.89 )
    (0.9,0.9)	New_Orleans_Hornets_head_coaches	( 43:0.9 )
    (0.98,0.82)	People_from_Hancock_County,_Mississippi	( 43:0.98 )
    (0.88,0.92)	Atlanta_Falcons_coaches	( 43:0.88 )
    (0.88,0.92)	San_Francisco_49ers_coaches	( 43:0.88 )
    (0.92,0.87)	Miami_Dolphins_coaches	( 43:0.92 )
    (0.9,0.89)	New_Orleans_Saints_coaches	( 43:0.9 )
    (0.95,0.84)	Seattle_Seahawks_coaches	( 43:0.95 )
    
    Best topcats
    
    Keywords
    player:1133.0 footbal:1056.0 basketb:755.0 coach:580.0 from:487.0 peopl:450.0 american:385.0 men:316.0 state:308.0 leagu:204.0 counti:200.0 season:192.0 nation:176.0 team:165.0 alumni:147.0 
    
    ============Cluster 44============
    20 best categories
    (1.0,1.0)	Sport_in_Shrewsbury	( 44:1.0 )
    (0.98,0.99)	Sport_in_Bournemouth	( 44:0.98 )
    (0.98,0.99)	Sport_in_Barnsley	( 44:0.98 )
    (0.98,0.99)	Sport_in_Hyndburn	( 44:0.98 )
    (0.98,0.99)	Sport_in_Preston	( 44:0.98 )
    (0.98,0.98)	Sport_in_Burnley	( 44:0.98 )
    (0.97,0.99)	Sport_in_Blackpool	( 44:0.97 )
    (0.98,0.98)	Worcestershire_FA_clubs	( 44:0.98 )
    (0.96,0.99)	Sport_in_Bury	( 44:0.96 )
    (0.96,0.99)	Sport_in_Pendle	( 44:0.96 )
    (0.95,0.99)	Former_Football_Conference_clubs	( 44:0.95 )
    (0.95,0.99)	Sport_in_Wirral_%28borough%29	( 44:0.95 )
    (0.95,0.97)	Sport_in_Barnet	( 44:0.95 )
    (0.97,0.95)	Football_Conference_teams	( 44:0.97 )
    (0.96,0.95)	Sport_in_Wolverhampton	( 44:0.96 )
    (0.99,0.92)	Sport_in_Barking_and_Dagenham	( 44:0.99 )
    (0.95,0.96)	Football_clubs_in_Newport	( 44:0.95 )
    (0.97,0.94)	Sport_in_North_Lanarkshire	( 44:0.97 )
    (0.92,0.99)	Sport_in_Doncaster	( 44:0.92 )
    (0.99,0.9)	F.C._Halifax_Town	( 44:0.99 )
    
    Best topcats
    
    Keywords
    player:402.0 footbal:284.0 sport:195.0 manag:179.0 unit:161.0 england:159.0 establish:156.0 leagu:128.0 town:118.0 club:112.0 citi:96.0 associ:77.0 venu:62.0 peopl:57.0 scotland:53.0 
    
    ============Cluster 45============
    20 best categories
    (0.98,0.98)	Swedish_canoeists	( 45:0.98 )
    (0.98,0.97)	2009_in_ski_jumping	( 45:0.98 )
    (0.97,0.97)	Finnish_ski_jumpers	( 45:0.97 )
    (0.98,0.95)	1983_in_athletics_%28track_and_field%29	( 45:0.98 )
    (0.95,0.97)	Norwegian_Nordic_combined_skiers	( 45:0.95 )
    (0.94,0.97)	2009_in_cross-country_skiing	( 45:0.94 )
    (0.95,0.95)	Finnish_speed_skaters	( 45:0.95 )
    (0.94,0.95)	Hungarian_swimmers	( 45:0.94 )
    (0.95,0.94)	Swedish_water_polo_players	( 45:0.95 )
    (0.96,0.93)	1991_in_athletics_%28track_and_field%29	( 45:0.96 )
    (0.94,0.94)	Swedish_alpine_skiers	( 45:0.94 )
    (0.93,0.94)	Hungarian_canoeists	( 45:0.93 )
    (0.94,0.94)	Swedish_divers	( 45:0.94 )
    (0.91,0.93)	2005_in_Finland	( 45:0.91 )
    (0.91,0.92)	Italian_lugers	( 45:0.91 )
    (0.92,0.91)	Olympic_Games_in_Switzerland	( 45:0.92 )
    (0.9,0.89)	Norwegian_rowers	( 45:0.9 )
    (0.9,0.9)	Swedish_yacht_racers	( 45:0.9 )
    (0.9,0.89)	World_record_holders_in_Olympic_weightlifting	( 45:0.9 )
    (0.89,0.9)	American_canoeists	( 45:0.89 )
    
    Best topcats
    
    Keywords
    olymp:1179.0 summer:436.0 athlet:274.0 sport:261.0 player:217.0 winter:191.0 medalist:186.0 game:174.0 field:158.0 peopl:141.0 from:138.0 track:138.0 swimmer:122.0 skater:121.0 norwegian:114.0 
    
    ============Cluster 46============
    20 best categories
    (0.99,0.99)	Prix_de_l%27Arc_de_Triomphe	( 46:0.99 )
    (0.99,0.99)	Cartier_Award_winners	( 46:0.99 )
    (0.97,1.0)	Turf_races_in_the_United_States	( 46:0.97 )
    (0.99,0.97)	Recurring_sporting_events_established_in_1873	( 46:0.99 )
    (0.97,0.97)	Pimlico_Race_Course	( 46:0.97 )
    (0.96,0.98)	Kentucky_Oaks	( 46:0.96 )
    (0.97,0.97)	Canadian_Champion_racehorses	( 46:0.97 )
    (0.95,0.98)	Horse_races_in_the_United_Arab_Emirates	( 46:0.95 )
    (0.98,0.96)	American_Champion_racehorses	( 46:0.98 )
    (0.97,0.96)	Preakness_Stakes	( 46:0.97 )
    (0.96,0.97)	Belmont_Stakes	( 46:0.96 )
    (0.95,0.97)	Racehorses_bred_in_Canada	( 46:0.95 )
    (0.94,0.99)	Cheltenham_Racecourse	( 46:0.94 )
    (0.91,0.99)	Horse_races_in_France	( 46:0.91 )
    (0.93,0.97)	Epsom_Downs_Racecourse	( 46:0.93 )
    (0.92,0.97)	Horse_racing_venues_in_Maryland	( 46:0.92 )
    (0.92,0.96)	Sports_in_Calvados	( 46:0.92 )
    (0.91,0.97)	Flat_horse_races_for_three-year-olds	( 46:0.91 )
    (0.93,0.93)	Grade_1_stakes_races_in_the_United_States	( 46:0.93 )
    (0.9,0.97)	Flat_races_in_Great_Britain	( 46:0.9 )
    
    Best topcats
    
    Keywords
    hor:109.0 race:103.0 racehor:76.0 sport:41.0 winner:37.0 establish:35.0 event:32.0 recur:29.0 unit:25.0 kentucki:25.0 death:24.0 venu:23.0 new:23.0 state:22.0 cup:20.0 
    
    ============Cluster 47============
    20 best categories
    (0.62,0.52)	Extortion	( 47:0.62 )
    (0.6,0.53)	Offences_against_the_person	( 31:0.27 47:0.6 )
    (0.55,0.52)	DeMeo_Crew	( 47:0.55 81:0.14 82:0.19 )
    (0.61,0.45)	Sexual_abuse	( 31:0.16 47:0.61 )
    (0.66,0.39)	Sex_crimes	( 31:0.16 47:0.66 )
    (0.5,0.53)	Sexual_and_gender_prejudices	( 27:0.12 47:0.5 65:0.24 )
    (0.61,0.37)	Criminal_procedure	( 31:0.17 41:0.13 47:0.61 )
    (0.51,0.46)	Hate_crime	( 31:0.29 47:0.51 )
    (0.54,0.42)	Hate	( 27:0.16 47:0.54 65:0.13 )
    (0.48,0.48)	American_mobsters_of_Sicilian_descent	( 47:0.48 81:0.14 82:0.13 )
    (0.61,0.34)	Law_enforcement_terminology	( 31:0.16 47:0.61 )
    (0.48,0.46)	Racketeering	( 31:0.25 47:0.48 59:0.15 )
    (0.43,0.52)	People_murdered_by_the_Gambino_crime_family	( 47:0.43 81:0.19 82:0.23 )
    (0.45,0.49)	Incarcerated_mobsters	( 47:0.45 81:0.16 82:0.23 )
    (0.55,0.38)	Italian-American_crime_families	( 47:0.55 86:0.1 )
    (0.49,0.44)	Abuse	( 31:0.17 47:0.49 )
    (0.47,0.45)	Australian_prisoners_sentenced_to_life_imprisonment	( 47:0.47 82:0.14 84:0.16 )
    (0.56,0.35)	Five_Families	( 47:0.56 81:0.11 86:0.11 )
    (0.65,0.26)	Child_sexual_abuse	( 27:0.12 31:0.12 47:0.65 )
    (0.52,0.38)	Offender_profiling	( 27:0.11 31:0.14 47:0.52 65:0.11 )
    
    Best topcats
    (0.23,0.03)	Culture	( 31:0.39 47:0.23 65:0.16 )
    (0.14,0.11)	Belief	( 5:0.2 47:0.14 65:0.48 )
    (0.13,0.06)	Fiction	( 36:0.2 47:0.13 )
    (0.13,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    (0.08,0.04)	Thought	( 65:0.59 )
    (0.07,0.05)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )
    (0.07,0.03)	Business	( 17:0.38 28:0.11 31:0.12 )
    
    Keywords
    unit:134.0 state:131.0 law:78.0 crime:75.0 murder:69.0 peopl:53.0 prison:44.0 american:43.0 organ:34.0 right:31.0 histori:31.0 famili:29.0 sexual:27.0 crimin:27.0 lgbt:26.0 
    
    ============Cluster 48============
    20 best categories
    (0.97,0.95)	Landforms_of_Malheur_County,_Oregon	( 48:0.97 )
    (0.96,0.95)	Landforms_of_Baker_County,_Oregon	( 48:0.96 )
    (0.95,0.95)	Landforms_of_Wallowa_County,_Oregon	( 48:0.95 )
    (0.89,0.95)	Rivers_of_Idaho	( 48:0.89 )
    (0.93,0.91)	National_Forests_of_Montana	( 48:0.93 )
    (0.92,0.89)	Landforms_of_Klamath_County,_Oregon	( 48:0.92 )
    (0.91,0.91)	Dams_in_Idaho	( 48:0.91 )
    (0.88,0.92)	Mountains_of_Oregon	( 48:0.88 )
    (0.9,0.9)	Dams_in_Oregon	( 48:0.9 )
    (0.86,0.94)	Mountains_of_Wyoming	( 48:0.86 )
    (0.94,0.86)	Lakes_of_Oregon	( 48:0.94 )
    (0.91,0.88)	National_parks_in_Washington_%28state%29	( 48:0.91 )
    (0.89,0.88)	Klamath_River	( 48:0.89 )
    (0.94,0.82)	Streams_of_Oregon	( 48:0.94 )
    (0.8,0.95)	Rivers_of_Wyoming	( 48:0.8 )
    (0.9,0.84)	Protected_areas_of_Washington_County,_Utah	( 48:0.9 )
    (0.89,0.85)	Volcanism_of_Idaho	( 48:0.89 )
    (0.93,0.8)	Landforms_of_Glacier_County,_Montana	( 48:0.93 )
    (0.87,0.84)	Protected_areas_of_Iron_County,_Utah	( 48:0.87 )
    (0.79,0.92)	Tributaries_of_the_Columbia_River	( 0:0.1 48:0.79 )
    
    Best topcats
    (0.2,0.03)	Nature	( 17:0.16 48:0.2 72:0.22 )
    
    Keywords
    counti:1412.0 river:701.0 geographi:682.0 mountain:433.0 area:378.0 park:323.0 landform:299.0 state:293.0 nation:281.0 new:272.0 california:271.0 protect:255.0 lake:213.0 unit:174.0 rang:162.0 
    
    ============Cluster 49============
    20 best categories
    (0.73,0.73)	Sport_in_County_Cavan	( 49:0.73 50:0.22 )
    (0.7,0.71)	Gaelic_Athletic_Association_clubs_in_County_Kildare	( 49:0.7 50:0.17 )
    (0.67,0.68)	Gaelic_Athletic_Association_clubs_in_County_Kerry	( 49:0.67 50:0.16 )
    (0.66,0.66)	Gaelic_Athletic_Association_clubs_in_County_Tyrone	( 49:0.66 50:0.23 )
    (0.62,0.62)	Sport_in_County_Mayo	( 49:0.62 50:0.37 )
    (0.58,0.62)	Hurling_managers	( 49:0.58 50:0.21 93:0.18 )
    (0.55,0.64)	Iranian_clerics	( 20:0.11 49:0.55 95:0.23 )
    (0.51,0.67)	Towns_and_villages_in_County_Waterford	( 49:0.51 68:0.11 )
    (0.56,0.61)	All-Ireland_Senior_Hurling_Championship	( 49:0.56 50:0.42 )
    (0.59,0.58)	Gaelic_games_governing_bodies_in_Munster	( 49:0.59 50:0.33 )
    (0.57,0.57)	Sport_in_County_Clare	( 49:0.57 50:0.41 )
    (0.93,0.21)	Garryowen_Football_Club	( 49:0.93 )
    (0.48,0.66)	Towns_and_villages_in_County_Monaghan	( 49:0.48 53:0.1 59:0.13 )
    (0.55,0.57)	Irish_republicans_imprisoned_on_charges_of_terrorism	( 49:0.55 82:0.11 87:0.11 )
    (0.55,0.56)	Historic_constituencies_in_County_Antrim	( 49:0.55 87:0.32 )
    (0.55,0.56)	Historic_constituencies_in_County_Down	( 49:0.55 87:0.27 )
    (0.71,0.39)	Members_of_the_Assembly_of_Experts	( 49:0.71 95:0.22 )
    (0.58,0.52)	Gaelic_games_governing_bodies_in_Northern_Ireland	( 49:0.58 50:0.37 )
    (0.59,0.51)	Gaelic_games_governing_bodies_in_Ulster	( 49:0.59 50:0.35 )
    (0.54,0.55)	Westminster_constituencies_in_the_Republic_of_Ireland_%28historic%29	( 49:0.54 87:0.25 )
    
    Best topcats
    
    Keywords
    ireland:354.0 counti:336.0 northern:145.0 irish:137.0 footbal:120.0 peopl:97.0 gaelic:90.0 member:87.0 iranian:73.0 club:68.0 republ:63.0 dublin:58.0 from:58.0 associ:56.0 all:54.0 
    
    ============Cluster 50============
    20 best categories
    (0.97,0.98)	2000_in_Belgium	( 50:0.97 )
    (0.96,0.97)	FIFA_club_competitions	( 50:0.96 )
    (0.94,0.94)	Sport_in_Lille	( 50:0.94 )
    (0.95,0.93)	1986_in_Mexico	( 50:0.95 )
    (0.91,0.96)	National_sports_teams_of_Iceland	( 50:0.91 )
    (0.95,0.92)	Defunct_UEFA_club_competitions	( 50:0.95 )
    (0.97,0.9)	Youth_football_in_Italy	( 50:0.97 )
    (0.94,0.92)	2007%E2%80%9308_in_Austrian_football	( 50:0.94 )
    (0.94,0.92)	Liechtenstein_football_clubs	( 50:0.94 )
    (0.91,0.93)	National_sports_teams_of_Malta	( 50:0.91 )
    (0.91,0.93)	Sport_in_Bordeaux	( 50:0.91 )
    (0.92,0.92)	Football_leagues_in_S%C3%A3o_Paulo_%28state%29	( 50:0.92 )
    (0.9,0.9)	National_sports_teams_of_Paraguay	( 50:0.9 )
    (0.87,0.92)	Lower_Saxony_football_clubs	( 50:0.87 )
    (0.89,0.91)	National_sports_teams_of_Czechoslovakia	( 50:0.89 )
    (0.9,0.89)	Defunct_basketball_cup_competitions_in_Europe	( 50:0.9 )
    (0.88,0.9)	Sport_in_Nice	( 50:0.88 )
    (0.87,0.91)	National_sports_teams_of_Austria	( 50:0.87 )
    (0.87,0.9)	National_sports_teams_of_Bulgaria	( 50:0.87 )
    (0.89,0.88)	Thuringia_football_competitions	( 50:0.89 )
    
    Best topcats
    
    Keywords
    footbal:1166.0 sport:546.0 manag:424.0 team:415.0 club:414.0 nation:363.0 associ:313.0 cup:255.0 leagu:249.0 competit:231.0 rugbi:151.0 world:139.0 player:127.0 fifa:111.0 expatri:108.0 
    
    ============Cluster 51============
    20 best categories
    (0.95,0.97)	Edah_HaChareidis	( 51:0.95 )
    (0.91,0.96)	Chief_rabbis_of_Israel	( 51:0.91 )
    (0.97,0.86)	Schneersohn_dynasty	( 51:0.97 )
    (0.81,0.96)	Kollelim	( 42:0.12 51:0.81 )
    (0.81,0.96)	Musar_movement	( 51:0.81 )
    (0.85,0.86)	Chabad-Lubavitch_rabbis	( 51:0.85 )
    (0.77,0.92)	Haredi_Judaism_in_the_United_States	( 51:0.77 86:0.13 )
    (0.93,0.77)	Haredi_rabbis_in_Israel	( 51:0.93 )
    (0.8,0.89)	Religious_Zionist_organizations	( 51:0.8 87:0.13 )
    (0.86,0.83)	American_Hasidic_rabbis	( 51:0.86 )
    (0.87,0.82)	Religious_Israeli_communities	( 51:0.87 )
    (0.71,0.96)	Ger_Hasidism	( 51:0.71 56:0.21 )
    (0.83,0.79)	Israeli_Kahanists	( 51:0.83 )
    (0.86,0.72)	Rebbes_of_Lubavitch	( 51:0.86 )
    (0.71,0.86)	Israeli_people_of_Latvian_origin	( 51:0.71 76:0.19 )
    (0.96,0.6)	Sanz_Hasidism	( 51:0.96 )
    (0.6,0.95)	Rabbinical_organizations	( 31:0.2 51:0.6 )
    (0.75,0.78)	Jerusalem_rabbis	( 51:0.75 72:0.21 )
    (0.85,0.68)	Israeli_Orthodox_rabbis	( 51:0.85 )
    (0.9,0.59)	Religious_Zionist_yeshivot	( 51:0.9 )
    
    Best topcats
    
    Keywords
    israel:236.0 jewish:157.0 isra:149.0 peopl:97.0 rabbi:91.0 palestinian:71.0 jew:66.0 from:52.0 judaism:50.0 orthodox:50.0 politician:45.0 jerusalem:41.0 histori:40.0 hebrew:35.0 arab:32.0 
    
    ============Cluster 52============
    20 best categories
    (0.4,0.0)	Phytoseiidae	( 18:0.12 21:0.11 52:0.4 )
    
    Best topcats
    
    Keywords
    phytoseiida:1.0 
    
    ============Cluster 53============
    20 best categories
    (0.95,0.94)	Government_agencies_established_in_1903	( 53:0.95 )
    (0.61,0.95)	Populated_places_in_Pickaway_County,_Ohio	( 0:0.17 42:0.1 53:0.61 )
    (0.58,0.98)	Populated_places_in_Preble_County,_Ohio	( 0:0.25 53:0.58 )
    (0.86,0.63)	Michigan_counties	( 53:0.86 )
    (0.58,0.9)	Populated_places_in_Brown_County,_Ohio	( 0:0.25 53:0.58 )
    (0.61,0.85)	Populated_places_in_Clermont_County,_Ohio	( 0:0.22 53:0.61 )
    (0.5,0.94)	Populated_places_in_Van_Wert_County,_Ohio	( 0:0.22 53:0.5 )
    (0.59,0.85)	Populated_places_in_Washington_County,_Ohio	( 0:0.2 53:0.59 )
    (0.54,0.89)	Populated_places_in_Harrison_County,_Ohio	( 0:0.18 53:0.54 )
    (0.52,0.91)	Populated_places_in_Benton_County,_Iowa	( 0:0.32 53:0.52 )
    (0.45,0.98)	Populated_places_in_Allen_County,_Ohio	( 0:0.23 42:0.23 53:0.45 )
    (0.51,0.91)	Censuses_in_the_United_States	( 41:0.13 53:0.51 59:0.15 )
    (0.46,0.95)	Populated_places_in_Shelby_County,_Ohio	( 0:0.24 53:0.46 )
    (0.53,0.87)	Recurring_events_established_in_1790	( 41:0.12 53:0.53 59:0.16 )
    (0.51,0.89)	Populated_places_in_Delaware_County,_Iowa	( 0:0.24 42:0.1 53:0.51 )
    (0.47,0.91)	Populated_places_in_Crawford_County,_Ohio	( 0:0.3 53:0.47 )
    (0.49,0.9)	Populated_places_in_Fayette_County,_Iowa	( 0:0.41 53:0.49 )
    (0.48,0.91)	Populated_places_in_Athens_County,_Ohio	( 0:0.15 42:0.11 53:0.48 94:0.1 )
    (0.49,0.88)	Populated_places_in_Lawrence_County,_Ohio	( 0:0.24 42:0.14 53:0.49 )
    (0.43,0.93)	Populated_places_in_Wayne_County,_Ohio	( 0:0.31 42:0.15 53:0.43 )
    
    Best topcats
    (0.89,0.01)	Geography	( 53:0.89 )
    
    Keywords
    counti:1811.0 place:533.0 popul:501.0 ohio:208.0 michigan:203.0 township:198.0 virginia:183.0 area:171.0 geographi:156.0 pennsylvania:154.0 carolina:151.0 north:143.0 missouri:99.0 indiana:96.0 new:93.0 
    
    ============Cluster 54============
    20 best categories
    (0.94,0.99)	Comics_by_Brian_Michael_Bendis	( 54:0.94 )
    (0.94,0.99)	Comics_by_Geoff_Johns	( 54:0.94 )
    (0.94,0.99)	Comics_by_Keith_Giffen	( 54:0.94 )
    (0.94,0.99)	Comics_by_Mark_Waid	( 54:0.94 )
    (0.95,0.97)	Marvel_Comics_aliens	( 54:0.95 )
    (0.96,0.95)	Marvel_Comics_characters_who_use_magic	( 54:0.96 )
    (0.95,0.95)	Marvel_Comics_species	( 54:0.95 )
    (0.97,0.93)	Marvel_Comics_teams	( 54:0.97 )
    (0.92,0.97)	Fictional_cubes	( 54:0.92 )
    (0.91,0.97)	Fictional_organizations_in_Marvel_Comics	( 54:0.91 )
    (0.9,0.98)	Marvel_Comics_characters_with_superhuman_strength	( 54:0.9 )
    (0.96,0.92)	Marvel_Comics_characters_who_have_mental_powers	( 54:0.96 )
    (0.88,0.98)	Maximals_%28Transformers%29	( 54:0.88 )
    (0.94,0.93)	Marvel_Comics_immortals	( 54:0.94 )
    (0.9,0.97)	Marvel_Comics_supervillains	( 54:0.9 )
    (0.94,0.93)	DC_Comics_characters_who_use_magic	( 54:0.94 )
    (0.94,0.91)	Fictional_living_planets	( 54:0.94 )
    (0.95,0.9)	Comics_by_Chris_Claremont	( 54:0.95 )
    (0.93,0.92)	DC_Comics_dimensions	( 54:0.93 )
    (0.91,0.94)	Comics_by_Jim_Lee	( 54:0.91 )
    
    Best topcats
    (0.08,0.04)	Fiction	( 36:0.2 47:0.13 )
    
    Keywords
    fiction:600.0 comic:463.0 charact:459.0 introduc:138.0 creat:100.0 peopl:77.0 marvel:74.0 public:63.0 titl:58.0 debut:58.0 establish:57.0 from:56.0 seri:53.0 superhero:42.0 american:40.0 
    
    ============Cluster 55============
    20 best categories
    (0.96,0.98)	Xanthorhoini	( 55:0.96 )
    (0.95,0.96)	Depressariinae	( 55:0.95 )
    (0.97,0.92)	Apameini	( 55:0.97 )
    (0.84,0.98)	Yponomeutidae	( 55:0.84 )
    (0.88,0.9)	Plusiinae	( 55:0.88 )
    (0.83,0.93)	Gelechiidae	( 55:0.83 )
    (0.82,0.94)	Hypeninae	( 55:0.82 71:0.16 )
    (0.95,0.66)	Catocalini	( 55:0.95 )
    (0.81,0.78)	Heliothinae	( 21:0.15 55:0.81 )
    (0.87,0.7)	Ophiusina	( 55:0.87 71:0.1 )
    (0.73,0.81)	Catocalina	( 55:0.73 71:0.19 )
    (0.94,0.6)	Acronictinae	( 55:0.94 )
    (0.57,0.95)	Coleophoridae	( 21:0.23 22:0.11 55:0.57 )
    (0.8,0.67)	Arctiinae	( 55:0.8 71:0.1 )
    (0.98,0.49)	Chesiadini	( 55:0.98 )
    (0.84,0.61)	Eupitheciini	( 55:0.84 )
    (0.69,0.75)	Jukebox_manufacturers	( 27:0.18 55:0.69 )
    (0.86,0.57)	Hadeninae	( 55:0.86 )
    (0.96,0.48)	Hadenini	( 55:0.96 )
    (0.89,0.47)	Orthosiini	( 55:0.89 )
    
    Best topcats
    
    Keywords
    music:123.0 instrument:123.0 member:103.0 guitarist:40.0 peopl:29.0 bass:29.0 from:29.0 musician:28.0 rock:27.0 guitar:26.0 american:26.0 drummer:23.0 metal:22.0 band:21.0 heavi:20.0 
    
    ============Cluster 56============
    20 best categories
    (0.99,0.99)	Koszalin_County	( 56:0.99 )
    (1.0,0.98)	Land_counties_of_Podlaskie_Voivodeship	( 56:1.0 )
    (0.99,0.99)	Drawsko_County	( 56:0.99 )
    (0.99,0.98)	Stargard_County	( 56:0.99 )
    (0.99,0.98)	Radomsko_County	( 56:0.99 )
    (1.0,0.98)	Land_counties_of_West_Pomeranian_Voivodeship	( 56:1.0 )
    (0.99,0.98)	Che%C5%82m_County	( 56:0.99 )
    (0.99,0.99)	J%C4%99drzej%C3%B3w_County	( 56:0.99 )
    (0.99,0.98)	Cz%C4%99stochowa_County	( 56:0.99 )
    (0.98,0.99)	W%C5%82oc%C5%82awek_County	( 56:0.98 )
    (0.99,0.98)	Soko%C5%82%C3%B3w_County	( 56:0.99 )
    (0.99,0.98)	Kielce_County	( 56:0.99 )
    (0.99,0.98)	%C5%9Awiecie_County	( 56:0.99 )
    (0.99,0.98)	W%C4%85growiec_County	( 56:0.99 )
    (0.99,0.98)	Opoczno_County	( 56:0.99 )
    (0.99,0.98)	Elbl%C4%85g_County	( 56:0.99 )
    (0.99,0.98)	Goleni%C3%B3w_County	( 56:0.99 )
    (0.99,0.98)	Lublin_County	( 56:0.99 )
    (0.99,0.98)	Gryfice_County	( 56:0.99 )
    (0.99,0.98)	Gosty%C5%84_County	( 56:0.99 )
    
    Best topcats
    
    Keywords
    counti:468.0 villag:186.0 voivodeship:73.0 poland:36.0 citi:19.0 town:18.0 gmina:17.0 land:16.0 pomeranian:13.0 miner:11.0 silesian:10.0 nowi:10.0 bia:9.0 opol:8.0 district:8.0 
    
    ============Cluster 57============
    20 best categories
    (0.81,0.98)	Path%C3%A9_films	( 27:0.15 57:0.81 )
    (0.81,0.76)	1930s_romance_films	( 27:0.16 57:0.81 )
    (0.73,0.8)	1940s_drama_films	( 57:0.73 70:0.14 )
    (0.73,0.78)	1940s_comedy_films	( 57:0.73 70:0.12 )
    (0.73,0.76)	1940s_romance_films	( 27:0.22 57:0.73 )
    (0.79,0.7)	1920s_comedy_films	( 57:0.79 70:0.12 )
    (0.73,0.74)	1950s_drama_films	( 57:0.73 70:0.12 )
    (0.74,0.72)	1930s_drama_films	( 57:0.74 70:0.16 )
    (0.75,0.71)	1950s_comedy_films	( 57:0.75 88:0.1 )
    (0.75,0.7)	1930s_comedy_films	( 57:0.75 70:0.13 )
    (0.67,0.77)	American_crime_thriller_films	( 57:0.67 )
    (0.76,0.66)	Gainsborough_Pictures_films	( 57:0.76 88:0.2 )
    (0.68,0.69)	Hammer_Film_Productions_films	( 57:0.68 88:0.11 )
    (0.67,0.7)	1920s_romance_films	( 27:0.28 57:0.67 )
    (0.79,0.56)	Silent_films	( 57:0.79 70:0.16 )
    (0.66,0.67)	1950s_romance_films	( 27:0.32 57:0.66 )
    (0.71,0.63)	1960s_comedy_films	( 57:0.71 )
    (0.68,0.63)	Films_directed_by_Michael_Powell	( 27:0.17 57:0.68 88:0.11 )
    (0.69,0.62)	Films_set_in_the_1800s	( 27:0.24 57:0.69 )
    (0.61,0.69)	British_horror_films	( 57:0.61 88:0.13 )
    
    Best topcats
    (0.17,0.07)	Film	( 27:0.44 57:0.17 )
    
    Keywords
    film:2770.0 direct:821.0 set:290.0 shot:178.0 about:101.0 american:100.0 base:95.0 comedi:89.0 fiction:85.0 award:71.0 best:70.0 war:65.0 drama:65.0 winner:58.0 languag:55.0 
    
    ============Cluster 58============
    20 best categories
    (0.97,0.98)	Swift_Current_Broncos_alumni	( 58:0.97 )
    (0.99,0.96)	Lethbridge_Hurricanes_alumni	( 58:0.99 )
    (0.98,0.96)	Rouyn-Noranda_Huskies_alumni	( 58:0.98 )
    (0.99,0.95)	Prince_George_Cougars_alumni	( 58:0.99 )
    (0.98,0.96)	Kamloops_Blazers_alumni	( 58:0.98 )
    (0.98,0.96)	Tri-City_Americans_alumni	( 58:0.98 )
    (0.97,0.96)	Owen_Sound_Attack_alumni	( 58:0.97 )
    (0.98,0.95)	Kelowna_Rockets_alumni	( 58:0.98 )
    (0.97,0.95)	Gatineau_Olympiques_alumni	( 58:0.97 )
    (0.94,0.97)	Finnish_ice_hockey_players	( 58:0.94 )
    (0.92,0.99)	Winnipeg_Jets_%281979%E2%80%9396%29_players	( 58:0.92 )
    (0.96,0.94)	Saginaw_Spirit_alumni	( 58:0.96 )
    (0.95,0.95)	Erie_Otters_alumni	( 58:0.95 )
    (0.93,0.96)	Carolina_Hurricanes_players	( 58:0.93 )
    (0.91,0.98)	London_Knights_alumni	( 58:0.91 )
    (0.93,0.96)	Anaheim_Ducks_players	( 58:0.93 )
    (0.94,0.95)	Hamilton_Steelhawks_alumni	( 58:0.94 )
    (0.96,0.92)	Guelph_Royals_alumni	( 58:0.96 )
    (0.95,0.93)	Brantford_Alexanders_alumni	( 58:0.95 )
    (0.95,0.93)	Seattle_Breakers_alumni	( 58:0.95 )
    
    Best topcats
    
    Keywords
    player:593.0 hockei:464.0 peopl:191.0 from:178.0 leagu:150.0 alumni:137.0 team:108.0 sport:96.0 nation:70.0 ontario:66.0 canadian:66.0 draft:54.0 pick:51.0 coach:51.0 olymp:48.0 
    
    ============Cluster 59============
    20 best categories
    (0.67,0.82)	1763_in_law	( 59:0.67 )
    (0.79,0.62)	1802_in_France	( 59:0.79 )
    (0.83,0.58)	Haitian_Revolution	( 59:0.83 )
    (0.73,0.63)	Colonial_history_of_the_Ancien_R%C3%A9gime	( 2:0.12 59:0.73 )
    (0.8,0.55)	Latin_American_wars_of_independence	( 22:0.11 59:0.8 )
    (0.67,0.68)	1864_in_Brazil	( 59:0.67 81:0.15 )
    (0.67,0.68)	1864_in_Uruguay	( 59:0.67 81:0.15 )
    (0.67,0.68)	1870_in_Brazil	( 59:0.67 81:0.15 )
    (0.67,0.68)	1864_in_Paraguay	( 59:0.67 81:0.15 )
    (0.67,0.68)	1870_in_Paraguay	( 59:0.67 81:0.15 )
    (0.67,0.68)	1870_in_Uruguay	( 59:0.67 81:0.15 )
    (0.76,0.58)	Rebellions_against_the_Spanish_Empire	( 59:0.76 81:0.11 )
    (0.7,0.64)	Conflicts_in_1524	( 5:0.11 59:0.7 )
    (0.7,0.62)	Treaties_of_Austria-Hungary	( 59:0.7 66:0.16 )
    (0.67,0.64)	Conflicts_in_1525	( 18:0.11 59:0.67 )
    (0.66,0.63)	1830_in_Russia	( 59:0.66 66:0.23 )
    (0.67,0.61)	Civil_wars_involving_the_states_and_peoples_of_Oceania	( 59:0.67 84:0.17 )
    (0.7,0.58)	Conflicts_in_1830	( 18:0.15 59:0.7 )
    (0.66,0.62)	Conflicts_in_1739	( 13:0.11 59:0.66 )
    (0.65,0.63)	1831_in_Russia	( 59:0.65 66:0.24 )
    
    Best topcats
    (0.26,0.11)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )
    (0.15,0.07)	History	( 59:0.15 65:0.53 )
    (0.15,0.01)	Philosophy	( 31:0.16 59:0.15 65:0.55 )
    (0.02,0.09)	Chronology	( 64:0.61 74:0.18 )
    
    Keywords
    histori:885.0 war:670.0 peopl:399.0 state:357.0 conflict:336.0 unit:330.0 centuri:330.0 involv:317.0 militari:247.0 american:240.0 battl:209.0 treati:175.0 relat:164.0 empir:155.0 franc:142.0 
    
    ============Cluster 60============
    20 best categories
    (0.91,0.93)	Maldhari_communities	( 60:0.91 )
    (0.93,0.88)	Cities_and_towns_in_Tiruchirapalli_district	( 60:0.93 )
    (0.9,0.9)	Goan_society	( 60:0.9 )
    (0.93,0.87)	Social_groups_of_Uttarakhand	( 60:0.93 )
    (0.92,0.86)	Hindu_temples_in_Uttarakhand	( 60:0.92 )
    (0.88,0.9)	Social_groups_in_Orissa	( 60:0.88 )
    (0.92,0.83)	Tribes_of_Kutch	( 60:0.92 )
    (0.93,0.81)	Muslim_communities_of_Bihar	( 60:0.93 )
    (0.89,0.84)	Cities_and_towns_in_Mathura_district	( 60:0.89 )
    (0.76,0.96)	Rajput_clans_of_Uttar_Pradesh	( 60:0.76 )
    (0.92,0.77)	Shekhawati	( 60:0.92 )
    (0.84,0.85)	Cities_and_towns_in_Haridwar_district	( 60:0.84 )
    (0.82,0.87)	Cities_and_towns_in_Udupi_district	( 60:0.82 )
    (0.77,0.9)	Hindu_temples_in_Bagalkot_district	( 23:0.2 60:0.77 )
    (0.81,0.85)	Gotras	( 60:0.81 72:0.17 )
    (0.85,0.81)	Cities_and_towns_in_Junagadh_district	( 60:0.85 )
    (0.82,0.84)	Cities_and_towns_in_Kannur_district	( 60:0.82 )
    (0.84,0.81)	Muslim_communities_of_Uttar_Pradesh	( 60:0.84 )
    (0.81,0.83)	Cities_and_towns_in_Kolhapur_district	( 60:0.81 )
    (0.88,0.76)	Cities_and_towns_in_Solapur_district	( 60:0.88 )
    
    Best topcats
    
    Keywords
    district:426.0 india:235.0 citi:195.0 town:184.0 indian:98.0 hindu:82.0 railwai:82.0 buddhist:78.0 place:78.0 popul:71.0 pradesh:70.0 histori:67.0 peopl:60.0 pakistan:59.0 languag:50.0 
    
    ============Cluster 61============
    20 best categories
    (0.96,0.87)	Shipwrecks_in_the_Philippine_Sea	( 61:0.96 )
    (0.96,0.8)	Missing_submarines_of_World_War_II	( 61:0.96 )
    (0.76,0.97)	Trawlers	( 59:0.12 61:0.76 )
    (0.87,0.87)	World_War_II_submarines_of_Japan	( 61:0.87 )
    (0.88,0.82)	Maritime_incidents_in_1945	( 61:0.88 )
    (0.79,0.91)	Shipwrecks_in_France	( 61:0.79 89:0.12 )
    (0.82,0.87)	Essex_class_aircraft_carriers	( 61:0.82 )
    (0.82,0.85)	Monitors	( 59:0.12 61:0.82 )
    (0.69,0.96)	Missing_ships	( 59:0.15 61:0.69 )
    (0.82,0.84)	U-boats_sunk_in_1945	( 61:0.82 66:0.17 )
    (0.81,0.82)	Maritime_incidents_in_1944	( 61:0.81 )
    (0.77,0.84)	Maritime_incidents_in_1943	( 61:0.77 )
    (0.82,0.78)	United_States_Navy_Georgia-related_ships	( 61:0.82 )
    (0.78,0.81)	Clemson_class_destroyers	( 61:0.78 82:0.16 )
    (0.83,0.76)	Victorian_era_naval_ships_of_the_United_Kingdom	( 61:0.83 )
    (0.67,0.9)	Military_units_and_formations_of_the_Royal_Navy_in_World_War_II	( 13:0.12 61:0.67 )
    (0.67,0.88)	Defunct_shipbuilding_companies_of_the_United_States	( 61:0.67 86:0.11 )
    (0.7,0.85)	Ships_damaged_by_aircraft	( 61:0.7 )
    (0.69,0.85)	Baltic_operations_of_World_War_I	( 61:0.69 66:0.14 )
    (0.88,0.66)	World_War_II_patrol_vessels_of_the_United_States	( 61:0.88 )
    
    Best topcats
    
    Keywords
    ship:398.0 unit:335.0 navi:301.0 state:273.0 war:210.0 class:187.0 world:139.0 naval:112.0 royal:93.0 built:90.0 battl:74.0 shipwreck:73.0 kingdom:67.0 island:67.0 militari:62.0 
    
    ============Cluster 62============
    20 best categories
    (0.92,0.97)	ABBA_albums	( 62:0.92 )
    (0.92,0.94)	Texas_%28band%29_songs	( 62:0.92 )
    (0.97,0.88)	Songs_written_by_Pete_Waterman	( 62:0.97 )
    (0.91,0.93)	Songs_about_telephones	( 62:0.91 )
    (0.85,0.96)	1975_compilation_albums	( 62:0.85 )
    (0.82,0.97)	1989_compilation_albums	( 62:0.82 63:0.15 )
    (0.85,0.95)	Take_That_songs	( 62:0.85 )
    (0.8,0.97)	1990_compilation_albums	( 62:0.8 )
    (0.81,0.94)	1981_compilation_albums	( 62:0.81 63:0.16 )
    (0.83,0.91)	Donna_Summer_songs	( 62:0.83 )
    (0.77,0.97)	2009_compilation_albums	( 62:0.77 )
    (0.9,0.84)	Annie_Lennox_songs	( 62:0.9 )
    (0.78,0.95)	1992_compilation_albums	( 62:0.78 63:0.16 )
    (0.87,0.86)	Kid_Rock_songs	( 62:0.87 )
    (0.87,0.85)	Foreigner_songs	( 62:0.87 )
    (0.87,0.85)	Sony_Music_Entertainment_compilation_albums	( 62:0.87 )
    (0.8,0.92)	2010_compilation_albums	( 62:0.8 )
    (0.88,0.83)	Eurythmics_songs	( 62:0.88 )
    (0.85,0.86)	1979_compilation_albums	( 62:0.85 )
    (0.81,0.86)	Billy_Idol_songs	( 11:0.15 62:0.81 )
    
    Best topcats
    
    Keywords
    song:2593.0 album:1885.0 written:826.0 music:716.0 produc:677.0 record:588.0 group:265.0 from:180.0 singl:177.0 musician:170.0 singer:157.0 video:152.0 band:152.0 compil:144.0 rock:142.0 
    
    ============Cluster 63============
    20 best categories
    (0.94,0.93)	Finnish_death_metal_musical_groups	( 63:0.94 )
    (0.92,0.96)	English_death_metal_musical_groups	( 63:0.92 )
    (0.93,0.93)	Gorgoroth	( 63:0.93 )
    (0.87,0.96)	British_thrash_metal_musical_groups	( 63:0.87 )
    (0.89,0.94)	Swedish_death_metal_musical_groups	( 63:0.89 )
    (0.9,0.91)	Swiss_heavy_metal_musical_groups	( 63:0.9 )
    (0.87,0.92)	American_death_metal_musical_groups	( 63:0.87 )
    (0.89,0.89)	Metal_Blade_Records_artists	( 63:0.89 )
    (0.86,0.92)	American_power_metal_musical_groups	( 63:0.86 )
    (0.91,0.86)	Deathcore_musical_groups	( 63:0.91 )
    (0.9,0.86)	Danish_heavy_metal_musical_groups	( 63:0.9 )
    (0.85,0.89)	Canadian_death_metal_musical_groups	( 63:0.85 )
    (0.83,0.9)	Symphonic_black_metal_musical_groups	( 63:0.83 )
    (0.83,0.85)	American_thrash_metal_musical_groups	( 63:0.83 )
    (0.74,0.94)	Heavy_metal_musical_groups_from_New_York	( 63:0.74 )
    (0.78,0.9)	Rock_music_groups_from_Washington,_D.C.	( 62:0.13 63:0.78 )
    (0.98,0.68)	Opeth	( 63:0.98 )
    (0.94,0.71)	Brazilian_heavy_metal_musical_groups	( 63:0.94 )
    (0.79,0.85)	Mathcore_musical_groups	( 62:0.1 63:0.79 )
    (0.78,0.86)	American_metalcore_musical_groups	( 63:0.78 )
    
    Best topcats
    
    Keywords
    music:859.0 group:837.0 album:609.0 rock:381.0 member:373.0 from:325.0 metal:320.0 record:281.0 musician:202.0 band:169.0 produc:164.0 artist:143.0 heavi:137.0 song:127.0 american:123.0 
    
    ============Cluster 64============
    20 best categories
    (0.97,0.98)	Aemilii	( 64:0.97 )
    (0.97,0.98)	Ancient_Macedonian_dynasties	( 64:0.97 )
    (0.95,0.94)	Twenty-sixth_dynasty_of_Egypt	( 64:0.95 )
    (0.94,0.94)	Twenty-second_dynasty_of_Egypt	( 64:0.94 )
    (0.92,0.96)	Twenty-fifth_dynasty_of_Egypt	( 64:0.92 )
    (0.94,0.94)	Praetorian_Guard	( 64:0.94 )
    (0.94,0.94)	Members_and_leaders_of_the_Praetorian_guard	( 64:0.94 )
    (0.93,0.94)	Licinii	( 64:0.93 )
    (0.87,0.98)	1st-century_BC_deaths	( 64:0.87 )
    (0.89,0.97)	Claudii	( 64:0.89 )
    (0.97,0.88)	63_BC	( 64:0.97 )
    (0.99,0.85)	44_BC	( 64:0.99 )
    (0.92,0.92)	Thirteenth_dynasty_of_Egypt	( 64:0.92 )
    (0.94,0.88)	Monarchs_of_British_tribes	( 64:0.94 )
    (0.86,0.97)	Ancient_Macedonians_killed_in_battle	( 64:0.86 )
    (0.86,0.93)	Commagene	( 64:0.86 )
    (0.86,0.92)	Bosporan_Kingdom	( 64:0.86 )
    (0.82,0.96)	Egyptian_people_of_Nubian_descent	( 64:0.82 )
    (0.87,0.92)	Osroene	( 64:0.87 )
    (0.89,0.89)	Twentieth_dynasty_of_Egypt	( 64:0.89 )
    
    Best topcats
    (0.61,0.07)	Chronology	( 64:0.61 74:0.18 )
    
    Keywords
    ancient:434.0 roman:299.0 centuri:270.0 greek:202.0 peopl:159.0 place:109.0 site:107.0 archaeolog:105.0 popul:105.0 histori:98.0 greec:92.0 empir:75.0 egypt:66.0 provinc:58.0 war:54.0 
    
    ============Cluster 65============
    20 best categories
    (0.99,0.93)	Arguments_in_philosophy_of_mind	( 65:0.99 )
    (0.94,0.96)	Immanuel_Kant	( 65:0.94 )
    (0.93,0.93)	Deontological_ethics	( 65:0.93 )
    (0.97,0.87)	Normative_ethics	( 65:0.97 )
    (0.94,0.9)	Social_epistemology	( 65:0.94 )
    (0.98,0.82)	Analytic_philosophy	( 65:0.98 )
    (0.93,0.85)	Georg_Wilhelm_Friedrich_Hegel	( 65:0.93 )
    (0.89,0.88)	Michel_Foucault	( 65:0.89 )
    (0.88,0.88)	David_Hume	( 65:0.88 )
    (0.93,0.83)	Kantianism	( 65:0.93 )
    (0.99,0.75)	Contemporary_philosophy	( 65:0.99 )
    (0.99,0.74)	Theories_of_language	( 65:0.99 )
    (0.99,0.74)	Pragmatism	( 65:0.99 )
    (0.93,0.79)	Logic_literature	( 65:0.93 )
    (0.85,0.86)	Alfred_North_Whitehead	( 65:0.85 )
    (0.91,0.78)	Evolutionary_psychology	( 65:0.91 )
    (0.97,0.71)	Philosophical_anthropology	( 65:0.97 )
    (0.95,0.74)	Neo-Marxism	( 65:0.95 )
    (0.74,0.94)	John_Locke	( 31:0.11 65:0.74 )
    (0.92,0.75)	Logical_positivism	( 65:0.92 )
    
    Best topcats
    (0.74,0.22)	Abstraction	( 65:0.74 )
    (0.55,0.39)	Philosophy	( 31:0.16 59:0.15 65:0.55 )
    (0.59,0.32)	Thought	( 65:0.59 )
    (0.68,0.21)	Science	( 65:0.68 74:0.15 )
    (0.48,0.29)	Belief	( 5:0.2 47:0.14 65:0.48 )
    (0.48,0.16)	Religion	( 65:0.48 72:0.34 )
    (0.53,0.07)	History	( 59:0.15 65:0.53 )
    (0.34,0.19)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )
    (0.33,0.11)	Mathematics	( 65:0.33 99:0.65 )
    (0.33,0.1)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )
    (0.29,0.12)	Society	( 17:0.13 31:0.31 65:0.29 )
    (0.25,0.06)	Physics	( 65:0.25 99:0.54 )
    (0.21,0.08)	Biology	( 65:0.21 91:0.3 )
    (0.08,0.19)	Nature	( 17:0.16 48:0.2 72:0.22 )
    (0.16,0.11)	Culture	( 31:0.39 47:0.23 65:0.16 )
    (0.18,0.06)	Technology	( 17:0.35 26:0.24 65:0.18 )
    (0.12,0.11)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    (0.15,0.05)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )
    (0.08,0.11)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.13,0.05)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )
    (0.11,0.05)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    (0.07,0.06)	Health	( 17:0.24 91:0.38 )
    (0.08,0.02)	Business	( 17:0.38 28:0.11 31:0.12 )
    
    Keywords
    philosoph:153.0 univ:107.0 book:90.0 philosophi:87.0 peopl:67.0 theori:65.0 scienc:65.0 faculti:64.0 from:53.0 polit:53.0 theorist:48.0 writer:46.0 american:46.0 psycholog:46.0 german:45.0 
    
    ============Cluster 66============
    20 best categories
    (0.79,0.76)	White_Rose	( 66:0.79 )
    (0.67,0.88)	Nazi_leaders_executed_in_Poland	( 59:0.14 66:0.67 )
    (0.68,0.84)	People_convicted_by_the_United_States_Nuremberg_Military_Tribunals	( 66:0.68 )
    (0.74,0.75)	Executed_Widerstand_members	( 66:0.74 )
    (0.79,0.55)	German_police_chiefs	( 66:0.79 )
    (0.65,0.68)	German_judges	( 41:0.15 66:0.65 )
    (0.58,0.72)	Communists_in_the_German_Resistance	( 20:0.37 66:0.58 )
    (0.55,0.74)	Ministers_of_the_Hamburg_State_Government	( 20:0.24 66:0.55 )
    (0.57,0.71)	Romanian_linguists	( 66:0.57 )
    (0.57,0.67)	People_executed_by_the_People%27s_Republic_of_Poland	( 13:0.28 66:0.57 )
    (0.62,0.61)	Members_of_July_20_plot	( 13:0.11 66:0.62 )
    (0.63,0.6)	Polish_people_who_died_in_prison_custody	( 13:0.21 20:0.14 66:0.63 )
    (0.61,0.61)	Failed_assassins_of_Adolf_Hitler	( 13:0.16 66:0.61 )
    (0.62,0.59)	November_Uprising_participants	( 66:0.62 89:0.16 )
    (0.55,0.66)	Catholic_resistance_to_Hitler	( 5:0.16 59:0.12 66:0.55 )
    (0.52,0.67)	Resistance_members_killed_by_Nazi_Germany	( 66:0.52 89:0.14 )
    (0.43,0.76)	Einsatzgruppen	( 47:0.14 59:0.25 66:0.43 )
    (0.7,0.48)	Christian_Social_Union_of_Bavaria_politicians	( 66:0.7 87:0.11 )
    (0.59,0.59)	Members_of_the_German_Reichstag	( 13:0.14 59:0.17 66:0.59 )
    (0.59,0.58)	Die_%C3%84rzte_songs	( 62:0.3 66:0.59 )
    
    Best topcats
    
    Keywords
    peopl:532.0 from:310.0 german:298.0 germani:220.0 polish:195.0 war:174.0 romanian:165.0 univ:118.0 histori:115.0 poland:114.0 counti:114.0 world:113.0 politician:106.0 militari:101.0 parti:85.0 
    
    ============Cluster 67============
    20 best categories
    (0.98,0.99)	Colombian_racecar_drivers	( 67:0.98 )
    (0.98,0.99)	Champ_Car_teams	( 67:0.98 )
    (0.99,0.97)	Spanish_Formula_One_drivers	( 67:0.99 )
    (0.97,0.99)	Indy_Racing_League_teams	( 67:0.97 )
    (0.96,0.98)	Swiss_racecar_drivers	( 67:0.96 )
    (0.94,0.99)	American_auto_racing_teams	( 67:0.94 )
    (0.98,0.94)	Polish_racecar_drivers	( 67:0.98 )
    (0.97,0.94)	2007_in_NASCAR	( 67:0.97 )
    (0.92,0.98)	Brazilian_racecar_drivers	( 67:0.92 )
    (0.91,0.99)	GP2_Series_drivers	( 67:0.91 )
    (0.92,0.95)	Formula_Three_Euroseries_drivers	( 67:0.92 )
    (0.9,0.97)	NASCAR_Nationwide_Series	( 67:0.9 )
    (0.94,0.93)	2009_in_NASCAR	( 67:0.94 )
    (0.88,0.98)	International_Formula_3000_drivers	( 67:0.88 )
    (0.93,0.92)	Spanish_racecar_drivers	( 67:0.93 )
    (0.88,0.97)	GP2_Asia_Series_drivers	( 67:0.88 )
    (0.89,0.96)	Russian_racecar_drivers	( 67:0.89 )
    (0.92,0.93)	DTM_drivers	( 67:0.92 )
    (0.86,0.99)	Penske	( 67:0.86 )
    (0.97,0.87)	International_Race_of_Champions	( 67:0.97 )
    
    Best topcats
    
    Keywords
    driver:241.0 race:199.0 formula:188.0 peopl:144.0 from:127.0 motorsport:99.0 counti:73.0 championship:69.0 nascar:66.0 venu:65.0 team:64.0 car:61.0 sport:60.0 grand:59.0 prix:54.0 
    
    ============Cluster 68============
    20 best categories
    (0.91,0.97)	Villages_in_Cumbria	( 68:0.91 )
    (0.9,0.97)	Villages_in_Leicestershire	( 68:0.9 )
    (0.89,0.97)	Civil_parishes_in_Leicestershire	( 68:0.89 )
    (0.82,0.98)	Villages_in_Buckinghamshire	( 68:0.82 )
    (0.81,0.98)	Villages_in_Oxfordshire	( 68:0.81 )
    (0.92,0.87)	Villages_in_North_Ayrshire	( 68:0.92 )
    (0.88,0.9)	Churches_in_Lincolnshire	( 68:0.88 )
    (0.87,0.88)	Districts_abolished_by_the_London_Government_Act_1963	( 68:0.87 )
    (0.83,0.9)	Villages_in_Derbyshire	( 68:0.83 )
    (0.89,0.84)	Villages_in_Northamptonshire	( 68:0.89 )
    (0.98,0.74)	Civil_parishes_in_Devon	( 68:0.98 )
    (0.77,0.93)	Civil_parishes_in_Buckinghamshire	( 68:0.77 )
    (0.86,0.84)	Deserted_medieval_villages_in_England	( 68:0.86 )
    (0.9,0.8)	Local_government_districts_of_North_Yorkshire	( 68:0.9 )
    (0.83,0.86)	Ghost_towns_in_England	( 68:0.83 )
    (0.89,0.77)	Civil_parishes_in_Lancashire	( 68:0.89 )
    (0.89,0.77)	Nature_reserves_in_Lincolnshire	( 68:0.89 )
    (0.75,0.88)	Towns_in_the_East_Riding_of_Yorkshire	( 68:0.75 )
    (0.81,0.82)	Districts_of_Swansea	( 68:0.81 )
    (0.9,0.72)	Districts_of_Cheshire	( 68:0.9 )
    
    Best topcats
    
    Keywords
    england:310.0 railwai:237.0 build:233.0 transport:230.0 station:188.0 london:161.0 scotland:160.0 town:159.0 kingdom:145.0 unit:143.0 list:142.0 district:141.0 site:138.0 west:133.0 histori:127.0 
    
    ============Cluster 69============
    20 best categories
    (0.97,0.95)	Blohm_&_Voss_aircraft	( 69:0.97 )
    (0.95,0.97)	Mixed-power_aircraft	( 69:0.95 )
    (0.98,0.91)	Guided_missiles_of_Canada	( 69:0.98 )
    (0.91,0.95)	Royal_Canadian_Air_Force_&_Canadian_Forces_Air_Command_guided_missiles	( 69:0.91 )
    (0.89,0.93)	Royal_New_Zealand_Air_Force_squadrons	( 69:0.89 )
    (0.93,0.89)	Military_units_and_formations_of_the_RNZAF_in_World_War_II	( 69:0.93 )
    (0.88,0.94)	Yakovlev	( 69:0.88 )
    (0.92,0.88)	United_States_Air_Force_organizations_in_Korea	( 69:0.92 )
    (0.85,0.94)	Lavochkin	( 69:0.85 )
    (0.82,0.96)	Air-to-surface_missiles_of_the_United_States	( 69:0.82 )
    (0.85,0.93)	Consolidated_aircraft	( 69:0.85 )
    (0.77,0.97)	Rocket-powered_aircraft	( 69:0.77 )
    (0.84,0.9)	Fighter_aircraft_of_the_Cold_War	( 69:0.84 )
    (0.94,0.8)	Gull-wing_aircraft	( 69:0.94 )
    (0.94,0.79)	Guided_missiles_of_the_United_States_Air_Force	( 69:0.94 )
    (0.82,0.9)	Grumman_aircraft	( 69:0.82 )
    (0.84,0.88)	North_American_Aviation	( 69:0.84 )
    (0.79,0.94)	World_War_II_ground_attack_aircraft_of_Germany	( 69:0.79 )
    (0.86,0.86)	Air-to-air_missiles_of_the_United_States	( 69:0.86 )
    (0.72,0.95)	Messerschmitt_aircraft	( 69:0.72 )
    
    Best topcats
    (0.06,0.06)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )
    
    Keywords
    unit:404.0 aircraft:340.0 air:339.0 forc:274.0 state:273.0 militari:267.0 war:164.0 aviat:108.0 world:107.0 royal:78.0 space:77.0 format:73.0 engin:70.0 spaceflight:68.0 missil:66.0 
    
    ============Cluster 70============
    20 best categories
    (0.26,0.28)	Deaths_from_stroke	( 70:0.26 )
    (0.14,0.35)	Murder,_Inc.	( 47:0.39 70:0.14 )
    (0.23,0.25)	Austrian_emigrants_to_the_United_States	( 27:0.12 65:0.1 70:0.23 76:0.22 )
    (0.23,0.25)	Hungarian_emigrants_to_the_United_States	( 70:0.23 76:0.22 82:0.11 )
    (0.21,0.23)	Deaths_from_heart_failure	( 25:0.11 70:0.21 )
    (0.29,0.14)	American_inventors	( 70:0.29 82:0.11 )
    (0.42,0.0)	Silent_film_directors	( 27:0.23 57:0.21 70:0.42 )
    (0.16,0.26)	German_film_actors	( 57:0.12 66:0.21 70:0.16 96:0.23 )
    (0.42,0.0)	American_silent_film_actors	( 70:0.42 96:0.38 )
    (0.42,0.0)	Silent_film_comedians	( 27:0.13 57:0.13 70:0.42 96:0.22 )
    (0.19,0.22)	Disease-related_deaths_in_California	( 70:0.19 96:0.3 )
    (0.02,0.38)	Canadian_film_actors	( 96:0.52 )
    (0.22,0.18)	Disease-related_deaths_in_New_York	( 27:0.21 70:0.22 82:0.17 96:0.16 )
    (0.25,0.15)	1915_deaths	( 38:0.1 70:0.25 )
    (0.39,0.0)	People_from_Beaver_County,_Utah	( 27:0.36 70:0.39 82:0.1 )
    (0.0,0.38)	19th-century_births	( 27:0.12 59:0.25 82:0.12 )
    (0.38,0.0)	1900_births	( 70:0.38 )
    (0.38,0.0)	Canadian_silent_film_actors	( 27:0.22 70:0.38 82:0.11 96:0.21 )
    (0.1,0.27)	Swedish_film_actors	( 27:0.12 45:0.15 57:0.11 96:0.34 )
    (0.36,0.0)	English_silent_film_actors	( 70:0.36 88:0.32 96:0.1 )
    
    Best topcats
    
    Keywords
    film:9.0 death:8.0 actor:7.0 american:6.0 silent:6.0 from:4.0 birth:3.0 burial:3.0 peopl:3.0 disea:3.0 unit:3.0 state:3.0 emigr:3.0 murder:3.0 german:2.0 
    
    ============Cluster 71============
    20 best categories
    (1.0,0.99)	Hypsogastropoda	( 71:1.0 )
    (1.0,0.99)	Caenogastropoda	( 71:1.0 )
    (1.0,0.94)	Neogastropoda	( 71:1.0 )
    (0.99,0.94)	Turridae	( 71:0.99 )
    (0.98,0.94)	Costellariidae	( 71:0.98 )
    (0.99,0.93)	Heterobranchia	( 71:0.99 )
    (0.94,0.93)	Fasciolariidae	( 71:0.94 )
    (0.96,0.77)	Conidae	( 71:0.96 )
    (0.99,0.64)	Littorinimorpha	( 71:0.99 )
    (0.85,0.59)	Malacologists	( 71:0.85 )
    (0.68,0.7)	Extinct_gastropods	( 21:0.18 71:0.68 )
    (0.83,0.52)	Swedish_naturalists	( 71:0.83 )
    (0.82,0.5)	Dutch_zoologists	( 71:0.82 )
    (0.38,0.91)	Botanists_active_in_Africa	( 21:0.2 71:0.38 89:0.28 )
    (0.8,0.49)	Gastropods	( 71:0.8 )
    (0.99,0.21)	Raphitominae	( 71:0.99 )
    (0.98,0.15)	Clathurellinae	( 71:0.98 )
    (0.52,0.59)	British_entomologists	( 38:0.25 71:0.52 )
    (0.89,0.22)	Austrian_zoologists	( 71:0.89 )
    (0.98,0.11)	Panpulmonata	( 71:0.98 )
    
    Best topcats
    
    Keywords
    fish:27.0 peopl:25.0 from:22.0 botanist:19.0 anim:18.0 zoologist:17.0 describ:16.0 new:14.0 german:12.0 film:10.0 swedish:10.0 french:10.0 naturalist:9.0 zealand:9.0 town:8.0 
    
    ============Cluster 72============
    20 best categories
    (0.99,0.97)	Norse_deities	( 72:0.99 )
    (0.98,0.98)	%C3%81satr%C3%BA_texts	( 72:0.98 )
    (0.98,0.97)	Divine_women_of_Zeus	( 72:0.98 )
    (0.98,0.97)	Magic_gods	( 72:0.98 )
    (0.97,0.97)	Woden	( 72:0.97 )
    (0.96,0.97)	Oracular_gods	( 72:0.96 )
    (0.98,0.94)	Dionysus_in_mythology	( 72:0.98 )
    (0.94,0.97)	Old_Norse_poetry	( 72:0.94 )
    (0.95,0.97)	Hunting_gods	( 72:0.95 )
    (0.97,0.93)	Old_Norse_literature	( 72:0.97 )
    (0.98,0.91)	Locations_in_Greek_underworld	( 72:0.98 )
    (0.91,0.97)	Fire_gods	( 72:0.91 )
    (0.97,0.91)	Skaldic_poetry	( 72:0.97 )
    (0.98,0.89)	%C3%86sir	( 72:0.98 )
    (0.98,0.87)	Eddic_poetry	( 72:0.98 )
    (0.87,0.97)	Scandinavian_legendary_creatures	( 72:0.87 )
    (0.96,0.86)	Solar_deities	( 72:0.96 )
    (0.86,0.95)	Roman_underworld	( 72:0.86 )
    (0.93,0.87)	Mythology_of_Argos	( 72:0.93 )
    (0.83,0.97)	Underworld_gods	( 72:0.83 )
    
    Best topcats
    (0.34,0.16)	Religion	( 65:0.48 72:0.34 )
    (0.22,0.01)	Nature	( 17:0.16 48:0.2 72:0.22 )
    (0.12,0.1)	Poetry	( 27:0.3 36:0.33 65:0.13 72:0.12 )
    (0.08,0.08)	Belief	( 5:0.2 47:0.14 65:0.48 )
    (0.09,0.06)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    (0.09,0.04)	History	( 59:0.15 65:0.53 )
    (0.08,0.04)	Fiction	( 36:0.2 47:0.13 )
    (0.02,0.08)	Chronology	( 64:0.61 74:0.18 )
    
    Keywords
    mytholog:177.0 ancient:165.0 centuri:157.0 greek:136.0 book:117.0 literatur:79.0 christian:79.0 peopl:72.0 god:71.0 religion:65.0 text:64.0 writer:58.0 histori:57.0 charact:57.0 roman:52.0 
    
    ============Cluster 73============
    20 best categories
    (0.89,0.88)	Fraternities_and_sororities_in_the_Philippines	( 73:0.89 )
    (0.97,0.79)	Fraternities_and_sororities_in_Canada	( 73:0.97 )
    (0.7,0.86)	United_States_National_Academies	( 31:0.1 73:0.7 )
    (0.75,0.79)	Mechanical_engineering_organizations	( 39:0.11 73:0.75 )
    (0.73,0.81)	ETH_Institutes	( 73:0.73 )
    (0.65,0.88)	Associations_related_to_the_Boy_Scouts_of_America	( 42:0.18 73:0.65 )
    (0.87,0.63)	National_Pan-Hellenic_Council	( 73:0.87 )
    (0.86,0.64)	Earth_sciences_awards	( 73:0.86 )
    (0.77,0.71)	Chemistry_societies	( 73:0.77 )
    (0.81,0.65)	Stanford_University_schools	( 42:0.13 73:0.81 )
    (0.98,0.48)	Fraternities_and_sororities_in_the_United_States	( 73:0.98 )
    (0.9,0.56)	Professional_fraternities_and_sororities	( 73:0.9 )
    (0.75,0.71)	Postgraduate_schools_in_the_United_Kingdom	( 38:0.21 73:0.75 )
    (0.91,0.54)	Fraternities_and_sororities_based_in_Indianapolis,_Indiana	( 73:0.91 )
    (0.71,0.74)	1303_establishments	( 73:0.71 )
    (0.77,0.66)	Optometry_schools	( 42:0.12 73:0.77 )
    (0.74,0.67)	Education_in_Putnam_County,_Indiana	( 0:0.17 73:0.74 )
    (0.59,0.82)	Educational_institutions_established_in_1823	( 42:0.13 68:0.11 73:0.59 )
    (0.67,0.72)	Lindenthal,_Cologne	( 66:0.28 73:0.67 )
    (0.77,0.62)	Claremont_Colleges	( 34:0.11 73:0.77 )
    
    Best topcats
    (0.19,0.14)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )
    (0.2,0.08)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )
    (0.14,0.07)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.09,0.08)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    (0.09,0.06)	Chemistry	( 91:0.43 99:0.27 )
    (0.09,0.06)	Biology	( 65:0.21 91:0.3 )
    (0.1,0.05)	Technology	( 17:0.35 26:0.24 65:0.18 )
    (0.06,0.05)	Health	( 17:0.24 91:0.38 )
    (0.04,0.07)	Physics	( 65:0.25 99:0.54 )
    
    Keywords
    univ:1545.0 colleg:790.0 educ:632.0 counti:376.0 establish:361.0 institut:321.0 school:279.0 state:233.0 unit:193.0 organ:181.0 new:172.0 build:138.0 structur:118.0 scienc:102.0 faculti:100.0 
    
    ============Cluster 74============
    20 best categories
    (0.96,0.82)	Parts_of_clothing	( 74:0.96 )
    (0.87,0.88)	Figured_fabrics	( 74:0.87 )
    (0.92,0.82)	Notions	( 74:0.92 )
    (0.81,0.86)	Net_fabrics	( 74:0.81 )
    (0.9,0.72)	Foundation_garments	( 74:0.9 )
    (0.84,0.76)	Neckwear	( 74:0.84 )
    (0.89,0.69)	Fabrics	( 74:0.89 )
    (0.84,0.73)	Hand_tools	( 74:0.84 )
    (0.78,0.75)	Needlework	( 23:0.11 74:0.78 )
    (0.74,0.77)	Ropework	( 74:0.74 )
    (0.9,0.6)	Clothing_by_function	( 74:0.9 )
    (0.78,0.71)	Trousers_and_shorts	( 74:0.78 )
    (0.7,0.77)	British_clothing	( 74:0.7 )
    (0.83,0.64)	Sewing	( 74:0.83 )
    (0.72,0.75)	History_of_clothing_%28Europe%29	( 5:0.14 74:0.72 )
    (0.79,0.66)	Tops_%28clothing%29	( 74:0.79 )
    (0.91,0.54)	Shirts	( 74:0.91 )
    (0.72,0.73)	National_costume	( 27:0.12 74:0.72 )
    (0.91,0.48)	Decorative_ropework	( 74:0.91 )
    (0.52,0.85)	Stitches	( 74:0.52 91:0.43 )
    
    Best topcats
    (0.18,0.1)	Chronology	( 64:0.61 74:0.18 )
    (0.17,0.08)	Architecture	( 17:0.28 23:0.33 74:0.17 )
    (0.19,0.06)	Arts	( 23:0.13 27:0.1 65:0.15 74:0.19 )
    (0.17,0.06)	Automobiles	( 17:0.13 39:0.39 74:0.17 )
    (0.1,0.09)	Biology	( 65:0.21 91:0.3 )
    (0.15,0.03)	Science	( 65:0.68 74:0.15 )
    (0.13,0.04)	Military	( 13:0.24 31:0.28 59:0.26 74:0.13 )
    (0.09,0.07)	Fiction	( 36:0.2 47:0.13 )
    (0.08,0.08)	Physics	( 65:0.25 99:0.54 )
    (0.05,0.11)	Nature	( 17:0.16 48:0.2 72:0.22 )
    (0.08,0.05)	Abstraction	( 65:0.74 )
    (0.09,0.03)	Film	( 27:0.44 57:0.17 )
    (0.02,0.1)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.06,0.05)	Gaming	( 10:0.46 27:0.2 )
    (0.06,0.05)	Chemistry	( 91:0.43 99:0.27 )
    (0.08,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    (0.06,0.04)	Education	( 17:0.13 31:0.11 42:0.39 65:0.12 )
    
    Keywords
    equip:58.0 cloth:51.0 art:51.0 music:47.0 weapon:40.0 symbol:39.0 nation:35.0 game:35.0 dog:33.0 anim:31.0 materi:31.0 breed:30.0 unit:29.0 type:28.0 terminolog:28.0 
    
    ============Cluster 75============
    20 best categories
    (0.77,0.93)	Dream_%28mixed_martial_arts%29	( 75:0.77 83:0.13 )
    (0.78,0.86)	Jamaican_boxers	( 75:0.78 )
    (0.74,0.84)	Strikeforce	( 75:0.74 )
    (0.91,0.66)	Mixed_martial_arts_events	( 75:0.91 )
    (0.63,0.93)	K-1_events	( 75:0.63 )
    (0.63,0.89)	Pride_Fighting_Championships	( 3:0.12 75:0.63 83:0.11 )
    (0.72,0.77)	Ukrainian_boxers	( 75:0.72 )
    (0.58,0.91)	World_Extreme_Cagefighting	( 3:0.1 75:0.58 83:0.11 93:0.11 )
    (0.56,0.86)	Super-middleweights_boxers	( 75:0.56 82:0.12 )
    (0.53,0.87)	Light-middleweight_boxers	( 75:0.53 )
    (0.64,0.76)	Cruiserweight_boxers	( 3:0.11 75:0.64 )
    (0.69,0.67)	Nigerian_boxers	( 45:0.1 75:0.69 )
    (0.37,0.94)	Mixed_martial_arts_training_facilities	( 3:0.21 27:0.1 75:0.37 )
    (0.57,0.74)	Super-bantamweight_boxers	( 3:0.11 75:0.57 )
    (0.7,0.58)	Meistriliiga	( 50:0.21 75:0.7 )
    (0.63,0.65)	Super-flyweight_boxers	( 3:0.12 75:0.63 )
    (0.61,0.62)	Uzbekistani_boxers	( 45:0.26 75:0.61 )
    (0.65,0.56)	Danish_boxers	( 45:0.28 75:0.65 )
    (0.58,0.63)	Russian_volleyball_players	( 24:0.13 45:0.21 75:0.58 )
    (0.82,0.37)	Green_Party_of_British_Columbia	( 75:0.82 87:0.13 )
    
    Best topcats
    
    Keywords
    boxer:134.0 from:117.0 venu:114.0 martial:114.0 mix:104.0 footbal:88.0 season:86.0 artist:77.0 peopl:71.0 leagu:63.0 sport:60.0 parti:58.0 nation:56.0 kickbox:52.0 box:49.0 
    
    ============Cluster 76============
    20 best categories
    (0.96,0.98)	Compositions_by_Hector_Berlioz	( 76:0.96 )
    (0.93,0.96)	Compositions_by_Gustav_Mahler	( 76:0.93 )
    (0.96,0.92)	Compositions_by_Leo%C5%A1_Jan%C3%A1%C4%8Dek	( 76:0.96 )
    (0.88,0.99)	Franz_Schubert	( 76:0.88 )
    (0.93,0.92)	Compositions_by_L%C3%A9o_Delibes	( 76:0.93 )
    (0.92,0.92)	Immigrants_to_Iceland	( 76:0.92 )
    (0.89,0.95)	Czech-language_operas	( 76:0.89 )
    (0.93,0.91)	Dutch_orchestras	( 76:0.93 )
    (0.91,0.92)	German_orchestras	( 76:0.91 )
    (0.88,0.95)	Operas_based_on_plays	( 76:0.88 )
    (0.9,0.91)	Compositions_by_Pyotr_Ilyich_Tchaikovsky	( 76:0.9 )
    (0.87,0.94)	Vienna_State_Opera	( 27:0.11 76:0.87 )
    (0.9,0.89)	Compositions_for_organ	( 76:0.9 )
    (0.89,0.9)	Instrumental_early_music_groups	( 76:0.89 )
    (0.89,0.89)	Compositions_by_Igor_Stravinsky	( 76:0.89 )
    (0.84,0.93)	Sergei_Rachmaninoff	( 27:0.11 76:0.84 )
    (0.91,0.86)	Royal_Concertgebouw_Orchestra	( 76:0.91 )
    (0.89,0.87)	Lieder	( 76:0.89 )
    (0.84,0.92)	Music_directors_%28opera%29	( 76:0.84 )
    (0.85,0.9)	Berlin_State_Opera	( 76:0.85 )
    
    Best topcats
    
    Keywords
    music:348.0 opera:231.0 peopl:212.0 classic:185.0 from:157.0 ballet:134.0 compo:132.0 composit:92.0 german:65.0 singer:61.0 alumni:60.0 russian:56.0 musician:55.0 establish:53.0 austrian:52.0 
    
    ============Cluster 77============
    20 best categories
    (0.78,0.81)	Television_shows_set_in_Illinois	( 27:0.17 77:0.78 )
    (0.76,0.76)	Police_procedural_television_series	( 77:0.76 )
    (0.73,0.79)	Television_shows_set_in_California	( 77:0.73 )
    (0.71,0.81)	Mystery_television_series	( 77:0.71 78:0.11 )
    (0.74,0.76)	Television_shows_set_in_Indiana	( 27:0.24 77:0.74 )
    (0.81,0.68)	Legal_television_series	( 77:0.81 )
    (0.68,0.79)	Television_shows_set_in_Washington_%28state%29	( 77:0.68 78:0.2 )
    (0.78,0.69)	Television_shows_set_in_New_York	( 77:0.78 )
    (0.71,0.75)	Television_shows_set_in_Ontario	( 77:0.71 )
    (0.73,0.72)	Television_shows_set_in_Los_Angeles,_California	( 77:0.73 )
    (0.79,0.67)	Journalism-themed_television_series	( 27:0.13 77:0.79 )
    (0.68,0.73)	1992_American_television_series_debuts	( 77:0.68 78:0.1 )
    (0.72,0.68)	2005_American_television_series_debuts	( 77:0.72 )
    (0.73,0.67)	Television_shows_set_in_Oregon	( 77:0.73 78:0.22 )
    (0.77,0.62)	Television_shows_set_in_Maryland	( 27:0.21 77:0.77 )
    (0.6,0.8)	Television_shows_set_in_Pennsylvania	( 27:0.17 77:0.6 )
    (0.63,0.76)	English-language_television_series	( 77:0.63 )
    (0.67,0.72)	Television_shows_set_in_Michigan	( 27:0.31 77:0.67 )
    (0.74,0.64)	Television_shows_set_in_Texas	( 77:0.74 )
    (0.69,0.68)	Cable_game_shows	( 77:0.69 )
    
    Best topcats
    
    Keywords
    televi:905.0 seri:593.0 show:201.0 debut:141.0 end:136.0 british:135.0 american:107.0 episod:104.0 fiction:90.0 canadian:83.0 set:82.0 programm:77.0 network:63.0 program:61.0 comedi:60.0 
    
    ============Cluster 78============
    20 best categories
    (0.94,0.83)	TaleSpin	( 78:0.94 )
    (0.84,0.9)	Scooby-Doo_films	( 78:0.84 )
    (0.89,0.84)	Crossover_drama_television_series	( 78:0.89 )
    (0.78,0.92)	Doctor_Who_locations	( 78:0.78 )
    (0.75,0.92)	Disney%27s_Sleeping_Beauty	( 78:0.75 )
    (0.82,0.85)	MGM_cartoon_characters	( 78:0.82 )
    (0.94,0.71)	UNIT_stories	( 78:0.94 )
    (0.69,0.95)	Environmental_television	( 77:0.22 78:0.69 )
    (0.86,0.76)	Daleks	( 78:0.86 )
    (0.8,0.8)	Alien_vs._Predator_characters	( 54:0.13 78:0.8 )
    (0.75,0.83)	Films_set_in_the_2060s	( 27:0.18 78:0.75 )
    (0.75,0.79)	Universal_Animation_Studios_films	( 57:0.18 78:0.75 )
    (0.64,0.89)	Star_Comics_titles	( 77:0.28 78:0.64 )
    (0.8,0.73)	Sixth_Doctor_stories	( 78:0.8 88:0.11 )
    (0.81,0.72)	Third_Doctor_stories	( 78:0.81 88:0.11 )
    (0.84,0.69)	Fourth_Doctor_stories	( 78:0.84 )
    (0.77,0.75)	Science_fantasy_television_series	( 77:0.18 78:0.77 )
    (0.75,0.76)	Television_series_by_Ruby-Spears_Productions	( 77:0.19 78:0.75 )
    (0.83,0.67)	Goofy_%28Disney%29_films	( 78:0.83 )
    (0.86,0.63)	Universal_Studios_cartoons_and_characters	( 78:0.86 )
    
    Best topcats
    (0.07,0.07)	Fiction	( 36:0.2 47:0.13 )
    
    Keywords
    film:526.0 fiction:478.0 televi:271.0 charact:234.0 seri:224.0 anim:161.0 novel:116.0 episod:116.0 comic:92.0 disnei:78.0 direct:77.0 star:76.0 game:72.0 doctor:69.0 base:67.0 
    
    ============Cluster 79============
    20 best categories
    (0.92,0.9)	Turkic_languages_of_Afghanistan	( 79:0.92 )
    (0.93,0.86)	Languages_of_Iceland	( 79:0.93 )
    (0.88,0.9)	Finnic_languages	( 79:0.88 )
    (0.79,0.94)	Labial_consonants	( 74:0.16 79:0.79 )
    (0.87,0.83)	Kartvelian_languages	( 79:0.87 )
    (0.77,0.92)	Languages_of_Estonia	( 79:0.77 )
    (0.94,0.74)	Language_contact	( 79:0.94 )
    (0.74,0.9)	Languages_of_Latvia	( 79:0.74 )
    (0.74,0.9)	Languages_of_Uzbekistan	( 79:0.74 )
    (0.78,0.85)	Languages_of_Norway	( 79:0.78 )
    (0.73,0.9)	Languages_of_Turkmenistan	( 79:0.73 )
    (0.77,0.82)	Languages_of_Finland	( 79:0.77 )
    (0.69,0.9)	Languages_of_Tajikistan	( 79:0.69 )
    (0.67,0.9)	Languages_of_Kazakhstan	( 79:0.67 )
    (0.75,0.82)	Languages_of_Slovakia	( 66:0.13 79:0.75 )
    (0.73,0.83)	Sotho-Tswana_languages	( 22:0.23 79:0.73 )
    (0.72,0.8)	Languages_of_Lithuania	( 79:0.72 )
    (0.74,0.77)	Languages_of_Bulgaria	( 79:0.74 )
    (0.78,0.74)	Languages_of_Sardinia	( 79:0.78 )
    (0.94,0.57)	Latino-Faliscan_languages	( 79:0.94 )
    
    Best topcats
    (0.1,0.04)	Social_sciences	( 17:0.13 65:0.34 73:0.2 )
    (0.09,0.03)	Literature	( 27:0.17 36:0.13 47:0.13 65:0.11 )
    
    Keywords
    languag:659.0 ethnic:79.0 group:69.0 linguist:45.0 peopl:40.0 english:36.0 indigen:32.0 german:21.0 america:20.0 north:20.0 american:19.0 cultur:19.0 dialect:17.0 endang:16.0 write:15.0 
    
    ============Cluster 80============
    20 best categories
    (1.0,0.99)	Swiss_tennis_players	( 80:1.0 )
    (0.99,0.99)	Slovenian_tennis_players	( 80:0.99 )
    (0.98,0.99)	Spanish_tennis_players	( 80:0.98 )
    (1.0,0.97)	German_female_tennis_players	( 80:1.0 )
    (0.96,1.0)	Serbia_and_Montenegro_tennis_players	( 80:0.96 )
    (0.99,0.96)	German_male_tennis_players	( 80:0.99 )
    (0.97,0.98)	2011_WTA_Tour	( 80:0.97 )
    (0.97,0.97)	Thai_tennis_players	( 80:0.97 )
    (0.95,0.98)	Argentine_tennis_players	( 80:0.95 )
    (0.94,0.97)	South_African_tennis_players	( 80:0.94 )
    (0.91,0.96)	Indian_tennis_players	( 80:0.91 )
    (0.89,0.97)	Swedish_tennis_players	( 80:0.89 )
    (0.97,0.88)	French_Open_junior_champions	( 80:0.97 )
    (0.97,0.78)	Australian_Open_junior_%28tennis%29_champions	( 80:0.97 )
    (0.84,0.91)	Tennis_people_from_Massachusetts	( 80:0.84 82:0.11 )
    (0.92,0.81)	Australian_Open_%28tennis%29_champions	( 80:0.92 )
    (0.8,0.93)	People_from_the_District_of_Holzminden	( 66:0.11 80:0.8 )
    (0.92,0.8)	French_Open_champions	( 80:0.92 )
    (0.77,0.94)	Tennis_people_from_South_Carolina	( 80:0.77 82:0.18 )
    (0.89,0.83)	People_from_Manatee_County,_Florida	( 80:0.89 )
    
    Best topcats
    
    Keywords
    tenni:322.0 peopl:252.0 player:242.0 from:213.0 olymp:105.0 descent:54.0 sportspeopl:44.0 male:37.0 badminton:36.0 expatri:34.0 femal:32.0 medalist:31.0 unit:29.0 american:29.0 open:28.0 
    
    ============Cluster 81============
    20 best categories
    (0.53,0.56)	Spanish_field_hockey_players	( 45:0.33 81:0.53 )
    (0.48,0.56)	Brazilian_television_actors	( 27:0.2 32:0.24 81:0.48 )
    (0.4,0.6)	Italian_television_personalities	( 27:0.16 32:0.14 81:0.4 )
    (0.52,0.48)	Villa_Clara_Province	( 34:0.12 40:0.24 81:0.52 )
    (0.49,0.51)	Democratic_Party_%28Italy%29_politicians	( 81:0.49 87:0.35 )
    (0.55,0.42)	Chilean_Army_officers	( 13:0.18 59:0.14 81:0.55 )
    (0.57,0.37)	Spanish-language_telenovelas	( 32:0.13 81:0.57 )
    (0.52,0.41)	People_from_A_Coru%C3%B1a_%28province%29	( 36:0.12 81:0.52 )
    (0.5,0.42)	Populated_places_in_Santiago_Province	( 29:0.34 81:0.5 )
    (0.42,0.49)	Chilean_television_personalities	( 12:0.15 32:0.16 81:0.42 83:0.11 )
    (0.38,0.53)	Brazilian_rock_musicians	( 55:0.14 62:0.13 63:0.17 81:0.38 )
    (0.34,0.57)	Chilean_women_in_politics	( 20:0.26 81:0.34 87:0.24 )
    (0.49,0.4)	Santiago_de_los_Caballeros_Province	( 29:0.17 32:0.1 40:0.13 81:0.49 )
    (0.63,0.25)	Chilean_writers	( 36:0.16 81:0.63 )
    (0.43,0.44)	Colombian_television_actors	( 32:0.44 81:0.43 )
    (0.4,0.48)	Chilean_people_of_Spanish_descent	( 27:0.14 81:0.4 )
    (0.66,0.2)	People_from_Salamanca_%28province%29	( 59:0.22 81:0.66 )
    (0.47,0.38)	Populated_places_in_Esp%C3%ADrito_Santo	( 29:0.42 81:0.47 )
    (0.19,0.67)	Venevisi%C3%B3n_shows	( 32:0.57 81:0.19 )
    (0.46,0.39)	Democrats_of_the_Left_politicians	( 20:0.13 81:0.46 87:0.34 )
    
    Best topcats
    
    Keywords
    peopl:355.0 from:213.0 provinc:157.0 footbal:106.0 argentin:103.0 chilean:99.0 italian:98.0 mexican:97.0 spanish:97.0 puerto:96.0 place:94.0 popul:88.0 brazilian:87.0 politician:83.0 descent:75.0 
    
    ============Cluster 82============
    20 best categories
    (0.38,0.53)	Native_American_actors	( 27:0.2 77:0.11 82:0.38 )
    (0.38,0.43)	Canadian_humorists	( 2:0.11 27:0.19 36:0.17 82:0.38 )
    (0.25,0.55)	Canadian_people_of_Barbadian_descent	( 27:0.15 58:0.33 82:0.25 )
    (0.22,0.53)	Members_of_the_Optical_Society_of_America	( 73:0.26 82:0.22 89:0.14 99:0.22 )
    (0.51,0.22)	People_from_Perry_County,_Pennsylvania	( 27:0.31 82:0.51 )
    (0.33,0.4)	Rodeo_performers	( 27:0.17 82:0.33 96:0.19 )
    (0.36,0.35)	People_from_Brant,_Ontario	( 2:0.14 27:0.35 82:0.36 )
    (0.38,0.32)	American_magazine_illustrators	( 30:0.3 82:0.38 89:0.11 )
    (0.34,0.35)	People_from_North_Hempstead,_New_York	( 27:0.2 41:0.16 82:0.34 )
    (0.38,0.31)	People_from_Lee_County,_Iowa	( 1:0.14 16:0.16 82:0.38 )
    (0.41,0.28)	African_Americans_in_science	( 73:0.26 82:0.41 )
    (0.34,0.34)	Suicides_in_California	( 27:0.22 57:0.1 82:0.34 )
    (0.47,0.2)	British_art_directors	( 27:0.21 57:0.13 82:0.47 )
    (0.3,0.35)	Members_of_the_United_States_National_Academy_of_Engineering	( 26:0.19 73:0.22 82:0.3 )
    (0.36,0.29)	Canadian_people_of_World_War_II	( 27:0.38 77:0.22 82:0.36 )
    (0.37,0.26)	People_from_Lane_County,_Oregon	( 27:0.27 82:0.37 )
    (0.29,0.34)	Ottawa_city_councillors	( 2:0.35 82:0.29 87:0.21 )
    (0.33,0.3)	Deaths_from_aneurysm	( 27:0.35 36:0.16 82:0.33 )
    (0.32,0.3)	Stephens_College_people	( 27:0.32 41:0.13 82:0.32 )
    (0.31,0.3)	Canadian_cartoonists	( 27:0.12 30:0.19 54:0.12 82:0.31 )
    
    Best topcats
    
    Keywords
    peopl:728.0 from:675.0 counti:340.0 american:250.0 univ:192.0 alumni:189.0 new:149.0 canadian:100.0 death:86.0 writer:81.0 state:72.0 york:61.0 california:57.0 british:57.0 colleg:54.0 
    
    ============Cluster 83============
    20 best categories
    (0.98,0.96)	AEK_Larnaca	( 83:0.98 )
    (0.99,0.93)	Serbia_and_Montenegro_footballers	( 83:0.99 )
    (0.96,0.95)	Footballers_from_Georgia_%28country%29	( 83:0.96 )
    (0.92,0.98)	S.V._Zulte-Waregem	( 83:0.92 )
    (0.94,0.94)	Belarusian_footballers	( 83:0.94 )
    (0.95,0.94)	Uzbekistani_footballers	( 83:0.95 )
    (0.94,0.94)	Tajikistani_footballers	( 83:0.94 )
    (0.93,0.95)	Azerbaijani_footballers	( 83:0.93 )
    (0.93,0.95)	Lithuanian_footballers	( 83:0.93 )
    (0.9,0.94)	Armenian_footballers	( 83:0.9 )
    (0.92,0.9)	Kazakhstani_footballers	( 83:0.92 )
    (0.87,0.89)	Sport_in_Vladikavkaz	( 83:0.87 )
    (0.85,0.89)	Sport_in_Makhachkala	( 83:0.85 )
    (0.85,0.88)	Sport_in_Samara	( 83:0.85 )
    (0.86,0.86)	Sport_in_Novorossiysk	( 83:0.86 )
    (0.78,0.93)	K.S.V._Roeselare	( 50:0.2 83:0.78 )
    (0.86,0.85)	Sport_in_Dagestan	( 83:0.86 )
    (0.85,0.85)	Slovak_footballers	( 83:0.85 )
    (0.82,0.88)	Slavia_Sofia	( 50:0.16 83:0.82 )
    (0.95,0.74)	Montenegrin_footballers	( 83:0.95 )
    
    Best topcats
    
    Keywords
    player:1386.0 footbal:962.0 expatri:445.0 manag:351.0 peopl:293.0 from:210.0 intern:128.0 club:123.0 sport:89.0 descent:80.0 olymp:79.0 nation:73.0 calcio:60.0 team:56.0 cup:52.0 
    
    ============Cluster 84============
    20 best categories
    (0.96,0.88)	Australian_rules_football_grounds	( 84:0.96 )
    (0.89,0.74)	Cricket_grounds_in_Australia	( 84:0.89 )
    (0.79,0.83)	Richmond_Bulldogs_players	( 84:0.79 )
    (0.92,0.66)	North_Melbourne_Football_Club	( 84:0.92 )
    (0.72,0.83)	Marist_Saints_players	( 82:0.13 84:0.72 93:0.1 )
    (0.89,0.65)	North_Sydney_Bears	( 84:0.89 )
    (0.75,0.76)	Australian_rules_football_clubs_in_Sydney	( 50:0.2 84:0.75 )
    (0.78,0.73)	New_Zealand_M%C4%81ori_rugby_league_players	( 82:0.15 84:0.78 )
    (0.94,0.56)	Rugby_league_in_Ireland	( 84:0.94 )
    (0.69,0.81)	Australian_people_of_Fijian_descent	( 84:0.69 93:0.14 )
    (0.71,0.79)	New_Zealand_Warriors_players	( 82:0.12 84:0.71 93:0.11 )
    (0.78,0.72)	Newtown_Jets	( 50:0.13 84:0.78 )
    (0.82,0.67)	Manurewa_Marlins_players	( 82:0.1 84:0.82 )
    (0.7,0.79)	Rugby_League_Four_Nations	( 50:0.23 84:0.7 )
    (0.75,0.72)	Australian_rules_football_clubs_in_New_South_Wales	( 50:0.2 84:0.75 )
    (0.72,0.76)	Rugby_union_teams_in_New_South_Wales	( 50:0.18 84:0.72 )
    (0.76,0.71)	New_Zealand_rugby_league_teams	( 50:0.17 84:0.76 )
    (0.73,0.73)	Australian_Aboriginal_rugby_league_team_players	( 84:0.73 93:0.16 )
    (0.64,0.82)	Adelaide_Football_Club_players	( 84:0.64 93:0.15 )
    (0.85,0.6)	Llanelli_RFC	( 84:0.85 )
    
    Best topcats
    
    Keywords
    rugbi:435.0 player:434.0 australia:317.0 new:238.0 leagu:236.0 union:198.0 footbal:198.0 club:191.0 australian:185.0 south:165.0 team:160.0 zealand:131.0 sport:119.0 wale:112.0 peopl:99.0 
    
    ============Cluster 85============
    20 best categories
    (0.67,0.75)	Condor_Trilogy	( 85:0.67 98:0.11 )
    (0.56,0.54)	Hong_Kong_television_actors	( 27:0.18 85:0.56 )
    (0.59,0.47)	New_Kowloon	( 85:0.59 94:0.17 )
    (0.63,0.43)	Yau_Tsim_Mong_District	( 42:0.13 85:0.63 94:0.18 )
    (0.59,0.47)	Shopping_districts_and_streets_in_Hong_Kong	( 85:0.59 94:0.28 )
    (0.58,0.48)	Valleys_of_Hong_Kong	( 48:0.13 85:0.58 94:0.13 )
    (0.49,0.56)	Ferry_transport_in_Hong_Kong	( 85:0.49 94:0.4 )
    (0.58,0.45)	Chinese_wushu_practitioners	( 27:0.27 85:0.58 )
    (0.55,0.49)	Archaeological_sites_in_Hong_Kong	( 23:0.3 85:0.55 )
    (0.64,0.37)	Islands_District	( 37:0.17 85:0.64 )
    (0.65,0.36)	Islands_of_Hong_Kong	( 37:0.17 85:0.65 )
    (0.46,0.54)	Hong_Kong_Mandopop_singers	( 27:0.24 85:0.46 )
    (0.59,0.4)	Populated_coastal_places_in_Hong_Kong	( 85:0.59 94:0.15 )
    (0.46,0.53)	The_Wharf_%28Holdings%29	( 28:0.19 85:0.46 94:0.18 )
    (0.53,0.46)	Sham_Shui_Po_District	( 73:0.12 85:0.53 94:0.14 )
    (0.55,0.43)	Housing_estates_in_Singapore	( 42:0.11 85:0.55 94:0.14 )
    (0.74,0.24)	Areas_of_Hong_Kong	( 85:0.74 )
    (0.44,0.52)	Cantonese-language_singers	( 27:0.33 85:0.44 )
    (0.66,0.3)	People_from_Foshan	( 27:0.22 85:0.66 )
    (0.44,0.52)	Cantopop_singers	( 27:0.19 62:0.11 85:0.44 )
    
    Best topcats
    
    Keywords
    kong:217.0 hong:216.0 peopl:79.0 singapor:70.0 singaporean:45.0 chine:41.0 south:34.0 from:33.0 player:31.0 taiwan:26.0 korean:26.0 film:24.0 district:23.0 singer:22.0 descent:22.0 
    
    ============Cluster 86============
    20 best categories
    (0.65,0.64)	Rye,_New_York	( 42:0.16 86:0.65 )
    (0.57,0.65)	Census-designated_places_in_New_York	( 86:0.57 )
    (0.63,0.59)	Populated_places_in_Litchfield_County,_Connecticut	( 86:0.63 )
    (0.59,0.63)	Populated_places_in_Columbia_County,_New_York	( 53:0.23 86:0.59 )
    (0.69,0.52)	Greater_Waterbury,_Connecticut	( 86:0.69 )
    (0.61,0.59)	History_museums_in_Delaware	( 23:0.2 73:0.15 86:0.61 )
    (0.61,0.57)	Populated_places_in_Strafford_County,_New_Hampshire	( 86:0.61 )
    (0.59,0.57)	Neighborhoods_in_Hudson_County,_New_Jersey	( 86:0.59 94:0.24 )
    (0.48,0.67)	Cemeteries_on_the_National_Register_of_Historic_Places_in_New_York	( 23:0.42 86:0.48 )
    (0.61,0.54)	Populated_places_in_Belknap_County,_New_Hampshire	( 48:0.17 86:0.61 )
    (0.66,0.48)	Populated_places_in_Cheshire_County,_New_Hampshire	( 86:0.66 )
    (0.47,0.66)	Neighborhoods_in_Connecticut	( 23:0.12 53:0.11 86:0.47 94:0.13 )
    (0.64,0.49)	Former_municipalities_in_Boston,_Massachusetts	( 42:0.16 86:0.64 )
    (0.57,0.55)	North_Hudson,_New_Jersey	( 86:0.57 94:0.26 )
    (0.61,0.5)	Towns_on_Long_Island	( 86:0.61 )
    (0.74,0.37)	Populated_places_in_Barnstable_County,_Massachusetts	( 53:0.13 86:0.74 )
    (0.57,0.55)	Geography_of_Newark,_New_Jersey	( 48:0.17 86:0.57 94:0.23 )
    (0.68,0.43)	Populated_coastal_places_in_Connecticut	( 86:0.68 )
    (0.72,0.39)	Populated_places_in_Sullivan_County,_New_Hampshire	( 86:0.72 )
    (0.42,0.64)	Regions_of_Connecticut	( 48:0.41 86:0.42 )
    
    Best topcats
    
    Keywords
    new:1116.0 counti:762.0 york:652.0 massachusett:352.0 jersei:329.0 place:268.0 pennsylvania:229.0 popul:190.0 connecticut:186.0 island:121.0 build:117.0 citi:114.0 transport:113.0 structur:106.0 histor:99.0 
    
    ============Cluster 87============
    20 best categories
    (0.92,0.92)	2002_elections_in_New_Zealand	( 87:0.92 )
    (0.91,0.91)	1999_elections_in_New_Zealand	( 87:0.91 )
    (0.9,0.92)	Liberal_parties_in_the_Netherlands	( 87:0.9 )
    (0.93,0.88)	Green_parties_in_the_Netherlands	( 87:0.93 )
    (0.91,0.9)	2005_elections_in_New_Zealand	( 87:0.91 )
    (0.9,0.89)	Social_democratic_parties_in_the_Netherlands	( 87:0.9 )
    (0.87,0.87)	1996_elections_in_Oceania	( 87:0.87 )
    (0.85,0.82)	Socialist_parties_in_Scotland	( 87:0.85 )
    (0.75,0.85)	Defunct_political_parties_in_the_Netherlands	( 59:0.11 87:0.75 )
    (0.81,0.76)	M%C4%81ori_political_parties_in_New_Zealand	( 84:0.13 87:0.81 )
    (0.78,0.8)	2008_elections_in_Canada	( 2:0.2 87:0.78 )
    (0.72,0.84)	1949_in_Australia	( 84:0.17 87:0.72 )
    (0.86,0.67)	Scottish_nationalist_parties	( 87:0.86 )
    (0.75,0.78)	International_liberal_organizations	( 31:0.14 87:0.75 )
    (0.77,0.75)	Political_parties_established_in_2008	( 87:0.77 )
    (0.63,0.87)	ELDR_member_parties	( 49:0.11 87:0.63 )
    (0.88,0.61)	European_Parliament_elections_in_the_United_Kingdom	( 87:0.88 )
    (0.74,0.74)	Political_parties_established_in_2002	( 87:0.74 )
    (0.78,0.68)	2000_elections_in_Canada	( 2:0.2 87:0.78 )
    (0.58,0.88)	Classical_liberal_parties	( 38:0.2 87:0.58 )
    
    Best topcats
    
    Keywords
    parti:908.0 polit:744.0 elect:420.0 politician:260.0 unit:230.0 member:221.0 kingdom:175.0 canada:158.0 new:150.0 constitu:137.0 democrat:128.0 peopl:123.0 ireland:115.0 establish:110.0 australian:105.0 
    
    ============Cluster 88============
    20 best categories
    (0.6,0.53)	British_television_actors	( 82:0.1 88:0.6 96:0.16 )
    (0.59,0.53)	British_soap_opera_actors	( 82:0.16 88:0.59 )
    (0.42,0.66)	British_radio_writers	( 27:0.33 82:0.15 88:0.42 )
    (0.59,0.49)	British_stage_actors	( 82:0.11 88:0.59 96:0.12 )
    (0.52,0.55)	British_radio_actors	( 27:0.13 82:0.18 88:0.52 96:0.16 )
    (0.57,0.5)	People_associated_with_Rose_Bruford_College	( 27:0.39 88:0.57 )
    (0.54,0.51)	Alumni_of_the_Central_School_of_Speech_and_Drama	( 88:0.54 96:0.18 )
    (0.49,0.54)	English_television_actors	( 88:0.49 96:0.22 )
    (0.46,0.56)	Shakespearean_actors	( 88:0.46 96:0.24 )
    (0.52,0.49)	Scottish_television_actors	( 88:0.52 96:0.18 )
    (0.66,0.34)	British_silent_film_actors	( 82:0.21 88:0.66 )
    (0.52,0.48)	Olivier_Award_winners	( 27:0.1 88:0.52 96:0.17 )
    (0.54,0.45)	British_voice_actors	( 27:0.16 82:0.18 88:0.54 )
    (0.52,0.47)	British_impressionists_%28entertainers%29	( 27:0.33 82:0.14 88:0.52 )
    (0.45,0.53)	Harold_Pinter	( 27:0.38 36:0.12 88:0.45 )
    (0.42,0.55)	British_television_directors	( 27:0.26 82:0.15 88:0.42 )
    (0.5,0.46)	Oliver_Twist_characters	( 27:0.37 88:0.5 )
    (0.43,0.52)	British_comedy_writers	( 27:0.33 82:0.12 88:0.43 )
    (0.51,0.43)	British_comedians	( 27:0.15 82:0.19 88:0.51 )
    (0.45,0.48)	Television_shows_set_in_Oxford	( 27:0.31 77:0.2 88:0.45 )
    
    Best topcats
    
    Keywords
    british:165.0 peopl:129.0 plai:125.0 televi:113.0 from:85.0 actor:72.0 english:72.0 theatr:60.0 school:46.0 fiction:46.0 film:43.0 charact:41.0 alumni:33.0 music:28.0 educ:28.0 
    
    ============Cluster 89============
    20 best categories
    (0.93,0.9)	Dutch_engravers	( 89:0.93 )
    (0.81,0.97)	Fauvism	( 89:0.81 )
    (0.85,0.87)	16th-century_Belgian_people	( 89:0.85 )
    (0.83,0.87)	Flemish_printmakers	( 89:0.83 )
    (0.85,0.76)	Flemish_artists_%28before_1830%29	( 89:0.85 )
    (0.7,0.85)	Dutch_painters	( 89:0.7 )
    (0.89,0.66)	Realist_artists	( 89:0.89 )
    (0.74,0.8)	Flemish_painters	( 74:0.11 89:0.74 )
    (0.67,0.84)	School_of_Paris	( 89:0.67 )
    (0.93,0.58)	Mannerist_artists	( 89:0.93 )
    (0.69,0.79)	Acad%C3%A9mie_Julian	( 73:0.1 89:0.69 )
    (0.66,0.82)	Art_schools_in_Belgium	( 73:0.15 89:0.66 )
    (0.66,0.82)	Art_Informel_and_Tachisme	( 74:0.17 89:0.66 )
    (0.54,0.93)	French_Renaissance_humanists	( 65:0.16 89:0.54 )
    (0.72,0.72)	Italian_printmakers	( 81:0.11 89:0.72 )
    (0.57,0.86)	18th-century_Dutch_people	( 59:0.12 61:0.13 89:0.57 )
    (0.58,0.83)	People_from_Haarlem	( 89:0.58 )
    (0.73,0.65)	Italian_art_movements	( 89:0.73 )
    (0.41,0.95)	People_from_Tarn	( 59:0.15 89:0.41 )
    (0.65,0.71)	Italian_Futurism	( 81:0.18 89:0.65 )
    
    Best topcats
    
    Keywords
    peopl:571.0 french:478.0 from:451.0 artist:195.0 art:168.0 painter:155.0 franc:154.0 dutch:146.0 centuri:125.0 italian:83.0 writer:73.0 belgian:72.0 univ:71.0 pari:66.0 politician:62.0 
    
    ============Cluster 90============
    20 best categories
    (0.92,0.87)	Rappers_from_Louisiana	( 90:0.92 )
    (0.83,0.78)	Southern_hip_hop_musicians	( 90:0.83 )
    (0.76,0.84)	Musicians_from_Miami,_Florida	( 62:0.13 90:0.76 )
    (0.75,0.84)	Rappers_from_Florida	( 62:0.13 90:0.75 )
    (0.74,0.84)	Def_Jam_Recordings_artists	( 90:0.74 )
    (0.78,0.77)	T-Pain_songs	( 62:0.22 90:0.78 )
    (0.77,0.76)	Rappers_from_Illinois	( 62:0.14 90:0.77 )
    (0.78,0.75)	Southern_hip_hop_groups	( 62:0.14 90:0.78 )
    (0.78,0.74)	Wu-Tang_Clan_members	( 62:0.1 90:0.78 )
    (0.74,0.75)	Snoop_Dogg_songs	( 62:0.25 90:0.74 )
    (0.81,0.67)	Rappers_from_Texas	( 62:0.11 90:0.81 )
    (0.72,0.75)	Rappers_from_New_York	( 62:0.16 90:0.72 )
    (0.67,0.77)	Rappers_from_California	( 62:0.11 90:0.67 )
    (0.64,0.79)	Rappers_from_Missouri	( 27:0.12 62:0.21 90:0.64 )
    (0.72,0.69)	West_Coast_hip_hop_musicians	( 62:0.14 90:0.72 )
    (0.71,0.7)	Lil_Wayne_songs	( 62:0.27 90:0.71 )
    (0.54,0.85)	Musicians_from_Atlanta,_Georgia	( 27:0.1 62:0.2 90:0.54 )
    (0.49,0.88)	Rappers_from_Tennessee	( 62:0.45 90:0.49 )
    (0.58,0.79)	Haitian_rappers	( 27:0.14 62:0.2 90:0.58 )
    (0.81,0.55)	Hispanic_and_Latino_American_rappers	( 90:0.81 )
    
    Best topcats
    
    Keywords
    song:354.0 album:205.0 produc:165.0 written:134.0 musician:124.0 american:117.0 from:111.0 record:99.0 music:92.0 singl:78.0 peopl:76.0 rapper:65.0 hop:62.0 hip:59.0 singer:57.0 
    
    ============Cluster 91============
    20 best categories
    (0.99,0.99)	Biogenic_amines	( 91:0.99 )
    (0.99,0.99)	Lymphocytes	( 91:0.99 )
    (0.99,0.98)	Acetylcholine	( 91:0.99 )
    (0.99,0.98)	Cytokines	( 91:0.99 )
    (0.99,0.99)	Acute_phase_proteins	( 91:0.99 )
    (0.99,0.97)	Hormones_of_the_hypothalamus-pituitary-adrenal_axis	( 91:0.99 )
    (0.99,0.97)	Mononuclear_phagocytes	( 91:0.99 )
    (0.98,0.98)	Autosomal_dominant_disorders	( 91:0.98 )
    (0.98,0.98)	Rare_cancers	( 91:0.98 )
    (0.98,0.98)	Adverse_effects_of_psychoactive_drugs	( 91:0.98 )
    (0.97,0.99)	Autosomal_recessive_disorders	( 91:0.97 )
    (0.98,0.98)	Pediatric_cancers	( 91:0.98 )
    (0.97,0.99)	Hypertension	( 91:0.97 )
    (0.98,0.97)	Macrolides	( 91:0.98 )
    (0.97,0.99)	Myeloid_neoplasia	( 91:0.97 )
    (0.96,0.99)	RNA_splicing	( 91:0.96 )
    (0.97,0.98)	Protein_kinase_inhibitors	( 91:0.97 )
    (0.99,0.96)	Lipid_disorders	( 91:0.99 )
    (0.99,0.96)	Antibodies	( 91:0.99 )
    (0.99,0.96)	Membrane_transport_protein_disorders	( 91:0.99 )
    
    Best topcats
    (0.43,0.25)	Chemistry	( 91:0.43 99:0.27 )
    (0.38,0.18)	Health	( 17:0.24 91:0.38 )
    (0.3,0.26)	Biology	( 65:0.21 91:0.3 )
    (0.07,0.06)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.02,0.09)	Natural_sciences	( 17:0.41 65:0.33 73:0.19 )
    
    Keywords
    disord:95.0 disea:90.0 system:69.0 compound:59.0 medic:57.0 organ:47.0 protein:41.0 health:38.0 acid:37.0 drug:35.0 agent:34.0 chemic:34.0 medicin:33.0 cell:32.0 hormon:28.0 
    
    ============Cluster 92============
    20 best categories
    (0.98,0.98)	Sentai_Filmworks	( 92:0.98 )
    (1.0,0.95)	Fujimi_Fantasia_Bunko	( 92:1.0 )
    (0.95,0.95)	ADV_Manga	( 92:0.95 )
    (0.9,0.99)	Supernatural_anime_and_manga	( 92:0.9 )
    (0.92,0.96)	Romantic_comedy_anime_and_manga	( 92:0.92 )
    (0.93,0.94)	Crime_anime_and_manga	( 92:0.93 )
    (0.95,0.91)	Mystery_anime_and_manga	( 92:0.95 )
    (0.93,0.92)	Chanbara_anime_and_manga	( 92:0.93 )
    (0.92,0.9)	Basketball_anime_and_manga	( 92:0.92 )
    (0.94,0.85)	Horror_anime_and_manga	( 92:0.94 )
    (0.85,0.93)	Historical_anime_and_manga	( 92:0.85 )
    (0.85,0.92)	Crossover_anime_and_manga	( 27:0.13 92:0.85 )
    (0.88,0.85)	ADV_Films	( 92:0.88 )
    (0.81,0.88)	Central_Park_Media	( 92:0.81 )
    (0.86,0.79)	Romance_anime_and_manga	( 92:0.86 )
    (0.83,0.81)	Mecha_anime_and_manga	( 92:0.83 )
    (0.83,0.81)	Creature_anime_and_manga	( 78:0.15 92:0.83 )
    (0.78,0.84)	Bandai_Visual	( 27:0.12 92:0.78 )
    (0.63,0.96)	Yaoi	( 30:0.15 92:0.63 )
    (0.91,0.68)	Comedy-drama_anime_and_manga	( 92:0.91 )
    
    Best topcats
    
    Keywords
    japan:184.0 manga:113.0 anim:110.0 televi:99.0 seri:97.0 peopl:70.0 film:64.0 from:64.0 debut:39.0 charact:39.0 end:34.0 prefectur:32.0 game:28.0 member:27.0 fiction:22.0 
    
    ============Cluster 93============
    20 best categories
    (0.88,0.91)	Vancouver_Whitecaps_%28USL_A-League%29_players	( 93:0.88 )
    (0.76,0.88)	Vancouver_Whitecaps_%28USL_First_Division%29_players	( 1:0.1 93:0.76 )
    (0.78,0.81)	Toronto_Lynx_%28USL_A-League%29_players	( 93:0.78 )
    (0.75,0.82)	Vancouver_Whitecaps_FC_players	( 1:0.1 93:0.75 )
    (0.73,0.83)	Montreal_Impact_%28USL_A-League%29_players	( 93:0.73 )
    (0.73,0.81)	A-League_%28American_soccer%29_players	( 1:0.18 93:0.73 )
    (0.72,0.78)	Toronto_Lynx_%28USL_First_Division%29_players	( 1:0.11 93:0.72 )
    (0.72,0.74)	Trinidad_and_Tobago_footballers	( 93:0.72 )
    (0.7,0.69)	Expatriate_soccer_players_in_Canada	( 93:0.7 )
    (0.68,0.68)	Austin_Aztex_FC_players	( 1:0.22 93:0.68 )
    (0.43,0.92)	British_expatriates_in_South_Africa	( 27:0.13 44:0.17 93:0.43 )
    (0.89,0.46)	Vancouver_86ers_%28A-League%29_players	( 93:0.89 )
    (0.68,0.61)	Sporting_Kansas_City_players	( 1:0.18 93:0.68 )
    (0.56,0.73)	Montreal_Impact_%28USL_First_Division%29_players	( 1:0.12 83:0.18 93:0.56 )
    (0.6,0.68)	New_York_Cosmos_players	( 1:0.16 83:0.11 93:0.6 )
    (0.68,0.57)	Major_Indoor_Soccer_League_%281978%E2%80%931992%29_players	( 1:0.16 93:0.68 )
    (0.59,0.65)	Chicago_Fire_players	( 1:0.15 83:0.17 93:0.59 )
    (0.58,0.64)	Montreal_Impact_%28USSF_Division_2%29_players	( 1:0.1 83:0.18 93:0.58 )
    (0.6,0.62)	Major_League_Soccer_players	( 1:0.14 83:0.15 93:0.6 )
    (0.6,0.61)	FC_Dallas_players	( 1:0.14 83:0.15 93:0.6 )
    
    Best topcats
    
    Keywords
    player:1025.0 footbal:213.0 manag:209.0 soccer:195.0 peopl:149.0 expatri:132.0 from:127.0 unit:104.0 leagu:85.0 citi:70.0 rugbi:68.0 town:61.0 men:53.0 intern:52.0 union:47.0 
    
    ============Cluster 94============
    20 best categories
    (0.92,0.92)	Rapid_transit_in_Norway	( 94:0.92 )
    (0.9,0.91)	Railway_stations_in_Oslo	( 94:0.9 )
    (0.82,0.92)	Oslo_Sporveier	( 94:0.82 )
    (0.88,0.86)	S%C3%B8rlandsbanen	( 94:0.88 )
    (0.82,0.91)	Electric_railways_in_Norway	( 94:0.82 )
    (0.86,0.86)	Rapid_transit_in_Switzerland	( 94:0.86 )
    (0.87,0.78)	Junction_types	( 94:0.87 )
    (0.88,0.73)	Rail_transport_in_Oslo	( 94:0.88 )
    (0.79,0.81)	Disused_railway_stations_in_Victoria_%28Australia%29	( 84:0.13 94:0.79 )
    (0.76,0.82)	Railway_track_layouts	( 74:0.12 94:0.76 )
    (0.76,0.81)	IND_Eighth_Avenue_Line	( 86:0.22 94:0.76 )
    (0.8,0.77)	Electric_multiple_units_of_Germany	( 66:0.11 94:0.8 )
    (0.75,0.81)	New_York_City_Subway_lines	( 86:0.2 94:0.75 )
    (0.78,0.78)	Tunnels_in_Switzerland	( 29:0.12 94:0.78 )
    (0.7,0.86)	Transport_in_Zurich	( 29:0.12 94:0.7 )
    (0.79,0.77)	High-speed_rail_in_Germany	( 66:0.11 94:0.79 )
    (0.82,0.73)	CityRail	( 84:0.14 94:0.82 )
    (0.81,0.74)	Public_transport_in_the_Wellington_Region	( 84:0.15 94:0.81 )
    (0.82,0.73)	5ft_3in_gauge_railways	( 84:0.13 94:0.82 )
    (0.72,0.82)	Public_transport_administrators_of_Norway	( 94:0.72 )
    
    Best topcats
    
    Keywords
    transport:1042.0 railwai:990.0 station:693.0 counti:456.0 rail:324.0 road:320.0 new:298.0 bridg:286.0 line:267.0 railroad:222.0 state:207.0 compani:195.0 highwai:190.0 unit:178.0 locomot:166.0 
    
    ============Cluster 95============
    20 best categories
    (0.89,0.97)	Shiromani_Akali_Dal	( 95:0.89 )
    (0.84,0.93)	Rashtriya_Janata_Dal	( 87:0.14 95:0.84 )
    (0.84,0.89)	Political_parties_in_Punjab	( 87:0.14 95:0.84 )
    (0.8,0.86)	Janata_Dal_%28United%29	( 87:0.17 95:0.8 )
    (0.79,0.79)	Indian_Emergency_1975%E2%80%931977	( 87:0.19 95:0.79 )
    (0.78,0.75)	Khyber_Pakhtunkhwa_politicians	( 95:0.78 )
    (0.7,0.81)	Bahujan_Samaj_Party	( 87:0.22 95:0.7 )
    (0.71,0.79)	Indian_nationalist_political_parties	( 87:0.25 95:0.71 )
    (0.71,0.79)	Defunct_political_parties_in_India	( 87:0.28 95:0.71 )
    (0.72,0.75)	Hindu_political_parties	( 87:0.24 95:0.72 )
    (0.75,0.71)	Administrators_in_Indian_Princely_States	( 95:0.75 )
    (0.71,0.71)	Defence_Ministers_of_India	( 20:0.14 87:0.11 95:0.71 )
    (0.64,0.77)	Nationalist_Congress_Party	( 87:0.33 95:0.64 )
    (0.66,0.75)	Bengali_politicians	( 87:0.13 95:0.66 )
    (0.77,0.64)	All_India_Trinamool_Congress	( 87:0.21 95:0.77 )
    (0.81,0.58)	Rajasthani_politicians	( 95:0.81 )
    (0.8,0.53)	All_India_Anna_Dravida_Munnetra_Kazhagam	( 87:0.17 95:0.8 )
    (0.62,0.69)	Jamaat-e-Islami	( 87:0.16 95:0.62 )
    (0.83,0.48)	Members_of_the_Maharashtra_Legislative_Assembly	( 87:0.13 95:0.83 )
    (0.72,0.58)	Islamic_political_parties_in_India	( 87:0.2 95:0.72 )
    
    Best topcats
    
    Keywords
    peopl:200.0 indian:151.0 india:144.0 from:124.0 sri:115.0 pakistan:114.0 pakistani:104.0 politician:87.0 parti:86.0 polit:68.0 lanka:66.0 minist:55.0 member:55.0 univ:51.0 lankan:50.0 
    
    ============Cluster 96============
    20 best categories
    (0.58,0.79)	Grey%27s_Anatomy_characters	( 96:0.58 )
    (0.44,0.61)	Actors_from_Illinois	( 41:0.12 96:0.44 )
    (0.55,0.44)	Actors_from_California	( 96:0.55 )
    (0.53,0.42)	Actors_from_Wisconsin	( 27:0.12 82:0.21 96:0.53 )
    (0.38,0.57)	Hal_Roach_Studios_actors	( 57:0.1 70:0.3 82:0.12 96:0.38 )
    (0.55,0.39)	American_film_actors	( 96:0.55 )
    (0.56,0.37)	American_comedians	( 96:0.56 )
    (0.47,0.46)	Western_%28genre%29_film_actors	( 57:0.15 70:0.17 96:0.47 )
    (0.46,0.45)	The_Sopranos	( 27:0.23 54:0.18 96:0.46 )
    (0.59,0.32)	American_television_actors	( 96:0.59 )
    (0.53,0.37)	Actors_from_Pennsylvania	( 82:0.1 96:0.53 )
    (0.61,0.29)	Actors_from_New_York	( 96:0.61 )
    (0.4,0.5)	The_Office_characters	( 27:0.19 88:0.17 96:0.4 )
    (0.59,0.29)	Actors_from_Ohio	( 96:0.59 )
    (0.59,0.29)	American_stage_actors	( 96:0.59 )
    (0.49,0.38)	Actors_from_Nebraska	( 27:0.14 82:0.25 96:0.49 )
    (0.52,0.32)	American_television_directors	( 77:0.14 96:0.52 )
    (0.5,0.32)	Actors_from_Ontario	( 82:0.15 96:0.5 )
    (0.0,0.81)	Tour_guides	( 27:0.46 30:0.19 )
    (0.81,0.0)	Fictional_tour_guides	( 96:0.81 )
    
    Best topcats
    
    Keywords
    actor:148.0 from:132.0 peopl:86.0 american:86.0 charact:78.0 winner:59.0 award:52.0 best:33.0 descent:32.0 film:30.0 fiction:30.0 televi:25.0 alumni:23.0 california:19.0 new:19.0 
    
    ============Cluster 97============
    20 best categories
    (0.98,0.92)	Punjabi_film_actors	( 97:0.98 )
    (0.89,0.9)	Marathi-language_singers	( 97:0.89 )
    (0.88,0.88)	Tamil-language_singers	( 97:0.88 )
    (0.9,0.86)	Hindi-language_singers	( 97:0.9 )
    (0.87,0.88)	Nepali-language_singers	( 97:0.87 )
    (0.86,0.88)	Indian_film_singers	( 97:0.86 )
    (0.9,0.83)	Telugu_actors	( 97:0.9 )
    (0.88,0.84)	Tamil_playback_singers	( 97:0.88 )
    (0.85,0.87)	Indian_stage_actors	( 97:0.85 )
    (0.83,0.86)	Tamil_actors	( 97:0.83 )
    (0.92,0.75)	Indian_comedians	( 97:0.92 )
    (0.83,0.84)	Indian_romance_films	( 27:0.16 97:0.83 )
    (0.86,0.8)	Malayali_actors	( 97:0.86 )
    (0.82,0.83)	Indian_television_presenters	( 97:0.82 )
    (0.82,0.81)	Filmfare_Awards_winners	( 97:0.82 )
    (0.85,0.79)	Kerala_State_Film_Award_winners	( 97:0.85 )
    (0.78,0.84)	Films_about_courtesans_in_India	( 27:0.17 97:0.78 )
    (0.83,0.79)	Indian_lyricists	( 27:0.11 97:0.83 )
    (0.86,0.75)	Indian_songwriters	( 97:0.86 )
    (0.83,0.77)	Indian_film_actors	( 97:0.83 )
    
    Best topcats
    
    Keywords
    indian:165.0 film:157.0 peopl:138.0 from:115.0 languag:55.0 india:47.0 singer:45.0 award:40.0 televi:39.0 alumni:36.0 actor:33.0 pakistani:31.0 writer:30.0 tamil:30.0 direct:29.0 
    
    ============Cluster 98============
    20 best categories
    (0.99,0.99)	Northern_Qi	( 98:0.99 )
    (0.99,0.99)	Liang_Dynasty	( 98:0.99 )
    (0.98,0.99)	Former_Qin	( 98:0.98 )
    (0.99,0.98)	Northern_Zhou	( 98:0.99 )
    (0.99,0.98)	10th-century_Chinese_monarchs	( 98:0.99 )
    (0.98,0.99)	6th-century_Chinese_monarchs	( 98:0.98 )
    (0.99,0.98)	Chen_Dynasty	( 98:0.99 )
    (0.98,0.98)	Former_Yan	( 98:0.98 )
    (0.97,0.99)	Cao_Wei_politicians	( 98:0.97 )
    (0.96,0.98)	Liu_Song	( 98:0.96 )
    (0.94,0.99)	Northern_Wei	( 98:0.94 )
    (0.95,0.98)	Goguryeo_people	( 98:0.95 )
    (0.94,0.98)	People_from_Luoyang	( 98:0.94 )
    (0.92,0.99)	Cao_Wei	( 98:0.92 )
    (0.96,0.9)	Sun_Quan_and_associates	( 98:0.96 )
    (0.95,0.91)	Khitan_history	( 98:0.95 )
    (0.98,0.86)	Tang_Dynasty_people	( 98:0.98 )
    (0.87,0.97)	Jurchen_history	( 98:0.87 )
    (0.99,0.85)	Southern_and_Northern_Dynasties	( 98:0.99 )
    (0.94,0.88)	Southern_Qi	( 98:0.94 )
    
    Best topcats
    
    Keywords
    china:237.0 peopl:216.0 dynasti:194.0 chine:181.0 centuri:140.0 japan:95.0 from:87.0 republ:87.0 tang:71.0 histori:67.0 monarch:51.0 emperor:48.0 gener:38.0 citi:35.0 han:35.0 
    
    ============Cluster 99============
    20 best categories
    (0.99,0.99)	Properties_of_topological_spaces	( 99:0.99 )
    (1.0,0.99)	Structures_on_manifolds	( 99:1.0 )
    (1.0,0.99)	Norms_%28mathematics%29	( 99:1.0 )
    (0.99,0.99)	Bilinear_forms	( 99:0.99 )
    (0.99,1.0)	Normed_spaces	( 99:0.99 )
    (0.99,0.99)	Bilinear_operators	( 99:0.99 )
    (1.0,0.99)	Topological_groups	( 99:1.0 )
    (0.99,1.0)	Permutation_groups	( 99:0.99 )
    (1.0,0.99)	Group_actions	( 99:1.0 )
    (0.99,0.99)	Homogeneous_polynomials	( 99:0.99 )
    (0.99,0.99)	Commutative_algebra	( 99:0.99 )
    (1.0,0.99)	Multilinear_algebra	( 99:1.0 )
    (0.99,0.99)	Morphisms	( 99:0.99 )
    (1.0,0.98)	Smooth_functions	( 99:1.0 )
    (0.99,0.99)	Closure_operators	( 99:0.99 )
    (0.99,0.99)	Affine_geometry	( 99:0.99 )
    (0.99,0.98)	Scheme_theory	( 99:0.99 )
    (0.99,0.99)	Homology_theory	( 99:0.99 )
    (0.99,0.98)	Properties_of_groups	( 99:0.99 )
    (0.99,0.98)	Homeomorphisms	( 99:0.99 )
    
    Best topcats
    (0.65,0.37)	Mathematics	( 65:0.33 99:0.65 )
    (0.54,0.48)	Physics	( 65:0.25 99:0.54 )
    (0.27,0.26)	Chemistry	( 91:0.43 99:0.27 )
    (0.09,0.17)	Abstraction	( 65:0.74 )
    (0.1,0.08)	Science	( 65:0.68 74:0.15 )
    (0.01,0.12)	Applied_sciences	( 17:0.31 26:0.12 73:0.14 )
    (0.0,0.11)	Nature	( 17:0.16 48:0.2 72:0.22 )
    
    Keywords
    theori:124.0 mathemat:72.0 physic:67.0 space:58.0 statist:53.0 physicist:49.0 constel:47.0 scienc:43.0 system:40.0 algebra:38.0 nuclear:38.0 geometri:37.0 comput:37.0 spaceflight:36.0 type:35.0 
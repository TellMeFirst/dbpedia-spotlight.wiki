Workflows for DBpedia Spotlight, taking into account two major stages: training/indexing time (building the service) and execution time (running the service online). It includes a vague description of how things work now, and some roadmapping for GSoC2012.

## Training Time (aka Indexing Time)

### Data Preprocessing

Generic flow
* DBpedia Extraction: create resource URIs, extract properties from infoboxes, extract categories, extract redirects, disambiguations, perform redirect TC
* Context Extraction: extract occurrences (paragraphs with wikilinks), articles and definitions.
* CandidateMap Extraction: built from titles, redirects, disambiguates and anchor links
* Computing Statistics: counts of uris, surface forms, tokens, topics and their co-occurrences
* Storage: load statistics into the chosen data storage
* Training Spotter: based on the statistics above, train an algorithm that chooses substrings that should be disambiguated from incoming texts 
* Training Disambiguator: based on the statistics above, train an algorithm that chooses the most likely URI based on surface form, context and topic
* Training Linker: based on the statistics above, and a test run, train a linker to detect NILs and to adjust to different annotation styles

Current flow as of v0.5
* DBpedia Extraction: single machine, with the DEF batch and streaming.
 * categories are not used yet.
* Context Extraction: single machine, with ExtractOccsFromWikipedia. Batch only.
* CandidateMap Extraction: single machine, with ExtractCandidateMap. Batch only.
* Computing Statistics, and... 
* ...Storage: both in one go with Lucene, based on IndexMergedOccurrences. Statistics TF(t,uri), DF(t,uri). Batch only.
* Training Spotter: use trained OpenNLP components, create a dictionary for lexicon-based spotters (LingPipe, etc.)
* Training Disambiguator: no training (ranking approach, based on Lucene)
* Training Linker: currently based on thresholding (discarding low-scored disambiguations) trained together with EvalDisambiguationOnly. To be separated soon for 0.6.

New flow for GSoC 2012:
* DBpedia Extraction: same (being improved separately from our projects)
 * Flattening category hierarchy (Dirk)
* Context Extraction: map-reduce via Pig/Hadoop (Max/Chris)
* CandidateMap Extraction: map-reduce via Pig/Hadoop (Max/Chris)
* Computing Statistics: 
 * co-occurrences of (sf,uri,context): map-reduce via Pig/Hadoop (Chris)
 * co-occurrences of cat x (sf,uri,context): map-reduce via Pig/Hadoop (Yorker or Dirk)
 * co-occurrences of entities: map-reduce via Pig/Hadoop (Hector)
* Storage: HSQL (Jo), Other?
* Training Spotter: (Pablo to train new spotter based on stats computed here)
* Training Disambiguator: train disambiguators based on probabilities computed above (Pablo and Jo)
* Training Linker: find good decision functions

## Execution Time

* Run spotting
* Run topic classification
* Run candidate selection
* Run disambiguation
* Run linking

## Project interactions

Dirk works on topic classification
- setup: 
 - flattens Wikipedia hierarchy to top 20-30 categories (supercats) (warm up)
 - associates every DBpedia URI to each of the supercats (warm up)
 - extracts one TSV file (or one lucene index) per supercat (warm up)
 - topic classifier training based on latent topics and labelling based on categories
- execution: 
 - topic classification: input=text, output=topics (categories)

Jo works on a topic-enabled DB-backed core:
- setup:
 - run from jar -> load needed files from stream instead of files (warm up)
 - reorganizes configuration
 - loading count statistics to database (counts come TSV files)
 - smoothing counts (e.g. truncate count<5, add 5, smooth at query time)
- execution:
 - computing probabilities from smoothed counts and using them for disambiguation

Chris works on complementary vector space models of words/URIs
- setup:
 - extract (on Pig) one TSV file per resource type (people, org, etc.)  (warm up)
 - compute statistics of word-resource and resource-word vectors on pig/hadoop
-  execution
 - explicit semantic analysis: input=text, output=vector of weighted DBpedia resources
 - disambiguation: input=text+surface_form, output=uri (using ESA from above)

Hector works on collective disambiguation:
- setup:
 - basic entity-entity statistics computed from occs.tsv (warm up)
 - loads resource association statistics 
 - other association statistics may come from different strategies as discussed above.
 - builds (weighted) graphs of interconnections between entities
- execution:
 - reweights candidate scores based on other candidates in the same context

Yorker works on other latent semantics-based topic classification
- setup:
 - resource clustering based on latent-semantics
 - can be used for graph dimensionality reduction
 - can be used for input text segmentation
- execution:
 - runs clustering

# GSoC 2012 Progress Report

## Repository
[Repository](https://github.com/D9891/dbpedia-spotlight)

## Progress

### Apr 24 – May 20, 2012
- branching/forking main repository, setup ide, learning scala
- scripts for:
  - converting tsv files (category, text) to vowpal input format
  - converting text to vectors (stopwords, stemming, no numbers etc)
  - converting vowpal prediction files to .arff files
- tests on 20 newsgroup dataset with online lda (vowpal wabbit), mlda and slda
- flattening of wikipedia hierarchy
- extracting occs from wikipedia dump
- getting to know and coordinate with other GSoC students

### May 21, 2012
- sorting of occs, categories_articles (after articles) 
- **decision:** training classifier on paragraphs and assigned topic should not come from article of the paragraph, but on the occurence's paragraph of the 
- split occs.tsv by top categories

### May 22, 2012
- extracting corpus from splittet occs files

## Workflow

### Corpus generation

-------------------old part---------------------------
1. ExtractCandidateMap   
  - Args= $INDEX_CONFIG_FILE
2. ExtractOccsFromWikipedia
  - Args= $INDEX_CONFIG_FILE | output/occs.tsv
3. sort -t $'\t' -k2,2 -k1,1 output/occs.tsv > output/occs.uriSorted.tsv
-------------------new part---------------------------
4. FlattenWikipediaHierarchy
  - Args= articles_categories.nt | outputDir [ | List of topcats (default: Wikipedia main topics)
5. SplitOccsByCategories
  - Args= path to flattened hierarchy directory, path to sorted articles_categories file, path to sorted occs file, path to output directory
6. GenerateWikiTopicCorpus
  - Args= path to splitted occs, path to sorted articles_categories file, path to skos_categories, number of examples per category, output file
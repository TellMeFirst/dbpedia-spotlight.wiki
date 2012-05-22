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

## Disambiguators

| Disambiguator        | alias           | Description  |
| ------------- |:-------------:| -----:|
| DBBaselineDisambiguator     | base | The baseline disambiguator disambiguates a surface-form by choosing the resource that was most frequently annotating this surface-form in the whole wikipedia.  |
| DBTwoStepDisambiguator     | ctxt |   see _X. Han and L. Sun. A generative entity-mention model for linking entities with knowledge base._ |
| EntityTopicModel (preliminary) | etm |   see _X. Han L. Sun. An Entity-Topic Model for Entity Linking._ For training the FSASpotter was used to spot not yet annotated entities/resources. |

## Corpora

* [**CSAW:**](http://www.cse.iitb.ac.in/~soumen/doc/CSAW/)

* [**M&W (wikified stories):**](see http://www.cse.iitb.ac.in/~soumen/doc/CSAW/)

## Results

**CSAW**

| Disambiguator        |   Prec | MRR |
| ------------- |:-------------:| -----:| 
| base  |  0.83  |  0.71 |
| ctxt      | 0.69  | 0.65 |
| etm (after 1 iteration training) | 0.79 | 0.69 |
| etm (after 250 iterations training) | 0.81 | 0.69 |

**M&W**

| Disambiguator        |   Prec | MRR |
| ------------- |:-------------:| -----:| 
| base  |  0.84  |  0.78 |
| ctxt      | 0.79  | 0.75 |
| etm (after 1 iteration training) | 0.78 | 0.73 |
| etm (after 60 iterations training) | 0.77 | 0.72 |

## Conclusions

We have a very simple yet very strong baseline, beating all other, more sophisticated systems on those two datasets, which is a very interesting finding, which means, that the context model is actually hurting the performance of the system. Concerning the entity topic model, training is not finished yet, but it seems, that the model is not improving anymore already after the initial iteration, which results in a model very similar to the contextual model (ctxt). 

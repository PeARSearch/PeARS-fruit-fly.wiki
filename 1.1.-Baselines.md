On this page, we will be reporting results from our experiments with the 'raw' fruit fly.

## The datasets

* [20_newsgroups](http://qwone.com/~jason/20Newsgroups/): We are using <a href="http://qwone.com/~jason/20Newsgroups/20news-bydate.tar.gz">http://qwone.com/~jason/20Newsgroups/20news-bydate.tar.gz</a>
* [WoS](https://data.mendeley.com/datasets/9rw3vkcfy4/6)
* Wikipedia

## Wordpiece vocabulary

The wordpiece vocabulary currently provided in the repo was extracted over the 20_newsgroups dataset. Ideally, we should pick the vocabulary that performs best across all datasets, including Common Crawl. Question: should we extract a new vocabulary from a larger corpus?

## Hyperparameter tuning

Model hyperparameters:

* Number of Kenyon Cells (KCs): 500-5000
* Size of random projections: 4-10
* Percentage of KCs to retain in the final hash: 2-20
* Number of keywords from document: 10-100

Classification hyperparameters:

* Size of hidden layer:
* Learning rate:
* Weight decay:
* Batch size:
* Maximum number of epochs:

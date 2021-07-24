The Fruit Fly Algorithm (FFA), a technique derived from the olfactory system of the species *Drosophila melanogaster*, implements a kind of local-sensitivity hashing relying on random projections. 

## The FFA in a nutshell

The FFA is a very simple and elegant algorithm, implemented as a feedforward neural network with two layers only. A description of the algorithm is provided in Dasgupta et al (2016). We use here the description of Herbelot and Preissner (2019), who ported the original algorithm to a Natural Language Processing setting.

![The architecture of the fruit fly](https://journals.openedition.org/ijcol/docannexe/image/609/img-1-small480.jpg)

## Setting up a vocabulary

## Getting a document vector via the FFA

Given a text document *d*, we first encode *d* in terms of our wordpiece vocabulary. 

We then produce a frequency vector for *d*. That is, we simply count the number of times that each wordpiece in our vocabulary occurs in the document. In order to avoid giving too much importance to very frequent words like articles or prepositions, we reweigh the vector using the log probabilities computed by sentencepiece on the larger corpus. This 'flattens' the frequency distribution of the words in the document.

We only keep the *k* most important words for the document, where *k* is a hyperparameter that can be tuned for the algorithm (see *--topwords* flag in the input to *hash.py*). 

Now, we use the resulting vector as input to the FFA. As explained above, the FFA aggregates input values via random projections linking the input layer to the 'Kenyon Cell' layer of the architecture. In our case, it means that certain combinations of words will more or less strongly activate particular Kenyon cells.

Example: say there is a random projection of size 5 linking input words *'cat', 'run', 'think', 'of', 'elaborate'* to Kenyon Cell number 36 (KC36), and that our document contains the words *cat*, *run* and *of*, but **not** *elaborate* or *think*. Then the weights of *cat / run / of* will be added together to give the activation of KC36. 

In the end, the IDs of the *n* Kenyon Cells with the highest activations are kept to produce a binary hash of the document. Again, *n* is a hyperparameter that can be tuned (see the *--wta* flag in the input to *hash.py*).


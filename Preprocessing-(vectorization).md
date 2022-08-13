![preprocessing (vectorization)](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/preprocessing%20(vectorization).PNG)

# Introduction
When performing NLP classyfication we have at our disposal text data. The problem is that a Machine Learning model cannot make use of data that is not numerical.

Therefore, we need to convert text data into numerical form. This is accomplished with _Text Vectorization_.

Examples of text vectorization methods are:
* count vectorization
* term frequency–inverse document frequency (tf-idf)

# Count Vectorization
We will transform text docs to matrix of token counts with `CountVectorizer` from scikit-learn module.

To understand what `CountVectorizer()` does, let's imagine that we have the following set of 3 text documents, that we wish to preprocess into numeric form:
1. Domestic cat is of genus Felis.
2. Dog is of genus canis.
3. Ferret is a domestic animal too.

The number of unique words appearing in the above pool of text is 12:

(domestic, cat, is, of, genus, felis, dog, canis, ferret, a, animal, too)



 

# tf-idf
News Categorization
-----------------

This document is a review of methods and applications for document classification. Basically document classification can be defined as content-based assignment of one or more predefined categories (topics) to documents. 
Applications are e.g. filtering of news articles for knowledge workers, routing of customer email in a customer service department, or detection and identification of criminal activities for police, military, or secrete service environments.
In this contest we are interesting in filter news article by categories which are cronaca-criminale vs the rest. 
After the twitter integration that we are evaluating we will extend the algorithm for more classes. We will investigate also a mixed Twitter + HTML classification.

Manual document classification is known to be an expensive and time-consuming task. Machine learning approaches to classification suggest the automatic construction of classifiers using induction over pre-classified sample documents. 

The main algorithm used are : Decision Tree, SVM, KNN, Naive-Bayes, MaxEnt and Neural-Network.

## Learning Steps

There two main steps training and testing. Each document is pre-processed in order to be used as input in the two phases.
Almost all existing learning and classification techniques require vectors of (real) numbers as input. They cannot work directly on documents (text). Therefore, vector representations of documents have to be constructed in order to make these methods applicable. The process of constructing these vector representations is called feature (vector) construction. Feature construction methods generally differ in the amount of linguistic and statistic sophistication that is applied. 
There two kind of approaches in feature definition:

1. One based on n-grams computed on letter or words
2. Another based on features constructed by a morphological analysis and text based features.

The first approach is very simple and does not require nay special analysis, while in the latter we need to carefully select the most informative features to be used.

### Feature Selection

The kind of features that are commonly used after sentence segmentation and tokenization are:

1. suffix
2. prefix
3. stem or n-gram on stems
4. pos-tag

the feature composed can be based on *binary weights* but there are improvements using *term frequency*, *inverse document frequency*. For Support Vector Machines a refinement (the square root of TFIDF) further improves classification quality. 

### General Comparison of N-gram Features versus Morpheme Features

N-gram letter features have a variety of advantages compared to morpheme features. Implementation of n-gram feature construction is very easy and independent of language. N-gram features automatically perform certain kinds of stemming and they are robust against misspellings. Furthermore, N-gram features automatically capture many kinds of multiword phrases, if one considers n-grams across word-borders (inter-word n-grams).


Morpheme features contain more information than n-gram features, since they represent meaningful word-constituents even if these constituents are longer then n characters. The lower dimension of morpheme feature vectors and the lower correlatedness make feature selection / dimensionality reduction and learning easier. In our experiments the inverse file index of the test collection for 5-gram features is five times bigger than for morpheme features leading to an increase in feature selection costs of a factor five.

#### Feature Selection / Dimensionality Reduction

Feature-space with many features has a high computational cost and may cause overfit on data. There are a lot of methods for dimensionality reduction around in the statistics literature. One of them is principal component analysis, in which orthogonal (empirically independent) linear combinations of the original features are determined which have the highest variance.
 In order to determine the relevancy of a feature with respect to a topic, we can use the [mutual information measure](http://en.wikipedia.org/wiki/Mutual_information). The definition of mutual information can be found in every textbook on information theory. Basically, the mutual information between a feature and a topic tells us how much information the feature provides for the topic (and vice versa). Of course one does not know the mutual information between features and topics. We can estimate the mutual information between the property that a document belongs to the considered category and the property that the document contains the considered feature. Probabilities can be estimated using empirical relative frequencies.
 
## Classification Frameworks
 
 To implement the classification model we are evluating among:
 
 1. [Factorie](http://factorie.cs.umass.edu/usersguide/UsersGuide030Overview.html)
 2. [OpenNLP](https://opennlp.apache.org/documentation/1.5.3/manual/opennlp.html#tools.doccat)
 3. [MLIB](https://chimpler.wordpress.com/2014/06/11/classifiying-documents-using-naive-bayes-on-apache-spark-mllib/)
 4. [Stanford Classifier](http://nlp.stanford.edu/software/classifier.shtml)
 5. [Scikit-Learn](http://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html#tutorial-setup)
 6. [Scala NLP](http://www.scalanlp.org/)

### 1. Factorie
 
It is a project made by University of Massachusetts to build probabilistic graphical models. These models can be used to create Hidden Markov Models, Conditional Random Field that can be used for Inference, Learning, Optimization and Natural Language Processing.
Factorie offers the language to create Graphical models and Base Graphical Models for segmentation, tokenization, part-of-speech tagging, named entity recognition, dependency parsing, mention finding, coreference, lexicon-matching, and latent Dirichlet allocation. 
Model Learning can be executed in parallel but not on multiple machine. Models can be included easily in Actors and distributed. The model used are the state of art. We need only to plug our data pre-processed in the desired format.
In order to generate a tokenizer they use a fork of [jflex for scala](https://github.com/strubell/jflex-scala). It is used for tokenization andtext normalization.
 
Apart that there is a general documentation of the project and nothing more. Luckily there are several test well documented.
 
### 2. OpenNLP
 
This is an Apache project that implement all the pipeline for natural language processing. It has training and testing tool and api. It can be simply included in our pipeline since it is completely written in java.
The documentation is simple and easy to understand. The learning api can be used via command line and included in a java class and many model are MEMM models. Each model can be used with standard features that can be overridden.
 
The classification api is based on Maximum Entropy Models that is a kind a multinomial regression. It takes as input a document and preprocess the document to transform it in a vector or real values. The documentation does not explain if the features can be modified, but as baseline we can use the base features.
 
 1. [OpenNLP Tutorial](http://www.programcreek.com/2012/05/opennlp-tutorial/)
 2. [Apache OpenNLP Developer Documentation](https://opennlp.apache.org/documentation/1.5.3/manual/opennlp.html)

### 3. MLIB
 
It is a Spark project. It is interesting since it allows us to train large models, but we need to understand if models can be serialized and used after for prediction outside spark.
It provides all the base algorithm that are need for classification and some for natural language processing. If we have a lot of data we can use random forest in each task such as [part-of-speech tagging](https://books.google.it/books?id=bvzHBAAAQBAJ&pg=PA469&lpg=PA469&dq=part+of+speech+tagging+using+random+forest&source=bl&ots=ivyKXylKuf&sig=Lfx_H3745scQf2hNjpJop0dj4lE&hl=it&sa=X&ei=2h4yVczjKM67PcuDgNAO&ved=0CDwQ6AEwAw#v=onepage&q=part%20of%20speech%20tagging%20using%20random%20forest&f=false)(http://www.aclweb.org/anthology/W14-6102).
 
The model learned can be [saved and loaded](https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.tree.model.RandomForestModel) and can be used also in a actor.
 
```
 def save(sc: SparkContext, path: String): Unit
   Save this model to the given path.

This saves:

- human-readable (JSON) model metadata to path/metadata/
- Parquet formatted data to path/data/
The model may be loaded using Loader.load.
- sc Spark context used to save model data.
- path Path specifying the directory in which to save this model. If the directory already exists, this method throws an exception.
Definition Classes RandomForestModel → Saveable

```
  
1. There is also an interesting [tutorial](http://ampcamp.berkeley.edu/3/exercises/mli-document-categorization.html) that explain how to use MLIB for classification tasks.
2. [Classifying documents using Naive Bayes on Apache Spark / MLlib](https://chimpler.wordpress.com/2014/06/11/classifiying-documents-using-naive-bayes-on-apache-spark-mllib/)
  

### 4. Stanford Classifier

It is a part of the NLP tools offered by Stanford. It has algorithm for several tasks.  This software is a Java implementation of a maximum entropy classifier. Maximum entropy models are otherwise known as conditional loglinear models, and are essentially equivalent to multiclass logistic regression models (though parameterized slightly differently, in a way that is advantageous with sparse explanatory feature vectors). 

For the classification task there is a short [tutorial](http://www-nlp.stanford.edu/wiki/Software/Classifier) in the wiki of the project. The examples are very simple to execute and there is also an example with for the famous [20 Newsgroups text classification](http://www-nlp.stanford.edu/wiki/Software/Classifier/20_Newsgroups).
As discussed in some papers that I read I as base features for the classification task are character n-grams that is defined in edu.stanford.nlp.classify.ColumnDataClassifier.
The commonest features to use in text classification are word features, and you might think of adding them here (even though most of these names are 3 or less words, and many are only 1). You can fairly easily do this by adding a couple more flags for features:

```
java -cp stanford-classifier.jar edu.stanford.nlp.classify.ColumnDataClassifier -prop examples/cheese2007.prop \
        -printClassifier HighWeight -1.useSplitWords -1.splitWordsRegexp "\s"

```

Also in the **20 NewsGroups** dataset are used n-grams to improve the classification.

### 5. Scikit-Learn

It is implemented in Python and have examples for classification and clustering. In particular it is interesting the tutorial for [document classification](http://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html#tutorial-setup).

**Dataset loading**
It is extracted only a small part of the dataset composed by four classes and roughly 3000 documents.

**Extracting Features**
Each document is represented as a bag of words and then all the dataset is represented as a sparse-matrix.

**Tokenization**
 Text preprocessing, tokenizing and filtering of sto-words are included in a high level component that is able to build a dictionary of features and transform documents to feature vectors. Moreover the vectors are then represented using char N-grams.
 
 **From occurrences to frequencies**
 Occurrence count is a good start but there is an issue: longer documents will have higher average count values than shorter documents, even though they might talk about the same topics.
To avoid these potential discrepancies it suffices to divide the number of occurrences of each word in a document by the total number of words in the document: these new features are called tf for Term Frequencies.
Another refinement on top of tf is to downscale weights for words that occur in many documents in the corpus and are therefore less informative than those that occur only in a smaller portion of the corpus.
This downscaling is called tf–idf for “Term Frequency times Inverse Document Frequency”.

**Training a Classifier**
As learning algorithm is used a Multinomial Naive Bayes and SVM. The results are interesting and in the tutorial is shown how to test new documents.

### 6. Scala NLP

ScalaNLP is a suite of machine learning and numerical computing libraries.
ScalaNLP is the umbrella project for several libraries, including Breeze and Epic. Breeze is a set of libraries for machine learning and numerical computing. Epic is a high-performance statistical parser and structured prediction library.

**Breeze** is the core set of libraries for ScalaNLP, including linear algebra, numerical computing and optimization. It enables a generic, powerful yet still efficient approach to machine learning.
**Epic** is a powerful, state-of-the-art, statistical parser for eight languages backed by a generic framework for building complex systems using structured prediction.
**Puck** GPU-powered parser, built on the same grammars produced by the Berkeley Parser. On a mid-range Nvidia GTX 680, it can parse over 400 sentences a second, or over half a million words per minute.

In particular we are interested in Epic beacuse it includes classes for training high-accuracy syntactic parsers, part-of-speech taggers, name entity recognizers, and more.

Epic bundles command line interfaces for using parsers, NER systems, and POS taggers (and more generally, segmentation and tagging systems). There are three classes, one for each kind of system:

- epic.parser.ParseText runs a parser.
- epic.sequences.SegmentText runs an NER system, or any kind of segmentation system.
- epic.sequences.TagText runs a POS tagger, or any kind of tagging system.

#### Programmatic Usage
Epic also supports programmatic usage. All of the models assume that text has been **segmented** and **tokenized**.
To preprocess text so that the models can use them, you will need to segment out sentences and tokenize the sentences into individual words. Epic comes with classes to do both. 
A typical pipeline is composed by:

1. **Text preprocessing**. Sentence detection and tokenization
2. **[Parsing](https://github.com/dlwh/epic#parser)**. Generally, the word **parsing** means taking an input and producing some sort of linguistic structure for it. The goal of **morphological parsing (stemming)** is to extract the structure of a given word. Here for structure we mean to extract the *morphemes* of a given words and apply *morphological rules*. 
3. **[Part-of-Speech Tagger](https://github.com/dlwh/epic#part-of-speech-tagger)**. Extracting the part in the speech of each token.
4. **[Named Entity Recognition](https://github.com/dlwh/epic#named-entity-recognition)**

Other documentation can be found at the main page of the [project](https://github.com/dlwh/epic).

In order to classify we can use the related library [Nak](https://github.com/scalanlp/nak).

Example

Here's an example of how easy it is to train and evaluate a text classifier using Nak. See [TwentyNewsGroups.scala](https://github.com/scalanlp/nak/blob/master/src/main/scala/nak/example/TwentyNewsGroups.scala) for more details.

```

def main(args: Array[String]) {
  val newsgroupsDir = new File(args(0))
  implicit val isoCodec = scala.io.Codec("ISO-8859-1")
  val stopwords = Set("the","a","an","of","in","for","by","on")

  val trainDir = new File(newsgroupsDir, "20news-bydate-train")
  val trainingExamples = fromLabeledDirs(trainDir).toList
  val config = LiblinearConfig(cost=5.0)
  val featurizer = new BowFeaturizer(stopwords)
  val classifier = trainClassifier(config, featurizer, trainingExamples)

  val evalDir = new File(newsgroupsDir, "20news-bydate-test")
  val maxLabelNews = maxLabel(classifier.labels) _
  val comparisons = for (ex <- fromLabeledDirs(evalDir).toList) yield
    (ex.label, maxLabelNews(classifier.evalRaw(ex.features)), ex.features)
  val (goldLabels, predictions, inputs) = comparisons.unzip3
  println(ConfusionMatrix(goldLabels, predictions, inputs))
}

```

## Frameworks Evaluation

The most interesting framework is MLIB since it can be trained with more data thank other frameworks and has a streaming library that can be used to use the classificator in a stream fashion. 
The most simple library to use is apache Open NLP. It has a base documentation for all the base task. Also Stanford Library has a good documentation and can be used as a valida alternative 
Factorie, ScalaNLP are very interesting projects but they lack on documentation and can scale only on a single machine for training.
Finally scikit is interesting for testing but no really scalable.

My final idea is to train a classifier using the example provided by OpenNLP or Stanford.


## Algorithm Requirements

### Dataset extraction
we can consider news with crimes with respect news without crimes. 
we will create two datasets one for training and another for testing.

### Data preprocessing

1. One based on n-grams computed on letter or words
2. Another based on features constructed by a morphological analysis and text based features.

The kind of features that are commonly used after sentence segmentation and tokenization are:

1. suffix
2. prefix
3. stem or n-gram on stems
4. pos-tag

the feature composed can be based on *binary weights* but there are improvements using *term frequency*, *inverse document frequency*. For Support Vector Machines a refinement (the square root of TFIDF) further improves classification quality. 





### Dataset split

### Training

### Testing


## NLP Pipeline

1. sentence detection: segment the text into sentences
2. tokenization: tokenize the sentences into individual words. 
3. Part-of-speech tagging: assign a part-of-speech (noun, verb, adverb) to each single word. This is also known as **Parsing**
4. Chuncking: merge together words that are unique tokens.
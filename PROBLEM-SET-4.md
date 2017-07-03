# CS5560 Knowledge Discovery and Management

### **Name: Sreelakshmi Nandanamudi**

### **Classid: 17**

###  N-Gram Based Approaches

 ### n-gram: 

A sequential list of n words, often used in information retrieval and language modeling to encode the likelihood that the phrase will appear in the future.

N-gram Based Approaches create probabilistic models of n-grams from a given corpus of text and tag new utterances using these models.

### Example:

I don’t know what to say”

1-gram (unigram): I, don’t, know, what, to, say 

2-gram (bigram): I don’t, don’t know, know what, what to, to say 

3-gram (trigram): I don’t know, don’t know what, know what to, etc. 
...
n-gram

Bigram approximation

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-4/bi.PNG)

N-gram approximation 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-4/Ngram.PNG)

### Word2Vec

A two-layer neural net that processes text. 

   * Input is a text corpus  

   * Output is a set of vectors: feature vectors for words in that corpus.

   * Not a deep neural network, but a numerical form that deep nets can understand 

Measuring cosine similarity, 

   * No similarity is expressed as a 90 degree angle,  

   * Total similarity of 1 is a 0 degree angle


Word2vec “vectorizes” about words for natural language computer-readable  performing operations on words to detect their similarities. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-4/w2v.PNG)

Word2vec trains words against other words that neighbor them in the input corpus. 

  * using context to predict a target word (a method known as **continuous bag of words, or CBOW**),

  * using a word to predict a target context, called **skip-gram** - more accurate results on large datasets.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-4/gram.PNG)

Both architectures describe how the neural network "learns" the underlying word representations for each word. Since learning word representations is essentially unsupervised, you need some way to "create" labels to train the model. Skip-gram and CBOW are two ways of creating the "task" for the neural network -- you can think of this as the output layer of the neural network, where we create "labels" for the given input (which depends on the architecture).

For both descriptions below, we assume that the current word in a sentence is wiwi.

**CBOW:**

The input to the model could be wi−2,wi−1,wi+1,wi+2, the preceding and following words of the current word we are at. The output of the neural network will be wiwi. Hence you can think of the task as "predicting the word given its context"
Note that the number of words we use depends on your setting for the window size.

**Skip-gram:** 

The input to the model is wi, and the output could be wi−1,wi−2,wi+1,wi+2. So the task here is "predicting the context given a word". In addition, more distant words are given less weight by randomly sampling them. When you define the window size parameter, you only configure the maximum window size. The actual window size is randomly chosen between 1 and max size for each training sample, resulting in words with the maximum distance being observed with a probability of 1/c while words directly next to the given word are always observed. 
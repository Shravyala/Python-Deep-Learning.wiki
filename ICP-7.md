# Lesson-7

In this ICP, we have learnt about Basic NLP techniques like unigram, bigram, trigram, tokenization, POS tagging, lemmatization, normalization, entity extraction, language model 

# Software Requirements:

1. Python version 3
2. Pycharm
3. NLTK Package
4. Anaconda
5. Github

# Objectives of this ICP:

**1. Change the classifier in the given code to**

**a. SVM and see how accuracy changes**

**b. change the tfidf vectorizer to use bigram and see how the accuracy changes**

**TfidfVectorizer(ngram_range=(1,2))**

**c. Set argument stop_words='english' and see how accuracy changes**

(a)	To perform this operation, consider the code which is given below.

        https://umkc.box.com/s/8vygyn9iqj8ut6k8vn434jmpfoldde20
(b)	Install the NLTK package

(c)	Then the 20news groups are downloaded automatically with the code.

(d)	First step is DataSet preparation. Reading the data 

(e)	Import the necessary software libraries.

(f)	The next step is the feature engineering step. 

(g)	In this step, raw text data will be transformed into feature vectors

(h)	New features will be created using the existing dataset.
 
(i)	Count Vector is a matrix notation of the dataset in which every row represents a document from the corpus

(j)	every column represents a term from the corpus, and every cell represents the frequency count of a particular term in a particular document.

(l)	TF-IDF score represents the relative importance of a term in the document and the entire corpus.

(m)	The next step in the text classification framework is to train a classifier using the features created in the previous step.

(n)	Evaluating the model by calculating the accuracy score at the output.

(o)	In the above step, the classifier used is Naïve Bayes.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(1)%20Code_Part%201.PNG)
 
(p)	Here is the score of NB whuch is 0.7739

(q)	Now the classifier is replaced with SVM and accuracy is calculated, which is 0.8347

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(1)%20Code_Part%202.PNG)
 
(r)	Tfidf vectorizer is changed to TfidfVectorizer (ngram_range=(1,2)) to use the bigram technique and the accuracy score is printed at the output.

(s)	Score= 0.7654.
(t)	Now the arguments stop_words=”english” are placed in the same code and accuracy is calculated. Score= 0.8169.
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(1)%20Code_Part%203.PNG)

(u)	Here is the final output of the classifier.

 ![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(1)%20Output.PNG)


**2. Extract the following web URL text using BeautifulSoup**

**https://en.wikipedia.org/wiki/Google**

**3. Save it in input.txt**


(a)	The text is extracted from the above mentioned URL using the BeautifulSoup library.

(b)	The Web page is parsed with html.parser

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(2)%20%26%20(3)%20Code.PNG)

(c)	By typing the letter “s”, the data is extracted and stored in input.txt file.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(2)%20%26%20(3)%20Output_1.PNG)

(d)	By typing the letter”r”, the process will be quitted without further reading the data from the URL.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(2)%20%26%20(3)%20Output_5.PNG)

(e)	So the input.txt file is created at the output.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(2)%20%26%20(3)%20Output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(2)%20%26%20(3)%20Output_3.PNG)
 
**4. Apply the following on the “input.txt” and show output:**

**a. Tokenization**

**b. POS**

**c. Stemming**

**d. Lemmatization**

**e. Trigram**

**f. Named Entity Recognition**

(a)	Now the NLP techniques are applied for the input.txt file

(b)	Import all the necessary libraries required for processing them, Those are nltk, ngram, word_tokenize, WordNetLemmatizer, trigrams, ne_chunk, pos-tag.

(c)	WordNet is a lexical database for the English language

(d)	Tokenization is the process of breaking a stream of text up into words, phrases, symbols, or other meaningful elements called tokens.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Tokenization%20Code.PNG)

(e)	Here is the output for Tokenization.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Tokenization%20Output_1.PNG)
 
(f)	The process of classifying the words in a text(corpus) into their parts of speech and labeling them accordingly is known as part-of-speech tagging, POS-tagging, or simply tagging

(g)	Parts of speech are also known as word classes or lexical categories

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-POS%20Code.PNG)
 
(h)	Here is the output for POS

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-POS%20Output_1.PNG)

(i)	Stemming is the process for reducing injected words to their stem, base root form
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Stemming%20Code.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Stemming%20Output_1.PNG)
 
(j)	Lemmatization process involves first determining the part of speech of a word and applying different normalization rules for each part of speech
(k)	The WordNet Lemmatizer uses the WordNet Database to lookup lemmas

(l)	Lemmatization and stemming are related, but different. The difference is that a stemmer operates on a single word without knowledge of the context, and therefore cannot discriminate between words which have different meaning depending on part of speech.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Lemmatization%20Code.PNG)

(m)	Here is the output for Lemmatization

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Lemmatization%20Output_1.PNG)
 
(n)	An n-gram is a contiguous sequence of n items from a given sample of text or speech.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Trigram%20Code.PNG) 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Trigram%20Output_1.PNG)
 
(o)	Named entity recognition is the subtask of information extraction that seeks to locate and classify elements in text into pre-defined categories such as the names of the person, organizations, locations, expressions of times, quantities, etc.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Named%20Entity%20Recognition%20Code.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-7/Output%20Images/ICP-7(4)-Named%20Entity%20Recognition%20Output_1.PNG)
 
This is how the NLP Techniques are evaluated on the input.txt file.

All the outputs of NLP techniques are stored in .txt files for complete view. Below is the link for the files.

![](https://github.com/Shravyala/Python-Deep-Learning/tree/master/ICP-7/Output%20Images) 

# Video Link: 

https://youtu.be/VA4swPQr3FE

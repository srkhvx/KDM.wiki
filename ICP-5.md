# Welcome to ICP 5 of Knowledge Discovery and Management
This ICP was tough compared to the previous ones.
I did not use the TF IDF Code provided in the ICP but used one of my own for that.

It manually calculates TFIDF for words.

Our tasks are divided into subtasks as below:
## TASK 1
### a.Find out the top TF-IDF words for the above input
So i used 5 Text files!
[Doc 1](https://github.com/srkhvx/KDM/blob/ICP-5/Doc_1.txt)
[Doc 2](https://github.com/srkhvx/KDM/blob/ICP-5/Doc_2.txt)
[Doc 3](https://github.com/srkhvx/KDM/blob/ICP-5/Doc_3.txt)
[Doc 4](https://github.com/srkhvx/KDM/blob/ICP-5/Doc_4.txt)
[Doc 5](https://github.com/srkhvx/KDM/blob/ICP-5/Doc_5.txt)

### **Code**
![](https://github.com/srkhvx/KDM/blob/ICP-5/TFIDF1.PNG)

### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/TFIDF1_1_result.PNG)

### b.Find out the top TF-IDF words for the lemmatized input

### **Code**
![](https://github.com/srkhvx/KDM/blob/ICP-5/TFIDF1_2_code.PNG)

### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/TFIDF1_2_resukt.PNG)

### c.Find out the top TF-IDF words for the n-gram based input.

### **Code**
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_code.PNG)


### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_result.PNG)


## **TASK 2**
## Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words
### a.Try without NLP
### **Code**
![](https://github.com/srkhvx/KDM/blob/ICP-5/Part_Normal_code.PNG)

### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/Part_Normal_5_top_words_result.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_result_complete.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_result_complete_2.PNG)


### b.Try with Lemmatization
### **Code**
![](https://github.com/srkhvx/KDM/blob/ICP-5/TFIDF1_2_code.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_code_NLP.PNG)

### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/Part_Lemmatized_5_top_words_result.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_result_complete_lemmatized.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_result_complete_lemmatized_2.PNG)

### c.Try with NGrams
### **Code**
we now supply Ngrams to the W2V
![](https://github.com/srkhvx/KDM/blob/ICP-5/ngram_tfidf_code.PNG)

### **Result**
![](https://github.com/srkhvx/KDM/blob/ICP-5/Ngrams_5_top_results.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/Ngrams_5_top_results_complete.PNG)
![](https://github.com/srkhvx/KDM/blob/ICP-5/Ngrams_5_top_results_complete_2.PNG)


This marks the successful completion of the ICP!
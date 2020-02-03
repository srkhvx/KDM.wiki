# Knowledge Discovery and Management ICP 2

Hi this is the Wiki for ICP 2 tasks performed in lab. I was able to successfully complete the ICP.

The ICP was divided into two main sections.
### Part 1: Perform Natural Language Processing on a text data from a file using the Standford NLP Api.
### Part 2: Perform the Natural Language Processing using a Python Library

## Part 1
First of all we downloaded the Stanford Core NLP package from their official website and started the Server as shown below:
![](https://github.com/srkhvx/KDM/blob/ICP-2/server.PNG)

Once the server was up and running, we connected to it using local host from within the IDLE.
![](https://github.com/srkhvx/KDM/blob/ICP-2/connect.PNG)

The text file contained unstructured data as follows:
![](https://github.com/srkhvx/KDM/blob/ICP-2/input.PNG)

Now we read this file line by line and supplied the data to Stanford CoreNLP.
![](https://github.com/srkhvx/KDM/blob/ICP-2/codenlp.PNG)

The results are as follows:
![](https://github.com/srkhvx/KDM/blob/ICP-2/answernlp.PNG)

## Part 2
Following this above process, we were supposed to do the same without using Stanford API
Thus we used NLTK and Spacy to perform NLP process:
![](https://github.com/srkhvx/KDM/blob/ICP-2/library%20code.PNG)

Thus getting the results as follows:
![](https://github.com/srkhvx/KDM/blob/ICP-2/answerlibrary.PNG)

This marks the end of the ICP.
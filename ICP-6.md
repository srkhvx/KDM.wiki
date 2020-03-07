# Knowledge Discovery ManagementIn Class Assignment#65thMarch2020

**1)Find an open source text data and run the source code on this new data with different number of topics and words and show your pyLDAvis visualization.**
For this I downloaded a **Harry Potter** Book named **Goblet Of Fire**
You can access the CSV of that book Below:
[HARRY POTTER CSV](https://github.com/srkhvx/KDM/blob/ICP-6/harry.csv)

A screen shot showing data:
![](https://github.com/srkhvx/KDM/blob/ICP-6/Harrypotter%20Dataset.PNG)

Now I ran 4 different Scenerios:

**A) The first one had with following properties:**
_**1) 15 Passes**_
_**2) 7 Topics**_
_**3) 4 Words**_

Code:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics7_words4.PNG)
Terminal Output:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics7_words4_output.PNG)
Web Visualization:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics7_words4_web.PNG)
Conclusion 1:
With these settings we can see that topics are not all entirely independent. We need to make them independent by changing the settings again.

**B) The Second one had with following properties:**
_**1) 15 Passes**_
_**2) 10 Topics**_
_**3) 6 Words**_

Code:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics10_words6.PNG)
Terminal Output:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics10_words6_output.PNG)
web Visualization:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics10_words6_web.PNG)
Conclusion 2:
Increasing topics actually makes them merge into one another more, which makes sense. Since now term frequencies occur in all those individual topics.

**C) The Second one had with following properties:**
_**1) 15 Passes**_
_**2) 4 Topics**_
_**3) 2 Words**_

Code:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2.PNG)
Terminal Output:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2_output.PNG)
web Visualization:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2_web.PNG)
Conclusion 3:
In Contrast to the previous settings we can see that less numbers of topics actually disintegrates them from one another.
so far we have all of them with same number of passes. Lets see what happens if we increase the Passes.


**D) The Second one had with following properties:**
_**1) 30 Passes**_
_**2) 4 Topics**_
_**3) 2 Words**_

Code:

Terminal Output:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2_output.PNG)
Terminal Output:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2_30_output.PNG)
web Visualization:
![](https://github.com/srkhvx/KDM/blob/ICP-6/pass15_num_topics4_words2_30_web.PNG)
Conclusion 4:
We can see that we kind of over fitted our model as it is showing way too merged topics for the same number of topics as the previous settings.


**2)Write down the differences/similaritiesyou observed while running the model on different number of topics and words.**

## Conclusion 1:
With these settings we can see that topics are not all entirely independent. We need to make them independent by changing the settings again.

## Conclusion 2:
Increasing topics actually makes them merge into one another more, which makes sense. Since now term frequencies occur in all those individual topics.

## Conclusion 3:
In Contrast to the previous settings we can see that less numbers of topics actually disintegrates them from one another.
so far we have all of them with same number of passes. Lets see what happens if we increase the Passes.

## Conclusion 4:
We can see that we kind of over fitted our model as it is showing way too merged topics for the same number of topics as the previous settings.
**# Knowledge Discovery and Management**
## Introduction
We studied about Recurrent neural networks. This lab was basically about going through email content and determining whether it is a Spam or Not. We were given the dataset as a CSV file containing two columns. First columns represents two classes namely **'ham'** and **'spam'**. The number of hams emails in the dataset are 4828 and spans are 747.

The ICP has been solved using Colab notebook.
[Google Colab](https://colab.research.google.com/drive/1aeEkGARl2Cpiq7ug39M2e4LxAW2tobxa)

**Task**
Lets modify the dataset first. The steps have been mentioned below:

1. oversampling (increasing the number of rows in minority class)
2. under sampling (decreasing the number of rows in the majority class)
## Count of Spam and Ham
_Without sampling_
We can see the ratio for both key words before sampling.
![](https://user-images.githubusercontent.com/44099157/80480526-75641300-8916-11ea-9d14-b3a5843a3e04.JPG)


_Oversampling_
One way is to over sample the Spam class. Doubling the number of Spam emails and the result is shown in the following screenshot.
![](https://user-images.githubusercontent.com/44099157/80480527-75641300-8916-11ea-98ca-351d94d1bb41.JPG)


_Under-sampling_
We can also Under sample Ham class. We decreased the number of Ham emails by almost 2000 get the result as shown below.
![](https://user-images.githubusercontent.com/44099157/80480528-75641300-8916-11ea-870e-77a35fbfc2c6.JPG)


Our three models for normal, oversampled and undersampled datasets are shown below:
![](https://user-images.githubusercontent.com/44099157/80480524-75641300-8916-11ea-8c3a-69522f04b21f.JPG)
![](https://user-images.githubusercontent.com/44099157/80480522-74cb7c80-8916-11ea-835b-acbf01081824.JPG)


**Accuracy**
In the following screenshot we can see that the accuracy is increased after modifying the dataset.
![](https://user-images.githubusercontent.com/44099157/80480521-74cb7c80-8916-11ea-9c50-cfebcc84c4f4.JPG)
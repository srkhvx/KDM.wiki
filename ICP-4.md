# Welcome to ICP 4 of Knowledge Discovery and Management

This ICP is focused on Spark programming.
Since we had to first work on setting up the Spark environment locally on our machines, it took a couple of hours to work around the variables.

When that was setup we were now to load a dataset. The data set is shown below:
[Dataset CSV](https://github.com/srkhvx/KDM/blob/ICP-4/data.csv)


Now we had to perform following using Spark on the dataset:
### 3 transformation
### 3 Actions

Now i worked on them both together. Since a transformation only gives you just another table, in order to make more sense out of the tables i used Actions on top of Transformations.

## So i transformed the dataframe and used count to find results for following.
### Number of Male and female, seniors and young both to find how many are using Google Fiber, how many are using DSL and how many are using Neither.

### The Code:
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform1(code).PNG)

### The Result:
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform1(Result).PNG)

### Then i used count to find the number of Male and female, seniors and young both to find how many are using Streaming Services.

### The Code:
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform2(code).PNG)

### The Result:
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform2(Result).PNG)

### I then found out number of users who worry about security of their internet Service:

### The Code:
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform3(code).PNG)

### The Result:
This result also shows the number of Customers who prefer The Eco Friendly policies.
![](https://github.com/srkhvx/KDM/blob/ICP-4/transform3(Result).PNG)

### I have used **Df1.distinct()** to find all distinct Rows. This is also a transformation.
![](https://github.com/srkhvx/KDM/blob/ICP-4/Distinct(Code%20Transform).PNG)

### Please see the Results are shown previously in each result:

Now lets go towards Actions. I have already mentioned i have used Count Already. I will show two more actions here.

### Using take to get 10 rows form dataframe.
![](https://github.com/srkhvx/KDM/blob/ICP-4/Take(Code).PNG)

### We get result as below when we use it on all 4 dataframes:
![](https://github.com/srkhvx/KDM/blob/ICP-4/Take(Result).PNG)

## Finally we use the last action to save dataframes.
![](https://github.com/srkhvx/KDM/blob/ICP-4/Saving(Action%20Code).PNG)

Result:
![](https://github.com/srkhvx/KDM/blob/ICP-4/Saving(Action%20Result).PNG)


This marks the Successful Completion of the ICP.
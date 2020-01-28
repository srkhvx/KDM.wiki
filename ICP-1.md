# Welcome to ICP 1 of Knowledge Discovery and Management
## Introduction
This ICP has been written to get aware of InelliJ and how to setup it for a new project.

## Task
Following were the tasks for this ICP!

* Make a new Scala project.
* Import a new Repository from Maven.
* Push the folder/files on github
### New Project
In order to make a new project open IntelliJ. Go to File->New->Project.
Select Scala->sbt.

![](https://github.com/srkhvx/KDM/blob/ICP-1/Project.PNG)
Give the name of the project and create it. The project will be created.
![](https://github.com/srkhvx/KDM/blob/ICP-1/new%20one.PNG)

Import Repository
To import a Library from Maven open the below link.

### **https://mvnrepository.com/**

Search for the desired repository. Select the desired version. Then click on the sbt tab and copy the text.
Paste the text in the build.sbt file.

![](https://github.com/srkhvx/KDM/blob/ICP-1/Maven.PNG)

Push to GitHub
In order to push the file on Github follow the following steps.

Create a new repository in your GitHub account.
Open the Git Bash in the folder where all the files of the project are present.
Run the following commands
* git init
* git remote add link of the repository
* git add -A
* git commit -m "message"
* git push -u original master 

or you can use the Github Windows as follows:
![](https://github.com/srkhvx/KDM/blob/ICP-1/repository%20created.PNG)

![](https://user-images.githubusercontent.com/44099157/73228879-792ca180-413d-11ea-808f-d6742c82b294.JPG)

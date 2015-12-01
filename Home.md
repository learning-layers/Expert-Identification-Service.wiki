Welcome to the Expert-Identification-Service wiki!  

# **Installation**

EIS is a las2peer service, so for further understanding of we suggest to check out [the tutorial](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki) on las2peer services.

## 1. Requirements

* Java 8 with 'Strong Encryption Policy Files':  
Download [Java Cryptography Extension (JCE)](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) files to '[...]/lib/security/' of your java run-time installation (replacing the existing files)
* MySQL,
* IDE, preferably Eclipse as this tutorial will show steps in Eclipse.

## 2. Checkout and Import Project
* Go to [project's main page](https://github.com/learning-layers/Expert-Identification-Service).
* Click 'Download ZIP' on the right side, extract the content file to a place of your choice.
* In Eclipse, go to 'File->Import' and select 'General/Existing Projects into Workspace'. In the opened window, for the 'Select root directory'  browse to extracted folder from previous step, then click finish.

***
Alternative to these steps, you can use the EGit Team Provider that comes with Eclipse:
* In Eclipse, go to 'Window->Perspective->Open Perspective->Other' and select Git'
* In Git Perspective, under Git Repositories View click 'Clone Git Repository':  
 ![Git Repositories](wiki/assets/Git_Repositories.PNG) -> ![Clone](wiki/assets/Clone.PNG)
* Copy the [Clone URL](https://github.com/learning-layers/Expert-Identification-Service.git) to URI, fill the Authentication part, click next, choose master branch and click next, choose where do you want to download the code and click finish.

## 3. Get Dependencies 
Before running the project dependencies must be installed:
* Choose 'build.xml' in the project, right click and choose 'Run As->Ant Build...'
* In the opened window check 'get_deps' and uncheck all the others, then run it. It will install the required dependencies
* Refresh your project (Right Click on Project->Refresh) and you should see no more errors.

## 4. Build and Run The Service
* You can now build the service by simply running 'all' in ant.
* To run the service run the 'start_network' in 'bin' folder.
* You can test the service by sending GET request to 'http://localhost:8080/ers/validation'
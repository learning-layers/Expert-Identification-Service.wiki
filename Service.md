In this tutorial, you will understand how to upload a dataset to the server and start using 
expert recommendation service to recommend experts from the dataset. 

## 1. Dataset  
EIS is best suited for Q&A answers forums like Stack Exchange. We need 2 data files (in this case XML) namely Posts.xml and Users.xml which contains data about posts and users who made the posts.

For a sample dataset we will use Stack Exchange - Fitness dataset. You can find it in [here](https://archive.org/download/stackexchange/fitness.stackexchange.com.7z). Extract the downloaded files, we will need only need Posts.xml and Users.xml among the extracted files.  
![Extracted Files](assets/dataset_files.PNG)

## 2. Create Database  
To store the data we need a MySQL database. To create one in Windows:

* Download the MySQL installer for Windows from [here](https://dev.mysql.com/downloads/installer/).
* Install it according to instructions and your own preferences (you will at least need MySQL Server and MySQL Workbench for this tutorial).
* Open MySQL Workbench and on the main page click setup new connection (plus button).  
![New Connection](assets/new_connection.PNG)
* Name the connection as you see fit and click okay.  
![SetupConnection](assets/setup_connection.PNG)
* Make sure MySQL Server is running by opening Services in Windows, selection MySQL and clicking start if it is not running already.  
![MySQL Server](assets/server_running.PNG)
* Open the new connection, on the left under SCHEMAS, right-click and 'Create Schema'.
* Name it as you like and apply.

## 2. Import the Dataset to Database  
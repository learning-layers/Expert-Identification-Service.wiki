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
* Make sure MySQL Server is running by opening Services in Windows, selection MySQL and clicking start if it is not running already.  
![MySQL Server](assets/server_running.PNG)
* Open MySQL Workbench and connect to your 'Local instance' on the main page. On the left under 'Schemas', right-click and 'Create Schema'.  
![Create Schema](assets/schemas.PNG)
* Name it as you like and apply.
* Now go to'Management' tab on the left and open 'Users and Privileges'
* Click 'Add Account', Fill 'Login Name' and 'Password' under 'Login' then go to 'Schema Privileges'. Click 'Add-Entry', choose the schema you created before in 'Selected Schema'. Give all privileges by clicking 'Select All', then apply changes.  
![UserLogin](assets/user_login.PNG)
![UserPrivileges](assets/user_privileges.PNG)
* Return to main page and click setup new connection (plus button).  
![New Connection](assets/new_connection.PNG)
* Name the connection as you see fit, change the 'Username' to the user you just created and click okay.  
![SetupConnection](assets/setup_connection.PNG)
* Now you can open the connection and manage your database (We will put data in the next chapter).
In this tutorial, you will understand how to upload a dataset to the database.

## 1. Get a Dataset  
EIS is best suited for Q&A answers forums like Stack Exchange. We need 2 data files (in this case XML) namely Posts.xml and Users.xml which contains data about posts and users who made the posts.

For a sample dataset we will use Stack Exchange - Fitness dataset. You can find it in [here](https://archive.org/download/stackexchange/fitness.stackexchange.com.7z). Extract the downloaded files, we will need only need Posts.xml and Users.xml among the extracted files.  
![Extracted Files](assets/dataset_files.PNG)

## 2. Setting Configuration File
To set the connection between service and your newly created database, you need change the configuration file 'system.ers.properties' under etc folder of the project. Example file:  
![Properties File](assets/eis_properties.PNG)

## 3. Create Tables For The Dataset
Now that everything is ready, run we will run the service as it was shown in the [first part](https://github.com/learning-layers/Expert-Identification-Service/wiki/Installation) of the tutorial; double-click start_network.bat if using Windows.

To send requests to the service, you can use any REST Client application, in this tutorial 'Advanced REST Client' from Google Chrome Apps will be used.

To create the tables we need to send a POST request with dataset name as path parameter and display name for that dataset as content parameter: _BASE_PATH/ers/prepareDataset/{datasetName}_. It is recommended to put dataset name as 1 word as it will be used in queries. Display name will be the one which is shown in web client.  
![Prepare Dataset Request](assets/prepare_dataset.PNG)

This should return the id assigned for dataset which will be needed for further requests. You can check this id by sending GET request: _BASE_PATH/ers/datasets_.  
![Dataset Request](assets/dataset_request.PNG)
![Dataset Response](assets/dataset_response.PNG)


## 4.  
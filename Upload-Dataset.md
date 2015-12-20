In this tutorial, you will understand how to upload a dataset to the database.

## 1. Get a Dataset  
EIS is best suited for Q&A answers forums like Stack Exchange. We need 2 data files (in this case XML) namely Posts.xml and Users.xml which contains data about posts and users who made the posts.

For a sample dataset we will use Stack Exchange - Fitness dataset. You can find the direct download link from [here](https://archive.org/download/stackexchange/fitness.stackexchange.com.7z) or download yourself from [here](https://archive.org/details/stackexchange). Extract the downloaded files, we will need only need Posts.xml and Users.xml among the extracted files.  
![Extracted Files](assets/dataset_files.PNG)

## 2. Setting Data Mapping  
EIS is written to work with different datasets, to do that parsers have to be able to parse data files that have different fields as data. EIS uses 'config/data_mapping.xml' and 'config/user_mapping.xml' files to map those fields to required field names for EIS. Current mapping files are already adjusted for fitness dataset, but if you want to parse other datasets, here is an example of how mapping files should be changed:

Assume that, posts.xml file of new dataset has following format:  
`<row Id="2" PostTypeId="1" Date="2011-03-01" Score="10" Post="Example Post Body Text" OwnerId="12" Title="Example Post Title"  />`  

Then we have to change 'data_mapping.xml' file as follows:  
`<map Id="Id" PostTypeId="PostTypeId" CreationDate="Date" OwnerUserId="OwnerId" Body="Post" Title="Title" Score="Score" ParentId=""></map>`

Notice that we just need to map fields to their corresponding names in our application.

## 3. Setting Configuration File
To set the connection between service and your newly created database, you need change the configuration file 'system.ers.properties' under etc folder of the project. Example file:  
![Properties File](assets/eis_properties.PNG)

## 4. Create Tables for the Dataset
Now that everything is ready, run we will run the service as it was shown in the [first part](https://github.com/learning-layers/Expert-Identification-Service/wiki/Installation) of the tutorial; double-click start_network.bat if using Windows.

To send requests to the service, you can use any REST Client application, in this tutorial 'Advanced REST Client' from Google Chrome Apps will be used.

To create the tables we need to send a POST request with dataset name as path parameter and display name for that dataset as content parameter. It is recommended to put dataset name as 1 word as it will be used in queries. Display name will be the one which is shown in web client.  
_BASE_PATH/ers/prepareDataset/{datasetName}_  
![Prepare Dataset Request](assets/prepare_dataset.PNG)

This should return the id assigned for dataset which will be needed for further requests. You can check this id anytime by sending GET request.  
_BASE_PATH/ers/datasets_  
![Dataset Request](assets/dataset_request.PNG)
![Dataset Response](assets/dataset_response.PNG)


## 5. Parse the Dataset Files
Now that we have created necessary tables for our dataset, we need to parse the dataset files Users.xml and Posts.xml and save the resulting data to our database. To do that we need to send a POST request with dataset id as path parameter, location for dataset files as content parameter and type of the files (xml, json, csv) as query parameter (default is xml). Note that you need two give two location; one for Posts, one for Users, combine these 2 strings by putting ',' in between, and make sure that first one is for Posts file.  
_BASE_PATH/ers/datasets/{datasetId}/parse_  
![Parse Request](assets/parse_request.PNG)

## 6. Indexing
For quicker queries, we are going to index our database. We need to send POST request with dataset id as path parameter.  
_BASE_PATH/ers/datasets/{datasetId}/indexer_  
![Index Request](assets/index_request.PNG)

## 7. Adding Semantics
Next step is to add semantics to gathered data. We need to send POST request again with dataset id as path parameter.
_BASE_PATH/ers/datasets/{datasetId}/semantics_
![Semantic Request](assets/semantic_request.PNG)

## 8. Applying Algorithms - Results
Now that everything is ready, we can use available algorithms to get the results. Here are the list of available algorithms (default is Page Rank):  
* PAGE_RANK: Page Rank,
* HITS: HITS,
* CA_PR: Community Aware Page Rank,
* CA_HITS: Community Aware HITS.  

To apply algorithms we need to send a POST request with dataset id and algorithm name as path parameters, query as a content parameter, and following configurations as query paramaters: evaluation, visualization, alpha, intra. All the configuration has default values, so it can be skipped. Query is the string you want to get information about, in our fitness dataset, 'muscle' could be an example query:  
_BASE_PATH/ers/datasets/{datasetId}/algorithms/{algorithmName}_

![Apply Algorithm Request](assets/algo_request.PNG)
![Apply Algorithm Response](assets/algo_response.PNG)

## 8. Rest of the End Points
For the rest of the available endpoints or to check all in more detail, EIS is available with Swagger. Check [[End Points with Swagger|Swagger]].
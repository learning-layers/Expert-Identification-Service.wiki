Swagger is a framework created for documentation and visualization of RESTful web services. In this tutorial, we will show how to get swagger documentation and how to visualize and use that.

## 1. Get the Swagger JSON
EIS has an endpoint to get the swagger documentation in JSON format. To get it, we need to send following GET request.  
_BASE_PATH/ers/swagger.json_  
![Prepare Dataset Request](assets/swagger_request.PNG)
![Prepare Dataset Request](assets/swagger_response.PNG)  

This JSON text has detailed information about all the endpoints in EIS. However, there is a better way to look at this with the help of Swagger Petstore.

## 2. Swagger UI.
For a better visualization of the endpoints, go to [Swagger Petstore](http://petstore.swagger.io/) and while your service us running give `_BASE_PATH/ers/swagger.json_` as the input for explore. The results is a good visual representation of all the endpoints in EIS service.  
![Prepare Dataset Request](assets/swagger_petstore.PNG)
![Prepare Dataset Request](assets/swagger_petstore_post.PNG)  

You can look in detail to available end points and can even try them with sending requests.
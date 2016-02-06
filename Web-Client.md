In this part of tutorial, how to run the web client of EIS on your machine will be shown. We will use Tomcat server with Eclipse to run the client, but other servers can be used. 

## 1. Install Tomcat

* Download the installer from [here](http://tomcat.apache.org/download-90.cgi).
* Install it according to instructions.
* Open Eclipse, go to 'Window->Preferences->Server->Runtime Environments', click 'Add', choose the Tomcat version and finish.
* Go to 'Window->Show View->Other', choose 'Server->Servers' and click ok. You will see the Tomcat server in the Servers View.
![Server View-Tomcat](assets/tomcat.PNG)

## 2. Deploy FrontEnd Files to Tomcat

Codes for the Front End is in the frontend folder of the project. We need to set Tomcat to see this folder.
* Double click on the Tomcat Server icon in Servers View, and go to 'Modules' tab.
* Click 'Add External Module', for 'Document Base' browse to the location of frontend folder in the project.
* Enter 'eis-frontend' for 'Path' and click ok.
* Go to 'Overview' tab, change 'HTTP/1.1' port to '8081' under 'Ports', as '8080' is already used for the service.
* Save the file, then start Tomcat Server from Server View.

## 3. Make Changes to Run in Current Machine

Some configuration in the front end is written to work on our servers, if you want to run in you local:
* In 'controller.js' under 'app/scripts/controllers/' folder; Change `$rootScope.baseUrl = "http://137.226.232.16:8080/"` to `$rootScope.baseUrl = "http://localhost:8080/"` to send requests from web client to your local service instead of the one deployed on our servers.
* In 'login.html' under 'app/views/' folder; change `data-clientid="87700fe1-3709-40b6-a797-9d694e2907f7` to `data-clientid="0b70a8d1-6ef2-4d0f-8d82-2a9c8e2fe7da` for open id login system to return localhost ip after getting credentials.

## 4. Run the Server

Now that everything is set we can run the Tomcat Server under Server View.
![Web Client](assets/web_client.PNG)
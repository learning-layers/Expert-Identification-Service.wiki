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
* Give some name like 'ers' to 'Path' and click ok.
* Go to 'Overview' tab, change 'HTTP/1.1' port to '8081' under 'Ports', as '8080' is already used for the service.
* Save the file, then start Tomcat Server.
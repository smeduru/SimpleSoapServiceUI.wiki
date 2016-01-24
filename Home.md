# Simple Soap Service UI

Welcome to the SimpleSoapServiceUI wiki!

This is a web application for testing SOAP services. The code is developed using Spring boot, Groovy, Angular JS and CodeMirror. 

## Screen Shots

![SimpleSoapServiceUI1](https://github.com/smeduru/SimpleSoapServiceUI/blob/master/src/main/resources/static/images/s3ui-1.PNG) 
  
![SimpleSoapServiceUI2](https://github.com/smeduru/SimpleSoapServiceUI/blob/master/src/main/resources/static/images/s3ui-2.PNG) 
  
![SimpleSoapServiceUI3](https://github.com/smeduru/SimpleSoapServiceUI/blob/master/src/main/resources/static/images/s3ui-3.PNG) 
  
## Helpful Hints

* Works on JDK 1.8 and up
* If the back end web services are running on JDK 1.6 version, please pass 

    `-Dhttps.protocols="TLSv1" -Djdk.tls.client.protocols="TLSv1"`

   to make it work if JDK 1.8 is being used.
* If endpoint URL are pointing to https, import SSL Cert in to cacerts and then please use 

      `-Djavax.net.ssl.trustStore=./cacerts`
* Generated JAR contains embedded tomcat server.
* Default port is 8080 for the tomcat server. Server port can be changed using 

      `-Dserver.port=9092`
* It uses Basic authentication on the SOAP requests. You can pass the spring boot argument as follows. This is spring boot command line argument, not JVM argument.

      `--http.auth.header="Basic dGVzdHVzZXI6dGVzdHBhc3N3b3Jk"`

   OR 

   Create application.properties file and add basic header as follows. Please check Spring Boot document to find how to override the properties.
    
      `http.auth.header=Basic dGVzdHVzZXI6dGVzdHBhc3N3b3Jk`

* Payload can be tuned according to your requirements by using "Tuneup Payload" button. (You need to customize angularjs code based on your requirements)

## How to make a build

* gradle clean
* gradle build (Generates the _JAR _file in to _build/libs _folder)
* Run the server using the following command.
  
     `~/jre1.8.0_65/bin/java -Dserver.port=9092 -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar`
* If SOAP services are running on JDK 1.6,

      `~/jre1.8.0_65/bin/java -Dhttps.protocols="TLSv1" -Djdk.tls.client.protocols="TLSv1" -Dserver.port=9092 -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar`
* To work with HTTPS, use -Djavax.net.ssl.trutstore command line argument.
   
       `~/jre1.8.0_65/bin/java -Dserver.port=9092 -Djavax.net.ssl.trustStore=./cacerts -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar` 
* Access the application using http://host:port

## Example

`nohup ~/jre1.8.0_65/bin/java -Dhttps.protocols="TLSv1" -Djdk.tls.client.protocols="TLSv1" -Djavax.net.ssl.trustStore=./cacerts -jar  ./SimpleSoapServiceUI-1.0.jar --server.port=9092 --http.auth.header="Basic dGVzdHVzZXI6dGVzdHBhc3N3b3Jk"  2>&1 &`

## Keyboard Short Cuts

This Web application is using code mirror for syntax highlighting the XMLs. Both payload and XML response fields (Text Area) support following keyboard short cuts.

_Ctrl + A: Select All_  
_F11 : Maximize the screen_  
_Esc: Minimize the screen_  
_Ctrl + J: Matching Tag_  
_Ctrl + Q: Folding elements_  
_Ctrl + F: Search_  
_Ctrl-F / Cmd-F: Start searching_  
_Ctrl-G / Cmd-G: Find next_  
_Shift-Ctrl-G / Shift-Cmd-G: Find previous_  
_Shift-Ctrl-F / Cmd-Option-F : Replace_  
_Shift-Ctrl-R / Shift-Cmd-Option-F : Replace all_  
_Alt-F : Persistent search (dialog doesn't autoclose, enter to find next, Shift-Enter to find previous)_  
_Alt-G : Jump to line_  
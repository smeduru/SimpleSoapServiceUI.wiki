Welcome to the SimpleSoapServiceUI wiki!

This is a web application for testing SOAP requests. The code is developed using Spring boot and Angular JS. Once  

Helpful Hints:
1 Works on JDK 1.8 and up
2 If the back end web services are running on JDK 1.6 version, please pass "-Dhttps.protocols="TLSv1" -Djdk.tls.client.protocols="TLSv1"" to make it work using JDK 1.8 SimpleSoapServiceUI.
3 If endpoint URL are pointing to https, please use "-Djavax.net.ssl.trustStore=./cacerts"
4 Server port can be changed using "-Dserver.port=9092" command.

How to make a build:

1 gradle clean
2 gradle build (Generates the JAR file in to build/libs folder)
3 Run the server using the following command.
  ~/jre1.8.0_65/bin/java -Dserver.port=9092 -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar
4 If SOAP services are running on JDK 1.6,
  ~/jre1.8.0_65/bin/java -Dhttps.protocols="TLSv1" -Djdk.tls.client.protocols="TLSv1" -Dserver.port=9092 -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar 
5 To work with HTTPS
   ~/jre1.8.0_65/bin/java -Dserver.port=9092 -Djavax.net.ssl.trustStore=./cacerts -jar SimpleSoapServiceUI-0.1-SNAPSHOT.jar 


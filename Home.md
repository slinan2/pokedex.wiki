Welcome to the pokedex wiki!

# Live deployment description

The app has been deployed in AWS. I'm running an EC2 instance containing a Tomcat Web server. The Front-end project has been minified and compiled using Webpack and is running inside Tomcat. The Java application has been converted into a .jar using `mvn package`. For the database, I'm using the built in H2 database created by Spring.



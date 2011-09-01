## Requirements

To build Tropo 2 from the sources you will need to install first [Git](http://git-scm.com/), a Java 6 compatible [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and [Maven 2.x](http://maven.apache.org) or above. Both git and mvn binaries should be on your OS path. 

## Project Structure

Tropo 2's repository is made up of several projects:

* tropo-core: Contains Tropo 2's core model classes and services. 
* tropo-server: Implements the Rayo protocol, SIP handling, Jetlang actors support and more server related stuff.
* tropo-war: Contains the Tropo 2's web application artifacts and configuration files.

## Building the sources

First, clone Rayo-Server from Github:

* git clone git@github.com:rayo/rayo-server.git

Then build Rayo-Server:

* mvn package

The war will then be available as:

* tropo2/tropo-war/target/tropo2.war
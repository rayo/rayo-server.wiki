## Download Prism

Prism may run on OSX, Linux (RHEL/CentOS/Debian/Ubuntu) and Windows. Prism is available for download for up to 25 simultaneous calls from Voxeo's website at [[http://www.voxeo.com/prism/]]. Tropo2 does require [version 10.1.1](http://evolution.voxeo.com/hosting/FTPServlet?cmd=cwd&dir=builds%2FPrism%2Frelease%2F10.1%2F10_1_1_C201105111159&sort=N_A&accountID_FTP=32098) or better of Prism.

## Deploying Tropo2 

* You can first [[Building Tropo2 From Source]] or [[Downloading the latest automated build]].
* While Prism will hot deploy new WARs, it is recommended to shutdown the application server and media server the first time
* Remove all files present in /opt/voxeo/prism/apps/*
* Copy the tropo2.war that you got on the first step into /opt/voxeo/prism/apps/
* Modify the configuration file /opt/voxeo/prism/conf/portmappings.properties so that only this line is there (other lines may be commented out):

5060:tropo2

## Checking the installation

Check out [[Using the Ozone Interactive Shell]].
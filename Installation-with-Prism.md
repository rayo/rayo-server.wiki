## Download Prism

Prism may run on OSX, Linux (RHEL/CentOS/Debian/Ubuntu) and Windows. Prism is available for download for up to 25 simultaneous calls from Voxeo's website at [[http://www.voxeo.com/prism/]]. Rayo does require Prism 11 or better.

## Deploying Rayo Server

* You can first [[Building Rayo From Source]] or [[Downloading the latest automated build]].
* While Prism will hot deploy new WARs, it is recommended to shutdown the application server and media server the first time
* If you deployed rayo previously then you should remove any other rayo WAR file or rayo folder within the /opt/voxeo/prism/apps/ directory
* Copy the rayo.war that you got on the first step into /opt/voxeo/prism/apps/
* Modify the configuration file /opt/voxeo/prism/conf/portmappings.properties so that only this line is there (other lines may be commented out):

5060:rayo

## Checking the installation

After starting Prism, browse to http://PRISM_SERVER:PORT_NUMBER/rayo. You should view there the [[Rayo Server Dashboard]]. Please note that by default Prism server will execute on port 8080.

## Configuring a clustered or a remote environment

If you are installing a rayo cluster or you plan to run Rayo on an environment other than localhost then you should also have a look to the [[Single node and cluster configuration reference]] document.
Since [build 158](http://ci.voxeolabs.net/jenkins/job/Rayo/) Rayo can be integrated with [Tropo's Provisioning API](https://www.tropo.com/docs/rest/prov_howitworks.htm). This integration basically lets you using the Provisioning API to create and remove rayo applications and to add/remove SIP addresses and phone numbers to your Rayo applications. 

## Prerequisites

To install the provisioning API integration modules first you should have a Provisioning API installation running and admin rights. This type of integration is normally oriented to on-premise deployments where you have Rayo and the provisioning API running in your own data center or a cloud provider like Amazon EC2. If you do not have a Provisioning API installation, please contact with your Tropo customer support agent first and ask him about on-premise Tropo deployments.

## How does it work 

When you execute some administrative operation like adding/removing applications or adding/removing addresses in the Provisioning API the API sends a JMS notification into an ActiveMQ server. These notifications will be read by what we call an "agent" that is on charge of reading these notifications and updating the corresponding mappings in the Rayo storage. The following picture shows roughly how it works:

Depending on whether your Rayo installation is clustered or not the agent will be slightly different.

## Integrating your Rayo Cluster with Provisioning API

To integrate your Rayo Cluster (gateway) with the Provisioning API you need to follow the steps below:

1. Download the last version of the [Rayo Provisioning Cassandra Agent](http://ci.voxeolabs.net/jenkins/job/Rayo/lastSuccessfulBuild/artifact/rayo-provisioning-cassandra-agent/target/rayo-provisioning-cassandra-agent-2.0-SNAPSHOT.jar) and drop it into your gateway's installation WEB-INF/lib folder. This uses to be in /opt/voxeo/prism/rayo-gateway/WEB-INF/lib. 
2. Copy the agent configuration properties file - [provisioning.properties](https://github.com/rayo/rayo-server/blob/master/rayo-provisioning-cassandra-agent/src/main/resources/provisioning.properties) into the WEB-INF folder.
3. Update the properties file with the connection data of your ActiveMQ server, your rayo domain and the provisioning API's connection settings. Most of the properties do not need to be changed. However you should put special attention into the following ones:
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>com.rayo.provisioning.jms.provider.url</td>
        <td>Connection URL to your ActiveMQ server e.g. tcp://localhost:61616</td>
    </tr>
    <tr>
        <td>com.rayo.provisioning.jms.username</td>
        <td>ActiveMQ username or blank if not needed</td>
    </tr>
    <tr>
        <td>com.rayo.provisioning.jms.password</td>
        <td>ActiveMQ password or blank if not needed</td>
    </tr>
    <tr>
        <td>com.rayo.domain.name</td>
        <td>Your rayo domain. This will be used to build sip addresses. e.g. apps.tropo.com</td>
    </tr>
    <tr>
        <td>com.rayo.provisioning.api</td>
        <td>The URL of the Rayo provisioning API. e.g. http://api.tropo.com/rest</td>
    </tr>
</table>

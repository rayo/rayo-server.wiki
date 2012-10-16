Since [build 158](http://ci.voxeolabs.net/jenkins/job/Rayo/), Rayo can be integrated with [Tropo's Provisioning API](https://www.tropo.com/docs/rest/prov_howitworks.htm). This integration basically lets you use the Provisioning API to create and remove rayo applications and to add/remove SIP addresses and phone numbers for your Rayo applications.

## Prerequisites

To install the provisioning API integration modules you should first have a Provisioning API installation running, and admin rights to it. This type of integration is normally oriented to on-premise deployments where you have Rayo and the provisioning API running in your own data center or a cloud provider like Amazon EC2. If you do not have a Provisioning API installation, please contact your Tropo customer support agent first and ask him about on-premise Tropo deployments.

## How does it work

When you execute some administrative operation like adding/removing applications or adding/removing addresses in the Provisioning API, the API sends a JMS notification into an ActiveMQ server. These notifications will be read by what we call an "agent" that is ixn charge of reading these notifications and updating the corresponding mappings in the Rayo storage.

Depending on whether your Rayo installation is clustered or not the agent will be slightly different.

## Integrating your Rayo Cluster with Provisioning API

To integrate your Rayo Cluster (gateway) with the Provisioning API you need to follow the steps below:

1. Download the last version of the [Rayo Provisioning Cassandra Agent](http://ci.voxeolabs.net/jenkins/job/Rayo/lastSuccessfulBuild/artifact/rayo-provisioning-cassandra-agent/target/rayo-provisioning-cassandra-agent-2.0-SNAPSHOT.jar) and drop it into your gateway installation's WEB-INF/lib folder. This uses to be in /opt/voxeo/prism/rayo-gateway/WEB-INF/lib.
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
    <tr>
        <td>com.rayo.provisioning.api.username</td>
        <td>A Provisioning API username. This should be the same username that owns the different applications created via the Provisioning API command line.</td>
    </tr>
    <tr>
        <td>com.rayo.provisioning.api.password</td>
        <td>The password of the Provisioning APi username</td>
    </tr>
</table>

4. Create your application using the Provisioning API. There are two very important things you need to remember when doing this:

4.1. The platform of your application has to be set to "**rayo**"
4.2. The VoiceURL of your application will be your application's Rayo JID

Here is an example:

```
curl -v -H "Content-Type: application/json" -X POST -d '{"name":"myapp", **"voiceUrl":"myapp@apps.rayo.com"**,"messagingUrl":"myapp@apps.rayo.com", **"platform":"rayo"**, "partition":"staging"}' username:password@api.tropo.com/rest/v1/applications
```

When running that command the following will happen:

1. The provisioning API will create your application and send a notification to ActiveMQ
2. The Rayo Agent will pick up the notification and check the platform attribute
3. If the platform is not rayo, the notification is dropped.
4. If the platform is set to rayo, the Rayo Agent will check the VoiceURL attribute to see if the application exists or not.
5. Depending on the operation that you have executed the Rayo Agent will either create a new application, update it or remove it from the Rayo database. In the example above the application would have been created.

## Integrating your Single Rayo Server with Provisioning API

Sometimes you might be running Rayo on a single Prism server but you still might want to use or connect to an instance of a Provisioning API server. In this case the configuration steps are mainly the same but there are a couple of things that change, since on a single Rayo server we do not use Cassandra but a very simple [routing properties file](https://github.com/rayo/rayo-server/wiki/Forwarding-events-to-your-xmpp-domain-%28-jid-lookup-service-%29).

Nevertheless, the approach is very similar:

1. Download the last version of the [Rayo Provisioning Properties Agent](http://ci.voxeolabs.net/jenkins/job/Rayo/lastSuccessfulBuild/artifact/rayo-provisioning-properties-agent/target/rayo-provisioning-properties-agent-2.0-SNAPSHOT.jar) and drop it into your Rayo installation's WEB-INF/lib folder. This uses to be in /opt/voxeo/prism/rayo/WEB-INF/lib.
2. Copy the agent configuration properties file - [provisioning.properties](https://github.com/rayo/rayo-server/blob/master/rayo-provisioning-properties-agent/src/main/resources/provisioning.properties) into the WEB-INF folder.
3. From here you can follow the instructions in the clustered scenario.

## Disconnecting your Rayo installation from the Provisiniong API

Disconnecting your Rayo installation from the Provisioning API is as easy as removing the Rayo Agent's jar file. Either the cassandra agent or the properties based agent. Once you remove that jar from your WEB-INF/lib folder both Rayo and the Provisioning API become disconnected.

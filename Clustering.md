A Rayo Cluster is made of one or many individual Rayo Nodes which are coordinated by one or more Rayo Gateways. The Rayo Gateways communicate with Rayo applications through an XMPP server. Unlike with individual servers on a Rayo Cluster the XMPP Server never communicates directly with the Rayo Nodes but instead goes through the Rayo Gateway which takes care of most of the non functional requirements like load balancing, security, failover, etc. 

The following picture displays the architecture of a Rayo Gateway:

![Clustering](images/cluster1.png)

The picture above shows a relatively complex scenario with several Rayo Nodes and Rayo Gateways. However, a Rayo Cluster can be much simpler:

![Clustering](images/cluster2.png)

# Rayo Gateway

The Rayo Gateway is the main element that differentiates a Rayo Cluster from a stand-alone Rayo deployment. The Rayo Gateway is an intermediate component that is in charge of coordinating the communication from applications to Rayo Nodes and from Rayo Nodes to applications. The Rayo Gateway has several responsabilities:

* **Load Balancing outgoing calls**. The Rayo Gateway is in charge of load balancing outgoing call requests from Rayo applications through the different Rayo Nodes.
* **Load Balancing incoming calls**. The Rayo Gateay load balances incoming calls across the different resources of the registered Rayo applications. 
* **Message routing**. A Rayo Gateway has to route incoming Rayo commands to the appropriate nodes and incoming Rayo Node events to the appropriate client applications.
* **Distributed database**. A Rayo Gateway contains a distributed database that stores a complete snapshot of what is going on through the Rayo cluster. This database is used for message routing, monitoring, statistics or resource management.
* **Scalability**. At any time the Rayo Gateway can enroll more Rayo Nodes in the Rayo cluster providing a great degree of scalability.
* **Failover**. A Rayo Gateway deals also with is in charge of cluster failover management. The Rayo Gateway for example will transparently retry failed operations like dial requests or will automatically take out the Rayo Nodes that keep failing repeatedly from the cluster.
* **Security management**. The Rayo Gateway will validate permissions on incoming/outgoing calls as on all the different rayo commands and events for each Rayo application if necessary.

## Message Routing

The Rayo Gateway communicates both with Rayo Nodes and the XMPP Server through [S2S XMPP](http://xmpp.org/extensions/xep-0288.html) connections. To differentiate from the messages that come from Rayo Nodes and from client applications, the Rayo Gateway needs to have associated two separate domain names. It is what in Rayo-terms we would call **external and internal interfaces**:

![Clustering](images/gateway-routing.png)

The image above shows how the two Rayo Gateway interfaces would be using for routing a Rayo event from the Rayo Node. The workflow is very simple:

1. An event is generated in a Rayo Node. In this case an <offer> event. 
2. The Rayo Node forwards the event to the Rayo Gateway using the **internal interface**. 
3. The Rayo Gateway notices that a message comes to its internal interface and therefore it knows that it comes from a Rayo Node. It analyzes the nature of the message and finds that it is an offer. 
4. The Rayo Gateway forwards the <offer> event to a Rayo application. To do that, first it needs to change the _to_ and _from_ fields from the original message. In this case the _to_ field is the destination application's jid and the _from_ field is the Rayo Gateway's **external interface**. 
5. The application receives the <offer> event. The application will always interact with the Rayo Cluster using the external interface.

The following example shows how an outbound call would be:

![Clustering](images/gateway-routing2.png)

As you might have notice, the above diagram is very similar to the previous one. The main difference is the direction of the messages and again the values of the _to_ and _from_ fields. The workflow is the following:

1. An application sends a <dial> request to the Rayo Cluster. It will use the **external interface**.
2. The Rayo Gateway notices that the message comes to its external interface and therefore it knows that it comes from a client application. It analyzes the nature of the message and finds that is a dial request.
3. The Rayo Gateway finds an available Rayo Node and forwards the message to it. But before forwarding, it changes the _from_ field to its own **internal interface** and the _to_ field to the match the Rayo Node's domain name.
4. The Rayo Node receives the message and starts the outbound call.

It will be obvious from the examples above that to get a Rayo cluster working properly it is vital to define correctly the external and internal interfaces. You will find in the section below how to configure your Rayo cluster.

## Configuration

Configuring a Rayo Cluster is not much different from configuring an individual Rayo Node. Check out the [Single Node and Clustering configuration reference](Single-node-and-cluster-configuration-reference) for more information.

## Licensing

A Rayo Gateway does not need any SIP functionality and therefore when running on [Prism](http://www.voxeolabs.com/prism) does not need any SIP or media server licenses. However, when running on [Prism](http://www.voxeolabs.com/prism) you will need enough XMPP ports to handle all the traffic required by your Rayo applications.

# Administering a Rayo Gateway

## Managing applications

## Managing addresses

## Quiescing
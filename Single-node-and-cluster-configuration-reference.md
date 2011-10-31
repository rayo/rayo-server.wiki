Following are the different configuration files and their meaning in the different deployment scenarios (solo server and clustering).

## Single Rayo Server

By default for a Single Rayo Server scenario you should not need to touch any file. However here is the configuration file semantics for your reference or just in case you need to tweak anything.

<table>
    <tr>
        <th>Filename</th>
        <th>Location</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>xmpp.xml</td>
        <td>WEB-INF</td>
        <td>Defines XMPP Server domains. Each of the "xmpp:servdomain" entries defines domains and IP addresses that clients can use to send XMPP commands to this Rayo Server. Any messages coming from domains that are not in that list will be ignored by the Rayo Server.</td>
    </tr>
    <tr>
        <td>rayo-xmpp.xml</td>
        <td>WEB-INF</td>
        <td>Defines different Spring Framework hooks. Commonly you should not need to touch this file.</td>
    </tr>
    <tr>
        <td>rayo-routing.properties</td>
        <td>WEB-INF/classes</td>
        <td><p>Defines routing rules for XMPP messages. Routing rules are defined in Regexp (Java) format. The Rayo Server will use these rules to dispatch the XMPP messages to the client sessions that are connected to the server.</p>
<p>So if for example you have a client connected as "usera@localhost" you can add a rule .*=usera@localhost that will forward every XMPP message to that client session.</p></td>
    </tr>
</table>

## Clustered Setup

On a clustered setup you will have several rayo nodes, one or more rayo gateways and an XMPP server like ejabberd or jabber.org that will act as a proxy. Before trying to configure a Rayo Cluster you should probably have read the [[Clustering]] document first. 

### Rayo Node

On each Rayo Node you need to pay attention to these files:

<table>
    <tr>
        <th>Filename</th>
        <th>Location</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>xmpp.xml</td>
        <td>WEB-INF</td>
        <td><p>First. **Defines Rayo init parameters** that will be used when communicating with the Gateway Servlet. The parameters and their values are as follows:</p>
<ul><li>**gateway-domain**: The domain name of the Gateway server. This domain will be used in the 'to' attribute XMPP messages sent to the gateway.</li>
<li>**local-domain**: The Rayo Node domain name. This domain name will be used in the 'from' attribute of the XMPP messages sent to the gateway.</li>
<li>**platform**: This is a categorization attribute for the different Rayo Nodes. Rayo clients can subscribe themselves to the different available platforms. The Rayo Gateway will load balance messages across platforms.</li>

<p>Second. **Defines XMPP Server domains**. Each of the "xmpp:servdomain" entries defines domains and IP addresses that clients can use to send XMPP commands to this Rayo Server. Any messages coming from domains that are not in that list will be ignored by the Rayo Server.</p></td>
    </tr>
    <tr>
        <td>rayo-xmpp.xml</td>
        <td>WEB-INF</td>
        <td>Defines different Spring Framework hooks. Commonly you should not need to touch this file.</td>
    </tr>
    <tr>
        <td>rayo-routing.properties</td>
        <td>WEB-INF/classes</td>
        <td><p>Defines routing rules for XMPP messages as specified in the Rayo Single Server section. In a clustered scenario you will only have a single rule routing every message to one of the gateways.</p>
<p>Example: .*=rayo-gateway1-internal.voxeolabs.net</p></td>
    </tr>
</table>

### Rayo Gateway

The Rayo Gateway is a proxy between the Rayo Nodes and the XMPP Server. Following are the relevant configuration files:

<table>
    <tr>
        <th>Filename</th>
        <th>Location</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>xmpp.xml</td>
        <td>WEB-INF</td>
        <td><p>**Defines XMPP Server domains**. Each of the "xmpp:servdomain" entries defines domains and IP addresses that both Jabber servers and Rayo Nodes can use to send XMPP commands to this Rayo Server. Any messages coming from domains that are not in that list will be ignored by the Rayo Server. So it is important that both Gateway internal and external domains are included on this list.</p></td>
    </tr>
    <tr>
        <td>gateway-xmpp.xml</td>
        <td>WEB-INF</td>
        <td><p>Defines different Spring Framework hooks. It has two variables that need to be configured:</p>
<ul>
    <li>**internalDomains**: Defines the Gateway internal domains. Rayo Nodes will only be able to send XMPP messages to the domains on this list. The first internal domain name will be used as 'to' argument when delivering messages to the Rayo Nodes.</li>
    <li>**externalDomains**: Defines the Gateway external domains. Jabber clients will only be able to send XMPP messages to the domains on this list. The first external domain will be used as 'to' argument when delivering messages to the jabber servers.</li>
</ul>
</td>
    </tr>
    <tr>
        <td>rayo-routing.properties</td>
        <td>WEB-INF/classes</td>
        <td><p>Defines routing rules for XMPP messages. Routing rules are defined in Regexp (Java) format. The Rayo Gateway will use these rules to dispatch the XMPP messages to the client Jabber sessions that are connected to the server.</p>
<p>So if for example you have a client connected as "mpermar@go.rayo.org" you can add a rule .*456754567.*=mpermar@go.rayo.org that will forward every XMPP message coming from an address with the code 456754567 (which could be an app code) to the Jabber session associated with mpermar@go.rayo.org</p></td>
    </tr>
</table>


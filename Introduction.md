Introduction
=====
Rayo is a message-oriented XML protocol for controlling phone calls, audio mixers and a variety of advanced media resources such as speech recognizers, speech synthesizers and audio recorders. These capabilities can be combined to create a wide variety of applications such as menu-based phone systems, in-game conferencing and anonymous dating services.

So why another protocol? While call and media control protocols are nothing new, existing options are either way too low level and difficult to use (e.g. SIP, MRCP, MGCP, etc.) or far too restrictive for highly interactive applications (e.g. VoiceXML, TwiML). Rayo bridges the gap by providing a unified call+media control protocol that’s both simple to use yet flexible enough to adapt to a wide array of network scenarios.

Key Features
------------

* **Call Control:** Incoming calls are &quot;offered&quot; to clients at which point they can be answered, rejected, redirected to another destination, etc. Every attempt is made to be shield the  Rayo client from the low level telephony protocol (e.g. SIP, Jingle, PSTN, etc.)
* **Audio File Playback:** A compatible Rayo server will fetch a file from a a specified URL and play the containing audio to the caller.
* **Speech Synthesis / TTS:** In cases where dynamic data must be spoken, a Speech Synthesis engine many be used to play computer generated speech to the caller.
* **DTMF / Touch-tone Events:** Rayo surfaces real-time event when the caller presses keys on their touch-tone keypad.
* **Speech Recognition:** Enables the phone application to take spoken queues allowing for sophisticated voice-driven menus and directory services.
* **Call Recording:** Can be used to capture the caller’s voice (e.g. Voicemail) or both sides of the call for auditing and compliance purposes.
* **Mixing:** Typically referred to as an audio “conference”; calls can be joined together so that the participants can hear each other in real-time.

Clients and Servers
===================
Rayo is a client/server protocol. The server interfaces with low level telephony components while the client controls calls by sending XML messages to the server. The communication between client and server is bidirectional with the client sending commands to the server and the server sending events to the client.

![Server to Client](http://rayo.org/images/spec/server2client.png)

Server informing client of a new incoming call (Offer Event)

![Server to Client](http://rayo.org/images/spec/client2server.png)

Client telling server to answer the call (Answer Command)

For a complete list of Rayo message types check out the chapter titled “[[Rayo Specification]]”.

As previously mentioned, Rayo is a message-oriented XML protocol. In other words, commands and events are communicated between the client and server using XML documents. This basic design allows Rayo messages to be delivered using virtually any wire protocol. That said, few transports offer such an advanced level of message routing, security and domain federation as the Extensible Messaging and Presence Protocol (XMPP). 

The following chapter introduces basic XMPP concepts and describes best practices for tunnelling Rayo over XMPP.

Rayo over XMPP
===============
XMPP provides a secure channel for routing small XML messages between networks in close to real-time.  The key points here are **routing** and **federation**. 

![Rayo over XMPP](http://rayo.org/images/spec/xmppfederation.png)

This diagram shows a call (‘7bace1’) being controlled by an XMPP client logged in as app1@acme.com. Don’t worry about the details here, the concept is that app1@acme.com does not need to explicitly trust the rayo.net domain. Nor does it need to establish a direct connection to rayo.net. Instead, the client domain (i.e. acme.com) creates a trust boundary on behalf of the client. Messages flow quickly and efficiently between these trust boundaries via persistent TCP sockets.

For a great introduction to XMPP, I highly recommend Chapter 2 of “XMPP: The Definitive Guide” (http://oreilly.com/catalog/9780596521264). The author, Peter Saint-Andre, is the executive director of the XMPP Software Foundation and very passionate about XMPP and related technologies; and a fantastic writer to boot.

Presence and Load Balancing
===========================
Presence is the ability for one XMPP user to know the availability of another in real-time. Presence comes in handy for person to person communication. Think of a typical instant messaging network like Yahoo! or Skype. We rely on presence to know if our contacts are available; and if not, some indication of when they’ll return (“Offline”, “Busy”, “BRB”, “Away”, etc.). Without presence, IM would be very chaotic.

What if we could apply presence to inter-system communication? Using presence for non-human communication is not only possible but encouraged by the XMPP community. Even though XMPP was initially designed for person to person communication, there are a growing number of protocols that leverage presence for smart message routing.

Rayo uses presence information to automatically distribute calls between clients as they become online. As new clients come online, their presence information flows to the Rayo domain and they are automatically put into routing. 

To demonstrate further, let’s use a fictitious cloud telephony service named Rayo.net. Presumably, Rayo.net has a web portal where developers can signup, buy phone numbers and map those phone numbers to an application.

First, the developer creates a new application by providing a name and are code.

![Provisioning Step 1](http://rayo.org/images/spec/wizard1.png)

Next, the developer binds an XMPP address with the application.

![Provisioning Step 1](http://rayo.org/images/spec/wizard2.png)

When selecting “Finish”, the Rayo.net domain will initiate a presence subscription (http://xmpp.org/rfcs/rfc3921.html#sub) with the specified JID; in this case partycalls@acme.com.

```xml
&lt;presence from=&quot;rayo.net&quot; to=&quot;partycalls@acme.com&quot; type=&quot;subscribe&quot; /&gt;
```

If partycalls@acme.com is online it will receive the subscription request and complete the subscription by replying with &quot;subscribed&quot;.

```xml
&lt;presence from=&quot;partycalls@acme.com/1&quot; to=&quot;rayo.net&quot; type=&quot;subscribed&quot; /&gt;
```

At this point the presence subscription is complete and the Rayo.net domain will be notified whenever a client for the “Party Line” application comes online and will distribute incoming call offers evenly across all available resources.

Calls
=====
The Rayo protocol primarily deals with calls. Inbound calls originate from the PSTN or via SIP and are offered to Rayo clients via XMPP using a Jabber Identifier (JID). Each call is in turn represented by it&#39;s own unique JID allowing a two way conversation between the Rayo client and the server that&#39;s handling the call signaling and media.

JID Format
----------

The JID follows a specific format.  In XMPP the JID is constructed as
```
  &lt;node&gt;@&lt;domain&gt;/&lt;resource&gt;
```

For Rayo, the `&lt;node&gt;` portion of the JID always represents the call ID.  The `&lt;resource&gt;`, when present, represents the affected command ID.

Incoming Calls
--------------

```xml
  &lt;!-- Message comes from the Call&#39;s JID --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;offer xmlns=&#39;urn:xmpp:rayo:1&#39;
        to=&#39;tel:+18003211212&#39;
        from=&#39;tel:+13058881212&#39;&gt;
      &lt;!-- Signaling (e.g. SIP) Headers --&gt;
      &lt;header name=&#39;Via&#39; value=&#39;192.168.0.1&#39; /&gt;
      &lt;header name=&#39;Contact&#39; value=&#39;192.168.0.1&#39; /&gt;
    &lt;/offer&gt;
  &lt;/presence&gt;
```

The Rayo client can now control the call by using one of the following commands.

```xml
  &lt;!-- Accept (e.g. SIP 180/Ringing). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;accept xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-skill&quot; value=&quot;agent&quot; /&gt;
      &lt;header name=&quot;x-customer-id&quot; value=&quot;8877&quot; /&gt;
    &lt;/accept&gt;
  &lt;/iq&gt;

  &lt;!-- Answer (e.g. SIP 200/OK). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;answer xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-skill&quot; value=&quot;agent&quot; /&gt;
      &lt;header name=&quot;x-customer-id&quot; value=&quot;8877&quot; /&gt;
    &lt;/answer&gt;
  &lt;/iq&gt;

  &lt;!-- Redirect (e.g. SIP 302/Redirect). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;redirect to=&#39;tel:+14152226789&#39; xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-skill&quot; value=&quot;agent&quot; /&gt;
      &lt;header name=&quot;x-customer-id&quot; value=&quot;8877&quot; /&gt;
    &lt;/redirect&gt;
  &lt;/iq&gt;
```

A call can also be rejected. Rejections can include an optional rejection reason. Rejection reasons are one of
`&lt;busy/&gt;`, `&lt;decline/&gt;` or `&lt;error/&gt;`. If not specified, `&lt;decline/&gt;` is used as the default reason.

```xml
  &lt;!-- Decline  (.g. SIP 603/Decline). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;reject xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;
      &lt;decline /&gt;
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-reason-internal&quot; value=&quot;bad-skill&quot; /&gt;
    &lt;/reject&gt;
  &lt;/iq&gt;

  &lt;!-- Busy  (.g. SIP 486/Busy). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;reject xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;
      &lt;busy /&gt;
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-busy-detail&quot; value=&quot;out of licenses&quot; /&gt;
    &lt;/reject&gt;
  &lt;/iq&gt;

  &lt;!-- Error  (.g. SIP 500/Internal Server Error). Only applies to incoming calls. --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;reject xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;
      &lt;error /&gt;
      &lt;!-- Sample Headers (optional) --&gt;
      &lt;header name=&quot;x-error-detail&quot; value=&quot;soem descriptive error message&quot; /&gt;
    &lt;/reject&gt;
  &lt;/iq&gt;
```
  
Outbound Calls
--------------
Rayo clients can initiate outbound calls using the `&lt;dial /&gt;` command.

```xml
  &lt;!-- Handled by the domain controller which picks a random Rayo Server --&gt;
  &lt;iq type=&#39;set&#39; to=&#39;call.rayo.net&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
     &lt;dial to=&#39;tel:+13055195825&#39; from=&#39;tel:+14152226789&#39; xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;
        &lt;header name=&quot;x-skill&quot; value=&quot;agent&quot; /&gt;
        &lt;header name=&quot;x-customer-id&quot; value=&quot;8877&quot; /&gt;
     &lt;/dial&gt;
  &lt;/iq&gt;
  
  &lt;iq type=&#39;result&#39; to=&#39;16577@app.rayo.net/1&#39; from=&#39;call.rayo.net&#39;&gt;
     &lt;!-- The Call&#39;s ID --&gt;
     &lt;ref id=&#39;9f00061&#39; /&gt;
  &lt;/iq&gt;
```

The client will then begin to receive progress events as the call makes it&#39;s way through the network.

```xml
  &lt;!-- Far end has accepted the call and is ringing (e.g. 180/Ringing) --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;ringing xmlns=&#39;urn:xmpp:rayo:1&#39; /&gt;
  &lt;/presence&gt;
  
  &lt;!-- The outgoing call has been answered (e.g. 200/OK) --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;answered xmlns=&#39;urn:xmpp:rayo:1&#39; /&gt;
  &lt;/presence&gt;
```

If for some reason the call is not accepted by the far end, the Rayo client will receive an `&lt;end/&gt;` event indicating the reason for the failure. 

```xml
  &lt;!-- Dial destination did not answer within the timeout period --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;end xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;timeout /&gt;
    &lt;/end&gt;
  &lt;/presence&gt;
  
  &lt;!-- Dial destination is busy and annot answer the call --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;end xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;busy /&gt;
    &lt;/end&gt;
  &lt;/presence&gt;

  &lt;!-- Dial destination rejected the call --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;end xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;reject /&gt;
    &lt;/end&gt;
  &lt;/presence&gt;

  &lt;!-- Rayo encountered a system error while dialing --&gt;
  &lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
    &lt;end xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
      &lt;error&gt;Lucy, you got some &#39;splainin to do&lt;/error&gt;
    &lt;/end&gt;
  &lt;/presence&gt;
```

Note: A Rayo `&lt;end/&gt;` indicates that the call has been disconnected and that no more events are possible for this call. Therefore, the `&lt;end/&gt;` event is a perfect point for clients to clean up resources related to the controlling of the call.

Handling caller hangup
----------------------
If the caller hangs up the call Rayo will produce an `&lt;end/&gt;` event with a `&lt;hangup/&gt;` reason like so:

```xml
&lt;presence to=&#39;16577@app.rayo.net/1&#39; from=&#39;9f00061@call.rayo.net/1&#39;&gt;
  &lt;end xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
    &lt;hangup/&gt;
  &lt;/end&gt;
&lt;/presence&gt;
```

Note: A Rayo `&lt;end/&gt;` indicates that the call has been disconnected and that no more events are possible for this call. Therefore, the `&lt;end/&gt;` event is a perfect point for clients to clean up resources related to the controlling of the call.

Forcing a call to end
---------------------
Rayo client can force a call to end by sending a `&lt;hangup/&gt;` command to the call&#39;s JID.

```xml
&lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
  &lt;hangup xmlns=&#39;urn:xmpp:rayo:1&#39;&gt;    
    &lt;!-- Sample Headers (optional) --&gt;
    &lt;header name=&quot;x-reason-internal&quot; value=&quot;bad-skill&quot; /&gt;
  &lt;/hangup&gt;
&lt;/iq&gt;
```

NOTE: The client will still receive an `&lt;end/&gt;` event indicating that that call has been disconnected and that no further events or commands are possible.


Components
==========
Components extend the Rayo protocol by providing additional media and call control functionality.

Components are started by sending a specialized command to the Rayo server. This example shows the use of the `&lt;say xmlns=&#39;urn:xmpp:tropo:say:1&#39;/&gt;` component. Don&#39;t worry about the specifics of the `&lt;say/&gt;` element for now. We&#39;ll discuss each component in detail in the folowing chapters. The key point here is that a component request is being sent to the call&#39;s JID.

NOTE: You can easily spot a component request because the namespace will be in the format urn:xmpp:rayo:COMPONENT_NAME:1

```xml
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/1&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;say xmlns=&#39;urn:xmpp:tropo:say:1&#39; 
      voice=&#39;allison&#39;&gt;
      &lt;audio url=&#39;http://acme.com/greeting.mp3&#39;&gt;
          Thanks for calling ACME company
      &lt;/audio&gt;
      &lt;audio url=&#39;http://acme.com/package-shipped.mp3&#39;&gt;
          Your package was shipped on
      &lt;/audio&gt;
      &lt;say-as interpret-as=&#39;date&#39;&gt;12/01/2011&lt;/say-as&gt;
    &lt;/say&gt;
  &lt;/iq&gt;
```

The Rayo server will validate the component request and attach a new instance of the component to the call. In a happy day scenario the client will immediately receive an IQ result containing the newly created component&#39;s ID. The component&#39;s ID is combined with the call&#39;s JID to control the component (e.g. pause, resume, stop, etc.) and to corelate events coming from the component as well.

A component&#39;s JID is calculated by combining the call&#39;s JID with the newly created component&#39;s ID like so: `&lt;call-id&gt;@&lt;rayo-domain&gt;/&lt;component-id&gt;`

```xml
  &lt;!-- Server responds a unique ID --&gt;
  &lt;iq type=&#39;result&#39; to=&#39;16577@app.rayo.net/1&#39; to=&#39;9f00061@call.rayo.net/1&#39;&gt;
     &lt;ref id=&#39;fgh4590&#39; xmlns=&#39;urn:xmpp:rayo:1&#39; /&gt;
  &lt;/iq&gt;
```

NOTE: Remember that Rayo executes components asynchronously and in many cases more than one component can run at the same time. For example, you can have the `&lt;record xmlns=&#39;&#39; /&gt;` component running throught the entire while you interact with the user using the &quot;say&quot; and &quot;ask&quot; components resulting in the entire call being recorded.

Component Commands
-------------------
Components are controlled by sending command messages to their unique JID. The only command required by all components is the `&lt;stop/&gt;` command.

```xml
  &lt;iq type=&#39;set&#39; to=&#39;9f00061@call.rayo.net/fgh4590&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
    &lt;stop xmlns=&#39;urn:xmpp:rayo:1&#39; /&gt;
  &lt;/iq&gt;
```

As you&#39;ll see in the following chapters, component developers can get very creative with the command they support allowing for some really interesting capabilities. For example, the ability to pause and resum audio playback as well as muting and unmuting the caller&#39;s microphone while in a conference. 

Component Events
-----------------
Events are specialized lifecycle messages that flow from a component instance to the Rayo client that&#39;s controlling the call. As you&#39;ll see in the following chapters, component events are very powerful and can provide great insight into a running application. 

The only event required by all components is the `&lt;complete xmlns=&#39;urn:xmpp:rayo:ext:complete:1&#39; /&gt;`. This is an example complete event produced by the `&lt;say urn:xmpp:tropo:say:1/&gt;` component when audio playback has completed succesfully.

```xml
  &lt;presence to=&#39;9f00061@call.rayo.net/fgh4590&#39; from=&#39;16577@app.rayo.net/1&#39;&gt;
   &lt;complete xmlns=&#39;urn:xmpp:rayo:ext:1&#39;&gt;
     &lt;success xmlns=&#39;urn:xmpp:tropo:say:complete:1&#39; /&gt;
   &lt;/complete&gt;
  &lt;/presence&gt;
```



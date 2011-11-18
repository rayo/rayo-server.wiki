Introduction
=====
Rayo is a message-oriented XML protocol for controlling phone calls, audio mixers and a variety of advanced media resources such as speech recognizers, speech synthesizers and audio recorders. These capabilities can be combined to create a wide variety of applications such as menu-based phone systems, in-game conferencing and anonymous dating services.

So why another protocol? While call and media control protocols are nothing new, existing options are either way too low level and difficult to use (e.g. SIP, MRCP, MGCP, etc.) or far too restrictive for highly interactive applications (e.g. VoiceXML, TwiML). Rayo bridges the gap by providing a unified call+media control protocol that’s both simple to use yet flexible enough to adapt to a wide array of network scenarios.

Key Features
------------

* **Call Control:** Incoming calls are "offered" to clients at which point they can be answered, rejected, redirected to another destination, etc. Every attempt is made to shield the  Rayo client from the low level telephony protocol (e.g. SIP, Jingle, PSTN, etc.)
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
&amp;amp;lt;presence from=&amp;amp;quot;rayo.net&amp;amp;quot; to=&amp;amp;quot;partycalls@acme.com&amp;amp;quot; type=&amp;amp;quot;subscribe&amp;amp;quot; /&amp;amp;gt;
```

If partycalls@acme.com is online it will receive the subscription request and complete the subscription by replying with &amp;amp;quot;subscribed&amp;amp;quot;.

```xml
&amp;amp;lt;presence from=&amp;amp;quot;partycalls@acme.com/1&amp;amp;quot; to=&amp;amp;quot;rayo.net&amp;amp;quot; type=&amp;amp;quot;subscribed&amp;amp;quot; /&amp;amp;gt;
```

At this point the presence subscription is complete and the Rayo.net domain will be notified whenever a client for the “Party Line” application comes online and will distribute incoming call offers evenly across all available resources.

Calls
=====
The Rayo protocol primarily deals with calls. Inbound calls originate from the PSTN or via SIP and are offered to Rayo clients via XMPP using a Jabber Identifier (JID). Each call is in turn represented by it&amp;amp;#39;s own unique JID allowing a two way conversation between the Rayo client and the server that&amp;amp;#39;s handling the call signaling and media.

JID Format
----------

The JID follows a specific format.  In XMPP the JID is constructed as
```
  &amp;amp;lt;node&amp;amp;gt;@&amp;amp;lt;domain&amp;amp;gt;/&amp;amp;lt;resource&amp;amp;gt;
```

For Rayo, the `&amp;amp;lt;node&amp;amp;gt;` portion of the JID always represents the call ID.  The `&amp;amp;lt;resource&amp;amp;gt;`, when present, represents the affected command ID.

Incoming Calls
--------------

```xml
  &amp;amp;lt;!-- Message comes from the Call&amp;amp;#39;s JID --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;offer xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;
        to=&amp;amp;#39;tel:+18003211212&amp;amp;#39;
        from=&amp;amp;#39;tel:+13058881212&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;!-- Signaling (e.g. SIP) Headers --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;#39;Via&amp;amp;#39; value=&amp;amp;#39;192.168.0.1&amp;amp;#39; /&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;#39;Contact&amp;amp;#39; value=&amp;amp;#39;192.168.0.1&amp;amp;#39; /&amp;amp;gt;
    &amp;amp;lt;/offer&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
```

The Rayo client can now control the call by using one of the following commands.

```xml
  &amp;amp;lt;!-- Accept (e.g. SIP 180/Ringing). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;accept xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-skill&amp;amp;quot; value=&amp;amp;quot;agent&amp;amp;quot; /&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-customer-id&amp;amp;quot; value=&amp;amp;quot;8877&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/accept&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;

  &amp;amp;lt;!-- Answer (e.g. SIP 200/OK). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;answer xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-skill&amp;amp;quot; value=&amp;amp;quot;agent&amp;amp;quot; /&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-customer-id&amp;amp;quot; value=&amp;amp;quot;8877&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/answer&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;

  &amp;amp;lt;!-- Redirect (e.g. SIP 302/Redirect). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;redirect to=&amp;amp;#39;tel:+14152226789&amp;amp;#39; xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-skill&amp;amp;quot; value=&amp;amp;quot;agent&amp;amp;quot; /&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-customer-id&amp;amp;quot; value=&amp;amp;quot;8877&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/redirect&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```

A call can also be rejected. Rejections can include an optional rejection reason. Rejection reasons are one of
`&amp;amp;lt;busy/&amp;amp;gt;`, `&amp;amp;lt;decline/&amp;amp;gt;` or `&amp;amp;lt;error/&amp;amp;gt;`. If not specified, `&amp;amp;lt;decline/&amp;amp;gt;` is used as the default reason.

```xml
  &amp;amp;lt;!-- Decline  (.g. SIP 603/Decline). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;reject xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;decline /&amp;amp;gt;
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-reason-internal&amp;amp;quot; value=&amp;amp;quot;bad-skill&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/reject&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;

  &amp;amp;lt;!-- Busy  (.g. SIP 486/Busy). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;reject xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;busy /&amp;amp;gt;
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-busy-detail&amp;amp;quot; value=&amp;amp;quot;out of licenses&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/reject&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;

  &amp;amp;lt;!-- Error  (.g. SIP 500/Internal Server Error). Only applies to incoming calls. --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;reject xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;error /&amp;amp;gt;
      &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
      &amp;amp;lt;header name=&amp;amp;quot;x-error-detail&amp;amp;quot; value=&amp;amp;quot;soem descriptive error message&amp;amp;quot; /&amp;amp;gt;
    &amp;amp;lt;/reject&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```
  
Outbound Calls
--------------
Rayo clients can initiate outbound calls using the `&amp;amp;lt;dial /&amp;amp;gt;` command.

```xml
  &amp;amp;lt;!-- Handled by the domain controller which picks a random Rayo Server --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;call.rayo.net&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
     &amp;amp;lt;dial to=&amp;amp;#39;tel:+13055195825&amp;amp;#39; from=&amp;amp;#39;tel:+14152226789&amp;amp;#39; xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;
        &amp;amp;lt;header name=&amp;amp;quot;x-skill&amp;amp;quot; value=&amp;amp;quot;agent&amp;amp;quot; /&amp;amp;gt;
        &amp;amp;lt;header name=&amp;amp;quot;x-customer-id&amp;amp;quot; value=&amp;amp;quot;8877&amp;amp;quot; /&amp;amp;gt;
     &amp;amp;lt;/dial&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
  
  &amp;amp;lt;iq type=&amp;amp;#39;result&amp;amp;#39; to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;call.rayo.net&amp;amp;#39;&amp;amp;gt;
     &amp;amp;lt;!-- The Call&amp;amp;#39;s ID --&amp;amp;gt;
     &amp;amp;lt;ref id=&amp;amp;#39;9f00061&amp;amp;#39; /&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```

The client will then begin to receive progress events as the call makes it&amp;amp;#39;s way through the network.

```xml
  &amp;amp;lt;!-- Far end has accepted the call and is ringing (e.g. 180/Ringing) --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;ringing xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39; /&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
  
  &amp;amp;lt;!-- The outgoing call has been answered (e.g. 200/OK) --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;answered xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39; /&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
```

If for some reason the call is not accepted by the far end, the Rayo client will receive an `&amp;amp;lt;end/&amp;amp;gt;` event indicating the reason for the failure. 

```xml
  &amp;amp;lt;!-- Dial destination did not answer within the timeout period --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;end xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;timeout /&amp;amp;gt;
    &amp;amp;lt;/end&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
  
  &amp;amp;lt;!-- Dial destination is busy and annot answer the call --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;end xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;busy /&amp;amp;gt;
    &amp;amp;lt;/end&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;

  &amp;amp;lt;!-- Dial destination rejected the call --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;end xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;reject /&amp;amp;gt;
    &amp;amp;lt;/end&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;

  &amp;amp;lt;!-- Rayo encountered a system error while dialing --&amp;amp;gt;
  &amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;end xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
      &amp;amp;lt;error&amp;amp;gt;Lucy, you got some &amp;amp;#39;splainin to do&amp;amp;lt;/error&amp;amp;gt;
    &amp;amp;lt;/end&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
```

Note: A Rayo `&amp;amp;lt;end/&amp;amp;gt;` indicates that the call has been disconnected and that no more events are possible for this call. Therefore, the `&amp;amp;lt;end/&amp;amp;gt;` event is a perfect point for clients to clean up resources related to the controlling of the call.

Handling caller hangup
----------------------
If the caller hangs up the call Rayo will produce an `&amp;amp;lt;end/&amp;amp;gt;` event with a `&amp;amp;lt;hangup/&amp;amp;gt;` reason like so:

```xml
&amp;amp;lt;presence to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
  &amp;amp;lt;end xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
    &amp;amp;lt;hangup/&amp;amp;gt;
  &amp;amp;lt;/end&amp;amp;gt;
&amp;amp;lt;/presence&amp;amp;gt;
```

Note: A Rayo `&amp;amp;lt;end/&amp;amp;gt;` indicates that the call has been disconnected and that no more events are possible for this call. Therefore, the `&amp;amp;lt;end/&amp;amp;gt;` event is a perfect point for clients to clean up resources related to the controlling of the call.

Forcing a call to end
---------------------
Rayo client can force a call to end by sending a `&amp;amp;lt;hangup/&amp;amp;gt;` command to the call&amp;amp;#39;s JID.

```xml
&amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
  &amp;amp;lt;hangup xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39;&amp;amp;gt;    
    &amp;amp;lt;!-- Sample Headers (optional) --&amp;amp;gt;
    &amp;amp;lt;header name=&amp;amp;quot;x-reason-internal&amp;amp;quot; value=&amp;amp;quot;bad-skill&amp;amp;quot; /&amp;amp;gt;
  &amp;amp;lt;/hangup&amp;amp;gt;
&amp;amp;lt;/iq&amp;amp;gt;
```

NOTE: The client will still receive an `&amp;amp;lt;end/&amp;amp;gt;` event indicating that that call has been disconnected and that no further events or commands are possible.


Components
==========
Components extend the Rayo protocol by providing additional media and call control functionality.

Components are started by sending a specialized command to the Rayo server. This example shows the use of the `&amp;amp;lt;say xmlns=&amp;amp;#39;urn:xmpp:tropo:say:1&amp;amp;#39;/&amp;amp;gt;` component. Don&amp;amp;#39;t worry about the specifics of the `&amp;amp;lt;say/&amp;amp;gt;` element for now. We&amp;amp;#39;ll discuss each component in detail in the folowing chapters. The key point here is that a component request is being sent to the call&amp;amp;#39;s JID.

NOTE: You can easily spot a component request because the namespace will be in the format urn:xmpp:rayo:COMPONENT_NAME:1

```xml
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;say xmlns=&amp;amp;#39;urn:xmpp:tropo:say:1&amp;amp;#39; 
      voice=&amp;amp;#39;allison&amp;amp;#39;&amp;amp;gt;
      &amp;amp;lt;audio url=&amp;amp;#39;http://acme.com/greeting.mp3&amp;amp;#39;&amp;amp;gt;
          Thanks for calling ACME company
      &amp;amp;lt;/audio&amp;amp;gt;
      &amp;amp;lt;audio url=&amp;amp;#39;http://acme.com/package-shipped.mp3&amp;amp;#39;&amp;amp;gt;
          Your package was shipped on
      &amp;amp;lt;/audio&amp;amp;gt;
      &amp;amp;lt;say-as interpret-as=&amp;amp;#39;date&amp;amp;#39;&amp;amp;gt;12/01/2011&amp;amp;lt;/say-as&amp;amp;gt;
    &amp;amp;lt;/say&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```

The Rayo server will validate the component request and attach a new instance of the component to the call. In a happy day scenario the client will immediately receive an IQ result containing the newly created component&amp;amp;#39;s ID. The component&amp;amp;#39;s ID is combined with the call&amp;amp;#39;s JID to control the component (e.g. pause, resume, stop, etc.) and to corelate events coming from the component as well.

A component&amp;amp;#39;s JID is calculated by combining the call&amp;amp;#39;s JID with the newly created component&amp;amp;#39;s ID like so: `&amp;amp;lt;call-id&amp;amp;gt;@&amp;amp;lt;rayo-domain&amp;amp;gt;/&amp;amp;lt;component-id&amp;amp;gt;`

```xml
  &amp;amp;lt;!-- Server responds a unique ID --&amp;amp;gt;
  &amp;amp;lt;iq type=&amp;amp;#39;result&amp;amp;#39; to=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/1&amp;amp;#39;&amp;amp;gt;
     &amp;amp;lt;ref id=&amp;amp;#39;fgh4590&amp;amp;#39; xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39; /&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```

NOTE: Remember that Rayo executes components asynchronously and in many cases more than one component can run at the same time. For example, you can have the `&amp;amp;lt;record xmlns=&amp;amp;#39;&amp;amp;#39; /&amp;amp;gt;` component running throught the entire while you interact with the user using the &amp;amp;quot;say&amp;amp;quot; and &amp;amp;quot;ask&amp;amp;quot; components resulting in the entire call being recorded.

Component Commands
-------------------
Components are controlled by sending command messages to their unique JID. The only command required by all components is the `&amp;amp;lt;stop/&amp;amp;gt;` command.

```xml
  &amp;amp;lt;iq type=&amp;amp;#39;set&amp;amp;#39; to=&amp;amp;#39;9f00061@call.rayo.net/fgh4590&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
    &amp;amp;lt;stop xmlns=&amp;amp;#39;urn:xmpp:rayo:1&amp;amp;#39; /&amp;amp;gt;
  &amp;amp;lt;/iq&amp;amp;gt;
```

As you&amp;amp;#39;ll see in the following chapters, component developers can get very creative with the command they support allowing for some really interesting capabilities. For example, the ability to pause and resum audio playback as well as muting and unmuting the caller&amp;amp;#39;s microphone while in a conference. 

Component Events
-----------------
Events are specialized lifecycle messages that flow from a component instance to the Rayo client that&amp;amp;#39;s controlling the call. As you&amp;amp;#39;ll see in the following chapters, component events are very powerful and can provide great insight into a running application. 

The only event required by all components is the `&amp;amp;lt;complete xmlns=&amp;amp;#39;urn:xmpp:rayo:ext:complete:1&amp;amp;#39; /&amp;amp;gt;`. This is an example complete event produced by the `&amp;amp;lt;say urn:xmpp:tropo:say:1/&amp;amp;gt;` component when audio playback has completed succesfully.

```xml
  &amp;amp;lt;presence to=&amp;amp;#39;9f00061@call.rayo.net/fgh4590&amp;amp;#39; from=&amp;amp;#39;16577@app.rayo.net/1&amp;amp;#39;&amp;amp;gt;
   &amp;amp;lt;complete xmlns=&amp;amp;#39;urn:xmpp:rayo:ext:1&amp;amp;#39;&amp;amp;gt;
     &amp;amp;lt;success xmlns=&amp;amp;#39;urn:xmpp:tropo:say:complete:1&amp;amp;#39; /&amp;amp;gt;
   &amp;amp;lt;/complete&amp;amp;gt;
  &amp;amp;lt;/presence&amp;amp;gt;
```



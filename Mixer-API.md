Mixers are used to connect multiple calls without explicitly using ```<join/>``` to link them together:

![Mixers vs Manual Join](http://rayo.org/images/spec/mixers-compare.png)

To join an active call to a mixer use the 'mixer-name' attribute of the ```<join/>``` command:

```xml
<iq type='set' to='ab0mr6@calls.rayo.org' from='16577@app.rayo.net'>
   <join mixer-name='1234' direction='duplex' mode='direct' />
</iq>
```

The 'direction' attribute determines whether the caller can hear ('recv'), speak to ('send') or both hear and speak to ('duplex') other participants.

#Components

Just like calls, a mixer can host media components as well. Actually, all of the standard media components work with mixers! 

**Playing audio to all participants**

```xml
<iq type='set' to='1234@mixer.rayo.net' from='16577@app.rayo.net'>
  <output xmlns='urn:xmpp:rayo:output:1' >
    You have 10 minutes left in the conference.
  </output>
</iq>
```

**Recording the mixed audio**

```xml
<iq type='set' to='1234@mixer.rayo.net' from='16577@app.rayo.net'>
  <record xmlns='urn:xmpp:rayo:record:1'/> 
</iq>
```

#Mixer Events

A Rayo Client can subscribe to a Mixer's events by sending directed presence to the mixer's JID:

```xml
<presence to='1234@mixer.rayo.org' />
```

A presence of 'unavailable' stops the flow of events to that client:

```xml
<presence to='1234@mixer.rayo.org' type='unavailable' />
```

**Participant Notifications**

Indicates that a participant has joined the mixer

```xml
<presence to='16577@app.rayo.net' from='1234@mixer.rayo.org'>
  <joined call-id='abh7091' />
</presence>
```

Indicates that a participant has unjoined the mixer

```xml
<presence to='16577@app.rayo.net' from='1234@mixer.rayo.org'>
  <unjoined call-id='abh7091' />
</presence>
```

**Active Speaker Notifications**

Fires when a participant starts speaking

```xml
<presence to='16577@app.rayo.net' from='1234@mixer.rayo.org'>
  <started-speaking call-id='abh7091' />
</presence >
```

Fires when a participant stops speaking

```xml
<presence to='16577@app.rayo.net' from='1234@mixer.rayo.org'>
  <stopped-speaking call-id='abh7091' />
</presence>
```

#Chat with Martin

```
Martín Pérez 11:06 AM how do I create a mixer?

Jose de Castro 11:06 AM you don't. that's the beauty. you just join a call to a mixer by name
11:06 AM it will "exist" on demand

Martín Pérez 11:07 AM right I remember the discussion

Jose de Castro 11:07 AM
<iq to='abc123@calls.rayo.org'>
  <join mixer-name='1234' direction='duplex' />
</iq>

Martín Pérez 11:07 AM ok got it

Jose de Castro 11:07 AM for most applications, this will be enough
11:08 AM they can join calls to a mixer and now the calls can near eachother
11:08 AM when they're done, you simply unjoin them 11:08 AM 
so that's mixer api phase 1

---------------------------

11:08 AM phase 2 
11:09 AM rayo clients should be able to send command to a mixer's jid
11:09 AM <input>, <output>, etc
11:09 AM these components operate on the MIXED DOWN audio
11:09 AM and outputs to all participants
11:10 AM so i can send an <output> to 1234@mixers.rayo.org and everyone joined to that mixer will hear it
11:10 AM that's phase 2
11:10 AM

---------------------

11:10 AM phase 3
11:10 AM rayo clients should be able to subscribe to mixer events
11:10 AM this is done by sending a directed presence to the mixer's jid
11:11 AM <presence to='1234@mixers.rayo.org' />
11:11 AM this creates the subscription
11:12 AM now the client will begin to receive events for that mixer such as <joined call-id='abc123' /> or <speaking call-id='abc123' />
11:12 AM note that the event contain the call (i.e. participant) that triggered the event
```

#Components
- Make sure we suport DIRECT join for mixers
- Upgrading a DIRECT join to BARDIGED seems strange
- Join the same call again replaces the exiting join irrespective of strategy
- When sending a join command to a mixer
   - If joining a call then the gateway should invert the join and send the join command to the call instead of the mixer
   - If joining a mixer then the command should go to the mixer and the two mixers' audio should now be joined together (may not be supported in moho)
- Consider moving call control  stuff into a 'calls' namespace instead of root rayo namespace
- Consider adding ```<unjoin-all/>``` command to the mixer which will unjoin all call and other mixers from it

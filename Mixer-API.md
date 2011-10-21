Mixers are used to connect multiple calls without explicitly using ```<join/>``` to link them together:

![Mixers vs Manual Join](http://rayo.org/images/spec/mixers-compare.png)

To join an active call to a mixer use the 'mixer-name' attribute of the ```<join/>``` command:

```xml
<iq type='set' to='ab0mr6@calls.rayo.org' from='16577@app.rayo.net/1'>
   <join mixer-name='1234' direction='duplex' mode='direct' />
</iq>
```

The 'direction' attribute determines whether the caller can hear ('recv'), speak to ('send') or both hear and speak to ('duplex') other participants.

#Components

Just like calls, a mixer can host media components as well. Actually, all of the standard media components work with mixers! 

**Playing audio to all participants**

```xml
<iq type='set' to='1234@mixer.rayo.net/1' from='16577@app.rayo.net/1'>
  <output xmlns='urn:xmpp:rayo:output:1' >
    You have 10 minutes left in the conference.
  </output>
</iq>
```

**Recording the mixed audio**

```xml
<iq type='set' to='1234@mixer.rayo.net/1' from='16577@app.rayo.net/1'>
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
<presence to='16577@app.rayo.net/1' from='1234@mixer.rayo.org'>
  <joined call-id='abh7091' />
</presence>
```

Indicates that a participant has unjoined the mixer

```xml
<presence to='16577@app.rayo.net/1' from='1234@mixer.rayo.org'>
  <unjoined call-id='abh7091' />
</presence>
```

**Active Speaker Notifications**

Fires when a participant starts speaking

```xml
<presence to='16577@app.rayo.net/1' from='1234@mixer.rayo.org'>
  <started-speaking call-id='abh7091' />
</presence >
```

Fires when a participant stops speaking

```xml
<presence to='16577@app.rayo.net/1' from='1234@mixer.rayo.org'>
  <stopped-speaking call-id='abh7091' />
</presence>
```

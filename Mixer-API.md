Mixers are used to connect multiple calls without explicitly using ```<join/>``` to link them all together:

![Mixers vs Manual Join](http://rayo.org/images/spec/mixers-compare.png)

To join an active call to a mixer use the 'mixer-name' attribute of the ```<join/>``` command:

```xml
<join mixer-name='1234' direction='duplex' />
```

The 'direction' attribute determines whether the caller can hear ('recv'), speak to ('send') or both hear and speak to ('duplex') other participants.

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
<joined call-id='abh7091' />
```

Indicates that a participant has unjoined the mixer

```xml
<unjoined call-id='abh7091' />
```

**Active Speaker Notifications**

Fires when a participant starts speaking

```xml
<started-speaking call-id='abh7091' />
```

Fires when a participant stops speaking

```xml
<stopped-speaking call-id='abh7091' />
```

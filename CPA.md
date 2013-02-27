Call Progress Analysis is built on top of the [[Input]] component. To start a CPA request we use a special SRGS based grammar with a 'cpa' mode:

```xml
<iq type='set' to='9f00061@call.rayo.net' from='16577@app.rayo.net/1'>
  <input xmlns='urn:xmpp:rayo:input:1'
      mode='any|dtmf|speech|cpa'>
      <grammar version="1.0" xml:lang="en-US"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://www.w3.org/2001/06/grammar 
                             http://www.w3.org/TR/speech-grammar/grammar.xsd"
         xmlns="http://www.w3.org/2001/06/grammar"> 
         
        <meta name="maxTime" content="4000"/>
        <meta name="minSpeechDuration" content="4000"/>
        <meta name="minVolume" content="10"/>
        <meta name="finalSilence" content="2000"/>
  
        <ruleref uri="urn:xmpp:rayo:cpa:dtmf:1"/>
        <ruleref uri="urn:xmpp:rayo:cpa:modem:1"/>
    </grammar>
  </input>
</iq>
```

The grammar sets which signals are we interested in and passes attributes to the CPA module using meta elements. 

Commands
--------
```xml
<!-- Stop accepting input and completely stop the CPA Input Component -->
<iq type='set' to='9f00061@call.rayo.net/fgh4590' from='16577@app.rayo.net/1'>
  <stop xmlns='urn:xmpp:rayo:ext:1' />    
</iq>
```
As with a regular input component, we can stop the CPA detection.

Events
------

```xml
  <!-- Signal Received -->
  <presence to='16577@app.rayo.net/1' from='9f00061@call.rayo.net/fgh4590'>
      <match mode="cpa" duration="2000" signal="beep" type="machine_detected"/>
  </presence>

<presence to='16577@app.rayo.net/1' from='9f00061@call.rayo.net/fgh4590'>
  <match xmlns='urn:xmpp:rayo:input:complete:1'>
    <result xmlns="http://www.w3c.org/2000/11/nlsml" xmlns:xf="http://www.w3.org/2000/xforms" grammar="http://foodorder">
      <input mode="cpa" confidence="100">beep</input>
      <interpretation confidence="100">
        <xf:model>
          <string name="signal" range="closed">
            <value>beep</value>
            <value>dtmf</value>
          </string>
          <string name="type" range="closed">
            <value>machine_detected</value>
          </string>
          <duration name="duration" precision="milliseconds"/>
        </xf:model>
        <xf:instance>
          <signal>beep</signal>
          <type>machine_detected</type>
          <duration>2000</duration>
        </xf:instance>
      </interpretation>
    </result>
  </match>
</presence>
```
We use the match element to report CPA occurrences. Match in this case is not wrapped by complete as we will keep getting occurrences until we stop the CPA input component.
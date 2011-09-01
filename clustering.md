Reserving this page to document Tropo's internal XMPP clustering protocol. 

The [[Rayo Specification]] specifies a simple protocol for controlling calls in the cloud. However, these calls can span many server across geographically disperse areas. The Tropo Clustering protocol further leverages XMPP to provide load balancing and fault tolerance in large scale Rayo deployments.

Here's the basic design and pseudo-code that Steven and I are working from:
```
tropo node
  - On Event
      - Send <presence/> ‘to’ GW domain ‘from’ <call-id>@<tropo-node-hostname>
  - On Presence
      - If ‘from’ GW and type=’error’ hangup the call


target domain == 'og.orl.rayo.net'

  - On <presence/>
      - If 'from' nodepart == null (from the tropo node and not a call)
          - If show=’available’
              <presence to='og.orl.rayo.net' from='tropo101.orl.voxeo.net'>
                <node-info xmlns='urn:xmpp:rayo:cluster:1'>
                  <ppid>450</ppid>
                </node-info>
              </presence>
              - Map node to ppids key in DHT
              - Map REMOTE_ADDRESS to tropo node domain in DHT (used when decoding guidos)
          - If show=’busy’
              - Remove node from PPID mapping
          - If show=’unavailable
              - Remove node from PPID mapping
              - Find active calls for node. For each call send an <end/> event to the client with a reason of <error/> 
      - If a known Rayo namespace
          - If <offer xmlns='urn:xmpp:rayo:1' />
              - Lookup target bare JID (JID lookup service)
              - Lookup resources for that JID
                - If found
                  - Use LB strategy to select a resource
                  - Forward stanza (see bellow)
                  - Register Call/FullJID in DHT
                - else
                  - Return <presence type='error'><resource-unavailable/></presence> to Tropo Node

          - If <end xmlns='urn:xmpp:rayo:1' />
              - Unregister Call
              - Forward Stanza (see bellow)

          Forward Stanza:
          - Rewrite 'from' to use external domain
          - Rewrite ‘to’ with the full JID
          - Send offer to full JID

      

target domain == 'call.rayo.net'

  - On <iq/>
      - If nodepart == null (i.e. not addressed to a call) (e.g. to=’call.rayo.net’)
          - If <dial xmlns='urn:xmpp:rayo:1' />
            - Resolve PPID based on source JID
            - Use LB strategy to pick tropo node from DHT
              - If one is available
                - Rewrite 'from' as internal gateway domain (e.g. og.orl.voxeo.net)
                - Rewrite 'to' as <tropo-node-hostname>
              - else
                - Return <iq type='error'><service-unavailable/></iq>

      - else (it’s directed to a call)
        - Decode the call id using GUIDO
        - Use the decoded IP to resolve tropo node domain from DHT
        - Rewrite 'from' as og.orl.rayo.net
        - Rewrite 'to' as <call-id>@<tropo-node-hostname>
          
  - On <presence/>
      - If 'type' == null (client comes online)
        - If show=’available’
            - Lookup bare JID in DNS to confirm it belongs to a valid app
              - If yes
                - Map resource to the bare JID in some sort of DHT
              - If no
                - Return <presence type='error'/>
        - If show=’busy’
             - Remove resource from DHT
        - If show=’unavailable’
             - Remove resource from DHT
      - Find active calls for client
      - For each call, send a hangup command to the tropo node and remove the call from DHT
      - If 'type' == 'subscribed'
        - Log? Update DNS?
```
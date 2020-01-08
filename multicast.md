### short notes:

```
  show ip igmp interface eth0/1
  
  show ip igmp snooping
  show ip igmp snooping vlan <VLAN_NUM>
  show ip igmp snooping vlan <VLAN_NUM> detail
  show ip igmp snooping querier
  show ip igmp snooping groups
  show ip igmp snooping groups detail
  show ip igmp snooping groups 239.1.1.1 detail 

  show mac address-table #Lyaer 2 switching known MAC Addresses
  show mac address-table vlan 1
  show mac address-table static
  show mac address-table dynamic
  show mac address-table aging-time
  show mac address-table multicast

  show mac access-group
  show mac access-group interface Gi1/0/14

  show ip route interface <Eth1/1>
  show forwarding ip route

  show arp
  show arp access-list
  show ip arp detail
  
  show ip cerf
  show ip adjacency
  show ip adjacency detail
```
### Multicast:
Three types of traffic:
  * **unicast**: host to host; not scalable.
  * **broadcast**: host to everyone.
  * **multicast**: host to a group of hosts.

Multicast Destination IP Range **224.0.0.0 - 239.255.255.255**:
  * **224.0.0.0 - 224.0.0.255** reserved by IANA for network protocols; not forwardded by routers between subnets.
  * **224.0.1.0 - 224.0.1.255** also reserved by IANA but CAN be routed between subnets.
  * **239.0.0.0 - 239.255.255.255** safe to use on our own network!
  * **Multicast Routing Protocol**: since destination is the multicast group address, routers have to know to what receivers to forward the multicast message. 
    * **Multicast Routing Protocol**: provide routing for multicast traffic:
      * **DVMRP (Distance Vector Multicast Routing Protocol)**
      * **MOSPF (Multicast Open Shortest Path First)**
      * **PIM (Protocol Independent Multicast; most popular)**
  * **IGMP (Internet Group Management Protocol) Protocol** hosts tell the router which multicast traffic they want to receive.
  * **IGMP Version**: the version that hosts can use to announce to a router that they want to receive multicast traffic from a specific group.
    * **Version 1**:only two messages:
      * **Membership report**: packets sent to the **group address** by a host when the host wants to join the **multicast group**.
      * **Membership query**: packets with **destination ip 224.0.0.1** (all hosts multicast group address) sent periodically by a router/multilayer-switch to trigger the hosts to reply with the **membership reports**! Once a **membership report** is received, the router's **expiry timer** for that host is refreshed!
      * Downside: even if none of the hosts are interested in the multicast traffic, the router will keep forwarding until the router's timer expires.

          ```
          R1(config)# ip multicast-routing #enable multicast routing globally so router can process IGMP traffic.
          R1(config)# interface eth0/1
          R1(config-if)# ip igmp version 1 #change IGMP version from version 2 (default) to version 1
          R1(config-if)# ip pim sparse-mode #enable PIM for multicast routing between routers and so router can process IGMP traffic.
          R1# show ip igmp interface eth0/1
          ```
    * **Version 2**: same as **Version 1** plus this features:
      * **Leave group messages**: **host** sends **report** to the **router** when host wants to stop listening to a **multicast group address**. The **Router** responses with the membership query. If no one replies, the group is emptied (On the router, use ```show ip igmp groups 239.1.1.1``` to see who's left in multicast group).
      * **Group specific membership query**: **router** sends a **membership query** for a specific **group address**.
      * **MRT (Maximum Response Time) field**: Router specifies the **MRT** within the **Query Message**. Using **Version 2 Report Message**, the **host** then decides within what time the **host** have to respond to the **Query Message**. Example: if Query MRT is 10 sec, the host1 receives a query specifying MRT of 10 sec and sets its **Report Delay Time** to 5 sec, and host2 also receives the same query specifying MRT of 10 sec and sets its **Report Delay Time** to 2 sec. H2 replies after its time counts to 2 seconds. H1 sees the reply sent by H2 before H1's timer counts to 5 sec and resets its timer to 0 and starts counting to 5 sec again. If Router does not receive a report, non of the hosts are interested in listening to the multicast transmission and the group is disabled.
      * **Querier election process**: if more than one routers are present, only the router with the lowest IP Address should be sending the queries.
      * L2 switches don't care about IP address, and care only about the MAC Addresses on the receivers and multicast groups only.

        ```
        R1(config)# ip multicast-routing #enable multicast routing globally so router can process IGMP traffic.
        R1(config)# interface eth0/1
        R1(config-if)# ip pim sparse-mode #enable PIM for multicast routing between routers and so router can process IGMP traffic.
        R1# show ip igmp interface eth0/1
        ```
    * **Version 3**: same as **Version 2** plus **Source Filtering**.
      * **Source Filtering**: hosts can be configured to receive multicast traffic only from specified source addresses.
        * Allows 2 **modes**:
          * **accept** (mode 5): the list of source addresses to **forward** traffic from.
          * **refuse** (mode 6): the list of source addresses to **block** traffic from.

```
  R1(config)# ip multicast-routing
  R1(config)# inteface GigabitEthernet eth0/1
  R1(config-if)# ip pim sparse-mode
  R1(config-if)# ip igmp version 3
  R1# show ip igmp groups 239.1.1.1 detail
```

### IGMP Snooping
  * **IGMP Snooping** helps switches to figure out where to forward multicast traffic thus constraining the multicast traffic (prevents flooding).
    * **IGMP Snooping** listens for **IGMP traffic** between a **router** and **hosts**:
      * **switch** creates a **CAM entry** (MAC) for a **host** upon intercepting host's **membership report**.
      * **switch** removes a **CAM entry** for a **host** upon intercepting host's **leave group message**.
    * IGMP Snooping requires a multicast router.
    * **Routers** use **PIM** (Protocol Independent Multicast) to determine where to forward the multicast traffic.
    * **MAC Address Table** (MAC/Interface table) look up, while works for unicast traffic, is a problem for multicast.

```
  show mac address-table # MAC per Interface per VLAN
  show access list #access list?
```

### IGMP Snooping Without a router:

1. Solution 1: Configure one of the switches as an IGMP Snooping querier. \\
    * On the switch to be used as a querier:

    ```
    SW1(config)# interface vlan 1 
    SW1(config-if)# ip address 192.168.30.253 255.255.255.0 #give the vlan an ip address
    SW1(config)# ip igmp snooping querier                   #set the switch as an igmp querier
    
    SW1# show ip igmp snooping querier
    SW1# show ip igmp snooping groups
    ```

1. Solution 2: PIM on SVI interface.
    * as an alternative to PIM Querier, enable PIM on an SVI Interface (switch acts as a multicast router and sends general queries):

    ```
    SW1(config)# no ip igmp snooping querier
    
    SW1(config)# interface Vlan 1
    SW1(config-if)# ip pim sparse-mode
    
    SW1# show ip igmp snooping querier
    SW1# show ip igmp snooping groups
    ```

1. Solution 3: Static mrouter port: Manually indicate the querier port:  \\
    * In this example, the configuration tells the switch to use FastEthernet 0/24 as the mrouter port (meaning any received membership reports from any port will be forwarded on this interface)

    ```
    SW1(config)# interface Vlan 1
    SW1(config-if)# no ip pim sparse-mode
    
    SW2(config)# ip igmp snooping vlan 1 mrouter interface FastEthernet 0/24
    
    SW2# show ip igmp snooping mrouter
    ```
1. Solution 4: Static multicast entry
    * Manually configure the switch to forward multicast traffic with the specific mac address from any ports to the statically configured port:

    ```
    SW2(config)# no ip igmp snooping vlan 1 mrouter interface FastEthernet 0/24
    
    SW1(config)# mac address-table static 0100.5e01.0101 vlan 1 interface FastEthernet 0/3 FastEthernet 0/24
    SW2(config)# mac address-table static 0100.5e01.0101 vlan 1 interface FastEthernet 0/4
    
    SW1# show mac address-table multicast 
    SW2# show mac address-table multicast 
    ```


Common multicast commands:

  show ip igmp snooping groups
  show ip igmp snooping
  show ip igmp snooping querier
  show ip igmp snooping statistics
  show ip igmp snooping vlan 41


  show ip igmp interface eth1/49
  IGMP is disabled in eth1/49

  show ip igmp policy statistics reports vlan 41

Configures a Layer 2 port of a VLAN as a static member of a multicast group:
  sw1# configure terminal
  sw1(config)# ip igmp snooping                                                <- this step is probably not needed.
  sw1(config)# vlan 31                                                         <- this step is probably not needed.
  sw1(config-vlan)# vlan configuration  31
  sw1(config-vlan-config)# ip igmp snooping static-group 224.20.1.3 interface Eth1/6

### Cisco Group Management Protocol (CGMP):
**Cisco Group Management Protocol (CGMP; Hardly Ever Used since IGMP Snooping took over):** \\
  * The Routers share the **MAC addresses** with the switches so the switches update the **CAM Table** entries resulting in the multicast traffic is being forward on the correct interfaces only!
  * Only the **Routers** produce CGMP messages.
  * The switches only listen to the messages and act upon them.
  * CGMP uses **Destination MAC = 01:00:0C:DD:DD:DD** for all its messages; when a switch receives this message, the switch floods the message on all of its interfaces to make sure all switches on the network receive CGMP message.
  * The 2 items of CGMP:
    * **Group Destination Address (GDA)**: is the **Multicast Group MAC Address**
    * **Unicast Source Address (USA)**: the **MAC Address of the Host (Router)**

### Multicast Routing:
  * Routing packets consists of receiving an IP packet, looking up packet's destination address, checking the **Routing Tables** (```show ip route``` to show **__unicast__ routing table**; Routing Table is used for **unicast** traffic only) and forwarding it appropriately.
  * **Multicast Routing Protocol** two types:
    * **PIM Dense Mode**: when the multicast traffic is received, the router floods it on every interface except the one it received the traffic from or until a routes asks to stop the flooding.
      * Used in networks where most subnets receive the multicast traffic.
      * If an R2 Router does not want to be among the routers that get flooded with the multicast traffic from R1 Router, R2 send a **prune message** to signal R1 that it should no longer forward the multicast traffic on R2's interface.
      * **Dense Mode Routing Protocols**:
        * **PIM (Protocol Independent Multicast; most popular one) Dense Mode**.
        * **DVMRP (Distance Vector Multicast Routing Protocol)**.
        * **MOSPF (Multicast OSPF)**.
    * **PIM Sparse Mode**: the multicast traffic is forwarded only when another router requests it (opposite of dense mode).
      * Because a router has no idea where the mutlicast traffic should come from; thus not knowing where to send the **PIM join request**. The **sparse mode** uses a special router called **RP (Rendezvous Point)**. All multicast traffic is forwarded to the **RP Router** and the routers that want to receive the traffic must find their way towards the **RP**.
        * A router will sent a **PIM join request** multicast traffic from another router when:
          * the router has received an **IGMP join message** from a host that is directly connected.
          * the router receives a **PIM join request** from another router.
      * When using Sparse Mode, all routers need to know the IP address of the RP Router (configured statically or learned dynamically).

  * **RPF (Reverse Path Forwarding)**: is the loop-prevention mechanism.
    * Router matches the **Source IP** of the **multicast packet** against **Source Addresses** in the **Unicast Routing Table** and determined the **interface** used to reach that Source Address.
      * If the match occurs, it means the interface is the true source since the same interface received the unicast messages with the same IP Address (thus we have to have a prior history of received a unicast message on the same interface). The RPF check passes and the multicast packets are accepted. When the multicast packet is received on the interface that we use to reach the source, the RPF check succeeds.
      * If the match does NOT occur, the RPF check fails and the packet is dropped. When the multicast packet is received on another interface, it fails the RPF check and the packet is discarded.

  * **Multicast Scoping:** the way to restrict multicast in your network.
    * Two options to implement Multicast Scoping:
      * TTL (Time to Live) scoping.
        * Considered a poor method to restrict the multicast traffic.
        * As a multicast packet hopes through the network, each router decrements the TTL value of the packet before forwarding it.
        * The threshold for the TTL Value can be configured within a router to discard a packet if the TTL value is below the configure threshold (helps to prevent looping as well?)!
      * Administrative Scoping.
        * Multicast uses the **239.0.0.0 – 239.255.255.255** range as private addresses
        * To really restrict multicast traffic on your network then you can filter it using access-lists (show access-lists).

## PIM Dense VS PIM Sparse:
  * The **PIM __dense__ mode** doesn’t use **RP**s. Thus, no reason for **routers** to listen to the **224.0.1.40 group address**. **Enabling PIM** enables **autoRP** and the router starts listening to this group address. You can ignore this entry completely when you are working with **PIM dense mode**.
  * The **PIM __sparse__ mode** uses an **RP (Rendezvous Point)**, and Cisco routers support a protocol called **“Auto RP Discovery”** to automatically find the **RP** in the network. **Auto RP** uses this **multicast group address __224.0.1.40__**.

### Multicast PIM Dense Mode:
  * **PIM: Protocol Independent Multicast**
  * **PIM** depends 100% on the information in the **unicast routing table** (show ip route).
  * Each time when the router receives a **PIM hello packet**, it will reset **hold-down** timer to **00:01:45** (105 seconds; default value). If the timer expired, the entry is removed from the **__Multicast__ Routing Table**
  * **PIM dense mode** is a **__push method__** where we use **__source based trees__** .
  * The **[S,G]** notation is used to refer to a particular **Source Tree**:
    * **S**: the **source address** of the multicast packet originator.
    * **G**: the **multicast group address**.
  * When multicast packet received, router creates an entry in its **multicast routing table** where it stores the **__source address__** and **__multicast group address__**. The Router then floods the traffic on all of its interfaces.
  * To prevent loops, each router that is not interested in the multicast traffic sends a **prune (stop forwarding message)** to its **upstream router**.
    *  Router sends a prune message when:
      * no directly connected host that is interested in receiving the multicast traffic.
      * no downstream routers are interested in receiving the multicast traffic.
      * when we receive traffic on a **non-RPF** interface.
    * The resulting optimized network topology is known as **source-based distribution tree** or **SPT (Shortest Path Tree)**, or **source tree**:
      * the tree defines the path from the source to the receiver.
      * the **source** is the **root** of our tree.
      * the **routers** in between that are forwarding traffic are the **nodes**.
      * the **subnets** with **receivers** are the **branches** and **leaves** of the **tree**.
  * Configuring PIM Dense Mode:
    * Multicast routing is __disabled by default__

Typical PIM Dense Mode flow: \\
<code>
R1#show ip mroute 239.1.1.1

IP Multicast Routing Table
Flags: D - Dense, S - Sparse, B - Bidir Group, s - SSM Group, C - Connected,
       L - Local, P - Pruned, R - RP-bit set, F - Register flag,
       T - SPT-bit set, J - Join SPT, M - MSDP created entry, E - Extranet,
       X - Proxy Join Timer Running, A - Candidate for MSDP Advertisement,
       U - URD, I - Received Source Specific Host Report, 
       Z - Multicast Tunnel, z - MDT-data group sender, 
       Y - Joined MDT-data group, y - Sending to MDT-data group, 
       G - Received BGP C-Mroute, g - Sent BGP C-Mroute, 
       N - Received BGP Shared-Tree Prune, n - BGP C-Mroute suppressed, 
       Q - Received BGP S-A Route, q - Sent BGP S-A Route, 
       V - RD & Vector, v - Vector, p - PIM Joins on route, 
       x - VxLAN group
Outgoing interface flags: H - Hardware switched, A - Assert winner, p - PIM Join
 Timers: Uptime/Expires
 Interface state: Interface, Next-Hop or VCD, State/Mode

(*, 239.1.1.1), 00:01:16/stopped, RP 0.0.0.0, flags: D
  Incoming interface: Null, RPF nbr 0.0.0.0
  Outgoing interface list:
    GigabitEthernet0/2, Forward/Dense, 00:01:16/stopped
    GigabitEthernet0/1, Forward/Dense, 00:01:16/stopped

(192.168.1.1, 239.1.1.1), 00:01:16/00:01:43, flags: T
  Incoming interface: GigabitEthernet0/3, RPF nbr 0.0.0.0
  Outgoing interface list:
    GigabitEthernet0/1, Forward/Dense, 00:01:16/stopped
    GigabitEthernet0/2, Prune/Dense, 00:01:15/00:01:43
</code>
      * R1 receives multicast traffic with the the **Group Address G=239.1.1.1** from **Source Address S=192.168.1.1** on the **Gi0/3 interface**. The R1 adds this **[S,G] entry** in its **multicast routing table** which can be view using ```show ip mroute 239.1.1.1``` command.
      * If the traffic stops being forwarded to R1 for longer than __3 minutes__, the **[S,G] entry** is removed from the **multicast routing table**.
      * If the RPF nbg value is set to 0.0.0.0, then the Gi0/3 interface is directly connected to the source of the multicast traffic.
      * R1 is forwarding traffic to Gi0/1 interface.
      * R1 has stopped forwarding traffic to Gi0/2 interface due to being **pruned** on this port. As long as R1 gets 1 **prune message** per __3 minutes__ on the Gi0/2 interface, the R1 will not forward multicast traffic on this port.

  * **PIM Graft Message**: a unicast packet used to **unprune** a pruned interface so the forwarding does not have to wait for the timer to expire.

<code>
Flags:
D - Dense Mode
S - Sparse Mode
C - Connected; the host is directly connected to this router.
T - SPT-bit set; Shortest Path Source Tree is implemented.
P - Pruned; means the traffic has been pruned.
A - Assert Winner.

R1# debug ip pim
R1# show ip pim neighbor
R1# show ip mroute
R1# show ip mroute 239.1.1.1
R1(config)# ip multicast-routing
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip pim dense-mode

R2# debug ip pim
R2# show ip pim neighbor
R1# show ip mroute
R1# show ip mroute 239.1.1.1
R2(config)# ip multicast-routing
R2(config)# interface GigabitEthernet 0/1
R2(config-if)# ip pim dense-mode
</code>

### Multicast PIM Sparse Mode (look up OSPF used for connectivity):
  * **PIM sparse mode** multicast traffic is not forwarded by a router unless someone requests it.
  * **PIM sparse mode** uses a **RP (Rendezvous Point)** in the network. Here’s how it works:
    * Each router that receives multicast traffic from a source will forward it to the **RP**
    * Each router that wants to receive multicast traffic will go to the **RP**.
  * How does a **Router** know where to find the **RP**?
    * The **IP address** of the **RP** can be manually configured on each router (bad method for large networks).
    * Using one of the protocols that can automatically discover the **RP** in our network.
  * Typical packet forwarding:
    * Source Host starts by sending the first multicast packet encapsulated in a PIM Register Message.
    * The first router R1 that gets this PIM Register Message encapsulated packet forwards it to the **RP**.
    * The RP Router performas 1 of 2 actions:
      * If nobody is interested in the multicast traffic, the **RP Rejects** the **PIM Register Message** by responding to the R1 Router with a **PIM Register Stop** message which causes the R1 to start the **suppression timer** (60 secs by default). Closer to expiration of the timer, R1 resends **PIM Register Messages** known as **PIM Register Null Packet** since it's sent without encapsulating the multicast packet.
      * If at least one receiver is present, the **RP Accepts** the **PIM Register Message**. For this to happen, next should've occurred prior:
        * The **Receiving Host** connected to R2 must send **IGMP membership report** to join the **multicast group**. 
        * **R2** looks up its **unicast routing table** for the **RP**'s ip address.If found, **R2** sends **PIM Join Message** on the listed interface.
        * A **PIM Sparse Routers** sends a **PIM Join Message** when:
          * The **Router** Received **IGMP Membership Report** from directly connected interface.
          * The **Router** received **PIM Join Message** from a downstream router.  
    * **RPT (Root Path Tree)** or **Shared Distribution Tree**: is the concept of joining the **RP** and all the traffic being directed through the **RP**. 
      * The **RP** is the root of the tree operating like a filter:
        * traffic has to be approved by **RP** prior being forwarded
        * traffic has to pass through **RP**.
        * **RPT** may produce a non-optimal path:
          * Once **R2** learns the **Source** of the traffic from the multicast traffic directed through **RP**, it's possible to switch to the **SPT (Source Path Tree)** to obtained a shorter path. Once **R2** switches to the **SPT**, it will send **PIM Prune Messages** towards **RP** informing **RP** and routers in between to stop forwarding multicast traffic thus preventing duplicate traffic arriving from the **RPT**.
  * Configuring **PIM Sparse Mode**
    * Enable Multicast Routing (disabled by default): ```ip multicast-routing```
      * Configure PIM Sparse-Mode (Once enabled, the interface starts sending **PIM Hello Packets** containing the **Hold Time**=105 sec by default; when PIM Hello Packet is received on a given interface, the **expiry time** aka **hold-down timer** is reset to the **Hold-down Time** contained in the packet and count down restarts.): 
        * ```configure terminal```
        * ```interface Gi0/1```
        * ```ip pim sparse-mode```
      * If 2 adjacent Router receive each other's **PIM Hello Packets**, they see each other as **PIM Neighbors**: ```show ip pim neighbor```
      * Routers must have PIM enabled on all interfaces that send/receive multicast traffic including directly connected Sources and Receivers!
      * When using ```show ip mroute``` to see the **Multicast Routing Table**, you will see **(*, 244.0.1.40) entry** which corresponds to **Auto RP Discovery Protocol**. You can disable it using: ```no ip pim autorp```
    * Configuring **RP (Rednezvous Point)** manually:
      * To configure a Router as a Rendezvous Point:
        * Use its loopback interface for reliability since a physical interface can go down!
          * ```configure terminal```
          * ```interface Loopback 0```
            * ```ip address 2.2.2.2 255.255.255.255```
          * ```router ospf 1```
            * ```network 2.2.2.2 0.0.0.0 area 0```
          * ```ip pim rp-address 2.2.2.2```
      * To configure the rest of routers **__statically__** so they know about the RP Router:
        * ```configure terminal```
        * ```ip pim rp-address 2.2.2.2```
      * Static RP Address is quick and simple but has these disadvantages:
        * Lack of redundancy. 
        * If RP Router fails, we have to manually configure another RP Address on each Router.
      * Once configured, take a look at the tunnel interfaces using ```show ip pim tunnel``` command where:
        * The routers with the **PIM Encap** type interface are regular routers.
        * The router with the both **PIM Encap** and **PIM Decap** interfaces is the **Rendezvous Pointer Router**.
  * **PIM Register Packet** sent by the multicast traffic source (use ping on the source to generate the traffic):
    * To enable **Debug Mode** use ```debug ip pim```
    * To generate traffic, use ```ping 239.1.1.1 repeat 1000```
    * Here is the typical PIM Register Flow:
      * when a given **host** starts sending multicast traffic to an **R1 Router**, the **R1 Router** reacts by encapsulating the first multicast packet into a **PIM Register message** and forwards it towards **RP**.
      * The RP then sends 1 of 2 types of responds:
        * If no receiver is interested in the traffic, the RP replies to the Multicast Source with the PIM Register-Stop message. The R1 starts countind down the suppression timer and once it expires, R1 sends PIM Null-Register Packet to see if RP is now interested in the traffic.
      * **Joining RPT** (**Root Path Tree**):
        * To join the group (you will see the Router building (*,G) Join / (S,G,RP-bit) Prune Message):
          * ```configure terminal```
          * ```interface Gi1/1```
          * ```ip igmp join-group 239.3.3.3```
          * ```show ip mroute 239.3.3.3``` to see the Multicast Routing Tables.
        * Next Flags are used:
          * S: sparse mode. Once the Router joins the SPT, it will no longer require the PIM Register Packets and RPT is not used for the multicast group.
          * J: the SPT-bit meaning the Router will try to joing the SPT for this multicast group.
          * C: the Router has a member of this multicast group directly connected to one of its interfaces.
          * P: means pruned.
          * T: means the router has joined the SPT.
        * **SPT** requires more memory that **RPT**, but yields shortest path to the source.ource.
          * The **SPT switchover** occurs whenever traffic exceeds SPT-Threshold which is set to 0 kbps (immediate switchover). To disable **SPT switchover**, set this value to infinity:
            * ```configure terminal```
            * ```ip pim spt-threshold infinity```
### PIM Auto RP
  * Using **Manual PIM Configuration** is time consuming, prone to errors, and no automatic recovery is possible.
  * Two discovery protocols are available to auto find **RP** on a network:
    * **Auto-RP** (Cisco proprietary protocol covered in this lesson):
    * **PIMv2 Bootstrap Router (BSR)**
  * **Auto-RP** uses two different roles:
    * **Candidate RP**: which is a **Router** that announces its desire to be an **RP** for the network by sending **RP Announcement Packets** to **224.0.1.39** Multicast Address on all of its interfaces.
    * **Mapping Agent**: 
      * listens to **RP Announcement Packets** from **RP Candidates**. 
      * makes a list of all possible **RP**s based on the received **RP Announcement Packets**.
      * elects an **RP** (if more than 1 candidate, higher IP wins) and informs the rest of the directly connected Routers using **RP Mapping Packets** that are sent to **224.0.1.40** Multicast Address.
        * Classic Chicken-n-Egg Problem: the directly connected Routers won't forward the **RP Mapping Packets** farther down the stream unless downstream Routers request it (using PIM Join to RP address 224.0.1.40) but they have no idea that it's the RP's address.
        * Solution: two options:
          * **PIM Sparse-Dense Mode**: an extention of PIM Sparse mode which:
            * uses **Dense Mode** for multicast groups that don't have an RP configured. Allows the 224.0.1.40 traffic to be flooded throughout the network thus allowing the Routers to learn the RP Address.
            * uses **Sparse Mode** when Routers know the RP.
          * **PIM Auto-RP Listener**: when enabled, the router uses Dense Mode only for the 224.0.1.39 and 224.0.1.40 addresses.
  * Configuration:
    * Multicast Routing has to be enabled: 
      * ```ip multicast-routing```
    * PIM Sparse Mode must be enabled on all interfaced:
      * ```configure terminal```
      * ```interface Gi1/1```
      * ```ip pim sparse-mode```
      * ```show ip mroute | begin 224```
    * configure a Router to announce itself as RP by flooding its interfaces using its Loopback interface:
      * Configure the PIM Sparse Mode:
        * ```interface loopback 0```
        * ```ip address 1.1.1.1 255.255.255.0```
        * ```ip pim sparse-mode```
      * Configure OSPF:
        * ```router ospf 1```
        * ```network 1.1.1.1 0.0.0.0 area 0```
      * Configure the RP Announcing:
        * ```ip pim send-rp-announce loopback 0 scope 10```
      * Optional: to limit RP announcement to certain multicast groups, add an access-list:
      * On non-mapping agent Routers, configure PIM Auto-RP Listener to make sure that the routers directly connected to the mapping agent flood their interfaces with 224.0.1.39 and 224.0.1.40 traffic thus forwarding the RP Announcement Packets and RP Mapping Packets respectfully. 
      * Add a mapping agent which will store the info from RP and will advertise this info to the 224.0.1.40 address:
        * ```interface loopback 0```
        * ```ip address 2.2.2.2 255.255.255.255```
        * ```ip pim sparse-mode```
        * ```router ospf 1```
        * ```network 2.2.2.2 0.0.0.0 area0```
        * ```ip pim send-rp-discovery loopback 0 sc0pe 10```
        * ```show ip pim rp mapping``` # do it on RP candidates to see who has become the RP.
        * ```show ip mroute``` to see multicast routing table for the list of learned RP Addresses.
### PIM BSR (Bootstrap Router):
  * **BSR** just like **AutoRP** is used to find **RP** in a multicast network.
  * **BSR** is a standard Protocol included in **PIMv2**.
  * **BSR** uses 2 roles:
    * **Candidate BSR**: similar to **AutoRP**'s **Mapping Agent**; this router collects info from all **RP**s in the network and advertises it throughout the network.
    * **Candidate RP**: the routers that desire to be **RP** and advertise themselves as such candidates.
  * **Candidate BSR**: 
    * **BSR Router** sends messages on **hop-by-hop** basis by sending its packets to multicast address **__224.0.0.13__** with a **TTL** of **1** (since **TTL=1**, the packets are not routed resulting in a local scope).
    * When a **Router** receives the **BSR Message** (from the **BSR Routers**), it **RPF** checks the source address of the **BSR Router** and re-sends message on all other **PIM-enabled interfaces** (in contrast, the packets of the **AutoRPs Mapping Agent** are flooded throughout the network on all interfaces).
    * **BSR messages** contain information about:
      * **BSR Router**.
      * **RP-to-group mappings**.
    * Only __one__ active **BSR** can exist in the network.
      * **BSR Routers** listen for messages from other **BSR Routers**.
      * **BSR Router** with **Highest Priority** (Highest IP Address) wins.
  * **Candidate RP** (Routers that want to become RPs):
    * **Candidate RP** must announce themselved to BSR Router.
    * **Candidate RP** register itself with a **BSR Router** after it learns the **source address** of the **BSR Router** upon receiving a **BSR Message** (as opposed to AutoRP; BSR's Candidate RPs announce themselves using multicast packets).
    * **__Group-to-RP-mapping-set__ list**: Once **BSR** receives the RP Announcements, it builds a list of all RPs and the multicast groups these Candidate RPs want to serve.
    * **BSR** then sends BSR messages containing the **__Group-to-RP-mapping-set__ list** to all routers. Thus, BSR does not select the RP to use; it advertises all RPs with the multicast groups they want to use and multicast router selects the RP it wants to use!
  * **BSR Selection**:
    * First we look for the longest match on a **multicast group** (the shortest range, highest netmask FF.FF.FF.0 bids FF.0.0.0). If RP1 wants to serve 239.0.0.0/8 and RP2 wants to server 239.1.1.0/24. RP2 wins
    * If two RPs advertise the same **groups**, the RP with the **Highest Priority** (the value we can configure on the RP) wins.
    * If the **groups** and **priority** are the same, the **highest hash value** (calculated from hash function) wins.
    * If **groups, priority** and **hash value** are the same, the **Highest IP Address** wins.
  * **Hash Value**:
    * **Value(G, M, C(i))=(1103515245 * ((1103515245 * (G & M)+12345) XOR C(i)) + 12345) mod 2^31**
      * G: **multicast group address**.
      * M: a **hash mask value** (32-bit value). Your choice of the **hash mask** determines how many groups you map to one RP:  
        * Hash Mask is advertised in the BSR Messages.
        * By default is set to 0 (hash value calculated based on IP only).
        * If you use __31-bit mask__, only 1 bit is left and only __two__ multicast groups will be mapped to one RP.
        * If you use __30-bit mask__, only 2 bit is left and only __four__ multicast groups will be mapped to one RP.
      * C: the **IP Address** of the **RP**.
  * **Configuration:**
    * First, enable **multicast routing** on all routers:
      * ```config term```
      * ```ip multicast-routing```
    * Enable **PIM Sparse Mode** on all interfaces:
      * ```config term``` 
      * ```ip pim sparse-mode```
    * Configure **RP** (so **Candidate RP** tries to register by sending **Candidate-RP-Advertisement** messages) by enabling **PIM Sparse** on a **loopback** and make sure it's advertised in **OSPF**:
      * Configure Sparse Mode:
        * ```R1# config term```
        * ```R1# interface loopback 0```
        * ```R1# ip address 1.1.1.1 255.255.255.255```
        * ```R1# ip pim sparse-mode```
      * Configure OSPF
        * ```R1# config term```
        * ```R1# router ospf 1```
        * ```R1# network 1.1.1.1 0.0.0.0 area 0```
      * Enable RP:
        * ```R1# ip pim rp-candidate loopback 0```
    * Configure **BSR** (so the **BSR Candidate** starts sending **BSR messages**; RP will reply to this messages with **register messages**):
      * Configure **Sparse Mode**:
        * ```R2# config term```
        * ```R2# interface loopback 0```
        * ```R2# ip address 2.2.2.2 255.255.255.255```
        * ```R2# ip pim sparse-mode```
      * Configure **OSPF**
        * ```R2# config term```
        * ```R2# router ospf 1```
        * ```R2# network 1.1.1.1 0.0.0.0 area 0```
      * Configure **BSR**
        * ```R2# ip pim bsr-candidate loopback 0 0 0       # ? ? ? hash-mask-length, priority, accept-rp-candidate```
    * Verify the configured system:
      * ```show ip pim bsr-router``` # on BSR and RP Candidates
      * ```show ip pim rp mapping``` # on BSR and RP Candidates
    * Show **hash value**:
      * ```show ip pim rp-hash 239.1.1.1```
      * Adjust **hash mask** to **31 bits** on the **BSR** so more than 1 **RP** is used:
        * ip pim bsr-candidate loopback 0 31
      * Check the resultant **mapping**:
        * ```show ip pim rp-hash 239.1.1.0``` # should be served by RP1
        * ```show ip pim rp-hash 239.1.1.1``` # should be served by RP1
        * ```show ip pim rp-hash 239.1.1.2``` # should be served by RP2
        * ```show ip pim rp-hash 239.1.1.3``` # should be served by RP2
### Multicast RPF (Reverse Path Forwarding):
  * Recall that for **Unicast Routing** we only care about where the **destination** is and how to get there.
  * For **Multicast Routing** we care about where the source is located.
  * **PIM** uses the **Unicast Routing Table** to check the which interface is used to reach the source.
  * **PIM** only accepts multicast packets on an interface used to reach the **source**. Otherwise **RPF failure** occurs meaning the __packets are dropped__. 
  * SEE THE ORIGINAL PDF FOR MORE DETAILS
### PIM DR (Designated Router; PIM Sparse Mode):
  * **DR Router** is used to forward **PIM Join Messages** and **PIM Register Messages** to **RP** from the **receiver**. When there are more than 1 paths for **PIM Join Message** to use to reach the destination. Electing a **DR Router** avoids duplicate messages arriving to a destination receiver.
  * **DR Router** used by **PIM Sparse** to forward the **PIM join message** from the receiver to the **RP**.
  * **DR Router** used as **IGMP Query Router** since **IGMPv1** does have a **query router election**.
  * **DR Router** not used **PIM Dense mode** since **PIM Dense** does not use **RP**.
  * Don’t mix up the **PIM DR** with the **PIM forwarder**! To decide which **router** will forward **multicast traffic**, the **PIM Assert mechanism** is used.
  * **Highest IP Address** determines the **PIM DR**.
### PIM Assert Mechanism (PIM Dense Mode):
  * One of the most important multicast topics
  * Used to avoid duplicate traffic by electing a switch/router as a single PIM forwarder from a set of multiple switches that produce redundant paths.
  * **PIM** relies on **routing information** of other **routing protocol** that are configures to select the best **forwarding path** with the **PIM Assert Mechanism**.
  * Don't confuse **PIM Forwarder** () with the **PIM DR** (**Designated Router** forwards **PIM Register** and **PIM Join**)!
  * PIM Assert Mechanism is triggered when two redundant path switches see each others multicast traffic. PIM Assert Mechanism elects PIM Forwarder based on:
    * The router with the **lowest administrative distance (AD)** to the **source** of the **multicast stream** will be the elected **PIM forwarder**.
    * If AD is the same, the **unicast routing metric** towards the source is compared.
    * If **unicast routing metric** is the same, the switch with the **highest IP Address** will be elected as **PIM Forwarder**.
    * The elected PIM forwarder then forwards traffic to the receiver (while the loser prunes its interface).
  * Configuration: No special configuration is required. 
    * Configure typical PIM Dense mode:
      * ```ip multicast -routing```
      * ```interface fastEtjermet 0/0```
      * ``` ip pim dense-mode```
    * Make sure to apply OSPF to all routers:
      * ```router ospf 1```
      * ``` network 0.0.0.0 255.255.255.255 area 0```
    * Monitor the redundant path switches using:
      * ```show ip mroute 1.1.1.1 239.1.1.1``` or whatever your multicast address is.
### PIM Prune Override:
  * Works differently on **Point to Point** links compared to **Multi-Access Links**:
    * On point to point links: only one other router on the other end so it’s safe to stop forwarding the traffic when we receive a prune message. 
    * On multi-access links: possible to have more than one downstream router interested in receiving the multicast traffic. When we receive a prune on a multi-access link, we need to make sure that nobody else still wants to receive the traffic. **Prune Override Mechanism** takes care of this situation and applies to both **PIM Dense** and ** PIM Sparse** modes.
      * Example: **R1** forwards traffic from **Source S1** to two other routers **R2** (connected to host **H2**) and **R3** (connected to host **H3**) where R2 and R3 share a single port on R1 thru a switch (S1p1->p1R1p2<->p1Switch=>(p2:R2->H2 & p3:R3->H3). When H2 decides it d.n. want to receive this traffic anymore, H2 sends IGMP leave towards R2 and R2 sends PIM Prune to its upstream router R1.Thus R1 receives PIM Prune message on its p2 port (but there is still H3 who wants to receive the traffic from R1 on this same port) and R3 receives the same Prune message. R1 d.n. stop forwarding rightaway but waits for a few seconds to see if other routers are still interested! Once R3 receives the PIM Prune message from R2 it will send a PIM Join message which is the Prune Override message! Once R1 receives the Prune Override message (which is actually a PIM Join message), it will know to ignore the prune message from R2!
    * Configuration:
      * Configure **OSPF** for **unicast protocol**.
      * Enable **PIM Dense** or **PIM Sparse** mode.
    * Debug:
      * ```R1,R2,R3# debug ip pim```
      * ```R2# show ip mroute 239.1.1.1 192.168.1.1```

### PIM Register Message:
  * **PIM Sparse** mode uses a __**unidirectional shared tree**__ where multicast traffic can only flow down this tree.
  * To allow the **multicast source** to route its traffic to this **Shared Tree**, **PIM Sparse** mode allows **RP** to join the **SPT (Shortest Path Tree)** to the **source** so the **RP** can receive the multicast traffic and pass it down the **multicast shared tree**.
  * **RP** learns about an existence of a source thru the use of **PIM Register** and **PIM register-stop** messages.
  * When **DR** sends **PIM Register** messages on the segment where the source exists, 2 things happen:
    - Notify the **RP** that the **source** is sending traffic towards a **multicast group address**.
    - Deliver the **first multicast packet** (encapsulated in a **PIM Register**) from the **source** to the **RP** so **RP** can forward it to the **shared tree**.
  * Whena multicast **source** starts to transmit:
    * the **DR** (**Designated Router**) catches the **multicast packet** and creates a **(S,G) entry** in its **multicast routing table**. 
    * the **DR** (**Designated Router**) encapsulates **multicast packets** in **IP packet**s and sends it by using **unicast to the RP**. 
    * When the **RP** receives **encapsulates multicast packets**, it **de-encapsulates** the **PIM Register** message, there are now __two possibilities__:
      - When the **RP** has listeners (**receivers**) for the **multicast group**, **RP** joins the **SPT** for the **source** so that it can receive the **multicast traffic** and forward the traffic down the **shared tree**.
      - When the **RP** has __no listeners__, it discards the **multicast packets** and it d.n. send a **join** towards the **source**.
      - Once **RP** has build the **SPT** towards the **source**, **RP** sends a **PIM register-stop** message to the **DR** (also done when **RP** has no active listeners). As a result, the **DR** will stops the **PIM registration** process and stops encapsulating multicast traffic in **PIM register packets**.

### Multicast Anycast RP Configuration:
  * A different method to creating __redundancy__ (see **AutoRP** and **Bootstrap** that configure multiple **routers** which advertise themselves as **RP** candidates).
  * In **Anycast RP**, a **single IP address** is configured on multiple **routers** and this **single IP address** is advertise in **IGP (Interior Gateway Protocol; Specific examples of IGPs include Open Shortest Path First (OSPF), Routing Information Protocol (RIP), Intermediate System to Intermediate System (IS-IS) and Enhanced Interior Gateway Routing Protocol (EIGRP))**. Having multiple RPs with the same IP Address results in sources and receivers being routed to the closes RP based on the unicast routing table (thus PIM Join messages from the receivers might be sent to one RP while PIM Designated Routers register their local sources to another R; therefore we need to make sure that all RPs know about all the different sources! see MSDP below).
  * **MSDP (Multicast Source Discovery protocol)** is used here to make sure that all **RP**s know about all the different **sources**. Normally, **MSDP** is used to allow **Multicast Routing** between different **autonomous systems**. In other words, if 2 hosts have 2 RPs seperating them, for RPs to act as a single RP by sharing their information with each other (RP to RP), we use MSDP
  * Configuration of **H1p0 <-> p0R2p1 <-> p0R3p1 <-> p0H4**:
    * **H1,R2,R3,H2**:
      * ```router ospf1```
        * ```network 0.0.0.0 255.255.255.255 area 0```
    * On both Routers **R2,R3**:
      * ```ip multicast-routing```
      * ```interface fastEthernet 0/0```
        * ```ip pim sparse-mode```
        * ```exit```
      * ```interface fastEthernet 0/1```
        * ```ip pim sparse-mode```
        * ```exit```
      * ```interface loopback 0```
        * ```ip address 23.23.23.23 255.255.255.255```
      * ```pim rp-address 23.23.23.23```
    * On R2:
      * ```interface loopback1```
        * ```ip address 2.2.2.2 255.255.255.255```
        * ```exit```
      * ```ip msdp originator-id Loopback 1```
      * ```ip msdp peer 3.3.3.3 connect-source Loopback 1```
    * On R3:
      * ```interface loopback1```
        * ```ip address 3.3.3.3 255.255.255.255```
        * ```exit```
      * ```ip msdp originator-id Loopback 1```
      * ```ip msdp peer 2.2.2.2 connect-source Loopback 1```
  * Confirm on R2 and R3: 
    * ```show ip msdp peer```
    * ```show ip msdp sa-cache```
    * ```show ip mroute 239.1.1.1```
### BiDirectional PIM:
  * **Bidirectional PIM** differs from **Sparse, Dense** or **Sparse_Dense** modes (which target networks with many receivers and many few sources).
  * **Bidirectional PIM** implemented for networks with many **sources** and many **receivers** (example a video conference).
  * **Problem**: 
    - Using **PIM Sparse** mode with many **sources** would produce many **mroute state entries** which consume resources:
      * **(*,G)**
      * **(S,G)**
    * **Sparse mode** traffic only flows down the shared tree.
  * **Solution**: 
    - **Bidirectional PIM** does NOT build an **(S,G) entry** and only allow the (*,G) entry for the **shared tree**.
    - **Bidirectional PIM** does NOT build the **SPT (Shortest Path Tree)** towards the source.
    - Using **Bidirectional PIM** mode, traffic will flow **up** and **down** the **shared tree**.
    - **Bidirectional PIM** mode does not use the **PIM register** or **Register-stop** mechanism to register **sources** to the **RP**. Each **source** is able to start sending to another **source** at any time.
  * The multicast packets received by **RP** are either forwarded down the **shared tree** (if there are receivers) or dropped (when we don’t have receivers).
  * **RP** does not have a method to tell the source to stop sending multicast traffic.
  * The **RP** has to be placed somewhere in the middle between the sources and the receivers in the network.
  * **Bidirectional PIM** does NOT have **RPF check** to prevent loops:
    * **DF** is used (**Designated Forwarder**; the only router on the segment allowed to send multicast traffic towards **RP**; there will be no loops as long as only 1 router per segment).
    * **DF** is elected using this mechanism:
      * The **router** with the lowest metric to the **RP** will be the **DF**.
      * If the metric is equal, the router with the **highest IP address** will become the **DF**.
  * To Configure pim on **R4p0<->p0R2p1<->p0R1p1<->p0R3p1<->p0R5**:
    * enable unicast and multicast routing on all routers (R1.R2,R3,R4,R5):
      * ```router ospf 1```
      * ```network 0.0.0.0 255.255.255.255 area 0```
      * ```ip multicast-routing```
    * enable PIM Bidirectional on all PIM-enabled routers (R1.R2,R3):
      * ```ip pim bidir-enable```
    * enable PIM Sparse mode on all interfaces of R1,R2 and R3:
      * ```interface fastEthernet 0/0```
      * ```ip pim sparse-mode```
    * configure R1 as **RP**:
      * by performing this command on R1,R2 and R3:
        * ```ip pim rp-address 1.1.1.1 bidir```
      * and this command on R1:
        * ```interface loopback0```
        * ```ip pim sparse-mode```
      * and this command on R1,R2 and R3:
        * ```ip pim rp-address 1.1.1.1 bidir``` bidir allows R1 to be RP for PIM Bidirectional; here we configure RP statically but AutoRP or BSR (bootstrap) can be used (bidir keywords still has to be used when configuring dynamic RPs!)
  * To check:
    * ```R3# show ip pim rp mapping```
    * ```R2# show ip pim interface df```
    * ```R1,R3# show ip mroute 239.1.1.1```
    * ```R4(config)# interface fastEthernet 0/0```
    * ```R4(config-if)# ip igmp join-group 239.1.1.1```
    * ```R4# ping 239.1.1.1 repeat 9999```

### Multicast Stub Routing and IGMP Helper:
  * **Multicast Stub Routing** used for remote sites that are connected to the main site using low bandwidth links:
    * **PIM dense** mode may cause these links to be overburdened with multicast traffic because of the flood and prune behavior of PIM dense mode. 
    * PIM sparse mode can utilize the link because of rendezvous point announcements. The remote router has to accept **RP discovery messages**, build the **RP cache** and maintain states in the **multicast routing table** for all its local **receivers**.
  * The **Multicast Stub Router** does **__NOT__** process any **PIM** or **IGMP messages**, but forwards all these messages to the **router** on the main site.
  * Configuration R1(Receiver)p0<->p0R2(Stub)s2<->s0R3p0<->p0R4(Source):
    * enable multicast routing on all routers:
    * ```R1,R2,R3,R4# router ospf 1```
      * ```R1,R2,R3,R4# network 0.0.0.0 255.255.255.255 area 0```
    * enable multicast routing on all routers:
      * ```R1,R2,R3,R4# ip multicast-routing```
    * configure R3 router on the main site:
      * ```R3(config)#ip pim rp-address 192.168.23.3```
      * ```R3(config)#interface serial 0/0```
      * ```R3(config-if)#ip pim sparse-mode```
      * ```R3(config-if)#ip pim neighbor-filter 1```
      * ```R3(config-if)#interface fastethernet0/0```
      * ```R3(config-if)#ip pim sparse-mode```
      * ```R3(config)#access-list 1 deny host 192.168.23.2```
      * ```R3(config)#access 1 permit any```
    * Configure R3 as RP (The IGMP helper-address command is used to forward all IGMP traffic towards R3 instead of dealing with it ourselves. We will use PIM dense mode because it allows the router to flood ANY multicast traffic that we receive from R2 towards our clients):
      * ```R2(config)#interface fastEthernet 0/0```
      * ```R2(config-if)#ip igmp helper-address 192.168.23.3```
      * ```R2(config-if)#ip pim dense-mode```
      * ```R2(config-if)#exit```
      * ```R2(config)#interface serial0/0```
      * ```R2(config-if)#ip pim dense-mode```
    * Configure R1 as the receiver:
      * ```R1(config)#interface fastEthernet 0/0```
      * ```R1(config-if)#ip igmp join-group 239.1.1.1```
  * To verify:
    * ```R3#show ip igmp groups 239.1.1.1```
    * ```R4#ping 239.1.1.1 repeat 9999```
    * ```R3#show ip mroute 239.1.1.1``` As you can see R3 is forwarding it towards R2 using PIM sparse mode.
    * ```R2#show ip mroute 239.1.1.1``` As you can see R3 is forwarding it towards R2 using PIM sparse mode.

### Multicast Source Specific Multicast:
  * **PIM Sparse** (receivers require RP to discover new sources) and **PIM Dense** modes using **IGMPv2** are also known as **ASM (Any Source Multicast)**; all sources are accepted.
  * **SSM (Source Specific Multicast)** requires **IGMPv3** and lets us join multicast groups from **specified source addresses**.
  * Besides just joining **any group**, the **receiver** is able to receive the **group** from a specified **source**.
  * When we use **SSM**:
    * **IGMPv3** is used.
    * NO **shared trees** is used. 
    * Only build **SPT**s (**Shortest Path Trees**) towards our **sources**. 
    * **RP**s, **Auto-RP** or **Bootstrap** are not used!
    * Attempt to perform a (*,G) join for any group in SSM range will be dropped!
  * Configuration **R1p0<->p0R2p1<->p0R3**:
    * Enable OSPF and Multicast Routing on all 3 routers:
      * ```ip multicast-routing```
      * ```router ospf 1```
      * ```network 0.0.0.0 255.255.255.255 area 0```
    * enable **PIM sparse-mode** on all 6 interfaces:
      * ```R1,R2,R3# interface fastEthernet 0/<Port NUM>```
      * ```R1,R2,R3# ip pim sparse-mode```
    * Configure SSM on all routers:
      * ```R1,R2,R3# ip pim ssm default```
    * Enable IGMPv3 on all receivers
      * ```R1,R2# interface fastEthernet 0/0```
      * ```R1,R2# ip igmp version 3```

  * To check:
    * Configure R3 to join a multicast group address in the 232.0.0.0/8 range and we’ll specify R1 as the source:
      * ```R3(config)# interface fastEthernet 0/0```
      * ```R3(config-if)# ip igmp join-group 232.1.1.1 source 192.168.12.1```
    * Look at multicast routing table of R2:
      * ```R2# show ip mroute 232.1.1.1```
    * Check IGMP groups overview:
      * ```R3# show ip igmp groups 232.1.1.1 detail``` you should see source address and the “SSM” flag that has been set and it works without RPs, Auto-RP and Bootstrap.

### PIM Accept RP (CISCO's Security Feature):
  * **PIM Accept RP** (security feature) prevents unwanted **RP** or **multicast groups** to become **activate** in the **PIM sparse mode** domain.  
  * By default, an **RP** will accept all **multicast groups** in the **224.0.0.0/4 range** (the entire **class D** range) but can be configured to allow only **PIM Join/Prune messages** towards the **groups** we choose.
  * This feature is not constrained to RP routers only; thus, any PIM enabled router can be configured to reject accept PIM Joins to a particular group only! When this feature is used, it's a good idea to configure it on all PIM enables routers.
  * Configure on R1p0<->p0R2:
    * R1 is the RP.
    * On R1: 
      * configure it as RP:
        * ```R1# ip multicast-routing```
        * ```R1# ip pim rp-address 192.168.12.1``` where 192.168.12.1 is the ip of R1!!!
      * enables PIM Sparce mode:
        * ```R1# interface fastEthernet 0/0```
        * ```  R1# ip pim sparse-mode```
    * On R2:
      * configure R1 as RP (What's the difference??????):
        * ```R2# ip multicast-routing```
        * ```R2# ip pim rp-address 192.168.12.1```
      * enables PIM Sparce mode:
        * ```R2# interface fastEthernet 0/0```
        * ```  R2# ip pim sparse-mode```
    * On R1:
      * configure RP to accept multicast group 239.1.1.1 only:
        * ```R1(config)# ip pim accept-rp 192.168.12.1 GROUPS```
        * ```R1(config)# ip access-list standard GROUPS```
        * ```R1(config-std-nacl)# permit 239.1.1.1```

### PIM Accept Register (CISCO's Security Feature):
  * PIM Accept Register prevents building an SPT (shotest path tree) towards unwanted source by configuring RP to filter cetrain sources. RP sends PIM Register-stop message to the PIM DR thus SPT is not built towards the source!
  * By defaults, PIM Sparse allows all sources to register at the RP. When a source starts sendins multicast traffic, the PIM DR on the segment between the RP and the source forwards a PIM Register message (contains original multicast packet, the IP of source and destination multicast group address) to the RP.
  * Configure R1p0<->p0R2:
    * R1 is the RP and R2 is the source
    * On R1: 
      * configure it as RP:
        * ```R1# ip multicast-routing```
        * ```R1# ip pim rp-address 192.168.12.1``` where 192.168.12.1 is the ip of R1!!!
      * enables PIM Sparce mode:
        * ```R1# interface fastEthernet 0/0```
        * ```  R1# ip pim sparse-mode```
    * On R2: 
      * configure R1 as RP:
        * ```R2# ip multicast-routing```
        * ```R2# ip pim rp-address 192.168.12.1``` where 192.168.12.1 is the ip of R1!!!
      * enables PIM Sparce mode:
        * ```R2# interface fastEthernet 0/0```
        * ```  R2# ip pim sparse-mode```
    * On R1, configure to reject 192.168.12.2 as a source for 239.1.1.1 only (any other destination multicast address will be fine):
      * ```R1(config)#ip pim accept-register list SOURCES```
      * ```R1(config)#ip access-list extended SOURCES```
      * ```R1(config-ext-nacl)#deny ip host 192.168.12.2 host 239.1.1.1```
      * ```R1(config-ext-nacl)#permit ip host 192.168.12.2 any```

### Multicast Auto-RP Mapping Agent behind Spoke:
  * Multicast get tricky when ran over a network like frame-relay.
  * Problem: having a mapping agent behind one of the spokes produces a situation where only the hub router (R1) will receive the auto-rp information from the mapping agent while the other spokes (R2 and R3) do not receive this info.
  * Example: a frame-relay network with R1 hub (configured as RP). The R2 (configured as Mapping Agent) and R3 are spokes. The network is configured as frame-relay point-to-multipoint. The routers believe they have full reachability but in reality there are only two PVCs, this is a classical hub and spoke topology. Each router has a loopback0 interface which is advertised in OSPF for reachability.
    * Problem: the R3 will never receive the information from the Mapping Agent and won’t learn that R1 is the RP.
    * Configuration:
      * R1:
        * enable multicast routing:
          * ```ip multicast-routing```
        * enable sparse-dense mode:
          * ```interface serial 0/0```
          * ```  ip pim sparse-dense-mode```
        * Configure R1 as an RP:
          * ```interface loopback 0```
          * ```  ip pim sparse-dense-mode```
          * ```ip pim send-rp-announce loopback 0 scope 10```
      * R2:
        * enable multicast routing:
          * ```ip multicast-routing```
        * enable sparse-dense mode:
          * ```interface serial 0/0```
          * ```  ip pim sparse-dense-mode```
        * Configure the mapping agent on R2:
          * ```interface loopback 0```
          * ```  ip pim sparse-dense-mode```
          * ```ip pim send-rp-discovery loopback 0 scope 10```
      * R3:
        * enable multicast routing:
          * ```ip multicast-routing```
        * enable sparse-dense mode:
          * ```interface serial 0/0```
          * ```  ip pim sparse-dense-mode```
    * The configuration above will produce the problem described which can BE seen using ```show ip pim rp mapping``` on R3 (R3 does not learn any RP). 
      * The RP receives information from the mapping agent but it’s not forwarding 224.0.1.40 out of its interfaces. Since R1 is the hub router it will not forward traffic out of the same interface to other spoke routers(split horizon rule).
      * Running ```R1# show ip pim neighbor``` shows that R1 learned about R2 and R3 PIM Neighbors
      * Running ```R1# show ip pim neighbor``` confirms that R1 is the Auto-RP.
      * Running ```R2# show ip pim rp mapping``` confirms that R2 is an RP-Mapping Agent and R1 is discovered by R2 to be an RP.
      * Running 'R2# show ip mroute 224.0.1.39``` confirms that R2received information from RP since the 1.1.1.1 IP of the RP's loopback interface is listed as source for (1.1.1.1, 224.0.1.39)
      * Running 'R2# show ip mroute 224.0.1.40``` confirms that R2 Mapping Agent is advertising RP-to-Group information towards 224.0.1.40  since Incoming Interface (2.2.2.2, 224.0.1.40) is listed as the source where 2.2.2.2 is the loopback interface of R2.
      * Running ```R1#show ip mroute 224.0.1.40``` reveals the issue where **Outgoing Interface List: Null** indicates that RP is not forwarding 224.0.1.40 out of its interfaces.
      * Running ```R3#show ip mroute 224.0.1.40``` confirms that R3 d.n. receive RP-to-Group information from 224.0.1.40 and does not learn any RPs as a result!
    * Possible **Solutions**:
      * Use sub-interfaces instead of the point-to-multipoint interfaces; which allows the hub router to forward multicast to all spoke routers since we are using different interfaces to send and receive traffic.
      * Make sure Mapping Agent is not behind a spoke router by moving MA to a router above the hub router.
      * Create a tunnel between the spoke routers so that they can learn directly from each other.
    * Let's create a tunnel between R2 and R3 so R3 can learn from MA:
      * R2:
        * ```interface tunnel 0```
        * ``` tunnel source loopback 0```
        * ``` tunnel destination 3.3.3.3```
        * ``` ip address 192.168.23.2 255.255.255.0```
        * ```  ip pim sparse-dense-mode```
      * R3:
        * ```interface tunnel 0```
        * ``` tunnel source loopback 0```
        * ``` tunnel destination 2.2.2.2```
        * ``` ip address 192.168.23.3 255.255.255.0```
        * ```  ip pim sparse-dense-mode```
  * Note: 
    * **route caching** may have to be disables for themulticast debug information to be shown ```no ip mroute-cache```
    * RPF errors can be caught using ```show ip rpf 2.2.2.2
    * 
### Debug IGMP Snooping:
  debug ip igmp snooping 239.1.1.1
  debug ip igmp snooping vlan
  debug ip igmp interface
  debug ip igmp

### Static IGMP:
  configure terminal
  Switch(configure)# ip igmp snooping                         <- this step is probably not needed.
  Switch(config-vlan-config)# vlan configuration <vlan id>    <- This is it, this step was nowhere to be found
  ip igmp snooping static-group 224.20.1.3 interface Eth1/6

Solution to this problem is to configure the IGMP Snooping Version 2 instead of Version 3 on the CISCO Switches:
  Switch# configure
  Switch(configure)# vlan configure <vlan id>
  Switch(config-vlan-config)# ip igmp snooping version 2


  show ip igmp snooping groups
  show ip igmp snooping querier

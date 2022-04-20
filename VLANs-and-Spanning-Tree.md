### Sources:
- [NetworkLessons: Introduction to VLANs](https://www.youtube.com/watch?v=RVNtWjwBNsc)
- [NetworkLessons: Introduction to VTP (VLAN Trunking Protocol)](https://www.youtube.com/watch?v=yrgaBnc1Xig)
- [NetworkLessons: 802.1Q Encapsulation Explained](https://www.youtube.com/watch?v=r3x-Yd3dSDM)
- [NetworkLessons: Per VLAN Spanning Tree (PVST)](https://www.youtube.com/watch?v=62lrGVbWpnM)
- [NetworkLessons: Introduction to Spanning-Tree](https://www.youtube.com/watch?v=wOsbtA4Hx04)
- [NetworkLessons: Spanning Tree Port States](https://www.youtube.com/watch?v=b66jsBbLAxc)
- [NetworkLessons: Voice VLAN: Configuration](https://www.youtube.com/watch?v=kC4ujdOTDfE)
- [professormesser: VLANs](https://www.youtube.com/c/professormesser/search?query=VLAN)

### Ingress/Egress per port configuration:
**Ingress**:
  * **Ingress Untagged** (same as **NativeVLAN**: incoming untagged packets on this port routed to the specified VLAN): For selected port, **Ingress Untagged** specifies the **VLAN** to which to forward **__Incoming Untagged Packets__**. Tells the switch to which VLAN an incoming untagged packet belongs.
  * **Ingress Tagged** (incoming tagged packets routed to this VLAN; **__this configuration does not exist__**): if it comes tagged and the port configured to the tagged vlan, it will forward the tagged packet to the specified vlan. Otherwise, it drops the packet.

**Egress**:
  * **Egress Untagged** (outgoing packets from this VLAN will be untagged): for each port you can select one VLAN whose outgoing packets on the port are not tagged (e.g. because the host doesn't support it, or only one VLAN is required for example for a PC, printer, etc.) ;
  * **Egress Tagged**(outgoing tagged packets on this port from the specified VLANs will be tagged): You have to tell the switch which VLANs to make available on the port and if more than one, all but one (Native) have to be tagged anyway.

### VLANs:
1. VLAN info saved in **flash:vlan.dat** and this file can be deleted using **delete flash:vlan.dat** command.
1. Show detail vlan info:

    ```
    show vlan   #shows interfaces in access mode
    show vlan id 30
    show interface Eth1/49 switchport
    show interface trunk vlan 30
    show interface Eth1/49 trunk
    ```
1. Creating a VLAN:

    ```
    switch# configure terminal
    switch(config)# vlan <vlan_number>
                    vlan 4
    switch(config-vlan)# name EngineeringPCs
    ```
1. Deleting a VLAN:

    ```
    switch# configure terminal  
    switch(config)# no vlan <vlan_number>
                    no vlan 
    ```
1. Configuring VLAN:

    ```
    switch# configure terminal
    switch(config)# vlan <vlan_number>
                    vlan 4
    switch(config-vlan)# name <name>
    switch(config-vlan)# state active|suspended
                       state active
    ```
    1. Adding an **access port** (Single VLAN on a port) to a created VLAN:

        ```
        switch(config-if)# show interface Eth1/49 switchport
        
        switch# configure terminal 
        switch(config)# interface ethernet Eth1/49
        switch(config-if)# switchport mode access #configure the interface as access port
        switch(config-if)# switchport access vlan 50
        
        switch(config-if)# show interface Eth1/49
        switch(config-if)# show interface Eth1/49 switchport
        ```
    1. Adding **trunk port** (Multiple VLANs on a single port) there are 2 trunking protocols: **802.1Q** and CISCO's **ISL**):  

        ```
        switch(config)#show interfaces eth1/49 switchport
        
        switch(config)# interface ethernet eth1/49
        switch(config-if)# switchport trunk encapsulation dot1q
        switch(config-if)# switchport mode trunk #configure the interface as trunk port
        switch(config-if)# switchport trunk native vlan 50
        switch(config-if)# switchport trunk allowed vlan 60
        
        Optionally configure to tag native VLANs: 
        switch(config)# vlan dot1q tag native 
        
        Optionally disable Negotiation of Trunking: 
        switch(config-if)#switchport nonegotiate
        
        switch(config-if)# show interface Eth1/49
        switch(config)#show interfaces eth1/49 switchport
        switch(config)#show interface eth1/49 trunk # shows interfaces in trunk mode
        ```
1. Removing port from a VLAN:

    ```
    switch# configure terminal 
    switch(config)# interface ethernet <slot/port>
                    interface ethernet 1/6
    switch(config-if)# no switchport access vlan <vlan_number>
                       no switchport access vlan 4
    ```
1. Pring spanning tree config:
    ```
    switch# show spanning-tree vlan 40
    ```

### Spanning Tree:

Spanning Tree Types:
  * Spanning Tree protocol runs on our switches to solve network topology loops.
  * Spanning Tree protocol resolves loop by blocking redundant interfaces.
  * **CST** (Common Spanning-Tree; old): Calculate a single spanning tree for all VLANs.
  * **PVST** (Per VLAN Spanning-Tree; Cisco default) is the default Spanning Tree Protocol version on CISCO switches.

### Spanning Tree Protocolas:
  * **BPDU** (Bridge Protocol Data Unit) : special frame originated from the **root switch** containing **MAC** and **Priority** which switches forward down to achieve a Spanning Tree network configuration.
    * **TCN** (Topology Change Notificatio; to root): 
      * special message switch advertises upstream towards the root to notify about topology change. 
      * Without this message, switches unaware of topology change will continue forwarding packets to the path that was broken.
      * With this message received, each switch reduces its **Aging Time** from 300 sec to 15 sec for the **MAC Address Table** ```show mac address-table interface aging-time```. If a switch has another port on the same VLAN in ALT mode, it will switch it to FWD mode!
      * ```debug spanning-tree events```
    * **TCA** (topology change Acknowledgement): sent from the root to the non-root switch which originated the TCN.
    * **TC** (topology change): 
      * sent from the root to all non-roots via both **forwarding** and **blocked** ports!
      * notifies about topology change. 
      * The rest of the switches on the network that receive **TC** will reduce **Aging Time** of the **MAC Address Table** from __300 sec to 15 secs__, and will flush their **MAC Address Tables**.
  * **Bridge ID**: The **MAC Address** and **Priority** make up the **Bridge ID**. Bridge ID determines which switch will be the **ROOT** and which switch will be **NON-ROOT**.
    * **Bridge ID=MAC + Bridge Priority** where __**LOWER** is wins the **root battle**__. First the Bridge Priorities of 2 switches are compared, if equal, the MACs are compared.

        |  PBDU Packet: |  |  |  |  |  |  |  |  |  |  |  |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | Prot ID | Prot Ver ID  |  PBDU Type  |  Flags  |  Root ID  |  Root Path Cost  |  Bridge ID  |  Port ID  |  Message Age  |  Max Age  |  Hello Time  |  Fwd Delay  |

### Spanning Tree Interface States:
  * **Blocking State**: interface does not forward Ethernet Frames, nor it tries to Learn MAC Addresses.
  * **Listening State (15 sec)**: 
    * Only **ROOT** or **Designated Port** will move to the listening state. 
    * No data transmission occures. 
    * The **Non-Designated** port will stay in the blocking state. 
  * **Learning State (15 sec)**: 
    * Ethernet Frames are processed using **Source MACs** to fill the **mac-address-table** (access list) but the frames are **__NOT FORWARDED__**.
  * **Forwarding State**: The Ethernet Frames are forwarded and data transmission established


  * **Hello Time 2 sec**: means **BPDU** is sent every 2 seconds.
  * **Max Age 20 sec** means if **BPDU** is not received for 20 seconds, something must've changes in the network and the network topology needs to be checked.
  * **Forward Delay 15 sec** means the **Listening State** and the **Learning State** lasts for 15 seconds by default.

  * When you bring a port up, the port goes thru the next state (during which Spanning Tree protocol determines the state of the port):

    |  State: | Forward Frames: | Learn MAC Addresses | Duration |
    | --- | --- | --- | --- |
    |  Blocking  |  No  |  No  |  20 sec (max age?)  |
    |  Listening  |  No  |  No  |  15 sec (Forward Delay)  |
    |  Learning  |  No  |  Yes  |  15 sec (Forward Delay)  |
    |  Forwarding  |  Yes  |  Yes  |  -  |

### Spanning Tree Port Role:
  * **Designated Port (D)** is the **Forwarding Port**
  * **Root Port (R)** is the port facing the **Root Switch** 
  * **Alternate Port (A)** is the port blocked by spanning tree protocol.
    * When redundant connection is determined between two switches (let's say Switch A and Switch B), the connection has to be dropped by putting either the Switch A's port or Switch B's port into the **Alternate Port** state. The switch with the lower **Bridge ID** will block its port. 
    * Sometimes Alternate Port is called **ND (Non Designated)**
  * **Root Bridge** has all ports in **designated** Role (forwarding)
  * **NON-ROOT Bridge** has at least 1 port in **Root** Role. 
    * The **Root Port** on a switch is the port facing the **Root Switch**
    * The **Root Port** is shortest path to the **Root Switch**.

  * Cost Calculation:

    |  Bandwidth: |  Cost:  |
    | --- | --- |
    |  10 Mbit    |  100  |
    |  100 Mbit   |  19   |
    |  1000 Mbit  |  4    |

    ```
    show spanning-tree
      Priority: as explaind in Bridge ID
      MAC: is the mac address of the port.
      Cost: 37 the cost of reaching the root bridge from this switch's perspective.
      Port: 37 (Eth0/5) specifies the cost again and the port used to reach the Root Switch.
      Bridge ID Priority: 35687 (priority 35686 sys-id-ext 40) where first numeral is the actual priority used and obtained by adding the vlan number 40 to the configured priority 35686 (35687=35686+40).
  
    show spanning-tree vlan 31
    debug spanning-tree events
  
    show mac address-table
    show mac address-table dynamic #shows table of learned MACs
    show mac address-table interface aging-time #shows how long learned MAC is stored in the table!
    show mac address-table interface Eth1/6
    ```
### Port Fast:
  * Cisco proprietary solution to deal with **spanning-tree topology changes**.
  * **Portfast** does two things for us:
    * Interfaces with **portfast** enabled that come up will __go to forwarding mode immediately__, the interface will __skip the **listening** and **learning states**__.
    * A switch will __never__ generate a **topology change notification (TCN)** (like after disconnecting the cable or downing a port) for an interface that has **portfast** enabled.
  * Good to enable **portfast** on interfaces that are connected to **hosts**.
  * Do __**NOT**__ enable **portfast** on an interface to another **hub** or **switch**.

    ```
    sw1(configure)# interface Eth1/6
    sw1(configure-if)# spanning-tree portfast
  
    sw1(configure)# spanning-tree portfast default #enable portfast globally for interfaces running in access mode
  
    sw1# debug spanning-tree events
    sw1# show spanning-tree detail
    ```

### Rapid Spanning Tree Protocol (RSTP):
  * is an evolution of the original (classic) spanning tree protocol.
  * Only has __3 port states__:
    * **Discarding**: combined the blocking and listening port states as the one state.
    * **Learning**
    * **Forwarding**

        |  Port States |  |  |  |
        | --- | --- | --- | --- |
        |  Classic State:  |  Rapid State:   |  Port Active in Topology:  |  Learn MAC Addresses  |
        |  Blocking  |  Discarding  |  No  |  No  |
        |  Listening  |  Discarding  |  Yes for Classic, No for Rapid  |  No  |
        |  Learning  |  Learning  |  Yes  |  Yes  |
        |  Forwarding  |  Forwarding  |  Yes  |  Yes  |

  * Spanning Tree **Port Role** (one new **role** called "**BACK UP**"):
    * **Designated Port (D)** is the **Forwarding Port**
    * **Root Port (R)** is the port facing the **Root Switch** 
    * **Alternate Port (A)** is the port blocked by spanning tree protocol.
    * __NEW__ **Backup Port (B)**: when a switch receives its own **BPDU**s on 2 or more **interfaces**, it knows both **interfaces** are on the same **network segment**. Thus, **RSTP** configures the redundant connection on the same **segment** as a **Back Up port**.
  * RSTP's PBDUs:
    * The **Flag** fields of the **RSTP BPDU Packet**  have 5 additional **subfields** (the new **PBDU** is called **Version 2 BPDU**):
      * **Flags.TopologyChange**: same as **Classic STP BPDU**.
      * __NEW__ **Flags.Proposal**:
      * __NEW__ **Flags.PortRole**:
        * **Unknown**
        * **Alternate/Backup port**.
        * **Root Port**.
        * **Designated port**.
      * __NEW__ **Flags.Learning**:
      * __NEW__ **Flags.Forwarding**:
      * __NEW__ **Flags.Agreement**:
      * **Flags.TopologyChangeACK**: same as **Classic STP BPDU**.
    * Switches running the old version of spanning-tree will __drop__ this new BPDU version (rapid spanning-tree and the old spanning are compatible; but Rapid spanning-tree has a way of dealing with switches running the older spanning-tree version.).
    * **BPDU**s now sent every **hello time**.
      * Only the **root bridge** generated **BPDU**s in the **classic spanning-tree** and those were relayed by the **non-root switches** if they received it on their **root port**.
      * On **RSTP**, __all switches__ generate **BPDU**s every __2 seconds__ (**hello time**).
    * **BPDUs max age timer**:
      * The **classic spanning-tree** uses a **max age timer** (20 seconds) for **BPDU**s before they are __discarded__; where rapid spanning-tree works differently! 
      * **RSTP BPDU**s are used as a **keep-alive mechanism** similar to **OSPF** or **EIGRP** protocols. If a switch misses __3 **BPDU**s__ from a neighbor switch, it will assume connectivity to this switch has been lost and it will remove all **MAC addresses** immediately.
    * **Inferior BPDUs**:
      * The **classic spanning** tree __ignores__ **inferior BPDU**s.
      * **Rapid spanning tree** will __accept__ **inferior BPDU**s.
    * **Transition Speed**:
      * The **classic spanning tree** was based on __timers__. The **classic spanning tree** had to walk through the **listening** and **learning states** before it would move an interface to the **forwarding state**, this took __30 seconds__ with the __default timers__.
      * __Rapid spanning tree__ does __NOT__ use **timers** to decide whether an interface can move to the **forwarding state** or not. It will use a **negotiation mechanism** a.k.a **Sync Mechanism** (**sync** = **proposal BPDU**, **agreement BPDU**). 
        * **Sync**: When **RSTP** connection between 2 switches (let's say **switch A** and **switch B**) is brought up :
          - the 2 switches both __block__ their **non-edge designated ports**.
          - the link between the 2 switches goes into **forwarding state** to allow communication between the 2 switches for configuration purposes.
          - once **switch A** and **Switch B** agree that **switch A** is the **root** and switch B is **non-root**, **switch A** to **switch B** configuration is complete.
          - assuming the **root role**, the **switch B** repeats steps 1-3 with the interfaces it has previously blocked.
        * **Sync Mechanism** in detail:
          - The just brought up interfaces between **switch A** and **switch B** are __blocked__ until they receive each others **BPDU**s.
          - Based on each other's **BPDU**s (**Bridge ID**s), **switch A** assumes a **root role** and **switch B** assumes a **forwarding role**.
          - The **Switch A** sends the **BPDU** with **proposal bit** __set__ - **sync mechanism** starts.
          - The **Switch B** blocks all **non-edge** interfaces and starts **synchronization** thru the just blocked interfaces (non root interfaces, aka designated interfaces).
          - The **Switch B** let's **Switch A** know (by sending a copy of **proposal BPDU** but with the **Agreement Bit** __set__ and **Proposal Bit** __unset__) that it started **synchronization** thru its **forwarding interfaces**.
          - The **Switch A** to **Switch B** link is now a **forwarding port**.
          - The steps above continue between **switch B** and it's **forwarding interfaces**.
    * **Port Fast** and **Edge port**:
      * **Classic Spanning Tree** calls it **Port Fast**.
      * **RSTP** calls it **Edge Port**!
    * **RSTP** uses **UpLinkFast** (when **root port** is lost, the **alternate port** is put in **forwarding** __immediately__!!!) by default while **Classic Spanning Tree** requires you to configure the **UpLinkFast** manually.
      * since **Classic Spanning Tree** requires **multicast frames** to update the **MAC Addresses tables**; the **RSTP** does __NOT__ need this anymore!
      * A **Link Failure**:
        * Causes **Classic Spanning Tree** to trigger a **topology change**.
        * In **Rapid Spanning Tree**, the **link failure** triggers a topology change only when occurs on **__NON__-Edge** Interfaces. When triggered, these happens:
          * The **topology change while timer** is started with the __twice__ the **hello time** for all **__NON__-Edge designated** and **root ports**.
          * The **MAC Address Table entries** that are learned on these **designated** and **root ports** is flushed.
          * As long as the **topology change while timer** is active, the topology change bit will remain set on the BPDUs sent out of these ports and the root port!
        * When a neighbor receives **BPDUs** with the **Topology Change Bit** set:
          * All the **MAC Address Table** entries are cleared for all interfaces except the one the **BPDU** is received from!.
          * It starts the **topology change while timer** and starts sending **BPDU**s on all **designated ports** and **root port** with the **topology change bit** set.
        * Thus, instead of sending **topology change BPDU** back to the root, it's flooded throughout the network.
        * Compatibility, when **Rapid Spanning Tree** switch talks to **Classic Spanning Tree** switch, it all default to slower **Classing** one and all the **Rapid** features are gone. 

### Multiple Spanning Tree (MST):
  * Default Spanning Tree is either of these 2:
    * **PVST+** 
    * **RapidPVST+**
  * In **PVST+** and **RapidPVST+** a single Spanning Tree Instance is run per VLAN (3 VLANs (let's say VLAN1, VLAN2 and VLAN3 will require 3 instances of a Spanning Tree which require 3 calculations performed by each root switch - resource consuming!).
  * MST (Multiple Spanning Tree) solves the problem above by calculating a single spanning tree per a group of VLANs (it's like a VLAN of VLANs; grouping VLANs under a single Spanning Tree Region!).
    * MST runs the **Rapid Spanning Tree** (withing a given region) as its **Internal Spanning Tree**.
    * **Instances**: 
      * a group of VLANs with a __single__ **spanning tree**.
      * **Instance 0** is the __default__ **instance** used to run the **IST (Internal Spanning Tree; The IST instance is simply an RSTP instance that extends the CST inside the MST region)**.
        * MST must be able to interact with 802.1q-based networks, because 802.1q is another IEEE standard. For 802.1q, a bridged network only implements a single spanning tree (CST).
    * **Regions**: when two switches have the same __**attributes**__, their __**instances**__ bind into a single __**region**__ where each __**region**__ has a **__single__ spanning tree**:
        * **sw1:instance1 + sw2:instance1 + ... swN:instance1 = region A**
        * **sw1:instance2 + sw2:instance2 + ... swN:instance2 = region B**
    * **Attributes**: switches with the same attributes are in the same regions. This requires
      * **MST Name** __matched__: can be whatever you wish it to be.
      * **Revision Number** __matched__: can be whatever you wish it to be; change it whenever you alter configuration to keep a track of it!
      * **Instance to VLAN** Mapping Table __matched__: VLANs assigned to the same **instance** are considered to be in the same group and have at least one **IST** (**Internal Spanning Tree**; **instance 0** by defaut; CIST (Common Internal Spanning Tree) configuring the network topology. This means **Instances** that are named the same must have the same **VLAN**s assigned to them!
    * If **attributes** on a **sw3** are not the same as the **attributes** of the **sw1** and **sw2** (**sw1** and **sw2** within the same **Region A**; **sw1** and **sw2** must have same **attributes**), the **sw3** is considered to be out of **region A**, and may as well be withing another region (let's say **region B**; with **attributes** that differ from **region A**) or even use another version of **spanning tree**!
    * If **sw3** run **non-MST Protocol**, the **region A** (**sw1** and **sw2**) **MST** will only advertise **BPDU**s from the **IST** to the outside world. We won’t see any information from **instance 2** or **instance 3** on **sw3**!
      * **MST** hides the details of what is going on inside a **region** to any **STP topology** outside of that **region**.
      * **MST** accomplishes the above by using the **Virtual Bridge** to represent the entire **MST Region** as one giant switch to an outside **STP topology**.
      * **MST** uses **"Instance 0"** for the mechanics of this **Virtual Bridge** interaction with an external **STP domain**.
      * **MST** uses the best **Bridge ID** of __any__ switch within its **region** as its __**Virtual Bridge ID**__.
      * The **sw3** thinks of **Region A** as a __one big switch__.
    * Get commands:
      * ```show spanning-tree mst```
      * ```show spanning-tree mst 1```
      * ```show spanning-tree mst configuration```
    * Set Commands:
      * ```spanning-tree mst configuration```
        * ```name poop```
        * ```revision 1```
        * ```instance 1 vlan 10,20,30```
      * ```configure```
        * ```spanning tree mst 0 priority 4096```
        * ```spanning tree mode mst```

```
  show spanning-tree summary #check the mode field!
  show spanning-tree mst
  show spanning-tree mst configuration
  spanning-tree mode < pvst | rapid-pvst | mst >
  show spanning-tree mst
  show spanning-tree mst configuration

  sw1(config)# spanning-tree mst configuration
  sw1(config)# name NetworkLessons
  sw1(config)# revision 1
  sw1(config)# instance 2 vlan  2,3
  sw1(config)# instance 3 vlan  4,5
  SW1(config)# spanning-tree mst 0 priority 4096
  sw1(config)# exit
  
  sw2(config)# spanning-tree mst configuration
  sw2(config)# name NetworkLessons
  sw2(config)# revision 1
  sw2(config)# instance 1 vlan  2,3
  sw2(config)# instance 2 vlan  4,5
  SW1(config)# spanning-tree mst 1 priority 4096
  sw2(config)# exit
  
  sw3(config)# spanning-tree mst configuration
  sw3(config)# name NetworkLessons
  sw3(config)# revision 1
  sw3(config)# instance 2 vlan  2,3
  sw3(config)# instance 2 vlan  4,5
  SW1(config)# spanning-tree mst 2 priority 4096
  sw3(config)# exit
  
  show spanning-tree mst
  show spanning-tree mst 0
  show spanning-tree mst 1
  show spanning-tree mst 2
  show spanning-tree mst configuration
```

### Spanning-Tree BPDUGuard:
  * Helps you protect your spanning-tree topology from **hostile root** (this **hostile root** sends **PBDU**s to become a **root**) by blocking this hostile **BPDU**s.
  * **BPDUguard**: puts the interface into **err-disable mode** if **BPDU**s are received on the interface with the **__BPDUguard configured__**.
  * __Never__ configure **BPDUguard** on an interface between **switches**; you should configure **BPDUguard** on the **interfaces** in **access mode** that connect to computers (**edge ports**).
  * To enable BPDUguard on an interface:
    * ```Switch(config)# interface fa0/16```
    * ```Switch(config-if)# spanning-tree bpduguard enable```
  * To __globally activate BPDUguard__ on all interfaces that have portfast enabled:
    * ```Switch(config)# spanning-tree portfast bpduguard```
  * To __globally enable port past__ on all interfaces running in **access mode**:
    * ```Switch(config)# spanning-tree portfast default```
  * Show info:
    * ```Switch()# show spanning-tree summary```

### Spanning-Tree BPDUFilter:
  * The difference between **BPDUguard** and **BPDUFilter**:
    * The **BPDUguard** will put the interface that it receives the **BPDU**s on into the **err-disable mode**.
    * The **BPDUFilter** does __NOT__ put the **interface** into the **err-disable mode** but __filters off__ the **BPDU**s without any notification instead (**BPDUguard is preferred over BPDUFilter**).
  * **BPDUFilter** can be configured globally or per interface:
    * **Global BPDUFilter** (all portfast interfaces): if BPDUFilter is enabled globally, then any interface with portfast enabled will nost send/received any PBDUs. If BPDU is received on a portfast enabled interface, interface loses its portfast status, BPDU filtering gets disabled and the interface acts as normal interface (not good from security state point!).
    * **Per Interface BPDUFilter**: If **BPDUFilter** is enabled per **Interface**, the interface will ignore incoming **PBDU**s and it will not send any **BPDU**s. Equivalent to disabling STP!
  * __Never__ configure it on Switch to Switch interfaces. Only configure it on __access mode interfaces to hosts__!
  * Per Interface Configuration (stops sending PBDUs and ignores recieved BPDUs):
    * ```(config)#interface fa0/16```
    * ```(config-if)#spanning-tree portfast trunk```
    * ```(config-if)#spanning-tree bpdufilter enable```
  * Global Configuration (all portfast):
    * ```(config)# spanning-tree portfast bpdufilter default```

### Spanning-Tree RootGuard:
  * RootGuard prevents a switch on a certain interface from becoming a root bridge. 
  * BPDUs are sent and processed normally but if a switch suddenly sends a BPDU with a superior bridge ID you won’t accept it as the root bridge.
  * Normally a switch with the best Bridge ID would become the root bridge, but if it's connected on an interface with the RootGuard enabled, it will not become a root switch.
  * Configuration:
    * ```(config)# interface fa0/16```
    * ```(config-if)# spanning-tree guard root```
  * Verify:
    * ```(config-if)# show spanning-tree inconsistentports```

### Spanning-Tree LoopGuard and UDLD:
  * If one of the two fiber cables (transmit or receive) fails, a **unidirectional link failure** occurs which causes **__spanning tree loops__**.
  * The two protocols that can take care of the problem above:
    * **LoopGuard**
    * **UDLD (Uni-Directional Link Detection)**
  * The **Looguard**:
    * Operates on the **PBDU level**.
    * When a switch is sending but not receiving **BPDU**s on the **interface**(normally interface sends and receives BPDUs), **LoopGuard** will place the interface in the **loop-inconsistent state** and block all traffic.
    * To configure loopguard globally:
      * ```(config)# spanning-tree loopguard default```
  * The UDLD:
    * Operates as Layer 2 protocol like a keepalive mechanism by using the proprietary MAC Address **01:00:0C:CC:CC:CC**. 
      * As long as you sends **Hello Messages** and receive them, life is good.
      * If you send **Hello Messages** but don't receive them, something went wrong.
    * The **globally** configured **UDLD** activates **UDLD** on __fiber links only__!
    * The two options for UDLD:
      * **Normal** (default; informs you, but does not prevent loops): when something goes wrong, the port is marked as undetermined, but interface is not shut down.
      * **Aggressive** (__better than normal__): when something goes wrong, the interface will send **UDLD** frame 8 times in a second. If the neighbor does not respond, the interface is put into **err-disable mode**.
      * Configure UDLD:
        * ```(config)# interface fa0/16```
        * ```(config-if)# udld port aggressive```
      * Debug:
        * ```# debug udld events```
      * Show:
        * ```# show udld fastEthernet 0/16```

|  |  LoopGuard  |  UDLD  |
| --- | --- | --- |
|  Configuration  |  Global/per port  |  Global for fiber/per port  |
|  Per VLAN?  |  Yes  |  No, per port  |
|  Autorecovery?  |  Yes  |  Yes – requires err-disable timeout.  |
|  Protection against STP failures because of unidirectional link failures?  |  Yes - need to enable it on all root and alternate ports  |  Yes – need to enable it on all interfaces  |
|  Protection against STP failures because no BPDUs are sent?  |  Yes  |  No  |
|  Protection against miswiring?  |  No  |  Yes  |

### Spanning-Tree UplinkFast:
  * **Uplinkfast** was created to improve the convergence time of the **Spanning Tree**.
  * Remember that **BPDU**s are originated from the **root bridge**. If a switch received **BPDU**s on a given **interface**, it means the **switch** can reach the **root bridge** via that **interface**.
  * The interface goes thru Listening (+15 sec) and Learning (+15) state to end up in the forward state (thus it takes 30 secs to get to forwarding state).
  * When **uplinkfast** is enabled, a non-designated (blocked/redundant) port will go to forwarding state immediately if the root port fails. Instead of 30 seconds downtime connectivity is restored immediately.
  * UplinkFast is useful but it will cause a problem with our MAC address tables: ```show mac address-table dynamic```
  * Once a switch fails over to use its non-designated port it will create a dummy multicast frame. The source MAC address of this Ethernet Frame will be all the MAC addresses that it has in its MAC address table. The destination multicast address is a proprietary Cisco MAC address. This multicast frame will be flooded to all other switches so they can update their MAC address tables right away. The day is saved!
  * 
  * To enable UplinkFast:
    * Globally:```(config)# spanning-tree uplinkfast```
    * Per Interface: ```(config-if)# uplinkfast```
  * ```debug spanning-tree events```

### Spanning-Tree Backbone Fast:
  * used to recover from an indirect link failure. Sw1 is root, Sw2 loses the links to Sw1 and assumes the role of the root, Sw3 has links to Sw1 and Sw2 and sees that Sw2's BPDUs are inferior to the Sw1's PBDUs. Sw3 will forward Sw1's BPDUs to Sw2.
  * Without backbone fast, spanning-tree discards the inferior BPDUs that a switch received and it will have to wait till the max age timer expires (20 seconds).
  * If we enable backbone fast, the switch will skip the max age timer so we can save 20 seconds of time and will forward ROOT's BPDUs to the Sw1 immediately.
  * Once Sw3 receives inferior BPDUs, the Sw3 will send RLQ (Root Link Query) to the Sw1 (Root Switch) to see if the root switch is still available.
  * Once Sw1 responds to RLQ, Sw3 know that Sw1 is still the root. Sw3 will skip max age timer on the interface to Sw2 and will go straight to Listening and Learning state right away!
  * To enable BackboneFast: ```switch# spanning-tree backbonefast```
  * ```switch# debug spanning-tree backbonefast detail```

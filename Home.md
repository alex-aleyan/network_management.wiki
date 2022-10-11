Cheat sheets on stuff I found online and and www.networklessons.com (<- Highly recommened!)
### Resources:
- https://community.fs.com/blog/layer-2-switch-vs-layer-3-switch-which-one-do-you-need.html#:~:text=The%20layer%202%20and%20Layer,and%20dynamic%20routing%20as%20well.
- [Networklessons](https://www.youtube.com/c/Networklessons)
- [ProfessorMesser](https://www.youtube.com/c/professormesser)
    - [Network Troubleshooting Methodology](https://www.youtube.com/watch?v=L-hlrK9Dq7I)
- [System Engineer](https://www.youtube.com/channel/UCYXeWsTEK__JdAMds-_i6tA)](https://www.youtube.com/playlist?list=PLcxPetO_cDzvtZpI-zjKKsc1LZ7K_fDuC)
- [Practical Networking YouTube](https://www.youtube.com/channel/UCKmU-GKiukM8LYjkJFb8oBQ)
    - [Networking Fundamentals Playlist](https://www.youtube.com/playlist?list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi)
    - [Dynamic Routing Protocols](https://www.youtube.com/watch?v=KjNYEzEBRD8)
    - [Route Precedence -- How does a Router choose a path when multiple paths exist?](https://www.youtube.com/watch?v=PDcwijVC4XE)
    - [How Data moves through a Network](https://www.youtube.com/watch?v=rYodcvhh7b8)
    - [How Data moves through the Internet](https://www.youtube.com/watch?v=YJGGYKAV4pA)
    - [CISCO Packet Tracer example](https://www.youtube.com/watch?v=iHioYYvQIMU&list=PLIFyRwBY_4bRmOsO1EIPOIC3T5HLvz2_6)
- [NetworkChuck](https://www.youtube.com/c/NetworkChuck)
- [NetworkEngineerPro](https://www.youtube.com/c/NetworkEngineerPro)
- [Networking Protocol Sequence Diagrams](https://www.eventhelix.com/networking/)
- CISCO shell commands:
    - https://www.cisco.com/c/en/us/td/docs/server_nw_virtual/2-5_release/command_reference/show.html#wp1120849
    - https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.pdf
    - https://www.cisco.com/c/en/us/td/docs/ios/lanswitch/command/reference/lsw_book.pdf
    - https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/12-2_20_se/command/reference/3560cr/intro.pdf
### Tools:
- Lab Emulation Tools:
    - CISCO Packet Tracer.
        - https://learningnetwork.cisco.com/s/packet-tracer-alternative-lab-solutions
        - https://learningnetworkstore.cisco.com/cisco-modeling-labs-personal/cisco-modeling-labs-personal/CML-PERSONAL.html
        - https://developer.cisco.com/docs/modeling-labs/
        - https://developer.cisco.com/docs/modeling-labs/#!cml-quick-start-guide/installing-cml
        - https://developer.cisco.com/docs/modeling-labs/#!cml-users-guide
        - https://www.netacad.com/courses/packet-tracer
            - https://skillsforall.com/course/getting-started-cisco-packet-tracer?utm_source=netacad.com&utm_medium=referral&utm_campaign=packet-tracer&userLang=en-US&userlogin=0
    - Cisco Modeling Labs
- https://statics.teams.cdn.office.net/evergreen-assets/safelinks/1/atp-safelinks.html
    - https://forge.kmi.open.ac.uk/pt/app/default.html#/s/BETXxDGnSiKxwd5cNKdb4A--
## Network Overview
(λ , ɣ, μ, σ , α )

### Layered Architecture (Protocol Stack)
1. Layers:
    1. **Link**/MAC/Ethernet **Layer**.
    1. **Network**/Internet/IP **Layer**.
    1. **Transport**/TCP|UDP/Port **Layer**.
    1. **Application** **Layer**.
1. Why layers:
    1. Simplifies design.
    1. Flexibility for evolving protocols at a given layer.
    1. Maintainable at a given level (see b above).
    1. Layers are inter-independent! Thus applications don’t care if phy is rf,copper,fiber.
    1. As a result machines with different architecture and internal protocol implementation, but the same network architectural model can still communicate with each other.
1. Protocol defines:
    1. Data/Packet format (how the data is arranged/laid out in terms of fields)
    1. Expected behavior (handshakes, acks).
    1. Does not define the actual “language”:
        1. Hardware used as a physical medium (can be copper, fiber and so on).
        1. OS can be any (windows, Linux).
        1. Language (C, C++, Python).
1. Communication Software must do:
    1. Transmit/Receive (hardware).
    1. Error Detection (software; FEC, CEC).
    1. Flow control (how about the network's congestion control?).
    1. Routing.
    1. Creating Sessions (transport mechanism for reliability). 
1. Due to points above we have to break the architecture into modules as a stack of protocols: 
    1. **PHY** (**L1**; network modifiable; hardware medium change – wifi to copper ethernet).
    1. **Data Link Layer** (**L2**; hop-to-hop). Receiver checks at this layer:
        1. Are the header and trailer intact (CRC check)?
        1. Does the Destination Address match my address?
        1. Is the address a broadcast address or multicast address I belong to?
        1. network modifiable including MAC Address (MAC is modified as it crosses subnet boundaries via Routers).
    1. **Network Layer** (**L3**; peer-to-peer).
        1. Check the Destination IP Address.
        1. some fields are network modifiable (TTL), but IP addresses won't be touched by the network devices; 
    1. **Transport Layer** (**L4**; end-to-end layer from this layer on; data is not modified by the network).
        1. Check the port number to determine the application/process the packet is destined to, and the transport protocol used (TCP or UDP since TCP/port22 is not the same as UDP/port22).
    1. **Application Layer** (**L5**; starting with the layer 4 here it’s an end to end layer - not modified by the network).

### Circuit Switch vs Packet Switch Network:
1. **Circuit Switch Network** (connection oriented; **tcp**) – like a telephone line Packets arrive in order.
1. **Packet Switch Network** (connectionless; **udp**) – packets arrive out of order.

### Reference Models:
1. **TCP/IP** (used widely in practice since 60’s!).
1. **ISO-OSI** (teaching model; not used in practice).
    1. Driven by telecommunication mentality (connection oriented mentality).
    1. Too many layers.
    1. Really good from academic perspective.
1. What up with UDP/IP? – too simple to care probably.

### Network Components:
1. Host.
1. Repeater.
1. Hub.
1. Switch/Bridge –at least switching (Data Link layers) and Regenerating (Physical Layer).
1. Router/Bridge.
    1. Routing (Network Layer; forwarding means forwarding packets in foreground process; routing means constructing the routing tables in background process).
    1. Switching (Data Link Layer).
    1. Regenerating (Physical Layer).
1. Note: 
    1. remember packets are not broken or reassembled within the network!
    1. Routing and Switching done in Application layer (Routing Protocols are implemented in Application Layer)

### Protocol Headers and Trailer:	 
1. Header carries such info like addresses, sequence numbers, flags, length indicator, etc.
1. Trailer may carry the CRC check appended in Data Link Layer for error detection.
1. Max size of the packet is defined by the Link Layer (1) protocol:
    1. Ethernet=1500
    1. wifi=2500
    1. Gigabit Ethernet JUMBO=8000 bytes

### Physical Layer – Job of the physical layer is to transport bits from A to B.
1. Unit of data here is a bit.
1. Interface specification - type of the connector, number of wires, twists per length.
1. Electrical Specification (modulation, )
    1. Modulation on wifi.
    1. Ethernet - diff Manchester encoding.
    1. NRZ.
    1. Timing
    1. Line idle vs line dead

### Data link Layer (OSI Model) – take the error prone medium and make it appear errorless using protocol application.	 
1. Encapsulates data with the header and the trailer (CRC).
1. Unit of data here is a frame/packet.
1. ISO: Timers.
1. ISO: Can activate/deactivate a link.
1. ISO: Flow control via sliding window size (packets per transaction).

### Network Layer aka IP Layer (OSI Model):
1. Congestion Control – done at Network Layer in OSI Model, but in TCP/IP it’s done in transport layer.
1. Routing and Forwarding (Both OSI and TCP/IP performs Routing and Forwarding in this layer).
1. Connection-less or connection-oriented in OSI; Connectionless only in non-OSI.

### Transport Layer:
1. Only connection-oriented network in OSI model; connection orient TCP, and connection-less UDP.

### Application Layer:
1. Server and Client (becoming unclear).
1. In TCP/IP this layer functions as OSI/s application, presentation and session layers.
1. Examples of TCP/IP Application protocols:
    1. Email (pop, imap, smtp)
    1. Web service (http)
    1. Name resolution (dns)
    1. Real-time transport (rtp/rtcp)

### Physical Layer (1):
- See PHY datasheets.

### Link Layer (2) Protocols:
1. **ARP** – **Address Resolution Protocol** (IP to MAC translation); here is an IP address please tell me the MAC.
1. **NDP** – **Neighbor Discovery Protocol**; gathers local connections’ configuration, domain name servers (DNS), and gateways used to communicate with more distant systems.
1. **OSPF** – **Open Shortest Path First**; an Interior Gateway (see IGP) type of a routine protocol for IP networks operating within a single autonomous system (Corporate Local Area Network); supports CIDR (classless Inter-Domain Routing) addressing model.
1. **Tunnels** – a communication protocol used to encapsulate private network communication for security purpose prior sending the packets across the public network.
1. **PPP** – **Point-to-Point Protocol**.
1. **MAC** - **Media Access Protocol**. Evolution from Point-to-Point communication into **shared media network** a.k.a. **Local Area Network** (**LAN**). How does Ethernet fit here? Is ethernet defined as MAC + Phys Layer? 
1. **DSL** – **Digital Subscriber Line** which provides access to the internet through telephone lines and a modem. 
1. **ISDN** – an **Integrated Services Digital Network** is a circuit-switched telephone network system that transmits both data and voice over a digital line.
1. **FDDI** – **Fiber Distributed Data Interface** is a protocol based on the token ring protocol which uses fiber optic connections in a local area network (LAN) that can extend in range up to 200 kilometers. 
1. **OTN** - **Optical Transport Network** protocol.

### Network Layer / Internet Layer / IP Layer (3) Protocols:
1. **IP** - **Internet Protocol**
1. **ICMP** – **Internet Control Message Protocol**; network devices send error messages to the source IP when network problems prevent delivery of IP Packets.
1. **ECN** – **Explicit Congestion Control** allows end-to-end notification of network congestion without dropping packets
1. **IGMP** – **Internet Group Management Protocol** is a communications protocol used by nodes on the network to join multicast group membership. IGMP enables a node (receiver) to inform a multicast router (IGMP querier) of the node’s intention to receive particular multicast traffic.

### Transport Layer (4) Protocols:
1. **UDP** - **User Datagram Protocol** (connectionless; unreliable; quick – fire and forget):
    1. Packet to Packet route is not guaranteed to be the same.
    1. Packets arrive out of order.
    1. No acks.
1. **TCP** - **Transmission Control Protocol** (connection oriented):
    1. Retransmission: halt everything and retransmit if data gets corrupted/lost.
    1. Connection tear down procedure.
    1. Packet order reconstruction.
1. **SST**
1. **SPX**
1. **SCTP**
1. **RUDP**
1. **RDP**
1. **RPCs**
1. **RSVP** - Resource Reservation Protocol
1. **NORM**
1. **MPTCP**
1. **IL**
1. **FCP**
1. **DCCP**
1. **CUDP**
1. **ATP**

### Application Layer (4) Protocols:
1. **SNMP** – Simple Network Management Protocol which allows to collect network device’s configuration information and to reconfigure the device (similar to how hardware modules are configurable via MM interfaces within a chip).
1. **DNS** – domain name system resolve IP name to IP Address; resolves domain name to an actual IP.
1. **DHCP** – **Dynamic Host Configuration Protocol**. Here is a MAC address, please provide the IP address. A host at startup broadcasts a query containing host's MAC Address (LAN Address) for the server to provide an IP Address (Reverse of ARP)
1. **HTTP** – Hyper Text Transfer Protocol
1. **HTTPS** – Hyper Text Transfer Protocol Secured
1. **BGP** – Border Gateway Protocol designed to exchange.
1. **FTP**
1. **IMAP**
1. **LDAP**
1. **MGCP**
1. **MQTT**
1. **NNTP**
1. **NTP**
1. **POP**
1. **ONC/RPC**
1. **RTP** – Real-time Transport Protocol.
1. **RTSP** – Real-time Streaming Protocol.
1. **RIP** – Routing Information Protocol.
1. **SIP** – Session Initiation Protocol used for initiating, maintaining and terminating real-time sessions for voice, video and messaging applications.
1. **SMTP** – Simple Mail Transfer Protocol
1. **SSH** – Secure Shell.
1. **Telnet**
1. **TLS/SSL**
1. **XMPP**

### TCP/IP Model: Naming & Addressing:
1. MAC (Hardware Address)
    1. Uses 48-bit long (6 bytes; 3 MSBytes are manufacture and 3 LSBytes are the serial).
    1. Tightened to the hardware
    1. Unique and tightened to hardware.
    1. Needed for hop-to-hop packet deliveries.
1. Internet IP Address:
    1. Uses 32-bit (4 bytes) IP Address.
    1. Tightened to Geographical Location for approximate routing; specifies next hop’s internet address (ARP Address Resolution Protocol does the mapping between IP addresses and MAC Address – given IP address ARP will tell you the MAC address of the host)!
    1. Network tightens IP to MAC address and for the final delivery both MAC and IP must match (except private networks?).
    1. Has 2 parts = Network ID + host ID; 192.168.100.100
    1. Routing only cares about Network ID and not host ID; within the internal network the internal routers determine the destination machine based on host ID.
1. Internet IP Names:
    1. Unique for each host.
    1. FQDN (Fully Qualified Domain Name): acadia.villanova.edu; 
    1. user@FQDN: jdoe@rhea.villanova.edu could be an email, ssh, voip, and does not tell you the protocol use and extracted from context (how it’s used within the application the user is running) in userspace before being handled by the application.
    1. Two parts - <hostname>.<domain_name>; example: rhel1.villanova.edu
	
### How Layers/Protocols work together:
1. Router has as many IP Addresses as the number of networks it connects to.
1. Socket = IP & port
	
### Packet Encapsulation: 
1. Promotes layer differentiation/isolation - Layer 1 treats Layer 2 and above as a payload, Layer 2 treats Layer 3 and above as a payload it cannot touch, and so on. Here Layer 3 does not see Layer 2 Headers and also Layer 3 does not touch Layer 2 Header.
1. Virtual Private Network Tunneling (IP-in-IP Encapsulation)
    1. On the way out of the machine at the VPN Router we encrypt the entire packet, encapsulate the packet and attach a new header.
    1. Used both for security via encryption, and IPv4/IPv6 encapsulation to send IPv4 packets over IPv6 backbone network.
    1. As a result, only the VPN router is under attack.
    1. Every Tunnel Encapsulation decrements encapsulated TTL of 1 layer below (but not the deeper layers) by 1.
 
### Summary:
1. Ecnapsulation is key to layering
1. IP allows packet transfer across diverse packets.
1. TCP & UDP provide universal transport services across internet; applications use their services.



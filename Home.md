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

### FIXME:
```
==== NETWORK THEORY (To be completed): ====
computer.howstuffworks.com:

**IP**: Interface Protocol.

**Static IP Address:**
  *The one that you configure yourself by editing your computer's network settings. 
  *Can create network issues if you use it without a good understanding of TCP/IP.
  *to assure that the interface of a given machine has the **IP Address** associated with its internet interface, the provided **IP Address** is "attached" to the machines **Media Access Control Address** (**MAC Address**).

**Dynamic IP Address:**
  ***DHCP**: **D**ynamic **H**ost **C**onfiguration **P**rotocol.
  *assigned by the DHCP, a service running on the network.
  *DHCP typically runs on network hardware such as routers or dedicated DHCP servers.
  *The IP address is only active for a limited time (called lease) and the computer will automatically request a new lease.
  *Dynamic IP Acquisition Process. When you add a computer to a network, that computer uses a four-step process to get an IP address from DHCP:
    * Discover -- The computer sends out a broadcast message on the network, hoping to discover a DHCP service provider.
    * Offer -- Each DHCP provider hears the message, recognizes the unique hardware address of the computer, and sends a message back offering its services to that computer.
    * Request -- The computer selects a DHCP provider from its offerings and then sends a request to that provider asking for an IP address assignment.
    * Acknowledge -- The targeted DHCP provider acknowledges the request and issues an IP address to the computer that doesn't match any other IP addresses currently active on the network.

**IPV6** has 8 16-bit numbers separated by colons. Example: 2001:0cb8:85a3:0000:0000:8a2e:0370:7334 

**IPV4:** consists of 4 8-bit fields which means that each field ranges from 0 through 255 since 2^8=256. The **I**nternet **A**ssigned **N**umbers **A**uthority (**IANA**) IP reservations:
  *0.0.0.0 -- This represents the default network, which is the abstract concept of just being connected to a TCP/IP network.
  *255.255.255.255 -- This address is reserved for network broadcasts, or messages that should go to all computers on the network.
  *127.0.0.1 -- This is called the loopback address, meaning your computer's way of identifying itself, whether or not it has an assigned IP address.
  *169.254.0.1 to 169.254.255.254 -- This is the **A**utomatic **P**rivate **IP** **A**ddressing (**APIPA**) range of addresses assigned automatically when a computer fail to get assigned an address from a DHCP server.
  ***IANA** has set aside specific ranges of IP addresses for use as **non-routable**, internal network addresses which are considered to be **unregistered IP**s. Since no company/agency can claim ownership of these addresses, it's a good idea to use these addresses as you **inside local addresses** without fear of IP conflict (since Routers discard messages destined to the unregistered public IP Addresses). The range for each of the three IP Address Classes used to Local Networking:
    * **Class A**: 10.0.0.0 through 10.255.255.255
    * **Class B**: 172.16.0.0 through 172.31.255.255
    * **Class C**: 192.168.0.0 through 192.168.255.255

**Subnets:** a smaller network of computers connected to a larger network through a router:
  *can have its own address system so computers on the same **subnet** can communicate quickly without sending data across the larger network
  *a router on a TCP/IP network, including the Internet, is configured to recognize one or more **subnets** and route network traffic appropriately:
    * 10.0.0.0 to 10.255.255.255 -- This falls within the **Class A** address range of 1.0.0.0 to 127.0.0.0, in which the first bit is 0.
    * 172.16.0.0 to 172.31.255.255 -- This falls within the **Class B** address range of 128.0.0.0 to 191.255.0.0, in which the first two bits are 10.
    * 192.168.0.0 to 192.168.255.255 -- This falls within the **Class C** range of 192.0.0.0 through 223.255.255.0, in which the first three bits are 110.
    * Multicast (formerly called **Class D**) -- The first four bits in the address are 1110, with addresses ranging from 224.0.0.0 to 239.255.255.255.
    * Reserved for future/experimental use (formerly called **Class E**) -- addresses 240.0.0.0 to 254.255.255.254.

Class A, Class B, and Class C are most frequently used in creating **subnet**s.

**IANA** is also responsible for assigning blocks of IP addresses to certain entities, usually commercial or government organizations:
  *Your **I**nternet **S**ervice **P**rovider (**ISP**) may be one of these entities, or it may be part of a larger block under the control of one of those entities.
  ***ISP** will assign you one of these addresses to connect you to the Internet.

**Routers** used to share a single Internet connection (the IP address assigned to you by your **ISP**) between multiple computers.
  * router gets the IP address issued directly from the **ISP**.
  * router creates and manages a **subnet** for all the computers connected to that router. If your computer's address falls into one of the reserved **subnet** ranges listed earlier, you're going through a router rather than connecting directly to the Internet.

**IP addresses** on a **subnet** have two parts, **network** and **node**:
  ***network** (router/server): identifies the **subnet** itself.
  ***node**(host client): also called the **host**, is an individual piece of computer equipment connected to the network and requiring a unique address.

**subnet mask**:
  * A **subnet** mask consists of such number that when converted to binary they represent a series of 1 bits followed by a series of 0 bits:
    * 255.0.0.0.0 = 11111111.00000000.00000000.00000000 = eight bits for networks, 24 bits for nodes
    * 255.192.0.0 = 11111111.11000000.00000000.00000000 = 10 bits for networks, 22 bits for nodes
    * 255.255.0.0 = 11111111.11111111.00000000.00000000 = 16 bits for networks, 16 bits for nodes
    * 255.255.255.0 = 11111111. 11111111.11111111.00000000 = 24 bits for networks, eight bits for nodes
  * Thus, if there are more **subnets** where each **subnet** uses very few **host**s, than 255.255.255.0 **mask** would suite such network better since we allocate more addresses for **subnets**. If there are few **subnets** and many **hosts**, you might want to use 255.0.0.0 **mask**.

Note: for a given **subnet** address, the **first address** is reserve as the address of the **subnet** itself; the **last address** identifies the broadcast address for systems (all nodes/hosts?) on that **subnet**. Also, for a given host using **127.0.0.1** is talking to itself (loop back).

====DNS:====
**D**omain **N**ame **S**ystem is an data exchange protocol on the internet (see TCP/IP). It's basically yellow pages data base which converts user friendly names like "www.someWebsiteName.com" to an actual IP address "129.2.16.3" In other words, it's a catalog of aliases. When your machine places a request to access a website or to send an email, the server performs **DNS name resolution** (the process of converting an alias to an actual IP address). This data base is distributed over million machines throughout the world and yet behaves like a single integrated data base. There is 1 of 2 tasks usually performed by a DNS server:
  * Maintain a small Database of Domain Names and IP Addresses most often used on its own network (store frequently used data locally to reduce the internet traffic from other DNS domains). This service is usually managed by your local ISP and consists of next requrests:
    * If it has the domain name and IP address in its database, it resolves the name itself.
    * If it doesn't have the domain name and IP address in its database, it contacts another DNS server on the Internet. It may have to do this multiple times.
    * If it has to contact another DNS server, it caches the lookup results for a limited time so it can quickly resolve subsequent requests to the same domain name.
    * If it has no luck finding the domain name after a reasonable search, it returns an error indicating that the name is invalid or doesn't exist.
  * Pair IP addresses with all the hosts and subdomains for which the DNS server has authority:
    * This category is associated with Web, mail and other internet domain hosting services.
    * **S**tart **o**f **A**uthority (**SOA**):A DNS server that manages a specific domain.
    * **T**ime **T**o **L**ive (**TTL**): when a host is being look up, the results containing its IP address propogate through other DNS servers. The time each server **CACHE**s the results for is known as TTL time which can range from a few minutes to a few days. Thus, when you look up an **IP Address** for www.someWebSite.com, the result of the DNS Resolution (its IP) for this website might be retrieved from your local server instead of the **SOA** server.
    * **Root Name Servers** are the **DNS** servers which start at the top of the domain hierarchy for a given top-level domain which are contacted as a last resort to help track down the **SOA** for a domain.
  

Note: whether an IPV4 or an IPV6 standard is used, each machine on the network has BOTH (IPV4 and IPV5) unique IP addresses.

Finding your IP Address:
  *Windows: ipconfig
  *Linux: ifconfig
Note: Note that if you're on a home or small local network (subnet), your address will probably be in the form 192.168.x.x, 172.16.x.x or 10.x.x.x (where x is a number between 0 and 255). These are reserved addresses used on each local network, and a router on that network then connects you to the Internet.

**Domain Name** also known as a **web address** consists of a string of characters separated by dots:
  * The last word in a **Domain Name** represents a **Top-Level Domain**:
    * com commercial
    * org non-profit ogranizations
    * net network providers
    * mil military
    * gov government organizations
    * edu educational organizations
    * info entities providing information services. (see yana.org for complete list)
  * Each word and dot combination added before the **Top-Level Domain** indicates a level in the domain structure. Where each level refers to a server or a group of servers that manage that domain level. Example:
    * bbc.co.uk which is the BBC's domain under the CO domain under UK domain!
  * The left most word in the domain name (www or mail) is a Host Name which specified the name of a specific machine in a domain.

To create a new online domain:
  *find a unique domain name that isn't yet registered using **Whois** database.
  *register your new domain with a registrar.
  *You can host your domain either at a hosting company's DNS server, registrar's DNS server, or on your own DNS server.If you are hosting your domain at a hosting company instead of your registrar, configure the registrar to point your domain name to the correct **host name** or **IP Address**. When you are not hosting your own domain, but use a hosting company or a registrar, your domain is said to be a **Parked Domain**.

**N**etwork **A**ddress **T**ranslation (**NAT**) allows a single device (Router) to act as an agent between the Internet and the Local Network. Thus, only 1 unique IP Address is required to represent the whole Local Network by attaching that IP Address to the Router  (as opposed to issuing an IP Address for each machine). **NAT** flavors:
  ***Static NAT**: Mapping an unregistered local IP address to a registered public IP address on a one-to-one basis (equal offset from the base IP address). Particularly useful when a device needs to be accessible from outside the network.
  ***Dynamic NAT**: Maps the first available unregistered local IP address to a registered Public IP address from a group of registered IP addresses:
    * Work Steps:
      * An internal network (stub domain) has been set up with IP addresses that were not specifically allocated to that company by IANA (Internet Assigned Numbers Authority), the global authority that hands out IP addresses. These addresses should be considered **non-routable** since they are not unique.
      * The company sets up a NAT-enabled router. The router has a range of unique IP addresses given to the company by IANA.
      * A computer on the stub domain attempts to connect to a computer outside the network, such as a Web server.
      * The router receives the packet from the computer on the stub domain.
      * The router saves the computer's **non-routable** IP address to an address **translation table**. The router replaces the sending computer's **non-routable** IP address with the first available IP address out of the range of unique IP addresses. The **translation table** now has a mapping of the computer's **non-routable** IP address matched with the one of the unique IP addresses.
      * When a packet comes back from the destination computer, the router checks the destination address on the packet. It then looks in the address translation **table** to see which computer on the stub domain the packet belongs to. It changes the destination address to the one saved in the address translation **table** and sends it to that computer. If it doesn't find a match in the **table**, it drops the packet.
      * The computer receives the packet from the router. The process repeats as long as the computer is communicating with the external system.
  ***Overloading NAT**: A form of dynamic NAT that maps multiple unregistered IP addresses to a single registered IP address by using different ports. This is known also as **PAT** (**P**ort **A**ddress **T**ranslation), single address (aka unicast) NAT or port-level multiplexed (aka multicast) NAT.
    * This NAT Overloading type utilizes a multiplexing feature of the TCP/IP protocol stack which allows a computer to maintain several concurrent connections with remote computers using different **TCP** or **UDP** ports. When an IP Packet of data is sent it contains following information:
      * **Source Address**: the IP Address of the originating computer (ex: 129.204.40.15)
      * **Source Port** (16-bits): the TCP or UDP port number assigned by the originating computer for this packet (ex: Port 1080).
      * **Destination Address**: The IP address of the receiving computer (ex 204.65.135.57)
      * **Destination Port**(16-bits): the TCP or UDP port number that the originating compute is asking the receiving computer to open (ex: Port 3021).
      * NOTE: where Addresses specify the two machines at each end, and port numbers provide means of unique identification.
    * Work Steps:
      * An internal network (stub domain) has been set up with **non-routable** IP addresses that were not specifically allocated to that company by IANA.
      * The company sets up a NAT-enabled router. The router has a unique IP address given to the company by IANA.
      * A computer on the stub domain attempts to connect to a computer outside the network, such as a Web server.
      * The router receives the packet from the computer on the stub domain.
      * The router saves the computer's **non-routable** IP address and port number to an address **translation table**. The router replaces the sending computer's **non-routable** IP address with the router's IP address. The router replaces the sending computer's source port with the port number that matches where the router saved the sending computer's address information in the address **translation table**. The **translation table** now has a mapping of the computer's **non-routable** IP address and port number along with the router's IP address.
      * When a packet comes back from the destination computer, the router checks the destination port on the packet. It then looks in the address **translation table** to see which computer on the stub domain the packet belongs to. It changes the destination address and destination port to the ones saved in the address **translation table** and sends it to that computer.
      * The computer receives the packet from the router. The process repeats as long as the computer is communicating with the external system.
      * Since the NAT router now has the computer's source address and source port saved to the address **translation table**, it will continue to use that same port number for the duration of the connection. A timer is reset each time the router accesses an entry in the table. If the entry is not accessed again before the timer expires, the entry is removed from the table.
  ***Overlapping NAT**: When the IP addresses used on your internal network are registered IP addresses in use on another network, the router must maintain a lookup table of these addresses so that it can intercept them and replace them with registered unique IP addresses. It is important to note that the NAT router must translate the "internal" addresses to registered unique addresses as well as translate the "external" registered addresses to addresses that are unique to the private network. This can be done either through static NAT or by using DNS and implementing dynamic NAT.

**LAN**: The internal network is usually a **LAN** (**L**ocal **A**rea **N**etwork), commonly referred to as the **Stub Domain**. A stub domain is a LAN that uses IP addresses internally. Most of the network traffic in a **Stub Domain** is local, so it doesn't travel outside the internal network. A stub domain can include both registered and unregistered IP addresses. Of course, any computers that use unregistered IP addresses must use Network Address Translation to communicate with the rest of the world.

The **NAT Router** is configured to translate unregistered IP Addresses (a.k.a. **inside, local IP addresses** that reside on the **private/local/inside network**) to registered IP addresses which is required when a device on a local network with unregistred IP address needs to communicate with the public network:
  ***Inside Local Addresses**: the group of the unregistered IP Addresses used by the **Local Hosts**. Most machines on the Local Network use this type of the IP Address to communicate with each other through the Subnet Devices. If a machine using this type of the IP Address needs to communicate to the Public Network, the communication has to be handled by the NAT Router.
  ***Outside Local Addresses**: The smaller group of unregistered IP Addresses used by the **Subnet Device** (NAT Router, or NAT Server) to represent data coming from the devices on Public Network.
  ***Inside Global Addresses**: the group of the registered IP Addresses assigned by the ISP, and to be used by the **Subnet Device** (NAT Router, or NAT Server) to communicate to the Public Network (outside world). If a machine on a Local Network communicates to the Public Network extensively, it might be assigned this type of the IP Address which takes the IP translation by the **Subnet Device** (NAT Router, or NAT Server) out of equation.
  ***Outside Global Addresses**: the group of the registered IP Addresses that represent devices on the Public Network (outside world).


When a computer on the Local Network (stub domain) wants to communicate outside the network:
  *the packet first goes to one of the NAT routers.
  *the NAT router checks the routing table to see if it has an entry for the destination address. If it does, the NAT router then translates the packet and creates an entry for it in the address **translation table**. If the destination address is not in the routing table, the packet is dropped.
  *If this Local Machine uses an Inside Global Address, the router does not need to translate it and sends the packet straight to its destination.

A computer on the public network sends a packet to the private network:
  *The source address on the packet is an outside global address. The destination address is an inside global address.
  *The NAT router looks at the address **translation table** and determines that the destination address is in there, mapped to a computer on the stub domain.
  *The NAT router translates the inside global address of the packet to the inside local address, and sends it to the destination computer.






WIKI:

Network Identifier & Host Identifier(aka rest field) \\
Classful Networking: Class A, B, C, D, and E where: \\
  Class A, B and C differ in the number of bits allocated for new Network Identification
  Class D is used for Multicast Addressing
  Class E reserved for future application

VLSM Variable Length Subnet Mask \\
CIDR Classless Inter-Domain Routing xx.xx.xx.xx/x \\
IANA Internet Assigned Numbers Authority \\
RIRs Reginal Internet Registries \\

Special Use Addresses: \\

Reserved address blocks \\
Range	           Description	Reference \\
0.0.0.0/8	       Current network (only valid as source address)	RFC 6890 \\
10.0.0.0/8	     Private network	RFC 1918 \\
100.64.0.0/10	   Shared Address Space	RFC 6598 \\
127.0.0.0/8	     Loopback	RFC 6890 \\
169.254.0.0/16   Link-local	RFC 3927 \\
172.16.0.0/12	   Private network	RFC 1918 \\
192.0.0.0/24	   IETF Protocol Assignments	RFC 6890 \\
192.0.2.0/24	   TEST-NET-1, documentation and examples	RFC 5737 \\
192.88.99.0/24   IPv6 to IPv4 relay	RFC 3068 \\
192.168.0.0/16   Private network	RFC 1918 \\
198.18.0.0/15	   Network benchmark tests	RFC 2544 \\
198.51.100.0/24	 TEST-NET-2, documentation and examples	RFC 5737 \\
203.0.113.0/24	 TEST-NET-3, documentation and examples	RFC 5737 \\
224.0.0.0/4	     IP multicast (former Class D network)	RFC 5771 \\
240.0.0.0/4	     Reserved (former Class E network)	RFC 1700 \\
255.255.255.255	 Broadcast \\

The 3 ranges ofr addresses reserveed for Private Networks: \\
Name	        Address range	              Number of addresses	Classful description	 \\                  Largest CIDR block \\
24-bit block	10.0.0.0–10.255.255.255	    16777216	          Single Class A	10.0.0.0/8 \\
20-bit block	172.16.0.0–172.31.255.255	  1048576	            Contiguous range of 16 Class B blocks \\	  172.16.0.0/12 \\
16-bit block	192.168.0.0–192.168.255.255	65536	              Contiguous range of 256 Class C blocks \\	192.168.0.0/16 \\

VPN Virtual Private Networks, and IP Tunnel used when private networks need to communicate with each other: \\
```
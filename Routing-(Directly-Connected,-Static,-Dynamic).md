### Overview
- Directly Connected - when a Router's port is configured with an IP/subnet address, the Router automatically learns that the IP's subnet can be reached via this port. 
- Static Routes - an **ip/subnet interface** entry in the Routing Table manually configured by the admin.
- Dynamic Routes (**RIP, OSPF, BGP, EIGRP, IS-IS**) - automatically learned from other Routers.
    - IGP (Interior Gateway Protocols)
        - **Distance Vector Protocols** (knows only of directly connected neighbors - next hop):
            - RIP - Routing Information Protocol .
            - EIGRP - Enhanced Interior Gateway Routing Protocol.
        - **Link State Protocols** (knows of the entire network topology):
            - OSPF - Open Shortest Path First protocol.
            - IS-IS - Intermediate System to Intermediate System.
    - EGP (Exterior Gateway Protocols)
        - BGP - Border Gateway Protocol.

### Dynamic Routing Protocols:
- RIP
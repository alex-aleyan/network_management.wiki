### Overview
- Directly Connected - when a Router's port is configured with an IP/subnet address, the Router automatically learns that the IP's subnet can be reached via this port. 
- Static Routes - an **ip/subnet interface** entry in the Routing Table manually configured by the admin.
- Autonomous System - Routers and Networks under a single administrative control.
- Dynamic Routes (**RIP, OSPF, BGP, EIGRP, IS-IS**) - automatically learned from other Routers.
    - **IGP** (Interior Gateway Protocols)
        - intra-autonomous system protocols that live within an autonomous network.
        - typically utilized by enterprise networks, and not by backbone/ISPs.
        - **Distance Vector Protocols** (knows only of directly connected neighbors - next hop):
            - **RIP** - **R**outing **I**nformation **P**rotocol .
            - **EIGRP** - **E**nhanced **I**nterior **G**ateway **R**outing **P**rotocol.
            - **OSPF** - **O**pen **S**hortes **P**ath **F**irst
            - **IS-IS** - **I**ntermediate **S**ystem to **I**ntermediate **S**ystem
        - **Link State Protocols** (knows of the entire network topology):
            - inter-autonomous system protocols which allow different Autonomous Systems exchange network information.
            - Typically utilized by ISPs.
            - **OSPF** - **O**pen **S**hortest **P**ath **F**irst protocol.
            - **IS-IS** - **I**ntermediate **S**ystem to **I**ntermediate **S**ystem.
    - **EGP** (Exterior Gateway Protocols)
        - **BGP** - Border Gateway Protocol.

### Dynamic Routing Protocols:
- RIP
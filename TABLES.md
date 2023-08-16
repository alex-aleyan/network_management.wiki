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

### IP Routing L3: Ethernet Frame (matched against MAC Address in **Access List**) vs IP Packets (matched against IP Address in **Routing Table** or IP Address **Access List**).
- **Access List**
- **ARP Table**
- **Routing Table**
- **Forwarding Information Table**
- **Adjacency Table**
- **Control Panel** uses information found in **Routing Table** and **ARP Table** to build **Hardware Tables** (**Forwarding Information Table** and **FIT**'s **Adjacency Table**). \\
1. **MAC Table**:
    - Utilized by switching (L2) devices.
    - During the **Learning** stage (**Learn, Flood, Forward**), a switching device implements a **MAC table** to map a **port to a MAC address** by observing the **SRC MAC Addresses** on **incoming traffic** thus knowing which **MAC addresses** can be reach via the **port**.
    ```
    show mac address-table
    ```
1. **ARP Table**:
    - starts out empty and filled based on the received packets or ARP requests.
    ```
    show arp
    show arp access-list
    ```
1. **Routing Table**:
    - is a map of networks the router is aware of.
    - The Routing Table consists of **SubnetIP-to-Port** pairs specifying which **port|interface** to forward a packet to based on the packet's subnet.
        - [Routing Summarization @ 04:00](https://www.youtube.com/watch?v=zmxLg4jV0ts&list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi&index=11) - Remember the more specific routing summary wins meaning 10.77.0.0/16 wins over 10.0.0.0/8 when a packet with an IP that starts with 10.77.XX.XX arrives onto Router.
    - Has to be populated ahead of time. Otherwise a sent packet is simply dropped.
    ```
    ip route
    show ip route
    show ip route interface Eth1/49
    show ip interface Eth1/49
    show forwarding ip route
    ```
1. **FIB** table (similar to **Routing Table**):
    ```
    show ip cerf
    show ip adjacency
    OR
    show ip adjacency detail
    ???show ip adjacency summary
    ???show ip adjacency
    ```
### SDM Switching Database Manager)
Used to manage the TCAM (Layer 2 and Layer 3) \\
CAM (content-addressable memory) Layer 2 Information:
  * The source MAC address.
  * The interface where we learned the MAC address on.
  * To which VLAN the MAC address belongs.
TCAM (ternary content addressable memory) Layer 3 Information:
  * Access-lists.
  * Quality of service information.
  * Routing table.

The 3 switching methods:
  * **Process switching**: made in CPU (software).
  * **Fast switching** (a.k.a. **Route Caching**): The first packet in a flow is examined by the CPU; the forwarding decision is cached in firmware for the next packets in the same flow.
  * **Cisco Express Forwarding**: Forwarding table created in hardware beforehand. All packets will be switched using hardware. This is the fastest method but there are some limitations. Multilayer switches and routers use CEF

### TCAM
1. Show current TCAM usage:
    ```
    SW1#show platform tcam utilization 
    
    CAM Utilization for ASIC# 0                      Max            Used
                                                Masks/Values    Masks/values
    
    Unicast mac addresses:                        784/6272         13/26    
    IPv4 IGMP groups + multicast routes:          144/1152          6/26    
    IPv4 unicast directly-connected routes:       784/6272         13/26    
    IPv4 unicast indirectly-connected routes:     272/2176          8/44    
    IPv4 policy based routing aces:                 0/0             0/0     
    IPv4 qos aces:                                768/768         260/260   
    IPv4 security aces:                          1024/1024         27/27
    ```
1. Show avalable SDM templates:
    ```
    SW1# show sdm prefer ?
      access              Access bias
      default             Default bias
      dual-ipv4-and-ipv6  Support both IPv4 and IPv6
      ipe                 IPe bias
      routing             Unicast bias
      vlan                VLAN bias
      |                   Output modifiers
      <cr>
    ```
1. Set preferred SDM Template:
    ```
    SW1# sdm prefer vlan
    SW1# reload
    ```

### TABLES:
1. **Access List:**
    ```
    show mac address-table #Lyaer 2 switching known MAC Addresses
    show mac address-table vlan 1
    show mac address-table static
    show mac address-table dynamic
    show mac address-table aging-time
    show mac address-table multicast
    show mac access-group
    show mac access-group interface Gi1/0/14
    
    configure terminal
    mac address-table static YOUR.MAC.ADDRESS.HERE vlan 1 interface Gi1/0/14
    mac address-table static YOUR.MAC.ADDRESS.HERE vlan 1 interface Gi1/0/14 drop
    
    show mac address-table
    ```
1. **ARP Table**:
    ```
    show ip arp #ARP Table
    show ip vlan 1
    
    configure terminal
    interface vlan 1
    ip address 192.168.12.2 255.255.255.0
    no ip address 192.168.12.2 255.255.255.0
    
    show ip arp
    show ip vlan 1
    ```
1. **Static Route (Routing Table)**:
    ```
    show ip route #Routing Table
    ip route 192.168.40.0 255.255.255.0 192.168.12.1 #to reach anyone on 192.168.40.0/24 use 192.168.12.1
    ```
1. **FIB Table** (Forwarding Information Base; Routing Table):
    ```
    show ip cef
    show ip cef switching statistics
    ```
1. **Adjacency Table** (using ARP Table IP to MAC):
    ```
    show adjacency summary
    ```
1. Show currently running config:
    ```  
    Switch_1G_A# configure
    Switch_1G_A# show running-config
    OR
    Switch_1G_A# show running-config
    ```
1. **MAC Address (Show Dynamic (learned) or Static (Configured) MACs)**:
    ```
    show mac address-table
    show mac address-table aging-time
    ```
1. **Dynamic MAC Info**:
    ```
    show interface status
    show mac address-table dynamic
    show mac address-table dynamic interface Eth1/51
    show mac aging time
    clear mac address-table dynamic interface Eth1/51
    ```
1. **Static MAC Info**:
    1. To assign a IP address to an interface:
        ```
        Switch_1G_A(config)# interface fastEthernet eth1/49
        Switch_1G_A(config-if)# no shutdown
        Switch_1G_A(config-if)# ip address 192.168.14.1. 255.255.255.0
        ```
    1. To assign a Static MAC address (can be overridden only by an admin within the switch):
        ```
        Switch_1G_A# show mac address-table dynamic vlan 1
        Switch_1G_A(config)# mac address-table static 001d.a18b.36d0 vlan 1 interface eth1/49
        Switch_1G_A(config)# show mac address-table static | include Fa0/1
        ```
    1. (Optional) to force switch drop all frames destined to **001d.a18b.36d0**:
        ```
        Switch_1G_A(config)# mac address-table static 001d.a18b.36d0 vlan 1 drop
        ```
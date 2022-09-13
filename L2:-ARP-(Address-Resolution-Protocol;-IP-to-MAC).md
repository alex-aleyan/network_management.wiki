### Sources:
- RFC 826
- [Practical Networking - Address Resolution Protocol (ARP) in less than 5 minutes](https://www.youtube.com/watch?v=QPi5Nvxaosw)
- [Practical Networking - How Packets Move Through a Network YOUTUBE](https://www.youtube.com/watch?v=rYodcvhh7b8)
- [Practical Networking - How Packets Move Through a Network WEBSITE](http://www.practicalnetworking.net/series/packet-traveling/packet-traveling/)
- [Practical Networking - How Packets Move Through the Internet](https://www.youtube.com/watch?v=YJGGYKAV4pA&list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi&index=13)

### Notes:
- Operates on **ARP Request / ARP Response** basis
- Switches are Layer 2 (MAC) devices
    - Switches operate on MAC basis with IP supplement within a subnet/VLAN. 
    - Switches do not modify either (MAC|IP)
    - Switches only forward packets within a single VLAN - no routing takes place to hop from one subnet/VLAN to another subnet/VLAN.
- Routers are Layer 3 (IP) devices
    - Routers  operate on IP and MAC basis. 
    - Routers forward packets between subnets/VLANs by updating the source and destination MAC addresses (IP addresses stay unchanged).
    - Routers modify MAC addresses as the packet is router between the subnets/VLANs.
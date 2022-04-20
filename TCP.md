### Sources:
- [TCP Three Way Handshake](https://www.youtube.com/watch?v=8-WpoF1cLtc)
- [Introduction to TCP and UDP](https://www.youtube.com/watch?v=ILKxzaKEsI0)
- [TCP/IP Stack Tutorial](https://www.youtube.com/watch?v=R30zDT7KVM8)

### TCP/IP Protocol Overview:
1. Segment (Packets) format.
1. Ports provide segment Multiplexing/Demultiplexing; think of NIC card as of a multiplexer (multiple sockets with different ports pump packets into a single NIC on one side of the NIC and the packets are pushed out onto a single cable on the other side of the NIC) and demultiplexer (single cable feeds the data into the NIC on the network side and the data exits the NIC onto multiple sockets with different ports on the OS side).
    1. 4 tuple = src IP + src port + dest IP + dest port 
1. Connection Management howtos:
    1. How to setup a connection: 
        1. Set initial Sequence Number
        1. control Sliding Windows.
        1. Control the timers
   1. How to maintain a connection
        1. Handle communication issues by monitoring packets’ sequence numbers and providing error recovery via retransmission.
        1. How to tear down a connection.
1. Window Management (sliding windows) – flow and congestion control.
1. Timer Management (needed for windows, flow and congestion control).
1. Berkeley Sockets used to create application programs to transfer data.
1. Full Duplex, reliable byte stream service

### Transport Protocols
1. UDP (unreliable, connectionless)
1. TCP (reliable, connection-oriented, 95% of network traffic)
1. RPC (Remote Procedure Call) used to run/control programs remotely; see distributed calls.

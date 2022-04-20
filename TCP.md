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
1. **UDP** (unreliable, connectionless - fire and forget)
1. **TCP** (reliable, connection-oriented, 95% of network traffic)
1. **RPC** (Remote Procedure Call) used to run/control programs remotely; see distributed calls.

### When using TCP, the Transport Protocol should:
1. Support multiple application simultaneously on the host.
1. Guarantee message delivery (no ack = retransmission).
1. Deliver messages in order.
1. Eliminate message duplicates (no loops; spanning-tree).
1. Handle messages of any size (fragmentation and reassemble).
1. Synchronization – reordering.
1. Prevent multiple incarnations of the same connection – new client to server connection happens to have the same client port number that it just torn down.
1. **Flow Control** (occurs at the edge of the network; handled via Sliding Window) – fast transmitter should not overwhelm a slow receiver (sliding window).
    1. Sliding Window:
        1. Provides parallelism by pipelining data (number of frames per window).
        1. By controlling the sliding window you limit the flow.
1. **Congestion control** (occurs within the network; handled via Sliding Window) – happens when traffic from different sources converges at a single node (router/switch) in the network. Traffic incoming at different ports of the router/switch converges at the same single port to be forwarded out of the router/switch.

### TCP’s Reliable Byte-Stream (packet boundaries are not preserved) Service:
1. Write occurs to a socket.
1. Data goes to a dedicated buffer within OS.
1. Presence of Data in the buffer triggers an algorithm which decided to whether send data immediately resulting in network traffic consisting of many small segments, or waiting for more data to be buffered to construct larger segments to be sent onto the network. Thus, three writes to a FD may still produce a single larger packets to minimize overhead to data ratio (Linux uses a half a second timer; wonder if timer can be disabled and the Tx can be controlled manually!).
1. If error encountered, retransmission takes place.

### Congestion (Network) & Flow control (Receiver):
1. Bandwidth (bits/s) x Time (s) = size of packet (bits transmitted thru).
    1. Low Bandwidth means packets take longer to transmit thru the network.
1. Transmission Delay = Packet Size / Bandwidth.

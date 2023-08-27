### Sources:
- [TCP Sequence Diagrams](https://www.eventhelix.com/networking/tcp/)
- [networklessons](https://networklessons.com/cisco/ccnp-route/introduction-to-tcp-and-udp?utm_source=youtube&utm_medium=social&utm_campaign=Introduction%20to%20TCP%20and%20UDP)
- [Introduction to TCP and UDP](https://www.youtube.com/watch?v=ILKxzaKEsI0)
- [TCP/IP Stack Tutorial](https://www.youtube.com/watch?v=R30zDT7KVM8)
- [TCP Three Way Handshake](https://www.youtube.com/watch?v=8-WpoF1cLtc)
- [TCP connection walk through - establish, send, and tear down](https://www.youtube.com/watch?v=F27PLin3TV0)
- [TCP Connection Management <- So So material](https://www.youtube.com/watch?v=wQ4_N73duO0)
- [Practical Networking: TCP - 12 simple ideas to explain the Transmission Control Protocol](https://youtu.be/JFch3ctY6nE?si=49l2f6fNs9OomFMH)
### Reference Code 
- [socket_programming - Ch06:-Connection-Oriented-Protocols](https://github.com/alex-aleyan/socket_programming/wiki/Ch06:-Connection-Oriented-Protocols)
- FXIME: ADD PYTHON HERE!
### TCP/IP Protocol Overview:
1. Segment (Packets) format.
1. Ports provide segment **Multiplexing/De-multiplexing**; think of NIC card as of a multiplexer (multiple sockets with different ports pump packets into a single NIC on one side of the NIC and the packets are pushed out onto a single cable on the other side of the NIC) and de-multiplexer (single cable feeds the data into the NIC on the network side and the data exits the NIC onto multiple sockets with different ports on the OS side).
    1. 4 tuple = src IP + src port + dest IP + dest port 
1. Connection Management howtos:
    1. How to setup a connection: 
        1. Set initial **Sequence Number**.
        1. Control **Sliding Windows**.
        1. Control the **timers**.
    1. How to maintain a connection:
        1. Handle communication issues by monitoring packets’ **sequence numbers** and providing **error recovery** via retransmission.
    1. How to tear down a connection:
1. **Window Management** (**sliding windows**) – **flow** and **congestion** control.
1. **Timer Management** (needed for **windows**, **flow** and **congestion** control).
1. Berkeley Sockets used to create application programs to transfer data.
1. Full Duplex, reliable byte stream service.

### Transport Protocols
1. **UDP** (unreliable, connectionless - fire and forget)
1. **TCP** (reliable, connection-oriented, 95% of network traffic)
1. **RPC** (Remote Procedure Call) used to run/control programs remotely; see distributed calls.

### When using TCP, the Transport Protocol should:
1. Support multiple application simultaneously on the host.
1. Guarantee message delivery (missing ACK => retransmission).
1. Deliver messages in order (receiver sets ACK# to tell the sender the next byte it expects).
1. Eliminate message duplicates (no loops; spanning-tree).
1. Handle messages of any size (fragmentation and reassemble).
1. Synchronization – reordering.
1. Prevent __incarnations__ of the same connection – new client to server connection happens to have __the same client port number__ that it just torn down.
1. **Flow Control** (occurs at the edge of the network; handled via Sliding Window) – fast transmitter should not overwhelm a slow receiver (sliding window).
    1. **Sliding Window**:
        1. Provides parallelism by pipe-lining data (number of frames per window).
        1. By dynamically controlling the sliding window size, you limit the flow. Receiver sets the AWD to 0, sender stops sending. Receiver sends another ACK with AWD to "non-zero," the sender resumes sending.
1. **Congestion control** (occurs within the network; handled via **Sliding Window**) – happens when traffic from different sources converges at a single node (router/switch) in the network. Traffic incoming at different ports of the router/switch converges at the same single port to be forwarded out of the router/switch.

### TCP’s Reliable Byte-Stream (packet boundaries are not preserved) Service:
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp001.png" width="600">

1. Write occurs to a socket.
1. Data goes to a dedicated buffer within OS.
1. Presence of Data in the buffer triggers an algorithm which decided to whether send data immediately resulting in network traffic consisting of many small segments, or waiting for more data to be buffered to construct larger segments to be sent onto the network. Thus, three writes to a FD may still produce a single larger packets to minimize overhead to data ratio (Linux uses a half a second timer; wonder if timer can be disabled and the Tx can be controlled manually!).
1. If error encountered, retransmission takes place.

### Congestion (Network) & Flow control (Receiver):
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp002.png" width="600">
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp003.png" width="600">
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp004.png" width="600">

1. Bandwidth (bits/s) x Time (s) = size of packet (bits transmitted thru).
    1. Low Bandwidth means packets take longer to transmit thru the network.
1. Transmission Delay = Packet Size / Bandwidth.

### Ports and Port Numbers:
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp005.png" width="600">

1. TCP Ports are virtual
1. Router/Switch port numbers are actual physical ports on the device.
1. Application port numbers are standardized:
    1. http=80; ssh=22; and so on until 1024;
    1. port# > 1024 are non-standardized ports – use 1024 and higher for your custom applications)
1. Port Mapper Service (PMS; port 111) is a daemon (background service) that provides a client with the server port numbers that are registered with PMS.
1. Each port has 2 dedicated buffers: Tx buffer and Rx buffer!

### TCP Segment Format:
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_header.png" width="600">

1. **Source Port** (16 bits) – the process the data is coming from.
1. **Destination Port** (16 its) – destination process the data is sent to.
1. **Sequence Number** (32-bits) – is the packet’s number with a twist. It’s the byte number for the 1st data byte in packet (always starts with a random number + 1st byte number in packet):
    1. For example, if we send 2 packets where the 1st packet contains byte 0 thru byte 9, and the 2nd packet contains byte 10 thru byte 29. The Sequence Number field in the 1st packet will be set to 0 and the Sequence Number field in the 2nd packet will be set to 10.
    1. Used to be tightened to the timer but Kevin Mitnick showed it opens a security issue since it could be predicted.
    1. **Initial Sequence Number (ISN)** therefore starts with a random number and not zero nor a timer value.
    1. Another issue arises when **Maximum lifetime of a Segment** (**MSL**) is long enough for the Sequence number to roll over and starts reusing the sequence numbers thus the receiver might see an old packet arriving with the sequence number it’s expecting. Therefore the time for sequence number to wrap around should be greater than the **Maximum lifetime of a Segment** (**MSL**); typical MSL is 120 sec:```Total Sequence Numbers (2^n) > 2 * MSL (sec) * Byte Rate (bytes/sec)```
1. **ACKnowledgement Number** (32-bit; valid only when **ACK** flag is set) – the receiver uses this field to acknowledge received bytes by sending the ACK message with this field set to the next expected byte (Sequence Number of the next byte expected by receiver) in data and the ACK flag set.
    1. **ACK packets** are sent by receiver every time receiver get a packet from a transmitter.

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp007.png" width="400">
    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp008.png" width="400">

1. **Header Length** (4-bits)– specified header length in 32-bit words.
1. **Reserved** – unused.
1. **Urgent Flag** (URG; RFC92) – allows to bypass the queues in case the data has higher priority; used along with the URGent Pointer field (specifies where the urgent data ends). Don’t use it since confusion occurred during development about whether it specified the last by of the URG Data or the first byte of the actual data.
    1. **Push Field** – Remember how Linux buffers data for 0.5 sec before packaging it into a packet and transmitting it onto the network; use this field as “send now” flag without waiting to buffer more data after (ssh is a good example where this field is always set).
    1. **Reset Flag** – I don’t know what happened to the connection (weird packets received by the server like data arriving before the connection is established); reset the connection and start over.
    1. **SYN** (connection request)
    1. **FIN** (connection tear down)
    1. **Window Size** (AWD advertised window size) – receiver specifies how much data it’s willing to accept (not per packet but per transaction which may consist of multiple packets).
1. **Checksum** – Remember 
    1. **MAC Layer (Data Link)** uses **CRC**. 
    1. **IP Layer (Network)** uses a **checksum**.
    1. **TCP Layer (Transport)** has this checksum that calculates the checksum for this pseudo header constructed from fields found in IP and TCP headers:

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp009.png" width="400">

        1. Source IP Address.
        1. Destination IP Address.
        1. Checksum (eight 0s).
        1. Protocol (set to 6 for TCP).
        1. TCP Segment Length field.
1. **Urgent Pointer** – see word 4 -> urgent flag
1. **Options** (time stamp, window size multiplier and others).
1. **Padding**.
1. **Options** – for later development.

### Connection Establishment (3-way handshake):
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_syn_3way_handshake.png" width="300">
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_syn_prior_incarnation.png" width="300">

### Typical Message Exchange Diagrams:
<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp010.png" width="400">

### Connection Termination:
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_teardown_fin_ack_fin_ack.png" width="225">
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_teardown_fin_finack_ack.png" width="275">
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_teardown_rst.png" width="300">

1. Two army problem – sender of the last terminating ACK never knows if that ACK reached the destination.

### Reliable Transmission:
1. Ask for data that you didn’t receive to be re-transmitted to you so you receive missed data.
1. If data is out of order, reorder the data correctly.
1. Never accept duplicate transmission.

### Sliding Window (guarantees maximum number of bytes in transit)
1. What’s a window? Window keeps a number of frames and what ever number of fragments are in the window is what sent out on the network.
1. On the Tx side: every time an ACK is received the window as slid by 1 packet and next packet is sent.
1. On the Rx side: as soon as the receiver sends an ACK it rolls down by 1 frame.
1. Too large of the window size may cause the seq number to roll over too soon and cause this problem (reducing the window size is the fix: SWS=RWS=seq number space / 2):

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp014.png" width="400">
1. Sequence Number Wraparound (higher data rate increase possibility of the occurrence of this issue; can even happen within a single connection):

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp016.png" width="600">
    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp015.png" width="600">
1. Solution: adding a timestamp in option field will cause the duplicate packet to have a lower timestamp than previous packet which can be caught by the receiving machine!

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp017.png" width="400">
1. Timer tick should not be too slow/big enough for the sequence number to roll over and restart the sequence count producing packets with the same sequence and timer values for new data (reincornation):

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp018.png" width="400">
1. Timer range should not be too short for the timer to roll over before the sequence number wraps around; otherwise we will have consequent packets with increasing sequence number but lower timer value (we could fix it if we took a note of initial timer value thus if new timer value is lower that latest but lower than initial than it must be a rolled over timer value – append 1 at MSb?):

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp019.png" width="400">
1. TCP Example:

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp020.png" width="400">
    1. Effective Window Size is the amount of data transmitter believes receiver can accept based on receiver’s advertised windows size and packets in flight from transmitter to receiver:
Ewnd = Awnd – data in flight (that has not been ack’d)
1. What should the window size be? - Delay Bandwidth Product!
     1. Delay Bandwidth Product: tells you what 100% capacity of the channel is and how much you should pump onto the network before you receive you first ACK or pretty much what to set your window size!
    ```
        Delay Bandwidth Product = RTT x Bandwidth
                                = 100 ms x 100 Mbps = 10^7 bits = 1.25 x 10^6 Bytes
        So 100% utilization here would be 1.25 Mbytes.
    ```
1. Dead Lock Issue:
    1. Supposed receiver’s buffer got full and awnd sent by receiver is set to 0 by the receiver saying hault sending.
    1. Sender stops sending and waits for an ACK with non-zero awnd from receiver.
    1. Receiver never sends an ACK (even if buffers are empty now) because it has to receive a packet to respond to a Sender and therefore we have a deadlock!
    1. Solution: Smart sender should send a 1 byte segment probing the receiver every x secs!
1. Silly Window Syndrome (SWS):

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp021.png" width="400">

    1. Receiver’s buffer is full.
    1. Application reads 1 byte from Receiver’s buffer freeing room for 1 byte.
    1. Window update segment sent.
    1. New byte arrives with 60 Byte overhead (20B Link + 20B IP + 20B TCP) at the minimum.
    1. Receiver Buffer is full.
    1. Result is 1 byte efficiency.
    1. Solution:

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp022.png" width="400">

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp023.png" width="400">

	    1. RTT = Propogation Delay + Queueing Delay + Transmission Delay (on the local Connection)
		    1. Short RTT indicates severely underutilized network – send short packets frequently; inefficient but we don’t care since network has plenty of bandwidth.
		    1. Long RTT indicates there is unACKed data in flight (larger network delays; see RTT equations above) forcing sender to send less frequently at greater efficiency (larger packets).

### TCP State Transition Diagram:
<img src="https://github.com/alex-aleyan/network_management/blob/master/l4_tcp/tcp_fsm_w_ladder_diagram.png" width="1000">

1. One state machine process per connection end.
1. Retransmissions are implied!
1. Transactions <input event>/<output event> 
    1. Lower case input event is an event from the application to the socket.
    1. Upper case input event is an event from the other end of connection.
    1. Output event is an event from this socket to the other end of connection.
1. Application to socket messages:
    1. Passive Open – open a socket but don’t initiate a connection (server).
    1. Active Open – open a socket and initiate a connection (client).
    1. Close – application telling the socket to close the connection.
    1. Send – Application initiates a connection; this is an unorthodox case: server initiates a connection due to application telling it to do so. 
1. Socket to Socket messages:
    1. Opening a socket (3-way handshake):
        1. SYN: initiate a connection; normally sent by client to server.
        1. SYN+ACK: confirms a connection initiation; normally sent from server to client.
        1. ACK: normally sent by client to server.
    1. Closing a socket ():
        1. FIN: sent from the client to the server to begin tearing down the connection
        1. ACK: sent from the server to the client to acknowledge the above (client’s) FIN.
        1. FIN: sent from the server to the client once the server application was closed.
        1. ACK: sent from the client to the server to acknowledge the above (server’s) FIN.
1. What if we get stuck in a state during Connection Initiate or Tear-down (except ESTABLISH state).
    1. TCP retransmission timer counts down; once expires the output state re-transmits its output.
    1. If “retransmission number of tries” threshold is exceeded, the message with a reset flag is sent.
1. What if the server never responds with a FIN (closing a socket – step 3; meaning the server’s application did not proceed with the closing the connection but continued sending data back to client)
    1. The client will either (server will not stop talking to client after client tried to terminate the connection):
        1. Keep Reasserting the FIN (closing a socket – Step 1).
        1. Keep sending ACKs to keep the server happy hoping it exhausts itself soon (not a good way to handle this case).
        1. Send a message to the server with RST flag to reset the server.
1. TIME_WAIT state - prevents the port from being released which:
    1. Lasts or 2 x MSL
    1. Protects future incarnations of connection from delayed segments (which may wonder in the network for as along as “2 x MSL” due to 1 MSL from Client to Server + 1 MSL in responds from Server back to Client)
    1. FIN is the only valid segment that the client may receive while the client is in the TIME_WAIT state; if such segment received, the client will resent the ACK (closing a socket – step 4) and restart the TIME_WAIT timer.
    1. Once the timer expires after 2xMSL seconds, the TCP connection is closed and the connection record (allocated buffer and port) is deleted.

### TCP Congestion Control (inside the network):

<img src="https://github.com/alex-aleyan/network_management/blob/master/tcp026.png" width="600">

1. Occurs on a device within the network – not the client.
1. Causes multiple segment drops and not just one!
1. Causes:
    1. CPU engine is too slow to look up all the routing tables (a packet comes in, look up the forwarding table to determine outgoing port, and forward the packet towards that port) causing excessive data buffering.
    1. The traffic from different sources converges at a single node (router/switch) in the network. Traffic incoming at different ports of the router/switch is routed out of the device at the same single port thus overwhelming the outgoing port’s buffer (MUX; many incoming streams converged into a single outgoing stream).
1. Handled by reducing the size of the Advertised Sliding Window (AWND).
1. If packet drop occurred – it’s already too late and congestion took place!
1. Tends to propagate thru the rest of the network towards upstream (like highway system) especially since the upstream devices on the network will be re-transmitting:

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp027.png" width="600">

1. Phases of Congestion:

    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp028.png" width="600">

    1. Assume Poisson Distribution (random)
    1. We want to operate at the most right end of the Knee section!
    1. Inter-Arrival time is exponentially distributed.
    1. Congestion Window – what is it?
        1. Tackles congestion control.
    1. Advertised Window – tackles flow control (set by the receiver).
    1. Effective Window = min (cwnd, awnd) – data_in_flight
    1. Buffers are usually placed at the output side of the port not input (to prevent head-of-line blocking).
    1. Arrival rate (λ; bits/sec in-going to the port; load) vs Throughput (ɣ; bits/s outgoing from the port) μ :
        1. Throughput at Data Link Layer:
		    ```
            Throughput (bps) = total transmitted data (bps) - loss (bps).
            Throughput (bps) = Utilization – (bit_errors + congestion_losses + duplicates).
			```
        1. Throughput at Application Layer: 
            ```(ɣ at data link) – (Header and Trailer of Data Link, Network, TCP|UDP).```
    1. Congestion Control – Slow Start (not slow at all):

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp029.png" width="600">

        1. Starts with cwnd = 1 segment;
        1. Increases cwnd size by one segment per each ACK which doubles the cwnd with respect to the very previous value (exponential increase: 1,2,4,8,16…)!
        1. Unbounded Slow Start:

            <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp030.png" width="300">

            1. the initial slow start that determines the max Bandwidth; based on this value the slow start’s congestion threshold is now set at (Max_Bandwidth / 2); past this threshold we increase the cwnd size by 1/(cwnd) resulting in increase of 1 segment per cwnd number of ACKS (non exponential increase if Max_Bandwidth=16 and ccthreshold=8: 1,2,4,8,9,10,11,12)
    1. Congestion Recovery:

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp031.png" width="600">

    1. Fast Re-transmit & Fast Recovery:

        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp032.png" width="300">
        <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp033.png" width="300">

        1. Makes an inference that if duplicate ACKs arrive, its not a congestion that took place on the network but some other minor issue like bit error.
        1. Instead of waiting for timeout, re-transmits once 3 duplicate ACKs arrive.
        1. Since it’s not a congestion, do not have to go to slow start with cwnd=1, but go into fast recovery (a.k.a. congestion avoidance phace) set cwnd=3 + ½*cwnd (half of current cwnd at which duplicate ACKs received.
        1. If timeout does not occur cwnd will oscillate around the optimal value; if timeout takes place, we are back to slow start with cwnd=1. 
        1. Unfair players might never go into slow start or fast recovery and just keep pushing the data at higher rates violating the TCP protocol. UDP does not implement any traffic control and allows easier way to abuse this bug.
    1. Adaptive Retransmission – TIMERS!
        1. How to determine the value of the retransmission timer (not too aggressive but also not too slow)?! 
            1. If set too high, lost packets wait too long before being re-transmitted.

                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp034.png" width="300">

            1. If set to low (< RTT; even worse case since will cause a retransmission every time!), packet may timeout and trigger retransmission prematurely.

                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp035.png" width="400">

        1. Why simply calculating the mean of observed RTT values does not work? – as the sample size grows, one inconsistent sample (no matter how far it deviates in its value from the rest of the samples) barely affects the calculated value:
            1. For n =3: (1+1+1)/3=1 and (1+1+10)/3 =4 the outlier 10 has greatly affected the result – works!
            1. For n =101: (1+1+..10)/101=1 and (1+1+…10)/101 =1.09 the outlier 10 has barely affected the result – does NOW work!
        1. Determining **Probability Density Function (PDF)** of RTT (1-hop) and setting RTT at μ+3σ:

            <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp036.png" width="400">

            1. as seen by the data link layer.

                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp037.png" width="400">

            1. as seen by the TCP (notice using the μ+3σ method would miss the packets with RTT value in the hashed area – therefore would NOT work either!).

                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp038.png" width="400">

        1. Exponential Averaging (exponential forgetting: the older the sample/observation the lower its weight in the average):
            1. Estimated Round-Trip Time:

                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp039.png" width="400">
                <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp040.png" width="400">

                1. SampleRTT - the RTT we just measured!
                1. EstimatedRTT (ERTT) 
                1. α – weight-age; we don’t want to give much weight-age to the latest single sample! Counterintuitive but we actually want to do the opposite and the typical values of alpha are 0.8-0.9!
                1. Retransmission Time Out (RTO): timer is typically set to 2 x ERTT!
                1. What happens if we lose a packet? – next problem occures:

                    <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp041.png" width="300">

                    1. Original ACK will provide a faulty sampleRTT as shown in part (b)
                    1. The fix suggested by Karn-Partridge Algorith is to stop measuring SampleRTT and to increase RTO on each segment retransmission by a constant q:
        1. Jacobson/Karels Algorithm:

            <img src="https://github.com/alex-aleyan/network_management/blob/master/tcp042.png" width="400">

            1. Difference – is the difference between ERTT calculated at (t-1; previous) based on the history at (t-2; all the estimates before previous) and the measured RTT
            1. Next ERTT (K+1) is the current ERTT(K) + Difference

### Wireless TCP
1. Theory vs Practice: 
    1. In Theory the Transport Protocol must be network-agnostic (independent/unaffected), but in practice the TCP is carefully optimized (think timers and congestion mechanism!) for wired media
    1. Wired/wireless media should make no difference.
1. Issue:
    1. Bit Error Rate (BER):
        1. Fiber < 10^-12
        1. Long copper = 10^-6
        1. Wireless = 10^-3
    1. TCP falsely assumes that packet losses occur due to congestion, but in wireless it’s the high BER (not congestion) that causes packet loss! So, when packets are lost in wireless network due to BER, TCP waits for a timeout, drops cwnd and initiates slow start where going into slow start reduces efficiency of the wireless network and causes loss of bandwidth.
        1. Notice how with wireless we have a many more cases of incorrect assumptions by the protocol.
        1. Thus TCP Reno does a lot better in the wireless situation:

### GOTCHAS:
```
Legend - INPUTS/OUTPUTS

    Upper case INPUTS are events from the other end of the connection.
    Lower case INPUTS are events from the application (software talking to a NIC card)
    OUTPUTs are events from this socket to the other end of connection.
    Note: the client can close at least 3 different ways due to the order in which the ACK, and FIN/ACK packets may arrive. 

 

Connection initialization:

    We should go over the TCP FSM to make sure they implemented all of the “socket opening” scenarios.

 

Tear down:

    Test that all 3 tear down scenarios are supported .
    Make sure that after the tear down, the server waits for the MLS before using the same port again. 

 

Multiple Application Support:

    tested by opening a large number of connections, closing the connections, opening the connections again…

 

Segmentation:

    support for message size variance - test by sending jumbo packets, tiny packets, jumbo packets again.
        Remember there are 2 sets of TX and RX Queues:
            2 in KERNEL
            2 on a NIC.
        The Queues in KERNEL are pushed/pulled based on timer expiration or other system configurations (/etc/sysctl.conf & /etc/sysctl.d/99-ched-attributes.conf).
        The Queues on the NIC (in our case on the FPGA card) are configured via ethtool –G <devname> rx <N> rx-jumbo <N> tx <N> option.
    Software writes multiple bursts of small data sizes - FPGA turns them into a jumbo packet based on timers values (timer period is large)
    Software writes one large burst of data, FPGA segments it into many smaller packets (timer period is small).

 

Sequence Number:

    Sequence Number randomization - first packet sequence number is a random number, next packet is the same random number + the number of the first byte in that packet. We need to see if they implemented this sequence number randomization or do they just count up from 0. This is mostly a security issue and not a performance (throughput/latency) issue.
    The sequence number wraparound issue: A packet with the a large lifetime may end up wondering around a network (typically indicates issues with the network configuration – loops). The MSL (Maximum Segment Lifetime) configured to be larger than the sequence number wraparound period, or too large of the window size may cause the receiver to receive old duplicate packets as new ones. We need to make sure they utilized a time stamp in the options field which resolves this sequence number wraparound issue.

 

Flags:

    PUSH flag:
        Sending: the NIC card should not buffer the packet that has the PUSH field set, but should forward this packet immediately onto the network;
        Receiving: the received packet is sent to the KERNEL bypassing the NIC’s Rx Queue.
    RESET flag – must reset the connection (what happens to sequence number, timer, etc).

 

Retransmission support:

    Absence of ACK should cause retransmission.
    Server/client should ask for data that it expected to receive and didn’t receive.
    Synchronization (reordering) – in the test bench, do they send packets out of order.
    Duplicate data should not be accepted but dropped – in the test bench, do they send a bunch of packets and resend duplicates after a while to see if it breaks things.

 

Flow and congestion control:

    slow receiver pushes back at fast transmitter by adjusting down the AWND (Advertised Window Size) .
    Too large of a AWND at higher data rates can cause the sequence number to wrap around - solved by having the receiver look up the time stamp (options) in addition to the sequence number. If next sequence number has timer value older than the previous sequence number will be caught as problematic packet. Timer range shall not be low enough for the timer to wrap around producing new packets with the “older” time stamp (watch those frequencies!)
    Deadlock handling: Receiver is full and responds with 0 AWND ACK, the sender stops sending, the receiver needs to receive a packet to send an ACK with a non-zero AWND  – resolved by having the sender send the small “probing” packets which allows the receiver to respond with the updated AWND  Make sure the sender knows to probe the receiver when receiver’s buffers are overwhelmed and the receiver responds with 0 AWND  ACKs. 

 

Reincarnation:

    A new connection is opened using the same port that it just torn down. Can cause problems of the old connection’s packets arriving to this newly established connections.
    resolved by utilizing a timer stamp in the option field & the TCP state machine remaining in TIME_WAIT state after teardown for longer than the MLS.
```
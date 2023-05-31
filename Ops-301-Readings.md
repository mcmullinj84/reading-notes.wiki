# Read: Class 01

[Reading 1](https://www.geeksforgeeks.org/layers-of-osi-model/)
[Reading 2](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

Why This Matters: The OSI Model provides a structure for understanding the different levels of computer systems and how they interact.

## OSI Model

**1. What does “OSI” stand for?**
  * Open Systems Interconnection

**2. List the 7 layers of the OSI model and what each one is responsible for:**

1. Physical Layer
  * Physical connection between devices. 
  * Uses bits (1's and 0's)
2. Data Link Layer
  * "Node to Node" delivery of the messages, when a packet arrives the DLL transmits data to the Host using its MAC address.
  * Controls the flow of data, access, and error control mechanisms
  * Uses "frames" of information (a set of bits)
3. Network Layer
  * The network layer controls the transmission of data from one host to the other located in different networks.
  * Adds sender and receiver IP addresses to the header of packets
  * Uses "packets" 
4. Transport Layer
  * Responsible for end-to-end delivery of the complete message. Performs segmentation and flow & error control to ensure proper data transmission
  * Adds source and destination port numbers in its header
  * uses "segments"
5. Session Layer
  * Responsible for establishment of connection, maintenance of sessions, and authentication.
  *  uses data
6. Presentation Layer
  * AKA "Translation Layer" - data from application layer is extracted and manipulated to transmit over the network. 
  * Includes encryption and compression.
7. Application Layer
  * This is the windows/applications used by the end user, includes a display of data.

**3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?**
  * Layers 1-3 = Hardware Layers
  * Layers 4-7 = Software Layers

How can the OSI model be used in troubleshooting?
  * OSI model helps you to bisect an issue and eliminate possible errors. 

## Wireshark 

**1. What is Wireshark?**
  * A network protocol analyzer, captures packets, filters them, and allows you to visualize network steams

**2. What is a packet?**
  * packets are small chunks of data transmitted on the Network layer between devices on different networks.

**3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?**
  * Packet Capture - Could find patterns in network activity to exploit it or find malicious actors
  * Filtering - filtering can be used to find and isolate errors. 
  * Visualization - allows for quick recognition of patterns or outliers in network traffic


## Things I want to know more about
How do you alter packet information that displays on wireshark?

# Read: Class 02

[Reading 1](https://www.varonis.com/blog/port-scanning-techniques)
[Reading 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

Why This Matters: Ports are standardized across computer systems and it helpful to know what processes they are associated with.

## Reading 1 

Why This Matters: Ports are standardized across computer systems and it helpful to know what processes they are associated with.

**1. What is a port? Describe it with an analogy that would help a family member understand.**
  * A port is a virtual location where network communication starts and ends. Similar to a sea port, there are specialized ports for different goods such a dry goods, fish, gas, containers, ect. 

**2. What does a port scanner send to a port to check the current status?** 
  * A port scanner sends a request to connect to a specific TCP or UDP by sending a packet of network data.

**3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.**
  * Open, Accepted
  * Closed, not Listening
  * Filtered, Dropped, Blocked

**4. What is the difference between TCP and UDP?**
  * Transmission Control Protocol (TCP) has error checking built-in and completes a 3-way handshake to confirm packet delivery
  * UDP does not have error checking but is faster, thus it often used for streaming services. 

## Reading 2

List and describe the ports used for the following:
* Telnet - TCP 32
* SSH - TCP 22
* DNS - UDP 53
* SMTP - TCP 25
* HTTP - TCP 80
* HTTPS - TCP 443
* RDP - TCP 3389
* Ping - uses ICMP

## Things I want to know more about: 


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

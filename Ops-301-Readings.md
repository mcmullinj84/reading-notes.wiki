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

## Things I want to know more about: what ports have the most known vulnerabilities?

# Read: Class 03

[Reading 1](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)
[Reading 2](https://www.comptia.org/blog/security-awareness-training-network-segmentation)
[Video 1](<INSERT HYPERLINK HERE>)

Why This Matters: CIDR notation give us critical information about an IP address in a condensed format.

**1. What is CIDR notation? a CIDR block?**

* CIDR notation (Classless Inter-Domain Routing notation) is a method used to represent IP addresses and their associated network prefixes. A CIDR block refers to a range of IP addresses that share the same network prefix.
 
**2. How many octets are found in an IPv4 address?**

* An IPv4 address consists of four octets. Each octet is a group of 8 bits, and together they make up a 32-bit address.

**3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**

* In the decimal system, an octet in IPv4 can range from 0 to 255.

**4. What does the final digit after the “/” represent in an IPv4 address?**

* the "/" represents the prefix length or the number of significant bits in the network prefix

**5. How many IP addresses are in the CIDR block 10.0.0.0/24?**

* 256 total, but 254 usable addresses

**1. In your own words, describe network segmentation.**

* Network segmentation is the practice of dividing a network into smaller, isolated segments or subnets.

**2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?**

* No, network segmentation is important even with a well-configured firewall because it adds an extra layer of security, limits the impact of breaches, improves performance, and enables better control and monitoring.

**3. What is a screened subnet?**

* A screened subnet, or DMZ, is a separate network zone that isolates servers or services requiring public access from both the internal network and the internet.

**4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?**

* Physical security

## Things I want to know more about

How do you balance availability of information and network segmentation?

# Read: Class 04

[Reading 1](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)
[Video 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)
[Video 3](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)

Why This Matters: Routing is fundamental to networking.

**Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?**

* Not attached

**Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?**

* Bridged Adapter

**What are the three options of promiscuous mode and what does each do?**

* Deny - VM does not receive any unintended traffic
* Allow VMs - VM receives all traffic transmitted to and from other VMs
* Allow All - There are no restrictions in this mode. VM will see all incoming and outgoing traffic.

**What is Port Forwarding?**

* process of intercepting traffic and redirecting it to a different port/IP address.

## Things I want to know more about

How can port forwarding be used maliciously? Is there a way to detect it when sending packets? (i.e. will the three way handshake reflect the forwarded ports/IP?)

# Read: Class 05

[Reading 1](https://www.fortinet.com/fr/resources/cyberglossary/what-is-site-to-site-vpn)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/remote-access-n10-008/)
[Video 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/other-useful-protocols-n10-008/)


Why This Matters: VPNs are a powerful tool, often used by businesses so employees can access virtual resources remotely.

**What is a site-to-site VPN?**

* a connection set up between multiple networks, used primarily by companies spread out over a large geographical location.

**What is TCP/IP and what is it used for?**

* Transmission Control Protocol/Internet Protocol (TCP/IP) - outlines how data is organized according to packets, given addresses, transmitted, and received across different computers on the internet.

**What are some popular reasons for using a VPN?**

* Aside from companies connecting mutltiple networks, VPNs are used by individuals seeking to mask their IP address and surf the web more safely, also allow access to content that is "geo-blocked" in their physical location.

**Explain the difference between the three types of VPNs.**

* Remote Access - allows two or more users to temporarily connect to a central location, used primarily by companies with remote workers that need access to company servers.
* Intranet-based Site-to-Site - links multiple LANs into one WAN, offering the security of being all in the same location.
* Extranet-based Site-to-Site - used when organizations want to share certain information with an external one, but keep others private.


## Things I want to know more about

# Read: Class 06

[Reading 1](https://www.geeksforgeeks.org/network-address-translation-nat/)
[Video 1](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)
[Video 2](https://www.professormesser.com/network-plus/n10-007/common-network-types/)
[Video 3](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)

Why This Matters: NATs allow a network of computers to access the internet through one public IP.

**What is the main purpose for implementing NAT on a network?**

* Advantages of NAT – NAT conserves legally registered IP addresses , it provides privacy as the device’s IP address, sending and receiving the traffic, will be hidden. 
 
Eliminates address renumbering when a network evolves. 

**At what layer of the OSI model does NAT happen?**

* Network Layer

**What happens to packets when NAT runs out of addresses in the pool of available IPs?**

* The packets will be dropped

**What disadvantage does using NAT pose for routers?**

* may tamper with port numbers


## Things I want to know more about

How to configure VPNs so there is no conflict with the NAT network

# Read: Class 07

[Reading 1](https://www.nginx.com/resources/glossary/nginx/)
[Reading 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-architectures-n10-008/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/networking-devices-n10-008/)

**What are some common use cases for NGINX?**

* Webserver, load balancing, caching, SSL/TLS termination.

**How does NGINX handle tasks that could slow down the web server?**

* NGINX uses an event-driven architecture, efficient handling of static content, and connection pooling to improve performance.

**Describe, as if to a non-technical friend how to actually pronounce “NGINX”, and why an org might chooose to use it.**

* "engine - X" (I think?) - it is scalable, flexible, and reliable for handling lots of simultaneous traffic.

Why This Matters: This is a key part of network infrastructure that organizations can use to assist in scaling. 

## Things I want to know more about

# Read: Class 08

[Reading 1](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)
[Reading 2](https://archive.is/27Y19)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)

Why This Matters: Authentication is very important for securing systems

## AAA

**Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.**

* Authentication is like a secret password that you use to get into a speakeasy, if you are correct you are allowed in.

* Authorization: It determines what a user can access or do after authentication, like getting a wristband that determines which areas they can enter inside.

* Accounting: It keeps a record of user activities for monitoring and analysis purposes, like tracking when someone enters and leaves the establishment.
 
**What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?**

* the administrator should check the user's credentials, log them, and ensure the server is functioning properly. Troubleshooting, restarting the server, or implementing alternative authentication methods may be necessary

**What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.**

* The NAS (Network Access Server) acts as an intermediary between the user and the ACS server in AAA implementation. It receives authentication requests from users and forwards them to the ACS server for verification.

+---------+           +---------+           +---------+
|         |           |         |           |         |
|   User  |<------->  |   NAS   |<------->  |  ACS    |
|         |           |         |           |  Server |
+---------+           +---------+           +---------+


## RADIUS 

**What are the benefits of using RADIUS for authentication and authorization?**

* RADIUS allows for centralized management of authentication, it is scalable, securely handles user credentials, and allows for multiple methods of authentication. 

**What is RADIUS and what does it stand for?**

* Remote Authentication Dial-In User Service - "It is a client-server protocol and software that enables remote access servers to communicate with a central server for authentication and authorization of dial-in users." 

**Research: What encryption algorithms does RADIUS use?**

* Password Authentication Protocol (PAP): Basic authentication without encryption.
* Challenge-Handshake Authentication Protocol (CHAP): Uses a three-way handshake and a shared secret for authentication.
* Extensible Authentication Protocol (EAP): A flexible framework supporting multiple authentication methods, including secure encryption algorithms like EAP-TLS (Transport Layer Security) or EAP-PEAP (Protected EAP).

## Things I want to know more about: Is this an industry standard software? How has it changed overtime? 

# Read: Class 09

[Reading 1](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/)


Why This Matters: Traffic monitoring is an important skill for understanding patters and aberrations that may represent malicious activity on a network.

**What are the differences between SPAN and TAP?**

* SPAN is uses existing computer resources to monitor traffic at mirrored port but TAP utilizes a physical hardware device.

**What types of network devices can support network traffic mirroring?**

* network Terminal Access Point, routers, switches, 

**How can network traffic mirroring be used for network security?**

* Traffic can be monitored for signs of an attack, malicious scanning, or internal vulnerabilites.

**Are there any legal or ethical considerations when using network traffic mirroring?**

* You should not be monitoring traffic that you have not been given explicit permission to monitor (preferably in writing)


## Things I want to know more about

# Read: Class 10

[Reading 1](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)

Why This Matters:

**How can one host within a VPC any services that need to be public?**

* The data stored in a VPC is "single tenant, meaning no other organization shares the cloud space, but you can still host a website or do anything you would do in a normal cloud.

**What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?**

* Public - Host a website.

* Private - connecting users through a VPN to VPC resources.

**What are the trade-offs of using a VPC vs traditional infrastructure?**

* VPC offer better security than a Public Cloud, it can reduce your data's geographic vulnerability to natural disasters, it is easily scalable, websites/applications perform better than on-premises servers.

*  For a very large enterprise with strict data security advantages, VPCs may not be advantageous. There is potentially high costs for having a large VPC.

## Things I want to know more about

# Read: Class 11

[Reading 1](https://www.howtogeek.com/404763/whats-the-difference-between-windows-and-windows-server/)

Why This Matters: Servers work behind the scenes in almost every organizations to keep data available and secure.

**What is a server, and how is it different from a regular computer? How would you describe this difference to a friend who doesn’t know much about computers?**

* A server is a computer designed to provide services and resources to other computers on a network. It is different from a regular computer in that it has higher hardware specifications, is built for reliability and availability, and is used to manage and deliver resources to multiple clients on a network.

**How does the way Windows Server receives updates differ from Windows Home and Pro?**

* Windows Home and Pro receive regular monthly updates, while Windows Server follows a more structured approach. Servers receive major updates called "feature updates" every two to three years, bringing significant changes to the server OS. It also receives regular security updates and bug fixes, similar to Windows Home and Pro.

**Does Windows Server have different hardware requirements than Windows Home or Pro?**

* Yes, they typically require more powerful processors, larger amounts of memory (RAM), and greater storage capacity. They may also have additional features for redundancy, remote management, and improved reliability compared to regular computers.

## Things I want to know more about

What brand of server OS has the majority of market share? 

# Read: Class 12

[Reading 1](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/)
[Reading 2](https://cybersecuritynews.com/dns-attacks/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/)
[Video 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dns-record-types-n10-008/)

Why This Matters: DNS is integral to using the internet for an organization but is often the source of problems or vulnerabilities.

**Explain the role of a Domain Controller?**

* The domain controller determines the settings/configuration for all subordinate devices in the domain.

**What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?**

* Usernames/passwords are managed by the domain controller ( a single place), this limits the system settings users may change. This potentially creates a single point of failure.

**Describe how group policies are used in domains?**

* The domain controller can manipulate group policies, which limits or expands users access/capabilities as their job requires.

**In what other ways can you think of that domains could be used beyond what was presented in the reading?**

* Domains would be helpful when terminating someone's employment to ensure they cannot take any unauthorized material or alter important data before leaving.

## Things I want to know more about: 

How to configure VPNs with a domain for an organization.

# Read: Class 13


[Reading 1](https://www.cyberark.com/what-is/active-directory/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)
[Video 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)

Why This Matters: Active Directory is used to manage domains on Windows Servers

**What exactly is “Active Directory” and are the key services it provides?**

* Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks through subordinate services that manage certificates, permissions, users, and resources.

**What are the differences between a domain, forest, and tree in Active Directory?**

* Domain - collection of objects (users/devices) that share the same AD database.
* Forest - collection of one or more trees that are a part of a larger directory, used as a security boundary for enterprise networks.
* A tree is collection of one or more domains that all share a DNS root name

**How can objects (e.g. users, devices) within a domain be grouped?**

* They have a common DNS name (I.e.: globex.com)

**Explain the benefits of Active Directory, as you would to a family member.**

* AD allows system administrators to control access to all the different parts of a large company's network. 


## Things I want to know more about


# Read: Class 14

[Reading 1](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)
[Video 1](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)
[Video 2](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)
[Video 3](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-encryption-n10-008/)

Why This Matters: Group policy is used to create effective security policies across a domain or specific OU.

**What role does Group Policy play in Windows Active Directory?**

* A Group Policy Object (GPO) is a group of settings that define registry-based policies, security options, and software installation.

**Name and describe different ways GPOs can benefit security.**

* Admins can adjust security protocols and practices, such as restricting internet connection options, programs, and even screen time.


**How can the acronym “LSDOU” help you figure out which policies are in effect?**

* According to the article: "local, site, domain, and organizational unit. The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization units."


## Things I want to know more about


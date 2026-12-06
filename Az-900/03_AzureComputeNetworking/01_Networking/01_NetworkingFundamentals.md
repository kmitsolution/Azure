# Networking Fundamentals – AZ-900 Preparation

## 1. What is Computer Networking?

Computer networking is the process of connecting two or more computers or devices so that they can communicate and share information.

A network allows devices to:

- Share files and folders.
- Share printers.
- Access the internet.
- Communicate with other computers.
- Exchange data and information.

### Example

Consider an office with 10 computers.

All computers are connected to a network through a switch. They can communicate with each other and access shared resources.

```text
Computer 1 ----\
Computer 2 -----\
Computer 3 ------ Switch ------ Router ------ Internet
Computer 4 -----/
Computer 5 ----/
```

## 2. Basic Networking Components

### 2.1 NIC (Network Interface Card)

NIC stands for Network Interface Card.

A NIC is a hardware component that allows a computer or device to connect to a network.

Every network interface has a MAC address.

**Responsibilities:**

- Provides network connectivity.
- Sends and receives network data.
- Has a unique MAC address assigned to the interface.
- Can be wired (Ethernet) or wireless (Wi-Fi).

**Example:**

A laptop may have:
- Ethernet NIC for wired network connectivity.
- Wireless NIC for Wi-Fi connectivity.

### 2.2 MAC Address

MAC stands for Media Access Control.

A MAC address is a hardware address associated with a network interface.

It is generally represented as six pairs of hexadecimal characters.

Example:

```text
00:1A:2B:3C:4D:5E
```

**Important points:**

- MAC addresses operate at Layer 2 of the OSI model.
- They are used for communication within a local network.
- A network interface normally has its own MAC address.
- MAC addresses are different from IP addresses.

### 2.3 Switch

A switch is a networking device used to connect multiple devices within a Local Area Network (LAN).

It forwards Ethernet frames based on MAC addresses.

**Example:**

Consider an office with five computers. All five computers are connected to a switch.

```text
PC1 ----\
PC2 -----\
PC3 ------ Switch
PC4 -----/
PC5 ----/
```

When PC1 sends data to PC3:

1. PC1 sends an Ethernet frame.
2. The switch checks the destination MAC address.
3. The switch looks up its MAC address table.
4. It forwards the frame through the appropriate port.

**Important points:**

- A traditional Layer 2 switch operates at Layer 2 of the OSI model.
- It uses MAC addresses to forward frames.
- It connects devices within a LAN.
- It does not normally assign IP addresses.
- A Layer 3 switch can also perform routing.

### 2.4 Router

A router connects different networks and forwards packets between them.

It uses IP addresses to determine where packets should go.

**Example:**

Consider two different networks:

- Network 1: 192.168.1.0/24
- Network 2: 192.168.2.0/24

A router can connect these two networks.

```text
Network 1                     Network 2

PC1 ----\                     /---- PC3
PC2 ----- Switch --- Router --- Switch
PC3 ----/                     \---- PC4
```

**Responsibilities:**

- Connects different IP networks.
- Forwards packets based on destination IP addresses.
- Maintains routing information.
- Can provide connectivity between a local network and the internet.
- Many home routers also provide DHCP, NAT and firewall functionality.

**Important points:**

- A traditional router operates at Layer 3 of the OSI model.
- It uses IP addresses for routing.
- A router is commonly used to connect a LAN to the internet.

### 2.5 Modem

A modem is a device that enables communication over an internet service provider's connection.

The word modem comes from Modulator-Demodulator.

It converts signals into a form suitable for transmission over the communication medium and converts received signals back.

Examples include:

- DSL modem.
- Cable modem.
- Fiber ONT (Optical Network Terminal).

A modem or ONT is often used along with a router to provide internet connectivity.

### 2.6 Repeater

A repeater receives a signal, regenerates it and retransmits it to extend the communication distance.

**Example:**

If a network signal becomes weak over a long cable or wireless distance, a repeater can help extend its reach.

### 2.7 Hub

A hub is an older networking device used to connect multiple computers.

Unlike a switch, a hub sends incoming data to all its other ports.

**Important points:**

- Operates at the Physical Layer (Layer 1).
- Does not learn MAC addresses.
- Sends data to all connected ports.
- Is less efficient than a switch.

### 2.8 Firewall

A firewall monitors and controls incoming and outgoing network traffic based on predefined security rules.

It can allow or block traffic based on factors such as:

- Source IP address.
- Destination IP address.
- Port number.
- Protocol.
- Connection state.

**Example:**

A firewall rule may allow HTTP traffic on port 80 and HTTPS traffic on port 443 while blocking other traffic.

## 3. LAN, WAN and Internet

### 3.1 LAN – Local Area Network

A LAN connects devices within a limited geographical area.

Examples:

- Home network.
- Office network.
- School computer lab.
- College campus building.

Characteristics:

- Covers a small geographical area.
- Usually managed by an individual or organization.
- Provides communication between local devices.

### 3.2 WAN – Wide Area Network

A WAN connects networks across large geographical areas.

Examples:

- Connecting offices in Bangalore and Delhi.
- Connecting networks across different countries.
- A company network spread across multiple locations.

Characteristics:

- Covers large geographical areas.
- Uses communication links provided by network operators.
- Connects multiple smaller networks.

### 3.3 Internet

The internet is a global network of interconnected networks.

It allows computers and devices around the world to communicate using standard protocols such as TCP/IP.

**Example:**

When you open www.google.com:

1. Your computer connects to a network.
2. Your request travels through network devices.
3. Routers forward the packets toward their destination.
4. Google's server processes the request.
5. The response travels back to your computer.

### Difference Between LAN, WAN and Internet

| Feature | LAN | WAN | Internet |
|---|---|---|---|
| Full form | Local Area Network | Wide Area Network | No official expanded form |
| Coverage | Small area | Large geographical area | Global |
| Example | Office network | Network connecting offices | Global public network |
| Ownership | Usually private | Private or provider-managed | Multiple organizations |
| Purpose | Local communication | Connect distant networks | Global communication |

## 4. IP Address

An IP address is a logical address assigned to a network interface so that devices can communicate over an IP network.

IP stands for Internet Protocol.

There are two major versions:

1. IPv4
2. IPv6

### 4.1 IPv4 Address

IPv4 uses a 32-bit address.

It is represented in four decimal numbers separated by dots.

Example:

```text
192.168.1.10
```

Each number is called an octet.

Each octet contains 8 bits.

```text
192       . 168       . 1         . 10
11000000  . 10101000  . 00000001  . 00001010
```

**Important points:**

- IPv4 is 32 bits long.
- It contains four octets.
- Each octet has 8 bits.
- Each octet can have a value from 0 to 255.

### 4.2 Public IP Address

A public IP address is globally routable on the internet.

It is used to identify a network interface or endpoint that needs to be reachable through the public internet.

Public IP addresses are generally assigned through an internet service provider or another authorized allocation process.

### 4.3 Private IP Address

A private IP address is used inside private networks, such as home and office networks.

The three private IPv4 address ranges are:

| Classful range | Private IP range |
|---|---|
| Class A range | 10.0.0.0 – 10.255.255.255 |
| Class B range | 172.16.0.0 – 172.31.255.255 |
| Class C range | 192.168.0.0 – 192.168.255.255 |

**Example:**

A home router may assign these private addresses:

```text
Laptop  : 192.168.1.10
Mobile  : 192.168.1.11
Printer : 192.168.1.12
```

These devices can communicate within the local network.

### 4.4 Static IP Address

A static IP address is configured manually or reserved so that a device consistently uses the same IP address.

Example:

```text
Server IP: 192.168.1.100
```

Static IP addresses are useful for devices that need a predictable address.

### 4.5 Dynamic IP Address

A dynamic IP address is assigned automatically, typically using DHCP.

DHCP stands for Dynamic Host Configuration Protocol.

A DHCP server can provide:

- IP address.
- Subnet mask.
- Default gateway.
- DNS server address.

**Example:**

When your laptop connects to Wi-Fi, it may automatically receive:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 8.8.8.8
```

The actual values depend on your network configuration.

## 5. DHCP – Dynamic Host Configuration Protocol

DHCP automatically assigns IP configuration to devices.

Without DHCP, an administrator would need to configure the IP settings manually on every device.

### How DHCP Works

DHCP commonly uses a four-step process called DORA.

| Step | Name | Description |
|---|---|---|
| 1 | Discover | Client searches for a DHCP server. |
| 2 | Offer | DHCP server offers an IP configuration. |
| 3 | Request | Client requests the offered configuration. |
| 4 | Acknowledge | DHCP server confirms the assignment. |

```text
Client                 DHCP Server

  |------ Discover ------>|
  |<------- Offer --------|
  |------ Request ------->|
  |<------ Acknowledge ---|
```

**Important points:**

- DHCP automatically provides IP configuration.
- DHCP uses UDP.
- DHCP server listens on UDP port 67.
- DHCP client uses UDP port 68.

## 6. DNS – Domain Name System

DNS converts domain names into IP addresses.

Humans find it easier to remember domain names than IP addresses.

Example:

```text
www.google.com
```

DNS helps resolve the domain name to an IP address.

### How DNS Works

1. You enter www.google.com in your browser.
2. Your computer checks its local DNS cache.
3. If the address is not available, it sends a DNS query to a DNS resolver.
4. The resolver obtains the required IP address.
5. Your computer uses that IP address to communicate with the destination.

**Important points:**

- DNS stands for Domain Name System.
- DNS commonly uses UDP port 53.
- DNS can also use TCP port 53.
- DNS resolves domain names into IP addresses.

## 7. Default Gateway

A default gateway is the network device to which a computer sends packets when the destination is outside its local network.

In many home and office networks, the router acts as the default gateway.

**Example:**

Your computer has:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
```

When your computer communicates with another device in the same subnet, it can send data directly over the local network.

When it needs to communicate with a device outside the local subnet, it sends the packet to the default gateway.

## 8. OSI Model

OSI stands for Open Systems Interconnection.

The OSI model is a conceptual model that explains how data travels between devices over a network.

It has seven layers.

### Seven Layers of the OSI Model

| Layer | Name | Main Function | Example |
|---|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data format, encryption and compression | Data encoding, encryption |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end communication and segmentation | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, Router |
| 2 | Data Link | MAC addressing and frame delivery | Ethernet, Switch |
| 1 | Physical | Transmits raw bits over a physical medium | Cables, hubs, radio signals |

### Layer 1 – Physical Layer

Responsible for transmitting raw bits over a physical medium.

Examples:

- Ethernet cables.
- Fiber-optic cables.
- Connectors.
- Electrical and optical signals.
- Hubs.

Data unit: Bits.

### Layer 2 – Data Link Layer

Responsible for transferring frames between devices on the same local network.

Key concepts:

- MAC addresses.
- Ethernet frames.
- Switches.
- Error detection.

Data unit: Frames.

### Layer 3 – Network Layer

Responsible for logical addressing and routing packets between networks.

Key concepts:

- IP addresses.
- Routing.
- Routers.

Data unit: Packets.

### Layer 4 – Transport Layer

Responsible for communication between applications running on different devices.

Two important protocols:

**TCP – Transmission Control Protocol**

- Connection-oriented.
- Reliable delivery.
- Uses acknowledgements and retransmissions.
- Maintains data order.

**UDP – User Datagram Protocol**

- Connectionless.
- Lower communication overhead.
- Does not guarantee delivery or ordering.
- Useful for applications that prioritize speed or low latency.

Data unit: Segment (TCP) or Datagram (UDP).

### Layer 5 – Session Layer

Responsible for establishing, managing and terminating communication sessions between applications.

### Layer 6 – Presentation Layer

Responsible for data representation.

Common functions include:

- Data encoding and translation.
- Encryption and decryption.
- Compression and decompression.

### Layer 7 – Application Layer

Provides network services that applications use.

Examples:

- HTTP/HTTPS.
- FTP.
- SMTP.
- DNS.

### Easy Way to Remember the OSI Layers

From Layer 7 to Layer 1:

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

| Layer | Keyword |
|---|---|
| 7 – Application | Application |
| 6 – Presentation | Presentation |
| 5 – Session | Session |
| 4 – Transport | Transport |
| 3 – Network | Network |
| 2 – Data Link | Data Link |
| 1 – Physical | Physical |

### OSI Model – Important Exam Points

- Router: Layer 3 (Network).
- Traditional Layer 2 switch: Layer 2 (Data Link).
- Hub: Layer 1 (Physical).
- IP address: Layer 3.
- MAC address: Layer 2.
- TCP and UDP: Layer 4.
- Ethernet: Primarily Layer 2.
- Cables and signals: Layer 1.

## 9. IPv4 Address Classes – A, B, C, D and E

Historically, IPv4 addresses were divided into five classes.

This addressing system is known as classful addressing.

Today, CIDR is used instead of relying on the old class-based system for allocating and routing IP address ranges. However, understanding Classes A, B and C helps explain subnet masks and CIDR.

### Class A

| Property | Value |
|---|---|
| First octet range | 1–126 |
| Default subnet mask | 255.0.0.0 |
| CIDR notation | /8 |
| Network bits | 8 |
| Host bits | 24 |

Example:

```text
10.1.1.10
```

Class A was designed for very large networks.

### Class B

| Property | Value |
|---|---|
| First octet range | 128–191 |
| Default subnet mask | 255.255.0.0 |
| CIDR notation | /16 |
| Network bits | 16 |
| Host bits | 16 |

Example:

```text
172.16.1.10
```

Class B was designed for medium-sized networks.

### Class C

| Property | Value |
|---|---|
| First octet range | 192–223 |
| Default subnet mask | 255.255.255.0 |
| CIDR notation | /24 |
| Network bits | 24 |
| Host bits | 8 |

Example:

```text
192.168.1.10
```

Class C was designed for smaller networks.

### Class D

| Property | Value |
|---|---|
| First octet range | 224–239 |
| Purpose | Multicast |

Class D is used for multicast communication.

### Class E

| Property | Value |
|---|---|
| First octet range | 240–255 |
| Purpose | Experimental and reserved |

Class E addresses are reserved for special purposes.

### Class A, B and C Comparison

| Feature | Class A | Class B | Class C |
|---|---|---|---|
| First octet | 1–126 | 128–191 | 192–223 |
| Default mask | 255.0.0.0 | 255.255.0.0 | 255.255.255.0 |
| CIDR | /8 | /16 | /24 |
| Network bits | 8 | 16 | 24 |
| Host bits | 24 | 16 | 8 |
| Traditional network size | Very large | Medium | Small |

**Important notes:**

- 127.0.0.0/8 is reserved for loopback.
- 0.0.0.0 has special uses and is not a normal Class A host address.
- Classful addressing is historical; modern networks use CIDR.

## 10. Subnet Mask

A subnet mask identifies which part of an IPv4 address represents the network and which part represents the host.

Example:

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

In this example:

- Network portion: 192.168.1
- Host portion: 10

The subnet mask tells a device whether another IP address belongs to its local subnet.

### Understanding a Subnet Mask in Binary

```text
IP Address:
192.168.1.10

11000000.10101000.00000001.00001010

Subnet Mask:
255.255.255.0

11111111.11111111.11111111.00000000
```

- Binary 1s represent the network portion.
- Binary 0s represent the host portion.

## 11. What is a Subnet?

A subnet is a smaller logical network created by dividing a larger IP network into smaller networks.

Subnetting is the process of dividing an IP network into multiple smaller subnetworks.

### Why Do We Need Subnets?

Imagine an organization with 500 computers.

If all 500 computers are placed in one large network, managing the network can become difficult.

Instead, the organization can divide the network into smaller subnets.

For example:

| Department | Network |
|---|---|
| HR | 192.168.1.0/24 |
| Finance | 192.168.2.0/24 |
| IT | 192.168.3.0/24 |
| Marketing | 192.168.4.0/24 |

### Benefits of Subnetting

1. **Better Network Management:** Divide a large network into smaller logical networks.
2. **Improved Security:** Apply network access controls between different subnets.
3. **Reduced Broadcast Traffic:** Routers separate broadcast domains between IP networks.
4. **Efficient IP Address Utilization:** Allocate address ranges according to the number of devices required.
5. **Troubleshooting:** Smaller networks can be easier to manage and troubleshoot.

**Important:** A subnet is a logical IP network. A switch alone does not create separate IP subnets. Routers or Layer 3 switches can connect different IP subnets.

## 12. What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR is a method of representing IP address ranges using a prefix length.

It replaced the limitations of traditional classful addressing.

Example:

```text
192.168.1.0/24
```

Here:

- 192.168.1.0 = Network address.
- /24 = First 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

IPv4 has 32 bits in total.

Therefore:

```text
32 - 24 = 8 host bits
```

### Common CIDR Prefixes

| CIDR | Subnet Mask | Total Addresses | Traditional Usable Host Addresses |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /32 | 255.255.255.255 | 1 | 1 address |

For traditional IPv4 subnets, usable host addresses generally exclude the network address and broadcast address. Special-purpose prefixes such as /31 and /32 have different rules.

### How to Calculate the Number of IP Addresses

Formula:

```text
Total IP Addresses = 2^(Number of Host Bits)
```

For a /24 network:

```text
IPv4 address size = 32 bits
Network bits      = 24 bits
Host bits         = 32 - 24 = 8

Total addresses   = 2^8 = 256
Usable hosts      = 256 - 2 = 254
```

For a /26 network:

```text
Host bits         = 32 - 26 = 6

Total addresses   = 2^6 = 64
Usable hosts      = 64 - 2 = 62
```

### Understanding /24 and /26

Consider this network:

```text
192.168.1.0/24
```

It contains 256 total addresses:

```text
192.168.1.0 – 192.168.1.255
```

Traditional usable host range:

```text
192.168.1.1 – 192.168.1.254
```

Now divide this network into four equal subnets using /26:

| Subnet | Network Address | Usable Host Range | Broadcast Address |
|---|---|---|---|
| 1 | 192.168.1.0/26 | 192.168.1.1 – 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64/26 | 192.168.1.65 – 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128/26 | 192.168.1.129 – 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192/26 | 192.168.1.193 – 192.168.1.254 | 192.168.1.255 |

Each subnet contains:

- 64 total IP addresses.
- 62 traditionally usable host addresses.
- 1 network address.
- 1 broadcast address.

## 13. Network Address and Broadcast Address

### Network Address

The network address identifies the subnet itself.

Example:

```text
192.168.1.0/24
```

Here, 192.168.1.0 is the network address.

It is not normally assigned to an individual host in a traditional IPv4 subnet.

### Broadcast Address

A broadcast address is used to send a packet to all hosts within a subnet.

For:

```text
192.168.1.0/24
```

The broadcast address is:

```text
192.168.1.255
```

### Host Address

Host addresses are assigned to individual devices within a subnet.

For:

```text
192.168.1.0/24
```

The traditional usable host range is:

```text
192.168.1.1 – 192.168.1.254
```

## 14. TCP vs UDP

TCP and UDP are transport-layer protocols.

| Feature | TCP | UDP |
|---|---|---|
| Full form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No delivery guarantee |
| Ordering | Maintains data order | No ordering guarantee |
| Overhead | Higher | Lower |
| Common examples | Web browsing, file transfer, email | DNS queries, voice and video traffic |

### Common TCP and UDP Ports

| Protocol | Port | Transport |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| FTP | 20 and 21 | TCP |
| SSH | 22 | TCP |
| Telnet | 23 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | UDP and TCP |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| POP3 | 110 | TCP |
| IMAP | 143 | TCP |
| RDP | 3389 | TCP |

## 15. Important Networking Commands

These commands help you understand and troubleshoot network connectivity.

### Windows Commands

**1. ipconfig**

Displays IP configuration.

```powershell
ipconfig
```

Displays detailed information:

```powershell
ipconfig /all
```

**2. ping**

Tests connectivity to another IP address or hostname.

```powershell
ping 8.8.8.8
```

**3. tracert**

Displays the route taken by packets to reach a destination.

```powershell
tracert google.com
```

**4. nslookup**

Checks DNS name resolution.

```powershell
nslookup google.com
```

**5. netstat**

Displays network connections and listening ports.

```powershell
netstat -ano
```

### Linux Commands

```bash
ip addr
ip route
ping 8.8.8.8
traceroute google.com
nslookup google.com
ss -tulnp
```

## 16. Quick Revision – AZ-900 Networking Fundamentals

| Concept | Remember |
|---|---|
| NIC | Connects a device to a network |
| MAC Address | Hardware address of a network interface |
| Switch | Connects devices and forwards frames using MAC addresses |
| Router | Connects different IP networks |
| Hub | Sends incoming data to all other ports |
| Modem | Enables communication over an ISP connection |
| Firewall | Controls network traffic based on security rules |
| LAN | Network covering a limited geographical area |
| WAN | Network covering a large geographical area |
| Internet | Global network of interconnected networks |
| IP Address | Logical address used for IP communication |
| DHCP | Automatically assigns IP configuration |
| DNS | Resolves domain names into IP addresses |
| Default Gateway | Next hop for traffic outside the local subnet |
| OSI Model | Seven-layer networking reference model |
| IPv4 | 32-bit addressing |
| IPv6 | 128-bit addressing |
| Subnet | Logical division of an IP network |
| CIDR | Represents IP networks using prefix notation |
| TCP | Reliable, connection-oriented transport protocol |
| UDP | Connectionless transport protocol |

## 17. Practice Quiz – Networking Fundamentals

### Question 1

Which networking device connects multiple computers within a LAN and forwards frames using MAC addresses?

A. Router  
B. Switch  
C. Modem  
D. Firewall  

### Question 2

Which device is primarily responsible for connecting different IP networks?

A. Hub  
B. NIC  
C. Router  
D. Repeater  

### Question 3

At which OSI layer does a traditional Layer 2 switch operate?

A. Physical  
B. Data Link  
C. Network  
D. Transport  

### Question 4

How many layers are present in the OSI model?

A. 4  
B. 5  
C. 6  
D. 7  

### Question 5

Which OSI layer is responsible for routing packets?

A. Data Link  
B. Network  
C. Transport  
D. Application  

### Question 6

What is the length of an IPv4 address?

A. 16 bits  
B. 32 bits  
C. 64 bits  
D. 128 bits  

### Question 7

Which of the following is a private IPv4 address?

A. 8.8.8.8  
B. 1.1.1.1  
C. 192.168.1.10  
D. 200.1.1.1  

### Question 8

What is the default subnet mask of a traditional Class C network?

A. 255.0.0.0  
B. 255.255.0.0  
C. 255.255.255.0  
D. 255.255.255.255  

### Question 9

What does DHCP do?

A. Converts domain names into IP addresses  
B. Assigns IP configuration automatically  
C. Routes packets between networks  
D. Encrypts network traffic  

### Question 10

Which protocol resolves domain names into IP addresses?

A. DHCP  
B. FTP  
C. DNS  
D. SMTP  

### Question 11

Which CIDR prefix corresponds to the subnet mask 255.255.255.0?

A. /8  
B. /16  
C. /24  
D. /32  

### Question 12

How many total IPv4 addresses are available in a /24 network?

A. 64  
B. 128  
C. 256  
D. 512  

### Question 13

How many traditionally usable host addresses are available in a /24 IPv4 subnet?

A. 252  
B. 254  
C. 256  
D. 258  

### Question 14

Why do we divide a large network into smaller subnets?

A. To increase monitor resolution  
B. To improve network management and control broadcast traffic  
C. To eliminate the need for IP addresses  
D. To replace routers with hubs  

### Question 15

Which protocol is connection-oriented and provides reliable delivery mechanisms?

A. UDP  
B. IP  
C. TCP  
D. ARP  

## 18. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – Switch | A Layer 2 switch forwards Ethernet frames using MAC addresses. |
| 2 | C – Router | A router forwards packets between different IP networks. |
| 3 | B – Data Link | A traditional Layer 2 switch operates at OSI Layer 2. |
| 4 | D – 7 | The OSI model contains seven layers. |
| 5 | B – Network | The Network layer handles IP addressing and routing. |
| 6 | B – 32 bits | IPv4 addresses contain 32 bits. |
| 7 | C – 192.168.1.10 | The 192.168.0.0/16 range is reserved for private networks. |
| 8 | C – 255.255.255.0 | This is the default subnet mask for traditional Class C networks. |
| 9 | B – Assigns IP configuration automatically | DHCP provides IP addresses and other network settings. |
| 10 | C – DNS | DNS resolves domain names into IP addresses. |
| 11 | C – /24 | A /24 prefix represents 24 network bits. |
| 12 | C – 256 | A /24 has 8 host bits, so 2^8 = 256 addresses. |
| 13 | B – 254 | Traditional usable host count is 256 minus network and broadcast addresses. |
| 14 | B – Improve network management and control broadcast traffic | Subnets divide a large network into smaller logical networks. |
| 15 | C – TCP | TCP provides connection-oriented and reliable data delivery mechanisms. |

---

**End of Networking Fundamentals – Part 1**

Next, we can build a separate practical section on subnetting calculations, binary-to-decimal conversion, CIDR calculations, and IP range identification before moving to Azure networking.

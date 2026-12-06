# Lesson 3: OSI Model and TCP/IP Model

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand what the OSI Model is.
- Explain why we need the OSI Model.
- Understand the seven layers of the OSI Model.
- Explain the responsibility of each layer.
- Identify common protocols associated with each layer.
- Understand the TCP/IP Model.
- Compare the OSI Model and TCP/IP Model.
- Understand data encapsulation and decapsulation.
- Understand how data travels from one computer to another.

---

## 2. Introduction to OSI and TCP/IP Models

When two computers communicate over a network, several activities take place.

For example, when you open a website:

1. Your browser creates a request.
2. The data is prepared for transmission.
3. The data is divided into smaller units.
4. Network addressing information is used.
5. The data is transmitted through the network.
6. The receiving computer processes the data.
7. The website is displayed in your browser.

These activities involve different networking functions.

To understand these functions in an organized way, networking is divided into layers.

Two important networking reference models are:

1. OSI Model.
2. TCP/IP Model.

## 3. What is the OSI Model?

OSI stands for **Open Systems Interconnection**.

The OSI Model is a conceptual reference model developed by the International Organization for Standardization (ISO).

It explains how data communication takes place between different computer systems through seven layers.

Each layer has a specific responsibility.

### Why Was the OSI Model Introduced?

Before standardized networking models, different vendors developed their own networking technologies.

This created communication and compatibility challenges.

The OSI model provides a common framework to understand network communication.

### Benefits of the OSI Model

1. **Standardization:** Provides a common reference for networking concepts.
2. **Simplification:** Divides complex network communication into smaller layers.
3. **Troubleshooting:** Helps identify which part of communication may be failing.
4. **Interoperability:** Helps understand how different networking technologies work together.
5. **Learning:** Provides a structured way to understand networking.

### Example

Suppose you cannot open a website.

You can troubleshoot different parts of the communication process:

- Is the network cable connected?
- Is the local network working?
- Can the computer reach the destination?
- Is DNS resolving the domain name?
- Is the web application responding?

The OSI model helps organize these troubleshooting activities.

---

## 4. The Seven Layers of the OSI Model

The OSI Model contains seven layers.

| Layer Number | Layer Name |
|---|---|
| Layer 7 | Application |
| Layer 6 | Presentation |
| Layer 5 | Session |
| Layer 4 | Transport |
| Layer 3 | Network |
| Layer 2 | Data Link |
| Layer 1 | Physical |

### OSI Model Diagram

```text
       OSI MODEL

+------------------------+
| 7. Application         |
+------------------------+
| 6. Presentation        |
+------------------------+
| 5. Session             |
+------------------------+
| 4. Transport           |
+------------------------+
| 3. Network             |
+------------------------+
| 2. Data Link           |
+------------------------+
| 1. Physical            |
+------------------------+
```

Let's understand each layer in detail.

---

## 5. Layer 1 – Physical Layer

### What is the Physical Layer?

The Physical Layer is responsible for transmitting raw bits (0s and 1s) over a physical communication medium.

It deals with the physical transmission of data.

### Responsibilities

- Transmits raw bits.
- Defines physical connections.
- Deals with electrical, optical and radio signals.
- Defines cable and connector characteristics.
- Defines transmission speeds and signaling methods.

### Examples

- Ethernet cables.
- Fiber-optic cables.
- Network connectors.
- Hubs.
- Repeaters.
- Wireless radio signals.

### Real-World Example

Suppose two computers are connected using an Ethernet cable.

The Physical Layer is responsible for transmitting the electrical signals that represent bits between the devices.

```text
Computer A -------- Ethernet Cable -------- Computer B

              Physical Layer
```

### Important Points

- OSI Layer: 1.
- Name: Physical Layer.
- Data Unit: Bits.
- Main Function: Physical transmission of data.
- Common Devices: Hub and Repeater.

---

## 6. Layer 2 – Data Link Layer

### What is the Data Link Layer?

The Data Link Layer is responsible for transferring data between devices on the same local network link.

It organizes data into frames and uses MAC addresses for local delivery.

### Responsibilities

- Creates Ethernet frames.
- Uses MAC addresses.
- Handles local frame delivery.
- Performs error detection.
- Controls access to the communication medium where applicable.

### What is a Frame?

At the Data Link Layer, data is organized into a unit called a Frame.

An Ethernet frame generally contains:

- Source MAC Address.
- Destination MAC Address.
- Payload (data).
- Error-checking information (Frame Check Sequence).

### Example

Suppose Computer A wants to send data to Computer B on the same LAN.

The Data Link Layer uses the destination MAC address to identify the intended network interface.

```text
Computer A ---- Switch ---- Computer B

       MAC Address-based Delivery
```

### Common Protocols and Technologies

- Ethernet.
- Wi-Fi (IEEE 802.11).
- PPP (Point-to-Point Protocol).

### Common Devices

- Switch.
- Bridge.

### Important Points

- OSI Layer: 2.
- Name: Data Link Layer.
- Data Unit: Frame.
- Addressing: MAC Address.
- Main Function: Local network communication.

---

## 7. Layer 3 – Network Layer

### What is the Network Layer?

The Network Layer is responsible for logical addressing and routing packets between different networks.

It determines how data can travel from the source network to the destination network.

### Responsibilities

- Logical addressing.
- IP addressing.
- Packet forwarding.
- Routing.
- Selecting paths between networks.

### What is a Packet?

At the Network Layer, data is organized into a unit called a Packet.

An IP packet contains information such as:

- Source IP Address.
- Destination IP Address.
- Other IP header information.
- Payload.

### Example

Suppose a computer in Bangalore communicates with a server in London.

The data needs to travel through multiple networks.

Routers examine destination IP addresses and forward packets toward the destination.

```text
Computer
   |
   |
 Router 1
   |
   |
 Router 2
   |
   |
 Router 3
   |
   |
Destination Server
```

### Common Protocols

- IPv4.
- IPv6.
- ICMP.

### Common Device

- Router.

### Important Points

- OSI Layer: 3.
- Name: Network Layer.
- Data Unit: Packet.
- Addressing: IP Address.
- Main Function: Logical addressing and routing.

---

## 8. Layer 4 – Transport Layer

### What is the Transport Layer?

The Transport Layer is responsible for end-to-end data delivery between applications running on different devices.

It provides mechanisms for communication between the source and destination applications.

### Responsibilities

- Segmentation of application data.
- End-to-end communication.
- Reliability mechanisms where required.
- Flow control where supported.
- Error recovery and retransmission where supported.
- Multiplexing using port numbers.

### Important Transport Layer Protocols

There are two major transport protocols:

1. TCP – Transmission Control Protocol.
2. UDP – User Datagram Protocol.

### TCP – Transmission Control Protocol

TCP is a connection-oriented transport protocol.

It provides reliable data delivery mechanisms.

Characteristics:

- Establishes a connection before data transfer.
- Uses acknowledgements.
- Retransmits missing data.
- Maintains data ordering.
- Provides flow control.

**Example:**

When downloading a file, reliable delivery is important. TCP is commonly used to ensure that the data arrives correctly and in order.

### UDP – User Datagram Protocol

UDP is a connectionless transport protocol.

It provides lower communication overhead but does not guarantee delivery or ordering.

Characteristics:

- No connection establishment.
- No delivery acknowledgement mechanism.
- No guaranteed ordering.
- Lower overhead compared with TCP.

**Example:**

Real-time voice and video applications may use UDP because minimizing delay can be more important than retransmitting every lost packet.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No delivery guarantee |
| Ordering | Maintains order | No ordering guarantee |
| Overhead | Higher | Lower |
| Example | Web browsing, file transfer | Voice and video traffic, DNS queries |

### What is a Port Number?

A port number identifies a particular application or service endpoint on a device.

Examples:

| Application / Protocol | Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| FTP | 20 and 21 |
| SSH | 22 |
| DNS | 53 |
| SMTP | 25 |
| RDP | 3389 |

### Important Points

- OSI Layer: 4.
- Name: Transport Layer.
- Data Unit: TCP Segment or UDP Datagram.
- Main Protocols: TCP and UDP.
- Main Function: End-to-end communication.

---

## 9. Layer 5 – Session Layer

### What is the Session Layer?

The Session Layer is responsible for establishing, managing and terminating communication sessions between applications.

A session represents an ongoing communication interaction between two systems.

### Responsibilities

- Establishes communication sessions.
- Maintains sessions.
- Coordinates communication.
- Terminates sessions.
- Supports synchronization during communication.

### Example

Imagine two systems are communicating during a remote meeting.

The Session Layer represents the functions involved in managing the communication session.

### Important Points

- OSI Layer: 5.
- Name: Session Layer.
- Main Function: Session establishment and management.
- It is primarily a conceptual layer in the OSI model.

---

## 10. Layer 6 – Presentation Layer

### What is the Presentation Layer?

The Presentation Layer is responsible for representing data in a format that the receiving application can understand.

It handles data representation and transformation.

### Responsibilities

1. Data Translation.
2. Encryption and Decryption.
3. Compression and Decompression.

### Example 1: Data Translation

Different systems may represent data in different formats.

The Presentation Layer describes the functions required to convert data into an appropriate representation.

### Example 2: Encryption

Data may be encrypted before transmission and decrypted by the receiving system.

### Example 3: Compression

Data can be compressed to reduce its size before transmission.

### Examples of Related Technologies

- Character encoding such as UTF-8.
- JPEG.
- MPEG.
- Encryption and compression formats.

TLS is commonly associated with secure application communication. In practical networking, TLS does not map perfectly to one OSI layer, although it is sometimes discussed alongside Presentation Layer functions in simplified teaching models.

### Important Points

- OSI Layer: 6.
- Name: Presentation Layer.
- Main Function: Data representation, encryption and compression.

---

## 11. Layer 7 – Application Layer

### What is the Application Layer?

The Application Layer provides network services and interfaces that applications use to communicate over a network.

It is the layer closest to the end user.

### Responsibilities

- Provides network services to applications.
- Supports web communication.
- Supports email communication.
- Supports file transfer.
- Supports name resolution.

### Common Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Web communication |
| HTTPS | Secure web communication |
| FTP | File transfer |
| SMTP | Sending email |
| POP3 | Retrieving email |
| IMAP | Accessing and managing email |
| DNS | Resolving domain names |
| SSH | Secure remote access |

### Example

When you open a web browser and visit:

```text
https://www.google.com
```

The browser uses application-layer protocols to communicate with the web service.

### Important Points

- OSI Layer: 7.
- Name: Application Layer.
- Main Function: Network services for applications.
- Examples: HTTP, HTTPS, FTP, SMTP and DNS.

---

## 12. OSI Model – Complete Summary

| Layer | Name | Main Responsibility | Data Unit | Examples |
|---|---|---|---|---|
| 7 | Application | Network services for applications | Data | HTTP, HTTPS, FTP, DNS |
| 6 | Presentation | Data representation, encryption, compression | Data | UTF-8, JPEG |
| 5 | Session | Session management | Data | Session management functions |
| 4 | Transport | End-to-end delivery | Segment / Datagram | TCP, UDP |
| 3 | Network | IP addressing and routing | Packet | IPv4, IPv6, ICMP |
| 2 | Data Link | MAC addressing and framing | Frame | Ethernet, Wi-Fi |
| 1 | Physical | Transmission of bits | Bits | Cables, radio signals |

### Easy Way to Remember the Seven Layers

From Layer 7 to Layer 1:

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

- Application
- Presentation
- Session
- Transport
- Network
- Data Link
- Physical

---

## 13. What is the TCP/IP Model?

TCP/IP stands for Transmission Control Protocol / Internet Protocol.

The TCP/IP model is a practical networking model used to describe how communication takes place across interconnected networks, including the internet.

It is based on the TCP/IP protocol suite.

Unlike the seven-layer OSI model, the commonly taught TCP/IP model contains four layers.

### Four Layers of TCP/IP Model

| Layer Number | Layer Name |
|---|---|
| 4 | Application |
| 3 | Transport |
| 2 | Internet |
| 1 | Network Access (Link) |

### TCP/IP Model Diagram

```text
       TCP/IP MODEL

+------------------------+
| 4. Application         |
+------------------------+
| 3. Transport           |
+------------------------+
| 2. Internet            |
+------------------------+
| 1. Network Access      |
+------------------------+
```

Let's understand each layer.

---

## 14. Layer 1 – Network Access Layer

The Network Access Layer is also called the Link Layer.

It deals with communication over the local network link.

### Responsibilities

- Physical transmission of data.
- Framing.
- MAC addressing.
- Access to the communication medium.
- Delivery of frames over a local network.

### Examples

- Ethernet.
- Wi-Fi.
- Network cables.
- Network interfaces.

This layer combines the responsibilities of the OSI Physical and Data Link layers.

---

## 15. Layer 2 – Internet Layer

The Internet Layer is responsible for logical addressing and routing packets between networks.

### Responsibilities

- IP addressing.
- Packet forwarding.
- Routing.
- Identifying source and destination IP addresses.

### Common Protocols

- IPv4.
- IPv6.
- ICMP.

### Example

When your computer communicates with a server on another network, the Internet Layer provides IP addressing and routing functions.

---

## 16. Layer 3 – Transport Layer

The Transport Layer provides communication between applications running on different systems.

### Responsibilities

- End-to-end communication.
- Segmentation.
- Reliability mechanisms.
- Port-based communication.

### Common Protocols

- TCP.
- UDP.

### Example

When a browser communicates with a web server, TCP or another suitable transport protocol provides transport services.

---

## 17. Layer 4 – Application Layer

The Application Layer provides network communication services to applications.

It combines the responsibilities of the following OSI layers:

- Application.
- Presentation.
- Session.

### Common Protocols

- HTTP.
- HTTPS.
- FTP.
- SMTP.
- DNS.
- SSH.

### Example

When you open a website, your browser uses application-layer protocols to communicate with the web server.

---

## 18. OSI Model vs TCP/IP Model

Both models explain how network communication works,

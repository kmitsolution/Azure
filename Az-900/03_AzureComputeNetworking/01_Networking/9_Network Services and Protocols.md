
# Lesson 9 – Network Services and Protocols

## 1. Learning Objectives

By the end of this lesson, you will understand:

- What network protocols and services are.
- The difference between TCP and UDP.
- How the TCP three-way handshake works.
- What port numbers are and why they are required.
- Common networking protocols and their port numbers.
- How HTTP and HTTPS work.
- The difference between FTP, SFTP, and SSH.
- How email protocols such as SMTP, POP3, and IMAP work.
- How DNS resolves domain names.
- How DHCP assigns IP addresses.
- How to troubleshoot network services and port connectivity.

---

## 2. What Are Network Protocols?

A network protocol is a set of rules that defines how devices communicate and exchange information over a network.

Protocols specify:

- How data is formatted.
- How data is transmitted.
- How devices identify each other.
- How communication starts and ends.
- How errors are detected or handled.

### Example

When you open a website:

1. Your computer uses DNS to resolve the website name into an IP address.
2. Your computer establishes a connection with the web server.
3. HTTP or HTTPS is used to communicate with the website.
4. TCP commonly provides reliable transport for this communication.

Different protocols perform different responsibilities.

### Common Network Protocols

| Protocol | Purpose |
|---|---|
| TCP | Reliable data transmission |
| UDP | Connectionless data transmission |
| HTTP | Transfers web content |
| HTTPS | Secure web communication |
| DNS | Resolves domain names into IP addresses |
| DHCP | Automatically assigns IP configuration |
| FTP | Transfers files |
| SFTP | Secure file transfer over SSH |
| SSH | Secure remote access |
| SMTP | Sends email |
| POP3 | Retrieves email |
| IMAP | Synchronizes and accesses email |

---

## 3. What Is TCP?

TCP stands for Transmission Control Protocol.

TCP is a connection-oriented transport-layer protocol that provides reliable data transmission between devices.

It ensures that data is delivered in an orderly manner and handles retransmission when data is lost.

### Main Features of TCP

1. Connection-oriented communication.
2. Reliable data delivery.
3. Data sequencing.
4. Error detection.
5. Acknowledgment of received data.
6. Retransmission of lost data.
7. Flow control.

### How TCP Works

Suppose Computer A wants to communicate with a web server.

Before transferring application data, TCP establishes a connection using a process called the TCP three-way handshake.

### TCP Three-Way Handshake

The three steps are:

1. SYN
2. SYN-ACK
3. ACK

#### Step 1: SYN

The client sends a SYN packet to the server.

It indicates that the client wants to establish a TCP connection.

#### Step 2: SYN-ACK

The server responds with SYN-ACK.

It acknowledges the client's request and indicates that it is ready to establish the connection.

#### Step 3: ACK

The client sends an ACK packet.

The TCP connection is now established.

### Three-Way Handshake Diagram

```text
       CLIENT                         SERVER
          |                              |
          | -------- SYN --------------> |
          |                              |
          | <----- SYN + ACK ----------- |
          |                              |
          | -------- ACK --------------> |
          |                              |
          |       Connection             |
          |       Established            |
```

### TCP Communication Example

When you open a website using HTTPS:

- Your computer establishes a TCP connection with the server when TCP is used.
- The connection is normally made to destination port 443.
- Data is transferred after the connection is established.

**Note:** HTTP/3 uses QUIC over UDP rather than TCP. Traditional HTTP/1.1 and HTTP/2 commonly use TCP.

---

## 4. What Is UDP?

UDP stands for User Datagram Protocol.

UDP is a connectionless transport-layer protocol.

Unlike TCP, UDP does not establish a connection before sending data.

It does not guarantee delivery, ordering, or retransmission of lost packets.

### Main Features of UDP

1. Connectionless communication.
2. Low protocol overhead.
3. No built-in delivery acknowledgment.
4. No built-in retransmission of lost datagrams.
5. No guarantee of packet ordering.
6. Suitable for applications that prioritize low latency.

### UDP Communication Example

Consider a live video conference.

If a small portion of video data is lost, the application may prefer to continue playing the video rather than wait for retransmission.

UDP can be useful for this type of communication.

### Common UDP Applications

- DNS queries (commonly).
- DHCP.
- Voice and video communication.
- Online gaming.
- Real-time streaming.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No delivery guarantee |
| Acknowledgment | Yes | No built-in acknowledgment |
| Retransmission | Supported | Not built in |
| Ordering | Preserves byte-stream order | No ordering guarantee |
| Speed/Overhead | More protocol overhead | Less protocol overhead |
| Common Uses | Web, email, file transfer | DNS, DHCP, real-time traffic |

**Remember:**

- TCP focuses on reliable, ordered delivery.
- UDP focuses on simple, low-overhead communication.

---

## 5. What Are Port Numbers?

An IP address identifies a device on a network.

A port number identifies a particular application or service endpoint on that device.

For example:

```text
IP Address : 192.168.1.100
Port       : 443
```

This identifies a service endpoint on the device.

### Why Do We Need Port Numbers?

A computer can run multiple network applications simultaneously.

For example:

- Web server.
- SSH server.
- DNS service.
- Email service.

Port numbers help the operating system deliver incoming transport-layer traffic to the correct application or service.

### Port Number Range

TCP and UDP use 16-bit port numbers.

The range is:

```text
0 to 65535
```

Port numbers are commonly divided into three categories:

| Port Range | Category | Description |
|---|---|---|
| 0–1023 | Well-Known Ports | Common standard services |
| 1024–49151 | Registered Ports | Registered for particular applications |
| 49152–65535 | Dynamic/Private Ports | Commonly used for temporary client-side ports |

### Example: Accessing a Website

Suppose your computer accesses:

```text
https://www.example.com
```

The communication may look like:

```text
Client IP:        192.168.1.10
Client Port:      52000

Server IP:        93.184.216.34
Server Port:      443
```

The client uses a temporary source port, while the server listens on the HTTPS destination port.

The combination of transport protocol, source IP, source port, destination IP, and destination port helps identify a communication flow.

---

## 6. Important Network Ports and Protocols

The following table contains commonly used protocols and their standard ports.

| Protocol | Port | Transport | Purpose |
|---|---:|---|---|
| FTP | 20, 21 | TCP | File Transfer Protocol |
| SSH | 22 | TCP | Secure remote access |
| Telnet | 23 | TCP | Unencrypted remote access |
| SMTP | 25 | TCP | Email transfer between mail servers |
| DNS | 53 | TCP/UDP | Domain name resolution |
| DHCP Server | 67 | UDP | DHCP server communication |
| DHCP Client | 68 | UDP | DHCP client communication |
| TFTP | 69 | UDP | Trivial File Transfer Protocol |
| HTTP | 80 | TCP | Web communication |
| POP3 | 110 | TCP | Email retrieval |
| NTP | 123 | UDP | Time synchronization |
| IMAP | 143 | TCP | Email access and synchronization |
| SNMP | 161, 162 | UDP | Network monitoring and management |
| HTTPS | 443 | TCP | Secure web communication |
| SMB | 445 | TCP | Windows file and printer sharing |
| SMTP Submission | 587 | TCP | Email submission |
| LDAPS | 636 | TCP | Secure LDAP communication |
| IMAPS | 993 | TCP | Secure IMAP |
| POP3S | 995 | TCP | Secure POP3 |
| RDP | 3389 | TCP/UDP | Remote Desktop Protocol |

**Important:** These are standard ports. Actual deployments can use different ports depending on configuration. Some protocols support additional transport options or ports.

---

## 7. HTTP and HTTPS

### What Is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

When you open a website, your browser sends HTTP requests to the web server.

The server processes the request and sends an HTTP response.

### How HTTP Works

Example:

You enter:

```text
http://example.com
```

Communication process:

1. The browser resolves the domain name using DNS.
2. The browser connects to the web server.
3. It sends an HTTP request.
4. The web server processes the request.
5. The server returns an HTTP response.
6. The browser displays the content.

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found / Temporary Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### What Is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

HTTPS uses HTTP over a secure connection protected by TLS (Transport Layer Security).

TLS provides:

- Encryption.
- Authentication of the server using digital certificates.
- Integrity protection for data in transit.

HTTPS commonly uses port 443.

### HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Standard Port | 80 | 443 |
| Security | No built-in TLS protection | Protected using TLS |
| Encryption | No | Yes, through TLS |
| Certificate | Not required for HTTP | Server certificate used for authentication |
| Usage | Basic web communication | Secure web communication |

---

## 8. FTP, SFTP, SSH and Telnet

These protocols are commonly used for remote access and file transfer.

### 8.1 FTP

FTP stands for File Transfer Protocol.

It is used to transfer files between a client and a server.

Standard FTP commonly uses:

- TCP port 21 for the control connection.
- TCP port 20 for data transfer in active mode.

FTP can also use dynamically negotiated data ports in passive mode.

**Security concern:** Traditional FTP does not encrypt credentials or file contents.

### 8.2 SFTP

SFTP stands for SSH File Transfer Protocol.

It provides secure file transfer using SSH.

Standard SFTP commonly uses TCP port 22.

**Important:** SFTP is not simply FTP with encryption. It is a different protocol that operates over SSH.

### 8.3 SSH

SSH stands for Secure Shell.

It provides secure remote access to another computer.

Common use cases:

- Connecting to Linux servers.
- Running remote commands.
- Managing servers.
- Secure file transfer using SFTP.

Default port:

```text
TCP 22
```

Example:

```bash
ssh username@192.168.1.100
```

### 8.4 Telnet

Telnet is a protocol used for remote terminal access.

Default port:

```text
TCP 23
```

**Security concern:** Telnet does not encrypt communication. Credentials and data can be exposed to anyone able to capture the traffic.

SSH is generally preferred for secure remote administration.

### FTP vs SFTP vs SSH vs Telnet

| Protocol | Purpose | Default Port | Security |
|---|---|---:|---|
| FTP | File transfer | TCP 20/21 | Unencrypted |
| SFTP | Secure file transfer | TCP 22 | Encrypted through SSH |
| SSH | Secure remote access | TCP 22 | Encrypted |
| Telnet | Remote terminal access | TCP 23 | Unencrypted |

---

## 9. Email Protocols – SMTP, POP3 and IMAP

Email communication uses different protocols for sending and retrieving messages.

The three important protocols are:

1. SMTP
2. POP3
3. IMAP

### 9.1 SMTP

SMTP stands for Simple Mail Transfer Protocol.

It is used to send email messages.

Common ports:

| Port | Usage |
|---|---|
| 25 | SMTP server-to-server transfer |
| 587 | Message submission |
| 465 | SMTP submission over implicit TLS |

Example:

When you send an email from your email client, SMTP is used to submit the message to a mail server.

### 9.2 POP3

POP3 stands for Post Office Protocol version 3.

It is used to retrieve emails from a mail server.

Common ports:

- TCP 110 – POP3.
- TCP 995 – POP3 over implicit TLS.

POP3 is traditionally designed around downloading messages to a client. Depending on client settings, downloaded messages may be removed from the server or retained.

### 9.3 IMAP

IMAP stands for Internet Message Access Protocol.

It allows users to access and synchronize email stored on a mail server.

Common ports:

- TCP 143 – IMAP.
- TCP 993 – IMAP over implicit TLS.

### SMTP vs POP3 vs IMAP

| Protocol | Purpose | Default Port |
|---|---|---:|
| SMTP | Send email | 25 |
| SMTP Submission | Submit outgoing email | 587 |
| POP3 | Retrieve email | 110 |
| IMAP | Access and synchronize email | 143 |
| POP3S | Secure POP3 | 995 |
| IMAPS | Secure IMAP | 993 |

**Remember:**

- SMTP = Sending email.
- POP3 = Downloading email.
- IMAP = Accessing and synchronizing email.

---

## 10. DNS – Domain Name System

DNS stands for Domain Name System.

DNS translates human-readable domain names into IP addresses.

For example:

```text
www.google.com
```

must be resolved into an IP address before the client can connect to the destination server.

### Why Do We Need DNS?

Computers communicate using IP addresses, but people find domain names easier to remember.

DNS provides a name-resolution service.

### How DNS Works

Suppose a user enters:

```text
www.example.com
```

The process is:

1. The browser or operating system checks its DNS cache.
2. If the answer is not cached, it sends a DNS query to a configured DNS resolver.
3. The resolver may contact other DNS servers to find the answer.
4. The resolver returns the IP address.
5. The browser connects to the destination IP address.

### DNS Hierarchy

DNS uses a hierarchical naming system.

Important components include:

- Root DNS servers.
- Top-Level Domain (TLD) servers.
- Authoritative DNS servers.
- Recursive DNS resolvers.

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Identifies mail servers for a domain |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for domain verification and email security |
| PTR | Used for reverse DNS lookup |

### DNS Port

DNS commonly uses:

```text
UDP 53
TCP 53
```

UDP is commonly used for ordinary queries, while TCP is used in cases such as zone transfers and responses requiring TCP.

### DNS Troubleshooting Commands

Windows and Linux:

```bash
nslookup google.com
```

On Windows, you can also use:

```powershell
ipconfig /displaydns
```

To clear the Windows DNS resolver cache:

```powershell
ipconfig /flushdns
```

---

## 11. DHCP – Dynamic Host Configuration Protocol

DHCP stands for Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices.

A DHCP server can assign:

- IP address.
- Subnet mask.
- Default gateway.
- DNS server.
- Lease duration.

### Why Do We Need DHCP?

Without DHCP, administrators would need to configure IP addresses manually on every device.

DHCP simplifies IP address management.

### DHCP DORA Process

DHCP uses a four-step process commonly called DORA.

DORA stands for:

1. Discover
2. Offer
3. Request
4. Acknowledge

#### Step 1: Discover

The client broadcasts a DHCP Discover message to locate a DHCP server.

#### Step 2: Offer

The DHCP server offers an available IP address and other configuration details.

#### Step 3: Request

The client requests the offered IP address.

#### Step 4: Acknowledge

The DHCP server acknowledges the request and confirms the lease.

### DHCP DORA Diagram

```text
       DHCP CLIENT                 DHCP SERVER
            |                           |
            | ------- Discover -------> |
            |                           |
            | <-------- Offer --------- |
            |                           |
            | ------- Request --------> |
            |                           |
            | <------ Acknowledge ----- |
            |                           |
            |    IP Configuration       |
            |       Received            |
```

### DHCP Ports

| Component | Port |
|---|---:|
| DHCP Server | UDP 67 |
| DHCP Client | UDP 68 |

### DHCP Troubleshooting

**Windows:**

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Linux:**

```bash
ip addr
ip route
```

Linux DHCP client commands vary by distribution and network manager.

### What Is APIPA?

APIPA stands for Automatic Private IP Addressing.

If a Windows device is configured to obtain an IPv4 address automatically but cannot contact a DHCP server, it may assign itself an address from:

```text
169.254.0.0/16
```

Example:

```text
169.254.10.20
```

An APIPA address often indicates a DHCP or network connectivity problem.

---

## 12. How DNS, DHCP, TCP and HTTP Work Together

Consider a user accessing a website from a laptop.

### Step 1: DHCP

The laptop obtains its IP configuration:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 192.168.1.1
```

### Step 2: DNS

The laptop resolves:

```text
www.example.com
```

into an IP address.

### Step 3: TCP

For traditional HTTPS over TCP, the laptop establishes a TCP connection to the server on port 443.

### Step 4: TLS

The client and server establish a secure TLS connection.

### Step 5: HTTPS

The browser sends an HTTPS request and receives the web page content.

### Complete Communication Flow

```text
       Laptop
          |
          | 1. DHCP
          |    Get IP Configuration
          |
          | 2. DNS
          |    Resolve Domain Name
          |
          | 3. TCP
          |    Establish Connection
          |
          | 4. TLS
          |    Establish Secure Session
          |
          | 5. HTTPS
          |    Request Web Page
          |
       Web Server
```

This is a simplified example. Modern browsers may use cached DNS results, existing connections, or HTTP/3 over QUIC.

---

## 13. Network Troubleshooting – Checking Ports

Sometimes a server responds to ping, but an application cannot connect.

This may happen because the required service is not running or its port is blocked.

### Example

A Linux server has the following configuration:

```text
Server IP : 192.168.1.100
SSH Port  : 22
HTTP Port : 80
HTTPS Port: 443
```

You can test whether a specific TCP port is reachable.

### Windows PowerShell

Test SSH connectivity:

```powershell
Test-NetConnection 192.168.1.100 -Port 22
```

Test HTTPS connectivity:

```powershell
Test-NetConnection 192.168.1.100 -Port 443
```

### Linux

If Netcat is installed:

```bash
nc -zv 192.168.1.100 22
```

Test HTTPS:

```bash
nc -zv 192.168.1.100 443
```

### Important Troubleshooting Concepts

| Scenario | Possible Reason |
|---|---|
| Ping succeeds, but SSH fails | SSH service stopped or TCP port 22 blocked |
| Ping fails, but website works | ICMP may be blocked |
| Website opens using IP but not domain name | DNS issue |
| Website does not open | DNS, routing, firewall, TLS, or web server issue |
| DHCP address is 169.254.x.x | DHCP assignment may have failed |
| Connection times out | Network path or firewall may be dropping traffic |
| Connection refused | Destination is reachable, but the service may not be listening on that port |

---

## 14. Quick Revision

| Topic | Key Point |
|---|---|
| Network Protocol | Rules for communication between devices |
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport with low overhead |
| TCP Three-Way Handshake | SYN, SYN-ACK, ACK |
| Port Number | Identifies an application or service endpoint |
| HTTP | Web communication |
| HTTPS | HTTP protected using TLS |
| FTP | Traditional file transfer |
| SFTP | Secure file transfer over SSH |
| SSH | Secure remote access |
| Telnet | Unencrypted remote access |
| SMTP | Sends email |
| POP3 | Retrieves email |
| IMAP | Accesses and synchronizes email |
| DNS | Resolves domain names |
| DHCP | Automatically assigns network configuration |
| DORA | Discover, Offer, Request, Acknowledge |
| APIPA | Automatic IPv4 address from 169.254.0.0/16 |
| Port 22 | SSH and SFTP |
| Port 53 | DNS |
| Port 80 | HTTP |
| Port 443 | HTTPS |
| Port 3389 | RDP |

---

## 15. Practice Quiz – Lesson 9

### Question 1

What is the full form of TCP?

A. Transfer Control Protocol  
B. Transmission Control Protocol  
C. Transport Communication Protocol  
D. Transmission Communication Process  

### Question 2

Which protocol provides reliable, connection-oriented data transmission?

A. UDP  
B. TCP  
C. ARP  
D. DNS  

### Question 3

Which protocol is connectionless?

A. TCP  
B. FTP  
C. UDP  
D. SSH  

### Question 4

What are the three steps of the TCP three-way handshake?

A. Discover, Offer, Request  
B. SYN, SYN-ACK, ACK  
C. Request, Response, Acknowledge  
D. Start, Connect, Finish  

### Question 5

What is the valid port number range?

A. 0–1024  
B. 1–1024  
C. 0–65535  
D. 1–99999  

### Question 6

Which port is commonly used by SSH?

A. 21  
B. 22  
C. 23  
D. 25  

### Question 7

Which port is commonly used by HTTPS?

A. 80  
B. 110  
C. 443  
D. 3389  

### Question 8

Which protocol is used to resolve domain names into IP addresses?

A. DHCP  
B. DNS  
C. FTP  
D. SMTP  

### Question 9

Which port is commonly used by DNS?

A. 22  
B. 25  
C. 53  
D. 443  

### Question 10

Which protocol automatically assigns IP addresses to network devices?

A. DNS  
B. FTP  
C. DHCP  
D. HTTP  

### Question 11

What does DORA stand for?

A. Discover, Offer, Request, Acknowledge  
B. Discover, Obtain, Receive, Assign  
C. Data, Offer, Request, Access  
D. Discover, Open, Resolve, Acknowledge  

### Question 12

Which UDP port is used by a DHCP server?

A. 53  
B. 67  
C. 68  
D. 69  

### Question 13

Which protocol is primarily used to send email?

A. POP3  
B. IMAP  
C. SMTP  
D. FTP  

### Question 14

Which protocol is commonly used to synchronize email across multiple devices?

A. SMTP  
B. IMAP  
C. Telnet  
D. TFTP  

### Question 15

Which protocol uses TCP port 22 for secure remote access?

A. Telnet  
B. SSH  
C. HTTP  
D. FTP  

### Question 16

Which protocol provides secure file transfer over SSH?

A. FTP  
B. TFTP  
C. SFTP  
D. SMTP  

### Question 17

Which address range is used by APIPA?

A. 10.0.0.0/8  
B. 172.16.0.0/12  
C. 169.254.0.0/16  
D. 192.168.0.0/16  

### Question 18

Which HTTP status code indicates that a requested resource was not found?

A. 200  
B. 301  
C. 403  
D. 404  

### Question 19

Which command can test whether TCP port 443 is reachable from Windows PowerShell?

A. ping 443  
B. Test-NetConnection server -Port 443  
C. ipconfig /443  
D. arp -a 443  

### Question 20

Which statement about UDP is correct?

A. UDP guarantees delivery of every packet.  
B. UDP establishes a TCP three-way handshake.  
C. UDP has no built-in retransmission mechanism.  
D. UDP always uses port 53.  

---

## 16. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – Transmission Control Protocol | TCP is a transport-layer protocol. |
| 2 | B – TCP | TCP provides reliable, connection-oriented communication. |
| 3 | C – UDP | UDP sends datagrams without establishing a connection first. |
| 4 | B – SYN, SYN-ACK, ACK | These three messages establish a TCP connection. |
| 5 | C – 0–65535 | TCP and UDP use 16-bit port numbers. |
| 6 | B – 22 | SSH commonly uses TCP port 22. |
| 7 | C – 443 | HTTPS commonly uses port 443. |
| 8 | B – DNS | DNS translates domain names into IP addresses. |
| 9 | C – 53 | DNS commonly uses UDP and TCP port 53. |
| 10 | C – DHCP | DHCP automatically provides network configuration. |
| 11 | A – Discover, Offer, Request, Acknowledge | These are the four DHCP address-assignment steps. |
| 12 | B – 67 | DHCP servers listen on UDP port 67. |
| 13 | C – SMTP | SMTP is used to send email. |
| 14 | B – IMAP | IMAP synchronizes email with the mail server. |
| 15 | B – SSH | SSH provides encrypted remote access. |
| 16 | C – SFTP | SFTP transfers files securely over SSH. |
| 17 | C – 169.254.0.0/16 | APIPA uses the link-local IPv4 address range. |
| 18 | D – 404 | HTTP 404 indicates that the requested resource was not found. |
| 19 | B – Test-NetConnection server -Port 443 | This PowerShell command tests TCP connectivity to port 443. |
| 20 | C – UDP has no built-in retransmission mechanism | UDP does not guarantee delivery or provide built-in retransmission. |

---

## 17. Practical Activities

### Activity 1: Identify Your Network Services

Run the following commands:

```powershell
ipconfig /all
```

```powershell
nslookup google.com
```

Identify your DNS server and observe the resolved IP addresses.

### Activity 2: Test Common TCP Ports

Run the following commands in PowerShell:

```powershell
Test-NetConnection google.com -Port 443
```

```powershell
Test-NetConnection google.com -Port 80
```

Observe the `TcpTestSucceeded` result.

### Activity 3: Explore DNS Cache

Run:

```powershell
ipconfig /displaydns
```

Clear the cache:

```powershell
ipconfig /flushdns
```

Run the display command again and observe the changes.

### Activity 4: Understand TCP and UDP Connections

On Windows, run:

```powershell
netstat -ano
```

To display TCP connections:

```powershell
netstat -an -p tcp
```

To display UDP endpoints:

```powershell
netstat -an -p udp
```

Observe local addresses, remote addresses, ports, and TCP states.

### Activity 5: Explore Linux Listening Ports

On Linux, run:

```bash
ss -tuln
```

To display processes associated with listening sockets, where permissions allow:

```bash
sudo ss -tulnp
```

Identify listening TCP and UDP ports.

### Activity 6: Understand DHCP Configuration

On Windows, run:

```powershell
ipconfig /all
```

Identify:

- DHCP Enabled.
- DHCP Server.
- IPv4 Address.
- Lease Obtained.
- Lease Expires.

---

## 18. Interview Questions

1. What is a network protocol?
2. Explain the difference between TCP and UDP.
3. Explain the TCP three-way handshake.
4. What is a port number?
5. What is the difference between an IP address and a port number?
6. What is the difference between HTTP and HTTPS?
7. What is TLS?
8. What is the difference between FTP and SFTP?
9. Why is SSH preferred over Telnet?
10. What is the difference between SMTP, POP3, and IMAP?
11. What is DNS and how does it work?
12. Explain common DNS record types.
13. What is DHCP?
14. Explain the DHCP DORA process.
15. What is APIPA?
16. What is the difference between TCP port 67 and UDP port 68?
17. What is the purpose of port 443?
18. What is the difference between a connection timeout and connection refused?
19. How do you check whether a TCP port is reachable from Windows?
20. How do you identify listening ports on Linux?

---

## 19. Next Lesson Preview

# Lesson 10 – Network Security Fundamentals

In the next lesson, we will cover the basic security concepts used to protect computer networks.

Topics:

1. What is network security?
2. Firewall fundamentals.
3. Hardware firewall vs software firewall.
4. Stateful vs stateless firewall.
5. Inbound vs outbound traffic.
6. Network Access Control Lists (ACLs).
7. VPN fundamentals.
8. Encryption and authentication basics.
9. IDS vs IPS.
10. Proxy server fundamentals.
11. Common network security threats.
12. Basic network security troubleshooting.

**End of Lesson 9**

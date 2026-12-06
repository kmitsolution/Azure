 
# Lesson 8 – Network Communication and Routing Fundamentals

## 1. Learning Objectives

By the end of this lesson, you will understand:

- How devices communicate within the same network.
- How devices communicate across different networks.
- The role of a default gateway.
- How ARP resolves IP addresses to MAC addresses.
- How routers forward network packets.
- What a routing table is.
- The difference between static and dynamic routing.
- Unicast, broadcast, and multicast communication.
- The purpose of TTL, Ping, and Traceroute.
- Basic network connectivity troubleshooting.

---

## 2. How Devices Communicate on a Network

When one computer sends data to another computer, the communication process depends on whether the destination device belongs to the same IP network or a different IP network.

There are two common scenarios:

1. Communication within the same network.
2. Communication between different networks.

### Scenario 1: Communication Within the Same Network

Consider the following network:

| Device | IP Address | Subnet Mask |
|---|---|---|
| Computer A | 192.168.1.10 | 255.255.255.0 |
| Computer B | 192.168.1.20 | 255.255.255.0 |

Both computers belong to the same network:

`192.168.1.0/24`

Computer A wants to send data to Computer B.

**Communication process:**

1. Computer A checks its own IP address and subnet mask.
2. It determines the destination IP address belongs to the same network.
3. Computer A needs the destination device's MAC address.
4. It uses ARP (Address Resolution Protocol) to discover Computer B's MAC address.
5. Computer A sends an Ethernet frame containing Computer B's MAC address.
6. The switch forwards the frame to Computer B.
7. Computer B receives and processes the data.

**Important:** Communication between devices in the same subnet normally does not require a router.

### Scenario 2: Communication Between Different Networks

Consider the following network:

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Computer A | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Computer B | 192.168.2.20 | 255.255.255.0 | 192.168.2.1 |

Computer A wants to communicate with Computer B.

- Computer A belongs to network `192.168.1.0/24`.
- Computer B belongs to network `192.168.2.0/24`.

These are different networks.

**Communication process:**

1. Computer A checks the destination IP address.
2. It determines that Computer B belongs to a different network.
3. Computer A sends the packet to its default gateway.
4. It uses ARP to discover the MAC address of the default gateway.
5. The router receives the Ethernet frame.
6. The router examines the destination IP address.
7. It checks its routing table to identify the next destination.
8. The router forwards the packet towards the destination network.
9. Computer B receives the packet.

**Important:** Communication between different IP networks requires routing through a router or another Layer 3 device.

---

## 3. What Is ARP (Address Resolution Protocol)?

ARP stands for Address Resolution Protocol.

It is used in IPv4 networks to discover the MAC address associated with an IPv4 address on the local network.

### Why Do We Need ARP?

Devices use IP addresses for logical addressing, but Ethernet communication on a local network uses MAC addresses.

For example:

| Address Type | Example |
|---|---|
| Source IP | 192.168.1.10 |
| Destination IP | 192.168.1.20 |
| Destination MAC | 00:1A:2B:3C:4D:5E |

If Computer A knows Computer B's IP address but does not know its MAC address, it uses ARP.

### How ARP Works

ARP follows a request-and-reply process.

**Step 1: ARP Request**

Computer A broadcasts an ARP request:

"Who has IP address 192.168.1.20? Tell 192.168.1.10."

The request is sent as a broadcast on the local network.

**Step 2: ARP Reply**

Computer B recognizes its IP address and responds:

"192.168.1.20 is at 00:1A:2B:3C:4D:5E."

**Step 3: ARP Cache**

Computer A stores the IP-to-MAC mapping temporarily in its ARP cache.

It can reuse this mapping instead of sending another ARP request immediately.

### Important ARP Points

- ARP is used with IPv4.
- ARP resolves IPv4 addresses to MAC addresses.
- ARP requests are broadcast on the local network.
- ARP replies are normally unicast.
- IPv6 uses Neighbor Discovery Protocol (NDP), not ARP.

### ARP Commands

**Windows:**

```powershell
arp -a
```

**Linux:**

```bash
ip neigh
```

These commands display the local neighbor or ARP cache entries.

---

## 4. What Is a Default Gateway?

A default gateway is the network device that forwards traffic from a local network to other networks when no more specific route is available.

In most small networks, the default gateway is the router's LAN interface.

### Example

Suppose your computer has the following configuration:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 8.8.8.8
```

If your computer wants to communicate with:

- `192.168.1.20` – same network, so it sends traffic directly to the destination device.
- `192.168.2.20` – different network, so it sends traffic to the default gateway.
- `8.8.8.8` – different network, so it sends traffic to the default gateway.

### What Happens If the Default Gateway Is Missing?

Your computer may communicate with devices in its local subnet, but it generally cannot reach devices on other networks.

**Remember:**

- IP address identifies the device logically.
- Subnet mask identifies the local network.
- Default gateway provides a path to other networks.
- DNS translates domain names into IP addresses.

---

## 5. What Is a Router?

A router is a Layer 3 networking device in the OSI model.

Its primary responsibility is to forward IP packets between different networks.

### Main Functions of a Router

1. Connects different IP networks.
2. Examines destination IP addresses.
3. Uses a routing table to select a path.
4. Forwards packets to the next hop or destination network.
5. Separates broadcast domains by default.

### Example Network

```text
                 Network A
               192.168.1.0/24
                      |
                 Computer A
                192.168.1.10
                      |
                   Switch
                      |
               192.168.1.1
                   Router
               192.168.2.1
                      |
                   Switch
                      |
                 Computer B
                192.168.2.20
                      |
                 Network B
               192.168.2.0/24
```

The router connects Network A and Network B.

When Computer A communicates with Computer B, the router forwards the IP packet between the two networks.

### Switch vs Router

| Feature | Switch | Router |
|---|---|---|
| OSI Layer | Layer 2 (traditional Ethernet switch) | Layer 3 |
| Address Used | MAC address | IP address |
| Main Function | Connects devices within a LAN | Connects different IP networks |
| Forwarding Information | MAC address table | Routing table |
| Broadcast Domain | Normally one per VLAN | Separates networks by default |

**Note:** Multilayer switches can also perform Layer 3 routing.

---

## 6. What Is a Routing Table?

A routing table is a collection of network routes maintained by a computer or router.

It helps determine where packets should be forwarded.

Whenever a device needs to send a packet, it checks its routing table to find the best matching route.

### Example Routing Table

Consider the following simplified routing table:

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly Connected | Ethernet 1 |
| 192.168.2.0/24 | 10.0.0.2 | Ethernet 2 |
| 10.0.0.0/24 | Directly Connected | Ethernet 2 |
| 0.0.0.0/0 | 10.0.0.1 | Ethernet 2 |

### Understanding the Routing Table

**1. Directly Connected Route**

The destination network is directly connected to the router.

The router can forward traffic through the corresponding interface.

**2. Next Hop**

The next hop is the IP address of the next router to which the packet should be forwarded.

**3. Default Route**

`0.0.0.0/0` represents the default IPv4 route.

It is used when no more specific route matches the destination.

For example, if the router does not have a specific route for a destination, it can forward the packet to the default route's next hop.

### Longest Prefix Match

Routers use the longest prefix match rule when multiple routes match a destination IP address.

The route with the most specific matching prefix is preferred.

Example:

| Route | Prefix |
|---|---|
| 192.168.0.0/16 | Less specific |
| 192.168.1.0/24 | More specific |
| 192.168.1.128/25 | Most specific |

For destination `192.168.1.150`, the router selects:

`192.168.1.128/25`

because it is the longest matching prefix.

---

## 7. Static Routing vs Dynamic Routing

Routers need routing information to forward packets.

There are two common ways to configure routes:

1. Static Routing
2. Dynamic Routing

### Static Routing

Static routing means an administrator manually configures routes on a router.

Example:

An administrator configures a route to reach network `192.168.2.0/24` through next-hop router `10.0.0.2`.

**Advantages:**

- Simple for small networks.
- Predictable routing behavior.
- No routing protocol overhead.
- Useful for specific or fixed routes.

**Disadvantages:**

- Requires manual configuration.
- Difficult to manage in large networks.
- Routes do not automatically adapt to network changes.

### Dynamic Routing

Dynamic routing allows routers to learn and exchange routing information using routing protocols.

Routers can automatically update their routing tables when network topology changes.

Examples of routing protocols:

| Protocol | Full Form | Purpose |
|---|---|---|
| RIP | Routing Information Protocol | Distance-vector routing |
| OSPF | Open Shortest Path First | Link-state routing |
| BGP | Border Gateway Protocol | Exchanges routes between autonomous systems |

**Advantages:**

- Automatically learns routes.
- Can adapt to network changes.
- Suitable for larger networks.
- Reduces manual route maintenance.

**Disadvantages:**

- Requires protocol configuration.
- Uses CPU, memory, and network resources.
- Can be more complex to troubleshoot.

### Static vs Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
|---|---|---|
| Configuration | Manual | Uses routing protocols |
| Route Updates | Manual | Automatic |
| Scalability | Limited | Better for large networks |
| Complexity | Simple for small networks | More complex |
| Resource Usage | Generally low | Uses additional resources |
| Example | Manually configured route | OSPF, RIP, BGP |

---

## 8. Types of Network Communication

Network communication can be classified based on how data is delivered.

The three important types are:

1. Unicast
2. Broadcast
3. Multicast

### 8.1 Unicast

Unicast means one-to-one communication.

One sender sends data to one specific receiver.

Example:

Computer A sends a file to Computer B.

```text
Computer A  ---------->  Computer B
  Sender                    Receiver
```

Common examples:

- Opening a website.
- Sending an email.
- Connecting to a remote server.

### 8.2 Broadcast

Broadcast means one-to-all communication within a broadcast domain.

A device sends a message to all devices in the local broadcast domain.

Example:

An ARP request asks all devices on the local network:

"Who has IP address 192.168.1.20?"

```text
                 Computer A
                      |
            Broadcast Message
                      |
          -----------------------
          |          |          |
       PC 1        PC 2       PC 3
```

Common examples:

- ARP requests.
- DHCP Discover messages in a typical IPv4 local network.

**Important:** Routers do not normally forward Layer 2 broadcasts between separate networks.

### 8.3 Multicast

Multicast means one-to-many communication where data is sent to a selected group of receivers.

Only devices that are members of the multicast group are intended to receive the multicast traffic.

Example:

A company sends a live video stream to a group of employees who have joined the multicast group.

```text
                  Server
                     |
              Multicast Traffic
                     |
             -----------------
             |       |       |
            PC 1    PC 2    PC 3

          PC 4 is not in the group
```

Common examples:

- Live video distribution.
- Online training broadcasts.
- Some routing protocol communications.

### Unicast vs Broadcast vs Multicast

| Type | Communication | Example |
|---|---|---|
| Unicast | One-to-one | Computer to web server |
| Broadcast | One-to-all in a broadcast domain | ARP request |
| Multicast | One-to-selected group | Multicast video stream |

---

## 9. What Is TTL (Time to Live)?

TTL stands for Time to Live.

In IPv4, TTL is a field in the IP header that limits how many router hops a packet can pass through.

Each router that forwards an IPv4 packet decreases its TTL value by at least 1.

When TTL reaches zero, the packet is discarded.

This prevents packets from circulating indefinitely because of routing loops.

### Example

Suppose a packet starts with:

```text
TTL = 64
```

After passing through three routers:

```text
64 -> 63 -> 62 -> 61
```

The remaining TTL is 61.

**Important:** IPv6 uses a similar field called Hop Limit.

---

## 10. What Is Ping?

Ping is a network troubleshooting utility used to test IP connectivity between devices.

It commonly uses ICMP (Internet Control Message Protocol).

Ping sends ICMP Echo Request messages and waits for ICMP Echo Reply messages.

### Example

Test connectivity to a device:

**Windows:**

```powershell
ping 192.168.1.1
```

**Linux:**

```bash
ping 192.168.1.1
```

Example output:

```text
Reply from 192.168.1.1:
bytes=32 time=2ms TTL=64
```

### What Does Ping Tell Us?

- Whether a destination responds to ICMP Echo Requests.
- Approximate round-trip time.
- Packet loss, if requests do not receive replies.
- The TTL value in the response.

### Important Points

- Ping commonly uses ICMP.
- ICMP does not use TCP or UDP ports.
- A failed ping does not always mean the destination is unavailable.
- Firewalls may block ICMP traffic.

---

## 11. What Is Traceroute / Tracert?

Traceroute is a network troubleshooting utility used to identify the path packets take towards a destination.

It helps identify the routers, also called hops, between the source and destination.

Different operating systems use different command names.

| Operating System | Command |
|---|---|
| Windows | `tracert` |
| Linux | `traceroute` |

### Windows Example

```powershell
tracert google.com
```

### Linux Example

```bash
traceroute google.com
```

### How Traceroute Works

Traceroute uses packets with progressively increasing TTL values.

**Step 1:**

It sends a packet with TTL = 1.

The first router decreases TTL to zero and normally returns an ICMP Time Exceeded message.

**Step 2:**

It sends another packet with TTL = 2.

The second router normally returns an ICMP Time Exceeded message.

**Step 3:**

It continues increasing TTL until it reaches the destination or reaches its configured limit.

### Example Output

```text
Tracing route to example.com

1    192.168.1.1
2    10.10.0.1
3    172.16.0.1
4    Destination reached
```

The output shows the routers or hops encountered along the path.

**Important:** Some routers do not respond to traceroute probes. A timeout at a hop does not necessarily mean that traffic cannot continue beyond that router.

### Ping vs Traceroute

| Feature | Ping | Traceroute |
|---|---|---|
| Purpose | Tests connectivity | Identifies network path |
| Protocol | ICMP Echo Request/Reply | Uses TTL-based probes |
| Output | Response time and packet loss | Intermediate hops |
| Use Case | Is destination responding? | Where might the path be failing? |
| Windows Command | `ping` | `tracert` |
| Linux Command | `ping` | `traceroute` |

---

## 12. Practical Network Troubleshooting Commands

### Windows Commands

**1. View IP configuration**

```powershell
ipconfig
```

**2. View detailed IP configuration**

```powershell
ipconfig /all
```

**3. Test connectivity to the default gateway**

```powershell
ping 192.168.1.1
```

**4. View ARP cache**

```powershell
arp -a
```

**5. View routing table**

```powershell
route print
```

**6. Trace the network path**

```powershell
tracert google.com
```

**7. Check DNS resolution**

```powershell
nslookup google.com
```

### Linux Commands

**1. View IP addresses**

```bash
ip addr
```

**2. View routing table**

```bash
ip route
```

**3. View neighbor or ARP cache**

```bash
ip neigh
```

**4. Test connectivity**

```bash
ping -c 4 192.168.1.1
```

**5. Trace network path**

```bash
traceroute google.com
```

**6. Check DNS resolution**

```bash
nslookup google.com
```

---

## 13. Practical Troubleshooting Scenario

Consider the following situation:

A computer can communicate with other computers in the same office but cannot access the Internet.

### Network Configuration

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 192.168.1.1
```

### Troubleshooting Steps

**Step 1: Check IP configuration**

```powershell
ipconfig /all
```

Verify:

- IP address.
- Subnet mask.
- Default gateway.
- DNS server.

**Step 2: Ping the local gateway**

```powershell
ping 192.168.1.1
```

If this fails, investigate the local network, cable, Wi-Fi, switch, or gateway.

**Step 3: Ping a public IP address**

```powershell
ping 8.8.8.8
```

If this succeeds but a domain name cannot be resolved, investigate DNS.

**Step 4: Test DNS resolution**

```powershell
nslookup google.com
```

If DNS resolution fails, check the DNS server configuration and availability.

**Step 5: Trace the route**

```powershell
tracert 8.8.8.8
```

This helps identify where the path may be failing.

### Troubleshooting Summary

| Test | Possible Problem If It Fails |
|---|---|
| Ping another local computer | Local network, firewall, or host issue |
| Ping default gateway | Local connectivity or gateway issue |
| Ping public IP | Routing or Internet connectivity issue |
| Resolve domain using nslookup | DNS issue |
| Tracert | Helps locate a possible routing-path problem |

Remember that firewall rules, ICMP filtering, and network policies can affect these tests.

---

## 14. Quick Revision

| Topic | Key Point |
|---|---|
| Same Network Communication | Devices communicate directly using local Layer 2 delivery |
| Different Network Communication | Traffic is forwarded through a router |
| ARP | Resolves IPv4 address to MAC address |
| Default Gateway | Provides a path to other networks |
| Router | Forwards packets between IP networks |
| Routing Table | Contains routes used to forward packets |
| Static Routing | Routes configured manually |
| Dynamic Routing | Routes learned using routing protocols |
| Unicast | One-to-one communication |
| Broadcast | One-to-all within a broadcast domain |
| Multicast | One-to-selected group |
| TTL | Limits the number of router hops |
| Ping | Tests connectivity using ICMP Echo messages |
| Traceroute | Identifies intermediate network hops |

---

## 15. Practice Quiz – Lesson 8

### Question 1

Which device is primarily responsible for forwarding packets between different IP networks?

A. Hub  
B. Switch  
C. Router  
D. Repeater  

### Question 2

Which protocol resolves an IPv4 address into a MAC address?

A. DNS  
B. ARP  
C. DHCP  
D. HTTP  

### Question 3

What is the primary purpose of a default gateway?

A. Assign IP addresses  
B. Translate domain names  
C. Forward traffic to other networks  
D. Store MAC addresses  

### Question 4

Two computers belong to the same IP subnet. Which device normally forwards their Ethernet frames?

A. Router  
B. Switch  
C. DNS server  
D. Firewall only  

### Question 5

Which routing table entry represents the default IPv4 route?

A. 192.168.1.0/24  
B. 255.255.255.255/32  
C. 0.0.0.0/0  
D. 127.0.0.1/8  

### Question 6

Which routing method requires an administrator to configure routes manually?

A. Dynamic routing  
B. Static routing  
C. Multicast routing only  
D. Broadcast routing  

### Question 7

Which of the following is a dynamic routing protocol?

A. ARP  
B. DNS  
C. OSPF  
D. DHCP  

### Question 8

What is unicast communication?

A. One-to-all  
B. One-to-one  
C. One-to-selected group  
D. All-to-all  

### Question 9

An ARP request is normally sent as which type of communication?

A. Unicast  
B. Broadcast  
C. Multicast  
D. Anycast  

### Question 10

What is multicast communication?

A. One sender to one receiver  
B. One sender to all devices  
C. One sender to a selected group  
D. One receiver to all senders  

### Question 11

What happens when an IPv4 packet's TTL reaches zero?

A. It is delivered to the destination  
B. It is discarded  
C. It is converted into TCP  
D. It is sent to the DNS server  

### Question 12

Which protocol is commonly used by the ping command?

A. TCP  
B. UDP  
C. ICMP  
D. ARP  

### Question 13

Which command displays the routing table in Windows?

A. ipconfig  
B. arp -a  
C. route print  
D. nslookup  

### Question 14

Which Windows command identifies the intermediate hops towards a destination?

A. ping  
B. tracert  
C. ipconfig  
D. hostname  

### Question 15

Which routing rule selects the most specific matching route?

A. First route match  
B. Lowest IP address  
C. Longest prefix match  
D. Broadcast matching  

### Question 16

A computer can ping `8.8.8.8` but cannot resolve `google.com`. Which service should you investigate first?

A. DHCP  
B. DNS  
C. ARP  
D. NAT  

### Question 17

Which protocol does IPv6 use for neighbor discovery instead of ARP?

A. ICMPv6 Neighbor Discovery Protocol  
B. DHCPv4  
C. FTP  
D. SNMP  

### Question 18

What is the main purpose of a router's routing table?

A. Store user passwords  
B. Store domain names  
C. Determine where packets should be forwarded  
D. Assign MAC addresses  

### Question 19

Which statement about routers and broadcasts is generally correct?

A. Routers forward all Layer 2 broadcasts  
B. Routers normally separate broadcast domains  
C. Routers do not use IP addresses  
D. Routers work only with MAC addresses  

### Question 20

Which command displays the neighbor cache on Linux?

A. ip route  
B. ip addr  
C. ip neigh  
D. hostname  

---

## 16. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | C – Router | A router forwards packets between different IP networks. |
| 2 | B – ARP | ARP discovers the MAC address associated with an IPv4 address. |
| 3 | C – Forward traffic to other networks | The default gateway provides an exit path from the local network. |
| 4 | B – Switch | A Layer 2 switch forwards Ethernet frames within a LAN or VLAN. |
| 5 | C – 0.0.0.0/0 | This route matches destinations when no more specific route exists. |
| 6 | B – Static routing | Static routes are manually configured by administrators. |
| 7 | C – OSPF | OSPF is a dynamic link-state routing protocol. |
| 8 | B – One-to-one | Unicast sends data from one sender to one receiver. |
| 9 | B – Broadcast | ARP requests are broadcast on the local network. |
| 10 | C – One sender to a selected group | Multicast delivers traffic to group members. |
| 11 | B – It is discarded | IPv4 routers decrement TTL, and a packet is discarded when TTL expires. |
| 12 | C – ICMP | Ping commonly uses ICMP Echo Request and Echo Reply messages. |
| 13 | C – route print | This Windows command displays the routing table. |
| 14 | B – tracert | Tracert displays the network hops towards a destination. |
| 15 | C – Longest prefix match | The most specific matching route is selected. |
| 16 | B – DNS | DNS translates domain names into IP addresses. |
| 17 | A – ICMPv6 Neighbor Discovery Protocol | IPv6 uses NDP for neighbor discovery. |
| 18 | C – Determine where packets should be forwarded | The routing table contains destination routes and forwarding information. |
| 19 | B – Routers normally separate broadcast domains | Routers do not normally forward Layer 2 broadcasts between networks. |
| 20 | C – ip neigh | This Linux command displays neighbor information. |

---

## 17. Practical Activities

### Activity 1: Check Your Network Configuration

Run the following command:

```powershell
ipconfig /all
```

Identify:

- Your IPv4 address.
- Your subnet mask.
- Your default gateway.
- Your DNS server.

### Activity 2: Test Local Connectivity

Ping your default gateway:

```powershell
ping <default-gateway-ip>
```

Then ping another computer on your local network.

### Activity 3: Explore ARP

Run:

```powershell
arp -a
```

Observe the IP addresses and corresponding MAC addresses.

### Activity 4: Explore the Routing Table

Run:

```powershell
route print
```

Identify:

- Network destination.
- Netmask.
- Gateway.
- Interface.
- Default route.

### Activity 5: Trace a Network Path

Run:

```powershell
tracert google.com
```

Observe the intermediate hops.

### Activity 6: Linux Network Commands

If you have a Linux machine, run:

```bash
ip addr
ip route
ip neigh
ping -c 4 8.8.8.8
traceroute google.com
```

Compare the information displayed by Windows and Linux.

---

## 18. Interview Questions

1. What happens when a computer communicates with another computer in the same subnet?
2. What happens when a computer communicates with a device in a different subnet?
3. What is ARP and why is it required?
4. What is the difference between an IP address and a MAC address?
5. What is a default gateway?
6. What is the difference between a switch and a router?
7. What is a routing table?
8. What is a default route?
9. What is the difference between static and dynamic routing?
10. Explain unicast, broadcast, and multicast.
11. What is TTL and why is it important?
12. What is the difference between Ping and Traceroute?
13. Why might ping fail even when a server is available?
14. What is longest prefix match?
15. What protocol does IPv6 use instead of ARP?

---

## 19. Next Lesson Preview

### Lesson 9 – Network Services and Protocols

In the next lesson, we will study common network services and protocols used in enterprise networks.

Topics:

1. What are network protocols?
2. TCP vs UDP.
3. TCP three-way handshake.
4. Common network ports.
5. HTTP and HTTPS.
6. FTP and SFTP.
7. SSH and Telnet.
8. SMTP, POP3, and IMAP.
9. DNS in more detail.
10. DHCP in more detail.
11. Common troubleshooting scenarios involving ports and protocols.

**End of Lesson 8**

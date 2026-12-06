# Lesson 4: IP Addressing Fundamentals

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand what an IP address is.
- Explain why IP addresses are required.
- Understand IPv4 addressing.
- Understand IPv6 addressing.
- Differentiate between IPv4 and IPv6.
- Understand public and private IP addresses.
- Differentiate between static and dynamic IP addresses.
- Understand DHCP and how it assigns IP addresses.
- Understand DNS and name resolution.
- Understand the purpose of a default gateway.
- Differentiate between a MAC address and an IP address.

---

## 2. What is an IP Address?

IP stands for Internet Protocol.

An IP address is a logical address assigned to a network interface so that devices can communicate using the Internet Protocol.

It helps identify the source and destination of network communication.

### Simple Example

Imagine an office with three computers.

Each computer needs an IP address to communicate over the network.

```text
        Office Network

    +-------------+
    | Computer A  |
    | 192.168.1.10|
    +-------------+

    +-------------+
    | Computer B  |
    | 192.168.1.20|
    +-------------+

    +-------------+
    | Computer C  |
    | 192.168.1.30|
    +-------------+
```

Here:

- Computer A has IP address 192.168.1.10.
- Computer B has IP address 192.168.1.20.
- Computer C has IP address 192.168.1.30.

These addresses help identify the devices' network interfaces for IP communication.

### Why Do We Need IP Addresses?

IP addresses are required for several reasons:

1. **Device Identification:** They provide logical addresses for network interfaces.
2. **Communication:** They help devices communicate with each other.
3. **Routing:** Routers use destination IP addresses to forward packets.
4. **Network Organization:** They help organize devices into different networks.

**Remember:** An IP address is a logical address used for communication over an IP network.

---

## 3. Types of IP Addresses

There are two major versions of IP addressing:

1. IPv4 – Internet Protocol Version 4.
2. IPv6 – Internet Protocol Version 6.

Let's understand both.

---

## 4. IPv4 – Internet Protocol Version 4

### What is IPv4?

IPv4 is the fourth version of the Internet Protocol.

It uses a 32-bit address to identify network interfaces.

An IPv4 address is represented using four decimal numbers separated by dots.

### Example

```text
192.168.1.10
```

An IPv4 address contains four sections called octets.

Each octet contains 8 bits.

```text
192       . 168       . 1         . 10
11000000  . 10101000  . 00000001  . 00001010
```

### IPv4 Address Structure

| Property | Description |
|---|---|
| Address Length | 32 bits |
| Number of Octets | 4 |
| Bits per Octet | 8 |
| Representation | Decimal |
| Separator | Dot (.) |
| Valid Octet Range | 0–255 |
| Example | 192.168.1.10 |

### How Many IPv4 Addresses Are Possible?

IPv4 uses 32 bits.

Each bit can have two possible values:

- 0
- 1

Therefore:

```text
Total IPv4 Addresses = 2^32

                     = 4,294,967,296
```

This gives approximately 4.3 billion possible IPv4 addresses.

### Another Example

```text
10.10.20.5
172.16.10.20
192.168.1.100
8.8.8.8
```

All these are valid IPv4 address formats.

**Important Points**

- IPv4 uses 32 bits.
- It contains four octets.
- Each octet ranges from 0 to 255.
- It uses dotted-decimal notation.
- Example: 192.168.1.10.

---

## 5. IPv6 – Internet Protocol Version 6

### What is IPv6?

IPv6 stands for Internet Protocol Version 6.

It was developed to address the limitations of IPv4, particularly the limited number of available addresses.

IPv6 uses a 128-bit address.

Unlike IPv4, IPv6 is represented using hexadecimal numbers separated by colons.

### Example

```text
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

An IPv6 address contains eight groups.

Each group contains 16 bits.

### IPv6 Address Structure

| Property | Description |
|---|---|
| Address Length | 128 bits |
| Number of Groups | 8 |
| Bits per Group | 16 |
| Representation | Hexadecimal |
| Separator | Colon (:) |
| Example | 2001:db8:85a3::8a2e:370:7334 |

### How Many IPv6 Addresses Are Possible?

IPv6 uses 128 bits.

```text
Total IPv6 Addresses = 2^128
```

This provides an extremely large address space.

### IPv6 Address Shortening

IPv6 allows addresses to be shortened using two rules:

**Rule 1: Remove leading zeros in a group.**

Original:

```text
2001:0db8:0000:0000:0000:0000:0000:0001
```

After removing leading zeros:

```text
2001:db8:0:0:0:0:0:1
```

**Rule 2: Replace one continuous sequence of zero groups with double colons (::).**

Shortened address:

```text
2001:db8::1
```

The double colon can be used only once in an IPv6 address because otherwise the original number of groups would be ambiguous.

### IPv6 Example

```text
2001:db8::1
```

This is a valid shortened IPv6 address.

**Important Points**

- IPv6 uses 128 bits.
- It contains eight groups of 16 bits.
- It uses hexadecimal representation.
- Groups are separated by colons.
- It provides a much larger address space than IPv4.

---

## 6. IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Full Form | Internet Protocol Version 4 | Internet Protocol Version 6 |
| Address Length | 32 bits | 128 bits |
| Representation | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Address Structure | 4 octets | 8 groups |
| Address Space | Approximately 4.3 billion | 2^128 |
| Example | 192.168.1.10 | 2001:db8::1 |
| Header | Variable length | Fixed base header of 40 bytes |
| Broadcast | Supported | No broadcast; multicast is used instead |

### Why Was IPv6 Introduced?

IPv4 has a limited address space.

As the number of internet-connected devices increased, the availability of public IPv4 addresses became a major concern.

IPv6 provides:

- A much larger address space.
- Simplified address configuration capabilities.
- Improved support for modern IP networking.
- No traditional broadcast addressing.

**Remember:**

- IPv4 = 32 bits.
- IPv6 = 128 bits.

---

## 7. Public IP Address

### What is a Public IP Address?

A public IP address is a globally unique IP address that can be routed across the public internet.

It is used when a network interface or service needs to communicate using a publicly routable address.

Public IPv4 addresses are generally allocated through an internet service provider or another authorized allocation process.

### Example

```text
8.8.8.8
1.1.1.1
```

These are examples of public IPv4 addresses.

### Where Are Public IP Addresses Used?

Examples:

- Public-facing web servers.
- Internet services.
- Network connections provided by an ISP.
- Publicly reachable services.

### Important Points

- Public IP addresses are globally routable.
- They are not part of the reserved private IPv4 ranges.
- They are commonly provided through an ISP.
- They allow communication using public internet routing.

---

## 8. Private IP Address

### What is a Private IP Address?

A private IP address is used inside a private network, such as a home, office or organization.

Private IPv4 addresses are not directly routable across the public internet.

They can be reused in different private networks.

### Example

Consider your home network.

```text
        Home Network

          Router
             |
       +-----+-----+
       |     |     |
     Laptop Mobile TV
       |     |     |
     .10    .11   .12
```

The devices may receive these addresses:

```text
Laptop : 192.168.1.10
Mobile : 192.168.1.11
TV     : 192.168.1.12
```

These are private IP addresses.

### Three Private IPv4 Address Ranges

Private IPv4 addresses are defined in RFC 1918.

| Range | CIDR | Traditional Class |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Class A range |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Class B range |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Class C range |

We will discuss IP address classes and CIDR notation in separate lessons.

### Why Do We Need Private IP Addresses?

Imagine an organization has 500 computers.

Assigning a separate public IPv4 address to every computer is unnecessary for most internal communication.

Instead, the organization can use private IP addresses internally.

A public-facing router or firewall can use Network Address Translation (NAT) to allow multiple private devices to communicate through a public IPv4 address.

### Important Points

- Private IP addresses are used inside private networks.
- They are not directly routable on the public internet.
- They can be reused in different private networks.
- NAT is commonly used to enable internet access from private IPv4 networks.

---

## 9. Public IP vs Private IP

| Feature | Public IP | Private IP |
|---|---|---|
| Usage | Public internet communication | Internal network communication |
| Uniqueness | Globally unique while allocated | Can be reused across private networks |
| Internet Routing | Globally routable | Not directly routable on the public internet |
| Assignment | ISP or authorized allocation | Network administrator or DHCP server |
| Example | 8.8.8.8 | 192.168.1.10 |

### Real-World Example

Suppose your home network has:

```text
Laptop : 192.168.1.10
Mobile : 192.168.1.11
TV     : 192.168.1.12
```

These devices use private IP addresses.

Your internet connection may also have a public IP address assigned by your ISP.

Your router can use NAT to allow multiple private devices to access the internet through that public address.

```text
 Laptop          Mobile          TV
192.168.1.10   192.168.1.11   192.168.1.12
     \             |             /
      \            |            /
           +---------------+
           |    Router     |
           |      NAT      |
           +---------------+
                  |
             Public IP
                  |
               Internet
```

**Important:** A private IP address does not mean a device cannot access the internet. It can access the internet through a suitable network gateway and NAT arrangement.

---

## 10. Static IP Address

### What is a Static IP Address?

A static IP address is an IP address that is configured manually or reserved so that a device consistently receives the same address.

### Example

Suppose an organization has an internal server.

The administrator configures:

```text
Server IP Address: 192.168.1.100
```

The server continues to use this address unless its configuration is changed.

### Where Are Static IP Addresses Used?

Static IP addresses are commonly used for:

- Servers.
- Network printers.
- Network devices.
- Infrastructure systems.
- Devices that require predictable addressing.

### Advantages

- Predictable IP address.
- Easier to locate specific devices.
- Useful for services that need a fixed address.

### Disadvantages

- Requires manual configuration or reservation management.
- Incorrect configuration can cause IP conflicts.
- Changes may require administrator involvement.

---

## 11. Dynamic IP Address

### What is a Dynamic IP Address?

A dynamic IP address is automatically assigned to a network interface, generally through DHCP.

The address is typically leased for a specific period.

The DHCP server may renew the lease or assign a different address later.

### Example

When you connect your laptop to home Wi-Fi, the network automatically assigns an IP address.

```text
Laptop IP Address: 192.168.1.105
```

When the device reconnects later, it may receive the same address or a different address depending on the DHCP configuration.

### Where Are Dynamic IP Addresses Used?

- Laptops.
- Mobile phones.
- Desktop computers.
- Guest devices.
- Home networks.

### Advantages

- Automatic IP configuration.
- Easier network administration.
- Reduces manual configuration.
- Helps avoid duplicate address assignments when DHCP is configured correctly.

### Disadvantages

- The IP address may change over time.
- Devices may need a reservation or static configuration when a predictable address is required.

---

## 12. Static IP vs Dynamic IP

| Feature | Static IP | Dynamic IP |
|---|---|---|
| Assignment | Manually configured or reserved | Automatically assigned |
| Address Changes | Normally remains the same | Can change over time |
| Management | Requires configuration or reservation management | Managed through DHCP |
| Common Usage | Servers, printers, network devices | Laptops, phones, desktops |
| Flexibility | Less automatic | More automatic |
| Administration | More manual effort | Easier for large numbers of clients |

**Remember:**

- Static IP = Predictable address.
- Dynamic IP = Automatically assigned address.

---

## 13. DHCP – Dynamic Host Configuration Protocol

### What is DHCP?

DHCP stands for Dynamic Host Configuration Protocol.

DHCP automatically provides IP configuration to devices when they join a network.

Without DHCP, an administrator would need to configure IP settings manually on each device.

### What Information Does DHCP Provide?

A DHCP server can provide:

1. IP Address.
2. Subnet Mask.
3. Default Gateway.
4. DNS Server Address.
5. Lease Duration.

### Example

Suppose your laptop connects to a home Wi-Fi network.

The DHCP server may provide:

```text
IP Address      : 192.168.1.105
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 192.168.1.1
```

Your laptop can now use this configuration to communicate over the network.

### How Does DHCP Work?

DHCP commonly uses a four-step process called DORA.

DORA stands for:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

### DHCP Process

```text
       DHCP Client                 DHCP Server

            |                           |
            |------ Discover ---------->|
            |                           |
            |<------- Offer ------------|
            |                           |
            |------ Request ----------->|
            |                           |
            |<----- Acknowledge --------|
            |                           |
```

### Step 1: Discover

The client searches for a DHCP server.

It broadcasts a DHCP Discover message on the local network.

### Step 2: Offer

The DHCP server offers an available IP address and configuration.

### Step 3: Request

The client requests the offered IP address.

### Step 4: Acknowledge

The DHCP server confirms the IP address assignment.

The client can now use the assigned configuration.

### DHCP Ports

| Component | UDP Port |
|---|---:|
| DHCP Server | 67 |
| DHCP Client | 68 |

### Advantages of DHCP

- Automatically assigns IP addresses.
- Reduces manual configuration.
- Centralizes IP address management.
- Helps avoid duplicate address assignments.
- Simplifies network administration.

### Important Points

- DHCP stands for Dynamic Host Configuration Protocol.
- DHCP automatically assigns IP configuration.
- DHCP uses UDP.
- Server port: 67.
- Client port: 68.
- DORA: Discover, Offer, Request, Acknowledge.

---

## 14. DNS – Domain Name System

### What is DNS?

DNS stands for Domain Name System.

DNS translates human-readable domain names into IP addresses.

People find it easier to remember names such as:

```text
www.google.com
```

Instead of remembering an IP address.

DNS helps devices find the IP address associated with a domain name.

### Why Do We Need DNS?

Computers use IP addresses for network communication.

However, remembering IP addresses for every website would be difficult.

DNS makes internet usage easier by allowing users to access websites using domain names.

### Example

Suppose you open:

```text
www.google.com
```

Your computer needs to find the IP address associated with that domain name.

DNS helps resolve the domain name.

### How DNS Works

1. You enter www.google.com in your browser.
2. Your computer checks its local DNS cache.
3. If the address is not cached, it sends a query to a DNS resolver.
4. The resolver obtains the required DNS information.
5. The IP address is returned.
6. Your computer can then communicate with the destination.

### DNS Resolution Diagram

```text
+------------+
|  Laptop    |
+------------+
      |
      | www.google.com
      |
      v
+------------+
| DNS Server |
+------------+
      |
      | Resolves domain name
      |
      v
+----------------+
| Destination IP |
|  Address       |
+----------------+
```

### Example

```text
Domain Name : www.google.com
IP Address  : Resolved through DNS
```

The actual IP address returned can vary depending on DNS configuration, location and service infrastructure.

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Identifies mail servers for a domain |
| NS | Identifies authoritative name servers |
| TXT | Stores text information associated with a domain |

### DNS Port

DNS commonly uses:

- UDP port 53.
- TCP port 53.

### Important Points

- DNS stands for Domain Name System.
- DNS resolves domain names into IP addresses.
- A record is used for IPv4.
- AAAA record is used for IPv6.
- MX record identifies mail servers.
- DNS commonly uses port 53.

---

## 15. Default Gateway

### What is a Default Gateway?

A default gateway is the next-hop network device to which a computer sends packets when the destination is outside its local IP network.

In a typical home or office network, the router acts as the default gateway.

### Why Do We Need a Default Gateway?

Consider a laptop connected to a home network.

Its network configuration is:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
```

Suppose the laptop wants to communicate with another computer:

```text
192.168.1.20
```

If both devices are in the same subnet, the laptop can communicate directly over the local network.

Now suppose the laptop wants to communicate with a public internet destination.

The destination is outside its local subnet.

The laptop sends the packet to its default gateway.

### How Default Gateway Works

1. The computer checks the destination IP address.
2. It determines whether the destination is on the local subnet.
3. If the destination is outside the local subnet, the computer sends the packet to its default gateway.
4. The router receives the packet.
5. The router forwards it toward the destination using its routing information.

### Example

```text
       Laptop
   192.168.1.10
         |
         |
      Router
   192.168.1.1
         |
         |
      Internet
```

### Important Points

- A default gateway provides a path to other networks.
- It is commonly the IP address of a router.
- Devices use it when the destination is outside their local subnet.
- It is normally configured manually or provided by DHCP.

---

## 16. MAC Address vs IP Address

We studied MAC addresses in Lesson 2.

Now let's compare them with IP addresses.

| Feature | MAC Address | IP Address |
|---|---|---|
| Full Form | Media Access Control | Internet Protocol |
| Type | Link-layer address | Logical network address |
| Purpose | Identifies a network interface on a local link | Identifies an interface for IP communication |
| OSI Layer | Layer 2 | Layer 3 |
| Address Length | Commonly 48 bits for Ethernet/Wi-Fi MAC | IPv4: 32 bits; IPv6: 128 bits |
| Assignment | Usually assigned by manufacturer or configured in software | Manually configured or automatically assigned |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |

### Simple Example

Suppose two computers are connected to a switch.

Each network interface has:

- A MAC address.
- An IP address.

The MAC address is used for local Ethernet frame delivery.

The IP address is used for logical addressing and routing across IP networks.

**Remember:**

- MAC Address = Layer 2.
- IP Address = Layer 3.

---

## 17. Complete Example – How IP Addressing Works Together

Let's understand how these concepts work in a typical home network.

Consider the following devices:

- Laptop.
- Desktop.
- Mobile phone.
- Wireless router.
- Internet connection.

### Network Configuration

| Device | Private IP Address |
|---|---|
| Router | 192.168.1.1 |
| Laptop | 192.168.1.10 |
| Desktop | 192.168.1.20 |
| Mobile | 192.168.1.30 |

Assume the router also provides DHCP and DNS forwarding.

### What Happens When the Laptop Connects to Wi-Fi?

**Step 1: Network Connection**

The laptop connects to the wireless network.

**Step 2: DHCP**

The DHCP server provides the laptop with:

```text
IP Address      : 192.168.1.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.1.1
DNS Server      : 192.168.1.1
```

**Step 3: DNS**

The user opens:

```text
www.google.com
```

The laptop uses DNS to resolve the domain name.

**Step 4: Default Gateway**

If the destination is outside the local subnet, the laptop sends the packet to the router.

**Step 5: Internet Communication**

The router forwards the traffic toward the internet. It may use NAT to translate private IPv4 traffic to a public IPv4 address.

### Complete Diagram

```text
                 INTERNET
                     |
                     |
              +-------------+
              | ISP Network |
              +-------------+
                     |
                     |
              +-------------+
              |   Router    |
              | 192.168.1.1 |
              | DHCP / NAT  |
              +-------------+
                 /    |    \
                /     |     \
               /      |      \
          Laptop   Desktop   Mobile
          .1.10     .1.20    .1.30
```

This example shows how IP addressing, DHCP, DNS and the default gateway work together.

---

## 18. Important IP Addressing Commands

Let's use some basic networking commands to inspect IP configuration.

### Windows Commands

**1. ipconfig**

Displays IP configuration.

```powershell
ipconfig
```

**2. ipconfig /all**

Displays detailed network configuration.

```powershell
ipconfig /all
```

You can identify:

- IPv4 address.
- IPv6 address.
- Subnet mask.
- Default gateway.
- Physical address (MAC).
- DHCP status.
- DNS servers.

**3. ipconfig /release**

Releases the current DHCP-assigned IPv4 configuration for an interface.

```powershell
ipconfig /release
```

**4. ipconfig /renew**

Requests a new DHCP configuration.

```powershell
ipconfig /renew
```

**5. nslookup**

Checks DNS name resolution.

```powershell
nslookup google.com
```

**6. ping**

Tests IP connectivity.

```powershell
ping 8.8.8.8
```

### Linux Commands

**1. Display IP addresses**

```bash
ip addr
```

**2. Display routing information**

```bash
ip route
```

**3. Display DNS configuration**

```bash
resolvectl status
```

**4. Test connectivity**

```bash
ping 8.8.8.8
```

**5. Resolve a domain name**

```bash
nslookup google.com
```

---

## 19. Quick Revision – Lesson 4

| Concept | Remember |
|---|---|
| IP Address | Logical address used for IP communication |
| IPv4 | 32-bit address |
| IPv6 | 128-bit address |
| Public IP | Globally routable address |
| Private IP | Used inside private networks |
| Static IP | Manually configured or reserved address |
| Dynamic IP | Automatically assigned address |
| DHCP | Automatically provides IP configuration |
| DORA | Discover, Offer, Request, Acknowledge |
| DNS | Resolves domain names into IP addresses |
| Default Gateway | Next hop for traffic outside the local subnet |
| MAC Address | Link-layer address associated with a network interface |
| NAT | Translates IP addresses between network address spaces |

### Important Values to Remember

| Item | Value |
|---|---|
| IPv4 Length | 32 bits |
| IPv6 Length | 128 bits |
| MAC Address Length | Commonly 48 bits |
| DHCP Server Port | UDP 67 |
| DHCP Client Port | UDP 68 |
| DNS Port | TCP/UDP 53 |
| HTTP Port | TCP 80 |
| HTTPS Port | TCP 443 |

---

## 20. Practice Quiz – Lesson 4

### Question 1

What does IP stand for?

A. Internet Program  
B. Internet Protocol  
C. Internal Process  
D. Information Protocol  

### Question 2

What is the length of an IPv4 address?

A. 16 bits  
B. 32 bits  
C. 64 bits  
D. 128 bits  

### Question 3

Which IP version uses a 128-bit address?

A. IPv3  
B. IPv4  
C. IPv5  
D. IPv6  

### Question 4

Which of the following is a private IPv4 address?

A. 8.8.8.8  
B. 1.1.1.1  
C. 192.168.1.10  
D. 52.226.10.1  

### Question 5

Which protocol automatically assigns IP configuration to network devices?

A. DNS  
B. DHCP  
C. HTTP  
D. FTP  

### Question 6

What does DHCP stand for?

A. Dynamic Host Configuration Protocol  
B. Domain Host Control Protocol  
C. Dynamic Hardware Communication Protocol  
D. Data Host Configuration Process  

### Question 7

What is the correct order of the DHCP DORA process?

A. Discover, Request, Offer, Acknowledge  
B. Offer, Discover, Request, Acknowledge  
C. Discover, Offer, Request, Acknowledge  
D. Request, Discover, Offer, Acknowledge  

### Question 8

Which protocol translates domain names into IP addresses?

A. DHCP  
B. DNS  
C. FTP  
D. SMTP  

### Question 9

Which DNS record maps a domain name to an IPv4 address?

A. AAAA  
B. MX  
C. CNAME  
D. A  

### Question 10

Which DNS record maps a domain name to an IPv6 address?

A. A  
B. AAAA  
C. MX  
D. TXT  

### Question 11

What is the primary purpose of a default gateway?

A. Assign IP addresses  
B. Convert domain names into IP addresses  
C. Forward traffic to other networks  
D. Identify MAC addresses  

### Question 12

Which address is used at the Data Link Layer?

A. IP Address  
B. MAC Address  
C. Domain Name  
D. Port Number  

### Question 13

Which of the following is an example of a static IP use case?

A. A laptop connecting to a guest Wi-Fi network  
B. A mobile phone connecting to home Wi-Fi  
C. A server that needs a predictable IP address  
D. A visitor's temporary device  

### Question 14

Which command displays detailed IP configuration in Windows?

A. ping  
B. ipconfig /all  
C. tracert  
D. nslookup  

### Question 15

What is the main difference between IPv4 and IPv6?

A. IPv4 uses MAC addresses; IPv6 uses IP addresses.

B. IPv4 is 32 bits; IPv6 is 128 bits.

C. IPv4 uses hexadecimal; IPv6 uses decimal.

D. Both use the same address length.

---

## 21. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – Internet Protocol | IP stands for Internet Protocol. |
| 2 | B – 32 bits | IPv4 uses a 32-bit address. |
| 3 | D – IPv6 | IPv6 uses a 128-bit address. |
| 4 | C – 192.168.1.10 | The 192.168.0.0/16 range is reserved for private IPv4 networks. |
| 5 | B – DHCP | DHCP automatically provides IP configuration to devices. |
| 6 | A – Dynamic Host Configuration Protocol | DHCP provides automatic network configuration. |
| 7 | C – Discover, Offer, Request, Acknowledge | DORA is the four-step DHCP process. |
| 8 | B – DNS | DNS resolves domain names into IP addresses. |
| 9 | D – A | An A record maps a domain name to an IPv4 address. |
| 10 | B – AAAA | An AAAA record maps a domain name to an IPv6 address. |
| 11 | C – Forward traffic to other networks | The default gateway is the next hop for destinations outside the local subnet. |
| 12 | B – MAC Address | MAC addresses are used for local link communication at Layer 2. |
| 13 | C – A server that needs a predictable IP address | Servers commonly need a consistent IP address. |
| 14 | B – ipconfig /all | This command displays detailed Windows network configuration. |
| 15 | B – IPv4 is 32 bits; IPv6 is 128 bits | The address length is the fundamental difference. |

---

## 22. Practical Learning Activity

### Activity 1: Find Your Computer's IP Address

Open Command Prompt and execute:

```powershell
ipconfig /all
```

Identify the following:

- IPv4 Address.
- IPv6 Address, if available.
- Physical Address.
- Subnet Mask.
- Default Gateway.
- DHCP Enabled.
- DNS Servers.

### Activity 2: Check DHCP Configuration

Run:

```powershell
ipconfig /all
```

Look for:

```text
DHCP Enabled
DHCP Server
Lease Obtained
Lease Expires
```

Understand whether your computer is receiving its IP configuration dynamically.

### Activity 3: Test DNS Resolution

Execute:

```powershell
nslookup google.com
```

Observe:

- DNS server used.
- Domain name queried.
- IP address returned.

### Activity 4: Check Your Default Gateway

Execute:

```powershell
ipconfig
```

Identify the Default Gateway.

Then test connectivity:

```powershell
ping <your-default-gateway>
```

Replace the placeholder with the actual gateway IP address.

### Activity 5: Understand Static and Dynamic IP

Think about these questions:

1. Why would a server need a predictable IP address?
2. Why is DHCP useful for laptops and mobile phones?
3. What happens if two devices are configured with the same IPv4 address on the same network?
4. Why do we need a default gateway?
5. Can a computer have both IPv4 and IPv6 addresses?

---

**End of Lesson 4 – IP Addressing Fundamentals**

**Next Lesson: Lesson 5 – IPv4 Address Classes**

Topics:
- What is Classful Addressing?
-

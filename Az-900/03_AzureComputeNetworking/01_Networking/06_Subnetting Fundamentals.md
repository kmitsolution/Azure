# Lesson 6: Subnetting Fundamentals

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand what a subnet is.
- Explain what subnetting means.
- Understand why subnetting is required.
- Identify the benefits of subnetting.
- Understand network addresses and host addresses.
- Understand broadcast addresses.
- Understand the purpose of a subnet mask.
- Differentiate between network and host portions of an IP address.
- Understand how a network can be divided into smaller subnets.
- Perform basic subnetting calculations.

---

## 2. What is a Subnet?

Subnet stands for Subnetwork.

A subnet is a logical subdivision of a larger IP network.

In simple words, instead of keeping all devices in one large network, we can divide the network into smaller logical networks.

Each subnet has its own network address and address range.

### Example: An Office Network

Imagine an organization has 100 computers.

Initially, all 100 computers are connected to one network.

```text
                 Office Network
                 192.168.1.0

             +------------------+
             |                  |
             |     Network      |
             |                  |
             +------------------+
                /   /   |   \
               /   /    |    \
             PC1  PC2  PC3 ... PC100
```

Now imagine the organization wants to divide these computers into three departments:

- HR Department – 20 computers.
- Finance Department – 30 computers.
- IT Department – 50 computers.

Instead of keeping all computers in one network, we can create separate subnets.

```text
                 Office Network
                 192.168.1.0
                       |
          +------------+------------+
          |            |            |
          |            |            |
       HR Subnet   Finance Subnet  IT Subnet
          |            |            |
        PC1-PC20    PC1-PC30      PC1-PC50
```

Now each department has its own logical network.

This division is called subnetting.

---

## 3. What is Subnetting?

Subnetting is the process of dividing a larger IP network into multiple smaller logical networks called subnets.

It allows network administrators to organize devices into separate networks.

### Simple Example

Suppose we have the following network:

```text
192.168.1.0/24
```

This network contains 256 total IPv4 addresses.

Under traditional subnet rules, 254 addresses are usable for hosts.

We can divide this network into smaller networks.

For example:

```text
Original Network:

192.168.1.0/24

          |
          |
       Subnetting
          |
    +-----+-----+
    |     |     |
    |     |     |
Subnet  Subnet  Subnet
  1       2       3
```

Each subnet has its own network address and address range.

We will calculate these ranges step by step in this lesson.

---

## 4. Why Do We Need Subnetting?

Subnetting is required for several reasons.

### 4.1 Network Organization

Subnetting allows an organization to divide its network based on departments or functions.

**Example:**

An organization has:

- HR Department.
- Finance Department.
- IT Department.
- Sales Department.

Each department can have its own subnet.

This makes network administration easier.

### 4.2 Reducing Broadcast Traffic

In a traditional Ethernet LAN, broadcast traffic is distributed within the broadcast domain.

When all computers are connected to one large Layer 2 network, broadcast traffic can reach many devices.

Subnetting, when implemented with appropriate Layer 3 routing boundaries, separates broadcast domains.

**Example:**

Suppose an organization has 200 computers.

If all computers are in one broadcast domain, broadcast traffic can reach all 200 computers.

If the network is divided into four separate subnets and broadcast domains, a local broadcast is generally limited to its own subnet.

### 4.3 Better Network Performance

Subnetting can help reduce unnecessary broadcast traffic and organize network communication.

This can improve network efficiency, particularly in larger networks.

### 4.4 Better Security and Isolation

Different departments can be placed in separate subnets.

Network administrators can then apply access-control rules between those subnets.

**Example:**

- HR systems should be accessible only to authorized users.
- Finance systems should be restricted to finance employees.
- IT administrators may need access to multiple networks.

Separate subnets make it easier to implement network access controls.

**Important:** Subnetting alone does not provide security. Firewalls, access-control rules and other security mechanisms are required to control communication.

### 4.5 Efficient IP Address Management

Subnetting allows administrators to allocate address ranges according to network requirements.

For example:

- A department with 20 devices does not need a network designed for thousands of hosts.
- A department with 100 devices can be assigned a larger subnet.

This helps use IP address space more efficiently.

### 4.6 Easier Network Management

Subnetting makes it easier to:

- Identify devices by department.
- Troubleshoot network issues.
- Manage network traffic.
- Apply network policies.
- Organize large networks.

---

## 5. What is a Subnet Mask?

A subnet mask is a 32-bit value used with an IPv4 address to identify the network portion and host portion of the address.

It helps a device determine whether a destination IP address belongs to its local subnet or another network.

### Example

Consider the following configuration:

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

The subnet mask tells us:

- First 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

### Binary Representation

IP Address:

```text
192.168.1.10

11000000.10101000.00000001.00001010
```

Subnet Mask:

```text
255.255.255.0

11111111.11111111.11111111.00000000
```

Here:

- 1 represents the network portion.
- 0 represents the host portion.

### Common Subnet Masks

| Subnet Mask | CIDR Notation | Network Bits | Host Bits |
|---|---|---:|---:|
| 255.0.0.0 | /8 | 8 | 24 |
| 255.255.0.0 | /16 | 16 | 16 |
| 255.255.255.0 | /24 | 24 | 8 |

We are using these examples to understand subnet masks. Detailed CIDR calculations will be covered in Lesson 7.

---

## 6. Network Portion vs Host Portion

Every IPv4 address has two logical parts:

1. Network Portion.
2. Host Portion.

### Network Portion

The network portion identifies the IP network to which an address belongs.

### Host Portion

The host portion identifies an individual interface within that network.

### Example

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

The first three octets represent the network portion.

The final octet represents the host portion.

```text
192       . 168       . 1         . 10
Network   . Network   . Network   . Host
```

### Another Example

```text
IP Address  : 172.16.10.20
Subnet Mask : 255.255.0.0
```

Here:

```text
172       . 16        . 10        . 20
Network   . Network   . Host      . Host
```

The first two octets represent the network portion.

The last two octets represent the host portion.

**Remember:** The subnet mask determines how many bits belong to the network portion and how many belong to the host portion.

---

## 7. What is a Network Address?

A network address identifies a particular IP network or subnet.

It is the first address in a conventional IPv4 subnet.

In a traditional subnet, all host bits are set to zero to calculate the network address.

### Example

Consider:

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

The network address is:

```text
192.168.1.0
```

Why?

Because the first 24 bits represent the network portion, and the final 8 host bits are set to zero.

### Another Example

```text
IP Address  : 192.168.10.50
Subnet Mask : 255.255.255.0
```

Network Address:

```text
192.168.10.0
```

**Important:** The network address identifies the subnet. It is not normally assigned to an individual host.

---

## 8. What is a Host Address?

A host address is an IP address assigned to an individual network interface within a subnet.

It identifies a particular device or interface for IP communication.

### Example

Consider the following subnet:

```text
Network Address: 192.168.1.0
Subnet Mask    : 255.255.255.0
```

Some possible host addresses are:

```text
192.168.1.1
192.168.1.2
192.168.1.3
192.168.1.10
192.168.1.100
192.168.1.254
```

These addresses can be assigned to devices, provided they are available and not reserved for another purpose.

### Example Network

```text
           Network: 192.168.1.0/24

       +---------------------------+
       |                           |
       |       Local Network       |
       |                           |
       +---------------------------+
           |       |       |
           |       |       |
         PC1      PC2    Laptop
       .1.10     .1.20    .1.30
```

The devices use different host addresses within the same subnet.

---

## 9. What is a Broadcast Address?

A broadcast address is a special IPv4 address used to send a packet to all hosts within a particular subnet.

In a conventional IPv4 subnet, the broadcast address is calculated by setting all host bits to 1.

### Example

Consider:

```text
Network Address: 192.168.1.0
Subnet Mask    : 255.255.255.0
```

The broadcast address is:

```text
192.168.1.255
```

Why?

Because the final 8 bits are host bits.

Setting all these bits to 1 gives:

```text
11111111 = 255
```

Therefore:

```text
Broadcast Address = 192.168.1.255
```

### What Happens When a Broadcast Is Sent?

Suppose a device sends a local broadcast packet.

The packet is delivered to the devices in the relevant broadcast domain.

A router normally does not forward ordinary IPv4 subnet-directed broadcasts between networks.

### Important Points

- Network Address: Identifies the subnet.
- Host Address: Identifies a device interface.
- Broadcast Address: Targets all hosts in the subnet.

---

## 10. Understanding Network Address, Host Range and Broadcast Address

Let's understand these three addresses together.

### Example

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

The resulting subnet is:

| Item | Address |
|---|---|
| Network Address | 192.168.1.0 |
| First Usable Host | 192.168.1.1 |
| Last Usable Host | 192.168.1.254 |
| Broadcast Address | 192.168.1.255 |

### Total Addresses

The subnet has 8 host bits.

The total number of addresses is:

```text
Total Addresses = 2^8

                = 256
```

### Usable Host Addresses

In this conventional /24 subnet:

```text
Usable Hosts = 2^8 - 2

             = 256 - 2

             = 254
```

Why subtract 2?

Because:

1. One address is reserved as the network address.
2. One address is reserved as the broadcast address.

**Important:** The traditional formula applies to ordinary IPv4 subnets. Special cases such as /31 and /32 have different usage rules.

---

## 11. How Does a Subnet Mask Identify a Network?

A computer uses the IP address and subnet mask together to identify the network portion.

A logical AND operation is used between the IP address and subnet mask.

Let's understand this with a simple example.

### Example

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

Binary representation:

IP Address:

```text
11000000.10101000.00000001.00001010
```

Subnet Mask:

```text
11111111.11111111.11111111.00000000
```

Performing a bitwise AND operation:

```text
11000000.10101000.00000001.00001010
11111111.11111111.11111111.00000000
-----------------------------------
11000000.10101000.00000001.00000000
```

Result:

```text
192.168.1.0
```

Therefore, the network address is:

```text
192.168.1.0
```

### AND Operation Rules

| Input 1 | Input 2 | Result |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This is how the network address can be calculated using the subnet mask.

---

## 12. How Can We Divide a Network into Smaller Subnets?

Let's understand a basic subnetting example.

Suppose an organization has this network:

```text
192.168.1.0/24
```

It wants to create two smaller networks.

We can borrow one bit from the host portion.

The original subnet mask is:

```text
255.255.255.0
```

After borrowing one host bit, the new subnet mask becomes:

```text
255.255.255.128
```

The network is now divided into two subnets.

### Subnet 1

| Item | Value |
|---|---|
| Network Address | 192.168.1.0 |
| First Host | 192.168.1.1 |
| Last Host | 192.168.1.126 |
| Broadcast Address | 192.168.1.127 |
| Total Addresses | 128 |
| Usable Hosts | 126 |

### Subnet 2

| Item | Value |
|---|---|
| Network Address | 192.168.1.128 |
| First Host | 192.168.1.129 |
| Last Host | 192.168.1.254 |
| Broadcast Address | 192.168.1.255 |
| Total Addresses | 128 |
| Usable Hosts | 126 |

### Visual Representation

```text
Original Network:

192.168.1.0/24

          |
          |
       Subnetting
          |
     +----+----+
     |         |
     |         |
 Subnet 1   Subnet 2

192.168.1.0  192.168.1.128
     /25          /25
```

Each subnet now has 126 traditionally usable host addresses.

**Note:** This is an introductory example of dividing a /24 network into two /25 networks. We will learn the general subnetting calculation method in Lesson 7.

---

## 13. Subnetting – Real-World Example

Imagine an organization has the following departments:

| Department | Required Devices |
|---|---:|
| HR | 20 |
| Finance | 30 |
| IT | 50 |

The organization wants to organize its network so that each department has a separate subnet.

### Without Subnetting

All computers are in one large network.

```text
             Office Network
              192.168.1.0
                    |
         +----------+----------+
         |          |          |
        HR       Finance       IT
       20 PCs     30 PCs      50 PCs
```

### With Subnetting

Each department has its own subnet.

```text
                 Office Network
                        |
              +---------+---------+
              |         |         |
              |         |         |
           HR Subnet Finance Subnet IT Subnet
              |         |         |
           20 PCs     30 PCs     50 PCs
```

### Benefits

- Easier network management.
- Better department-level organization.
- Reduced broadcast traffic between separate subnets.
- Easier application of security rules.
- Better control over communication.

**Remember:** Separate subnets require appropriate routing when devices in different subnets need to communicate.

---

## 14. Important Subnetting Terminology

| Term | Meaning |
|---|---|
| Subnet | A logical subdivision of an IP network |
| Subnetting | Dividing a larger network into smaller networks |
| Subnet Mask | Identifies the network and host portions of an IPv4 address |
| Network Address | Identifies a particular subnet |
| Host Address | Identifies an individual interface within a subnet |
| Broadcast Address | Sends traffic to all hosts in a subnet |
| Network Bits | Bits used to identify the network |
| Host Bits | Bits used to identify hosts within the network |
| Usable Hosts | Addresses available for ordinary host assignment |
| Default Gateway | Next-hop device used to reach other networks |

---

## 15. Quick Revision – Lesson 6

| Question | Answer |
|---|---|
| What is a subnet? | A logical subdivision of an IP network |
| What is subnetting? | Dividing a larger network into smaller subnets |
| Why do we need subnetting? | Organization, address management, traffic control and isolation |
| What is a subnet mask? | A value that identifies network and host portions |
| What is a network address? | Address that identifies a subnet |
| What is a host address? | Address assigned to a device interface |
| What is a broadcast address? | Address used to reach all hosts in a subnet |
| What is the network portion? | Bits identifying the network |
| What is the host portion? | Bits identifying an interface within the network |
| What is the purpose of bitwise AND? | To calculate the network address |
| What happens when a network is divided into subnets? | Each subnet gets its own network address and address range |

### Important Example to Remember

For:

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

Remember:

```text
Network Address   : 192.168.1.0
First Host        : 192.168.1.1
Last Host         : 192.168.1.254
Broadcast Address : 192.168.1.255
Total Addresses   : 256
Usable Hosts      : 254
```

---

## 16. Practice Quiz – Lesson 6

### Question 1

What is a subnet?

A. A physical network cable.

B. A logical subdivision of an IP network.

C. A type of network interface card.

D. A networking protocol.

### Question 2

What is subnetting?

A. Connecting computers using a switch.

B. Assigning MAC addresses.

C. Dividing a larger network into smaller networks.

D. Connecting to the internet.

### Question 3

Why is subnetting required?

A. To increase computer RAM.

B. To organize networks and manage IP addresses efficiently.

C. To replace MAC addresses.

D. To increase CPU speed.

### Question 4

What is the purpose of a subnet mask?

A. To identify the network and host portions of an IP address.

B. To identify the computer manufacturer.

C. To assign a MAC address.

D. To encrypt network traffic.

### Question 5

What is the network address of the following configuration?

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
```

A. 192.168.1.10

B. 192.168.1.1

C. 192.168.1.0

D. 192.168.1.255

### Question 6

What is the broadcast address of the following subnet?

```text
192.168.1.0/24
```

A. 192.168.1.0

B. 192.168.1.1

C. 192.168.1.254

D. 192.168.1.255

### Question 7

Which address is the network address in a conventional IPv4 subnet?

A. The address with all host bits set to zero.

B. The address with all host bits set to one.

C. The first usable host address.

D. The last usable host address.

### Question 8

Which address is the broadcast address in a conventional IPv4 subnet?

A. The address with all host bits set to zero.

B. The address with all host bits set to one.

C. The first usable host address.

D. The default gateway address.

### Question 9

How many total IPv4 addresses are available in a /24 subnet?

A. 64

B. 128

C. 256

D. 512

### Question 10

How many traditionally usable host addresses are available in a /24 subnet?

A. 128

B. 254

C. 256

D. 255

### Question 11

What is the subnet mask for a /24 network?

A. 255.0.0.0

B. 255.255.0.0

C. 255.255.255.0

D. 255.255.255.255

### Question 12

What happens when a network is divided into separate subnets?

A. All devices must use the same IP address.

B. Each subnet has its own network address.

C. MAC addresses are removed.

D. The network no longer requires routing.

### Question 13

Which operation is commonly used with an IP address and subnet mask to calculate the network address?

A. Addition

B. Subtraction

C. Bitwise AND

D. Multiplication

### Question 14

If a /24 network is divided into two equal /25 subnets, how many total addresses are available in each subnet?

A. 64

B. 128

C. 192

D. 256

### Question 15

Does subnetting alone guarantee network security?

A. Yes, always.

B. No, additional security controls are required.

C. Yes, because it encrypts all traffic.

D. No, because subnetting cannot separate networks.

---

## 17. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – A logical subdivision of an IP network | A subnet is a smaller logical network within a larger network. |
| 2 | C – Dividing a larger network into smaller networks | This is the definition of subnetting. |
| 3 | B – Organize networks and manage IP addresses efficiently | Subnetting helps organize devices and manage address space. |
| 4 | A – Identify network and host portions | A subnet mask identifies which bits belong to the network and host portions. |
| 5 | C – 192.168.1.0 | The first 24 bits identify the network. |
| 6 | D – 192.168.1.255 | The final address in this /24 subnet is its broadcast address. |
| 7 | A – All host bits set to zero | This identifies the subnet itself. |
| 8 | B – All host bits set to one | This is the directed broadcast address for the subnet. |
| 9 | C – 256 | A /24 has 8 host bits, so 2^8 = 256 total addresses. |
| 10 | B – 254 | Traditionally, 2 addresses are reserved for network and broadcast. |
| 11 | C – 255.255.255.0 | This is the dotted-decimal subnet mask for /24. |
| 12 | B – Each subnet has its own network address | Every subnet represents a separate IP network. |
| 13 | C – Bitwise AND | The AND operation between the IP address and subnet mask calculates the network address. |
| 14 | B – 128 | A /25 has 7 host bits, so 2^7 = 128 total addresses. |
| 15 | B – No, additional security controls are required | Subnetting provides logical separation, but access-control rules are needed for security. |

---

## 18. Practical Learning Activity

### Activity 1: Find Your Computer's Network Configuration

Open Command Prompt and execute:

```powershell
ipconfig /all
```

Identify:

- IPv4 Address.
- Subnet Mask.
- Default Gateway.
- DNS Server.

### Activity 2: Calculate the Network Address

Use the following configuration:

```text
IP Address  : 192.168.10.25
Subnet Mask : 255.255.255.0
```

Find:

1. Network Address.
2. First Usable Host.
3. Last Usable Host.
4. Broadcast Address.
5. Total Addresses.
6. Usable Host Addresses.

### Activity 3: Identify the Subnet

Given:

```text
IP Address  : 172.16.10.20
Subnet Mask : 255.255.0.0
```

Find:

1. Network Portion.
2. Host Portion.
3. Network Address.

### Activity 4: Divide a Network

You are given:

```text
192.168.1.0/24
```

Divide this network into two equal subnets.

Find:

1. New subnet mask.
2. First subnet network address.
3. First subnet broadcast address.
4. Second subnet network address.
5. Second subnet broadcast address.
6. Usable hosts in each subnet.

### Activity 5: Think About These Questions

1. Why does an organization divide its network into subnets?
2. What is the difference between a network address and a broadcast address?
3. Why can't we normally assign the network address to a computer?
4. What is the relationship between a subnet mask and the network portion?
5. How does subnetting help reduce broadcast traffic?

---

**End of Lesson 6 – Subnetting Fundamentals**

**Next Lesson: Lesson 7 – CIDR and Advanced Subnetting**

Topics:
- What is CIDR?
- Why was CIDR introduced?
- CIDR notation and prefix length.
- CIDR vs Classful Addressing.
- Understanding /8, /16, /24, /25, /26 and other prefixes.
- Calculating total IP addresses.
- Calculating usable host addresses.
- Finding network and broadcast addresses.
- Finding first and last usable IP addresses.
- Subnetting practice exercises.

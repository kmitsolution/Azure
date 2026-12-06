# Lesson 7: CIDR and Advanced Subnetting

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand what CIDR is.
- Explain why CIDR was introduced.
- Understand CIDR notation and prefix length.
- Differentiate between classful addressing and classless addressing.
- Convert CIDR prefixes into subnet masks.
- Calculate the total number of IP addresses in a subnet.
- Calculate usable host addresses.
- Calculate network addresses and broadcast addresses.
- Identify the first and last usable IP addresses.
- Divide a network into multiple subnets.
- Understand VLSM (Variable Length Subnet Masking).
- Solve practical subnetting problems.

---

## 2. What is CIDR?

CIDR stands for **Classless Inter-Domain Routing**.

CIDR is a method of allocating IP addresses and defining network prefixes without depending on the traditional Class A, Class B and Class C boundaries.

Before CIDR, IPv4 networks were traditionally allocated using fixed address classes.

For example:

| Class | Default Subnet Mask | Prefix |
|---|---|---|
| Class A | 255.0.0.0 | /8 |
| Class B | 255.255.0.0 | /16 |
| Class C | 255.255.255.0 | /24 |

This approach created inefficient IP address allocation.

CIDR introduced flexible network prefix lengths.

For example:

```text
192.168.1.0/24
192.168.1.0/25
192.168.1.0/26
192.168.1.0/27
```

These represent different network sizes.

### Why Was CIDR Introduced?

Consider an organization that needs approximately 500 IP addresses.

Under traditional classful addressing:

- A Class C network provides 254 traditionally usable host addresses.
- A Class B network provides 65,534 traditionally usable host addresses.

The organization would need a Class B network, resulting in many unused addresses.

CIDR allows networks to be allocated using more appropriate prefix lengths.

### Benefits of CIDR

1. Efficient use of IPv4 address space.
2. Flexible network sizes.
3. Reduced IP address wastage.
4. Supports route aggregation.
5. Removes dependency on traditional address classes.

**Remember:** CIDR uses flexible prefix lengths instead of fixed Class A, B and C network boundaries.

---

## 3. What is CIDR Notation?

CIDR notation represents an IP network using an IP address followed by a forward slash and a number.

Example:

```text
192.168.1.0/24
```

Here:

- `192.168.1.0` is the network address.
- `/24` is the prefix length.

The prefix length tells us how many bits are used for the network portion.

IPv4 contains 32 bits.

Therefore:

```text
Network Bits = 24
Host Bits    = 32 - 24

             = 8
```

So, in a `/24` network:

- 24 bits represent the network portion.
- 8 bits represent the host portion.

### Another Example

```text
192.168.1.0/26
```

Here:

```text
Network Bits = 26
Host Bits    = 32 - 26

             = 6
```

Therefore, six bits are available for host addressing.

### Important Rule

```text
IPv4 Address Length = 32 bits

Host Bits = 32 - Prefix Length
```

---

## 4. CIDR Prefix and Subnet Mask

A CIDR prefix can be converted into a dotted-decimal subnet mask.

Let's understand some common examples.

| CIDR Prefix | Subnet Mask | Network Bits | Host Bits |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 8 | 24 |
| /16 | 255.255.0.0 | 16 | 16 |
| /24 | 255.255.255.0 | 24 | 8 |
| /25 | 255.255.255.128 | 25 | 7 |
| /26 | 255.255.255.192 | 26 | 6 |
| /27 | 255.255.255.224 | 27 | 5 |
| /28 | 255.255.255.240 | 28 | 4 |
| /29 | 255.255.255.248 | 29 | 3 |
| /30 | 255.255.255.252 | 30 | 2 |

### How Do We Calculate a Subnet Mask?

Let's take:

```text
192.168.1.0/26
```

The prefix is `/26`.

This means:

- First 26 bits are 1.
- Remaining 6 bits are 0.

Binary subnet mask:

```text
11111111.11111111.11111111.11000000
```

Convert each octet into decimal:

```text
11111111 = 255
11111111 = 255
11111111 = 255
11000000 = 192
```

Therefore:

```text
Subnet Mask = 255.255.255.192
```

### Binary to Decimal – Important Values

| Binary | Decimal |
|---|---:|
| 10000000 | 128 |
| 11000000 | 192 |
| 11100000 | 224 |
| 11110000 | 240 |
| 11111000 | 248 |
| 11111100 | 252 |
| 11111110 | 254 |
| 11111111 | 255 |

These values are particularly useful when calculating subnet masks.

---

## 5. CIDR vs Classful Addressing

| Feature | Classful Addressing | CIDR |
|---|---|---|
| Address Allocation | Fixed classes | Flexible prefixes |
| Network Sizes | Predefined | Variable |
| Dependency on Classes | Yes | No |
| Address Utilization | Can be inefficient | More efficient |
| Example | Class C: /24 | /25, /26, /27, /28 etc. |
| Flexibility | Limited | High |

### Example

In traditional Class C addressing:

```text
192.168.1.0/24
```

The default network contains 256 total addresses.

With CIDR, the same address space can be divided into smaller networks:

```text
192.168.1.0/25
192.168.1.128/25
```

Each subnet contains 128 total addresses.

This is one of the advantages of CIDR.

---

## 6. How to Calculate Total IP Addresses

This is one of the most important subnetting calculations.

### Formula

```text
Total IP Addresses = 2^Host Bits
```

Where:

```text
Host Bits = 32 - Prefix Length
```

### Example 1: /24

```text
Network = 192.168.1.0/24

Host Bits = 32 - 24

          = 8
```

Total addresses:

```text
2^8 = 256
```

### Example 2: /25

```text
Network = 192.168.1.0/25

Host Bits = 32 - 25

          = 7
```

Total addresses:

```text
2^7 = 128
```

### Example 3: /26

```text
Network = 192.168.1.0/26

Host Bits = 32 - 26

          = 6
```

Total addresses:

```text
2^6 = 64
```

### Example 4: /27

```text
Network = 192.168.1.0/27

Host Bits = 32 - 27

          = 5
```

Total addresses:

```text
2^5 = 32
```

### Quick Reference Table

| Prefix | Host Bits | Total Addresses | Traditionally Usable Hosts |
|---|---:|---:|---:|
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |
| /29 | 3 | 8 | 6 |
| /30 | 2 | 4 | 2 |

**Remember:**

```text
Total Addresses = 2^Host Bits

Usable Hosts = Total Addresses - 2
```

The traditional usable-host formula excludes the network and broadcast addresses. Special cases such as `/31` and `/32` are discussed later.

---

## 7. How to Calculate the Subnet Mask Using CIDR

Let's calculate the subnet mask for:

```text
192.168.1.0/27
```

### Step 1: Identify the Prefix

```text
Prefix = /27
```

This means 27 bits are set to 1.

### Step 2: Write the Binary Subnet Mask

```text
11111111.11111111.11111111.11100000
```

### Step 3: Convert Binary to Decimal

```text
11111111 = 255
11111111 = 255
11111111 = 255
11100000 = 224
```

### Final Answer

```text
Subnet Mask = 255.255.255.224
```

---

## 8. What is Block Size?

Block size tells us how many IP addresses belong to each subnet in the relevant subnetting octet.

It helps us identify where one subnet ends and the next subnet begins.

### Formula

```text
Block Size = 256 - Subnet Mask Value
```

This formula is applied to the octet where the subnet mask is neither 255 nor 0.

### Example 1: /25

Subnet mask:

```text
255.255.255.128
```

Block size:

```text
256 - 128 = 128
```

Therefore, the block size is 128.

The subnet ranges are:

```text
Subnet 1: 0 – 127
Subnet 2: 128 – 255
```

### Example 2: /26

Subnet mask:

```text
255.255.255.192
```

Block size:

```text
256 - 192 = 64
```

Subnet ranges:

```text
Subnet 1: 0 – 63
Subnet 2: 64 – 127
Subnet 3: 128 – 191
Subnet 4: 192 – 255
```

### Example 3: /27

Subnet mask:

```text
255.255.255.224
```

Block size:

```text
256 - 224 = 32
```

Subnet ranges:

```text
Subnet 1: 0 – 31
Subnet 2: 32 – 63
Subnet 3: 64 – 95
Subnet 4: 96 – 127
Subnet 5: 128 – 159
Subnet 6: 160 – 191
Subnet 7: 192 – 223
Subnet 8: 224 – 255
```

### Important Block Size Table

| Prefix | Subnet Mask | Block Size |
|---|---|---:|
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |

**Note:** For `/24`, the subnetting octet is not a partial octet. The table shows 256 addresses in the final octet. The block-size calculation is most useful where the subnet mask has a partial octet.

---

## 9. How to Calculate Network Address, Broadcast Address and Host Range

Now let's solve a complete subnetting problem.

### Question

Given:

```text
IP Address: 192.168.1.70/26
```

Find:

1. Subnet Mask.
2. Network Address.
3. First Usable Host.
4. Last Usable Host.
5. Broadcast Address.
6. Total Addresses.
7. Usable Host Addresses.

### Step 1: Find the Subnet Mask

Prefix:

```text
/26
```

Subnet mask:

```text
255.255.255.192
```

### Step 2: Calculate the Block Size

```text
Block Size = 256 - 192

           = 64
```

### Step 3: Identify the Subnet Ranges

The possible ranges in the final octet are:

```text
0 – 63
64 – 127
128 – 191
192 – 255
```

The given IP address is:

```text
192.168.1.70
```

70 belongs to the range 64–127.

Therefore, the subnet range is:

```text
192.168.1.64 – 192.168.1.127
```

### Step 4: Find the Network Address

The first address in the subnet is the network address.

```text
Network Address = 192.168.1.64
```

### Step 5: Find the Broadcast Address

The last address in the subnet is the broadcast address.

```text
Broadcast Address = 192.168.1.127
```

### Step 6: Find the Usable Host Range

First usable host:

```text
192.168.1.65
```

Last usable host:

```text
192.168.1.126
```

### Step 7: Calculate Total and Usable Addresses

Host bits:

```text
32 - 26 = 6
```

Total addresses:

```text
2^6 = 64
```

Usable hosts:

```text
64 - 2 = 62
```

### Final Answer

| Item | Result |
|---|---|
| Given IP | 192.168.1.70/26 |
| Subnet Mask | 255.255.255.192 |
| Network Address | 192.168.1.64 |
| First Usable Host | 192.168.1.65 |
| Last Usable Host | 192.168.1.126 |
| Broadcast Address | 192.168.1.127 |
| Total Addresses | 64 |
| Usable Hosts | 62 |

---

## 10. Practical Subnetting Example – /24 Divided into /26

Suppose an organization has the following network:

```text
192.168.1.0/24
```

The organization wants to create four equal subnets.

### Step 1: Understand the Original Network

Original prefix:

```text
/24
```

Original host bits:

```text
32 - 24 = 8
```

Total addresses:

```text
2^8 = 256
```

### Step 2: Calculate the New Prefix

To create four equal subnets, we need two additional network bits.

Why?

```text
2^2 = 4 subnets
```

New prefix:

```text
24 + 2 = /26
```

### Step 3: Find the New Subnet Mask

```text
/26 = 255.255.255.192
```

### Step 4: Calculate Block Size

```text
256 - 192 = 64
```

### Step 5: Identify the Four Subnets

| Subnet | Network Address | First Host | Last Host | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.1.0 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

Each subnet contains:

```text
Total Addresses = 64

Usable Hosts = 64 - 2

             = 62
```

### Visual Representation

```text
Original Network: 192.168.1.0/24

                 |
                 |
             Subnetting
                 |
       +---------+---------+
       |         |         |
       |         |         |
     /26       /26       /26       /26
       |         |         |         |
       v         v         v         v
      0-63     64-127   128-191   192-255
```

---

## 11. How Many Subnets Can We Create?

This is another important calculation.

### Formula

```text
Number of Subnets = 2^Borrowed Bits
```

Borrowed bits are the number of bits taken from the original host portion to create additional network bits.

### Example

Original network:

```text
192.168.1.0/24
```

We want to create eight equal subnets.

### Step 1: Calculate Borrowed Bits

We need a number of bits such that:

```text
2^n = 8
```

Therefore:

```text
n = 3
```

We need to borrow three bits.

### Step 2: Calculate the New Prefix

```text
Original Prefix = /24

Borrowed Bits = 3

New Prefix = 24 + 3

           = /27
```

### Step 3: Calculate Addresses per Subnet

Host bits:

```text
32 - 27 = 5
```

Total addresses:

```text
2^5 = 32
```

Usable hosts:

```text
32 - 2 = 30
```

### Final Result

| Property | Value |
|---|---:|
| Original Network | 192.168.1.0/24 |
| Required Subnets | 8 |
| Borrowed Bits | 3 |
| New Prefix | /27 |
| Subnet Mask | 255.255.255.224 |
| Total Addresses per Subnet | 32 |
| Usable Hosts per Subnet | 30 |

---

## 12. VLSM – Variable Length Subnet Masking

### What is VLSM?

VLSM stands for Variable Length Subnet Masking.

VLSM allows different subnets within a larger network to use different subnet masks.

In simple words, we do not need to create equal-sized subnets for every department.

We can allocate subnet sizes based on the actual number of hosts required.

### Why Do We Need VLSM?

Consider an organization with these departments:

| Department | Required Hosts |
|---|---:|
| IT | 100 |
| Finance | 50 |
| HR | 20 |
| Management | 10 |

If we allocate the same large subnet to every department, many IP addresses may be wasted.

VLSM allows us to allocate different subnet sizes.

### VLSM Example

Given network:

```text
192.168.10.0/24
```

Required subnets:

- IT: 100 hosts.
- Finance: 50 hosts.
- HR: 20 hosts.
- Management: 10 hosts.

We allocate the largest subnet first.

### Step 1: IT Department – 100 Hosts

We need at least 100 usable host addresses.

A `/25` subnet provides:

```text
Total Addresses = 128

Usable Hosts = 128 - 2

             = 126
```

Allocate:

```text
192.168.10.0/25
```

Address range:

| Item | Address |
|---|---|
| Network | 192.168.10.0 |
| First Host | 192.168.10.1 |
| Last Host | 192.168.10.126 |
| Broadcast | 192.168.10.127 |

### Step 2: Finance Department – 50 Hosts

A `/26` subnet provides:

```text
Total Addresses = 64

Usable Hosts = 64 - 2

             = 62
```

Allocate the next available block:

```text
192.168.10.128/26
```

Address range:

| Item | Address |
|---|---|
| Network | 192.168.10.128 |
| First Host | 192.168.10.129 |
| Last Host | 192.168.10.190 |
| Broadcast | 192.168.10.191 |

### Step 3: HR Department – 20 Hosts

A `/27` subnet provides:

```text
Total Addresses = 32

Usable Hosts = 32 - 2

             = 30
```

Allocate:

```text
192.168.10.192/27
```

Address range:

| Item | Address |
|---|---|
| Network | 192.168.10.192 |
| First Host | 192.168.10.193 |
| Last Host | 192.168.10.222 |
| Broadcast | 192.168.10.223 |

### Step 4: Management Department – 10 Hosts

A `/28` subnet provides:

```text
Total Addresses = 16

Usable Hosts = 16 - 2

             = 14
```

Allocate:

```text
192.168.10.224/28
```

Address range:

| Item | Address |
|---|---|
| Network | 192.168.10.224 |
| First Host | 192.168.10.225 |
| Last Host | 192.168.10.238 |
| Broadcast | 192.168.10.239 |

### Final VLSM Allocation Table

| Department | Required Hosts | Network | Prefix | Usable Hosts |
|---|---:|---|---|---:|
| IT | 100 | 192.168.10.0 | /25 | 126 |
| Finance | 50 | 192.168.10.128 | /26 | 62 |
| HR | 20 | 192.168.10.192 | /27 | 30 |
| Management | 10 | 192.168.10.224 | /28 | 14 |

The remaining address space begins at:

```text
192.168.10.240
```

It can be used for additional subnets if required.

### VLSM Benefits

- Efficient IP address utilization.
- Different subnet sizes.
- Less address wastage.
- Flexible network design.
- Suitable for networks with departments of different sizes.

**Remember:** VLSM allows different subnet masks within the same larger address allocation.

---

## 13. Special Cases – /31 and /32

The traditional usable-host formula is:

```text
Usable Hosts = 2^Host Bits - 2
```

However, there are two important special cases.

### /31 Prefix

A `/31` subnet contains two IPv4 addresses.

It is commonly used for point-to-point links between two routers.

Under RFC 3021, both addresses can be used as endpoint addresses on an appropriate point-to-point link.

Example:

```text
192.168.1.0/31
```

The two addresses are:

```text
192.168.1.0
192.168.1.1
```

Both can be assigned to the two ends of the point-to-point link.

### /32 Prefix

A `/32` prefix contains exactly one IPv4 address.

It represents a single host route.

Example:

```text
192.168.1.10/32
```

This identifies one specific IPv4 address.

### Important Points

| Prefix | Total Addresses | Typical Use |
|---|---:|---|
| /30 | 4 | Traditional point-to-point subnet |
| /31 | 2 | Point-to-point link using both addresses |
| /32 | 1 | Single host route |

---

## 14. Subnetting Shortcuts

Let's summarize some useful formulas.

### Formula 1: Host Bits

```text
Host Bits = 32 - Prefix Length
```

### Formula 2: Total Addresses

```text
Total Addresses = 2^Host Bits
```

### Formula 3: Traditionally Usable Hosts

```text
Usable Hosts = Total Addresses - 2
```

For ordinary IPv4 subnets, excluding `/31` and `/32` special cases.

### Formula 4: Number of Subnets

```text
Number of Subnets = 2^Borrowed Bits
```

### Formula 5: Block Size

```text
Block Size = 256 - Subnet Mask Value
```

Use this in the octet where the mask is partially subnetted.

### Formula 6: New Prefix

```text
New Prefix = Original Prefix + Borrowed Bits
```

---

## 15. Quick Revision – Lesson 7

| Concept | Remember |
|---|---|
| CIDR | Classless Inter-Domain Routing |
| CIDR Notation | IP address followed by /prefix |
| IPv4 Length | 32 bits |
| Prefix Length | Number of network bits |
| Host Bits | 32 - Prefix Length |
| Total Addresses | 2^Host Bits |
| Usable Hosts | Total addresses - 2 for ordinary subnets |
| Block Size | 256 - subnet mask value in the relevant octet |
| Number of Subnets | 2^borrowed bits |
| VLSM | Different subnet sizes within a larger network |
| /31 | Commonly used for point-to-point links |
| /32 | Single host route |

### Common CIDR Prefixes

| CIDR | Subnet Mask | Total Addresses | Usable Hosts |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 on a supported point-to-point link |
| /32 | 255.255.255.255 | 1 | 1 host route |

---

## 16. Practice Quiz – Lesson 7

### Question 1

What does CIDR stand for?

A. Class Internet Domain Routing  
B. Classless Inter-Domain Routing  
C. Common Internet Data Routing  
D. Classless Internal Domain Routing  

### Question 2

What does `/24` represent in CIDR notation?

A. 24 host bits  
B. 24 network bits  
C. 24 total IP addresses  
D. 24 subnets  

### Question 3

What is the subnet mask for `/26`?

A. 255.255.255.0  
B. 255.255.255.128  
C. 255.255.255.192  
D. 255.255.255.224  

### Question 4

How many total IPv4 addresses are available in a `/27` subnet?

A. 16  
B. 32  
C. 64  
D. 128  

### Question 5

How many traditionally usable host addresses are available in a `/26` subnet?

A. 30  
B. 62  
C. 64  
D. 126  

### Question 6

What is the block size for a `/27` subnet?

A. 16  
B. 32  
C. 64  
D. 128  

### Question 7

What is the network address of `192.168.1.70/26`?

A. 192.168.1.0  
B. 192.168.1.64  
C. 192.168.1.70  
D. 192.168.1.128  

### Question 8

What is the broadcast address of `192.168.1.70/26`?

A. 192.168.1.63  
B. 192.168.1.64  
C. 192.168.1.126  
D. 192.168.1.127  

### Question 9

What is the first usable host address of `192.168.1.70/26`?

A. 192.168.1.64  
B. 192.168.1.65  
C. 192.168.1.70  
D. 192.168.1.127  

### Question 10

How many equal subnets can be created by borrowing three bits?

A. 2  
B. 4  
C. 8  
D. 16  

### Question 11

A `/24` network is divided into four equal subnets. What is the new prefix?

A. /25  
B. /26  
C. /27  
D. /28  

### Question 12

What is VLSM?

A. Variable Length Subnet Masking  
B. Virtual Local Subnet Management  
C. Variable Logical System Mapping  
D. Virtual Length System Masking  

### Question 13

An organization requires 50 usable host addresses. Which subnet is the smallest suitable choice from the options below?

A. /25  
B. /26  
C. /27  
D. /28  

### Question 14

How many usable host addresses are traditionally available in a `/28` subnet?

A. 6  
B. 14  
C. 16  
D. 30  

### Question 15

Which prefix is commonly used for a point-to-point IPv4 link where both addresses are usable?

A. /24  
B. /26  
C. /30  
D. /31  

### Question 16

What does a `/32` IPv4 prefix represent?

A. A network with 32 hosts  
B. A single IPv4 host route  
C. A network with 32 subnets  
D. A Class A network  

### Question 17

Which formula calculates the total number of IPv4 addresses in an ordinary subnet?

A. 2 × Host Bits  
B. 2^Host Bits  
C. 32 - Host Bits  
D. 256 - Prefix Length  

### Question 18

What is the subnet mask for `/28`?

A. 255.255.255.192  
B. 255.255.255.224  
C. 255.255.255.240  
D. 255.255.255.248  

### Question 19

What is the new prefix if three bits are borrowed from a `/24` network?

A. /25  
B. /26  
C. /27  
D. /28  

### Question 20

What is the main advantage of VLSM?

A. It forces every subnet to have the same size.

B. It allows different subnet sizes according to host requirements.

C. It eliminates the need for IP addresses.

D. It replaces IPv4 with IPv6.

---

## 17. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – Classless Inter-Domain Routing | CIDR supports flexible network prefix lengths. |
| 2 | B – 24 network bits | `/24` means that 24 bits identify the network prefix. |
| 3 | C – 255.255.255.192 | A `/26` mask has 26 network bits. |
| 4 | B – 32 | A `/27` has 5 host bits, so 2^5 = 32 addresses. |
| 5 | B – 62 | A `/26` has 64 total addresses and 62 traditionally usable host addresses. |
| 6 | B – 32 | The block size is 256 - 224 = 32. |
| 7 | B – 192.168.1.64 | The address 70 belongs to the 64–127 subnet range. |
| 8 | D – 192.168.1.127 | This is the final address in the 64–127 subnet range. |
| 9 | B – 192.168.1.65 | The first usable host is one address after the network address. |
| 10 | C – 8 | Three borrowed bits provide 2^3 = 8 subnets. |
| 11 | B – /26 | Four subnets require two borrowed bits, so 24 + 2 = /26. |
| 12 | A – Variable Length Subnet Masking | VLSM allows different subnet sizes. |
| 13 | B – /26 | A `/26` provides 62 traditionally usable host addresses. |
| 14 | B – 14 | A `/28` has 16 total addresses and 14 traditionally usable hosts. |
| 15 | D – /31 | RFC 3021 permits both addresses of a `/31` to be used on a point-to-point link. |
| 16 | B – A single IPv4 host route | `/32` identifies one specific IPv4 address. |
| 17 | B – 2^Host Bits | Each host bit can have two possible values. |
| 18 | C – 255.255.255.240 | A `/28` subnet mask has 28 network bits. |
| 19 | C – /27 | The new prefix is 24 + 3 = /27. |
| 20 | B – Different subnet sizes | VLSM allocates address space based on actual host requirements. |

---

## 18. Practical Learning Activities

### Activity 1: Calculate the Subnet Mask

Find the dotted-decimal subnet mask for:

```text
/25
/26
/27
/28
/29
```

### Activity 2: Calculate the Total and Usable Addresses

Complete the following table:

| CIDR | Host Bits | Total Addresses | Usable Hosts |
|---|---:|---:|---:|
| /25 | ? | ? | ? |
| /26 | ? | ? | ? |
| /27 | ? | ? | ? |
| /28 | ? | ? | ? |
| /29 | ? | ? | ? |

### Activity 3: Solve a Subnetting Problem

Given:

```text
IP Address: 192.168.10.150/27
```

Find:

1. Subnet Mask.
2. Block Size.
3. Network Address.
4. First Usable Host.
5. Last Usable Host.
6. Broadcast Address.
7. Total Addresses.
8. Usable Host Addresses.

### Activity 4: Divide a Network into Four Subnets

Given:

```text
192.168.20.0/24
```

Divide it into four equal subnets.

Find:

1. New CIDR prefix.
2. New subnet mask.
3. Network address of each subnet.
4. First and last usable host of each subnet.
5. Broadcast address of each subnet.
6. Total and usable addresses per subnet.

### Activity 5: VLSM Design

An organization has the following requirements:

| Department | Required Hosts |
|---|---:|
| Development | 100 |
| Testing | 50 |
| Administration | 25 |
| Management | 10 |

Available network:

```text
192.168.30.0/24
```

Design a VLSM allocation.

For each department, identify:

- Network address.
- CIDR prefix.
- Subnet mask.
- First usable host.
- Last usable host.
- Broadcast address.

Remember to allocate the largest subnet first.

---

## 19. Important Interview and Exam Questions

1. What is CIDR and why was it introduced?
2. What is the difference between classful and classless addressing?
3. What does `/24` mean?
4. How do you calculate the subnet mask from a CIDR prefix?
5. How do you calculate the total number of IP addresses?
6. What is the difference between total addresses and usable host addresses?
7. What is block size?
8. How do you calculate a network address?
9. How do you calculate a broadcast address?
10. What is VLSM?
11. What is the difference between FLSM and VLSM?
12. Why is `/31` used for point-to-point links?
13. What does `/32` represent?
14. How can you divide a `/24` network into four equal subnets?
15. Why should the largest subnet be allocated first in VLSM?

---

**End of Lesson 7 – CIDR and Advanced Subnetting**

**Next Lesson: Lesson 8 – Network Communication and Routing Fundamentals**

Topics:
- What happens when two devices communicate on the same network?
- What happens when devices communicate across different networks?
- How does a router forward packets?
- Default gateway in practical communication.
- Routing table fundamentals.
- Static routing vs dynamic routing.
- Unicast, Broadcast and Multicast.
- Basic network troubleshooting using ping and tracert.

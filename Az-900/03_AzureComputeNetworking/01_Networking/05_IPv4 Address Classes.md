# Lesson 5: IPv4 Address Classes

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand what classful addressing is.
- Understand the structure of an IPv4 address.
- Identify IPv4 Classes A, B, C, D and E.
- Understand the address range of each class.
- Identify the default subnet mask for Classes A, B and C.
- Understand network bits and host bits.
- Identify private IP address ranges.
- Understand the limitations of classful addressing.
- Understand why CIDR replaced traditional classful addressing.

---

## 2. What is Classful Addressing?

Classful addressing is a traditional method of dividing the IPv4 address space into different classes.

Under classful addressing, IPv4 addresses were divided into five classes:

1. Class A
2. Class B
3. Class C
4. Class D
5. Class E

Each class had a predefined address range and, for Classes A, B and C, a default subnet mask.

The classes were designed to support networks of different sizes.

### Why Were IP Address Classes Introduced?

Imagine three organizations:

- Organization A has 50,000 computers.
- Organization B has 5,000 computers.
- Organization C has 100 computers.

These organizations have different network requirements.

Classful addressing provided predefined address sizes for different types of networks.

### Important Points

- IPv4 uses 32-bit addresses.
- Classful addressing divided IPv4 addresses into five classes.
- Classes A, B and C were used for traditional unicast network addressing.
- Class D was used for multicast.
- Class E was reserved for experimental purposes.

**Note:** Classful addressing is historical. Modern IP networks use CIDR (Classless Inter-Domain Routing), which we will study in a separate lesson.

---

## 3. IPv4 Address Format – Quick Revision

Before understanding IP classes, let's revise the IPv4 address format.

IPv4 uses a 32-bit address.

It is represented as four decimal numbers separated by dots.

Example:

```text
192.168.1.10
```

Each section is called an octet.

Each octet contains 8 bits.

```text
192       . 168       . 1         . 10
11000000  . 10101000  . 00000001  . 00001010
```

| Property | Value |
|---|---|
| Total Address Length | 32 bits |
| Number of Octets | 4 |
| Bits per Octet | 8 |
| Decimal Range per Octet | 0–255 |
| Example | 192.168.1.10 |

### How Are IP Classes Identified?

The first octet of an IPv4 address is used to identify its traditional class.

For example:

```text
10.1.1.10
```

The first octet is 10.

Since 10 falls within the range 1–126, this address belongs to Class A.

Another example:

```text
172.16.1.10
```

The first octet is 172.

Since 172 falls within the range 128–191, this address belongs to Class B.

---

## 4. IPv4 Address Classes – Overview

IPv4 has five traditional address classes.

| Class | First Octet Range | Default Subnet Mask | CIDR | Purpose |
|---|---|---|---|---|
| A | 1–126 | 255.0.0.0 | /8 | Large networks |
| B | 128–191 | 255.255.0.0 | /16 | Medium-sized networks |
| C | 192–223 | 255.255.255.0 | /24 | Small networks |
| D | 224–239 | Not applicable | Not applicable | Multicast |
| E | 240–255 | Not applicable | Not applicable | Experimental / Reserved |

**Important:**

- 0 is reserved for special purposes.
- 127 is reserved for loopback.
- Class A's normal first-octet range is 1–126.

Let's understand each class.

---

## 5. Class A

### What is Class A?

Class A was designed for very large networks.

It provides a large number of host addresses within each network.

### Class A Address Range

| Property | Value |
|---|---|
| First Octet Range | 1–126 |
| Full Address Range | 1.0.0.0 – 126.255.255.255 |
| Default Subnet Mask | 255.0.0.0 |
| CIDR Notation | /8 |
| Network Bits | 8 |
| Host Bits | 24 |

### Example

```text
10.1.1.10
```

This is a Class A address.

Why?

Because its first octet is 10, which falls between 1 and 126.

### Understanding Class A Network Structure

A Class A address uses:

- First 8 bits for the network portion.
- Remaining 24 bits for the host portion.

```text
Class A

+--------+--------+--------+--------+
| Network|  Host  |  Host  |  Host  |
| 8 bits | 8 bits | 8 bits | 8 bits |
+--------+--------+--------+--------+
```

### Number of Networks and Hosts

Traditional Class A addressing provides:

- 7 variable network bits after the leading class bit.
- 24 host bits.

The traditional usable network count is 126.

The number of usable host addresses per Class A network is:

```text
2^24 - 2

= 16,777,216 - 2

= 16,777,214
```

The two excluded addresses are the network address and broadcast address under traditional subnet rules.

### Examples of Class A Addresses

```text
10.0.0.1
20.1.1.1
50.10.20.30
100.10.10.10
```

These are Class A addresses based on their first octet.

**Remember:**

Class A = First octet 1–126 = Default mask 255.0.0.0 = /8.

---

## 6. Class B

### What is Class B?

Class B was designed for medium-sized networks.

It supports more networks than Class A, but fewer hosts per network.

### Class B Address Range

| Property | Value |
|---|---|
|

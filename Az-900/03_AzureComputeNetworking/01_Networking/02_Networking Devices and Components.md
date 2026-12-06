# Lesson 2: Networking Devices and Components

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Identify common networking devices and components.
- Understand the purpose of a Network Interface Card (NIC).
- Explain what a MAC address is.
- Understand how a Hub works.
- Explain how a Switch forwards network traffic.
- Understand the role of a Router.
- Explain the purpose of a Modem.
- Understand Repeaters, Bridges and Firewalls.
- Differentiate between a Switch and a Router.
- Understand how these devices work together in a network.

---

## 2. Introduction to Networking Devices

A computer network is built using different hardware devices and components.

Each device has a specific responsibility, such as:

- Connecting computers to a network.
- Forwarding data between devices.
- Connecting different networks.
- Extending network signals.
- Protecting the network from unauthorized traffic.

Let's understand these devices one by one.

---

## 3. NIC – Network Interface Card

### What is a NIC?

NIC stands for Network Interface Card.

A NIC is a hardware component that allows a computer or another device to connect to a network.

Without a network interface, a computer cannot communicate over a conventional wired or wireless network.

A NIC can be:

1. Wired NIC – Uses an Ethernet cable.
2. Wireless NIC – Uses Wi-Fi to connect to a network.

### Example

Consider a laptop.

It may have two network interfaces:

- Ethernet NIC for wired connectivity.
- Wireless NIC for Wi-Fi connectivity.

```text
          Laptop
     +----------------+
     |                |
     |    Computer    |
     |                |
     |  Ethernet NIC  |------ Ethernet Cable
     |                |
     |   Wi-Fi NIC    |------ Wireless Network
     |                |
     +----------------+
```

### Responsibilities of NIC

- Provides network connectivity.
- Sends and receives network data.
- Provides a MAC address for the network interface.
- Converts data into signals suitable for transmission over the network medium.

### Types of NIC

**1. Wired NIC**

A wired NIC connects a computer using an Ethernet cable.

Example: A desktop computer connected to an office switch using an Ethernet cable.

**2. Wireless NIC**

A wireless NIC connects a computer to a network using radio signals.

Example: A laptop connecting to a home Wi-Fi network.

### Important Points

- NIC stands for Network Interface Card.
- It is a hardware component.
- A network interface has a MAC address.
- Wired and wireless network interfaces are common examples.
- NIC is commonly associated with the Physical and Data Link functions of networking.

---

## 4. MAC Address – Media Access Control Address

### What is a MAC Address?

A MAC address is a hardware address associated with a network interface.

It is used to identify a network interface during communication on a local network.

MAC stands for Media Access Control.

### Example

A MAC address is generally represented using six pairs of hexadecimal characters.

```text
00:1A:2B:3C:4D:5E
```

Another example:

```text
A4-B1-C1-22-33-44
```

### Characteristics of MAC Address

- Usually 48 bits long for Ethernet and Wi-Fi MAC addressing.
- Represented using hexadecimal values.
- Associated with a network interface.
- Used for communication within a local network.
- Normally assigned by the network interface manufacturer, although software can sometimes override it.

### Why Do We Need a MAC Address?

Imagine an office with five computers connected to the same switch.

When Computer A sends data to Computer C, the switch needs to identify the destination network interface.

The MAC address helps the switch forward the Ethernet frame to the correct destination port.

```text
Computer A                 Computer C
MAC: AA:AA                 MAC: CC:CC
     |                          |
     +----------- Switch -------+
                  |
           MAC Address Table
```

The switch maintains a MAC address table to identify which MAC addresses are reachable through its ports.

### MAC Address vs IP Address

| Feature | MAC Address | IP Address |
|---|---|---|
| Full Form | Media Access Control | Internet Protocol |
| Type | Link-layer address | Logical network address |
| Purpose | Identifies a network interface on a local link | Identifies an interface for IP communication |
| OSI Layer | Layer 2 | Layer 3 |
| Assignment | Usually assigned by manufacturer or configured in software | Configured manually or assigned dynamically |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |

**Remember:**

- MAC Address = Layer 2.
- IP Address = Layer 3.

We will explore IP addressing in Lesson 4.

---

## 5. Hub

### What is a Hub?

A hub is a basic networking device used to connect multiple computers within a network.

When a hub receives data through one port, it sends that data through all its other ports.

It does not check the destination MAC address.

### Example

Consider three computers connected to a hub.

```text
              +------+
              |      |
              | Hub  |
              |      |
              +------+
                / | \
               /  |  \
              /   |   \
            PC1  PC2  PC3
```

Suppose PC1 sends data to PC2.

What happens?

1. PC1 sends data to the hub.
2. The hub receives the data.
3. The hub forwards the data through all other connected ports.
4. PC2 receives the data.
5. PC3 also receives the data, even though it is not the intended destination.

### Characteristics of Hub

- Connects multiple computers.
- Sends incoming data to all other ports.
- Does not learn MAC addresses.
- Does not make forwarding decisions based on destination MAC addresses.
- Operates at Layer 1 (Physical Layer) of the OSI model.
- Usually creates a shared collision domain.

### Types of Hub

**1. Active Hub**

- Regenerates and retransmits incoming signals.
- Requires electrical power.

**2. Passive Hub**

- Simply connects devices.
- Does not regenerate signals.

### Limitations of Hub

- Sends data to all connected devices.
- Creates unnecessary network traffic.
- Does not intelligently forward data.
- Less efficient than a switch.

**Important:** Hubs are largely obsolete in modern Ethernet networks and have been replaced by switches.

---

## 6. Switch

### What is a Switch?

A switch is a networking device used to connect multiple devices within a Local Area Network (LAN).

Unlike a hub, a switch intelligently forwards Ethernet frames based on MAC addresses.

### Example

Consider an office with five computers connected to a switch.

```text
              +----------------+
              |                |
              |    Switch      |
              |                |
              +----------------+
                |   |   |   |
               PC1 PC2 PC3 PC4
```

Suppose PC1 wants to send data to PC3.

### How Does a Switch Work?

1. PC1 creates an Ethernet frame containing the destination MAC address of PC3.
2. The frame reaches the switch.
3. The switch reads the source MAC address and learns which port PC1 is connected to.
4. It checks the destination MAC address.
5. It looks up the destination in its MAC address table.
6. If the destination is known, it forwards the frame through the appropriate port.

```text
PC1 --------\
             \
              +-------------+
              |             |
              |   SWITCH    |------ PC3
              |             |
              +-------------+
                 |
                PC2
```

In this example, the switch forwards the frame to PC3 rather than sending it to every connected device.

If the destination MAC address is not yet known, the switch generally floods the frame through other ports in the same VLAN, except the port on which it arrived.

### MAC Address Table

A switch maintains a MAC address table.

Example:

| MAC Address | Switch Port |
|---|---|
| AA:AA:AA:AA:AA:AA | Port 1 |
| BB:BB:BB:BB:BB:BB | Port 2 |
| CC:CC:CC:CC:CC:CC | Port 3 |

The switch uses this table to decide where to forward Ethernet frames.

### Responsibilities of Switch

- Connects multiple devices within a LAN.
- Forwards Ethernet frames based on MAC addresses.
- Learns MAC addresses from incoming frames.
- Reduces unnecessary traffic compared with a hub.
- Supports communication between connected devices.

### Types of Switches

**1. Unmanaged Switch**

- Simple plug-and-play switch.
- Does not require complex configuration.
- Commonly used in small networks.

**2. Managed Switch**

- Can be configured and monitored.
- Supports features such as VLANs.
- Provides more control over network traffic.
- Commonly used in enterprise networks.

**Important Points**

- A traditional Layer 2 switch operates at Layer 2 of the OSI model.
- It uses MAC addresses.
- It connects devices within a LAN.
- A switch normally does not assign IP addresses.
- A Layer 3 switch can also perform routing between IP networks.

---

## 7. Router

### What is a Router?

A router is a networking device that connects different IP networks and forwards packets between them.

It uses destination IP addresses to determine where packets should go.

### Why Do We Need a Router?

Imagine an organization has two separate networks:

- Network A: 192.168.1.0/24
- Network B: 192.168.2.0/24

Devices in these networks need to communicate with each other.

A router can connect these different networks.

### Example

```text
       NETWORK A                   NETWORK B

    +------------+              +------------+
    |            |              |            |
    | PC1        |              | PC3        |
    |            |              |            |
    +------------+              +------------+
          |                           |
       +------+                    +------+
       |Switch|                    |Switch|
       +------+                    +------+
          |                           |
          +--------- Router ----------+
```

### How Does a Router Work?

Suppose a computer in Network A wants to communicate with a computer in Network B.

1. The source computer identifies that the destination is outside its local subnet.
2. It sends the packet to its default gateway.
3. The router receives the packet.
4. The router examines the destination IP address.
5. It checks its routing table.
6. It forwards the packet toward the appropriate destination network.

### Responsibilities of Router

- Connects different IP networks.
- Forwards packets based on destination IP addresses.
- Maintains a routing table.
- Determines the next hop for packets.
- Can connect a local network to the internet.

### Types of Routers

**1. Wired Router**

Connects devices using Ethernet cables.

**2. Wireless Router**

Provides wireless connectivity using Wi-Fi and may also provide wired Ethernet ports.

**3. Core Router**

Used in large networks to forward traffic between major network segments.

### Important Points

- A traditional router operates at Layer 3 of the OSI model.
- It uses IP addresses for routing.
- It connects different networks.
- It uses a routing table to make forwarding decisions.
- A router commonly acts as the default gateway in home and office networks.

---

## 8. Modem

### What is a Modem?

Modem stands for Modulator-Demodulator.

A modem enables communication over a service provider's communication network.

It converts signals into a form suitable for transmission over a communication medium and converts received signals back.

### Why Do We Need a Modem?

Internet service providers (ISPs) use different communication technologies to provide internet connectivity.

A modem or equivalent termination device helps connect the customer's network to the provider's network.

### Example

Consider a home internet connection.

```text
        ISP Network
             |
             |
          Modem
             |
             |
          Router
             |
        +----+----+
        |         |
      Laptop    Mobile
```

### Responsibilities of Modem

- Enables communication over the ISP connection.
- Converts signals according to the communication technology.
- Provides the connection between the customer network and the service provider network.

### Common Types

- DSL Modem.
- Cable Modem.
- Cellular Modem.

**Note:** Fiber internet commonly uses an ONT (Optical Network Terminal), which performs the equivalent network termination function for a fiber connection. An ONT is not technically the same as a traditional DSL or cable modem.

### Important Points

- Modem stands for Modulator-Demodulator.
- It is used for communication over an ISP connection.
- It is commonly used along with a router.
- A modem and a router perform different functions, although some home devices combine both.

---

## 9. Repeater

### What is a Repeater?

A repeater is a networking device that receives a signal, regenerates it and retransmits it to extend the communication distance.

As signals travel through a communication medium, they can become weaker.

A repeater helps extend the reach of the signal.

### Example

Imagine a large office where a network signal needs to travel a longer distance.

A repeater can help extend the signal.

```text
Computer -------- Repeater -------- Computer
          Weak signal       Regenerated signal
```

### Responsibilities of Repeater

- Receives incoming signals.
- Regenerates the signals.
- Retransmits the signals.
- Extends the communication distance.

### Types of Repeater

- Wired Ethernet repeater.
- Wireless repeater.

### Important Points

- A traditional repeater operates at Layer 1 of the OSI model.
- It regenerates signals.
- It does not make routing decisions.
- It does not use IP addresses to forward packets.

---

## 10. Bridge

### What is a Bridge?

A bridge is a networking device that connects two or more LAN segments.

It forwards Ethernet frames based on MAC addresses.

A bridge helps divide a LAN into smaller segments.

### Example

Consider two LAN segments.

```text
      LAN Segment 1             LAN Segment 2

       PC1   PC2                  PC3   PC4
         \   /                      \   /
        +------+                  +------+
        |Switch|                  |Switch|
        +------+                  +------+
             \                     /
              \                   /
               +-----------------+
               |      Bridge     |
               +-----------------+
```

### How Does a Bridge Work?

1. A bridge receives an Ethernet frame.
2. It examines the source MAC address.
3. It learns the MAC address and the segment from which it arrived.
4. It checks the destination MAC address.
5. It forwards or filters the frame based on the destination.

### Responsibilities of Bridge

- Connects LAN segments.
- Uses MAC addresses for forwarding.
- Filters unnecessary traffic between segments.
- Helps reduce collision domains.

### Important Points

- A traditional bridge operates at Layer 2 of the OSI model.
- It uses MAC addresses.
- It connects network segments.
- Modern switches perform the same basic bridging function and are commonly used instead of standalone bridges.

---

## 11. Firewall

### What is a Firewall?

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It helps protect a network from unauthorized access.

### Why Do We Need a Firewall?

Imagine an organization has an internal network containing employee computers and servers.

The organization wants to:

- Allow legitimate network communication.
- Block unauthorized connections.
- Restrict access to certain services.
- Protect internal systems.

A firewall helps enforce these security rules.

### Example

```text
       Internet
           |
           |
       +---------+
       | Firewall|
       +---------+
           |
           |
      Internal LAN
       /    |    \
     PC1   PC2   Server
```

### How Does a Firewall Work?

Suppose an organization has the following rules:

| Rule | Action |
|---|---|
| Allow HTTPS traffic on port 443 | Allow |
| Allow approved internal communication | Allow |
| Block unauthorized traffic | Deny |
| Restrict access to sensitive systems | Deny unless authorized |

When network traffic passes through the firewall, it evaluates the traffic against the configured security rules.

### Types of Firewall

**1. Hardware Firewall**

A physical device that protects a network.

**2. Software Firewall**

A firewall application installed on a computer or server.

**3. Network Firewall**

Protects network boundaries and controls traffic between networks.

**4. Host-Based Firewall**

Protects an individual computer or server.

### Important Points

- A firewall monitors and controls network traffic.
- It uses security rules.
- It can allow or block traffic.
- Firewalls can operate at multiple OSI layers, depending on their capabilities.

---

## 12. Switch vs Router – Key Differences

This is one of the most important comparisons in networking.

| Feature | Switch | Router |
|---|---|---|
| Main Purpose | Connects devices within a LAN | Connects different IP networks |
| OSI Layer | Layer 2 (traditional switch) | Layer 3 |
| Uses | MAC addresses | IP addresses |
| Data Unit | Ethernet Frame | IP Packet |
| Main Function | Forwards frames | Routes packets |
| Example | Connects office computers | Connects an office LAN to the internet |
| Forwarding Information | MAC address table | Routing table |

### Simple Example

Suppose you have three computers in your office.

All three computers are connected to a switch.

The switch allows them to communicate within the same LAN.

Now suppose these computers need to access the internet.

A router connects the local network to another network, such as the ISP network.

```text
        Office Network

      PC1   PC2   PC3
        \    |    /
         \   |   /
          +------+
          |Switch|
          +------+
              |
              |
          +--------+
          | Router |
          +--------+
              |
              |
           Internet
```

**Remember:**

- Switch = Connects devices within a LAN.
- Router = Connects different networks.

---

## 13. How Networking Devices Work Together – Home Network Example

Let's understand how all these devices work together.

Consider a typical home network.

Devices:
- ISP connection.
- Modem or ONT.
- Wireless router.
- Ethernet switch.
- Laptop.
- Desktop computer.
- Printer.
- Mobile phone.

### Network Diagram

```text
             INTERNET
                 |
                 |
            ISP Network
                 |
                 |
            Modem / ONT
                 |
                 |
              Router
             /      \
            /        \
       Wi-Fi          Ethernet
          |              |
     +---------+      +--------+
     | Mobile  |      | Switch |
     +---------+      +--------+
                         |
                    +----+----+
                    |         |
                  Laptop    Desktop
                              |
                           Printer
```

### Explanation

**Step 1: Internet Connection**

The internet service provider provides connectivity to the home.

**Step 2: Modem or ONT**

The modem or ONT terminates the provider's communication connection.

**Step 3: Router**

The router connects the home network to the provider's network and forwards traffic between networks.

A wireless router may also provide Wi-Fi connectivity.

**Step 4: Switch**

An Ethernet switch connects multiple wired devices within the home LAN.

**Step 5: End Devices**

Laptops, desktops, printers and mobile phones use their network interfaces to communicate.

This is how different networking components work together.

---

## 14. Networking Devices and OSI Model

Let's map the common networking devices to their traditional OSI layers.

| Device / Component | OSI Layer | Main Function |
|---|---|---|
| Hub | Layer 1 – Physical | Repeats incoming signals to other ports |
| Repeater | Layer 1 – Physical | Regenerates signals |
| NIC | Layer 1 and Layer 2 functions | Provides physical and link connectivity |
| Switch | Layer 2 – Data Link | Forwards Ethernet frames using MAC addresses |
| Bridge | Layer 2 – Data Link | Connects and filters LAN segments |
| Router | Layer 3 – Network | Routes packets between IP networks |
| Firewall | Multiple layers | Controls network traffic |
| Modem | Depends on technology | Modulates and demodulates communication signals |

**Important:** The OSI layer mapping above is a simplified learning guide. Modern devices can combine multiple networking functions, so their capabilities may span more than one layer.

We will study the OSI model in detail in Lesson 3.

---

## 15. Quick Revision – Lesson 2

| Device / Component | Remember |
|---|---|
| NIC | Connects a computer to a network |
| MAC Address | Hardware address associated with a network interface |
| Hub | Sends incoming data to all other ports |
| Switch | Forwards Ethernet frames using MAC addresses |
| Router | Connects different IP networks |
| Modem | Enables communication over an ISP connection |
| Repeater | Regenerates and retransmits signals |
| Bridge | Connects LAN segments and forwards frames using MAC addresses |
| Firewall | Monitors and controls network traffic |

### Important Differences to Remember

**Hub vs Switch**

- Hub sends data to all other ports.
- Switch forwards data based on MAC addresses.

**Switch vs Router**

- Switch uses MAC addresses to forward Ethernet frames.
- Router uses IP addresses to route packets.

**Modem vs Router**

- Modem provides communication over the ISP connection.
- Router connects networks and forwards packets.

**Repeater vs Router**

- Repeater regenerates signals.
- Router forwards packets between networks.

---

## 16. Practice Quiz – Lesson 2

### Question 1

Which hardware component allows a computer to connect to a network?

A. Hub  
B. Switch  
C. NIC  
D. Modem  

### Question 2

What is the length of a standard Ethernet MAC address?

A. 16 bits  
B. 32 bits  
C. 48 bits  
D. 128 bits  

### Question 3

Which networking device sends incoming data to all its other ports?

A. Router  
B. Hub  
C. Switch  
D. Firewall  

### Question 4

Which device forwards Ethernet frames based on MAC addresses?

A. Modem  
B. Router  
C. Switch  
D. Repeater  

### Question 5

Which device connects different IP networks?

A. Hub  
B. Router  
C. Bridge  
D. NIC  

### Question 6

Which device is responsible for regenerating network signals?

A. Router  
B. Switch  
C. Repeater  
D. Firewall  

### Question 7

What is the primary purpose of a firewall?

A. Assign IP addresses  
B. Connect computers  
C. Monitor and control network traffic  
D. Extend network signals  

### Question 8

Which device is traditionally associated with Layer 2 of the OSI model?

A. Router  
B. Switch  
C. Repeater  
D. Hub  

### Question 9

Which device is commonly used to connect a home network to an ISP connection?

A. Bridge  
B. Repeater  
C. Modem or ONT  
D. Hub  

### Question 10

What is the main difference between a switch and a router?

A. A switch uses IP addresses and a router uses MAC addresses.

B. A switch connects devices within a LAN, while a router connects different IP networks.

C. Both devices perform exactly the same function.

D. A router is used only for wireless communication.

### Question 11

Which device connects two LAN segments and forwards frames based on MAC addresses?

A. Bridge  
B. Modem  
C. Repeater  
D. Firewall  

### Question 12

Which networking device operates at Layer 1 and sends incoming signals to all connected ports?

A. Router  
B. Hub  
C. Switch  
D. Bridge  

---

## 17. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | C – NIC | A Network Interface Card provides network connectivity to a computer. |
| 2 | C – 48 bits | A standard Ethernet MAC address is 48 bits long. |
| 3 | B – Hub | A hub broadcasts incoming signals to all its other ports. |
| 4 | C – Switch | A Layer 2 switch forwards Ethernet frames using MAC addresses. |
| 5 | B – Router | A router connects different IP networks and forwards packets. |
| 6 | C – Repeater | A repeater regenerates and retransmits signals. |
| 7 | C – Monitor and control network traffic | A firewall applies security rules to network traffic. |
| 8 | B – Switch | A traditional Layer 2 switch operates at the Data Link layer. |
| 9 | C – Modem or ONT | These devices provide the connection to the ISP's communication network. |
| 10 | B – A switch connects devices within a LAN, while a router connects different IP networks | This is the fundamental difference between the two devices. |
| 11 | A – Bridge | A bridge connects LAN segments and forwards frames based on MAC addresses. |
| 12 | B – Hub | A traditional hub operates at the Physical layer and repeats signals to other ports. |

---

## 18. Practical Learning Activity

### Activity 1: Identify Network Interfaces on Your Computer

On Windows, open PowerShell or Command Prompt and execute:

```powershell
ipconfig /all
```

Observe:

- Ethernet adapter.
- Wireless LAN adapter.
- Physical Address (MAC address).
- IP configuration.

### Activity 2: Identify Your Network Devices

Look around your home or office.

Try to identify:

- Modem or ONT.
- Wireless router.
- Ethernet switch, if available.
- Wired and wireless network connections.

### Activity 3: Understand the Difference Between Hub and Switch

Think about this situation:

Three computers are connected to a hub. Computer A sends data to Computer B.

- What happens to the data?
- Does Computer C also receive the transmitted signal?

Now consider the same situation with a switch.

- How does the switch identify Computer B?
- Why is a switch more efficient than a hub?

### Activity 4: Draw Your Home Network

Draw a simple diagram showing:

1. Internet connection.
2. Modem or ONT.
3. Router.
4. Laptop.
5. Mobile phone.
6. Smart TV.

Identify which devices connect using Wi-Fi and which use Ethernet cables.

---

**End of Lesson 2 – Networking Devices and Components**

**Next Lesson: Lesson 3 – OSI Model and TCP/IP Model**

Topics:
- What is the OSI Model?
- Why do we need the OSI Model?
- Seven layers of the OSI Model.
- Responsibilities of each layer.
- TCP/IP Model.
- OSI vs TCP/IP.
- Data Encapsulation and Decapsulation.

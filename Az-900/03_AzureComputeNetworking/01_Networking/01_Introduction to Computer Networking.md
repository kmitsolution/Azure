# Lesson 1: Introduction to Computer Networking

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Explain what computer networking is.
- Understand why networking is required.
- Explain how computers communicate with each other.
- Understand the difference between a network and the internet.
- Differentiate between LAN, MAN and WAN.
- Identify real-world networking examples.

---

## 2. What is Computer Networking?

Computer networking is the process of connecting two or more computers or electronic devices so that they can communicate and share information with each other.

A network allows connected devices to exchange data and share resources.

**Simple Definition:**

A computer network is a group of interconnected devices that communicate and share resources.

### Example

Imagine an office that has five computers.

All five computers need to communicate with each other and share files and a printer.

Instead of transferring files using USB drives, we can connect all five computers to a common network.

```text
       Computer 1
            |
       Computer 2
            |
       Computer 3
            |
       Computer 4
            |
       Computer 5

       All connected
       to a network
```

Now these computers can communicate and share resources.

---

## 3. Why Do We Need Computer Networking?

Computer networking is required for several reasons.

### 3.1 Resource Sharing

Networking allows multiple users to share hardware and software resources.

**Example:**

An office has 20 employees but only two printers.

Instead of connecting a separate printer to every computer, all employees can access shared printers through the network.

### 3.2 File Sharing

Users can share files and folders with other users over a network.

**Example:**

- Employee A creates a document.
- Employee A shares the document with Employee B.
- Employee B accesses the document through the network.

### 3.3 Communication

Networking enables communication between people and devices.

Examples:

- Email.
- Video conferencing.
- Instant messaging.
- Voice calls.

### 3.4 Internet Access

Networking allows computers and other devices to access the internet.

**Example:**

Your laptop connects to your home Wi-Fi network and accesses websites such as Google, YouTube and Microsoft.

### 3.5 Centralized Data Management

Organizations can store and manage information centrally.

**Example:**

An organization may maintain employee records in a central system that authorized employees can access through the network.

### 3.6 Collaboration

Multiple users can work together using shared applications and information.

Examples:

- Shared documents.
- Project management applications.
- Team collaboration platforms.

---

## 4. How Do Computers Communicate with Each Other?

Let's understand this with a simple example.

Consider two computers connected to the same network.

- Computer A wants to send a file to Computer B.
- Both computers are connected to the network.
- Computer A sends the data.
- The network carries the data to Computer B.
- Computer B receives the data.

```text
+-------------+                       +-------------+
|             |                       |             |
| Computer A  | ---- Network Data --->| Computer B  |
|             |                       |             |
+-------------+                       +-------------+
       |                                      |
       +------------- Network ----------------+
```

### Basic Communication Process

1. The sender creates data.
2. The sender prepares the data for transmission.
3. The data is transmitted through the network.
4. The receiving device receives the data.
5. The receiving device processes the received data.

### Real-World Example: Sending an Email

Suppose you send an email to your colleague.

1. You compose an email on your computer.
2. You click the Send button.
3. Your email application sends the message through the network.
4. The email travels through the required communication systems.
5. Your colleague receives the email.

Networking makes this communication possible.

**Important:** Network communication follows predefined rules called protocols. We will discuss networking protocols in a separate lesson.

---

## 5. What is a Computer Network?

A computer network is a collection of connected devices that can communicate with each other.

These devices may include:

- Desktop computers.
- Laptops.
- Mobile phones.
- Printers.
- Servers.
- Network storage devices.
- Smart devices.

### Example: Home Network

Consider a typical home network.

```text
              Home Network

       +-------------------+
       |                   |
       |    Home Router    |
       |                   |
       +-------------------+
          |      |      |
          |      |      |
       Laptop  Mobile  Smart TV
```

All these devices can connect to the home network.

Depending on the network configuration, they may communicate with each other and access the internet.

---

## 6. Types of Computer Networks

Computer networks are commonly classified based on the geographical area they cover.

The important types are:

1. LAN – Local Area Network
2. MAN – Metropolitan Area Network
3. WAN – Wide Area Network

We will also understand the Internet.

### 6.1 LAN – Local Area Network

LAN stands for Local Area Network.

A LAN connects computers and devices within a limited geographical area.

Examples:

- Home network.
- Office network.
- School computer laboratory.
- College building.
- Small business network.

### Example: Office LAN

Consider an office with 25 employees.

All employee computers are connected to the same local network.

```text
              OFFICE LAN

       +----------------------+
       |                      |
       |    Office Network   |
       |                      |
       +----------------------+
          |    |    |    |
          PC1  PC2  PC3  PC4
          PC5  PC6  PC7  PC8
```

**Characteristics of LAN:**

- Covers a limited geographical area.
- Usually privately managed.
- Provides communication between local devices.
- Commonly used in homes, offices and educational institutions.

### 6.2 MAN – Metropolitan Area Network

MAN stands for Metropolitan Area Network.

A MAN connects multiple networks across a city or metropolitan area.

It covers a larger geographical area than a LAN but generally a smaller area than a WAN.

### Example: University Network

Imagine a university has three campuses in the same city.

- Campus A
- Campus B
- Campus C

Each campus has its own LAN.

A MAN can connect these campus networks.

```text
             CITY NETWORK (MAN)

       +---------------------+
       |                     |
       |      Campus A       |
       |       (LAN)         |
       +---------------------+
                 |
                 |
          City Network
                 |
          +------+------+
          |             |
    +-----------+  +-----------+
    | Campus B  |  | Campus C  |
    |   (LAN)   |  |   (LAN)   |
    +-----------+  +-----------+
```

**Characteristics of MAN:**

- Covers a city or metropolitan area.
- Connects multiple LANs.
- Larger coverage than LAN.
- Often used by universities, government organizations and service providers.

### 6.3 WAN – Wide Area Network

WAN stands for Wide Area Network.

A WAN connects networks across large geographical areas, such as different cities, countries or continents.

### Example: Company with Multiple Offices

Imagine a company has offices in:

- Bangalore.
- Mumbai.
- Delhi.
- London.

Each office has its own LAN.

A WAN connects these different office networks.

```text
                 WAN

       +--------------------+
       |                    |
       |  Bangalore Office  |
       |       (LAN)        |
       +--------------------+
                 |
                 |
          Wide Area Network
                 |
          +------+------+
          |             |
   +-------------+  +-------------+
   | Mumbai      |  | Delhi       |
   | Office LAN  |  | Office LAN  |
   +-------------+  +-------------+
          |
          |
   +-------------+
   | London      |
   | Office LAN  |
   +-------------+
```

**Characteristics of WAN:**

- Covers large geographical areas.
- Connects multiple LANs or other networks.
- Can connect offices across cities and countries.
- Often uses communication services provided by network operators.

### 6.4 Internet

The internet is a global network of interconnected networks.

It connects millions of private, public, academic, business and government networks around the world.

We use the internet for:

- Browsing websites.
- Sending emails.
- Watching videos.
- Online shopping.
- Video conferencing.
- Social networking.
- Online banking.

### Example

When you open www.google.com:

1. Your device connects to a network.
2. Your request travels through interconnected networks.
3. The request reaches Google's infrastructure.
4. Google's systems process the request.
5. The response is returned to your device.

The internet makes worldwide communication possible.

---

## 7. Difference Between LAN, MAN and WAN

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| Full Form | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Small area | City | Large geographical area |
| Example | Office network | Network connecting city campuses | Network connecting international offices |
| Size | Small | Medium | Large |
| Connects | Local devices | Multiple LANs | Multiple networks |
| Management | Usually private | Private or provider-managed | Private or provider-managed |

### Easy Way to Remember

- **LAN:** Within a building or office.
- **MAN:** Across a city.
- **WAN:** Across cities, countries or continents.
- **Internet:** Global network of interconnected networks.

---

## 8. Real-World Example: Understanding All Network Types

Let's consider a company called ABC Technologies.

It has the following setup:

**Bangalore Office:**
- 100 computers.
- 5 printers.
- 2 servers.
- All devices are connected through a local network.

This is an example of a LAN.

**Multiple Offices in Bangalore:**
- Electronic City office.
- Whitefield office.
- Manyata Tech Park office.

Connecting these office networks across the city is an example of a MAN.

**International Offices:**
- Bangalore.
- Mumbai.
- Singapore.
- London.

Connecting these office networks across different geographical locations is an example of a WAN.

Employees can also use the internet to access public websites and online services.

---

## 9. Important Networking Terminology

| Term | Meaning |
|---|---|
| Network | A group of interconnected devices |
| Node | Any device connected to a network |
| Host | A device that can communicate over a network |
| Client | A device or application that requests a service |
| Server | A system that provides services or resources |
| Data | Information exchanged between devices |
| Network Protocol | A set of rules governing communication |
| Bandwidth | The maximum data transfer capacity of a connection |
| Latency | The time taken for data to travel from source to destination |
| Network Traffic | Data moving across a network |

### Bandwidth vs Latency

**Bandwidth:**

Bandwidth represents the capacity of a network connection to transfer data.

Example:

A connection with 100 Mbps bandwidth has a theoretical capacity of 100 megabits per second.

**Latency:**

Latency represents the time taken for data to travel from one point to another.

It is commonly measured in milliseconds (ms).

Example:

If a network has 20 ms latency, it takes approximately 20 milliseconds for a packet to travel one way under the measured conditions.

**Remember:**

- Bandwidth = Data transfer capacity.
- Latency = Communication delay.

---

## 10. Lesson 1 – Quick Revision

| Question | Answer |
|---|---|
| What is networking? | Connecting devices to communicate and share resources |
| Why do we need networking? | Resource sharing, communication and data exchange |
| What is LAN? | Network covering a limited geographical area |
| What is MAN? | Network covering a metropolitan area |
| What is WAN? | Network covering large geographical areas |
| What is the internet? | Global network of interconnected networks |
| What is a node? | A device connected to a network |
| What is a server? | A system that provides services or resources |
| What is bandwidth? | Network data transfer capacity |
| What is latency? | Time taken for data to travel |

---

## 11. Practice Quiz – Lesson 1

**Question 1. What is computer networking?**

A. Installing an operating system on a computer.

B. Connecting two or more devices to communicate and share resources.

C. Increasing computer RAM.

D. Installing antivirus software.

**Question 2. Which of the following is an example of resource sharing?**

A. Increasing CPU speed.

B. Sharing a printer between multiple computers.

C. Changing the desktop wallpaper.

D. Installing a new keyboard.

**Question 3. Which type of network is generally used within an office building?**

A. WAN

B. MAN

C. LAN

D. Internet

**Question 4. Which network connects multiple networks across a city?**

A. LAN

B. MAN

C. WAN

D. PAN

**Question 5. A company wants to connect its offices in Bangalore, Mumbai and London. Which type of network is appropriate?**

A. LAN

B. MAN

C. WAN

D. PAN

**Question 6. What is the internet?**

A. A single computer.

B. A local office network.

C. A global network of interconnected networks.

D. A computer operating system.

**Question 7. What is a node in networking?**

A. A device connected to a network.

B. A type of operating system.

C. A programming language.

D. A storage device only.

**Question 8. What does bandwidth represent?**

A. Network security.

B. Data transfer capacity.

C. Computer memory.

D. Processing speed.

**Question 9. What does latency represent?**

A. Network communication delay.

B. Storage capacity.

C. Number of computers.

D. Internet subscription cost.

**Question 10. A university connects its three campuses located in the same city. Which network type is the best example?**

A. LAN

B. MAN

C. WAN

D. Internet

---

## 12. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Networking connects devices so they can communicate and share resources. |
| 2 | B | A shared printer is a common example of resource sharing. |
| 3 | C | LAN is used within a limited geographical area, such as an office. |
| 4 | B | MAN connects networks across a metropolitan area or city. |
| 5 | C | WAN connects networks across large geographical distances. |
| 6 | C | The internet is a global network of interconnected networks. |
| 7 | A | A node is a device connected to a network. |
| 8 | B | Bandwidth represents the data transfer capacity of a connection. |
| 9 | A | Latency is the time delay in network communication. |
| 10 | B | MAN is suitable for connecting multiple networks across a city. |

---

## 13. Practical Learning Activity

Try this activity to identify networking devices around you.

**Activity: Observe Your Home or Office Network**

1. Identify the devices connected to your Wi-Fi network.
2. Count the number of laptops, mobile phones and smart devices.
3. Identify whether your network is a LAN.
4. Open a website on your laptop.
5. Observe how the same network can provide internet access to multiple devices.

**Think About These Questions:**

- Can two computers communicate without accessing the internet?
- Is the internet itself a LAN?
- What is the difference between a LAN and a WAN?
- Why does an organization need a WAN?

---

**End of Lesson 1 – Introduction to Computer Networking**

**Next Lesson:** Lesson 2 – Networking Devices and Components

Topics: NIC, MAC Address, Hub, Switch, Router, Modem, Repeater, Bridge and Firewall.


# Azure Networking – Virtual Network (VNet) and Subnets

## 1. Learning Objectives

By the end of this lesson, you will understand:

- What an Azure Virtual Network (VNet) is.
- Why we need a VNet.
- What a subnet is and why we create subnets.
- How CIDR notation is used in Azure VNets and subnets.
- How to calculate IP address ranges using CIDR.
- The difference between public and private subnets.
- How public and private access is configured in Azure.
- How to create a VNet and subnets using the Azure Portal.
- How to verify the VNet and subnet configuration.

---

# 2. What Is an Azure Virtual Network (VNet)?

A Virtual Network (VNet) is a private network in Microsoft Azure.

It allows Azure resources, such as Virtual Machines, to communicate with each other securely.

Think of a VNet as your organization's private network in Azure.

### Simple Real-World Example

Imagine a company has an office with 100 computers.

All computers are connected to a company network.

The company network allows:
- Computers to communicate with each other.
- Employees to access internal applications.
- Employees to access shared resources.
- Administrators to control network communication.

In Azure, we create a similar network using a **Virtual Network (VNet)**.

### Example

Suppose we create an Azure VNet with the following configuration:

```text
VNet Name : KMIT-VNet
Address Space : 10.0.0.0/16
Region : Central India
```

This VNet provides a private IP address space for Azure resources.

We can deploy Virtual Machines and other supported resources inside this VNet.

### Important Points

- A VNet is a logically isolated network in Azure.
- A VNet belongs to a specific Azure region.
- It has one or more IP address ranges.
- Resources connected to the VNet can communicate using private IP addresses.
- A VNet can be divided into multiple subnets.
- VNets are isolated from other VNets by default unless connectivity is configured.

---

# 3. What Is CIDR?

CIDR stands for **Classless Inter-Domain Routing**.

CIDR is a method of representing an IP address range using a prefix length.

You have already studied CIDR and subnetting in the networking fundamentals lessons.

Let's revise it using an Azure example.

### CIDR Format

```text
10.0.0.0/16
```

Here:

- `10.0.0.0` is the network address.
- `/16` represents the network prefix length.
- The remaining 16 bits are available for host addresses.

IPv4 contains 32 bits.

Therefore:

```text
Network Bits = 16
Host Bits = 32 - 16 = 16

Total IP Addresses = 2^16
                   = 65,536
```

So, `10.0.0.0/16` represents 65,536 IPv4 addresses.

### Common CIDR Values

| CIDR | Subnet Mask | Total IP Addresses |
|---|---|---:|
| /16 | 255.255.0.0 | 65,536 |
| /20 | 255.255.240.0 | 4,096 |
| /22 | 255.255.252.0 | 1,024 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |

**Remember:**

- Smaller prefix number = Larger IP address range.
- Larger prefix number = Smaller IP address range.

For example:

```text
10.0.0.0/16  = 65,536 addresses
10.0.0.0/24  = 256 addresses
10.0.0.0/26  = 64 addresses
```

---

# 4. What Is the Address Space of a VNet?

When creating a VNet, we must define its address space.

The address space represents the IP range available for the VNet and its subnets.

### Example

Create a VNet with:

```text
VNet Name    : KMIT-VNet
Address Space: 10.0.0.0/16
```

This gives us the following address range:

```text
10.0.0.0 to 10.0.255.255
```

We can divide this address space into smaller subnets.

For example:

```text
VNet: 10.0.0.0/16

    Subnet 1: 10.0.1.0/24

    Subnet 2: 10.0.2.0/24

    Subnet 3: 10.0.3.0/24

    Subnet 4: 10.0.4.0/24
```

Each subnet gets its own IP address range.

### Important Rules

1. A subnet address range must be inside the VNet address space.
2. Subnet address ranges within the same VNet must not overlap.
3. The VNet address space must be planned carefully.
4. Avoid overlapping address ranges when connecting VNets or on-premises networks.

---

# 5. What Is a Subnet?

A subnet is a smaller logical network created inside a VNet.

We divide a VNet into subnets to organize resources and control network traffic.

### Simple Example

Imagine a company with three departments:

- IT Department.
- Finance Department.
- HR Department.

Instead of keeping all resources in one network segment, we can create separate subnets.

In Azure:

```text
                 KMIT-VNet
                 10.0.0.0/16
                      |
        -----------------------------
        |             |             |
        |             |             |
    IT Subnet    Finance Subnet   HR Subnet
  10.0.1.0/24   10.0.2.0/24    10.0.3.0/24
```

### Why Do We Need Subnets?

**1. Network Organization**

We can separate resources based on their purpose.

**2. Security**

We can apply Network Security Groups (NSGs) to control traffic at the subnet level.

**3. Network Management**

Different subnets can have different routing configurations.

**4. Workload Separation**

We can separate web servers, application servers, and database servers.

### Example: Three-Tier Application

```text
                 KMIT-VNet
                 10.0.0.0/16
                      |
        -----------------------------
        |             |             |
        |             |             |
     Web Subnet    App Subnet    DB Subnet
    10.0.1.0/24   10.0.2.0/24  10.0.3.0/24
        |             |             |
     Web VM        App VM        DB VM
```

Possible security requirements:

- Web subnet accepts approved web traffic.
- App subnet accepts traffic only from the web tier.
- Database subnet accepts traffic only from the application tier.

This is an example of network segmentation.

---

# 6. Understanding VNet CIDR and Subnet CIDR with an Example

Let's understand how CIDR works in a practical Azure network.

### Requirement

A company wants to create one VNet with three subnets.

We choose:

```text
VNet CIDR: 10.0.0.0/16
```

We divide it into three subnets:

| Subnet | CIDR | Total IP Addresses | Purpose |
|---|---|---:|---|
| WebSubnet | 10.0.1.0/24 | 256 | Web servers |
| AppSubnet | 10.0.2.0/24 | 256 | Application servers |
| DBSubnet | 10.0.3.0/24 | 256 | Database servers |

### Understanding the Address Ranges

**VNet**

```text
10.0.0.0/16

Range:
10.0.0.0 to 10.0.255.255
```

**WebSubnet**

```text
10.0.1.0/24

Range:
10.0.1.0 to 10.0.1.255
```

**AppSubnet**

```text
10.0.2.0/24

Range:
10.0.2.0 to 10.0.2.255
```

**DBSubnet**

```text
10.0.3.0/24

Range:
10.0.3.0 to 10.0.3.255
```

All three subnets are inside the VNet address space.

### Important Azure Concept: Reserved IP Addresses

Azure reserves five IP addresses in every IPv4 subnet.

For example, in `10.0.1.0/24`, Azure reserves:

| IP Address | Purpose |
|---|---|
| 10.0.1.0 | Network address |
| 10.0.1.1 | Default gateway |
| 10.0.1.2 | Azure DNS mapping |
| 10.0.1.3 | Azure DNS mapping |
| 10.0.1.255 | Reserved last address |

Therefore:

```text
Total Addresses = 256
Azure Reserved  = 5

Usable Addresses = 256 - 5
                 = 251
```

**AZ-900 Exam Point:** A `/24` subnet in Azure provides 251 usable IPv4 addresses, not 254.

---

# 7. What Is a Public Subnet?

In general networking, a public subnet is a subnet designed to host resources that can be reached from the Internet.

In Azure, it is important to understand one distinction:

**Azure does not make a subnet Internet-accessible simply because we name it PublicSubnet.**

Azure public access is configured through public IP addresses, network security rules, routing, and the relevant Azure service.

### Simple Example

Suppose a company hosts a public website.

Users from the Internet should be able to access the website.

We can create a web subnet:

```text
VNet: 10.0.0.0/16
       |
       |
  WebSubnet
  10.0.1.0/24
       |
       |
    Web VM
       |
  Public IP Address
       |
    Internet
```

The VM has:

- A private IP address inside the VNet.
- A public IP address associated with its network interface.

An NSG rule allows approved inbound HTTPS traffic on TCP port 443.

Users can then access the website through its public endpoint.

### How to Configure Public Access in Azure

For a basic VM-based example:

1. Create a VNet.
2. Create a WebSubnet.
3. Deploy a VM into WebSubnet.
4. Create or associate a Public IP address with the VM's network interface.
5. Configure an NSG inbound rule to allow TCP port 443.
6. Configure the web server to listen for HTTPS traffic.
7. Test access using the public IP address or DNS name.

**Important:** Assigning a public IP alone does not automatically make a website work. The service must be running, routing must be available, and security rules must allow the traffic.

For production websites, services such as Azure Application Gateway or Azure Load Balancer may be used instead of exposing individual VMs directly.

---

# 8. What Is a Private Subnet?

A private subnet is used for resources that should not be directly accessible from the Internet through a public IP address.

These resources normally communicate using private IP addresses.

### Simple Example

A company has a database server.

The database should not be directly accessible from the Internet.

We create a private database subnet:

```text
              KMIT-VNet
              10.0.0.0/16
                    |
                    |
                DBSubnet
                10.0.3.0/24
                    |
                    |
                 DB VM
                    |
               Private IP
               10.0.3.10
```

The database VM has a private IP address and no public IP address assigned to its network interface.

The application server can communicate with the database using its private IP address, subject to applicable network security and routing rules.

Internet users cannot directly connect to the database VM through a public IP address because it has no public IP assigned.

### How to Configure Private Access in Azure

For a basic VM-based example:

1. Create a VNet.
2. Create a DBSubnet.
3. Deploy a database VM into DBSubnet.
4. Do not assign a public IP address to its network interface.
5. Associate an NSG with the subnet or VM network interface.
6. Allow database traffic only from the required application subnet.
7. Deny other unnecessary inbound traffic.

For example:

| Source | Destination | Port | Action |
|---|---|---:|---|
| AppSubnet | DBSubnet | TCP 1433 | Allow |
| Internet | DBSubnet | TCP 1433 | Deny |

This is a simplified SQL Server example. The actual port depends on the database service.

### Important: Private Does Not Mean No Internet Access

A private resource may still need outbound Internet access for:

- Operating system updates.
- Downloading software.
- Accessing approved public services.

For outbound Internet connectivity, Azure can use an explicit method such as:

- Azure NAT Gateway.
- Azure Firewall.
- A suitable public load balancer outbound configuration.

A private subnet does not automatically provide outbound Internet access.

---

# 9. Public Subnet vs Private Subnet

| Feature | Public-Facing Subnet | Private Subnet |
|---|---|---|
| Purpose | Host resources intended to be reachable from the Internet | Host internal resources |
| Public IP | Public endpoint may be assigned to a resource | Resources normally do not have public IPs |
| Internet Inbound | Possible when routing and security rules allow it | No direct inbound access through a public IP |
| Common Resources | Public web front ends | App servers and databases |
| Security | Restrict access to required ports and sources | Restrict access to approved internal sources |
| Example | Public website | Internal database |

### Important Azure Exam Concept

A subnet is not inherently public just because it is called a public subnet.

For example:

- A subnet can contain a VM with a public IP address.
- A subnet can contain VMs without public IP addresses.
- A public IP address is associated with a supported resource or network interface, not assigned to the subnet itself.

Azure also has a specific **private subnet** setting that disables default outbound access for VMs in that subnet.

This setting is related to outbound Internet connectivity. It is not the same thing as controlling inbound access.

---

# 10. Important Azure Change: Private Subnets by Default

Azure's default outbound access behavior changed in 2026.

For new VNets created using API versions released after March 31, 2026, subnets default to private.

The Azure Portal also defaults to private subnets.

This means a VM in a new private subnet needs an explicit outbound connectivity method to access public Internet endpoints.

Examples:

- NAT Gateway.
- A public IP address associated with the VM's network interface.
- An appropriate Load Balancer outbound rule.
- Azure Firewall or another network virtual appliance with suitable routing.

**AZ-900 takeaway:** Do not assume that a VM without a public IP automatically gets outbound Internet connectivity in a newly created Azure VNet.

For predictable outbound connectivity, an explicit method such as NAT Gateway is recommended.

---

# 11. How to Create a VNet and Subnets Using Azure Portal

Now let's create a simple VNet using the Azure Portal.

### Step 1: Open Azure Portal

Open:

https://portal.azure.com

Sign in using your Azure account.

### Step 2: Search for Virtual Networks

1. Search for `Virtual networks`.
2. Select Virtual networks.
3. Click Create.

### Step 3: Configure Basic Information

Enter the following details:

| Field | Value |
|---|---|
| Subscription | Your Azure subscription |
| Resource Group | RG-AZ900-Network |
| Virtual Network Name | KMIT-VNet |
| Region | Central India |

Click Next or move to the IP Addresses tab.

### Step 4: Configure Address Space

Enter:

```text
10.0.0.0/16
```

This is the VNet address space.

### Step 5: Create WebSubnet

Enter:

```text
Subnet Name: WebSubnet
Address Range: 10.0.1.0/24
```

### Step 6: Create AppSubnet

Enter:

```text
Subnet Name: AppSubnet
Address Range: 10.0.2.0/24
```

### Step 7: Create DBSubnet

Enter:

```text
Subnet Name: DBSubnet
Address Range: 10.0.3.0/24
```

### Step 8: Review and Create

1. Review the configuration.
2. Click Create.
3. Wait for deployment to complete.
4. Open the deployed VNet.

### Step 9: Verify the Subnets

Inside the VNet:

1. Select Subnets from the left menu.
2. Verify that all three subnets are listed.
3. Check the address ranges.

Expected configuration:

| Subnet | Address Range |
|---|---|
| WebSubnet | 10.0.1.0/24 |
| AppSubnet | 10.0.2.0/24 |
| DBSubnet | 10.0.3.0/24 |

Congratulations! You have created your first Azure VNet with three subnets.

---

# 12. Practical Lab – Design a Three-Tier Azure Network

## Lab Objective

Create a simple Azure network for a company hosting a three-tier application.

The company needs:

1. A public-facing web tier.
2. An internal application tier.
3. A private database tier.

## Network Design

```text
                    INTERNET
                       |
                       |
                 Public Endpoint
                       |
                       |
                 WEB SUBNET
                10.0.1.0/24
                       |
                    Web VM
                       |
                       |
                 APP SUBNET
                10.0.2.0/24
                       |
                    App VM
                       |
                       |
                  DB SUBNET
                10.0.3.0/24
                       |
                     DB VM

             Entire Network: KMIT-VNet
                   10.0.0.0/16
```

## Lab Configuration

| Resource | Name | IP Range / Address |
|---|---|---|
| Virtual Network | KMIT-VNet | 10.0.0.0/16 |
| Web Subnet | WebSubnet | 10.0.1.0/24 |
| App Subnet | AppSubnet | 10.0.2.0/24 |
| Database Subnet | DBSubnet | 10.0.3.0/24 |

## Security Requirements

| Source | Destination | Port | Action |
|---|---|---:|---|
| Internet | Web Tier | TCP 443 | Allow |
| Web Tier | App Tier | Application Port | Allow |
| App Tier | Database Tier | TCP 1433 | Allow |
| Internet | Database Tier | TCP 1433 | Deny |

The application port depends on the application you deploy.

## Lab Tasks

### Task 1: Create the VNet

Create `KMIT-VNet` with address space `10.0.0.0/16`.

### Task 2: Create Three Subnets

Create:

- WebSubnet: `10.0.1.0/24`
- AppSubnet: `10.0.2.0/24`
- DBSubnet: `10.0.3.0/24`

### Task 3: Review Network Security

Explore Network Security Groups (NSGs) in the Azure Portal.

Understand how inbound and outbound security rules can be used to control traffic.

### Task 4: Understand Public and Private IPs

Explore the difference between:

- Private IP address assigned to a VM network interface.
- Public IP address associated with a VM network interface.

### Task 5: Optional VM Deployment

If you want to extend the lab:

1. Deploy one VM in WebSubnet.
2. Assign a public IP address to the web VM for the demonstration.
3. Deploy one VM in AppSubnet without a public IP.
4. Deploy one VM in DBSubnet without a public IP.
5. Explore their private IP addresses and NSG rules.

Do not open SSH or RDP to the entire Internet for this exercise. Use a restricted source IP or a safer administrative access method.

**Cost Note:** Virtual Machines, public IP addresses, and networking resources may incur charges. Delete the lab resources when you finish.

---

# 13. Few-Shot Examples – Azure Networking Scenarios

These examples help you understand how to choose VNet and subnet CIDR ranges.

## Example 1: Small Company Network

Requirement:

A company needs one VNet with two subnets.

Solution:

```text
VNet: 192.168.0.0/16

Subnet 1: 192.168.1.0/24
Subnet 2: 192.168.2.0/24
```

Explanation:

- `/16` provides 65,536 total addresses.
- `/24` provides 256 total addresses per subnet.
- Each `/24` has 251 Azure-usable IPv4 addresses.

## Example 2: Separate Web and Database Networks

Requirement:

The web server should be publicly accessible, but the database should not be directly exposed to the Internet.

Solution:

```text
VNet: 10.10.0.0/16

WebSubnet: 10.10.1.0/24
DBSubnet:  10.10.2.0/24
```

Explanation:

- Web resources can be given an appropriate public endpoint.
- Database resources should use private IP addresses.
- NSGs can restrict database access to the application or web tier as required.

## Example 3: Small Subnet for a Small Workload

Requirement:

A subnet requires approximately 10 usable IP addresses.

A `/28` provides:

```text
Total IP Addresses = 2^4
                   = 16

Azure Reserved = 5

Usable IP Addresses = 16 - 5
                    = 11
```

CIDR:

```text
10.20.1.0/28
```

This provides 11 usable IPv4 addresses in Azure.

## Example 4: A VNet With Four Equal Subnets

Requirement:

Divide `10.0.0.0/16` into four equal-sized subnets.

One possible design is:

```text
VNet: 10.0.0.0/16

Subnet 1: 10.0.0.0/18
Subnet 2: 10.0.64.0/18
Subnet 3: 10.0.128.0/18
Subnet 4: 10.0.192.0/18
```

Each `/18` contains:

```text
Total IP Addresses = 2^14
                   = 16,384

Azure Usable Addresses = 16,384 - 5
                       = 16,379
```

All four subnets fit inside the VNet without overlapping.

---

# 14. Quick Revision

| Topic | Key Point |
|---|---|
| VNet | Private network in Azure |
| VNet Address Space | Defines the available IP range |
| Subnet | Smaller network range inside a VNet |
| CIDR | Represents an IP range using a prefix length |
| `/16` | 65,536 total IPv4 addresses |
| `/24` | 256 total IPv4 addresses |
| Azure Reserved IPs | Five addresses per IPv4 subnet |
| Public-Facing Subnet | Contains resources exposed through public endpoints |
| Private Subnet | Used for resources without direct public exposure |
| Public IP | Can provide a public endpoint for a supported resource |
| Private IP | Used for internal network communication |
| NSG | Filters inbound and outbound traffic |
| NAT Gateway | Provides explicit outbound Internet connectivity |
| Network Segmentation | Separates workloads into different subnets |

---

# 15. Practice Quiz – Azure VNet and Subnets

### Question 1

What is an Azure Virtual Network?

A. A physical network switch  
B. A private network in Azure  
C. A storage account  
D. A database service  

### Question 2

What is the purpose of a subnet?

A. To divide a VNet into smaller network segments  
B. To create a storage account  
C. To assign passwords  
D. To create a resource group  

### Question 3

What does CIDR stand for?

A. Class Internet Domain Routing  
B. Classless Inter-Domain Routing  
C. Cloud Internal Data Routing  
D. Computer Internet Data Range  

### Question 4

How many total IPv4 addresses are available in a `/24` range?

A. 64  
B. 128  
C. 256  
D. 512  

### Question 5

How many IPv4 addresses does Azure reserve in each subnet?

A. 2  
B. 3  
C. 5  
D. 10  

### Question 6

How many usable IPv4 addresses are available in an Azure `/24` subnet?

A. 256  
B. 254  
C. 251  
D. 250  

### Question 7

Which of the following is a valid subnet inside VNet `10.0.0.0/16`?

A. 10.0.1.0/24  
B. 10.1.0.0/16  
C. 192.168.1.0/24  
D. 172.16.0.0/16  

### Question 8

Can two subnet address ranges overlap within the same VNet?

A. Yes  
B. No  
C. Only in the same region  
D. Only for private subnets  

### Question 9

Where is a public IP address associated for a typical Azure VM deployment?

A. Directly with the subnet  
B. With the VM's network interface  
C. With the resource group  
D. With the VNet address space  

### Question 10

Which Azure feature can control inbound and outbound network traffic at subnet level?

A. Azure Storage  
B. Network Security Group  
C. Azure Monitor only  
D. Resource Lock  

### Question 11

A database VM should not be directly accessible from the Internet. What is a suitable design?

A. Assign a public IP and allow all ports  
B. Use a private IP and restrict access with NSG rules  
C. Put it outside the VNet  
D. Disable its private IP  

### Question 12

What is the main purpose of Azure NAT Gateway?

A. Assign private IP addresses to users  
B. Provide explicit outbound Internet connectivity  
C. Create a new VNet  
D. Replace all NSGs  

### Question 13

What does `/16` represent in `10.0.0.0/16`?

A. 16 host bits  
B. 16 network prefix bits  
C. 16 total IP addresses  
D. 16 subnets  

### Question 14

Which statement about a private subnet is correct?

A. It always has a public IP address  
B. It prevents all communication between Azure resources  
C. It disables default outbound access when configured as private  
D. It cannot contain a VM  

### Question 15

Which statement is correct about Azure public and private subnets?

A. A subnet becomes public just by naming it PublicSubnet  
B. Public IP addresses are assigned directly to the subnet  
C. Public access depends on resource public endpoints, routing, and security configuration  
D. Private subnets cannot communicate with other subnets  

---

# 16. Quiz Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B – A private network in Azure | A VNet provides isolated network connectivity for Azure resources. |
| 2 | A – Divide a VNet into smaller segments | Subnets organize resources and help apply network controls. |
| 3 | B – Classless Inter-Domain Routing | CIDR represents network ranges using prefix lengths. |
| 4 | C – 256 | A `/24` has 8 host bits, so 2^8 = 256 addresses. |
| 5 | C – 5 | Azure reserves five IPv4 addresses in each subnet. |
| 6 | C – 251 | 256 total addresses minus five reserved addresses. |
| 7 | A – 10.0.1.0/24 | This range is inside 10.0.0.0/16. |
| 8 | B – No | Subnet address ranges in a VNet must not overlap. |
| 9 | B – VM's network interface | A public IP can be associated with a VM NIC. |
| 10 | B – Network Security Group | NSGs filter network traffic using security rules. |
| 11 | B – Private IP and NSG restrictions | This reduces direct Internet exposure and controls internal access. |
| 12 | B – Explicit outbound Internet connectivity | NAT Gateway provides outbound connectivity using network address translation. |
| 13 | B – 16 network prefix bits | `/16` indicates that the first 16 bits identify the network range. |
| 14 | C – Disables default outbound access | A private subnet requires an explicit outbound method when Internet access is needed. |
| 15 | C – Public access depends on resource configuration | A subnet name does not make resources Internet-accessible. |

---


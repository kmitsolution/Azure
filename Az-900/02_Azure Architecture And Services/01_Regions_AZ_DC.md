
# AZ-900: Azure Architecture, Regions, Region Pairs, and Sovereign Regions AZ

## 1. Introduction

Microsoft Azure is a cloud computing platform that provides services for computing, storage, networking, databases, security, analytics, and application development.

Azure operates through a global infrastructure that allows organizations to deploy applications and store data in locations that meet their performance, availability, and compliance requirements.

In this lesson, we will cover:

- Azure global infrastructure
- Azure architecture
- Azure geographies
- Azure regions
- Availability Zones
- Region pairs
- Nonpaired regions
- Sovereign regions
- Practical scenarios
- AZ-900 practice questions

---

## 2. Azure Global Infrastructure

Azure global infrastructure consists of geographically distributed datacenters, regions, networking infrastructure, and other facilities that deliver cloud services.

The global infrastructure helps customers deploy applications close to users, improve availability, and meet data residency requirements.

### Azure Infrastructure Hierarchy

The following concepts help explain Azure's global infrastructure:

1. Geography
2. Region
3. Availability Zone
4. Datacenter

These terms are related but have different meanings.

### Example

Consider a company deploying an application in India.

- Geography: India
- Region: Central India
- Availability Zone: A separate physical location within Central India, where supported
- Datacenter: A facility containing servers, networking equipment, and storage infrastructure

**Important:** A region can contain multiple Availability Zones, and each Availability Zone consists of one or more physically separate datacenters. Not every Azure region supports Availability Zones.

---

## 3. What Is Azure Architecture?

Azure architecture describes how Azure infrastructure and services are organized and how customers use them to build cloud solutions.

An Azure solution can contain multiple components, such as:

- Virtual machines
- Virtual networks
- Storage accounts
- Azure SQL Database
- Azure App Service
- Azure Kubernetes Service (AKS)
- Azure Functions
- Azure Load Balancer
- Azure Front Door

These services can be deployed in one or more regions depending on the application's requirements.

### Example: Three-Tier Application Architecture

Suppose an organization wants to deploy an e-commerce application.

The architecture could include:

1. **Presentation tier:** A web application hosted on Azure App Service.
2. **Application tier:** An API hosted on App Service, Azure Functions, or AKS.
3. **Data tier:** Azure SQL Database or another suitable database service.
4. **Networking:** Azure Virtual Network and other networking services where required.
5. **Security:** Microsoft Entra ID, Azure RBAC, and appropriate network controls.
6. **Monitoring:** Azure Monitor and Application Insights.

The organization selects the Azure region and services based on latency, service availability, cost, compliance, and resilience requirements.

---

## 4. What Is an Azure Geography?

An Azure geography is a defined area of the world that contains one or more Azure regions.

Geographies are important for data residency, compliance, and service availability considerations.

### Examples

| Geography | Example Azure Regions |
|---|---|
| India | Central India, South India, West India |
| United States | East US, West US, Central US |
| Europe | West Europe, North Europe |
| Japan | Japan East, Japan West |
| Australia | Australia East, Australia Southeast |

The examples are illustrative, not a complete list.

### Why Are Geographies Important?

Geographies help organizations consider:

- Data residency requirements
- Regulatory and compliance requirements
- Geographic availability of Azure services
- Disaster recovery planning
- Business continuity requirements

### Example Scenario

A financial organization has a requirement to keep certain data within India.

The organization should evaluate eligible Azure services and deployment regions in India and verify the applicable data residency terms and service-specific behavior.

Choosing a region in India does not automatically guarantee that every type of data, including all service metadata or support data, will remain there under every circumstance. Check the relevant Microsoft documentation and contractual commitments.

---

## 5. What Is an Azure Region?

An Azure region is a specific geographic area containing Azure datacenters and the infrastructure used to deliver Azure services.

When creating an Azure resource, you often select a region in which to deploy it.

Examples of Azure regions include:

- Central India
- South India
- West India
- East US
- West US
- West Europe
- North Europe
- Southeast Asia
- Japan East

The availability of services and features differs between regions.

### Why Does Azure Have Multiple Regions?

Azure regions help organizations:

- Deploy applications closer to customers.
- Reduce network latency.
- Support regional disaster recovery.
- Meet data residency requirements.
- Distribute workloads geographically.
- Choose regions based on available services and pricing.

### Example Scenario

A company has customers throughout India.

It may choose an Azure region in India to reduce latency for local users and evaluate another suitable region for disaster recovery.

The final choice depends on service availability, latency testing, resilience requirements, cost, and data residency obligations.

### Important Considerations When Selecting a Region

Before selecting an Azure region, consider:

1. Is the required Azure service available?
2. Does the region support the required features and SKUs?
3. Are Availability Zones available for the required service?
4. What latency will users experience?
5. Does the deployment meet data residency requirements?
6. What are the regional pricing differences?
7. Which disaster recovery options are supported?

---

## 6. What Is an Availability Zone?

An Availability Zone is a physically separate location within an Azure region.

Availability Zones are designed to provide protection against failures affecting an individual datacenter or zone.

Zones have independent infrastructure, including power, cooling, and networking arrangements.

A region that supports Availability Zones may have multiple zones, commonly three or more depending on the region.

### Example

Suppose an application is deployed in Central India.

The application could distribute supported resources across multiple Availability Zones:

- Zone 1: Web application instance
- Zone 2: Another web application instance
- Zone 3: Additional instance or supporting resource, if supported

If one zone experiences an outage, resources in other zones may continue operating.

However, resilience is not automatic for every resource. The application architecture, data replication, traffic distribution, and service configuration must support the intended availability design.

### Benefits of Availability Zones

- Protection against certain datacenter-level failures
- Improved application availability
- Support for zone-redundant architectures
- Reduced dependence on a single physical location

**AZ-900 exam tip:** Availability Zones provide isolation within a region. They are different from Region Pairs, which involve separate Azure regions.

---

## 7. Azure Region Pairs

An Azure Region Pair is an association between two Azure regions used by certain Azure services for regional resilience and recovery capabilities.

For many traditional region pairs, the paired regions are located within the same geography. There are exceptions, so always verify the current region-pair documentation.

### Why Does Azure Use Region Pairs?

Region pairs can provide several benefits.

#### 7.1 Regional Disaster Recovery

A second region can be used as a recovery location if the primary region experiences a major outage.

The organization must configure the necessary replication, failover, and recovery procedures.

#### 7.2 Prioritized Recovery

For certain wide-scale Azure outages, Microsoft prioritizes recovery of one region in a pair.

This does not guarantee that every customer workload will automatically fail over or recover.

#### 7.3 Staggered Platform Updates

Azure staggers certain planned platform updates across paired regions to reduce the risk of both regions being affected by the same planned update at the same time.

#### 7.4 Data Residency Considerations

Many paired regions are located within the same geography, which can help organizations meet some data residency requirements.

However, data residency behavior depends on the service and its configuration. Do not assume all data is automatically replicated to the paired region.

---

## 8. Examples of Azure Region Pairs

Region pairings can change as Azure expands its infrastructure. Verify current pairings using Microsoft's official documentation.

Examples include:

| Azure Region | Paired Region |
|---|---|
| Central India | South India |
| East Asia | Southeast Asia |
| Japan East | Japan West |
| Australia East | Australia Southeast |
| UK South | UK West |
| West Europe | North Europe |
| East US | West US |
| Central US | East US 2 |

These are examples, not a complete list. Always consult the current Azure region-pair list before designing a solution.

### India Region Pair Example

Central India is paired with South India in Microsoft's published region list.

A company may deploy its primary application in Central India and design a recovery solution using South India.

The organization must determine which resources need replication, how traffic will be redirected, and how data consistency will be maintained.

---

## 9. Does Azure Automatically Replicate All Resources to a Paired Region?

No.

Having a paired region does not mean every resource is automatically replicated to the paired region.

Replication behavior depends on the Azure service and the configuration selected by the customer.

### Example

A company creates a virtual machine in Central India.

Creating the virtual machine does not automatically create a fully operational duplicate virtual machine in South India.

The company must design and configure an appropriate disaster recovery solution.

Depending on the workload, this may include:

- Replicating data
- Creating recovery infrastructure
- Configuring networking
- Setting up traffic redirection
- Establishing failover procedures
- Testing recovery regularly

**AZ-900 exam tip:** A region pair provides a regional resilience relationship, but application-level disaster recovery still requires appropriate service configuration and planning.

---

## 10. Paired Regions vs. Availability Zones

| Feature | Availability Zones | Region Pairs |
|---|---|---|
| Physical location | Separate locations within one region | Separate Azure regions |
| Primary purpose | Protect against certain datacenter or zone failures | Support regional resilience and recovery |
| Geographic separation | Within the same region | Across two regions |
| Typical use case | High availability within a region | Disaster recovery across regions |
| Replication | Depends on the service and architecture | Depends on the service and architecture |
| Automatic failover | Not guaranteed for every resource | Not guaranteed for every resource |

### Easy Way to Remember

- Availability Zones = separate physical locations within a region.
- Region Pairs = two separate Azure regions associated with each other.

---

## 11. What Are Nonpaired Regions?

Not every Azure region has a paired region.

A region without a designated pair is called a nonpaired region.

Azure has introduced many regions with Availability Zone support that do not have a formal region pair.

Nonpaired regions can still support highly resilient architectures.

Depending on the service, customers may be able to configure geo-replication or disaster recovery between other suitable regions.

### Example

Suppose a company deploys an application in a region that has no formal pair.

The company can evaluate another suitable region for disaster recovery and configure the required replication and recovery processes.

The selected recovery region should meet service availability, latency, compliance, and business continuity requirements.

**Important:** A region does not need a formal pair to support a multi-region solution.

---

## 12. What Are Sovereign Regions?

Sovereign regions are part of specialized cloud environments designed to address specific government, regulatory, operational, or data residency requirements.

They are distinct from the standard Azure public cloud.

These environments can have separate access controls, service availability, operational arrangements, and compliance commitments.

### Examples

#### 12.1 Azure Government

Azure Government is designed for eligible US government agencies and their authorized partners.

It provides a specialized cloud environment with requirements tailored to US government workloads.

#### 12.2 Azure Operated in China

Azure services in China are operated by a local provider under applicable Chinese requirements.

This environment is separate from the standard Azure global public cloud.

### Key Characteristics

Depending on the sovereign cloud environment, characteristics may include:

- Separate cloud infrastructure or operational boundaries
- Specific regulatory and compliance requirements
- Different service availability
- Separate identity, portal, or endpoint arrangements
- Specialized access and eligibility requirements

### Important Distinction

A sovereign cloud is not simply a normal Azure region with a different name.

It is a distinct cloud environment with specific operational and regulatory characteristics.

---

## 13. Public Azure vs. Sovereign Cloud

| Feature | Azure Public Cloud | Sovereign Cloud |
|---|---|---|
| Target users | General commercial and public-sector customers | Specific government or regulated customer groups |
| Infrastructure environment | Standard Azure public cloud | Specialized cloud environment |
| Compliance requirements | Supports many compliance offerings | Designed for specific additional regulatory or government requirements |
| Service availability | Depends on region and service | May differ from public Azure |
| Access | Standard Azure subscription and access model | May require eligibility and separate access arrangements |
| Example | Central India or West Europe | Azure Government or Azure operated in China |

Exact differences depend on the sovereign cloud and the services involved.

---

## 14. Practical Scenario: Designing a Resilient Application

### Business Requirement

An Indian e-commerce company wants to deploy an application that:

- Serves customers across India.
- Has high availability.
- Supports disaster recovery.
- Keeps regulated data within approved locations.

### Possible Architecture

1. Deploy the primary application in Central India.
2. Use Availability Zones where supported to improve regional high availability.
3. Evaluate South India as a disaster recovery region.
4. Configure database replication and recovery procedures.
5. Configure appropriate traffic routing and failover.
6. Monitor the application using Azure Monitor.
7. Test failover and recovery regularly.
8. Verify data residency and service availability requirements.

### Why This Architecture?

Availability Zones can protect against certain failures within Central India.

A separately configured deployment in South India can help protect against a wider regional outage.

These are different levels of resilience and should be designed together where required.

---

## 15. Important Azure CLI Command: List Available Regions

You can use Azure CLI to retrieve the Azure regions available to your subscription.

```bash
az account list-locations --output table
```

This command lists location information, including region names.

To retrieve a specific region's details, you can use:

```bash
az account list-locations \
  --query "[?name=='centralindia']" \
  --output table
```

The programmatic region name for Central India is `centralindia`.

### Azure PowerShell

You can also list locations using Azure PowerShell:

```powershell
Get-AzLocation
```

These commands help you identify region names for scripting and deployments. They do not guarantee that every Azure service or SKU is available in every listed region.

---

## 16. AZ-900 Exam Revision

Remember these points:

- Azure operates a global network of regions and datacenters.
- A geography is a defined area containing one or more Azure regions.
- An Azure region is a geographic area containing Azure datacenters.
- Availability Zones are physically separate locations within a region.
- Availability Zones help protect against certain zone-level failures.
- Region pairs associate two Azure regions for certain resilience and recovery capabilities.
- Central India and South India are an example of an Azure region pair.
- Region pairs do not automatically replicate every resource.
- Not every Azure region has a paired region.
- Nonpaired regions can still be used in multi-region architectures.
- Sovereign clouds are specialized environments designed for particular regulatory or government requirements.
- Azure Government serves eligible US government workloads.
- Azure in China is operated by a local provider.
- Service availability, pricing, zone support, and replication behavior vary by region and service.

---

## 17. Practice Quiz

Choose the correct answer for each question before checking the answer key.

### Question 1

What is an Azure region?

A. A collection of Azure subscriptions  
B. A geographic area containing Azure datacenters  
C. A type of Azure RBAC role  
D. A resource group containing virtual machines  

### Question 2

What is the main purpose of Availability Zones?

A. To organize Azure subscriptions  
B. To provide separate physical locations within a region for resilience  
C. To replace all disaster recovery planning  
D. To manage Azure billing  

### Question 3

Which statement best describes an Azure region pair?

A. Two virtual machines in the same resource group  
B. Two availability zones in one region  
C. Two Azure regions associated for certain resilience and recovery capabilities  
D. Two subscriptions in the same tenant  

### Question 4

Which of the following is an example of an Azure region pair?

A. Central India and South India  
B. Central India and a resource group  
C. A virtual network and a subnet  
D. Two Azure storage containers  

### Question 5

Does Azure automatically replicate every resource to its paired region?

A. Yes, every resource is replicated automatically.  
B. No, replication depends on the service and configuration.  
C. Yes, but only for virtual machines.  
D. No Azure service supports replication across regions.  

### Question 6

Which statement about nonpaired regions is correct?

A. They cannot host production applications.  
B. They cannot be used for disaster recovery.  
C. They do not have a formal paired region but can still support resilient architectures.  
D. They are available only in sovereign clouds.  

### Question 7

What is a sovereign cloud primarily designed to address?

A. Only lower storage costs  
B. Specialized government, regulatory, operational, or data residency requirements  
C. Only application development  
D. Only virtual machine scaling  

### Question 8

Which cloud environment is designed for eligible US government agencies and authorized partners?

A. Azure Government  
B. Central India  
C. West Europe  
D. Azure DevOps  

### Question 9

Which Azure command lists region locations available through the Azure CLI?

A. `az vm list`  
B. `az group list`  
C. `az account list-locations`  
D. `az storage account list`  

### Question 10

A company wants to protect its application from a datacenter-level failure and also prepare for a regional outage. Which approach is most appropriate?

A. Use tags only.  
B. Use Availability Zones where supported and configure a separate regional disaster recovery solution.  
C. Deploy everything in one availability zone without backups.  
D. Create a resource group in the same region and assume it provides disaster recovery.  

---

## 18. Quiz Answer Key with Explanations

1. **B — A geographic area containing Azure datacenters:** Azure regions are the locations where Azure services and resources can be deployed.
2. **B — Separate physical locations within a region for resilience:** Availability Zones help isolate workloads from certain physical location failures.
3. **C — Two Azure regions associated for certain resilience and recovery capabilities:** Region pairs are a regional relationship used by certain Azure services.
4. **A — Central India and South India:** These regions are listed as a region pair in Microsoft's published region information.
5. **B — Replication depends on the service and configuration:** A paired region does not automatically create a complete replica of every customer resource.
6. **C — They can still support resilient architectures:** Multi-region designs may use suitable nonpaired regions when supported by the services involved.
7. **B — Specialized government, regulatory, operational, or data residency requirements:** Sovereign clouds serve particular requirements that differ from standard public cloud environments.
8. **A — Azure Government:** Azure Government is designed for eligible US government agencies and authorized partners.
9. **C — `az account list-locations`:** This Azure CLI command lists Azure location information.
10. **B — Availability Zones plus a separate regional disaster recovery solution:** Zones address certain within-region failures, while regional disaster recovery addresses wider regional outages.

---

## 19. Official Microsoft Learning Resources

- [AZ-900 Microsoft Azure Fundamentals Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Azure Regions List](https://learn.microsoft.com/en-us/azure/reliability/regions-list)
- [Azure Region Pairs and Nonpaired Regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)
- [Azure Availability Zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Azure Government Documentation](https://learn.microsoft.com/en-us/azure/azure-government/)
- [Azure in China Documentation](https://learn.microsoft.com/en-us/azure/china/)

---

## Conclusion

Azure's global architecture enables organizations to deploy applications in suitable regions, use Availability Zones for within-region resilience, and design multi-region recovery solutions.

For the AZ-900 exam, remember the differences between **geographies, regions, Availability Zones, region pairs, nonpaired regions, and sovereign clouds**. Understand what each provides and why an organization might choose one architecture over another.

# **Azure Account Creation – Tenant, Primary Domain, Microsoft Entra ID and Subscription**

When you create a Microsoft Azure account, Microsoft establishes an identity and resource-management environment for you. Several important components are created or associated with your account, such as a **Microsoft Entra ID tenant, Tenant ID, Primary Domain, Azure Subscription, and subscription-level billing and access management**.

Let's understand these concepts step by step from an AZ-900 exam perspective.

## **1. What happens when we create an Azure account?**

When you sign up for Azure using a Microsoft account or a work/school account, you get access to an Azure environment.

Depending on the signup method and whether an organization already has a tenant, the setup may create a new Microsoft Entra ID tenant or associate your Azure subscription with an existing tenant.

The following are the important components:

<img src="https://github.com/kmitsolution/Azure/blob/main/images/Az900/az900-3.jpeg" width=500 height=500 />

| Component                 | Description                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| Microsoft Entra ID Tenant | A dedicated identity directory for managing users, groups, applications and authentication     |
| Tenant ID                 | A unique GUID that identifies your Entra ID tenant                                             |
| Primary Domain            | The initial domain associated with the tenant, usually ending in `.onmicrosoft.com`            |
| Azure Subscription        | A logical container for Azure resources, billing and access management                         |
| Subscription ID           | A unique GUID that identifies an Azure subscription                                            |
| Azure Resources           | Individual services such as Virtual Machines, Storage Accounts, Virtual Networks and Databases |
| Resource Groups           | Logical containers used to organize and manage Azure resources                                 |

Let's understand each one.

## **2. Microsoft Entra ID (formerly Azure Active Directory)**

**Microsoft Entra ID** is Microsoft's cloud-based identity and access management service.

Earlier, it was called **Azure Active Directory (Azure AD)**. Microsoft renamed Azure AD to Microsoft Entra ID in 2023.

It is responsible for managing identities and controlling access to applications and services.

### **What do we get in Microsoft Entra ID?**

When a tenant is created, it provides an identity directory in which you can manage:

- Users
- Groups
- Applications
- Service Principals
- Device identities
- Authentication
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)
- Conditional Access policies

### **Example**

Suppose you create an Azure tenant for your organization:

`kmittraining.onmicrosoft.com`

You can create users such as:

- admin\@kmittraining.onmicrosoft.com
- trainer\@kmittraining.onmicrosoft.com
- student\@kmittraining.onmicrosoft.com

These identities can be used to authenticate and access authorized applications and Azure resources.

**Important:** Microsoft Entra ID manages identities. It is not the same thing as an Azure Subscription.

## **3. What is a Tenant ID?**

A **Tenant ID** is a globally unique identifier (GUID) assigned to your Microsoft Entra ID tenant.

It uniquely identifies your organization's identity directory.

Example:

```
Tenant Name: KMIT Training
Tenant ID:   12345678-abcd-1234-abcd-123456789012
```

The above Tenant ID is only an illustrative example.

### **Why do we need a Tenant ID?**

The Tenant ID is used when:

- Configuring authentication with Microsoft Entra ID.
- Registering applications.
- Configuring service principals.
- Connecting applications to Azure.
- Configuring Azure CLI or SDK authentication.
- Integrating external applications with Microsoft Entra ID.

### **Where can we find the Tenant ID?**

1. Sign in to the Azure Portal.
2. Search for **Microsoft Entra ID**.
3. Open the Overview page.
4. Find the **Tenant ID** field.


## **4. What is a Primary Domain?**

When a new Microsoft Entra ID tenant is created, Microsoft provides an initial domain name.

This domain normally ends with:

```
.onmicrosoft.com
```

For example:

```
kmittraining.onmicrosoft.com
```

This is known as the tenant's initial or primary domain.

### **Why is the Primary Domain required?**

It provides a domain name that can be used to create user accounts within the tenant.

For example:

```
admin@kmittraining.onmicrosoft.com
trainer@kmittraining.onmicrosoft.com
student@kmittraining.onmicrosoft.com
```

These are examples of user principal names (UPNs).

### **Can we change the Primary Domain?**

The initial `.onmicrosoft.com` domain cannot simply be renamed or deleted.

However, you can add a custom domain that you own.

For example:

```
Initial Domain:
kmittraining.onmicrosoft.com

Custom Domain:
kmitcourses.com
```

After adding and verifying the custom domain, you can create users with addresses such as:

```
admin@kmitcourses.com
trainer@kmitcourses.com
```

The initial `.onmicrosoft.com` domain remains associated with the tenant.

**Remember for AZ-900:** A tenant can have multiple verified domains, but it has one initial `.onmicrosoft.com` domain.

## **5. What is an Azure Subscription?**

An Azure Subscription is a logical container that provides access to Azure services and establishes a billing and management boundary.

When you create Azure resources, they are associated with an Azure subscription.

For example, you may create:

- Virtual Machines
- Storage Accounts
- Virtual Networks
- Azure SQL Databases
- Kubernetes Services (AKS)

All these resources belong to a subscription.

### **Why do we need an Azure Subscription?**

**1. Billing Boundary**

Azure usage and charges are tracked against the subscription's billing arrangement.

**2. Access Boundary**

You can assign permissions to users and groups at the subscription level using Azure RBAC.

**3. Resource Organization**

You can organize Azure resources into resource groups within a subscription.

**4. Multiple Subscriptions**

An organization can create multiple subscriptions to separate environments, teams, projects or billing arrangements.

Example:

| Subscription     | Purpose                 |
| ---------------- | ----------------------- |
| KMIT-Development | Development environment |
| KMIT-Testing     | Testing environment     |
| KMIT-Production  | Production environment  |

### **Subscription ID**

Every Azure subscription has a unique Subscription ID.

Example:

```
Subscription Name: KMIT-Development

Subscription ID:
98765432-abcd-1234-abcd-123456789012
```

The Subscription ID is different from the Tenant ID.

## **6. Difference between Tenant ID and Subscription ID**

This is an important AZ-900 examination topic.

| Tenant ID                               | Subscription ID                                  |
| --------------------------------------- | ------------------------------------------------ |
| Identifies Microsoft Entra ID tenant    | Identifies Azure subscription                    |
| Related to identity management          | Related to Azure resource management and billing |
| Unique GUID                             | Unique GUID                                      |
| Contains users, groups and applications | Contains resource groups and Azure resources     |
| Managed through Microsoft Entra ID      | Managed through Azure subscription settings      |

**Simple example:**

Think of a Tenant as an organization's identity directory and a Subscription as a container for its Azure resources.

One tenant can be associated with multiple Azure subscriptions.

<img src="https://github.com/kmitsolution/Azure/blob/main/images/Az900/az900-2.png" width=500 height=500 />

## **7. What is the relationship between Tenant, Subscription, Resource Group and Resource?**

Let's understand the Azure hierarchy.

**Microsoft Entra ID Tenant**

Identity directory – Tenant ID and domains

**Azure Subscription**

Subscription ID – billing and access boundary

**Resource Group**

Logical grouping of Azure resources

**VM**

**Storage**

**VNet**

Note: The tenant and subscription relationship is not a simple parent-child resource hierarchy. A subscription trusts one Microsoft Entra tenant at a time, and one tenant can be associated with multiple subscriptions. Resource groups and resources belong to subscriptions.

## **8. Can one Tenant have multiple Subscriptions?**

Yes.

An organization can have one Microsoft Entra ID tenant and multiple Azure subscriptions.

For example:

```
KMIT Training Tenant
|
|-- Tenant ID: XXXXXXXX
|-- Primary Domain: kmittraining.onmicrosoft.com
|
|-- Subscription 1: Development
|     |-- Resource Group 1
|     |-- Resource Group 2
|
|-- Subscription 2: Testing
|     |-- Resource Group 1
|
|-- Subscription 3: Production
      |-- Resource Group 1
      |-- Resource Group 2
```

The same tenant can manage identities that are granted access to resources across all three subscriptions.

## **9. Where can we find these details in Azure Portal?**

After signing in to the Azure Portal, use these steps:

| Information     | Azure Portal Navigation                                          |
| --------------- | ---------------------------------------------------------------- |
| Tenant ID       | Microsoft Entra ID → Overview                                    |
| Primary Domain  | Microsoft Entra ID → Overview or Custom domain names             |
| Users           | Microsoft Entra ID → Users                                       |
| Groups          | Microsoft Entra ID → Groups                                      |
| Applications    | Microsoft Entra ID → App registrations                           |
| Subscription ID | Subscriptions → Select subscription → Overview                   |
| Resource Groups | Resource groups                                                  |
| Azure Resources | Search for the relevant Azure service or open its resource group |

Azure Portal: [Open Azure Portal](https://portal.azure.com/?utm_source=chatgpt.com).

## **10. AZ-900 Quick Revision**

| Term               | Remember                                               |
| ------------------ | ------------------------------------------------------ |
| Microsoft Entra ID | Cloud-based identity and access management             |
| Tenant             | Dedicated identity directory                           |
| Tenant ID          | Unique identifier of the tenant                        |
| Primary Domain     | Initial `.onmicrosoft.com` domain                      |
| Custom Domain      | Your organization's verified domain                    |
| Subscription       | Billing and resource-management boundary               |
| Subscription ID    | Unique identifier of subscription                      |
| Resource Group     | Logical container for Azure resources                  |
| Azure Resource     | Individual service such as VM, VNet or Storage Account |

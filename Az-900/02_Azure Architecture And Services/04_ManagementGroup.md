# Azure Management Groups and Azure Policy

## 1. Azure Management Groups

An **Azure Management Group** is a container that helps organizations manage multiple Azure subscriptions.

Management Groups provide centralized governance and management across subscriptions.

### Key Features

- Organize multiple Azure subscriptions.
- Apply Azure Policy across multiple subscriptions.
- Manage access using Azure RBAC.
- Implement organizational governance.
- Enforce common security and compliance requirements.

### Example

Consider an organization named KMIT Solutions Services that has three Azure subscriptions:

| Subscription | Purpose |
|---|---|
| KMIT-Development | Development environment |
| KMIT-Testing | Testing environment |
| KMIT-Production | Production environment |

Instead of configuring governance policies separately for each subscription, an administrator can create a Management Group and assign policies at that level.

The policies can then apply to all child subscriptions.

---

## 2. Azure Resource Hierarchy

Azure provides a hierarchical structure to organize and manage resources.

```text
Microsoft Entra ID Tenant
        |
        |
Management Group
        |
        |----------------------|
        |          |           |
   Subscription Subscription Subscription
   Development    Testing    Production
        |          |           |
   Resource     Resource    Resource
    Groups       Groups      Groups
        |          |           |
   Resources    Resources   Resources
```

### Hierarchy Explanation

| Level | Description |
|---|---|
| Microsoft Entra ID Tenant | Identity directory that manages users, groups and authentication |
| Management Group | Organizes multiple Azure subscriptions |
| Subscription | Billing and resource-management boundary |
| Resource Group | Logical container for Azure resources |
| Resource | Individual Azure service such as VM, Storage Account or Virtual Network |

**Important Points:**

- One Microsoft Entra ID tenant can have multiple Management Groups.
- One Management Group can contain multiple child Management Groups or subscriptions.
- A subscription belongs to one Management Group at a time.
- A subscription contains multiple Resource Groups.
- A Resource Group contains Azure resources.
- Azure Policy and RBAC assignments can be inherited by child scopes.

---

## 3. What is Azure Policy?

**Azure Policy** is a governance service that helps organizations enforce organizational standards and assess compliance across Azure resources.

Azure Policy can be used to:

- Restrict Azure resource locations.
- Require specific resource tags.
- Restrict certain resource types.
- Enforce security configurations.
- Audit non-compliant resources.
- Maintain organizational compliance.

### Important Azure Policy Components

| Component | Description |
|---|---|
| Policy Definition | Defines the rule that Azure resources must follow |
| Policy Assignment | Applies a policy definition to a particular scope |
| Policy Parameters | Allow values to be supplied when assigning a policy |
| Policy Effect | Defines what happens when a policy rule is evaluated |
| Compliance | Indicates whether resources comply with assigned policies |

### Common Azure Policy Effects

| Effect | Description |
|---|---|
| Deny | Prevents non-compliant resource operations |
| Audit | Identifies non-compliant resources without blocking deployment |
| Append | Adds specified fields to a resource request |
| Modify | Adds or updates resource properties |
| DeployIfNotExists | Deploys related resources or configurations when required conditions are not met |
| Disabled | Disables evaluation of the policy |

---

## 4. Practical Use Case: Restrict Azure Resource Locations

### Business Scenario

KMIT Solutions Services has three Azure subscriptions:

- Development
- Testing
- Production

The organization wants all Azure resources to be deployed only in approved Azure regions.

Approved regions:

- Central India
- South India

Developers must not deploy resources in other regions.

### Solution

Use Azure Policy with the built-in policy definition:

**Allowed locations**

### Implementation Steps

1. Sign in to the Azure Portal.
2. Search for **Policy**.
3. Open Azure Policy.
4. Select **Definitions**.
5. Search for `Allowed locations`.
6. Select the built-in policy definition.
7. Click **Assign**.
8. Select the KMIT Management Group as the assignment scope.
9. Configure the allowed locations:
   - Central India
   - South India
10. Provide an assignment name:

```text
KMIT-Allowed-Azure-Regions
```

11. Select **Review + Create**.
12. Click **Create**.

### Expected Result

| Resource Deployment | Result |
|---|---|
| VM in Central India | Allowed |
| Storage Account in South India | Allowed |
| VM in East US | Denied |
| SQL Database in West Europe | Denied |

The `Deny` effect prevents non-compliant deployment operations.

**Important:** A policy assigned at Management Group scope can apply to its child subscriptions and their resources. Existing resources are evaluated for compliance, but the policy does not automatically move or delete them.

---

## 5. Practical Use Case: Enforce Mandatory Tags

### Business Scenario

KMIT wants every Azure resource to contain two mandatory tags:

- Environment
- Department

Example:

| Resource | Environment | Department |
|---|---|---|
| Virtual Machine | Development | IT |
| Storage Account | Testing | Training |
| Azure SQL Database | Production | IT |

### Solution

Use the built-in Azure Policy:

**Require a tag on resources**

Assign this policy at the Management Group level.

If a developer attempts to create a resource without the required tag, the policy can deny the deployment.

Existing resources without the tag can be reported as non-compliant.

---

## 6. Why Assign Azure Policy at Management Group Level?

Consider an organization with 100 Azure subscriptions.

Without Management Groups, administrators may need to assign the same policy separately to each subscription.

With Management Groups, administrators can assign the policy once at the parent Management Group.

The assignment can be inherited by all applicable child subscriptions.

### Comparison

| Assignment Scope | Coverage |
|---|---|
| Resource Group | Resources within the selected Resource Group and applicable child scopes |
| Subscription | Resources within the selected Subscription |
| Management Group | Child Management Groups and subscriptions |
| Tenant Root Management Group | Applicable hierarchy under the tenant root |

---

## 7. Azure Management Groups vs Azure Subscriptions

| Management Groups | Subscriptions |
|---|---|
| Organize multiple subscriptions | Organize Azure resources through Resource Groups |
| Used for centralized governance | Used for billing and resource management |
| Can contain child Management Groups | Can contain multiple Resource Groups |
| Policies can be assigned at this scope | Policies can also be assigned at this scope |

---

## 8. AZ-900 Exam Important Points

1. Management Groups help organize multiple Azure subscriptions.
2. Azure Policy is used to enforce organizational standards.
3. Policies can be assigned at Management Group, Subscription and Resource Group scopes.
4. Policy assignments are inherited by applicable child scopes.
5. The Deny effect prevents non-compliant resource operations.
6. The Audit effect identifies non-compliant resources without blocking deployment.
7. Azure Policy can enforce resource locations and mandatory tags.
8. Management Groups support centralized governance across subscriptions.
9. A subscription can belong to only one Management Group at a time.
10. A Management Group can contain multiple subscriptions and nested Management Groups.

---

## 9. Practice Questions

### Question 1

An organization has 10 Azure subscriptions. The administrator wants to apply the same Azure Policy to all subscriptions. Which Azure component should be used?

A. Resource Group

B. Management Group

C. Virtual Network

D. Storage Account

### Question 2

Which Azure service helps enforce organizational standards and assess compliance?

A. Azure Monitor

B. Azure Advisor

C. Azure Policy

D. Azure DNS

### Question 3

An Azure Policy with the Deny effect is assigned to a Management Group. A developer attempts to deploy a resource in a prohibited region under a child subscription. What happens?

A. The deployment is denied.

B. The deployment is automatically moved.

C. The subscription is deleted.

D. The resource is automatically encrypted.

### Question 4

Which is the correct Azure resource hierarchy?

A. Subscription → Tenant → Resource → Management Group

B. Management Group → Subscription → Resource Group → Resource

C. Resource Group → Management Group → Subscription → Resource

D. Tenant → Resource Group → Management Group → Subscription

### Question 5

Which Azure Policy effect identifies non-compliant resources without blocking deployment?

A. Deny

B. Audit

C. Disabled

D. DeployIfNotExists

---

## 10. Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B. Management Group | Organizes multiple subscriptions and enables centralized governance. |
| 2 | C. Azure Policy | Enforces organizational standards and evaluates compliance. |
| 3 | A. The deployment is denied | The Deny effect blocks applicable non-compliant operations. |
| 4 | B. Management Group → Subscription → Resource Group → Resource | This is the Azure resource organization hierarchy. |
| 5 | B. Audit | Audit identifies non-compliance without blocking deployment. |

---

## Quick Revision

**Management Group:** Organizes multiple Azure subscriptions.

**Azure Policy:** Enforces organizational standards and compliance.

**Policy Definition:** Defines the governance rule.

**Policy Assignment:** Applies the policy to a scope.

**Deny:** Blocks non-compliant operations.

**Audit:** Reports non-compliance.

**Hierarchy:**

Management Group → Subscription → Resource Group → Resource

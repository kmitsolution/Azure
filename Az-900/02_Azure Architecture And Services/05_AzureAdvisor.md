# Azure Advisor

## 1. What is Azure Advisor?

**Azure Advisor** is a personalized recommendation service that helps organizations optimize their Azure resources.

It analyzes Azure resource configurations and usage and provides recommendations to improve:

- Cost
- Security
- Reliability
- Operational Excellence
- Performance Efficiency

Azure Advisor acts like an intelligent consultant that helps administrators optimize their Azure infrastructure.

### Key Features

- Provides personalized recommendations.
- Helps reduce Azure costs.
- Identifies opportunities to improve security.
- Helps improve resource availability and reliability.
- Recommends performance improvements.
- Helps follow Azure best practices.

---

## 2. Five Categories of Azure Advisor

Azure Advisor provides recommendations in five categories.

### 2.1 Cost

Helps identify opportunities to reduce Azure spending.

Examples:

- Identify underutilized Virtual Machines.
- Recommend resizing Virtual Machines.
- Identify unnecessary resource expenses.
- Recommend cost optimization opportunities.

**Example:**

An organization has deployed a Virtual Machine with 8 vCPUs, but its CPU utilization is consistently low.

Azure Advisor may recommend resizing the VM to a smaller size to reduce compute costs.

### 2.2 Security

Helps improve the security posture of Azure resources.

Examples:

- Identify security recommendations.
- Recommend enabling security features.
- Identify areas that require security improvements.

**Example:**

Azure Advisor may recommend reviewing security configurations or enabling additional security capabilities.

### 2.3 Reliability

Helps improve the availability and resilience of Azure workloads.

Examples:

- Identify opportunities to improve availability.
- Recommend configurations that improve workload resilience.
- Help identify reliability-related improvements.

**Example:**

An organization wants to improve the availability of its Azure workloads. Azure Advisor can provide recommendations to improve reliability.

### 2.4 Operational Excellence

Helps improve operational processes and resource management.

Examples:

- Identify configuration improvements.
- Recommend operational best practices.
- Improve resource management processes.

### 2.5 Performance Efficiency

Helps improve the performance of Azure workloads.

Examples:

- Identify resource bottlenecks.
- Recommend better resource configurations.
- Improve workload efficiency.

---

## 3. Practical Use Case: Reduce Azure VM Cost

### Business Scenario

KMIT Solutions Services has deployed a Virtual Machine in Azure.

Current configuration:

| Property | Value |
|---|---|
| VM Size | Standard D8s v5 |
| vCPUs | 8 |
| Memory | 32 GB |
| CPU Utilization | Consistently low |

The administrator notices that the VM is underutilized.

### Solution

Azure Advisor analyzes resource usage and may recommend resizing the Virtual Machine.

```text
Current Configuration
        |
        v
Standard D8s v5
8 vCPUs and 32 GB RAM
        |
        v
Azure Advisor analyzes usage
        |
        v
Identifies underutilization
        |
        v
Recommends a smaller VM size
        |
        v
Potential Cost Savings
```

**Important:** Azure Advisor provides recommendations. It does not automatically resize the Virtual Machine.

The administrator reviews the recommendation and decides whether to implement it.

---

## 4. How to Access Azure Advisor in Azure Portal

Follow these steps:

1. Sign in to the Azure Portal.
2. Search for `Advisor`.
3. Open Azure Advisor.
4. Select the required Azure subscription.
5. Review recommendations.
6. Select a recommendation category.
7. Open a recommendation to view its details.
8. Review the suggested action.
9. Implement the recommendation if appropriate.

Azure Portal: https://portal.azure.com/

---

## 5. Azure Advisor Quick Revision

| Feature | Azure Advisor |
|---|---|
| Service Type | Personalized recommendation service |
| Cost Optimization | Yes |
| Security Recommendations | Yes |
| Reliability Recommendations | Yes |
| Operational Excellence | Yes |
| Performance Efficiency | Yes |
| Automatically Changes Resources | No, recommendations require review and action |

### Five Azure Advisor Categories

1. Cost
2. Security
3. Reliability
4. Operational Excellence
5. Performance Efficiency

---

## 7. AZ-900 Exam Important Points

1. Azure Advisor provides personalized recommendations.
2. It helps optimize Azure resources.
3. It provides recommendations across five categories.
4. Cost recommendations help reduce Azure spending.
5. Security recommendations help improve security posture.
6. Reliability recommendations help improve availability and resilience.
7. Operational Excellence recommendations help improve operational processes.
8. Performance Efficiency recommendations help improve workload performance.
9. Azure Advisor does not automatically implement recommendations.
10. Administrators review and decide whether to implement recommendations.

---

## 8. Practice Questions

### Question 1

Which Azure service provides personalized recommendations to optimize Azure resources?

A. Azure Monitor

B. Azure Advisor

C. Azure Service Health

D. Azure Policy

### Question 2

You want to identify underutilized Virtual Machines and reduce Azure spending. Which service should you use?

A. Azure Advisor

B. Azure DNS

C. Azure Firewall

D. Azure Service Health

### Question 3

Which Azure Advisor category focuses on improving workload availability and resilience?

A. Cost

B. Performance Efficiency

C. Reliability

D. Operational Excellence

### Question 4

Which Azure service provides information about planned maintenance and service outages?

A. Azure Advisor

B. Azure Monitor

C. Azure Service Health

D. Azure Policy

### Question 5

An organization wants to identify recommendations to improve the performance of its Azure workloads. Which Azure Advisor category should it review?

A. Cost

B. Security

C. Performance Efficiency

D. Reliability

---

## 9. Answers with Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B. Azure Advisor | Provides personalized recommendations to optimize Azure resources. |
| 2 | A. Azure Advisor | Identifies cost optimization opportunities, including underutilized VMs. |
| 3 | C. Reliability | Focuses on availability and resilience. |
| 4 | C. Azure Service Health | Provides information about service issues and planned maintenance. |
| 5 | C. Performance Efficiency | Provides recommendations to improve workload performance. |

---

## Quick Revision

**Azure Advisor:** Personalized recommendations for Azure resource optimization.

**Cost:** Reduce Azure spending.

**Security:** Improve security posture.

**Reliability:** Improve availability and resilience.

**Operational Excellence:** Improve operational processes.

**Performance Efficiency:** Improve workload performance.

**Azure Monitor:** Monitoring metrics, logs and resource health.

**Azure Service Health:** Azure service issues and planned maintenance.

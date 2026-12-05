# Azure Compute Services

## 1. Introduction

Azure provides different compute services to run applications and workloads.

The three important compute types for the AZ-900 examination are:

1. Virtual Machines (VMs)
2. Containers
3. Azure Functions

The main difference is how applications are deployed, executed and managed.

---

## 2. Virtual Machines (VMs)

An **Azure Virtual Machine** is a virtualized computer running in Azure.

It provides virtualized hardware resources:

- CPU
- Memory (RAM)
- Storage
- Network interfaces
- Operating System (Windows or Linux)

You can install and configure applications, databases, web servers and other software inside a VM.

### Example

Suppose KMIT wants to host a web application that requires:

- Windows Server
- IIS Web Server
- .NET Application
- SQL Server client tools

You can create an Azure Windows VM and install the required software.

### Characteristics

- Based on Infrastructure as a Service (IaaS).
- You manage the guest operating system.
- You manage application installation and configuration.
- You have greater control over infrastructure.
- You are responsible for OS updates and patching.
- Suitable for legacy applications and workloads requiring OS-level control.

### Azure VM Services

- Azure Virtual Machines
- Azure Virtual Machine Scale Sets (VMSS)

---

## 3. Containers

A **Container** is a lightweight, portable and isolated environment used to run applications.

Unlike Virtual Machines, containers share the host operating system kernel instead of running a separate guest operating system for every container.

A container packages:

- Application code
- Runtime
- Libraries
- Dependencies
- Configuration

### Example

Suppose you have developed a Python application.

It requires:

- Python 3.12
- Flask
- Required Python libraries
- Application code

You package everything into a Docker image.

Now you can run the same container on your laptop, a Linux server or Azure.

### Characteristics

- Lightweight compared to Virtual Machines.
- Generally faster startup.
- Portable across supported container environments.
- Multiple containers can share the host OS kernel.
- Application dependencies are packaged with the application.
- Useful for microservices and modern application architectures.

### Azure Container Services

| Azure Service                   | Purpose                                                                     |
| ------------------------------- | --------------------------------------------------------------------------- |
| Azure Container Instances (ACI) | Run containers without managing virtual machines or container orchestration |
| Azure Kubernetes Service (AKS)  | Managed Kubernetes service for orchestrating containers                     |
| Azure Container Apps            | Run containerized applications using a managed application platform         |

**Important:** Containers do not normally require a separate guest OS for every application container.

---

## 4. Azure Functions

**Azure Functions** is an event-driven, serverless compute service.

It allows you to execute code without managing the underlying server infrastructure.

You write a function, configure a trigger, and Azure executes the function when the event occurs.

### Example

Suppose KMIT receives a student registration through an online form.

You want to send an automatic confirmation email whenever a new registration is received.

You can create an Azure Function.

```
Student Registration
        |
        v
Registration Event
        |
        v
Azure Function Trigger
        |
        v
Execute Function Code
        |
        v
Send Confirmation Email
```

### Common Azure Functions Triggers

| Trigger           | Example                                            |
| ----------------- | -------------------------------------------------- |
| HTTP Trigger      | Execute function when an HTTP request arrives      |
| Timer Trigger     | Execute function on a schedule                     |
| Blob Trigger      | Execute function when a blob is created or updated |
| Queue Trigger     | Execute function when a message arrives in a queue |
| Event Hub Trigger | Execute function when events arrive in Event Hubs  |

### Characteristics

- Serverless computing.
- Event-driven execution.
- No need to manage the underlying server infrastructure.
- Supports automatic scaling depending on the hosting plan.
- Consumption-based billing is available with applicable hosting plans.
- Suitable for background tasks, automation and event processing.

**Important:** Serverless does not mean there are no servers. It means Microsoft manages the underlying infrastructure.

---

## 5. Comparison: Virtual Machines vs Containers vs Functions

This is an important AZ-900 examination topic.

| Feature       | Virtual Machines                   | Containers                                    | Azure Functions                                           |
| ------------- | ---------------------------------- | --------------------------------------------- | --------------------------------------------------------- |
| Compute Type  | Virtualized computer               | Application container                         | Serverless code execution                                 |
| OS Management | Customer manages guest OS          | Depends on container hosting environment      | Microsoft manages underlying infrastructure               |
| Guest OS      | Separate guest OS per VM           | No separate guest OS per container            | No OS management by developer                             |
| Startup       | Generally slower                   | Generally faster                              | Trigger-based execution                                   |
| Portability   | Depends on VM configuration        | Highly portable                               | Function code deployable to supported hosts               |
| Scaling       | VM scaling or VMSS                 | Container scaling/orchestration               | Depends on hosting plan and configuration                 |
| Billing       | VM size and running time           | Depends on hosting service and resource usage | Depends on hosting plan and execution/allocated resources |
| Best Use Case | Legacy applications and OS control | Microservices and containerized applications  | Event-driven tasks and automation                         |

---

## 6. Infrastructure Management Comparison

### Virtual Machine

You have more control and more responsibility.

```
Application
    |
Runtime and Libraries
    |
Guest Operating System
    |
Virtual Machine Infrastructure
```

### Container

Package the application and its dependencies.

```
Application + Dependencies
    |
Container Runtime
    |
Shared Host Operating System Kernel
```

### Azure Functions

Focus on writing and executing code.

```
Function Code
    |
Trigger / Event
    |
Azure Functions Runtime
    |
Azure Managed Infrastructure
```

---

## 7. Real-World Use Cases

| Scenario                                                        | Recommended Compute | Reason                         |
| --------------------------------------------------------------- | ------------------- | ------------------------------ |
| Host a legacy Windows application requiring OS configuration    | Virtual Machine     | Full OS-level control          |
| Run a Dockerized Java microservice                              | Container           | Portable application packaging |
| Run multiple containers with orchestration                      | AKS                 | Kubernetes orchestration       |
| Execute code when a file is uploaded to Blob Storage            | Azure Functions     | Event-driven execution         |
| Run a task every day at midnight                                | Azure Functions     | Timer Trigger                  |
| Host an application requiring custom Linux kernel configuration | Virtual Machine     | Greater OS-level control       |

---

## 8. AZ-900 Exam Important Points

1. Azure Virtual Machines provide Infrastructure as a Service (IaaS).
2. Virtual Machines provide control over the guest operating system.
3. Containers are lightweight compared to Virtual Machines.
4. Containers share the host operating system kernel.
5. Docker is commonly used to build and run containers.
6. Azure Container Instances runs containers without requiring you to manage the underlying VMs.
7. Azure Kubernetes Service provides managed Kubernetes orchestration.
8. Azure Functions is a serverless compute service.
9. Azure Functions supports event-driven execution.
10. HTTP, Timer, Blob and Queue are examples of Azure Functions triggers.
11. Serverless does not mean physical servers do not exist.
12. Azure Functions can use consumption-based billing, depending on the hosting plan.

---

## 9. Practice Questions

### Question 1

You need complete control over the operating system running your application. Which Azure compute service should you choose?

A. Azure Functions

B. Azure Virtual Machines

C. Azure Container Instances

D. Azure Logic Apps

### Question 2

Which compute technology allows multiple isolated applications to share the host operating system kernel?

A. Virtual Machines

B. Containers

C. Azure Functions

D. Physical Servers

### Question 3

You want to execute code whenever a file is uploaded to Azure Blob Storage. Which service is most suitable?

A. Azure Virtual Machines

B. Azure Kubernetes Service

C. Azure Functions

D. Azure Virtual Network

### Question 4

Which Azure service provides managed Kubernetes orchestration?

A. Azure Container Instances

B. Azure Kubernetes Service

C. Azure Functions

D. Azure Virtual Machines

### Question 5

What does serverless computing mean?

A. No servers exist.

B. The application runs without an operating system.

C. The cloud provider manages the underlying infrastructure.

D. Applications cannot scale.

### Question 6

You need to execute a piece of code every day at midnight. Which Azure Functions trigger should you use?

A. HTTP Trigger

B. Blob Trigger

C. Timer Trigger

D. Queue Trigger

---

## 10. Answers with Explanations

| Question | Correct Answer                                              | Explanation                                                                                     |
| -------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1        | B. Azure Virtual Machines                                   | Provides control over the guest operating system.                                               |
| 2        | B. Containers                                               | Containers share the host OS kernel rather than running a separate guest OS for each container. |
| 3        | C. Azure Functions                                          | Supports Blob Storage triggers for event-driven execution.                                      |
| 4        | B. Azure Kubernetes Service                                 | AKS is Microsoft's managed Kubernetes service.                                                  |
| 5        | C. The cloud provider manages the underlying infrastructure | Serverless means infrastructure management is handled by the cloud provider.                    |
| 6        | C. Timer Trigger                                            | Executes a function according to a configured schedule.                                         |

---

## 11. Quick Revision

| Compute Type    | Remember                                                      |
| --------------- | ------------------------------------------------------------- |
| Virtual Machine | Complete virtual computer; customer manages guest OS          |
| Container       | Packaged application with dependencies; shares host OS kernel |
| Azure Functions | Serverless, event-driven code execution                       |

### AZ-900 Memory Trick

- **VM = Complete Computer**
- **Container = Packaged Application**
- **Function = Event-Driven Code Execution**


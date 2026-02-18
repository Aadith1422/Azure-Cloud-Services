#  Introduction to Microsoft Azure Services

------------------------------------------------------------------------

# 🔹 Azure Virtual Machines (VM)

##  Purpose

Azure Virtual Machines provide on-demand virtual servers in the cloud to
run applications.

##  How It Works

-   Choose VM size (CPU, RAM, Storage)
-   Select OS (Linux/Windows)
-   Deploy inside a Virtual Network (VNet)
-   Scale vertically (resize) or horizontally (VM Scale Sets)

##  Key Features

-   Full OS control
-   Auto-scaling support
-   Pay-as-you-go pricing
-   Integration with Azure Monitor

##  Use Cases

-   Web servers
-   Application servers
-   Development & testing
-   Legacy workload migration

##  Security Best Practices

-   Use Managed Identities instead of storing credentials
-   Restrict access using Network Security Groups (NSG)
-   Disable password login; use SSH keys
-   Enable Azure Disk Encryption
-   Place VMs in private subnets
-   Enable Microsoft Defender for Cloud
-   Regular OS patching

------------------------------------------------------------------------

# 🔹 Azure Kubernetes Service (AKS)

##  Purpose

AKS is a managed Kubernetes service for container orchestration.

##  How It Works

-   Azure manages control plane
-   Worker nodes run containers
-   Integrates with Azure AD & VNet

##  Key Features

-   Fully managed Kubernetes
-   Auto-scaling node pools
-   CI/CD integration
-   Cloud-native application support

##  Use Cases

-   Microservices architecture
-   Enterprise container deployments
-   DevOps pipelines

##  Security Best Practices

-   Enable Azure AD integration
-   Use RBAC
-   Apply Network Policies
-   Store secrets in Azure Key Vault
-   Enable audit logging
-   Use Managed Identities

------------------------------------------------------------------------

# 🔹 Azure App Service

##  Purpose

Platform-as-a-Service (PaaS) for hosting web apps and APIs.

##  How It Works

-   Deploy application code
-   Automatic scaling
-   Built-in CI/CD support

##  Key Features

-   No server management
-   Auto-scaling
-   Built-in SSL
-   Deployment slots

##  Use Cases

-   Web applications
-   REST APIs
-   Backend services

##  Security Best Practices

-   Enforce HTTPS only
-   Enable authentication/authorization
-   Use Managed Identity
-   Restrict inbound IP access
-   Enable logging and monitoring

------------------------------------------------------------------------

# 🔹 Azure Virtual Network (VNet)

##  Purpose

Provides an isolated private network within Azure.

##  How It Works

-   Define IP address ranges
-   Create subnets
-   Configure route tables & gateways

##  Key Features

-   Network isolation
-   Hybrid connectivity
-   Private communication

##  Use Cases

-   Secure backend infrastructure
-   Hybrid cloud setups
-   Environment segmentation

##  Security Best Practices

-   Use private subnets for databases
-   Minimize public IP usage
-   Use NSG + Azure Firewall
-   Enable VNet Flow Logs
-   Separate Prod/Dev/Test environments

------------------------------------------------------------------------

# 🔹 Network Security Groups (NSG)

##  Purpose

Acts as a virtual firewall for Azure resources.

##  How It Works

-   Define inbound & outbound rules
-   Rules based on IP, port & protocol
-   Applied to subnets or network interfaces

##  Use Cases

-   Restrict VM access
-   Control internal communication
-   Protect application ports

##  Security Best Practices

-   Apply least privilege principle
-   Avoid 0.0.0.0/0 when possible
-   Separate rules per application tier
-   Audit rules regularly
-   Never expose management ports publicly

------------------------------------------------------------------------

# 🔹 Azure DNS

##  Purpose

DNS hosting and domain resolution service.

##  Use Cases

-   Domain management
-   Internal service discovery
-   Hybrid cloud DNS

##  Security Best Practices

-   Restrict access using Azure RBAC
-   Enable logging
-   Protect DNS records from unauthorized changes

------------------------------------------------------------------------

# 🔹 Azure Load Balancer & Application Gateway

##  Purpose

Distributes traffic across multiple resources.

##  Types

-   Azure Load Balancer (Layer 4)
-   Azure Application Gateway (Layer 7 with WAF)

##  Key Features

-   High availability
-   Health probes
-   SSL termination

##  Use Cases

-   Web applications
-   Microservices
-   Highly available systems

##  Security Best Practices

-   Use HTTPS only
-   Enable WAF
-   Restrict backend access
-   Enable access logs

------------------------------------------------------------------------

# 🔹 Azure Blob Storage

##  Purpose

Object storage service for files and data.

##  Key Features

-   High durability
-   Scalable storage
-   Encryption at rest

##  Use Cases

-   Backups
-   Log storage
-   Static website hosting
-   Data lakes

##  Security Best Practices

-   Disable public access
-   Enable encryption
-   Use SAS tokens carefully
-   Enable versioning
-   Enable logging & monitoring

------------------------------------------------------------------------

# 🔹 Azure Monitor & Log Analytics

##  Purpose

Monitoring and logging service.

##  How It Works

-   Collects logs & metrics
-   Query using KQL

##  Use Cases

-   Security monitoring
-   Performance monitoring
-   Incident investigation

##  Security Best Practices

-   Restrict workspace access
-   Enable diagnostic logs
-   Configure alerts

------------------------------------------------------------------------

# 🔹 Microsoft Entra ID (Azure AD)

##  Purpose

Identity and access management service.

##  Key Concepts

-   Users & Groups
-   RBAC
-   Conditional Access
-   Roles

##  Use Cases

-   Secure login
-   SSO
-   Identity governance

##  Security Best Practices

-   Enable MFA
-   Use Conditional Access policies
-   Apply least privilege
-   Monitor risky sign-ins
-   Use Privileged Identity Management (PIM)

------------------------------------------------------------------------

# 🔹 Azure Functions

##  Purpose

Serverless compute service.

##  How It Works

-   Triggered by events
-   Automatically scales
-   Pay per execution

##  Use Cases

-   Automation
-   Event-driven workflows
-   Security alert handling

##  Security Best Practices

-   Use Managed Identity
-   Restrict network access
-   Store secrets in Key Vault
-   Enable logging & monitoring

------------------------------------------------------------------------

#  Azure Architecture Flow

Typical cloud workflow:

1.  Azure DNS routes traffic\
2.  Application Gateway/WAF filters requests\
3.  Load Balancer distributes traffic\
4.  VM / AKS / App Service runs application\
5.  Entra ID controls access\
6.  Blob Storage stores files & logs\
7.  Log Analytics analyzes logs\
8.  Azure Functions automate responses

------------------------------------------------------------------------

#  Azure Service Integration Overview

#  Typical Azure Architecture Flow

A common production architecture follows this flow:

1. **Azure DNS** routes user requests to the application.
2. **Azure Application Gateway (WAF enabled)** filters malicious traffic.
3. **Azure Load Balancer** distributes traffic across backend resources.
4. **Azure Virtual Machines / AKS / App Service** process application logic.
5. **Microsoft Entra ID (Azure AD)** controls identity and access.
6. **Azure Blob Storage** stores static files, logs, and backups.
7. **Azure Monitor & Log Analytics** collects and analyzes logs.
8. **Azure Functions** automate event-driven responses.

---

#  Security Integration Flow

Security is embedded at every layer:

- **Identity Layer**
  - Microsoft Entra ID provides authentication
  - Role-Based Access Control (RBAC) enforces least privilege
  - MFA & Conditional Access protect user accounts

- **Network Layer**
  - Azure Virtual Network (VNet) isolates resources
  - Network Security Groups (NSG) restrict traffic
  - Azure Firewall protects perimeter
  - Private subnets secure backend resources

- **Application Layer**
  - Application Gateway with WAF filters HTTP/HTTPS attacks
  - HTTPS enforced end-to-end
  - Secrets stored in Azure Key Vault

- **Monitoring Layer**
  - Azure Monitor collects metrics
  - Log Analytics enables KQL-based investigation
  - Alerts trigger automated responses using Azure Functions

---

#  Example Use Case: Secure Web Application Deployment

### Step-by-Step Integration:

1. User enters domain name → Resolved by **Azure DNS**
2. Traffic reaches **Application Gateway (WAF)**  
   - Blocks SQL Injection, XSS, bots
3. Gateway forwards traffic to **Load Balancer**
4. Load Balancer distributes to:
   - Azure VM instances  
   - OR AKS cluster  
   - OR Azure App Service
5. Application stores logs in **Blob Storage**
6. Logs are analyzed using **Log Analytics**
7. Suspicious activity triggers:
   - Alert in Azure Monitor
   - Automated action via Azure Functions

---



------------------------------------------------------------------------
#  Suspicious IP Detection Automation using Azure Functions & Logic Apps

------------------------------------------------------------------------

##  Project Overview

This project demonstrates a **Security Operations Center (SOC)
automation workflow** built using Microsoft Azure serverless services.

The system automatically checks the reputation of an IP address using
the **VirusTotal Threat Intelligence API** and triggers an alert if the
IP is identified as malicious.

The automation is implemented using:

-   Azure Functions (Python)
-   Azure Logic Apps
-   VirusTotal API
-   Application Insights
-   Azure Storage Account

This project simulates a real-world SOC playbook used in incident
response and threat detection workflows.

------------------------------------------------------------------------

#  Objective

To design and implement a cloud-native SOC automation workflow that:

-   Accepts an IP address via HTTP request
-   Checks IP reputation using VirusTotal API
-   Extracts malicious detection count
-   Automatically triggers an email alert if the IP is malicious
-   Logs execution details for monitoring and analysis

------------------------------------------------------------------------

# 🏗 Architecture Overview

##  Architecture Flow

User / SIEM Alert\
⬇\
Logic App (HTTP Trigger)\
⬇\
Azure Function (CheckIP)\
⬇\
VirusTotal API\
⬇\
Return Malicious Count\
⬇\
Condition Check\
⬇\
Send Email Alert (if malicious)

------------------------------------------------------------------------

##  Architecture Components

  Component                 Purpose
  ------------------------- ---------------------------------------
  Azure Function (Python)   Contains IP reputation checking logic
  VirusTotal API            Provides threat intelligence data
  Azure Storage Account     Required backend for Function App
  Application Insights      Monitoring and logging
  Azure Logic App           Workflow orchestration
  HTTP Trigger              Entry point for workflow
  Condition Block           Checks malicious count
  Email Connector           Sends automated alert

------------------------------------------------------------------------

#  Theory

## 🔹 Serverless Computing in Azure

Serverless architecture allows applications to run without managing
servers. Azure automatically:

-   Provisions infrastructure
-   Scales applications
-   Manages availability
-   Bills only for execution time

------------------------------------------------------------------------

## 🔹 Azure Functions

Azure Functions is an event-driven compute service that:

-   Runs code in response to triggers
-   Supports multiple runtimes (Python, Node.js, etc.)
-   Automatically scales
-   Integrates with other Azure services

------------------------------------------------------------------------

## 🔹 Azure Logic Apps

Azure Logic Apps enables:

-   Workflow automation
-   Integration between services
-   Conditional logic execution
-   Playbook-style SOC automation

------------------------------------------------------------------------

## 🔹 VirusTotal API

VirusTotal provides threat intelligence by:

-   Aggregating results from multiple antivirus engines
-   Providing malicious detection counts
-   Allowing IP/domain reputation lookups

Endpoint used:

https://www.virustotal.com/api/v3/ip_addresses/{ip}

------------------------------------------------------------------------

#  Implementation Steps

------------------------------------------------------------------------

## 1️⃣ Resource Group Creation

Created a dedicated resource group for project isolation.

``` bash
az group create --name SuspiciousIP-RG --location centralindia
```

📸 Screenshot Placeholder:\
![Resource Group Creation](screenshots/resource-group.png)

------------------------------------------------------------------------

## 2️⃣ Storage Account Creation

Storage account created for Function App backend.

``` bash
az storage account create \
--name suspiciousipstorage12345 \
--location centralindia \
--resource-group SuspiciousIP-RG \
--sku Standard_LRS
```

📸 Screenshot Placeholder:\
![Storage Account Creation](screenshots/storage-account.png)

------------------------------------------------------------------------

## 3️⃣ Azure Function App Creation

Created Linux-based Function App with Python runtime.

``` bash
az functionapp create \
--resource-group SuspiciousIP-RG \
--consumption-plan-location centralindia \
--runtime python \
--runtime-version 3.10 \
--functions-version 4 \
--name suspiciousipfunction12345 \
--storage-account suspiciousipstorage12345 \
--os-type Linux
```

📸 Screenshot Placeholder:\
![Function App Creation](screenshots/function-app.png)

------------------------------------------------------------------------

## 4️⃣ Local Function Development

### Steps Performed:

-   Initialized Python Function project
-   Created HTTP Trigger function: `CheckIP`
-   Set Authorization Level: Anonymous
-   Installed required dependencies (`requests`)
-   Configured VirusTotal API Key using environment variable

------------------------------------------------------------------------

## 🔎 Core Function Logic

### Input Format:

``` json
{
  "ip": "8.8.8.8"
}
```

### Python Logic Summary:

-   Receive HTTP request
-   Extract IP address
-   Send GET request to VirusTotal API
-   Parse response JSON
-   Extract `malicious` count
-   Return structured JSON output

### Sample Response:

``` json
{
  "ip": "8.8.8.8",
  "malicious_reports": 0
}
```

📸 Screenshot Placeholder:\
![Function Code](screenshots/function-code.png)

------------------------------------------------------------------------

## 5️⃣ Azure Logic App Workflow

### Trigger:

**When an HTTP request is received**

### Action 1:

HTTP POST → Azure Function endpoint

### Action 2:

Condition check:

body('HTTP')?\['malicious_reports'\] \> 0

### If True:

Send Email Alert

📸 Screenshot Placeholder:\
![Logic App Workflow](screenshots/logic-app-workflow.png)

------------------------------------------------------------------------

#  Testing

Tested using curl:

``` bash
curl -X POST "<LogicApp-HTTP-Trigger-URL>" \
-H "Content-Type: application/json" \
-d '{"ip":"8.8.8.8"}'
```

### Test Scenarios:

  IP Address           Expected Result
  -------------------- -----------------------
  8.8.8.8              No alert
  Known malicious IP   Email alert triggered

📸 Screenshot Placeholder:\
![Test Execution](screenshots/test-execution.png)

------------------------------------------------------------------------



#  Outcome

✔ Automated IP reputation checking\
✔ Real-time SOC alerting\
✔ Serverless cloud-native architecture\
✔ Integrated threat intelligence\
✔ Fully functional Logic App playbook

The workflow successfully detects malicious IP addresses and triggers
automated alerts.

------------------------------------------------------------------------

#  Real-World SOC Use Case

This automation can be integrated into:

-   SIEM alert pipelines
-   Firewall log analysis
-   IDS/IPS detection systems
-   Threat hunting workflows
-   Incident response automation

Example Use Case:

1.  SIEM detects suspicious login attempt.
2.  Extract source IP.
3.  Call Logic App endpoint.
4.  Automatically check VirusTotal.
5.  Alert SOC analyst if malicious.

------------------------------------------------------------------------

#  Result

The Suspicious IP Detection system was successfully implemented using:

-   Azure Functions
-   Azure Logic Apps
-   VirusTotal API
-   Application Insights

The automation workflow executed correctly and demonstrated real-world
SOC orchestration capabilities.

------------------------------------------------------------------------


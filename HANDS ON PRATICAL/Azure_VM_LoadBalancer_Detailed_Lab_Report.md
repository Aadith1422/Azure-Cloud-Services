# Microsoft Azure Virtual Machines & Load Balancer -- Hands-On Lab

This repository documents a **complete hands-on implementation of
Microsoft Azure infrastructure** using:

-   Azure Virtual Machines (VM-1 & VM-2)
-   Azure Virtual Network (VNet)
-   Subnets
-   Network Security Groups (NSG)
-   Public IP Addresses
-   Azure Standard Load Balancer
-   Health Probes
-   Load Balancing Rules


------------------------------------------------------------------------

#  Aim

To design and deploy a secure, scalable, and highly available web
application architecture on Microsoft Azure using Virtual Machines and
Azure Load Balancer.

------------------------------------------------------------------------

#  Objectives

-   Create a Virtual Network (VNet) with custom address space\
-   Configure public subnets\
-   Deploy two Linux virtual machines\
-   Configure SSH access securely\
-   Install and configure Apache Web Server\
-   Create and configure Network Security Group (NSG) rules\
-   Create and configure Azure Standard Load Balancer\
-   Configure Backend Pool, Health Probe, and Load Balancing Rule\
-   Verify high availability through Load Balancer Public IP

------------------------------------------------------------------------

#  Azure Services Used

-   **Azure Virtual Machines** -- Compute instances\
-   **Azure Virtual Network (VNet)** -- Private network isolation\
-   **Subnets** -- Network segmentation\
-   **Network Security Group (NSG)** -- Layer 4 firewall\
-   **Public IP Address** -- Internet connectivity\
-   **Azure Standard Load Balancer** -- Traffic distribution\
-   **Health Probe** -- Backend health monitoring\
-   **Backend Pool** -- VM grouping for traffic distribution

------------------------------------------------------------------------

#  Architecture Overview

    User (Browser)
            ↓
    Azure Load Balancer (Public IP)
            ↓
    Backend Pool
       ↓           ↓
     VM-1        VM-2
     (Apache)    (Apache)
            ↓
    Azure Virtual Network (10.0.0.0/16)

------------------------------------------------------------------------

#  Lab Environment Details

-   Region: Central India\
-   Address Space: 10.0.0.0/16\
-   Subnet: Public-Subnet-1 (10.0.1.0/24)\
-   OS: Ubuntu 24.04 LTS\
-   VM Size: Standard B2ats v2\
-   Protocol Used: HTTP (Port 80)

------------------------------------------------------------------------

#  Step-by-Step Procedure

------------------------------------------------------------------------

## Step 1: Create Resource Group

-   Resource Group Name: RG-Azure-Lab\
-   Region: Central India

📸 Screenshot 1\
*Caption:* Resource group created successfully\
![Resource Group](screenshots/resource-group.png)


------------------------------------------------------------------------

## Step 2: Create Virtual Network

-   Name: Lab-VNet\
-   Address Space: 10.0.0.0/16

📸 Screenshot 2\
*Caption:* Virtual Network configuration overview\
![Virtual Network Overview](screenshots/vnet-overview.png)


------------------------------------------------------------------------

## Step 3: Create Subnet

-   Subnet Name: Public-Subnet-1\
-   Address Range: 10.0.1.0/24

📸 Screenshot 3\
*Caption:* Subnet created inside Lab-VNet\
![Subnet Configuration](screenshots/subnet.png)


------------------------------------------------------------------------

## Step 4: Create Network Security Group (Web-NSG)

Inbound Rules:

  Priority   Port   Protocol   Source   Action
  ---------- ------ ---------- -------- --------
  100        22     TCP        My IP    Allow
  110        80     TCP        Any      Allow
  120        443    TCP        Any      Allow

📸 Screenshot 4\
*Caption:* NSG inbound security rules configured\
![NSG Inbound Rules](screenshots/nsg-rules.png)


------------------------------------------------------------------------

## Step 5: Create VM-1

-   Name: VM-1\
-   OS: Ubuntu 24.04 LTS\
-   Public IP: Enabled\
-   NSG: Web-NSG\
-   Subnet: Public-Subnet-1

📸 Screenshot 5\
*Caption:* VM-1 overview page\
![VM-1 Overview](screenshots/vm1-overview.png)


------------------------------------------------------------------------

## Step 6: Create VM-2

-   Name: VM-2\
-   OS: Ubuntu 24.04 LTS\
-   Public IP: Enabled\
-   NSG: Web-NSG\
-   Subnet: Public-Subnet-1

📸 Screenshot 6\
*Caption:* VM-2 overview page\
![VM-2 Overview](screenshots/vm2-overview.png)


------------------------------------------------------------------------

## Step 7: SSH into Virtual Machines

Command used:

    chmod 400 VM_key.pem
    ssh azureuser@<Public-IP> -i VM_key.pem

📸 Screenshot 7\
*Caption:* Successful SSH connection\
![SSH Connection](screenshots/ssh-connection.png)


------------------------------------------------------------------------

## Step 8: Install Apache Web Server

Commands executed:

    sudo apt update
    sudo apt install apache2 -y
    sudo systemctl start apache2
    sudo systemctl enable apache2

------------------------------------------------------------------------

## Step 9: Create Custom Web Pages

For VM-1:

    echo "This is VM-1" | sudo tee /var/www/html/index.html

For VM-2:

    echo "This is VM-2" | sudo tee /var/www/html/index.html

📸 Screenshot 8\
*Caption:* Browser showing VM-1 webpage\
![VM-1 Browser Output](screenshots/vm1-browser.png)


📸 Screenshot 9\
*Caption:* Browser showing VM-2 webpage\
![VM-2 Browser Output](screenshots/vm2-browser.png)


------------------------------------------------------------------------

## Step 10: Create Azure Standard Load Balancer

-   Type: Public\
-   SKU: Standard\
-   Region: Central India

📸 Screenshot 10\
*Caption:* Load Balancer overview page\
![Load Balancer Overview](screenshots/loadbalancer-overview.png)


------------------------------------------------------------------------

## Step 11: Configure Backend Pool

-   Backend Pool Name: BackendPool\
-   Added VM-1 and VM-2

------------------------------------------------------------------------

## Step 12: Configure Health Probe

-   Protocol: HTTP\
-   Port: 80\
-   Path: /



------------------------------------------------------------------------

## Step 13: Configure Load Balancing Rule

-   Frontend Port: 80\
-   Backend Port: 80\
-   Backend Pool: BackendPool\
-   Health Probe: HTTP-Probe

------------------------------------------------------------------------

## Step 14: Test Load Balancer

Open Load Balancer Public IP in browser:

    http://<LoadBalancer-Public-IP>

Refresh multiple times to verify traffic distribution.

📸 Screenshot 12\
*Caption:* Websites accessed via Load Balancer Public IP\
![Load Balancer Test VM-1](screenshots/loadbalancer_1-test.png)


📸 Screenshot 13\
*Caption:* Websites accessed via Load Balancer Public IP\
![Load Balancer Test VM-2](screenshots/loadbalancer_2-test.png)


------------------------------------------------------------------------

#  Output

-   Both VM-1 and VM-2 successfully served web pages\
-   Load Balancer distributed traffic between both instances\
-   Health probe confirmed backend availability\
-   High availability architecture successfully implemented

------------------------------------------------------------------------

#  Result

A secure and highly available Azure web infrastructure was successfully
designed and deployed using:

-   Virtual Machines\
-   Virtual Network\
-   Network Security Groups\
-   Azure Standard Load Balancer

------------------------------------------------------------------------

#  Conclusion

This lab demonstrates:

-   Real-world Azure cloud architecture\
-   Secure VM deployment\
-   Traffic distribution using Load Balancer\
-   Backend health monitoring\
-   High availability principles

This implementation strengthens foundational knowledge required for:

-   Azure Administrator roles\
-   Cloud Engineer roles\
-   DevOps Engineer roles\
-   Cybersecurity & SOC roles

------------------------------------------------------------------------

# 📝 Note

This lab was created for educational purposes.\
All Azure resources should be stopped or deleted after completion to
avoid billing charges.

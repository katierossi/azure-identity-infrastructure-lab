# Azure Active Directory Infrastructure Lab
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=flat-square&logo=microsoftazure&logoColor=white)
![Windows Server 2022](https://img.shields.io/badge/Windows_Server_2022-0078D6?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-2F5597?style=flat-square)
![Windows 10](https://img.shields.io/badge/Windows_10-0078D4?style=flat-square&logo=windows&logoColor=white)

This project documents the deployment of a cloud-hosted Active Directory environment in Microsoft Azure and is part of my ongoing IT home lab portfolio focused on building hands-on systems administration and cloud infrastructure skills.

The environment simulates a small business network by deploying a Windows Server 2022 Domain Controller in an Azure Virtual Network, joining a Windows 10 Enterprise workstation to the **rossi.local** domain, configuring Active Directory Domain Services (AD DS) and DNS, and performing remote administration using Remote Server Administration Tools (RSAT).

## Overview

The goal of this lab was to build and manage an Active Directory environment in Microsoft Azure while gaining hands-on experience with cloud-based Windows administration.

I started by creating the Azure infrastructure, including a resource group, virtual network, and virtual machines. Next, I installed Active Directory Domain Services (AD DS) and DNS, promoted the Windows Server 2022 virtual machine to a Domain Controller, created a new Active Directory forest for the **rossi.local** domain, joined a Windows 10 Enterprise workstation to the domain, configured Organizational Units, and verified remote administration using Remote Server Administration Tools (RSAT).

Along the way, I worked through several real-world challenges involving Azure networking, DNS configuration, Remote Desktop connectivity, and domain communication. Troubleshooting these issues gave me a better understanding of how the different components work together in a cloud-hosted Active Directory environment.

## Objectives

- Deploy a Windows Server 2022 virtual machine in Microsoft Azure
- Configure Azure networking for Active Directory
- Install Active Directory Domain Services (AD DS)
- Create a new Active Directory forest and domain
- Configure Active Directory-integrated DNS
- Deploy a Windows 10 Enterprise workstation
- Join the workstation to the domain
- Create Organizational Units (OUs)
- Configure Remote Server Administration Tools (RSAT)
- Verify Active Directory administration from a remote workstation

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Azure Network Security Groups
- Windows Server 2022
- Windows 10 Enterprise
- Active Directory Domain Services (AD DS)
- DNS
- Remote Server Administration Tools (RSAT)

## Environment

| Component | Configuration |
|-----------|---------------|
| Cloud Platform | Microsoft Azure |
| Domain Controller | Windows Server 2022 |
| Client | Windows 10 Enterprise |
| Domain | rossi.local |
| Resource Group | rg-rossi-homelab |
| Virtual Network | vnet-rossi |

## Lab Architecture

The lab consists of a Windows Server 2022 Domain Controller and a Windows 10 Enterprise workstation deployed as Azure Virtual Machines within a dedicated Virtual Network.

The Domain Controller hosts:

- Active Directory Domain Services (AD DS)
- DNS

The Windows 10 workstation is joined to the **rossi.local** domain and is used to verify authentication, Group Policy processing, and remote administration using RSAT.

![Lab Architecture](diagrams/azure-diagram-1.png)
<br>
## Implemented Features

- Created an Azure Resource Group
- Configured an Azure Virtual Network and subnet
- Created and configured a Network Security Group (NSG)
- Deployed a Windows Server 2022 virtual machine
- Assigned a static private IP address to the Domain Controller
- Installed Active Directory Domain Services (AD DS)
- Promoted the server to a Domain Controller
- Created the **rossi.local** Active Directory domain
- Configured Active Directory-integrated DNS
- Deployed a Windows 10 Enterprise virtual machine
- Configured the workstation to use the Domain Controller for DNS
- Joined the workstation to the domain
- Created Organizational Units (OUs)
- Installed Remote Server Administration Tools (RSAT)
- Verified remote Active Directory administration from the workstation

## Implementation

### 1. Azure Network Infrastructure

The first step was creating the Azure infrastructure required to support the Active Directory environment. A Virtual Network, subnet, and supporting Azure resources were created to provide connectivity between the Domain Controller and Windows 10 workstation.

![Azure Network Infrastructure](images/01-virtual-network.png)

### 2. Network Security Group

A Network Security Group (NSG) was configured to manage network traffic to the virtual machines. The security rules allow the services required for Remote Desktop and Active Directory communication while restricting unnecessary traffic.

![Network Security Group](images/02-network-security-group.png)

### 3. Domain Controller Deployment

A Windows Server 2022 virtual machine was deployed in Azure to serve as the Domain Controller for the environment. This server hosts Active Directory Domain Services and DNS for the **rossi.local** domain.

![Domain Controller Deployment](images/03-domain-controller-network.png)

### 4. Initial Server Configuration

After deploying the virtual machine, I connected through Remote Desktop and completed the initial server configuration before installing Active Directory Domain Services (AD DS).

![Initial Server Configuration](images/04-server-initial-login.png)

### 5. Static Private IP Configuration

The Domain Controller was assigned a static private IP address to provide a consistent DNS server address for the domain and ensure reliable communication with other domain-joined systems.

![Static Private IP](images/05-static-private-ip.png)

### 6. Installing Active Directory Domain Services

The Active Directory Domain Services (AD DS) role was installed on the Windows Server 2022 virtual machine, preparing it to become the first Domain Controller for the **rossi.local** domain.

![Installing AD DS](images/06-install-ad-domain-services.png)

### 7. Domain Controller Promotion

The server was promoted to a Domain Controller by creating a new Active Directory forest and configuring the **rossi.local** domain.

![Domain Controller Promotion](images/07-domain-controller-options.png)

### 8. Prerequisite Validation

Before promoting the server to a Domain Controller, Windows Server completed the prerequisite checks and confirmed the environment was ready to create the new **rossi.local** forest.

![Prerequisite Validation](images/08-domain-controller-prerequisites.png)

### 9. DNS Verification

After promotion, DNS Manager was used to verify that the **rossi.local** forward lookup zone had been created automatically as part of the Active Directory deployment.

![DNS Manager](images/09-dns-manager.png)

### 10. Organizational Units

Organizational Units (OUs) were created to organize users, computers, and administrative resources within the domain. Organizing resources this way simplifies administration and makes it easier to apply Group Policy as the environment grows.

![Organizational Units](images/10-organizational-units-and-user.png)

### 11. Workstation DNS Configuration

The Windows 10 Enterprise workstation was configured to use the Domain Controller as its preferred DNS server, allowing it to locate and communicate with the Active Directory domain.

![Workstation DNS Configuration](images/11-workstation-dns-settings.png)

### 12. Domain Join

The Windows 10 workstation was successfully joined to the **rossi.local** domain, allowing users to authenticate with domain credentials and access Active Directory resources.

![Domain Join](images/12-domain-join-success.png)

### 13. Domain Authentication

A successful sign-in using a domain user account confirmed that the workstation was communicating properly with the Domain Controller.

![Domain Authentication](images/13-first-domain-login.png)

### 14. Domain Verification

The Command Prompt was used to verify that the workstation was authenticated to the **rossi.local** domain and communicating with the Domain Controller.

![Domain Verification](images/14-domain-authentication-verification.png)

### 15. Computer Object Management

The domain-joined workstation was moved into the appropriate Organizational Unit (OU), making it easier to manage and prepare for future Group Policy configuration.

![Computer Object Management](images/15-workstation-in-organizational-unit.png)

### 16. Group Policy Verification

The **GPResult** command confirmed that the workstation was successfully joined to the **rossi.local** domain and receiving Group Policy from the Domain Controller.

![Group Policy Verification](images/16-gpresult-verification.png)

### 17. Remote Server Administration Tools (RSAT)

Remote Server Administration Tools (RSAT) were installed on the Windows 10 workstation, allowing Active Directory to be managed without signing in to the Domain Controller.

![RSAT Installation](images/17-rsat-installed.png)

### 18. Remote Active Directory Administration

Active Directory Users and Computers (ADUC) was opened from the Windows 10 workstation using RSAT, confirming that the domain could be managed remotely without logging into the Domain Controller.

![Remote Active Directory Administration](images/18-remote-active-directory-management.png)

### 19. Completed Azure Environment

The completed Azure Resource Group contains all of the Azure resources used to build the **rossi.local** Active Directory environment, including the virtual machines, virtual network, storage, and networking components.

![Completed Azure Environment](images/19-final-azure-resource-group.png)

## Skills Demonstrated

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Networking
- Azure Network Security Groups (NSGs)
- Windows Server Administration
- Windows Client Administration
- Remote Desktop
- Remote Server Administration Tools (RSAT)
- Active Directory Domain Services (AD DS)
- DNS Configuration
- Domain Administration
- Organizational Unit (OU) Management
- Windows Authentication
- Active Directory Troubleshooting

## Lessons Learned

Building this project gave me hands-on experience deploying and managing Active Directory in Microsoft Azure. Along the way, I configured Azure networking, virtual machines, Active Directory Domain Services (AD DS), DNS, and a Windows domain while gaining a better understanding of how these components work together.

I also spent time troubleshooting common issues, including DNS configuration, Remote Desktop connectivity, domain join failures, and communication between virtual machines. Working through these problems helped me become more comfortable diagnosing issues and reinforced how important proper network and DNS configuration are in an Active Directory environment.

## Future Improvements

This lab is still a work in progress, and I plan to continue building on it as I gain more experience with Windows Server and Microsoft Azure.

Planned improvements include:

- Group Policy deployment and management
- PowerShell automation for Active Directory administration
- Bulk user provisioning with PowerShell
- Microsoft Entra ID integration
- Microsoft Intune device management
- Windows Event Log auditing
- Security monitoring with Microsoft Defender
- Additional Windows client workstations
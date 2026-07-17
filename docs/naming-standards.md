# Naming Standards

This document defines the naming conventions used throughout this lab to maintain consistency across servers, workstations, user accounts, Organizational Units (OUs), and security groups.

## Company

**Rossi Manufacturing**

## Domain

| Item | Value |
|------|-------|
| Domain Name | rossi.local |
| NetBIOS Name | ROSSI |

## Azure Resources

| Resource | Name |
|----------|------|
| Resource Group | rg-rossi-homelab |
| Virtual Network | vnet-rossi |
| Subnet | snet-servers |
| Network Security Group | nsg-servers |

## Servers

| Hostname | Purpose |
|----------|---------|
| RM-DC01 | Primary Domain Controller |

## Workstations

| Hostname | Purpose |
|----------|---------|
| RM-WS01 | Domain-Joined Windows 10 Workstation |

## User Accounts

**Naming Convention:** First Initial + Last Name (all lowercase)

Examples:

- krossi
- jsmith
- adoe

## Organizational Units

Employees
- IT

Servers

Workstations

## Active Directory Groups

No custom Active Directory security groups were created in this project.

Future projects will demonstrate group-based access control and delegated permissions.

## IP Addressing

| Device | IP Address |
|---------|-----------:|
| RM-DC01 | 10.0.0.4 |
| RM-WS01 | DHCP |

## DNS

| Device | DNS Server |
|---------|-----------:|
| RM-DC01 | 10.0.0.4 |
| RM-WS01 | 10.0.0.4 |
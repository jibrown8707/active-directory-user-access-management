# Active Directory User & Access Management (Windows Server on AWS)

## Overview

This project demonstrates the deployment and configuration of Active Directory Domain Services (AD DS) on a Windows Server hosted in AWS EC2.

The goal was to simulate a real internal company environment by:
- Deploying a Windows Server instance
- Promoting it to a Domain Controller
- Creating and managing users
- Organizing users into departments using Organizational Units (OUs)
- Implementing group-based access control

---

## Architecture

- AWS EC2 (Windows Server)
- Remote Desktop Protocol (RDP) for access
- Active Directory Domain Services (AD DS)
- DNS automatically configured during domain controller promotion

---

## EC2 Setup & Access

Provisioned a Windows Server instance in AWS and configured secure remote access.

Key steps:
- Selected Windows Server AMI
- Configured Security Group to allow RDP (port 3389)
- Launched instance and verified running state
- Decrypted administrator password using key pair
- Connected via Remote Desktop

### Screenshots

![](images/01-ec2-windows-server-selection.png)
![](images/02-ec2-security-group.png)
![](images/03-ec2-instance-running.png)
![](images/04-ec2-rdp-connection.png)
![](images/05-ec2-password-decrypt.png)
![](images/06-windows-server-desktop.png)

---

## Active Directory Installation

Installed Active Directory Domain Services using Server Manager.

Key steps:
- Opened Add Roles and Features Wizard
- Selected Active Directory Domain Services
- Reviewed dependencies and configuration
- Installed AD DS role

### Screenshots

![](images/07-server-manager-dashboard.png)
![](images/08-add-roles-features-wizard-start.png)
![](images/09-ad-ds-selected.png)
![](images/10-ad-ds-info.png)
![](images/11-ad-install-ready.png)
![](images/12-ad-install-in-progress.png)
![](images/13-ad-installation-complete.png)

---

## Domain Controller Configuration

Promoted the server to a Domain Controller and created a new domain.

Key steps:
- Configured new forest
- Set domain name: `eastbaycorp.local`
- Configured Domain Controller options
- Accepted DNS delegation warning (expected in isolated environment)
- Verified NetBIOS name
- Completed configuration and restarted server

### Screenshots

![](images/14-domain-controller-setup.png)
![](images/15-domain-name-setup.png)
![](images/16-domain-controller-options.png)
![](images/17-dns-options-warning.png)
![](images/18-netbios-name.png)
![](images/19-ad-database-paths.png)
![](images/20-review-configuration-a.png)
![](images/20-review-configuration-b.png)

---

## Active Directory Setup & User Creation

After promotion, verified the domain and created user accounts.

Key actions:
- Opened Active Directory Users and Computers
- Verified domain structure
- Created multiple user accounts
- Resolved password policy requirements (complexity rules)

### Screenshots

![](images/21-ad-users-default-view.png)
![](images/22-ad-user-created.png)

---

## Organizational Units (OU Structure)

Created Organizational Units to reflect a real company structure.

Structure:
- Employees
  - IT
  - HR

Key actions:
- Created "Employees" OU
- Created sub-OUs for IT and HR
- Moved users into appropriate departments

### Screenshots

![](images/23-create-organizational-unit.png)
![](images/24-user-in-employee-ou.png)
![](images/25-users-organized-by-department-hr.png)
![](images/26-users-organized-by-department-it.png)

---

## Group Management & Access Control

Implemented group-based access control.

Key actions:
- Created security groups:
  - HR_Access
  - IT_Admins
- Assigned users to groups based on department
- Followed best practice: assign permissions to groups, not users

### Screenshots

![](images/27-hr-group-membership.png)
![](images/28-it-group-membership.png)

---

## Key Concepts Demonstrated

- Active Directory Domain Services (AD DS)
- Domain Controller setup
- DNS integration
- User account management
- Organizational Unit (OU) design
- Group-based access control (RBAC principles)
- Password policy enforcement

---

## What This Project Shows

This project demonstrates the ability to:

- Deploy and configure Windows infrastructure in AWS
- Set up and manage a domain environment
- Organize users in a scalable structure
- Apply real-world identity and access management practices

---

## Summary

This project simulates a basic enterprise Active Directory environment and demonstrates hands-on experience with user management, directory structure, and access control within a Windows Server environment.
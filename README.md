# Enterprise Azure Identity & Access Management Lab

## Project Overview

This project demonstrates how to implement secure identity, access control, and secret management in Microsoft Azure using Microsoft Entra ID, Azure Role-Based Access Control (RBAC), Azure Key Vault, and Managed Identities.

The lab simulates an enterprise environment where administrators and developers are assigned different permissions based on the principle of least privilege while protecting sensitive application secrets.

---

# Objectives

- Create enterprise users in Microsoft Entra ID
- Create security groups for administrators and developers
- Implement Azure Role-Based Access Control (RBAC)
- Configure Azure Key Vault
- Store application secrets securely
- Enable System Assigned Managed Identity
- Grant secure access to Key Vault without passwords
- Demonstrate enterprise identity and access management best practices

---

# Azure Services Used

- Microsoft Entra ID
- Azure Role-Based Access Control (RBAC)
- Azure Key Vault
- Azure Virtual Machines
- Managed Identity
- Resource Groups

---

# Architecture

![Architecture](architecture/architecture-diagram.png)

---

# Implementation Steps

## 1. Microsoft Entra ID

Created enterprise identities:

- Cloud Administrator
- Cloud Engineer

Created security groups:

- Cloud Admins
- Developers

---

## 2. Azure RBAC

Assigned roles using least privilege:

| Group | Role |
|--------|------|
| Cloud Admins | Contributor |
| Developers | Reader |

---

## 3. Azure Key Vault

Created an Azure Key Vault for secure secret storage.

Configured:

- Secret Management
- Azure RBAC Authorization

Created secret:

- DatabasePassword

---

## 4. Managed Identity

Enabled a System Assigned Managed Identity on VM-Web-01.

Configured Azure RBAC so the managed identity can securely retrieve secrets from Azure Key Vault without storing credentials inside the virtual machine.

---

# Security Best Practices Demonstrated

- Centralized identity management
- Least privilege access
- Azure RBAC authorization
- Secure secret storage
- Passwordless authentication using Managed Identity
- Enterprise identity governance

---

# Screenshots

## Microsoft Entra ID Users

![Users](screenshots/01-entra-users.png)

---

## Security Groups

![Groups](screenshots/02-security-groups.png)

---

## Cloud Admins Members

![Members](screenshots/03-cloud-admins-members.png)

---

## Azure RBAC

![RBAC](screenshots/04-rbac-role-assignments.png)

---

## Azure Key Vault

![Key Vault](screenshots/05-key-vault-overview.png)

---

## Secret Management

![Secret](screenshots/06-key-vault-secret.png)

---

## Key Vault RBAC

![Key Vault RBAC](screenshots/07-key-vault-rbac.png)

---

## Managed Identity

![Managed Identity](screenshots/08-managed-identity.png)

---

## Managed Identity Access

![Managed Identity Access](screenshots/09-managed-identity-access.png)

---

## Resource Group

![Resource Group](screenshots/10-resource-group-overview.png)

---

# Skills Demonstrated

- Microsoft Entra ID Administration
- Azure Identity Governance
- Azure Role-Based Access Control
- Azure Key Vault Administration
- Secret Management
- Managed Identity Configuration
- Enterprise Access Control
- Azure Security Best Practices
- Azure Administration (AZ-104)

---

# Project Outcome

This project demonstrates how enterprise Azure environments securely manage users, permissions, secrets, and application identities using Microsoft Entra ID, Azure RBAC, Azure Key Vault, and Managed Identities while following Microsoft's security best practices.
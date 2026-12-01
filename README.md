# it-lab

A hands-on systems administration lab, built from scratch and documented step by step.
It recreates the IT environment of a fictional small clinic ("Clínica Turia"): on-premises Active Directory, a Microsoft 365 cloud tenant, endpoint management with Intune, a ticketing helpdesk and automation scripts.

**Goal:** develop and demonstrate the skills of a junior Microsoft 365 / systems administrator, as a foundation for a career in Identity & Access Management (IAM).

## Projects

| # | Project | What it covers | Status |
|---|---------|----------------|--------|
| 01 | [Active Directory lab](./01-active-directory) | Windows Server 2025 domain with DNS and DHCP, OU design, 30 users provisioned via PowerShell, AGDLP group model, Group Policy | 🔜 Planned |
| 02 | [Helpdesk with GLPI](./02-helpdesk-glpi) | GLPI on Ubuntu Server, ticket lifecycle, priority matrix (impact × urgency), SLA, knowledge base, backup and restore | 🔜 Planned |
| 03 | [Microsoft 365 SMB tenant](./03-m365-tenant) | Users and licensing, hybrid identity with Entra Cloud Sync, MFA, SSPR, Conditional Access, Exchange Online, SharePoint, onboarding/offboarding procedure | 🔜 Planned |
| 04 | [Intune & automation](./04-intune-automation) | Device enrollment, compliance and configuration policies, BitLocker, Windows LAPS, app deployment, and a joiner/leaver script using Microsoft Graph PowerShell | 🔜 Planned |

Each project folder contains its own README with these sections:
- Goal
- What I built
- Architecture diagram
- Screenshots
- Problems & fixes
- What I learned

## Lab environment

- **Virtualization:** VirtualBox
- **Servers:** Windows Server 2025 (evaluation), Ubuntu Server LTS
- **Clients:** Windows 11 Enterprise (evaluation)
- **Cloud:** Microsoft 365 Business Premium and Microsoft Intune trial tenants
- **Tools:** PowerShell 7, Microsoft Graph PowerShell SDK, GLPI, Wireshark

## Learning log

Weekly notes are in [`/diario`](./diario). Every issue I hit is written up like a support ticket: **symptom → diagnosis → root cause → fix**.

## Certification path

- [ ] SC-900: Microsoft Security, Compliance, and Identity Fundamentals
- [ ] MD-102: Microsoft 365 Endpoint Administrator
- [ ] SC-300: Microsoft Identity and Access Administrator

## Security note

This repository contains no real data, passwords, secrets or tenant identifiers. All names and users are fictional.

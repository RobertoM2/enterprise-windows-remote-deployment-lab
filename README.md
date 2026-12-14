# Enterprise Windows Remote Deployment Lab

**Author:** Roberto Morales Jr.  
**Environment:** CompTIA A+ Core 2 (220-1202), Applied Live Lab 16.2.6  
**Result:** 100/100 | First attempt | No built-in hints | 56 minutes 23 seconds

## Project overview

Deployed Windows 10 to a simulated enterprise workstation over the network using Microsoft Deployment Toolkit (MDT), Windows Deployment Services (WDS), and PXE. Configured domain membership and the target organizational unit, investigated a stalled deployment using MDT logs, and verified the computer account in Active Directory.

## Architecture and technologies

```mermaid
flowchart TD
  A[OFFICE workstation] -->|PXE and DHCP| B[DC server]
  B --> C[WDS boot image / WinPE]
  C --> D[MDT deployment share]
  D --> E[Windows 10 task sequence]
  E --> F[OFFICE Windows desktop]
  F --> G[Active Directory Clients OU]
```

| Component | Role |
|---|---|
| DC | Active Directory, DHCP, DNS and deployment services in the lab |
| MS | File shares, internal websites and email |
| WDS | Network boot and initial boot image |
| MDT | Deployment share, task sequences and monitoring |
| PXE / TFTP | Network boot and initial boot file transfer |
| SMB | Access to deployment share |
| WinPE / WIM | Preinstallation environment / Windows image format |

## Preparation: explore deployment services

The lab instructions prescribe the following exploration. Screenshots of these preliminary console views were not captured in the supplied evidence, so these are documented as instructions rather than independently verified actions.

1. On DC, sign in with the supplied administrator credentials. Open Start > Microsoft Deployment Toolkit > Deployment Workbench; approve UAC if prompted.
2. Expand Deployment Shares > MDT Deployment Share and select Operating Systems. Review the Windows 10 and Windows Server 2022 source images.
3. Select Task Sequences to review deployment templates, then Monitoring to review deployment tracking.
4. Open Server Manager > Tools > Windows Deployment Services. Expand Servers > DC.ad.structureality.com > Boot Images and review the Lite Touch boot image.
5. Select Install Images. The lab describes this folder as empty because MDT provides the OS image through its deployment share.
6. Right-click the WDS server > Properties. Review PXE Response, DHCP and TFTP tabs; select Cancel without changing settings.

## Hands-on deployment and troubleshooting

### 1. Boot OFFICE from the network

Select OFFICE in the lab and boot it using the configured network boot environment. At the MDT welcome screen, retain the United States keyboard and DHCP configuration; select Run the Deployment Wizard. The welcome screen is evidence that the boot environment loaded.

![Boot OFFICE from the network](images/01-mdt-welcome.png)

### 2. Authenticate to the deployment share

Enter Bobby as the user name, the lab-provided password, and ad.structureality.com as the domain. Select OK. The password is intentionally omitted from this repository.

![Authenticate to the deployment share](images/02-credentials.png)

### 3. Select the Windows task sequence

Choose Windows 10 Client rather than Windows Server, then select Next. A task sequence defines the automated installation actions.

![Select the Windows task sequence](images/03-task-sequence.png)

### 4. Configure the computer and domain

Set the computer name to OFFICE. Select Join a domain and enter ad.structureality.com. Set the organizational unit to OU=clients,DC=ad,DC=structureality,DC=com. Retain the supplied domain credentials. Verify the complete OU string before selecting Next.

![Configure the computer and domain](images/04-computer-details.png)

### 5. Choose a clean installation

Select Do not move user data and settings. Leave Keep existing partitions unchecked for this new lab workstation. In production, verify backups and authorization before formatting any disk.

![Choose a clean installation](images/05-no-migration.png)

### 6. Skip user data restoration

Select Do not restore user data and settings, leave the location blank, and select Next. USMT is useful when migrating an existing user profile, but was not required here.

![Skip user data restoration](images/06-no-restore.png)

### 7. Configure regional settings

Retain English (United States) for language and locale, United States - English for keyboard, and choose (UTC-06:00) Central Time (US & Canada). Select Next.

![Configure regional settings](images/07-central-time.png)

### 8. Review and begin deployment

Expand Details and verify the Windows 10 Client task sequence, OFFICE name, domain, OU, no migration, and Central Standard Time. Select Begin.

![Review and begin deployment](images/08-deployment-summary.png)

### 9. Observe automated disk preparation

MDT runs Lite Touch Installation and formats and partitions the disk for UEFI. Allow the task sequence to continue without interruption.

![Observe automated disk preparation](images/09-disk-preparation.png)

### 10. Allow Windows setup to finish

Wait while Windows prepares the initial environment. Do not power off the virtual machine during setup.

![Allow Windows setup to finish](images/10-windows-setup.png)

### 11. Verify the Windows desktop appears

The Windows 10 desktop appeared, confirming that the operating system was installed. This alone does not prove that every MDT task completed.

![Verify the Windows desktop appears](images/11-windows-desktop.png)

### 12. Check deployment monitoring

Switch to DC, open Deployment Workbench, expand Deployment Shares and MDT Deployment Share, then select Monitoring. Refresh with F5. OFFICE remained Running at 59%.

![Check deployment monitoring](images/12-monitoring.png)

### 13. Inspect the stalled deployment

Double-click OFFICE in Monitoring. Properties showed step 54 of 90, elapsed time 20:18, no reported errors or warnings, and a blank step description. Refreshing and waiting did not resolve the displayed stall.

![Inspect the stalled deployment](images/13-monitoring-properties.png)

### 14. Locate MDT logs

Return to OFFICE. Open File Explorer and navigate to C:\MININT\SMSOSD\OSDLOGS. Locate BDD.log and LiteTouch.log. Both showed a last modification time of 11:37 AM.

![Locate MDT logs](images/14-log-directory.png)

### 15. Analyze the deployment log

Open BDD.log in Notepad, press Ctrl+End, and enable Format > Word Wrap or scroll left. The final entry at 11:37:18 reports FAILURE (Err): 429: CreateObject(Microsoft.BDD.Utility) - ActiveX component can't create object. Earlier entries show successful connection to the deployment share and attempts to register x86 and x64 utility DLLs. The underlying cause was not established.

![Analyze the deployment log](images/15-bdd-error-429.png)

### 16. Verify workstation domain membership

On OFFICE, open Run and enter sysdm.cpl. Select Computer Name. Confirm the full computer name OFFICE.ad.structureality.com and domain ad.structureality.com. Do not manually rejoin the domain.

![Verify workstation domain membership](images/16-domain-membership.png)

### 17. Verify the computer account on DC

Open Server Manager > Tools > Active Directory Users and Computers. Expand ad.structureality.com and select Clients. Confirm OFFICE appears as a Computer object. No manual account creation was necessary.

![Verify the computer account on DC](images/17-active-directory-ou.png)

### 18. Evaluate the lab

Complete the quiz and select Evaluate. The assessment confirmed successful remote network installation with the specified parameters, first-attempt bonus and no built-in hints. Final score: 100/100.

![Evaluate the lab](images/18-final-score.png)

## Incident analysis and outcome

- **Symptom:** MDT Monitoring remained at 59%, step 54/90, after the Windows desktop appeared.
- **Evidence:** BDD.log ended with Error 429 while creating Microsoft.BDD.Utility. Network share authentication and file copying had succeeded earlier.
- **Possible causes:** COM registration or dependency issues, architecture mismatch, or lab environment issues. These are hypotheses, not confirmed root causes.
- **Actions:** Refreshed monitoring, inspected deployment properties, examined logs, verified local domain membership and the Active Directory computer object. No DLL repair, restart, or redeployment was performed during troubleshooting.
- **Outcome:** CompTIA awarded full credit for the deployment. MDT monitoring completion and resolution of Error 429 were not independently verified. The assessment success is not evidence that the monitoring issue was repaired.

## Knowledge check

| Question | Answer | Rationale |
|---|---|---|
| Network application supporting remote boot | WDS | Provides the network boot environment |
| Fully unattended deployment resource | Answer file | Supplies predefined installation settings |
| Boot image required but no install image | False | Both are required; MDT supplies the install image |
| Deployment authorization method | Credentials to connect to deployment share | Authenticates access to deployment resources |

## Assessment results

| Item | Score |
|---|---:|
| Deployment task | 35/35 |
| First attempt bonus | 5/5 |
| No built-in hints bonus | 15/15 |
| Quiz | 45/45 |
| **Total** | **100/100** |

## Skills demonstrated

- Windows imaging and network-based OS provisioning
- MDT task sequences and WDS/PXE deployment concepts
- Active Directory domain membership and organizational units
- Deployment monitoring and log analysis
- Evidence-based troubleshooting and verification

## Production considerations

This was a controlled training environment, not a production deployment. Use supported operating systems and deployment tooling, restrict PXE and share access, separate infrastructure roles where appropriate, protect credentials, and confirm backups before disk formatting. Windows 10 and MDT are legacy technologies; the deployment and troubleshooting concepts remain transferable.

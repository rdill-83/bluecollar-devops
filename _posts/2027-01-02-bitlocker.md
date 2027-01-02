---
title: "Enforcing BitLocker Encryption via PowerShell & Group Policy"
date: 2027-01-02
categories: [Systems Engineering, Active Directory, PowerShell, BitLocker, Encryption]
tags: [ powershell, active-directory, bitlocker, automation ]
description: Automating BitLocker encryption & Active Directory recovery key backup via PowerShell & Group Policy.
# pin: [ true | false ]
---

### Operational Context & Objective:

The objective was to automate BitLocker encryption across domain-joined Windows
endpoints without additional endpoint management infrastructure or manual intervention.
( Never rely on Intune or Help Desk )

The script executes at system startup via Group Policy, checks the encryption
status of the OS volume & initiates encryption upon confirming connectivity
to a domain controller.

The recovery password is subsequently backed up to Active Directory, securing endpoint data while maintaining centralized recovery capabilities.

### Prerequisites:

- TPM-enabled endpoints 
- Active Directory domain-joined Windows endpoints
- AD DS configured to store BitLocker recovery information
- Group Policy configured to deploy this PowerShell script to run at system startup
- Network connectivity to a writable domain controller

### PowerShell Script:
```powershell
$DCIP = ([System.DirectoryServices.ActiveDirectory.Domain]::GetComputerDomain().FindDomainController()).IPAddress

$BLV = Get-BitLockerVolume

if ($BLV.VolumeStatus -ne 'FullyEncrypted' ) {
    
    # Test Connection to DC:
    if (Test-Connection $DCIP -count 2 -Quiet){

        # Check if C Drive is unecrypted & Encrypt if Confirmed Unencrypted:
        Get-BitLockerVolume | Where {$_.VolumeStatus -eq "FullyDecrypted" -and $_.MountPoint -eq 'C:'} | Enable-BitLocker -EncryptionMethod aes256 -RecoveryPasswordProtector
    
        # Backup BitLocker ID to AD:
        $BLID = ((Get-BitLockerVolume -MountPoint C:).KeyProtector | Where-Object { $_.KeyProtectorType -eq 'RecoveryPassword' }).KeyProtectorID
        manage-bde -protectors -adbackup C: -id $BLID
    
        } else {
            write-host "no connectivity to DC" | out-null
        }

    } else {
        # Write-Host "your drive is encrypted" | out-Null
}
```

### Conclusion:
A little bit of PowerShell & Group Policy go a long way.

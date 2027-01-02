# BitLocker-Encryption_Enforce

---
title: ""
date: 2027-01-02
categories: [Systems Engineering, Active Directory, PowerShell, Encryption]
tags: [ powershell, active-directory, bitlocker, automation ]
description:  via PowerShell.
# pin: [ true | false ]
---

### Operational Context & Objective:

### Prerequisites:

### PowerShell Script:
```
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
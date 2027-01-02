---
title: "Syncing UKG Ready & Active Directory with PowerShell"
date: 2026-12-26
categories: [Systems Engineering, Active Directory, PowerShell]
tags: [ powershell, active-directory, hris, ukg-ready, automation ]
description: Syncing employee titles, departments & manager attributes from UKG Ready CSV exports to Active Directory via PowerShell.
# pin: [ true | false ]
---
### Operational Context & Objective:
While in a previous role, I was presented with a limitation of UKG Ready: no native Active Directory integration.

UKG served as the source of truth for the company's employee information. The objective was to automate the maintenance of employee titles, departments & manager relationships within Active Directory.

EmployeeID was selected as the identity anchor, as it was a common identifier between UKG Ready & Active Directory.

Utilizing UKG's existing CSV export functionality & PowerShell, I developed a solution to handle:
- CSV ingestion & data normalization
- HRIS to Active Directory attribute mapping
- Manager identity resolution
- Source data validation
- Attribute comparison & discrepancy reporting
- Automated Active Directory attribute updates

A few hours of scripting on my part eliminated hours of repetitive manual data entry each week for both HR & IT staff, freeing up time for more meaningful work. 

### Prerequisites:
Active Directory PowerShell Module & appropriate Active Directory Permissions. 

### PowerShell Script:
```powershell
# UKG / ADUser - Title / Dept / Mgr Update - Automated Value Update
# Author: Russell D
# Cobbled Together from 3 Different Existing Powershell Scripts - Code is non-Pretty

### Section 1 - UKG CSV Modifications Component:
# Copy Submitted/Original Doc to Working Document:

$sourceDoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like 'IT Export*'}).FullName
if ($sourceDoc.count -eq 0){
    Write-Host "Please Place the UKG IT Export File in this Directory w/ the Powershell Script - Exiting the Script"
    return
} Else {
    $sourceDoc = Get-Item -Path $sourceDoc[0].FullName
    Write-Host "The UKG IT Export File has been located"
}

Write-Host "Ingesting & Processing Supplied UKG CSV, this may take a while"

# Create Documentation Archive Directory:
New-Item -Name "$(get-date -f yyyy-MM-dd)_Orig-Docs" -Type Directory | Out-Null

$origDir=(Get-ChildItem | Where {$_.Attributes -eq 'directory'} | Where {$_.LastWriteTime -gt (Get-Date).AddMinutes(-3)}).Name

# Move Original Document to Archive Dir:
Move-Item -Path $sourceDoc -Destination $origDir # | Rename-Item -NewName "$(Get-Date -f yyyy-MM-dd)_UKG-Users_Orig.csv"

$origDoc = (Get-childItem -path .\$origDir).Name

# Copy Original Document:
Copy-Item $origDir\$origDoc -Destination $sourceDoc.Directory # | Rename-Item -NewName "$(Get-Date -f yyyy-MM-dd)_UKG-Users.csv"

# Rename Copied Original Doc:
Get-Item -Path (Get-ChildItem | Where {$_.Name -like 'IT Export*'}).FullName | Rename-Item -NewName "$(Get-Date -f yyyy-MM-dd)_UKG-Users.csv"

$prodDoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like '*_UKG-Users.csv'})

# prodDoc Directory to Variable:
$prodDIR = $prodDoc.Directory.FullName

# Process CSV to account for UKG formatting:

## Remove Erroneous Headers:
$content = Get-Content $prodDoc | Select-Object -Skip 6

$content | Set-Content $prodDoc

## Keep Pertinent Columns:
$KeepHeaders = "EE ID","Work Email","Job Title","Domain","Manager ID","Manager Name"

$contents = Import-CSV $prodDoc

$headers = $contents | Select-Object $KeepHeaders

$headers | Export-CSV -Path $prodDoc -NoTypeInformation

## Rename Colunms to Align w/ AD Attribute Nomenclature:
$removeHeaders = Get-Content $prodDoc | Select-Object -Skip 1

$removeHeaders | Set-Content $prodDoc

$repHeaders = "EmployeeID","UserPrincipalName","Title","Department","ManagerID","ManagerUKG-Name"

$prodCSV = Import-CSV -Path $prodDoc -Header $repHeaders

$prodCSV | export-CSV -Path $prodDoc.FullName -NoTypeInformation

# Re-Ingest Contents of CSV:
$prodCSV = Import-CSV -Path $prodDoc 

# Retrieve Manager SAMAccountName
foreach ($row in $prodCSV){
    $managerID = $row.ManagerID

    # Check if UserPrincipalName is in the exclusion list
    $excludedUsers = @('BOB@SomeCompany.com', 'joe@SomeCompany.com')
    $userPrincipalName = $row.UserPrincipalName

    if ($excludedUsers -contains $userPrincipalName) {
        Write-Host "Skipping update for user with UserPrincipalName: $userPrincipalName"
        continue
    }

    # Perform Manager ADUser Lookup via ManagerID
    $ADUser = Get-ADUser -Filter * -Properties SAMAccountName,EmployeeID | Where {$_.EmployeeID -eq $managerID}

    if ($ADUser){
        $row | Add-Member -MemberType NoteProperty -Name 'ManagerSAM' -Value $ADUser.SAMAccountName
    } else{
        # Exception Handling
        Write-Host "User with EmployeeID $managerID was not found in AD, or $($ADUser.SAMAccountName) has no EmployeeID value assigned"
        $row | Add-Member -MemberType NoteProperty -name 'ManagerSAM' -Value "AD User Not Found"
    }
}

$prodCSV | Export-CSV -Path $prodDir\"$(Get-Date -f yyyy-MM-dd)_UKG-ProdUsers.csv"


$prodCSV | Export-CSV -Path $prodDir\"$(Get-Date -f yyyy-MM-dd)_UKG-ProdUsers.csv"
$UKGUdoc = Get-Item -Path (Get-ChildItem | Where {$_.Name -like "*_UKG-ProdUsers.csv"}) 
# Correct Erroneously Added Header:
$UKGcont = Get-Content $UKGUdoc | Select-Object -Skip 1
$UKGcont | Set-Content $UKGUdoc 

# Ingest Finalized CSV:
$UKGUcsv = Import-CSV -Path $UKGUdoc

Write-Host "Ingestiion & Processing of Supplied UKG CSV has Finished!!!"


### Title / Dept - UKG CSV Value Validation Section:
$BOBupn = "BOB@SomeCompany.com"
$BOBtitle = "President and CFO"
$BOBdept = "Corporate"

# Validate Anchor User ( BOB G ) in CSV w/ Expected Values:
$BOBverify = $UKGUcsv | Where-Object {$_.UserPrincipalName -eq $BOBupn}

if ($BOBverify){
    $BOBukgTITLE = $BOBverify.Title
    $BOBukgDEPT = $BOBverify.Department

    if ($BOBukgTITLE -eq $BOBtitle -and $BOBukgDEPT -eq $BOBdept){
        Write-Host "UKG Title & Department Value Verification has Succeeded, proceeding with script"
    } else {
        Write-Host "Verification Failed, Title or Department of $BOBupn not found to be accurate, exiting script"
        return
    } 
}   else {
    Write-Host "Validation User $BOBupn not found in the CSV, exiting script"
    return
}



### Section 2 - AD User Acct CSV Generation:

Write-Host "Generating AD Users for Comparison w/ UKG CSV"
# Note - The Below Values Are Examples w/ varying attributes & value lookups

# Service Acct Filter:
$filterConditions = {
    $_.Enabled -eq $True -and
    $_.SAMAccountName -notlike 'svc-*' -and
    $_.SAMAccountName -notlike 'srv-*' -and
    $_.SAMAccountName -notlike '*service*' -and
    $_.SAMAccountName -notlike '*admin' -and
    $_.SAMAccountName -notlike 'it*' -and
    $_.SAMAccountName -notlike 'email' -and
    $_.SAMAccountName -notlike 'training' -and
    $_.SAMAccountName -notlike '*support' -and
    $_.SAMAccountName -notlike '*alerts' -and
    $_.SAMAccountName -notlike 'wps' -and
    $_.SAMAccountName -notlike 'webmaster' -and
    $_.DisplayName -notlike 'HR*' -and
    $_.DisplayName -notlike 'IT*' -and
    $_.UserPrincipalName -notlike 'SRVC*' -and
    $_.UserPrincipalName -notlike 'SVC*'
}

# UsersOU Variable:
$userOU = (Get-ADOrganizationalUnit -Filter "(name -like 'users')").DistinguishedName

# ADUsers w/ Filtered Users Excluded - to CSV:
Get-ADUser -Filter * -Properties * -SearchBase $userOU |
    Where-Object $filterConditions |
    Select-Object Name, SAMAccountName, UserPrincipalName, EmployeeID, Title, Department,
        @{
            Name="ManagerSAM";
            Expression={(Get-ADUser -Identity $_.Manager -Properties SAMAccountName).SAMAccountName}
        },
        @{
            Name="Manager-DisplayName";
            Expression={(Get-ADUser -Identity $_.Manager -Properties Name).Name}
        },
        Enabled, WhenCreated, LastLogonDate | Sort Name |
    Export-CSV -NoTypeInformation -Path "$prodDIR\$(Get-Date -f yyyy-MM-dd)_AD-Users.csv"

# ADUser CSV to Variable
$ADUdoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like '*_AD-Users.csv'} | Where {$_.LastWriteTime -gt (Get-Date).AddMinutes(-3)}).FullName

# Import ADUSer CSV
$ADUcsv = Import-CSV -Path $ADUdoc

Write-Host "Comparing UKG & AD User Lists for Differences / Changes to A Users Title, Department, Manager"


### Section 3 - Perform comparison of CSV Output from Above Sections:

# output File:
$diffOutput = "$prodDIR\$(Get-Date -f yyyy-MM-dd)_AD-UKG_Differences.csv"


# CSV Comparison Files:
$csv1Data = $UKGUcsv
$csv2Data = $ADUcsv

# Compare CSV Values - Using EmployeeID as Anchor:
$differences = $csv1Data | ForEach-Object {
    $userPrincipalName = $_.UserPrincipalName
    $EmployeeID = $_.EmployeeID
    $matchingUser = $csv2Data | Where-Object { $_.EmployeeID -eq $EmployeeID }

    if ($matchingUser) {
        $TitleDiff = if ($_.Title -ne $matchingUser.Title) { $_.Title + " <> " + $matchingUser.Title }
        $departmentDiff = if ($_.Department -ne $matchingUser.Department) { $_.Department + " <> " + $matchingUser.Department }
        $managerDiff = if ($_.ManagerSAM -ne $matchingUser.ManagerSAM) { $_.ManagerSAM + " <> " + $matchingUser.ManagerSAM }

        if ($TitleDiff -or $departmentDiff -or $managerDiff) {
            [PSCustomObject]@{
                UserPrincipalName   = $userPrincipalName
                EmployeeID          = $EmployeeID
                TitleDiff           = $TitleDiff
                DepartmentDiff      = $departmentDiff
                ManagerDiff         = $managerDiff
            }
        }
    }
}

# Terminal Output:
# $differences | FT

# Generate CSV Output:
$differences | Export-Csv -NoTypeInformation -Path $diffOutput


Write-Host "HRIS Differences Have Been Exported to $diffOutput"


### Section 4 - Process Differences CSV:

# Ingest Differences CSV:
$diffCSV = Import-CSV -Path $diffOutput

# Retain Updated Values:
foreach ($row in $diffCSV){
    foreach ($property in $row.PSObject.Properties) {
        $cellValue = $property.Value

        # Check cell value - is not $null and contains " <> "
        if ($cellValue -ne $null -and $cellValue -like '* <> *') {
            # Extract updated value (left of " <> ") and update the cell
            $updatedValue = $cellValue -split ' <> ' | Select-Object -First 1
            $property.Value = $updatedValue
        }
    }
}

$diffCSV | Export-CSV -Path "$prodDIR\$(Get-Date -f yyyy-MM-dd)_Final-Diff-Report.csv" -NoTypeInformation

# Update Diff Doc Headers:
$diffDoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like '*_Final-Diff-Report.csv'})

$diffCont = Get-Content $diffDoc | select-Object -Skip 1

$diffCont | Set-Content $diffDoc

$diffHeaders = "UserPrincipalName","EmployeeID","Title","Department","ManagerSAM"

$diffDoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like '*_Final-Diff-Report.csv'})

$diffDocUpdate = Import-CSV -Path $diffDoc -Header $diffHeaders

$diffDocUpdate | Export-CSV -Path $diffDoc -NoTypeInformation



# Section 5 - ADUser Updates w/ Confirmation:
# Finalized - 24-02-25

# Commit Confirmation:
# Write-Warning "Confirm you wish to update the applicable titles / departments / managers found in '$diffDoc'" -WarningAction Inquire


# Prod Variable:
$diffDoc=Get-Item -Path (Get-ChildItem | Where {$_.Name -like '*_Final-Diff-Report.csv'})

# Testing Variable:
# $diffDoc = Get-Item -Path .\Diff-Test.csv

$diffUsers = Import-CSV -path $DiffDoc

foreach ($user in $diffUsers) {
    $Manager = $user.ManagerSAM
    $ADUser = Get-ADUser -Filter "userPrincipalName -eq '$($user.UserPrincipalName)'"

    if ($ADUser) {
        $ADuserUPN = $ADUser.userPrincipalName
        $modsApplied = $false 

        $currTitle = $ADUser.Title
        $currDepartment = $ADUser.Department
        $currManager = $ADUser.Manager

        if (-not [string]::IsNullOrEmpty($user.Title) -and $user.Title -ne $currTitle) {
                Set-ADUser -Identity $ADuser -Title $user.Title
                $modsApplied = $true 
                write-Host "'$ADuserUPN' Title has been updated to '$($user.Title)'"
            }

        if (-not [string]::IsNullOrEmpty($user.Department) -and $user.Department -ne $currDepartment) {
                Set-ADUser -Identity $ADuser -Department $user.Department
                $modsApplied = $true 
                write-Host "'$ADuserUPN' Department has been updated to '$($user.Department)'"
            }

        if (-not [string]::IsNullOrEmpty($Manager) -and $Manager -ne $currManager) {
                Set-ADUser -Identity $ADuser -Manager $Manager
                $modsApplied = $true 
                write-Host "'$ADuserUPN' Manager has been updated to '$($Manager)'"
            }

        if ($modsApplied -eq $true) {
            Write-Host "$ADuserUPN has been updated successfully"
        } else {
            Write-Host "No Changes Applied for user $ADUserUPN"
        }
    } else {
        Write-Warning "Failed to Update $($user.UserName)"
    }
}


# Section 6 - Doc Cleanup
# Gather All CSVs & Move to Dated Dir
# Finalized - 24-02-25

Get-ChildItem | Where {$_.Name -like '*.csv'} | Move-Item -Destination $origDir
```

### Conclusion:
That was a doozy of a first post.
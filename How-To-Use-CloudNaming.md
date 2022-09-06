# How To Use CloudNaming PowerShell Module

## Introduction

THe **CloudNaming** PowerShell module is designed to be used as a standalone tool or a component that can be called within an Azure DevOps pipeline to automatically generate resource names for the new sources to be created in Cloud.

It supports all the resources listed in Contoso's Cloud Naming standard document.

This document explains how it can be used to generate Cloud resource names.

## Instruction

### Installing the Module

The module code is located in the [**CloudNaming-Module Release Page**]([./CloudNaming](https://github.com/tyconsulting/CloudNaming-Module/releases)) or [**PowerShell Gallary**](https://www.powershellgallery.com/packages/CloudNaming). To obtain the module, you can simply download the from the release page, or install it from PowerShell Gallery using the following PowerShell command:

```powershell
Install-Module -Name CloudNaming -Repository PSGallery -force
```

>**NOTE:** This module requires PowerShell Core (6.0 or later). It does not work with Windows PowerShell due to a dependency.

If the module not located in one of the PowerShell's module directories, you will need to manually import the module first before using it

```PowerShell
Import-Module [path-to-module]/CloudNaming.psd1
```

### Using the Module

Once the module is installed from a PowerShell module repository or by copying to a folder listed in `$env:PSModulePath`, you can start using the module.

#### To list available commands

```PowerShell
Get-Command -Module CloudNaming
```

#### To access the help file for each command

```PowerShell
#GetCloudResourceName
Get-Help GetCloudResourceName -Full
#OR
Get-Help GetCloudResourceName -Online

#GetCloudNamingSupportedTypes
Get-Help GetCloudNamingSupportedTypes -Full
#OR
Get-Help GetCloudNamingSupportedTypes -Online

#NewCloudNamingConfigFile
Get-Help NewCloudNamingConfigFile -Full
#OR
Get-Help NewCloudNamingConfigFile -Online
```

### To find all supported resource types and details or each naming pattern

```powershell
GetCloudNamingSupportedTypes | convertFrom-Json | format-table
```

### To search all supported resource types with the "Virtual Machine" phrase for Azure

```powershell
#This will return both Virtual Machine and Virtual Machine Scale Set for Azure
GetCloudNamingSupportedTypes -searchString "virtual machine" -cloud 'azure' | convertFrom-Json | format-table
```

### To find all naming standard for Azure Virtual Machines by using regular expression in search string

```powershell
#This will only return Virtual Machine
GetCloudNamingSupportedTypes -searchString "^virtual machine$" -cloud 'azure' | convertFrom-Json | format-table
```

### To find all naming standard for VPC for all applicable clouds (aws and gcp in this case) by using regular expression in search string

```powershell
#This will only return Virtual Machine
GetCloudNamingSupportedTypes -searchString "^virtual private cloud network$" | convertFrom-Json | format-table
```

### To generate names for a particular resource type

Once you have identified the resource type abbreviation and the required parameter that makes up the name for this particular type, you can generate the name:

i.e. for storage account, the abbreviation is `sa` and the pattern is `{company}{resourceType}{environment}{location}{appIdentifier}{instance}`

```powershell
#Generate 2 names for Storage Account with starting sequence number of 1 (default value, no need to specify)
GetCloudResourceName -cloud 'azure' -type "sa" -company "abc" -environment P01 -location aue -appIdentifier "bizapp" -instanceCount 2 | convertFrom-Json
```

Output:

```
type description     names
---- -----------     -----
sa   Storage Account {saabcp01auebizapp01, saabcp01auebizapp02}
```

### To generate names for multiple resource types

ie. an application is hosted on Azure and it requires 1 VM, 1 Storage Account and 1 Key Vault, to generate all required names in 1 command:

```powershell
# for storage account, the abbreviation is `sa` and the pattern is `{company}{resourceType}{environment}{location}{appIdentifier}{instance}`
# for VM, the abbreviation is "vm" and the pattern is {resourceType}-{company}-{environment}-{workloadType}-{appIdentifier}-{instance}
# for Key Vault, the abbreviation is "kv" and the pattern is {resourceType}-{company}-{environment}-{location}-{appIdentifier}-{instance}
# to combine the requirements, "type", "company", "location", "environment", "appIdentifier" and "workloadType" need to be specified

GetCloudResourceName -type "sa", "kv", "vm" -company "abc" -environment "P01" -appIdentifier "bizapp" -location 'aue' -workloadType "App" -cloud 'azure' | ConvertFrom-Json
```

Output:

```
type description     names
---- -----------     -----
kv   Key Vault       {kv-abc-p01-aue-bizapp-01}
sa   Storage Account {saabcp01auebizapp01}
vm   Virtual Machine {vm-abc-p01-app-bizapp-01}
```

### Sample Azure DevOps YAML pipelines

Several example pipelines are provided in the in the **CloudNaming-Module** repository under [pipeline-examples/pipelines](https://github.com/tyconsulting/CloudNaming-Module/tree/master/pipeline-examples/pipelines) folder.

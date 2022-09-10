# PowerShell module for Cloud Naming Standard

This folder contains the CloudNaming PowerShell module.

| Version | Date | Author | Note |
| :-----: | :--: | :----- | :--- |
| 1.0.0 | 04/09/2022 | Tao Yang | Initial release |


## Running locally

When the module is not installed from a module registry or not placed in one of the default PowerShell module directories, you will need to manually import the module first:

```Powershell
Import-Module <path to CloudNaming.psm1>
```

## Documentation

The `CloudNaming` module contains three functions that can be used in generating Cloud resource names for your organization. The documentation for these three functions are listed below:

* [GetCloudNamingSuportedTypes](GetCloudNamingSupportedTypes-Command)
* [GetCloudResourceName](GetCloudResourceName-Command)
* [NewCloudNamingConfigFile](NewCloudNamingConfigFile-Command)

A PowerShell help file is also generated from above listed markdown files. it can be accessed within PowerShell:

```PowerShell
#Help for GetCloudNamingSuportedTypes
Get-Help GetCloudNamingSupportedTypes -full

#Help for GetCloudResourceName
Get-Help GetCloudResourceName -full

#Help for NewCloudNamingConfigFile
Get-Help NewCloudNamingConfigFile -full

```

## Instructions

* [**How To Use CloudNaming Module**](How-To-Use-CloudNaming)
* [**How To Update CloudNaming Json Configuration File**](Update-Json-Config-File)

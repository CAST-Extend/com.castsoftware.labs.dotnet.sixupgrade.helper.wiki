Welcome to the com.castsoftware.labs.dotnet.sixupgrade.helper wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension is an Helper for the .net to .net  migration projects in order to determine which methods in the .net project are not compatible
during .net upgrade.
This extension creates Report by scanning the source code aganist Microsoft Dotnet Upgrade Assistant Tool.

https://dotnet.microsoft.com/en-us/platform/upgrade-assistant

Extension is Compatible with AIP Console.

Use Cases:
1. Application Discovery for Modernisation Projects.

Extension Generates report with following details
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/main/Capture2.JPG)

PRE REQUISITES:
1. Install .net  latest version
https://dotnet.microsoft.com/en-us/download/dotnet/

2. Install visual studio
https://visualstudio.microsoft.com/downloads/

3. If your application is using Silverlight, please download the Silverlight SDK version.
copy the files to visual studio folder.

Source:
![image](https://github.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/assets/43200244/80c4172b-34d7-422e-8c6e-8939c64aa5ca")


Destination:
![image](https://github.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/assets/43200244/d1822e05-bc87-4b39-97c3-c9114892688d)

4. all the following workloads must be installed while installing Visual studio.

![image](https://github.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/assets/43200244/fbdaa676-e9a9-4461-987a-c066179674d8)

![image](https://github.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/assets/43200244/2fac4a47-3bee-4cfa-9648-c0051353709a)

5. open visual studio, continue without repository, click on Tools > Nuget Package Manager > Package Manager Settings.

 Install the nuget.org as package source and then 'Clear All Nuget Cache(s)' and then restore the packages. The error will go away.

Source: https://api.nuget.org/v3/index.json

![image](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/refs/heads/main/leQSg.png)

<a name="situation"></a>
# In what situation should you install this extension?
If AIP is used to Application discovery for .net to .net core migration, use this extension as an helper entity.

* Technology: .net
* Techno type: Programming Language
* KD: Yes
* FP count: No
* Sizing: Yes
* Quality: No

Transaction entry Point: None
Transaction end point: None

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.

Furthermore, it has been tested with:    
- CAST AIP 8.3.40

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

1. Install .net latest version

https://dotnet.microsoft.com/en-us/download/dotnet

2. Install visual studio
https://visualstudio.microsoft.com/downloads/


<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

None 

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio/AIP Console as usual.

<a name="checks"></a>
## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten

1. Read the BeforeApplicationExtensions log

"Running code at the Start an application.This extension installs Microsoft Dotnet Six Upgrade Assistant tool and Scans code"

Tool executed successfully-->

In the reports tab,
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.dotnet.sixupgrade.helper/main/Capture.JPG)

<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
##  List of custom objects
None

This translates to the following in CAST Enlighten: 

<a name="links"></a>

None

<a name="graphical"></a>
## Sample graphical view in Enlighten

None 
<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues
None
<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

## Version 1.0.1 Release Notes
* "Dotnet Six Migration Upgrade Assistant Message" property is saved on the dotnet object.

## Version 1.0.2 Release Notes
* Fixed a bug
## Version 1.0.3 Release Notes
* Fixed a bug
## Version 1.0.4 Release Notes
* Fixed a bug
## Version 1.0.5 Release Notes
* Extension uses upgrade-assistant 0.4.355802 version.
## Version 1.0.6 Release Notes
* fixed a bug on saving the object property.
## Version 1.0.7 Release Notes
* fixed a bug on saving the object property.
## Version 1.0.8 Release Notes
* supports apps analyzed with fast scan
## Version 1.0.9 Release Notes
* fixed a bug on saving the object property.
## Version 1.0.10 Release Notes
* extension analyzes csproj/vbproj instead of sln since test projects are excluded during DMT process.
## Version 1.0.11 Release Notes
Remove debugging statements
## Version 1.0.12 Release Notes
Fixes long path issue
## Version 1.0.13 Release Notes
supports VBPROJ files
## Version 1.0.14 Release Notes
Fixed issue with finding references of namespace in source files
## Version 1.0.15 Release Notes
Tool now executes the latest version of upgrade-assistant tool
## Version 1.0.17 Release Notes
Tool now executes the latest version of upgrade-assistant tool. Only CSV is created.
## Version 1.0.18 Release Notes
* Fixed a bug
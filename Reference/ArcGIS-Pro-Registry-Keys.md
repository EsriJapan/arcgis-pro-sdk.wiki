```text
Language:      C#
Subject:       ArcGISPro Registry Settings
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

The following registry keys can be set to configure ArcGIS Pro, ArcGIS Pro add-ins, and configurations.

Note: Please refer to [Pro Plugin registry key](#pro-plugin-registry-keys) settings for use with Pro Plugin data sources. Please refer to [Manage Add-ins](https://doc.esri.com/en/arcgis-pro/latest/get-started/manage-add-ins.html) in the Pro application help for more information on the add-in manager.

## HKey Local Machine

These are administrator settings. They are located at `HKLM\Software\ESRI\ArcGISPro\Settings`

### Settings <u>_Values_</u>

#### AdminAddInLock  

REG_DWORD. When set to 0x01 (True), a user cannot change the Administrator **BlockAddIns** security level (via the Add-In Manager or the HKCU BlockAddIns Key). False is the default if no registry key is set.

#### AdminSettingsPath
String (REG_SZ). Set the value data to the path of the network share or local folder that contains the deployed Pro.settingsConfig file. For example above,  \\\dataserver1\ProSettings.

[Configure user machines to use Pro.settingsConfig](https://doc.esri.com/en/arcgis-pro/latest/get-started/application-setting-management.htm#GUID-55E1EC8E-354A-46C7-98A3-B6DAF848AA78)

#### BlockAddIns

REG_DWORD. These Blockaddins keys apply to add-ins and configurations.  

Use the following table of values:

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Load all add-ins regardless of whether or not they have digital signatures</td></tr>
<tr><td>1</td><td>Only load and use add-ins that are digitally signed by a trusted certificate authority</td></tr>
<tr><td>2</td><td>Only load and use add-ins that have been published by ESRI</td></tr>
<tr><td>3</td><td>loads add-ins from only administrative folders and that are digitally signed by a trusted publisher</td></tr>
<tr><td>4*</td><td>Do not load or execute any add-ins in this application</td></tr>
<tr><td>5</td><td>Load add-ins only from the administrator folders</td></tr>
</table>

Level 0 is the default if no registry key is set.   
*A value of 6 or greater can also be set.

Note: When set under HKLM, these are administrator settings. A user can only change the security level to something more secure than the administrator setting (via the Add-In Manager or the HKCU BlockAddIns Key). For example, if an administrator specifies that only trusted add-ins can load (level 1), a user can only change the setting to level 2 or greater.

The BlockAddIns security levels are equivalent to the following Add-In Manager Options settings in ArcGIS Pro:

<table>
<tr><td><b>Option</b></td><td><b>Equivalent Security Level</b></td></tr>
<tr><td>Load all Add-Ins without restrictions (Least Secure)</td><td>0</td></tr>
<tr><td>Require Add-Ins to be digitally signed by a trusted publisher</td><td>1</td></tr>
<tr><td>Load only Esri provided Add-Ins (Most Secure)</td><td>2</td></tr>
</table>

#### BlockCustomizeDialog  

REG_DWORD. Set to 0x01 (True) to disable Customize the Ribbon property sheet and 0x0 (False) to allow the Customize the Ribbon property sheet. False is the default if no registry key is set. The Customize the Ribbon property sheet is accessed via the Project options, Option button.

blockCustomizeDialog = 0x0 (False) (note the Customize the Ribbon option)

<div><span title="blockCustomizeDialog False"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/Options1.png" style="width: 80%; height: 80%"></span></div>

blockCustomizeDialog = 0x01 (True) (note the Customize the Ribbon option is removed)

<div><span title="blockCustomizeDialog True"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/Options2.png" style="width: 80%; height: 80%"></span></div>

#### BlockMajorUpdateNotifications

REG_DWORD. Set value to 1 (True) to block Pro major version software updates only (ex: Setting to 1 would prevent a Major version update such as ArcGIS Pro 2.8.0 to 3.0.0; but would not prevent a minor or patch update, such as ArcGIS Pro 2.8.0 to 2.8.1 or 2.9.0)

Refer to [Get ArcGIS Pro software updates](https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-installation-administration.htm#ESRI_SECTION1_CDFD8AFE2B4B4E5A912CB49E26A9B672)

#### BlockMajorAndMinorUpdateNotifications 

REG_DWORD. Set value to 1 (True) to block Pro major version and minor version software updates. Setting this DWORD to true will make configured machines available for patch updates only. (ex: Setting to 1 would prevent a Major and/or minor version update such as ArcGIS Pro 2.8.0 to 3.0.0 or 2.9.0; but would not prevent a patch update, such as ArcGIS Pro 2.8.0 to 2.8.1)

Note: New in ArcGIS Pro 3.2; not available in earlier versions. 

Refer to [Get ArcGIS Pro software updates](https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-installation-administration.htm#ESRI_SECTION1_CDFD8AFE2B4B4E5A912CB49E26A9B672)

#### BlockPerfMeter

Setting BlockPerfMeter=true will block (i.e. prevent) the ArcGIS Pro performance meter from running (i.e. ArcGIS Monitor)

Note: Any BlockPerfMeter value set in a ArcGISPro.Config.xml (within the Pro bin folder) trumps any BlockPerfMeter registry key setting.

#### CheckForUpdatesAtStartup  

REG_DWORD. Set value to 1 (True) to check for Pro Updates at start up and 0 (False) to prevent the check. True is the default if no registry key is set.

#### UpdateTargetVersion

UpdateTargetVersion is a string value (REG_SZ) that can restrict updates to the not exceed the specified version. For example, if UpdateTargetVersion is set to "3.5", then Pro can receive all patch updates for 3.5 and lower but will not be updated to any version greater than 3.5. Consult [Update ArcGIS Pro - Target a specific version for updates](https://doc.esri.com/en/arcgis-pro/latest/get-started/update-arcgis-pro.htm#ESRI_SECTION1_1502232C3E1B4C32A980B0B89ADCA1FB) in the Pro help for more information.

#### ConfigurationFolder

A string value (REG_SZ) whose value is the path to a local directory or share to search for configurations (.proConfigX). `ConfigurationFolder` will always be searched first before the default folder location at `C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`.    
**Note:** 
1. Only one path can be specified in `ConfigurationFolder`.  

#### ConfigurationName

A string value (REG_SZ) whose value is the name of a configuration (i.e. a .proConfigX) that will always be loaded on Pro start-up. `ConfigurationName` overrides any other configuration that has been specified.

#### DisableDMShortcut

DWORD. Setting this value to 0x01 (true) will disable the `Ctrl + Alt + M` keyboard shortcut that launches the Diagnostic Monitor. This is only useful in situations where, in hardened environments with significant security policies in place, launching the Diagnostic Monitor might trigger a Malware warning because of the keyboard hook listener used. When disabled, the Diagnostic Monitor can still be opened from the Help ribbon tab, or via the `/enablediagnostics` command line argument when launching Pro. 

### Settings <u>_Keys_</u>

#### Add-In Folders  

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. The Value data will be empty. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

In this example, two additional Add-in folders have been added: `C:\Data\AddinFolder1` and `C:\Data\AddinFolder2`

<div><span title="Add-in Folders Registry Key"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/AddInFoldersRegKey.png"></span></div>

<br/>
<br/>

Notes:  
* Within a configuration, in the Config.daml `AdditionalWellKnownFolders` can be specified which will be probed for add-ins before the folders specified in the registry. Consult [ProConcepts Configurations, AdditionalWellKnownFolder](ProConcepts-Configurations#additionalwellknownfolder) for details.
* When Configuration well-known folders are defined using the [Configuration Folders registry key,](#configuration-folders) these folders are automatically added to the add-in search path as well. So add-ins placed in these Configuration well-known folders will be loaded by Pro when you run the Configuration in that folder.

#### Configuration Folders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Configurations. The Value data will be empty. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

In this example, two additional Configuration folders have been added: `C:\Data\ConfigurationFolder1` and `C:\Data\ConfigurationFolder2`

<div><span title="Configuration Folders Registry Key"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/ConfigurationFoldersRegKey.png"></span></div>

<br/>
<br/>

#### UsePublicConfigurationFolders
Prior to ArcGIS Pro 2.2, Configurations were loaded by default from `C:\Users\Public\Documents\ArcGIS\ArcGISPro\Configurations` folder.  Use this key to load Configurations from this original location.

## HKey Current User

These are per user settings. They are located at `HKCU\Software\ESRI\ArcGISPro\Settings`

### Settings <u>_Values_</u>

#### BlockAddIns

REG_DWORD. BlockAddIns security level can be set by the user under the following conditions:

* There is no Administrator BlockAddIns security level set or the user BlockAddIns security level is greater than the Administrator BlockAddIns security level*
* The value of AdminAddInLock is 0x0 (False) or the value is not present

*If a user sets the BlockAddIns security level to a level less than an Administrator BlockAddIns security level it is ignored.

#### UpdateTargetVersion

UpdateTargetVersion is a string value (REG_SZ) that can restrict updates to the not exceed the specified version. For example, if UpdateTargetVersion is set to "3.5", then Pro can receive all patch updates for 3.5 and lower but will not be updated to any version greater than 3.5. Consult [Update ArcGIS Pro - Target a specific version for updates](https://doc.esri.com/en/arcgis-pro/latest/get-started/update-arcgis-pro.htm#ESRI_SECTION1_1502232C3E1B4C32A980B0B89ADCA1FB) in the Pro help for more information.

#### UserConfigLocationLocal

REG_STRING

ArcGIS Pro user.config setting's file "local" path.
Example: `C:\Users\user-name\AppData\Local\Esri\ArcGISPro_StrongName_yhpsrysqpn4fvmb0spwbakt5o5e50din\3.0.0.0\user.config`

#### UserConfigLocationRoaming

REG_STRING

ArcGIS Pro user.config setting's file "roaming" path.
Example: `C:\Users\user-name\AppData\Roaming\Esri\ArcGISPro_StrongName_yhpsrysqpn4fvmb0spwbakt5o5e50din\3.0.0.0\user.config`

#### ArcMonHTTPResponseSize

REG_DWORD

Increases the size of a decoded HTTP response body captured by the Diagnostic Monitor. Values are single-digit and represent the number of kilobytes to decode. Default value is `2` (2KB) if the value is undefined. 

Example: `5` would be a maximum of 5KB decoded. 

**Please note**, increasing this value can decrease the performance of ArcGIS Pro. Exercise caution when setting this value, and only increase it if it's required. 

### Settings <u>_Keys_</u>

#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. This is in addition to any Administrator folder locations specified in `HKLM\Software\ESRI\ArcGISPro\Settings\Add-In Folders`. This is equivalent to adding additional folders via the Add-In Manager Options in ArcGIS Pro.

## Pro Plugin Registry Keys

Pro Plugins use a different set of registry keys than Pro Add-ins and Configurations. Please use the following registry keys to configure Pro Plugins.  

Note: Plugin registry keys can only be set by hand. They **cannot** be set via the Pro Add-In Manager.

### Versioned Registry keys

Plugin datasource registry keys follow the general pattern of:

`HKLM or HKCU\Software\ESRI\ArcGISPro<version>\Settings`  

Notice the `ArcGISPro<version>` component of the path. `<version>` must be the equal to the current version of ArcGIS Pro installed. For example, if your current version of Pro is 3.0 then the key would be `ArcGISPro3.0`. If your current version of Pro is 3.1 then the key would be `ArcGISPro3.1` and so on.

Note: Well-known folders must be **explicitly** set for any given release. Therefore an HKLM and HKCU well-known key must be set _individually_ for a 3.0, 3.1, 3.2 and so on. This is different than the default folder behavior with plugins whereby the addin manager automatically scans all `C:\Users\<username>\Documents\ArcGIS\AddIns\ArcGISPro<version>` folders backwards from the current release for plugins (eg at Pro 3.2, addin manager would automatically scan a `AddIns\ArcGISPro3.2`, `AddIns\ArcGISPro3.1`, and `AddIns\ArcGISPro3.0` folder).

### HKLM

These are administrator settings. They are located at `HKLM\Software\ESRI\ArcGISPro<version>\Settings`.

#### AdminAddInLock  

REG_DWORD. When set to 0x01 (True), a user cannot change the Administrator **BlockAddIns** security level (via the HKCU BlockAddIns Key) for Plugins. False is the default if no registry key is set.

#### BlockAddIns

REG_DWORD. These Blockaddins keys apply to **Plugins**. The BlockAddIns security levels for Plugins are independent of the BlockAddIns security levels set for Add-ins.

Use the following table of values:

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Load all plugins regardless of whether or not they have digital signatures</td></tr>
<tr><td>1</td><td>Only load and use plugins that are digitally signed by a trusted certificate authority</td></tr>
<tr><td>2</td><td>Only load and use plugins that have been published by ESRI</td></tr>
<tr><td>3</td><td>loads plugins from only administrative folders and that are digitally signed by a trusted publisher</td></tr>
<tr><td>4</td><td>Do not load or execute any plugins in this application</td></tr>
</table>

Level 0 is the default if no registry key is set.   

#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Plugins. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

### HKCU

These are per user settings. They are located at `HKCU\Software\ESRI\ArcGISPro<version>\Settings`

#### BlockAddIns

REG_DWORD. BlockAddIns security level can be set by the user under the following conditions:

* There is no Administrator BlockAddIns security level set for Plugins or the user BlockAddIns security level is greater than the Administrator BlockAddIns security level*
* The value of AdminAddInLock in the HKLM hive (for Plugins) is 0x0 (False) or the value is not present

*If a user sets the BlockAddIns security level to a level less than an Administrator BlockAddIns security level it is ignored.
  
#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Plugins. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.


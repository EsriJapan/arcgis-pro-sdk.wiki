```text
Language:      C#
Subject:       Framework 
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:  Esri, https://www.esri.com  
Date:          11/05/2026 
ArcGIS Pro:    3.8  
IDE:           Visual Studio 2026, Visual Studio Code 
```

This guide contains advanced concepts regarding ArcGIS Add-ins and Configurations.

* [Configure build server to build add-ins and configurations](#configure-build-server-to-build-add-ins-and-configurations)
  * [Method 1: Using ArcGIS Pro Extensions Nuget](#method-1-using-arcgis-pro-extensions-nuget)
  * [Method 2: Manual configuration of build server](#method-2-manual-configuration-of-build-server)
* [Command line build](#command-line-build)
* [Add-in versioning](#add-in-versioning)
  * [Plugin versioning](#plugin-versioning)
* [Add-in loading scheme](#add-in-loading-scheme) 
  * [1. Configurations defined well-known folders](#1-configurations-defined-well-known-folders)
  * [2. Admin well-known folders](#2-admin-well-known-folders)
  * [3. Current User well-known folders](#3-current-user-well-known-folders)
  * [4. Default folder](#4-default-folder)
  * [5. Plug-in Default folder](#5-plug-in-default-folder)
  * [Plug-in Loading Scheme](#plug-in-loading-scheme)
  * [Control order of add-in loading using DAML](#control-order-of-add-in-loading-using-daml)
* [Configuration loading scheme](#configurations-loading-scheme)
* [ArcGIS Pro Assembly references in your project](#arcgis-pro-assembly-references-in-your-project)
* [Loading 3rd Party Assembly References](#loading-3rd-party-assembly-references)
  * [Side by Side Loading to Resolve Addin Dependencies](#side-by-side-loading-to-resolve-addin-dependencies)
  * [AssemblyLoadContextID](#assemblyloadcontextid)
* [Obfuscation](#obfuscation)
* [Display End user license agreement, EULA, with Addin installation](#display-end-user-license-agreement-eula-with-addin-installation)
* [Bypassing Pro Shortcut Key Filtering on Dockpanes](#bypassing-pro-shortcut-key-filtering-on-dockpanes)

********

## Configure build server to build add-ins and configurations

The standard build process of an ArcGIS Pro add-in and configuration will install the add-in or configuration for debugging purposes after the compilation completes. The installation process will fail if ArcGIS Pro is not installed on the build machine resulting in a build failure. Although not an issue for developers actively coding, compiling, debugging, etc. on their own machines, requiring an install of ArcGIS Pro can be a problem for a build server environment.

Therefore, since version 1.4, build servers can be configured to compile add-ins and configurations without installing ArcGIS Pro. It is still necessary to deploy the ArcGIS Pro extension assemblies, etc. to the build server in their correct locations to satisfy compilation requirements. 

### Method 1: Using ArcGIS Pro Extensions Nuget
The recommended approach to build add-ins and configurations on a server is to use the [**ArcGIS Pro Extensions NuGet**](ProGuide-ArcGIS-Pro-Extensions-NuGet).

Refer to the [instructions for using the ArcGIS Pro Nuget to build add-ins and configurations on build machines with continuous integration.](ProGuide-ArcGIS-Pro-Extensions-NuGet#install-instructions)

### Method 2: Manual configuration of build server

If for some reason, you do not want to use the NuGet,  follow these steps (Substitute your ArcGIS Pro bin folder location for `C:\Program Files\ArcGIS\Pro\bin`): 

1. From a machine that has ArcGIS Pro installed, copy the assemblies that your add-in/configuration references to a  `C:\Program Files\ArcGIS\Pro\bin` folder and `C:\Program Files\ArcGIS\Pro\bin\Extensions` folder on your build server respectively (assuming that the references use the default Pro location). Add-in/configurations/plugins also use the DAML schema (which is not necessary for compilation but will result in compilation  warnings if not found): `C:\Program Files\ArcGIS\Pro\bin\ArcGIS.Desktop.Framework.xsd`      
<br/>**Note:** In order to build an ArcGIS CoreHost application on a build server, you only need the following 2 ArcGIS Pro assemblies:
     * ArcGIS.Core.dll 
     * ArcGIS.CoreHost.dll

     Both these assemblies are found in the `C:\Program Files\ArcGIS\Pro\bin` folder. (Substitute your ArcGIS Pro bin folder location for `C:\Program Files\ArcGIS\Pro\bin`)

1. Copy `C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets` to your build server.  
Note: If space is not an issue, it may be simpler to copy the *_entire_* ArcGIS Pro bin folder and subfolders to your build server rather than attempting to resolve just those few dlls and files that are referenced by add-ins or configurations.

1. If you sign your add-in or configuration during the compilation process, you will also need ArcGISSignAddIn.exe.  To sign the add-in using ArcGISSignAddIn.exe, copy ArcGISSignAddIn.exe, ArcGISSignAddIn.dll, ArcGISSignAddIn.runtimeconfig.json and DADFLib.dll to your bin folder. Alternatively, you can download the [ArcGISSignAddIn.zip](https://github.com/Esri/arcgis-pro-sdk/releases) file from the [ArcGIS Pro SDK Resource download location](https://github.com/Esri/arcgis-pro-sdk/releases).  This zip file contains the files you will need to sign the add-in/configuration on a build server. 

1. Build your Pro add-in or configuration.  The .esriAddInX, .proConfigX, or .esriPlugin file will be created in your project's output folder. It will not be installed.

## Command line build
Use MSBuild.exe to build ArcGIS Pro Add-ins, Configurations, Plugins and Core Host Applications.  Here is the command line syntax to be used to build these Pro SDK projects.

```cmd
"<Path-to-MSBuild>\MSBuild.exe" "MyAddIn.csproj" -t:rebuild
```

## Add-in Versioning

Add-ins and configurations contain two versions:

 * desktopVersion
 * version

The versions are stored as attributes on the DAML AddInInfo element:

```xml

<AddInInfo id="{43ea84e4-7b44-4d76-80ba-44095ba768b4}" version="1.0" desktopVersion="3.2.49714">
   ...
</AddInInfo>
```

These attributes are required.

**desktopVersion**  
This is the minimum version of **ArcGIS Pro** that is required to load a particular add-in or configuration. The value of the `desktopVersion` attribute is derived from the installed version of _ArcGIS Pro_, therefore, and not from the installed version of the Pro SDK. (Ideally, developers should keep the two in-sync, and this is recommended, but it is not required.*) `desktopVersion` is generated when the add-in or configuration Visual Studio project is created and it should **not** be changed unless you intend to migrate your add-in or configuration to a different version of Pro. 

&#42;There are certain incompatibilities between different versions of the Pro SDK and ArcGIS Pro if developers do let them get out of sync. For example Pro and Pro SDK versions 3.2 and earlier use .NET 6 whereas current versions use .NET 8. However, generally speaking, using an older SDK with a newer Pro install should still generate compile-able code from the project and item templates. A newer SDK with an older Pro, however, will not work.

Add-ins and configurations are **forwards** compatible across all _minor_ versions of ArcGIS Pro. Add-ins and configurations are not forward compatible across major versions (eg 2.x, 3.x, etc). Add-ins and configurations are not backwards compatible across **any** versions of ArcGIS Pro.

For example: 

An add-in was created with a desktopVersion=`3.0.xxxx` (build number is ignored for desktopVersion). It requires as a minimum, ArcGIS Pro 3.0 to load but can additionally be loaded by ArcGIS Pro 3.1 (and a 3.2, 3.3, etc.). It **cannot** be loaded by ArcGIS Pro 2.x (no backward compatibility). Note: It could not be loaded by an ArcGIS Pro 4.0 or later when that becomes available (forwards compatible across minor versions only).

An add-in was created with a desktopVersion=`2.8.xxxx` (build number is ignored for desktopVersion). It requires as a minimum, ArcGIS Pro 2.8 to load. It can also be loaded by ArcGIS Pro 2.9. It **cannot** be loaded by ArcGIS Pro 2.7 or earlier (no backward compatibility). It **cannot** be loaded by an ArcGIS Pro 3.0 or later (forwards compatible across minor versions only).

Consult the [ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) if you need to migrate your 2.x add-in or configuration to 3.0.

**version**  
`version` is the version of the add-in or configuration and is metadata provided to the add-in or configuration author for their own use. It should be edited by hand as necessary or see the [ProGuide: How to Increment Addin Version Number](ProGuide-How-to-Increment-Addin-Version-Number) on how to automate that change.

If multiple versions of the **same** Add-in are installed on the **same** machine (eg in different well-known folders) then the latest add-in version is the version that will be loaded _[[regardless]]_ of the order in which the well-known folders and default user folder are processed. Version comparison is evaluated for `Major.Minor.Build.Revision` components. The order or precedence being from left (Major version component - highest precedence) to right (Revision version component - lowest precedence).

For example:

Assuming no issues with `desktopVersion`: Two versions of an add-in are installed on a system. One DAML contains `version=1.0.3`. One DAML contains `version=1.1.0.0`. The `version=1.1.0.0` of the add-in will be the version that loads.

Assuming no issues with `desktopVersion`: Two versions of an add-in are installed on a system. One DAML contains `version=1.4`. One DAML contains `version=3.0`. The `version=3.0` of the add-in will be the version that loads.

### Plugin Versioning

Plugin data sources contain a `Config.xml`, not a `Config.daml` as is the case with add-ins and configurations. Plugins' schema follows 10x addins. They have a `<Version.../>` _element_ specifying the version of the plugin and a `<Target .../>` element with a `version` attribute specifying the minimum version of ArcGIS Pro. An example Config.xml is shown below: 

```xml
<ESRI.Configuration ...>
  <Name>Example SimplePointPlugin Datasource</Name>
  ...
  <Version>1.0</Version>
  ...
  <Targets>
    <Target name="ArcGISPro" version="3.0" />
```

Other than that, the rules for versioning of plugins apply the same as described for add-ins and configurations.

## Add-in Loading Scheme

ArcGIS Pro framework will detect and load add-ins from "well-known" folders and the logged on user's default folder at start-up. The order of precedence in processing well-known folders and the default folder for add-ins is as follows:

 1. Well-known folders declared within the DAML of a Configuration. See [Addins Child Elements](ProConcepts-Configurations#addins-child-elements)
 1. Admin well-known folders. See [HKLM Add-in Folders](ArcGIS-Pro-Registry-Keys#settings-keys)
 1. Current user well-known folders. See [HKCU Add-in Folders](ArcGIS-Pro-Registry-Keys#settings-keys-1)
 1. Default folder

Add-ins within a given well-known folder are loaded in alphabetical order determined by their id. Consult [Manage Add-ins](https://doc.esri.com/en/arcgis-pro/latest/get-started/manage-add-ins.html#ESRI_SECTION1_E3B2CEF7CC1E4472A765B005F5922B26) in the Pro application help for more information on the add=in manager and well-known folders.

### 1. Configurations defined well-known folders

If you are running an [ArcGIS Pro Managed Configuration](ProConcepts-Configurations) you can define well-known folders for add-ins as part of your configuration DAML definition. Configurations are defined in DAML using a `Configuration` top-level element. Within the configuration DAML, add an `AddIns` child element that, in turn, can contain a collection of `AdditionalWellKnownFolder` elements, 1 per well-known folder. Any well-known folder specified as part of a configuration will be processed before any others (admin, user, default). See [ProConcepts Configurations, AdditionalWellKnownFolder](ProConcepts-Configurations#addins-child-elements) for more details.

In the following DAML snippet a managed configuration has been defined that defines one additional well-known folder `\\NetworkShare\public\add-ins-config`. When ArcGIS Pro runs this particular configuration it will scan its well-known folder first for any add-ins.

```xml
<Configuration>
  <ConfigurationManager className="ConfigurationManager1"/>
   <AddIns>
    <AdditionalWellKnownFolder>\\NetworkShare\public\add-ins-config</AdditionalWellKnownFolder>
   </AddIns>
</Configuration>
```

### 2. Admin well-known folders

System administrators can define "Admin" folders by adding the `[Add-In Folders]` registry key to the `HKEY_LOCAL_MACHINE` hive. Add a string value, which is the full path to the well-known folder, for each well-known folder you want to add. ArcGIS Pro will search these folders at runtime for add-ins. See [HKLM Add-in Folders](ArcGIS-Pro-Registry-Keys#settings-keys)

For example: This operation adds the following registry key to the `HKEY_LOCAL_MACHINE` hive

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\ESRI\ArcGISPro\Settings\Add-In Folders]
"\\NetworkShare\public\add-in-hklm"=""

```

The folder `\\NetworkShare\public\add-in-hklm` would be searched before user specified well-known folders but after any well-known folders declared within a (active) configuration.

### 3. Current User well-known folders

At the user level, you can define well-known folders via the Add-In manager on the ArcGIS Pro backstage. In the Add-In Manager, click on Options > Add Folder... The folders defined here will be stored under [HKEY_CURRENT_USER\SOFTWARE\ESRI\ArcGISPro\Settings\Add-In Folders] in the registry. ArcGIS Pro will search any user-specified well-known folders at start up after any well-known folders declared within a configuration and any well-known folders specified in `HKLM\...\Add-In Folders`. See [HKCU Add-in Folders](ArcGIS-Pro-Registry-Keys#settings-values-1).

![well-known-folders](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Advanced-topics/well-known-folders.png "User level add-in well-known folders")

For example: This operation adds the following registry key to the `HKEY_CURRENT_USER` hive

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\ESRI\ArcGISPro\Settings\Add-In Folders]
"D:\add-in-hkcu"=""
```

The folder `D:\add-in-hkcu` would be searched before the default user folder but after any well-known folders declared within a (active) configuration or the `HKEY_LOCAL_MACHINE` hive.

### 4. Default folder  

By default when you install an add-in using the Esri supplied Add-in Installation Utility ("RegisterAddin.exe") or build an add-in within Visual Studio, it gets installed to `C:\Users\<userName>\Documents\ArcGIS\AddIns\ArcGISPro`. At start-up ArcGIS Pro will always load add-ins from this default location. The default location will be scanned last. 

### 5. Plug-in Default folder  

By default when you install a plug-in datasource using the Esri supplied Add-in Installation Utility ("RegisterAddin.exe") or build a plugin datasource within Visual Studio, it gets installed to a versioned ArcGISPro folder. The version corresponds to the installed version of Pro, e.g. `C:\Users\<userName>\Documents\ArcGIS\AddIns\ArcGISPro3.3` where "3.3" is the installed version. In addition, because Plugins support forwards compatibility across minor versions (same as addins), previously installed plugins with the **same** major version and **lesser** minor version will also be loaded. So, in this example, assuming the installed version of ArcGIS Pro was 3.3, plugins within an ArcGISPro3.0, ArcGISPro3.1, and/or ArcGISPro 3.2 folder would all be loaded (assuming they were not the same plugin). A plugin datasource installed to an ArcGISPro3.4 folder would not. 

### Plug-in Loading Scheme  

Plugins follow the same scheme as add-ins with the exception that additional well-known folders for plugins cannot be specified within the DAML of a Configuration.

### Control order of add-in loading using DAML  

In certain situations, you may need one add-in to be able to update the UI created by another add-in (eg to add or remove a button to/from a group defined in the another add-in's DAML). In this case, you need the add-in you are updating to be loaded **before** your add-in (so your DAML _can_ update it), regardless of which well-known folder it is located in. 

A `<dependency/>` element is required to control the add-in loading order and to resolve any "cross-addin" dependencies within the Config.daml. Add a name attribute to the `<dependency>` element set to the id of the add-in you depend on. The id of an add-in can be found in its Config.daml on the `AddinInfo` element.

For example:

```xml
<ArcGIS ...>
   <AddinInfo ...>
      ...
   </AddinInfo>

   <!--Add-in "A" will include this snippet in its Config.daml-->
   <dependencies>
     <dependency name="{c1a60c8f-2f6f-4198-a5d6-ea964ebf678c}" /> <!-- id of "Add-in B" -->
  </dependencies>

  <modules>
```  

In this case, the given add-in, "Add-in A", will load after its add-in dependency, "Add-in B", regardless of their location within any well-known folders or default folder.

## Configurations Loading Scheme

When a configuration is specified on the [command line](ProGuide-Command-line-switches-for-ArcGISPro.exe#run-the-named-managed-configuration) or in the registry, the ArcGIS Pro framework will probe for the configuration in the following order:

 1. A well-known folder declared within the [Configuration Folders](ArcGIS-Pro-Registry-Keys#configuration-folders) registry key.
 1. The default configuration folder:
     `C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`

Only one configuration can be loaded per session.

Note: Refer to [Registry Keys: UsePublicConfigurationFolders](ArcGIS-Pro-Registry-Keys#usepublicconfigurationfolders) for use of <b>UsePublicConfigurationFolders</b> registry key. This alters the probed configuration folder location.

## ArcGIS Pro Assembly references in your project  

When adding additional ArcGIS Pro Assembly references to your project in Visual Studio, ensure the Copy Local property is either empty or set to No. Setting Copy Local to Yes on ArcGIS Pro Assembly references can cause the ArcGIS Pro application to crash if it encounters mis-matched (older versions of) assemblies in the addin Assembly Cache.

## Loading 3rd Party Assembly References

In loading your addin assemblies, ArcGIS Pro uses the AssemblyLoadContext: `System.Runtime.Loader.AssemblyLoadContext.Default` for .NET. `AssemblyLoadContext.Default` is documented [here](https://docs.microsoft.com/en-us/dotnet/core/dependency-loading/default-probing).

If an assembly or dependency cannot be resolved by the AssemblyLoadContext.Default resolver, Pro will probe the following locations, in order:

1. The ArcGIS Pro bin folder
1. The add-in, configuration, or plugin install folder
1. The add-in, configuration, or plugin assembly cache folder*

*3rd party assembly references are added to the .esriAddinX, .proConfigX, or .esriPlugin archive respectively within an archive folder called "Install" during compilation. Additional dlls (e.g. native dlls) can also be added to the Install folder by adding them into the project as content at the root level with Build Action **_None_** and "Copy to Output Directory" set to either "Copy always" or "Copy if newer".

At runtime, the archive's Install folder contents (i.e. the dlls and whatever else has been added there) are copied to the ArcGIS Pro assembly cache. The assembly cache is updated by the Pro Framework on start-up whenever the date of an archive being loaded is more recent than the date of its corresponding assembly cache folder.

Each archive's Install content is copied to a subfolder within the AssemblyCache named with the GUID id of its parent add-in, configuration, or plugin. When the archive is loaded, 3rd party assemblies in its assembly cache are also loaded (on demand, when types within them are referenced).

The Assembly cache is located at `C:\Users\<user_name>\AppData\Local\ESRI\ArcGISPro\AssemblyCache` folder but is hidden by default (within Windows Explorer). Change your folder view settings to see the `AssemblyCache` directory (uncheck 'Hide protected operating system files' in Folder Options).  Note: plugins are deployed to a versioned ArcGIS Pro assembly cache folder. So, for example, at ArcGIS Pro 3.0, plugin assemblies would be copied to `C:\Users\<user_name>\AppData\Local\ESRI\ArcGISPro3.0\AssemblyCache`, at 3.1 `C:\Users\<user_name>\AppData\Local\ESRI\ArcGISPro3.1\AssemblyCache`, and so forth.

**.NET does not support the GAC. The GAC is supported for .NET Framework applications only.

### Side by Side Loading to Resolve Addin Dependencies

Starting at 3.5, addins and configurations can be loaded into their own assembly load context. Each assembly load context can load it's own version of an assembly allowing addins to each load their own version of addin assembly dependencies (to avoid conflicts), something that is not currently possible at 3.4 and earlier. More information on assembly load contexts can be found here: [Microsoft Learn - About System.Runtime.Loader.AssemblyLoadContext](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext).

This setting makes sure each add-in runs independently so that it doesn't interfere with others. This helps avoid problems caused by different add-ins using different versions of the same components. It also makes the system more stable—if one add-in has an issue, it’s less likely to affect the rest of the application.

**3.5 Procedure**  
At 3.5, addins and configurations **must set a registry key** to be loaded into their own context. The default behavior, at 3.5, without the registry key being set or set to 0, is to use the `AssemblyLoadContext.Default` for addins and their dependencies. To opt-in for the independent AssemblyLoadContext behavior, set either the:

 `HKLM\Software\ESRI\ArcGISPro\Settings\SideBySideAddIns = 1` (DWORD) or 
 `HKCU\Software\ESRI\ArcGISPro\Settings\SideBySideAddIns = 1` (DWORD).  

**3.6+ Procedure**  
At 3.6, the registry key has been removed and the default behavior of the application now uses an application administrator setting `UseSideBySideAddins` - refer to Pro [Application settings available for administrator control](https://doc.esri.com/en/arcgis-pro/latest/get-started/administrator-settings-list.html). The default value for `UseSideBySideAddins` is `false` or "off". This retains the default behavior at 3.5 and prior. The setting is also available as a checkbox on the Addin Manager backstage tab in Pro:

![AddinMgrSidebySide2.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/AddinMgrSidebySide2.png)

To load addins side by side (into their own context) to prevent version assembly conflicts, users should check the checkbox "on" (and/or set the UseSideBySideAddins administrator setting to `true`).

### AssemblyLoadContextID

Starting at 3.7, addins can override the `UseSideBySideAddins` by setting an AssemblyLoadContextID within the Config.daml. AssemblyLoadContextID, if present, should be added to the `<AddInInfo ...>` element. Addins with an AssemblyLoadContextID will be loaded into the an assembly load context identified by/named with whatever is the value in `<AssemblyLoadContextID>Can_be_any_arbitrary_string</AssemblyLoadContextID>`. If two or more addins share the same AssemblyLoadContextID then they will be loaded into the same context - i.e. they will _share_ the assembly load context. AssemblyLoadContextID's _are_ case-sensitive - meaning case matters.

If there is no AssemblyLoadContextID specified in the Config.daml then the addin load behavior defaults back to whatever is the current UseSideBySideAddins administrative setting (the default is _false_). 

```xml
<ArcGIS defaultAssembly="AcmeAddin.dll" defaultNamespace="..." ...>
  <AddInInfo id="{9e25ed1d-9f47-4680-95e8-7b2b0d0e7245}" version="1.0" desktopVersion="3.7">
    <Name>TestSxS</Name>
    <Description>Test the ArcGIS Pro SxS loading procedure</Description>
    <Image>Images\AddinDesktop32.png</Image>
    <Author>ArcGIS Pro SDK Team, arcgisprosdk@esri.com</Author>
    <Company>esri, http://www.esri.com</Company>
    <Date>6/18/2019 6:00:12 AM, 2019</Date>
    <Subject>Framework</Subject>
    <!-- AssemblyLoadContextID can be any alpha-numeric string - case matters! Note: the id string 
         'default' is reserved - see below for more information-->
    <AssemblyLoadContextID>6E997BC0-7074-4AB9-89A6-2E361925DC05</AssemblyLoadContextID>
    <!-- AssemblyLoadContextID>fred</AssemblyLoadContextID -->
    <!-- AssemblyLoadContextID>foo1</AssemblyLoadContextID -->
    <!-- AssemblyLoadContextID>bar2</AssemblyLoadContextID -->
    <!-- AssemblyLoadContextID>123456789</AssemblyLoadContextID -->
    <!-- AssemblyLoadContextID>etc_etc_etc</AssemblyLoadContextID -->
  </AddInInfo>
```

**AssemblyLoadContextID "default"**  

Addins can also use the reserved context name "default" (all lower-case) as the AssemblyLoadContextID value to override whatever is the current UseSideBySideAddins value to _ensure_ that the addin will always be loaded into the default load context of the Pro application: `<AssemblyLoadContextID>default</AssemblyLoadContextID>`. This is equivalent to the default behavior when there is no AssemblyLoadContextID and UseSideBySideAddins=false.

## Obfuscation

Obfuscation helps to protect the intellectual property contained in .NET applications. Obfuscation tools rearrange code blocks to complicate decompiling. They also might encrypt strings that contain sensitive data. ArcGIS Pro add-ins and configurations can be obfuscated using any 3rd party obfuscating tools. However there are certain guidelines to follow while obfuscating the add-ins and configurations so that you do not encounter run-time issues.

All classes that derive from [ArcGIS.Desktop.Framework.Contracts](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10280.html) should not be obfuscated. This includes the Module, ConfigurationManager, Button, Dockpane classes as well as all Plugin template classes in your add-in. `UserControls` in your add-in that serves as the `View` in the Framework's MVVM should also not be obfuscated.  This includes the XAML user controls and the code behind class for UI elements such as Dockpane, Pane, Property Sheet, etc in the add-in.  

## Display End user license agreement, EULA, with Addin installation  

To display an End user license agreement (EULA) when an Add-in or a Configuration is being installed add your EULA information to the add-in as a `EULA.rtf` file. The file must be an rtf. It must be named "EULA". Include the EULA file at the root of the add-in .csproj or .vbproj project file. Set the Build Content property of the Eula.rtf to `Content`. 

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/eula-addin-solution-explorer.png" width="50%">

When the add-in is installed using `RegisterAddin.exe` (as opposed to simply copying it) the EULA file will be extracted from the Add-In metadata and displayed in the Esri ArcGIS Add-In installation utility dialog. The end user will have to click the "I agree" check box in order to enable the "Install Add-In" button and proceed with your installation.

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/eula-addin-install-en.png" width="50%">

If localized Eula files are included in your add-in, the Add-In installation utility will display the localized version of the EULA. The localized Eula displayed will match ArcGIS Pro's language setting.  So, for example, if ArcGIS Pro is set to the French language, Eula.fr.rtf will be displayed in the installation dialog.

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/eula-addin-install-fr.png" width="50%">

In order to display a localized EULA, the localized EULA files must follow the specific naming convention shown below:

| Language        | Eula file   | 
| ------------- |-------------| 
| Czech| EULA.cs.rtf | 
| German     | EULA.de.rtf      | 
| Spanish | EULA.es.rtf      | 
| French | EULA.fr.rtf |
| Italian | EULA.it.rtf |
| Japanese | EULA.ja.rtf |
| Korean | EULA.ko.rtf |
| Polish | EULA.pl.rtf |
| Portuguese Brazilian | EULA.pt-BR.rtf |
| Russian | EULA.ru.rtf |
| Turkish | EULA.tr.rtf |
| Chinese Traditional| EULA.zh-TW.rtf|
|Chinese Simplified|EULA.zh-CN.rtf|

## Bypassing Pro Shortcut Key Filtering on Dockpanes

Pro framework filters for particular keypress combinations that are made within the application that can have [global shortcuts](https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-keyboard-shortcuts.html) assigned to them. Starting at **Pro 3.3**, you can turn off/block Pro's global shortcut filtering using the [BlockShortcuts](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24391.html) attached property within your dockpane .xaml declaration. Consult the ProGuide Dockpanes [Bypassing Pro Shortcut Key Filtering on Dockpanes](ProGuide-DockPanes#bypassing-pro-shortcut-key-filtering-on-dockpanes) topic for more information.
This topic provides a brief introduction to building stand-alone apps with the ArcGIS Pro ArcGIS.CoreHost and ArcGIS.Core assemblies.

ArcGIS.CoreHost.dll<br/>
ArcGIS.Core.dll<br/>

```text
Language:      C#
Subject:       CoreHost
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

#### In this topic 

- [ArcGIS.Core.dll](#arcgiscoredll)
- [Prerequisites](#prerequisites)
- [Build a new CoreHost application](#build-a-new-corehost-application)
  - [Host.Initialize](#hostinitialize)
  - [Initialize Sequence](#initialize-sequence)
  - [Automating Pro](#automating-pro)
  - [Editing Geodatabase Datasets](#editing-geodatabase-datasets)
  - [Building CoreHost applications with forward compatibility](#building-corehost-applications-with-forward-compatibility)
    - [Deployment Mode](#deployment-mode)
    - [Assembly Resolving](#assembly-resolving)
    - [Dotnet exec](#dotnet-exec)
  - [CET Mode and Host.Initialize startup issues](#cet-mode-and-hostinitialize-startup-issues)
- [Deployment](#deployment)

## ArcGIS.Core.dll

ArcGIS.Core.dll provides 64-bit access to the Geodatabase and Geometry classes used by ArcGIS Pro. This assembly can be referenced in either an ArcGIS Pro Add-in or embedded in a console or WPF app. Unlike in an add-in, when ArcGIS.Core.dll is used in a console app (or WPF app), you must first initialize the underlying environment by calling the static ```Host.Initialize``` method on the ```ArcGIS.Core.Hosting.Host``` class located in the ArcGIS.CoreHost assembly. After initialization, any of the ArcGIS.Core.dll types can be constructed and accessed. (Note: Attempting to access any of the ArcGIS Pro UI elements or types in other assemblies in an _ArcEngine-like_ fashion will crash your program). 

This topic walks you through the procedure for configuring your app to run ArcGIS.Core external to the ArcGIS Pro Add-in framework. 

## Prerequisites

1. ArcGIS Pro must be installed on either the developer machine or the host machine on which your program will be run.
2. You must configure your ArcGIS Pro license settings in one of the following ways:
   * Single Use License
   * Named User License --and--
     * Either:
     * Check the Authorize ArcGIS Pro to work offline check box on the Backstage tab --or--
     * Check the Sign me in automatically check box on the ArcGIS Sign In pop-up.     

**Note:** If you are using Single Use license mechanisms, you can configure Pro's licensing without a user interface (UI) by running the ArcGIS Pro setup program using Windows Installer command line parameters. Refer to the [Install ArcGIS Pro silently](https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-installation-administration.html) documentation to configure Single Use licenses for an un-attended option.

**Backstage** Authorize ArcGIS Pro to work offline

![Licensing options dialog](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_CoreHost/corehost-license.png)

**ArcGIS Sign In** Sign me in automatically (for Named User License)

![Sign me in automatically](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_CoreHost/corehost-signon.png)

## Build a new CoreHost application

The ArcGIS Pro SDK provides a Project Template called "ArcGIS Pro CoreHost application" that can be used to create a new CoreHost application project with the minimal required code already stubbed out.

### Host.Initialize

If you don't want to use the "ArcGIS Pro CoreHost application" project template, you can also manually create a new console application in Visual Studio. Add references to the following two DLLs, both located in the ArcGIS Pro bin folder:

* ArcGIS.CoreHost.dll
* ArcGIS.Core.dll

On the Build properties dialog box of your project, change the _Platform Target_ combo box to be **x64** (by default it will be Any CPU).

![Visual Studio Build Settings](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_CoreHost/corehost-vs2022.png)

In your code, add the ```[STAThread]``` attribute above the console's static ```Main(string[] args)``` method. The presence of the ```STAThread``` attribute forces the application's primary thread to initialize as an STA thread the first time the application does any interoperability work with COM (for example, via the first call to a type in ArcGIS.Core.dll).

![STAThread](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_CoreHost/tooltip.png)

Initialize the ```Host``` class before accessing any types within the ArcGIS.Core assembly. To initialize the ```Host``` class, call its static ```Initialize``` method:

```C#
class Program {
        //[STAThread] must be present on the Application entry point
        [STAThread]
        static void Main(string[] args) {

            //Call Host.Initialize before constructing any objects from ArcGIS.Core
            try {
                Host.Initialize();
            }
            catch (Exception e) {
                // Error (missing installation, no license, 64 bit mismatch, etc.)
                Console.WriteLine(string.Format("Initialization failed: {0}",e.Message));
                return;
            }

```

There is no return value. If initialization is successful, program execution will continue, and ArcGIS.Core functionality can be accessed. If initialization fails, a ```System.Exception``` will be thrown on the Initialize call.

Note: You do not need to call a shutdown method to unload the ArcGIS.Core assembly (similar to ```IAoInitialize.Shutdown``` in ArcObjects).
 
### Initialize sequence

```Host.Initialize``` checks:

1. Is the Program 64 bit?
2. Is the process COM threading model single-threaded apartment (STA)?
3. Is ArcGIS Pro installed?
4. Can ArcGIS Pro licensing be initialized? (See [prerequisites](#prerequisites)&#041;

Any failure in the initialization sequence will result in a ```System.Exception```. Check the returned message in the ```System.Exception``` from Host.Initialize, and take the appropriate corrective action.

### Automating Pro

Automating ArcGIS Pro Mapping is supported in **arcpy.mp**. You can find more information in [What is ArcPy?](https://doc.esri.com/en/arcgis-pro/latest/arcpy/get-started/what-is-arcpy-.html).

### Editing Geodatabase Datasets

In order to edit datasets in a Geodatabase while running ArcGIS.Core external to the ArcGIS Pro Add-in framework, the ArcGIS.Core.Data namespace provides the Geodatabase.ApplyEdits method. See [Editing in stand-alone mode](ProConcepts-Geodatabase#editing-in-stand-alone-mode) for more details.

### Building CoreHost applications with forward compatibility

The following discussion provides some guidelines you can follow to achieve forward compatibility with newer 3.x releases with your CoreHost standalone applications. To recap, "CoreHost" applications are simply .NET application exe's compiled against a target .NET framework matching the .NET version of the installed `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` assemblies (at the time of compilation). They are named 'CoreHost' applications because of the dependency on the `ArcGIS.CoreHost.dll` to initialize the underlying Pro licensing and native libraries.

#### Deployment Mode

The default deployment mode in Visual Studio is [Framework-dependent deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/?pivots=visualstudio#framework-dependent-deployment). In Framework-dependent deployment, FDD, the resulting exe is configured to target a _specific_ version of .NET and _that_ targeted .NET runtime is required to be on the environment when the app (i.e. your "CoreHost" exe) runs. This is the most convenient way to compile and publish an exe as the app simply uses the runtime on the machine, assuming it is compatible, but does have the disadvantage in that it needs to be recompiled if the target runtime _changes_. In FDD, the [`dotnet.exe` executable](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) acts as the host for FDD applications. Dotnet.exe finds the correct runtime version, loads it, and then executes the application's entry point. 

The converse publishing method is called [Self-Contained Deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/?pivots=visualstudio#self-contained-deployment), SCD, in which the application is compiled and published with all of the required .NET libraries, target runtime, and any app dependencies included with the exception of any native dependencies. SCDs have the advantage of not requiring the required .NET runtime to be installed on the target machine but they are much larger than an FDD application and probably need a custom installer to deploy them. Given that the Pro application _must_ already be deployed on the target machine on which your CoreHost app exe will be running, the required .NET runtime will also be deployed, along with the `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` assemblies, rendering any advantage of the self contained deployment method moot. SCD should **not** be used for CoreHost applications.

#### Assembly Resolving

Your CoreHost application requires references to the following ArcGIS Pro assemblies: ArcGIS.Core and ArcGIS.CoreHost. For purposes of forward compatibility, assembly resolution should be handled at runtime with an assembly resolver. To implement assembly resolving, you should:

1. Set the Copy Local attribute to 'No'. The default is 'Yes'. (Right click on the `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` dependencies in the VS solution explorer and select 'Properties')
1. Make sure 'Specific Version' is blank or set to 'No'.
1. Do **not** add _any_ Pro dependent code into your `Main(string[] args)` method. Instead, delete the default `Host.Initialize();` line added in automatically by the CoreHost application project template and place it in a new method that your "Main" method will invoke.
1. Add the assembly resolution code from the [CoreHostResolveAssembly](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/CoreHost/CoreHostResolveAssembly/Program.cs) sample into your application. Specifically, the line in Main that registers the assembly resolver: `currentDomain.AssemblyResolve += new ResolveEventHandler(ResolveProAssemblyPath);` and the method/methods that contain the actual resolution code itself.
1. To update the target framework, the target framework should be changed in the Application properties and the CoreHost application _recompiled_. 

#### Dotnet exec

Assuming you have followed all of the above steps for building your CoreHost app for forwards compatibility, you can potentially* avoid recompilation by invoking your (FDD) CoreHost application** directly from the command line or a script or shortcut via the [`dotnet exec`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) command. Two options you can use with `dotnet exec` for this purpose are:

* `--fx-version <version>` - where "version" is the (exact) installed .NET version to use to run the application. Use `dotnet --list-runtimes --X64` to list the installed runtimes.
* `--roll-forward <value>` where "value" is one of `LatestPatch`,`Minor`,`LatestMinor`,`Major`,`LatestMajor`,`Disable`. Microsoft describes each value as follows:
  * LatestPatch: Rolls forward to the highest patch version with the same major and minor version.  
  * Minor: Rolls forward to the highest minor version if the requested minor version is missing.  
  * Major: Rolls forward to the highest major and minor version if the requested major version is missing.  
  * LatestMinor: Rolls forward to the highest available minor version, even if the requested version is present.  
  * LatestMajor: Rolls forward to the highest available major version, even if the requested version is present.  
  * Disable: Disables roll-forward; the application will only run if the exact specified version is found. 

Generally speaking, "fx-version" will probably be the preferred option to use.

&#42;It depends on what assemblies, Nugets, etc your application may be dependent on and "their" dependencies.

&#42;&#42;You will be invoking the CoreHost output **.dll**, not the exe. When you compile a .NET application, there is both an output dll _and_ exe. The dll is actually your compiled application code while the exe is the platform specific wrapper to launch it.

Here are some command line examples. The CoreHost application is called `MyCoreHostApp`. Refer to [Select the .NET version to use](https://learn.microsoft.com/en-us/dotnet/core/versions/selection) for more information:

```
//Run MyCoreHostApp.dll using .NET version 10.0.5 - assumes 10.0.5 is installed on the machine or
//fx-version will fail
>dotnet exec --fx-version "10.0.5" "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Run MyCoreHostApp.dll using .NET with the highest patch version with the same major and minor version 
//as MyCoreHostApp targets installed on the machine - assumes there is a patched version 
//of the requested .NET MyCoreHostApp targets -with the same major and minor version- or "roll-forward" fails
>dotnet exec --roll-forward LatestPatch "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Run MyCoreHostApp.dll using .NET with whatever is the highest major version regardless of what the
//MyCoreHostApp targets. This will fail if the latest version of .NET on the machine is not compatible
//with MyCoreHostApp.dll
>dotnet exec --roll-forward LatestMajor "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Note:
//dotnet.exe is typically located at C:\Program Files\dotnet\dotnet.exe. If "C:\Program Files\dotnet" is 
//not in your PATH you will have to add it or give a fullpath reference to dotnet.exe
```
 
**Note:**
The community samples repository contains a command line app that allows you to automate the process of finding the correct release of .NET in order to ensure forward compatibility of your CoreHost application.  You can find the sample here: [RunCoreHostApp](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost/RunCoreHostApp)

### CET Mode and Host.Initialize startup issues

Starting with .NET 9, Microsoft changed the default CET mode (Control-flow Enforcement Technology mode) to "compatibility mode" by default (whereas in .NET8 and prior it was disabled by default). This can cause issues with your CoreHost exe startup time, noticeably delaying performance of `Host.Initialize(productCode)`, with CET set to compatibility mode due to Shadow Stack validation (a hardware-enforced read-only memory region that helps keep record of the intended control-flow of the program found on newer Intel processors). More information on CET mode can be found here [https://learn.microsoft.com/en-us/dotnet/core/compatibility/interop/9.0/cet-support] and here [Developer Guidance for Hardware-enforced Stack Protection](https://techcommunity.microsoft.com/blog/windowsosplatform/developer-guidance-for-hardware-enforced-stack-protection/2163340).

If you are experiencing a noticeable difference in startup time, specifically with Host.Initialize, going from .NET 8 (3.6) to .NET 10 (3.7, 3.8), set the CET compatibility mode to false to opt out of CET via `<CETCompat>false</CETCompat>`. Add this tag to the .csproj of your .exe in the very first or "top most" `<PropertyGroup>`:

```xml
<PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <AppendRuntimeIdentifierToOutputPath>false</AppendRuntimeIdentifierToOutputPath>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
    <GenerateAssemblyInfo>false</GenerateAssemblyInfo>
    <NoWarn>1591;CA1416</NoWarn>
    <OutputType>Exe</OutputType>
    <CETCompat>false</CETCompat>  <!-- added in the first property group -->
  </PropertyGroup>
```

When making this change, be sure to do it to the main project itself which will disable CET for the whole .NET process. Modules loaded after the initial execution .NET exe will inherit the disabled CET mode.

## Deployment

The prerequisites for deploying an executable taking advantage of ArcGIS.CoreHost.dll and ArcGIS.Core.dll are as follows:

1. ArcGIS Pro must be installed on the host machine.
2. The [licensing prerequisites](#prerequisites) must be met when the program is run.
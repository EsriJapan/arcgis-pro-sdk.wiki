```
Language:      cs
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          03/29/2021
ArcGIS Pro:    2.9
Visual Studio: 2019
```

This ProGuide explains the step by step process as was described in the DevSummit 2021 [ArcGIS Pro SDK .NET: Regression Testing your ArcGIS Pro Add-in](https://www.youtube.com/watch?v=apxqfcFXYUk&list=PLaPDDLTCmy4btgVu7omfiaw6PhKUzyk0M&index=20) technical session. Use it in conjunction with the technical session to learn how to create a unit test project in Visual Studio and author tests to test ArcGIS Pro Add-Ins.

##### In this topic

 * [Prerequisites](#prerequisites)
 * [Part 1: Create unit test project](#part-1-create-unit-test-project)
   * [Step 1. Add new project](#step-1-add-new-project)
   * [Step 2. Create a unit test project](#step-2-create-a-unit-test-project)
   * [Step 3. Create a runsettings file](#step-3-create-a-runsettings-file)
   * [Step 4. Configure runsettings file](#step-4-configure-runsettings-file)
   * [Step 5. Add references](#step-5-add-references)
   * [Step 6. Add TestEnvironment class](#step-6-add-testenvironment-class)
     * [Code change for Configurations](#code-change-for-configurations)
   * [Step 7. Add test methods](#step-7-add-test-methods)
 * [Part 2. Update Add-In project](#part-2-update-add-in-project)
   * [Step 1. Allow access to internal members](#step-1-allow-access-to-internal-members)
   * [Step 2. Update view-model constructor access modifier](#step-2-update-view-model-constructor-access-modifier)
   * [Step 3. Refactor CmdRefreshSwatches property](#step-3-refactor-cmdrefreshswatches-property)
   * [Step 4. Add UpdateCollection method](#step-4-add-updatecollection-method)
   * [Step 5. Run the tests](#step-5-run-the-tests)

## Prerequisites
1. If ArcGIS Pro is licensed using Named User license then it must be authorized to [work offline](https://pro.arcgis.com/en/pro-app/latest/get-started/start-arcgis-pro-with-a-named-user-license.htm). This is not required if ArcGIS Pro is licensed using either Single or Concurrent Use license.
2. Create a blank Pro project and import the Map.mapx file that is available in the ArcGIS Pro SDK Community Samples Data. Sample data for ArcGIS Pro SDK Community Samples can be downloaded from the [repo releases](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases) page.  If your test project already has a map named "Map" then delete the existing map before importing the attached .mapx file. For the purpose of running tests in this ProGuide it is okay to have broken layers in the map, it is important that the layer names and symbology remain unchanged.
3. Open the Map-Authoring/GetSymbolSwatch Add-In solution in Visual Studio. Clone the repo or download zip from [Esri/arcgis-pro-sdk-community-samples](https://github.com/Esri/arcgis-pro-sdk-community-samples).
4. Developers are encouraged to use this ProGuide in conjunction with the DevSummit 2021 (ArcGIS Pro SDK .NET: Regression Testing your ArcGIS Pro Add-in](https://www.youtube.com/watch?v=apxqfcFXYUk&list=PLaPDDLTCmy4btgVu7omfiaw6PhKUzyk0M&index=20) technical session
5. Download the example code used in the session and referred to in this guide from our [ArcGIS Pro SDK for .NET Technical Sessions](https://github.com/esri/arcgis-pro-sdk/wiki/tech-sessions#2021-palm-springs) page.
5. There are various paths **_hardcoded_** into the example code in this ProGuide. Please change the paths, as needed, to reflect the location of the referenced resources/dlls, etc. on your individual machine.

## Part 1. Create unit test project

The first step is to add a unit test project in the Add-In solution. You could also create a project in a new solution but it is preferable to create the test project in the same solution as the Add-In so that it is easier to run the tests as soon as the Add-In code is modified.

### Step 1. Add new project

In Visual Studio right click on GetSymbolSwatch solution, click on "Add" and then "New Project".

![Add new project](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/1_CreateANewProject.png)

### Step 2. Create a unit test project

In "Create a New Project" dialog search for "test framework". From the list of projects that show up select "Unit Test Project (.Net Framework)". Click "Next".

![Create a unit test project](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/2_NewUnitTestProject.png)

In "Configure your new project" dialog edit project name to "GetSymbolSwatchTests". Click "Create".

![Configure unit test project](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/2_ConfigureNewProject.png)

### Step 3. Create a runsettings file

In "Solution Explorer", right click on the "GetSymbolSwatchTests" project, click on "Add", and then "New Item". 

![Add runsettings file](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/3_AddRunsettingsFile.png)

Scroll through the list and select "XML File". Name the file "protests.runsettings" and click "Add".

![Create runsettings file](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/3_CreateARunsettingsFile.png)

Edit "protests.runsettings" file and replace the existing contents of the file with the settings shown below

```xml
<?xml version="1.0" encoding="utf-8"?>
<RunSettings>
  <RunConfiguration>
    <MaxCpuCount>0</MaxCpuCount>
    <ResultsDirectory>.\TestResults</ResultsDirectory>
    <TargetPlatform>x64</TargetPlatform>
    <TargetFrameworkVersion>Framework45</TargetFrameworkVersion>
    <TestSessionTimeout>9000000</TestSessionTimeout>
    <ExecutionThreadApartmentState>STA</ExecutionThreadApartmentState>
  </RunConfiguration>

  <LoggerRunSettings>
    <Loggers>
      <Logger friendlyName="trx" enabled="true" />
    </Loggers>
  </LoggerRunSettings>

  <DataCollectionRunSettings>
    <DataCollectors>
      <DataCollector friendlyName="blame" enabled="True" />
    </DataCollectors>
  </DataCollectionRunSettings>

  <MSTest>
    <TestTimeout>90000</TestTimeout>
    <MapInconclusiveToFailed>false</MapInconclusiveToFailed>
    <CaptureTraceOutput>true</CaptureTraceOutput>
    <DeleteDeploymentDirectoryAfterTestRunIsComplete>true</DeleteDeploymentDirectoryAfterTestRunIsComplete>
    <DeploymentEnabled>false</DeploymentEnabled>
    <AssemblyResolution>
      <Directory path="C:\Program Files\ArcGIS\Pro\bin\" includeSubDirectories="true"/>
    </AssemblyResolution>
  </MSTest>
</RunSettings>
```

Note the Pro installation path referenced in `<Directory path="....." />`. Change this to point to the Pro installation path on your machine.

### Step 4. Configure runsettings file
In Visual Studio click on "Test" menu, click on "Configure Run Settings", and then "Select Solution Wide runsettings File".

![Configure Runsettings](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/3_ConfigureRunsettings.png)

In the "Open Settings File" browse dialog that opens navigate to and select the runsettings file from the previous step. Click Open.

![Post Configure Runsettings](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/3_PostConfigureRunsettingsFile.png)

### Step 5. Add references
The test project should include all the references that are included in the Add-In project, including the Add-In project itself.

***
:bulb: An easy option to add reference assemblies that are in the Add-In project would be to open the "GetSymbolSwatch" Add-In project file (csproj) in a text editor like Notepad, copy the required references, and paste them in the "GetSymbolSwatchTests" project file.
***

In "Solution Explorer" expand "GetSymbolSwatchTests" project and right click on the "References" node. Click "Add Reference". 

In the "Reference Manager" dialog expand "Projects" node and select "Solution". Select the option to add "GetSymbolSwatch" project.

![Reference Add-In Project](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/4_ReferenceAddInProject.png)

In the "Reference Manager" dialog select "Browse" node. Click on the "Browse.." button to navigate and add all the ArcGIS Pro assemblies referenced in the Add-In project. 

Make sure "ArcGISPro.exe" from the "bin" folder is also selected, this isn't referenced in the Add-In project.

![Browse References](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/4_BrowseReferences.png)

In the "Reference Manager" dialog select "Assemblies" node. Search and select the following assemblies - "PresentationFramework", "System.Core", "System.Xaml", "System", and "WindowsBase".

![Framework References](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/4_FrameworkAssemblies.png)

Click OK.

Select all Pro assemblies, right click and select Properties.

![Framework References](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/4_SelectProAssemblies.png)

Modify "Copy Local" property and set it to False.

![Modify Pro References](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/4_ReferencesCopyLocalFalse.png)

### Step 6. Add TestEnvironment class
Right click on "GetSymbolSwatchTests" project, click on "Add", and then "Class". Name the new class "TestEnvironment.cs". 

![Add TestEnvironment class](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/5_AddNewClass.png)

Replace the contents of the file with the following code snippet.
```cs
using ArcGIS.Desktop.Core;
using ArcGIS.Desktop.Framework;
using ArcGIS.Desktop.Internal.Core;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System;
using System.Diagnostics;
using System.Windows.Markup;

namespace GetSymbolSwatchTests
{
  [TestClass]
  public static class TestEnvironment
  {
    [AssemblyInitialize()]
    public static void AssemblyInitialize(TestContext testContext)
    {
      StartApplication();
    }

    [AssemblyCleanup]
    public static void AssemblyCleanup()
    {
      StopApplication();
    }

    /// <summary>
    /// Starts an instance of ArcGIS Pro Application
    /// </summary>
    public static async void StartApplication()
    {
      var evt = new System.Threading.ManualResetEvent(false);
      System.Threading.Tasks.Task ready = null;

      var uiThread = new System.Threading.Thread(() =>
      {
        try
        {
          Application = new ProApp();
          ready = Application.TestModeInitializeAsync();
          evt.Set();
        }
        catch (XamlParseException)
        {
          throw new FatalArcGISException("Pro is not licensed");
        }
        catch (Exception ex)
        {
          throw ex;
        }
        finally
        {
          evt.Set();
        }

        System.Windows.Threading.Dispatcher.Run();
      });

      uiThread.TrySetApartmentState(System.Threading.ApartmentState.STA);
      uiThread.Name = "Test UI Thread";
      uiThread.IsBackground = true;
      uiThread.Start();

      evt.WaitOne(); // Task ready to wait on.

      if (ready != null)
      {
        try
        {
          await ready;
        }
        catch (Exception ex)
        {
          throw ex;
        }
      }
    }

    /// <summary>
    /// Shuts down the ArcGIS Pro Application instance
    /// </summary>
    [System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Design", "CA1031:DoNotCatchGeneralExceptionTypes")]
    public static void StopApplication()
    {
      try
      {
        if (Application != null)
          Application.Shutdown();
      }
      catch (Exception e)
      {
        //do not re-throw the exception here.
        Debug.Print("Application.Shutdown threw an exception that was ignored. message: {0}", e.Message);
      }
    }

    /// <summary>
    /// Get an instance of ArcGIS Pro Application
    /// </summary>
    public static ProApp Application { get; private set; }
  }
}
```

#### Code change for Configurations  

Make the following modification to `TestEnvironment` when testing a [Configuration](ProConcepts-Configurations). Use the [ProApp constructor overload](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic9180.html) that takes the _name_ of the configuration as the parameter:

```cs

public static async void StartApplication()
    {
      ...

      var uiThread = new System.Threading.Thread(() =>
      {
        try
        {
          //pass in the name of the configuration under test
          Application = new ProApp("MyConfiguration");
          ready = Application.TestModeInitializeAsync();
          evt.Set();
        }
        catch (XamlParseException) ...
        catch (Exception ex) ...
        finally ...
        ...
      });
      ...
    }
```

### Step 7. Add test methods
In "Solution Explorer" rename existing UnitTest1.cs to ShowSymbolSwatchDockpaneViewModelTests.cs. 

Replace the existing code with the following code snippet. In the ClassInitialize method update the path to ArcGIS Pro project that was created as part of the Prerequisites step.

```cs
using ArcGIS.Desktop.Core;
using ArcGIS.Desktop.Framework.Threading.Tasks;
using ArcGIS.Desktop.Mapping;
using GetSymbolSwatch;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace GetSymbolSwatchTests
{
  [TestClass]
  public class ShowSymbolSwatchDockpaneViewModelTests
  {
    static Map _map = null;
    static IEnumerable<Layer> _layers = null;

    [ClassInitialize]
    public static void ClassInitialize(TestContext testContext)
    {
      //=========================================
      //TODO: Change this path to point to the location of "DevSummit21.aprx" on your machine or to
      //whichever project you are using
      //
      Project project = Project.OpenAsync(@"..\DevSummit21\DevSummit21.aprx").Result;
      QueuedTask.Run(() =>
      {
        _map = project.GetItems<MapProjectItem>().Where(x => x.Name.Equals("Map")).FirstOrDefault().GetMap();
        _layers = _map.GetLayersAsFlattenedList();
      }).Wait();
    }

    [ClassCleanup]
    public static void ClassCleanup()
    {
    }

    [TestInitialize]
    public void TestInitialize()
    {
    }

    [TestCleanup]
    public void TestCleanup()
    {
    }

    [TestMethod]
    public async Task SwatchCountTest()
    {
      ShowSymbolSwatchDockpaneViewModel showSymbolSwatchDockpaneViewModel = new ShowSymbolSwatchDockpaneViewModel();

      //var cmdRefreshSwatches = showSymbolSwatchDockpaneViewModel.CmdRefreshSwatches;
      //await _map.OpenViewAsync();
      //cmdRefreshSwatches.Execute(null);

      await showSymbolSwatchDockpaneViewModel.UpdateCollection(_layers.OfType<FeatureLayer>());

      Assert.AreEqual(3, showSymbolSwatchDockpaneViewModel.SymbolSwatchInfoList.Count, "SymbolSwatchList does not contain expected number of swatches");

    }

    [DataTestMethod]
    [DataRow(0, "Cities", "CIMSimpleRenderer", null, DisplayName = "SimpleRenderer")]
    [DataRow(0, "Volcanos", "CIMClassBreaksRenderer", "127.000000 - 141.000000", DisplayName = "ClassBreaksRenderer")]
    [DataRow(1, "Volcanos", "CIMClassBreaksRenderer", "141.000001 - 165.000000", DisplayName = "ClassBreaksRenderer")]
    public async Task SwatchInfoTest(int swatchIndex, string featureLayerName, string rendererType, string note)
    {
      ShowSymbolSwatchDockpaneViewModel showSymbolSwatchDockpaneViewModel = new ShowSymbolSwatchDockpaneViewModel();
      await showSymbolSwatchDockpaneViewModel.UpdateCollection(_layers.Where((layer) => { if (layer.Name == featureLayerName) return true; else return false; }).OfType<FeatureLayer>());

      SymbolSwatchInfo swatchInfo = showSymbolSwatchDockpaneViewModel.SymbolSwatchInfoList[swatchIndex];
      Assert.AreEqual(featureLayerName, swatchInfo.FeatureClassName, "SwatchInfo feature layer name does not match expected value");
      Assert.AreEqual(rendererType, swatchInfo.RendererType, "SwatchInfo feature renderer type does not match expected value");

      if (note is null)
        Assert.IsNull(note);
      else
        Assert.AreEqual(note, swatchInfo.Note);
    }
  }
}
```

## Part 2. Update Add-In project
In Part 2 we will modify the Add-In project in order to resolve compile errors in "GetSymbolSwatchTests" project.

### Step 1. Allow access to internal members
In "Solution Explorer", expand "GetSymbolSwatch" project, and then expand "Properties" node. Double click on "AssemblyInfo.cs" to edit the file.

Scroll to the bottom of the file and add a new line with following statement

```cs
[assembly: InternalsVisibleTo("GetSymbolSwatchTests")]
```

### Step 2. Update view-model constructor access modifier
In "Solution Explorer" double click on "ShowSymbolSwatchDockpaneViewModel.cs" file to edit the file.

Add `internal` access modifier to `ShowSymbolSwatchDockpaneViewModel` constructor.

```cs
    internal protected ShowSymbolSwatchDockpaneViewModel() {
      BindingOperations.EnableCollectionSynchronization(SymbolSwatchInfoList, _lockCollection);
    }
```

### Step 3. Refactor `CmdRefreshSwatches` property
In this step and the following step we will refactor `CmdRefreshSwatches` property so that we can test the business logic in this property's getter.

First step is to get rid of `QueuedTask.Run` method in `CmdRefreshSwatches` property getter and replace it with a call to a new `UpdateCollection` that we are going to add in the following step.

```cs
public ICommand CmdRefreshSwatches
{
  get
  {
    return _cmdRefreshSwatches ?? (_cmdRefreshSwatches = new RelayCommand(() =>
    {
      SymbolSwatchInfoList.Clear();
      if (MapView.Active?.Map == null) return;
      var layers = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>();

      UpdateCollection(layers);
    }));
  }
}
```

### Step 4. Add `UpdateCollection` method
Insert the following code to add a new method called `UpdateCollection`

```cs
public async Task UpdateCollection(IEnumerable<FeatureLayer> layers)
{
  await QueuedTask.Run(() =>
  {
    foreach (FeatureLayer layer in layers)
    {
      CIMRenderer renderer = layer.GetRenderer();
      var types = renderer.GetType().ToString().Split(new char[] { '.' });
      var type = types[types.Length - 1];
      switch (type)
      {
        case "CIMSimpleRenderer":
          var simpleSi = GetSymbolStyleItem((renderer as CIMSimpleRenderer).Symbol.Symbol);
          var newSimpleSymbolSwatchInfo = new SymbolSwatchInfo(layer.Name, type, simpleSi.PreviewImage);
          lock (_lockCollection)
          {
            SymbolSwatchInfoList.Add(newSimpleSymbolSwatchInfo);
          }
          break;
        case "CIMUniqueValueRenderer":
          var uniqueValueRenderer = renderer as CIMUniqueValueRenderer;

          if (uniqueValueRenderer.Groups is null)
            continue;

          foreach (CIMUniqueValueGroup nextGroup in uniqueValueRenderer.Groups)
          {
            foreach (CIMUniqueValueClass nextClass in nextGroup.Classes)
            {
              CIMMultiLayerSymbol multiLayerSymbol = nextClass.Symbol.Symbol as CIMMultiLayerSymbol;
              var mlSi = GetSymbolStyleItem(multiLayerSymbol);
              var newMlSymbolSwatchInfo = new SymbolSwatchInfo(layer.Name, type, mlSi.PreviewImage)
              {
                Note = nextClass.Label
              };
              lock (_lockCollection)
              {
                SymbolSwatchInfoList.Add(newMlSymbolSwatchInfo);
              }
            }
          }
          break;
        case "CIMClassBreaksRenderer":
          var classBreaksRenderer = renderer as CIMClassBreaksRenderer;
          foreach (CIMClassBreak nextClass in classBreaksRenderer.Breaks)
          {
            var classBreakSymbol = nextClass.Symbol.Symbol as CIMSymbol;
            var mlSi = GetSymbolStyleItem(classBreakSymbol);
            var newMlSymbolSwatchInfo = new SymbolSwatchInfo(layer.Name, type, mlSi.PreviewImage)
            {
              Note = nextClass.Label
            };
            lock (_lockCollection)
            {
              SymbolSwatchInfoList.Add(newMlSymbolSwatchInfo);
            }
          }
          if (classBreaksRenderer.UseExclusionSymbol)
          {
            var classBreakSymbol = classBreaksRenderer.ExclusionSymbol.Symbol as CIMSymbol;
            var mlSi = GetSymbolStyleItem(classBreakSymbol);
            var newMlSymbolSwatchInfo = new SymbolSwatchInfo(layer.Name, type, mlSi.PreviewImage)
            {
              Note = classBreaksRenderer.ExclusionLabel
            };
            lock (_lockCollection)
            {
              SymbolSwatchInfoList.Add(newMlSymbolSwatchInfo);
            }
          }
          break;
        default:
          var defaultSymbolSwatchInfo = new SymbolSwatchInfo(layer.Name, type, null)
          {
            Note = "Sample code not implemented"
          };
          lock (_lockCollection)
          {
            SymbolSwatchInfoList.Add(defaultSymbolSwatchInfo);
          }
          break;
      }
    }
  });
}
```

Rebuild the solution and make sure all compilation errors are resolved.

### Step 5. Run the tests
If Test Explorer window isn't already open you can open this window from Visual Studio's "Test" menu, and then "Test Explorer".

Right click on a test and select the option to "Run".

![Run Tests](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Regression_Testing/6_RunTests.png)

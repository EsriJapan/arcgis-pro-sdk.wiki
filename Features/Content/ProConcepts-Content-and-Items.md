This ProConcepts will cover content in Pro, its usage, and relevant API functionality.

 ```text
Language:      C#
Subject:       Content
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026  
ArcGIS Pro:    3.8  
IDE:           Visual Studio 2026, Visual Studio Code
 ```

********

**In this topic**

 * [Overview](#overview)
 * [Project Content](#project-content)
   * [Project Units](#project-units)
 * [Projects](#projects)
 * [Portal Projects](#portal-projects) 
   * [Create Portal Project](#create-portal-project)
   * [Open Portal Project](#open-portal-project)
   * [Retrieve recently opened Portal Projects](#retrieve-recently-opened-portal-projects)
   * [Browsing Portal Projects](#browsing-portal-projects)
   * [Retrieve Portal Projects](#retrieve-portal-projects)
   * [Save Portal Projects](#save-portal-project)
   * [Portal Project Options](#portal-project-options)
 * [Application Options](#application-options)
   * [Download Options](#download-options)
 * [Portal Content](#portal-content)
   * [Portal Items](#portal-items)
   * [Portal Folders](#portal-folders)
   * [Portal Groups](#portal-groups)
   * [Portal Project Options](#portal-project-options)
 * [External Content](#external-content)
 * [ItemFactory and AddItem](#itemfactory-and-additem)
 * [ItemFactory and Import](#itemfactory-and-import)
 * [Items and Factories](#items-and-factories)
 * [Refresh items](#refresh-items)
 * [Getting Item Content](#getting-item-content)
   * [GetItems](#getitems)
   * [FindItems](#finditems)
   * [Geodatabase Content](#geodatabase-content)
 * [Item Metadata](#item-metadata)
 * [Catalog Context](#catalog-context)
   * [Getting Selected Items](#getting-selected-items)
   * [Selecting Items](#selecting-items)
   * [Specifying a Container](#specifying-a-container)]
   * [ProjectWindowSelectedItemsChangedEvent](#projectwindowselecteditemschangedevent)
   * [Public Containers](#public-containers)]
 * [Catalog Window](#catalog-window)
   * [Primary Content](#primary-content)
   * [Secondary Portal Content](#secondary-portal-content)
 * [Detecting Project Changes](#detecting-project-changes)
 * [Favorites](#favorites)
 * [Browse Dialog Filters](#browse-dialog-filters)
   * [Composite Filters](#composite-filters)
   * [Customizing Filters By Type ID](#customizing-filters-by-type-id)
   * [Customizing Filters By Flags](#customizing-filters-by-flags)
   * [Browse Places](#browse-places)
   * [Configure Filters in DAML](#configure-filters-in-daml)
 * [UI Controls](#ui-controls)
   * [Sign On](#sign-on)
   * [Recent Projects](#recent-projects)
   * [Recent Templates](#recent-templates)
 
<!--
 * [Portal Projects - Beta](#portal-projects---beta)
   * [Create Portal Project - Beta](#create-portal-project---beta)
   * [Open Portal Project - Beta](#open-portal-project---beta)
   * [Retrieve Portal Projects - Beta](#retrieve-portal-projects---beta)
   * [Save Portal Projects - Beta](#save-portal-project---beta)
-->

## Overview

In Pro, content is represented as [Items](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9110.html). There are two categories of Items:
 * Content that is stored in, or referenced by, the Project document. This content, is referred to as _project content_ (or project "items")* and includes maps, layouts, styles, toolboxes, folders, etc.
 * Content that is browsed by Pro and is external to the project. Content can be browsed from folders, portal and online, geodatabases, and toolboxes and includes text files, xml files, folders, database connection files, layer files, task files, mxds, sxds, etc. This content, is referred to as _external content_ (or external "items").

A complete list of the supported data types and items for Pro can be found [here](https://doc.esri.com/en/arcgis-pro/latest/help/projects/supported-data-types-and-items.html)

*Content can also be included within Favorites at 2.0.

## Project Content

Project content, or project "items", lives **within** the project. At some point in time, _project_ content is either added or imported into the project from an external source or is created (and saved) in a Pro session. Once in a project, content can be packaged and shared &#40;see [Project Package](https://doc.esri.com/en/arcgis-pro/latest/help/sharing/overview/project-package.html)&#41;

In the API, project "items" all include the suffix `ProjectItem` in their class name and derive from `ArcGIS.Desktop.Core.Item` (by way of a couple of internal classes not relevant to the public API). Project item classes implement the interface `IProjectItem`, [topic 15851](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15851.html), which is the required parameter type for adding and removing content to and from Pro: `Project.Current.AddItem(IProjectItem item)`, [topic 15947](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15947.html), and `Project.Current.RemoveItem(IProjectItem item)`, [topic 15951](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15951.html). Adding content to the project is discussed in detail in [ItemFactory and AddItem](#itemfactory-and-additem).

The public API currently provides the following project items:

| Class | Namespace | Assembly |
|-------|-----------|----------|
| [BusinessAnalystProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27469.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [FolderConnectionProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8950.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [GDBProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8955.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [HuffModelProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27480.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [LocatorsConnectionProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8987.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [SegmentationProfileProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27499.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [SegmentationProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27507.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [SegmentationTargetGroupProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27512.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [ServerConnectionProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9011.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [StatisticalDataCollectionProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20313.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [VariableListProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26069.html) | ArcGIS.Desktop.Catalog | ArcGIS.Desktop.Catalog.dll |
| [GeoprocessingProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11037.html) | ArcGIS.Desktop.GeoProcessing | ArcGIS.Desktop.GeoProcessing.dll |
| [KnowledgeGraphInvestigationProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31958.html) | ArcGIS.Desktop.KnowledgeGraph | ArcGIS.Desktop.KnowledgeGraph.dll |
| [LayoutProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11105.html) | ArcGIS.Desktop.Layouts | ArcGIS.Desktop.Layouts.dll |
| [ReportProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18673.html) | ArcGIS.Desktop.Layouts | ArcGIS.Desktop.Layouts.dll |
| [PresentationProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32195.html) | ArcGIS.Desktop.Layouts | ArcGIS.Desktop.Layouts.dll |
| [MapProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11937.html) | ArcGIS.Desktop.Mapping | ArcGIS.Desktop.Mapping.dll |
| [StyleProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12322.html) | ArcGIS.Desktop.Mapping | ArcGIS.Desktop.Mapping.dll |
| [TaskProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic13019.html) | ArcGIS.Desktop.TaskAssistant | ArcGIS.Desktop.TaskAssistant.dll |

<!--
<tr><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27468.html">BusinessAnalystProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

<tr><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27480.html">HuffModelProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

<tr><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27498.html">SegmentationProfileProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27506.html">SegmentationProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>
<tr><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27511.html">SegmentationTargetGroupProjectItem</a></td><td>ArcGIS.Desktop.Catalog</td><td>ArcGIS.Desktop.Catalog.dll</td></tr>

-->
### Project Units

Application units in Pro are represented by the `ArcGIS.Desktop.Core.UnitFormats.DisplayUnitFormat` class. The class contains both a measurement unit, `displayUnitFormat.MeasurementUnit`, for calculating measurements and a `displayUnitFormat.UnitFormatType` which controls how unit values are formatted. A DisplayUnitFormat can have one of 8 different UnitFormatTypes matching the same organization of units into [8 sub categories](https://doc.esri.com/en/arcgis-pro/latest/get-started/units-options.html) as on the Project options "units" dialog. The first five unit unit formats are geographic measures that are used to describe locations on the earth, while the last three are page and symbol measures that refer to the placement of objects on a page:

 * UnitFormatType.Distance: Distance units specify distances between locations.
 * UnitFormatType.Angular: Angular units specify distances on a sphere or spheroid.
 * UnitFormatType.Area: Area units measure the size of two-dimensional planes.
 * UnitFormatType.Location: Location units describe an absolute geographic location in x,y format. They are related to the coordinate system of the project.
 * UnitFormatType.Direction: Direction units reference a meridian to describe the spatial relationship between a direction and a reference axis.
 * UnitFormatType.Page: Page units, usually millimeters or inches, are used to arrange map elements on a layout page for printing.&#42;
 * UnitFormatType.Symbol2D: Symbol2D units are used to render dimensions of shapes, distance tolerances, and offsets both on a computer screen and on a printed map.&#42;
 * UnitFormatType.Symbol3D: Symbol3D units are used to render dimensions of shapes, distance tolerances, and offsets for three-dimensional symbols.&#42;&#42;

The list of available units of a given UnitFormatType, currently available in the current project, can be accessed via `DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type)` and the full list of all possible units, whether available in the current project or not, is accessed off  `DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(unit_type)`. The returned collections correspond to the list of units shown on the Project options unit dialog and the full list of units associated with each unit type, also on the Project options dialog, respectively.

&#42;The list of available units is fixed and cannot be changed.

&#42;&#42;The list of available Symbol3D units corresponds to the list of available UnitFormatType.Distance units. Changes made to the list of distance units automatically appear in the list of 3D symbol display unit formats.

Project unit format collections can always be accessed, even when a project is **_not_** open, however, changes made to the different collections of project unit formats can only be persisted if a project is currently open.

In this example, both the full list of all available units and current list of units in the project, is retrieved (for all UnitFormatTypes) from the DisplayUnitFormats singleton instance:

```cs
  QueuedTask.Run(() => {
    var unit_formats = Enum.GetValues(typeof(UnitFormatType)).OfType<UnitFormatType>().ToList();
   
    //The full list of unit formats
    System.Diagnostics.Debug.WriteLine("Full list\r\n");
    foreach(var unit_type in unit_formats) {
       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       var units = DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(unit_type);
       foreach(var unit in units) {
          var line = $"{unit.DisplayName}, {unit.UnitName}, {unit.UnitCode}:: {unit.MeasurementUnit.Name}";
          System.Diagnostics.Debug.WriteLine(line);
       }
    }

   System.Diagnostics.Debug.WriteLine("\r\nProject list\r\n");
    foreach(var unit_type in unit_formats) {
       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       var units = DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type);
       foreach(var unit in units) {
          var line = $"{unit.DisplayName}, {unit.UnitName}, {unit.UnitCode}:: {unit.MeasurementUnit.Name}";
          System.Diagnostics.Debug.WriteLine(line);
       }
    }
    ...
```

The list of which unit format choices are available for the current project can be updated via `SetProjectUnitFormats(replacement_list, replacement_default)` where "replacement_default" can be null. This is a complete replacement (not an add or update). Whatever entries are in the replacement list are set as the new list of available choices (accessed off the `GetProjectUnitFormats(...)` method). If a replacement default unit format is not specified (i.e. the replacement default parameter is null) then the existing default unit is retained. The entries in the "replacement list" must all be of the same UnitFormatType or an ArgumentException will be thrown. Attempting to change the list of units for Page, Symbol2D, and Symbol3D&#42; will throw an InvalidOperationException.

```cs
 //Must be on the QueuedTask.Run()
 //Get the full list of distance units
 var all_units = DisplayUnitFormats.Instance.GetPredefinedProjectUnitFormats(UnitFormatType.Distance);
 //keep units with an even factory code
 var list_units = all_units.Where(du => du.UnitCode % 2 == 0).ToList();
 //set them as the new distance unit collection. A new default is not being specified...
 DisplayUnitFormats.Instance.SetProjectUnitFormats(list_units);
 
```

&#42;Recall that the list of units for Page and Symbol2D are fixed and the list of available UnitFormatType.Symbol3D units is changed via the list of UnitFormatType.Distance units.

The currently selected default unit format for the given UnitFormatType can be accessed via `DisplayUnitFormats.Instance.GetDefaultProjectUnitFormat(unit_type)` and can be changed via `DisplayUnitFormats.Instance.SetDefaultProjectUnitFormat(displayFormatUnit)`. If a project is not currently open when SetDefaultProjectUnitFormat(...) is called, the change will be ignored. In this example, the list of current project default format units is retrieved and the default of each list is set to the last entry in each respective list (whether it is the current default or not):

```cs

 QueuedTask.Run(() => {
    var unit_formats = Enum.GetValues(typeof(UnitFormatType)).OfType<UnitFormatType>().ToList();
    foreach(var unit_type in unit_formats) {
       var current_default = DisplayUnitFormats.Instance.GetDefaultProjectUnitFormat(unit_type);
       //Arbitrarily pick the last unit in each unit format list
       var replacement = DisplayUnitFormats.Instance.GetProjectUnitFormats(unit_type).Last();
       DisplayUnitFormats.Instance.SetDefaultProjectUnitFormat(replacement);

       var line = $"{current_default.DisplayName}, {current_default.UnitName}, {current_default.UnitCode}";
       var line2 = $"{replacement.DisplayName}, {replacement.UnitName}, {replacement.UnitCode}";

       System.Diagnostics.Debug.WriteLine($"Format: {unit_type.ToString()}");
       System.Diagnostics.Debug.WriteLine($" Current default: {line}");
       System.Diagnostics.Debug.WriteLine($" Replacement default: {line2}");

    }

```

Changes can be made to individual DisplayUnitFormat instances to customize their properties (such as name, display name, abbreviation, and format parameters) Changes made to individual DisplayUnitFormat instances must be applied back to the project unit format collection, via `SetProjectUnitFormats(...)`, in order for them to be persisted. The exception is the default format unit. In this case, just the default unit can be updated by passing in an updated DisplayUnitFormat instance to the `SetDefaultProjectUnitFormat(...)` method. Changes made to any of the list of units or to individual units themselves are persisted by saving the current project otherwise the changes will be lost when the project is closed. Changes made to DisplayUnitFormats are limited to just the project, or projects, within which changes are made.

In this example, the unit's abbreviation is appended to the end of each unit's display name in the list of UnitFormatType.Angular unit types and then applied back to the current project:

```cs

QueuedTask.Run(() => {
    var angle_units = DisplayUnitFormats.Instance.GetProjectUnitFormats(UnitFormatType.Angular);
    //Edit the display name of each unit
    foreach(var unit in angle_units) {
        unit.DisplayName = $"{unit.DisplayName} ({unit.Abbreviation})";
    }
    //apply the units and set the default to be the first entry
    DisplayUnitFormats.Instance.SetProjectUnitFormats(angle_units, angle_units.First());

    //The project must be saved to persist the changes...
    ...
```

Addins interested in changes to the project units should subscribe to the `ArcGIS.Desktop.Core.Events.ProjectUnitFormatsChangedEvent` event. Any change to the lists of project units fires this event (whether changes were made to the Project unit format lists, defaults, or to display unit format properties). The ProjectUnitFormatsChangedEventArgs instance contains a `ProjectUnitFormatsChangedEventArgs.DefaultsChangedHint` property with a list of the UnitFormatTypes for those default values that were changed. 

Note that the DefaultsChangedHint will _always_ contain a list of _all_ UnitFormatTypes if any change was made to the units via the Project options units dialog. All current default units for the project get overrwritten on an 'Ok' triggering an event with all UnitFormatTypes added to the DefaultsChangedHint collection. Only if an add-in makes a specific change to a project unit default will the DefaultsChangedHint contain just the specific UnitFormatType (or Types) whose default(s) were changed.

```cs
 ArcGIS.Desktop.Core.Events.ProjectUnitFormatsChangedEvent.Subscribe((args) => {
    //A change was made to the project units via an add-in or from the Pro UI

    //Check the hint - NOte: DefaultsChangedHint will contain all 8 UnitFormatTypes if the event 
    //was triggered by an update off the Project options unit dialog
    foreach (var hint in args.DefaultsChangedHint) {
      //TODO - use the event hint as needed
    }
    ...
 });

```

## Projects
The ArcGIS Pro project is represented in the API by the [Project](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9187.html) class.  The open project in the application is represented by the static [Project.Current](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9215.html) property.  

Create a new project with the [CreateAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33194.html) method.  This uses a [CreateProjectSettings](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9035.html) object as a parameter.  The `CreateProjectSettings` class allows you to specify a name and path for the project, a project template type or a project template path.  You can also pass null to create a project with the default settings. 

Here are some sample code snippets of creating projects.

```cs

// Create a new empty project. The project will be created in the default folder
// It will be named MyProject1, MyProject2, or similar...
var project = await Project.CreateAsync();
```

```cs
// Create a new project using Pro's default settings
var defaultProjectSettings = Project.GetDefaultProjectSettings();
var project = await Project.CreateAsync(defaultProjectSettings);
```

```cs
// Create a new project with a specific name and location
CreateProjectSettings projectSettings = new()
{
  //Sets the name of the project that will be created
  // example: projectName =  @"C:\Data\MyProject1\MyProject1.aprx"
  Name = projectName
};
var project = await Project.CreateAsync(projectSettings);
```

```cs
// Create a new project with a templateType 
CreateProjectSettings proTemplateSettings = new()
{
  // Set the project's name
  Name = projectName,
  // Path where new project will be stored in
  LocationPath = @"C:\Data\NewProject",
  // Select which Pro template you like to use
  TemplateType = TemplateType.Catalog
  //TemplateType = TemplateType.LocalScene
  //TemplateType = TemplateType.GlobalScene
  //TemplateType = TemplateType.Map
};
var project = await Project.CreateAsync(proTemplateSettings);
```

```cs
//Create a new project using a template file
CreateProjectSettings projectSettings = new()
{
  // Sets the project's name
  Name = projectName,
  // Path where new project will be stored in
  LocationPath = @"C:\Data\NewProject",
  // Sets the project template that will be used to create the new project
  TemplatePath = @"C:\Data\MyProject1\CustomTemplate.aptx"
};
var project = await Project.CreateAsync(projectSettings);
```

To open a project, use the [CanOpen](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9195.html) and  [OpenAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9199.html) methods to open it.  

```cs
  // Check if the project can be opened
  if (Project.CanOpen(projectPath, out docVer))
  {
    //Open the project
    Project.OpenAsync(projectPath);
  }
  else //The project cannot be opened
  {
  }
```

You can determine whether a project has been modified by checking the [IsDirty](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9220.html).  If there are pending changes, then use the [SaveAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9203.html) method to save the project. Or alternatively use the [SaveAsAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33197.html) method to save a copy of the current project.  Note that the `SaveAsync` method will also open the new project file. 


```cs
  //The project's dirty state indicates changes made to the project have not yet been saved.
  bool isProjectDirty = Project.Current.IsDirty;
  if (isProjectDirty)
    await Project.Current.SaveAsync();
}
```

```cs
  //Saves a copy of the current project file (*.aprx) to the specified location with the specified file name,
  //then opens the new project file
  var success = await Project.Current.SaveAsAsync(newProjectPath);

```



<!--Portal Project begin-->

## Portal Projects
Starting with ArcGIS Pro 3.5, Pro projects can be stored and updated in an ArcGIS Enterprise portal version 11.4 or newer. Projects stored in an ArcGIS Enterprise portal are referred to as "Portal Projects". Portal projects can be configured for use by one person or by many people working together. The portal project .aprx is maintained and actively updated on the portal. The components of a portal project are the same as those of a local project. The project file can contain maps, layouts, reports, presentations, tasks, link charts, and similar items. A portal project also has a home folder, default geodatabase, and default toolbox. These items are not stored on the portal, but on local or network drives or in databases. A portal project can also contain folder connections and connections to other resources.  Refer to [Portal projects in ArcGIS Pro](https://doc.esri.com/en/arcgis-pro/latest/help/projects/portal-project-overview.html) for more information.

&#42;Portal projects are not yet supported on ArcGIS Online.

### Create Portal Project

At 3.5, portal projects cannot be created programmatically via the API but via the UI only - either via a "Create New" or "Save As" workflow. Portal projects can only be created in the current active portal&#42; to which the logged on user must be signed in. 

Starting at 3.8, portal projects can be created programmatically with a [CreateAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33195.html) overload. The new method uses a [CreatePortalProjectSettings](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33046.html) parameter.  This parameter must be non-null otherwise a NulLReferenceException is thrown by the `CreateAsync` method.  A very simple UI for obtaining the various properties required for a `CreatePortalProjectSettings` instance can be found in the [ProStartPageConfig](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Configuration/ProStartPageConfig) sample. 

Future releases will contain API functionality to display the Create Portal project wizard and populate a `CreatePortalProjectSettings` instance. Additional API will also be provided to facilitate the portal project creation workflow. 

When a portal project is created, a local copy of the project file is downloaded to the signed-on user's computer and opens in ArcGIS Pro. This local copy is the working copy of the portal project and is stored to the "download location" specified in the signed-on user's Pro Application general options (typically `C:\Users\<username>\Documents\ArcGIS\OnlineProjects`). A backup copy of the local project is also created in the download location in accordance with the signed-on user's Pro application portal backup settings.



### Open Portal Project

Addins use the same `Project.OpenAsync(projectUri)` API method to open a portal project as is used to open a local project. To open a portal project, the specified `projectUri` must be a fully qualified URL to the portal project item on the portal. The portal referred to in the URI must be the **_current active portal_** and the logged on user _must be signed in_ or OpenAsync will fail. 

The portal project item URI is comprised of the portal address (containing the portal project), the portal's [[content root]](https://developers.arcgis.com/rest/users-groups-and-items/content-root/) for items and the portal project item's unique [[item]](https://developers.arcgis.com/rest/users-groups-and-items/publish-item/) id. For example, given the following portal project item URI: `https://myportal.acme.com/portal/sharing/rest/content/items/10ba62fe50864339a8a3e0f18ca85506`, `https://myportal.acme.com/portal` is the portal address, `sharing/rest/content` is the portal's content root and `sharing/rest/content/items` refers to the "items", and `10ba62fe50864339a8a3e0f18ca85506` is the particular portal project's items unique id.

Access to the portal project item is governed by the sharing rules in-place for the specific portal item content (same as any other portal item content). Depending on the sharing privileges in-place, a given portal project may open as read-write (normal workflow) as read-only, or, if the (portal project) item is not shared with the signed on user, then the "OpenAync" call will fail. Addins can call the `Project.CanOpen(projectUri, out docVersion)` method, [CanOpen](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9195.html), to determine if the current signed-on user has permissions to open the specified portal project.

```cs

 var portalProjectUri = 
    @"https://myportal.acme.com/portal/sharing/rest/content/items/10ba62fe50864339a8a3e0f18ca85506";
 var proDocVer = string.Empty;
 
 //portalProjectUri must refer to the current active portal and the logged-on user must be signed in
 bool canOpen = Project.CanOpen(portalProjectUri, out proDocVer);
 if (canOpen) {
   var openedProject = await Project.OpenAsync(portalProjectUri);
   ...
 }
```
Note: Even if a user cannot edit/save the _project_ per se, he or she may still have permissions to edit/save to the project _data_: e.g. create and modify features, run geoprocessing tools, etc.

When attempting to open a project, a recommended workflow is as follows:
* Use the [CanOpen](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9195.html) method to determine if the project can be opened.
* If the project cannot be opened, check if the project to be opened is a Portal project or a project that resides on the local disk.
* If it is a portal project, check if the project's portal is the same as the current active portal.
* If the portals are different, switch the portal to the project's portal and set it as the active portal.
* Open the project using the `Project.OpenAsync` method.

```cs
// A portal project path looks like this:
//@"https://<ServerName>.<Domain>.com/portal/sharing/rest/content/items/1a434faebbe7424d9982f57d00223baa";
//A local project path looks like this:
//@"C:\Users\<UserName>\Documents\ArcGIS\Projects\MyProject\MyProject.aprx";

//Check if the project can be opened
if (Project.CanOpen(projectPath, out docVer))
{
  //Open the project
  await Project.OpenAsync(projectPath);
}
else //The project cannot be opened
{
  //One possible reason: If the project is a portal project, the active portal must match the portal of the project
  //Check if this is a portal project
  bool isPortalProject = Uri.TryCreate(projectPath, UriKind.Absolute, out Uri uriResult)
       && (uriResult.Scheme == Uri.UriSchemeHttp || uriResult.Scheme == Uri.UriSchemeHttps);

  if (isPortalProject)
  {
    //Parse the project path to get the portal
    var uri = new Uri(projectPath);
    var portalUrlOfProjectToOpen = $"{uri.Scheme}://{uri.Host}/portal/";

    //Get the current active portal
    var activePortal = ArcGIS.Desktop.Core.ArcGISPortalManager.Current.GetActivePortal();
    //Compare to see if the active Portal is the same as the portal of the project
    bool isSamePortal = (activePortal != null && activePortal.PortalUri.ToString() == portalUrlOfProjectToOpen);
    if (!isSamePortal) //not the same. 
    {
      //Set new active portal to be the portal of the project
      //Find the portal to sign in with using its Uri...
      var projectPortal = ArcGISPortalManager.Current.GetPortal(
                         new Uri(portalUrlOfProjectToOpen, UriKind.Absolute));
      await QueuedTask.Run(() => {
        if (!projectPortal.IsSignedOn())
        {
          //Calling "SignIn" will trigger the OAuth popup if your credentials are
          //not cached (eg from a previous sign in in the session)
          if (projectPortal.SignIn().success)
          {
            //Set this portal as my active portal
            ArcGISPortalManager.Current.SetActivePortal(projectPortal);
            return;
          }
        }
        //Set this portal as my active portal
        ArcGISPortalManager.Current.SetActivePortal(projectPortal);
      });
      //Now try opening the project again
      if (Project.CanOpen(projectPath, out docVer))
      {
        await Project.OpenAsync(projectPath);
      }
      else
      {
        System.Diagnostics.Debug.WriteLine("The project cannot be opened.");
      }
    }
    else //The portals are the same. So the problem could be something else - permissions, portal is down?
    {
      System.Diagnostics.Debug.WriteLine("The project cannot be opened.");
    }
  }
  else //Project is on disk and cannot be opened. 
  {
    System.Diagnostics.Debug.WriteLine("The project cannot be opened.");
  }
}

```

From [Workflow to open an ArcGIS Pro project](ProSnippets-Content#workflow-to-open-an-arcgis-pro-project)

### Retrieve recently opened Portal Projects
The `Project` class has a static method `GetRecentProjectsEx()` that returns a list of the most recently opened projects. The list is a collection of Tuples, each item in the list provides the full path to a recently opened local project, and/or the portal url of a recently opened portal project . Item1 in the tuple points to the full path to the .aprx. In case of Portal projects, this is the cached location of the project on the local machine (Ex. C:\Users\UserName\Documents\ArcGIS\OnlineProjects).  Item2 of the tuple points to the portal URL of the project. For local projects, Item2 will be null.

```cs
IReadOnlyList<Tuple<string, string>> result = [];
//A list of Tuple instances containing two strings.
//The first string: full path to the .aprx. In case of Portal projects, 
//this is the cached location of the project on the local machine.
//Second string:  url for portal projects
result = Project.GetRecentProjectsEx();
foreach (var project in result)
{
  string projectPath;
  string projectName;
  string projectUrl;
  if (!string.IsNullOrEmpty(project.Item2))
  {
    //this is a portal project
    //Url
    projectUrl = project.Item2;
    //local cached location of the portal project
    projectPath = project.Item1;
  }
  else
  {
    //this is a local project
    //path to local project
    projectPath = project.Item1;
  }
  projectName = new FileInfo(project.Item1).Name;
}
```

### Browsing Portal Projects

Addins can use the standard [ArcGIS.Desktop.Catalog.OpenItemDialog](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8992.html) with a  `esri_browseDialogFilters_projects_online_proprojects`&#42; filter to browse for portal projects in the active, signed-on enterprise portal. Addins must call the `BrowseProjectFilter.GetFilter(...)` method to set this filter type in the open item dialog. 

Composite filters that can allow portal projects and local projects to be displayed in the open item dialog are supported. A composite filter that allows portal and local projects to be displayed will use the `esri_browseDialogFilters_projects` filter (to display local projects) along with the `esri_browseDialogFilters_projects_online_proprojects` filter (to display portal projects). 

Create a new `BrowseProjectFilter` instance using the constructor. Call the `AddFilter()` method to add the filters for Portal projects and local projects. The code snippet below creates an OpenItemDialog that allows the user to select and open a portal project or a local project. 

```cs
   BrowseProjectFilter portalAndLocalProjectsFilter = new BrowseProjectFilter();
  //A filter to pick projects from the portal
  //This filter will allow selection of ppkx and portal project items on the portal
  portalAndLocalProjectsFilter.AddFilter(BrowseProjectFilter.GetFilter("esri_browseDialogFilters_projects_online_proprojects"));
  //A filter to pick projects from the local machine
  portalAndLocalProjectsFilter.AddFilter(BrowseProjectFilter.GetFilter("esri_browseDialogFilters_projects"));
  //Create the OpenItemDialog and set the filter to the one we just created
  var openDlg = new OpenItemDialog() 
  {
    Title = "Select a Project",
    MultiSelect = false,
    BrowseFilter = portalAndLocalProjectsFilter
  };
  //Show the dialog
  var result = openDlg.ShowDialog();
  //Check if the user clicked OK and selected an item
  bool? ok = openDlg.ShowDialog();
  if (!ok.HasValue || openDlg.Items.Count() == 0)
    return; //nothing selected
  var selectedItem = openDlg.Items.FirstOrDefault();
  //Open the project use the OpenAsync method.

```

Note: The dialog [[Filter]](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8979.html) property with a value of `ArcGIS.Desktop.Catalog.ItemFilters.Projects` - [[ItemFilters.Projects]](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75979.html) will _only display local projects_. You will not be able to browse to the active portal using this filter. You must use the `esri_browseDialogFilters_projects_online_proprojects` filter to browse for portal projects in the active portal.

![OpenItemDialogPortalProjects](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/portal-projects-openitemdialog.png "OpenItemDialog Portal Projects")


&#42;At 3.5, the `esri_browseDialogFilters_projects_online_proprojects` filter is not supported for use with the SaveItemDialog. `saveDlg.FilePath` will return null if a portal is selected as the target location (for the save).

### Retrieve Portal Projects

Portal projects can be retrieved from the portal via the [ArcGISPortalManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14685.html) and [ArcGISPortal](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14672.html) classes. Use a portal item type of `PortalItemType.ProProject`. For example:

```cs
 //Retrieve the current active portal.
 var portal = ArcGISPortalManager.Current.GetActivePortal();
 string owner = string.Empty;
 await QueuedTask.Run(() => {
  owner = portal.GetSignOnUsername();
 });
 //Get the signed on user's portal content and select project items
 var userContent = await portal.GetUserContentAsync(owner);
 var portalProjects = userContent.PortalItems.Where(
    pi => pi.PortalItemType == PortalItemType.ProProject).ToList();
 ...
```

Use the `ItemUri` property of the retrieved portal project to get the fully qualified Uri and pass it to the `Project.OpenAsync` method. 

```cs
 ...
 var itemUri = portalProjects.First().ItemUri;
 await Project.OpenAsync(itemUri);
```

### Save Portal Project

To save a portal project call `project.SaveAsync()`&#42;. The project will be saved to the current, active portal. The signed on user must have the appropriate permissions on the portal project to allow him or her to save changes. If the current, active portal is not the correct portal then a `ArcGIS.Desktop.Core.ProjectSaveNotActivePortalException` will be thrown. If a portal project was opened as read-only by a user (e.g. their signed-on user account did not have sufficient permissions for read-write access) then calling `project.SaveAsync()` will throw a `System.InvalidOperationException` exception. (Note: clicking "Save" on the application QAT for a read-only portal project will show a "Save As" dialog to the user prompting him or her to save "as" to a local project).

When a portal project is saved, only information relevant to the changes that were made will be written to the portal (item). When a save is in progress, the portal item is locked on the portal to prevent other processes from reading and writing from/to it.
 
```cs
if (Project.Current.IsDirty) {
  if (Project.Current.IsPortalProject && Project.Current.ReadOnly) {
    //TODO - SaveAsync() cannot be called for read-only portal projects at 3.5
    //using the QAT UI save via the application UI is ok...
    MessageBox.Show(
      "A read-only portal project cannot be saved via an addin. To save-as, please use the application save",
      "Save Failed");
  }
  else {
    //Save as usual...
    //If the current project is a portal project, ArcGIS.Desktop.Core.ProjectSaveNotActivePortalException can 
    //be thrown if the project portal and the current portal do not match...
    var ok = await Project.Current.SaveAsync();
    ...
  
``` 

**Save As Portal Project**  
The Save As workflow for a portal project is now supported at 3.8.   Use the [SaveAsAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33196.html) overload with a non-null [CreatePortalProjectSettings](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33046.html) instance. 

Prior to the 3.8 release, calling `project.SaveAsAsync(...)` in an add-in when the current project is a **portal** project will throw a `System.NotSupported` exception - regardless of whether the portal project was opened read-only or read-write and regardless of the input URL (portal, share, or local folder). 


**Merging Strategy**  
Portal projects can be configured via portal sharing options to allow multiple users to update the same project. In this scenario it is possible that conflicts during a save can occur. For example, if two or more users have updated the same layer within a map. At 3.5, the conflict resolution experience initiated via the Pro application UI is not accessible programmatically via the public api. Any conflicts on a portal project will automatically be resolved by `project.SaveAsync()`. The resolution direction can be set via the `ApplicationOptions.GeneralOptions.MergingStrategy` property. This property allows you to get/set how the project is synced to the server by the enumeration `PortalProjectSyncType`.
The various values for this property are listed in the table below:  

| PortalProjectSyncType Value | Description |  
|-------|-------------|  
| PortalProjectSyncType.Push | New remote items are pulled from portal and new local items are pushed to portal. Conflicts are automatically resolved to push to the portal. |
| PortalProjectSyncType.Pull | New remote items are pulled from portal and new local items are pushed to portal. Conflicts are automatically resolved to pull from the portal. |
| PortalProjectSyncType.ForcePush | Portal items are overwritten with local items. Conflicts are automatically resolved to push to the portal. |
| PortalProjectSyncType.ForcePullIgnoreLock | New local items are deleted. New remote items are pulled. Conflicts are automatically resolved to pull from the portal and the lock will be ignored. |
| PortalProjectSyncType.ForcePull | New local items are deleted. New remote items are pulled. Conflicts are automatically resolved to pull from the portal. |
  

<!--
Setting the flow direction to `ConflictResolutionFlowDirection.Push` will resolve conflicts by "pushing" the conflicts from the local copy to the portal. This is the default flow direction. Setting the flow direction to `ConflictResolutionFlowDirection.Pull` will resolve conflicts by "pulling" the conflicts from the portal to the local copy. In a push, conflicting changes (made by other users) in the portal project item are overwritten by the changes in the local copy, whereas, in a pull, changes in the local copy are overwritten by the conflicting changes in the portal project item.

Note: Setting or changing the `ApplicationOptions.GeneralOptions.ConflictResolutionFlowDirection` has no effect on the behavior of the conflict resolution dialog in the UI conflict resolution experience. It controls the programmatic SaveAsync conflict resolution behavior of portal projects for addins only.

```cs
  //Assume we have a writeable portal project...
  if (Project.Current.IsPortalProject && !Project.Current.ReadOnly) {
    //toggle conflict resolution direction behavior before calling save
    if (ApplicationOptions.GeneralOptions.ConflictResolutionFlowDirection ==
       ConflictResolutionFlowDirection.Push)
      ApplicationOptions.GeneralOptions.ConflictResolutionFlowDirection = 
        ConflictResolutionFlowDirection.Pull; //Pull is in favor of conflicts in the portal
    else
      ApplicationOptions.GeneralOptions.ConflictResolutionFlowDirection = 
        ConflictResolutionFlowDirection.Push; //Push is in favor of conflicts in the local copy

    //save - push or pull any conflicts based on the "ConflictResolutionFlowDirection"
    //default, if not set, is always ConflictResolutionFlowDirection.Push - in favor of the
    //local copy
    await Project.Current.SaveAsync();
    ...

```
-->
<!--**Interrupted Saves (Beta)**

Loss of connectivity, power outages, or other unspecified problems can cause an interruption of the save process. If a save is interrupted while changes are being pushed (uploaded) or pulled (downloaded), the portal project can be compromised. If the portal project item save process _is_ interrupted (regardless of whether initiated via the UI or via a call to  `project.SaveAsync()`) the "Interrupted Save" modal dialog is automatically invoked. It allows the user making the save that was interrupted to select a previous state (from the dialog) to which the portal project item can be restored. At 3.4, restoring a previous project state cannot be accomplished programmatically. It can only be done via the via the Interrupted Save" modal dialog UI.

![Interrupted Save Dialog](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/portal-project-save-interrupted.png)

Refer to [TODO INSERT LINK HERE TO THE PRO HELP FOR PROJECT SAVE]() in the Pro application help for more information.-->

### Portal Project Options

Properties are available on the `GeneralOptions` object (via `ApplicationOptions.GeneralOptions`) to specify portal project options such as the default home folder, default geodatabase, and default toolbox locations for a portal project. 

```cs

  // Gets and sets the application general options.
  public class GeneralOptions
  {
      ...

    // Gets and sets the default location for geoprocessing models created in the local
    // copy. A toolbox stored in a geodatabase cannot be the default toolbox
    public string PortalProjectCustomDefaultToolbox { get; set; }
    // Gets and sets the default location for output files created in the local copy
    // that are saved to a geodatabase.
    public string PortalProjectCustomDefaultGeodatabase { get; set; }
    // Gets and sets the default location for output files created in the local copy
    // that are not saved to a geodatabase.
    public string PortalProjectCustomHomeFolder { get; set; }
    // Gets and sets whether the downloaded local copy of a portal project is preserved
    // when you close the project.
    public bool PortalProjectDeleteLocalCopyOnClose { get; set; }
    // Gets and sets the download location for portal projects
    public string PortalProjectDownloadLocation { get; set; }
    // Gets and sets how the project will be used
    public PortalProjectUsageEnum PortalProjectUsageOption { get; set; }
  }
```

For example:

```cs

  // access the current options
  var def_home = ApplicationOptions.GeneralOptions.PortalProjectCustomHomeFolder;
  var def_gdb = ApplicationOptions.GeneralOptions.PortalProjectCustomDefaultGeodatabase;//can be null
  var def_tbx = ApplicationOptions.GeneralOptions.PortalProjectCustomDefaultToolbox;//can be null
  var deleteOnClose = ApplicationOptions.GeneralOptions.PortalProjectDeleteLocalCopyOnClose;
  var def_location = ApplicationOptions.GeneralOptions.PortalProjectDownloadLocation;


  // set the options
  ApplicationOptions.GeneralOptions.PortalProjectCustomHomeFolder = @"E:\data";
  ApplicationOptions.GeneralOptions.PortalProjectCustomDefaultGeodatabase = @"E:\data\usa.gdb";
  ApplicationOptions.GeneralOptions.PortalProjectCustomDefaultToolbox = @"E:\data\usa.tbx";
  ApplicationOptions.GeneralOptions.PortalProjectDeleteLocalCopyOnClose = false;
  ApplicationOptions.GeneralOptions.PortalProjectDownloadLocation = @"E:\data";
```

<!--Portal Project End> -->

## Application Options

A subset of Pro application options are available via the `ArcGIS.Desktop.Core.ApplicationOptions` class. Available options in the API are organized via a series of "options" categories , or classes, accessed as static properties off ApplicationOptions which loosely correspond to the same organization (of options) on the Pro application "Options" dialog (accessed via the Pro backstage). ApplicationOptions was introduced at 2.9 and has been extended over subsequent releases.  The following options categories/classes are available in the current release:

```cs

///<summary>Available Pro application backstage options</summary>
public static class ApplicationOptions {
  ///<summary>Gets the available application general options</summary>
  public static GeneralOptions GeneralOptions { get; }
  ///<summary>Gets the available application display options</summary>
  public static DisplayOptions DisplayOptions { get; }
  ///<summary>Gets the available application navigation options</summary>
  public static NavigationOptions NavigationOptions { get; }
  ///<summary>Gets the application download options</summary>
  public static DownloadOptions DownloadOptions { get; }
  ///<summary>Gets the available application geoprocessing options</summary>
  public static GeoprocessingOptions GeoprocessingOptions { get; }
  ///<summary>Gets the application mapping options</summary>
  public static MappingOptions MappingOptions { get; }
  ///<summary>Gets the application selection options</summary>
  public static SelectionOptions SelectionOptions { get; }
  ///<summary>Gets the application layout options</summary>
  public static LayoutOptions LayoutOptions { get; }
  ///<summary>Gets the application report options</summary>
  public static ReportOptions ReportOptions { get; }
  ///<summary>Gets the application text and graphics elements options</summary>
  public static TextAndGraphicsElementsOptions TextAndGraphicsElementsOptions { get; }
  ///<summary>Gets the application editing options</summary>
  public static EditingOptions EditingOptions { get; }
  ///<summary>Gets the application table options</summary>
  public static TableOptions TableOptions { get; }
  ///<summary>Gets the application versioning options</summary>
  public static VersioningOptions VersioningOptions { get; }
  ///<summary>Gets the application raster and imagery options</summary>
  public static RasterImageryOptions RasterImageryOptions { get; }
  ///<summary>Gets the application exploratory analysis options</summary>
  public static ExploratoryAnalysisOptions ExploratoryAnalysisOptions { get; }
}

```

The pattern of usage is the same for each given option category/class and follows the same behavior implemented on the Pro options UI. The available application settings (in each option category), correspond to individual "get" and "set" *properties* which are accessed off their respective, parent static option category class (which are, in turn, accessed from `ApplicationOptions`). Any change to a given setting is applied immediately, without a separate commit or save action. Properties set via the API are not undoable. To revert a property back to its previous value, you must execute another "set" to whichever is the desired value. Certain properties may implement internal validation logic to ensure that the value being "applied" or "set" is valid for the given setting. In most cases, attempting to set an invalid property value will be ignored.

&#42;In some cases, a "Get" and "Set" method, rather than a property, may be provided. This is especially true when a particular setting can only be accessed and manipulated via the Pro Main CIM Thread, MCT (which requires a `QueuedTask.Run`).

At 3.1, functionality was introduced to ArcGIS Pro to allow system administrators to deploy the application across a team or an organization and control a number of settings on behalf of their users. Administrators can set default values for a select number of settings.  They can also lock these settings so that users cannot change them from the value set by the administrator.   Developers should note that if a particular setting is locked, then changing the value of the associated property via the ApplicationOptions category/class API is ignored. 


In the following example, the add-in is accessing and setting `ApplicationOptions.GeneralOptions` for startup, geodatabase, and toolbox options:

```cs
  //access the current values
  var startMode = ApplicationOptions.GeneralOptions.StartupOption;
  var aprx_path = ApplicationOptions.GeneralOptions.StartupProjectPath;

  var gdb_option = ApplicationOptions.GeneralOptions.DefaultGeodatabaseOption;
  var def_gdb = ApplicationOptions.GeneralOptions.CustomDefaultGeodatabase;//can be null

  var tbx_option = ApplicationOptions.GeneralOptions.DefaultToolboxOption;
  var def_tbx = ApplicationOptions.GeneralOptions.CustomDefaultToolbox;//can be null

  //Set the application to use a custom project, gdb, and toolbox
  //In each case, the custom _path_ must be set _first_ before setting the "option"

  ApplicationOptions.GeneralOptions.StartupProjectPath = @"E:\data\usa.aprx";//custom project path first
  ApplicationOptions.GeneralOptions.StartupOption = StartProjectMode.WithDefaultProject;//option to use it second

  ApplicationOptions.GeneralOptions.CustomDefaultGeodatabase = @"E:\data\usa.gdb";//custom gdb path first
  ApplicationOptions.GeneralOptions.DefaultGeodatabaseOption = OptionSetting.UseCustom;//option to use it second

  ApplicationOptions.GeneralOptions.CustomDefaultToolbox =  @"E:\data\usa.tbx";//custom toolbox path first
  ApplicationOptions.GeneralOptions.DefaultToolboxOption = OptionSetting.UseCustom;//option to use it second

  //To set the paths back to _null_ (the default), the options must be set _back_ to
  //their default value _first_ (i.e. reverse of the order used to set the custom path
  //in the first place)
  ApplicationOptions.GeneralOptions.StartupOption = StartProjectMode.ShowStartPage;//set default option first
  ApplicationOptions.GeneralOptions.StartupProjectPath = null;//path back to null second*
  
  ApplicationOptions.GeneralOptions.DefaultGeodatabaseOption = OptionSetting.UseDefault;//set default option first
  ApplicationOptions.GeneralOptions.CustomDefaultGeodatabase = null;//path back to null second*
  
  ApplicationOptions.GeneralOptions.DefaultToolboxOption = OptionSetting.UseDefault;//set default option first
  ApplicationOptions.GeneralOptions.CustomDefaultToolbox =  null;//path back to null second*

  //nulling out the path isn't actually necessary to switch back to the default behavior. It is done really for
  //completeness. If the option setting is set to use "default", then any custom path that may (still) be stored 
  //in the companion project, gdb, toolbox path property will be ignored. However, the path(s) will be visible on
  //the General options UI.
  
```

In this example, the add-in is accessing and setting `ApplicationOptions.TextAndGraphicsElementsOptions` for default font, default point, line, and polygon symbols:

```cs
 //Note: QueuedTask required...
 QueuedTask.Run(()=> {

   //First, access the existing defaults for font, point, line, poly
   var def_font = ApplicationOptions.TextAndGraphicsElementsOptions.GetDefaultFont();//returns a tuple
   System.Diagnostics.Debug.WriteLine($"default font: {def_font.fontName}, {def_font.styleName}");
 
   //Current symbol defaults
   var ptSymbol = ApplicationOptions.TextAndGraphicsElementsOptions.GetDefaultPointSymbol();
   var lineSymbol = ApplicationOptions.TextAndGraphicsElementsOptions.GetDefaultLineSymbol();
   var polySymbol = ApplicationOptions.TextAndGraphicsElementsOptions.GetDefaultPolygonSymbol();
   var textSymbol = ApplicationOptions.TextAndGraphicsElementsOptions.GetDefaultTextSymbol();

  //Now set some new defaults
  ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultFont("tahoma");
  //...or with a style as well
  //ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultFont("tahoma", "bold");

  var ptSymbol2 = SymbolFactory.Instance.ConstructPointSymbol(
                    ColorFactory.Instance.RedRGB, 14, SimpleMarkerStyle.Diamond);
  var lineSymbol2 = SymbolFactory.Instance.ConstructLineSymbol(
                      ColorFactory.Instance.RedRGB, 2, SimpleLineStyle.Dash);
  var polySymbol2 = SymbolFactory.Instance.ConstructPolygonSymbol(
                      ColorFactory.Instance.RedRGB, SimpleFillStyle.DiagonalCross);
  var textSymbol2 = SymbolFactory.Instance.ConstructTextSymbol(
                      ColorFactory.Instance.RedRGB, 12);
 
  ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultPointSymbol(ptSymbol2);
  ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultLineSymbol(lineSymbol2);
  ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultPolygonSymbol(polySymbol2);
  ApplicationOptions.TextAndGraphicsElementsOptions.SetDefaultTextSymbol(textSymbol2);
});
```

### Download Options

Download options control where content being downloaded from online or staged for uploading to online is located. Download options also control the various different locations for unpacking Pro content and for writing ofline map content. Individual download option settings are organized into the same "groupings" of settings as are available on the Pro "Sharing and Download" options UI. In many cases, such "groupings" of settings are mutually exclusive meaning that settingone property "true" in the api will set the other "related" property/properties to false. This is consistent with the operation of the Pro options UI. 

For example, take the Unpacking settings for "Other Packages and Files". There are three:

![unpack-other-location.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/unpack-other-location.png)

 * An "Unpack to this location" setting corresponding to `ApplicationOptions.DownloadOptions.UnpackOtherLocation`.
 * An "Ask where to save before unpacking" setting corresponding to `ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation`.
 * An "Unpack to the project's home folder" setting corresponding to `ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation`.

On the UI, toggling any of the three radio buttons for these settings "on" sets the other two to **_false_**. Note however, that if the "Unpack to this location" is set false, the path value is not cleared. The ApplicationOptions.DownloadOptions exhibits the same behavior. Setting either of AskForUnpackOtherLocation or UnpackOtherToProjectLocation to true does not clear the value from UnpackOtherLocation in the api but it will be ignored/overridden. To set the application download options to "Unpack to this location", either explicitly set a path value in UnpackOtherLocation or set both AskForUnpackOtherLocation and UnpackOtherToProjectLocation to false.

```cs
  //UnpackOther settings control unpacking of anything _other than_
  //a ppkx or aptx. Options are mutually exclusive.

  //Set ApplicationOptions.DownloadOptions.UnpackOtherLocation explicitly to
  //toggle ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation and
  //ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation to false
  //Note: default is typically <My Documents>\ArcGIS\Packages _not_ null.
  //This is the same behavior as on the Pro UI.
  ApplicationOptions.DownloadOptions.UnpackOtherLocation = @"D:\data\for_other";

  //or...to use a location already stored in UnpackOtherLocation as the
  //default without changing it, 
  //set ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation and
  //ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation to false
  //explicitly. This is equivalent to toggling "on" the 'Unpack to this location' setting.
  if (!string.IsNullOrEmpty(ApplicationOptions.DownloadOptions.UnpackOtherLocation)) {
    ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation = false;
    ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation = false;
  }

  //Setting ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation to
  //true overrides any UnpackOtherLocation value and sets 
  //ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation to false.
  //This is the same behavior as on the Pro UI.
  ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation = true;

  //Setting ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation to
  //true overrides any UnpackOtherLocation value and sets 
  //ApplicationOptions.DownloadOptions.AskForUnpackOtherLocation to false.
  //This is the same behavior as on the Pro UI.
  ApplicationOptions.DownloadOptions.UnpackOtherToProjectLocation = true;

```

Unpacking and Offline Maps settings work in a similar fashion.

## Portal Content

Portal content is any content that is retrieved from a portal or online. In the Pro UI, portal content shows up in the catalog pane on the "Portal" tab (and in a Catalog view with "Portal" selected in the breadcrumb\text box). Portal content, in the Pro API, is organized into 3 types*:

 * Items
 * Folders
 * Groups

Portal content derives from `ArcGIS.Desktop.Core.Portal.OnlineItem` [topic 18241](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18241.html), which, in turn, derives from `ArcGIS.Desktop.Core.Item` [topic 9109](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9109.html), the base class for all content in Pro. Note: the  `ArcGIS.Desktop.Core.Portal` namespace is in _both_ the ArcGIS.Desktop._Core_.dll and the ArcGIS.Desktop._Catalog_.dll assemblies.

&ast;Use `portal.GetSignOnUsername` to get portal user information and `portal.GetPortalInfoAsync` to get the logged on user (or anonymous) view of a portal [topic 19170](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19170.html).

### Portal Items

Of the 3 types in the API, "Items" are the primary content item and represent over 100 different content types that are currently supported by portal such as web maps, feature services, packages, styles, Microsoft office document files, images, mxds, add-ins, and so on &#40;see [supported data types and items](https://doc.esri.com/en/arcgis-pro/latest/help/projects/supported-data-types-and-items.html) and [PortalItemType enumeration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18154.html) for the complete list of "item" content types&#41;. Items are represented by the `ArcGIS.Desktop.Core.Portal.PortalItem` class [topic 18175](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18175.html). Because PortalItem "is a" Item, it can be passed as the parameter to any of the class factories that consume items (eg MapFactory or LayerFactory) assuming that the provided item represents content of the correct type. Portal items can be retrieved either by a `portal.GetUserContentAsync` call or via a search using `portal.SearchForContentAsync`.

```c#

  var portal = ArcGISPortalManager.Current.GetActivePortal();
  var owner = portal.GetSignOnUsername();
  //get the user content
  var userContent = await portal.GetUserContentAsync(owner);
  //folders...
  foreach (var pf in userContent.PortalFolders) {
    ...

  //items
  foreach (var pi in userContent.PortalItems) {
    ...

```

Execute a query to retrieve all web maps visible to the user, within his or her organization:

```c#
 //assume signed on user is a member of an organization...
 //get the organization id
 var portalInfo = await portal.GetPortalInfoAsync();
 var orgid = portalInfo.OrganizationId;

 var query = PortalQueryParameters.CreateForItemsOfType(PortalItemType.WebMap);
 query.Limit = 100;
 query.OrganizationId = orgid;
 //query the organization for web maps...
 PortalQueryResultSet<PortalItem> results = await portal.SearchForContentAsync(query);
 
 //create a map (in Pro) from the first item
 var result = results.Results.First();
 QueuedTask.Run(() => {
    if (MapFactory.Instance.CanCreateMapFrom(result))
        MapFactory.Instance.CreateMapFromItem(result);
    ...
```

Portal items that represent file types such as packages, documents, style files, images, etc. can be downloaded to disk via the `portalItem.GetItemDataAsync` method. This retrieves the original item that (was uploaded) from portal and streams it to the file name you provide, on disk, as the parameter to GetItemDataAsync. Portal items that have no downloadable content will write out an empty file.

```c#
 //assume we query for some content
 var results = await portal.SearchForContentAsync(query);

 var portalItem = results.Results.First();//first item
 var folder = @"E:\Temp\Download\";
 var path = System.IO.Path.Combine(folder, portalItem.Name);

 //download the item
 await portalItem.GetItemDataAsync(path);

```

### Portal Folders

Users can organize their portal or online content into _folders_. Folders are represented by the `ArcGIS.Desktop.Core.Portal.PortalFolder` class [topic 18157](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18157.html) and can be retrieved via a `portal.GetUserContentAsync` method call (which can return all of a user's content including their folders and items). The corollary for `portal.GetUserContentAsync` in the Pro UI is the content retrieved for the "My Content" tab in either of the catalog pane or a catalog view.

```c#
QueuedTask.Run(() => {
 //Retrieve all the portal folders for the active user
 var portal = ArcGISPortalManager.Current.GetActivePortal();
 var owner = portal.GetSignOnUsername();
 //get the user content
 var userContent = await portal.GetUserContentAsync(owner);
 //folders...
 foreach (var pf in userContent.PortalFolders) {
    ...
```

### Portal Groups

Users can also participate in groups. Groups are represented by the `ArcGIS.Desktop.Core.Portal.PortalGroup` class [topic 18157](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18157.html) and those groups visible to a particular portal user can be retrieved via a `portal.GetGroupsFromUserAsync` method call. This corresponds to the content retrieved via the "Groups" tab in the catalog pane or view.

```c#
QueuedTask.Run(() => {
 //Retrieve all the groups visible to the current signed on user
 var owner = portal.GetSignOnUsername();
 var groups = await portal.GetGroupsFromUserAsync(owner);
 foreach (var group in groups) {
   ...
```

## External Content

Any content that can be browsed (and can be indexed by Pro _for_ browsing) is considered "external content". External content items derive from `ArcGIS.Desktop.Core.Item` same as project content items. External content items represent the many different file types or folder types (images, text files, file geodatabase folder, style files, zip archives, etc.) that can exist online or on a physical disk drive whether it can be added to Pro or not. For example, when enumerating the contents of a folder, items are returned for all the content, not just the Pro specific content.

Note: The majority of the external content types derive from Item via "Desktop.Internal" classes (as do project items)*. This is an implementation detail not relevant to the public API. Simply treat them as "Items" in your code because that is what they are. The underlying "Desktop.Internal" classes provide Catalog the functionality it needs to show special icons, customize context menus, provide browsing support (for containers) and that sort of thing.

*Some items are instantiated as "ProjectItem" classes directly by ItemFactory.Instance.Create. These are covered in the next section.

## ItemFactory and AddItem

Creating and adding content to a project is a three step process:

1. Create a content item using `ItemFactory.Instance.Create` using the path or url to the content (whether on disk or online). 

2. Test the returned content for `IProjectItem`* to see if it can be added to the project.

3. If it implements IProjectItem, add the content to the project via `Project.Current.AddItem`. AddItem returns true if the item was successfully added. 

Internally, the process of "adding" ensures the item is stored within the correct container (Maps for Maps, Layouts for Layouts, Toolboxes for Toolboxes, etc.) and is added to the internal project repository. Note: Project.Current.AddItem must be called within a QueuedTask lambda.

This example creates a layer file item and tests it to see if it can be added to the Project. (The test will fail and show the message box - layer files can only be added to _maps_ (with LayerFactory) - not projects)

```c#
  //test to see if a layer file can be added
  string path = @"E:\Pro\USA\Us_States.lyrx";
  Item item = ItemFactory.Instance.Create(path, ItemFactory.ItemType.PathItem);
  if (item is IProjectItem)
      QueuedTask.Run(() => Project.Current.AddItem((IProjectItem)item));
   else
      //A layer file can NOT be added to a project. It can only be added to a map
      MessageBox.Show($"{item.Path} cannot be added to a project", "Content");

```

*If you already know that an item is an IProjectItem (e.g. experience, familiarity, snippet, etc.) skip #2 and simply cast the returned item from ItemFactory Create directly. In this example, we know a folder connection is a IProjectItem:

```c#
 //Add a folder connection
 string path = @"E:\Pro";
 //Cast item to IProjectItem directly
 var folderItem = ItemFactory.Instance.Create(path) as IProjectItem;
 //Add it
 QueuedTask.Run(() => Project.Current.AddItem(folderItem));
```

Calls to `ItemFactory.Instance.Create` create the project item directly in the following cases:

 * FolderConnectionProjectItem (e.g. folders)
 * GDBProjectItem (e.g. .gdb, .sde files)
 * GeoprocessingProjectItem (e.g. .tbx, .gpkx, .pyt files)
 * LocatorsConnectionProjectItem (e.g. .loc files)
 * ServerConnectionProjectItem (e.g. .ags, .wcs, .wms, .wfs, .wmts files)
 * TaskProjectItem (e.g. task files)

However, these content items still **have to be added** to the project with AddItem. For example:

```c#
//These are equivalent workflows
string folderPath = "@C:\\myDataFolder";

//Get an IProjectItem for the folder
var folderItem = ItemFactory.Instance.Create(path) as IProjectItem;

//Or, get a FolderConnectionProjectItem for the folder
var folderItem = ItemFactory.Instance.Create(path) as FolderConnectionProjectItem;

-- MUST call Project.Current.AddItem if you want to add it! --

```

## ItemFactory and Import

Certain file types are silently imported when they are added to a project such as map packages or 10x formatted files (mxds, sxds, styles, etc.) that require conversion. External content types that support importing via the API implement `ArcGIS.Desktop.Core.IProjectMultiItem` &#40;refer to [topic 15858](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15858.html)&#41; and can be passed to `Project.Current.ImportItem` to "add" the content to the project as well using the standard `Project.Current.AddItem` call. Generally, all 10x file formats that can be imported to Pro support IProjectMultiItem as well as map packages and server connection files.

Using either of `Project.Current.ImportItem` or `Project.Current.AddItem` with a IProjectMultiItem adds the content to the project*. However, in those cases where more than one item may be created in the project, ImportItem returns the enumeration directly whereas AddItem does not. The canonical case being an mxd that contains both a map and a layout will create two items in the project when it is added.

*Internally, AddItem calls ImportItem for any IProjectMultiItems to perform the "add". Use the overloaded option of ImportItem to add the map or layout to the project _without opening a default pane to display it_ &#40;refer to [ImportItem topic22150.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22150.html)&#41;

For example, either of these workflows can be used to import an mxd into Pro:

```c#

  string mxd = @"E:\Pro\USA\OceanBasemap.mxd";
  //Either...
  var addItem = ItemFactory.Instance.Create(mxd, ItemFactory.ItemType.PathItem) as IProjectItem;
  await QueuedTask.Run(() => Project.Current.AddItem(addItem));
  
  //Or...
  var importItem = ItemFactory.Instance.Create(mxd, ItemFactory.ItemType.PathItem) as IProjectMultiItem;
  var items = await QueuedTask.Run(() => Project.Current.ImportItem(importItem));
  //and also Project.Current.ImportItem(importItem, false) to import and ~not~ open a pane

  //And, of course, MapFactory.Instance.CreateMapFromItem.... not shown

```

To check whether an item can use Project.Current.ImportItem, test for the presence of the IProjectMultiItem interface:

```c#
  var item  = ItemFactory.Instance.Create(itemPath, ItemFactory.ItemType.PathItem);
  //Can it be imported?
  if (item is IProjectMultiItem) {
     //yes it can
  }
  //Can it be added?
  else if (item is IProjectItem) {
     //yes it can
  }

```

For importing Layouts, the `ImportItem(IProjectMultiItem item, bool openPaneAfterImport, bool useExistingMaps = false)` overload provides a third parameter - `useExistingMaps`. Set this to **true** to connect any existing maps in the project to the relevant map frame content on the imported layout. By default, importing a layout file _copies_ all of the maps referenced by the layout. However, if the maps already exist in the project, setting useExistingMaps =true only copies maps that don't exist in the project, and reuses those that do (exist on the imported layout). This avoids duplicating maps in the project.

## Items and Factories

The following factories provide "create" methods that consume Items: 

 * ArcGIS.Desktop.Mapping.MapFactory
 * ArcGIS.Desktop.Mapping.LayerFactory
 * ArcGIS.Desktop.Mapping.StandaloneTableFactory

This is useful if you are adding layer files or feature classes (as standalone tables) to a map or maps to a project _and_ have already retrieved an item to the external content at some earlier point in your workflow (e.g. you retrieved a layer file item from a browse of a folder connection). For example:

```c#
  //Use the MapFactory to create a map from an external item (e.g. a mapx file or and mxd)

  Item mapItem = ...   //retrieved earlier from ItemFactory or from browsing a folder...

  return QueuedTask.Run(() => {
        // verify that a map can be created from the item
        if (MapFactory.Instance.CanCreateMapFrom(mapItem)) {
          // creates a new map and adds it to the project.  Also opens the mapview
          MapFactory.Instance.CreateMapFromItem(mapItem);
        }
      });
```

Of course, you can also use overloads on LayerFactory and StandaloneTableFactory that take the physical path ("Uri") to the content _without_ creating an item first

## Refresh Items

To refresh a parent item's child item collection, [item.Refresh()](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72373.html) can be called. Usually this shouldn't be necessary, however certain items can get out of sync with their child item collection. For example, between the time when new child items may be added on disk external to Pro and the parent folder item updates its child item cache.

When refreshing items, certain items can only be refreshed on the Main CIM Thread, MCT, via QueuedTask.Run whereas others can be refreshed on any thread, to include the UI. To determine if the MCT is required for an item refresh, [item.IsMainThreadRequired](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72554.html) should be called. If the property is set to **true** then `item.Refresh()` must be called within a `QueuedTask.Run()`. If `item.IsMainThreadRequired` is set to false, then any thread can be used though `BackgroundTask.Run()` is preferred over the UI:

```cs
  //var contentItem = ...
  //Check if the MCT is required for Refresh()
  if (contentItem.IsMainThreadRequired) {
     //QueuedTask.Run must be used if item.IsMainThreadRequired
     //returns true or a CalledOnWrongThreadException will be thrown.
     QueuedTask.Run(() => contentItem.Refresh());
  }
  else {
     //if item.IsMainThreadRequired returns false, any
     //thread can be used to invoke Refresh(), though
     //BackgroundTask is preferred.
     contentItem.Refresh();

     //Or, via BackgroundTask
     ArcGIS.Core.Threading.Tasks.BackgroundTask.Run(() =>
        contentItem.Refresh(), ArcGIS.Core.Threading.Tasks.BackgroundProgressor.None);
  }
```

## Getting Item Content

### GetItems  
Content can either be accessed via a `GetItems<T>` call on the parent item (for example a folder or geodatabase) or on the project instance &#40;or via portal as portal items, ref. [portal content](#portal-content)&#41;. If an item has children that can be enumerated with GetItems then its `IsContainer` property will be true. Calling GetItems on the project instance enumerates all of the _project items_ - that is, all of the content that has been added to the project at that point in time - whereas calling GetItems on a folder or geodatabase item, for example, enumerates all of the _external items_ that they each contain (regardless of whether the folder or geodatabase have been added to the project or not). GetItems on a "container" (like a folder or geodatabase) always searches one level deep. To perform a multi-level search (e.g. to drill down through a folder hierarchy), the returned Items should be tested for "IsContainer" equals true and their content likewise enumerated with GetItems (recursively) and so on.

As `GetItems<T>` is a generic function, it can be constrained to return only items of a particular type using its template parameter "T". This is especially useful when searching the content of the project for just items of a particular type. For example:

```cs
  //get just the maps - use MapProjectItem
  var maps = Project.Current.Getitems<MapProjectItem>();

  //Get a specific map
  var map = Project.Current.GetItems<MapProjectItem>().FirstOrDefault(
                                               m => m.Name == "Map 1");

  //get just the database connections - use GDBProjectItem
  var gdbs = Project.Current.Getitems<GDBProjectItem>();

  //get just the layouts - use LayoutProjectItem
  var layouts = Project.Current.Getitems<LayoutProjectItem>();

  //etc.

  //Just get them all - no constraints
  var allItems = Project.Current.GetItems<Item>();

```

As `GetItems<T>` returns an `IEnumerable`, the result can be extended with Linq expressions to further refine and filter the retrieved content. For example, this is a search on the first folder connection of a given name in the project for any mxd files it contains:

```c#

    //Declarations in a view model, for example
    private static readonly object _lock = new object();
    private ObservableCollection<Item> _mxdResults = = new ObservableCollection<Item>();

    ...
    //Call to BindingOperations to sync access to the ObservableCollection, eg in the ctor
    BindingOperations.EnableCollectionSynchronization(_mxdResults , _lock);
    ...

    ///<summary>Property for binding of search results</summary>
    public ObservableCollection<Item> MxdResults => _mxdResults ;

    /// <summary>Performs the search for mxds on the given folder</summary>
    private async Task SearchFirstFolderForMxdsAsync(string Folder) {
       // find the folder project item - Use Ling FirstOrDefault extension on the returned IEnumerable
       var folder = Project.Current.GetItems<FolderConnectionProjectItem>().FirstOrDefault(f => f.Path == Folder);
       await QueuedTask.Run(() => {
          lock(_lock) {
             _mxdResults.Clear();
             //Call GetItems to get the folder content (one level deep)
             foreach (var item in folder.GetItems()) {
                 if (item.Name.EndsWith("mxd"))
                    _mxdResults.Add(item);
             }
        }
     }

```

Content returned from GetItems are **snapshot** collections. They are not refreshed if the child content of given parent project item changes (e.g. a new file or feature class is added). Content must be re-queried.

Project also provides a `public Task<IEnumerable<Item>> SearchAsync(string query)` function that supports a keyword search of project item content based on the information that a given project item may contain in its metadata (e.g. in its keywords, tags, summary, etc.). Refer to [topic 9205](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9205.html) in the API Reference.

### FindItems

FindItems is useful when you already have a path or catalog path to an item on disk or in a geodatabase. FindItems first searches for the content in the Pro index (which includes content that has been added to the project). If the item <u>is</u> found in the index, the item <u>is</u> returned. If the item is _not_ found in the index, FindItems checks the path to assure the content is valid, and, if so, creates a new item. Additionally, if the path is either to a folder or a file geodatabase, then the item is added to the project and will be indexed. If the path is bad, null is returned.

```c#
 //retrieve a pdf
 var pdfPath = @"E:\Temp\Layout1.pdf";
 var pdf = Project.Current.FindItem(pdfPath);

 //retrieve a folder (the folder will be added to the project)
 var folderPath = @"E:\Data\SampleData";
 var folder = Project.Current.FindItem(folderPath);

 //retrieve a feature class and select it in the Catalog pane (assuming the catalog pane has focus)
 var fcPath = @"E:\Pro\CommunitySampleData\Interacting with Maps.gdb\Crimes";
 var fc = Project.Current.FindItem(fcPath);

```

If the item(s) is a project content item, it can be further cast to the relevant "ProjectItem" class (i.e. "project items" like map, style, layout, scene, toolbox, etc.) 

### Geodatabase Content

Assuming you have retrieved an item corresponding to geodatabase content, the next step is usually to access the underlying `ArcGIS.Core.Data` dataset it contains. Items corresponding to geodatabase content are usually retrieved from the browse dialog when a user browses into a geodatabase and selects one of the geodatabase objects within it or from an item selected in the Catalog window or pane.  There are many types of datasets, some examples are: a feature dataset, a feature class, a table, or a relationship class. The dataset types currently supported are defined by the ArcGIS.Core.Data enumeration [DatasetType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic6816.html) 

A number of methods have been added to the ItemFactory class to facilitate retrieval of dataset and data definition.  These are [GetDatasetType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73606.html), [GetDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73605.html) and [GetDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73607.html).  There are also the corresponding [CanGetDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73603.html) and [CanGetDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73604.html) properties.

First, lets examine how to retrieve the geodatabase content from an item chosen in the Browse dialog. 

```cs
  var openDlg = new OpenItemDialog
  {
    Title = "Select a Feature Class",
    InitialLocation = @"C:\Data",
    MultiSelect = false,
    BrowseFilter = BrowseProjectFilter.GetFilter(ArcGIS.Desktop.Catalog.ItemFilters.geodatabaseItems_all)
  };

  //show the browse dialog
  bool? ok = openDlg.ShowDialog();
  if (!ok.HasValue || openDlg.Items.Count() == 0)
    return;   //nothing selected

  await QueuedTask.Run(() =>
  {
    // get the item
    var item = openDlg.Items.First();

    // see if the item has a dataset
    if (ItemFactory.Instance.CanGetDataset(item))
    {
      // get it
      using (var ds = ItemFactory.Instance.GetDataset(item))
      {
        // access some properties
        var name = ds.GetName();
        var path = ds.GetPath();

        // if it's a featureclass
        if (ds is ArcGIS.Core.Data.FeatureClass fc)
        {
          // create a layer 
          var layer = LayerFactory.Instance.CreateLayer(new Uri(path), MapView.Active.Map);
 
          // continue
        }
      }
    }
  });
```

Next, lets retrieve the geodatabase content from a selection in the Catalog pane. In order to know when an item is selected in the Catalog pane, subscribe to the [ProjectWindowSelectedItemsChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19249.html).

```cs

  // subscribe to event
  ProjectWindowSelectedItemsChangedEvent.Subscribe(async (ProjectWindowSelectedItemsChangedEventArgs args) =>
  {
    if (args.IProjectWindow.SelectionCount > 0)
    {
      // get the first selected item
      var selectedItem = args.IProjectWindow.SelectedItems.First();

      await QueuedTask.Run(() =>
      {
        // get the datasetType
        var dataType = ItemFactory.Instance.GetDatasetType(selectedItem);

        // get the dataset Defintion
        if (ItemFactory.Instance.CanGetDefinition(selectedItem))
        {
          using (var def = ItemFactory.Instance.GetDefinition(selectedItem))
          {
            if (def is ArcGIS.Core.Data.FeatureClassDefinition fcDef)
            {
              var oidField = fcDef.GetObjectIDField();
              var shapeField = fcDef.GetShapeField();
              var shapeType = fcDef.GetShapeType();
            }
            else if (def is ArcGIS.Core.Data.Parcels.ParcelFabricDefinition pfDef)
            {
              string ver = pfDef.GetSchemaVersion();
              bool enabled = pfDef.GetTopologyEnabled();
            }

            // etc
          }
        }

        // get the dataset
        if (ItemFactory.Instance.CanGetDataset(selectedItem))
        {
          using (var ds = ItemFactory.Instance.GetDataset(selectedItem))
          {
            if (ds is ArcGIS.Core.Data.FeatureDataset fds)
            {
              // open featureclasses within the feature dataset
              // var fcPoint = fds.OpenDataset<FeatureClass>("Point");
              // var fcPolyline = fds.OpenDataset<FeatureClass>("Polyline");
            }
            else if (ds is FeatureClass fc)
            {
              var name = fc.GetName() + "_copy";

              // create
              LayerFactory.Instance.CreateLayer(new Uri(fc.Path), MapView.Active.Map);
            }
            else if (ds is Table table)
            {
              var name = table.GetName() + "_copy";

              var stParams = new StandaloneTableCreationParams(table);
              stParams.Name = name;

              // create
              StandaloneTableFactory.Instance.CreateStandaloneTable(stParams, MapView.Active.Map);
            }
          }
        }
      });
    }
  });
```

Note: If you are using ArcGIS Pro 2.8 or previous, then accessing the underlying dataset from the item requires a different pattern

 1. Access the path from the Item.Path property.
 2. Parse out the geodatabase connection path from the item path (this can be a path to a file gdb, sde file, or even folder).
 3. Instantiate the datasource pointed to by the connection path.
 4. Retrieve the dataset _named_ in the Item.Name property from the datasource.

If you are starting _from_ a path (and **_not_** an item) it is actually more straightforward to create an Item from the path first and then follow the 4 step procedure above rather than parsing the path for both the datasource and dataset name directly (and attempting to skip creating an Item).

This example illustrates retrieving a feature class from an item returned from the browse dialog:

```cs

 //using ArcGIS.Desktop.Catalog;
 //using ArcGIS.Desktop.Core;
 //using ArcGIS.Desktop.Framework.Threading.Tasks;
 //using ArcGIS.Core.Data;

 var openFc = new OpenItemDialog {
   Title = "Select a Feature Class",
   InitialLocation = @"C:\Data\GDB_data",
   MultiSelect = false,
   //filter for feature classes
   BrowseFilter = BrowseProjectFilter.GetFilter(ArcGIS.Desktop.Catalog.ItemFilters.featureClasses_all)
 };

 //show the browse dialog
 bool? ok = openFc.ShowDialog();			
 if (!ok.HasValue || openFc.Items.Count() == 0)
    return;//nothing selected

 //retrieve the selected feature class
 QueuedTask.Run(()=> {
   var fc_item = openFc.Items.First();
   //see below for the GDBItemHelper class
   using (var fc = GDBItemHelper.GetDatasetFromItem(fc_item) as FeatureClass)) {
      //do something with the fc
      using (var rows = fc.Search()) {
	 //etc
      }
   }
   ...

```

This snippet shows the implementation of a GDBItemHelper class that can be used for extracting the path from a File GDB, Enterprise GDB, or Shapefile GDB item and instantiating its contained dataset:

```cs
 //using ArcGIS.Core.Data;
 //
 //GDBItemHelper utility class for retrieving datasets from File, Enterprise, or Shapefile GDB items
 internal static class GDBItemHelper {
 
   // Keywords
   public const string FeatureClassKeyword = "Feature Class";
   public const string FeatureDatasetKeyword = "Feature Dataset";
   public const string TableKeyword = "Table";
   public const string RelationshipClassKeyword = "Relationship Class";

    //Must use QueuedTask
   public static Dataset GetDatasetFromItem(Item item) {
      //self-documenting...
      if (!QueuedTask.OnWorker)
         throw new ArcGIS.Core.CalledOnWrongThreadException();

      //File
      if (item.TypeID.StartsWith("fgdb_") || item.TypeID.EndsWith("_fgdb"))
         return OpenDatasetForExtension(".gdb", item);
      //Enterprise
      if (item.TypeID.StartsWith("egdb_") || item.TypeID.EndsWith("_egdb"))
         return OpenDatasetForExtension(".sde", item);
      //Shape
      if (item.TypeID.StartsWith("shapefile_"))
         return OpenDatasetForExtension(".shp", item);
      return null;
   }

   //use this flavor if you only have a path
   public static Dataset GetDatasetFromPath(string path) {
       //self-documenting...
       if (!QueuedTask.OnWorker)
          throw new ArcGIS.Core.CalledOnWrongThreadException();

       //check the path is valid - File, Enterprise, Shape
       int indexOfgdb = path.LastIndexOf(".gdb", StringComparison.InvariantCultureIgnoreCase);
       if (indexOfgdb == -1)
          indexOfgdb = path.LastIndexOf(".sde", StringComparison.InvariantCultureIgnoreCase);
       if (indexOfgdb == -1)
          indexOfgdb = path.LastIndexOf(".shp", StringComparison.InvariantCultureIgnoreCase);
       if (indexOfgdb == -1)
          return null;

       //make the item
       var item = ItemFactory.Instance.Create(path);
       //retrieve the dataset
       return GetDatasetFromItem(item);
   }

   private static Dataset OpenDatasetForExtension(string extension, Item item) {

       int indexOfgdb = item.Path.LastIndexOf(extension,
                                    StringComparison.InvariantCultureIgnoreCase);
       if (indexOfgdb == -1)
          return null;

       string gdbPath = item.Path.Substring(0, indexOfgdb + extension.Length);

       if (extension == ".sde") {
          using (var geodatabase = new Geodatabase(
                                      new DatabaseConnectionFile(new Uri(gdbPath)))) {
            if (item.TypeKeywords.Contains(FeatureClassKeyword))
              return geodatabase.OpenDataset<FeatureClass>(item.Name);

            if (item.TypeKeywords.Contains(FeatureDatasetKeyword))
              return geodatabase.OpenDataset<FeatureDataset>(item.Name);

            if (item.TypeKeywords.Contains(TableKeyword))
              return geodatabase.OpenDataset<Table>(item.Name);

            if (item.TypeKeywords.Contains(RelationshipClassKeyword))
              return geodatabase.OpenDataset<RelationshipClass>(item.Name);
         }
      }
      else if (extension == ".gdb") {
         using (var geodatabase = new Geodatabase(
                                     new FileGeodatabaseConnectionPath(new Uri(gdbPath)))) {
            if (item.TypeKeywords.Contains(FeatureClassKeyword))
              return geodatabase.OpenDataset<FeatureClass>(item.Name);

            if (item.TypeKeywords.Contains(FeatureDatasetKeyword))
              return geodatabase.OpenDataset<FeatureDataset>(item.Name);

            if (item.TypeKeywords.Contains(TableKeyword))
              return geodatabase.OpenDataset<Table>(item.Name);

            if (item.TypeKeywords.Contains(RelationshipClassKeyword))
              return geodatabase.OpenDataset<RelationshipClass>(item.Name);
         }
      }
      else if (extension == ".shp") {
         var shapePath = System.IO.Path.GetDirectoryName(gdbPath);
         using (var shape = new FileSystemDatastore(new FileSystemConnectionPath(
							new Uri(shapePath), 
                                                        FileSystemDatastoreType.Shapefile))) {
           return shape.OpenDataset<FeatureClass>(item.Name);
         }
     }
     return null;
   }
 }

```

## Item Metadata

The Item class includes these two properties which provide access to the item’s metadata as an XML document in the ArcGIS metadata format.
 * [GetXml](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17180.html)
 * [SetXml](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17181.html)

An item’s metadata lets you document the item’s content. For example, you can describe where the item’s data came from, how recent it is, what processes have been run on it, what information is available in the fields of its attribute table, and how the item should be used including any legal disclaimers regarding that use. Learn more about viewing and editing metadata in ArcGIS Pro: [view and edit metadata](https://doc.esri.com/en/arcgis-pro/latest/help/metadata/view-and-edit-metadata.html).

The item’s metadata is returned as a string representing the ArcGIS metadata XML document. Use that string to create an XML document that can be manipulated using the XML parser of your choice. For example, you can transform the provided XML to an HTML page that can be displayed outside of ArcGIS Pro. Or, you can use the XML parser’s methods to programmatically update the metadata content and save the changes back to the original item using the SetXml method. The metadata saved back to the item must be in the ArcGIS metadata format. 

The ArcGIS metadata format is documented in the **ArcGIS Metadata Toolkit**, which can be downloaded from the Esri Support site. The toolkit contains an XML DTD that defines the structure of an ArcGIS metadata XML document. It also contains an Excel spreadsheet that documents the elements, and indicates if they are populated automatically by ArcGIS, which metadata styles they participate in, where they appear in the metadata editor, and so on. Sample XML documents are also provided to help correlate the ArcGIS metadata format with standard XML formats such as the FGDC CSDGM and ISO 19115/19139 standards.

## Catalog Context

The context (usually "what is selected") of either the Catalog Pane or a Catalog View can be accessed via their `ArcGIS.Desktop.Core.IProjectWindow` interface &#40;see [topic 14659](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14659.html)&#41;.

To retrieve the catalog pane or any catalog view use:
 * `Project.GetActiveCatalogWindow()` if you want the active catalog view. If no catalog view is active, this returns null.
 * `Project.GetCatalogPane()` if you want the catalog pane (whether it is active or not). Specify `createIfNecessary=false` if you do not the catalog pane created if it has not been created previously.
 * `FrameworkApplication.ActiveWindow` and test it for `IProjectWindow`. If the ActiveWindow _is_ an IProjectWindow it can be either of the catalog pane or a catalog view otherwise the IProjectWindow will be null. 
 * `FrameworkApplication.Panes` enumeration for a specific catalog view (active or not).

```c#
 //Get the active catalog window - either the pane ~or~ a catalog view
 var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow
 if(window != null) {
  ...

 //Get the Catalog pane (whether it is the active window or not)
 var catalog = Project.GetCatalogPane();//will create the pane if needed
 ...

 //enumerate the panes collection
 foreach (var pane in FrameworkApplication.Panes) {
 ...
```

### Getting Selected Items

Accessing an item selection requires the IProjectWindow (catalog pane or view) whose selection you want access and enumerating its `IEnumerable<Item> SelectedItems { get; }` property. Each catalog window maintains its own independent selection (view or the pane). Subscribe to the `ProjectWindowSelectedItemsChangedEvent` event to be notified of selection changes.

```c#
//Get the active catalog window - either the pane ~or~ a catalog view
var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow
var item = window?.SelectedItems.First();
//do something with the selection...

//Get the Catalog pane (whether it is the active window or not)
var catalog = Project.GetCatalogPane();//will create the pane if needed
//get whatever is selected on it
var items = catalog.SelectedItems;

```

### Selecting Items

Selection is performed on project items on the project tab of the catalog pane or catalog views. To perform a selection of items on a catalog window, use its `IProjectWindow.SelectItemAsync` method &#40;[topic19182.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19182.html)&#41;. In no particular order:
 * Retrieve the item to be selected
 * Get the IProjectWindow (catalog pane or view) you want to select the item on
 * [Optional] Get the container you want the item selected _in_ (some items can live in more than one container)

Retrieve the item using any of the methods available for searching or browsing for items such as GetItems. The IProjectWindow should be acquired as described in the [Catalog Context](#catalog-context) above. The last parameter to SelectItemAsync is the container within which you want the specified item to be selected. Catalog content can, in some cases, be browsed either via its "primary" container or, because it may represented as a physical file or folder, via the Folders container (assuming that its parent folder has been added to the project). The same is true of geodatabase content, such as a feature class, which can be browsed via its parent geodatabase item within the "Databases" container or, possibly, the "Folders" container. 

When the SelectItemAsync `container` parameter is set to `null`, the first occurrence of the item found in any container is the one that is selected. If Multiple containers can hold a particular item, they will be searched in the same order as their visual order/arrangement within the catalog window (pane or view) you are selecting it in. For example, selecting a map or toolbox:

```c#
  //"projectWindow" can be either the catalog pane or a catalog view...
  //Maps only occur in the "Maps" container so no container need be specified
  string mapName = "Map";
  var map = Project.Current.GetItems<MapProjectItem>().FirstOrDefault(m => m.Name == mapName);
  projectWindow.SelectItemAsync(map, true, null);//optionally "await"

  //Select the toolbox in the Toolboxes container. Because it is searched
  //before "Folders", and null is specified, the toolbox within the Toolboxes container 
  //will be selected.
  string gpName = "Interacting with Maps.tbx";
  var toolbox = Project.Current.GetItems<GeoprocessingProjectItem>().FirstOrDefault(tbx => tbx.Name == gpName);
  projectWindow.SelectItemAsync(toolbox, true, null);//optionally "await"

```

### Specifying a Container

For those cases where the container within which you want a particular item selected cannot be inferred, the container must be specified. To access the container for use in selecting items, use `Project.Current.ProjectItemContainers` to enumerate through the available containers*.

Containers have a localizable display name (their "Name" attribute) which is shown in the catalog windows as well as a non-localizable "type" or "Path" attribute. The "Path" attribute is the preferred attribute to use when identifying a specific container. It correlates with the value for the "key" parameter for `Project.Current.GetProjectItemContainer(string key)` as well. The complete set of containers in catalog is listed below along with their display name and path. 

Note: `Project.Current.ProjectItemContainers`, like many collections in Pro, is a snapshot selection. What that means is, depending on the actual content of a given project at any given point in time, the list of instantiated project containers can __vary__. In other words, depending on your project content, some containers can be null. (Databases, Folders, Layouts, Locators, Maps, Styles, and Toolboxes are always present). There are also non-visible internal project containers within the collection of containers which can be ignored.

&#42; Project containers are all registered in the `esri_core_projectContainers` category in the [ADGeoDatabase.daml](https://github.com/Esri/arcgis-pro-sdk/blob/master/DAML/ADGeoDatabase.daml.xml#L476).

### ProjectWindowSelectedItemsChangedEvent

Subscribe to `ArcGIS.Desktop.Core.Events.ProjectWindowSelectedItemsChangedEvent` to be notified of selection changes on any catalog window (pane or views). The `ProjectWindowSelectedItemsChangedEventArgs` identifies the `IProjectWindow` and its DAML Id, that triggered the selection changed event. The IProjectWindow con the event args an be accessed to retrieve what is selected.

```c#
//register for selection changed (eg in a dockpane)
internal class LayoutEventSpyViewModel : DockPane {

    protected override Task InitializeAsync() {
ArcGIS.Desktop.Core.Events.ProjectWindowSelectedItemsChangedEvent.Subscribe((args) => {
        var names = string.Join(",", args.IProjectWindow.SelectedItems.Select(i => i.Name).ToList());
        //etc
      });
    ...
```

### Public Containers
<table>
<tr><td><b>Display Name (English)</b></td><td><b>Path or "Key" (Non-localizable)</b></td><td><b>Item content</b></td></tr>
<tr><td>Databases</td><td>GDB</td><td>Database content</td></tr>
<tr><td>Folders</td><td>FolderConnection</td><td>Files and Folders</td></tr>
<tr><td>Investigations</td><td>KnowledgeGraph</td><td>Knowledge Graph Investigations</td></tr>
<tr><td>Layouts</td><td>Layout</td><td>Layouts</td></tr>
<tr><td>Locators</td><td>LocatorsConnection</td><td>Locators</td></tr>
<tr><td>Maps</td><td>Map</td><td>Maps</td></tr>
<tr><td>Raster Function Templates</td><td>RasterFunctionTemplates</td><td>Raster function templates</td></tr>
<tr><td>Reviewer Batch Jobs</td><td>DataReviewerBatchJobs</td><td>Reviewer batch jobs</td></tr>
<tr><td>Reviewer Results</td><td>DataReviewerResources</td><td>Reviewer results</td></tr>
<tr><td>Servers</td><td>ServerConnection</td><td>Server connections</td></tr>
<tr><td>Styles</td><td>Style</td><td>Styles</td></tr>
<tr><td>Tasks</td><td>Task</td><td>Tasks</td></tr>
<tr><td>Toolboxes</td><td>GP</td><td>Toolboxes</td></tr>
<tr><td>Workflows</td><td>WorkflowConnection</td><td>Workflows</td></tr>
</table>

Use the path attribute to select a given container from the collection or the key value with `GetProjectItemContainer` - depending on your project content some containers can be null:

```c#
 //Selecting the maps container
 var maps = Project.Current.ProjectItemContainers.First(c => c.Path == "Maps");
 //or with key
 maps = Project.Current.GetProjectItemContainer("Map");

 //Selecting the Folders container
 var folders = Project.Current.ProjectItemContainers.First(c => c.Path == "FolderConnection");
 folders = Project.Current.GetProjectItemContainer("FolderConnection");

//Selecting the Databases container
 var databases = Project.Current.ProjectItemContainers.First(c => c.Path == "GDB");
 databases = Project.Current.GetProjectItemContainer("GDB");
```

Assuming the desired item has been retrieved along with the relevant catalog window and container, perform the selection:
Select the given item in the container using its `SelectItemAsync` method.

```c#
  //retrieve a feature class and select it in the Catalog pane (assuming the catalog pane has focus)
  var fcPath = @"E:\Pro\CommunitySampleData\Interacting with Maps.gdb\Crimes";
  var fc = Project.Current.FindItem(fcPath);

  //Get the Folders container
  var folderContainer = Project.Current.GetProjectItemContainer("FolderConnection");

  //Select the fc
  var projectWindow = Project.GetCatalogPane();
  await projectWindow.SelectItemAsync(fc, true, true, folderContainer);

 //Get a toolbox and select it in the Folder container, assuming its parent
 //folder has been added to the list of Folders
 string gpName = "Interacting with Maps.tbx";
 var toolbox = Project.Current.GetItems<GeoprocessingProjectItem>().FirstOrDefault(tbx => tbx.Name == gpName);
 var folderContainer = Project.Current.ProjectItemContainers.First(c => c.Path == "FolderConnection");
 
 var projectWindow = Project.GetCatalogPane();
 await projectWindow.SelectItemAsync(toolbox, true, false, folderContainer);
 
```

## Catalog Window

When the catalog window is the active application window (i.e. has focus), its currently displayed primary and secondary portal content type can be changed via the `ICatalogWindow` [interface](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32775.html). The current content type controls which type of content will be displayed in the catalog dockpane treeview. The current catalog content can be queried via `catalogWindow.GetCurrentContentType()` and set via `catalogWindow.SetContentTypeAsync(catContentType)`. If the catalog window is not the current active window then requests to change its displayed content type will be ignored.

```cs

 //Gets the Catalog window/pane
 var catalogWindow = Project.GetCatalogPane() as ICatalogWindow;
 if (catalogWindow.IsActiveWindow)
 {
    //query/change catalog window content
    var catContentType = catalogWindow.GetCurrentContentType();
    //must be on the UI!
    catalogWindow.SetContentTypeAsync(CatalogContentType.Computer);
 }
 

```

### Primary Content

The displayed primary content can be one of four types and each one corresponds to one of the catalog window "tabs". Setting the primary content type activates the appropriate catalog window/dockpane tab. Calling `catalogWindow.SetContentTypeAsync(...)` must be done via the UI thread and not via the QueuedTask.

Primary content type is represented via the `ArcGIS.Desktop.Core.CatalogContentType` [enum](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32773.html).

![CatalogWindow_PrimaryContent.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/CatalogWindow_PrimaryContent.png "Catalog Window Primary Content")

 * `CatalogContentType.Project`  - show the project content
 * `CatalogContentType.Portal`  - show the portal content*
 * `CatalogContentType.Computer`  - show the computer content
 * `CatalogContentType.Favorites`  - show the favorites content

&#42;When the primary content type is "Portal", the secondary portal content type can also be set. See "Secondary Portal Content" below.

```cs

 //Gets the Catalog pane
 var catalogWindow = Project.GetCatalogPane() as ICatalogWindow;
 if (!catalogWindow.IsActiveWindow)
    return; //catalog dockpane must be the active window

 //Change the content to whatever is the next tab
 var catContentType = (int)catalogWindow.GetCurrentContentType();
 catContentType++;

if (catContentType > (int)CatalogContentType.Favorites)
    catContentType = (int)CatalogContentType.Project;

 //Must be on the UI - no QueuedTask!
 catalogWindow.SetContentTypeAsync((CatalogContentType)catContentType);

```

### Secondary Portal Content

When the primary displayed content on the catalog window is `CatalogContentType.Portal`, a series of secondary displayed content types can be set via the `ArcGIS.Desktop.Core.CatalogSecondaryPortalContentType` [enum](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32774.html) corresponding to each of the secondary portal tabs that are visible once `CatalogContentType.Portal` is the active content type. Use `catalogWindow.GetCurrentSecondaryPortalContentType()` to get the current active secondary content type and `catalogWindow.SetSecondaryPortalContentTypeAsync(secondaryPortalContentType)` to set it - assuming that the primary content type is "Portal".

![CatalogWindow_SecondaryContent.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/CatalogWindow_SecondaryContent.png "Catalog Window Secondary Content")

 * CatalogSecondaryPortalContentType.UserContent  - Show portal user content
 * CatalogSecondaryPortalContentType.UserFavorites  - Show portal user favorites
 * CatalogSecondaryPortalContentType.UserGroups  - Show portal user groups
 * CatalogSecondaryPortalContentType.UserOrganization  - Show portal user organization content 
 * CatalogSecondaryPortalContentType.AllContent	 - Show all portal content
 * CatalogSecondaryPortalContentType.LivingAtlas  - Show Living Atlas content

```cs
//Gets the Catalog pane
var catalogWindow = Project.GetCatalogPane() as ICatalogWindow;
if (!catalogWindow.IsActiveWindow)
    return; //catalog dockpane must be the active window

var catContentType = catalogWindow.GetCurrentContentType();
//Is portal content being shown?
if (catContentType == CatalogContentType.Portal)
{
    //check what is the portal content type being shown...
    var portalContentType = (int)catalogWindow.GetCurrentSecondaryPortalContentType();
    //advance to the next tab
    portalContentType++;
    if (portalContentType > (int)CatalogSecondaryPortalContentType.LivingAtlas)
        portalContentType = (int)CatalogSecondaryPortalContentType.UserContent;

    //set the secondary portal content type
    //Must be on the UI - no QueuedTask!
    catalogWindow.SetSecondaryPortalContentTypeAsync(
        (CatalogSecondaryPortalContentType)portalContentType);
}
```

## Detecting Project Changes

Addins needing to detect, or listen for, changes to the project should subscribe to the [ArcGIS.Desktop.Core.Events.ProjectItemsChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9303.html) event. `ProjectItemsChangedEvent` is fired whenever the collection of project items associated with the project is changed. Addins should examine the `ProjectItemsChangedEventArgs.Action` property to determine the nature of the change (add, remove, replace, etc.) and execute whatever is their associated logic accordingly. In this example, the addin code is listening for `NotifyCollectionChangedAction.Add` associated with new maps and layouts:

```cs
 ...

 ArcGIS.Desktop.Core.Events.ProjectItemsChangedEvent.Subscribe(args => {
   //Collect the items involved in the event
   var items = new List<Item>();

   if (args.ProjectItem is Item item)//just one item
      items.Add(item);
   else if (args.ProjectItemsCollection != null)//more than one
      items.AddRange(args.ProjectItemsCollection);

   switch (args.Action) {
      case System.Collections.Specialized.NotifyCollectionChangedAction.Add:
         var layouts = items.OfType<LayoutProjectItem>()?.ToList() ??
		 new List<LayoutProjectItem>();
         //TODO process new layout(s)
         var maps = items.OfType<MapProjectItem>()?.ToList() ??
		 new List<MapProjectItem>();
         //TODO process new map(s)
         break;
      case System.Collections.Specialized.NotifyCollectionChangedAction.Remove:
         //TODO handle remove
         break;
      case System.Collections.Specialized.NotifyCollectionChangedAction.Replace:
         //TODO handle replace
         break;
      default:
         break;
   }
 });

```

## Favorites

Favorites is a collection of frequently used connections to folders, databases, toolboxes, servers, custom styles and statistical data collections. The [FavoritesManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15884.html) class allows developers to programmatically customize the favorites collection which are accessible in the UI via the Catalog pane or Catalog view. Any changes made to favorites are saved instantly when the change is made and is independent of project saving. 

The following example shows how to add a folder to the favorites collection.  First create an item using the ItemFactory class. Use the `GetFavorite` method to verify the item is not already in the collection. This function returns a non-null [Favorite](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72347.html) object if the item can be found in the favorites collection.  If the favorite doesn't exist, the `CanAddAsFavorite` function should be used before adding the item to ensure that the item type is supported by the favorites collection. 

```c#
  var itemFolder = ItemFactory.Instance.Create(@"d:\data");

  // is the folder item already a favorite?
  Favorite fav = FavoritesManager.Current.GetFavorite(itemFolder);
  if (fav == null)
  {
    if (FavoritesManager.Current.CanAddAsFavorite(itemFolder))
    {
      fav = FavoritesManager.Current.AddFavorite(itemFolder);
    }
  }
```

Just as within the ArcGIS Pro application, if your organization has an enterprise geodatabase, a GIS server, or a folder containing data used by all projects, you can add these items to your favorites **and** set them to be added automatically to all new projects you create. This behavior is controlled by the `addToAllNewProjects` parameter in the AddFavorite or InsertFavorite methods or by the `IsAddedToAllNewProjects` property on the Favorite class.

Here's an example of adding a new favorite with the flag set.

```c#
  var itemFolder = ItemFactory.Instance.Create(@"d:\data");

  // is the folder item already a favorite?
  Favorite fav = FavoritesManager.Current.GetFavorite(itemFolder);
  if (fav == null)
  {
    if (FavoritesManager.Current.CanAddAsFavorite(itemFolder))
    {
      fav = FavoritesManager.Current.AddFavorite(itemFolder, true);
    }
  }
```

And here's a code example showing the flag being toggled for an existing folder connection.

```c#
  var itemFolder = ItemFactory.Instance.Create(@"d:\data");

  // is the folder item already a favorite?
  Favorite fav = FavoritesManager.Current.GetFavorite(itemFolder);
  if (fav != null)
  {
    // if it's already set to be added to all new projects
    if (fav.IsAddedToAllNewProjects)
      // clear the flag
      FavoritesManager.Current.ClearIsAddedToAllNewProjects(fav.Item);
    else
      // set the flag
      FavoritesManager.Current.SetIsAddedToAllNewProjects(fav.Item);
  }
```

To retrieve the current set of favorites use the `GetFavorites` method.  This returns a readonly list of Favorite items. You can iterate through the favorites, examining each item one by one.  The `Item` property on the Favorite class gives access to the underlying item object.  Here's some sample code illustrating this. 

```c#
var favorites = FavoritesManager.Current.GetFavorites();
foreach (var favorite in favorites)
{
  bool isAddedToAllProjects = favorite.IsAddedToAllNewProjects;
  // retrieve the underlying item of the favorite
  Item item = favorite.Item;

  // Item properties
  var itemType = item.TypeID;
  var path = item.Path;

  // if it's a folder item
  if (item is FolderConnectionProjectItem)
  {
  }
  // if it's a goedatabase item
  else if (item is GDBProjectItem)
  {
  }
  // else 
}

```

Finally the `FavoritesChangedEvent` is fired every time the favorites collection is changed.  Addins interested in changes to the favorites collection should subscribe to this event.

```c#
 ArcGIS.Desktop.Core.Events.FavoritesChangedEvent.Subscribe((args) =>
 {
   // favorites have changed
   int count = FavoritesManager.Current.GetFavorites().Count;
 });
```


## Browse Dialog Filters  

ArcGIS Pro allows developers to programmatically create and configure browse dialog filters for use with the [`OpenItemDialog`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8992.html) and [`SaveItemDialog`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9001.html) to control what is visible and can be browsed. 

To create browse dialog filters, developers can either create an instance of the [`BrowseProjectFilter class`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27531.html) configuring it with the item types they wish to filter for, or can use one of the many predefined filters, or can do both. In Pro, filters are identified by DAML ids which are registered in the _"esri_browseFilters"_ category in the respective DAML files for each Pro extension. 

To retrieve a Pro filter at runtime, use the `BrowseProjectFilter.GetFilter(filterName)` static method where `filterName` is the DAML id of the filter to be retrieved. Pro also provides an [ArcGIS.Desktop.Catalog.ItemFilters](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8983.html) class which has a number of properties defined representing the DAML ids for filters for many of the most common ArcGIS Pro content types. Refer to [ProSnippets: Browse Dialog Filters](ProSnippets-Browse-Dialog-Filters) for usage examples of every ArcGIS Pro filter. By default, a new (unconfigured) BrowseProjectFilter will browse all file types supported by Pro.

```cs
 //Retrieve the pre-defined filter for all file types 
 var fileFilter = BrowseProjectFilter.GetFilter("esri_browseDialogFilters_browseFiles");
 fileFilter.FileExtension = "*.*";//restrict to specific extensions as needed
 fileFilter.BrowsingFilesMode = true;
 //Specify a name to show in the filter dropdown combo box - otherwise the name
 //will show as "Default"
 fileFilter.Name = "All Files";

 //This is equivalent to configuring a filter to retrieve all supported file types
 var defaultFilter = new BrowseProjectFilter();
 //Specify a name to show in the filter dropdown combo box - otherwise the name
 //will show as "Default"
 defaultFilter.Name = "All Pro Files";

 //Retrieve the pre-defined filter for adding content to a map using ItemFilters
 //Note: this is an example of a composite filter which is covered in the next
 //section
 var contentFilter = BrowseProjectFilter.GetFilter(ItemFilters.composite_addToMap);
 
 //Use the filter with the OpenItemDialog
 var dlg = new OpenItemDialog() {
    BrowseFilter = fileFilter, //or use defaultFilter or contentFilter...
    Title = "Browse Content"
 };
 //show the dialog and retrieve the selection if there was one
 if (!dlg.ShowDialog().Value)
   return;
 var item = dlg.Items.First();
```

### Composite Filters

Filters can be combined with other filters to build your own composites. Composite filters show up as multiple entries in the Open and Save ItemDialogs filter combos - with each entry representing an individual filter contained within the overall composite. For example, the screenshot below shows the names of the individual filters comprising the `esri_browseDialogFilters_composite_addToMap` filter - identified by the `ItemFilters.composite_addToMap` member (and used in the example above):

 ![OpenItemDialogCombo](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/filter_names_combo.png)

To create a composite filter, add each individual filter to be used in the composite to the BrowseProjectFilter's `Filters` collection via its [`AddFilter`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27543.html) method. In the following example a composite filter is created to browse for both .lyr and .lyrx files:

```cs	
  var compositeFilter = new BrowseProjectFilter();//this will be our composite
  //Add the Pro filter for .lyr files
  compositeFilter.AddFilter(BrowseProjectFilter.GetFilter(
                                          "esri_browseDialogFilters_layers_lyr"));
  //Add the Pro filter for .lyr _X_ files
  compositeFilter.AddFilter(BrowseProjectFilter.GetFilter(
                                          "esri_browseDialogFilters_layers_lyrx"));

  //Display the composite filter in an Open Item dialog
  var dlg = new OpenItemDialog {
    Title = "Open LYR and LYRX files",
    InitialLocation = @"E:\Pro",
    BrowseFilter = compositeFilter
  };
  bool? ok = dlg.ShowDialog();
```	

Notice that the names of both the filters show up in the browse dialog:

![compositeFilter](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/compositeFilter2.png)

### Customizing Filters By Type ID

At its most granular level, filters work by filtering in (or out) items based on their underlying _type id_. Type ids are string identifiers assigned to each, individual, item _type_ in Pro to uniquely identify its given content _type_. Content _types_ include file types such as mxds, layer files, package types and so forth as well as geodatabase types and online types as well. Content type ids are declared in the Pro extension daml files within the `esri_item` category. The complete Pro type id reference can be found here: [ArcGIS Pro TypeID Reference](ArcGIS-Pro-TypeID-Reference). The corresponding type id for a given item is accessed via its [Item.TypeID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9141.html) property.

Content types can be added or removed to an existing filter via the `BrowseProjectFilter` [AddCanBeTypeId](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27539.html) and [AddMustNotBeTypeId](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27546.html) methods. Using our previous example, instead of making a composite filter to show .lyr and .lyrx files, we will instead modify the `esri_browseDialogFilters_layers_lyrx` filter to also include .lyr files. The example uses `BrowseProjectFilter.AddCanBeTypeId("layer_general")` to add the type id "layer_general" to the filter. `layer_general` is the corresponding type id for .lyr files:

```cs
  var layerFileFilter = BrowseProjectFilter.GetFilter(
                          "esri_browseDialogFilters_layers_lyrx"));
  //Add lyr files to this browse filter by type id
  layerFileFilter.AddCanBeTypeId("layer_general");
  //Provide a display name for the filter (optional)
  layerFileFilter.Name = "Layer Files (LYRX) and Layer Files (LYR)";
 
  //TODO: Show the OpenItemDialog as before...
```

Notice this is a single filter for both .lyr and .lyrx files and not a composite as before:

  ![BrowseFilterNamedDAMLParameter](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/LyrLyrx.png)


Type ids can also be used in-lieu of predefined filters to create your own custom browse experience from scratch. In the following example, the filter is configured to browse only for polygon features. Notice the use of `BrowseProjectFilter.AddCanBeTypeId("fgdb_fc_polygon")` to specify just polygon feature classes as the filtered type to be shown in the dialog:

```cs
  //In this case we do not use a pre-defined filter
  var polyFilter = new BrowseProjectFilter();//this will be our polygon-only filter
  polyFilter.AddCanBeTypeId("fgdb_fc_polygon");//filter only polygons
  polyFilter.Name = "Polygons only";

  //Display the filter in an Open Item dialog
  var dlg = new OpenItemDialog {
    Title = "Open Polygon Feature Classes",
    InitialLocation = @"E:\Pro",
    BrowseFilter = polyFilter
  };
  bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowseFilterPolygonsOnly](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/polygons_only_filter.png)


You can further configure the browsing behavior of the filter by enabling or disabling browsing into specific container types (such as file geodatabases or folders) using [AddDoBrowseIntoTypeId](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27540.html) and [AddDontBrowseIntoTypeId](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27542.html) respectively.

### Customizing Filters By Flags

In conjunction with type ids, filters also allow similar customizations via predefined `BrowseProjectFilter.FilterFlags`. The complete set of available filter flags are found here: [BrowseProjectFilter.FilterFlag enumeration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27529.html). They work in exactly the same way as type ids except that the flags operate at a higher-level of granularity (than type ids). An individual flag typically represents the consolidation of multiple type ids where the name of the flag gives an indication of the respective content types it filters. For example the flags `BrowseProjectFilter.FilterFlag.FeatureClass`, `BrowseProjectFilter.FilterFlag.Layer`, and `BrowseProjectFilter.FilterFlag.AddToMap` represent feature class, layer file, and "all types suitable for adding to a map" content types respectively. In many cases they are synonymous with equivalent (predefined) filters declared in `ItemFilters`.

Use flags in the same way as you use type ids. Add or Exclude content types via the [AddCanBeFlag](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27538.html) and [AddMustNotBeFlag](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27545.html) methods and configure the browse behavior of containers with flags via [AddDontBrowseIntoFlag](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27541.html). 

Use of flags is **not** mutually exclusive from the use of type ids. In fact, Flags can be combined with type ids to provide both a coarse and very fine grained level of filter customization. For example a flag can be used to "add" a large number of content types to a filter which can then be refined by excluding or including very specific content types via their type id. For example, here we create a browse filter to show all feature content _except_ polygon feature classes using a combination of the `BrowseProjectFilter.FilterFlag.FeatureClass` flag and `fgdb_fc_polygon` type id.

```cs
 var noPolyFilter = new BrowseProjectFilter();//this will be our polygon-only filter
 //Show all feature class types using the FeatureClass flag
 noPolyFilter.AddMustBeFlag(BrowseProjectFilter.FilterFlag.FeatureClass);
 //Refine the filter to exclude polygons
 noPolyFilter.AddMustNotBeTypeId("fgdb_fc_polygon");
 noPolyFilter.Name = "No Polygons";

 //Display the filter in an Open Item dialog
 var dlg = new OpenItemDialog {
    Title = "No Polygon Feature Classes",
    InitialLocation = @"E:\Pro",
    BrowseFilter = noPolyFilter
 };
 bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowseFilterNoPolygons](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/no_polygons_filter.png)

### Browse Places

Browse places are the set of available nodes shown in the treeview (in the left pane) of the Open and Save item dialogs. There are currently three available "browse places" (all shown by default): A Project, Portal (or "Online"), and Computer browse place, each of which can be expanded to browse its content. Which browse places are _included_ "in" or _excluded_ "from" the dialog can be controlled via the `BrowseProjectFilter` [Includes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27560.html) and [Excludes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27557.html) collections. Add the string identifier of the browse place to be included or excluded from the corresponding collection to the relevant "Includes" or "Excludes" collection (see below). Note: Browse Places are _**always implicitly included**_ so "including" a browse place is, in reality, equivalent to a no-op. 

The project browse place node can be further refined by including or excluding individual item containers from within it by specifying _their_ container _path_ or "**key**" in the same "Includes" or "Excludes" collections. By default, all project containers are included in the Project browse place.

**Open and Save Item Dialog Browse Place Identifiers**  

<table>
<tr><th>Browse Place</th><th>Identifier</th><th>Notes</th></tr>
<tr><td>Project</td><td>project_browse_place_project</td><td>Can be customized via container keys</td></tr>
<tr><td>Portal (Online)</td><td>esri_browsePlaces_Online</td><td></td></tr>
<tr><td>Computer</td><td>esri_browsePlaces_Computer</td><td></td></tr>
</table>

In this example, the Project browse place is limited to showing just the Folders, Databases, Styles, and Servers containers. The Portal browse place has been excluded. The dialog is using a default browse project filter (no explicit filtering specified). The Project and Computer browse places did **not** have to be _explicitly_ included to be shown:

```cs
  var defaultFilter = new BrowseProjectFilter();

  //Exclude Portal. Project and Computer are implicitly included.
  defaultFilter.Excludes.Add("esri_browsePlaces_Online");

  //Customize the containers shown in the Project Browse Place.
  //Listing _any_ included container restricts the Project Browse Place to
  //showing _just those explicitly included_ in the list.
  defaultFilter.Includes.Add("FolderConnection");
  defaultFilter.Includes.Add("Style");
  defaultFilter.Includes.Add("GDB");
  defaultFilter.Includes.Add("ServerConnection");

  var dlg = new OpenItemDialog {
    Title = "Customized Browse Places",
    InitialLocation = @"E:\Pro",
    BrowseFilter = defaultFilter
  };
  bool? ok = dlg.ShowDialog();
```
<br/>

 ![BrowsePlacesCustomized](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/customized_browse_places.png)

Note: The complete list of project containers can be found in the [Public Containers](#public-containers) table in this document.

### Configure Filters in DAML

BrowseProjectFilters can be declared in DAML in addition to being configured in code.  A new browse filter in DAML must be registered as a component with the `esri_browseFilters` Pro category. The newly added browse filter component specifies: 
 
 * A unique identifier. This will be specified as the "id" attribute. This string will be passed as a parameter to the BrowseProjectFilter constructor to create an instance of the filter.
 * A `<content>` child element containing:
   * `displayName` attribute.
   * `include` attribute that corresponds to the BrowseProjectFilter.Includes collection.
   * `exclude` attribute that corresponds to the BrowseProjectFilter.Excludes collection.
 * One or more filter configuration child elements, each of which can have multiple `<type>` child elements with an id attribute. These elements are used to build the "Allow" and "Deny" list of typeIDs and/or flags to display in the filter:
  
   * `<canBeTypeIds>` - TypeIDs that will be displayed by the filter. 
   * `<canBeFlags>` - Content type flags to be displayed by the filter.
   * `<mustNotBeTypeIds>` - Specific TypeIDs to be excluded by the filter.
   * `<mustBeFlags>` - Content type flags that browsed content must be
   * `<mustNotBeFlags>` - Content type flags that will be excluded
   * `<doBrowseIntoTypeIds>` - TypeIDs that you can browse into. For example, using the typeID "raster_tiff" will allow the filter to browse into tiff images.
   * `<dontBrowseIntoTypeIds>` - Specific TypeIDs to prevent from being browsable.
   * `<dontBrowseIntoFlags>` - Content type flags of containers not to be browsed into
	
As an example, here is a DAML code snippet that creates a new filter to display just line feature classes within File Geodatabases only:

```xml
  <ArcGIS>
    ...
    <categories>
     <updateCategory refID="esri_browseFilters">
       <insertComponent id="NewLineFeatures_Filter">
        <content displayName="Line feature class in FGDB" include="FolderConnection, GDB"
                 exclude="esri_browsePlaces_Online">
           <canBeTypeIds>
             <type id="fgdb_fc_line"/>
           </canBeTypeIds>
           <dontBrowseIntoFlags>
             <type id="DontBrowseFiles" /><!-- note this is a flag not a type id -->
           </dontBrowseIntoFlags>
	   <doBrowseIntoTypeIds>
	      <type id="database_fgdb" />
	   </doBrowseIntoTypeIds>
	 </content>
        </insertComponent>
    </categories>
    ....
```

With this filter defined in the add-in Config.daml, it is available for use at anytime (by any add-in) in the Pro session. Invoke the BrowseFilterClass constructor passing in the DAML id of the custom filter as its parameter - `NewLineFeatures_Filter` in this case.

```cs
 var customFilterFromDaml = new BrowseProjectFilter("NewLineFeatures_Filter");
 var dlg= new OpenItemDialog {
   Title = "Open Line Feature classes",
   InitialLocation = @"C:\Data",
   BrowseFilter = customFilterFromDaml
 };
 bool? ok = dlg.ShowDialog();
```

	
![LineFCOnly](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/BrowseFilters/lineFGDB.png)

An example of creating a custom filter to display your own custom items can be found in the following ProGuide: [ProGuide: Custom items](ProGuide-Custom-Items), step 6.


## UI Controls

### Sign On
The [Sign On Control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10007.html) is a UI component similar to the core sign on UI at the top right of the the ArcGIS Pro application. Use this control within an Add-in or Configuration to allow users to sign into ArcGIS Online or a portal.  If the user is already signed-in, user details are displayed. 

![SignOnControl](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/SignOnControl.png)

Add the control to a view 
```xaml
xmlns:coreControls="clr-namespace:ArcGIS.Desktop.Core.Controls;assembly=ArcGIS.Desktop.Core"

<coreControls:SignOnControl x:Name="signOn"/>
```

The control has a number of read-only dependency properties which can be used to display the following information
- [SignedOnDisplayName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10061.html)
- [SignedOnInitials](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10065.html)
- [SignedOnUserName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10083.html)
- [SignedOnFullName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10064.html)
- [SignedOnOrganizationName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10081.html)
- [ActivePortalUri](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10051.html)
- [IsSignedIn ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10057.html)

You can also listen to the [SignOnStatusChanged](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10098.html) event with the [SignOnStatusChangedEventArgs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10123.html) containing the same information. 


```cs
  signOn.SignOnStatusChanged += SignOn_SignOnStatusChanged;

  private void SignOn_SignOnStatusChanged(object sender, ArcGIS.Desktop.Core.Controls.SignOnStatusChangedEventArgs args)
  {
    var isSignedIn =  args.IsSignedIn;
    var userName = args.SignedOnUserName;
    var portal = args.CurrentPortalUri;
    var fullName = args.SignedOnFullName;
    var orgName = args.SignedOnOrganizationName;
  }
```

A configuration using the SignOn Control can be found at [ProStartPageConfig](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Configuration/ProStartPageConfig).


### Recent Projects
The [Recent Projects Control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9955.html) is a component similar to the project list UI displayed on the Open or New Project pages of the ArcGIS Pro application. It displays the recently opened and pinned ArcGIS Pro projects. Use this control within a Configuration on a custom StartPage to replicate the standard ArcGIS Pro experience.  You can also use the control with an Add-in as required. 

Add the control to a view 
```xaml
xmlns:coreControls="clr-namespace:ArcGIS.Desktop.Core.Controls;assembly=ArcGIS.Desktop.Core"

<coreControls:RecentProjectsControl x:Name="recentProjects"                                       
                                        ViewType="List"
                                        ShowHorizontalScroll="Auto"
                                        ShowVerticalScroll="Auto" />
```

Customize the UI by setting the [IsTitleVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9966.html), [IsFilterVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9962.html), [IsViewTypesVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14289.html), [IsSortVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9964.html), [IsBrowseProjectsVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9959.html) flags.   You can also set the [ViewType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14322.html) to be "List" or "Tile".

The list of recent and pinned projects can be retrieved by the read-only dependency properties [RecentProjects](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9969.html) and [PinnedProjects](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9967.html). 

The [SelectedProjectChanged](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14324.html) event fires when a project is selected, allowing you to specify a custom action.  Typically this would be opening the selected project, but allows other actions to be specified. 

![RecentProjects](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/RecentProjectsControl.png)

A configuration using the RecentProjectsControl can be found at [ProStartPageConfig](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Configuration/ProStartPageConfig).


### Recent Templates
The [Recent Templates Control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9976.html) is a component similar to the template list UI displayed on the Open or New Project pages of the ArcGIS Pro application. It displays the recently used and pinned ArcGIS Pro project template. Use this control within a Configuration on a custom StartPage to replicate the standard ArcGIS Pro experience.  You can also use the control with an Add-in as required. 

Add the control to a view 
```xaml
xmlns:coreControls="clr-namespace:ArcGIS.Desktop.Core.Controls;assembly=ArcGIS.Desktop.Core"

<coreControls:RecentTemplatesControl x:Name="recentTemplates" />
```

Customize the UI by setting the [IsTitleVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9991.html) or [IsBrowseTemplatesVisible](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9981.html) flags. 

The list of recent and pinned templates can be retrieved by the read-only dependency properties [RecentTemplates](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9994.html) and [PinnedTemplates](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9992.html) 

The [SelectedTemplateChanged](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14356.html) event fires when a template is selected, allowing you to specify a custom action.  Typically this would be opening a project with the specified template, but allows other actions to be specified. 

![RecentTemplates](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Content/RecentTemplatesControl.png)

A configuration using the RecentTemplatesControl can be found at [ProStartPageConfig](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Configuration/ProStartPageConfig).
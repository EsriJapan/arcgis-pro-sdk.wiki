The Reports functionality in ArcGIS Pro is delivered through the ArcGIS.Desktop.Reports namespace in the ArcGIS.Desktop.Layouts assembly. This assembly provides classes and members that support managing reports, report elements and working with the report views. This includes creating new reports and report elements, modifying existing elements, managing selections, and report view control and navigation.

 * ArcGIS.Desktop.Reports namespace in the ArcGIS.Desktop.Layouts.dll
```text
Language:      C#
Subject:       Reports
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

* [Report class](#report-class)
* [Reference an existing report](#reference-an-existing-report)
* [Create a new report](#create-a-new-report)
    * [Summary](#summary)
    * [Report Datasource](#report-datasource)
       * [Sorting and Grouping data](#sorting-and-grouping-data)
    * [Design the report](#design-the-report)
       * [Report Template](#reporttemplate)
       * [Report Styling](#report-styling)
       * [Report Page](#report-page)
       * [Summary statistics](#summary-statistics)
* [Create a report from a custom report template](#create-a-report-from-a-custom-report-template)
    * [ReportCustomTemplateDefinition](#reportcustomtemplatedefinition)  
       * [Configuring the datasource](#configuring-the-datasource)
       * [Configuring other report elements](#configuring-other-report-elements)
* [Report Sections](#report-sections)
    * [Create elements in a report section](#create-elements-in-a-report-section)
    * [Report element selection and navigation](#report-element-selection-and-navigation)	
* [Subreport](#subreport)
    * [Subreport datasource](#subreport-datasource)
* [Report View class](#report-view-class)
    * [Activate a Report View](#activate-a-report-view)
* [Report Events](#report-events)
* [Export a report](#export-a-report)
* [Related reports](#related-reports)
* [Supplemental pages](#supplemental-pages)
* [A complete, working example](#a-complete-working-example)
* [Report Options](#report-options)

## Report class

The [Report](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18662.html) class provides access to basic report properties, report elements, and export methods. Reports are stored within projects as report items (visible in the Catalog pane) and a project can contain many reports. Existing reports appear in the Catalog pane as individual project items, or as open (report) views. There can be multiple views open for a single report, though, same as with all other view types, only one report view can be active at any one time. 

## Reference an existing report
There are a two ways to reference an existing report in a project:  First, reference a report associated with an active report view, assuming there is one open and active in the application. The report is accessible off the ReportView's [Report](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30928.html) property (eg `ReportView.Active.Report`). If there is no active report view then "ReportView.Active" will be null.

```C#
//Reference a report associated with an active report view
ReportView activeReportView = ReportView.Active;
if (activeReportView != null)
{
  Report report = activeReportView.Report;
}
```

Second, reports can be accessed via their associated [ReportProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18672.html), located in the Catalog pane. Use [ReportProjectItem.GetReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18677.html) to return the underlying Report. To activate the report (i.e. open a report view), call `ProApp.Panes.CreateReportPaneAsync(report);`. This is also covered in the [Activate a Report View](#activate-a-report-view) sub-section.

```C#
//Reference a report associated with a report project item
var reportItem = Project.Current.GetItems<ReportProjectItem>()
                             .FirstOrDefault(item => item.Name.Equals("Some Report Name"));

if (reportItem != null)
{
  //Get the report associated with the reportItem
  Report report = await QueuedTask.Run(() => reportItem.GetReport());
  //activate a view
  FrameworkApplication.Panes.CreateReportPaneAsync(report);//Must be called on the UI
}
```

## Create a new report

### Summary
Reports are created programmatically via the various [ReportFactory.Instance.CreateReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26301.html) method overloads. When a report is created a report project item is added to the Contents pane but it is not automatically opened in a new report view.  Call `FrameworkApplication.Panes.CreateReportPaneAsync(report)` to activate a new report view, as needed. FrameworkApplication.Panes.CreateReportPaneAsync must be called on the UI thread.

To create a new report with minimum parameters, use the overload that accepts a report name (string) and the [ReportDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26274.html). Use the [ReportDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26274.html) class to define properties such as the fields to be displayed in the report as well as a definition query that filters the underlying data. This is described in further detail in the [Report Datasource](#report-datasource) section:

```C#
//Create a new report using minimum properties
QueuedTask.Run(() =>
{
  var newReport = ReportFactory.Instance.CreateReport("New Report", reportDataSource);
//TODO use the report
});
```

You can also create a report with more advanced options by using a specific Report Template, styling options, field statistics, page size and margins. Detailed help on how to work with [ReportTemplate](#reporttemplate), [Report Styling](#report-styling) and [Report Page](#report-page) configurations are provided in the following sections.

```C#
   public Report CreateReport( 
   string name,
   ReportDataSource reportDataSource,
   CIMPage page,
   IEnumerable<ReportFieldStatistic> statistics,
   ReportTemplate template,
   string styling
)
```

Refer to the [Sorting and Grouping data](#sorting-and-grouping-data) section on how to sort and group report fields. You can also generate [summary statistics](#summary-statistics) for a report as well.

### Report Datasource

A Report is generated as a well-formatted, multipage representation of your data.  The [ReportDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26274.html) class represents the data source for a report. Use the [Report.DataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26272.html) property to access its ReportDataSource.

```C#
var reportProjItem = Project.Current.GetItems<ReportProjectItem>().First(item => item.Name.Equals("USAReports"));
Report report = reportProjItem.GetReport();
ReportDataSource dataSource = report.DataSource;
```

To create a ReportDatasource, use one of two available constructors. The first constructor requires: a MapMember, an optional string definition query for features selection in the MapMember (pass an empty string if there is no definition query), and a collection of [CIMReportFields](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16932.html) to include in the Report. The map member should point to either a standalone table or a feature layer.

```C#
//Get the MapMember whose datasource you want to use for the report
var featureLayerToUse = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>()
                                                       .FirstOrDefault(f => f.Name == "NewCities");
if (featureLayerToUse == null) return;
var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME"},
  new CIMReportField{Name = "ELEVATION"}
};
//Create the ReportDatasource using the MapMember, list of fields...
var reportDataSource = new ReportDataSource(featureLayerToUse, "", listOfFields);
```

The second constructor is similar, but takes a [CIMDataConnection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic943.html) instead of a standalone table or feature layer map member. In this example, a CIMDataConnection is defined for a feature class "NewCities" within a local file geodatabase "TestingReports.gdb".

```C#
 //Get the file geodatabase
 Geodatabase geodatabase =  new Geodatabase(
                                 new FileGeodatabaseConnectionPath(new Uri(@"C:\Path\TestingReports.gdb")));

 //Build the CIMDataConnection
 CIMStandardDataConnection cimDataConnection = new CIMStandardDataConnection
 {
   WorkspaceConnectionString = geodatabase.GetConnectionString(),
   WorkspaceFactory = WorkspaceFactory.FileGDB,
   Dataset = "NewCities",
   DatasetType = esriDatasetType.esriDTFeatureClass
 };

 //Define fields to use for the ReportDataSource
 var listOfFields = new List<CIMReportField> {
	new CIMReportField{Name = "STATE_NAME"},
	new CIMReportField{Name = "CITY_NAME"},
	new CIMReportField{Name = "ELEVATION"}
  };

 //Create the ReportDataSource using the CIMDataConnection
 var reportDataSource = new ReportDataSource(cimDataConnection, "", false, listOfFields);
```

Once the ReportDataSource is constructed, call ReportFactory.Instance.CreateReport to generate the new Report:

```C#
//Create the ReportDataSource using the CIMDataConnection or MapMember
ReportDataSource reportDataSource = new ReportDataSource(cimDataConnection, "", false, listOfFields);
//Create a report
ReportFactory.Instance.CreateReport(reportName, reportDataSource);
```

Use the [Report.SetDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26265.html) to apply changes to the underlying report data source:

```C#
//On the QueuedTask
//Get the MapMember whose datasource you want to use for the report
var featureLayerToUse = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().
						   FirstOrDefault(f => f.Name == "NewCities");
if (featureLayerToUse == null) return;

//Get the report whose datasource will be changed
var reportProjItem = Project.Current.GetItems<ReportProjectItem>().
						First(item => item.Name.Equals("USAReports"));
var report = reportProjItem.GetReport();

var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME"},
  new CIMReportField{Name = "ELEVATION"}
};
//Create the ReportDatasource using the MapMember, list of fields...
ReportDataSource rdsrc = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
//Update the report's datasource
report.SetDataSource(rdsrc);

```

#### Sorting and Grouping data

Sorting organizes report records in alphabetical or numerical order based on the values in one or more fields. Grouping gathers together report records using a common value. Sorting and Grouping information is configured on each individual [CIMReportField](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16932.html) added to the CIMReportField collection. Use the [CIMReportField.SortInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17046.html) and [CIMReportField .SortOrder](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17047.html) properties

The collection is either passed to a ReportDataSource when it is being created or applied to an existing report via [Report.SetDataSourceFields](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26266.html):

```C#
//Must be on the QueuedTask
//Collection of fields where the CITY_NAME field is sorted in Ascending order
 var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME"},
  new CIMReportField{Name = "CITY_NAME", SortOrder = 1, SortInfo = FieldSortInfo.Asc},
  new CIMReportField{Name = "ELEVATION"}
};

//To sort, either
//Create a ReportDatasource and create a report
var reportDatasource = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
ReportFactory.Instance.CreateReport("report name", reportDatasource);

//Or, apply the sorting to an existing report via SetDataSourceFields
var existingReport = ...;
existingReport.SetDataSourceFields(listOfFields);
```

Grouping is defined similarly. Report data can be grouped on a common (repeating) value within the given field and is specified via the [CIMReportField.Group](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16932.html) property. For example, this snippet is grouping a list of cities together based on which State they are in. As before, provide the list of CIMReportFields either as the parameter to a ReportDataSource when creating it or to an existing report via its SetDataSourceFields method:

```C#
 var listOfFields = new List<CIMReportField>
{
  new CIMReportField{Name = "STATE_NAME", Group = true}, //group on common state names
  new CIMReportField{Name = "CITY_NAME", SortOrder = 1, SortInfo = FieldSortInfo.Asc},
  new CIMReportField{Name = "ELEVATION"}
};
//To group, either
//Create a ReportDatasource and create a report
var reportDatasource = new ReportDataSource(featureLayerToUse, "", false, listOfFields);
ReportFactory.Instance.CreateReport("report name", reportDatasource);

//Or, apply the sorting to an existing report via SetDataSourceFields
var existingReport = ...;
existingReport.SetDataSourceFields(listOfFields);
```

Note: when a field is grouped, it is automatically sorted.

Fields on an existing report can also be grouped via the [Report.AddGroup](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26261.html) method. Grouping can be removed via [Report.RemoveGroups](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26264.html) passing in a list of one or more field names for which grouping will be removed. An overload of RemoveGroups allows you to specify a/the ReportSection(s) containing the group(s):

```C# 
 //On the QueuedTask
 //Add a Group.
 existingReport.AddGroup("STATE_NAME", true, true, "");
 //Remove a group
 existingReport.RemoveGroups(new List<string> { "STATE_NAME" });
```   

### Design the report

Predefined field placement and text color can be used to define the initial layout of the report upon creation without the need to alter each element individually. ReportTemplates, Report styling, page size, page orientation, and margin space options are available during report creation to expedite the report creation process. Summary statistics can also be defined.

#### ReportTemplate

Use the [ReportTemplateManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26327.html) class to dictate the location of elements within a report. ReportTemplateManager is a static class that allows you to access five pre-determined [ReportTemplates](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26318.html) available for use with Pro. Use the [GetTemplates](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26332.html) method, or its asynchronous equivalent [GetTemplatesAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26333.html), to access them. Any one of these ReportTemplate choices can be passed as a parameter to ReportFactory.Instance.CreateReport.


The five templates available with Pro are:  
 1. **Attribute List**: Generates a list of rows, with columns for the chosen attributes. This is the default if **no** grouping is defined.  
 1. **Attribute List with Grouping**: Generates a list of rows, with columns for the chosen attributes, grouped by a unique field. This is the default if grouping **is** defined.  
 1. **Basic Summary**: Generates a list of the specified summary statistics. No individual rows are listed.  
 1. **Basic Summary with Grouping**: Generates a list of the specified summary statistics, grouped by a unique field. No individual rows are listed.  
 1. **Page Per Feature**: Generates a separate page for each feature, listing the chosen attributes.  

```c#
//Create report using the "Attribute List" ReportTemplate option.
var reportTemplate = ReportTemplateManager.GetTemplates().FirstOrDefault(rt => rt.Name == "Attribute List");
ReportFactory.Instance.CreateReport(
               ReportName, reportDataSource, reportCIMPage, reportFieldStats, reportTemplate, "Warm Tones");

```

#### Report Styling

With the Reports SDK, it is possible to designate the appearance properties of elements with one of four style options. Any one of these style options can be passed as a "string" to ReportFactory.Instance.CreateReport. The [ReportStylingManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26312.html) static class provides a [GetStylings](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26316.html) and a [GetStylingsAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26317.html) method to access Pro's pre-determined styles. These are the four literal strings to use for the pre-determined styles:  

 1. No Styling  
 1. Black and White  
 1. Cool Tones  
 1. Warm Tones  

```c#
//Creates a report with the "Warm Tones" styling option.
ReportFactory.Instance.CreateReport(
            ReportName, reportDataSource, reportCIMPage, reportFieldStats, reportTemplate, "Warm Tones");
```

#### Report Page
You can modify the report page's height, width, units, or margins using the [CIMPage](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic3893.html) class. Pass in the configured [CIMPage](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic3893.html) object as a parameter to [ReportFactory.Instance.CreateReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26307.html):

```C#
//Create report using a custom CIMPage configuration.
var reportCIMPage = new CIMPage
{
  Units = LinearUnit.Inches,
  Height = 11,
  Width = 8.5,
  Margin = new CIMMargin { Bottom = 1, Top = 1, Left = .5, Right = .5},         
};
ReportFactory.Instance.CreateReport(ReportName, reportDataSource, reportCIMPage, reportFieldStats, 
                                                                    reportTemplate, "Black and White");
```

#### Summary Statistics

Summary Statistics that you can include in the report are:

 * **Count**: The count of all field values.
 * **Minimum**: The maximum field value.
 * **Maximum**: The minimum field value.
 * **Range**: The difference between the maximum and minimum field values.
 * **Sum**:  The sum of all field values.
 * **Mean**: The average of all field values.
 * **Median**: The middle value of all field values.
 * **Mode**: The most common value of all field values.
 * **StandardDeviation**:  The standard deviation of the field values.

[ReportFactory.Instance.CreateReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26307.html) method provides an overload for including summary statistics in your report. By default, summary statistics will be added to a ReportFooter or ReportGroupFooter section (depending on whether the summary statistics are being computed on a field that is grouped or not). 

```C#
public Report CreateReport( 
   string name,
   ReportDataSource reportDataSource,
   CIMPage page,
   IEnumerable<ReportFieldStatistic> statistics,
   ReportTemplate template,
   string styling
)
```

The IEnumerable&lt;[ReportFieldStatistic](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26254.html)&gt; parameter controls the statistic to generate for a given field. For each field that you need to generate a summary statistic for, a corresponding ReportFieldStatistic item must be provided in the ReportFieldStatistic collection parameter. Use [ReportFieldStatistic.Field](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26259.html) to define the field name and [ReportFieldStatistic.Statistic](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26260.html) to define the type of summary statistic to display. Statistic an enum is of type [FieldStatisticsFlag](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16831.html). 

In the code snippet below, a summary statistic is being generated for the POP2000 field in a report on USA state information.

```C#
//Report field statistics
List<ReportFieldStatistic> reportFieldStats = new List<ReportFieldStatistic>{
	//Generate the total (sum) population statistics for the state in 2000
	new ReportFieldStatistic{ Field = "POP2000", Statistic = FieldStatisticsFlag.Sum }
};
//Set ReportDatasource object, style etc....
//Create report using the collection of ReportFieldStatistic
ReportFactory.Instance.CreateReport(ReportName, reportDataSource, null, reportFieldStats,
							reportTemplate, SelectedReportStyle);
```

To add summary statistics for a field to an _existing_ report, use [ReportElementFactory.Instance.CreateFieldStatisticTextElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30837.html). The parameters required for this method are:

 * A ReportFooter section of the report (see next section on report sections)
 * An envelope geometry that specifies the location at which to place statistic element on the report view
 * A ReportFieldStatistic object that defines the field and statistics info needed
 * A text symbol to be used to display the information on the report.

```C#
 var newReportFieldStatistics = new ReportFieldStatistic
{
  Field = "POP1990",
  Statistic = FieldStatisticsFlag.Maximum
};
//Get the ReportFooter
var mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();
var reportFooter = mainReportSection1?.Elements.OfType<ReportFooter>().FirstOrDefault();
//Create field statistics
var ge = ReportElementFactory.Instance.CreateFieldStatisticTextElement(reportFooter, 
					newFieldEnvelope, newReportFieldStatistics, textSymbol);
```
##  Create a report from a custom report template
A custom report template is a file with an extension of ".rptt" that defines the elements of a report. This file can be used to create a new report based on the pre-defined elements in it. A custom report template can be visualized in ArcGIS Pro as a report document view displaying any elements you added, and a reference to any fields, dynamic elements, or supplemental pages. Seen below is a screenshot of a custom report template that has been created using ArcGIS Pro. This custom report template contains a single datasource, and it has two text fields and one numeric field. 

![ReportTemplateWithTokens](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Reports/ReportTemplateWithTokensFull.png "Custom Report Templates")

Starting with ArcGIS Pro 3.6, you can programmatically create a report from a custom report template using the public API. To create a report from a custom template programmatically, use the [CreateReport method overload](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33227.html) that accepts a report name (string) and the [ReportCustomTemplateDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33218.html). 

```cs
//Note: Call within QueuedTask.Run
Report report = ReportFactory.Instance.CreateReport("SimpleReport", reportCustomTemplateDef);
```

The `CreateReport` method overload returns a `Report` object. The report is created with the elements defined in the custom template and added as a [ReportProjectItem]() to the project. The report is not automatically opened in a new report view. Call `FrameworkApplication.Panes.CreateReportPaneAsync(report)` to activate a new report view, as needed. Note: [FrameworkApplication.Panes.CreateReportPaneAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30718.html) must be called on the UI thread.

```cs
//On the UI thread
await FrameworkApplication.Panes.CreateReportPaneAsync(report);
```
The [ReportCustomTemplateDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33218.html) parameter represents information about the data structure required by the template and the report elements for the data. These template items can be configured before creating a report. This is described in further detail in the [ReportCustomTemplateDefinition](#reportcustomtemplatedefinition) section below.

### ReportCustomTemplateDefinition

The [ReportCustomTemplateDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33218.html) represents information about the report elements such as the number of datasources and the fields, charts, maps, relates, etc. in each datasource that are used to create the report. `ReportCustomTemplateDefinition` exposes properties and methods that allow the modification of all these items. A configured `ReportCustomTemplateDefinition` is then passed to the `CreateReport` method to create a new report.  

The `ReportCustomTemplateDefinition` instance is obtained from the report template file (.rptt) using the static [GetCustomTemplateDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33228.html) method available in the `ReportTemplateManager` static class. Pass in the full path to the .rptt file as the parameter to the `GetCustomTemplateDefinition` method. 

```cs

var templPath = System.IO.Path.Combine($@"{Project.Current.HomeFolderPath}\TemplateSimpleReportWithTokens.rptt");
ReportCustomTemplateDefinition reportTemplateDefn = ReportTemplateManager.GetCustomTemplateDefinition(templPath);
//Configure the datasources, fields, etc. in the reportCustomTemplateDefn

```
A custom report template does not contain an explicit reference to specific data, but it can define how the data in a resultant report will be organized. Similarly, the `ReportCustomTemplateDefinition` instance acquired from an .rptt file does not specify the actual dataset used in the report.  But it allows you to access and set each of the datasources that is required to create a report. 

Here are a few examples of some custom report templates and how you can set their datasources in order to create reports from them:
- A custom report template that displays a few fields from a single dataset. 
    * Any dataset can be used by this custom report template, as long as the dataset has some fields that can be displayed in the report.
- A custom report that groups data by a field in the dataset and displays information from other fields in the dataset. 
    * Any dataset that has data that can be grouped by a field can be used by this custom report template. For example, US Cities dataset that gives information about each city in the US can be used with this custom report template. The dataset must specify a state field for each cities. This state field can be used as the "Group by" field. The report can display fields such as city name, population, elevation, etc, grouped by the state they are in.
- A custom report template that displays fields from a dataset and a related dataset. In this example, the custom report template requires two datasources: one for the dataset and another for the related dataset. 
    * A dataset of US Counties and a related dataset of US Cities can be used with this custom report template. The report can group data by county name, and include city information from the related city dataset.

Let us now see how to set and configure the datasources and the other elements in a `ReportCustomTemplateDefinition`.

#### Configuring the datasource

The datasources required by a custom report template can be obtained from the `ReportCustomTemplateDefinition` instance using its [ReportTemplateDataSourceItems](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33224.html) property. This returns a collection of [ReportCustomTemplateDataSourceInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33200.html) objects, each of which represents a data source in the report template. You can then use the [SetReportDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33202.html) method available on the `ReportCustomTemplateDataSourceInfo` to set the data source. The `SetReportDataSource` method has two overloads, it can accept a `MapMember` or a `CIMDataConnection` as the parameter.

In this simple example below, the custom report template requires a single data source. The data source is set to a feature layer named "Cities" in the active map using the `SetReportDataSource` method. Note: No customizations of the fields in the report are made in this example below. The default field configurations in the template definition will be used to create a report in this example.

```cs
  //Get the ReportCustomTemplateDefinition from the template file
  var reportTemplateDefn = ReportTemplateManager.GetCustomTemplateDefinition(templatePath);
    
  //get ReportCustomTemplateDataSourceInfo of first data source and set its data source
  ReportCustomTemplateDataSourceInfo reportDataSrc = reportTemplateDefn.ReportTemplateDataSourceItems.ElementAt(0);
    
  // Get the MapMember whose datasource you want to use for the report
  // Access a map project item and get the cities layer from it.
  var cityLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>()
      .FirstOrDefault(f => f.Name == "Cities");

  //Set the data source for the first ReportCustomTemplateDataSourceInfo to the city layer
  reportDataSrc.SetReportDataSource(cityLayer);

  //Create the report using the ReportCustomTemplateDefinition
  Report report = ReportFactory.Instance.CreateReport("SimpleReport", reportTemplateDefn);
```

In this next example below, the `ReportCustomTemplateDefinition` has multiple datasources. The `ReportCustomTemplateDataSourceInfo` for each of the datasources can be accessed from the `ReportCustomTemplateDefinition` instance just as seen in the above example with a single datasource.  In the code example below, the states dataset has a relate to the cities layer and to the counties layer. The custom report template encapsulates this relationship by grouping the data for every state and listing the county and city information for each state. The `ReportCustomTemplateDataSourceInfo` for each of the datasources can be configured to set the data source and the relate names.

```cs
         ReportCustomTemplateDataSourceInfo parentDataSourceInfo = 
                  reportCustomTemplateDefn.ReportTemplateDataSourceItems.ElementAt(0);
         
          parentDataSourceInfo.SetReportDataSource(stateParentLayer);
          //Set the definition query for the parent data source
          parentDataSourceInfo.DefinitionQuery = "STATE_NAME = 'Massachusetts'";

          // get the second data source (related report) and set data source and other values
          var relateCitiesInfo = templateDef.ReportTemplateDataSourceItems.ElementAt(1);
          if (relateCitiesInfo.IsRelateDataSource)
          {
            relateCitiesInfo.SetReportDataSource(cityRelateLayer);
            relateCitiesInfo.RelateName = "States2Cities";
          }
          // get template info of 3rd data source (related report) and set data source and other values
          var relateCountiesInfo = templateDef.ReportTemplateDataSourceItems.ElementAt(2);    
          if (relateCountiesInfo.IsRelateDataSource)
          {
            // This is a relate datasource, set the relate name
            relateCountiesInfo.SetReportDataSource(countyRelateLayer);
            relateCountiesInfo.RelateName = "States2Counties";
          }

          //Create the report using the ReportCustomTemplateDefinition
          ..
```

**Note:** You can check if a given datasource is a relate datasource using the `IsRelateDataSource` property on the `ReportCustomTemplateDataSourceInfo` class. If the datasource is a relate datasource, you can set the relate name using the `RelateName` property.

#### Configuring other report elements
The various report elements such as fields, headers, statistics, charts, maps, etc. can be accessed and configured for each of the datasources in the custom report template. In order to access and configure these elements several public properties are exposed on the `ReportCustomTemplateDataSourceInfo` class.

**1. Fields, field headers and statistics**<br/>
A custom report template defines the fields in the dataset and field name labels that will be displayed in the report. Fields and field labels can be added as a  "Single Field" or as "Multiple fields" to your report. There are 3 ways to add "Single Fields" as seen in the image below.  The 3 ways are: "Use element draw order for field index", "Specify field index" or "Name". Fields and field name labels defined in the custom report template can be modified programmatically only if they are created using "Specify Field Index" method. 

![InsertFields](https://Esri.github.io/arcgis-pro-sdk/images///ProConcepts-Reports/InsertFields.png "Adding Fields")

When the "Specify Field Index" option is used to add a field and field name labels, you can specify the field and field name labels using the database index. The index is zero based.  The following table describes the filter options:

| Filter type | Description |
|-------------|-------------|
| Any         | All fields are included in the field. This is the default. Using this filter type and a field index value of 5 means use the sixth field in the table. |
| Text        | Only text fields are indexed. Using this filter type and a field index value of 3 means use the fourth text field. |
| Numeric     | Only numeric fields are indexed. Using this filter type and a field index value of 4 means use the fifth numeric field. |
| Date        | Only date fields are indexed. Using this filter type and a field index value of 2 means use the third date field. |

ArcGIS Pro creates dynamic text elements for these field and field name labels with tokens as place holders to reference the databases fields requested. The token is a string that defines the field and field name labels in the custom report template. For example, if a field and its title in the custom report template is set to use the "first text field" the token for the field and field title will be `[text-field-value-0]` and `[text-field-name-0]` respectively. Similarly, the first numeric field and field title will be `[numeric-field-value-0]` and `[numeric-field-name-0]` respectively. 

Here is an image of a custom report template that defines two fields and their respective field titles. This template has been created to use the first text field and its title and the first numeric field and its title to generate a report. Notice the tokens used to define the fields and field titles in the custom report template image. These tokens are defined using the "Specify Field Index" option as described above.

![ReportTemplateWithTokens](https://Esri.github.io/arcgis-pro-sdk/images///ProConcepts-Reports/ReportTemplateWithTokens.png "Custom Report Templates")

Refer to these tables below for the token naming conventions for fields and field headers:

| Field tokens               | Description                       |
|---------------------------|-----------------------------------|
| [field-value]             | Generic field value token          |
| [field-value-n]           | Field value token with index n     |
| [numeric-field-value-n]   | Numeric field value token with n   |
| [text-field-value-n]      | Text field value token with n      |
| [date-field-value-n]      | Date field value token with n      |

| Field name tokens               | Description                       |
|---------------------------|-----------------------------------|
| [field-name-n]            | Generic field name label token     |
| [numeric-field-name-n]    | Numeric field name label token     |
| [text-field-name-n]       | Text field name label token        |
| [date-field-name-n]       | Date field name label token        |

Tokens are also used to set the data fields used for statistics in the report. For example, your custom report template is created to find the first numeric field in your dataset to calculate the statistics.

| Statistic field tokens                   | Description                       |
|------------------------------|-----------------------------------|
| [stat-field-value-n]         | Generic statistic field value token with index n |
| [numeric-stat-field-value-n] | Numeric statistic field value token with index n |
| [text-stat-field-value-n]    | Text statistic field value token with index n    |
| [date-stat-field-value-n]    | Date statistic field value token with index n    |

Tokens are also used to set the "Group by" fields. 

| Group field tokens                | Description                                 |
|------------------------------|---------------------------------------------|
| [group-field-value]          | Generic group field value token              |
| [group-field-value-n]        | Group field value token with index n         |
| [numeric-group-field-value-n]| Numeric group field value token with index n |
| [text-group-field-value-n]   | Text group field value token with index n    |
| [date-group-field-value-n]   | Date group field value token with index n    |



*** where 'n' is field index starting from 0. 

**Note:** The tokens are case-sensitive. The tokens must match the token names defined in the custom report template. If you try to set a token that does not exist in the template, an exception will be thrown.

When you create a report from a custom report template, you can change these tokens to use different fields in your dataset.  This is useful when you want to use a custom template that was created with certain fields but you want to use different fields in your dataset when creating a report from it. For example, a custom report template has defined two fields - the first text field and the first numeric field in the dataset - to be used to create a report. But you actually want to use "State Name" and "Population" fields in your map member dataset and these are not the first text field and the first numeric field in the dataset. Using the Pro SDK you have the ability to modify and configure these fields and field name labels defined in the custom template. 

The `ReportCustomTemplateDataSourceInfo` instance (which represents the datasource in the custom report definition) exposes a public property called [TokenInfoValues](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33216.html) which is of type [TemplateTokenFieldInfoValues](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33238.html). This property stores the collection of the tokens that are used to define the fields and field title name that are created using the "Specify Field Index" option.  You can access the `TokenInfoValues` property and modify the tokens to use different fields in your dataset. Here is a code snippet that shows how to access the field tokens and configure them to use different fields in the dataset.

```cs
TemplateTokenFieldInfoValues templateTokenFieldInfoValues = parentDataSourceInfo.TokenInfoValues;
templateTokenFieldInfoValues["[text-field-value-0]"] = "CITY_NAME";
templateTokenFieldInfoValues["[text-field-name-0]"] = "City";
templateTokenFieldInfoValues["[numeric-field-value-0]"] = "POP1990";
templateTokenFieldInfoValues["[numeric-field-name-0]"] = "Population";
```

Here is a code snippet that allows you to override statistics tokens defined in the report template. The snippets uses the "POP2000" field to calculate statistics for the report. The token for the statistics field is defined as `[numeric-stat-field-value-0]` in the custom report template. 

```cs
parentDataSourceInfo.TokenInfoValues["[numeric-stat-field-value-0]"] = "POP2000";
```

Here is a code snippet that sets the "Group by" field to use the "STATE_NAME" field in the dataset. The group by field is defined using the `group-field-value-0` token in the custom report template.
```cs
parentDataSourceInfo.TokenInfoValues["[text-group-field-value-0]"] = "STATE_NAME";
```

**2. Maps and Charts** <br/>
If a custom report template contains maps, you can access and configure them using the `MapValuesDictionary` available from the `ReportCustomTemplateDataSourceInfo` class. The `MapValuesDictionary` is a dictionary that contains the map element names (which are defined in the custom report template) and their corresponding map CIM path. You can set the map CIM path to a any map in the project. The CIM path is a string that represents the path to the map in the project. 

```cs
          var firstKey = parentDataSourceInfo.MapValuesDictionary.Keys.FirstOrDefault();
          parentDataSourceInfo.MapValuesDictionary[firstKey] = "CIMPATH=Map/Map2.json";
```

Similarly, if the custom report template contains charts, you can access and configure them using the `ChartValuesDictionary` available from the `ReportCustomTemplateDataSourceInfo` class. The `ChartValuesDictionary` is a dictionary that contains the chart element names (which are defined in the custom report template) and their assigned chart name in the layer. 
```cs
          var firstKey = parentDataSourceInfo.ChartValuesDictionary.Keys.FirstOrDefault();
          parentDataSourceInfo.ChartValuesDictionary[firstKey] = "CIMPATH=Chart/Chart2.json";
```

In summary, the `ReportCustomTemplateDefinition` class provides a way to programmatically set the datasources for a custom report template and also modify the tokens that define the fields and other elements. This allows you to create reports that are tailored to your specific needs and requirements. This modified `ReportCustomTemplateDefinition` can then be passed to the `CreateReport` method to create a new report with the desired fields, maps, charts, and other elements.  Before creating the report, use the [CanCreateReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33221.html) to check if the `ReportCustomTemplateDefinition` is valid and can be used to create a report. 

```cs
if (reportCustomTemplateDef.CanCreateReport()){
            // create the report
            report = ReportFactory.Instance.CreateReport("USA States", reportCustomTemplateDef);
       }
```

Here is a complete code example that shows how to create a report from a custom report template. The datasource is set to a feature layer named "Cities" in the active map. The fields and field titles are configured to use the "City Name" and "Population" fields in the dataset. The report is then created using the `CreateReport` method. The report is also opened in a new report view using the `FrameworkApplication.Panes.CreateReportPaneAsync` method.

```cs
        await QueuedTask.Run(() =>
        {
          // get the first map in the project
          MapProjectItem item = Project.Current.GetItems<MapProjectItem>().FirstOrDefault(n => n.Name == "Cities");
          if (item == null)
            return;

          Map map = item.GetMap();
          if (map == null)
            return;

          Layer cityLayer = map.FindLayers("U.S. Cities")[0];
          if (cityLayer == null)
            return;

          // load template information
          var templatePath = System.IO.Path.Combine($@"{Project.Current.HomeFolderPath}\TemplateSimpleReportWithTokens.rptt");
          ReportCustomTemplateDefinition templateDef = ReportTemplateManager.GetCustomTemplateDefinition(templatePath);
          if (templateDef == null || templateDef.ReportTemplateDataSourceItems?.Count() < 1)
            return;

          // get template info of first data source (parent) and set its data source
          ReportCustomTemplateDataSourceInfo parentDataSourceInfo = templateDef.ReportTemplateDataSourceItems.ElementAt(0);         

          parentDataSourceInfo.SetReportDataSource(cityLayer);

          TemplateTokenFieldInfoValues templateTokenFieldInfoValues = parentDataSourceInfo.TokenInfoValues;

          parentDataSourceInfo.DefinitionQuery = "STATE_NAME = 'Massachusetts'";
          templateTokenFieldInfoValues["[text-field-value-0]"] = "CITY_NAME";
          templateTokenFieldInfoValues["[text-field-name-0]"] = "City";
          templateTokenFieldInfoValues["[numeric-field-value-0]"] = "POP1990";
          templateTokenFieldInfoValues["[numeric-field-name-0]"] = "Population";

          if (templateDef.CanCreateReport())
          {
            // create the report
            report = ReportFactory.Instance.CreateReport("RelateSiblingsFromCode", templateDef);
          }

         
        });
        //UI thread
        if (report != null)
        {
          //open report
          await FrameworkApplication.Panes.CreateReportPaneAsync(report);
        }
```
## Report Sections

Reports are divided into sections and subsections. When created, a report has a single report section containing subsections. Each subsection identifies a particular area of the report section and helps provide structure. Common report subsections include Report Header, Report Footer, Page Header, and Page Footer. 

All reports contain a main [ReportSection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30896.html) which can be accessed via the [Report.Elements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30821.html) property. Retrieve the first element of type "ReportSection":


```C#
 //Either
 ReportSection mainReportSection = report.Elements.FirstOrDefault() as ReportSection;
 //or
 ReportSection mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();

```

The ReportSection contains a collection of child sections including:

 * A [ReportHeader](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30861.html)
 * A [ReportPageHeader](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30877.html)
 * A [ReportDetails](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30822.html)
 * A [ReportPageFooter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30872.html)
 * a [ReportFooter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30844.html). 

These five sections are available in the ReportSection by default. The ReportDetails section is where the attribute contents will be displayed.

![UnGroupedReport](https://Esri.github.io/arcgis-pro-sdk/images///ProConcepts-Reports/UnGroupedReport.png "Un-grouped report")

If the report is _grouped_ on an attribute, the following two sections also exist in the report:  

 * [ReportGroupHeader](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30855.html) 
 * [ReportGroupFooter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30849.html)
	
![GroupedReport](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Reports/GroupedReport.png "Grouped report")	

Summary statistics for a report are added to either the ReportFooter or the ReportGroupFooter sections. See [Sorting and Grouping data](#sorting-and-grouping-data) for how to group fields in a report and [Summary Statistics](#summary-statistics) for how to apply summary statistics.


```C#
 //Get the "ReportSection"
 //ReportSection contains the ReportHeader, ReportPageHeader, ReportDetails,
 //ReportPageFooter, ReportFooter sections.
 var mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();

 //Get the ReportHeader
 var reportHeader = mainReportSection?.Elements.OfType<ReportHeader>().FirstOrDefault();

 //Get the ReportHeader
 var reportPageHeader = mainReportSection?.Elements.OfType<ReportPageHeader>().FirstOrDefault();

 //Get the "ReportDetails" within the ReportSection. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();

 //Get the ReportPageFooter
 var reportPageFooter = mainReportSection?.Elements.OfType<ReportPageFooter>().FirstOrDefault();

 //Get the ReportFooter
 var reportFooter = mainReportSection?.Elements.OfType<ReportFooter>().FirstOrDefault();
``` 

### Create elements in a report section

After obtaining a reference to a report, it can be modified by adding new content elements such as fields and statistics. It is important to understand the structure of a report and the report sections so that content elements can be added to the appropriate section(s). Report elements can be **static** (such as title or column header text) or **dynamic** (such as field values and statistics, chart frames, dynamic pictures, or attachments). Dynamic elements update with each report record or groups of records. 

Elements are created via the [ReportElementFactory](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30827.html) (a singleton). The _elementContainer_ parameter on the various ReportElementFactory methods identifies the section within which a particular element will be created. In all cases, when constructing an element, an Envelope that specifies the location of the element on the report must be provided. The ReportElementFactory.Instance provides the following methods for element creation:

 * [CreateAttachmentFrame](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30832.html): Creates an attachment frame element on a report from an envelope geometry.  If the report data source contains attachments, add an [AttachmentFrame](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27690.html) to the ReportDetails section. Attachments are stored at the database level.
 * [CreateChartFrame](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30833.html): Creates a chartFrame element on a report from an envelope geometry. If the report data source is a map member and a chart frame already exists for the layer, insert a [ChartFrame](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18556.html) into the Group Header, Group Footer, Report Header, or Report Footer.
 * [CreateDynamicPictureGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30834.html): Creates a dynamic picture element on a report from an envelope geometry. 
 * [CreateFieldStatisticTextElement ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30837.html): Creates a field statistic dynamic text element on a report from an envelope geometry. Field statistics are added to summarize report records (Sum, Mean, Maximum, Count, etc) in the Group or Report Footer section. 
 * [CreateFieldValueTextElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30838.html): Creates a field value dynamic text element on a report from an envelope geometry. Field values are added to the Group Header, Group Footer, or Details section.
 * [CreateRectangleParagraphGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30839.html): Creates a graphic rectangle text element on a layout from an envelope geometry. This method allows you to create static text elements to any section of a report. The value does not change as the report records change. In this example, a field will be added to the ReportDetails section:


```C#
 //Must be on QueuedTask

 //Creates a new field value text element within the ReportDetails section of a report.
 //Field to add
 var newReportField = new CIMReportField
	{
	  Name = "POP1990",
	};
 //Create a field element in the ReportDetails section
 //Get the "ReportSection"					
 var mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();
 if (mainReportSection == null) return;

 //Get the "ReportDetails" within the ReportSection. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();
 if (reportDetailsSection == null) return;

 Envelope newFieldEnvelope = EnvelopeBuilder.CreateEnvelope(newMinPoint, newMaxPoint);

 //Create field
 var fieldGraphic = ReportElementFactory.Instance.CreateFieldValueTextElement(
                                      reportDetailsSection, newFieldEnvelope, newReportField);
```

### Report element selection and navigation

The Report and ReportView class has several methods for managing report element selection:  

 * [ClearElementSelection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72478.html)
 * [GetSelectedElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72484.html)
 * [SelectAllElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72485.html)
 * [SelectElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72488.html)
 * [GetElementsAsFlattenedList](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72483.html)
 * [FindElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72481.html) 
 * [FindElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72482.html)
 * [DeleteElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72479.html) 
 * [DeleteElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72480.html)


Alternatively, you can access report elements through the ReportSection that they are contained in. You can access the ReportSection that contains the element and use the available methods to manipulate its element selection.

When either getting or setting the selection, a collection of one or more elements is used. 

```C#
 if (ReportView.Active == null)
    return;
 var report = ReportView.Active.Report;

 //Get all elements in the active report.
 var elements = report.GetElementsAsFlattenedList();
 //Select these elements
 report.SelectElements(elements);

 //Clear the selection
 report.ClearElementSelection();

 //Find specific elements in the report based on their Name.
 var reportElementsToFind = new List<string> { "ReportText1", "ReportText2" };
 var textReportElements = report.FindElements(reportElementsToFind);
      
 //Delete elements
 await QueuedTask.Run(() => report.DeleteElements(textReportElements));

 // Find a field graphic in the ReportDetails section and zoom to it.
 //Get the "ReportSection"					
 var mainReportSection = report.Elements.OfType<ReportSection>().FirstOrDefault();
 if (mainReportSection == null) return;

 //Get the "ReportDetails" within the ReportSection. ReportDetails is where "fields" are.
 var reportDetailsSection = mainReportSection?.Elements.OfType<ReportDetails>().FirstOrDefault();
 if (reportDetailsSection == null) return;
   
 var elementsInReportDetails = reportDetailsSection.GetElementsAsFlattenedList();
 reportDetailsSection.SelectElements(elementsInReportDetails);

 //Zoom to selection
 await QueuedTask.Run(() => reportView.ZoomToSelectedElements());
```

## Subreport
As previously mentioned, reports are divided into sections and subsections. You can add multiple report sections to a report; when this is done, each report section is called a `subreport`. 

To add a subreport to an existing report use the [AddSubReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73760.html) method on the [Report](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18662.html) class.  This method requires the following parameters:
* The new report that is to be added. This should be an existing report in the project. This is the "subreport".
* Position to add the subreport. If -1, the subreport is added to the end of the report. If 0, the subreport is added to the beginning of the report.
* A boolean value to adjust the size of the subreport to match main report.

```cs
//Note: Call within QueuedTask.Run()
var mainReport = Project.Current.GetItems<ReportProjectItem>().FirstOrDefault(r => r.Name == "USAReports")?.GetReport();

if (mainReport == null) return;
//Add sub report
var vermontReportItem = Project.Current.GetItems<ReportProjectItem>().FirstOrDefault(r => r.Name == "Vermont");
if (vermontReportItem == null) return;
Report vermontReport = vermontReportItem.GetReport();
mainReport.AddSubReport(vermontReportItem, -1, true); //  If -1, the subreport is added to the end of the report.
```

### Subreport datasource
When a report has multiple subreports, use the [DataSources](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73766.html) property on the [Report](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18662.html) class to retrieve the datasources for each subreport.  This property is a `IReadOnlyDictionary<string,ReportDataSource>`.  The Key is the string name of the report and the value points to the [ReportDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26274.html) for that report.

You can modify the datasources of specific subreports by using the [SetDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73763.html) property.  In order to modify the datasource on a subreport, the new datasource should have the same schema as the existing datasource.

In the code snippet below, the DataSources property is used to retrieve the ReportDataSources for all the subreports. The specific subreport `MyReport` is then retrieved from the dictionary using the name of the report as the key (`MyReport`). We then set the datasource for the `Report-Vermont` using the [SetDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73763.html) method.

```cs
var dataSources = mainReport.DataSources;
var mainReportDatasource = dataSources["MyReport"]; //retrieve a specific datasource
//Set datasource
 mainReport.SetDataSource(newDataSource, "Report-Vermont"); //Schema has to match
```

## Report View class
[Report views](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30913.html) are the primary interface used to display, navigate, select, and edit report elements in the report. The report being visualized in the view is accessed via the view's [Report](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30928.html) property (e.g. `ReportView.Active.Report`). Note that:
  
 * Multiple report views can reference the same report.
 * A report view may be open but may not be _active_.
 * The active view is not necessarily a report view.  

### Activate a Report View
Assuming a report view is open, but not active, iterate through the pane collection on the [FrameWorkApplication](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10134.html) class, isolate the report pane of interest, and then active it. To open a **new view** (either for an existing report or a newly created report) call [FrameWorkApplication.Panes.CreateReportPaneAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30718.html) method. Pane activation must be called on the UI thread:

```C#
 //Assume we want to open a view for a particular report or activate a view if one
 //is already open
 ReportProjectItem reportItem = Project.Current.GetItems<ReportProjectItem>()
                                         .FirstOrDefault(item => item.Name.Equals("some report"));
 if (reportItem != null)
 {
   Report report = await QueuedTask.Run(() => reportItem.GetReport());
        
  //Next check to see if a report view is already open that references the report
  foreach (var pane in ProApp.Panes)
  {
    var reportPane = pane as IReportPane; 

    //if not a report view, continue to the next pane
    if (reportPane == null)  //if not a report view, continue to the next pane
      continue;
    
    //if there is a match, activate the view
    if (reportPane.ReportView.Report == report) 
    {
      (reportPane as Pane).Activate();//Must be called on the UI
      return;
    }
  }
  //No pane found, activate a new one
  ProApp.Panes.CreateReportPaneAsync(report);
}
```

## Report Events
The [ArcGIS.Desktop.Reports.Events namespace](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72726.html) offers various selection and update events for reports. These events are listed in the table below.

| Events                       | Description 						                                     | 
| -----------------------------|---------------------------------------------------------------------------------------------| 
|[ReportAddedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72729.html)             | Occurs when a Report is added to the project.				                     |
|[ReportDataSourceChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72738.html)| Occurs when a property of the ReportDataSource changes for a Report or ReportRelateSection. |
|[ReportPropertyChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72756.html)    | Occurs when a name or definition changes occur in a Report.    		             |
|[ReportRemovedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72772.html)            | Occurs when a Report is removed.			                                     |
|[ReportSectionChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72781.html)    | Occurs when different types of sections are added, removed, or reordered in the Report.     |

## Export a report

To export a report to a pdf format, use [Report.ExportToPDF](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26262.html). This method requires four parameters:  

 * The name of the output pdf file.
 * [PDFFormat](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12064.html) to specify the options for the generated PDF (including full path).
 * [ReportExportOptions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26291.html) to define export options such as page numbering (see below). 
 * A boolean parameter to specifying whether to use the current selected set of features.

 
```c#
 //On QueuedTask
 //var report = ...;

 //Create PDF format with appropriate settings
 var pdfFormat = new PDFFormat() {
    Resolution = 300,
    OutputFileName = Path.Combine(Project.Current.HomeFolderPath)
 };

 //Define Export Options
 var exportOptions = new ReportExportOptions {
   ExportPageOption = ExportPageOptions.ExportAllPages,
   TotalPageNumberOverride = 12,
   StartingPageNumberLabelOffset = 0
 };
 var useSelection = true;
 report.ExportToPDF(report.Name, pdfFormat, reportExportOptions, useSelection);

```

ReportExportOptions has the following options:

 * [StartingPageNumberLabelOffset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26299.html) property allows you to customize the starting page number of the exported pages. The reason to customize the starting page number would be if the report PDF is going to be included in a larger report.   For instance, if you needed to include a 3 page introduction to your report, the property would be set to 4. The first page of the exported report would start with a page number of 4 instead of 1. 
 * [TotalPageNumberOverride](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26300.html) property will specify the total page number for the report, taking into account the other pages in your larger report.
 * [ExportPageOption](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26298.html) property allows you to specify the collection of report pages to be exported. Use the [ExportPageOptions Enumeration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26362.html) to set the collection type. 

| ExportPageOptions        	  | Description 						| 
| ------------- 			  |-------------						| 
| ExportAllPages			  | Export all pages. 					|
| ExportByPageRange			  | Export a custom page range.      	|
| ExportEvenPagesOnly 		  | Export even pages only.     		|
| ExportLastPage			  | Export the last page only. 			|
| ExportOddPagesOnly  		  | Export odd pages only.      		|
| ExportSelectedIndexFeatures | Export the selected index features. |
| ExportSelectedPage	      | Export the selected page.      		|
| ExportSelectedTOCPages	  | Export the selected TOC pages.      |

 * [CustomPages](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26297.html) property is used in-conjunction with ExportPageOption = ExportPageOptions.ExportByPageRange. Use a hypen "-" to delimit a page range and a comma-delimited list to include multiple pages. The two can be combined. For example, "1-3" would export pages 1-3. The value "1-3,5,9-11" would export pages 1-3, 5, and 9-11. 

## Related reports

Data sources with defined relates or relationship classes can be added to show additional information about your main report. A report can have multiple related reports. For example, assuming a report about US states, there could be related reports for US counties and US cities included as well. The [Report.AddRelatedReport](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29353.html) method supports adding a related report. Adding a related report is similar to creating a report, with parameters for the related report data source, field properties, template, and styling.

```C#
public void AddRelatedReport( 
   string relateName,
   string relateTitle,
   string insertSectionName,
   CIMReportDataSource reportDataSource,
   CIMReportElementFieldProperties[] statProperties,
   string templatePath,
   string styling
)
```

## Supplemental pages

Supplemental pages provide additional information for the report including a table of contents, an acknowledgment and credits page, or a map. Supplemental pages are Layout views which must already exist in the project. Use [Report.AddLayoutPage](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30816.html) to insert a supplemental page below the main report section.  

Note: Supplemental pages are represented as report sections. When these pages are added to a report, the view updates to show a Report _Document_ view. This view shows a list of all report sections. Unlike the main report, supplemental page sections can be moved. [Report.MoveReportSectionElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30817.html) will move these sections to a new location in the report document.

Supplemental pages are also by-ref. Any updates made to the underlying layouts will be reflected in the final PDF export.

## A complete working example

A complete working example of creating a report from a data source and then modifying it to include new attribute fields is provided in this sample:
[CreateReport](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Reports/CreateReport)


## Report Options

Report options corresponding to the report options on the Pro options UI are available in the API via the static ApplicationOptions.ReportOptions property - refer to [ProConcepts Content - ApplicationOptions](ProConcepts-Content-and-Items#application-options) for more information. The available options include:

```cs
//Gets and sets the application report options.
public class ReportOptions
{
  // Gets and sets the default path for the location of the custom template paths.
  public string ReportCustomTemplatePath { get; set; }
  // Gets and sets if all pages of the report are previewed.
  public bool PreviewAllPages { get; set; }
  // Gets and sets the number of preview pages in a report.
  public int NumberOfPreviewPages { get; set; }
}
```

Example:

```cs
  //toggle/switch option values
  var options = ApplicationOptions.ReportOptions;

  options.PreviewAllPages = false;
  options.NumberOfPreviewPages = 25;

  options.ReportCustomTemplatePath  = @"c:\temp";
```

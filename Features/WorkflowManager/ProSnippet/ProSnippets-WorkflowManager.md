  
```
Language:              C#  
Subject:               WorkflowManager  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          esri, http://www.esri.com  
Date:                  2/8/2023  
ArcGIS Pro:            3.1  
Visual Studio:         2022  
.NET Target Framework: .Net 6  
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

### How to determine if there is an active Workflow Manager connection
```cs
// determine if there is an active Workflow Manager connection
var isConnected = WorkflowClientModule.IsConnected;
```
  
### How to get the Workflow Manager item Id
```cs
// Get the Workflow Manager item Id
var itemId = WorkflowClientModule.ItemId;
```
  
### How to get the Workflow Manager server url
```cs
// Get the Workflow Manager server url
var serverUrl = WorkflowClientModule.ServerUrl;
```
  
### How to get the job Id associated with the active map view
```cs
// Get the job Id associated with the active map view
var jobManager = WorkflowClientModule.JobsManager;
var jobId = jobManager.GetJobId();
```
  
### How to get the job Id associated with a map
```cs
// Get the job Id associated with a map
mapUri = "myMapUri"; // Get a reference to a map using the ArcGIS.Desktop.Mapping API (active view, project item, etc.)
var jobManager = WorkflowClientModule.JobsManager;
var jobId = jobManager.GetJobId(mapUri);
```
  


<!-- Manually modify page only after this tag -->


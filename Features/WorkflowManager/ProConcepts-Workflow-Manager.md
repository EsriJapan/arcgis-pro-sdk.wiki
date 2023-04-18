The ArcGIS.Desktop.Workflow.Client namespace provides access to classes and members that allow you to: 
* Determine whether there is an active Workflow Manager connection
* Get the server url and item id of the active Workflow Manager connection
* Get the job id associated with a map or active map view

ArcGIS.Desktop.Workflow.Client.dll

```
Language:      C#
Subject:       Workflow Manager
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/21/2022
ArcGIS Pro:    3.1
Visual Studio: 2022
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Workflow connection](#workflow-connection)
 * [Jobs Manager](#jobs-manager)
 * [Jobs](#job)

## Workflow connection

A workflow connection provides access job information within Workflow Manager server. 

A prerequisite to using the Workflow Manager ArcGIS Pro SDK is that the workflow connection must be set up in the project in advance. For more information on how to configure a workflow connection, see
[Workflow connection](https://pro.arcgis.com/en/pro-app/help/workflow/manage-workflow-item-connections.htm).

An ArcGIS Pro project only supports one workflow connection at a time. The active workflow connection item id and server url can be accessed directly using the ```ItemId``` and ```ServerUrl``` properties from the ```WorkflowClientModule``` class.

For more information on Workflow Manager, see [An introduction to ArcGIS Workflow Manager](https://pro.arcgis.com/en/pro-app/help/workflow/an-introduction-to-arcgis-workflow-manager.htm).

## Jobs Manager

The ```JobsManager``` class provides access to the job information within Workflow Manager. A ```Job``` is an object representing a single unit of work that is carried out within an organization. For information on creating jobs, see [Create jobs](https://pro.arcgis.com/en/pro-app/help/workflow/create-jobs.htm), which uses a job template to configure a job with the desired properties and components (such as the Workflow and Maps).

```c#
// Get the job id associated with the active map view
await QueuedTask.Run(() =>
{
  // This assumes there is already an active Workflow Manager connection and a job is associated with the active map view
  var jobId = WorkflowClientModule.JobsManager.GetJobId();
}
```

## Job
A job is a single unit of work in the Workflow Manager system. In some organizations, a job may be known as a work order or a task. It can be assigned to a person, many people, or a group, and scheduled for completion by a certain date. It includes the workflow steps to complete and the job's details, outlining its scope. It can also contain additional help for completing steps, attachments, the job's location, and associations to spatial data. Many jobs of the same type can be created in the system.

For more information on finding and accessing job properties, see [Find and run jobs](https://pro.arcgis.com/en/pro-app/help/workflow/find-and-run-jobs.htm) and [Manage job properties](https://pro.arcgis.com/en/pro-app/help/workflow/manage-job-properties.htm).

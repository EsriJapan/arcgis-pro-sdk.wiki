The DDL API is used to create and delete geodatabases and geodatabase schema objects.

```
Language:      C#
Subject:       Geodatabase DDL
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:         10/07/20
ArcGIS Pro:    2.8
Visual Studio: 2017, 2019
```

<!-- Do not remove this sub-title -->
#### In this topic

<!-- TO DO: Create a list of relative links for the sub-topics in this section.  For example:-->

* [Introduction](#introduction)<br>
* [General Usage](#general-usage)<br>
  * [Tokens](#tokens)<br>
* [Tables and Feature Classes](#tables-and-feature-classes)<br>
  * [Creating Tables and Feature Classes](#creating-tables-and-feature-classes)<br>
  * [Modifying and Renaming Tables and Feature Classes](#modifying-and-renaming-tables-and-feature-classes)<br>
  * [Deleting Tables and Feature Classes](#deleting-tables-and-feature-classes)<br>
* [Domains](#domains)<br>
* [Feature Datasets](#feature-datasets)<br>
* [Geodatabases](#geodatabases)<br>
  * [File Geodatabases](#file-geodatabases)<br>
  * [Memory Geodatabases](#memory-geodatabases)<br>

<!-- Do not delete the asterisk. It is a line formatting. -->

***

<!-- TO DO: Write your concept content here. Use the tool bar at the top of this wiki editor to create links, images, code blocks, formatting, etc.--> 
<!-- Refer to https://devtopia.esri.com/ArcGISPro-SDK/knowledge-base/wiki/ArcGIS-Pro-SDK-Contribution-Guide for detailed help on working on these pages. -->

## Introduction

The ArcGIS Pro SDK provides a limited amount of geodatabase DDL (data definitnion language) functionality.

The following functionality is available on the specified geodatabase types.

| Capability | File Geodatabase | Enterprise Geodatabase | Memory Geodatabase |
| -----------| ---------| -------- | -------- |
| Creating, modifying, renaming, and deleting tables | ✔ | ✔ | ✔ |
| Creating, modifying, renaming, and deleting feature classes | ✔ | ✔ | ✔ |
| Creating, renaming, and deleting feature datasets; moving feature classes into and out of feature datasets | ✔ | ✔ | |
| Creating and deleting domains | ✔ | ✔ | ✔ |
| Creating and deleting geodatabases | ✔ | | ✔ |

No DDL operations are supported on other geodatabase or datastore types.  

Our intention is to expand these capabilities in subsequent releases. 

All of the classes described here can be found in the `ArcGIS.Core.Data.DDL` namespace.


## General Usage

As with most of the geodatabase API, the classes and methods detailed here are intended to be called on the Main CIM Thread (MCT) as described in [ProConcepts-Geodatabase](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase).

The DDL routines follow a common pattern.  A `Description` class is used to specify the schema object to be created or deleted.  For example, a [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40950.html) describes a table.  One of the properties of a table description is a list of [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40868.html) objects to specify the fields.

```
// Create a FieldDescription for the InspectionDate field
FieldDescription inspectionDateFieldDescription = new FieldDescription("InspectionDate", FieldType.Date)
{
  AliasName = "Inspection Date"
};
```

Generally, Description objects are either hand-created using a set of properties, or are created using an existing schema object.

Schema objects are created and deleted using a [`SchemaBuilder`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40912.html) object, which is constructed with a `Geodatabase`.  Only file, enterprise, and memory geodatabases are supported.

```
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);
```

DDL operations for creation are enqueued with the schema builder using a set of calls to `Create` methods.

```
// Add the creation of the table to our list of DDL tasks
schemaBuilder.Create(tableDescription);
```

The set of DDL operations is then executed with a call to [`Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40919.html).  If the process fails, the [`ErrorMessages`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40935.html) property can be queried to find out what went wrong.

```
// Execute the DDL
bool success = schemaBuilder.Build();
```

DDL routines can fail for the same reason that the equivalent geoprocessing tool can do so. For example, if a table has outstanding edits, you cannot delete it.

In terms of failures, the `Build` operation is not guaranteed to be atomic.  For example, consider a build operation that creates two tables.  If the second table creation fails, the first table would still be created.  It is the responsibility of the caller to check the `ErrorMessages` property and do any required clean-up in the case of failure.  In the example above, if the second table creation fails, the caller may wish to delete the first table in subsequent DDL operations.

The same `SchemaBuilder` object can be used for multiple sets of DDL operations, each executed by a call to `Build`. If `Build` is called multiple times, only messages from the most recent call can be retrieved with the `ErrorMessages` property.

### Tokens

Each `Create` method returns a `Token` object.  These tokens are used when you need to specify dependencies between DDL operations.  For example, the [`Create(FeatureDatasetDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40926.html) routine returns a [`FeatureDatasetToken`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40863.html).  A developer could then create one or more feature classes, using [`Create(FeatureDatasetDescription, FeatureClassDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40923.html).  The `FeatureDatasetDescription` would be created from the `FeatureDatasetToken`.  In this way, a single call to `SchemaBuilder.Build` could create two tables and a relationship class between them. See the [Feature Datasets](#feature-datasets) section below for a code example of this scenario.

## Tables and Feature Classes

### Creating Tables and Feature Classes

The Pro SDK can be used to create tables and feature classes.  To begin, create a series of [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40868.html) objects.  

 ![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FieldDescription.png "FieldDescription class")

Each of these represents the definition of a field to be created on the new table.  You can create a `FieldDescription` from an existing `Field` or by individually setting properties.  Static helper routines are provided for creating common types of fields.  Some examples of creating fields are shown below:

```
// Create a FieldDescription for the InspectionDate field
FieldDescription inspectionDateFieldDescription = new FieldDescription("InspectionDate", FieldType.Date)
{
  AliasName = "Inspection Date"
};

// This static helper routine creates a FieldDescription for a Domain field (from a pre-existing domain)
FieldDescription inspectionResultsFieldDescription = FieldDescription.CreateDomainField("InspectionResults", new CodedValueDomainDescription(inspectionResultsDomain));
inspectionResultsFieldDescription.AliasName = "Inspection Results";
```

After creating the desired set of `FieldDescription` objects, the next step is to create a [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40950.html) object representing the definition of the table itself.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableDescription.png "TableDescription class")

The `TableDescription` is passed to [`SchemaBuilder.Create`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40921.html) and then [`SchemaBuilder.Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40919.html) is used to actually create the table.

```
// Assemble a list of all of our field descriptions
List<FieldDescription> fieldDescriptions = new List<FieldDescription>() 
  { globalIDFieldDescription, objectIDFieldDescription, inspectionDateFieldDescription, inspectionResultsFieldDescription, inspectionNotesFieldDescription };

// Create a TableDescription object to describe the table to create
TableDescription tableDescription = new TableDescription("PoleInspection", fieldDescriptions);

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the creation of PoleInspection to our list of DDL tasks
schemaBuilder.Create(tableDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

Although shown above, an ObjectID field is automatically added if one is not passed in.

Creating a feature class follows much of the same principles as creating a table.  One addition is that you must create a [`ShapeDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40936.html) object to represent the defintion of the shape field.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ShapeDescription.png "ShapeDescription class")

`ShapeDescription` objects can be created from a set of properties or by using the [`FeatureClassDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic7018.html) of an existing feature class.

```
// Create a ShapeDescription object
ShapeDescription shapeDescription = new ShapeDescription(GeometryType.Point, spatialReference);

// Alternatively, ShapeDescriptions can be created from another feature class.  In this case, the new feature class will inherit the same shape properties of the existing class
ShapeDescription alternativeShapeDescription = new ShapeDescription(existingFeatureClass.GetDefinition());
```

The final step is to create a [`FeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40833.html) and build the feature class using the same pattern described above.

```
// Create a FeatureClassDescription object to describe the feature class to create
FeatureClassDescription featureClassDescription = new FeatureClassDescription("Cities", fieldDescriptions, shapeDescription);

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the creation of the Cities feature class to our list of DDL tasks
schemaBuilder.Create(featureClassDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

### Modifying and Renaming Tables and Feature Classes

The DDL APIs can be used to modify an existing table or feature class.

First, create a new `Description` object that matches the new definition of the table.  The `Name` property should match the name of an existing table. Then call the `Modify` method on the `SchemaBuilder` class.  The example below shows how to add two fields to an existing feature class.

```
// Adding following fields to the 'Parcels' FeatureClass
//   Tax_Code
//   Parcel_Address
      

// The FeatureClass to modify
string featureClassName = "Parcels";

FeatureClassDefinition originalFeatureClassDefinition = geodatabase.GetDefinition<FeatureClassDefinition>(featureClassName);
FeatureClassDescription originalFeatureClassDescription = new FeatureClassDescription(originalFeatureClassDefinition);

// The two new fields to add on the 'Parcels' FeatureClass
FieldDescription taxCodeDescription = FieldDescription.CreateIntegerField("Tax_Code");
FieldDescription addressDescription = FieldDescription.CreateStringField("Parcel_Address", 150);

// Add new fields on the new FieldDescription list
List<FieldDescription> modifiedFieldDescriptions = new List<FieldDescription>(originalFeatureClassDescription.FieldDescriptions);
modifiedFieldDescriptions.Add(taxCodeDescription);
modifiedFieldDescriptions.Add(addressDescription);

// Create a new FeatureClassDescription with additional fields
FeatureClassDescription modifiedFeatureClassDescription = new FeatureClassDescription(originalFeatureClassDescription.Name, modifiedFieldDescriptions, originalFeatureClassDescription.ShapeDescription);

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Update the 'Parcels' FeatureClass with newly added fields
schemaBuilder.Modify(modifiedFeatureClassDescription);
bool modifyStatus = schemaBuilder.Build();

if (!modifyStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

To rename a table or feature class, create a `Description` object that matches the table you wish to rename.  Then call the [`Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40934.html) method on the SchemaBuilder class, as shown below:

```
// Renaming a table from 'Original_Table' to 'Renamed_Table'

string tableToBeRenamed = "Original_Table";
string tableRenameAs = "Renamed_Table";

TableDefinition tableDefinition = geodatabase.GetDefinition<TableDefinition>(tableToBeRenamed);

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Table rename 
schemaBuilder.Rename(new TableDescription(tableDefinition), tableRenameAs);
schemaBuilder.Build();
```


### Deleting Tables and Feature Classes

Tables and feature classes can be deleted. To do this, create a  `Description` and pass it to the [`SchemaBuilder.Delete`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40928.html) method.  `TableDescription` and `FeatureClassDescription` objects can be easily constructed by passing in the defintion of an existing table or feature class.

```
// Create a TableDescription object
TableDescription tableDescription = new TableDescription(table.GetDefinition());

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the deletion of the table to our list of DDL tasks
schemaBuilder.Delete(tableDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

## Domains

Both coded value and range domains can be created with the Pro SDK.  The same pattern for other DDL operations applies here- create a `Description` object and call `SchemaBuilder.Create`.  This example shows how to create a coded value domain for water pipes.

```
CodedValueDomainDescription codedValueDomainDescription = new CodedValueDomainDescription("WaterPipeTypes", FieldType.String,
  new SortedList<object, string> { { "Copper", "C_1" }, { "Steel", "S_2" } })
{
  SplitPolicy = SplitPolicy.Duplicate,
  MergePolicy = MergePolicy.DefaultValue
};

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a coded value domain 
CodedValueDomainToken codedValueDomainToken = schemaBuilder.Create(codedValueDomainDescription);
schemaBuilder.Build();
```

Likewise, domains can be deleted using `SchemaBuilder.Delete`, passing in a [`CodedValueDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40797.html) or [`RangeDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40891.html).  Domains to be deleted cannot be in use by any fields in the geodatabase.

## Feature Datasets

Feature datasets can be created and deleted using the same pattern as other DDL operations.  

```
// Creating a FeatureDataset named as 'Parcel_Information'

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a FeatureDataset named as 'Parcel Information'
FeatureDatasetDescription featureDatasetDescription = new FeatureDatasetDescription("Parcel_Information", SpatialReferences.WGS84);
schemaBuilder.Create(featureDatasetDescription);

// Build status
bool buildStatus = schemaBuilder.Build();

// Build errors
if (!buildStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

You can also create a feature class directly inside a feature dataset. This example shows creating a feature dataset, and then creating a feature class within that feature dataset (by using a `Token` as described above).

```
// Creating a FeatureDataset named as 'Parcel_Information' and a FeatureClass with name 'Parcels' in one operation

string featureDatasetName = "Parcel_Information";
string featureClassName = "Parcels";

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a FeatureDataset token
FeatureDatasetDescription featureDatasetDescription = new FeatureDatasetDescription(featureDatasetName, SpatialReferences.WGS84);
FeatureDatasetToken featureDatasetToken = schemaBuilder.Create(featureDatasetDescription);

// Create a FeatureClass description
FeatureClassDescription featureClassDescription = new FeatureClassDescription(featureClassName, 
  new List<FieldDescription>()
  {
    new FieldDescription("Id", FieldType.Integer),
    new FieldDescription("Address", FieldType.String)
  }, 
  new ShapeDescription(GeometryType.Point, SpatialReferences.WGS84));

// Create a FeatureClass inside a FeatureDataset
FeatureClassToken featureClassToken = schemaBuilder.Create(new FeatureDatasetDescription(featureDatasetToken), featureClassDescription);

// Build status
bool buildStatus = schemaBuilder.Build();

// Build errors
if (!buildStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

Existing feature classes can be added and removed from a feature dataset using [`AddFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40918.html) and [`RemoveFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40933.html) respectively.

Finally, feature datasets can be renamed using [`SchemaBuilder.Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic40934.html).

## Geodatabases

### File Geodatabases

Creating and deleting file geodatabases follow a slightly different pattern than the other DDL operations.  Static routines on the `SchemaBuilder` class called [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic72611.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic72613.html) are used to create and delete file geodatabases. Both routines take a [`FileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14990.html) as an argument.

If a file geodatabase is in use, it cannot be deleted.  All geodatabase objects that refer to the file geodatabase, or datasets or rows within it, must be disposed prior to deletion.

### Memory Geodatabases

ArcGIS Pro supports a concept of memory geodatabases.  Memory geodatabases are often significantly faster than writing to on-disk formats.  Data written into memory is temporary and is deleted when the application is closed.  Memory geodatabases are stored in your system’s physical memory, and your system may run low on memory if you write large datasets into the workspace.  

> Geoprocessing supports [two kinds of memory geodatabases](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/the-in-memory-workspace.htm).  The Pro SDK only supports the `memory` variant, not the legacy `in_memory` workspace.

To create a memory geodatabase, first create a [`MemoryConnectionProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic72541.html) object.  There are two constructors for this class.  The default constructor returns a pointer to the same `memory` geodatabase used by geoprocessing.  The second constructor takes a string.  Passing in “memory” also returns a pointer to the geoprocessing `memory` workspace.  Passing in another value creates a unique memory geodatabase with the specified name.  (The string “in_memory” generates an error, to avoid any possible confusion with the unsupported `in_memory` workspace.)

Once the `MemoryConnectionProperties` object is created, static routines on the `SchemaBuilder` class, [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic72612.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic72614.html), can be used to create and delete the memory geodatabase.

After the geodatabase is created, tables and feature classes can be created inside it using the regular DDL routines.

The code below shows an example of creating a memory geodatabase called "MyMemoryGeodatabase":
```
// Create the memory connection properties to connect to  default memory geodatabase
MemoryConnectionProperties memoryConnectionProperties = new MemoryConnectionProperties("MyMemoryGeodatabase");

// Create and use the memory geodatabase
using (Geodatabase geodatabase = SchemaBuilder.CreateGeodatabase(memoryConnectionProperties))
{
  // Create additional schema here
}
```


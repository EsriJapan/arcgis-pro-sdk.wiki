The network diagrams API provides access to the network diagrams framework. It provides classes that allow you to do the following:

* Retrieve existing diagram templates.
* Create, store, and delete network diagrams.
* Retrieve stored network diagrams that cover a given extent or contain particular utility network elements.
* Update, overwrite, append, or extend network diagrams.
* Apply predefined layout algorithms on the entire content or parts of a network diagram.
* Retrieve the utility network network features related to a set of diagram features.
* Code custom layouts on a network diagram.

The network diagram does not provide functionality to create or configure diagram templates. These tasks can be accomplished using the [geoprocessing API](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geoprocessing).

```
Language:      C#
Subject:       Network Diagrams
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          10/30/2025
ArcGIS Pro:    3.6
Visual Studio: 2022  
```  
  
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic

<!-- **TODO**: **_Maintain your TOC_**. Include **all Topic** (Level 2 heading) and **Sub Topic** (Level 3 heading) titles in the TOC. Sub categories at a Level 4 or less need not be included. Examine the markdown of this page to see how to make a TOC. -->

* [Overview](#overview)
* [Resource Management](#resource-management)
* [Namespace](#namespace)
* [Synchronous and Asynchronous Services](#synchronous-and-asynchronous-services))
* [Diagram manager](#diagram-manager)
* [Diagram template](#diagram-template)
* [NetworkDiagram class](#networkdiagram-class)
	* [Network diagram basics](#network-diagram-basics)
	* [Diagram elements](#diagram-elements)
	* [Diagram aggregations](#diagram-aggregations)
	* [Querying network features](#querying-network-features)
	* [Querying diagram elements](#querying-diagram-elements)
	* [Editing network diagrams](#editing-network-diagrams)
	* [Diagram flags](#diagram-flags)
	* [Diagram layouts](#diagram-layouts)
	* [Network diagram transaction semantics](#network-diagram-transaction-semantics)
* [Pro Integration - Diagram layers](#diagram-layers)

## Overview

Almost all of the methods in the utility network API should be called on the Main CIM Thread (MCT).
The API reference documentation on the methods that need to run on the MCT are specified as such. These method calls should be wrapped inside the QueuedTask.Run call. Failure to do so will result in [ConstructedOnWrongThreadException](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic12.html) being thrown. See [Working with multithreading in ArcGIS Pro](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#working-with-multithreading-in-arcgis-pro) to learn more.

>Note: This topic assumes a basic understanding of the utility network information model. See the online help for more information.

## Resource Management

Like the [geodatabase API](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase), many objects in the managed network diagram API use unmanaged resources (i.e. resources not managed by garbage collection) that must be explicitly released by the application. Unmanaged resources include file locks and database connections, among others. Since network diagrams are often services-based, many of these resources actually exist on the server.

The preferred pattern to manage these underlying unmanaged resources is by calling Dispose once you are done using them. Dispose frees up the unmanaged resources, releasing any underlying file locks or active database connections (You can also use a “using” construct that will call Dispose for you - there are many examples of “using” in the Pro snippets and samples).

More information on these patterns, along with special cases that you should consider, can be found in the [resource management section of the geodatabase ProConcepts doc](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#resource-management).

## Namespace

The items described in this document are included in the `ArcGIS.Core.Data.NetworkDiagrams` namespace.

## Synchronous and Asynchronous Services

Many of the network diagram-related REST services are synchronous. These use the Network Diagram Server and have low processing overhead. Unfortunately, they can be susceptible to timeout if processing takes too long. To work around this, several of the REST endpoints provide asynchronous versions. Processing is offloaded from the Network diagram Server to the Geoprocessing Server. While this does cause a performance hit, the Geoprocessing Server is designed to handle long-running jobs and is not susceptible to timeouts. With these services, ArcGIS Pro will poll the service until the operation completes.

Some of the C# methods in the network diagram API can provide access to the asynchronous versions of these REST endpoints. These take an [`ServiceSynchronizationType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75127.html) as a parameter, which is an enum with two values: `Synchronous` and `Asynchronous`. It's important to note that from a C# developer's perspective, these are *synchronous* C# methods. Like other methods in the API, they will block the current thread until the operation completes.

When calling these routines on a file or mobile geodatabase, the `ServiceSynchronizationType` parameter is ignored.


## Diagram manager

The [`DiagramManager`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75477.html) class serves as the core class in the network diagrams API. It can be obtained using the [`GetDiagramManager()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19027.html) method on the [`UtilityNetwork`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17634.html) class.

The diagram manager can be used for the following:

* [Create new network diagrams](#networkdiagram-class)
* [Retrieve existing network diagrams](#networkdiagram-class)
* Retrieve [diagram templates](#diagram-template)
* Retrieve the related network using the [`GetNetwork<T>()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75482.html) method.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagrammanager-class-diagram.png "DiagramManager class diagram")

## Diagram template

A [`DiagramTemplate`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75490.html) contains the configuration properties defining the content (diagram rule and layout definitions) and presentation (diagram layer definitions) of a type of network diagram. If the name of a template is known, it can be obtained from the[ `DiagramManager`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75477.html) class using the [`GetDiagramTemplate()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75480.html) method. The [`GetDiagramTemplates()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75481.html) method on the same class returns a list of all the diagram templates in the system.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagramtemplate-class-diagram.png "DiagramTemplate class diagram")

## NetworkDiagram class

The [`NetworkDiagram`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75577.html) class represents a diagram generated from a portion of the utility network.

New network diagrams are created using the [`CreateNetworkDiagram()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75479.html) factory method on the [`DiagramManager`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75477.html) class. This routine creates a temporary network diagram from a diagram template and a set of utility network feature GlobalIDs.

Existing network diagrams can be retrieved from either the diagram manager or the diagram template used to create them. Network diagrams can be fetched by name, from an envelope, or from a set of utility network feature GlobalIDs using the `GetNetworkDiagram()` and `GetNetworkDiagrams()` overloads on both the `DiagramManager` and `DiagramTemplate` classes.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/networkdiagram-class-diagram.png "NetworkDiagram class diagram")

### Network diagram basics

The `NetworkDiagram` class includes a number of properties and methods that provide information about the diagram. Most can be explained from the class reference.

[`GetConsistencyState()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75595.html) returns the consistency state of the diagram.

|Consistency State | Description|
|-----------|---------|
|DiagramIsConsistent | The diagram and the features that comprise it are both consistent and validated.|
|DiagramNotConsistentWithTopology | The network topology has been validated for the diagram features, but the diagram has not yet been updated. Call [`NetworkDiagram.Update()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75611.html) to update the diagram.|
|DiagramHasDirtyFeatures | The network topology has not been validated for the diagram features. Call [`UtilityNetwork.ValidateNetworkTopology()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17662.html).|

Additional information about a network diagram can be obtained by calling the [`GetDiagramInfo()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75599.html) method. The following code shows how to examine one of the [`NetworkDiagramInfo`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75617.html) properties to return a list of inconsistent nonsystem network diagrams:

```C#
public List<NetworkDiagram> GetInconsistentDiagrams(UtilityNetwork utilityNetwork)
{
  // Get the DiagramManager from the utility network

  using (DiagramManager diagramManager = utilityNetwork.GetDiagramManager())
  {
    List<NetworkDiagram> myList = new List<NetworkDiagram>();

    // Loop through the network diagrams in the diagram manager

    foreach (NetworkDiagram diagram in diagramManager.GetNetworkDiagrams())
    {
      NetworkDiagramInfo diagramInfo = diagram.GetDiagramInfo();

      // If the diagram is not a system diagram and is in an inconsistent state, add it to our list

      if (!diagramInfo.IsSystem && diagram.GetConsistencyState() != NetworkDiagramConsistencyState.DiagramIsConsistent)
      {
        myList.Add(diagram);
      }
      else
      {
        diagram.Dispose(); // If we are not returning it we need to Dispose it
      }
    }

    return myList;
  }
}
```

The [`GetContent()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75596.html) method can be used to return diagram information and content as a JSON string.  This string can be used to transfer data into external systems, such as network calculation or analysis software.

### Diagram elements

A network diagram consists of a set of diagram elements that are either junctions, edges, or containers. The elements are represented by the [`DiagramElement`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75419.html) class hierarchy.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagram-element-class-diagram.png "DiagramElement class hierarchy")

The [`AssociatedGlobalID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75421.html) and [`AssociatedSourceID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75422.html) properties can be used to retrieve the corresponding utility network row. `AssociatedSourceID` corresponds to the ID property of the [`NetworkSource`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17536.html) class.

The ID property returns the internal diagram ID of the element. The [`FromID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75415.html) and [`ToID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75417.html) properties of an edge diagram element refer to the ID of the two DiagramJunctionElements on either side. Likewise, the [`ContainerID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75423.html) property refers to the ID of the DiagramElement that is the container.

Diagram elements are returned by [diagram element queries](#querying-diagram-elements).

### Diagram aggregations

Diagram aggregations are created when a utility network feature is reduced or collapsed in a network diagram. The utility network feature does not, therefore, correspond to a single diagram element. The [`GetAggregations()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75594.html) method on the `NetworkDiagram` object returns a list of [`DiagramAggregation`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75402.html) objects. These provide details on all the diagram elements that are aggregated in the diagram, this is, reduced or collapsed.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagramaggregation-class-diagram.png "DiagramAggregation class diagram")

The properties of this object are as follows:

|Property | Description|
|-----------|---------|
|AggregatedBy | The diagram element ID for the diagram element under which it has been reduced or collapsed.|
|AggregationType | The type of network diagram aggregation (described in detail below).|
|AssociatedGlobalID, AssociatedSourceID | These two properties can be used to retrieve the corresponding utility network feature. [`AssociatedSourceID`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75407.html) refers to the ID property of a [Network Source](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17536.html) object.|

The aggregation types are described as follows:

* JunctionAggregation—For utility network features aggregated under a diagram junction element. This diagram junction may correspond to the following:
  * A utility network container point or polygon represented as a point in the diagram. This diagram point is related to a set of utility network content features that have been collapsed in the network diagram.
  * A utility network junction point represented as a point in the diagram. This diagram point is related to a set of utility network features that have been reduced in the network diagram.
* EdgeAggregation—For utility network features aggregated under a diagram edge element. This diagram edge may correspond to the following:
  * A utility network container line represented as an edge in the diagram. This diagram edge is related to a set of utility network content features that have been collapsed in the network diagram.
  * A reduction edge diagram. This diagram edge is related to a set of utility network features that have been reduced in the network diagram.
* ContainerAggregation—For utility network features reduced under a diagram polygon. This diagram polygon may correspond to the following:
  * A utility network container point or polygon represented as a polygon in the diagram with all or part of its related content features inside the diagram polygon.
* NoneAggregation—For utility network features aggregated in the diagram without a corresponding diagram element.
  * For example, unconnected system junctions are systematically reduced to nothing when running a Reduce Junction rule that processes unconnected junctions.
  * In the same way, depending on the Reduce Junction rule settings, certain disconnected portions of the utility network may be reduced to nothing in the resulting diagram.

### Querying network features

Network diagrams provide two methods to fetch feature information.

First, you can fetch the information from diagram features using the [`FindDiagramFeatures()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75591.html) method. This method retrieves a list of [`FindResultItem`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75512.html) objects that correspond to all features in the diagram that meet the following conditions:

* Associated with a set of utility network feature GlobalIDs
* Represent connectivity associations

Features that are represented in the diagram or are aggregated within the diagram are both included.

The `FindResultItem` class provides `GlobalID`, `ObjectID`, `SourceID` (corresponding to `NetworkSource.ID`) and `GeometryType` properties.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/findresultitem-class-diagram.png "FindResultItem class diagram")

Second, the [`FindNetworkRows()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75593.html) method provides similar functionality, returning a list of FindResultItem objects that correspond to utility network rows. [`FindInitialNetworkRows()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75592.html) is a similar method that only returns the network rows initially used as input for the diagram generation.

These two methods can be used to build extensions that communicate information back and forth between diagrams and regular maps. Some examples from the core product are the Apply To Diagrams and Apply To Maps commands on the Utility Network and Network Diagram tab groups on the ribbon.

### Querying diagram elements

Diagram elements are returned using the [`QueryDiagramElements()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75603.html) method on the [`NetworkDiagram`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75577.html) class. There are three overloads for this method.

#### Retrieving diagram elements by type

The [`QueryDiagramElements(DiagramElementQueryByElementTypes query)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75604.html) overload takes a [`DiagramElementQueryByElementTypes`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75436.html) object to specify the types of diagram elements to return from a network diagram.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagram-element-query-1.png "Retrieving diagram elements by type")

#### Retrieving diagram elements by type and extent

The [`QueryDiagramElements(DiagramElementQueryByExtent query)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75605.html) overload takes a [`DiagramElementQueryByExtent`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75443.html) object to specify the extent to use as a constraint to retrieve the diagram elements.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagram-element-query-2.png "Retrieving diagram elements by type and extent")

#### Retrieving diagram elements by object IDs

Finally, the [`QueryDiagramElements(DiagramElementQueryByObjectIDs query)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75606.html) overload takes a [`DiagramElementQueryByObjectIDs`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75449.html) object to retrieve the diagram elements that correspond to a set of object IDs from diagram features.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagram-element-query-3.png "Retrieving diagram elements by object IDs")

#### Results from diagram element queries

The [`DiagramElementQueryResult`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75458.html) class returns the set of diagram elements that are returned from the query.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagramelementqueryresult-class-diagram.png "DiagramElementQueryResult class diagram")

The following code example shows how to retrieve junction diagram elements whose extent intersects a map extent.

```C#
// Create a DiagramElementQueryByExtent to retrieve diagram element junctions whose extent
// intersects the active map extent

DiagramElementQueryByExtent elementQuery = new DiagramElementQueryByExtent();
elementQuery.ExtentOfInterest = MapView.Active.Extent;
elementQuery.AddContents = false;
elementQuery.QueryDiagramJunctionElement = true;
elementQuery.QueryDiagramEdgeElement = false;
elementQuery.QueryDiagramContainerElement = false;

// Use this DiagramElementQueryByExtent as an argument to the QueryDiagramElements method

DiagramElementQueryResult result = networkDiagram.QueryDiagramElements(elementQuery);
```

### Editing network diagrams

Network diagrams can be updated with the [`Update()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75611.html) method. This synchronizes a diagram based on the latest network topology; it incorporates any changes that were made to the features since the last update.

[`Append()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75580.html) is used to add features to an existing network diagram, while [`Overwrite()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75602.html) completely rebuilds the network diagram from a new set of features. [`Extend()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75588.html) is used to extend the entire content of the network diagram by one-row level of adjacency. The [`NetworkDiagramExtendType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75726.html) designates whether the one level of adjacency applies to connectivity, attachment, or containment. Not every diagram can be extended, the [`NetworkDiagramInfo.CanExtend`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75621.html) property can be used to check this.

[`Store()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75610.html) persists a temporary network diagram in the database, and [`Delete()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75587.html) removes it from the database.

None of these editing methods can modify utility network subnetwork system diagrams. They can only be updated by [`Subnetwork.Update()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17579.html) or through subnetwork removal. In addition, not every diagram template permits storage. The [`NetworkDiagramInfo.CanStore`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75622.html) property can be used to check this.

### Diagram flags

Network diagrams also contain a set of flags, which can be retrieved by type using the [`GetFlags()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75600.html) method. This method returns a set of [`DiagramFlag`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75464.html) classes.

Likewise, flags can be added with [`AddFlag()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75579.html) and removed with [`RemoveFlag()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75607.html), which removes a single flag, or [`RemoveFlags()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75608.html), which removes all of them.

### Diagram layouts

There are three ways that can be used to change the layout of a diagram:

* Apply a predefined diagram layout
* Create a custom layout
* Reapply the template layout

These are described in the sections that follow.

#### Apply a predefined diagram layout

The API provides a class hierarchy of [`DiagramLayoutParameters`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75475.html) classes. The concrete subclasses each correspond to a geoprocessing tool and most correspond to a diagram layout that is available in the ArcGIS Pro user interface.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/network-diagram-layout-parameters-class-hierarchy.png "DiagramLayoutParameters class heirarchy")

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagram-layouts-in-pro-ux.png "Diagram Layouts in ArcGIS Pro user interface")

The properties in these classes are used to specify the desired layout. This parameter is then passed to [`NetworkDiagram.ApplyLayout()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75581.html) to change the layout of the diagram.

If you only want to change the layout of a subset of the diagram, you can create and use a [`DiagramElementObjectIDs`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75430.html) object and also pass that to [`NetworkDiagram.ApplyLayout()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75584.html).

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/diagramelementobjectids-class-diagram.png "DiagramElementObjectIDs class diagram")

The collection of ObjectIDs passed into the `DiagramElementObjectIDs` can come from a map selection or a [DiagramElement query](#querying-diagram-elements).

#### Create a custom layout

To create a completely custom layout, the first step is to gather a set of diagram elements with a [DiagramElement query](#querying-diagram-elements). The `Shape` property of these diagram elements can be modified according to a custom algorithm.  Once they are edited, they can be packaged into a [`NetworkDiagramSubset`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75638.html) object and passed into the [`SaveLayout()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75609.html) method.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_NetworkDiagrams/networkdiagramsubset-class-diagram.png "NetworkDiagramSubset class diagram")

The following code example shows how to use a diagram query to fetch a set of diagram elements. The shapes of the elements are changed, and the `SaveLayout()` method is used to update the diagram. This allows you to write your own layout algorithms.

```C#
// Retrieve a diagram
using (NetworkDiagram diagramTest = diagramManager.GetNetworkDiagram(diagramName))
{
  // Create a DiagramElementQueryByElementTypes query object to get the diagram elements we want to work with
  DiagramElementQueryByElementTypes query = new DiagramElementQueryByElementTypes();
  query.QueryDiagramJunctionElement = true;
  query.QueryDiagramEdgeElement = true;
  query.QueryDiagramContainerElement = true;

  // Retrieve those diagram elements
  DiagramElementQueryResult elements = diagramTest.QueryDiagramElements(query);

  // Create a NetworkDiagramSubset object to edit this set of diagram elements
  NetworkDiagramSubset subset = new NetworkDiagramSubset();
  subset.DiagramJunctionElements = elements.DiagramJunctionElements;
  subset.DiagramEdgeElements = elements.DiagramEdgeElements;
  subset.DiagramContainerElements = elements.DiagramContainerElements;

  // Edit the shapes of the diagram elements - left as an exercise for the student
  TranslateDiagramElements(subset);

  // Save the new layout of the diagram elements
  diagramTest.SaveLayout(subset, true);
}
```

#### Reapply the template layout

The final way to change a layout is to reapply the template layout with the [`ApplyTemplateLayouts()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75586.html) method.

### Network diagram transaction semantics

The network diagram editing methods provide their own transaction management. Therefore, they cannot be included in another editing transaction (for example, [`Geodatabase.ApplyEdits()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html)). In addition, because the edits performed by these methods cannot be undone, they cannot be called from within an existing editing session; all existing edits must be saved or reverted prior to calling these methods.

These rules apply to the following methods on the `NetworkDiagram` class:

* `AddFlag()`
* `Append()`
* `ApplyLayout()`
* `ApplyTemplateLayouts()`
* `Delete()`
* `ExtendDiagram()`
* `Overwrite()`
* `RemoveFlag()`
* `RemoveFlags()`
* `SaveLayout()`
* `Store()`
* `Update()`

The same restrictions also apply to `DiagramManager.CreateNetworkDiagram()`.

<a id="diagram-layers"></a>
## Pro Integration - Diagram Layers

The [`DiagramLayer`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic18718.html) class represents a network diagram layer in a network diagram window (a kind of map). This class resides in a mapping rather than a geodatabase namespace, `ArcGIS.Desktop.Mapping`.

The [`GetNetworkDiagram()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic18723.html) method returns the `NetworkDiagram` class displayed by this window.

The [`ConsistencyState`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic18724.html) property returns the consistency state of the diagram. The possible values are `DiagramIsConsistent`, `DiagramNotConsistentWithTopology`, and `DiagramHasDirtyFeatures`.

The `DiagramLayer` class inherits from `CompositeLayer`.

The following code snippet shows how to take a network diagram and open a network diagram window that corresponds to it:

```C#
// Create a diagram layer from a NetworkDiagram (myDiagram)
DiagramLayer diagramLayer = await QueuedTask.Run<DiagramLayer>(() =>
{
  // Create the diagram map
  var newMap = MapFactory.Instance.CreateMap(myDiagram.Name, ArcGIS.Core.CIM.MapType.NetworkDiagram, MapViewingMode.Map);
  if (newMap == null)
    return null;

  // Open the diagram map
  var mapPane = ArcGIS.Desktop.Core.ProApp.Panes.CreateMapPaneAsync(newMap, MapViewingMode.Map);
  if (mapPane == null)
    return null;

  //Add the diagram to the map
  return newMap.AddDiagramLayer(myDiagram);
});
```

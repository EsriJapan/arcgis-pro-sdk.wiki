
This concepts document covers the data considerations for the three types of 3D Analyst data - TIN, Terrain and LAS.  All API objects are based in the ArcGIS.Core.Data.Analyst3D namespace.  For reference information relevant to layers for these data types, refer to [ProConcepts 3D Analyst Layers](ProConcepts-3D-Analyst-Layers). 

```text
Language:      C#
Subject:       Geodatabase
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

##### In this topic

* [TIN](#tin)
    * [Working with TIN data](#working-with-tin-data)
    * [TIN elements](#tin-elements)
    * [Accessing TIN elements](#accessing-tin-elements)
    * [Editing TIN elements](#editing-tin-elements)
* [Terrain](#terrain)
    * [Working with Terrain data](#working-with-terrain-data)
* [LAS Dataset](#las-dataset)
    * [Working with LAS data](#working-with-las-data)
    * [LAS Points](#las-points)
    * [Accessing LAS Points](#accessing-las-points)

## TIN

A triangular irregular network (TIN) is a form of vector-based digital geographic data that represents continuous surfaces such as terrain elevation or temperature gradients and is constructed by triangulating a set of nodes (points). The nodes are connected by a series of edges to form a network of contiguous, nonoverlapping triangles. Because TIN nodes can be placed irregularly over a surface, TINs can have higher resolution in areas where a surface is highly variable or where more detail is desired and a lower resolution in areas that are less variable. The edges in a TIN can be used to capture the position of linear features that play an important role in the surface, such as a ridge line or stream course.  

TINs are based on a [Delaunay triangulation](https://doc.esri.com/en/arcgis-pro/latest/help/data/tin/tin-in-arcgis-pro.html) or constrained Delaunay. Delaunay conforming triangulations are recommended over constrained triangulations. This is because the resulting TINs are likely to contain fewer long, skinny triangles, which are undesirable for surface analysis.

Here are some explanations of commonly used terms found when working with TINs. 
* **Super nodes** - When a TIN is initially constructed it contains four generated points that reside far outside the declared data extent.  These are connected into two triangles and this initial triangulation is what the data is added to.  The four generated points are referred to as super nodes. 
* **Super node extent** - The super node extent is the minimum bounding rectangle that surrounds the 4 super nodes.
* **“inside”, “outside”** - TIN elements can be classified as “inside” or “outside” the TIN.  When TINs are initially built the only elements that are "outside" are the four super nodes and their incident edges and triangles.  If clip or erase polygons are added to a TIN, they further modify what is considered to be "inside" or "outside”.
* **Data area** - This is the area that defines the boundary between the “inside” and “outside” elements. It is also known as the interpolation zone. When TIN’s are initially built from points the data area is a convex hull that surrounds all the user entered data.  If clip or erase polygons exist or are added to the TIN, then the data area will be modified and defined as a multipart polygon with the clipped or erased elements being excluded.

Super nodes and their associated  edges and triangles are not typically displayed as they are outside the TIN's data area. 

In the pictures below, the super nodes have been added to the overlay and are displayed as bright green circles, the super node extent is the area denoted by the red border and the data area is denoted by the black border.  In the second image you can see that the TIN's data area has a hole; an area has been cut from the TIN.  The purple lines inside the hole denote "outside" edges and triangles whereas the other elements are "inside". 

![TIN data](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_3DAnalystData/TIN_Definitions.png "TIN data")


### Working with TIN data
A TIN is stored as a series of standalone files on disk.  You access a TIN workspace via the `FileSystemDatastore` and `FileSystemConnectionPath` objects using a datastore type of `FileSystemDatastoreType.Tin`.  

```cs
  await ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
  {
    string path = @"d:\Data\Tin";
    var fileConnection = new FileSystemConnectionPath(new Uri(path), FileSystemDatastoreType.Tin);

    using (FileSystemDatastore dataStore = new FileSystemDatastore(fileConnection))
    {
    }
  });
```

Once you have connected to the TIN workspace you can open the [TinDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17845.html) via the `OpenDataset` method on the FIleSystemDatastore.  Or obtain the [TinDatasetDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17882.html) via the `GetDefinition` method. 

```cs
  await ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
  {
    string path = @"d:\Data\Tin";
    var fileConnection = new FileSystemConnectionPath(new Uri(path), FileSystemDatastoreType.Tin);

    using (FileSystemDatastore dataStore = new FileSystemDatastore(fileConnection))
    {
      // TIN is in a folder at d:\Data\Tin\TinDataset

      string dsName = "TinDataset";

      using (var dataset = dataStore.OpenDataset<ArcGIS.Core.Data.Analyst3D.TinDataset>(dsName))
      {

      }

      using (var def = dataStore.GetDefinition<ArcGIS.Core.Data.Analyst3D.TinDatasetDefinition>(dsName))
      {

      }
    }
  });
```

The `TinDataset` and `TinDatasetDefinition` objects provide you with access to the spatial reference via the [TinDatasetDefinition.GetSpatialReference](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17901.html) method, extent via [TinDatasetDefinition.GetExtent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17892.html) and other dataset related information such as the TIN version ([GetVersion](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17867.html)) and whether the TIN is defined using the Constrained Delaunay triangulation technique. ([UsesConstrainedDelaunay](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17878.html)). 

As mentioned above, TIN elements can be classified as “inside” or “outside”.   The area that defines the boundary between these “inside” and “outside” elements is the interpolation zone or "data area" and can be obtained via the [GetDataArea](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17847.html) method. Obtain the "inside" and "outside" node, edge and triangle counts using [GetNodeCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17858.html), [GetOutsideNodeCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17860.html), [GetEdgeCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17850.html), [GetOutsideEdgeCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17859.html), [GetTriangleCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17865.html), [GetOutsideTriangleCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17861.html) methods.

Use the [GetSuperNodeExtent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17862.html) method to obtain the full extent of the TIN including the super nodes.   

```cs
  // get the super node extent
  var superNodeExtent = tinDataset.GetSuperNodeExtent();
  // get the data area
  var dataArea = tinDataset.GetDataArea();

  // get inside and outside node counts
  var nodeCount = tinDataset.GetNodeCount();
  var outsideNodeCount = tinDataset.GetOusideNodeCount();
```

### TIN elements
A TIN consists of 3 different element types:  
 * **Nodes** are represented by the [TinNode](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18128.html) class
 * **Edges** represented by the [TinEdge](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17920.html) class
 * **Triangles** are represented by the [TinTriangle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18312.html) class.  

Each of these three classes inherit from the base [TinElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18082.html) class.  Each element has an [ElementType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18110.html), a [NodeCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18116.html) and an [Index](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18112.html).  If known, the Index can be used to retrieve the given element (see [Accessing TIN Elements](ProConcepts-3D-Analyst-Data#accessing-tin-elements)).  Each element also knows whether it is "inside" or "outside"  via its [IsInsideDataArea](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18114.html) property. 

**Nodes** store the x, y, z values.  The `TinNode` class provides methods to retrieve these coordinates via the [Coordinate2D](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18238.html), [Coordinate3D](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18240.html) or [ToMapPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18229.html) methods.  Other class methods provide functionalities that include finding nodes that are connected to the current node ([GetAdjacentNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18132.html) or [GetAdjacentNodeIndices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18131.html)), finding the edges that share this node ([GetIncidentEdges](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18196.html) or [GetIncidentEdgeIndices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18152.html)), or finding the triangles that reference the node ([GetIncidentTriangles](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18221.html) or [GetIncidentTriangleIndices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18202.html)).

**Edges** are comprised of two nodes.  Use the `TinEdge` [Nodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18013.html) property to obtain the two nodes.  Represent the edge as a polyline using the [ToPolyline](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17971.html) method. The [EdgeType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17974.html) property determines the edge classification and how it is used in the triangulation. Edges can be regular, hard or soft; a hard edge is one that represents an abrupt transition in slope values whereas soft edges represent a gradual transition in slope values. Regular edges are produced by the triangulation algorithm.

Navigate the TIN structure to find neighboring edges using other class methods such as [GetNeighbor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31723.html), [GetNextCounterClockwiseEdge](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17938.html), [GetNextClockwiseEdge](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17931.html), [GetNextEdgeInTriangle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17947.html) or [GetPreviousEdgeInTriangle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17954.html). Obtain the triangles for an edge using the [LeftTriangle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17983.html) and [RightTriangle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18022.html) methods. 

**Triangles** are comprised of 3 nodes and 3 edges oriented in a clockwise direction.   Use the [Nodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18336.html) and [Edges](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18327.html) properties on a `TinTriangle` instance to retrieve these elements.  The geometry of a triangle can be obtained using the [ToPolygon](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18322.html) method.   Other key attributes of a triangle can be retrieved using the [Aspect](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18326.html), [Intensity](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18330.html) and [Slope](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18337.html) properties.  

Find adjacent triangles using [GetAdjacentTriangles](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18315.html) or [GetAdjacentTriangleIndices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18314.html).  Other useful methods are [GetCentroid](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18316.html), [GetCircumCircle](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18317.html) and [GetNormal](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18318.html).

### Accessing TIN elements

**Using Element Index**

You can retrieve specific elements from the TIN using the element’s index; note: the base index for TIN elements is **1** (not '0' zero). [GetNodeByIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17857.html), [GetEdgeByIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17849.html), [GetTriangleByIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17863.html) provide these functionalities and are available on the `TinDataset` object.  

```cs
  using (ArcGIS.Core.Data.Analyst3D.TinNode node = tinDataset.GetNodeByIndex(23))
  {
    var mapPoint = node.ToMapPoint();

    // get adjacent nodes index
    var nodeIndices = node.GetAdjacentNodesIndices();

    // get incident edges indexes
    var edgeIndices = node.GetIncidentEdgeIndices();
  }

  using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = tinDataset.GetEdgeByIndex(45))
  {
    var edgeShape = edge.ToPolyline();
    var edgeType = edge.EdgeType;

    // get left, right triangles
    var right = edge.RightTriangle;
    var left = edge.LeftTriangle;

    var nodes = edge.Nodes;
  }

  using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = tinDataset.GetTriangleByIndex(22))
  {
    var triangleShape = triangle.ToPolygon();
    var aspect = triangle.Aspect;
    var slope = triangle.Slope;
  }
```

**Using MapPoint**

Alternatively if you have a `mapPoint` (e.g. through an identify action on the map or otherwise) you can use the [GetNearestNode](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17856.html), [GetNearestEdge](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17855.html) or [GetTriangleByPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17864.html) methods to retrieve the required / nearest elements.  

Other methods that also take a MapPoint geometry allow you to find its natural neighbors (the nodes it would connect with to form triangles if the point were inserted into the triangulation) via [GetNaturalNeighbors](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17854.html),   Or triangles whose circumscribed circle contains the point with [GetTriangleNeighborhood](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17866.html).

```cs
  // get nearest node, edge, triangle to an identifyPoint
  using (var nearestNode = tinDataset.GetNearestNode(identifyPoint))
  {
  }

  using (var nearestEdge = tinDataset.GetNearestEdge(identifyPoint))
  {
  }
  
  using (var triangle = tinDataset.GetTriangleByPoint(identifyPoint))
  {

  }
```

**Using a Filter**

You can also search the `TinDataest` for elements using the [TinDataset.SearchNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17875.html), [TinDataset.SearchEdges](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17874.html) and [TinDataset.SearchTriangles](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17876.html) methods. They use a pattern similar to how you would search a feature class for features.  These methods return a [TinNodeCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18261.html), [TinEdgeCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18032.html) and [TinTriangleCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18341.html) respectively to iterate through the search results. Each of the search methods takes a TIN element filter object as a parameter. For example to search for nodes use the SearchNodes method with a [TinNodeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18274.html); to search for edges use the SearchEdges method with a [TinEdgeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18045.html); and to search for triangles use the SearchTriangles method with a [TinTriangleFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18348.html).    


Here are some simple snippets showing the searching pattern. As a convenience you can also pass `null` as the filter parameter; meaning that you will be searching with the default filter. **The default filter behavior is to use the TIN’s data extent to find all elements in that extent.** 

```cs 
  // search for nodes
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(null))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {

      }
    }
  }

  // search for nodes
  ArcGIS.Core.Data.Analyst3D.TinNodeFilter nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {

      }
    }
  }
```
```cs
  // search for edges
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(null))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {

      }
    }
  }

  // search for edges
  ArcGIS.Core.Data.Analyst3D.TinEdgeFilter edgeFilter = new ArcGIS.Core.Data.Analyst3D.TinEdgeFilter();
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(edgeFilter))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {

      }
    }
  }
```

```cs
  // search for triangles
  using (ArcGIS.Core.Data.Analyst3D.TinTriangleCursor triangleCursor = tinDataset.SearchTriangles(null))
  {
    while (triangleCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = triangleCursor.Current)
      {

      }
    }
  }

  // search for triangles
  ArcGIS.Core.Data.Analyst3D.TinTriangleFilter triangleFilter = new ArcGIS.Core.Data.Analyst3D.TinTriangleFilter();
  using (ArcGIS.Core.Data.Analyst3D.TinTriangleCursor triangleCursor = tinDataset.SearchTriangles(triangleFilter))
  {
    while (triangleCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = triangleCursor.Current)
      {

      }
    }
  }
```

As mentioned, the default filter behavior is to use the TIN’s data extent to find all elements in that extent. The filter objects have properties that allow you to change this behavior.  Use the [FilterEnvelope](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html) property to set an alternative extent to search.  Use a combination of [FilterType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18126.html) and [DataElementsOnly](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18121.html) to alter the category of elements returned by the search.  The following table describes these combinations.

<table>
	<tr>
		<th width ="24%"></th><th width="38%">DataElementsOnly = true</th><th width="38%">DataElementsOnly = false</th>
	</tr>
         <tr>
		<td>FilterType = All</td><td>Find all "inside" elements in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a>.  <BR><BR>This will NOT include super nodes or "outside" elements.</td><td>Find all elements in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a>.  <BR><BR>This could include super nodes or "outside" elements depending on the extent.</td>
	</tr>
         <tr>
		<td>FilterType = InsideTin</td><td>Find all "inside" elements in the TIN in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a> except super nodes.  <BR><BR>This will NOT include super nodes or "outside" elements.</td><td>Find all elements in the TIN in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a> except super nodes.  <BR><BR>This could include "outside" elements depending on the extent.</td>
	</tr>
         <tr>
		<td>FilterType = InsideDataArea</td><td>Find all elements in the TIN's data area that are in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a>.  <BR><BR>Elements that are in the TIN’s data area are by definition classified as “Inside” so the DataElementsOnly property has no effect.  <BR><BR>This will NOT include super nodes or "outside" elements.</td><td>Find all elements in the TIN's data area that are in the <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18122.html">FilterEnvelope</a>. <BR><BR>Elements that are in the TIN’s data area are by definition classified as “Inside” so the DataElementsOnly property has no effect.   <BR><BR>This will NOT include super nodes or "outside" elements.</td>
	</tr>
</table>
*** Default values are FilterType = All, DataElementsOnly = false, FilterEnvelope = null  (meaning using the TIN's data area). 
<br>
<br>

Here are some examples which illustrate the `DataElementsOnly` property.   Consider the following where a region has been cut from the TIN introducing an "outside" area.  The purple colored edges are "outside", the blue colored edges are "hard" edges; that is they represent a breakline.   

![TIN searching](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_3DAnalystData/TIN_Searching.png "TIN searching")

Using the following code snippet the following counts are obtained. 
- nodeCountInside = 8; nodeCountAll  = 8
- edgeCountInside = 26; edgeCountAll = 31
- triCountInside = 18; triCountAll = 24

```cs 
  var nodeCountInside = 0;
  // search "inside" nodes within an extent
  ArcGIS.Core.Data.Analyst3D.TinNodeFilter nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterEnvelope = bookmarkExtent;
  nodeFilter.DataElementsOnly = true;
  //nodeFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.All;  //All is the default so no need to set
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {
        nodeCountInside++;
      }
    }
  }

  int nodeCountAll = 0;
  // search for all nodes within an extent
  //   this will include "outside" and superNodes depending upon the envelope 
  ArcGIS.Core.Data.Analyst3D.TinNodeFilter nodeFilterAll = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilterAll.FilterEnvelope = bookmarkExtent;
  nodeFilterAll.DataElementsOnly = false;
  //nodeFilterAll.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.All;//All is the default so no need to set
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilterAll))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {
        nodeCountAll++;
      }
    }
  }

  var edgeCountInside = 0;
  // search "inside" edges within an extent
  ArcGIS.Core.Data.Analyst3D.TinEdgeFilter edgeFilter = new ArcGIS.Core.Data.Analyst3D.TinEdgeFilter();
  edgeFilter.FilterEnvelope = bookmarkExtent;
  edgeFilter.DataElementsOnly = true;
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(edgeFilter))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {
        edgeCountInside++;
      }
    }
  }

  int edgeCountAll = 0;
  // search all edges within an extent
  // this could include outside or edges attached to super nodes depending upon the extent
  ArcGIS.Core.Data.Analyst3D.TinEdgeFilter edgeFilterAll = new ArcGIS.Core.Data.Analyst3D.TinEdgeFilter();
  edgeFilterAll.FilterEnvelope = bookmarkExtent;
  edgeFilterAll.DataElementsOnly = false;
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(edgeFilterAll))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {
        edgeCountAll++;
      }
    }
  }

  int triCountInside = 0;
  // search "inside" triangles within an extent
  ArcGIS.Core.Data.Analyst3D.TinTriangleFilter triangleFilter = 
                                                  new ArcGIS.Core.Data.Analyst3D.TinTriangleFilter();
  triangleFilter.FilterEnvelope = bookmarkExtent;
  triangleFilter.DataElementsOnly = true;
  using (ArcGIS.Core.Data.Analyst3D.TinTriangleCursor triangleCursor = tinDataset.SearchTriangles(triangleFilter))
  {
    while (triangleCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = triangleCursor.Current)
      {
        triCountInside++;
      }
    }
  }

  int triCountAll = 0;
  // search all triangles within an extent
  //    this could include outside or triangles attached to super nodes depending upon the extent
  var triangleFilterAll = new ArcGIS.Core.Data.Analyst3D.TinTriangleFilter();
  triangleFilterAll.FilterEnvelope = bookmarkExtent;
  triangleFilterAll.DataElementsOnly = false;
  using (ArcGIS.Core.Data.Analyst3D.TinTriangleCursor triangleCursor = 
                                          tinDataset.SearchTriangles(triangleFilterAll))
  {
    while (triangleCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = triangleCursor.Current)
      {
        triCountAll++;
      }
    }
  }
```

The following code snippet produces the same inside counts; note the setting of the FilterType to `TinFilterType.InsideDataArea` instead of the previously default of `TinFilterType.All`. The `DataElementsOnly` flag is ignored when using this filter type. 

```cs
  var nodeCountInside = 0;
  // search nodes inside data area within an extent
  ArcGIS.Core.Data.Analyst3D.TinNodeFilter nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterEnvelope = bookmarkExtent;
  nodeFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.InsideDataArea;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {
        nodeCountInside++;
      }
    }
  }

  var edgeCountInside = 0;
  // search edges inside data area within an extent
  ArcGIS.Core.Data.Analyst3D.TinEdgeFilter edgeFilter = new ArcGIS.Core.Data.Analyst3D.TinEdgeFilter();
  edgeFilter.FilterEnvelope = bookmarkExtent;
  edgeFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.InsideDataArea;
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(edgeFilter))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {
        edgeCountInside++;
      }
    }
  }

  int triCountInside = 0;
  // search triangles inside data area within an extent
  ArcGIS.Core.Data.Analyst3D.TinTriangleFilter triangleFilter = new ArcGIS.Core.Data.Analyst3D.TinTriangleFilter();
  triangleFilter.FilterEnvelope = bookmarkExtent;
  triangleFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.InsideDataArea;
  using (ArcGIS.Core.Data.Analyst3D.TinTriangleCursor triangleCursor = tinDataset.SearchTriangles(triangleFilter))
  {
    while (triangleCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinTriangle triangle = triangleCursor.Current)
      {
        triCountInside++;
      }
    }
  }
```

Use the FilterType of `TinFilterType.InsideTin` when the search extent includes some part outside the TIN's data area and you wish to exclude super nodes and their incident edges or triangles from the search. 


```cs 
  // search all nodes in the TIN in the extent
  //   this will include "outside" nodes depending upon the envelope 
  //   it will not include super nodes even if the envelope encompasses part of the superNode extent
  var nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.InsideTin;
  nodeFilter.FilterEnvelope = envelope;
  nodeFilter.DataElementsOnly = false;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {

      }
    }
  }
```

The `TinNodeFilter` has an additional property [SuperNode](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18310.html) allowing you to specifically search for the super nodes.  Remember to set the `FilterEnvelope` to the super node extent and `DataElementsOnly` to false, 

```cs 
  // search for super nodes only
  var nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterEnvelope = tinDataset.GetSuperNodeExtent();
  nodeFilter.DataElementsOnly = false;
  nodeFilter.SuperNode = true;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinDataset.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {

      }
    }
  }
```

If you wish to search by edge type, use the `TinEdgeFilter` with the following properties [FilterByEdgeType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18072.html) and [EdgeType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18064.html). 


```cs
  // search for hard edges in the TIN
  var edgeFilter = new ArcGIS.Core.Data.Analyst3D.TinEdgeFilter();
  edgeFilter.FilterByEdgeType = true;
  edgeFilter.EdgeType = ArcGIS.Core.Data.Analyst3D.TinEdgeType.HardEdge;
  using (ArcGIS.Core.Data.Analyst3D.TinEdgeCursor edgeCursor = tinDataset.SearchEdges(edgeFilter))
  {
    while (edgeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinEdge edge = edgeCursor.Current)
      {

      }
    }
  }
```

### Editing TIN elements
You can create a new TIN and edit TIN elements by using the [TinEditor class](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31725.html).

#### Creating an instance of `TinEditor` 

##### Using an existing TIN on disk
The constructor takes a [TinDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17845.html) as an input parameter. The new `TinEditor` will be ready to make edits, i.e. it will be in edit mode. See [Working with TIN data](ProConcepts-3D-Analyst-Data#working-with-tin-data) for instructions to open a `TinDataset`.  

```cs
TinEditor editor = new TinEditor(tinDataset);
bool isInEditMode = editor.IsInEditMode;  // isInEditMode = true
```

Note that after you have made edits, if you call [SaveEdits](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31749.html), then the original TIN will be modified. If you want to preserve the original TIN, call [SaveAs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31748.html) instead.

##### Using the extent of the data

If you are creating a new TIN, you can use the `TinEditor` constructor that takes an [Envelope](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8071.html) as input. The envelope is the intended 2-dimensional domain of the TIN. Data subsequently added to the TIN should fall within this extent. If the envelope has a spatial reference, it will be copied and assigned to the TIN. The newly created `TinEditor` will be ready to make edits, i.e. it will be in edit mode.

Four software synthesized nodes (called super nodes) will be used to form an initial triangulation. These will be positioned outside the declared extent. You should be fairly accurate with the extent so the positions of the super nodes is estimated correctly. Providing an unnecessarily large extent would result in the nodes being placed farther away than necessary from the data which can hurt performance and increase the likelihood of precision related issues.

```cs
Envelope envelope = EnvelopeBuilderEx.CreateEnvelope(0, 0, 1000, 1000, SpatialReferenceBuilderEx.CreateSpatialReference(54004));
TinEditor tinEditor = new TinEditor(envelope);
bool isInEditMode = TinEditor.IsInEditMode;  // isInEditMode = true
```

##### Using a feature class

If you are creating a new `TinEditor`, you can use a feature class as input. The newly created `TinEditor` will be ready to make edits, i.e. it will be in edit mode. See [TinEditor.CreateFromFeatureClass](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31742.html).

In this example, we use the geometry z-value for the height. The query filter is null, so all geometries will be added to the TIN. The tag field parameter is null which means no tag values will be added. Since the `TinSurfaceType` is `MassPoint`, the vertices of the geometries will be added as nodes.
```cs
Field heightField = featureClass.GetDefinition().GetFields().First(f => f.FieldType == FieldType.Geometry);
tinEditor = TinEditor.CreateFromFeatureClass(featureClass, null, heightField, null, TinSurfaceType.MassPoint);
```

Here, the feature class has a numeric field used for height, the object id field is used for tag values, and a query filter is used to add specific geometries to the new TIN. Since the `TinSurfaceType` is `HardLine`, the segments of the multipart geometries will be added as edges.
```cs
var fields = featureClass.GetDefinition().GetFields();
Field heightField = featureClass.GetDefinition().GetFields().First(f => f.Name == "Height");
Field tagField = fields.First(f => f.FieldType == FieldType.OID);
QueryFilter filter = new QueryFilter()
{
  ObjectIDs = new List<long> { 2, 6, 7, 8, 9, 10, 14, 17, 21, 22 }
};

TinEditor tinEditor = TinEditor.CreateFromFeatureClass(featureClass, filter, heightField, tagField, TinSurfaceType.HardLine);
```
 
#### Adding geometries to a TIN
There are several methods to add geometries to a TIN. If the name of a method ends with "Z", then the `HasZ` property of the input geometry or geometries  must be set to true. If the name of a method doesn't end with "Z", then the z-value for the added geometry or geometries is an input parameter. 

[AddGeometry](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31731.html) and [AddGeometryZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31732.html) can be used to add any geometry type. There is also a convenience method, [AddPointZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31737.html), to add a 3D point as a node. To add multiple points at once, you can use [AddMassPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31733.html), [AddMassPointsZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31735.html) with a group of [Coordinate3D](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15610.html) structures, or [AddMassPointsZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31736.html) with a group of [MapPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8402.html). 

[AddPolylines](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31740.html) and [AddPolylinesZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31741.html) can be used to add multiple polylines at once, while [AddPolygons](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31738.html) and [AddPolygonsZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31739.html) can be used to add multiple polygons at once. 

To add geometries from a feature class, use [AddFromFeatureClass](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31730.html).

#### Saving TIN edits
Once you have made your edits, you can save your edits so far and keep editing, you can save your edits and stop editing, or you can discard your edits and stop editing. Note, that once you have saved your edits they cannot be undone. 

To save your edits and keep editing, call either [SaveEdits](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31749.html) or [SaveAs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31748.html). `SaveEdits` persists all edits back to the current TIN. If the TIN does not exist on disk, you must use `SaveAs` the first time you save your edits. If the TIN does exist on disk and you want to preserve the original TIN, you can either make a copy of the TIN folder or save edits to a copy by using `SaveAs`. If you use the `SaveAs` method, then the tin editor will be pointed at the new TIN.

To stop editing, call [StopEditing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31760.html) which takes a bool argument, `saveEdits`, indicating whether edits should be committed to disk or discarded. If `saveEdits` is true, and the TIN is new and has not yet been saved to disk, call `SaveAs` first, then call `StopEditing`. 

To start editing again, call [StartEditing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31759.html).

Here's a complete example of editing a TIN.

```cs
  // Create an instance of TinEditor from an existing TinDataset
  tinEditor = new TinEditor(tinDataset);
  int numNodes = tinDataset.GetNodeCount();  // numNodes = 10

  // add an additional point with Z. Set a tagValue of 7
  tinEditor.AddPointZ(pointZ, 7);

  // Calling SaveEdits modifies the existing TIN
  tinEditor.SaveEdits();
  numNodes = tinDataset.GetNodeCount();  // numNodes = 11

  // add a set of points w a tagValue of 10 and a zValue of 112.5
  tinEditor.AddMassPoints(points, 10, 112.5);

  // Calling SaveAs creates a new TIN on disk, and 
  // the tin editor points to the new TIN.
  string tinPath2 = "C:\\Tin2";
  tinEditor.SaveAs(tinPath2, true);

  // stop editing
  tinEditor.StopEditing(true);

  // open the saved TIN
  TinDataset tinDataset2 = OpenTin(tinPath2); 
  numNodes = tinDataset2.GetNodeCount(); // numNodes = 31

  // The edits still show up in the original TIN while it is in memory, but if you open it
  // again you will see that it only has the edits that were saved before SaveAs was called.
  numNodes = tinDataset.GetNodeCount(); // numNodes = 31

  // force an open to obtain the correct node count
  tinDataset = OpenTin(tinPath);
  numNodes = tinDataset.GetNodeCount(); // numNodes = 11
```

## Terrain
A terrain dataset is a multiresolution, TIN-based surface. That is, it has a series of TINs, each of which is used within a specific map scale range. A coarse-grained TIN is used at larger map extents (such as when you are zoomed out to the entire study area). More surface points and increasing levels of detail are used as you zoom in and focus on larger map scales and specific map extents.  Terrains reside in the geodatabase inside feature datasets with the features used to construct them. The measurements are typically made from LiDAR, sonar, and photogrammetric sources.

Terrains use pyramids to represent the multiple levels of resolution. Pyramid levels take advantage of the fact that accuracy requirements diminish with scale. For each successive pyramid level, fewer measurements are used, and the accuracy requirements necessary to display the surface drops accordingly. The original source measurements are still used in coarser pyramids, but there are fewer of them. Essentially, the pyramid levels are used as a form of scale-dependent generalization that are used to improve efficiencies. 

### Working with Terrain data
Since a terrain exists in a geodatabase, you can access the terrain using the standard way to connect to a geodatabase in the Pro SDK.  That is, in the case of a file geodatabase use the `FileGeodatabaseConnectionPath` and `Geodatabase` objects to open a connection.  Once you have connected to the data source use the [OpenDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic7103.html) method to open and retrieve the [Terrain](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17783.html).  The [TerrainDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17813.html) can also be obtained via the "standard" [GetDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic7095.html) method (on the data store).

Here's a snippet showing how to retrieve the `Terrain` and `TerrainDefinition` objects.

```cs
  await ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
  {
    string path = @"d:\Data\Terrain\filegdb_Containing_A_Terrain.gdb";
    var fileConnection = new FileGeodatabaseConnectionPath(new Uri(path));

    using (Geodatabase gdb = new Geodatabase(fileConnection))
    {
      string dsName = "nameOfTerrain";

      using (var terrain = gdb.OpenDataset<ArcGIS.Core.Data.Analyst3D.Terrain>(dsName))
      {
      }
      
      using (var terrainDef = dataStore.GetDefinition<ArcGIS.Core.Data.Analyst3D.TerrainDefinition>(dsName))
      {
      }
    }
  });
```

Once you have the `Terrain` object, you can use the [GetFeatureDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17789.html) method to obtain the parent feature dataset and the [GetDataSources](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17786.html) method to obtain information about the participating feature classes. The return value of GetDataSources is a read-only list of [TerrainDataSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17801.html)s. A TerrainDataSource class encapsulates the names of the data sources along with information about how the features are used to define the surface through a range of scales.  

```cs
  IReadOnlyList<ArcGIS.Core.Data.Analyst3D.TerrainDataSource> dataSources = terrain.GetDataSources();
  foreach (var ds in dataSources)
  {
    var dsName = ds.DataSourceName;
    var surfaceType = ds.SurfaceType;
    var maxResolution = ds.MaximumResolution;
    var minResolution = ds.MinimumResolution;
  }
```

Pyramid level information can be obtained with the [GetPyramidLevels](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17792.html) method. It returns a set of [TerrainPyrramidLevel](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17824.html). TerrainPyrramidLevel provides the [Resolution](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17828.html) and [MaximumScale](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17827.html) which defines the amount of detail represented by the level and the display scale at which the level becomes active. 

```cs
  IReadOnlyList<ArcGIS.Core.Data.Analyst3D.TerrainPyramidLevel> pyramidLevels = terrain.GetPyramidLevels();
  foreach (var pyramidLevel in pyramidLevels)
  {
    var resolution = pyramidLevel.Resolution;
    var maxScale = pyramidLevel.MaximumScale;
  }
```

There are two different types of pyramiding algorithms.  These are represented by the [TerrainPyramidType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18352.html) enumeration.  Determine the pyramid type of the terrain with [GetPyramidType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17817.html) from the `TerrainDefinition`.  Find the pyramid properties using [GetPyramidWindowSizeProperties](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17818.html). 

```cs
  TerrainPyramidType pyramidType = terrainDefinition.GetPyramidType();
  TerrainWindowSizeProperties  properties = terrainDefinition.GetPyramidWindowSizeProperties();
  var method = properties.Method;
  var zThreshold = properties.ZThreshold;
  var zThresholdStrategy = properties.ZThresholdStrategy;
```

## LAS Dataset
A LAS file is an industry-standard binary format for storing airborne LiDAR data. ArcGIS Pro can use LAS files directly, but often these come as a collection of adjacent files. To work with a collection of LAS files, a LAS dataset (.lasd) is created which references one or more LAS files on disk, as well as optional surface constraint features that define various surface characteristics. The LAS dataset allows you to examine the LAS files and inspect the aerial coverage of the LiDAR data contained in the LAS files as well.   Note that Optimized LAS (.ZLAS) files are also supported by the LAS dataset. 

### Working with LAS data
The LAS dataset is a stand alone file that resides in a folder.  You access a LAS via the `FileSystemDatastore` and `FileSystemConnectionPath` objects using a datastore type of `FileSystemDatastoreType.LasDataset`.  

```cs
  await ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
  {
    string path = @"d:\Data\LASDataset";
    var fileConnection = new FileSystemConnectionPath(new Uri(path), FileSystemDatastoreType.LasDataset);

    using (FileSystemDatastore dataStore = new FileSystemDatastore(fileConnection))
    {
    }
  });
```

Once connected to the LAS file-system data source, open the [LasDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17638.html) using the standard `OpenDataset` method. You can also access the [LasDatasetDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17707.html) with the `GetDefinition` method. 

```cs
  await ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
  {
    string path = @"d:\Data\LASDataset";
    var fileConnection = new FileSystemConnectionPath(new Uri(path), FileSystemDatastoreType.LasDataset);

    using (FileSystemDatastore dataStore = new FileSystemDatastore(fileConnection))
    {
      string name = "somedataset.lasd";      // can specify with or without the .lasd extension

      using (ArcGIS.Core.Data.Analyst3D.LasDataset dataset = 
                                       dataStore.OpenDataset<ArcGIS.Core.Data.Analyst3D.LasDataset>(name))
      {

      }

      using (ArcGIS.Core.Data.Analyst3D.LasDatasetDefinition def = 
                            dataStore.GetDefinition<ArcGIS.Core.Data.Analyst3D.LasDatasetDefinition>(name))
      {

      }
    }
  });
```

The `LasDataset` object gives you access to the information about the individual LAS or ZLAS files in the dataset.  Use the [GetFileCounts](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17646.html) method to obtain the count of each type of file. And [GetFiles](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17648.html) to obtain the collection of files that are referenced by the LAS dataset.  Individual file information is encapsulated in a [LasFile](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17720.html) class that has [FileName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17722.html), [FilePath](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17723.html), [MajorVersion](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17724.html), [MinorVersion](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17725.html), [PointCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17726.html) and [ZMin](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17729.html) and [ZMax](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17728.html) properties. 

```cs
  var (lasFileCount, zLasFileCount) = lasDataset.GetFileCounts();
  IReadOnlyList<ArcGIS.Core.Data.Analyst3D.LasFile> fileInfos = lasDataset.GetFiles();
  foreach (ArcGIS.Core.Data.Analyst3D.LasFile fileInfo in fileInfos)
  {
    var path = fileInfo.FilePath;
    var name = fileInfo.FileName;
    var ptCount = fileInfo.PointCount;
    var zMin = fileInfo.ZMin;
    var zMax = fileInfo.ZMax;
  }
```

Surface constraint features that define the LAS surface characteristics can be obtained using the [GetSurfaceConstraints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17695.html) method.  Breaklines, water polygons, or area boundaries are all examples of surface constraints. Each [SurfaceConstraint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17775.html) is defined by it’s [DataSourceName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17777.html), [WorkspacePath](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17781.html), [HeightField](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17778.html) and [SurfaceType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17779.html).  The [SurfaceType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18359.html) defines how the geometry of the surface constraint features are incorporated into the triangulation of the surface. 

```cs
  var constraintCount = lasDataset.GetSurfaceConstraintCount();
  IReadOnlyList<ArcGIS.Core.Data.Analyst3D.SurfaceConstraint> constraints = lasDataset.GetSurfaceConstraints();
  foreach (ArcGIS.Core.Data.Analyst3D.SurfaceConstraint constraint in constraints)
  {
    var dsName = constraint.DataSourceName;
    var wksPath = constraint.WorkspacePath;
    var heightField = constraint.HeightField;
    var surfaceType = constraint.SurfaceType;
  }
```

### LAS Points
Each [LasPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17731.html) contains an x, y, z value.  You can retrieve these coordinates with the [Coordinate2D](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17736.html), [Coordinate3D](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17737.html) or [ToMapPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17733.html) methods.  You identify a point using the [PointID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17747.html) along with the [FileIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17739.html); the index of the LAS file that it resides in.  

Other key attributes of a `LasPoint` are it's classification code, classification flags and return values.  These concepts are explained below. 

**Classification codes:**  
Classification codes are used to define the type of surface, or surfaces, that reflected the lidar pulse. Classification codes follow the American Society for Photogrammetry and Remote Sensing (ASPRS)* for LAS formats 1.1, 1.2, 1.3, and 1.4 and include codes for building, ground, water, vegetation, and so on. The set of classification codes present in a given `LasDataset` can be retrieved via the [LasDataset.GetUniqueClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17699.html) method. Retrieve the point's classification using the [ClassCode](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17735.html) property. 

*The [complete set of available classification codes](https://doc.esri.com/en/arcgis-pro/latest/help/data/las-dataset/storing-lidar-data.html) from ASPRS.

**Return Values**  
When a lidar pulse is emitted from a sensor, it can have multiple return values depending on the nature of the surfaces the pulses encounter. The first returns will typically be associated with the highest objects encountered (eg tops of trees or buildings) and the last returns with the lowest objects encountered (e.g. the ground). 
 
 ![pcl-return-filter.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/pcl-return-filter.png)

Use the [ReturnNumber](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17749.html) and [NumberOfReturns](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17746.html) properties to obtain the information for a LAS point. The return values that can be specified are represented by the [LasReturnType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18351.html) enumeration. Determine the set of return values present in the dataset via the [LasDataset.GetUniqueReturns](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17701.html) method. 

**Classification flags**   
In many cases, when a classification is carried out on lidar data, points can fall into more than one classification category. In these cases, classification flags are specified in the lidar data to provide a secondary description or classification for the points. Classification flag values include Synthetic, key-point, withheld, and overlap (see below). 

The set of flags and their description is as follow:
<table>
<tr><th>Flag</th><th>Notes</th></tr>
<tr><td>Synthetic</td><td>The point was created by a
technique other than LIDAR collection such as
digitized from a photogrammetric stereo model
or by traversing a waveform</td></tr>
<tr><td>Key-point</td><td>The point is considered to be a model key-point and thus generally should not be withheld in a thinning algorithm</td></tr>
<tr><td>Withheld</td><td>The point should not be included in processing (synonymous with Deleted)</td></tr>
<tr><td>Overlap</td><td>The point is within the overlap region of two or more swaths or takes. Setting this bit is not mandatory (unless, of course, it is mandated by a particular delivery
specification) but allows Classification of overlap points to be preserved.</td></tr>
</table>

Determine the classification flags of the `LasPoint` by using the [IsKeyPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17741.html), [IsOverlapPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17742.html), [IsSyntheticPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17743.html) and [IsWithheld](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17744.html) properties. 


### Accessing LAS Points

**Using Point ID**

Retrieve specific elements from the LAS dataset using the [GetPointByID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17656.html) method. The base index for a LAS point is 1, meaning that the first record in a file has a PointID of 1.  Because the LAS Dataset can reference multiple LAS files, more than one point with the specified point ID can be found.  It is also possible to specify an extent to limit the search area.  Alternatively, if you know the specific file that the point resides in, use a different version of the [GetPointByID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17651.html) method that takes the file index as a parameter in addition to the point ID.  

```cs
  // access by ID
  IReadOnlyList<ArcGIS.Core.Data.Analyst3D.LasPoint> pts = lasDataset.GetPointByID(123456);

  // access by ID and envelope
  pts = lasDataset.GetPointByID(123456, envelope);
  ArcGIS.Core.Data.Analyst3D.LasPoint pt = pts.FirstOrDefault();

  // access by ID and file Index
  pt = lasDataset.GetPointByID(2, 123456);

  // get point coordinates
  var coords = pt.Coordinate3D;
  var mapPoint = pt.ToMapPoint();
```


**Using a Filter**

Search the `LasDataset` for points using the [SearchPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17703.html) method which returns a [LasPointCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17757.html). The `SearchPoints` method uses a [LasPointFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17764.html) object to allow you to define a set of parameters to refine the search.  Pass `null` to retrieve all points or create a `LasPointFilter` with a [FilterGeometry](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17768.html) to search (for points) in a specific area.  You can further refine the search by specifying a set of classification codes or return values via the [ClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17767.html) and/or [Returns](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17771.html) properties.  You can also filter by the point classification flags if desired. 

Iterate through the `LasPointCursor` and retrieve the individual `LasPoint` objects with the [MoveNext](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17759.html).  Alternatively if you are processing large numbers of results and interested in only the coordinates or file index and point ID identifiers, use the [MoveNextArray](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27829.html) method with pre-initialized arrays to gain faster performance.   You cannot mix using MoveNext and MoveNextArray within the same search result. 

Here are a few snippets illustrating SearchPoints with different LasPointFilter options: 

```cs
  // search all points
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDataset.SearchPoints(null))
  {
    while (ptCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.LasPoint point = ptCursor.Current)
      {

      }
    }
  }
```

```cs
  // search within an extent
  ArcGIS.Core.Data.Analyst3D.LasPointFilter pointFilter = new ArcGIS.Core.Data.Analyst3D.LasPointFilter();
  pointFilter.FilterGeometry = envelope;
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDataset.SearchPoints(pointFilter))
  {
    while (ptCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.LasPoint point = ptCursor.Current)
      {

      }
    }
  }
```

```cs
  // search within an extent and limited to specific classification codes
  ArcGIS.Core.Data.Analyst3D.LasPointFilter pointFilter = new ArcGIS.Core.Data.Analyst3D.LasPointFilter();
  pointFilter.FilterGeometry = envelope;
  pointFilter.ClassCodes = new List<int> { 4, 5 };
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDataset.SearchPoints(pointFilter))
  {
    while (ptCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.LasPoint point = ptCursor.Current)
      {

      } 
    }
  }
```

And examples using the `MoveNextArray` method.


```cs
  // search all points and process with a set size of array retrieving only coordinates
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDataset.SearchPoints(null))
  {
    int count;
    Coordinate3D[] lasPointsRetrieved = new Coordinate3D[10000];
    while (ptCursor.MoveNextArray(lasPointsRetrieved, null, null, null, out count))
    {
      var points = lasPointsRetrieved.ToList();
      
      // ...
    }
  }
```

```cs
  // search within an extent
  // use MoveNextArray retrieving coordinates, fileIndex and pointIds
  ArcGIS.Core.Data.Analyst3D.LasPointFilter pointFilter = new ArcGIS.Core.Data.Analyst3D.LasPointFilter();
  pointFilter.FilterGeometry = envelope;
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDataset.SearchPoints(pointFilter))
  {
    int count;
    Coordinate3D[] lasPointsRetrieved = new Coordinate3D[50000];
    int[] fileIndexes = new int[50000];
    double[] pointIds = new double[50000];
    while (ptCursor.MoveNextArray(lasPointsRetrieved, null, fileIndexes, pointIds, out count))
    {
      var points = lasPointsRetrieved.ToList();

    }
  }
```


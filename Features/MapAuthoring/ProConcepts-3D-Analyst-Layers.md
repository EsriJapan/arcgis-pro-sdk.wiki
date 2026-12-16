
This concepts document covers the map authoring and analysis considerations for the three types of 3D Analyst data - TIN, Terrain and LAS. It augments the data concepts covered in [ProConcepts 3D Analyst data](ProConcepts-3D-Analyst-Data). Refer to this document for information regarding these data types. 

```text
Language:      C#
Subject:       Map Authoring
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

##### In this topic

* [TIN](#tin)
  * [Rendering TIN data](#rendering-tin-data)
  * [Searching TIN data](#searching-tin-data)
  * [Line of Sight](#line-of-sight)
  * [Interpolation of TIN Data](#interpolation-of-tin-data)
* [Terrain](#terrain)
  * [Rendering Terrain data](#rendering-terrain-data)
  * [Interpolation of Terrain data](#interpolation-of-terrain-data)
* [LAS Dataset](#las-dataset)
  * [Rendering LAS data](#rendering-las-data)
  * [Display Filters](#display-filters)
  * [Active Surface Constraints](#active-surface-constraints)
  * [Elevation Range Filters](#elevation-range-filters)
  * [Searching LAS data](#searching-las-data)
  * [Eye Dome Lighting](#eye-dome-lighting)
  * [Selecting LAS data](#selecting-las-data)
  * [Edit Classification Codes](#edit-classification-codes)

## TIN
The [TinLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19143.html) is the visual representation of a [TinDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17845.html).  Layer creation for TIN layers follows the same general pattern(s) used for other ArcGIS Pro layers. Namely, a local Uri to the layer data source is specified as the argument to `LayerFactory.Instance.Createlayer(Uri dataUri,....)` casting the result to a `TinLayer`:


```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\Tin\TinDataset";
 var uri = new Uri(path);
 
 //Create the layer to the TIN
 var tinLayer = LayerFactory.Instance.CreateLayer(uri, map) as TinLayer;
```

TIN layers can also be created using the `T CreateLayer<T>(LayerCreationParams layerDef, ...)` overload with a [TinLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20612.html) instance as the LayerCreationParams argument. This pattern allows layer configuration options such as visibility, name, and renderers to be specified upfront prior to the layer being added to the map.  

In this example, a TIN layer is created with a user-specified name and visibility of false:

```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\Tin\TinDataset";
 var uri = new Uri(path);

 var createParams = new TinLayerCreationParams(uri);
 createParams.Name = "My TIN Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the TIN
 var tinLayer = LayerFactory.Instance.CreateLayer<TinLayer>(createParams, map);
```

The `TinLayerCreationParams` object has numerous construction overloads including one taking the `TinDataset` object: 

```cs
 //Must be on the QueuedTask.Run()

 var createParams = new TinLayerCreationParams(tinDataset);
 createParams.Name = "My TIN Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the TIN
 var tinLayer = LayerFactory.Instance.CreateLayer<TinLayer>(createParams, map);
```

### Rendering TIN data
Renderers are objects that store symbolization for layers and draw the data based on the stored symbolization rules. A `FeatureLayer` for example has a single renderer which is defined according to the geometry type (point, line, polygon etc) of the data. A `TinLayer`, however, can have many possible visualizations due to the nature of it's data; i.e. it consists of nodes, edges and triangles (for the TIN). As a consequence, the `TinLayer` can have _multiple_ renderers assigned to the layer; with each renderer targeting a different feature surface type. The enumeration  [SurfaceRendererTarget](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19273.html) reflects these different surface targets. You can choose to display just one of the TIN feature types, for example just the edges (using a single renderer); or, you can symbolize each feature type with separate symbology for each (i.e. using one renderer _per_ TIN feature type). 

Creating a renderer for the TIN, however, follows the same pattern as with feature layers, namely:  create a renderer definition, call the `CanCreateRenderer` and `CreateRenderer` methods - which returns a CIM renderer object - in this case a [CIMTinRenderer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic6021.html) object; use the TIN layer `CanSetRenderer` and `SetRenderer` methods to assign the renderer to the correct SurfaceRendererTarget. Renderer definitions for the three types of surface layers (TIN, Terrain and LasDataset) derive from the base class [TinRendererDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19230.html). There are many types of renderer options available - single symbol renderers, class breaks renderers, or unique value renderers.  

Here is a table showing the different types of symbology renderers available and valid for TIN layers along with the appropriate `SurfaceRendererTarget` and `TinRendererDefinition`. 

<table>
	<tr>
		<th width ="24%">Surface Target</th><th width="38%">Renderer Type</th><th width="38%">TinRendererDefinition class</th>
	</tr>
         <tr>
		<td>Points</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19208.html">TinNodeRendererDefinition </a></td>
	</tr>
         <tr>
		<td>Points</td><td>Elevation</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19168.html">TinNodeClassBreaksRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Edges</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19065.html">TinEdgeRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Edges</td><td>Edge Type</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19029.html">TinBreaklineRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Contours</td><td>Contours</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19050.html">TinContourRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19124.html">TinFaceRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface <BR><BR><BR><BR></td><td>Elevation <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  *** <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceElevation</a>)</td>
	</tr>
         <tr>
		<td>Surface <BR><BR><BR><BR></td><td>Slope <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceSlope</a>)</td>
	</tr>
         <tr>
		<td>Surface</td><td>Aspect</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19077.html">TinFaceClassBreaksAspectRendererDefinition</a></td>
	</tr>
</table>

*** This is the default renderer assigned when a layer is created if no renderer definitions are assigned. 

As per the table above, the `TinLayer` can have up to **4** renderers - one for each of the point, edge, contour and surface targets.  The `CanCreateRenderer` and `CanSetRenderer` methods perform validation to ensure that the renderer definitions and renderers are applicable for the given TinLayer and intended surface target. For example `CanSetRenderer`  will return false if you attempt to assign a renderer to the `SurfaceRendererTarget.DirtyArea` on a TinLayer. You must call these methods in your code prior to creating and setting the renderers to ensure you are assigning valid renderers to the appropriate surface targets.  The `CreateRenderer` and `SetRenderer` methods will throw exceptions if invalid combinations are used. 

Here is an example showing how to display the nodes of a TIN using a simple single symbol renderer:

```cs
  var nodeRendererDef = new TinNodeRendererDefinition();
  nodeRendererDef.SymbolTemplate = nodeSymbol.MakeSymbolReference();

  if (tinLayer.CanCreateRenderer(nodeRendererDef))
  {
    CIMTinRenderer renderer = tinLayer.CreateRenderer(nodeRendererDef);
    if (tinLayer.CanSetRenderer(renderer, SurfaceRendererTarget.Points))
      tinLayer.SetRenderer(renderer, SurfaceRendererTarget.Points);
  }
```

You can combine this with a renderer for displaying the surface elevation using an Equal interval class breaks renderer:

```cs
  var elevFaceClassBreaksEqual = new TinFaceClassBreaksRendererDefinition();
  // the default CursorType is Elevation
  // the default ClassificationMethod is EqualInterval
  // accept default breakCount, symbolTemplate, color ramp

  if (tinLayer.CanCreateRenderer(elevFaceClassBreaksEqual))
  {
    CIMTinRenderer renderer = tinLayer.CreateRenderer(elevFaceClassBreaksEqual);
    if (tinLayer.CanSetRenderer(renderer, SurfaceRendererTarget.Surface))
      tinLayer.SetRenderer(renderer, SurfaceRendererTarget.Surface);
  }
```

At this point the layer has 2 renderers attached:

```cs
    IReadOnlyList<CIMTinRenderer> renderers = tinLayer.GetRenderers();
    // renderer count = 2

```

Examples of the different types of TIN renderers can be found in the [3D Analyst Layer](ProSnippets-3D-Analyst-Layers) snippets. 

Obtain the renderers of the TinLayer using the [GetRenderers](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18915.html) method. This returns a readonly list of `CIMTinRenderer`. Alternatively use the [GetRenderersAsDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20741.html) method to obtain the renderers in a dictionary structure according to [SurfaceRendererTarget](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19273.html):

```cs
  //Must be on the QueuedTask.Run()

  // get the renderers as a list
  var renderers = tinLayer.GetRenderers();

  // get the renderers as a dictionary
  Dictionary<SurfaceRendererTarget, CIMTinRenderer> rendererDict = tinLayer.GetRenderersAsDictionary();
  
  // get the edge renderer
  if (rendererDict.ContainsKey(SurfaceRendererTarget.Edges))
    edgeRenderer = rendererDict[SurfaceRendererTarget.Edges];
```

You can also remove a renderer from a specific surface target from the `TinLayer`. 
```cs
  //Must be on the QueuedTask.Run()
  
  tinLayer.RemoveRenderer(SurfaceRendererTarget.Contours);

```

When creating the `TinLayer` with the `TinLayerCreationParams`, the default behavior is to display the surface elevation with an equal interval class breaks renderer (a `TinFaceClassBreaksRendererDefinition`).  Alternatively you can create the initial set of renderers using the [TinLayerCreationParams.RendererDefinitions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20619.html) property.  Here is an example showing a layer being created with a simple node renderer and a natural breaks renderer for the surface: 
 
```cs

    var lcp = new TinLayerCreationParams(tinDataset);
    lcp.Name = "My TIN layer";
    lcp.IsVisible = true;

    // define the node renderer - use defaults
    var nodeRD = new TinNodeRendererDefinition();

    // define the face/surface renderer
    var faceRD = new TinFaceClassBreaksRendererDefinition();
    faceRD.ClassificationMethod = ClassificationMethod.NaturalBreaks;
    // accept default color ramp, breakCount

    // set up the renderer dictionary
    var rendererDict = new Dictionary<SurfaceRendererTarget, TinRendererDefinition>();
    rendererDict.Add(SurfaceRendererTarget.Points, nodeRD);
    rendererDict.Add(SurfaceRendererTarget.Surface, faceRD);

    // assign the dictionary to the creation params
    lcp.RendererDefinitions = rendererDict;

    // create the layer
    var tinLayer = LayerFactory.Instance.CreateLayer<TinLayer>(lcp, MapView.Active.Map);

```

### Searching TIN data
Just as you can search for nodes, edges and triangles on the TinDataset (see [here](ProConcepts-3D-Analyst-Data#accessing-tin-elements)), you can also search for these same elements on the `TinLayer`.  Use 
[SearchNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19159.html), 
[SearchEdges](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19158.html), and
[SearchTriangles](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19163.html) to retrieve the individual elements. 
As there is no display filter or definition query that applies to TIN layers, searching via the layer will produce the same results as searching the TinDataset directly.  Detailed information on the methods, parameters and return cursors is provided in the TIN dataset section [here](ProConcepts-3D-Analyst-Data#accessing-tin-elements). 

Here are some examples of node searching via the layer:
. 
```cs 
  // search all nodes
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinLayer.SearchNodes(null))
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
  // search within an extent
  ArcGIS.Core.Data.Analyst3D.TinNodeFilter nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterEnvelope = envelope;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinLayer.SearchNodes(nodeFilter))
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
  // search all "inside" nodes
  var nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterType = ArcGIS.Core.Data.Analyst3D.TinFilterType.InsideDataArea;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinLayer.SearchNodes(nodeFilter))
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
  // search for super nodes only
  var nodeFilter = new ArcGIS.Core.Data.Analyst3D.TinNodeFilter();
  nodeFilter.FilterEnvelope = tinDataset.GetSuperNodeExtent();
  nodeFilter.SuperNode = true;
  using (ArcGIS.Core.Data.Analyst3D.TinNodeCursor nodeCursor = tinLayer.SearchNodes(nodeFilter))
  {
    while (nodeCursor.MoveNext())
    {
      using (ArcGIS.Core.Data.Analyst3D.TinNode node = nodeCursor.Current)
      {

      }
    }
  }
```

Code examples for edge and triangle searching can be found in the 3D Analyst Data concepts [here](ProConcepts-3D-Analyst-Data#accessing-tin-elements).

### Line of Sight
Line of sight is used to determine if a target is visible from a given observer's viewpoint on or above a surface. And to determine which sections of the surface's profile between the observer and target are visible and not visible from the observer.  Use the [GetLineOfSight](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18914.html) method on the `TinLayer` to perform this type of 3D analysis.  

Note, that this method is not supported with `TerrainLayer` or `LasDatasetLayer` and will throw an `InvalidOperationException` if called with these layer types.  **The method also requires the use of a 3D Analyst license and a [LicenseException](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75951.html) exception will be thrown if one is not available.**

Create a [LineOfSightParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18770.html) instance to specify the [ObserverPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18821.html) and [TargetPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18825.html). If you use a MapTool to generate the observer and target points via a mouse click, be aware that you can, and should, control which surface is used for determining the XYZ location where you clicked. At the bottom of the Contents pane, there is a category named Elevation Surfaces, within which there is a category named Ground. The first (uppermost) item in the Ground category is the surface that will be used to determine the Z value on mouse click. There are different ways of adding a surface to this category; refer to https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/elevation-surfaces.html for details.

During the calculation the elevation of the observer point (let's call it "observerZ") is derived as follows: if you provide a Z-aware (3D) observer point, observerZ will be set to its Z value; if you provide a 2D observer point, then observerZ will be set to the Z value of the surface at the XY of the observer point. The target point's Z value is calculated in the same manner. If you wish to specify height offsets for the points, use the [ObserverHeightOffset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18820.html) or [TargetHeightOffset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18824.html) properties. These values are added to the Z values of the observer and target points respectively. It is recommended that you provide a positive `ObserverHeightOffset` so that the observerZ is above the surface rather than being embedded on it. 

You can also choose to have the calculation make adjustments for curvature and refraction with the [ApplyCurvature](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18812.html) or [ApplyRefraction](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18819.html) properties. Note that for the two flags to be valid, the spatial reference of the surface must be in a projected coordinate system and have Z coordinate units defined. Use [RefractionFactor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18823.html) to set a custom refraction factor if you wish to use something other than the default refraction factor of 0.13.

It is important to call [CanGetLineOfSight](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20745.html) prior to `GetLineOfSight` to perform some checking on the parameters to ensure a possible result can be found _and_ that your chosen parameters are compatible with the underlying surface. Note a return of "true" from `CanGetLineOfSight` does not preclude `GetLineOfSight` from still throwing an exception due to other possible calculation errors. Callers should always use appropriate exception handling techniques to avoid failures. 

Internally, `GetLineOfSight` generates an imaginary straight 3D line (called "the sight line") from the observer point (at observerZ) to the target point (at targetZ). It then interpolates (drapes) this line onto the surface, creating an imaginary profile line. The typical results consist of a "visible" line (possibly a multipart) representing the portion of the profile line which is visible from the 
observer point (at observerZ), and an "invisible" line (also, possibly a multipart) representing the portion of the profile line which is not visible from the observer point (at observerZ). If the sight line intersects the surface at least once, then an obstruction point is created at the **first** intersection point which is closest to the observer point. The obstruction point, if created, will always lie along the profile line, but will typically not occur at the end of the first visible line part.

Results from the analysis are returned in a [LineOfSightResult](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18827.html) object. The key properties of this class are
- [IsTargetVisibleFromObserverPoint](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20758.html) - true if the target point is visible from the observer point, otherwise false.
- [Visible Line](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18834.html) - The visible parts of the profile line. If the profile line is totally obstructed this will be **null**. 
- [Invisible Line](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18829.html) - The invisible parts of the profile line. If there is no obstruction, this will be **null**. 
- [Obstruction Point](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18831.html) - The location of the first obstruction on the sight line. If there is no obstruction, this will be **null**. 

You can visualize the geometry results in your map by adding them to the overlay or saving them into feature classes depending on your use case. 

![LineOfSight.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_3d_layers/LineOfSightAndObstructionPoint.png)

At ArcGISPro 3.5, an additional property was added to the `LineOfSightParams` object; the [ObstructionsMultipatchFeatureClass](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32402.html) property.  This property allows you to specify a multipatch feature class that defines additional obstructing features to be incorporated into the Line of Sight analysis. 

A complete sample that illustrates the line of sight functionality is available in the arcgis-pro-sdk-community-samples repository. [Get Line Of Sight Sample.](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/3DAnalyst/GetLineOfSight)  Here is a snippet showing how to execute a line of sight analysis for an observer and target point: 

```cs 

  var losParams = new LineOfSightParams();
  losParams.ObserverPoint = observerPoint;
  losParams.TargetPoint = targetPoint;

  // add offsets if appropriate
  // losParams.ObserverHeightOffset = observerOffset;
  // losParams.TargetHeightOffset = targerOffset;

  // set output spatial reference
  losParams.OutputSpatialReference = MapView.Active.Map.SpatialReference;

  LineOfSightResult results = null;
  try
  {
    if (tinLayer.CanGetLineOfSight(losParams))
      results = tinLayer.GetLineOfSight(losParams);
  }
  catch (Exception ex)
  {
    // log exception message
  }
   
  // process results
  if (results != null)
  {
    bool targetIsVisibleFromObserverPoint = results.IsTargetVisibleFromObserverPoint;
    bool targetVisibleFromVisibleLine = results.IsTargetVisibleFromVisibleLine;
    bool targetVisibleFromInVisibleLine = results.IsTargetVisibleFromInvisibleLine;

    // add to overlay
    if (results.VisibleLine != null)
      MapView.Active.AddOverlay(results.VisibleLine, visibleLineSymbol.MakeSymbolReference());
    if (results.InvisibleLine != null)
      MapView.Active.AddOverlay(results.VisibleLine, invisibleLineSymbol.MakeSymbolReference());
    if (results.ObstructionPoint != null)
      MapView.Active.AddOverlay(results.ObstructionPoint, obstructionPointSymbol.MakeSymbolReference());
  }  
```
 
### Interpolation of TIN data

Interpolation using a TIN model can be used to estimate surface values for a point, polyline or polygon.  A number of different interpolation methods are available - see [SurfaceInterpolationMethod](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30403.html).

For a point use the [InterpolateZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30402.html) method specifying the points (x,y) location and the interpolation method. 

```cs
var tinLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TinLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  // interpolate values at the specified x,y location
  double z = tinLayer.InterpolateZ(x, y, SurfaceInterpolationMethod.NaturalNeighborZNearest);

  // or use a different interpolation method
  z = tinLayer.InterpolateZ(x, y, SurfaceInterpolationMethod.Linear);
});
```

For polyline or polygon shapes to interpolate Z values for the vertices only; use the [InterpolateShapeVertices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30400.html) method.   This can return null if any portion of the input geometry falls outside the surface. 

```cs
var tinLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TinLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  // interpolate z values at the geometry vertices only
  Geometry output = tinLayer.InterpolateShapeVertices(polyline, SurfaceInterpolationMethod.NaturalNeighbor);
  if (output != null)
  {
    // process the output
  }

  // or use a different interpolation method
  output = tinLayer.InterpolateShapeVertices(polyline, SurfaceInterpolationMethod.Linear);
});
```

If you require additional interpolation data use one of the InterpolateShape methods.  [InterpolateShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30395.html) specifies just the geometry and the interpolation method whereas [InterpoalteShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30396.html) allows you to additionally specify a densification parameter along with a weed tolerance to prevent oversampling. Densification is more relevant when the interpolation method chosen is something other than linear.

Note it is important you call [CanInterpolateShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30389.html) prior to either of the InterpolateShape methods to ensure that a possible results can be found for the geometry. 

```cs
var tinLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TinLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  Geometry output = null;
  // interpolate z values for a geometry
  if (tinLayer.CanInterpolateShape(polyline))
    output = tinLayer.InterpolateShape(polyline, SurfaceInterpolationMethod.NaturalNeighbor);

  if (output != null)
  {
    // process the output
  }

  // densify the shape before interpolating
  if (tinLayer.CanInterpolateShape(polygon))
    output = tinLayer.InterpolateShape(polygon, SurfaceInterpolationMethod.NaturalNeighbor, 0.01, 0);

  if (output != null)
  {
    // process the output
  }
});

```

In the case of polygons, z values will only be stored on its perimeter; the interior of the polygon will be randomly defined when it is rendered.  To generate a true representation of the surface you should use the [InterpolatePolygonToMultipatch](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36422.html) method. With this method, z values are obtained using linear interpolation by sampling at each input vertex and wherever the boundary lines intersects surface triangle edges and nodes. This natural densification captures the full definition of the linear surface using a minimal number of samples. Then, all nodes that fall within the polygon are extracted. The nodes are re-triangulated in a new memory-based TIN, and the 3D polygon boundary is enforced as a clip polygon. The triangles of this new TIN are then extracted in a series of strips that are used to define a multipatch-based feature. The resulting multipatch will capture the 3D surface representation in its geometry.

```cs
var tinLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TinLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  var multipatch = tinLayer.InterpolatePolygonToMultipatch(polygon, 1024);

  if (multipatch != null)
  {
    // process the output
  }
});
```


## Terrain
The [TerrainLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18993.html) is the visual representation of a [Terrain](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17783.html).  Layer creation for Terrain layers follows the same general pattern(s) used for other ArcGIS Pro layers. Namely, a local Uri to the layer data source is specified as the argument to `LayerFactory.Instance.Createlayer(Uri dataUri,....)` casting the result to a `TerrainLayer`:


```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\Terrain\filegdb_Containing_A_Terrain.gdb\nameOfTerrain";
 var uri = new Uri(path);
 
 //Create the layer to the Terrain
 var terrainLayer = LayerFactory.Instance.CreateLayer(uri, map) as TerrainLayer;
```

Terrain layers can also be created using the `T CreateLayer<T>(LayerCreationParams layerDef, ...)` overload and a [TerrainLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20602.html) instance as the LayerCreationParams argument. This pattern allows additional layer configuration options to be specified upfront.  In this example, a Terrain layer is created with a default name and visibility:

```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\Terrain\filegdb_Containing_A_Terrain.gdb\nameOfTerrain";
 var uri = new Uri(path);

 var createParams = new TerrainLayerCreationParams(uri);
 createParams.Name = "My Terrain Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the terrain
 var terrainLayer = LayerFactory.Instance.CreateLayer<TerrainLayer>(createParams, map);
```

The `TerrainLayerCreationParams` object has numerous construction overloads including one taking the `Terrain` object. 

```cs
 //Must be on the QueuedTask.Run()

 var createParams = new TerrainLayerCreationParams(terrain);
 createParams.Name = "My Terrain Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the terrain
 var terrainLayer = LayerFactory.Instance.CreateLayer<TerrainLayer>(createParams, map);
```

### Rendering Terrain data
A `TerrainLayer` and a `TinLayer` behave similarly in their ability to support multiple renderers.  Review the previous section on [Rendering TIN data](#rendering-tin-data) for explanations on surface layer rendering. 

Here is a table showing the different types of symbology renderers available and valid for Terrain layers: 

<table>
	<tr>
		<th width ="24%">Surface Target</th><th width="38%">Renderer Type</th><th width="38%">TinRendererDefinition class</th>
	</tr>
         <tr>
		<td>Points</td><td>Elevation</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18997.html">TerrainPointClassBreaksRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Edges</td><td>Edge Type</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19029.html">TinBreaklineRendererDefinition</a>  *** </td>
	</tr>
         <tr>
		<td>Contours</td><td>Contours</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19050.html">TinContourRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19124.html">TinFaceRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface <BR><BR><BR><BR></td><td>Elevation <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  *** <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceElevation</a>)</td>
	</tr>
         <tr>
		<td>Surface  <BR><BR><BR><BR></td><td>Slope  <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceSlope</a>)</td>
	</tr>
         <tr>
		<td>Surface</td><td>Aspect</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19077.html">TinFaceClassBreaksAspectRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Dirty Area</td><td></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18973.html">TerrainDirtyAreaRendererDefinition</a></td>
	</tr>
</table>

*** These are the default renderers assigned when a layer is created if no renderer definitions are assigned. 

A `TerrainLayer` can have up to **5** different renderers (recall: a TINLayer can have up to _4_)- one each for the point, edge, contours, surface and dirty areas targets.  Use the dirty area renderer to show where edits have been made to the terrain dataset and where it needs to be rebuilt. 

Here is an example showing how to create and assign a dirty area renderer:

```cs
  var dirtyAreaRendererDef = new TerrainDirtyAreaRendererDefinition();
  // accept default labels, symbolTemplate

  if (terrainLayer.CanCreateRenderer(dirtyAreaRendererDef))
  {
    CIMTinRenderer renderer = terrainLayer.CreateRenderer(dirtyAreaRendererDef);
    if (terrainLayer.CanSetRenderer(renderer, SurfaceRendererTarget.DirtyArea))
      terrainLayer.SetRenderer(renderer, SurfaceRendererTarget.DirtyArea);
  }
```

You must call `CanCreateRenderer` and `CanSetRenderer` in your code prior to creating and setting the renderers to ensure you are assigning valid renderers to the appropriate surface targets for the TerrainLayer.  The `CreateRenderer` and `SetRenderer` methods of the TerrainLayer will throw exceptions if invalid combinations are used. 

As with the TinLayer, the `TerrainLayerCreationParams` object allows you to define the initial set of renderers using the [TerrainLayerCreationParams.RendererDefinitions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20609.html) property when creating a TerrainLayer. If no renderers are specified, the default is to display the edges according to edge type (a `TinBreaklineRendererDefinition`) along with surface elevation with an equal interval class breaks renderer (a `TinFaceClassBreaksRendererDefinition`).  

Here is an example showing a layer being created with an edge type renderer, a natural breaks renderer and a dirty area renderer for the surface: 
 
```cs

    var lcp = new TerrainLayerCreationParams(terrain);
    lcp.Name = "My Terrain layer";
    lcp.IsVisible = true;

    // define the edge type renderer - use defaults
    var edgeRD = new TinBreaklineRendererDefinition();

    // define the face/surface renderer
    var faceRD = new TinFaceClassBreaksRendererDefinition();
    faceRD.ClassificationMethod = ClassificationMethod.NaturalBreaks;
    // accept default color ramp, breakCount

    // define the dirty area renderer - use defaults
    var dirtyAreaRD = new TerrainDirtyAreaRendererDefinition();
    
    // set up the renderer dictionary
    var rendererDict = new Dictionary<SurfaceRendererTarget, TinRendererDefinition>();
    rendererDict.Add(SurfaceRendererTarget.Edges, edgeRD);
    rendererDict.Add(SurfaceRendererTarget.Surface, faceRD);
    rendererDict.Add(SurfaceRendererTarget.DirtyArea, dirtyAreaRD);

    // assign the dictionary to the creation params
    lcp.RendererDefinitions = rendererDict;

    // create the layer
    var terrainLayer = LayerFactory.Instance.CreateLayer<TerrainLayer>(lcp, MapView.Active.Map);

```


### Interpolation of Terrain data

Interpolation using a Terrain layer can be used to estimate surface values for a point, polyline or polygon.  A number of different interpolation methods are available - see [SurfaceInterpolationMethod](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30403.html).

For a point use the [InterpolateZ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36415.html) method specifying the points (x,y) location and the interpolation method. 

```cs
var terrainLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TerrainLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  // interpolate values at the specified x,y location
  double z = terrainLayer.InterpolateZ(x, y, SurfaceInterpolationMethod.NaturalNeighborZNearest);

  // or use a different interpolation method
  z = terrainLayer.InterpolateZ(x, y, SurfaceInterpolationMethod.Linear);
});
```

For polyline or polygon shapes to interpolate Z values for the vertices only; use the [InterpolateShapeVertices](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36414.html) method.   This can return null if any portion of the input geometry falls outside the surface. 

```cs
var terrainLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TerrainLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  // interpolate z values at the geometry vertices only
  Geometry output = terrainLayer.InterpolateShapeVertices(polyline, SurfaceInterpolationMethod.NaturalNeighbor, 0);
  if (output != null)
  {
    // process the output
  }

  // or use a different interpolation method
  output = terrainLayer.InterpolateShapeVertices(polyline, SurfaceInterpolationMethod.Linear, 0);
});
```

If you require additional interpolation data use one of the InterpolateShape methods.  [InterpolateShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36412.html) specifies just the geometry and the interpolation method whereas [InterpoalteShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36413.html) allows you to additionally specify a densification parameter along with a z-tolerance or window-size resolution of the terrain pyramid level that will be used. Densification is more relevant when the interpolation method chosen is something other than linear.

Note it is important you call [CanInterpolateShape](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36409.html) prior to either of the InterpolateShape methods to ensure that a possible results can be found for the geometry. 

```cs
var terrainLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TerrainLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  Geometry output = null;
  // interpolate z values for a geometry
  if (terrainLayer.CanInterpolateShape(polyline))
    output = terrainLayer.InterpolateShape(polyline, SurfaceInterpolationMethod.NaturalNeighbor);

  if (output != null)
  {
    // process the output
  }

  // densify the shape before interpolating
  if (terrainLayer.CanInterpolateShape(polygon))
    output = terrainLayer.InterpolateShape(polygon, SurfaceInterpolationMethod.NaturalNeighbor, 0.01, 0);

  if (output != null)
  {
    // process the output
  }
});

```

In the case of polygons, z values will only be stored on its perimeter; the interior of the polygon will be randomly defined when it is rendered.  To generate a true representation of the surface you should use the [InterpolatePolygonToMultipatch](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36410.html) method. With this method, z values are obtained using linear interpolation by sampling at each input vertex and wherever the boundary lines intersects surface triangle edges and nodes. This natural densification captures the full definition of the linear surface using a minimal number of samples. Then, all nodes that fall within the polygon are extracted. The nodes are re-triangulated in a new memory-based TIN, and the 3D polygon boundary is enforced as a clip polygon. The triangles of this new TIN are then extracted in a series of strips that are used to define a multipatch-based feature. The resulting multipatch will capture the 3D surface representation in its geometry.

```cs
var terrainLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<TerrainLayer>().FirstOrDefault();
await QueuedTask.Run(() =>
{
  var multipatch = terrainLayer.InterpolatePolygonToMultipatch(polygon, 1024, 0);

  if (multipatch != null)
  {
    // process the output
  }
});
```


## LAS Dataset
The [LasDatasetLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18593.html) is the visual representation of a [LasDataset](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17638.html).  Layer creation for LAS dataset layers follows the same general pattern(s) used for other ArcGIS Pro layers. Namely, a local Uri to the layer data source is specified as the argument to `LayerFactory.Instance.Createlayer(Uri dataUri,....)` casting the result to a `LasDatasetLayer`:

```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\LASDataset.lasd";
 var uri = new Uri(path);
 
 //Create the layer to the LAS dataset
 var lasDatasetLayer = LayerFactory.Instance.CreateLayer(uri, map) as LasDatasetLayer;
```

LAS dataset layers can also be created using the `T CreateLayer<T>(LayerCreationParams layerDef, ...)` overload with a [LasDatasetLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20554.html) instance as the LayerCreationParams argument. This pattern allows additional layer configuration options to be specified upfront.  

In this example, a LAS dataset layer is created with a user-specified name and visibility of false:

```cs
 //Must be on the QueuedTask.Run()

 string path = @"d:\Data\LASDataset.lasd";
 var uri = new Uri(path);

 var createParams = new LasDatasetLayerCreationParams(uri);
 createParams.Name = "My LAS Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the LAS dataset
 var lasDatasetLayer = LayerFactory.Instance.CreateLayer<LasDatasetLayer>(createParams, map);
```

The `LasDatasetLayerCreationParams` object has numerous construction overloads including one taking the `LasDataset` object: 

```cs
 //Must be on the QueuedTask.Run()

 var createParams = new TerrainLayerCreationParams(lasDataset);
 createParams.Name = "My LAS Layer";
 createParams.IsVisible = false;
 
  //Create the layer to the LAS dataset
 var lasDatasetLayer = LayerFactory.Instance.CreateLayer<LasDatasetLayer>(createParams, map);
```

### Rendering LAS data
As with the other surface layers a `LasDatasetLayer` can also have multiple renderers for displaying the different surface types.  Review the previous section on [Rendering TIN data](#rendering-tin-data) for explanations on surface layer rendering. 

Here is a table showing the different types of symbology renderers available and valid for LAS dataset layers. 

<table>
	<tr>
		<th width ="24%">Surface Target</th><th width="38%">Renderer Type</th><th width="38%">TinRendererDefinition class</th>
	</tr>
         <tr>
		<td>Points <BR><BR><BR><BR></td><td>Elevation <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18715.html">LasStretchRendererDefinition</a>  ***  <BR><BR> (StretchAttribute = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic152.html">ArcGIS.Core.CIM.LASStretchAttribute.Elevation</a>)</td>
	</tr>
         <tr>
		<td>Points</td><td>Elevation Classified</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18623.html">LasPointClassBreaksRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR><BR></td><td>Intensity <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18715.html">LasStretchRendererDefinition</a>  <BR><BR> (StretchAttribute = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic152.html">ArcGIS.Core.CIM.LASStretchAttribute.Intensity</a>)</td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR><BR></td><td>Scan Angle <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18715.html">LasStretchRendererDefinition</a>  <BR><BR> (StretchAttribute = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic152.html">ArcGIS.Core.CIM.LASStretchAttribute.ScanAngle</a>)</td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR></td><td>Classification <BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18746.html">LasUniqueValueRendererDefinition</a>  <BR><BR> (AttributeType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19270.html">LasAttributeType.Classification</a>)</td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR></td><td>Return Number <BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18746.html">LasUniqueValueRendererDefinition</a>  <BR><BR> (AttributeType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19270.html">LasAttributeType.ReturnNumber</a>)</td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR></td><td>Number of Returns <BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18746.html">LasUniqueValueRendererDefinition</a>  <BR><BR> (AttributeType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19270.html">LasAttributeType.NumberOfReturns</a>)</td>
	</tr>
         <tr>
		<td>Points <BR><BR><BR> </td><td>Point Source ID <BR><BR><BR> </td><td> <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18746.html">LasUniqueValueRendererDefinition</a>  <BR><BR> (AttributeType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19270.html">LasAttributeType.PointSourceID</a>)</td>
	</tr>
         <tr>
		<td>Edges</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19065.html">TinEdgeRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Edges</td><td>Edge Type</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19029.html">TinBreaklineRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Contours</td><td>Contours</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19050.html">TinContourRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface</td><td>Simple</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19124.html">TinFaceRendererDefinition</a></td>
	</tr>
         <tr>
		<td>Surface<BR><BR><BR><BR></td><td>Elevation<BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceElevation</a>)</td>
	</tr>
         <tr>
		<td>Surface <BR><BR><BR><BR></td><td>Slope <BR><BR><BR><BR></td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19106.html">TinFaceClassBreaksRendererDefinition</a>  <BR><BR> (CursorType = <a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic254.html">ArcGIS.Core.CIM.TerrainDrawCursorType.FaceSlope</a>)</td>
	</tr>
         <tr>
		<td>Surface</td><td>Aspect</td><td><a href="https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19077.html">TinFaceClassBreaksAspectRendererDefinition</a></td>
	</tr>
</table>

*** This is the default renderer assigned when a layer is created if no renderer definitions are assigned. 

The LasDatasetLayer (same as the TINLayer) can have a maximum of **4** renderers - one for each of the point, edge, contour and surface targets. You must call `CanCreateRenderer` and `CanSetRenderer` in your code prior to creating and setting the renderers to ensure you are assigning valid renderers to the appropriate surface targets for the LasDatasetLayer. 

As with the other surface layer types, use the [LasDatasetLayerCreationParams.RendererDefinitions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20589.html) property to assign initial renderers prior to creating the layer.  

### Display Filters
As a LAS dataset can reference many LAS files and surface constraints you can manipulate which points and surface constraints are drawn using a display filter. Being able to separate out data based on different values allows you to analyze and visualize the data quickly and efficiently. 

The display filter allows you to define a set of classification code(s) and/or return value(s) and/or classification flags that are stored with the points in the layer to manipulate the display. The various classification codes, return values, and classification flags are detailed below:

**Classification codes:**  
Classification codes are used to define the type of surface, or surfaces, that reflected the lidar pulse. Classification codes follow the American Society for Photogrammetry and Remote Sensing (ASPRS)* for LAS formats 1.1, 1.2, 1.3, and 1.4 and include codes for building, ground, water, vegetation, and so on. The classification codes present on a given `LasDatasetLayer` can be retrieved via the [Lasdataset.GetUniqueClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17699.html) method. 

Classification codes set in the list of classification codes on the filter are always **included**. A classification code that is not present in the list is assumed to be _excluded_ by the filter.

*The [complete set of available classification codes](https://doc.esri.com/en/arcgis-pro/latest/help/data/las-dataset/storing-lidar-data.html) from ASPRS.

**Return Values**  
When a lidar pulse is emitted from a sensor, it can have multiple return values depending on the nature of the surfaces the pulses encounter. The first returns will typically be associated with the highest objects encountered (e.g. tops of trees or buildings) and the last returns with the lowest objects encountered (e.g. the ground). 
 
 ![pcl-return-filter.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/pcl-return-filter.png)

The return values that can be specified are represented as [LasReturnType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18351.html) enums. The return values present on a given `LasDatasetLayer` can be retrieved via the [LasDataset.GetUniqueReturns](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17701.html) method. 

**Classification flags**   
In many cases, when a classification is carried out on lidar data, points can fall into more than one classification category. In these cases, classification flags are specified in the lidar data to provide a secondary description or classification for the points. Classification flag values include synthetic, key-point, withheld, and overlap (see below). 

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


There are a few different ways of setting a display filter. You can use a coarse grained filter with the [LasPointDisplayFilterType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19271.html) enum and the [LasDatasetLayer.SetDisplayFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18601.html) method.   A few of the most common filter options are included in this enumeration - all points, ground points, non ground points, first return points: 

```cs

      // display only ground points
      lasLayer.SetDisplayFilter(LasPointDisplayFilterType.Ground);

      // display first return points
      lasLayer.SetDisplayFilter(LasPointDisplayFilterType.FirstReturnPoints);

```

Alternatively you can specify a list of classification codes with a different overload of [SetDisplayFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18602.html).  Or a list of return types with this overload of [SetDisplayFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18603.html):

```cs
      // set display filter to a set of classification codes
      List<int> classifications = new List<int>() { 4, 5, 7, 10 };
      lasLayer.SetDisplayFilter(classifications);

      // set display filter to a set of returns
      List<ArcGIS.Core.Data.Analyst3D.LasReturnType> returns = new List<ArcGIS.Core.Data.Analyst3D.LasReturnType>()
              { ArcGIS.Core.Data.Analyst3D.LasReturnType.ReturnFirstOfMany};
      lasLayer.SetDisplayFilter(returns);
```

If you need even more control you can use a [LasPointDisplayFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18657.html) to define the filter.  This object allows you to set a combination of returns, classification codes and point flags.   You can also modify the set of active surface constraints using this method.  Use this overload of [SetDisplayFIlter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18604.html) in this situation:

```cs
      // set up a display filter
      var newDisplayFilter = new LasPointDisplayFilter();
      newDisplayFilter.Returns = new List<ArcGIS.Core.Data.Analyst3D.LasReturnType>()
              { ArcGIS.Core.Data.Analyst3D.LasReturnType.ReturnFirstOfMany, 
                ArcGIS.Core.Data.Analyst3D.LasReturnType.ReturnLastOfMany};
      newDisplayFilter.ClassCodes = new List<int>() { 2, 4 };
      newDisplayFilter.KeyPoints = true;
      newDisplayFilter.WithheldPoints = false;
      newDisplayFilter.SyntheticPoints = false;
      newDisplayFilter.NotFlagged = false;
      lasLayer.SetDisplayFilter(returns);
```

Retrieve the current display filter using the [GetDisplayFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18596.html) method. 

### Active Surface Constraints
Surface constraints are surface features stored in either geodatabase feature classes or shapefiles, and are usually derived from some sort of remote-sensing technique, such as photogrammetry, that the LAS dataset references. You can retrieve the set of constraints using a [LasDataset.GetSurfaceConstraints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17695.html) call. When filtering the LAS data on the layer you have the ability to turn the surface constraints on or off individually via the [SetActiveSurfaceConstraints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18599.html) method - independent of any other filter components.  Alternatively you can use the LasPointDisplayFilter to set the active surface constraints in conjunction with other filter options in one call. 

Use [GetActiveSurfaceConstraints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18595.html) to obtain the set of surface constraints that are currently active. 

```cs
  // get the set of surface constraints from the dataset
  var surfaceConstraints = lasDataset.GetSurfaceConstraints();

  // get the set of surface cosnstraints that are active from the layer
  var activeSurfaceConstraints = lasDatasetLayer.GetActiveSurfaceConstraints();

  // clear all surface constraints (i.e. none are active)
  lasDatasetLayer.SetActiveSurfaceConstraints(null);

  // set only the first surface constraint active
  List<string> newActive = new List<string>();
  newActive.Add(surfaceConstraints[0].DataSourceName);
  lasDatasetLayer.SetActiveSurfaceConstraints(newActive);
```

### Elevation Range Filters
In addition to filtering the LAS data using a display filter or by active surface constraints, there is also the ability to filter the LAS points by elevation range.  You can specify a minimum and maximum elevation value and only the points within that elevation range will be drawn. This is especially useful with lidar data from an indoor scan where you want to remove the floors and ceilings to display the rooms more efficiently.

Determine whether elevation range filtering is enabled by using the [IsElevationRangeFilterEnabled](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36980.html) method.  You can enable or disable the elevation range filter with the [SetElevationRangeFilterEnabled](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36978.html) method. 

To obtain the elevation range filter data use the [GetElevationRangeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36972.html) method.  This returns a [LasPointElevationRangeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36981.html) class which holds the minimum and maximum elevation values along with the enabled state of the filter. 

 ```cs  
  // get the state of the current elevation range filter
  var isEnabled = lasDatasetLayer.IsElevationRangeFilterEnabled;

  // turn off the filter
  lasDatasetLayer.SetElevationRangeFilterEnabled(false);  // or true to turn it on


  // get the current elevation range filter and access the values
  var elevRangeFilter = lasDatasetLayer.GetElevationRangeFilter();
  isEnabled = elevRangeFilter.IsEnabled;
  var minZ = elevRangeFilter.MinZ;
  var maxZ = elevRangeFilter.MaxZ;
```

You modify the elevation range filter using the SetElevationRangeFilter overload. The first [SetElevationRangeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36976.html) method allows you to set the minimum and maximum elevation range values only; it does not change the enabled state of the filter.   The second [SetElevationRangeFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36977.html) overload takes a `LasPointElevationRangeFilter` and allows you to modify both the values and the enabled state of the filter. 

```cs
  // set the elevation range filter values
  //  note this doesn't change the enabled state of the elevation range filter
  lasDatasetLayer.SetElevationRangeFilter(1.2, 4.5);

  // or set the elevation range filter using a LasPointElevationRangeFilter
  // which allows you to modify the filter enabled state as well
  elevRangeFilter = new LasPointElevationRangeFilter(true, 1.2, 4.5);
  lasDatasetLayer.SetElevationRangeFilter(elevRangeFilter);
```

Use [GetElevationRangeFromDatasetExtent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36973.html) on a LasDatasetLayer to obtain the minimum and maximum elevation values from the LAS dataset. 

```cs
   // get minimum and maximum Z values from the LAS Dataset
  (minZ, maxZ) = lasDatasetLayer.GetElevationRangeFromDatasetExtent();
```


### Searching LAS data
You can search for points from the layer using [SearchPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18598.html).  If a display filter has been set on the layer, then the filter is respected and only points that match the search filter AND display filter will be returned.   

Iterate through the `LasPointCursor` and retrieve the individual `LasPoint` objects with the [MoveNext](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic17759.html).  Alternatively if you are processing large numbers of results and interested in only the coordinates or file index and point ID identifiers, use the [MoveNextArray](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27829.html) method with pre-initialized arrays to gain faster performance.   You cannot mix using MoveNext and MoveNextArray within the same search result. 

```cs
  // search all points
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDatasetLayer.SearchPoints(null))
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
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDatasetLayer.SearchPoints(pointFilter))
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
  // search all points and process with a set size of array retrieving only coordinates
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDatasetLayer.SearchPoints(null))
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
  using (ArcGIS.Core.Data.Analyst3D.LasPointCursor ptCursor = lasDatasetLayer.SearchPoints(pointFilter))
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

### Eye Dome Lighting
Eye-dome lighting (EDL) is a shading technique that improves the perception of depth and contour when viewing LAS datasets.  An overview of this concept can be found here: [Eye Dome Lighting](https://www.esri.com/arcgis-blog/products/arcgis-pro/3d-gis/eye-dome-lighting/).   

Get and set whether EDL is enabled on the layer with [IsEyeDomeLightingEnabled](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18611.html) and [SetEyeDomeLightingEnabled](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18605.html), 

**EDL strength** adjusts the intensity of the resulting effects. You can adjust its value to any value between 0% and 100%. EDL is disabled when the value is set to 0%. The default is 50%. The larger the value, the stronger is the perception of depth.  Use [EyeDomeLightingStrength](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18610.html) and [SetEyeDomeLightingStrength](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18607.html) to get or set the EDL strength. 

**EDL radius** controls the width of effects. Its values range between 1 and 5. The default value is 2 pixels wide. However, a larger radius will slow down the performance. Use [EyeDomeLightingRadius](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18609.html) and [SetEyeDomeLightingRadius](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18606.html) to get and set the EDL radius respectively. 

```cs  
  var isEnabled = lasDatasetLayer.IsEyeDomeLightingEnabled;
  var strength = lasDatasetLayer.EyeDomeLightingStrength;

  // enable EDL and set the strength and radius
  lasDatasetLayer.SetEyeDomeLightingEnabled(true);
  lasDatasetLayer.SetEyeDomeLightingStrength(72);
  lasDatasetLayer.SetEyeDomeLightingRadius(3);
```

### Selecting LAS data
When a LAS Dataset layer is viewed within a scene, the ArcGIS Pro UI provides selection tools on the Classification tab that allows LAS points to be selected.  These tools are very similar to those used to select geodatabase features on a map view. 

Because of the volume of points that can exist in a LAS datasource, there are also options available that help to limit the number of selectable points.   These options (also available in the UI on the Classification tab) consist of configuring
- the set of classification codes that are selectable
- whether visible points are selectable

At the 3.6 release, APIs were added to support this selection workflow on the `LasDatasetLayer` object.

To configure the selection environment to limit the number of selectable points for a LAS dataset layer, use the [SetSelectableClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33820.html) and [SetSelectVisiblePoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33821.html) methods. To have all classification codes selectable, pass an empty list as the parameter to the `SetSelectableClassCodes` method. Note that these values are specific to each LAS dataset layer. The values are not preserved within the layer's CIM definition but are stored within the active map session. 


```cs
  // must be on the MCT

  // configure the LAS selection settings

  // set visible points and a specific set of classification codes selectable
  lasDatasetLayer.SetSelectVisiblePoints(true);
  lasDatasetLayer.SetSelectableClassCodes(new List<int>() {3, 4, 5});

  // this example sets all classification codes selectable
  lasDatasetLayer.SetSelectableClassCodes(new List<int>());
```

There are also "get" methods available to determine the current values - [GetSelectableClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33817.html) and [GetSelectVisiblePoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33818.html).  As before, if the return value from `GetSelectableClassCodes` is an empty list, then this signifies that all classification codes are selectable. 

```cs
  // must be on the MCT 

  // get the current LAS selection settings
  var canSelectVisible = lasDatasetLayer.GetSelectVisiblePoints();
  var selectableClassCodes = lasDatasetLayer.GetSelectableClassCodes();
```


The API method for selecting LAS points on a LAS dataset layer follows a similar pattern to selecting features on a FeatureLayer - use a filter and a `SelectionCombinationMethod` to select the points based on attribute and spatial criteria. To avoid potential performance and memory issues the [SelectAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33819.html) method returns only the number of LAS points selected rather than the set of actual points.

There are a number of different selection filters available for selecting LAS points. The simplest is the [LasPointSelectionFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33866.html). This allows you to specify a [FilterGeometry](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33870.html) to provide the spatial criteria.  

```cs
  // must be on the MCT 

  // set visible points and a specific set of classification codes selectable
  lasDatasetLayer.SetSelectVisiblePoints(true);
  lasDatasetLayer.SetSelectableClassCodes(new List<int>() {3, 4, 5});

  // create the filter
  var filter = new LasPointSelectionFilter();

  // set the filter geometry
  // don't set VisiblePoints, ClassCodes - use the existing layer values
  filter.FilterGeometry = geometry;

  // perform the selection
  var selCount = await lasDatasetLayer.SelectAsync(filter, SelectionCombinationMethod.New);

```

Additionally the filter allows you to provide temporary overrides to the selection environment for the layer (the selectable classification codes and visible points flag). These overrides are only used for the Select operation using the filter and do not modify the existing selection environment for the layer. Use the [VisiblePoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33871.html) and [ClassCodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33869.html) properties on the `LasPointSelectionFilter` for these overrides. 

Here's an example of this

```cs
  // must be on the MCT 

  // set visible points and a specific set of classification codes selectable
  lasDatasetLayer.SetSelectVisiblePoints(true);
  lasDatasetLayer.SetSelectableClassCodes(new List<int>() {3, 4, 5});

  // create the filter
  var filter = new LasPointSelectionFilter();

  // set the filter geometry
  filter.FilterGeometry = geometry;

  // perform the selection
  var selCount = await lasDatasetLayer.SelectAsync(filter, SelectionCombinationMethod.New);

  // set up a second filter and configure the VisiblePoints, ClassCodes
  // note that the ClassCodes is using only (4,5)
  // whereas the layers setting is (3,4,5)
  var filter2 = new LasPointSelectionFilter();
  filter2.VisiblePoints = true;
  filter2.ClassCodes = new List<int>() {4, 5};
  filter2.FilterGeometry = geometry;

  // perform the selection
  selCount = await lasDatasetLayer.SelectAsync(filter2, SelectionCombinationMethod.New);
```

Other selection filters available include the [LasPointClusterSelectionFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33833.html), the [LasPointPipelineSelectionFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33839.html), the 
[LasPointPlaneSelectionFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33848.html) and the [LasPointRailSelectionFilter](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33855.html) which include additional configurable parameters to enhance the selection algorithm. 

Here are some examples using the rail selection filter and the pipeline selection filter. 

```cs
  // must be on MCT 

  var railFilter = new LasPointRailSelectionFilter();
  railFilter.VisiblePoints = true;
  railFilter.ClassCodes = new List<int>();  // empty list means all classification codes
  railFilter.FilterGeometry = geometry;

  // configure a few of the properties and accept defaults for others
  railFilter.SearchRadius = 0.5; // meters
  railFilter.RailThickness = 0.2; // meters
  railFilter.MaximumLength = 225; // meters

  var railSelCount = await lasDatasetLayer.SelectAsync(railFilter, SelectionCombinationMethod.New);
```

```cs
  // must be on MCT 


  var pipelineFilter = new LasPointPipelineSelectionFilter();

  pipelineFilter.VisiblePoints = true;
  pipelineFilter.ClassCodes = new List<int>();  // empty list means all classification codes
  pipelineFilter.FilterGeometry = geometry;

  // configure a few of the properties and accept defaults for others
  pipelineFilter.ApplyWindCorrection = true;
  pipelineFilter.MinimumLength = 25;  // meters

  var pipelineSelCount = await lasDatasetLayer.SelectAsync(pipelineFilter, SelectionCombinationMethod.New);

```

You can determine if a LasDataset layer has a selection by using the [HasSelection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33822.html) or [SelectionCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33823.html) properties.  Use the [ClearSelection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33816.html) method to clear a layer's selection. 

```cs
  // get selection count
  var count = lasDatasetLayer.SelectionCount;
  // does the layer have a selection
  var hasSelection = lasDatasetLayer.HasSelection;

  // clear the layer selection - must be on MCT
  lasDatasetLayer.ClearSelection();

```

### Edit Classification Codes
In many cases, LAS files may not be fully or correctly classified. API is provided to enable classification or data cleanup of classification codes and classification flags residing in a LAS dataset layer. When you modify the classification codes, the changes you make are written directly to the LAS files and are permanent. There are no items added to the undo / redo stack for this operation. 

The [LasPointClassificationDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33824.html) represents the edit that will be performed on the set of selected LAS points. Set the [ClassCode](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33827.html) to assign a classification code.  Set or clear any of the [KeyPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33828.html), [OverlapPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33829.html), [SyntheticPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33830.html), [WithheldPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33831.html) flags to update the classification flags on the LAS points. 

Use the [CanClassifyLasPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic34832.html) function to verify the `LasPointClassificationDescription` prior to calling [ClassifyLasPoints](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic34833.html) to perform the edit. 

```cs
  // must be on the MCT

  // build the LasPointClassificationDescription
  // assign a new classification code to be assigned to the selected LAS points
  // don't alter any of the classification flags
  var edits = new LasPointClassificationDescription();
  edits.ClassCode = 6;

  if (lasDatasetLayer.CanClassifyLasPoints(edits))
     lasDatasetLayer.ClassifyLasPoints(edits, true);


  // alternatively set up the LasPointClassificationDescription to modify classification flags
  var edits2 = new LasPointClassificationDescription();
  edits2.KeyPoints = LasClassFlagEditType.Set;
  edits2.SyntheticPoints = LasClassFlagEditType.Clear;
  // don't change the OverlapPoints, WithheldPoints flags

  // apply the edit
  if (lasDatasetLayer.CanClassifyLasPoints(edits2))
     lasDatasetLayer.ClassifyLasPoints(edits2, true);


  // or perform both a classification code and classification flag edit
  var edits3 = new LasPointClassificationDescription();
  edits3.ClassCode = 5;
  edits3.KeyPoints = LasClassFlagEditType.Set;
  edits3.SyntheticPoints = LasClassFlagEditType.Clear;
  // be explicit about not changing the other flags
  edits3.WithheldPoints = LasClassFlagEditType.NoChange;
  edits3.OverlapPoints = LasClassFlagEditType.NoChange;

  // apply the edit
  if (lasDatasetLayer.CanClassifyLasPoints(edits3))
    lasDatasetLayer.ClassifyLasPoints(edits3, true);

```


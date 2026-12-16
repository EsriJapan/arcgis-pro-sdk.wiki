  
```text
Language:              C#  
Subject:               TextSymbols  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          Esri, http://www.esri.com  
Date:                  11/18/2026  
ArcGIS Pro:            3.8  
IDE:                   Visual Studio 2026, Visual Studio Code  
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

### Creates a simple text symbol


  Creates a simple black text symbol with a size of 8.5, Font Family "Corbel" and Font Style of "Regular".
 ![lineCallOut](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling/SimpleText.png)
 

```csharp
//Create a simple text symbol
  CIMTextSymbol simpleTextSymbol = await QueuedTask.Run(() =>
    SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.BlackRGB, 8.5, "Corbel", "Regular"));
  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class
```

### Snippet Creates a text symbol with a halo


 Creates a text symbol with a red halo
 ![halo](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling/halo.png)
 

```csharp
CIMTextSymbol textSymbolWithHalo = await QueuedTask.Run(() =>
  {
    //create a polygon symbol for the halo
    var haloPoly = SymbolFactory.Instance.ConstructPolygonSymbol(ColorFactory.Instance.RedRGB, SimpleFillStyle.Solid);
    //create text symbol using the halo polygon
    return SymbolFactory.Instance.ConstructTextSymbol(haloPoly, 10, "Arial", "Bold");
  });
  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class
```

### Snippet Creates a simple line callout text symbol


 Creates a simple line callout text symbol.  The [CIMSimpleLineCallout](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/#topic2760.html) created is a dash-dot-dash line symbol with an offset of 10 from the geometry being labeled.
 ![lineCallOut](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling/line-callout.png)
 

```csharp
await QueuedTask.Run(() =>
  {
    //create a text symbol
    var textSymbolCallOut = SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.BlackRGB, 10, "Verdana", "Regular");
    //Create a line call out
    var lineCalloutSymbol = new CIMSimpleLineCallout();
    //Get a line symbol
    var lineSymbol = SymbolFactory.Instance.ConstructLineSymbol(ColorFactory.Instance.BlackRGB, 1, SimpleLineStyle.DashDotDot);
    //assign the line symbol to the callout
    lineCalloutSymbol.LineSymbol = lineSymbol;
    //Offset for the text
    textSymbolCallOut.OffsetX = 10;
    textSymbolCallOut.OffsetY = 10;
    //Assign the callout to the text symbol
    textSymbolCallOut.Callout = lineCalloutSymbol;
  });

  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class
```

### Snippet Creates a balloon callout text symbol


 Creates a black banner balloon callout text symbol. The [CIMBalloonCallout](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/#topic487.html) created is a rectangular polygon with rounded corners.
 ![lineCallOut](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling/banner-callout.png)
 

```csharp
await QueuedTask.Run(() =>
  {
    //create a text symbol
    var textSymbolBalloonCallout = SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.WhiteRGB, 11, "Corbel", "Regular");
    //A balloon callout
    var balloonCallout = new CIMBalloonCallout();
    //set the callout's style
    balloonCallout.BalloonStyle = BalloonCalloutStyle.RoundedRectangle;
    //Create a solid fill polygon symbol for the callout.
    var polySymbol = SymbolFactory.Instance.ConstructPolygonSymbol(ColorFactory.Instance.BlackRGB, SimpleFillStyle.Solid);
    //Set the callout's background to be the black polygon symbol
    balloonCallout.BackgroundSymbol = polySymbol;
    //margin inside the callout to place the text
    balloonCallout.Margin = new CIMTextMargin
    {
      Left = 5,
      Right = 5,
      Bottom = 5,
      Top = 5
    };
    //assign the callout to the text symbol's callout property
    textSymbolBalloonCallout.Callout = balloonCallout;
  });
  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class
```

### Snippet Creates a point callout text symbol


 Creates a highway shield callout text symbol. The [CIMPointSymbolCallout](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/#topic4116.html) created is a highway shield point symbol from the ArcGIS 2D style.
 ![lineCallOut](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling/highway-callout.png)
 

```csharp
//Get a Shield symbolStyleItem from ArcGIS 2D StyleProjectitem
  var symbolStyleItem = await GetPointSymbolAsync(project, "ArcGIS 2D", "Shield 1");
  await QueuedTask.Run(() =>
  {
    //create a text symbol
    var textSymbolPointCallout = SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.WhiteRGB, 6, "Tahoma", "Bold");
    //Create a call out
    var shieldCalloutSymbol = new CIMPointSymbolCallout();
    //assign the point symbol (Highway shield) to the callout
    shieldCalloutSymbol.PointSymbol = symbolStyleItem.Symbol as CIMPointSymbol;
    shieldCalloutSymbol.PointSymbol.SetSize(18.0); //set symbol size
                                                   //Assign the callout to the text symbol
    textSymbolPointCallout.Callout = shieldCalloutSymbol;
  });
  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class

  //Gets a Highway point symbol from a style
  static Task<SymbolStyleItem> GetPointSymbolAsync(Project project, string styleProjectItemName, string symbolStyleName)
  {
    return QueuedTask.Run(() =>
    {
      var style2DProjectItem = project.GetItems<StyleProjectItem>().Where(p => p.Name == styleProjectItemName).FirstOrDefault();
      var symbolStyle = style2DProjectItem.SearchSymbols(StyleItemType.PointSymbol, symbolStyleName).FirstOrDefault();
      return symbolStyle;
    });
  }
```

### Snippet Creates a background callout text symbol


 Creates a solid fill background text symbol with an Accent bar and leader line.  The [CIMBackgroundCallout](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/#topic474.html) created has a solid fill aqua polygon, with a black dash-dot-dash leader line and a solid accent bar.
 ![lineCallOut](https://ArcGIS.github.io/arcgis-pro-sdk/images/Labeling//background-callout.png)
 

```csharp
await QueuedTask.Run(() =>
  {
    var textSymbolBackgroundCallout = SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.BlackRGB, 8, "Tahoma", "Bold");
    //Create a call out
    var backgroundCalloutSymbol = new CIMBackgroundCallout();
    //Leader line
    //Get a line symbol
    var lineSymbol = SymbolFactory.Instance.ConstructLineSymbol(ColorFactory.Instance.BlackRGB, 1, SimpleLineStyle.DashDotDot);
    //Create a solid fill polygon symbol for the callout.
    var aquaBackground = ColorFactory.Instance.CreateRGBColor(190, 255, 232, 100);
    var polySymbol = SymbolFactory.Instance.ConstructPolygonSymbol(aquaBackground, SimpleFillStyle.Solid);
    //assign the line to the callout
    backgroundCalloutSymbol.LeaderLineSymbol = lineSymbol;
    //Offset for the text
    textSymbolBackgroundCallout.OffsetX = 10;
    textSymbolBackgroundCallout.OffsetY = 10;
    //Assign the polygon to the background callout
    backgroundCalloutSymbol.BackgroundSymbol = polySymbol;
    //Accent bar
    var accentSymbol = SymbolFactory.Instance.ConstructLineSymbol(ColorFactory.Instance.BlackRGB, 2, SimpleLineStyle.Solid);
    backgroundCalloutSymbol.AccentBarSymbol = accentSymbol;
    //Set margins for the callout
    backgroundCalloutSymbol.Margin = new CIMTextMargin
    {
      Left = 5,
      Right = 5,
      Top = 5,
      Bottom = 5
    };

    //assign the callout to the textSymbol
    textSymbolBackgroundCallout.Callout = backgroundCalloutSymbol;
  });
  //Refer to the snippet "How to apply a Text Symbol to labels of a layer" below to see how to apply this text symbol to a label class
```

### How to apply a Text Symbol to label of a layer
```csharp
await QueuedTask.Run(() =>
  {
    var cimMap = activeMap.GetDefinition();

    CIMTextSymbol simpleTextSymbol = SymbolFactory.Instance.ConstructTextSymbol(ColorFactory.Instance.GreenRGB, 8.5, "Corbel", "Regular");
    var lyrDefn = theLayerToLabel.GetDefinition() as CIMFeatureLayer;
    //Get the label classes - we need the first one
    var listLabelClasses = lyrDefn.LabelClasses.ToList();
    var theLabelClass = listLabelClasses.FirstOrDefault();
    //Place all labels horizontally
    theLabelClass.StandardLabelPlacementProperties.LineLabelPosition.Horizontal = true;
    //theLabelClass.MaplexLabelPlacementProperties.AlignLabelToLineDirection = true;
    //Set the label classes' symbol to the custom text symbol
    theLabelClass.TextSymbol.Symbol = simpleTextSymbol;
    lyrDefn.LabelClasses = listLabelClasses.ToArray(); //Set the labelClasses back
    theLayerToLabel.SetDefinition(lyrDefn);
    (theLayerToLabel as FeatureLayer).SetLabelVisibility(true);
  });
```





<!-- Manually modify page only after this tag -->



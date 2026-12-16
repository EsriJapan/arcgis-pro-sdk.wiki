```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/18/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```


Click this link to view [ArcGISLayout.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/ArcGISLayout.daml.xml).
<ul><li><a href="#controls">controls</a></li>
<ul>
<li><a href="#button">button</a></li>
<li><a href="#combobox">comboBox</a></li>
<li><a href="#checkbox">checkBox</a></li>
<li><a href="#customcontrol">customControl</a></li>
<li><a href="#dynamicmenu">dynamicMenu</a></li>
<li><a href="#editbox">editBox</a></li>
<li><a href="#labelcontrol">labelControl</a></li>
<li><a href="#spinner">spinner</a></li>
<li><a href="#tool">tool</a></li>
</ul>
<li><a href="#categories">categories</a></li>
<li><a href="#conditions">conditions</a></li>
<li><a href="#dockpanes">dockpanes</a></li>
<li><a href="#galleries">galleries</a></li>
<li><a href="#groups">groups</a></li>
<li><a href="#insertsheet">insertsheet</a></li>
<li><a href="#menus">menus</a></li>
<li><a href="#minitoolbars">minitoolbars</a></li>
<li><a href="#modules">modules</a></li>
<li><a href="#palettes">palettes</a></li>
<ul>
<li><a href="#buttonpalette">buttonPalette</a></li>
<li><a href="#toolpalette">toolPalette</a></li>
</ul>
<li><a href="#panes">panes</a></li>
<li><a href="#propertysheets">propertysheets</a></li>
<li><a href="#splitbuttons">splitbuttons</a></li>
<li><a href="#subgroups">subgroups</a></li>
<li><a href="#tabgroups">tabgroups</a></li>
<li><a href="#tabs">tabs</a></li>
<li><a href="#toolbars">toolbars</a></li>
</ul>

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layout_measureCurrentTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure<br/>ID: esri_layout_measureCurrentTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_activateMap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ActivateMapFrame32.png"></span></td><td>Name: Activate<br/>ID: esri_layouts_activateMap<br/>Condition: esri_layouts_activateMapEnabled</td></tr>
<tr><td></td><td>Name: Add Guide<br/>ID: esri_layouts_addGuide</td></tr>
<tr><td><span title="esri_layouts_addGuides"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddGuides32.png"></span></td><td>Name: Add Multiple Guides<br/>ID: esri_layouts_addGuides</td></tr>
<tr><td><span title="esri_layouts_addToSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd16.png"></span></td><td>Name: Add To Current Selection<br/>ID: esri_layouts_addToSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_addVerticesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td><td>Name: Add<br/>ID: esri_layouts_addVerticesButton</td></tr>
<tr><td><span title="esri_layouts_alignBottom"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignBottom16.png"></span></td><td>Name: Align Bottom<br/>ID: esri_layouts_alignBottom<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_alignCenter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignCenter16.png"></span></td><td>Name: Align Center<br/>ID: esri_layouts_alignCenter<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_alignLeft"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignLeft16.png"></span></td><td>Name: Align Left<br/>ID: esri_layouts_alignLeft<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_alignMiddle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignMiddle16.png"></span></td><td>Name: Align Middle<br/>ID: esri_layouts_alignMiddle<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_alignRight"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignRight16.png"></span></td><td>Name: Align Right<br/>ID: esri_layouts_alignRight<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_alignTop"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignTop16.png"></span></td><td>Name: Align Top<br/>ID: esri_layouts_alignTop<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td></td><td>Name: Align To Page<br/>ID: esri_layouts_alignToPage<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_andSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodSelect16.png"></span></td><td>Name: Select From Current Selection<br/>ID: esri_layouts_andSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_aviationNorthArrowStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_aviationNorthArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_backgroundStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_backgroundStyleButton</td></tr>
<tr><td><span title="esri_layouts_borderStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_borderStyleButton</td></tr>
<tr><td><span title="esri_layouts_bringForward"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_Forward32.png"></span></td><td>Name: Bring Forward<br/>ID: esri_layouts_bringForward<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_bringToFront"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Bring To Front<br/>ID: esri_layouts_bringToFront<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_browseExportPresetsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOpen16.png"></span></td><td>Name: Open preset<br/>ID: esri_layouts_browseExportPresetsButton</td></tr>
<tr><td></td><td>Name: To Bezier Curve<br/>ID: esri_layouts_changesegment_ToBezierCurveCommand</td></tr>
<tr><td></td><td>Name: To Circular Arc<br/>ID: esri_layouts_changesegment_ToCircularArcCommand</td></tr>
<tr><td></td><td>Name: To Line<br/>ID: esri_layouts_changesegment_ToLineCommand</td></tr>
<tr><td><span title="esri_layouts_chartOpenButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_chartOpenButton</td></tr>
<tr><td><span title="esri_layouts_clearSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_layouts_clearSelectionButton</td></tr>
<tr><td><span title="esri_layouts_clearSketchButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchDiscard32.png"></span></td><td>Name: Cancel<br/>ID: esri_layouts_clearSketchButton</td></tr>
<tr><td><span title="esri_layouts_colorSelectorButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_colorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_continueVerticesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue<br/>ID: esri_layouts_continueVerticesButton<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_ConvertToFeaturesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GridToFeatures16.png"></span></td><td>Name: Convert To Features<br/>ID: esri_layouts_ConvertToFeaturesButton</td></tr>
<tr><td><span title="esri_layouts_ConvertToGraphicsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutConvertToGraphics16.png"></span></td><td>Name: Convert To Graphics<br/>ID: esri_layouts_ConvertToGraphicsButton</td></tr>
<tr><td><span title="esri_layouts_createLegendPatchButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CreateLegendPath32.png"></span></td><td>Name: Save Shape As Legend Patch<br/>ID: esri_layouts_createLegendPatchButton</td></tr>
<tr><td><span title="esri_layouts_createNewSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodNew16.png"></span></td><td>Name: Create New Selection<br/>ID: esri_layouts_createNewSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_createThumbnail"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create Thumbnail<br/>ID: esri_layouts_createThumbnail</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_layouts_customNewLayoutButton</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_layouts_customPageSizeButton</td></tr>
<tr><td><span title="esri_layouts_customPageSizeFromPrinter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectPrinterSize16.png"></span></td><td>Name: Page from Printer<br/>ID: esri_layouts_customPageSizeFromPrinter</td></tr>
<tr><td><span title="esri_layouts_deactivateMap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td><td>Name: Close Activation<br/>ID: esri_layouts_deactivateMap</td></tr>
<tr><td><span title="esri_layouts_defaultElevationGuideBarStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultElevationGuideBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultGlossaryTableStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultGlossaryTableStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultLegendStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultLegendStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultLineStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultLineStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultMapGridStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultMapGridStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultMeterReferenceStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultMeterReferenceStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultNorthArrowStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultNorthArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultPointStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultPointStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultPolygonStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultPolygonStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultProductFeatureGuideStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultProductFeatureGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultProductGridStreetIndexButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultProductGridStreetIndexButton</td></tr>
<tr><td><span title="esri_layouts_defaultScaleBarStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultScaleBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultSlopeGuideStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultSlopeGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultTableFrameStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultTableFrameStyleButton</td></tr>
<tr><td><span title="esri_layouts_defaultTextStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_defaultTextStyleButton</td></tr>
<tr><td><span title="esri_layouts_defineSeries"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td><td>Name: Map Series<br/>ID: esri_layouts_defineSeries</td></tr>
<tr><td><span title="esri_layouts_deleteSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_deleteSelectionButton</td></tr>
<tr><td><span title="esri_layouts_DeleteVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Delete Vertex<br/>ID: esri_layouts_DeleteVertexContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_deleteVerticesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_deleteVerticesButton</td></tr>
<tr><td><span title="esri_layouts_distributeHorizontalCenters"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeHorizontally16.png"></span></td><td>Name: Distribute Horizontal Centers<br/>ID: esri_layouts_distributeHorizontalCenters<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_distributeHorizontalSpacing"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DistributeHorizontalSpacing16.png"></span></td><td>Name: Distribute Horizontally<br/>ID: esri_layouts_distributeHorizontalSpacing<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_distributeVerticalCenters"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeVertically16.png"></span></td><td>Name: Distribute Vertical Centers<br/>ID: esri_layouts_distributeVerticalCenters<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_distributeVerticalSpacing"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DistributeVerticalSpacing16.png"></span></td><td>Name: Distribute Vertically<br/>ID: esri_layouts_distributeVerticalSpacing<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td></td><td>ID: esri_layouts_dummyButton<br/>Condition: false</td></tr>
<tr><td><span title="esri_layouts_editTextButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Edit Text<br/>ID: esri_layouts_editTextButton</td></tr>
<tr><td><span title="esri_layouts_editVerticesContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_layouts_editVerticesContext<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_EditVerticesContinue"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue Feature<br/>ID: esri_layouts_EditVerticesContinue<br/>Condition: esri_layouts_EditingMapCondition</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_elevationGuideBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_exportMapSeries"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport16.png"></span></td><td>Name: Export To File...<br/>ID: esri_layouts_exportMapSeries</td></tr>
<tr><td><span title="esri_layouts_findReplaceButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFindText32.png"></span></td><td>Name: Find and Replace<br/>ID: esri_layouts_findReplaceButton</td></tr>
<tr><td><span title="esri_layouts_finishSketchButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Finish<br/>ID: esri_layouts_finishSketchButton<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_fitToMarginHeight"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FitHeightToMargins16.png"></span></td><td>Name: Fit To Margin Height<br/>ID: esri_layouts_fitToMarginHeight<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_fitToMargins"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FitToMargins16.png"></span></td><td>Name: Fit To Margins<br/>ID: esri_layouts_fitToMargins<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_fitToMarginWidth"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FitWidthToMargins16.png"></span></td><td>Name: Fit To Margin Width<br/>ID: esri_layouts_fitToMarginWidth<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_flipHorizontal"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipHorizontal16.png"></span></td><td>Name: Flip Horizontal<br/>ID: esri_layouts_flipHorizontal<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_flipVertical"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipVertical16.png"></span></td><td>Name: Flip Vertical<br/>ID: esri_layouts_flipVertical<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_glossaryTableStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_glossaryTableStyleButton</td></tr>
<tr><td><span title="esri_layouts_groupSelectedElementsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementGroup16.png"></span></td><td>Name: Group<br/>ID: esri_layouts_groupSelectedElementsButton</td></tr>
<tr><td><span title="esri_layouts_hyperlinkButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextHyperlink32.png"></span></td><td>Name: Hyperlink<br/>ID: esri_layouts_hyperlinkButton</td></tr>
<tr><td><span title="esri_layouts_importLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ImportLayout32.png"></span></td><td>Name: Import Layout<br/>ID: esri_layouts_importLayout<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importLayoutContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ImportLayout32.png"></span></td><td>Name: Import<br/>ID: esri_layouts_importLayoutContext<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importMap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td><td>Name: Import Map<br/>ID: esri_layouts_importMap<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importMapContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td><td>Name: Import<br/>ID: esri_layouts_importMapContext<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_importPAGX"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ImportLayout32.png"></span></td><td>Name: Import layout file...<br/>ID: esri_layouts_importPAGX</td></tr>
<tr><td><span title="esri_layouts_importThumbnail"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import Thumbnail<br/>ID: esri_layouts_importThumbnail</td></tr>
<tr><td><span title="esri_layouts_InsertVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Add Vertex<br/>ID: esri_layouts_InsertVertexContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_intersectShapes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Intersect16.png"></span></td><td>Name: Intersect<br/>ID: esri_layouts_intersectShapes<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td></td><td>Name: Keep the last tool active<br/>ID: esri_layouts_lastToolActive</td></tr>
<tr><td><span title="esri_layouts_layoutPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_layoutPropertiesButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_legendStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_legendStyleButton</td></tr>
<tr><td><span title="esri_layouts_lineStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_lineStyleButton</td></tr>
<tr><td><span title="esri_layouts_makeSameHeight"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMakeSameHeight16.png"></span></td><td>Name: Make Same Height<br/>ID: esri_layouts_makeSameHeight<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_makeSameSize"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMakeSameSize16.png"></span></td><td>Name: Make Same Size<br/>ID: esri_layouts_makeSameSize<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_makeSameWidth"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMakeSameWidth16.png"></span></td><td>Name: Make Same Width<br/>ID: esri_layouts_makeSameWidth<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_mapGridStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_mapGridStyleButton</td></tr>
<tr><td><span title="esri_layouts_mapOpenButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_mapOpenButton</td></tr>
<tr><td><span title="esri_layouts_mapSeriesPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_mapSeriesPropertiesButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_mapSeriesRefreshButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesRefresh32.png"></span></td><td>Name: Refresh Map Series<br/>ID: esri_layouts_mapSeriesRefreshButton</td></tr>
<tr><td><span title="esri_layouts_meterReferenceStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_meterReferenceStyleButton</td></tr>
<tr><td><span title="esri_layouts_MoveContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Move...<br/>ID: esri_layouts_MoveContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_MoveToContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td><td>Name: Move To...<br/>ID: esri_layouts_MoveToContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_moveVerticesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td><td>Name: Normal<br/>ID: esri_layouts_moveVerticesButton</td></tr>
<tr><td><span title="esri_layouts_navigateContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_navigateContext<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_newCustomGridButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: New Custom Grid<br/>ID: esri_layouts_newCustomGridButton</td></tr>
<tr><td><span title="esri_layouts_newExtentIndicatorButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td><td>Name: Extent Indicator<br/>ID: esri_layouts_newExtentIndicatorButton</td></tr>
<tr><td><span title="esri_layouts_newGlossaryTableButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GlossaryTable32.png"></span></td><td>Name: Glossary Table<br/>ID: esri_layouts_newGlossaryTableButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newProductFeatureGuideButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMGNF32.png"></span></td><td>Name: Map Product Feature Guide<br/>ID: esri_layouts_newProductFeatureGuideButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newProductGridStreetIndexButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMStreetIndex32.png"></span></td><td>Name: Index To Streets<br/>ID: esri_layouts_newProductGridStreetIndexButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newSlopeGuideButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SlopeGuide32.png"></span></td><td>Name: Slope Guide<br/>ID: esri_layouts_newSlopeGuideButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_northArrowStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_northArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_nudgeDown"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeDown16.png"></span></td><td>Name: Nudge Down<br/>ID: esri_layouts_nudgeDown<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_nudgeLeft"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeLeft16.png"></span></td><td>Name: Nudge Left<br/>ID: esri_layouts_nudgeLeft<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_nudgeRight"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeRight16.png"></span></td><td>Name: Nudge Right<br/>ID: esri_layouts_nudgeRight<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_nudgeUp"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeUp16.png"></span></td><td>Name: Nudge Up<br/>ID: esri_layouts_nudgeUp<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_layouts_openSelectionSettings</td></tr>
<tr><td></td><td>Name: Import Web Map Or Print Web Map...<br/>ID: esri_layouts_openWebMapFromFileButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_outlineColorSelectorButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_outlineColorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_overrideLayerVisibilityButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerVisibilityOverride16.png"></span></td><td>Name: Layer Visibility<br/>ID: esri_layouts_overrideLayerVisibilityButton</td></tr>
<tr><td><span title="esri_layouts_pageFixedZoomInButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomIn16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_layouts_pageFixedZoomInButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageFixedZoomOutButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomOut16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_layouts_pageFixedZoomOutButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageNavigate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Navigate To page<br/>ID: esri_layouts_pageNavigate</td></tr>
<tr><td><span title="esri_layouts_pageNextExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td><td>Name: Next Extent<br/>ID: esri_layouts_pageNextExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pagePrevExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_layouts_pagePrevExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoom100PercentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomTo100Percent16.png"></span></td><td>Name: Zoom To 100%<br/>ID: esri_layouts_pageZoom100PercentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowDownLongTail16.png"></span></td><td>Name: Page Down<br/>ID: esri_layouts_pageZoomDownButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_pageZoomFullButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td><td>Name: Zoom To Page<br/>ID: esri_layouts_pageZoomFullButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomLeftButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowLeft16.png"></span></td><td>Name: Page Left<br/>ID: esri_layouts_pageZoomLeftButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_pageZoomPageWidthButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPageWidth16.png"></span></td><td>Name: Page Width<br/>ID: esri_layouts_pageZoomPageWidthButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_pageZoomRightButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowRight16.png"></span></td><td>Name: Page Right<br/>ID: esri_layouts_pageZoomRightButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_pageZoomToSelected"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Selected<br/>ID: esri_layouts_pageZoomToSelected<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td><span title="esri_layouts_pageZoomUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowUpLongTail16.png"></span></td><td>Name: Page Up<br/>ID: esri_layouts_pageZoomUpButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_pointStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_pointStyleButton</td></tr>
<tr><td><span title="esri_layouts_polygonStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_polygonStyleButton</td></tr>
<tr><td><span title="esri_layouts_printMapSeries"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPrint16.png"></span></td><td>Name: Print...<br/>ID: esri_layouts_printMapSeries</td></tr>
<tr><td><span title="esri_layouts_productFeatureGuideStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_productFeatureGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_productGridStreetIndexStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_productGridStreetIndexStyleButton</td></tr>
<tr><td><span title="esri_layouts_projectContainer_NewLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew32.png"></span></td><td>Name: New Layout<br/>ID: esri_layouts_projectContainer_NewLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_ExportLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export To File...<br/>ID: esri_layouts_projectItem_ExportLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_LayoutProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_projectItem_LayoutProperties</td></tr>
<tr><td><span title="esri_layouts_projectItem_OpenLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td><td>Name: Open<br/>ID: esri_layouts_projectItem_OpenLayout</td></tr>
<tr><td><span title="esri_layouts_projectItem_RemoveLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard16.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_projectItem_RemoveLayout</td></tr>
<tr><td></td><td>Name: Remove All Guides<br/>ID: esri_layouts_removeAllGuides</td></tr>
<tr><td><span title="esri_layouts_removeExtentIndicatorButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_removeExtentIndicatorButton</td></tr>
<tr><td><span title="esri_layouts_removeFromSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodRemove16.png"></span></td><td>Name: Remove From Current Selection<br/>ID: esri_layouts_removeFromSelectionButton<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_removeGridButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_layouts_removeGridButton</td></tr>
<tr><td></td><td>Name: Remove Guide<br/>ID: esri_layouts_removeGuide</td></tr>
<tr><td><span title="esri_layouts_removeHyperlinkContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnlinkBlue32.png"></span></td><td>Name: Remove Hyperlink<br/>ID: esri_layouts_removeHyperlinkContext</td></tr>
<tr><td><span title="esri_layouts_removeLegendItemButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeLegendItemButton</td></tr>
<tr><td><span title="esri_layouts_removeOverlapShapes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_RemoveOverlap16.png"></span></td><td>Name: Remove Overlap<br/>ID: esri_layouts_removeOverlapShapes<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_removeTableFrameFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_layouts_removeTableFrameFieldButton</td></tr>
<tr><td></td><td>Name: Create an empty map frame<br/>ID: esri_layouts_reshapeMapFrameSource_Empty<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Create a new map<br/>ID: esri_layouts_reshapeMapFrameSource_New<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Use selected map in project window<br/>ID: esri_layouts_reshapeMapFrameSource_Project<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Show properties after sketching<br/>ID: esri_layouts_reshapeMapFrameSource_Properties<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Resize elements<br/>ID: esri_layouts_resizeElements</td></tr>
<tr><td><span title="esri_layouts_ReverseDirectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_layouts_ReverseDirectionContextMenuItem</td></tr>
<tr><td><span title="esri_layouts_rotateLeft"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterGeoRefRotateLeft16.png"></span></td><td>Name: Rotate Left 90°<br/>ID: esri_layouts_rotateLeft<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_rotateRight"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterGeoRefRotateRight16.png"></span></td><td>Name: Rotate Right 90°<br/>ID: esri_layouts_rotateRight<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_saveAsDefaultLegendItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save As Default<br/>ID: esri_layouts_saveAsDefaultLegendItem</td></tr>
<tr><td><span title="esri_layouts_saveAsDefaultTableFrameField"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save As Default<br/>ID: esri_layouts_saveAsDefaultTableFrameField</td></tr>
<tr><td><span title="esri_layouts_saveAsStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td><td>Name: Save To Style<br/>ID: esri_layouts_saveAsStyleButton</td></tr>
<tr><td><span title="esri_layouts_scaleBarStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_scaleBarStyleButton</td></tr>
<tr><td><span title="esri_layouts_selectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_layouts_selectAllButton</td></tr>
<tr><td><span title="esri_layouts_selectContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Select<br/>ID: esri_layouts_selectContext<br/>Condition: esri_layouts_layoutPaneOrAnyReportPaneCondition</td></tr>
<tr><td></td><td>Name: Select page from printer...<br/>ID: esri_layouts_selectPageFromPrinter</td></tr>
<tr><td><span title="esri_layouts_sendBackward"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_Backward32.png"></span></td><td>Name: Send Backward<br/>ID: esri_layouts_sendBackward<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_sendToBack"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_To_Back32.png"></span></td><td>Name: Send To Back<br/>ID: esri_layouts_sendToBack<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td></td><td>Name: Set As Default<br/>ID: esri_layouts_setDefaultSymbol<br/>Condition: esri_layouts_singleElementSelectedCondition</td></tr>
<tr><td><span title="esri_layouts_shadowStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_shadowStyleButton</td></tr>
<tr><td><span title="esri_layouts_showAviationNorthArrowStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format North Arrow<br/>ID: esri_layouts_showAviationNorthArrowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showBackgroundStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Background<br/>ID: esri_layouts_showBackgroundStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showBorderStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Border<br/>ID: esri_layouts_showBorderStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showElementDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_showElementDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showElementDockPaneButtonForView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_showElementDockPaneButtonForView<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showElevationGuideBarStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Elevation Guide Bar<br/>ID: esri_layouts_showElevationGuideBarStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showExtentIndicatorLeaderButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td><td>Name: Show/Hide Leader<br/>ID: esri_layouts_showExtentIndicatorLeaderButton</td></tr>
<tr><td><span title="esri_layouts_showFirstMapSeriesPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td><td>Name: First Page<br/>ID: esri_layouts_showFirstMapSeriesPageButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showGlossaryTableStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Glossary Table<br/>ID: esri_layouts_showGlossaryTableStyleDockPaneButton</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_layouts_showHideGuides</td></tr>
<tr><td></td><td>Name: Margins<br/>ID: esri_layouts_showHideMargins</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_layouts_showHideRulers</td></tr>
<tr><td><span title="esri_layouts_showLastMapSeriesPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td><td>Name: Last Page<br/>ID: esri_layouts_showLastMapSeriesPageButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showLeader"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td><td>Name: Show/Hide Leader<br/>ID: esri_layouts_showLeader</td></tr>
<tr><td><span title="esri_layouts_showLegendItemStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Legend Item<br/>ID: esri_layouts_showLegendItemStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showLegendStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Legend<br/>ID: esri_layouts_showLegendStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showLineSymbolDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showLineSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showMapGridStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Map Grid<br/>ID: esri_layouts_showMapGridStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showMeterReferenceStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Meter Reference Guide<br/>ID: esri_layouts_showMeterReferenceStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showNextMapSeriesPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowRight16.png"></span></td><td>Name: Next Page<br/>ID: esri_layouts_showNextMapSeriesPageButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showNorthArrowStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format North Arrow<br/>ID: esri_layouts_showNorthArrowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showPointSymbolDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showPointSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showPolygonSymbolDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Symbol<br/>ID: esri_layouts_showPolygonSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showPreviousMapSeriesPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowLeft16.png"></span></td><td>Name: Previous Page<br/>ID: esri_layouts_showPreviousMapSeriesPageButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_showProductFeatureGuideStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Map Product Feature Guide<br/>ID: esri_layouts_showProductFeatureGuideStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showProductGridStreetIndexStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Index To Streets<br/>ID: esri_layouts_showProductGridStreetIndexStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showProofingDialogButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpellCheck32.png"></span></td><td>Name: Proofing Options<br/>ID: esri_layouts_showProofingDialogButton</td></tr>
<tr><td><span title="esri_layouts_showRulerProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers32.png"></span></td><td>Name: Ruler Properties<br/>ID: esri_layouts_showRulerProperties</td></tr>
<tr><td><span title="esri_layouts_showScaleBarStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Scale Bar<br/>ID: esri_layouts_showScaleBarStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showShadowStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Shadow<br/>ID: esri_layouts_showShadowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showSlopeGuideStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Slope Guide<br/>ID: esri_layouts_showSlopeGuideStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showSpellCheckPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpellCheck32.png"></span></td><td>Name: Check Spelling<br/>ID: esri_layouts_showSpellCheckPane</td></tr>
<tr><td><span title="esri_layouts_showTableFrameFieldStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Table Frame Field<br/>ID: esri_layouts_showTableFrameFieldStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showTableFrameStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Scale Bar<br/>ID: esri_layouts_showTableFrameStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showTextSymbolDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format Text Symbol<br/>ID: esri_layouts_showTextSymbolDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_showTopoNorthArrowStyleDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Format North Arrow<br/>ID: esri_layouts_showTopoNorthArrowStyleDockPaneButton</td></tr>
<tr><td><span title="esri_layouts_simulateOverprint"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OverprintSimulate32.png"></span></td><td>Name: Simulate Overprint<br/>ID: esri_layouts_simulateOverprint</td></tr>
<tr><td><span title="esri_layouts_slopeGuideStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_slopeGuideStyleButton</td></tr>
<tr><td><span title="esri_layouts_subtractShapes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Subtract16.png"></span></td><td>Name: Subtract<br/>ID: esri_layouts_subtractShapes<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_tableFrameStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_tableFrameStyleButton</td></tr>
<tr><td><span title="esri_layouts_tableOpenButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Open<br/>ID: esri_layouts_tableOpenButton</td></tr>
<tr><td><span title="esri_layouts_textAndGraphicsPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_layouts_textAndGraphicsPropertiesButton</td></tr>
<tr><td><span title="esri_layouts_textColorSelectorButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td><td>Name: More Colors...<br/>ID: esri_layouts_textColorSelectorButton</td></tr>
<tr><td><span title="esri_layouts_textStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_textStyleButton</td></tr>
<tr><td><span title="esri_layouts_textSymbolDecreaseSizeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td><td>Name: Decrease Font Size<br/>ID: esri_layouts_textSymbolDecreaseSizeButton</td></tr>
<tr><td><span title="esri_layouts_textSymbolIncreaseSizeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td><td>Name: Grow Font<br/>ID: esri_layouts_textSymbolIncreaseSizeButton</td></tr>
<tr><td><span title="esri_layouts_toggleLockSelectedElementsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td><td>Name: Lock/Unlock<br/>ID: esri_layouts_toggleLockSelectedElementsButton</td></tr>
<tr><td><span title="esri_layouts_topoNorthArrowStyleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: More...<br/>ID: esri_layouts_topoNorthArrowStyleButton</td></tr>
<tr><td><span title="esri_layouts_toRectangleText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ConvertToRectangleText32.png"></span></td><td>Name: Convert To Rectangle Text<br/>ID: esri_layouts_toRectangleText<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_toStraightText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ConvertToStraightText32.png"></span></td><td>Name: Convert To Straight Text<br/>ID: esri_layouts_toStraightText<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_ungroupSelectedElementsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementUnGroup16.png"></span></td><td>Name: Ungroup<br/>ID: esri_layouts_ungroupSelectedElementsButton</td></tr>
<tr><td><span title="esri_layouts_unionShapes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Union16.png"></span></td><td>Name: Union<br/>ID: esri_layouts_unionShapes<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_zoomToLastMapView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToMapExtent16.png"></span></td><td>Name: Zoom To Last Active Map<br/>ID: esri_layouts_zoomToLastMapView</td></tr>
<tr><td><span title="esri_mapping_elementSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingElement16.png"></span></td><td>Name: Element Snapping<br/>ID: esri_mapping_elementSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_guideSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td><td>Name: Guide Snapping<br/>ID: esri_mapping_guideSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_marginsSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PrintMarginSnapping16.png"></span></td><td>Name: Printer Margin Snapping<br/>ID: esri_mapping_marginsSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_mapping_pageSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PageSnapping16.png"></span></td><td>Name: Page Snapping<br/>ID: esri_mapping_pageSnappingButton<br/>Condition: esri_mapping_layoutPane</td></tr>
<tr><td><span title="esri_presentations_activateMapButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td><td>Name: Activate<br/>ID: esri_presentations_activateMapButton</td></tr>
<tr><td></td><td>Name: Add Guide<br/>ID: esri_presentations_addGuide</td></tr>
<tr><td></td><td>Name: Add Multiple Guides<br/>ID: esri_presentations_addGuides</td></tr>
<tr><td><span title="esri_presentations_copyItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_presentations_copyItemsButton</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_presentations_customPageSizeButton</td></tr>
<tr><td><span title="esri_presentations_customPageSizeFromPrinter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectPrinterSize16.png"></span></td><td>Name: Page from Printer<br/>ID: esri_presentations_customPageSizeFromPrinter</td></tr>
<tr><td><span title="esri_presentations_cutItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_presentations_cutItemsButton</td></tr>
<tr><td><span title="esri_presentations_deactivateMapButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td><td>Name: Close Activation<br/>ID: esri_presentations_deactivateMapButton</td></tr>
<tr><td><span title="esri_presentations_deleteItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_presentations_deleteItemsButton</td></tr>
<tr><td><span title="esri_presentations_deletePresentationsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_presentations_deletePresentationsButton</td></tr>
<tr><td><span title="esri_presentations_duplicateItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DuplicateItem32.png"></span></td><td>Name: Duplicate<br/>ID: esri_presentations_duplicateItemsButton</td></tr>
<tr><td><span title="esri_presentations_editCopyButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_presentations_editCopyButton<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_editCutButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_presentations_editCutButton<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_editDeleteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_presentations_editDeleteButton<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_editPasteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_presentations_editPasteButton<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_editPasteSpecialButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste Special<br/>ID: esri_presentations_editPasteSpecialButton<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_elementSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingElement16.png"></span></td><td>Name: Element Snapping<br/>ID: esri_presentations_elementSnappingButton<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td><span title="esri_presentations_exportPresentationFromProjectItemButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export To File...<br/>ID: esri_presentations_exportPresentationFromProjectItemButton</td></tr>
<tr><td><span title="esri_presentations_fadeTransitionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Fade32.png"></span></td><td>Name: Fade<br/>ID: esri_presentations_fadeTransitionButton</td></tr>
<tr><td><span title="esri_presentations_findReplaceButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFindText32.png"></span></td><td>Name: Find and Replace<br/>ID: esri_presentations_findReplaceButton</td></tr>
<tr><td><span title="esri_presentations_fixedZoomInButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_presentations_fixedZoomInButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_fixedZoomOutButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_presentations_fixedZoomOutButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_flyTransitionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationFlyTransition32.png"></span></td><td>Name: Fly<br/>ID: esri_presentations_flyTransitionButton</td></tr>
<tr><td><span title="esri_presentations_fullMapExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td><td>Name: Zoom Full Extent<br/>ID: esri_presentations_fullMapExtentButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_fullPageExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage32.png"></span></td><td>Name: Full Extent<br/>ID: esri_presentations_fullPageExtentButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_fullScreenButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationFullScreen32.png"></span></td><td>Name: Full Screen<br/>ID: esri_presentations_fullScreenButton</td></tr>
<tr><td><span title="esri_presentations_guideSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td><td>Name: Guide Snapping<br/>ID: esri_presentations_guideSnappingButton<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td></td><td>Name: Hide<br/>ID: esri_presentations_hidePageItemsButton</td></tr>
<tr><td><span title="esri_presentations_hopFlyTransitionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimHopTransition32.png"></span></td><td>Name: Hop<br/>ID: esri_presentations_hopFlyTransitionButton</td></tr>
<tr><td><span title="esri_presentations_importPresentationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import Presentation<br/>ID: esri_presentations_importPresentationButton</td></tr>
<tr><td><span title="esri_presentations_ImportSpeakerNotes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ImportSpeakerNotes32.png"></span></td><td>Name: Import Speaker Notes<br/>ID: esri_presentations_ImportSpeakerNotes<br/>Condition: esri_presentations_hasPagesCondition</td></tr>
<tr><td><span title="esri_presentations_insertBlankPresentationPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertBlankPageType32.png"></span></td><td>Name: Blank<br/>ID: esri_presentations_insertBlankPresentationPageButton</td></tr>
<tr><td><span title="esri_presentations_insertImagePresentationPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertNewImagePage32.png"></span></td><td>Name: Image<br/>ID: esri_presentations_insertImagePresentationPageButton</td></tr>
<tr><td><span title="esri_presentations_insertPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertPageBelow32.png"></span></td><td>Name: Insert<br/>ID: esri_presentations_insertPageButton</td></tr>
<tr><td><span title="esri_presentations_insertVideoPresentationPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertNewVideoPage32.png"></span></td><td>Name: Video<br/>ID: esri_presentations_insertVideoPresentationPageButton</td></tr>
<tr><td><span title="esri_presentations_linearFlyTransitionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimLinearTransition32.png"></span></td><td>Name: Linear<br/>ID: esri_presentations_linearFlyTransitionButton</td></tr>
<tr><td><span title="esri_presentations_lockUnlockItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td><td>Name: Lock/Unlock<br/>ID: esri_presentations_lockUnlockItemsButton</td></tr>
<tr><td><span title="esri_presentations_navigatePageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_presentations_navigatePageButton</td></tr>
<tr><td><span title="esri_presentations_newPresentationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertNewPresentation32.png"></span></td><td>Name: New Presentation<br/>ID: esri_presentations_newPresentationButton</td></tr>
<tr><td><span title="esri_presentations_newPresentationButtonDuplicate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertNewPresentation32.png"></span></td><td>Name: New Presentation<br/>ID: esri_presentations_newPresentationButtonDuplicate</td></tr>
<tr><td><span title="esri_presentations_nextMapExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td><td>Name: Next Extent<br/>ID: esri_presentations_nextMapExtentButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_nextPageExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td><td>Name: Next Extent<br/>ID: esri_presentations_nextPageExtentButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_noneTransitionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyMapFrame32.png"></span></td><td>Name: None<br/>ID: esri_presentations_noneTransitionButton</td></tr>
<tr><td><span title="esri_presentations_openMapButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Open Map<br/>ID: esri_presentations_openMapButton</td></tr>
<tr><td><span title="esri_presentations_openMapForPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td><td>Name: Open Map For This Page<br/>ID: esri_presentations_openMapForPageButton</td></tr>
<tr><td><span title="esri_presentations_openPageSetupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPortrait32.png"></span></td><td>Name: Open Page Setup<br/>ID: esri_presentations_openPageSetupButton</td></tr>
<tr><td><span title="esri_presentations_openPresentationViewButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationView32.png"></span></td><td>Name: Open<br/>ID: esri_presentations_openPresentationViewButton</td></tr>
<tr><td><span title="esri_presentations_openPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Open Properties<br/>ID: esri_presentations_openPropertiesButton</td></tr>
<tr><td><span title="esri_presentations_pageSnappingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PageSnapping16.png"></span></td><td>Name: Page Snapping<br/>ID: esri_presentations_pageSnappingButton<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td><span title="esri_presentations_pageZoomDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowDownLongTail16.png"></span></td><td>Name: Page Down<br/>ID: esri_presentations_pageZoomDownButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_pageZoomLeftButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowLeft16.png"></span></td><td>Name: Page Left<br/>ID: esri_presentations_pageZoomLeftButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_pageZoomRightButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowRight16.png"></span></td><td>Name: Page Right<br/>ID: esri_presentations_pageZoomRightButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_pageZoomToSelected"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Selected<br/>ID: esri_presentations_pageZoomToSelected<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td><span title="esri_presentations_pageZoomUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowUpLongTail16.png"></span></td><td>Name: Page Up<br/>ID: esri_presentations_pageZoomUpButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_pasteItemsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_presentations_pasteItemsButton</td></tr>
<tr><td><span title="esri_presentations_preloadAllMaps"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PreloadMaps32.png"></span></td><td>Name: Preload Maps<br/>ID: esri_presentations_preloadAllMaps</td></tr>
<tr><td><span title="esri_presentations_prevMapExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_presentations_prevMapExtentButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_prevPageExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_presentations_prevPageExtentButton<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td></td><td>Name: Refresh Thumbnail<br/>ID: esri_presentations_refreshThumbnail<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td></td><td>Name: Remove All Guides<br/>ID: esri_presentations_removeAllGuides</td></tr>
<tr><td></td><td>Name: Remove Guide<br/>ID: esri_presentations_removeGuide</td></tr>
<tr><td><span title="esri_presentations_SaveSpeakerNotes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DownloadSpeakerNotes32.png"></span></td><td>Name: Save Speaker Notes<br/>ID: esri_presentations_SaveSpeakerNotes<br/>Condition: esri_presentations_hasSpeakerNotesCondition</td></tr>
<tr><td><span title="esri_presentations_selectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_presentations_selectAllButton</td></tr>
<tr><td><span title="esri_presentations_selectButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Select<br/>ID: esri_presentations_selectButton</td></tr>
<tr><td><span title="esri_presentations_ShowFirstPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesFirst24.png"></span></td><td>Name: Show First Page<br/>ID: esri_presentations_ShowFirstPageButton</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_presentations_showHideGuides</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_presentations_showHideRulers</td></tr>
<tr><td><span title="esri_presentations_ShowLastPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesLast24.png"></span></td><td>Name: Show Last Page<br/>ID: esri_presentations_ShowLastPageButton</td></tr>
<tr><td><span title="esri_presentations_showMapPropsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_presentations_showMapPropsButton</td></tr>
<tr><td><span title="esri_presentations_showNextPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesNext24.png"></span></td><td>Name: Show Next Page<br/>ID: esri_presentations_showNextPageButton</td></tr>
<tr><td><span title="esri_presentations_showPagePropsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_presentations_showPagePropsButton</td></tr>
<tr><td><span title="esri_presentations_showPresentationPropsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_presentations_showPresentationPropsButton</td></tr>
<tr><td><span title="esri_presentations_showPreviousPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesPrev24.png"></span></td><td>Name: Show Previous Page<br/>ID: esri_presentations_showPreviousPageButton</td></tr>
<tr><td></td><td>Name: Ruler Properties<br/>ID: esri_presentations_showRulerProperties</td></tr>
<tr><td><span title="esri_presentations_showSpeakerNotes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpeakerNotes32.png"></span></td><td>Name: Notes<br/>ID: esri_presentations_showSpeakerNotes<br/>Condition: esri_presentations_hasActivePageCondition</td></tr>
<tr><td><span title="esri_presentations_swipeFromBottomButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SwipeFromBottom32.png"></span></td><td>Name: Swipe From Bottom<br/>ID: esri_presentations_swipeFromBottomButton</td></tr>
<tr><td><span title="esri_presentations_swipeFromLeftButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SwipeFromLeft32.png"></span></td><td>Name: Swipe From Left<br/>ID: esri_presentations_swipeFromLeftButton</td></tr>
<tr><td><span title="esri_presentations_swipeFromRightButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SwipeFromRight32.png"></span></td><td>Name: Swipe From Right<br/>ID: esri_presentations_swipeFromRightButton</td></tr>
<tr><td><span title="esri_presentations_swipeFromTopButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SwipeFromTop32.png"></span></td><td>Name: Swipe From Top<br/>ID: esri_presentations_swipeFromTopButton</td></tr>
<tr><td></td><td>Name: Unhide<br/>ID: esri_presentations_unhidePageItemsButton</td></tr>
<tr><td></td><td>Name: Refresh All Thumbnails<br/>ID: esri_presentations_updateAllThumbnails<br/>Condition: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td><span title="esri_presentations_zoomToMapselectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td><td>Name: Zoom To Selection<br/>ID: esri_presentations_zoomToMapselectionButton<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_reports_addGroupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Grouping32.png"></span></td><td>Name: Group<br/>ID: esri_reports_addGroupButton<br/>Condition: esri_reports_canAddGroupCondition</td></tr>
<tr><td><span title="esri_reports_addNewReportAboveButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddNewReportAbove32.png"></span></td><td>Name: Add New Report Above<br/>ID: esri_reports_addNewReportAboveButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addNewReportBelowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddNewReportBelow32.png"></span></td><td>Name: Add New Report Below<br/>ID: esri_reports_addNewReportBelowButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addRelatedReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport32.png"></span></td><td>Name: Related Report<br/>ID: esri_reports_addRelatedReportButton<br/>Condition: esri_reports_addRelatedReportCondition</td></tr>
<tr><td><span title="esri_reports_addRelatedReportContextMenuButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport32.png"></span></td><td>Name: New Related Report<br/>ID: esri_reports_addRelatedReportContextMenuButton<br/>Condition: esri_reports_addRelatedReportCondition</td></tr>
<tr><td><span title="esri_reports_addReportLayoutPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layout32.png"></span></td><td>Name: Layout<br/>ID: esri_reports_addReportLayoutPageButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addReportSupplementalPageAboveButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSupplementalPageAbove32.png"></span></td><td>Name: Add Supplemental Page Above<br/>ID: esri_reports_addReportSupplementalPageAboveButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_addReportSupplementalPageBelowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSupplementalPageBelow32.png"></span></td><td>Name: Add Supplemental Page Below<br/>ID: esri_reports_addReportSupplementalPageBelowButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_addReportSupplementalPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewSupplementalSection32.png"></span></td><td>Name: Supplemental Page<br/>ID: esri_reports_addReportSupplementalPageButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_addSubReportAboveButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportAbove32.png"></span></td><td>Name: Add Subreport Above<br/>ID: esri_reports_addSubReportAboveButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addSubReportBelowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportBelow32.png"></span></td><td>Name: Add Subreport Below<br/>ID: esri_reports_addSubReportBelowButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addSubReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report32.png"></span></td><td>Name: Subreport<br/>ID: esri_reports_addSubReportButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_addTemplateRelatedReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport32.png"></span></td><td>Name: Related Report<br/>ID: esri_reports_addTemplateRelatedReportButton<br/>Condition: esri_reports_addRelatedReportCondition</td></tr>
<tr><td></td><td>Name: Align To Subsection<br/>ID: esri_reports_alignToSection</td></tr>
<tr><td><span title="esri_reports_clearSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_reports_clearSelectionButton<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td></td><td>Name: Custom page size...<br/>ID: esri_reports_customPageSizeButton</td></tr>
<tr><td></td><td>Name: Select page from printer...<br/>ID: esri_reports_customPageSizeFromPrinter</td></tr>
<tr><td><span title="esri_reports_deactivateMap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td><td>Name: Close Activation<br/>ID: esri_reports_deactivateMap</td></tr>
<tr><td><span title="esri_reports_editDeleteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_reports_editDeleteButton</td></tr>
<tr><td><span title="esri_reports_editGroupingSortingButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GroupingAndSortingProperties32.png"></span></td><td>Name: Sorting<br/>ID: esri_reports_editGroupingSortingButton<br/>Condition: esri_reports_canAddGroupCondition</td></tr>
<tr><td><span title="esri_reports_editReportLayoutPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditLayoutPage32.png"></span></td><td>Name: Open and Edit Layout<br/>ID: esri_reports_editReportLayoutPageButton<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_expressionPropsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExpressionBuilder32.png"></span></td><td>Name: Expressions<br/>ID: esri_reports_expressionPropsButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_findReplaceButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFindText32.png"></span></td><td>Name: Find and Replace<br/>ID: esri_reports_findReplaceButton</td></tr>
<tr><td><span title="esri_reports_importReportFile"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_reports_importReportFile</td></tr>
<tr><td><span title="esri_reports_layoutPage_LayoutProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_layoutPage_LayoutProperties<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_moveGroupSubsectionDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Group Down<br/>ID: esri_reports_moveGroupSubsectionDownButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_moveGroupSubsectionUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Group Up<br/>ID: esri_reports_moveGroupSubsectionUpButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_moveRelateSectionDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Down<br/>ID: esri_reports_moveRelateSectionDownButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_moveRelateSectionUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Up<br/>ID: esri_reports_moveRelateSectionUpButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_moveReportSectionElementDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Section Down<br/>ID: esri_reports_moveReportSectionElementDownButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_moveReportSectionElementUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Move Section Up<br/>ID: esri_reports_moveReportSectionElementUpButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_navigateContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_reports_navigateContext<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_newLayerReport"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReport32.png"></span></td><td>Name: New Report<br/>ID: esri_reports_newLayerReport<br/>Condition: esri_reports_validReportLayer</td></tr>
<tr><td><span title="esri_reports_NewReport_Keytip"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReport32.png"></span></td><td>Name: New Report<br/>ID: esri_reports_NewReport_Keytip</td></tr>
<tr><td><span title="esri_reports_pageNextExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td><td>Name: Next Extent<br/>ID: esri_reports_pageNextExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_pagePrevExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_reports_pagePrevExtentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_pageZoom100PercentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomTo100Percent16.png"></span></td><td>Name: Zoom To 100%<br/>ID: esri_reports_pageZoom100PercentButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_pageZoomDownButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowDownLongTail16.png"></span></td><td>Name: Page Down<br/>ID: esri_reports_pageZoomDownButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_pageZoomFullButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td><td>Name: Zoom To Page<br/>ID: esri_reports_pageZoomFullButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_pageZoomLeftButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowLeft16.png"></span></td><td>Name: Page Left<br/>ID: esri_reports_pageZoomLeftButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_pageZoomPageWidthButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPageWidth16.png"></span></td><td>Name: Page Width<br/>ID: esri_reports_pageZoomPageWidthButton<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_reports_pageZoomRightButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowRight16.png"></span></td><td>Name: Page Right<br/>ID: esri_reports_pageZoomRightButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_pageZoomToSelected"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Selected<br/>ID: esri_reports_pageZoomToSelected<br/>Condition: esri_layouts_selectedElementsCondition</td></tr>
<tr><td><span title="esri_reports_pageZoomUpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlackArrowUpLongTail16.png"></span></td><td>Name: Page Up<br/>ID: esri_reports_pageZoomUpButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_previewButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportPreview32.png"></span></td><td>Name: Preview<br/>ID: esri_reports_previewButton<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_projectContainer_importReportFile"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td><td>Name: Import Report<br/>ID: esri_reports_projectContainer_importReportFile</td></tr>
<tr><td><span title="esri_reports_projectContainer_NewReport"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReport32.png"></span></td><td>Name: New Report<br/>ID: esri_reports_projectContainer_NewReport</td></tr>
<tr><td><span title="esri_reports_projectItem_OpenReportView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: Open<br/>ID: esri_reports_projectItem_OpenReportView</td></tr>
<tr><td><span title="esri_reports_projectItem_RemoveReport"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard16.png"></span></td><td>Name: Delete<br/>ID: esri_reports_projectItem_RemoveReport</td></tr>
<tr><td><span title="esri_reports_projectItem_ReportProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_projectItem_ReportProperties</td></tr>
<tr><td><span title="esri_reports_removeGroupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove Group<br/>ID: esri_reports_removeGroupButton</td></tr>
<tr><td><span title="esri_reports_removeRelatedReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td><td>Name: Remove Related Report<br/>ID: esri_reports_removeRelatedReportButton</td></tr>
<tr><td><span title="esri_reports_removeReportSectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove Section<br/>ID: esri_reports_removeReportSectionButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_removeReportSupplementalPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove Page<br/>ID: esri_reports_removeReportSupplementalPageButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_replaceReportLayoutPageButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReplaceSupplementalPage32.png"></span></td><td>Name: Replace Page<br/>ID: esri_reports_replaceReportLayoutPageButton<br/>Condition: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td></td><td>Name: Include Page Numbers<br/>ID: esri_reports_reportPageIncludeNumbersButton<br/>Condition: esri_reports_supplementalPageIncludeNumbersCondition</td></tr>
<tr><td><span title="esri_reports_reportPageSetupPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportPageSetupPropertiesButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_reportPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportPropertiesButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_reportRelatePropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportRelatePropertiesButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_reportSectionPropertiesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_reportSectionPropertiesButton<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_selectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_reports_selectAllButton<br/>Condition: esri_reports_reportSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_showElementDockPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_reports_showElementDockPaneButton</td></tr>
<tr><td></td><td>Name: Start on New Page<br/>ID: esri_reports_startNewSupplementalPageButton<br/>Condition: esri_reports_supplementalPageIncludeNumbersCondition</td></tr>
<tr><td><span title="esri_reports_updateColumnGuidesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Vertical_Guides32.png"></span></td><td>Name: Update guides<br/>ID: esri_reports_updateColumnGuidesButton<br/>Condition: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_zoomToActiveSection"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td><td>Name: Zoom To Subsection<br/>ID: esri_reports_zoomToActiveSection<br/>Condition: esri_reports_reportSectionActiveCondition</td></tr>
<tr><td><span title="esri_reportTemplates_addExistingTemplateSubReportAboveButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportAbove32.png"></span></td><td>Name: Add Existing Template Subreport Above<br/>ID: esri_reportTemplates_addExistingTemplateSubReportAboveButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_addExistingTemplateSubReportBelowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportBelow32.png"></span></td><td>Name: Add Existing Template Subreport Below<br/>ID: esri_reportTemplates_addExistingTemplateSubReportBelowButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_addExistingTemplateSubReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportTemplateFile32.png"></span></td><td>Name: Existing Template<br/>ID: esri_reportTemplates_addExistingTemplateSubReportButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_addNewTemplateSubReportAboveButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportAbove32.png"></span></td><td>Name: Add New Template Subreport Above<br/>ID: esri_reportTemplates_addNewTemplateSubReportAboveButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_addNewTemplateSubReportBelowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddSubreportBelow32.png"></span></td><td>Name: Add New Template Subreport Below<br/>ID: esri_reportTemplates_addNewTemplateSubReportBelowButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_addNewTemplateSubReportButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReportTemplateFile32.png"></span></td><td>Name: New Template<br/>ID: esri_reportTemplates_addNewTemplateSubReportButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_newReportFromTemplateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReport32.png"></span></td><td>Name: New Report<br/>ID: esri_reportTemplates_newReportFromTemplateButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_newReportTemplate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReportTemplateFile32.png"></span></td><td>Name: New Custom Template<br/>ID: esri_reportTemplates_newReportTemplate</td></tr>
<tr><td><span title="esri_reportTemplates_newReportTemplateRibbon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReportTemplateFile32.png"></span></td><td>Name: New<br/>ID: esri_reportTemplates_newReportTemplateRibbon</td></tr>
<tr><td><span title="esri_reportTemplates_openReportTemplate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderOpenState32.png"></span></td><td>Name: Open Custom Template<br/>ID: esri_reportTemplates_openReportTemplate</td></tr>
<tr><td><span title="esri_reportTemplates_openReportTemplateRibbon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderOpenState32.png"></span></td><td>Name: Open<br/>ID: esri_reportTemplates_openReportTemplateRibbon</td></tr>
<tr><td><span title="esri_reportTemplates_saveAsTemplateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save As<br/>ID: esri_reportTemplates_saveAsTemplateButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_saveTemplateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td><td>Name: Save<br/>ID: esri_reportTemplates_saveTemplateButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_saveTemplateFileButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td><td>Name: Save<br/>ID: esri_reportTemplates_saveTemplateFileButton<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_sharing_ExportPresentation"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportPresentation32.png"></span></td><td>Name: Export Presentation<br/>ID: esri_sharing_ExportPresentation<br/>Condition: esri_presentations_canExportCondition</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Fitting Strategy<br/>ID: esri_layouts_fittingStrategyComboBox</td></tr>
<tr><td>Name: Label Position<br/>ID: esri_layouts_labelPosition</td></tr>
<tr><td>Name: Frequency<br/>ID: esri_layouts_marksFrequencyComboBox</td></tr>
<tr><td>Name: Position<br/>ID: esri_layouts_marksPositionComboBox</td></tr>
<tr><td>Name: Type<br/>ID: esri_layouts_northTypeComboBox</td></tr>
<tr><td>Name: Frequency<br/>ID: esri_layouts_numbersFrequencyComboBox</td></tr>
<tr><td>Name: Position<br/>ID: esri_layouts_numbersPositionComboBox</td></tr>
<tr><td>Name: Current Page<br/>ID: esri_layouts_showMapSeriesPageComboBox<br/>Condition: esri_layouts_condition</td></tr>
<tr><td>Name: Element Part<br/>ID: esri_layouts_subElementComboBox</td></tr>
<tr><td>Name: Size<br/>ID: esri_layouts_symbolSizeComboBox</td></tr>
<tr><td>Name: Width<br/>ID: esri_layouts_symbolWidthComboBox</td></tr>
<tr><td>Name: Font Size<br/>ID: esri_layouts_textSymbolFontSizeComboBox</td></tr>
<tr><td>Name: Font Style<br/>ID: esri_layouts_textSymbolStyleComboBox</td></tr>
<tr><td>Name: Units<br/>ID: esri_layouts_unitsComboBox</td></tr>
<tr><td>Name: Direction<br/>ID: esri_reports_columnDirectionComboBox</td></tr>
<tr><td>Name: Sort<br/>ID: esri_reports_groupFieldSortComboBox</td></tr>
</table>

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Use Positioning From Layer<br/>ID: esri_layouts_autoTextTogglePosition</td></tr>
<tr><td></td><td>Name: Use Symbol From Layer<br/>ID: esri_layouts_autoTextToggleSymbol</td></tr>
<tr><td></td><td>Name: Show one division before zero<br/>ID: esri_layouts_divisionsBeforeZero</td></tr>
<tr><td></td><td>Name: Fixed frame<br/>ID: esri_layouts_fixedFrame</td></tr>
<tr><td></td><td>Name: Use fractional characters<br/>ID: esri_layouts_numbersFractionalCharecter</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_layouts_showHideGuidesCheck</td></tr>
<tr><td></td><td>Name: Margins<br/>ID: esri_layouts_showHideMarginsCheck</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_layouts_showHideRulersCheck</td></tr>
<tr><td></td><td>Name: Keep In Single Column<br/>ID: esri_layouts_toggleLegendItemKeepTogether</td></tr>
<tr><td></td><td>Name: New Column<br/>ID: esri_layouts_toggleLegendItemNewColumn</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_presentations_showHideGuidesCheck</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_presentations_showHideRulersCheck</td></tr>
<tr><td><span title="esri_presentations_usePresenterMode"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LinkCursors32.png"></span></td><td>Name: Presenter Mode<br/>ID: esri_presentations_usePresenterMode</td></tr>
<tr><td></td><td>Name: Align to bottom of page<br/>ID: esri_report_alignToBottomCheck</td></tr>
<tr><td></td><td>Name: Wrap text elements<br/>ID: esri_report_autoGrowCheck</td></tr>
<tr><td></td><td>Name: Use as cover page<br/>ID: esri_report_coverPageCheck</td></tr>
<tr><td></td><td>Name: Keep together<br/>ID: esri_report_keepRecordTogetherCheck</td></tr>
<tr><td></td><td>Name: Keep together<br/>ID: esri_report_keepSubsectionTogetherCheck</td></tr>
<tr><td></td><td>Name: Repeat on every page<br/>ID: esri_report_repeatEveryPageCheck</td></tr>
<tr><td></td><td>Name: Show subsection<br/>ID: esri_report_showSectionCheck</td></tr>
<tr><td></td><td>Name: Start on new page<br/>ID: esri_report_startNewPageCheck</td></tr>
<tr><td></td><td>Name: Apply column settings<br/>ID: esri_reports_applyGroupColumnCheck</td></tr>
<tr><td></td><td>Name: Show guides<br/>ID: esri_reports_showColumnGuidesCheck</td></tr>
<tr><td></td><td>Name: Guides<br/>ID: esri_reports_showHideGuidesCheck</td></tr>
<tr><td></td><td>Name: Rulers<br/>ID: esri_reports_showHideRulersCheck</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>ID: esri_layout_measureToolsMenu<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td></td><td>Name: Fill<br/>ID: esri_layouts_disabledColorGallery</td></tr>
<tr><td></td><td>Name: High Band<br/>ID: esri_layouts_elevationGuideBarHighColorGallery</td></tr>
<tr><td></td><td>Name: Highest Band<br/>ID: esri_layouts_elevationGuideBarHighestColorGallery</td></tr>
<tr><td></td><td>Name: Low Band<br/>ID: esri_layouts_elevationGuideBarLowColorGallery</td></tr>
<tr><td></td><td>Name: Medium Band<br/>ID: esri_layouts_elevationGuideBarMediumColorGallery</td></tr>
<tr><td></td><td>Name: Fill<br/>ID: esri_layouts_fillColorGallery</td></tr>
<tr><td></td><td>Name: Stroke<br/>ID: esri_layouts_lineColorGallery</td></tr>
<tr><td></td><td>Name: Color<br/>ID: esri_layouts_meterReferenceColorGallery</td></tr>
<tr><td></td><td>Name: Transparency<br/>ID: esri_layouts_pictureTransparency</td></tr>
<tr><td></td><td>Name: Size & Position<br/>ID: esri_layouts_sizeAndPositionControl<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Color<br/>ID: esri_layouts_textColorGallery</td></tr>
<tr><td></td><td>Name: Layout text<br/>ID: esri_layouts_textSymbolBulletsAndNumberingControl</td></tr>
<tr><td></td><td>Name: Font<br/>ID: esri_layouts_textSymbolFontControl</td></tr>
<tr><td></td><td>Name: Layout text<br/>ID: esri_layouts_textSymbolHorizontalAlignmentControl</td></tr>
<tr><td></td><td>Name: Font Settings<br/>ID: esri_layouts_textSymbolVariableFontSettings</td></tr>
<tr><td><span title="esri_presentations_aspectRatioComboBox"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAspectLocked16.png"></span></td><td>ID: esri_presentations_aspectRatioComboBox</td></tr>
<tr><td></td><td>Name: Appearance<br/>ID: esri_reports_colorControl</td></tr>
<tr><td></td><td>Name: Spacing<br/>ID: esri_reports_columnSpaceControl</td></tr>
<tr><td></td><td>Name: Group Field<br/>ID: esri_reports_groupControl</td></tr>
<tr><td></td><td>Name: Height<br/>ID: esri_reports_sizeControl</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Add Field<br/>ID: esri_layouts_addFieldToTableMenu<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Add Layer<br/>ID: esri_layouts_addItemToLegendMenu<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_reshapeMapFrameSource_Existing"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState16.png"></span></td><td>Name: Use existing map<br/>ID: esri_layouts_reshapeMapFrameSource_Existing<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td></td><td>Name: Presentation Page Context Menu<br/>ID: esri_presentations_presentationPageContextMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Division Value<br/>ID: esri_layouts_divisionsEditBox</td></tr>
<tr><td>Name: Label<br/>ID: esri_layouts_label</td></tr>
<tr><td>Name: Calibration Angle<br/>ID: esri_layouts_northCalibrationAngleEditBox</td></tr>
<tr><td>Name: Scale Bar Width<br/>ID: esri_layouts_scaleBarWidthEditBox</td></tr>
<tr><td>Name: Exclude header from page(s)<br/>ID: esri_reports_excludeHeaderFromPages</td></tr>
</table>

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Alignment:<br/>ID: esri_layouts_alignmentLabel</td></tr>
<tr><td>Name: Map Frame:<br/>ID: esri_layouts_mapFrameLabel</td></tr>
<tr><td>Name: Map Series:<br/>ID: esri_layouts_mapSeriesLabel</td></tr>
<tr><td>Name: Navigation:<br/>ID: esri_layouts_navigationLabel</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:     Divisions<br/>ID: esri_layouts_numDivisionsSpinner</td></tr>
<tr><td>Name:     Subdivisions<br/>ID: esri_layouts_numSubDivisionsSpinner</td></tr>
<tr><td>Name: Columns<br/>ID: esri_reports_numColumns</td></tr>
</table>

<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layout_measureDistanceTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDistance32.png"></span></td><td>Name: Measure Distance<br/>ID: esri_layout_measureDistanceTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_editVerticesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_layouts_editVerticesTool<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_layouts_inlineEditTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Inline Edit<br/>ID: esri_layouts_inlineEditTool<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newArcTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHalfCircleArc32.png"></span></td><td>Name: Arc<br/>ID: esri_layouts_newArcTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newAutoTextTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AutoTextTool32.png"></span></td><td>Name: Auto Text<br/>ID: esri_layouts_newAutoTextTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newBezierCurveTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Curve<br/>ID: esri_layouts_newBezierCurveTool</td></tr>
<tr><td><span title="esri_layouts_newChartFrameTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/New_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_layouts_newChartFrameTool</td></tr>
<tr><td><span title="esri_layouts_newCircleParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircleText32.png"></span></td><td>Name: Circle Text<br/>ID: esri_layouts_newCircleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_newCircleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newCloudTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCloud32.png"></span></td><td>Name: Cloud<br/>ID: esri_layouts_newCloudTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newCrossTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCross32.png"></span></td><td>Name: Cross<br/>ID: esri_layouts_newCrossTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newDualScaleBarTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DualScaleBar32.png"></span></td><td>Name: Dual Scale Bar<br/>ID: esri_layouts_newDualScaleBarTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newDynamicPictureRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DynamicPicture32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_newDynamicPictureRectangleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newElevationGuideBarTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElevationGuideBar32.png"></span></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_newElevationGuideBarTool</td></tr>
<tr><td><span title="esri_layouts_newEllipseParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipseText32.png"></span></td><td>Name: Ellipse Text<br/>ID: esri_layouts_newEllipseParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_layouts_newEllipseTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newGlossaryTableTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GlossaryTable32.png"></span></td><td>Name: Glossary Table<br/>ID: esri_layouts_newGlossaryTableTool</td></tr>
<tr><td><span title="esri_layouts_newHalfCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHalfCircleHorizontal32.png"></span></td><td>Name: Half-Circle<br/>ID: esri_layouts_newHalfCircleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newHorizontalCruisingAltitudeDiagramTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CruisingAltitudeDiagramHorizontal32.png"></span></td><td>Name: Horizontal Cruising Altitude Diagram<br/>ID: esri_layouts_newHorizontalCruisingAltitudeDiagramTool</td></tr>
<tr><td><span title="esri_layouts_newICMMeterReferenceGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeterReference32.png"></span></td><td>Name: ICM Meter Reference Guide<br/>ID: esri_layouts_newICMMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_newJOGMeterReferenceGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeterReference32.png"></span></td><td>Name: JOG Meter Reference Guide<br/>ID: esri_layouts_newJOGMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_newLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_newLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newLegendTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Legend32.png"></span></td><td>Name: Legend<br/>ID: esri_layouts_newLegendTool<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_newLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLine32.png"></span></td><td>Name: Line<br/>ID: esri_layouts_newLineTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newMapFrameCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_newMapFrameCircleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newMapFrameEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_layouts_newMapFrameEllipseTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newMapFrameLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_newMapFrameLassoTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newMapFramePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFramePolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_newMapFramePolygonTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newMapFrameRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_newMapFrameRectangleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newNorthArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow<br/>ID: esri_layouts_newNorthArrowTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newOneSidedBlockArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedBlockArrow32.png"></span></td><td>Name: Block Arrow<br/>ID: esri_layouts_newOneSidedBlockArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newOneSidedCurvedArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedCurvedArrow32.png"></span></td><td>Name: Curved Arrow<br/>ID: esri_layouts_newOneSidedCurvedArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newOneSidedLinearArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedLinearArrow32.png"></span></td><td>Name: Arrow<br/>ID: esri_layouts_newOneSidedLinearArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newOpenLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand<br/>ID: esri_layouts_newOpenLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPictureRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_newPictureRectangleTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newPointTextTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Straight Text<br/>ID: esri_layouts_newPointTextTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point<br/>ID: esri_layouts_newPointTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPolygonParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Polygon Text<br/>ID: esri_layouts_newPolygonParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_newPolygonTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newProductFeatureGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMGNF32.png"></span></td><td>Name: Map Product Feature Guide<br/>ID: esri_layouts_newProductFeatureGuideTool</td></tr>
<tr><td><span title="esri_layouts_newProductGridStreetIndexTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMStreetIndex32.png"></span></td><td>Name: Slope Guide<br/>ID: esri_layouts_newProductGridStreetIndexTool</td></tr>
<tr><td><span title="esri_layouts_newProductionToolPlaceHolder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapSurround32.png"></span></td><td>Name: Additional Surrounds<br/>ID: esri_layouts_newProductionToolPlaceHolder</td></tr>
<tr><td><span title="esri_layouts_newProfileFrameTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TerrainObstacleProfile32.png"></span></td><td>Name: Terrain Obstacle Profile<br/>ID: esri_layouts_newProfileFrameTool</td></tr>
<tr><td><span title="esri_layouts_newQuadrantalCruisingAltitudeDiagramTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CruisingAltitudeDiagramQuadrantal32.png"></span></td><td>Name: Quadrantal Cruising Altitude Diagram<br/>ID: esri_layouts_newQuadrantalCruisingAltitudeDiagramTool</td></tr>
<tr><td><span title="esri_layouts_newRectangleParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangleText32.png"></span></td><td>Name: Rectangle Text<br/>ID: esri_layouts_newRectangleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_newRectangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newRightTriangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRightTriangle32.png"></span></td><td>Name: Right Triangle<br/>ID: esri_layouts_newRightTriangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newRoundedRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRoundedRectangle32.png"></span></td><td>Name: Rounded Rectangle<br/>ID: esri_layouts_newRoundedRectangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newScaleBarTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td><td>Name: Scale Bar<br/>ID: esri_layouts_newScaleBarTool<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newSlopeGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SlopeGuide32.png"></span></td><td>Name: Slope Guide<br/>ID: esri_layouts_newSlopeGuideTool</td></tr>
<tr><td><span title="esri_layouts_newSplinedTextTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementSplinedText32.png"></span></td><td>Name: Curved Text<br/>ID: esri_layouts_newSplinedTextTool</td></tr>
<tr><td><span title="esri_layouts_newTableFrameTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Table Frame<br/>ID: esri_layouts_newTableFrameTool</td></tr>
<tr><td><span title="esri_layouts_newTLMMeterReferenceGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeterReference32.png"></span></td><td>Name: TLM Meter Reference Guide<br/>ID: esri_layouts_newTLMMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_newTriangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTriangle32.png"></span></td><td>Name: Triangle<br/>ID: esri_layouts_newTriangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newTwoSidedBlockArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedBlockArrow32.png"></span></td><td>Name: Block Double Arrow<br/>ID: esri_layouts_newTwoSidedBlockArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newTwoSidedCurvedArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedCurvedArrow32.png"></span></td><td>Name: Curved Double Arrow<br/>ID: esri_layouts_newTwoSidedCurvedArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newTwoSidedLinearArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedArrow32.png"></span></td><td>Name: Double Arrow<br/>ID: esri_layouts_newTwoSidedLinearArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_newUSNGMeterReferenceGuideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/USNationalGridReference32.png"></span></td><td>Name: U.S. National Grid Reference Box<br/>ID: esri_layouts_newUSNGMeterReferenceGuideTool</td></tr>
<tr><td><span title="esri_layouts_newVerticalCruisingAltitudeDiagramTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CruisingAltitudeDiagramVertical32.png"></span></td><td>Name: Vertical Cruising Altitude Diagram<br/>ID: esri_layouts_newVerticalCruisingAltitudeDiagramTool</td></tr>
<tr><td><span title="esri_layouts_newVerticalScaleBarTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AviationVerticalScaleBar32.png"></span></td><td>Name: Aviation specific vertical scale bar<br/>ID: esri_layouts_newVerticalScaleBarTool</td></tr>
<tr><td><span title="esri_layouts_newXTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementX32.png"></span></td><td>Name: X<br/>ID: esri_layouts_newXTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_layouts_pageNavigateTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_pageNavigateTool</td></tr>
<tr><td><span title="esri_layouts_pagePanTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPanTool16.png"></span></td><td>Name: Pan<br/>ID: esri_layouts_pagePanTool<br/>Condition: esri_layouts_condition</td></tr>
<tr><td><span title="esri_layouts_reshapeCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_reshapeCircleTool</td></tr>
<tr><td><span title="esri_layouts_reshapeEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_layouts_reshapeEllipseTool</td></tr>
<tr><td><span title="esri_layouts_reshapeLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_reshapeLassoTool</td></tr>
<tr><td><span title="esri_layouts_reshapePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFramePolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_reshapePolygonTool</td></tr>
<tr><td><span title="esri_layouts_reshapeRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReshapeMapFrameRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_reshapeRectangleTool</td></tr>
<tr><td><span title="esri_layouts_selectByCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectCircleTool32.png"></span></td><td>Name: Circle<br/>ID: esri_layouts_selectByCircleTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLassoTool32.png"></span></td><td>Name: Lasso<br/>ID: esri_layouts_selectByLassoTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLineTool32.png"></span></td><td>Name: Line<br/>ID: esri_layouts_selectByLineTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectPolygonTool32.png"></span></td><td>Name: Polygon<br/>ID: esri_layouts_selectByPolygonTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_selectByRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_layouts_selectByRectangleTool</td></tr>
<tr><td><span title="esri_presentations_exploreTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td><td>Name: Explore<br/>ID: esri_presentations_exploreTool<br/>Condition: esri_presentations_exploreMapCondition</td></tr>
<tr><td><span title="esri_presentations_newArcTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHalfCircleArc32.png"></span></td><td>Name: Arc<br/>ID: esri_presentations_newArcTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newBezierCurveTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Curve<br/>ID: esri_presentations_newBezierCurveTool</td></tr>
<tr><td><span title="esri_presentations_newCircleParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircleText32.png"></span></td><td>Name: Circle Text<br/>ID: esri_presentations_newCircleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_presentations_newCircleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newCloudTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCloud32.png"></span></td><td>Name: Cloud<br/>ID: esri_presentations_newCloudTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newCrossTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCross32.png"></span></td><td>Name: Cross<br/>ID: esri_presentations_newCrossTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newEllipseParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipseText32.png"></span></td><td>Name: Ellipse Text<br/>ID: esri_presentations_newEllipseParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_presentations_newEllipseTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newHalfCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHalfCircleHorizontal32.png"></span></td><td>Name: Half-Circle<br/>ID: esri_presentations_newHalfCircleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_presentations_newLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLine32.png"></span></td><td>Name: Line<br/>ID: esri_presentations_newLineTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newOneSidedBlockArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedBlockArrow32.png"></span></td><td>Name: Block Arrow<br/>ID: esri_presentations_newOneSidedBlockArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newOneSidedCurvedArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedCurvedArrow32.png"></span></td><td>Name: Curved Arrow<br/>ID: esri_presentations_newOneSidedCurvedArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newOneSidedLinearArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementOneSidedLinearArrow32.png"></span></td><td>Name: Arrow<br/>ID: esri_presentations_newOneSidedLinearArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newOpenLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand<br/>ID: esri_presentations_newOpenLassoTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newPictureTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_presentations_newPictureTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newPointTextTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Straight Text<br/>ID: esri_presentations_newPointTextTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point<br/>ID: esri_presentations_newPointTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newPolygonParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Polygon Text<br/>ID: esri_presentations_newPolygonParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_presentations_newPolygonTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newRectangleParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangleText32.png"></span></td><td>Name: Rectangle Text<br/>ID: esri_presentations_newRectangleParagraphTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_presentations_newRectangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newRightTriangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRightTriangle32.png"></span></td><td>Name: Right Triangle<br/>ID: esri_presentations_newRightTriangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newRoundedRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRoundedRectangle32.png"></span></td><td>Name: Rounded Rectangle<br/>ID: esri_presentations_newRoundedRectangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newSplinedTextTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementSplinedText32.png"></span></td><td>Name: Curved Text<br/>ID: esri_presentations_newSplinedTextTool</td></tr>
<tr><td><span title="esri_presentations_newTriangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTriangle32.png"></span></td><td>Name: Triangle<br/>ID: esri_presentations_newTriangleTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newTwoSidedBlockArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedBlockArrow32.png"></span></td><td>Name: Block Double Arrow<br/>ID: esri_presentations_newTwoSidedBlockArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newTwoSidedCurvedArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedCurvedArrow32.png"></span></td><td>Name: Curved Double Arrow<br/>ID: esri_presentations_newTwoSidedCurvedArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newTwoSidedLinearArrowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementTwoSidedArrow32.png"></span></td><td>Name: Double Arrow<br/>ID: esri_presentations_newTwoSidedLinearArrowTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_newXTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementX32.png"></span></td><td>Name: X<br/>ID: esri_presentations_newXTool<br/>Condition: esri_layouts_elementsTargetCondition</td></tr>
<tr><td><span title="esri_presentations_pageNavigaionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_presentations_pageNavigaionTool</td></tr>
<tr><td><span title="esri_reports_addAvgStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Mean32.png"></span></td><td>Name: Mean<br/>ID: esri_reports_addAvgStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addCountStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Count32.png"></span></td><td>Name: Count<br/>ID: esri_reports_addCountStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addMaxStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Maximum32.png"></span></td><td>Name: Maximum<br/>ID: esri_reports_addMaxStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addMedianStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Median32.png"></span></td><td>Name: Median<br/>ID: esri_reports_addMedianStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addMinStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Minimum32.png"></span></td><td>Name: Minimum<br/>ID: esri_reports_addMinStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addStdDevStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StandardDeviation32.png"></span></td><td>Name: Standard Deviation<br/>ID: esri_reports_addStdDevStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_addSumStatisticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Sum32.png"></span></td><td>Name: Sum<br/>ID: esri_reports_addSumStatisticTool<br/>Condition: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td><span title="esri_reports_newAttachmentTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddAttachments32.png"></span></td><td>Name: Attachments<br/>ID: esri_reports_newAttachmentTool<br/>Condition: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td><span title="esri_reports_newBezierCurveTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td><td>Name: Curve<br/>ID: esri_reports_newBezierCurveTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_reports_newCircleTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newDynamicPictureTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DynamicPicture32.png"></span></td><td>Name: Dynamic Picture<br/>ID: esri_reports_newDynamicPictureTool<br/>Condition: esri_reports_canAddFieldElementCondition</td></tr>
<tr><td><span title="esri_reports_newEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_reports_newEllipseTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newFieldElementTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td><td>Name: Field<br/>ID: esri_reports_newFieldElementTool<br/>Condition: esri_reports_canAddFieldElementCondition</td></tr>
<tr><td><span title="esri_reports_newLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_reports_newLassoTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementLine32.png"></span></td><td>Name: Line<br/>ID: esri_reports_newLineTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFrameCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameCircle32.png"></span></td><td>Name: Circle<br/>ID: esri_reports_newMapFrameCircleTool<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFrameEllipseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameEllipse32.png"></span></td><td>Name: Ellipse<br/>ID: esri_reports_newMapFrameEllipseTool<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFrameLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameLasso32.png"></span></td><td>Name: Lasso<br/>ID: esri_reports_newMapFrameLassoTool<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFramePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFramePolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_reports_newMapFramePolygonTool<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFrameRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapFrameRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_reports_newMapFrameRectangleTool<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newOpenLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand<br/>ID: esri_reports_newOpenLassoTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td><td>Name: Point<br/>ID: esri_reports_newPointTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon<br/>ID: esri_reports_newPolygonTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newRectangleParagraphTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangleText32.png"></span></td><td>Name: Rectangle Text<br/>ID: esri_reports_newRectangleParagraphTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle<br/>ID: esri_reports_newRectangleTool<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newReportChartFrameTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/New_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_reports_newReportChartFrameTool<br/>Condition: esri_reportTemplates_canAddChartElementCondition</td></tr>
<tr><td><span title="esri_reports_pageNavigateTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td><td>Name: Navigate<br/>ID: esri_reports_pageNavigateTool</td></tr>
<tr><td><span title="esri_reports_selectByCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectCircleTool32.png"></span></td><td>Name: Circle<br/>ID: esri_reports_selectByCircleTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_reports_selectByLassoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLassoTool32.png"></span></td><td>Name: Lasso<br/>ID: esri_reports_selectByLassoTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_reports_selectByLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectLineTool32.png"></span></td><td>Name: Line<br/>ID: esri_reports_selectByLineTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_reports_selectByPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectPolygonTool32.png"></span></td><td>Name: Polygon<br/>ID: esri_reports_selectByPolygonTool<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_reports_selectByRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_reports_selectByRectangleTool</td></tr>
<tr><td><span title="esri_reportTemplates_autoFillFieldElements"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportTemplateAutoFillFields32.png"></span></td><td>Name: Autofill Fields<br/>ID: esri_reportTemplates_autoFillFieldElements<br/>Condition: esri_reports_detailsSectionActiveCondition</td></tr>
</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layout_measureToolGroup</td></tr>
<tr><td>ID: esri_layouts_hideRunControl</td></tr>
<tr><td>ID: esri_layouts_LayoutTrayButtons</td></tr>
<tr><td>ID: esri_layouts_tocViews</td></tr>
<tr><td>ID: esri_mapping_disableColorManagementExportMap</td></tr>
<tr><td>ID: esri_presentations_snappingTrayButtons</td></tr>
<tr><td>ID: esri_reports_tocViews</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_LayoutContainer</td></tr>
<tr><td>ID: esri_layouts_activateMapEnabled</td></tr>
<tr><td>ID: esri_layouts_arrowheadGroupCondition</td></tr>
<tr><td>ID: esri_layouts_backgroundGroupCondition</td></tr>
<tr><td>ID: esri_layouts_borderGroupCondition</td></tr>
<tr><td>ID: esri_layouts_canEditElementsCondition</td></tr>
<tr><td>ID: esri_layouts_compositeDesignCondition</td></tr>
<tr><td>Name: All layout states<br/>ID: esri_layouts_condition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_editGraphicGroupCondition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_editMapFrameGroupCondition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_editPictureGraphicGroupCondition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_editTextGraphicGroupCondition</td></tr>
<tr><td>ID: esri_layouts_effectsGroupCondition</td></tr>
<tr><td>ID: esri_layouts_elementReshapeCondition</td></tr>
<tr><td>ID: esri_layouts_elementsSourceCondition</td></tr>
<tr><td>ID: esri_layouts_elementsTargetCondition</td></tr>
<tr><td>ID: esri_layouts_elevationGuideBarDesignCondition</td></tr>
<tr><td>ID: esri_layouts_glossaryTableDesignCondition</td></tr>
<tr><td>ID: esri_layouts_layoutOrPresentationPane</td></tr>
<tr><td>ID: esri_layouts_layoutPaneCondition</td></tr>
<tr><td>ID: esri_layouts_layoutPaneOrAnyReportPaneCondition</td></tr>
<tr><td>ID: esri_layouts_lineGroupCondition</td></tr>
<tr><td>Name: A map is activated<br/>ID: esri_layouts_mapActivatedCondition</td></tr>
<tr><td>ID: esri_layouts_mapFrameDesignCondition</td></tr>
<tr><td>Name: Show map series contexutual tab.<br/>ID: esri_layouts_mapSeriesDesignCondition</td></tr>
<tr><td>ID: esri_layouts_meterReferenceDesignCondition</td></tr>
<tr><td>ID: esri_layouts_multiMapSurroundDesignCondition</td></tr>
<tr><td>ID: esri_layouts_northArrowDesignCondition</td></tr>
<tr><td>ID: esri_layouts_pointGroupCondition</td></tr>
<tr><td>ID: esri_layouts_polygonGroupCondition</td></tr>
<tr><td>ID: esri_layouts_productFeatureGuideDesignCondition</td></tr>
<tr><td>ID: esri_layouts_productGridStreetIndexDesignCondition</td></tr>
<tr><td>ID: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td>ID: esri_layouts_scaleBarsCondition</td></tr>
<tr><td>Name: Elements or element parts are selected in the active element container.<br/>ID: esri_layouts_selectedElementOrPartsCondition</td></tr>
<tr><td>Name: Elements or element parts are selected in the active layout or report.<br/>ID: esri_layouts_selectedElementOrPartsNotMapGraphicsCondition</td></tr>
<tr><td>Name: Elements are selected in the active element container.<br/>ID: esri_layouts_selectedElementsCondition</td></tr>
<tr><td>Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.<br/>ID: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td>Name: Map surrounds are selected in the active layout view.<br/>ID: esri_layouts_selectedMapSurroundsCondition</td></tr>
<tr><td>ID: esri_layouts_shadowGroupCondition</td></tr>
<tr><td>Name: An element is selected.<br/>ID: esri_layouts_singleElementSelectedCondition</td></tr>
<tr><td>ID: esri_layouts_slopeGuideDesignCondition</td></tr>
<tr><td>ID: esri_layouts_subElementGroupCondition</td></tr>
<tr><td>ID: esri_layouts_textFormatGroupCondition</td></tr>
<tr><td>Name: Color Vision Condition<br/>ID: esri_mapping_ColorVisionCondition</td></tr>
<tr><td>Name: Element Snapping<br/>ID: esri_mapping_ElementSnapping</td></tr>
<tr><td>Name: Guide Snapping<br/>ID: esri_mapping_GuideSnapping</td></tr>
<tr><td>Name: Margin Snapping<br/>ID: esri_mapping_MarginSnapping</td></tr>
<tr><td>Name: Page Snapping<br/>ID: esri_mapping_PageSnapping</td></tr>
<tr><td>ID: esri_presentations_canEditElementsCondition</td></tr>
<tr><td>ID: esri_presentations_canExportCondition</td></tr>
<tr><td>ID: esri_presentations_canNavigatePageCondition</td></tr>
<tr><td>ID: esri_presentations_exploreMapCondition</td></tr>
<tr><td>ID: esri_presentations_graphicsLayersExistCondition</td></tr>
<tr><td>ID: esri_presentations_hasActivePageCondition</td></tr>
<tr><td>ID: esri_presentations_hasPagesCondition</td></tr>
<tr><td>ID: esri_presentations_hasSpeakerNotesCondition</td></tr>
<tr><td>ID: esri_presentations_insertPageCondition</td></tr>
<tr><td>ID: esri_presentations_isElementsEditModeCondition</td></tr>
<tr><td>ID: esri_presentations_isFullScreenModeCondition</td></tr>
<tr><td>ID: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td>ID: esri_presentations_isMapPageCondition</td></tr>
<tr><td>ID: esri_presentations_viewPaneCondition</td></tr>
<tr><td>ID: esri_projectHasMapsCondition</td></tr>
<tr><td>Name: A map is activated<br/>ID: esri_report_mapActivatedCondition</td></tr>
<tr><td>ID: esri_ReportContainer</td></tr>
<tr><td>ID: esri_reports_addRelatedReportCondition</td></tr>
<tr><td>ID: esri_reports_anyReportPane</td></tr>
<tr><td>ID: esri_reports_canAddChartElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddFieldElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddFieldStatisticElementCondition</td></tr>
<tr><td>ID: esri_reports_canAddGroupCondition</td></tr>
<tr><td>ID: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td>ID: esri_reports_compositeFormatCondition</td></tr>
<tr><td>ID: esri_reports_detailsFormatCondition</td></tr>
<tr><td>ID: esri_reports_detailsSectionActiveCondition</td></tr>
<tr><td>ID: esri_reports_groupFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageFooterHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_pageHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportFooterFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportHeaderFormatCondition</td></tr>
<tr><td>ID: esri_reports_reportSectionActiveCondition</td></tr>
<tr><td>ID: esri_reports_reportSourceConnectedCondition</td></tr>
<tr><td>ID: esri_reports_showGeneralGroupFormatCondition</td></tr>
<tr><td>ID: esri_reports_supplementalPageIncludeNumbersCondition</td></tr>
<tr><td>ID: esri_reports_supplementalPageSectionActiveCondition</td></tr>
<tr><td>ID: esri_reports_validReportLayer</td></tr>
<tr><td>ID: esri_reportTemplates_canAddChartElementCondition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_elementDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Element<br/>ID: esri_layouts_elementDockPane<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_layouts_exportDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport16.png"></span></td><td>Name: Export<br/>ID: esri_layouts_exportDockPane<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_printDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPrint16.png"></span></td><td>Name: Print Layout<br/>ID: esri_layouts_printDockPane<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_spellCheckDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpellCheck16.png"></span></td><td>Name: Check Spelling<br/>ID: esri_layouts_spellCheckDockPane<br/>Condition: esri_layouts_elementsSourceCondition</td></tr>
<tr><td><span title="esri_presentations_pagePropertyDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td><td>Name: Page Properties<br/>ID: esri_presentations_pagePropertyDockPane<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td><span title="esri_reports_reportsWizardDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewReport16.png"></span></td><td>Name: Create New Report<br/>ID: esri_reports_reportsWizardDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Arrowhead<br/>ID: esri_layouts_arrowheadStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: North Arrow Gallery<br/>ID: esri_layouts_aviationNorthArrowStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Background<br/>ID: esri_layouts_backgroundStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Border<br/>ID: esri_layouts_borderStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_duplicateLayoutGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DuplicateLayout32.png"></span></td><td>Name: Duplicate Layout<br/>ID: esri_layouts_duplicateLayoutGallery</td></tr>
<tr><td><span title="esri_layouts_dynamicTextGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDynamicText32.png"></span></td><td>Name: Dynamic Text<br/>ID: esri_layouts_dynamicTextGallery</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElevationGuideBar32.png"></span></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_elevationGuideBarStyleGallery</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElevationGuideBar32.png"></span></td><td>Name: Elevation Guide Bar<br/>ID: esri_layouts_elevationGuideBarStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_exportPresetsGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportLayoutPage16.png"></span></td><td>Name: Layout<br/>ID: esri_layouts_exportPresetsGallery</td></tr>
<tr><td><span title="esri_layouts_gallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew32.png"></span></td><td>Name: New Layout<br/>ID: esri_layouts_gallery<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_layouts_glossaryTableStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GlossaryTable32.png"></span></td><td>Name: Glossary Table<br/>ID: esri_layouts_glossaryTableStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_insertElementGalleryGraphics"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Gallery<br/>ID: esri_layouts_insertElementGalleryGraphics</td></tr>
<tr><td><span title="esri_layouts_insertElementGalleryLayout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Gallery<br/>ID: esri_layouts_insertElementGalleryLayout</td></tr>
<tr><td><span title="esri_layouts_legendItemStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LegendItemHorizontal32.png"></span></td><td>Name: Legend Item Gallery<br/>ID: esri_layouts_legendItemStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_legendStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Legend32.png"></span></td><td>Name: Legend<br/>ID: esri_layouts_legendStyleGallery</td></tr>
<tr><td><span title="esri_layouts_legendStyleGalleryInline"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Legend32.png"></span></td><td>Name: Legend Gallery<br/>ID: esri_layouts_legendStyleGalleryInline</td></tr>
<tr><td></td><td>Name: Line Symbol<br/>ID: esri_layouts_lineStyleGallery</td></tr>
<tr><td></td><td>Name: Line<br/>ID: esri_layouts_lineStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_mapFrameSourceGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFocusDataFrame16.png"></span></td><td>Name: Map Frame Source<br/>ID: esri_layouts_mapFrameSourceGallery</td></tr>
<tr><td><span title="esri_layouts_mapGridStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GridsAndGraticulesCreate32.png"></span></td><td>Name: Map Grid Style<br/>ID: esri_layouts_mapGridStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_mapSurroundMapFrameGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFocusDataFrame16.png"></span></td><td>Name: Map Surround Map Frame<br/>ID: esri_layouts_mapSurroundMapFrameGallery</td></tr>
<tr><td><span title="esri_layouts_meterReferenceStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeterReference32.png"></span></td><td>Name: Meter Reference Guide<br/>ID: esri_layouts_meterReferenceStyleGallery</td></tr>
<tr><td><span title="esri_layouts_meterReferenceStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeterReference32.png"></span></td><td>Name: Meter Reference Guide Gallery<br/>ID: esri_layouts_meterReferenceStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_newChartGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_layouts_newChartGallery<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_newExtentIndicatorMapFrameGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td><td>Name: Extent Indicator<br/>ID: esri_layouts_newExtentIndicatorMapFrameGallery</td></tr>
<tr><td><span title="esri_layouts_newMapFrameGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew32.png"></span></td><td>Name: Map Frame<br/>ID: esri_layouts_newMapFrameGallery</td></tr>
<tr><td><span title="esri_layouts_newMapGridStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GridsAndGraticulesCreate32.png"></span></td><td>Name: Grid<br/>ID: esri_layouts_newMapGridStyleGallery</td></tr>
<tr><td><span title="esri_layouts_newPictureGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_layouts_newPictureGallery</td></tr>
<tr><td><span title="esri_layouts_newProductionToolGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewMapSurround32.png"></span></td><td>Name: Additional Surrounds<br/>ID: esri_layouts_newProductionToolGallery</td></tr>
<tr><td><span title="esri_layouts_northArrowStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow<br/>ID: esri_layouts_northArrowStyleGallery</td></tr>
<tr><td><span title="esri_layouts_northArrowStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow Gallery<br/>ID: esri_layouts_northArrowStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_pageOrientationGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutOrientation32.png"></span></td><td>Name: Orientation<br/>ID: esri_layouts_pageOrientationGallery<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td><span title="esri_layouts_pageSizeGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSize16.png"></span></td><td>Name: Size<br/>ID: esri_layouts_pageSizeGallery</td></tr>
<tr><td></td><td>Name: Point Symbol<br/>ID: esri_layouts_pointStyleGallery</td></tr>
<tr><td></td><td>Name: Point<br/>ID: esri_layouts_pointStyleGalleryInLine</td></tr>
<tr><td></td><td>Name: Polgon Symbol<br/>ID: esri_layouts_polygonStyleGallery</td></tr>
<tr><td><span title="esri_layouts_polygonStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td><td>Name: Polygon Symbol<br/>ID: esri_layouts_polygonStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_productFeatureGuideStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMGNF32.png"></span></td><td>Name: Map Product Feature Guide<br/>ID: esri_layouts_productFeatureGuideStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_productGridStreetIndexStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ICMStreetIndex32.png"></span></td><td>Name: Index To Streets<br/>ID: esri_layouts_productGridStreetIndexStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_scaleBarStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td><td>Name: Scale Bar<br/>ID: esri_layouts_scaleBarStyleGallery</td></tr>
<tr><td><span title="esri_layouts_scaleBarStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td><td>Name: Scale Bar Gallery<br/>ID: esri_layouts_scaleBarStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_seriesGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td><td>ID: esri_layouts_seriesGallery</td></tr>
<tr><td></td><td>Name: Drop Shadow<br/>ID: esri_layouts_shadowStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_slopeGuideStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SlopeGuide32.png"></span></td><td>Name: Slope Guide<br/>ID: esri_layouts_slopeGuideStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_tableFrameFieldStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableField32.png"></span></td><td>Name: Table Frame Field Gallery<br/>ID: esri_layouts_tableFrameFieldStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_tableFrameStyleGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Table Frame<br/>ID: esri_layouts_tableFrameStyleGallery</td></tr>
<tr><td><span title="esri_layouts_tableFrameStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableView32.png"></span></td><td>Name: Table Frame Gallery<br/>ID: esri_layouts_tableFrameStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_templateGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ImportLayout32.png"></span></td><td>Name: Import Layout<br/>ID: esri_layouts_templateGallery<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Text Symbol<br/>ID: esri_layouts_textStyleGallery</td></tr>
<tr><td><span title="esri_layouts_textStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td><td>Name: Text<br/>ID: esri_layouts_textStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_topoCompassRoseStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow Gallery<br/>ID: esri_layouts_topoCompassRoseStyleGalleryInLine</td></tr>
<tr><td><span title="esri_layouts_topoNorthArrowStyleGalleryInLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td><td>Name: North Arrow Gallery<br/>ID: esri_layouts_topoNorthArrowStyleGalleryInLine</td></tr>
<tr><td><span title="esri_presentations_bookmarksNavigateGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Bookmark32.png"></span></td><td>Name: Bookmarks<br/>ID: esri_presentations_bookmarksNavigateGallery<br/>Condition: esri_presentations_mapFrameActivated</td></tr>
<tr><td><span title="esri_presentations_exportPresetsGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportLayoutPage16.png"></span></td><td>Name: Layout<br/>ID: esri_presentations_exportPresetsGallery</td></tr>
<tr><td><span title="esri_presentations_insertElementGalleryGraphics"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText32.png"></span></td><td>Name: Gallery<br/>ID: esri_presentations_insertElementGalleryGraphics<br/>Condition: esri_presentations_graphicsLayersExistCondition</td></tr>
<tr><td><span title="esri_presentations_monitorGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationFullScreen32.png"></span></td><td>Name: Monitors<br/>ID: esri_presentations_monitorGallery</td></tr>
<tr><td><span title="esri_presentations_newBlankPageGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertBlankPageType32.png"></span></td><td>Name: Blank<br/>ID: esri_presentations_newBlankPageGallery</td></tr>
<tr><td><span title="esri_presentations_newMapPageSourceGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertNewMapPage32.png"></span></td><td>Name: Map<br/>ID: esri_presentations_newMapPageSourceGallery<br/>Condition: esri_projectHasMapsCondition</td></tr>
<tr><td><span title="esri_presentations_newPictureGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_presentations_newPictureGallery<br/>Condition: esri_presentations_graphicsLayersExistCondition</td></tr>
<tr><td><span title="esri_presentations_pageOrientationGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutOrientation32.png"></span></td><td>Name: Orientation<br/>ID: esri_presentations_pageOrientationGallery</td></tr>
<tr><td><span title="esri_presentations_pageSizeGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSize16.png"></span></td><td>Name: Size<br/>ID: esri_presentations_pageSizeGallery</td></tr>
<tr><td><span title="esri_reports_dynamicTextGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDynamicText32.png"></span></td><td>Name: Dynamic Text<br/>ID: esri_reports_dynamicTextGallery<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_newChartGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td><td>Name: Chart Frame<br/>ID: esri_reports_newChartGallery<br/>Condition: esri_reports_canAddChartElementCondition</td></tr>
<tr><td><span title="esri_reports_newMapFrameGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew32.png"></span></td><td>Name: Map Frame<br/>ID: esri_reports_newMapFrameGallery<br/>Condition: esri_reports_canAddMapFrameElementCondition</td></tr>
<tr><td><span title="esri_reports_newPictureGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture32.png"></span></td><td>Name: Picture<br/>ID: esri_reports_newPictureGallery<br/>Condition: esri_reports_canAddElementCondition</td></tr>
<tr><td><span title="esri_reports_pageOrientationGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutOrientation32.png"></span></td><td>Name: Orientation<br/>ID: esri_reports_pageOrientationGallery</td></tr>
<tr><td><span title="esri_reports_pageSizeGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSize16.png"></span></td><td>Name: Size<br/>ID: esri_reports_pageSizeGallery</td></tr>
<tr><td><span title="layout_zoomToMapViewGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToMapExtent32.png"></span></td><td>Name: Zoom To Map View<br/>ID: layout_zoomToMapViewGallery</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Map<br/>ID: esri_layouts_activatedMapGroup</td></tr>
<tr><td><span title="esri_layouts_arrangeGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Arrange<br/>ID: esri_layouts_arrangeGroup<br/>Condition: esri_layouts_layoutOrPresentationPane</td></tr>
<tr><td><span title="esri_layouts_arrowheadFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_arrowheadFormatGroup<br/>Condition: esri_layouts_arrowheadGroupCondition</td></tr>
<tr><td><span title="esri_layouts_aviationNorthArrowFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_aviationNorthArrowFormatGroup<br/>Condition: esri_layouts_aviationNorthArrowCondition</td></tr>
<tr><td><span title="esri_layouts_backgroundFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Background<br/>ID: esri_layouts_backgroundFormatGroup<br/>Condition: esri_layouts_backgroundGroupCondition</td></tr>
<tr><td><span title="esri_layouts_borderFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Border<br/>ID: esri_layouts_borderFormatGroup<br/>Condition: esri_layouts_borderGroupCondition</td></tr>
<tr><td><span title="esri_layouts_clipboardGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_layouts_clipboardGroup</td></tr>
<tr><td><span title="esri_layouts_editGraphicGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editGraphicGroup<br/>Condition: esri_layouts_editGraphicGroupCondition</td></tr>
<tr><td><span title="esri_layouts_editGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editGroup</td></tr>
<tr><td><span title="esri_layouts_editMapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editMapFrameGroup<br/>Condition: esri_layouts_editMapFrameGroupCondition</td></tr>
<tr><td><span title="esri_layouts_editPictureGraphicGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editPictureGraphicGroup<br/>Condition: esri_layouts_editPictureGraphicGroupCondition</td></tr>
<tr><td><span title="esri_layouts_editTextGraphicGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Edit<br/>ID: esri_layouts_editTextGraphicGroup<br/>Condition: esri_layouts_editTextGraphicGroupCondition</td></tr>
<tr><td><span title="esri_layouts_effectsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Effects<br/>ID: esri_layouts_effectsGroup<br/>Condition: esri_layouts_effectsGroupCondition</td></tr>
<tr><td><span title="esri_layouts_elevationGuideBarFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_elevationGuideBarFormatGroup<br/>Condition: esri_layouts_elevationGuideBarCondition</td></tr>
<tr><td><span title="esri_layouts_glossaryTableFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_glossaryTableFormatGroup<br/>Condition: esri_layouts_glossaryTableCondition</td></tr>
<tr><td><span title="esri_layouts_insertGraphicGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Graphics and Text<br/>ID: esri_layouts_insertGraphicGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertGraphicGroupFormat"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Insert Graphics and Text<br/>ID: esri_layouts_insertGraphicGroupFormat<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertMapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew16.png"></span></td><td>Name: Map Frames<br/>ID: esri_layouts_insertMapFrameGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_insertMapSurroundGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow16.png"></span></td><td>Name: Map Surrounds<br/>ID: esri_layouts_insertMapSurroundGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_legendFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Legend<br/>ID: esri_layouts_legendFormatGroup<br/>Condition: esri_layouts_legendCondition</td></tr>
<tr><td><span title="esri_layouts_legendItemFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Legend Item<br/>ID: esri_layouts_legendItemFormatGroup<br/>Condition: esri_layouts_legendItemCondition</td></tr>
<tr><td><span title="esri_layouts_lineFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_lineFormatGroup<br/>Condition: esri_layouts_lineGroupCondition</td></tr>
<tr><td><span title="esri_layouts_mapActivatedPageNavigateGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_mapActivatedPageNavigateGroup</td></tr>
<tr><td><span title="esri_layouts_mapArrangeGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Arrange<br/>ID: esri_layouts_mapArrangeGroup</td></tr>
<tr><td><span title="esri_layouts_mapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map16.png"></span></td><td>Name: Map<br/>ID: esri_layouts_mapFrameGroup</td></tr>
<tr><td><span title="esri_layouts_mapGridFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Map Grid<br/>ID: esri_layouts_mapGridFormatGroup<br/>Condition: esri_layouts_mapGridCondition</td></tr>
<tr><td><span title="esri_layouts_mapSurroundMapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrame32.png"></span></td><td>Name: Map Frame<br/>ID: esri_layouts_mapSurroundMapFrameGroup<br/>Condition: esri_layouts_compositeDesignCondition</td></tr>
<tr><td><span title="esri_layouts_measureGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Measure<br/>ID: esri_layouts_measureGroup</td></tr>
<tr><td><span title="esri_layouts_meterReferenceFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_meterReferenceFormatGroup<br/>Condition: esri_layouts_meterReferenceCondition</td></tr>
<tr><td></td><td>Name: Angle<br/>ID: esri_layouts_northArrowAngleGroup<br/>Condition: esri_layouts_northArrowDesignCondition</td></tr>
<tr><td><span title="esri_layouts_northArrowFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_northArrowFormatGroup<br/>Condition: esri_layouts_northArrowCondition</td></tr>
<tr><td><span title="esri_layouts_overprintGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OverprintSimulate16.png"></span></td><td>Name: Overprint<br/>ID: esri_layouts_overprintGroup</td></tr>
<tr><td><span title="esri_layouts_pageDesignGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPortrait16.png"></span></td><td>Name: Page Setup<br/>ID: esri_layouts_pageDesignGroup</td></tr>
<tr><td><span title="esri_layouts_pageNavigateGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_layouts_pageNavigateGroup</td></tr>
<tr><td><span title="esri_layouts_pageShowGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers16.png"></span></td><td>Name: Show<br/>ID: esri_layouts_pageShowGroup</td></tr>
<tr><td><span title="esri_layouts_pointFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_pointFormatGroup<br/>Condition: esri_layouts_pointGroupCondition</td></tr>
<tr><td><span title="esri_layouts_polygonFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_polygonFormatGroup<br/>Condition: esri_layouts_polygonGroupCondition</td></tr>
<tr><td><span title="esri_layouts_productFeatureGuideFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_productFeatureGuideFormatGroup<br/>Condition: esri_layouts_productFeatureGuideCondition</td></tr>
<tr><td><span title="esri_layouts_productGridStreetIndexFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_productGridStreetIndexFormatGroup<br/>Condition: esri_layouts_productGridStreetIndexCondition</td></tr>
<tr><td><span title="esri_layouts_reviewGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlueCircleOn32.png"></span></td><td>Name: Review<br/>ID: esri_layouts_reviewGroup</td></tr>
<tr><td><span title="esri_layouts_scaleBarDivisionsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBarDivisions16.png"></span></td><td>Name: Divisions<br/>ID: esri_layouts_scaleBarDivisionsGroup<br/>Condition: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td><span title="esri_layouts_scaleBarFittingStrategyGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBarFitting16.png"></span></td><td>Name: Fitting Strategy<br/>ID: esri_layouts_scaleBarFittingStrategyGroup<br/>Condition: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td><span title="esri_layouts_scaleBarFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_scaleBarFormatGroup<br/>Condition: esri_layouts_scaleBarsCondition</td></tr>
<tr><td><span title="esri_layouts_scaleBarUnitsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBarUnits16.png"></span></td><td>Name: Units<br/>ID: esri_layouts_scaleBarUnitsGroup<br/>Condition: esri_layouts_scaleBarDesignCondition</td></tr>
<tr><td><span title="esri_layouts_selectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool16.png"></span></td><td>Name: Elements<br/>ID: esri_layouts_selectionGroup</td></tr>
<tr><td><span title="esri_layouts_shadowFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolSymbolTab16.png"></span></td><td>Name: Drop Shadow<br/>ID: esri_layouts_shadowFormatGroup<br/>Condition: esri_layouts_shadowGroupCondition</td></tr>
<tr><td><span title="esri_layouts_sizeAndPositionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementSize16.png"></span></td><td>Name: Size & Position<br/>ID: esri_layouts_sizeAndPositionGroup<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_slopeGuideFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_slopeGuideFormatGroup<br/>Condition: esri_layouts_slopeGuideCondition</td></tr>
<tr><td><span title="esri_layouts_subElementGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CurrentSelectionGroup16.png"></span></td><td>Name: Current Selection<br/>ID: esri_layouts_subElementGroup<br/>Condition: esri_layouts_subElementGroupCondition</td></tr>
<tr><td><span title="esri_layouts_tableFrameFieldFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Table Frame Field<br/>ID: esri_layouts_tableFrameFieldFormatGroup<br/>Condition: esri_layouts_tableFrameFieldCondition</td></tr>
<tr><td><span title="esri_layouts_tableFrameFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Table Frame<br/>ID: esri_layouts_tableFrameFormatGroup<br/>Condition: esri_layouts_tableFrameCondition</td></tr>
<tr><td><span title="esri_layouts_textFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolGroup16.png"></span></td><td>Name: Text Symbol<br/>ID: esri_layouts_textFormatGroup<br/>Condition: esri_layouts_textFormatGroupCondition</td></tr>
<tr><td><span title="esri_layouts_thumbnailGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate16.png"></span></td><td>Name: Thumbnail<br/>ID: esri_layouts_thumbnailGroup<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_layouts_topoCompassRoseFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_topoCompassRoseFormatGroup<br/>Condition: esri_layouts_topoCompassRoseCondition</td></tr>
<tr><td><span title="esri_layouts_topoNorthArrowFormatGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SymbolGroup16.png"></span></td><td>Name: Symbol<br/>ID: esri_layouts_topoNorthArrowFormatGroup<br/>Condition: esri_layouts_topoNorthArrowCondition</td></tr>
<tr><td><span title="esri_presentations_clipboardGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_presentations_clipboardGroup</td></tr>
<tr><td><span title="esri_presentations_editGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Edit<br/>ID: esri_presentations_editGroup</td></tr>
<tr><td><span title="esri_presentations_effectsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Effects<br/>ID: esri_presentations_effectsGroup<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_elementsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool16.png"></span></td><td>Name: Elements<br/>ID: esri_presentations_elementsGroup<br/>Condition: esri_layouts_canEditElementsCondition</td></tr>
<tr><td><span title="esri_presentations_insertElementsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygonText16.png"></span></td><td>Name: Elements<br/>ID: esri_presentations_insertElementsGroup<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td><span title="esri_presentations_insertPagesGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertBlankPageType16.png"></span></td><td>Name: Page<br/>ID: esri_presentations_insertPagesGroup<br/>Condition: esri_presentations_insertPageCondition</td></tr>
<tr><td><span title="esri_presentations_mapNavigationGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool16.png"></span></td><td>Name: Navigate Map<br/>ID: esri_presentations_mapNavigationGroup<br/>Condition: esri_presentations_isMapPageCondition</td></tr>
<tr><td><span title="esri_presentations_navigationOverlaysGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NavControl16.png"></span></td><td>Name: Navigation<br/>ID: esri_presentations_navigationOverlaysGroup<br/>Condition: esri_presentations_isMapFrameActivatedCondition</td></tr>
<tr><td><span title="esri_presentations_notesGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpeakerNotes16.png"></span></td><td>Name: Notes<br/>ID: esri_presentations_notesGroup</td></tr>
<tr><td><span title="esri_presentations_pageNavigationGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_presentations_pageNavigationGroup</td></tr>
<tr><td></td><td>Name: Page Setup<br/>ID: esri_presentations_pageSetupGroup</td></tr>
<tr><td><span title="esri_presentations_pageShowGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers16.png"></span></td><td>Name: Show<br/>ID: esri_presentations_pageShowGroup</td></tr>
<tr><td><span title="esri_presentations_playbackGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationFullScreen16.png"></span></td><td>Name: Playback<br/>ID: esri_presentations_playbackGroup</td></tr>
<tr><td><span title="esri_project_layout"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Project<br/>ID: esri_project_layout</td></tr>
<tr><td><span title="esri_project_report"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Project<br/>ID: esri_project_report</td></tr>
<tr><td></td><td>Name: Map<br/>ID: esri_reports_activatedMapGroup</td></tr>
<tr><td><span title="esri_reports_arrangeGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Arrange<br/>ID: esri_reports_arrangeGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_colorGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency16.png"></span></td><td>Name: Appearance<br/>ID: esri_reports_colorGroup<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_columnsDetailsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Details16.png"></span></td><td>Name: Columns<br/>ID: esri_reports_columnsDetailsGroup<br/>Condition: esri_reports_detailsFormatCondition</td></tr>
<tr><td><span title="esri_reports_columnsGroupGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Grouping16.png"></span></td><td>Name: Columns<br/>ID: esri_reports_columnsGroupGroup<br/>Condition: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td><span title="esri_reports_editGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFindText16.png"></span></td><td>Name: Edit<br/>ID: esri_reports_editGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_exclusionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: Exclusion<br/>ID: esri_reports_exclusionGroup<br/>Condition: esri_reports_pageFooterHeaderFormatCondition</td></tr>
<tr><td><span title="esri_reports_generalDetailsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: General<br/>ID: esri_reports_generalDetailsGroup<br/>Condition: esri_reports_detailsFormatCondition</td></tr>
<tr><td><span title="esri_reports_generalGroupFooterGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: General<br/>ID: esri_reports_generalGroupFooterGroup<br/>Condition: esri_reports_groupFooterFormatCondition</td></tr>
<tr><td><span title="esri_reports_generalGroupHeaderGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: General<br/>ID: esri_reports_generalGroupHeaderGroup<br/>Condition: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td><span title="esri_reports_generalReportFooterGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: General<br/>ID: esri_reports_generalReportFooterGroup<br/>Condition: esri_reports_reportFooterFormatCondition</td></tr>
<tr><td><span title="esri_reports_generalReportHeaderGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: General<br/>ID: esri_reports_generalReportHeaderGroup<br/>Condition: esri_reports_reportHeaderFormatCondition</td></tr>
<tr><td><span title="esri_reports_groupGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Grouping16.png"></span></td><td>Name: Grouping<br/>ID: esri_reports_groupGroup<br/>Condition: esri_reports_groupHeaderFormatCondition</td></tr>
<tr><td><span title="esri_reports_insertDataGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Data<br/>ID: esri_reports_insertDataGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_insertGraphicGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Picture16.png"></span></td><td>Name: Graphics<br/>ID: esri_reports_insertGraphicGroup<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_insertMapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew16.png"></span></td><td>Name: Map Frames<br/>ID: esri_reports_insertMapFrameGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_insertTextGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText16.png"></span></td><td>Name: Text<br/>ID: esri_reports_insertTextGroup<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reports_pageDesignGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutPortrait16.png"></span></td><td>Name: Page Setup<br/>ID: esri_reports_pageDesignGroup</td></tr>
<tr><td><span title="esri_reports_pageNavigateGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_reports_pageNavigateGroup</td></tr>
<tr><td><span title="esri_reports_pageShowGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Rulers16.png"></span></td><td>Name: Show<br/>ID: esri_reports_pageShowGroup</td></tr>
<tr><td><span title="esri_reports_previewGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportPreview16.png"></span></td><td>Name: Preview<br/>ID: esri_reports_previewGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_propertyGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport16.png"></span></td><td>Name: Properties<br/>ID: esri_reports_propertyGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_reportGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport16.png"></span></td><td>Name: Report Section<br/>ID: esri_reports_reportGroup<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reports_selectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool16.png"></span></td><td>Name: Elements<br/>ID: esri_reports_selectionGroup</td></tr>
<tr><td><span title="esri_reports_sizeGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Details16.png"></span></td><td>Name: Size<br/>ID: esri_reports_sizeGroup<br/>Condition: esri_reports_anyReportPane</td></tr>
<tr><td><span title="esri_reportTemplates_customGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportTemplateFile16.png"></span></td><td>Name: Template<br/>ID: esri_reportTemplates_customGroup<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_insertDataGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Data<br/>ID: esri_reportTemplates_insertDataGroup<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_insertMapFrameGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew16.png"></span></td><td>Name: Map Frames<br/>ID: esri_reportTemplates_insertMapFrameGroup<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
<tr><td><span title="esri_reportTemplates_reportGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRelatedReport16.png"></span></td><td>Name: Report Section<br/>ID: esri_reportTemplates_reportGroup<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Color Management<br/>ID: esri_layouts_colorManagementPage</td></tr>
<tr><td>Name: General<br/>ID: esri_layouts_layoutGeneralPage</td></tr>
<tr><td>Name: Page Setup<br/>ID: esri_layouts_layoutSetupPage</td></tr>
<tr><td>Name: View<br/>ID: esri_layouts_mapFrameViewPage</td></tr>
<tr><td>Name: View<br/>ID: esri_layouts_mapFrameViewPage</td></tr>
<tr><td>Name: Map Series<br/>ID: esri_layouts_mapSeriesPage</td></tr>
<tr><td>Name: Color Management<br/>ID: esri_presentations_presentationColorManagementPage</td></tr>
<tr><td>Name: General<br/>ID: esri_presentations_presentationGeneralPage</td></tr>
<tr><td>Name: Page Setup<br/>ID: esri_presentations_presentationPageSetupPage</td></tr>
<tr><td>Name: Color Management<br/>ID: esri_reports_reportColorManagementPropPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_reports_reportDescriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_reports_reportDescriptionPropertyPage</td></tr>
<tr><td>Name: Metadata<br/>ID: esri_reports_reportDescriptionPropertyPage</td></tr>
<tr><td>Name: Expressions<br/>ID: esri_reports_reportExpressionsPage<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td>Name: Expressions<br/>ID: esri_reports_reportExpressionsPage<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: General<br/>ID: esri_reports_reportGeneralPage</td></tr>
<tr><td>Name: Sorting<br/>ID: esri_reports_reportGroupSortPage</td></tr>
<tr><td>Name: Sorting<br/>ID: esri_reports_reportGroupSortPage</td></tr>
<tr><td>Name: Page Setup<br/>ID: esri_reports_reportPageSetupPage</td></tr>
<tr><td>Name: Source<br/>ID: esri_reports_reportSourcePage<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td>Name: Source<br/>ID: esri_reports_reportSourcePage<br/>Condition: esri_reports_reportPane</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_alignMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Align<br/>ID: esri_layouts_alignMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Auto Text Menu<br/>ID: esri_layouts_autoTextToolContextMenu</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_categoryContextMenu</td></tr>
<tr><td></td><td>Name: Change Segment<br/>ID: esri_layouts_ChangeSegmentMenu</td></tr>
<tr><td></td><td>Name: Chart Frame Menu<br/>ID: esri_layouts_chartContextMenu</td></tr>
<tr><td><span title="esri_layouts_distributeMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Distribute<br/>ID: esri_layouts_distributeMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Dual Scale Bar Part Menu<br/>ID: esri_layouts_DualScaleBarPartContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_elementContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_elementPostCommonMenu</td></tr>
<tr><td></td><td>Name: Extent Indicator Menu<br/>ID: esri_layouts_extentIndicatorContextMenu</td></tr>
<tr><td></td><td>Name: Grid Menu<br/>ID: esri_layouts_gridContextMenu</td></tr>
<tr><td><span title="esri_layouts_GroupUngroupMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Group<br/>ID: esri_layouts_GroupUngroupMenu</td></tr>
<tr><td></td><td>Name: Guide<br/>ID: esri_layouts_guideContextMenu</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_layoutContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_layoutElementPreCommonMenu</td></tr>
<tr><td></td><td>Name: Legend Menu<br/>ID: esri_layouts_legendContextMenu</td></tr>
<tr><td></td><td>Name: Legend Item Menu<br/>ID: esri_layouts_legendItemContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_mapElementPreCommonMenu</td></tr>
<tr><td></td><td>Name: Map Frame Menu<br/>ID: esri_layouts_mapFrameContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_mapGraphicContextMenu</td></tr>
<tr><td></td><td>Name: Map Series Menu<br/>ID: esri_layouts_mapSeriesContextMenu</td></tr>
<tr><td></td><td>Name: Map Series Group Menu<br/>ID: esri_layouts_mapSeriesGroupContextMenu</td></tr>
<tr><td></td><td>Name: Map Series Page Menu<br/>ID: esri_layouts_mapSeriesPageContextMenu</td></tr>
<tr><td></td><td>Name: Text Menu<br/>ID: esri_layouts_mapTextContextMenu</td></tr>
<tr><td><span title="esri_layouts_mergeShapesMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Intersect32.png"></span></td><td>Name: Merge Shapes<br/>ID: esri_layouts_mergeShapesMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_nudgeMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeDown32.png"></span></td><td>Name: Nudge<br/>ID: esri_layouts_nudgeMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td><span title="esri_layouts_orderMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td><td>Name: Order<br/>ID: esri_layouts_orderMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: New Layout<br/>ID: esri_layouts_projectContainer</td></tr>
<tr><td></td><td>Name: Layout Menu<br/>ID: esri_layouts_projectItem</td></tr>
<tr><td><span title="esri_layouts_rotateOrFlipMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRotateFlipHorizontal32.png"></span></td><td>Name: Rotate Or Flip<br/>ID: esri_layouts_rotateOrFlipMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Ruler<br/>ID: esri_layouts_rulerContextMenu</td></tr>
<tr><td></td><td>Name: Segment Sketch Context Menu<br/>ID: esri_layouts_SegmentSketchContextMenu</td></tr>
<tr><td></td><td>Name: Table Frame Menu<br/>ID: esri_layouts_tableFrameContextMenu</td></tr>
<tr><td></td><td>Name: Field Menu<br/>ID: esri_layouts_tableFrameFieldContextMenu</td></tr>
<tr><td></td><td>Name: Text Menu<br/>ID: esri_layouts_textElementCommonMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_layouts_textElementContextMenu</td></tr>
<tr><td></td><td>Name: Vertex Sketch Context Menu<br/>ID: esri_layouts_VertexSketchContextMenu</td></tr>
<tr><td></td><td>Name: Layout Filter<br/>ID: esri_mapping_tocLayoutFilterMenu</td></tr>
<tr><td></td><td>Name: Presentation<br/>ID: esri_presentations_containerContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_presentations_elementContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_presentations_elementPostCommonMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_presentations_elementPreCommonMenu</td></tr>
<tr><td></td><td>Name: Fly<br/>ID: esri_presentations_flyTransitionContextMenu</td></tr>
<tr><td></td><td>Name: Presentation<br/>ID: esri_presentations_itemContextMenu</td></tr>
<tr><td></td><td>Name: Map Navigation<br/>ID: esri_presentations_mapNavigaionContextMenu</td></tr>
<tr><td></td><td>Name: Map Navigation<br/>ID: esri_presentations_mapNavigaionFullScreenContextMenu</td></tr>
<tr><td></td><td>Name: Navigation<br/>ID: esri_presentations_mapPageNavigaionContextMenu</td></tr>
<tr><td></td><td>Name: Navigation<br/>ID: esri_presentations_pageNavigaionContextMenu</td></tr>
<tr><td></td><td>Name: Presentation Menu<br/>ID: esri_presentations_presentationContextMenu</td></tr>
<tr><td></td><td>Name: Presentation Map Node Menu<br/>ID: esri_presentations_presentationMapNodeContextMenu</td></tr>
<tr><td></td><td>Name: Ruler<br/>ID: esri_presentations_rulerContextMenu</td></tr>
<tr><td></td><td>Name: Swipe<br/>ID: esri_presentations_swipeTransitionContextMenu</td></tr>
<tr><td></td><td>Name: Text Menu<br/>ID: esri_presentations_textElementContextMenu</td></tr>
<tr><td></td><td>Name: Transition<br/>ID: esri_presentations_transitionContextMenu</td></tr>
<tr><td></td><td>Name: Map Frame Element Menu<br/>ID: esri_report_mapFrameDynamicContextMenu</td></tr>
<tr><td></td><td>Name: Map Frame Element Menu<br/>ID: esri_report_mapFrameStaticContextMenu</td></tr>
<tr><td></td><td>ID: esri_report_reportElementInlineMenu</td></tr>
<tr><td><span title="esri_reports_addAboveMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertPageAbove32.png"></span></td><td>Name: Add Above<br/>ID: esri_reports_addAboveMenu</td></tr>
<tr><td><span title="esri_reports_addBelowMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertPageBelow32.png"></span></td><td>Name: Add Below<br/>ID: esri_reports_addBelowMenu</td></tr>
<tr><td><span title="esri_reports_alignMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlign32.png"></span></td><td>Name: Align<br/>ID: esri_reports_alignMenu<br/>Condition: esri_layouts_selectedElementsNotPartsCondition</td></tr>
<tr><td></td><td>Name: Chart Frame Menu<br/>ID: esri_reports_chartFrameContextMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_reports_elementBasicSubMenu</td></tr>
<tr><td></td><td>Name: Element Menu<br/>ID: esri_reports_elementContextMenu</td></tr>
<tr><td></td><td>Name: New Layout<br/>ID: esri_reports_projectContainerMenu</td></tr>
<tr><td></td><td>Name: Report Menu<br/>ID: esri_reports_projectItemMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportDetailsContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportGroupFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportGroupHeaderContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportHeaderContextMenu</td></tr>
<tr><td></td><td>Name: Layout Page Menu<br/>ID: esri_reports_reportLayoutPageContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportPageFooterContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportPageHeaderContextMenu</td></tr>
<tr><td></td><td>Name: Related Reports Menu<br/>ID: esri_reports_reportRelateSectionContextMenu</td></tr>
<tr><td></td><td>Name: Reports Menu<br/>ID: esri_reports_reportsContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportSectionContextMenu</td></tr>
<tr><td></td><td>ID: esri_reports_reportSectionContextSubmenu</td></tr>
<tr><td></td><td>ID: esri_reports_textElementContextMenu</td></tr>
<tr><td><span title="esri_reportTemplates_addAboveMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertPageAbove32.png"></span></td><td>Name: Add Above<br/>ID: esri_reportTemplates_addAboveMenu</td></tr>
<tr><td><span title="esri_reportTemplates_addBelowMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/InsertPageBelow32.png"></span></td><td>Name: Add Below<br/>ID: esri_reportTemplates_addBelowMenu</td></tr>
<tr><td></td><td>Name: Layout Page Menu<br/>ID: esri_reportTemplates_reportLayoutPageContextMenu</td></tr>
<tr><td></td><td>ID: esri_reportTemplates_reportSectionContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_SketchToolbar</td></tr>
</table>

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Layout<br/>ID: esri_layouts</td></tr>
<tr><td>Name: Presentations<br/>ID: esri_presentations</td></tr>
<tr><td>Name: Reports<br/>ID: esri_reports_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No buttonPalette declared.</p>
<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Create a line element in a layout<br/>ID: esri_layouts_newLineGraphicToolPalette</td></tr>
<tr><td>Name: Create a map frame in a layout<br/>ID: esri_layouts_newMapFrameToolPalette</td></tr>
<tr><td>Name: Create a graphic element in a layout<br/>ID: esri_layouts_newPolygonGraphicToolPalette</td></tr>
<tr><td>Name: Create a text element in a layout<br/>ID: esri_layouts_newTextToolPalette</td></tr>
<tr><td>Name: Reshape<br/>ID: esri_layouts_reshapeElementToolPalette<br/>Condition: esri_layouts_elementReshapeCondition</td></tr>
<tr><td>Name: Select<br/>ID: esri_layouts_selectToolPalette</td></tr>
<tr><td>Name: Create a line element in a report<br/>ID: esri_reports_newLineGraphicToolPalette</td></tr>
<tr><td>Name: Create a map frame in a report<br/>ID: esri_reports_newMapFrameToolPalette</td></tr>
<tr><td>Name: Create a graphic element in a report<br/>ID: esri_reports_newPolygonGraphicToolPalette</td></tr>
<tr><td>Name: Select<br/>ID: esri_reports_selectToolPalette</td></tr>
<tr><td>Name: Statistics<br/>ID: esri_reports_statisticToolPalette</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_layouts_layoutPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td><td>Name: Layout<br/>ID: esri_layouts_layoutPane</td></tr>
<tr><td><span title="esri_presentations_viewPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PresentationView16.png"></span></td><td>Name: Presentation<br/>ID: esri_presentations_viewPane</td></tr>
<tr><td><span title="esri_reports_reportPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Report16.png"></span></td><td>Name: Report<br/>ID: esri_reports_reportPane</td></tr>
<tr><td><span title="esri_reportTemplates_reportTemplatePane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReportTemplateFile16.png"></span></td><td>Name: Report Template<br/>ID: esri_reportTemplates_reportTemplatePane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Map Frame Properties<br/>ID: esri_layouts_MapFrameMultiPropertySheet</td></tr>
<tr><td>Name: Map Frame Properties<br/>ID: esri_layouts_mapFramePropertySheet</td></tr>
<tr><td>Name: Layout Properties<br/>ID: esri_layouts_propertySheet</td></tr>
<tr><td>Name: Presentation Properties<br/>ID: esri_presentations_propertySheet</td></tr>
<tr><td>Name: Report Document Properties<br/>ID: esri_reports_docPropertySheet</td></tr>
<tr><td>Name: Report Properties<br/>ID: esri_reports_propertySheet</td></tr>
<tr><td>Name: Related Report Properties<br/>ID: esri_reports_relatePropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Expand menu of Measure Tools<br/>ID: esri_layout_measureSplitButton<br/>Condition: esri_layouts_layoutPaneCondition</td></tr>
<tr><td>Name: Export Layout<br/>ID: esri_layouts_exportLayoutSplitButton</td></tr>
<tr><td>Name: Bring Forward<br/>ID: esri_layouts_mapBringForward</td></tr>
<tr><td>Name: Send Backward<br/>ID: esri_layouts_mapSendBackward</td></tr>
<tr><td>Name: Define a map series on the layout<br/>ID: esri_layouts_mapSeriesSplitButton</td></tr>
<tr><td>Name: Add a chart frame to a layout.<br/>ID: esri_layouts_newChartSplitButton</td></tr>
<tr><td>Name: Add a legend to a layout.<br/>ID: esri_layouts_newLegendSplitButton</td></tr>
<tr><td>Name: Add a north arrow to a layout.<br/>ID: esri_layouts_newNorthArrowSplitButton</td></tr>
<tr><td>Name: Add an additional map surround to a layout.<br/>ID: esri_layouts_newProductionSplitButton</td></tr>
<tr><td>Name: Add a scale bar to a layout.<br/>ID: esri_layouts_newScaleBarSplitButton</td></tr>
<tr><td>Name: Add a table frame to a layout.<br/>ID: esri_layouts_newTableFrameSplitButton</td></tr>
<tr><td>ID: esri_presentations_editPasteSplitButton<br/>Condition: esri_presentations_isElementsEditModeCondition</td></tr>
<tr><td>Name: Open current explore tool<br/>ID: esri_presentations_exploreSplitButton<br/>Condition: esri_presentations_isMapPageCondition</td></tr>
<tr><td>Name: Export Presentation<br/>ID: esri_presentations_exportPresentationSplitButton</td></tr>
<tr><td>Name: Full Screen<br/>ID: esri_presentations_fullScreenSplitButton</td></tr>
<tr><td>Name: Create a new presentation.<br/>ID: esri_presentations_newPresentationSplitButton</td></tr>
<tr><td>Name: Notes<br/>ID: esri_presentations_notesSplitButton</td></tr>
<tr><td>Name: Create a new report.<br/>ID: esri_reports_newReportSplitButton</td></tr>
<tr><td>Name: Save A Template<br/>ID: esri_reportTemplates_saveTemplateSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_arrangeSubGroup</td></tr>
<tr><td>ID: esri_layouts_scaleBarDivisionsSubgroup</td></tr>
<tr><td>ID: esri_layouts_scaleBarDivisionsValueSubgroup</td></tr>
<tr><td>ID: esri_layouts_thumbnail_SubGroup</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Activated Map Frame<br/>ID: esri_layouts_activatedMapTabGroup</td></tr>
<tr><td>Name: Layout<br/>ID: esri_layouts_layoutTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_layouts_LayoutTabGroup</td></tr>
<tr><td>Name: Selection<br/>ID: esri_layouts_selectionTabGroup</td></tr>
<tr><td>Name: Manage<br/>ID: esri_reports_ReportTabGroup</td></tr>
<tr><td>Name: Report Section<br/>ID: esri_reports_selectedSectionTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Layout<br/>ID: esri_layouts_ActivateMapTab<br/>Condition: esri_layouts_mapActivatedCondition</td></tr>
<tr><td>Name: Design<br/>ID: esri_layouts_compositeDesignTab<br/>Condition: esri_layouts_compositeDesignCondition</td></tr>
<tr><td>Name: Format<br/>ID: esri_layouts_FormatTab<br/>Condition: esri_layouts_selectedElementOrPartsNotMapGraphicsCondition</td></tr>
<tr><td>Name: Layout<br/>ID: esri_layouts_homeTab<br/>Condition: esri_layouts_layoutPane</td></tr>
<tr><td>Name: Manage<br/>ID: esri_layouts_LayoutContainer<br/>Condition: esri_LayoutContainer</td></tr>
<tr><td>Name: Presentation<br/>ID: esri_presentations_homeTab<br/>Condition: esri_presentations_viewPaneCondition</td></tr>
<tr><td>Name: Report<br/>ID: esri_reports_ActivateMapTab<br/>Condition: esri_report_mapActivatedCondition</td></tr>
<tr><td>Name: Format<br/>ID: esri_reports_compositeFormatTab<br/>Condition: esri_reports_compositeFormatCondition</td></tr>
<tr><td>Name: Report<br/>ID: esri_reports_homeTab<br/>Condition: esri_reports_reportPane</td></tr>
<tr><td>Name: Manage<br/>ID: esri_reports_ReportContainer<br/>Condition: esri_ReportContainer</td></tr>
<tr><td>Name: Report Template<br/>ID: esri_reportTemplates_homeTab<br/>Condition: esri_reportTemplates_reportTemplatePane</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_layouts_navigationToolbar</td></tr>
<tr><td>ID: esri_layouts_textSymbolFontToolbar</td></tr>
</table>



Click this link to view [ArcGISLayout.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/ArcGISLayout.daml.xml).

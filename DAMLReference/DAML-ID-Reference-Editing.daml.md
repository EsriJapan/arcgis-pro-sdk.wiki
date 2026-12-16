```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/18/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```


Click this link to view [Editing.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/Editing.daml.xml).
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

<tr><td><span title="esri_editing_AbsoluteXYZContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td><td>Name: Absolute X,Y,Z<br/>ID: esri_editing_AbsoluteXYZContextMenuItem</td></tr>
<tr><td><span title="esri_editing_ActivateControlPointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingVertexConvertToControlPoint32.png"></span></td><td>Name: Convert Vertex to Control Point<br/>ID: esri_editing_ActivateControlPointContextMenuItem<br/>Condition: esri_editing_ContextSketchNormalVertexCondition</td></tr>
<tr><td><span title="esri_editing_AddDeviceLocationCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PointOnTheMap32.png"></span></td><td>Name: Add Device Location<br/>ID: esri_editing_AddDeviceLocationCommand</td></tr>
<tr><td></td><td>Name: Add to Favorites<br/>ID: esri_editing_addFavoriteCommand<br/>Condition: esri_editing_EditingCondition</td></tr>
<tr><td><span title="esri_editing_AlignBottomCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Bottom<br/>ID: esri_editing_AlignBottomCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignCenterCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Center<br/>ID: esri_editing_AlignCenterCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignEdgeCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignEdge32.png"></span></td><td>Name: Align Edge<br/>ID: esri_editing_AlignEdgeCommand<br/>Condition: esri_editing_TopologyCondition</td></tr>
<tr><td><span title="esri_editing_AlignFeaturesCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignToShape32.png"></span></td><td>Name: Align Features<br/>ID: esri_editing_AlignFeaturesCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignLeftCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Left<br/>ID: esri_editing_AlignLeftCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignMiddleCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Middle<br/>ID: esri_editing_AlignMiddleCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignParcels"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelAlignSelectedParcels32.png"></span></td><td>Name: Align Parcels<br/>ID: esri_editing_AlignParcels<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignParcelsDropdownEntry"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelAlignSelectedParcels32.png"></span></td><td>Name: Align Parcels<br/>ID: esri_editing_AlignParcelsDropdownEntry<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignRightCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Right<br/>ID: esri_editing_AlignRightCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignTopCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Align Top<br/>ID: esri_editing_AlignTopCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AllCapsText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: All Caps<br/>ID: esri_editing_AllCapsText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_AngleCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td><td>Name: Angle<br/>ID: esri_editing_AngleCommand</td></tr>
<tr><td><span title="esri_editing_annotationAddLeaderButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationAddLeader32.png"></span></td><td>Name: Add Leader<br/>ID: esri_editing_annotationAddLeaderButton</td></tr>
<tr><td><span title="esri_editing_annotationConvertToMultiPartButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationConvertToMulitPart32.png"></span></td><td>Name: Convert to Multiple Parts<br/>ID: esri_editing_annotationConvertToMultiPartButton</td></tr>
<tr><td><span title="esri_editing_annotationConvertToSinglePartButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationConvertToSinglePart32.png"></span></td><td>Name: Convert to Single Part<br/>ID: esri_editing_annotationConvertToSinglePartButton</td></tr>
<tr><td><span title="esri_editing_annotationDeleteLeaderButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationDeleteLeader32.png"></span></td><td>Name: Delete Leader<br/>ID: esri_editing_annotationDeleteLeaderButton</td></tr>
<tr><td><span title="esri_editing_annotationEditLeaderButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Leader Vertices<br/>ID: esri_editing_annotationEditLeaderButton</td></tr>
<tr><td><span title="esri_editing_annotationFlipAnnotationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationFlip32.png"></span></td><td>Name: Flip Annotation<br/>ID: esri_editing_annotationFlipAnnotationButton</td></tr>
<tr><td><span title="esri_editing_annotationFlipAnnotationToolbarButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipAnnotation32.png"></span></td><td>Name: Flip Annotation<br/>ID: esri_editing_annotationFlipAnnotationToolbarButton</td></tr>
<tr><td></td><td>Name: Follow Feature Mode<br/>ID: esri_editing_annotationFollowFeatureModeButton</td></tr>
<tr><td><span title="esri_editing_annotationFollowThisFeatureButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFollowThisFeature32.png"></span></td><td>Name: Follow this Feature<br/>ID: esri_editing_annotationFollowThisFeatureButton</td></tr>
<tr><td><span title="esri_editing_annotationMakeCurvedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoCurvedTool32.png"></span></td><td>Name: Curved<br/>ID: esri_editing_annotationMakeCurvedButton</td></tr>
<tr><td><span title="esri_editing_annotationMakeHorizontalButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoHorizontalTool32.png"></span></td><td>Name: Horizontal<br/>ID: esri_editing_annotationMakeHorizontalButton</td></tr>
<tr><td><span title="esri_editing_annotationMakeStraightButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoStraightTool32.png"></span></td><td>Name: Straight<br/>ID: esri_editing_annotationMakeStraightButton</td></tr>
<tr><td><span title="esri_editing_annotationStackButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationStack32.png"></span></td><td>Name: Stack<br/>ID: esri_editing_annotationStackButton</td></tr>
<tr><td><span title="esri_editing_annotationTabToggleSide"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnotationSwitchSide32.png"></span></td><td>Name: Toggle Side<br/>ID: esri_editing_annotationTabToggleSide</td></tr>
<tr><td><span title="esri_editing_annotationToggleAngle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnotationParallelPerpendicular32.png"></span></td><td>Name: Toggle Angle<br/>ID: esri_editing_annotationToggleAngle</td></tr>
<tr><td><span title="esri_editing_annotationToggleSide"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnotationSwitchSide32.png"></span></td><td>Name: Toggle Side<br/>ID: esri_editing_annotationToggleSide</td></tr>
<tr><td><span title="esri_editing_annotationUnstackButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationUnstack32.png"></span></td><td>Name: Unstack<br/>ID: esri_editing_annotationUnstackButton</td></tr>
<tr><td><span title="esri_editing_ArcConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingArcConstructor32.png"></span></td><td>Name: Arc Segment<br/>ID: esri_editing_ArcConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_ArrayCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArrayGeneral32.png"></span></td><td>Name: Array<br/>ID: esri_editing_ArrayCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_Attributes_AddNewToAssociationContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationshipSelect32.png"></span></td><td>Name: Add New To Container<br/>ID: esri_editing_Attributes_AddNewToAssociationContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_AddNewToRelationshipContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationshipSelect32.png"></span></td><td>Name: Add New To Relationship<br/>ID: esri_editing_Attributes_AddNewToRelationshipContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_AddRowContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddNewRows32.png"></span></td><td>Name: Insert Row<br/>ID: esri_editing_Attributes_AddRowContextMenuItem<br/>Condition: esri_editing_HasTableTemplates</td></tr>
<tr><td><span title="esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectRelatedRecords32.png"></span></td><td>Name: Add Selected To Relationship<br/>ID: esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_AddToMapContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td><td>Name: Add To Map<br/>ID: esri_editing_Attributes_AddToMapContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_ClearSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Clear Selection<br/>ID: esri_editing_Attributes_ClearSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_CopyAttributesContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy Attributes<br/>ID: esri_editing_Attributes_CopyAttributesContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_DeleteAssociationContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td><td>Name: Remove Association<br/>ID: esri_editing_Attributes_DeleteAssociationContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_DeleteSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_Attributes_DeleteSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_FlashSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_editing_Attributes_FlashSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_LayerPropertiesContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Layer Properties<br/>ID: esri_editing_Attributes_LayerPropertiesContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: New Template From Feature<br/>ID: esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_NewTemplateFromRecordContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: New Template From Record<br/>ID: esri_editing_Attributes_NewTemplateFromRecordContextMenuItem</td></tr>
<tr><td></td><td>Name: None<br/>ID: esri_editing_Attributes_NoneAssociationsContextMenuItem<br/>Condition: esri_editing_NeverEnabledCondition</td></tr>
<tr><td><span title="esri_editing_Attributes_OnlySelectThisContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect32.png"></span></td><td>Name: Only Select This<br/>ID: esri_editing_Attributes_OnlySelectThisContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_OpenPinnedPopupSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td><td>Name: Open New Pinned Pop-up<br/>ID: esri_editing_Attributes_OpenPinnedPopupSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_OpenPopupSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td><td>Name: Open Pop-up<br/>ID: esri_editing_Attributes_OpenPopupSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_OpenTableContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Attribute Table<br/>ID: esri_editing_Attributes_OpenTableContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_OpenTableWithSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td><td>Name: Attribute Table Showing Selection<br/>ID: esri_editing_Attributes_OpenTableWithSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_PanToSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_Attributes_PanToSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_PasteAttributesContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste Attributes<br/>ID: esri_editing_Attributes_PasteAttributesContextMenuItem</td></tr>
<tr><td></td><td>Name: 2x speed<br/>ID: esri_editing_Attributes_PlaybackSpeedDouble</td></tr>
<tr><td></td><td>Name: 0.5x speed<br/>ID: esri_editing_Attributes_PlaybackSpeedHalf</td></tr>
<tr><td></td><td>Name: 1x speed<br/>ID: esri_editing_Attributes_PlaybackSpeedNormal</td></tr>
<tr><td></td><td>Name: 3x speed<br/>ID: esri_editing_Attributes_PlaybackSpeedTriple</td></tr>
<tr><td><span title="esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td><td>Name: Remove All From Relationship<br/>ID: esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_RemoveFromRelationshipContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td><td>Name: Remove From Relationship<br/>ID: esri_editing_Attributes_RemoveFromRelationshipContextMenuItem</td></tr>
<tr><td></td><td>Name: All<br/>ID: esri_editing_Attributes_SelectAllAssociationsContextMenuItem</td></tr>
<tr><td></td><td>Name: Attached To<br/>ID: esri_editing_Attributes_SelectAttachedToAssociationsContextMenuItem</td></tr>
<tr><td></td><td>Name: Attachments<br/>ID: esri_editing_Attributes_SelectAttachmentsAssociationsContextMenuItem</td></tr>
<tr><td></td><td>Name: Connectivity<br/>ID: esri_editing_Attributes_SelectConnectivityAssociationsContextMenuItem</td></tr>
<tr><td></td><td>Name: Contained In<br/>ID: esri_editing_Attributes_SelectContainedInAssociationsContextMenuItem</td></tr>
<tr><td></td><td>Name: Contains<br/>ID: esri_editing_Attributes_SelectContainsAssociationsContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_SelectContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td><td>Name: Select<br/>ID: esri_editing_Attributes_SelectContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Standalone Table Properties<br/>ID: esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_StartPlay"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Play32.png"></span></td><td>Name: Play<br/>ID: esri_editing_Attributes_StartPlay</td></tr>
<tr><td><span title="esri_editing_Attributes_StepBack"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StepBackward32.png"></span></td><td>Name: Step Back<br/>ID: esri_editing_Attributes_StepBack</td></tr>
<tr><td><span title="esri_editing_Attributes_StepForward"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StepForward32.png"></span></td><td>Name: Step Forward<br/>ID: esri_editing_Attributes_StepForward</td></tr>
<tr><td><span title="esri_editing_Attributes_StopPlay"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Pause32.png"></span></td><td>Name: Pause<br/>ID: esri_editing_Attributes_StopPlay</td></tr>
<tr><td><span title="esri_editing_Attributes_TogglePlay"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Play32.png"></span></td><td>Name: Play<br/>ID: esri_editing_Attributes_TogglePlay</td></tr>
<tr><td><span title="esri_editing_Attributes_UnselectContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td><td>Name: Unselect<br/>ID: esri_editing_Attributes_UnselectContextMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_UnselectValidFeaturesMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingValidateFeatures32.png"></span></td><td>Name: Select Only Invalid Objects<br/>ID: esri_editing_Attributes_UnselectValidFeaturesMenuItem</td></tr>
<tr><td><span title="esri_editing_Attributes_ZoomToSelectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_Attributes_ZoomToSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_AttributeTransfer"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAttributeTransfer32.png"></span></td><td>Name: Transfer Attributes<br/>ID: esri_editing_AttributeTransfer<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AttributeTransferKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAttributeTransfer32.png"></span></td><td>Name: Transfer Attributes<br/>ID: esri_editing_AttributeTransferKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_attributeTreeLayersGotoFirstRecordButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepBackward16.png"></span></td><td>Name: Move To First Record<br/>ID: esri_editing_attributeTreeLayersGotoFirstRecordButton</td></tr>
<tr><td><span title="esri_editing_attributeTreeLayersGotoLastRecordButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepForward16.png"></span></td><td>Name: Move To Last Record<br/>ID: esri_editing_attributeTreeLayersGotoLastRecordButton</td></tr>
<tr><td><span title="esri_editing_attributeTreeLayersShowAllRecordsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowAllRecords16.png"></span></td><td>Name: Show All Records<br/>ID: esri_editing_attributeTreeLayersShowAllRecordsButton</td></tr>
<tr><td><span title="esri_editing_attributeTreeLayersShowSelectedRecordsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowSelectedRecords16.png"></span></td><td>Name: Show Selected Records<br/>ID: esri_editing_attributeTreeLayersShowSelectedRecordsButton</td></tr>
<tr><td><span title="esri_editing_AutoPanTraverse"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td><td>Name: Auto Pan<br/>ID: esri_editing_AutoPanTraverse</td></tr>
<tr><td></td><td>Name: Start Deleting Vertices<br/>ID: esri_editing_beginDeleteMode</td></tr>
<tr><td></td><td>Name: Start Adding Vertices<br/>ID: esri_editing_beginInsertMode</td></tr>
<tr><td><span title="esri_editing_BezierConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBezierCurveConstructor32.png"></span></td><td>Name: Bezier Curve Segment<br/>ID: esri_editing_BezierConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_BufferFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBuffer32.png"></span></td><td>Name: Buffer<br/>ID: esri_editing_BufferFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_calibrateRoute"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventCalibrateRoute32.png"></span></td><td>Name: Calibrate Route<br/>ID: esri_editing_calibrateRoute<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ChangeLineLengthCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimToLengthConstructor32.png"></span></td><td>Name: Change Line Length<br/>ID: esri_editing_ChangeLineLengthCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_changeParcelType"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeParcelType32.png"></span></td><td>Name: Change Parcel Type<br/>ID: esri_editing_changeParcelType<br/>Condition: esri_editing_parcelPolygonsSelectedCondition</td></tr>
<tr><td></td><td>Name: To Bezier Curve<br/>ID: esri_editing_changesegment_ToBezierCurveCommand</td></tr>
<tr><td></td><td>Name: To Circular Arc<br/>ID: esri_editing_changesegment_ToCircularArcCommand</td></tr>
<tr><td></td><td>Name: To Line<br/>ID: esri_editing_changesegment_ToLineCommand</td></tr>
<tr><td><span title="esri_editing_CircularArcContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCircularArcConstraint32.png"></span></td><td>Name: Circular Arc<br/>ID: esri_editing_CircularArcContextMenuItem</td></tr>
<tr><td><span title="esri_editing_ClearHighlightedGapsAndOverlaps"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearHighlight32.png"></span></td><td>Name: Clear<br/>ID: esri_editing_ClearHighlightedGapsAndOverlaps<br/>Condition: esri_editing_HasParcelFabricAndLicenseCondition</td></tr>
<tr><td><span title="esri_editing_ClearSketch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchDiscard32.png"></span></td><td>Name: Cancel<br/>ID: esri_editing_ClearSketch</td></tr>
<tr><td><span title="esri_editing_clearSlice"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Slice<br/>ID: esri_editing_clearSlice</td></tr>
<tr><td><span title="esri_editing_ClipCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures32.png"></span></td><td>Name: Clip<br/>ID: esri_editing_ClipCommand<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_CogoReaderOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Options<br/>ID: esri_editing_CogoReaderOptions</td></tr>
<tr><td><span title="esri_editing_ConstantElevationModeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstantZ32.png"></span></td><td>Name: Constant<br/>ID: esri_editing_ConstantElevationModeButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_ConstructGeodeticCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructGeodesic32.png"></span></td><td>Name: Construct Geodetic<br/>ID: esri_editing_ConstructGeodeticCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ConstructPointsAlongLineCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructPoints32.png"></span></td><td>Name: Create Points Along Line<br/>ID: esri_editing_ConstructPointsAlongLineCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ConstructPolygons"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructPolygons32.png"></span></td><td>Name: Construct Polygons<br/>ID: esri_editing_ConstructPolygons<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_ContinueFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue Feature<br/>ID: esri_editing_ContinueFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_copyLinesToParcelType"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CopyLinesTo32.png"></span></td><td>Name: Copy Lines To<br/>ID: esri_editing_copyLinesToParcelType<br/>Condition: esri_editing_parcel_activeRecordAndCopyToFeaturesSelectedCondition</td></tr>
<tr><td><span title="esri_editing_CopyParallel"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCopyParallel32.png"></span></td><td>Name: Copy Parallel<br/>ID: esri_editing_CopyParallel<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_CopyTemplatesToOtherMap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateCopyTo32.png"></span></td><td>Name: Copy Templates<br/>ID: esri_editing_CopyTemplatesToOtherMap</td></tr>
<tr><td><span title="esri_editing_CreateAllTemplates"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplatesForLayer16.png"></span></td><td>Name: Create all templates<br/>ID: esri_editing_CreateAllTemplates</td></tr>
<tr><td><span title="esri_editing_createNewRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NewRecord32.png"></span></td><td>Name: Create Record<br/>ID: esri_editing_createNewRecord<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_createParcelSeeds"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CreateParcelSeeds32.png"></span></td><td>Name: Create Seeds<br/>ID: esri_editing_createParcelSeeds<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_CreateRasterClassifyObjectTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchTool32.png"></span></td><td>Name: Create<br/>ID: esri_editing_CreateRasterClassifyObjectTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_culDeSac"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCulDeSac32.png"></span></td><td>Name: Cul-de-sac<br/>ID: esri_editing_culDeSac<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td></td><td>Name: Customize<br/>ID: esri_editing_CustomizeGalleryButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Customize<br/>ID: esri_editing_CustomizeParcelGalleryButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Customize<br/>ID: esri_editing_CustomizeParcelQualityGalleryButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_CycleThroughFindText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Cycle through<br/>ID: esri_editing_CycleThroughFindText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_DeactivateControlPointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingControlPointConvertToVertex32.png"></span></td><td>Name: Convert Control Point to Vertex<br/>ID: esri_editing_DeactivateControlPointContextMenuItem<br/>Condition: esri_editing_ContextSketchControlPointCondition</td></tr>
<tr><td><span title="esri_editing_defineLinePortion"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventDefineLine32.png"></span></td><td>Name: Define Line Portion<br/>ID: esri_editing_defineLinePortion<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_DeflectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeflectionConstructor32.png"></span></td><td>Name: Deflection<br/>ID: esri_editing_DeflectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DeleteAllTemplates"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete all templates<br/>ID: esri_editing_DeleteAllTemplates</td></tr>
<tr><td><span title="esri_editing_DeleteControlPointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Delete Control Point<br/>ID: esri_editing_DeleteControlPointContextMenuItem<br/>Condition: esri_editing_sketchHasControlPointsCondition</td></tr>
<tr><td><span title="esri_editing_deleteParcels"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteParcels32.png"></span></td><td>Name: Delete Parcels<br/>ID: esri_editing_deleteParcels<br/>Condition: esri_editing_parcelPolygonsSelectedCondition</td></tr>
<tr><td></td><td>Name: Delete Selected Vertices<br/>ID: esri_editing_DeleteSelectedVertices</td></tr>
<tr><td><span title="esri_editing_DeleteVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Vertex<br/>ID: esri_editing_DeleteVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DeleteVertices_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Vertices<br/>ID: esri_editing_DeleteVertices_Command</td></tr>
<tr><td><span title="esri_editing_DelSelFeaturesBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_DelSelFeaturesBtn<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DelSelFeaturesShortcut"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete (Shortcut)<br/>ID: esri_editing_DelSelFeaturesShortcut<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DeltaXYZContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Delta X,Y,Z<br/>ID: esri_editing_DeltaXYZContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DirectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionConstructor32.png"></span></td><td>Name: Direction<br/>ID: esri_editing_DirectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DirectionDirectionConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionDirectionConstructor32.png"></span></td><td>Name: Direction Direction<br/>ID: esri_editing_DirectionDirectionConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_DirectionDistanceConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionDistanceConstructor32.png"></span></td><td>Name: Direction Distance<br/>ID: esri_editing_DirectionDistanceConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_DirectionDistanceContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceDirectionConstructor32.png"></span></td><td>Name: Direction/Distance<br/>ID: esri_editing_DirectionDistanceContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DirectionSizeContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionSize32.png"></span></td><td>Name: Direction/Size<br/>ID: esri_editing_DirectionSizeContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DiscardEditsBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDiscardEdits32.png"></span></td><td>Name: Discard<br/>ID: esri_editing_DiscardEditsBtn<br/>Condition: esri_editing_CanDiscardCondition</td></tr>
<tr><td><span title="esri_editing_DistanceContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceConstructor32.png"></span></td><td>Name: Distance<br/>ID: esri_editing_DistanceContextMenuItem</td></tr>
<tr><td><span title="esri_editing_DistanceDistanceCommitSolution"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Commit Solution<br/>ID: esri_editing_DistanceDistanceCommitSolution</td></tr>
<tr><td><span title="esri_editing_DistanceDistanceConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceDistanceConstructor32.png"></span></td><td>Name: Distance Distance<br/>ID: esri_editing_DistanceDistanceConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_DistanceDistanceSwitchSolution"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Switch Solution<br/>ID: esri_editing_DistanceDistanceSwitchSolution</td></tr>
<tr><td><span title="esri_editing_DistributeHorizontalCentersCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Distribute Horizontal Centers<br/>ID: esri_editing_DistributeHorizontalCentersCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DistributeHorizontallyCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DistributeHorizontalSpacing32.png"></span></td><td>Name: Distribute Horizontally<br/>ID: esri_editing_DistributeHorizontallyCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DistributeVerticalCentersCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Distribute Vertical Centers<br/>ID: esri_editing_DistributeVerticalCentersCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DistributeVerticallyCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DistributeVerticalSpacing32.png"></span></td><td>Name: Distribute Vertically<br/>ID: esri_editing_DistributeVerticallyCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DivideCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDivide32.png"></span></td><td>Name: Divide<br/>ID: esri_editing_DivideCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_duplicateParcels"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DuplicateParcel32.png"></span></td><td>Name: Duplicate Parcels<br/>ID: esri_editing_duplicateParcels<br/>Condition: esri_editing_activeRecordAndParcelPolygonsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_DuplicateVerticalCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td><td>Name: Duplicate Vertical<br/>ID: esri_editing_DuplicateVerticalCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DuplicateVerticalContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td><td>Name: Duplicate Vertical<br/>ID: esri_editing_DuplicateVerticalContextMenuItem<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesAdd"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td><td>Name: Add<br/>ID: esri_editing_EditVerticesAdd</td></tr>
<tr><td><span title="esri_editing_EditVerticesContinue"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td><td>Name: Continue Feature<br/>ID: esri_editing_EditVerticesContinue<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_editVerticesCurrentFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_editing_editVerticesCurrentFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesDelete"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_EditVerticesDelete</td></tr>
<tr><td><span title="esri_editing_EditVerticesModifyFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_editing_EditVerticesModifyFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesModifyFeatureKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td><td>Name: Edit Vertices<br/>ID: esri_editing_EditVerticesModifyFeatureKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesMove"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move<br/>ID: esri_editing_EditVerticesMove<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesMoveKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move<br/>ID: esri_editing_EditVerticesMoveKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesNormal"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td><td>Name: Select By Lasso<br/>ID: esri_editing_EditVerticesNormal</td></tr>
<tr><td><span title="esri_editing_EditVerticesNormalCircle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexCircle32.png"></span></td><td>Name: Select By Circle<br/>ID: esri_editing_EditVerticesNormalCircle</td></tr>
<tr><td><span title="esri_editing_EditVerticesNormalRectangle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexRectangle32.png"></span></td><td>Name: Select By Rectangle<br/>ID: esri_editing_EditVerticesNormalRectangle</td></tr>
<tr><td><span title="esri_editing_EditVerticesRotate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate<br/>ID: esri_editing_EditVerticesRotate<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesRotateKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate<br/>ID: esri_editing_EditVerticesRotateKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesScale"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td><td>Name: Scale<br/>ID: esri_editing_EditVerticesScale<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesScaleKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td><td>Name: Scale<br/>ID: esri_editing_EditVerticesScaleKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_EditVerticesText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoEditTool32.png"></span></td><td>Name: Annotation<br/>ID: esri_editing_EditVerticesText<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_EllipseHeightContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td><td>Name: Height<br/>ID: esri_editing_EllipseHeightContextMenuItem</td></tr>
<tr><td><span title="esri_editing_EllipseWidthContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingWidth32.png"></span></td><td>Name: Width<br/>ID: esri_editing_EllipseWidthContextMenuItem</td></tr>
<tr><td></td><td>Name: Stop Deleting Vertices<br/>ID: esri_editing_endDeleteMode</td></tr>
<tr><td></td><td>Name: Stop Adding Vertices<br/>ID: esri_editing_endInsertMode</td></tr>
<tr><td><span title="esri_editing_EndPointArcConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMidpointArcSegmentTool32.png"></span></td><td>Name: End Point Arc Segment<br/>ID: esri_editing_EndPointArcConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_errorInspectorClearSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td><td>Name: Clear<br/>ID: esri_editing_errorInspectorClearSelectionButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorCopyCellValue"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_editing_errorInspectorCopyCellValue</td></tr>
<tr><td><span title="esri_editing_errorInspectorCopySelectedErrors"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CopySelectedRows16.png"></span></td><td>Name: Copy<br/>ID: esri_editing_errorInspectorCopySelectedErrors</td></tr>
<tr><td><span title="esri_editing_errorInspectorDeleteAnnotationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_errorInspectorDeleteAnnotationButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorFlashButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_editing_errorInspectorFlashButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorMapExtentFilter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent16.png"></span></td><td>Name: Map Extent<br/>ID: esri_editing_errorInspectorMapExtentFilter</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsErrors"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td><td>Name: Clear Exception<br/>ID: esri_editing_errorInspectorMarkAsErrors<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsExceptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td><td>Name: Mark As Exception<br/>ID: esri_editing_errorInspectorMarkAsExceptions<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsResolved"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Mark As Resolved<br/>ID: esri_editing_errorInspectorMarkAsResolved<br/>Condition: esri_editing_ReviewerHasLicenseCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsReviewed"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Mark As Reviewed<br/>ID: esri_editing_errorInspectorMarkAsReviewed</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsUnacceptable"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericError32.png"></span></td><td>Name: Mark as Unacceptable<br/>ID: esri_editing_errorInspectorMarkAsUnacceptable<br/>Condition: esri_editing_ReviewerHasLicenseCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorMarkAsUnReviewed"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericError32.png"></span></td><td>Name: Mark As Unreviewed<br/>ID: esri_editing_errorInspectorMarkAsUnReviewed</td></tr>
<tr><td><span title="esri_editing_errorInspectorPanToAnnotationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td><td>Name: Pan to Feature<br/>ID: esri_editing_errorInspectorPanToAnnotationButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorPanToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_errorInspectorPanToButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorPanToSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToSelection16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_errorInspectorPanToSelectedButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorPlaceAnnotationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Place Annotation<br/>ID: esri_editing_errorInspectorPlaceAnnotationButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorPopupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool16.png"></span></td><td>Name: Pop-up<br/>ID: esri_editing_errorInspectorPopupButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorSelectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: All<br/>ID: esri_editing_errorInspectorSelectAllButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorSelectErrorFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectTopologyFeatures16.png"></span></td><td>Name: Features<br/>ID: esri_editing_errorInspectorSelectErrorFeatures</td></tr>
<tr><td><span title="esri_editing_errorInspectorSelectRowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect16.png"></span></td><td>Name: Select/Unselect<br/>ID: esri_editing_errorInspectorSelectRowButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorSwitchSelButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td><td>Name: Switch<br/>ID: esri_editing_errorInspectorSwitchSelButton</td></tr>
<tr><td></td><td>Name: Show Editor Tracking<br/>ID: esri_editing_errorInspectorToggleEditorTracking</td></tr>
<tr><td></td><td>Name: Show Shape Length/Area<br/>ID: esri_editing_errorInspectorToggleShapeLengthArea</td></tr>
<tr><td></td><td>Name: Show Status<br/>ID: esri_editing_errorInspectorToggleShowStatus<br/>Condition: esri_editing_ReviewerHasLicenseCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorTopologyRuleFilter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Filter16.png"></span></td><td>Name: Rules<br/>ID: esri_editing_errorInspectorTopologyRuleFilter</td></tr>
<tr><td></td><td>Name: Rule Description<br/>ID: esri_editing_errorInspectorTopologyShowRuleButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorValidateExtent"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent16.png"></span></td><td>Name: Validate Extent<br/>ID: esri_editing_errorInspectorValidateExtent<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_errorInspectorZoomToAnnotationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom to Feature<br/>ID: esri_editing_errorInspectorZoomToAnnotationButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorZoomToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_errorInspectorZoomToButton</td></tr>
<tr><td><span title="esri_editing_errorInspectorZoomToSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_errorInspectorZoomToSelectedButton</td></tr>
<tr><td><span title="esri_editing_ExplodeFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td><td>Name: Explode<br/>ID: esri_editing_ExplodeFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ExportTraverse"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td><td>Name: Export ArcMap Traverse File<br/>ID: esri_editing_ExportTraverse</td></tr>
<tr><td><span title="esri_editing_ExtendTrimFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExtendTrim32.png"></span></td><td>Name: Extend or Trim<br/>ID: esri_editing_ExtendTrimFeatures<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_externalTable_openTablePaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFromSource32.png"></span></td><td>Name: Open Table<br/>ID: esri_editing_externalTable_openTablePaneButton</td></tr>
<tr><td><span title="esri_editing_Fillet"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFilletTool32.png"></span></td><td>Name: Fillet<br/>ID: esri_editing_Fillet<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_FilletRadiusContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRadius32.png"></span></td><td>Name: Set Radius<br/>ID: esri_editing_FilletRadiusContextMenuItem</td></tr>
<tr><td></td><td>Name: Fixed Radius<br/>ID: esri_editing_FilletSetFixedRadiusContextMenuItem</td></tr>
<tr><td><span title="esri_editing_FindTextContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFindText32.png"></span></td><td>Name: Find Text<br/>ID: esri_editing_FindTextContextMenuItem</td></tr>
<tr><td><span title="esri_editing_FinishSketch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Finish<br/>ID: esri_editing_FinishSketch<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_FinishSketchPart"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinishPart32.png"></span></td><td>Name: Finish Part<br/>ID: esri_editing_FinishSketchPart<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_FlashFeatureButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Flash Feature<br/>ID: esri_editing_FlashFeatureButton</td></tr>
<tr><td><span title="esri_editing_FollowFeatureOptionsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Follow Feature Options<br/>ID: esri_editing_FollowFeatureOptionsButton</td></tr>
<tr><td><span title="esri_editing_FollowFeatureOptionsShortcut"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Follow Feature Options<br/>ID: esri_editing_FollowFeatureOptionsShortcut<br/>Condition: esri_editing_TextEditingInactiveCondition</td></tr>
<tr><td></td><td>Name: Force Close<br/>ID: esri_editing_ForceCloseCogoReader</td></tr>
<tr><td></td><td>Name: Force Close<br/>ID: esri_editing_ForceCloseTraverse</td></tr>
<tr><td><span title="esri_editing_GeneralizeCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGeneralize32.png"></span></td><td>Name: Generalize<br/>ID: esri_editing_GeneralizeCommand<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_geometryViewChooseAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowAllRecords16.png"></span></td><td>Name: Show All Vertices<br/>ID: esri_editing_geometryViewChooseAllButton</td></tr>
<tr><td><span title="esri_editing_geometryViewChooseSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowSelectedRecords16.png"></span></td><td>Name: Show Selected Vertices<br/>ID: esri_editing_geometryViewChooseSelectedButton</td></tr>
<tr><td><span title="esri_editing_geometryViewClearSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableClearSelection16.png"></span></td><td>Name: Clear Selection<br/>ID: esri_editing_geometryViewClearSelectedButton</td></tr>
<tr><td><span title="esri_editing_geometryViewClearSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableClearSelection16.png"></span></td><td>Name: Clear<br/>ID: esri_editing_geometryViewClearSelectionButton</td></tr>
<tr><td><span title="esri_editing_geometryViewCopyToClipboardButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td><td>Name: Copy To Clipboard<br/>ID: esri_editing_geometryViewCopyToClipboardButton</td></tr>
<tr><td><span title="esri_editing_geometryViewFirstButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepBackward16.png"></span></td><td>Name: Move To Beginning<br/>ID: esri_editing_geometryViewFirstButton</td></tr>
<tr><td><span title="esri_editing_geometryViewFlashButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_editing_geometryViewFlashButton</td></tr>
<tr><td><span title="esri_editing_geometryViewHelpButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnknownBlack16.png"></span></td><td>Name: View help<br/>ID: esri_editing_geometryViewHelpButton</td></tr>
<tr><td><span title="esri_editing_geometryViewLastButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliderStepForward16.png"></span></td><td>Name: Move To End<br/>ID: esri_editing_geometryViewLastButton</td></tr>
<tr><td><span title="esri_editing_geometryViewSelectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: All<br/>ID: esri_editing_geometryViewSelectAllButton</td></tr>
<tr><td><span title="esri_editing_geometryViewSwitchSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSwitchSelection16.png"></span></td><td>Name: Switch<br/>ID: esri_editing_geometryViewSwitchSelectionButton</td></tr>
<tr><td><span title="esri_editing_geometryViewZoomToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_geometryViewZoomToButton</td></tr>
<tr><td><span title="esri_editing_GridCancel"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Cancel<br/>ID: esri_editing_GridCancel<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridCommit"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td><td>Name: Commit<br/>ID: esri_editing_GridCommit<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetOriginAndRotationCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing_Background_Grid_Set_OriginRotation32.png"></span></td><td>Name: Set Origin and Rotation<br/>ID: esri_editing_GridSetOriginAndRotationCommand<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetOriginCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Set Origin<br/>ID: esri_editing_GridSetOriginCommand<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetRotationCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Set Rotation<br/>ID: esri_editing_GridSetRotationCommand<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GroundToGrid_DigitizeGroundAndGrid"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridGroundTool32.png"></span></td><td>Name: Draw the ground line and the grid line<br/>ID: esri_editing_GroundToGrid_DigitizeGroundAndGrid<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GroundToGrid_EnterGroundDigitizeGrid"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridGridTool32.png"></span></td><td>Name: Enter the ground line and draw the grid line<br/>ID: esri_editing_GroundToGrid_EnterGroundDigitizeGrid<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GroundToGridSplitToggleButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridCorrectionTool32.png"></span></td><td>Name: Ground To Grid<br/>ID: esri_editing_GroundToGridSplitToggleButton</td></tr>
<tr><td></td><td>Name: Group by function<br/>ID: esri_editing_groupByFunction</td></tr>
<tr><td><span title="esri_editing_gvPartDelete_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteSelection32.png"></span></td><td>Name: Delete Part<br/>ID: esri_editing_gvPartDelete_Command</td></tr>
<tr><td><span title="esri_editing_gvPartHeaderDelete_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteSelection32.png"></span></td><td>Name: Delete Part<br/>ID: esri_editing_gvPartHeaderDelete_Command</td></tr>
<tr><td><span title="esri_editing_gvPartHeaderPanTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Pan To Part<br/>ID: esri_editing_gvPartHeaderPanTo_Command</td></tr>
<tr><td><span title="esri_editing_gvPartHeaderSelectAll_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowSelectedRecords32.png"></span></td><td>Name: Select All<br/>ID: esri_editing_gvPartHeaderSelectAll_Command</td></tr>
<tr><td><span title="esri_editing_gvPartHeaderZoomTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Zoom To Part<br/>ID: esri_editing_gvPartHeaderZoomTo_Command</td></tr>
<tr><td><span title="esri_editing_gvPartPanTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Pan To Part<br/>ID: esri_editing_gvPartPanTo_Command</td></tr>
<tr><td><span title="esri_editing_gvPartSelectAll_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableShowSelectedRecords32.png"></span></td><td>Name: Select All<br/>ID: esri_editing_gvPartSelectAll_Command</td></tr>
<tr><td><span title="esri_editing_gvPartZoomTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Zoom To Part<br/>ID: esri_editing_gvPartZoomTo_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexConvertControlPointToVertex"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingControlPointConvertToVertex32.png"></span></td><td>Name: Convert to Vertex<br/>ID: esri_editing_gvVertexConvertControlPointToVertex</td></tr>
<tr><td><span title="esri_editing_gvVertexConvertVertexToControlPoint"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingVertexConvertToControlPoint32.png"></span></td><td>Name: Convert to Control Point<br/>ID: esri_editing_gvVertexConvertVertexToControlPoint</td></tr>
<tr><td><span title="esri_editing_gvVertexDelete_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_gvVertexDelete_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexFlash_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Flash<br/>ID: esri_editing_gvVertexFlash_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexInsertAfter_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertBelow32.png"></span></td><td>Name: Insert After<br/>ID: esri_editing_gvVertexInsertAfter_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexInsertBefore_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertAbove32.png"></span></td><td>Name: Insert Before<br/>ID: esri_editing_gvVertexInsertBefore_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexPanTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_gvVertexPanTo_Command</td></tr>
<tr><td><span title="esri_editing_gvVertexZoomTo_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_gvVertexZoomTo_Command</td></tr>
<tr><td><span title="esri_editing_HeightContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td><td>Name: Length<br/>ID: esri_editing_HeightContextMenuItem</td></tr>
<tr><td><span title="esri_editing_HeightFacePullContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td><td>Name: Height<br/>ID: esri_editing_HeightFacePullContextMenuItem</td></tr>
<tr><td><span title="esri_editing_HideSnappingCache"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Hide Snapping Cache<br/>ID: esri_editing_HideSnappingCache</td></tr>
<tr><td><span title="esri_editing_HideSnappingCacheOrVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Hide Snapping Cache<br/>ID: esri_editing_HideSnappingCacheOrVertices</td></tr>
<tr><td><span title="esri_editing_HideVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Hide Vertices<br/>ID: esri_editing_HideVertices</td></tr>
<tr><td><span title="esri_editing_HighlightGapsAndOverlaps"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HighlightGapsAndOverlaps32.png"></span></td><td>Name: Highlight<br/>ID: esri_editing_HighlightGapsAndOverlaps<br/>Condition: esri_editing_HighlightingGapsAndOverlapsSettingsCondition</td></tr>
<tr><td><span title="esri_editing_HorizontalContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRectangleHorizontalTool32.png"></span></td><td>Name: Horizontal / Grid Aligned<br/>ID: esri_editing_HorizontalContextMenuItem</td></tr>
<tr><td><span title="esri_editing_ImportTraverse"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import ArcMap Traverse File<br/>ID: esri_editing_ImportTraverse</td></tr>
<tr><td><span title="esri_editing_InsertControlPointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddBlack32.png"></span></td><td>Name: Add Control Point<br/>ID: esri_editing_InsertControlPointContextMenuItem<br/>Condition: esri_editing_sketchHasControlPointsCondition</td></tr>
<tr><td></td><td>Name: Distance<br/>ID: esri_editing_InsertVertexAtFeatureDistance</td></tr>
<tr><td></td><td>Name: End<br/>ID: esri_editing_InsertVertexAtFeatureEnd</td></tr>
<tr><td></td><td>Name: Measure<br/>ID: esri_editing_InsertVertexAtFeatureMeasure</td></tr>
<tr><td></td><td>Name: M Max<br/>ID: esri_editing_InsertVertexAtFeatureMMax</td></tr>
<tr><td></td><td>Name: M Min<br/>ID: esri_editing_InsertVertexAtFeatureMMin</td></tr>
<tr><td></td><td>Name: Part End<br/>ID: esri_editing_InsertVertexAtFeaturePartEnd</td></tr>
<tr><td></td><td>Name: Part Start<br/>ID: esri_editing_InsertVertexAtFeaturePartStart</td></tr>
<tr><td></td><td>Name: Start<br/>ID: esri_editing_InsertVertexAtFeatureStart</td></tr>
<tr><td><span title="esri_editing_InsertVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Add Vertex<br/>ID: esri_editing_InsertVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_IntersectionConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingIntersectionConstructor32.png"></span></td><td>Name: Intersection<br/>ID: esri_editing_IntersectionConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Large Icons<br/>ID: esri_editing_largeView</td></tr>
<tr><td></td><td>Name: Select<br/>ID: esri_editing_LastSelectTool</td></tr>
<tr><td><span title="esri_editing_LeastSquaresAdjustmentApplyButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ApplyLeastSquaresAdjustment32.png"></span></td><td>Name: Apply<br/>ID: esri_editing_LeastSquaresAdjustmentApplyButton<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_LeastSquaresAdjustmentConsistencyCheckButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ConsistencyCheck32.png"></span></td><td>Name: Consistency Check<br/>ID: esri_editing_LeastSquaresAdjustmentConsistencyCheckButton<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_LeastSquaresAdjustmentWeightedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WeightedLeastSquaresAdjustment32.png"></span></td><td>Name: Weighted<br/>ID: esri_editing_LeastSquaresAdjustmentWeightedButton<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_LineConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineTool32.png"></span></td><td>Name: Line<br/>ID: esri_editing_LineConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_LineIntersection"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineIntersectionTool32.png"></span></td><td>Name: Line Intersection<br/>ID: esri_editing_LineIntersection<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_LineIntersectionCommitSolution"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Commit Solution<br/>ID: esri_editing_LineIntersectionCommitSolution</td></tr>
<tr><td><span title="esri_editing_LineIntersectionCycleSolution"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Switch Solution<br/>ID: esri_editing_LineIntersectionCycleSolution</td></tr>
<tr><td><span title="esri_editing_LinkChartCircleSelect"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectMoveCircleTool32.png"></span></td><td>Name: Circle<br/>ID: esri_editing_LinkChartCircleSelect<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_LinkChartLassoSelect"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectMoveLassoTool32.png"></span></td><td>Name: Lasso<br/>ID: esri_editing_LinkChartLassoSelect<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_LinkChartRectangleSelect"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectMoveTool32.png"></span></td><td>Name: Rectangle<br/>ID: esri_editing_LinkChartRectangleSelect<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Select<br/>ID: esri_editing_LinkChartSelect<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Select and Move<br/>ID: esri_editing_LinkChartSelectAndMove<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_LinkChartSelectTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectMoveTool32.png"></span></td><td>Name: Select<br/>ID: esri_editing_LinkChartSelectTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: List<br/>ID: esri_editing_listView</td></tr>
<tr><td><span title="esri_editing_MakeOnlyEditableLayerCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OnlyEditableLayer32.png"></span></td><td>Name: Make this the only editable layer<br/>ID: esri_editing_MakeOnlyEditableLayerCommand<br/>Condition: esri_mapping_singleEditingEligibleLayerSelectedCondition</td></tr>
<tr><td><span title="esri_editing_makeRoute"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventMakeRoute32.png"></span></td><td>Name: Make Route<br/>ID: esri_editing_makeRoute<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_manage_records_ActivateRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ActiveRecord32.png"></span></td><td>Name: Set Active Record<br/>ID: esri_editing_manage_records_ActivateRecord</td></tr>
<tr><td><span title="esri_editing_manage_records_AssignFeaturesToRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AssignSelectionToRecord32.png"></span></td><td>Name: Assign Selection To Record<br/>ID: esri_editing_manage_records_AssignFeaturesToRecord<br/>Condition: esri_editing_parcelFabricFeaturesSelectedCondition</td></tr>
<tr><td><span title="esri_editing_manage_records_DeleteRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Records<br/>ID: esri_editing_manage_records_DeleteRecords<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_manage_records_OpenRecordAttachmentsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td><td>Name: Manage Attachments<br/>ID: esri_editing_manage_records_OpenRecordAttachmentsButton<br/>Condition: esri_editing_hasParcelRecordAttachmentsCondition</td></tr>
<tr><td><span title="esri_editing_manage_records_PanToRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Pan To Records<br/>ID: esri_editing_manage_records_PanToRecords</td></tr>
<tr><td><span title="esri_editing_manage_records_RecordAttributes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td><td>Name: Attribute Table Showing Selection<br/>ID: esri_editing_manage_records_RecordAttributes</td></tr>
<tr><td><span title="esri_editing_manage_records_RecordProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Properties<br/>ID: esri_editing_manage_records_RecordProperties<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_manage_records_SelectFeaturesInRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectByRecord32.png"></span></td><td>Name: Select Features In Records<br/>ID: esri_editing_manage_records_SelectFeaturesInRecords</td></tr>
<tr><td><span title="esri_editing_manage_records_SelectRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Select Records<br/>ID: esri_editing_manage_records_SelectRecords</td></tr>
<tr><td><span title="esri_editing_manage_records_ZoomToRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToRecord32.png"></span></td><td>Name: Zoom To Records<br/>ID: esri_editing_manage_records_ZoomToRecords</td></tr>
<tr><td><span title="esri_editing_MergeCollinearParcelBoundariesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologymergetolargest32.png"></span></td><td>Name: Merge Collinear Boundaries<br/>ID: esri_editing_MergeCollinearParcelBoundariesButton<br/>Condition: esri_editing_parcelLinesOrConnectionsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_MergeFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td><td>Name: Merge<br/>ID: esri_editing_MergeFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_MergeParcelPoints"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MergeParcelPoints32.png"></span></td><td>Name: Merge Points<br/>ID: esri_editing_MergeParcelPoints<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_MFT_Duplicate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td><td>Name: Duplicate<br/>ID: esri_editing_MFT_Duplicate</td></tr>
<tr><td><span title="esri_editing_MFT_Properties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_editing_MFT_Properties</td></tr>
<tr><td><span title="esri_editing_MidpointConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMidpointConstructor32.png"></span></td><td>Name: Midpoint<br/>ID: esri_editing_MidpointConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_MidSketchVertexEditing"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertex32.png"></span></td><td>Name: Vertex Editing<br/>ID: esri_editing_MidSketchVertexEditing<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_MirrorDistanceContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceConstructor32.png"></span></td><td>Name: Distance<br/>ID: esri_editing_MirrorDistanceContextMenuItem</td></tr>
<tr><td><span title="esri_editing_MirrorFeaturesCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMirrorTool32.png"></span></td><td>Name: Mirror<br/>ID: esri_editing_MirrorFeaturesCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_MoveContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td><td>Name: Move<br/>ID: esri_editing_MoveContextMenuItem</td></tr>
<tr><td><span title="esri_editing_moveCurrentFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move<br/>ID: esri_editing_moveCurrentFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_MoveToContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td><td>Name: Move To<br/>ID: esri_editing_MoveToContextMenuItem</td></tr>
<tr><td><span title="esri_editing_MoveToFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTo32.png"></span></td><td>Name: Move To<br/>ID: esri_editing_MoveToFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_MpModelSelectorProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td><td>Name: Properties<br/>ID: esri_editing_MpModelSelectorProperties</td></tr>
<tr><td><span title="esri_editing_NudgeDownCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeDown32.png"></span></td><td>Name: Nudge Down<br/>ID: esri_editing_NudgeDownCommand</td></tr>
<tr><td><span title="esri_editing_NudgeLeftCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeLeft32.png"></span></td><td>Name: Nudge Left<br/>ID: esri_editing_NudgeLeftCommand</td></tr>
<tr><td><span title="esri_editing_NudgeRightCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeRight32.png"></span></td><td>Name: Nudge Right<br/>ID: esri_editing_NudgeRightCommand</td></tr>
<tr><td><span title="esri_editing_NudgeUpCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeUp32.png"></span></td><td>Name: Nudge Up<br/>ID: esri_editing_NudgeUpCommand</td></tr>
<tr><td><span title="esri_editing_OffsetCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOffsetPath32.png"></span></td><td>Name: Offset<br/>ID: esri_editing_OffsetCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_openCogoReaderPaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/COGOReader32.png"></span></td><td>Name: COGO Reader<br/>ID: esri_editing_openCogoReaderPaneButton<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td></td><td>Name: Set Editing Options<br/>ID: esri_editing_openEditingOptionsButton</td></tr>
<tr><td></td><td>Name: Set Versioning Options<br/>ID: esri_editing_openEditingOptionsVersioningButton</td></tr>
<tr><td></td><td>Name: Set Editor Settings<br/>ID: esri_editing_openEditingSettingsButton</td></tr>
<tr><td><span title="esri_editing_openFieldMappingSettingsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAttributeTransferMapping32.png"></span></td><td>Name: Field Mapping<br/>ID: esri_editing_openFieldMappingSettingsButton</td></tr>
<tr><td><span title="esri_editing_PanToFeatureButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td><td>Name: Pan to Feature<br/>ID: esri_editing_PanToFeatureButton</td></tr>
<tr><td><span title="esri_editing_ParallelContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainParallel32.png"></span></td><td>Name: Parallel<br/>ID: esri_editing_ParallelContextMenuItem</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_ActivateRecordFromSelectedParcel"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ActivateRecordFromSelectedParcel32.png"></span></td><td>Name: Activate Record of Selected Feature<br/>ID: esri_editing_parcel_HUD_ActivateRecordFromSelectedParcel<br/>Condition: esri_editing_parcelFabricFeaturesExtendedSelectedCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_ActiveRecordProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Record Properties<br/>ID: esri_editing_parcel_HUD_ActiveRecordProperties<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_AssignFeaturesToActiveRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AssignSelectionToRecord32.png"></span></td><td>Name: Assign Selection To Record<br/>ID: esri_editing_parcel_HUD_AssignFeaturesToActiveRecord<br/>Condition: esri_editing_activeRecordAndParcelFabricFeaturesSelectedCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_ManageRecords"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ManageRecords32.png"></span></td><td>Name: Manage Records<br/>ID: esri_editing_parcel_HUD_ManageRecords<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_OpenRecordAttachmentsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td><td>Name: Manage Attachments<br/>ID: esri_editing_parcel_HUD_OpenRecordAttachmentsButton<br/>Condition: esri_editing_activeRecordAndHasAttachmentsCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_Options"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Options<br/>ID: esri_editing_parcel_HUD_Options<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_PanToActiveRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Pan To Record<br/>ID: esri_editing_parcel_HUD_PanToActiveRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_SelectActiveRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Select Record<br/>ID: esri_editing_parcel_HUD_SelectActiveRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Connection Lines<br/>ID: esri_editing_parcel_HUD_SelectConnectionLineFeaturesInRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: All<br/>ID: esri_editing_parcel_HUD_SelectFeaturesInRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Lines<br/>ID: esri_editing_parcel_HUD_SelectLineFeaturesInRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Points<br/>ID: esri_editing_parcel_HUD_SelectPointFeaturesInRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Polygons<br/>ID: esri_editing_parcel_HUD_SelectPolygonFeaturesInRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_ZoomToActiveRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToRecord32.png"></span></td><td>Name: Zoom To Record<br/>ID: esri_editing_parcel_HUD_ZoomToActiveRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_ParcelAlignFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignToShape32.png"></span></td><td>Name: Align Features<br/>ID: esri_editing_ParcelAlignFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_parcelBuildActiveRecordButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BuildParcelsActive32.png"></span></td><td>Name: Build Active<br/>ID: esri_editing_parcelBuildActiveRecordButton<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcelBuildButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelFabricBuild32.png"></span></td><td>Name: Build Extent<br/>ID: esri_editing_parcelBuildButton<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_parcelLineageOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Options<br/>ID: esri_editing_parcelLineageOptions</td></tr>
<tr><td><span title="esri_editing_parcelShowOnlyActive"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ShowOnlyActive32.png"></span></td><td>Name: Show Only Active<br/>ID: esri_editing_parcelShowOnlyActive<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcelShowOnlyActiveOff"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ShowOnlyActive32.png"></span></td><td>Name: Show Only Active Off<br/>ID: esri_editing_parcelShowOnlyActiveOff<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_parcelShowOnlyActiveOn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ShowOnlyActive32.png"></span></td><td>Name: Show Only Active On<br/>ID: esri_editing_parcelShowOnlyActiveOn<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_part_DeleteCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Part<br/>ID: esri_editing_part_DeleteCommand</td></tr>
<tr><td><span title="esri_editing_part_SelectAllCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td><td>Name: Select All<br/>ID: esri_editing_part_SelectAllCommand</td></tr>
<tr><td><span title="esri_editing_PerpendicularContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainPerpendicular32.png"></span></td><td>Name: Perpendicular<br/>ID: esri_editing_PerpendicularContextMenuItem</td></tr>
<tr><td><span title="esri_editing_PlanarizeLineFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPlanarize32.png"></span></td><td>Name: Planarize<br/>ID: esri_editing_PlanarizeLineFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_PointConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Point<br/>ID: esri_editing_PointConstructor<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_PresetPreviewDefaultZoom"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent32.png"></span></td><td>Name: Zoom to Extent<br/>ID: esri_editing_PresetPreviewDefaultZoom</td></tr>
<tr><td><span title="esri_editing_PresetPreviewResetOrigin"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericReset32.png"></span></td><td>Name: Reset Anchor Position<br/>ID: esri_editing_PresetPreviewResetOrigin</td></tr>
<tr><td><span title="esri_editing_PushPullCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/multipatch-editor-32.png"></span></td><td>Name: Create 3D Geometry<br/>ID: esri_editing_PushPullCommand<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_PushPullTextureCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MultipatchTexturedEditing32.png"></span></td><td>Name: Multipatch Texture<br/>ID: esri_editing_PushPullTextureCommand<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_RadiusContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRadius32.png"></span></td><td>Name: Radius<br/>ID: esri_editing_RadiusContextMenuItem</td></tr>
<tr><td><span title="esri_editing_reconstructParcelBoundaries"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CreateBacklot32.png"></span></td><td>Name: Reconstruct Boundaries<br/>ID: esri_editing_reconstructParcelBoundaries<br/>Condition: esri_editing_parcelPolygonsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_reconstructParcelsFromSeeds"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReconstructFromSeeds32.png"></span></td><td>Name: Reconstruct From Seeds<br/>ID: esri_editing_reconstructParcelsFromSeeds<br/>Condition: esri_editing_HasParcelFabricAndLicenseCondition</td></tr>
<tr><td><span title="esri_editing_recordTransparency"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsTransparency32.png"></span></td><td>Name: Transparency<br/>ID: esri_editing_recordTransparency<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: All Addresses<br/>ID: esri_editing_rematchAllAddresses<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_rematchDefaultSortOrder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td><td>Name: Default Sort Order<br/>ID: esri_editing_rematchDefaultSortOrder<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Prefer nearby results when zoomed in<br/>ID: esri_editing_rematchLocalSearch</td></tr>
<tr><td><span title="esri_editing_rematchMapAllSuggestions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To All<br/>ID: esri_editing_rematchMapAllSuggestions<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_rematchMatchDetails"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CatalogPopUpDetailed32.png"></span></td><td>Name: Show Details<br/>ID: esri_editing_rematchMatchDetails</td></tr>
<tr><td></td><td>Name: Custom Query<br/>ID: esri_editing_rematchQueryCustom<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Matched Addresses with Candidates Tied<br/>ID: esri_editing_rematchQueryMatchedTied<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Matched Addresses with Score 80 - 100<br/>ID: esri_editing_rematchQueryScoreAbove80<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Matched Addresses with Score below 80<br/>ID: esri_editing_rematchQueryScoreBelow80<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Unmatched Addresses<br/>ID: esri_editing_rematchQueryUnmatched<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Remove from Favorites<br/>ID: esri_editing_removeFavoriteCommand</td></tr>
<tr><td><span title="esri_editing_ReplaceCirclePolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Replace Circle<br/>ID: esri_editing_ReplaceCirclePolygon<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceEllipsePolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Replace Ellipse<br/>ID: esri_editing_ReplaceEllipsePolygon<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceFreehandLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Replace Freehand<br/>ID: esri_editing_ReplaceFreehandLine<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceFreehandPolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Replace Freehand<br/>ID: esri_editing_ReplaceFreehandPolygon<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceGeometry"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td><td>Name: Replace Geometry<br/>ID: esri_editing_ReplaceGeometry<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_replaceGeometryCurrentFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td><td>Name: Replace Geometry<br/>ID: esri_editing_replaceGeometryCurrentFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td><td>Name: Replace Line<br/>ID: esri_editing_ReplaceLine<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceMultiPatchContextCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceMultiPatch32.png"></span></td><td>Name: Replace Multipatch<br/>ID: esri_editing_ReplaceMultiPatchContextCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplacePoint"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Replace Point<br/>ID: esri_editing_ReplacePoint<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplacePointAtLineEndPoints"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointAtEndofLine32.png"></span></td><td>Name: Replace Point At End of Line<br/>ID: esri_editing_ReplacePointAtLineEndPoints<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplacePolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td><td>Name: Replace Polygon<br/>ID: esri_editing_ReplacePolygon<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceRectanglePolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Replace Rectangle<br/>ID: esri_editing_ReplaceRectanglePolygon<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceSketchContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceSketch32.png"></span></td><td>Name: Replace Sketch<br/>ID: esri_editing_ReplaceSketchContextMenuItem</td></tr>
<tr><td><span title="esri_editing_ReshapeCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td><td>Name: Reshape<br/>ID: esri_editing_ReshapeCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReshapeCommandKG"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td><td>Name: Reshape<br/>ID: esri_editing_ReshapeCommandKG<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_reshapeCurrentFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td><td>Name: Reshape<br/>ID: esri_editing_reshapeCurrentFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td></td><td>Name: Restart showing the constant elevation plane<br/>ID: esri_editing_RestartShowingConstantZPlane</td></tr>
<tr><td><span title="esri_editing_ReverseDirectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_editing_ReverseDirectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_ReverseDirectionToolCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_editing_ReverseDirectionToolCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_RightAngleCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td><td>Name: Right Angle<br/>ID: esri_editing_RightAngleCommand<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_RightAngleLineConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td><td>Name: Line at right angle<br/>ID: esri_editing_RightAngleLineConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_RouteApplyFactorContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchFactorM32.png"></span></td><td>Name: Apply Factor<br/>ID: esri_editing_RouteApplyFactorContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteCalculateNaNContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchCalcNaN32.png"></span></td><td>Name: Calculate NaN<br/>ID: esri_editing_RouteCalculateNaNContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteDropMeasuresContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericReset32.png"></span></td><td>Name: Drop Measures<br/>ID: esri_editing_RouteDropMeasuresContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteInsertAtMContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Insert Vertex At M<br/>ID: esri_editing_RouteInsertAtMContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteOffsetContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchOffsetM32.png"></span></td><td>Name: Offset<br/>ID: esri_editing_RouteOffsetContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteSetAsDistanceContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchSetAsDistanceM32.png"></span></td><td>Name: Set As Distance<br/>ID: esri_editing_RouteSetAsDistanceContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteSetDirectionAsMContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchSetDirectionM32.png"></span></td><td>Name: Set Direction As M<br/>ID: esri_editing_RouteSetDirectionAsMContextMenuItem</td></tr>
<tr><td><span title="esri_editing_RouteSetFromToContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchOffsetSetFromTo32.png"></span></td><td>Name: Set From/To<br/>ID: esri_editing_RouteSetFromToContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SaveEditsBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td><td>Name: Save<br/>ID: esri_editing_SaveEditsBtn<br/>Condition: esri_editing_CanSaveCondition</td></tr>
<tr><td><span title="esri_editing_ScaleFactorCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td><td>Name: Scale<br/>ID: esri_editing_ScaleFactorCommand</td></tr>
<tr><td><span title="esri_editing_SegmentDeflectionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSegmentDeflectionConstructor32.png"></span></td><td>Name: Segment Deflection<br/>ID: esri_editing_SegmentDeflectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SelectAllText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Select all<br/>ID: esri_editing_SelectAllText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_selectParcelFeaturesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectParcelFeatures32.png"></span></td><td>Name: Parcel Features<br/>ID: esri_editing_selectParcelFeaturesButton</td></tr>
<tr><td><span title="esri_editing_SeqNum"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSequentialAttributesTool32.png"></span></td><td>Name: Sequential Numbering<br/>ID: esri_editing_SeqNum<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SetOriginVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SetOriginVertex32.png"></span></td><td>Name: Set Origin Vertex<br/>ID: esri_editing_SetOriginVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SetParcelsAsCurrent"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SetParcelsAsCurrent32.png"></span></td><td>Name: Set Current<br/>ID: esri_editing_SetParcelsAsCurrent<br/>Condition: esri_editing_parcelPolygonOrLinesOrPointsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_SetParcelsAsHistoric"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SetParcelsAsHistoric32.png"></span></td><td>Name: Set Historic<br/>ID: esri_editing_SetParcelsAsHistoric<br/>Condition: esri_editing_activeRecordAndParcelPolygonsOrLinesOrPointsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_SetReferencePointCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing_Background_Grid_Set_OriginRotation32.png"></span></td><td>Name: Set Reference<br/>ID: esri_editing_SetReferencePointCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ShowAttributes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td><td>Name: Attributes<br/>ID: esri_editing_ShowAttributes<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_ShowCreateFeaturesBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td><td>Name: Create<br/>ID: esri_editing_ShowCreateFeaturesBtn<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ShowCreateFeaturesFilteredByTOCBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td><td>Name: Create<br/>ID: esri_editing_ShowCreateFeaturesFilteredByTOCBtn<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ShowEditFeaturesBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td><td>Name: Modify<br/>ID: esri_editing_ShowEditFeaturesBtn<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td></td><td>Name: All Tools<br/>ID: esri_editing_ShowEditFeaturesFromGallery<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ShowErrorInspectorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ShowErrorInspectorBtn</td></tr>
<tr><td><span title="esri_editing_ShowGAITErrorsErrorInspectorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ShowGAITErrorsErrorInspectorBtn</td></tr>
<tr><td><span title="esri_editing_ShowGdbErrorsErrorInspectorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ShowGdbErrorsErrorInspectorBtn</td></tr>
<tr><td><span title="esri_editing_ShowManageTemplatesBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOrganizeTemplates32.png"></span></td><td>Name: Manage Templates<br/>ID: esri_editing_ShowManageTemplatesBtn<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_ShowParcelLineage"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LinkChart32.png"></span></td><td>Name: Parcel Lineage<br/>ID: esri_editing_ShowParcelLineage<br/>Condition: esri_editing_HasParcelFabricAndLicenseCondition</td></tr>
<tr><td><span title="esri_editing_ShowParcelRecordSearch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ManageRecords32.png"></span></td><td>Name: Manage<br/>ID: esri_editing_ShowParcelRecordSearch<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_ShowSettingsBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Settings<br/>ID: esri_editing_ShowSettingsBtn</td></tr>
<tr><td><span title="esri_editing_ShowSnappingCache"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Snapping Cache<br/>ID: esri_editing_ShowSnappingCache<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_ShowSnappingCacheOrVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Snapping Cache<br/>ID: esri_editing_ShowSnappingCacheOrVertices<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_ShowStatusBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo32.png"></span></td><td>Name: Status<br/>ID: esri_editing_ShowStatusBtn</td></tr>
<tr><td><span title="esri_editing_ShowTopologyErrorInspectorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ShowTopologyErrorInspectorBtn</td></tr>
<tr><td><span title="esri_editing_ShowUNErrorsErrorInspectorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ShowUNErrorsErrorInspectorBtn<br/>Condition: esri_allowedToEditUtilityNetworkCondition</td></tr>
<tr><td><span title="esri_editing_ShowVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Vertices<br/>ID: esri_editing_ShowVertices<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_shrinkParcelsToSeeds"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ShrinkToSeed32.png"></span></td><td>Name: Shrink To Seeds<br/>ID: esri_editing_shrinkParcelsToSeeds<br/>Condition: esri_editing_parcelPolygonsSelectedCondition</td></tr>
<tr><td><span title="esri_editing_SimplifyBySLACAButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SimplifyByStraightLinesAndCirclarArcs32.png"></span></td><td>Name: Simplify By Straight Lines And Circular Arcs<br/>ID: esri_editing_SimplifyBySLACAButton<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_singleWorkspaceEditingStartBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectedGeodatabase32.png"></span></td><td>Name: Enable editing<br/>ID: esri_editing_singleWorkspaceEditingStartBtn<br/>Condition: esri_editing_CanEnableEditingCondition</td></tr>
<tr><td><span title="esri_editing_singleWorkspaceEditingStopBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectedGeodatabase32.png"></span></td><td>Name: Disable editing<br/>ID: esri_editing_singleWorkspaceEditingStopBtn<br/>Condition: esri_editing_CanEnableEditingCondition</td></tr>
<tr><td><span title="esri_editing_SketchCGATemplatesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofFlat32.png"></span></td><td>Name: Geometry Templates<br/>ID: esri_editing_SketchCGATemplatesButton<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchCircleLine"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle Tool<br/>ID: esri_editing_SketchCircleLine<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchCircleMultipatch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMultipatchCreateCircle32.png"></span></td><td>Name: Circle Tool<br/>ID: esri_editing_SketchCircleMultipatch<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchCirclePolygon"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle Tool<br/>ID: esri_editing_SketchCirclePolygon<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchLineThreePointCircle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCircle3PointTool32.png"></span></td><td>Name: Three Point Circle Tool<br/>ID: esri_editing_SketchLineThreePointCircle<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchOffsetMultipatch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMultipatchCreateOffset32.png"></span></td><td>Name: Face<br/>ID: esri_editing_SketchOffsetMultipatch<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchPolygonThreePointCircle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCircle3PointTool32.png"></span></td><td>Name: Three Point Circle Polygon Tool<br/>ID: esri_editing_SketchPolygonThreePointCircle<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRectangleMultipatch"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMultipatchCreateRectangle32.png"></span></td><td>Name: Rectangle Tool<br/>ID: esri_editing_SketchRectangleMultipatch<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofDome"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofDome32.png"></span></td><td>Name: Roof<br/>ID: esri_editing_SketchRoofDome<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofExtrude"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofExtrude32.png"></span></td><td>Name: Roof Tool<br/>ID: esri_editing_SketchRoofExtrude<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofFlat"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofFlat32.png"></span></td><td>Name: Roof<br/>ID: esri_editing_SketchRoofFlat<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofGable"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofGable32.png"></span></td><td>Name: Roof<br/>ID: esri_editing_SketchRoofGable<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofHip"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofHip32.png"></span></td><td>Name: Roof<br/>ID: esri_editing_SketchRoofHip<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRoofMansard"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RoofMansard32.png"></span></td><td>Name: Roof<br/>ID: esri_editing_SketchRoofMansard<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_SliceMultipatchCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliceMultipatchTool32.png"></span></td><td>Name: Slice Multipatch<br/>ID: esri_editing_SliceMultipatchCommand<br/>Condition: esri_editing_isSliceVisibleCondition</td></tr>
<tr><td><span title="esri_editing_SmallCapsText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Small Caps<br/>ID: esri_editing_SmallCapsText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Small Icons<br/>ID: esri_editing_smallView</td></tr>
<tr><td><span title="esri_editing_SnapChipViewApply"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMarkBlack16.png"></span></td><td>Name: Apply and close the Chip<br/>ID: esri_editing_SnapChipViewApply</td></tr>
<tr><td><span title="esri_editing_SnapChipViewDiscard"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Cancel and close the Chip popup window<br/>ID: esri_editing_SnapChipViewDiscard</td></tr>
<tr><td><span title="esri_editing_SnapChipViewHelp"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnknownBlack16.png"></span></td><td>Name: View the Chip Help<br/>ID: esri_editing_SnapChipViewHelp</td></tr>
<tr><td><span title="esri_editing_SnapToEdgeContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEdge32.png"></span></td><td>Name: Edge<br/>ID: esri_editing_SnapToEdgeContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SnapToEndpointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEnd32.png"></span></td><td>Name: Endpoint<br/>ID: esri_editing_SnapToEndpointContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SnapToMidpointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingMidpoint32.png"></span></td><td>Name: Midpoint<br/>ID: esri_editing_SnapToMidpointContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SnapToVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingVertex32.png"></span></td><td>Name: Vertex<br/>ID: esri_editing_SnapToVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SpiralCurveContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSpiralCurveConstraint32.png"></span></td><td>Name: Spiral Curve<br/>ID: esri_editing_SpiralCurveContextMenuItem</td></tr>
<tr><td></td><td>Name: StPreType and StType are both empty<br/>ID: esri_editing_splitAddressStTypeNull</td></tr>
<tr><td></td><td>Name: Move to Input<br/>ID: esri_editing_SplitByFeature_MoveToInputSelectionContextMenuItem</td></tr>
<tr><td></td><td>Name: Move to Target<br/>ID: esri_editing_SplitByFeature_MoveToTargetSelectionContextMenuItem</td></tr>
<tr><td><span title="esri_editing_SplitCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td><td>Name: Split<br/>ID: esri_editing_SplitCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_splitCurrentFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td><td>Name: Split<br/>ID: esri_editing_splitCurrentFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_splitIntoCOGOLines"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitIntoCOGOLines32.png"></span></td><td>Name: Split Into COGO Lines<br/>ID: esri_editing_splitIntoCOGOLines<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SplitOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Split Options<br/>ID: esri_editing_SplitOptions</td></tr>
<tr><td><span title="esri_editing_SquareAndFinishCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchSquareAndFinish32.png"></span></td><td>Name: Square and Finish<br/>ID: esri_editing_SquareAndFinishCommand</td></tr>
<tr><td><span title="esri_editing_SquareContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRectangleSquareTool32.png"></span></td><td>Name: Square<br/>ID: esri_editing_SquareContextMenuItem</td></tr>
<tr><td><span title="esri_editing_standaloneTable_openSelectedTablePaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td><td>Name: Attribute Table Showing Selection<br/>ID: esri_editing_standaloneTable_openSelectedTablePaneButton</td></tr>
<tr><td><span title="esri_editing_StartEditingBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStartEditing32.png"></span></td><td>Name: Enable editing<br/>ID: esri_editing_StartEditingBtn<br/>Condition: esri_editing_CanEnableEditingCondition</td></tr>
<tr><td></td><td>Name: Start Grabbing Height From View<br/>ID: esri_editing_StartGrabbingCurrentZ</td></tr>
<tr><td></td><td>Name: Start Quick Selection mode<br/>ID: esri_editing_StartQuickSelection</td></tr>
<tr><td><span title="esri_editing_StopEditingBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStopEditing32.png"></span></td><td>Name: Disable editing<br/>ID: esri_editing_StopEditingBtn<br/>Condition: esri_editing_CanEnableEditingCondition</td></tr>
<tr><td></td><td>Name: Stop Grabbing Height From View<br/>ID: esri_editing_StopGrabbingCurrentZ</td></tr>
<tr><td></td><td>Name: Stop Quick Selection mode<br/>ID: esri_editing_StopQuickSelection</td></tr>
<tr><td></td><td>Name: Stop showing the constant elevation plane<br/>ID: esri_editing_StopShowingConstantZPlane</td></tr>
<tr><td><span title="esri_editing_StoreProjectTemplatesToSystem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateStoreTo32.png"></span></td><td>Name: Store Templates<br/>ID: esri_editing_StoreProjectTemplatesToSystem</td></tr>
<tr><td><span title="esri_editing_StreamConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStreaming32.png"></span></td><td>Name: Streaming<br/>ID: esri_editing_StreamConstructor<br/>Condition: esri_editing_streamConstructor_condition</td></tr>
<tr><td><span title="esri_editing_StreamingOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Streaming Options<br/>ID: esri_editing_StreamingOptions</td></tr>
<tr><td><span title="esri_editing_StretchTopology"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStretchTopology32.png"></span></td><td>Name: Stretch Topology<br/>ID: esri_editing_StretchTopology<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_StretchVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStretchProportional32.png"></span></td><td>Name: Stretch Vertices<br/>ID: esri_editing_StretchVertices<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SubscriptText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Subscript<br/>ID: esri_editing_SubscriptText<br/>Condition: esri_editingMapCondition</td></tr>
<tr><td><span title="esri_editing_SuperscriptText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Superscript<br/>ID: esri_editing_SuperscriptText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SurfaceElevationModeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSurfaceZ32.png"></span></td><td>Name: Surface<br/>ID: esri_editing_SurfaceElevationModeButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_SwitchParcelSelection"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelSwitchSeletedParcelsToAlign32.png"></span></td><td>Name: Switch<br/>ID: esri_editing_SwitchParcelSelection<br/>Condition: esri_editing_parcelPolygonOrLinesSelectedCondition</td></tr>
<tr><td></td><td>Name: Auto-update other fields<br/>ID: esri_editing_table_contingentValuesAutoPopulateButton</td></tr>
<tr><td><span title="esri_editing_table_extentFilterButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent32.png"></span></td><td>Name: Extent<br/>ID: esri_editing_table_extentFilterButton</td></tr>
<tr><td></td><td>Name: Show Field Aliases<br/>ID: esri_editing_table_fieldsShowAliasBurgerButton</td></tr>
<tr><td><span title="esri_editing_table_fieldsShowAliasButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td><td>Name: Aliases<br/>ID: esri_editing_table_fieldsShowAliasButton</td></tr>
<tr><td><span title="esri_editing_table_fieldsShowAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td><td>Name: Show All<br/>ID: esri_editing_table_fieldsShowAllButton<br/>Condition: esri_editing_tablePane</td></tr>
<tr><td><span title="esri_editing_table_fieldsViewBurgerButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Fields View<br/>ID: esri_editing_table_fieldsViewBurgerButton</td></tr>
<tr><td><span title="esri_editing_table_fieldsViewButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td><td>Name: Fields<br/>ID: esri_editing_table_fieldsViewButton</td></tr>
<tr><td></td><td>Name: Load All<br/>ID: esri_editing_table_loadAllButton</td></tr>
<tr><td><span title="esri_editing_table_openDataEngineering"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataEngineeringGeneral32.png"></span></td><td>Name: Open Data Engineering<br/>ID: esri_editing_table_openDataEngineering</td></tr>
<tr><td><span title="esri_editing_table_openSelectedTablePaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td><td>Name: Table From Selection<br/>ID: esri_editing_table_openSelectedTablePaneButton</td></tr>
<tr><td><span title="esri_editing_table_openSelectedTablePaneMenuButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td><td>Name: Attribute Table Showing Selection<br/>ID: esri_editing_table_openSelectedTablePaneMenuButton</td></tr>
<tr><td><span title="esri_editing_table_openStandaloneTablePaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Open<br/>ID: esri_editing_table_openStandaloneTablePaneButton</td></tr>
<tr><td><span title="esri_editing_table_openTablePaneButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Attribute Table<br/>ID: esri_editing_table_openTablePaneButton</td></tr>
<tr><td><span title="esri_editing_table_openTablePaneForServiceSubLayerButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td><td>Name: Attribute Table<br/>ID: esri_editing_table_openTablePaneForServiceSubLayerButton</td></tr>
<tr><td><span title="esri_editing_table_rangeFilterButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td><td>Name: Range<br/>ID: esri_editing_table_rangeFilterButton</td></tr>
<tr><td></td><td>Name: Refresh<br/>ID: esri_editing_table_refreshTableButton</td></tr>
<tr><td></td><td>Name: Select related records<br/>ID: esri_editing_table_selectRelatedDataButton</td></tr>
<tr><td><span title="esri_editing_table_tableAddFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td><td>Name: Add<br/>ID: esri_editing_table_tableAddFieldButton</td></tr>
<tr><td><span title="esri_editing_table_tableCopySelectedRowsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CopySelectedRows32.png"></span></td><td>Name: Copy<br/>ID: esri_editing_table_tableCopySelectedRowsButton</td></tr>
<tr><td></td><td>Name: Highlight invalid values<br/>ID: esri_editing_table_tableHighlightContingentValueFieldsButton</td></tr>
<tr><td></td><td>Name: Reset Field Order<br/>ID: esri_editing_table_tableResetFieldOrderButton<br/>Condition: esri_editing_tablesTablePane_hasReorderedFieldsCondition</td></tr>
<tr><td></td><td>Name: Show All Fields<br/>ID: esri_editing_table_tableShowAllFieldsButton<br/>Condition: esri_editing_tablesTablePane_hasHiddenFieldsCondition</td></tr>
<tr><td></td><td>Name: Contingent value fields<br/>ID: esri_editing_table_tableShowContingentValueFieldsButton</td></tr>
<tr><td><span title="esri_editing_table_tableShowSubtypeDescription"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td><td>Name: Show Domain and Subtype Descriptions<br/>ID: esri_editing_table_tableShowSubtypeDescription</td></tr>
<tr><td></td><td>Name: Show domain and subtype descriptions<br/>ID: esri_editing_table_tableShowSubtypeDescriptionBurgerButton</td></tr>
<tr><td><span title="esri_editing_table_timeFilterButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime16.png"></span></td><td>Name: Time<br/>ID: esri_editing_table_timeFilterButton</td></tr>
<tr><td><span title="esri_editing_tableAddJoinButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsAdd16.png"></span></td><td>Name: Add Join<br/>ID: esri_editing_tableAddJoinButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableAddRelateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesAdd16.png"></span></td><td>Name: Add Relate<br/>ID: esri_editing_tableAddRelateButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableCalculateFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td><td>Name: Calculate Field<br/>ID: esri_editing_tableCalculateFieldButton</td></tr>
<tr><td><span title="esri_editing_tableCalculateFieldToolbarButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateFieldToolbar32.png"></span></td><td>Name: Calculate Field Toolbar<br/>ID: esri_editing_tableCalculateFieldToolbarButton</td></tr>
<tr><td><span title="esri_editing_tableCalculateFieldToolbarTBButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateFieldToolbar32.png"></span></td><td>Name: Calculate<br/>ID: esri_editing_tableCalculateFieldToolbarTBButton</td></tr>
<tr><td><span title="esri_editing_tableCalculateGeometryButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateGeometry32.png"></span></td><td>Name: Calculate Geometry<br/>ID: esri_editing_tableCalculateGeometryButton</td></tr>
<tr><td><span title="esri_editing_tableClearHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Clear<br/>ID: esri_editing_tableClearHighlighted</td></tr>
<tr><td><span title="esri_editing_tableClearSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableClearSelection16.png"></span></td><td>Name: Clear<br/>ID: esri_editing_tableClearSelectionButton</td></tr>
<tr><td><span title="esri_editing_tableCopyCellButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_editing_tableCopyCellButton</td></tr>
<tr><td><span title="esri_editing_tableCopyHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CopyHighlightedRows32.png"></span></td><td>Name: Copy<br/>ID: esri_editing_tableCopyHighlighted</td></tr>
<tr><td></td><td>Name: Deactivate Tool<br/>ID: esri_editing_tableDeactivateTool</td></tr>
<tr><td><span title="esri_editing_tableDeleteFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_tableDeleteFieldButton<br/>Condition: esri_editing_tables_canDeleteFieldCondition</td></tr>
<tr><td><span title="esri_editing_tableDeleteHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteHighlighted32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_tableDeleteHighlighted</td></tr>
<tr><td><span title="esri_editing_tableDeleteRow"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete Row<br/>ID: esri_editing_tableDeleteRow</td></tr>
<tr><td><span title="esri_editing_tableDeleteSelected"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteSelection32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_tableDeleteSelected</td></tr>
<tr><td><span title="esri_editing_tableDuplicateRow"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DuplicateRow32.png"></span></td><td>Name: Duplicate Row<br/>ID: esri_editing_tableDuplicateRow</td></tr>
<tr><td><span title="esri_editing_tableExploreStatisticsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataEngineeringGeneral32.png"></span></td><td>Name: Explore Statistics<br/>ID: esri_editing_tableExploreStatisticsButton</td></tr>
<tr><td><span title="esri_editing_tableExportExcelButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTableToExcel32.png"></span></td><td>Name: Export to Excel<br/>ID: esri_editing_tableExportExcelButton</td></tr>
<tr><td><span title="esri_editing_tableExportFeaturesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td><td>Name: Export Features<br/>ID: esri_editing_tableExportFeaturesButton<br/>Condition: esri_editing_tables_spatialCondition</td></tr>
<tr><td><span title="esri_editing_tableExportTableButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td><td>Name: Export Table<br/>ID: esri_editing_tableExportTableButton</td></tr>
<tr><td><span title="esri_editing_tableFindAndReplace"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FindReplaceMenu32.png"></span></td><td>Name: Find and Replace<br/>ID: esri_editing_tableFindAndReplace</td></tr>
<tr><td><span title="esri_editing_tableFindNext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Find Next<br/>ID: esri_editing_tableFindNext</td></tr>
<tr><td><span title="esri_editing_tableFindPrevious"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Find Previous<br/>ID: esri_editing_tableFindPrevious</td></tr>
<tr><td><span title="esri_editing_tableFlashButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_editing_tableFlashButton<br/>Condition: esri_editing_tables_spatialCurrentRowCondition</td></tr>
<tr><td><span title="esri_editing_tableFreezeFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Freeze/Unfreeze Field<br/>ID: esri_editing_tableFreezeFieldButton</td></tr>
<tr><td><span title="esri_editing_tableGoTo"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Replace32.png"></span></td><td>Name: Go To<br/>ID: esri_editing_tableGoTo</td></tr>
<tr><td><span title="esri_editing_tableGoToBurgerButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Replace32.png"></span></td><td>Name: Go to row number<br/>ID: esri_editing_tableGoToBurgerButton</td></tr>
<tr><td><span title="esri_editing_tableHideFieldButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableHideField32.png"></span></td><td>Name: Hide Field<br/>ID: esri_editing_tableHideFieldButton</td></tr>
<tr><td><span title="esri_editing_tableHighlightRowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableHighlightUnhighlight16.png"></span></td><td>Name: Highlight/Unhighlight<br/>ID: esri_editing_tableHighlightRowButton</td></tr>
<tr><td><span title="esri_editing_tableOpenAttachmentsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td><td>Name: Manage Attachments<br/>ID: esri_editing_tableOpenAttachmentsButton<br/>Condition: esri_editing_tablePane_AttachmentsCondition</td></tr>
<tr><td><span title="esri_editing_tableOptionsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAppearance32.png"></span></td><td>Name: Table Options<br/>ID: esri_editing_tableOptionsButton</td></tr>
<tr><td><span title="esri_editing_tablePanToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_tablePanToButton<br/>Condition: esri_editing_tables_spatialCurrentRowCondition</td></tr>
<tr><td><span title="esri_editing_tablePanToSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToSelection16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_tablePanToSelectedButton</td></tr>
<tr><td><span title="esri_editing_tablePasteCellButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_editing_tablePasteCellButton</td></tr>
<tr><td><span title="esri_editing_tablePinnedPopupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td><td>Name: Pinned Pop-up<br/>ID: esri_editing_tablePinnedPopupButton</td></tr>
<tr><td><span title="esri_editing_tablePopupButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td><td>Name: Pop-up<br/>ID: esri_editing_tablePopupButton</td></tr>
<tr><td><span title="esri_editing_tablePrintTableButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPrint32.png"></span></td><td>Name: Print<br/>ID: esri_editing_tablePrintTableButton</td></tr>
<tr><td><span title="esri_editing_tableRemoveAllJoinsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td><td>Name: Remove All Joins<br/>ID: esri_editing_tableRemoveAllJoinsButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableRemoveAllRelatesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td><td>Name: Remove All Relates<br/>ID: esri_editing_tableRemoveAllRelatesButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableRemoveJoinButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td><td>Name: Remove Join<br/>ID: esri_editing_tableRemoveJoinButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableRemoveRelateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td><td>Name: Remove Relate<br/>ID: esri_editing_tableRemoveRelateButton<br/>Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</td></tr>
<tr><td><span title="esri_editing_tableReselectHighlightedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableReselectHighlighted32.png"></span></td><td>Name: Reselect<br/>ID: esri_editing_tableReselectHighlightedButton</td></tr>
<tr><td><span title="esri_editing_tables_ExportToExcelButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTableToExcel32.png"></span></td><td>Name: Export to Excel<br/>ID: esri_editing_tables_ExportToExcelButton</td></tr>
<tr><td><span title="esri_editing_tableSelectAllButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td><td>Name: All<br/>ID: esri_editing_tableSelectAllButton</td></tr>
<tr><td><span title="esri_editing_tableselectByAttributeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td><td>Name: Select By Attributes<br/>ID: esri_editing_tableselectByAttributeButton<br/>Condition: esri_editing_anyTablePaneOpenCondition</td></tr>
<tr><td><span title="esri_editing_tableSelectRowButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectUnselect16.png"></span></td><td>Name: Select/Unselect<br/>ID: esri_editing_tableSelectRowButton</td></tr>
<tr><td><span title="esri_editing_tableSelectRowButtonSelectedView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectUnselect16.png"></span></td><td>Name: Unselect<br/>ID: esri_editing_tableSelectRowButtonSelectedView</td></tr>
<tr><td><span title="esri_editing_tableSortAscButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSortAscendingBars16.png"></span></td><td>Name: Sort Ascending<br/>ID: esri_editing_tableSortAscButton</td></tr>
<tr><td></td><td>Name: Clear Sort<br/>ID: esri_editing_tableSortClearButton</td></tr>
<tr><td><span title="esri_editing_tableSortCustomButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom16.png"></span></td><td>Name: Custom Sort<br/>ID: esri_editing_tableSortCustomButton</td></tr>
<tr><td><span title="esri_editing_tableSortDescButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSortDescendingBars16.png"></span></td><td>Name: Sort Descending<br/>ID: esri_editing_tableSortDescButton</td></tr>
<tr><td><span title="esri_editing_tableStatisticsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Statistics32.png"></span></td><td>Name: Statistics<br/>ID: esri_editing_tableStatisticsButton<br/>Condition: esri_editing_tablePane</td></tr>
<tr><td><span title="esri_editing_tableSummarizeButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummaryStatistics32.png"></span></td><td>Name: Summarize<br/>ID: esri_editing_tableSummarizeButton</td></tr>
<tr><td><span title="esri_editing_tableSwitchHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSwitchHighlight32.png"></span></td><td>Name: Switch<br/>ID: esri_editing_tableSwitchHighlighted</td></tr>
<tr><td><span title="esri_editing_tableSwitchSelButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSwitchSelection16.png"></span></td><td>Name: Switch<br/>ID: esri_editing_tableSwitchSelButton</td></tr>
<tr><td><span title="esri_editing_tableUnselectHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableUnselectHighlighted32.png"></span></td><td>Name: Unselect<br/>ID: esri_editing_tableUnselectHighlighted</td></tr>
<tr><td><span title="esri_editing_tableZoomToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_tableZoomToButton<br/>Condition: esri_editing_tables_spatialCurrentRowCondition</td></tr>
<tr><td><span title="esri_editing_tableZoomToHighlighted"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoHighlighted32.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_tableZoomToHighlighted</td></tr>
<tr><td><span title="esri_editing_tableZoomToSelectedButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_tableZoomToSelectedButton</td></tr>
<tr><td><span title="esri_editing_TangentArcConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTangentArcConstructor32.png"></span></td><td>Name: Tangent Curve Segment<br/>ID: esri_editing_TangentArcConstructor<br/>Condition: esri_editing_LineSketch_condition</td></tr>
<tr><td><span title="esri_editing_templateAddFolderToRoot"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAddFavorites32.png"></span></td><td>Name: Add folder<br/>ID: esri_editing_templateAddFolderToRoot</td></tr>
<tr><td><span title="esri_editing_templateAddSubfolder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAddFavorites32.png"></span></td><td>Name: Add folder<br/>ID: esri_editing_templateAddSubfolder</td></tr>
<tr><td><span title="esri_editing_templateDelete"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_templateDelete</td></tr>
<tr><td><span title="esri_editing_templateDuplicate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td><td>Name: Duplicate<br/>ID: esri_editing_templateDuplicate</td></tr>
<tr><td><span title="esri_editing_templateNew"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNew32.png"></span></td><td>Name: Template<br/>ID: esri_editing_templateNew</td></tr>
<tr><td><span title="esri_editing_templateNewForLayer"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplatesForLayer32.png"></span></td><td>Name: Template For Layer<br/>ID: esri_editing_templateNewForLayer</td></tr>
<tr><td><span title="esri_editing_templateNewFromFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Template From Feature<br/>ID: esri_editing_templateNewFromFeature</td></tr>
<tr><td><span title="esri_editing_templateNewGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNewGroup32.png"></span></td><td>Name: Group Template<br/>ID: esri_editing_templateNewGroup</td></tr>
<tr><td><span title="esri_editing_templateNewPreset"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Preset Template From Selected Features<br/>ID: esri_editing_templateNewPreset</td></tr>
<tr><td><span title="esri_editing_templateProperties"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td><td>Name: Properties<br/>ID: esri_editing_templateProperties</td></tr>
<tr><td><span title="esri_editing_templateRemoveFolder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_editing_templateRemoveFolder</td></tr>
<tr><td><span title="esri_editing_templateRemoveFromFolder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Remove<br/>ID: esri_editing_templateRemoveFromFolder</td></tr>
<tr><td><span title="esri_editing_templateRenameFolder"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td><td>Name: Rename<br/>ID: esri_editing_templateRenameFolder</td></tr>
<tr><td><span title="esri_editing_templateRevertOverrides"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Revert changes<br/>ID: esri_editing_templateRevertOverrides</td></tr>
<tr><td><span title="esri_editing_templateSaveAs"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSaveAs32.png"></span></td><td>Name: Save As<br/>ID: esri_editing_templateSaveAs</td></tr>
<tr><td><span title="esri_editing_toggle_moveHandleVisibility"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Move Slice<br/>ID: esri_editing_toggle_moveHandleVisibility</td></tr>
<tr><td><span title="esri_editing_toggle_rotateHandleVisibility"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Rotate Slice<br/>ID: esri_editing_toggle_rotateHandleVisibility</td></tr>
<tr><td><span title="esri_editing_ToggleControlPointContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td><td>Name: Toggle Control Point<br/>ID: esri_editing_ToggleControlPointContextMenuItem<br/>Condition: esri_editing_ContextSketchToggleControlPointVertexCondition</td></tr>
<tr><td></td><td>Name: esri_editing_ToggleCreateLinks<br/>ID: esri_editing_ToggleCreateLinks</td></tr>
<tr><td></td><td>Name: Switch Gallery Size<br/>ID: esri_editing_ToggleEditFeaturesGallerySize<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_ToggleEditingBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStartEditing32.png"></span></td><td>Name: Edit<br/>ID: esri_editing_ToggleEditingBtn<br/>Condition: esri_editing_EditingRequiresStartAndCanStartCondition</td></tr>
<tr><td></td><td>Name: Mode<br/>ID: esri_editing_ToggleElevationModeButton<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Switch Gallery Size<br/>ID: esri_editing_ToggleParcelGallerySize<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Switch Gallery Size<br/>ID: esri_editing_ToggleParcelQualityGallerySize<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_ToggleShowSnappingCache"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Snapping Cache<br/>ID: esri_editing_ToggleShowSnappingCache<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_ToggleShowSnappingCacheOrVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Snapping Cache Or Vertices<br/>ID: esri_editing_ToggleShowSnappingCacheOrVertices<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_ToggleShowVertices"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Show Vertices<br/>ID: esri_editing_ToggleShowVertices<br/>Condition: esri_editing_showVertices_condition</td></tr>
<tr><td><span title="esri_editing_ToggleStreaming"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStreaming32.png"></span></td><td>Name: Streaming<br/>ID: esri_editing_ToggleStreaming<br/>Condition: esri_editing_streamConstructor_condition</td></tr>
<tr><td><span title="esri_editing_topology_fix_CreateContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td><td>Name: Create Feature<br/>ID: esri_editing_topology_fix_CreateContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_DeleteContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Delete Feature<br/>ID: esri_editing_topology_fix_DeleteContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_ExplodeContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td><td>Name: Explode<br/>ID: esri_editing_topology_fix_ExplodeContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_ExtendContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyExtend32.png"></span></td><td>Name: Extend<br/>ID: esri_editing_topology_fix_ExtendContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_MarkAsErrorContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td><td>Name: Clear Exception<br/>ID: esri_editing_topology_fix_MarkAsErrorContextMenuItem<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_MarkAsExceptionContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td><td>Name: Mark as Exception<br/>ID: esri_editing_topology_fix_MarkAsExceptionContextMenuItem<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_MergeContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td><td>Name: Merge<br/>ID: esri_editing_topology_fix_MergeContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_MergeToLargestContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologymergetolargest32.png"></span></td><td>Name: Merge to Largest<br/>ID: esri_editing_topology_fix_MergeToLargestContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td></td><td>Name: No Fix Available<br/>ID: esri_editing_topology_fix_NoFixContextMenuItem<br/>Condition: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_RemoveOverlapContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td><td>Name: Remove Overlap<br/>ID: esri_editing_topology_fix_RemoveOverlapContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_RemoveSegmentContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td><td>Name: Remove Segment<br/>ID: esri_editing_topology_fix_RemoveSegmentContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_SimplifyContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologysimplify32.png"></span></td><td>Name: Simplify<br/>ID: esri_editing_topology_fix_SimplifyContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_SnapContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingToleranceTool32.png"></span></td><td>Name: Snap<br/>ID: esri_editing_topology_fix_SnapContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_SplitContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitLineTool32.png"></span></td><td>Name: Split<br/>ID: esri_editing_topology_fix_SplitContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_topology_fix_TrimContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyTrim32.png"></span></td><td>Name: Trim<br/>ID: esri_editing_topology_fix_TrimContextMenuItem<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td></td><td>Name: Rule Description<br/>ID: esri_editing_topology_fixTool_ShowRuleButton</td></tr>
<tr><td><span title="esri_editing_TraceConstructor"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Trace<br/>ID: esri_editing_TraceConstructor<br/>Condition: esri_editing_traceConstructor_condition</td></tr>
<tr><td><span title="esri_editing_TracingOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Trace Options<br/>ID: esri_editing_TracingOptions</td></tr>
<tr><td></td><td>Name: Trace Selected Features<br/>ID: esri_editing_TracingStartInvertTraceSelected</td></tr>
<tr><td></td><td>Name: Trace Selected Features<br/>ID: esri_editing_TracingStartTraceSelected</td></tr>
<tr><td></td><td>Name: Trace Selected Features<br/>ID: esri_editing_TracingStopInvertTraceSelected</td></tr>
<tr><td></td><td>Name: Trace Selected Features<br/>ID: esri_editing_TracingStopTraceSelected</td></tr>
<tr><td></td><td>Name: Toggle Tracing Side<br/>ID: esri_editing_TracingToggleSide</td></tr>
<tr><td><span title="esri_editing_transferParcel"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TransferParcels32.png"></span></td><td>Name: Transfer Parcel<br/>ID: esri_editing_transferParcel<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_Transform"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAdjust32.png"></span></td><td>Name: Transform<br/>ID: esri_editing_Transform<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_TraverseCommand"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Traverse32.png"></span></td><td>Name: Traverse<br/>ID: esri_editing_TraverseCommand<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_traverseDeleteCourseButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_traverseDeleteCourseButton</td></tr>
<tr><td><span title="esri_editing_traverseFlashButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td><td>Name: Flash<br/>ID: esri_editing_traverseFlashButton</td></tr>
<tr><td><span title="esri_editing_traverseInsertCourseAfter"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertBelow32.png"></span></td><td>Name: Insert After<br/>ID: esri_editing_traverseInsertCourseAfter</td></tr>
<tr><td><span title="esri_editing_traverseInsertCourseBefore"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertAbove32.png"></span></td><td>Name: Insert Before<br/>ID: esri_editing_traverseInsertCourseBefore</td></tr>
<tr><td><span title="esri_editing_TraverseOptions"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel32.png"></span></td><td>Name: Options<br/>ID: esri_editing_TraverseOptions</td></tr>
<tr><td><span title="esri_editing_traversePanToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td><td>Name: Pan To<br/>ID: esri_editing_traversePanToButton</td></tr>
<tr><td><span title="esri_editing_traverseReverseDirection"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElevationProfileReverseDirection32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_editing_traverseReverseDirection</td></tr>
<tr><td><span title="esri_editing_traverseZoomToButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To<br/>ID: esri_editing_traverseZoomToButton</td></tr>
<tr><td><span title="esri_editing_TrimAfterVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimEndToVertex32.png"></span></td><td>Name: Trim After<br/>ID: esri_editing_TrimAfterVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_TrimBeforeVertexContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimBeginningToVertex32.png"></span></td><td>Name: Trim Before<br/>ID: esri_editing_TrimBeforeVertexContextMenuItem</td></tr>
<tr><td><span title="esri_editing_TrimToLengthContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimToLengthConstructor32.png"></span></td><td>Name: Change Length<br/>ID: esri_editing_TrimToLengthContextMenuItem</td></tr>
<tr><td><span title="esri_editing_UnderlineText"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td><td>Name: Underline<br/>ID: esri_editing_UnderlineText<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_UpdateCogoAttributes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingUpdateCOGOAttributes32.png"></span></td><td>Name: Update COGO<br/>ID: esri_editing_UpdateCogoAttributes<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_UpdateMValues_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchCalculateM32.png"></span></td><td>Name: Update M Values<br/>ID: esri_editing_UpdateMValues_Command</td></tr>
<tr><td><span title="esri_editing_UpdateZs"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingUpdateZ32.png"></span></td><td>Name: Update Z<br/>ID: esri_editing_UpdateZs<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_UpdateZValues_Command"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditSketchCalculateZ32.png"></span></td><td>Name: Update Z Values<br/>ID: esri_editing_UpdateZValues_Command</td></tr>
<tr><td><span title="esri_editing_UtilityDisconnect"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Geometric_Network_Disconnect32.png"></span></td><td>Name: Disconnect<br/>ID: esri_editing_UtilityDisconnect<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Disconnect structurally attached features<br/>ID: esri_editing_UtilityDisconnectAttached<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Disconnect coincident features<br/>ID: esri_editing_UtilityDisconnectCoincident<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Disconnect contained features<br/>ID: esri_editing_UtilityDisconnectContained<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_ValidateTopology"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateAll32.png"></span></td><td>Name: Validate All<br/>ID: esri_editing_ValidateTopology<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_ValidateTopologyExtent"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent32.png"></span></td><td>Name: Validate Extent<br/>ID: esri_editing_ValidateTopologyExtent<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_VertexEditAdd"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td><td>Name: Add<br/>ID: esri_editing_VertexEditAdd</td></tr>
<tr><td><span title="esri_editing_VertexEditCircle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexCircle32.png"></span></td><td>Name: Select By Circle<br/>ID: esri_editing_VertexEditCircle</td></tr>
<tr><td><span title="esri_editing_VertexEditDelete"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td><td>Name: Delete<br/>ID: esri_editing_VertexEditDelete</td></tr>
<tr><td><span title="esri_editing_VertexEditNormal"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td><td>Name: Select By Lasso<br/>ID: esri_editing_VertexEditNormal</td></tr>
<tr><td><span title="esri_editing_VertexEditRectangle"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexRectangle32.png"></span></td><td>Name: Select By Rectangle<br/>ID: esri_editing_VertexEditRectangle</td></tr>
<tr><td><span title="esri_editing_VerticalContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingZDirectionConstuctor32.png"></span></td><td>Name: Vertical<br/>ID: esri_editing_VerticalContextMenuItem</td></tr>
<tr><td><span title="esri_editing_WidthContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingWidth32.png"></span></td><td>Name: Width<br/>ID: esri_editing_WidthContextMenuItem</td></tr>
<tr><td><span title="esri_editing_zoomToActiveRecord"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToRecord32.png"></span></td><td>Name: Zoom To Active Record<br/>ID: esri_editing_zoomToActiveRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_ZoomToFeatureButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td><td>Name: Zoom to Feature<br/>ID: esri_editing_ZoomToFeatureButton</td></tr>
<tr><td><span title="esri_editing_zoomToSelectedTopologyElementsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric32.png"></span></td><td>Name: Zoom To Edge<br/>ID: esri_editing_zoomToSelectedTopologyElementsButton<br/>Condition: esri_editing_HaveTopologySelectionCondition</td></tr>
<tr><td><span title="esri_editor_ConflictManagerButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionConflictsWindow32.png"></span></td><td>Name: Conflict Manager<br/>ID: esri_editor_ConflictManagerButton<br/>Condition: esri_editing_reconcileHasConflicts</td></tr>
<tr><td><span title="esri_editor_PostVersionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionPost-32.png"></span></td><td>Name: Post<br/>ID: esri_editor_PostVersionButton<br/>Condition: esri_mapping_activeVersionableDataSourceValidForPost_condition</td></tr>
<tr><td><span title="esri_editor_reconcileVersionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcile32.png"></span></td><td>Name: Reconcile<br/>ID: esri_editor_reconcileVersionButton<br/>Condition: esri_mapping_activeVersionableDataSourceValidForReconcile_condition</td></tr>
<tr><td><span title="esri_editor_VersionChangesButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChanges32.png"></span></td><td>Name: Version Changes<br/>ID: esri_editor_VersionChangesButton<br/>Condition: esri_mapping_activeVersionableDataSourceValidForReconcile_condition</td></tr>
<tr><td><span title="esri_editor_versionRefreshMapButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_editor_versionRefreshMapButton<br/>Condition: esri_editing_activeVersionableDataSourceValidForRefreshCondition</td></tr>
<tr><td></td><td>Name: All tokens are in StName<br/>ID: esri_edtingsplitAddressUnparsedAddressQuery</td></tr>
<tr><td><span title="esri_mapping_OpenRematchTableContextMenuItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses32.png"></span></td><td>Name: Rematch Addresses<br/>ID: esri_mapping_OpenRematchTableContextMenuItem<br/>Condition: esri_mapping_FeatureLayerRematchAddressesCondition</td></tr>
<tr><td><span title="esri_mapping_OpenSplitAddressReviewButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses32.png"></span></td><td>Name: Split Address Review<br/>ID: esri_mapping_OpenSplitAddressReviewButton</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Active Record<br/>ID: esri_editing_activeParcelRecord<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Enter Elevation Values<br/>ID: esri_editing_ElevationEntryBox<br/>Condition: esri_editing_ConstantZEnabled</td></tr>
<tr><td><span title="esri_editing_ElevationTools"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingZTemplates16.png"></span></td><td>ID: esri_editing_ElevationTools</td></tr>
<tr><td></td><td>ID: esri_editing_GroundToGridSplitOpenTrayButton</td></tr>
<tr><td></td><td>ID: esri_editing_HighlightGapsAndOverlapsOptions<br/>Condition: esri_editing_HasParcelFabricAndLicenseCondition</td></tr>
<tr><td></td><td>Name: Map surfaces<br/>ID: esri_editing_mapSurfacesComboBox<br/>Condition: esri_editing_SurfacePickerEnabled</td></tr>
<tr><td></td><td>Name: Parcel Record Effects<br/>ID: esri_editing_parcelParcelEffectsControl<br/>Condition: esri_editing_activeRecordTransparencyCondition</td></tr>
<tr><td><span title="esri_editing_table_appearanceControl"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAppearance32.png"></span></td><td>Name: Table Appearance<br/>ID: esri_editing_table_appearanceControl</td></tr>
<tr><td><span title="esri_editing_table_insertRowsControl"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddNewRows32.png"></span></td><td>Name: Insert Rows<br/>ID: esri_editing_table_insertRowsControl</td></tr>
<tr><td></td><td>Name: Topology Options<br/>ID: esri_editing_TopologySelectionComboBox<br/>Condition: esri_editing_ShowTopologyComboCondition</td></tr>
<tr><td></td><td>ID: esri_editing_UtilityNetworkDisconnectOptionsControl</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Remove<br/>ID: esri_editing_Attributes_RemoveRelationshipDynamicMenu</td></tr>
<tr><td><span title="esri_editing_Attributes_SelectAssociationsDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectRelatedRecords16.png"></span></td><td>Name: Select Associated Data<br/>ID: esri_editing_Attributes_SelectAssociationsDynamicMenu</td></tr>
<tr><td></td><td>Name: Select<br/>ID: esri_editing_Attributes_SelectDynamicMenu</td></tr>
<tr><td></td><td>Name: Edit Commands<br/>ID: esri_editing_editablityDynamicMenu</td></tr>
<tr><td></td><td>Name: Edit Commands<br/>ID: esri_editing_EFW_CommandsDynamicMenu</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_RecentlyUsedRecordsMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RecentlyUsed32.png"></span></td><td>Name: Recently Used Records<br/>ID: esri_editing_parcel_HUD_RecentlyUsedRecordsMenu<br/>Condition: esri_editing_hasRecentlyUsedRecords</td></tr>
<tr><td><span title="esri_editing_parcel_HUD_SelectFeaturesInActiveRecordMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectByRecord32.png"></span></td><td>Name: Select Features In Active Record<br/>ID: esri_editing_parcel_HUD_SelectFeaturesInActiveRecordMenu<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td></td><td>Name: Split By Feature<br/>ID: esri_editing_SplitByFeature_DynamicMenu</td></tr>
<tr><td><span title="esri_editing_table_selectRelatedDataDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatedData32.png"></span></td><td>Name: Related Data<br/>ID: esri_editing_table_selectRelatedDataDynamicMenu</td></tr>
<tr><td><span title="esri_editing_tableAssociatedDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatedData32.png"></span></td><td>Name: Associated Data<br/>ID: esri_editing_tableAssociatedDynamicMenu</td></tr>
<tr><td></td><td>Name: Topology Fix Commands<br/>ID: esri_editing_topology_fixTool_DynamicMenu</td></tr>
<tr><td></td><td>Name: Topology Commands<br/>ID: esri_editing_topology_RowDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Field:<br/>ID: esri_editing_tableTBFieldGroupLabel</td></tr>
<tr><td>Name: Highlighted:<br/>ID: esri_editing_tableTBHighlightGroupLabel</td></tr>
<tr><td>Name: Rows:<br/>ID: esri_editing_tableTBRowsGroupLabel</td></tr>
<tr><td>Name: Selection:<br/>ID: esri_editing_tableTBSelectionGroupLabel</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_editing_AlignedDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedTool32.png"></span></td><td>Name: Aligned<br/>ID: esri_editing_AlignedDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignEdgeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignEdge32.png"></span></td><td>Name: Align Edge<br/>ID: esri_editing_AlignEdgeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignToShape32.png"></span></td><td>Name: Align Features<br/>ID: esri_editing_AlignFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AlignParcelShowBuffer"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelShowAlignmentTolerance32.png"></span></td><td>Name: Show<br/>ID: esri_editing_AlignParcelShowBuffer<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ArrayTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArrayGeneral32.png"></span></td><td>Name: Array<br/>ID: esri_editing_ArrayTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_AttributeTransferTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAttributeTransfer32.png"></span></td><td>Name: Transfer Attributes<br/>ID: esri_editing_AttributeTransferTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_BufferFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBuffer32.png"></span></td><td>Name: Buffer<br/>ID: esri_editing_BufferFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_calibrateRouteTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventCalibrateRoute32.png"></span></td><td>Name: Calibrate Route<br/>ID: esri_editing_calibrateRouteTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ChangeLineLengthTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimToLengthConstructor32.png"></span></td><td>Name: Change Line Length<br/>ID: esri_editing_ChangeLineLengthTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ClipTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures32.png"></span></td><td>Name: Clip<br/>ID: esri_editing_ClipTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ConstructGeodeticTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructGeodesic32.png"></span></td><td>Name: Construct Geodetic<br/>ID: esri_editing_ConstructGeodeticTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ConstructPolygonsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructPolygons32.png"></span></td><td>Name: Construct Polygons<br/>ID: esri_editing_ConstructPolygonsTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_CopyParallelTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCopyParallel32.png"></span></td><td>Name: Copy Parallel<br/>ID: esri_editing_CopyParallelTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_CreateAndCutFeatures"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateSplitLineTool32.png"></span></td><td>Name: Split<br/>ID: esri_editing_CreateAndCutFeatures<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_CreateParcelLinksInRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CreateLinksByRectangle32.png"></span></td><td>Name: Create Links By Rectangle<br/>ID: esri_editing_CreateParcelLinksInRectangleTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_CreateParcelLinksTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentNewDisplacementLink32.png"></span></td><td>Name: Create Parcel Link<br/>ID: esri_editing_CreateParcelLinksTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_culDeSacTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCulDeSac32.png"></span></td><td>Name: Cul-de-sac<br/>ID: esri_editing_culDeSacTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_defineLinePortionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventDefineLine32.png"></span></td><td>Name: Define Line Portion<br/>ID: esri_editing_defineLinePortionTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_DeleteLinksAndAnchorPointsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteLinksAndAnchorPoints32.png"></span></td><td>Name: Delete Links And Anchor Points<br/>ID: esri_editing_DeleteLinksAndAnchorPointsTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DivideTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDivide32.png"></span></td><td>Name: Divide<br/>ID: esri_editing_DivideTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_DuplicateVerticalTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td><td>Name: Duplicate Vertical<br/>ID: esri_editing_DuplicateVerticalTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ElevationPicker"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGetZFromView32.png"></span></td><td>Name: Get Z From View<br/>ID: esri_editing_ElevationPicker<br/>Condition: esri_editing_ElevationPickerEnabled</td></tr>
<tr><td><span title="esri_editing_ExplodeFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td><td>Name: Explode<br/>ID: esri_editing_ExplodeFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ExtendTrimTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExtendTrim32.png"></span></td><td>Name: Extend or Trim<br/>ID: esri_editing_ExtendTrimTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_FilletTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFilletTool32.png"></span></td><td>Name: Fillet<br/>ID: esri_editing_FilletTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_FreeAlignedDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedFreeTool32.png"></span></td><td>Name: Free Aligned<br/>ID: esri_editing_FreeAlignedDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_FreeLinearDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedLinearFreeTool32.png"></span></td><td>Name: Free Linear<br/>ID: esri_editing_FreeLinearDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_GeneralizeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGeneralize32.png"></span></td><td>Name: Generalize<br/>ID: esri_editing_GeneralizeTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_GetPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Get Point Tool<br/>ID: esri_editing_GetPointTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GetTractStartPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Get Tract Start Point Tool<br/>ID: esri_editing_GetTractStartPointTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetOrigin"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td><td>Name: Set Origin<br/>ID: esri_editing_GridSetOrigin<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetOriginAndRotation"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing_Background_Grid_Set_OriginRotation32.png"></span></td><td>Name: Set Origin and Rotation<br/>ID: esri_editing_GridSetOriginAndRotation<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GridSetRotation"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td><td>Name: Set Rotation<br/>ID: esri_editing_GridSetRotation<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td></td><td>Name: Enter the ground line and draw the grid line<br/>ID: esri_editing_GroundToGrid_EnterGroundTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GroundToGrid_GridTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridGridTool32.png"></span></td><td>Name: Enter the ground line and draw the grid line<br/>ID: esri_editing_GroundToGrid_GridTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_GroundToGrid_GroundTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridGroundTool32.png"></span></td><td>Name: Draw the ground line and the grid line<br/>ID: esri_editing_GroundToGrid_GroundTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_InsertRowTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddNewRows32.png"></span></td><td>Name: Insert Row<br/>ID: esri_editing_InsertRowTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_InteractiveExplodeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td><td>Name: Explode<br/>ID: esri_editing_InteractiveExplodeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_KGEntityTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Create Entity<br/>ID: esri_editing_KGEntityTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_KGMoveTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Select<br/>ID: esri_editing_KGMoveTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_KGRelationshipTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing2PointLineTool32.png"></span></td><td>Name: Create Relationship<br/>ID: esri_editing_KGRelationshipTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_LinearDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedLinearTool32.png"></span></td><td>Name: Linear<br/>ID: esri_editing_LinearDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_LineIntersectionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineIntersectionTool32.png"></span></td><td>Name: Line Intersection<br/>ID: esri_editing_LineIntersectionTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_makeRouteTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RouteEventMakeRoute32.png"></span></td><td>Name: Make Route<br/>ID: esri_editing_makeRouteTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_measureAngleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureAngle32.png"></span></td><td>Name: Measure Angle<br/>ID: esri_editing_measureAngleTool<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_editing_measureDirectionDistanceTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureDirectionDistance32.png"></span></td><td>Name: Measure Direction Distance<br/>ID: esri_editing_measureDirectionDistanceTool<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_editing_measureOffsetTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MeasureOffset32.png"></span></td><td>Name: Measure Offset<br/>ID: esri_editing_measureOffsetTool<br/>Condition: esri_mapping_mapViewingMode2DCondition</td></tr>
<tr><td><span title="esri_editing_MergeParcelPointsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Merge Parcel Points<br/>ID: esri_editing_MergeParcelPointsTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_MirrorFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMirrorTool32.png"></span></td><td>Name: Mirror<br/>ID: esri_editing_MirrorFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ModifyEdgeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditTopologyVerticesTool32.png"></span></td><td>Name: Modify Edge<br/>ID: esri_editing_ModifyEdgeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ModifyFeatureImpl"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditShape32.png"></span></td><td>Name: Modify<br/>ID: esri_editing_ModifyFeatureImpl<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ModifyPushPullTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/multipatch-editor-32.png"></span></td><td>Name: Modify 3D Geometry<br/>ID: esri_editing_ModifyPushPullTool<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_MoveToFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTo32.png"></span></td><td>Name: Move To<br/>ID: esri_editing_MoveToFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_OffsetTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOffsetPath32.png"></span></td><td>Name: Offset<br/>ID: esri_editing_OffsetTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_parcelLineageTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LinkChart32.png"></span></td><td>Name: Parcel Lineage<br/>ID: esri_editing_parcelLineageTool<br/>Condition: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td><span title="esri_editing_PlanarizeLineFeaturesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPlanarize32.png"></span></td><td>Name: Planarize<br/>ID: esri_editing_PlanarizeLineFeaturesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_PushPullTextureTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MultipatchTexturedEditing32.png"></span></td><td>Name: Multipatch Texture<br/>ID: esri_editing_PushPullTextureTool</td></tr>
<tr><td><span title="esri_editing_PushPullTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/multipatch-editor-32.png"></span></td><td>Name: Create 3D Geometry<br/>ID: esri_editing_PushPullTool<br/>Condition: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td><span title="esri_editing_ReplaceMultiPatchTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceMultiPatch32.png"></span></td><td>Name: Replace Multipatch<br/>ID: esri_editing_ReplaceMultiPatchTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReshapeEdgeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeTopologyEdgeTool32.png"></span></td><td>Name: Reshape Edge<br/>ID: esri_editing_ReshapeEdgeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReshapeFeature"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td><td>Name: Reshape<br/>ID: esri_editing_ReshapeFeature<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ReverseDirectionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td><td>Name: Reverse Direction<br/>ID: esri_editing_ReverseDirectionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_RightAngleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td><td>Name: Right Angle<br/>ID: esri_editing_RightAngleTool<br/>Condition: esri_editing_2DMapCondition</td></tr>
<tr><td><span title="esri_editing_RotatedLinearDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedLinearRotatedTool32.png"></span></td><td>Name: Rotated Linear<br/>ID: esri_editing_RotatedLinearDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SelectParcelsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td><td>Name: Select Parcels<br/>ID: esri_editing_SelectParcelsTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SeqNumTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSequentialAttributesTool32.png"></span></td><td>Name: Sequential Numbering<br/>ID: esri_editing_SeqNumTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchAutoCompleteFreehandPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAutoCompleteFreehand32.png"></span></td><td>Name: AutoComplete Freehand Polygons Tool<br/>ID: esri_editing_SketchAutoCompleteFreehandPolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchAutoCompletePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAutoCompletePolygonTool32.png"></span></td><td>Name: AutoComplete Polygons Tool<br/>ID: esri_editing_SketchAutoCompletePolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchCircleLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle Tool<br/>ID: esri_editing_SketchCircleLineTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchCirclePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCircle32.png"></span></td><td>Name: Circle Polygon Tool<br/>ID: esri_editing_SketchCirclePolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchCurvedAnnoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoCurvedTool32.png"></span></td><td>Name: Curved Annotation Tool<br/>ID: esri_editing_SketchCurvedAnnoTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchDimensionEdgeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionEdgeTool32.png"></span></td><td>Name: Dimension Edge<br/>ID: esri_editing_SketchDimensionEdgeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchEllipseLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse Tool<br/>ID: esri_editing_SketchEllipseLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchEllipsePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementEllipse32.png"></span></td><td>Name: Ellipse Polygon Tool<br/>ID: esri_editing_SketchEllipsePolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchFollowFeatureAnnoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoFollowFeatureTool32.png"></span></td><td>Name: Follow Feature Annotation Tool<br/>ID: esri_editing_SketchFollowFeatureAnnoTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchFreehandLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand Line Tool<br/>ID: esri_editing_SketchFreehandLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchFreehandPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementFreehand32.png"></span></td><td>Name: Freehand Polygon Tool<br/>ID: esri_editing_SketchFreehandPolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchHorizontalAlignedRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Horizontal Aligned Rectangle Tool<br/>ID: esri_editing_SketchHorizontalAlignedRectangleTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchHorizontalAnnoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoHorizontalTool32.png"></span></td><td>Name: Horizontal Annotation Tool<br/>ID: esri_editing_SketchHorizontalAnnoTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchLeaderLineAnnoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoLeaderTool32.png"></span></td><td>Name: Leader Line Annotation Tool<br/>ID: esri_editing_SketchLeaderLineAnnoTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchLineThreePointCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCircle3PointTool32.png"></span></td><td>Name: Three Point Circle Tool<br/>ID: esri_editing_SketchLineThreePointCircleTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineTool32.png"></span></td><td>Name: Line Tool<br/>ID: esri_editing_SketchLineTool<br/>Condition: esri_editing_EditingMapOrVideoCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchConeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCone32.png"></span></td><td>Name: Cone Tool<br/>ID: esri_editing_SketchMultiPatchConeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchCubeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCube32.png"></span></td><td>Name: Cube Tool<br/>ID: esri_editing_SketchMultiPatchCubeTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchCylinderTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCylinder32.png"></span></td><td>Name: Cylinder Tool<br/>ID: esri_editing_SketchMultiPatchCylinderTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchDiamondTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDiamond32.png"></span></td><td>Name: Diamond Tool<br/>ID: esri_editing_SketchMultiPatchDiamondTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchHexagonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHexagon32.png"></span></td><td>Name: Hexagon Tool<br/>ID: esri_editing_SketchMultiPatchHexagonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchSphereFrameTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSphereFrame32.png"></span></td><td>Name: Sphere Frame Tool<br/>ID: esri_editing_SketchMultiPatchSphereFrameTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchSphereTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSphere32.png"></span></td><td>Name: Sphere Tool<br/>ID: esri_editing_SketchMultiPatchSphereTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchTetraTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTetra32.png"></span></td><td>Name: Tetrahedron Tool<br/>ID: esri_editing_SketchMultiPatchTetraTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPatchTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInsert3DObjectTool32.png"></span></td><td>Name: Model File Tool<br/>ID: esri_editing_SketchMultiPatchTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchMultiPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Multipoint Tool<br/>ID: esri_editing_SketchMultiPointTool<br/>Condition: esri_editing_EditingMapOrVideoCondition</td></tr>
<tr><td><span title="esri_editing_SketchParcelSeedTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CreateParcelSeeds32.png"></span></td><td>Name: Parcel Seed Tool<br/>ID: esri_editing_SketchParcelSeedTool<br/>Condition: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td><span title="esri_editing_SketchPointAtLineEndPointsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointAtEndofLine32.png"></span></td><td>Name: Point At End of Line Tool<br/>ID: esri_editing_SketchPointAtLineEndPointsTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchPointTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td><td>Name: Point Tool<br/>ID: esri_editing_SketchPointTool<br/>Condition: esri_editing_EditingMapOrVideoCondition</td></tr>
<tr><td><span title="esri_editing_SketchPointWithRotationTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPresetRotateTool32.png"></span></td><td>Name: Point with Rotation Tool<br/>ID: esri_editing_SketchPointWithRotationTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchPolygonThreePointCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCircle3PointTool32.png"></span></td><td>Name: Three Point Circle Polygon Tool<br/>ID: esri_editing_SketchPolygonThreePointCircleTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPolygonTool32.png"></span></td><td>Name: Polygon Tool<br/>ID: esri_editing_SketchPolygonTool<br/>Condition: esri_editing_EditingMapOrVideoCondition</td></tr>
<tr><td><span title="esri_editing_SketchRadialLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSpiderTool32.png"></span></td><td>Name: Radial Line Tool<br/>ID: esri_editing_SketchRadialLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRectangleLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle Tool<br/>ID: esri_editing_SketchRectangleLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRectanglePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementRectangle32.png"></span></td><td>Name: Rectangle Polygon Tool<br/>ID: esri_editing_SketchRectanglePolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRegularPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHexagon32.png"></span></td><td>Name: Regular Polygon Tool<br/>ID: esri_editing_SketchRegularPolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRegularPolylineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementHexagon32.png"></span></td><td>Name: Regular Polygon Tool<br/>ID: esri_editing_SketchRegularPolylineTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRightLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td><td>Name: Right Angle Line Tool<br/>ID: esri_editing_SketchRightLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchRightPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td><td>Name: Right Angle Polygon Tool<br/>ID: esri_editing_SketchRightPolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchSimpleAlignedDimensionTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDimensionAlignedSimpleTool32.png"></span></td><td>Name: Simple Aligned<br/>ID: esri_editing_SketchSimpleAlignedDimensionTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchStraightAnnoTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoStraightTool32.png"></span></td><td>Name: Straight Annotation Tool<br/>ID: esri_editing_SketchStraightAnnoTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchStreamLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStreaming32.png"></span></td><td>Name: Stream Line Tool<br/>ID: esri_editing_SketchStreamLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchStreamPolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStreaming32.png"></span></td><td>Name: Stream Polygon Tool<br/>ID: esri_editing_SketchStreamPolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchTraceLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Trace Line Tool<br/>ID: esri_editing_SketchTraceLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchTracePolygonTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td><td>Name: Trace Polygon Tool<br/>ID: esri_editing_SketchTracePolygonTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SketchTwoPointLineTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing2PointLineTool32.png"></span></td><td>Name: Two-Point Line Tool<br/>ID: esri_editing_SketchTwoPointLineTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SliceMultipatchTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SliceMultipatchTool32.png"></span></td><td>Name: Slice Multipatch<br/>ID: esri_editing_SliceMultipatchTool<br/>Condition: esri_editing_isSliceVisibleCondition</td></tr>
<tr><td><span title="esri_editing_SnappingCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Set snapping tolerance<br/>ID: esri_editing_SnappingCircleTool<br/>Condition: esri_editing_ShowTopologyComboCondition</td></tr>
<tr><td><span title="esri_editing_splitIntoCOGOLinesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitIntoCOGOLines32.png"></span></td><td>Name: Split Into COGO Lines<br/>ID: esri_editing_splitIntoCOGOLinesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_SplitTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td><td>Name: Split<br/>ID: esri_editing_SplitTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_TopologyFixTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FixError32.png"></span></td><td>Name: Fix Error<br/>ID: esri_editing_TopologyFixTool<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_editing_TraceTraverseTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTraceTool32.png"></span></td><td>Name: Trace Traverse Tool<br/>ID: esri_editing_TraceTraverseTool<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td><span title="esri_editing_TransformTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAdjust32.png"></span></td><td>Name: Transform<br/>ID: esri_editing_TransformTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_UpdateCogoAttributesTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingUpdateCOGOAttributes32.png"></span></td><td>Name: Update COGO<br/>ID: esri_editing_UpdateCogoAttributesTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_UpdateZsTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingUpdateZ32.png"></span></td><td>Name: Update Z<br/>ID: esri_editing_UpdateZsTool<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td><span title="esri_editing_ValidateTopologySpecifiedExtentTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateArea32.png"></span></td><td>Name: Validate Specified Extent<br/>ID: esri_editing_ValidateTopologySpecifiedExtentTool<br/>Condition: esri_editing_TopologyGDBCondition</td></tr>
<tr><td><span title="esri_mapping_simulationCircleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexCircle32.png"></span></td><td>Name: Centered Location<br/>ID: esri_mapping_simulationCircleTool</td></tr>
<tr><td><span title="esri_mapping_simulationRectangleTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexRectangle32.png"></span></td><td>Name: Oriented Rectangle<br/>ID: esri_mapping_simulationRectangleTool</td></tr>
</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_editing_AttributesLayer_Toolbars</td></tr>
<tr><td>ID: esri_editing_AttributeTabs</td></tr>
<tr><td>ID: esri_editing_CGATemplates</td></tr>
<tr><td>ID: esri_editing_CommandList</td></tr>
<tr><td>ID: esri_editing_construction_annotation</td></tr>
<tr><td>ID: esri_editing_construction_dimension</td></tr>
<tr><td>ID: esri_editing_construction_knowledge_graph_entity</td></tr>
<tr><td>ID: esri_editing_construction_knowledge_graph_relationship</td></tr>
<tr><td>ID: esri_editing_construction_multipatch</td></tr>
<tr><td>ID: esri_editing_construction_multipoint</td></tr>
<tr><td>ID: esri_editing_construction_point</td></tr>
<tr><td>ID: esri_editing_construction_polygon</td></tr>
<tr><td>ID: esri_editing_construction_polyline</td></tr>
<tr><td>ID: esri_editing_construction_table</td></tr>
<tr><td>ID: esri_editing_construction_tool_group</td></tr>
<tr><td>ID: esri_editing_ErrorInspector_ErrorTypes</td></tr>
<tr><td>ID: esri_editing_ErrorInspector_Tabs</td></tr>
<tr><td>ID: esri_editing_KnowledgeGraphCommandList</td></tr>
<tr><td>ID: esri_editing_tableSimplifiedUI</td></tr>
<tr><td>ID: esri_editing_TemplateGroup_BuilderMethods</td></tr>
<tr><td>ID: esri_editing_tool_options</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: ElevationPickerEnabledCondition</td></tr>
<tr><td>ID: esri_allowedToEditUtilityNetworkCondition</td></tr>
<tr><td>ID: esri_editing_2DMapCondition</td></tr>
<tr><td>ID: esri_editing_3DMapCondition</td></tr>
<tr><td>ID: esri_editing_3DMapOrStereoCondition</td></tr>
<tr><td>ID: esri_editing_activeParcelRecordCondition</td></tr>
<tr><td>ID: esri_editing_activeRecordAndHasAttachmentsCondition</td></tr>
<tr><td>ID: esri_editing_activeRecordAndParcelFabricFeaturesSelectedCondition</td></tr>
<tr><td>ID: esri_editing_activeRecordAndParcelPolygonsOrLinesOrPointsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_activeRecordAndParcelPolygonsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_activeRecordTransparencyCondition</td></tr>
<tr><td>ID: esri_editing_activeVersionableDataSourceValidForRefreshCondition</td></tr>
<tr><td>Name: The table or external table is open.<br/>ID: esri_editing_anyTablePaneOpenCondition</td></tr>
<tr><td>ID: esri_editing_attributesPane_LayersTabCondition</td></tr>
<tr><td>ID: esri_editing_attributesPane_SelectionTabCondition</td></tr>
<tr><td>ID: esri_editing_CanDiscardCondition</td></tr>
<tr><td>ID: esri_editing_CanEnableEditingCondition</td></tr>
<tr><td>ID: esri_editing_CanSaveCondition</td></tr>
<tr><td>ID: esri_editing_ConstantZEnabledCondition</td></tr>
<tr><td>ID: esri_editing_ContextSketchControlPointCondition</td></tr>
<tr><td>ID: esri_editing_ContextSketchNormalVertexCondition</td></tr>
<tr><td>ID: esri_editing_ContextSketchToggleControlPointVertexCondition</td></tr>
<tr><td>ID: esri_editing_currentlyExplicitlyEditingCondition</td></tr>
<tr><td>ID: esri_editing_DelSelFeaturesShortcutCondition</td></tr>
<tr><td>ID: esri_editing_DuplicateVerticalToolActive_condition</td></tr>
<tr><td>ID: esri_editing_EditingCondition</td></tr>
<tr><td>ID: esri_editing_EditingDoesntRequireStartCondition</td></tr>
<tr><td>ID: esri_editing_EditingKGLinkChartCondition</td></tr>
<tr><td>ID: esri_editing_EditingMapCondition</td></tr>
<tr><td>ID: esri_editing_EditingMapOrVideoCondition</td></tr>
<tr><td>ID: esri_editing_EditingMapWithLicensingCondition</td></tr>
<tr><td>ID: esri_editing_EditingParcelFabricMapCondition</td></tr>
<tr><td>ID: esri_editing_EditingPossibleCondition</td></tr>
<tr><td>ID: esri_editing_EditingRequiresStartAndCanStartCondition</td></tr>
<tr><td>ID: esri_editing_EditingRequiresStartCondition</td></tr>
<tr><td>Name: The table is open.<br/>ID: esri_editing_externalTableOpenCondition</td></tr>
<tr><td>ID: esri_editing_FalseCondition</td></tr>
<tr><td>ID: esri_editing_HasEditsCondition</td></tr>
<tr><td>ID: esri_editing_HasParcelFabricAndLicenseCondition</td></tr>
<tr><td>ID: esri_editing_HasParcelFabricCondition</td></tr>
<tr><td>ID: esri_editing_hasParcelRecordAttachmentsCondition</td></tr>
<tr><td>ID: esri_editing_hasRecentlyUsedRecords</td></tr>
<tr><td>ID: esri_editing_HasTableTemplates</td></tr>
<tr><td>ID: esri_editing_HaveTopologySelectionCondition</td></tr>
<tr><td>ID: esri_editing_HighlightingGapsAndOverlapsSettingsCondition</td></tr>
<tr><td>ID: esri_editing_isSliceVisibleCondition</td></tr>
<tr><td>ID: esri_editing_LineSketch_condition</td></tr>
<tr><td>ID: esri_editing_MapCondition</td></tr>
<tr><td>ID: esri_editing_parcel_activeRecordAndCopyToFeaturesSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelFabricFeaturesExtendedSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelFabricFeaturesSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelLinesOrConnectionsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelMinimalPolygonsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelPolygonOrLinesOrPointsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelPolygonOrLinesSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelPolygonsSelectedCondition</td></tr>
<tr><td>ID: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td>ID: esri_editing_PointTemplate_condition</td></tr>
<tr><td>ID: esri_editing_reconcileHasConflicts</td></tr>
<tr><td>ID: esri_editing_rematchLocalSearchCondition</td></tr>
<tr><td>ID: esri_editing_ReviewerHasLicenseCondition</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_AlignParcels</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_AnnoSketches</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_AnnoTextBox</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_CanShowVertices</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_CanStream</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_ConstantZPlane</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_DirectionDirection</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_DirectionDistance</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_DistanceDistance</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_EditVertices</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Fillet</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_FindTextAndFollowOptions</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_FindTextCycle</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_geometryView</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_GridSetOrigin</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_GridSetRotation</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Intersection</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_LineIntersection</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_PushPullTool</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_PushPullTool_Face</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_QuickSelect</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_RegularPolygon</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Rotate</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Scale</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SingleClickMirror</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SketchCircle</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SketchEllipse</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Sketches</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SketchHorizontalAlignedRectangle</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SketchLinesAndPolys</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_SketchRectangle</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Streaming</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_tablePane</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_topologySource_errorInspector</td></tr>
<tr><td>ID: esri_editing_shortcutCondition_Tracing</td></tr>
<tr><td>ID: esri_editing_ShowEditFeatures</td></tr>
<tr><td>ID: esri_editing_ShowTopologyComboCondition</td></tr>
<tr><td>ID: esri_editing_showVertices_condition</td></tr>
<tr><td>ID: esri_editing_sketchHasControlPointsCondition</td></tr>
<tr><td>ID: esri_editing_slice_move_visible_condition</td></tr>
<tr><td>ID: esri_editing_slice_rotate_visible_condition</td></tr>
<tr><td>ID: esri_editing_streamConstructor_condition</td></tr>
<tr><td>ID: esri_editing_streaming_condition</td></tr>
<tr><td>ID: esri_editing_SurfacePickerEnabledCondition</td></tr>
<tr><td>ID: esri_editing_SurfaceZEnabledCondition</td></tr>
<tr><td>Name: The table or external table is open.<br/>ID: esri_editing_tableOpenCondition</td></tr>
<tr><td>Name: The table has attachments<br/>ID: esri_editing_tablePane_AttachmentsCondition</td></tr>
<tr><td>Name: The table has an active field (column.)<br/>ID: esri_editing_tables_activeFieldCondition</td></tr>
<tr><td>Name: The active field in the table can be deleted.<br/>ID: esri_editing_tables_canDeleteFieldCondition</td></tr>
<tr><td>Name: The table can interact with the active map view.<br/>ID: esri_editing_tables_canInteractWithMapViewCondition</td></tr>
<tr><td>Name: The table has a current row.<br/>ID: esri_editing_tables_currentRowCondition</td></tr>
<tr><td>Name: The table has selected rows.<br/>ID: esri_editing_tables_selectedRowsCondition</td></tr>
<tr><td>Name: The table has a spatial source.<br/>ID: esri_editing_tables_spatialCondition</td></tr>
<tr><td>ID: esri_editing_tables_spatialCurrentRowCondition</td></tr>
<tr><td>ID: esri_editing_tables_spatialSelectedRowsCondition</td></tr>
<tr><td>Name: The table has hidden fields<br/>ID: esri_editing_tablesTablePane_hasHiddenFieldsCondition</td></tr>
<tr><td>Name: The table has hidden fields<br/>ID: esri_editing_tablesTablePane_hasReorderedFieldsCondition</td></tr>
<tr><td>Name: The table has an active numeric field (column.)<br/>ID: esri_editing_tablesTablePane_isNumericFieldCondition</td></tr>
<tr><td>Name: The table is showing selected records<br/>ID: esri_editing_tablesTablePane_SelectedRecordsModeCondition</td></tr>
<tr><td>Name: The table is showing all records<br/>ID: esri_editing_tablesTablePane_standaloneTableCondition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesAnnotationPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesAssociationsPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesAttributesPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesBuildersPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesContainmentPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesDimensionPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesFeaturesPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesPreviewPage_condition</td></tr>
<tr><td>ID: esri_editing_templatePropertiesRelationshipsPage_condition</td></tr>
<tr><td>ID: esri_editing_TextEditingInactiveCondition</td></tr>
<tr><td>ID: esri_editing_TOCSelectionValidForRefreshCondition</td></tr>
<tr><td>ID: esri_editing_TopologyCondition</td></tr>
<tr><td>ID: esri_editing_TopologyGDBCondition</td></tr>
<tr><td>ID: esri_editing_TopologyMapCondition</td></tr>
<tr><td>ID: esri_editing_traceConstructor_condition</td></tr>
<tr><td>ID: esri_license_hasStandardLicenseCondition</td></tr>
<tr><td>ID: esri_mapping_activeVersionableDataSourceValidForPost_condition</td></tr>
<tr><td>ID: esri_mapping_activeVersionableDataSourceValidForReconcile_condition</td></tr>
<tr><td>ID: esri_mapping_FeatureLayerRematchAddressesCondition</td></tr>
<tr><td>ID: esri_mapping_TOCSelectionValidForPost_condition</td></tr>
<tr><td>ID: esri_mapping_TOCSelectionValidForReconcile_condition</td></tr>
<tr><td>ID: esri_mapping_TOCSelectionValidForReconcileAndNotFeatureService_condition</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_editing_AttributesDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow16.png"></span></td><td>Name: Attributes<br/>ID: esri_editing_AttributesDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_editing_CogoReaderDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/COGOReader16.png"></span></td><td>Name: COGO Reader<br/>ID: esri_editing_CogoReaderDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_CreateFeaturesDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Create Features<br/>ID: esri_editing_CreateFeaturesDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_editing_EditFeaturesDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow16.png"></span></td><td>Name: Modify Features<br/>ID: esri_editing_EditFeaturesDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_editing_ErrorInspectorDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector16.png"></span></td><td>Name: Error Inspector<br/>ID: esri_editing_ErrorInspectorDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_ManageRecordsDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ManageRecords16.png"></span></td><td>Name: Manage Records<br/>ID: esri_editing_ManageRecordsDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_ManageTemplatesDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOrganizeTemplates16.png"></span></td><td>Name: Manage Templates<br/>ID: esri_editing_ManageTemplatesDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
<tr><td><span title="esri_editing_NewRecordDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelRecord16.png"></span></td><td>Name: Create Record<br/>ID: esri_editing_NewRecordDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_parcelLineageDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LinkChart16.png"></span></td><td>Name: Parcel Lineage<br/>ID: esri_editing_parcelLineageDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td><span title="esri_editing_rematchAddressesDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses16.png"></span></td><td>Name: Rematch Addresses<br/>ID: esri_editing_rematchAddressesDockPane<br/>Condition: esri_mapping_FeatureLayerRematchAddressesCondition</td></tr>
<tr><td><span title="esri_editing_splitAddressReviewDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses16.png"></span></td><td>Name: Split Address Review<br/>ID: esri_editing_splitAddressReviewDockPane</td></tr>
<tr><td><span title="esri_editing_transferParcelWizardDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TransferParcels16.png"></span></td><td>Name: Transfer Parcel<br/>ID: esri_editing_transferParcelWizardDockPane<br/>Condition: esri_mapping_mapPane</td></tr>
<tr><td></td><td>Name: Active Tool<br/>ID: esri_mapping_MapToolDockPane<br/>Condition: esri_mapping_mapPaneOrLayoutPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_EditFeaturesGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td><td>Name: Editor tool gallery<br/>ID: esri_EditFeaturesGallery</td></tr>
<tr><td><span title="esri_editing_ParcelLayersGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddParcelLayer32.png"></span></td><td>Name: Parcel Layers<br/>ID: esri_editing_ParcelLayersGallery<br/>Condition: esri_editing_parcelToolsVisibleCondition</td></tr>
<tr><td><span title="esri_editing_SketchCGATemplatesGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMultipatchCreateRoof32.png"></span></td><td>Name: CGA template gallery<br/>ID: esri_editing_SketchCGATemplatesGallery</td></tr>
<tr><td><span title="esri_EditKnowledgeGraphGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td><td>Name: Knowledge Graph tool gallery<br/>ID: esri_EditKnowledgeGraphGallery</td></tr>
<tr><td><span title="esri_ParcelGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td><td>Name: Parcel tool gallery<br/>ID: esri_ParcelGallery<br/>Condition: esri_editing_EditingCondition</td></tr>
<tr><td><span title="esri_ParcelQualityGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td><td>Name: Parcel tool gallery<br/>ID: esri_ParcelQualityGallery<br/>Condition: esri_editing_EditingCondition</td></tr>
</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_editing_correctionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGroundToGridCorrectionTool16.png"></span></td><td>Name: Corrections<br/>ID: esri_editing_correctionGroup</td></tr>
<tr><td><span title="esri_editing_EditGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow16.png"></span></td><td>Name: Tools<br/>ID: esri_editing_EditGallery</td></tr>
<tr><td><span title="esri_editing_EditKGGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow16.png"></span></td><td>Name: Tools<br/>ID: esri_editing_EditKGGallery</td></tr>
<tr><td><span title="esri_editing_elevationGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingZTemplates16.png"></span></td><td>Name: Elevation<br/>ID: esri_editing_elevationGroup</td></tr>
<tr><td><span title="esri_editing_Entities"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Entities<br/>ID: esri_editing_Entities</td></tr>
<tr><td><span title="esri_editing_externalTable_editingGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_externalTable_editingGroup<br/>Condition: esri_editing_EditingDoesntRequireStartCondition</td></tr>
<tr><td><span title="esri_editing_externalTable_editingGroupEditSession"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_externalTable_editingGroupEditSession<br/>Condition: esri_editing_EditingRequiresStartCondition</td></tr>
<tr><td><span title="esri_editing_externalTable_SelectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected16.png"></span></td><td>Name: Selection<br/>ID: esri_editing_externalTable_SelectionGroup</td></tr>
<tr><td><span title="esri_editing_Features"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Features<br/>ID: esri_editing_Features</td></tr>
<tr><td><span title="esri_editing_linearReferencingEditingGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Editing<br/>ID: esri_editing_linearReferencingEditingGroup</td></tr>
<tr><td><span title="esri_editing_linearReferencingEditsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_linearReferencingEditsGroup<br/>Condition: esri_editing_EditingDoesntRequireStartCondition</td></tr>
<tr><td><span title="esri_editing_Manage"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_Manage<br/>Condition: esri_editing_EditingDoesntRequireStartCondition</td></tr>
<tr><td><span title="esri_editing_ManageEditSession"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_ManageEditSession<br/>Condition: esri_editing_EditingRequiresStartCondition</td></tr>
<tr><td><span title="esri_editing_ManageEditSessionNoTopology"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_ManageEditSessionNoTopology<br/>Condition: esri_editing_EditingRequiresStartCondition</td></tr>
<tr><td><span title="esri_editing_ManageNoTopology"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_ManageNoTopology<br/>Condition: esri_editing_EditingDoesntRequireStartCondition</td></tr>
<tr><td><span title="esri_editing_parcelAlignment"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelAlignSelectedParcels16.png"></span></td><td>Name: Alignment<br/>ID: esri_editing_parcelAlignment</td></tr>
<tr><td><span title="esri_editing_parcelConstructionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Construct<br/>ID: esri_editing_parcelConstructionGroup</td></tr>
<tr><td><span title="esri_editing_parcelEvaluationGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector16.png"></span></td><td>Name: Evaluation<br/>ID: esri_editing_parcelEvaluationGroup</td></tr>
<tr><td><span title="esri_editing_parcelFeaturesGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow16.png"></span></td><td>Name: Features<br/>ID: esri_editing_parcelFeaturesGroup</td></tr>
<tr><td><span title="esri_editing_parcelGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow16.png"></span></td><td>Name: Tools<br/>ID: esri_editing_parcelGallery</td></tr>
<tr><td><span title="esri_editing_parcelGapsAndOverlapsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HighlightGapsAndOverlaps16.png"></span></td><td>Name: Gaps and Overlaps<br/>ID: esri_editing_parcelGapsAndOverlapsGroup</td></tr>
<tr><td><span title="esri_editing_parcelLeastSquaresGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WeightedLeastSquaresAdjustment16.png"></span></td><td>Name: Least Squares<br/>ID: esri_editing_parcelLeastSquaresGroup</td></tr>
<tr><td><span title="esri_editing_parcelManageEditsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo16.png"></span></td><td>Name: Manage Edits<br/>ID: esri_editing_parcelManageEditsGroup</td></tr>
<tr><td><span title="esri_editing_parcelQualityGallery"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow16.png"></span></td><td>Name: Tools<br/>ID: esri_editing_parcelQualityGallery</td></tr>
<tr><td><span title="esri_editing_parcelRecordGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ParcelRecord16.png"></span></td><td>Name: Records<br/>ID: esri_editing_parcelRecordGroup</td></tr>
<tr><td><span title="esri_editing_parcelSelectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_editing_parcelSelectionGroup</td></tr>
<tr><td><span title="esri_editing_selectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool16.png"></span></td><td>Name: Selection<br/>ID: esri_editing_selectionGroup</td></tr>
<tr><td><span title="esri_editing_Snapping"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowListBySnapping16.png"></span></td><td>Name: Snapping<br/>ID: esri_editing_Snapping</td></tr>
<tr><td><span title="esri_editing_tableAppearanceGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAppearance16.png"></span></td><td>Name: Appearance<br/>ID: esri_editing_tableAppearanceGroup</td></tr>
<tr><td><span title="esri_editing_tableExportGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable16.png"></span></td><td>Name: Export<br/>ID: esri_editing_tableExportGroup</td></tr>
<tr><td><span title="esri_editing_tableFieldsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField16.png"></span></td><td>Name: Field<br/>ID: esri_editing_tableFieldsGroup</td></tr>
<tr><td><span title="esri_editing_tableFilterGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFilter16.png"></span></td><td>Name: Filter<br/>ID: esri_editing_tableFilterGroup</td></tr>
<tr><td><span title="esri_editing_tableOutputGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPrint16.png"></span></td><td>Name: Output<br/>ID: esri_editing_tableOutputGroup</td></tr>
<tr><td><span title="esri_editing_tableRelationshipGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoins16.png"></span></td><td>Name: Relationship<br/>ID: esri_editing_tableRelationshipGroup</td></tr>
<tr><td><span title="esri_editing_tableRowGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric16.png"></span></td><td>Name: Row<br/>ID: esri_editing_tableRowGroup</td></tr>
<tr><td><span title="esri_editing_tableSelectionGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected16.png"></span></td><td>Name: Selection<br/>ID: esri_editing_tableSelectionGroup</td></tr>
<tr><td><span title="esri_editing_tableToolsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField16.png"></span></td><td>Name: Tools<br/>ID: esri_editing_tableToolsGroup</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Constraints<br/>ID: esri_editing_AddConstraintsPropertyPage</td></tr>
<tr><td>Name: Annotation<br/>ID: esri_editing_annotationTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesAnnotationPage_condition</td></tr>
<tr><td>Name: Associations<br/>ID: esri_editing_associationsTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesAssociationsPage_condition</td></tr>
<tr><td>Name: Attributes<br/>ID: esri_editing_attributesTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesAttributesPage_condition</td></tr>
<tr><td>Name: Builders<br/>ID: esri_editing_buildersTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesBuildersPage_condition</td></tr>
<tr><td>Name: Containment<br/>ID: esri_editing_containmentTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesContainmentPage_condition</td></tr>
<tr><td>Name: Dimension<br/>ID: esri_editing_dimensionTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesDimensionPage_condition</td></tr>
<tr><td>Name: Features<br/>ID: esri_editing_featuresTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesFeaturesPage_condition</td></tr>
<tr><td>Name: Field Mapping<br/>ID: esri_editing_FieldMappingsPropertyPage</td></tr>
<tr><td>Name: General<br/>ID: esri_editing_generalTemplatePropertyPage</td></tr>
<tr><td>Name: Grid<br/>ID: esri_editing_GridPropertyPage</td></tr>
<tr><td>Name: Vertices and Nodes<br/>ID: esri_editing_NodeRendererPropertyPage</td></tr>
<tr><td>Name: Preview<br/>ID: esri_editing_previewTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesPreviewPage_condition</td></tr>
<tr><td>Name: Relationships<br/>ID: esri_editing_relationshipsTemplatePropertyPage<br/>Condition: esri_editing_templatePropertiesRelationshipsPage_condition</td></tr>
<tr><td>Name: Snapping<br/>ID: esri_editing_SnappingPropertyPage</td></tr>
<tr><td>Name: Tools<br/>ID: esri_editing_toolsTemplatePropertyPage</td></tr>
<tr><td>Name: Topology<br/>ID: esri_editing_TopologyPropertyPage</td></tr>
<tr><td>Name: User Interface<br/>ID: esri_editing_UserInterfacePropertyPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Properties<br/>ID: esri_editing_ActiveTemplate_AttributesContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_ActiveTemplate_GroupTemplateContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_ActiveTemplate_MpModelsContextMenu</td></tr>
<tr><td></td><td>Name: All Tools<br/>ID: esri_editing_AllToolsGroupOrder</td></tr>
<tr><td></td><td>Name: Curvature<br/>ID: esri_editing_annotationCurvatureMenu</td></tr>
<tr><td></td><td>Name: Annotation Edit tool Context Menu<br/>ID: esri_editing_AnnotationEditContextMenu</td></tr>
<tr><td></td><td>Name: Arrange<br/>ID: esri_editing_ArrangeContextMenu</td></tr>
<tr><td></td><td>Name: Associations<br/>ID: esri_editing_Attributes_AssociationContextMenu</td></tr>
<tr><td></td><td>Name: Associations<br/>ID: esri_editing_Attributes_AssociationsNonSpatialContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_Attributes_DeleteAssociationSubMenu</td></tr>
<tr><td></td><td>Name: Feature<br/>ID: esri_editing_Attributes_FeatureContextMenu</td></tr>
<tr><td></td><td>Name: Layer<br/>ID: esri_editing_Attributes_LayerContextMenu</td></tr>
<tr><td></td><td>Name: Feature<br/>ID: esri_editing_Attributes_NonFeatureRowContextMenu</td></tr>
<tr><td></td><td>Name: Set Attributes Pane Playback Speed<br/>ID: esri_editing_Attributes_PlaybackSpeedMenu</td></tr>
<tr><td></td><td>Name: Feature<br/>ID: esri_editing_Attributes_RelatedFeatureContextMenu</td></tr>
<tr><td></td><td>Name: Feature<br/>ID: esri_editing_Attributes_RelatedNonFeatureRowContextMenu</td></tr>
<tr><td></td><td>Name: Relationship<br/>ID: esri_editing_Attributes_RelationshipLayerContextMenu</td></tr>
<tr><td></td><td>Name: Relationship<br/>ID: esri_editing_Attributes_RelationshipNotInMapContextMenu</td></tr>
<tr><td></td><td>Name: Relationship<br/>ID: esri_editing_Attributes_RelationshipStandaloneTableContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_Attributes_RemoveRelationshipSubMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_editing_Attributes_SimpleSelectionContextMenu</td></tr>
<tr><td></td><td>Name: Standalone Table<br/>ID: esri_editing_Attributes_TableContextMenu</td></tr>
<tr><td></td><td>Name: Attribute Transfer Menu<br/>ID: esri_editing_attributeTransferContextMenu</td></tr>
<tr><td></td><td>Name: Geodatabase Feature Validation Options<br/>ID: esri_editing_burgerMenu_geodatabaseFeatureValidationSource_errorInspector</td></tr>
<tr><td></td><td>Name: Topology Options<br/>ID: esri_editing_burgerMenu_topologySource_errorInspector</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_CFW_FeatureTemplateContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_CFW_GroupTemplateContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_CFW_MpModelSelectorContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_CFW_TemplateFolderContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_CFW_TemplateFolderRootContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_CFW_TemplateWithinFolderContextMenu</td></tr>
<tr><td></td><td>Name: Change Segment<br/>ID: esri_editing_ChangeSegmentMenu</td></tr>
<tr><td></td><td>Name: Circle Sketch Context Menu<br/>ID: esri_editing_CircleToolContextMenu</td></tr>
<tr><td></td><td>Name: Cogo Reader<br/>ID: esri_editing_cogoReaderMenu</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_data</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_data_subtypeGroupLayer</td></tr>
<tr><td></td><td>Name: Default Tools<br/>ID: esri_editing_DefaultTools</td></tr>
<tr><td></td><td>Name: Define Line Portion Context Menu<br/>ID: esri_editing_defineLinePortionContextMenu</td></tr>
<tr><td></td><td>Name: Dimension Edit tool Context Menu<br/>ID: esri_editing_DimensionEditContextMenu</td></tr>
<tr><td></td><td>Name: Dimension Sketch Context Menu<br/>ID: esri_editing_DimensionSketchContextMenu</td></tr>
<tr><td></td><td>Name: Direction-Direction Constructor Context Menu<br/>ID: esri_editing_DirectionDirectionContextMenu</td></tr>
<tr><td></td><td>Name: Direction-Distance Constructor Context Menu<br/>ID: esri_editing_DirectionDistanceContextMenu</td></tr>
<tr><td></td><td>Name: Distance-Distance Constructor Context Menu<br/>ID: esri_editing_DistanceDistanceContextMenu</td></tr>
<tr><td></td><td>Name: Edit Commands<br/>ID: esri_editing_EFW_CommandsMenu</td></tr>
<tr><td></td><td>Name: Rectangle/Ellipse Sketch Context Menu<br/>ID: esri_editing_EllipseToolContextMenu</td></tr>
<tr><td></td><td>Name: Cell<br/>ID: esri_editing_errorInspectorCellContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_errorInspectorRowContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_errorInspectorRowContextMenu_gaitFeatureValidationSource</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_errorInspectorRowContextMenu_geodatabaseFeatureValidationSource</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_errorInspectorRowContextMenu_topologySource</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_errorInspectorRowContextMenu_unplacedAnnotationSource</td></tr>
<tr><td></td><td>Name: Row<br/>ID: esri_editing_externalTableAllRowContextMenu</td></tr>
<tr><td></td><td>Name: Table Menu<br/>ID: esri_editing_externalTableBurgerMenu</td></tr>
<tr><td></td><td>Name: Cell<br/>ID: esri_editing_externalTableCellContextMenu</td></tr>
<tr><td></td><td>Name: Row<br/>ID: esri_editing_externalTableSelectedRowContextMenu</td></tr>
<tr><td></td><td>Name: Editing Options<br/>ID: esri_editing_FavoriteCommandsBurgerMenu</td></tr>
<tr><td></td><td>Name: Follow<br/>ID: esri_editing_FollowFeatureMenu</td></tr>
<tr><td></td><td>Name: Grid<br/>ID: esri_editing_GridContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvControlPointContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvPartAndControlPointContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvPartAndVertexContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvPartAndVertexContextMenu_ControlPointsDisabled</td></tr>
<tr><td></td><td>Name: Part<br/>ID: esri_editing_gvPartContextMenu</td></tr>
<tr><td></td><td>Name: Part<br/>ID: esri_editing_gvPartHeaderContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvVertexContextMenu</td></tr>
<tr><td></td><td>Name: Vertex<br/>ID: esri_editing_gvVertexContextMenu_ControlPointsDisabled</td></tr>
<tr><td></td><td>Name: Horizontal Aligned Rectangle Sketch Context Menu<br/>ID: esri_editing_HorizontalAlignedRectangleToolContextMenu</td></tr>
<tr><td></td><td>Name: Intersection Constructor Context Menu<br/>ID: esri_editing_IntersectionContextMenu</td></tr>
<tr><td></td><td>Name: Sketch Context Menu (Multiaptch)<br/>ID: esri_editing_menu_PushPullTool</td></tr>
<tr><td></td><td>Name: Sketch Context Menu (Multipatch face)<br/>ID: esri_editing_menu_PushPullTool_Face</td></tr>
<tr><td></td><td>Name: Sketch Context Menu (Multipatch)<br/>ID: esri_editing_menu_PushPullTool_Modify</td></tr>
<tr><td></td><td>Name: Sketch Context Menu (Sketch)<br/>ID: esri_editing_menu_PushPullTool_Sketch</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_MFT_FeatureTemplateContextMenu</td></tr>
<tr><td></td><td>Name: Properties<br/>ID: esri_editing_MFT_GroupTemplateContextMenu</td></tr>
<tr><td></td><td>Name: Group Layer<br/>ID: esri_editing_MFT_LayerContainerContextMenu</td></tr>
<tr><td></td><td>Name: Layer<br/>ID: esri_editing_MFT_LayerContextMenu</td></tr>
<tr><td></td><td>Name: Map<br/>ID: esri_editing_MFT_MapContextMenu</td></tr>
<tr><td><span title="esri_editing_MFT_Menu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNew32.png"></span></td><td>Name: New<br/>ID: esri_editing_MFT_Menu</td></tr>
<tr><td></td><td>Name: Table<br/>ID: esri_editing_MFT_StandaloneTableContextMenu</td></tr>
<tr><td></td><td>Name: Midpoint Sketch Context Menu<br/>ID: esri_editing_MidpointSketchContextMenu</td></tr>
<tr><td></td><td>Name: Multipatch Sketch Context Menu<br/>ID: esri_editing_MultipatchSketchContextMenu</td></tr>
<tr><td></td><td>Name: Multipoint Sketch Context Menu<br/>ID: esri_editing_MultipointSketchContextMenu</td></tr>
<tr><td><span title="esri_editing_NudgeMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementNudgeDown32.png"></span></td><td>Name: Nudge<br/>ID: esri_editing_NudgeMenu</td></tr>
<tr><td></td><td>Name: Parcel HUD<br/>ID: esri_editing_ParcelHUDActiveRecordContextMenu</td></tr>
<tr><td></td><td>Name: Parcel Lineage<br/>ID: esri_editing_parcelLineageMenu</td></tr>
<tr><td></td><td>Name: Mange Records<br/>ID: esri_editing_ParcelManageRecordsPaneContextMenu</td></tr>
<tr><td></td><td>Name: Part<br/>ID: esri_editing_PartMenu</td></tr>
<tr><td></td><td>Name: Point Sketch Context Menu<br/>ID: esri_editing_PointSketchContextMenu</td></tr>
<tr><td></td><td>Name: Point Sketch Context Menu for AnnotationTemplate<br/>ID: esri_editing_PointSketchContextMenuAnnotation</td></tr>
<tr><td></td><td>Name: Point Sketch Context Menu for AnnotationTemplate<br/>ID: esri_editing_PointSketchContextMenuAnnotationOptions</td></tr>
<tr><td></td><td>Name: Point Sketch Context Menu for Fillet<br/>ID: esri_editing_PointSketchContextMenuFillet</td></tr>
<tr><td></td><td>Name: Point with Rotation Context Menu<br/>ID: esri_editing_PointWithRotationContextMenu</td></tr>
<tr><td></td><td>Name: Rectangle/Ellipse Sketch Context Menu<br/>ID: esri_editing_RectangleToolContextMenu</td></tr>
<tr><td></td><td>Name: Regular Polygon Sketch Context Menu<br/>ID: esri_editing_RegularPolygonContextMenu</td></tr>
<tr><td></td><td>Name: RematchAddress<br/>ID: esri_editing_rematchAddressContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_RematchCandidateContextMenu</td></tr>
<tr><td></td><td>Name: Predefined Queries<br/>ID: esri_editing_rematchQueriesMenu</td></tr>
<tr><td></td><td>Name: M Value<br/>ID: esri_editing_routeEditContextMenu</td></tr>
<tr><td></td><td>Name: Segment Sketch Context Menu<br/>ID: esri_editing_SegmentSketchContextMenu</td></tr>
<tr><td></td><td>Name: Line/Polygon Sketch Context Menu<br/>ID: esri_editing_SketchContextMenu</td></tr>
<tr><td></td><td>Name: Line Sketch Context Menu for Annotation Template<br/>ID: esri_editing_SketchContextMenuAnnotation</td></tr>
<tr><td></td><td>Name: Snap To Feature<br/>ID: esri_editing_SnapToFeatureContextMenu</td></tr>
<tr><td></td><td>ID: esri_editing_SplitAddressContextMenu</td></tr>
<tr><td></td><td>Name: Predefined Queries<br/>ID: esri_editing_SplitAddressQueriesMenu</td></tr>
<tr><td></td><td>Name: Selection<br/>ID: esri_editing_SplitbyFeature_SimpleSelectionContextMenu</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_standalonetable_data_menu</td></tr>
<tr><td></td><td>Name: Line Streaming Sketch Context Menu<br/>ID: esri_editing_StreamingLineSketchContextMenu</td></tr>
<tr><td></td><td>Name: Polygon Streaming Sketch Context Menu<br/>ID: esri_editing_StreamingPolygonSketchContextMenu</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_subtypegrouptable_data_menu</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_subtypevaluelayer_data_menu</td></tr>
<tr><td></td><td>Name: Data<br/>ID: esri_editing_subtypevaluetable_data_menu</td></tr>
<tr><td></td><td>Name: Editing Options<br/>ID: esri_editing_SystemCommandsBurgerMenu</td></tr>
<tr><td></td><td>Name: Row<br/>ID: esri_editing_tableAllRowContextMenu</td></tr>
<tr><td></td><td>Name: Table Burger Menu<br/>ID: esri_editing_tableBurgerMenu</td></tr>
<tr><td></td><td>Name: Cell<br/>ID: esri_editing_tableCellContextMenu</td></tr>
<tr><td></td><td>Name: Column<br/>ID: esri_editing_tableColumnContextMenu</td></tr>
<tr><td></td><td>Name: Contingent Values<br/>ID: esri_editing_tableContingentValuesMenu</td></tr>
<tr><td><span title="esri_editing_tableJoinsMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoins32.png"></span></td><td>Name: Joins<br/>ID: esri_editing_tableJoinsMenu</td></tr>
<tr><td></td><td>Name: Joins and Relates<br/>ID: esri_editing_tableJoinsRelatesMenu</td></tr>
<tr><td><span title="esri_editing_tableRelatesMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelates32.png"></span></td><td>Name: Relates<br/>ID: esri_editing_tableRelatesMenu</td></tr>
<tr><td></td><td>Name: Row<br/>ID: esri_editing_tableSelectedRowContextMenu</td></tr>
<tr><td><span title="esri_editing_tableSelectionMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect32.png"></span></td><td>Name: Select/Deselect<br/>ID: esri_editing_tableSelectionMenu</td></tr>
<tr><td><span title="esri_editing_tableSortMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSort32.png"></span></td><td>Name: Sort<br/>ID: esri_editing_tableSortMenu</td></tr>
<tr><td></td><td>Name: Template Tool Context Menu<br/>ID: esri_editing_TemplateToolContextMenu</td></tr>
<tr><td></td><td>Name: Three Point Circle Sketch Context Menu<br/>ID: esri_editing_ThreePointCircleSketchContextMenu</td></tr>
<tr><td></td><td>Name: Alignment<br/>ID: esri_editing_toolGroupAlignment</td></tr>
<tr><td></td><td>Name: Attributes<br/>ID: esri_editing_toolGroupAttributes</td></tr>
<tr><td></td><td>Name: COGO<br/>ID: esri_editing_toolGroupCogo</td></tr>
<tr><td></td><td>Name: Construct<br/>ID: esri_editing_toolGroupConstruct</td></tr>
<tr><td></td><td>Name: Divide<br/>ID: esri_editing_toolGroupDivide</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupFavorites2d</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupFavorites3d</td></tr>
<tr><td></td><td>Name: Tools<br/>ID: esri_editing_toolGroupKnowledgeGraph</td></tr>
<tr><td></td><td>Name: Parcel<br/>ID: esri_editing_toolGroupParcel</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupParcelFavorites2d</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupParcelFavorites3d</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupParcelQualityFavorites2d</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_editing_toolGroupParcelQualityFavorites3d</td></tr>
<tr><td></td><td>Name: Reshape<br/>ID: esri_editing_toolGroupReshape</td></tr>
<tr><td></td><td>Name: Route<br/>ID: esri_editing_toolGroupRoute</td></tr>
<tr><td></td><td>Name: Validate<br/>ID: esri_editing_toolGroupValidate</td></tr>
<tr><td></td><td>Name: Fix Tool<br/>ID: esri_editing_topology_FixToolContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Boundary Must be Covered By<br/>ID: esri_editing_topology_RuleAreaAreaBoundaryCoveredByLineContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Cover Each Other<br/>ID: esri_editing_topology_RuleAreaAreaCoverEachOtherContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Area Boundary Must Be Covered By Boundary Of<br/>ID: esri_editing_topology_RuleAreaBoundaryCoveredByAreaBoundaryContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Contains One Point<br/>ID: esri_editing_topology_RuleAreaContainOnePointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Contains Point<br/>ID: esri_editing_topology_RuleAreaContainPointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Covered By Feature Class Of<br/>ID: esri_editing_topology_RuleAreaCoveredByAreaClassContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Covered By<br/>ID: esri_editing_topology_RuleAreaCoveredByAreaContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Have Gaps<br/>ID: esri_editing_topology_RuleAreaNoGapsContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Overlap With<br/>ID: esri_editing_topology_RuleAreaNoOverlapAreaContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Overlap<br/>ID: esri_editing_topology_RuleAreaNoOverlapContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Larger Than Cluster Tolerance<br/>ID: esri_editing_topology_RuleFeatureLargerThanClusterToleranceContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Covered By Boundary Of<br/>ID: esri_editing_topology_RuleLineCoveredByAreaBoundaryOfContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Covered By Feature Class Of<br/>ID: esri_editing_topology_RuleLineCoveredByLineClassContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Endpoint Must Be Covered By<br/>ID: esri_editing_topology_RuleLineEndpointCoveredByPointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Inside<br/>ID: esri_editing_topology_RuleLineInsideAreaContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Have Dangles<br/>ID: esri_editing_topology_RuleLineNoDanglesContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect<br/>ID: esri_editing_topology_RuleLineNoIntersectionContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect With<br/>ID: esri_editing_topology_RuleLineNoIntersectLineContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior (Line)<br/>ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouch_LineErrorContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior (Point)<br/>ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouch_PointErrorContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior<br/>ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouchContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior With<br/>ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouchLineContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Single Part<br/>ID: esri_editing_topology_RuleLineNoMultipartContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Overlap<br/>ID: esri_editing_topology_RuleLineNoOverlapContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Overlap With<br/>ID: esri_editing_topology_RuleLineNoOverlapLineContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Have Pseudo Nodes<br/>ID: esri_editing_topology_RuleLineNoPseudosContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Self-Intersect (Point)<br/>ID: esri_editing_topology_RuleLineNoSelfIntersect_PointErrorContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Self-Intersect<br/>ID: esri_editing_topology_RuleLineNoSelfIntersectContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Not Self-Overlap<br/>ID: esri_editing_topology_RuleLineNoSelfOverlapContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Point Must Coincide With<br/>ID: esri_editing_topology_RulePointCoincidePointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Covered By Boundary Of<br/>ID: esri_editing_topology_RulePointCoveredByAreaBoundaryContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Point Must Be Covered By Endpoint Of<br/>ID: esri_editing_topology_RulePointCoveredByEndPointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Point Must Be Covered By Line<br/>ID: esri_editing_topology_RulePointCoveredByLineContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Point Must Be Disjoint<br/>ID: esri_editing_topology_RulePointDisjointContextMenu</td></tr>
<tr><td></td><td>Name: Editing GDB Topology Error Must Be Properly Inside<br/>ID: esri_editing_topology_RulePointProperlyInsideAreaContextMenu</td></tr>
<tr><td></td><td>Name: Topology Tool Context menu<br/>ID: esri_editing_TopologyToolContextMenu</td></tr>
<tr><td></td><td>Name: Line Tracing Sketch Context Menu<br/>ID: esri_editing_TracingLineSketchContextMenu</td></tr>
<tr><td></td><td>Name: Polygon Tracing Sketch Context Menu<br/>ID: esri_editing_TracingPolygonSketchContextMenu</td></tr>
<tr><td></td><td>Name: Traverse<br/>ID: esri_editing_traverseMenu</td></tr>
<tr><td></td><td>Name: Traverse Operations<br/>ID: esri_editing_traverseRowContextMenu</td></tr>
<tr><td></td><td>Name: Vertex Sketch Context Menu<br/>ID: esri_editing_VertexSketchContextMenu</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_editing_Attributes_AnnotationToolbar</td></tr>
<tr><td>ID: esri_editing_Attributes_Toolbar</td></tr>
<tr><td>ID: esri_editing_CreatePointsToolbar</td></tr>
<tr><td>ID: esri_editing_CurveAnnoSketchToolbar</td></tr>
<tr><td>ID: esri_editing_DefineLinePortionContextToolbar</td></tr>
<tr><td>ID: esri_editing_DefineLinePortionSketchToolbar</td></tr>
<tr><td>ID: esri_editing_DimensionEditToolbar</td></tr>
<tr><td>ID: esri_editing_FollowFeatureTextEditToolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Annotation_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Dimensions_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Lines_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Multipatches_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_MultiPoints_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Points_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Polygons_Toolbar</td></tr>
<tr><td>ID: esri_editing_GeometryInspector_Sketch_Toolbar</td></tr>
<tr><td>ID: esri_editing_GridToolbar</td></tr>
<tr><td>ID: esri_editing_LineCircleToolbar</td></tr>
<tr><td>ID: esri_editing_ManageTemplatesToolbar</td></tr>
<tr><td>ID: esri_editing_ModifyEdgeSketchToolbar</td></tr>
<tr><td>ID: esri_editing_MoveEdgeToolbar</td></tr>
<tr><td>ID: esri_editing_MoveToolbar</td></tr>
<tr><td>ID: esri_editing_MultipointContextToolbar</td></tr>
<tr><td>ID: esri_editing_PolygonCircleToolbar</td></tr>
<tr><td>ID: esri_editing_PresetPreviewToolbar</td></tr>
<tr><td>ID: esri_editing_Raster_Attributes_Toolbar</td></tr>
<tr><td>ID: esri_editing_RectangleToolbar</td></tr>
<tr><td>ID: esri_editing_RegularPolygonToolbar</td></tr>
<tr><td>ID: esri_editing_SegmentSketchContextToolbar</td></tr>
<tr><td>ID: esri_editing_SegmentSketchFinishClearContextToolbar</td></tr>
<tr><td>ID: esri_editing_SketchToolbar</td></tr>
<tr><td>ID: esri_editing_StraightAnnoSketchToolbar</td></tr>
<tr><td>ID: esri_editing_TextEditToolbar</td></tr>
<tr><td>ID: esri_editing_toolbar_CreateParcelLinksToolbar</td></tr>
<tr><td>ID: esri_editing_toolbar_OffsetTool</td></tr>
<tr><td>ID: esri_editing_toolbar_PushPullTool</td></tr>
<tr><td>ID: esri_editing_toolbar_SliceMultipatchTool</td></tr>
<tr><td>ID: esri_editing_toolbar_TexturingTool</td></tr>
</table>

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Editing<br/>ID: esri_editing_EditingModule</td></tr>
<tr><td>ID: esri_editing_EditingModule_loader</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Arc Constructors<br/>ID: esri_editing_ArcConstructorPalette</td></tr>
<tr><td>Name: Select Vertices<br/>ID: esri_editing_EditVerticesNormalMenu</td></tr>
<tr><td>Name: Line Palette<br/>ID: esri_editing_LinePalette</td></tr>
<tr><td>ID: esri_editing_LinkChartButtonPalette</td></tr>
<tr><td>Name: Point Palette<br/>ID: esri_editing_PointPalette</td></tr>
<tr><td>ID: esri_editing_ReplacePolygonPalette</td></tr>
<tr><td>Name: Tracing Constructors<br/>ID: esri_editing_TraceConstructorPalette</td></tr>
<tr><td>Name: Select Vertices<br/>ID: esri_editing_VertexEditModeMenu</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Sketch<br/>ID: esri_editing_createParcelLinksToolPalette</td></tr>
<tr><td>ID: esri_editing_LinkChartToolPalette</td></tr>
<tr><td>Name: Sketch<br/>ID: esri_editing_offsetLineToolPalette</td></tr>
<tr><td>Name: Build<br/>ID: esri_editing_parcelBuildPalette</td></tr>
<tr><td>Name: Select<br/>ID: esri_editing_selectToolPalette</td></tr>
<tr><td>Name: Validate Topology<br/>ID: esri_editing_ValidateSplitPallete<br/>Condition: esri_editing_MapCondition</td></tr>
</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_editing_externalTable_Pane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFromSource16.png"></span></td><td>Name: Table<br/>ID: esri_editing_externalTable_Pane</td></tr>
<tr><td><span title="esri_editing_tablePane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen16.png"></span></td><td>Name: Table<br/>ID: esri_editing_tablePane</td></tr>
<tr><td><span title="esri_editing_versionConflictsPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionConflictsWindow16.png"></span></td><td>Name: Conflicts<br/>ID: esri_editing_versionConflictsPane</td></tr>
<tr><td><span title="esri_editing_versionDifferencesPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChanges16.png"></span></td><td>Name: Differences<br/>ID: esri_editing_versionDifferencesPane</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Editor Settings<br/>ID: esri_editing_settingsPropertySheet</td></tr>
<tr><td>Name: Feature Template Properties<br/>ID: esri_editing_templatePropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Align<br/>ID: esri_editing_alignParcelsSplitButton<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td>Name: Play<br/>ID: esri_editing_Attributes_TogglePlayWithSpeeds<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td>Name: Choose how to add Z<br/>ID: esri_editing_ElevationModeSplitButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td>Name: Ground To Grid<br/>ID: esri_editing_GroundToGridSplitButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td>Name: Highlight<br/>ID: esri_editing_HighlightGapsAndOverlapsSplitButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td>Name: Select and Move<br/>ID: esri_editing_LinkChartSplitButton<br/>Condition: esri_editing_mapCondition</td></tr>
<tr><td>Name: Manage Record<br/>ID: esri_editing_manageRecordSplitButton<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td>Name: CGA template<br/>ID: esri_editing_SketchCGATemplatesSplitButton</td></tr>
<tr><td>Name: History<br/>ID: esri_editing_updateParcelHistorySplitButton<br/>Condition: esri_editing_EditingMapCondition</td></tr>
<tr><td>Name: Disconnect<br/>ID: esri_editing_UtilityDisconnectSplitButton<br/>Condition: esri_editing_MapCondition</td></tr>
<tr><td>Name: Disconnect<br/>ID: esri_editing_UtilityDisconnectSplitButton2<br/>Condition: esri_editing_MapCondition</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_editing_externalTable_selectSubGroup2</td></tr>
<tr><td>ID: esri_editing_FeaturesSubGroup</td></tr>
<tr><td>ID: esri_editing_layerVersioningManageEditsSubgroup</td></tr>
<tr><td>ID: esri_editing_layerVersioningSubgroup1</td></tr>
<tr><td>ID: esri_editing_layerVersioningSubgroup2</td></tr>
<tr><td>ID: esri_editing_parcelAlignmentSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelConstructionSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelEvaluationSubGroup1</td></tr>
<tr><td>ID: esri_editing_parcelEvaluationSubGroup2</td></tr>
<tr><td>ID: esri_editing_parcelFeaturesSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelGapsAndOverlapsSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelLeastSquaresSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelManageEditsSubGroup</td></tr>
<tr><td>ID: esri_editing_parcelRecordGroup1</td></tr>
<tr><td>ID: esri_editing_parcelRecordGroup2</td></tr>
<tr><td>ID: esri_editing_parcelSelectionSubGroup1</td></tr>
<tr><td>ID: esri_editing_parcelSelectionSubGroup2</td></tr>
<tr><td>ID: esri_editing_table_appearanceSubGroup</td></tr>
<tr><td>ID: esri_editing_table_exportSubGroup</td></tr>
<tr><td>ID: esri_editing_table_fieldsSubGroup1</td></tr>
<tr><td>ID: esri_editing_table_fieldsSubGroup2</td></tr>
<tr><td>ID: esri_editing_table_filterSubGroup</td></tr>
<tr><td>ID: esri_editing_table_outputSubGroup</td></tr>
<tr><td>ID: esri_editing_table_relationshipSubGroup</td></tr>
<tr><td>ID: esri_editing_table_rowSubGroup</td></tr>
<tr><td>ID: esri_editing_table_selectSubGroup1</td></tr>
<tr><td>ID: esri_editing_table_selectSubGroup2</td></tr>
<tr><td>ID: esri_editing_table_toolsSubGroup</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Parcels<br/>ID: esri_parcelfabric_CoreTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Edit<br/>ID: esri_editing_EditingKGTab<br/>Condition: esri_editing_EditingKGLinkChartCondition</td></tr>
<tr><td>Name: Edit<br/>ID: esri_editing_EditingTab<br/>Condition: esri_editing_EditingCondition</td></tr>
<tr><td>Name: Table<br/>ID: esri_editing_externalTable_homeTab<br/>Condition: esri_editing_externalTable_Pane</td></tr>
<tr><td>Name: Quality<br/>ID: esri_editing_parcelQualityTab<br/>Condition: esri_editing_HasParcelFabricCondition</td></tr>
<tr><td>Name: Parcel Record Workflows<br/>ID: esri_editing_parcelRecordsTab<br/>Condition: esri_editing_HasParcelFabricCondition</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_editing_MFT_ToolBar</td></tr>
</table>



Click this link to view [Editing.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/Editing.daml.xml).

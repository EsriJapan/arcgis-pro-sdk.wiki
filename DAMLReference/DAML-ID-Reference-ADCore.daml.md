```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/18/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```


Click this link to view [ADCore.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/ADCore.daml.xml).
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

<tr><td><span title="esri_addFavoriteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd16.png"></span></td><td>Name: Add To My Favorites<br/>ID: esri_addFavoriteButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_addProjectItemToNewProjectsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddProjectFavorite32.png"></span></td><td>Name: Add To All New Projects<br/>ID: esri_addProjectItemToNewProjectsButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td><span title="esri_core_addToProject"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add To Project<br/>ID: esri_core_addToProject</td></tr>
<tr><td></td><td>Name: Catalog Browsing Options<br/>ID: esri_core_catalogBrowsing_openBackstageOptionsButton</td></tr>
<tr><td></td><td>Name: Change Active Pane<br/>ID: esri_core_changePane</td></tr>
<tr><td></td><td>Name: Change Active View<br/>ID: esri_core_changeView</td></tr>
<tr><td></td><td>Name: Close Active View<br/>ID: esri_core_closeView</td></tr>
<tr><td><span title="esri_core_communityBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProGeoNetColor32.png"></span></td><td>Name: Esri Community<br/>ID: esri_core_communityBtn</td></tr>
<tr><td></td><td>Name: Device Location Options<br/>ID: esri_core_deviceLocation_openBackstageOptionsButton</td></tr>
<tr><td><span title="esri_core_duplicateButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DuplicateItem32.png"></span></td><td>Name: Duplicate<br/>ID: esri_core_duplicateButton</td></tr>
<tr><td><span title="esri_core_editCopyButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td><td>Name: Copy<br/>ID: esri_core_editCopyButton</td></tr>
<tr><td><span title="esri_core_editCopyPaths"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CopyPath32.png"></span></td><td>Name: Copy Path<br/>ID: esri_core_editCopyPaths</td></tr>
<tr><td><span title="esri_core_editCutButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td><td>Name: Cut<br/>ID: esri_core_editCutButton</td></tr>
<tr><td><span title="esri_core_editDeleteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDiscard32.png"></span></td><td>Name: Delete<br/>ID: esri_core_editDeleteButton</td></tr>
<tr><td><span title="esri_core_editPasteButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste<br/>ID: esri_core_editPasteButton</td></tr>
<tr><td><span title="esri_core_editPasteSpecialButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td><td>Name: Paste Special<br/>ID: esri_core_editPasteSpecialButton</td></tr>
<tr><td><span title="esri_core_exitApplicationButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Close16.png"></span></td><td>Name: Exit<br/>ID: esri_core_exitApplicationButton</td></tr>
<tr><td></td><td>Name: Export<br/>ID: esri_core_exportContext</td></tr>
<tr><td><span title="esri_core_globalToolbarsBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GlobalToolbar32.png"></span></td><td>Name: Global Toolbars<br/>ID: esri_core_globalToolbarsBtn</td></tr>
<tr><td><span title="esri_core_groupContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Group<br/>ID: esri_core_groupContext</td></tr>
<tr><td><span title="esri_core_HideItemTooltips"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CatalogPopUpDisable32.png"></span></td><td>Name: Hide Pop-ups<br/>ID: esri_core_HideItemTooltips</td></tr>
<tr><td><span title="esri_core_languageBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Language Settings...<br/>ID: esri_core_languageBtn</td></tr>
<tr><td><span title="esri_core_learningBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISLearnColor32.png"></span></td><td>Name: Learning Resources<br/>ID: esri_core_learningBtn</td></tr>
<tr><td></td><td>Name: Metadata Options<br/>ID: esri_core_metadata_openBackstageOptionsButton</td></tr>
<tr><td></td><td>Name: Minimize the Ribbon<br/>ID: esri_core_minimizeRibbon</td></tr>
<tr><td><span title="esri_core_monitorBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DiagnosticsMonitor32.png"></span></td><td>Name: Diagnostic Monitor<br/>ID: esri_core_monitorBtn</td></tr>
<tr><td><span title="esri_core_monitorBtn_shortcut"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DiagnosticsMonitor32.png"></span></td><td>Name: Diagnostic Monitor<br/>ID: esri_core_monitorBtn_shortcut</td></tr>
<tr><td><span title="esri_core_newFolderButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderNew32.png"></span></td><td>Name: Folder<br/>ID: esri_core_newFolderButton</td></tr>
<tr><td><span title="esri_core_newProjectButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectNew16.png"></span></td><td>Name: New Project<br/>ID: esri_core_newProjectButton</td></tr>
<tr><td></td><td>Name: Notification<br/>ID: esri_core_notificationButton</td></tr>
<tr><td></td><td>Name: Offline Help<br/>ID: esri_core_offlineHelpBtn</td></tr>
<tr><td><span title="esri_core_oneDriveFileStatus"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OneDriveStatusLog32.png"></span></td><td>Name: Protected Access<br/>ID: esri_core_oneDriveFileStatus<br/>Condition: esri_oauth_onedrive_integration_enabled</td></tr>
<tr><td></td><td>Name: Online Help<br/>ID: esri_core_onlineHelpBtn</td></tr>
<tr><td><span title="esri_core_openButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/launch32.png"></span></td><td>Name: Open<br/>ID: esri_core_openButton</td></tr>
<tr><td><span title="esri_core_openFileLocation"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Show In File Explorer<br/>ID: esri_core_openFileLocation</td></tr>
<tr><td><span title="esri_core_openProjectButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState32.png"></span></td><td>Name: Open Project<br/>ID: esri_core_openProjectButton</td></tr>
<tr><td></td><td>Name: Pane Options<br/>ID: esri_core_paneOptions</td></tr>
<tr><td><span title="esri_core_previewCaptureThumbnail"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td><td>Name: Create<br/>ID: esri_core_previewCaptureThumbnail<br/>Condition: esri_core_previewCaptureThumbnail_condition</td></tr>
<tr><td><span title="esri_core_previewClearBasemap"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericReset16.png"></span></td><td>Name: Reset Basemap<br/>ID: esri_core_previewClearBasemap</td></tr>
<tr><td><span title="esri_core_previewFixedZoomInButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td><td>Name: Fixed Zoom In<br/>ID: esri_core_previewFixedZoomInButton</td></tr>
<tr><td><span title="esri_core_previewFixedZoomOutButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td><td>Name: Fixed Zoom Out<br/>ID: esri_core_previewFixedZoomOutButton</td></tr>
<tr><td><span title="esri_core_previewNextExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td><td>Name: Next Extent<br/>ID: esri_core_previewNextExtentButton</td></tr>
<tr><td><span title="esri_core_previewPrevExtentButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td><td>Name: Previous Extent<br/>ID: esri_core_previewPrevExtentButton</td></tr>
<tr><td><span title="esri_core_previewZoomFullButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td><td>Name: Zoom Full Extent<br/>ID: esri_core_previewZoomFullButton</td></tr>
<tr><td><span title="esri_core_previewZoomToSelectionButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td><td>Name: Zoom To Selection<br/>ID: esri_core_previewZoomToSelectionButton<br/>Condition: esri_core_previewZoomToSelectionButton</td></tr>
<tr><td></td><td>Name: Print<br/>ID: esri_core_printContext</td></tr>
<tr><td><span title="esri_core_projectDetailsView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddList32.png"></span></td><td>Name: Columns<br/>ID: esri_core_projectDetailsView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_projectTilesView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td><td>Name: Tiles<br/>ID: esri_core_projectTilesView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_projectViewClearSort"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Catalog Sort<br/>ID: esri_core_projectViewClearSort<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_projectViewLayoutCheckBoxOpen"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HideDetailsPanel32.png"></span></td><td>Name: Details Panel<br/>ID: esri_core_projectViewLayoutCheckBoxOpen<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_qatBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/QuickAccessToolbar32.png"></span></td><td>Name: Quick Access Toolbar<br/>ID: esri_core_qatBtn</td></tr>
<tr><td><span title="esri_core_redoButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td><td>Name: Redo<br/>ID: esri_core_redoButton</td></tr>
<tr><td><span title="esri_core_redoButtonAlt"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td><td>Name: Redo<br/>ID: esri_core_redoButtonAlt</td></tr>
<tr><td><span title="esri_core_refresh"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td><td>Name: Refresh<br/>ID: esri_core_refresh</td></tr>
<tr><td><span title="esri_core_Remove"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove<br/>ID: esri_core_Remove</td></tr>
<tr><td><span title="esri_core_remove_alias"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td><td>Name: Remove Alias<br/>ID: esri_core_remove_alias</td></tr>
<tr><td><span title="esri_core_removeFromProject"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td><td>Name: Remove From Project<br/>ID: esri_core_removeFromProject</td></tr>
<tr><td><span title="esri_core_rename"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Rename32.png"></span></td><td>Name: Rename<br/>ID: esri_core_rename</td></tr>
<tr><td><span title="esri_core_rename_alias"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td><td>Name: Change Alias<br/>ID: esri_core_rename_alias</td></tr>
<tr><td><span title="esri_core_repairProjectItem"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ProjectRepair32.png"></span></td><td>Name: Repair<br/>ID: esri_core_repairProjectItem</td></tr>
<tr><td><span title="esri_core_ribbonBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CustomizeRibbon32.png"></span></td><td>Name: Ribbon<br/>ID: esri_core_ribbonBtn</td></tr>
<tr><td><span title="esri_core_saveProjectAsButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSaveAs32.png"></span></td><td>Name: Save Project As<br/>ID: esri_core_saveProjectAsButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_saveProjectButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSave32.png"></span></td><td>Name: Save Project<br/>ID: esri_core_saveProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_Shortcuts"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Keyboard32.png"></span></td><td>Name: Shortcuts<br/>ID: esri_core_Shortcuts</td></tr>
<tr><td><span title="esri_core_showContentsDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowShow32.png"></span></td><td>Name: Contents<br/>ID: esri_core_showContentsDockPane</td></tr>
<tr><td><span title="esri_core_ShowDetailedItemTooltips"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CatalogPopUpDetailed32.png"></span></td><td>Name: Show Detailed Pop-ups<br/>ID: esri_core_ShowDetailedItemTooltips</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_showHelpButton</td></tr>
<tr><td><span title="esri_core_ShowItemTooltips"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CatalogPopUp32.png"></span></td><td>Name: Show Pop-ups<br/>ID: esri_core_ShowItemTooltips</td></tr>
<tr><td><span title="esri_core_showOptionsSheetButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td><td>Name: Options<br/>ID: esri_core_showOptionsSheetButton</td></tr>
<tr><td><span title="esri_core_showProjectDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td><td>Name: Catalog Pane<br/>ID: esri_core_showProjectDockPane<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td><span title="esri_core_showProjectView"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject32.png"></span></td><td>Name: Catalog View<br/>ID: esri_core_showProjectView<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: SignOn<br/>ID: esri_core_SignOnRootCommand</td></tr>
<tr><td><span title="esri_core_sortAlias"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Alias<br/>ID: esri_core_sortAlias</td></tr>
<tr><td><span title="esri_core_sortCategory"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Category<br/>ID: esri_core_sortCategory</td></tr>
<tr><td><span title="esri_core_sortClear"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Clear<br/>ID: esri_core_sortClear</td></tr>
<tr><td><span title="esri_core_sortDate"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Date Modified<br/>ID: esri_core_sortDate</td></tr>
<tr><td><span title="esri_core_sortDateCreated"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Date Created<br/>ID: esri_core_sortDateCreated</td></tr>
<tr><td><span title="esri_core_sortGeometry"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Geometry<br/>ID: esri_core_sortGeometry</td></tr>
<tr><td><span title="esri_core_sortKey"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Key<br/>ID: esri_core_sortKey</td></tr>
<tr><td><span title="esri_core_sortName"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Name<br/>ID: esri_core_sortName</td></tr>
<tr><td><span title="esri_core_sortPath"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Path<br/>ID: esri_core_sortPath</td></tr>
<tr><td><span title="esri_core_sortSize"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Size<br/>ID: esri_core_sortSize</td></tr>
<tr><td><span title="esri_core_sortType"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Type<br/>ID: esri_core_sortType</td></tr>
<tr><td><span title="esri_core_supportBtn"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BusinessAnalystSupport32.png"></span></td><td>Name: Technical Support<br/>ID: esri_core_supportBtn</td></tr>
<tr><td></td><td>Name: Switch Active View<br/>ID: esri_core_switchView</td></tr>
<tr><td><span title="esri_core_syncPortalItemButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td><td>Name: Update<br/>ID: esri_core_syncPortalItemButton</td></tr>
<tr><td><span title="esri_core_undoButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td><td>Name: Undo<br/>ID: esri_core_undoButton</td></tr>
<tr><td><span title="esri_core_ungroupContext"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/N/A.png"></span></td><td>Name: Ungroup<br/>ID: esri_core_ungroupContext</td></tr>
<tr><td><span title="esri_core_unlinkPortalItemButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOverlayLinked16.png"></span></td><td>Name: Unlink<br/>ID: esri_core_unlinkPortalItemButton</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_viewHelp</td></tr>
<tr><td><span title="esri_itemInfoRefreshButton"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td><td>Name: Refresh<br/>ID: esri_itemInfoRefreshButton</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_activeTool"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>ID: esri_activeTool</td></tr>
<tr><td><span title="esri_core_CommandSearchControl"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Search_Find32.png"></span></td><td>Name: Command Search<br/>ID: esri_core_CommandSearchControl</td></tr>
<tr><td><span title="esri_core_notificationControl"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td><td>ID: esri_core_notificationControl</td></tr>
<tr><td><span title="esri_core_redoHistory"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_16.png"></span></td><td>Name: Redo<br/>ID: esri_core_redoHistory</td></tr>
<tr><td><span title="esri_core_undoHistory"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_16.png"></span></td><td>Name: Undo<br/>ID: esri_core_undoHistory</td></tr>
<tr><td></td><td>ID: python_old_backstage</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_addItemsDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add<br/>ID: esri_core_addItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_addItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td><td>Name: Add<br/>ID: esri_core_addItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td><span title="esri_core_importItemsDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_core_importItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_importItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td><td>Name: Import<br/>ID: esri_core_importItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td><span title="esri_core_newItemsDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: esri_core_newItemsDynamicMenu</td></tr>
<tr><td><span title="esri_core_newItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td><td>Name: New<br/>ID: esri_core_newItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td><span title="esri_core_sortColumns"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td><td>Name: Sort<br/>ID: esri_core_sortColumns</td></tr>
<tr><td><span title="esri_dockPaneSetDynamicMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ResetPanes32.png"></span></td><td>Name: Pane Sets<br/>ID: esri_dockPaneSetDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:  <br/>ID: esri_emptyLabel1</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_ArcMonIndicators</td></tr>
<tr><td>ID: esri_ArcMonPanes</td></tr>
<tr><td>ID: esri_browseDialogFilters</td></tr>
<tr><td>ID: esri_browseFilters</td></tr>
<tr><td>ID: esri_browsePlaces</td></tr>
<tr><td>ID: esri_cef_customSchemes</td></tr>
<tr><td>ID: esri_commandSearchCategory</td></tr>
<tr><td>ID: esri_core_ai_assistant_extension_category</td></tr>
<tr><td>ID: esri_core_ai_enterprise_skill_category</td></tr>
<tr><td>ID: esri_core_assistant_extension_capability_category</td></tr>
<tr><td>ID: esri_core_dataTemplates</td></tr>
<tr><td>ID: esri_core_itemCategories</td></tr>
<tr><td>ID: esri_core_multiSelectRecognizer</td></tr>
<tr><td>ID: esri_core_projectContainers</td></tr>
<tr><td>ID: esri_core_projectViewProviders</td></tr>
<tr><td>ID: esri_customItems</td></tr>
<tr><td>ID: esri_customizedCommandsCategory</td></tr>
<tr><td>ID: esri_embeddableControls</td></tr>
<tr><td>ID: esri_item</td></tr>
<tr><td>ID: esri_itemInfoType</td></tr>
<tr><td>ID: esri_packagemanagerTabs</td></tr>
<tr><td>ID: esri_project_historyControls</td></tr>
<tr><td>ID: esri_sharingCategory</td></tr>
<tr><td>ID: esri_tasks_embeddableControls</td></tr>
<tr><td>ID: localTypesFilter</td></tr>
<tr><td>ID: localTypesFilterForDatabases</td></tr>
<tr><td>ID: localTypesFilterForFolders</td></tr>
<tr><td>ID: localTypesFilterForMaps</td></tr>
<tr><td>ID: portalSharingFilter</td></tr>
<tr><td>ID: portalStatusFilter</td></tr>
<tr><td>ID: portalTypesFilterAGOL</td></tr>
<tr><td>ID: portalTypesFilterEnterprise</td></tr>
<tr><td>ID: portalTypesFilterEnterprise_2026_2</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Browse Places Online<br/>ID: esri_browsePlaces_Online_Condition</td></tr>
<tr><td>ID: esri_core_noCustomize</td></tr>
<tr><td>Name: No panes active<br/>ID: esri_core_noPanesCondition</td></tr>
<tr><td>ID: esri_core_not_portalProjectCondition</td></tr>
<tr><td>ID: esri_core_portalProjectCondition</td></tr>
<tr><td>ID: esri_core_previewActiveCondition</td></tr>
<tr><td>ID: esri_core_previewShowBasemapCondition</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesOnlyPane</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesPane</td></tr>
<tr><td>Name: Search tab<br/>ID: esri_core_search</td></tr>
<tr><td>ID: esri_core_search_orgOnlyCondition</td></tr>
<tr><td>ID: esri_core_showInsertTab</td></tr>
<tr><td>ID: esri_core_showViewTab</td></tr>
<tr><td>Name: OneDrive Integration Enabled<br/>ID: esri_oauth_onedrive_integration_enabled</td></tr>
<tr><td>ID: esri_show_analysisTab</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_contentsDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowShow16.png"></span></td><td>Name: Contents<br/>ID: esri_core_contentsDockPane</td></tr>
<tr><td><span title="esri_core_notificationDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NotificationIndicator16.png"></span></td><td>Name: Notifications<br/>ID: esri_core_notificationDockPane</td></tr>
<tr><td><span title="esri_core_oneDriveFileStatusDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OneDriveStatusLog16.png"></span></td><td>Name: Protected Access Status <br/>ID: esri_core_oneDriveFileStatusDockPane</td></tr>
<tr><td><span title="esri_core_projectDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CatalogShowTree16.png"></span></td><td>Name: Catalog<br/>ID: esri_core_projectDockPane</td></tr>
<tr><td><span title="esri_core_projectHistoryDockPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHistory16.png"></span></td><td>Name: History<br/>ID: esri_core_projectHistoryDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>

<table class="tg table table-bordered table-striped">

</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_clipboardGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td><td>Name: Clipboard<br/>ID: esri_core_clipboardGroup</td></tr>
<tr><td><span title="esri_core_contactGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SpeechBubbleUI16.png"></span></td><td>Name: Contact Us<br/>ID: esri_core_contactGroup</td></tr>
<tr><td><span title="esri_core_create"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td><td>Name: Create<br/>ID: esri_core_create</td></tr>
<tr><td><span title="esri_core_customizeGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel16.png"></span></td><td>Name: Customize<br/>ID: esri_core_customizeGroup</td></tr>
<tr><td><span title="esri_core_dockWindows"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow16.png"></span></td><td>Name: Windows<br/>ID: esri_core_dockWindows</td></tr>
<tr><td><span title="esri_core_favoritesData"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: Favorites<br/>ID: esri_core_favoritesData</td></tr>
<tr><td><span title="esri_core_favoritesDataForInsert"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td><td>Name: My Favorites<br/>ID: esri_core_favoritesDataForInsert</td></tr>
<tr><td><span title="esri_core_helpGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProHelp16.png"></span></td><td>Name: Help<br/>ID: esri_core_helpGroup</td></tr>
<tr><td><span title="esri_core_organize"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/launch16.png"></span></td><td>Name: Organize<br/>ID: esri_core_organize</td></tr>
<tr><td><span title="esri_core_performanceGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DiagnosticsMonitor16.png"></span></td><td>Name: Performance<br/>ID: esri_core_performanceGroup</td></tr>
<tr><td><span title="esri_core_previewNavigateGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool16.png"></span></td><td>Name: Navigate<br/>ID: esri_core_previewNavigateGroup</td></tr>
<tr><td><span title="esri_core_previewPreviewGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Basemap16.png"></span></td><td>Name: Preview<br/>ID: esri_core_previewPreviewGroup</td></tr>
<tr><td><span title="esri_core_previewThumbnail"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate16.png"></span></td><td>Name: Thumbnail<br/>ID: esri_core_previewThumbnail</td></tr>
<tr><td><span title="esri_core_projectData"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Project<br/>ID: esri_core_projectData</td></tr>
<tr><td><span title="esri_core_projectViewOptionsGroup"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td><td>Name: Options<br/>ID: esri_core_projectViewOptionsGroup<br/>Condition: esri_core_projectItem_resourcesPane</td></tr>
<tr><td><span title="esri_core_update"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseBeingEdited16.png"></span></td><td>Name: Update<br/>ID: esri_core_update</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_core_ApplicationOptionsPropertyPage</td></tr>
<tr><td>Name: Catalog Browsing<br/>ID: esri_core_CatalogBrowsingOptionsPropertyPage</td></tr>
<tr><td>Name: Language<br/>ID: esri_core_LanguagePropertyPage</td></tr>
<tr><td>Name: Device Location<br/>ID: esri_core_locationSourcesPage</td></tr>
<tr><td>Name: Current Settings<br/>ID: esri_core_ProjectOptionsPropertyPage</td></tr>
<tr><td>Name: Proofing<br/>ID: esri_core_Proofing</td></tr>
<tr><td>Name: Security<br/>ID: esri_core_SecurityPropertyPage</td></tr>
<tr><td>Name: User Interface<br/>ID: esri_core_userInterfacePropertyPage</td></tr>
<tr><td>Name: Customize the Ribbon<br/>ID: esri_mapping_customizePropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Quick Access Toolbar<br/>ID: esri_mapping_customizeQATPropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Share and Download<br/>ID: esri_sharing_SharingPropertyPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_AddItemMenu_BusinessAnalyst"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BusinessAnalystContainer32.png"></span></td><td>Name: Add Business Analyst Item<br/>ID: esri_AddItemMenu_BusinessAnalyst</td></tr>
<tr><td></td><td>Name: Folder General Item<br/>ID: esri_BrowseDialog_FolderGeneral</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Rename Item<br/>ID: esri_BrowseDialog_SingleItem</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Item Alias<br/>ID: esri_BrowseDialog_SingleItemAliasOnly</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Item Rename And Alias<br/>ID: esri_BrowseDialog_SingleItemWithAlias</td></tr>
<tr><td><span title="esri_core_helpMenu"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProHelp32.png"></span></td><td>Name: Help<br/>ID: esri_core_helpMenu</td></tr>
<tr><td><span title="esri_core_NewDatabases"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew16.png"></span></td><td>Name: New Database<br/>ID: esri_core_NewDatabases</td></tr>
<tr><td><span title="esri_core_NewMaps"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew16.png"></span></td><td>Name: New Map<br/>ID: esri_core_NewMaps</td></tr>
<tr><td><span title="esri_core_NewToolboxes"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew16.png"></span></td><td>Name: New Toolbox<br/>ID: esri_core_NewToolboxes</td></tr>
<tr><td></td><td>Name: Default<br/>ID: esri_core_SpecialFolderMenu</td></tr>
<tr><td></td><td>Name: Default<br/>ID: esri_core_SpecialFolderRemoveMenu</td></tr>
<tr><td><span title="esri_coreNewServer"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td><td>Name: New Server<br/>ID: esri_coreNewServer</td></tr>
<tr><td></td><td>Name: -<br/>ID: esri_favoritesItemDefaultContextMenu</td></tr>
<tr><td><span title="esri_NewItemMenu_BusinessAnalyst"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BusinessAnalystContainer32.png"></span></td><td>Name: New Business Analyst Item<br/>ID: esri_NewItemMenu_BusinessAnalyst</td></tr>
<tr><td></td><td>Name: Project Menu<br/>ID: esri_projectDefaultContextMenu</td></tr>
<tr><td></td><td>Name: -<br/>ID: esri_projectDefaultContextMenuForCatalogDockPaneWhitespace</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>

<table class="tg table table-bordered table-striped">

</table>

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Project Module<br/>ID: esri_core_module</td></tr>
<tr><td>Name: Intel Capabilities Check Module<br/>ID: esri_intel_intelCapabilitiesCheck_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Item Pop-ups<br/>ID: esri_core_popupTooltipPalette</td></tr>
<tr><td>Name: Display Type<br/>ID: esri_core_projectViewDisplayType</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No toolPalette declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td><span title="esri_core_resourcesPane"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject16.png"></span></td><td>Name: Catalog<br/>ID: esri_core_resourcesPane</td></tr>
<tr><td><span title="esri_core_startPage"><img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StartPage16.png"></span></td><td>Name: Start Page<br/>ID: esri_core_startPage</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Options<br/>ID: esri_core_optionsPropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_core_editPasteSplitButton</td></tr>
<tr><td>ID: esri_core_redoSplitButton</td></tr>
<tr><td>ID: esri_core_undoSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_core_editBtns</td></tr>
<tr><td>ID: esri_core_newItems</td></tr>
<tr><td>ID: esri_core_organizeItems1</td></tr>
<tr><td>ID: esri_core_organizeItems2</td></tr>
<tr><td>ID: esri_core_organizeItems3</td></tr>
<tr><td>ID: esri_core_WindowControls</td></tr>
<tr><td>ID: esri_core_WindowControlsExtensions</td></tr>
<tr><td>ID: esri_core_WindowControlsGP</td></tr>
</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Catalog View<br/>ID: esri_core_previewTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Analysis<br/>ID: esri_core_analysisTab</td></tr>
<tr><td>Name: Help<br/>ID: esri_core_helpTab</td></tr>
<tr><td>Name: Catalog<br/>ID: esri_core_homeTab<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td>Name: Insert<br/>ID: esri_core_insertTab</td></tr>
<tr><td>Name: Preview<br/>ID: esri_core_previewTab<br/>Condition: esri_core_previewActiveCondition</td></tr>
<tr><td>Name: View<br/>ID: esri_core_viewTab</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>

<table class="tg table table-bordered table-striped">

</table>



Click this link to view [ADCore.daml](https://github.com/Esri/arcgis-pro-sdk/tree/master/DAML/ADCore.daml.xml).

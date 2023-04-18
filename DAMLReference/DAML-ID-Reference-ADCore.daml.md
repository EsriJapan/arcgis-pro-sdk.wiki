```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          2/8/2023
ArcGIS Pro:    3.1
Visual Studio: 2022
```


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).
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

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Add To Favorites<br/>ID: esri_addFavoriteButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td></td><td>Name: Add To New Projects<br/>ID: esri_addProjectItemToNewProjectsButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td></tr>
<tr><td></td><td>Name: Add To Project<br/>ID: esri_core_addToProject</td></tr>
<tr><td></td><td>Name: Esri Community<br/>ID: esri_core_communityBtn</td></tr>
<tr><td></td><td>Name: Device Location Options<br/>ID: esri_core_deviceLocation_openBackstageOptionsButton</td></tr>
<tr><td></td><td>Name: Copy<br/>ID: esri_core_editCopyButton</td></tr>
<tr><td></td><td>Name: Copy Path<br/>ID: esri_core_editCopyPaths</td></tr>
<tr><td></td><td>Name: Cut<br/>ID: esri_core_editCutButton</td></tr>
<tr><td></td><td>Name: Delete<br/>ID: esri_core_editDeleteButton</td></tr>
<tr><td></td><td>Name: Paste<br/>ID: esri_core_editPasteButton</td></tr>
<tr><td></td><td>Name: Paste Special<br/>ID: esri_core_editPasteSpecialButton</td></tr>
<tr><td></td><td>Name: Exit<br/>ID: esri_core_exitApplicationButton</td></tr>
<tr><td></td><td>Name: Export<br/>ID: esri_core_exportContext</td></tr>
<tr><td></td><td>Name: Group<br/>ID: esri_core_groupContext</td></tr>
<tr><td></td><td>Name: Hide Pop-ups<br/>ID: esri_core_HideItemTooltips</td></tr>
<tr><td></td><td>Name: Language Settings...<br/>ID: esri_core_languageBtn</td></tr>
<tr><td></td><td>Name: Learning Resources<br/>ID: esri_core_learningBtn</td></tr>
<tr><td></td><td>Name: Diagnostic Monitor<br/>ID: esri_core_monitorBtn</td></tr>
<tr><td></td><td>Name: Folder<br/>ID: esri_core_newFolderButton</td></tr>
<tr><td></td><td>Name: New Project<br/>ID: esri_core_newProjectButton</td></tr>
<tr><td></td><td>Name: Notification<br/>ID: esri_core_notificationButton</td></tr>
<tr><td></td><td>Name: Offline Help<br/>ID: esri_core_offlineHelpBtn</td></tr>
<tr><td></td><td>Name: Online Help<br/>ID: esri_core_onlineHelpBtn</td></tr>
<tr><td></td><td>Name: Open<br/>ID: esri_core_openButton</td></tr>
<tr><td></td><td>Name: Show In File Explorer<br/>ID: esri_core_openFileLocation</td></tr>
<tr><td></td><td>Name: Open Project<br/>ID: esri_core_openProjectButton</td></tr>
<tr><td></td><td>Name: Create<br/>ID: esri_core_previewCaptureThumbnail<br/>Condition: esri_core_previewCaptureThumbnail_condition</td></tr>
<tr><td></td><td>Name: Fixed Zoom In<br/>ID: esri_core_previewFixedZoomInButton</td></tr>
<tr><td></td><td>Name: Fixed Zoom Out<br/>ID: esri_core_previewFixedZoomOutButton</td></tr>
<tr><td></td><td>Name: Next Extent<br/>ID: esri_core_previewNextExtentButton</td></tr>
<tr><td></td><td>Name: Previous Extent<br/>ID: esri_core_previewPrevExtentButton</td></tr>
<tr><td></td><td>Name: Zoom Full Extent<br/>ID: esri_core_previewZoomFullButton</td></tr>
<tr><td></td><td>Name: Zoom To Selection<br/>ID: esri_core_previewZoomToSelectionButton<br/>Condition: esri_core_previewZoomToSelectionButton</td></tr>
<tr><td></td><td>Name: Print<br/>ID: esri_core_printContext</td></tr>
<tr><td></td><td>Name: Columns<br/>ID: esri_core_projectDetailsView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Tiles<br/>ID: esri_core_projectTilesView<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Default Sort<br/>ID: esri_core_projectViewClearSort<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Details Panel<br/>ID: esri_core_projectViewLayoutCheckBoxOpen<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Quick Access Toolbar<br/>ID: esri_core_qatBtn</td></tr>
<tr><td></td><td>Name: Redo<br/>ID: esri_core_redoButton</td></tr>
<tr><td></td><td>Name: Refresh<br/>ID: esri_core_refresh</td></tr>
<tr><td></td><td>Name: Remove<br/>ID: esri_core_Remove</td></tr>
<tr><td></td><td>Name: Remove Alias<br/>ID: esri_core_remove_alias</td></tr>
<tr><td></td><td>Name: Remove From Project<br/>ID: esri_core_removeFromProject</td></tr>
<tr><td></td><td>Name: Rename<br/>ID: esri_core_rename</td></tr>
<tr><td></td><td>Name: Change Alias<br/>ID: esri_core_rename_alias</td></tr>
<tr><td></td><td>Name: Repair<br/>ID: esri_core_repairProjectItem</td></tr>
<tr><td></td><td>Name: Ribbon<br/>ID: esri_core_ribbonBtn</td></tr>
<tr><td></td><td>Name: Save Project As<br/>ID: esri_core_saveProjectAsButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Save Project<br/>ID: esri_core_saveProjectButton<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Contents<br/>ID: esri_core_showContentsDockPane</td></tr>
<tr><td></td><td>Name: Show Detailed Pop-ups<br/>ID: esri_core_ShowDetailedItemTooltips</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_showHelpButton</td></tr>
<tr><td></td><td>Name: Show Pop-ups<br/>ID: esri_core_ShowItemTooltips</td></tr>
<tr><td></td><td>Name: Options<br/>ID: esri_core_showOptionsSheetButton</td></tr>
<tr><td></td><td>Name: Catalog Pane<br/>ID: esri_core_showProjectDockPane<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: Catalog View<br/>ID: esri_core_showProjectView<br/>Condition: esri_mapping_openProjectCondition</td></tr>
<tr><td></td><td>Name: SignOn<br/>ID: esri_core_SignOnRootCommand</td></tr>
<tr><td></td><td>Name: Alias<br/>ID: esri_core_sortAlias</td></tr>
<tr><td></td><td>Name: Category<br/>ID: esri_core_sortCategory</td></tr>
<tr><td></td><td>Name: Clear<br/>ID: esri_core_sortClear</td></tr>
<tr><td></td><td>Name: Date Modified<br/>ID: esri_core_sortDate</td></tr>
<tr><td></td><td>Name: Date Created<br/>ID: esri_core_sortDateCreated</td></tr>
<tr><td></td><td>Name: Key<br/>ID: esri_core_sortKey</td></tr>
<tr><td></td><td>Name: Name<br/>ID: esri_core_sortName</td></tr>
<tr><td></td><td>Name: Path<br/>ID: esri_core_sortPath</td></tr>
<tr><td></td><td>Name: Size<br/>ID: esri_core_sortSize</td></tr>
<tr><td></td><td>Name: Type<br/>ID: esri_core_sortType</td></tr>
<tr><td></td><td>Name: Technical Support<br/>ID: esri_core_supportBtn</td></tr>
<tr><td></td><td>Name: Update<br/>ID: esri_core_syncPortalItemButton</td></tr>
<tr><td></td><td>Name: Undo<br/>ID: esri_core_undoButton</td></tr>
<tr><td></td><td>Name: Ungroup<br/>ID: esri_core_ungroupContext</td></tr>
<tr><td></td><td>Name: Unlink<br/>ID: esri_core_unlinkPortalItemButton</td></tr>
<tr><td></td><td>Name: Refresh<br/>ID: esri_itemInfoRefreshButton</td></tr>
</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Show Basemap<br/>ID: esri_core_previewShowBasemap<br/>Condition: esri_core_previewShowBasemapCondition</td></tr>
</table>

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>ID: esri_activeTool</td></tr>
<tr><td></td><td>Name: Command Search<br/>ID: esri_core_CommandSearchControl</td></tr>
<tr><td></td><td>ID: esri_core_notificationControl</td></tr>
<tr><td></td><td>Name: Redo<br/>ID: esri_core_redoHistory</td></tr>
<tr><td></td><td>Name: Undo<br/>ID: esri_core_undoHistory</td></tr>
<tr><td></td><td>ID: python_old_backstage</td></tr>
</table>

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Add<br/>ID: esri_core_addItemsDynamicMenu</td></tr>
<tr><td></td><td>Name: Add<br/>ID: esri_core_addItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td></td><td>Name: Import<br/>ID: esri_core_importItemsDynamicMenu</td></tr>
<tr><td></td><td>Name: Import<br/>ID: esri_core_importItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_core_newItemsDynamicMenu</td></tr>
<tr><td></td><td>Name: New<br/>ID: esri_core_newItemsDynamicMenuForCatalogDockPaneWhitespaceContextMenu</td></tr>
<tr><td></td><td>Name: Sort<br/>ID: esri_core_sortColumns</td></tr>
<tr><td></td><td>Name: Reset Panes<br/>ID: esri_dockPaneSetDynamicMenu</td></tr>
</table>

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name:  <br/>ID: esri_emptyLabel1</td></tr>
</table>

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_browseDialogFilters</td></tr>
<tr><td>ID: esri_browseFilters</td></tr>
<tr><td>ID: esri_browsePlaces</td></tr>
<tr><td>ID: esri_cef_customSchemes</td></tr>
<tr><td>ID: esri_commandSearchCategory</td></tr>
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
<tr><td>ID: portalSharingFilter</td></tr>
<tr><td>ID: portalStatusFilter</td></tr>
<tr><td>ID: portalTypesFilter</td></tr>
</table>

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Browse Places Online<br/>ID: esri_browsePlaces_Online_Condition</td></tr>
<tr><td>ID: esri_core_noCustomize</td></tr>
<tr><td>Name: No panes active<br/>ID: esri_core_noPanesCondition</td></tr>
<tr><td>ID: esri_core_previewActiveCondition</td></tr>
<tr><td>ID: esri_core_previewShowBasemapCondition</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesOnlyPane</td></tr>
<tr><td>ID: esri_core_projectItem_resourcesPane</td></tr>
<tr><td>Name: Search tab<br/>ID: esri_core_search</td></tr>
<tr><td>ID: esri_core_search_orgOnlyCondition</td></tr>
<tr><td>ID: esri_core_showInsertTab</td></tr>
<tr><td>ID: esri_core_showViewTab</td></tr>
<tr><td>ID: esri_show_analysisTab</td></tr>
</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Contents<br/>ID: esri_core_contentsDockPane</td></tr>
<tr><td>Name: Notifications<br/>ID: esri_core_notificationDockPane</td></tr>
<tr><td>Name: Catalog<br/>ID: esri_core_projectDockPane</td></tr>
<tr><td>Name: History<br/>ID: esri_core_projectHistoryDockPane</td></tr>
</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>
<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Clipboard<br/>ID: esri_core_clipboardGroup</td></tr>
<tr><td></td><td>Name: Contact Us<br/>ID: esri_core_contactGroup</td></tr>
<tr><td></td><td>Name: Create<br/>ID: esri_core_create</td></tr>
<tr><td></td><td>Name: Customize<br/>ID: esri_core_customizeGroup</td></tr>
<tr><td></td><td>Name: Windows<br/>ID: esri_core_dockWindows</td></tr>
<tr><td></td><td>Name: Favorites<br/>ID: esri_core_favoritesData</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_helpGroup</td></tr>
<tr><td></td><td>Name: Organize<br/>ID: esri_core_organize</td></tr>
<tr><td></td><td>Name: Performance<br/>ID: esri_core_performanceGroup</td></tr>
<tr><td></td><td>Name: Navigate<br/>ID: esri_core_previewNavigateGroup</td></tr>
<tr><td></td><td>Name: Preview<br/>ID: esri_core_previewPreviewGroup</td></tr>
<tr><td></td><td>Name: Thumbnail<br/>ID: esri_core_previewThumbnail</td></tr>
<tr><td></td><td>Name: Project<br/>ID: esri_core_projectData</td></tr>
<tr><td></td><td>Name: Options<br/>ID: esri_core_projectViewOptionsGroup<br/>Condition: esri_core_projectItem_resourcesPane</td></tr>
<tr><td></td><td>Name: Update<br/>ID: esri_core_update</td></tr>
</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: General<br/>ID: esri_core_ApplicationOptionsPropertyPage</td></tr>
<tr><td>Name: Catalog Browsing<br/>ID: esri_core_CatalogBrowsingOptionsPropertyPage</td></tr>
<tr><td>Name: Language<br/>ID: esri_core_LanguagePropertyPage</td></tr>
<tr><td>Name: Device Location<br/>ID: esri_core_locationSourcesPage</td></tr>
<tr><td>Name: Current Settings<br/>ID: esri_core_ProjectOptionsPropertyPage</td></tr>
<tr><td>Name: Proofing<br/>ID: esri_core_Proofing</td></tr>
<tr><td>Name: User Interface<br/>ID: esri_core_userInterfacePropertyPage</td></tr>
<tr><td>Name: Customize the Ribbon<br/>ID: esri_mapping_customizePropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Quick Access Toolbar<br/>ID: esri_mapping_customizeQATPropertyPage<br/>Condition: esri_core_noCustomize</td></tr>
<tr><td>Name: Share and Download<br/>ID: esri_sharing_SharingPropertyPage</td></tr>
</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Folder General Item<br/>ID: esri_BrowseDialog_FolderGeneral</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Rename Item<br/>ID: esri_BrowseDialog_SingleItem</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Item Alias<br/>ID: esri_BrowseDialog_SingleItemAliasOnly</td></tr>
<tr><td></td><td>Name: Browse Dialog Single Item Rename And Alias<br/>ID: esri_BrowseDialog_SingleItemWithAlias</td></tr>
<tr><td></td><td>Name: Help<br/>ID: esri_core_helpMenu</td></tr>
<tr><td></td><td>Name: New Database<br/>ID: esri_core_NewDatabases</td></tr>
<tr><td></td><td>Name: New Map<br/>ID: esri_core_NewMaps</td></tr>
<tr><td></td><td>Name: New Toolbox<br/>ID: esri_core_NewToolboxes</td></tr>
<tr><td></td><td>Name: New Server<br/>ID: esri_coreNewServer</td></tr>
<tr><td></td><td>Name: -<br/>ID: esri_favoritesItemDefaultContextMenu</td></tr>
<tr><td></td><td>Name: Project Menu<br/>ID: esri_projectDefaultContextMenu</td></tr>
<tr><td></td><td>Name: -<br/>ID: esri_projectDefaultContextMenuForCatalogDockPaneWhitespace</td></tr>
</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Project Module<br/>ID: esri_core_module</td></tr>
</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Item Pop-ups<br/>ID: esri_core_popupTooltipPalette</td></tr>
<tr><td>Name: Display Type<br/>ID: esri_core_projectViewDisplayType</td></tr>
</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No toolPalette declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td></td><td>Name: Catalog<br/>ID: esri_core_resourcesPane</td></tr>
<tr><td></td><td>Name: Start Page<br/>ID: esri_core_startPage</td></tr>
</table>

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Options<br/>ID: esri_core_optionsPropertySheet</td></tr>
</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>ID: esri_core_editPasteSplitButton</td></tr>
<tr><td>ID: esri_core_redoSplitButton</td></tr>
<tr><td>ID: esri_core_undoSplitButton</td></tr>
</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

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

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Catalog View<br/>ID: esri_core_previewTabGroup</td></tr>
</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr><td>Name: Analysis<br/>ID: esri_core_analysisTab</td></tr>
<tr><td>Name: Help<br/>ID: esri_core_helpTab</td></tr>
<tr><td>Name: Catalog<br/>ID: esri_core_homeTab<br/>Condition: esri_core_resourcesPane</td></tr>
<tr><td>Name: Insert<br/>ID: esri_core_insertTab</td></tr>
<tr><td>Name: Preview<br/>ID: esri_core_previewTab<br/>Condition: esri_core_previewActiveCondition</td></tr>
<tr><td>Name: View<br/>ID: esri_core_viewTab</td></tr>
</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).

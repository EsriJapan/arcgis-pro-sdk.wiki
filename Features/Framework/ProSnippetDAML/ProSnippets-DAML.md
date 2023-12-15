
<!-- All ProSnippets listed here are also used by the following sample code:
[DAML sample code](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DAML) -->
ここにリストされているすべての ProSnippets は、次のサンプルコードでも使用されています。:[DAML sample code](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DAML)
  
```
Language:              C#  
Subject:               Framework  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          esri, http://www.esri.com  
Date:                  10/9/2023  
ArcGIS Pro:            3.2  
Visual Studio:         2022  
.NET Target Framework: .Net 6 
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

## DAML  
### ペイン: ペインのリセット
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/ResetPanes.png" width="40%">

```xml
<DockPaneSets>
  <insertDockPaneSet id="esri_DockPaneReset_bookmarks" caption="Reset pane for Bookmarks">
    <DockPaneID refID="esri_mapping_showBookmarksWindow" />
    <DockPaneID refID="esri_core_contentsDockPane" />
  </insertDockPaneSet>
</DockPaneSets>
```
  
### ボタン: リボンからコアボタンを削除
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/DeleteCoreButton.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_navigateGroup">
      <deleteButton refID="esri_mapping_bookmarksNavigateGallery"></deleteButton>
    </updateGroup>
  </groups>
</updateModule>
```
  
### ボタン: リボン上の既存のグループに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/NewButtonCoreGroup.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_navigateGroup">
      <insertButton refID="New_Menu_Item_Button" />
    </updateGroup>
  </groups>
</updateModule>
```
  
### メニュー: レイヤーのコンテキスト メニューに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/NewMenuItemInContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_layerContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_selectedLayerSymbologyButton" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー:マップ コンテナのコンテキスト メニューに新しいメニューを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/MapContainerContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_mapContainerContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertMenu refID="DAML_Menu_New_Menu" placeWith="esri_core_editPasteButton" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー: 2D マップのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/2DMapContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_mapContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_addDataButton" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー: シーンのコンテキスト メニューに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/SceneContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_3d_mapContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_addDataButton" separator="true" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー: マップ コンテンツのコンテキスト メニューに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/MapContentContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_map2DContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_core_rename" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー: シーン コンテンツのコンテキストメニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/SceneContentContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_map3DContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_core_rename" separator="true" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### メニュー: グループ レイヤーのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/Add-button-to-Group-layer-context-menu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_groupLayerContextMenu">
      <insertButton refID="DAML_Menu_Custom_menus_ContextButton" placeWith="esri_mapping_selectedLayerPropertiesButton" insert="after" />
    </updateMenu>
  </menus>
</updateModule>
```
  
### ギャラリー:データの追加ギャラリーに新しいボタンを挿入、データの追加の分割ボタンから確認が可能
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/Add-button-to-Add-Data-Split-Button-Gallery.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <galleries>
    <updateGallery refID="esri_mapping_addDataGallery">
      <insertButton refID="DAML_Menu_Custom_menus_AddDataButton" />
    </updateGallery>
  </galleries>
</updateModule>
```
  
### サブグループ: グループ内のサブグループを挿入、削除 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/insert-delete-subgroup-in-group.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_layerGroup">
      <insertSubgroup refID="esri_mapping_enableAnimation_subGroup"/>
      <deleteSubgroup refID="esri_mapping_firstLayerSubGroup"/>
    </updateGroup>
  </groups>
</updateModule>
```
  
### サブグループ: サブグループ内の挿入、削除
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/insert-delete-within-subgroup.png" width="40%"> 
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注：「updateModule」タグは「modules」タグ内にある必要があります。

```xml
<updateModule refID="esri_mapping">
 <subgroups>
   <updateSubgroup refID="esri_mapping_firstLayerSubGroup">        
     <deleteGallery refID="esri_mapping_basemapGallery"/>
     <insertButtonPalette refID="esri_mapping_firstLayerSubGroup"/>
   </updateSubgroup>                
 </subgroups>
  </updateModule>
```
  
### バックステージ タブ: Pro のタブを削除し、独自のタブを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/BackstageDeleteExistingTabsInsertNewTabs.png" width="40%">
  
<!-- Note: The "backstage" tag comes after the closing "modules" tag -->
注：「backstage」タグは「modules」タグをを閉じた後に付けられます。

```xml
<backstage>
  <!--Deletes the New Project tab in Pro's backstage-->
  <deleteTab refID="esri_core_newProjectBackStageTab" />
  <!--Deletes the Open Project tab in Pro's backstage-->
  <deleteTab refID="esri_core_openProjectBackStageTab" />
  <!--Inserts a new tab into Pro's backstage, placed before the Save Project tab-->
  <insertTab id="GeocodeBackstageTab" caption="Geocode" className="DAML.Backstage.GeocodeBackstageTabViewModel" insert="before" placeWith="esri_core_saveProjectButton" keytip="Z7">
    <content className="DAML.Backstage.GeocodeBackstageTabView" />
  </insertTab>
</backstage>
```
  
### プロパティシート: オプション ダイアログのプロパティシートにプロパティページを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/PropertySheetOptionsDialog.png" width="40%">
  
<!-- Note: The "propertySheets" tag comes after the closing "modules" tag. -->
注：「propertySheets」タグは「modules」タグをを閉じた後に付けられます。

```xml
<propertySheets>
  <!--refID is set to the DAML Id of Pro's Options property sheet-->
  <updateSheet refID="esri_core_optionsPropertySheet">
    <insertPage id="ModifyProUIWithDAML_OptionsPropertySheet_OptionsDialogPropertyPage" caption="Sample Project Settings" className="DAML.OptionsPropertySheet.OptionsDialogPropertyPageViewModel" group="Project">
      <!--Setting "groups" attribute to "Project" will add 
                page to the Project group on the Pro options dialog.-->
      <content className="DAML.OptionsPropertySheet.OptionsDialogPropertyPageView" />
    </insertPage>
  </updateSheet>
</propertySheets>
```
  
## DAML  
### ウィンドウ: ウィンドウのリセット
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/ResetPanes.png" width="40%">

```xml
<DockPaneSets>
  <insertDockPaneSet id="esri_DockPaneReset_bookmarks" caption="Reset pane for Bookmarks">
    <DockPaneID refID="esri_mapping_showBookmarksWindow" />
    <DockPaneID refID="esri_core_contentsDockPane" />
  </insertDockPaneSet>
</DockPaneSets>
```

### ボタン: リボンからコアボタンを削除
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/DeleteCoreButton.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_navigateGroup">
      <deleteButton refID="esri_mapping_bookmarksNavigateGallery"></deleteButton>
    </updateGroup>
  </groups>
</updateModule>
```

### ボタン: リボン上の既存のグループに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/NewButtonCoreGroup.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_navigateGroup">
      <insertButton refID="New_Menu_Item_Button" />
    </updateGroup>
  </groups>
</updateModule>
```

### メニュー: レイヤーのコンテキスト メニューに新しいボタンを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/NewMenuItemInContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_layerContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_selectedLayerSymbologyButton" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: マップコンテナのコンテキスト メニューに新しいメニューを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/MapContainerContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_mapContainerContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertMenu refID="DAML_Menu_New_Menu" placeWith="esri_core_editPasteButton" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: 2D Map のコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/2DMapContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_mapContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_addDataButton" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: シーンのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/SceneContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_3d_mapContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_mapping_addDataButton" separator="true" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: マップ コンテンツのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/MapContentContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_map2DContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_core_rename" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: シーン コンテンツのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/SceneContentContextMenu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_map3DContextMenu">
      <!--Note: New_Menu_Item_Button is a button control that must exist within the controls tag-->
      <insertButton refID="New_Menu_Item_Button" placeWith="esri_core_rename" separator="true" />
    </updateMenu>
  </menus>
</updateModule>
```

### メニュー: グループ レイヤーのコンテキスト メニューに新しいボタンを挿入 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/Add-button-to-Group-layer-context-menu.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <menus>
    <updateMenu refID="esri_mapping_groupLayerContextMenu">
      <insertButton refID="DAML_Menu_Custom_menus_ContextButton" placeWith="esri_mapping_selectedLayerPropertiesButton" insert="after" />
    </updateMenu>
  </menus>
</updateModule>
```

### ギャラリー:Add Data ギャラリーに新しいボタンを挿入し、Add Data スプリットボタンから確認できるようにする 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/Add-button-to-Add-Data-Split-Button-Gallery.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <galleries>
    <updateGallery refID="esri_mapping_addDataGallery">
      <insertButton refID="DAML_Menu_Custom_menus_AddDataButton" />
    </updateGallery>
  </galleries>
</updateModule>
```

### サブグループ: グループ内のサブグループを挿入、削除 
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/insert-delete-subgroup-in-group.png" width="40%">
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_layerGroup">
      <insertSubgroup refID="esri_mapping_enableAnimation_subGroup" />
      <deleteSubgroup refID="esri_mapping_firstLayerSubGroup" />
    </updateGroup>
  </groups>
</updateModule>
```

### サブグループ: サブグループ内での挿入・削除
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/insert-delete-within-subgroup.png" width="40%"> 
  
<!-- Note: "updateModule" tag should be within the "modules" tag -->
注："updateModule" タグは "modules" タグ内に記述してください。

```xml
<updateModule refID="esri_mapping">
  <subgroups>
    <updateSubgroup refID="esri_mapping_firstLayerSubGroup">
      <deleteGallery refID="esri_mapping_basemapGallery" />
      <insertButtonPalette refID="esri_mapping_firstLayerSubGroup" />
    </updateSubgroup>
  </subgroups>
</updateModule>
```

### バックステージタブ: Pro のタブを削除し、独自のタブを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/BackstageDeleteExistingTabsInsertNewTabs.png" width="40%">
  
<!-- Note: The "backstage" tag comes after the closing "modules" tag -->
注："modules" タグの後に "backstage" タグを記述してください。

```xml
<backstage>
  <!--Deletes the New Project tab in Pro's backstage-->
  <deleteTab refID="esri_core_newProjectBackStageTab" />
  <!--Deletes the Open Project tab in Pro's backstage-->
  <deleteTab refID="esri_core_openProjectBackStageTab" />
  <!--Inserts a new tab into Pro's backstage, placed before the Save Project tab-->
  <insertTab id="GeocodeBackstageTab" caption="Geocode" className="DAML.Backstage.GeocodeBackstageTabViewModel" insert="before" placeWith="esri_core_saveProjectButton" keytip="Z7">
    <content className="DAML.Backstage.GeocodeBackstageTabView" />
  </insertTab>
</backstage>
```

### プロパティシート: オプションダイアログのプロパティシートにプロパティページを挿入
  
<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProSnippetsDAML/PropertySheetOptionsDialog.png" width="40%">
  
<!-- Note: The "propertySheets" tag comes after the closing "modules" tag. -->
注："propertySheets" タグは、"modules" タグの後に記述してください。

```xml
<propertySheets>
  <!--refID is set to the DAML Id of Pro's Options property sheet-->
  <updateSheet refID="esri_core_optionsPropertySheet">
    <insertPage id="ModifyProUIWithDAML_OptionsPropertySheet_OptionsDialogPropertyPage" caption="Sample Project Settings" className="DAML.OptionsPropertySheet.OptionsDialogPropertyPageViewModel" group="Project">
      <!--Setting "groups" attribute to "Project" will add 
                page to the Project group on the Pro options dialog.-->
      <content className="DAML.OptionsPropertySheet.OptionsDialogPropertyPageView" />
    </insertPage>
  </updateSheet>
</propertySheets>
```

<!-- Manually modify page only after this tag -->
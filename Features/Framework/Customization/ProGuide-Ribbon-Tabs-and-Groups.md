```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          3/29/2021
ArcGIS Pro:    2.8
Visual Studio: 2017, 2019
```
<!--
##### In this topic
-->
##### トピック

<!--
[Overview](#overview)<br>
[Groups](#groups)<br>
[How to add a popup to a group](#how-to-add-a-popup-to-a-group)<br>
[How to modify the contents of a group](#how-to-modify-the-contents-of-a-group)<br>
[Subgroups](#subgroups)<br>
[Tabs](#tabs)<br>
[Tab groups](#tab-groups)<br>
[Toolbars](#toolbars)<br>
-->
[概要](#概要)<br>
[グループ](#グループ)<br>
[グループにポップアップを追加する方法](#グループにポップアップを追加する方法)<br>
[グループの内容を変更する方法](#グループの内容を変更する方法)<br>
[サブグループ](#サブグループ)<br>
[タブ](#タブ)<br>
[タブグループ](#タブグループ)<br>
[ツールバー](#ツールバー)<br>

***

<!--
### Overview
-->
### 概要

<!--
ArcGIS Pro uses the ribbon paradigm popularized by newer versions of Microsoft Office. The ribbon consists of a single fixed toolbar containing one or more tabs. The number of available (visible) tabs may vary dynamically depending on the state of the application. Tabs are activated through user interaction (clicks), or when directed by code running within the application.

Each tab is composed of one or more groups, small rectangular regions having a caption, and containing one or more controls. The representation of controls within groups varies depending on how frequently the control is expected to be used, and is configured declaratively in the DAML customization file.  Frequently used controls should be large and obvious, while less frequently used tools should be smaller. In addition, controls are typically paired with a caption to make their function more obvious.

The location of a control within the ribbon, including its size and relative placement, is established using the group and tab elements. 
-->
ArcGIS Pro は、Microsoft Office の新しいバージョンで普及したリボン パラダイムを使用します。リボンは、1つ以上のタブを含む単一の固定ツールバーで構成されています。使用可能な（表示されている）タブの数は、アプリケーションの状態に応じて動的に変化する場合があります。タブは、ユーザーの操作（クリック）を介して、またはアプリケーション内で実行されているコードによって指示されたときにアクティブになります。

各タブは、1つ以上のグループから構成され、小さな長方形の領域にキャプションと1つ以上のコントロールが含まれます。グループ内のコントロールの表現は、コントロールが使用される頻度によって異なり、DAML カスタマイズ ファイルで宣言的に構成されます。使用頻度の高いコントロールは大きくて分かりやすく、使用頻度の低いツールは小さくする必要があります。さらに、コントロールは通常、機能をより明確にするためにキャプションとペアになっています。

サイズや相対的な配置など、リボン内のコントロールの位置は、グループ要素とタブ要素を使用して設定されます。
![Sample Group](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/SampleGroup2.png "Sample Group")

<!--
### Groups
-->
### グループ
<!--
Groups are declared as lists of controls within a _groups_ container element within the _module_ DAML element :
-->
グループは、_module_ DAML 要素の _groups_ コンテナー要素のコントロールのリストとして宣言されます。

```xml
<groups>
   <group id="esri_core_DockWindows" caption="Windows" condition="esri_core_MapPane">
      <button refID="esri_core_ShowProjectDockPane" size="large" />
   </group>
   <group id="esri_core_ProjectFile" caption="Project">
      <button refID="esri_core_OpenProjectButton" size="large" />
      <button refID="esri_core_NewProjectButton" size="middle"/>
      <button refID="esri_core_SaveProjectButton" size="middle"/>
      <button refID="esri_core_SaveProjectAsButton" size="middle" separator="true"/>
      <button refID="esri_core_CloseProjectButton" size="middle"/>
      <button refID="esri_core_ProjectSettingsButton" size="middle"/>
   </group>
   <group id="esri_core_ProjectImport" caption="Import">
      <button refID="esri_core_ImportMapButton" size="large" />
   </group>
   <group id="esri_core_ProjectNewItem" caption="New">
      <button refID="esri_core_NewMapButton" size="large" />
   </group>
</groups>
```
<!--
In the example above, four groups are declared. Note that the button elements refer to previously declared buttons. While the button image is supplied elsewhere in the button declaration, the size of the button is specified on the group. Note that the same button could appear in more than one group. Any control can be added to the group; label controls, checkboxes, editboxes, and so on.  The **separator** attribute can be used to segregate multiple controls in the same group.  

The **condition** attribute is used to control whether or not the group is visible, and thus available. If no condition is specified, the group is always visible.
-->
上記の例では、4つのグループが宣言されています。ボタン要素は、以前に宣言されたボタンを参照することに注意してください。ボタン画像はボタン宣言の他の場所で提供されますが、ボタンのサイズはグループで指定されます。同じボタンが複数のグループに表示される可能性があることに注意してください。グループには任意のコントロール（ラベル コントロール、チェックボックス、編集ボックスなど）を追加できます。**separator** 属性は、同じグループ内に複数のコントロールを分離するために使用することができます。

**condition** 属性は、グループが表示されて使用可能かどうかを制御するために使用されます。コンディションが指定されていない場合、グループは常に表示されます。

<!--
### How to add a popup to a group
-->
### グループにポップアップを追加する方法

<!--
Groups may optionally support a “more” button—a small link widget located next to the group caption—that is used to show a dialog box where more obscure functions may be accessed. Use the **launcherButtonID** attribute on the group element to reference a button function.
-->
グループは、オプションで「詳細」ボタン（グループ キャプションの隣にある小さなリンク ウィジェット）をサポートします。このボタンは、あいまいな機能にアクセスできるダイアログ ボックスを表示するために使用されます。ボタン機能を参照するには、グループ要素の **launcherButtonID** 属性を使用します。

```xml
<group id="esri_mapping_navigateGroup" caption="Navigate" 
            launcherButtonID="esri_mapping_navigationOptionsButton" 
            smallImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/3DNavigationTool16.png">
   <tool refID="esri_mapping_exploreSplitButton" size="large" />
   <button refID="esri_mapping_zoomFullButton" size="small" />
   ...
</group>
```

![Group With Popup](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/GroupWithPopup2.png)

<!--
### How to modify the contents of a group
-->
### グループの内容を変更する方法
<!--
Like controls, existing groups can be modified using DAML files. The following example removes a button from an existing group:
-->
コントロールと同様に、既存のグループは DAML ファイルを使用して変更できます。次の例では、既存のグループからボタンを削除します。

```xml
<updateModule refID="esrimappingExtension">
   <groups>
      <updateGroup refID="ESRImappingFindGroup">
         <deleteButton refID="ESRImappingFindButton"/>
      </updateGroup>
   </groups>
</updateModule>
```

<!--
### Subgroups
-->
### サブグループ
<!--
Subgroups are optionally declared inside groups. Subgroups provide finer control over ribbon scaling and ensure that the user experience is optimal when the application window is resized. Each subgroup can hold up to 3 controls. 
-->
サブグループは、オプションでグループ内で宣言されます。サブグループを使用すると、リボンのスケーリングをより細かく制御でき、アプリケーション ウィンドウのサイズが変更されたときにユーザー エクスペリエンスが最適化されます。各サブグループは、最大3つのコントロールを保持できます。
```xml
<subgroups>
    <!-- Can only have 3 items in a subgroup-->
    <subgroup id="esri_core_editBtns" size="MediumThenSmallWhenSmall" verticalAlignment="Center" >
		<button refID="esri_core_editCutButton"/>
		<button refID="esri_core_editCopyButton"/>
		<button refID="esri_core_editCopyPaths"/> 
    </subgroup>
</subgroups>
```
<!--
A subgroup has two attributes: `size` and `verticalAlignment`.  `verticalAlignment` can be "Center" or "Top" (Default)
`size' can be one of the following:
-->
サブグループには、`size` と `verticalAlignment` の2つの属性があります。`verticalAlignment` は「Center」または「Top」（デフォルト）を設定できます。
`size` は次のいずれかになります。

<!--
|  **size Attribute**                 | **Description**                                                                                                                                                                                                                                                                                         |   
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| AlwaysLarge                         | Child controls always use a *Large* variant size no matter what the ribbon size is.   																																																					| 
| AlwaysMedium                        | Child controls always use a *Medium* variant size no matter what the ribbon size is. 																																																					| 
| AlwaysSmall                         | Child controls always use a *Small* variant size no matter what the ribbon size is.   																																																					| 
| Default                             | Child controls use a *Large* variant size when the ribbon size is *Large*. They change to a *Medium* variant size when the ribbon size is *Medium*. They change to a *Small* variant size when the ribbon size is *Small*. This option provides the largest number of variants for child controls.   	| 
| LargeThenMediumWhenMedium           | Child controls use a *Large* variant size when the ribbon size is *Large*. They change to a *Medium* variant size when the ribbon size is *Medium* or *Small*.																																			| 
| LargeThenMediumWhenSmall            | Child controls use a *Large* variant size when the ribbon size is *Large* or *Medium*. They change to a *Medium* variant size when the ribbon size is *Small*.																																			| 
| LargeThenSmallWhenMedium            | Child controls use a *Large* variant size when the ribbon size is *Large*. They change to a *Small* variant size when the ribbon size is *Medium* or *Small*. 																																			| 
| LargeThenSmallWhenSmall             | Child controls use a *Large* variant size when the ribbon size is *Large* or *Medium*. They change to a *Small* variant size the ribbon size is *Small*. 																																				| 
| MediumThenSmallWhenMedium           | Child controls use a Medium variant size when the ribbon size is *Large*. They change to a *Small* variant size when the ribbon size is *Medium* or *Small*. 																																			| 
| MediumThenSmallWhenSmall            | Child controls use a Medium variant size when the ribbon size is *Large* or *Medium*. They change to a *Small* variant size the ribbon size is *Small*.   																																				| 
-->
|  **size 属性**                 | **説明**                                                                                                                                                                                                                                                                                         |   
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| AlwaysLarge                         | 子コントロール は、リボン サイズに関係なく、常に *Large* 可変サイズを使用します。  																																																					| 
| AlwaysMedium                        | 子コントロールは、リボン サイズに関係なく、常に *Medium* 可変サイズを使用します。 																																																					| 
| AlwaysSmall                         | 子コントロール は、リボン サイズに関係なく、常に *Small* 可変サイズを使用します。   																																																					| 
| Default                             | リボン サイズが *Large* の場合、子コントロールは *Large* 可変サイズを使用します。 リボン サイズが *Medium* の場合、それらは *Medium* 可変サイズに変更されます。 リボン サイズが *Small* の場合、それらは *Small* 可変サイズに変更されます。このオプションは、子コントロールに可変の最大値を提供します。   	| 
| LargeThenMediumWhenMedium           | リボン サイズが *Large* の場合、子コントロールは *Large* 可変サイズを使用します。リボン サイズが *Medium* または *Small* の場合、それらは *Medium* 可変サイズに変更されます。																																			| 
| LargeThenMediumWhenSmall            | リボン サイズが *Large* または *Medium* の場合、子コントロールは *Large* 可変サイズを使用します。リボン サイズが *Small* の場合、それらは *Medium* 可変サイズに変更されます。																																			| 
| LargeThenSmallWhenMedium            | リボン サイズが *Large* の場合、子コントロールは *Large* 可変サイズを使用します。リボン サイズが *Medium* または *Small* の場合、それらは *Small* 可変サイズに変更されます。 																																			| 
| LargeThenSmallWhenSmall             | リボン サイズが *Large* または *Medium* の場合、子コントロールは *Large* 可変サイズを使用します。リボン サイズが *Small* の場合、*Small* 可変サイズに変更されます。 																																				| 
| MediumThenSmallWhenMedium           | リボン サイズが *Large* の場合、子コントロールは *Medium* 可変サイズを使用します。リボン サイズが *Medium* または *Small* の場合、それらは *Small* 可変サイズに変更されます。 																																			| 
| MediumThenSmallWhenSmall            | リボン サイズが *Large* または *Medium* の場合、子コントロールは *Medium* 可変サイズを使用します。リボン サイズが　*Small* である場合、*Small* 可変サイズに変更されます。   																																				| 

![Subgroups.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/subgroups.png "Subgroups") 
![Subgroups2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/subgroups2.png "Subgroups")
![Subgroups3.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/subgroups3.png "Subgroups")
![Subgroups4.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/subgroups4.png "Subgroups")

<!--
Multiple subgroups can be declared within a group. 
-->
グループ内で複数のサブグループを宣言できます。

```xml
<subgroups>
	  	  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup1" verticalAlignment="Top" size="Default">
			<button refID="esri_datasourcesraster_georefAutoFitToRefButton"/>
			<button refID="esri_datasourcesraster_georefImportControlPointsButton"/>
			<button refID="esri_datasourcesraster_georefAddControlPointsButton" separator="false" />
		  </subgroup>
		  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup2" verticalAlignment="Center" size="LargeThenSmallWhenMedium">
			<gallery refID="esri_datasourcesraster_georefXformTypesGallery"/>
			<button refID="esri_datasourcesraster_georefAutoAdjustButton" separator="false" />	
		  </subgroup>        
		  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup3" verticalAlignment="Top" size="MediumThenSmallWhenSmall">
			<button refID="esri_datasourcesraster_georefUpdateDisplayButton"/>
			<button refID="esri_datasourcesraster_georefResetXformButton"/>	
		  </subgroup> 
</subgroups>
```
<!--
Each of the subgroup can then be placed in a desired group(s).
-->
次に、各サブグループを目的のグループに配置できます。

```xml
<group id="esri_datasourcesraster_georefAdjustGroup" caption="Adjust" smallImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/RasterGeoRefTransform16.png">
	        <subgroup refID="esri_datasourcesraster_georefAdjustSubGroup1"/>
			<subgroup refID="esri_datasourcesraster_georefAdjustSubGroup2"/>
			<subgroup refID="esri_datasourcesraster_georefAdjustSubGroup3"/>
</group>
```

<!--
### Tabs
-->
### タブ
<!--
Once a group is declared, it can be referenced and placed on tabs. Tabs are declared as lists of groups within a tab's collection element. In the following example, previously declared groups are added to a new tab labeled “Map”.
-->
グループが宣言されると、それを参照してタブに配置できます。タブは、タブのコレクション要素内のグループのリストとして宣言されます。次の例では、以前に宣言されたグループが「Map」というラベルの付いた新しいタブに追加されます。
```xml
<tabs>
   <tab id="esri_core_MapTab" caption="Map" condition="esri_core_MapPane" keytip="M">
      <group refID="esri_core_NavigateGroup" />
      <group refID="esri_core_MapGroup" />
      <group refID="esri_core_ViewGroup" />
      <group refID="esri_core_SelectionGroup"/>
      <group refID="esri_core_InquiryGroup"/>
      <group refID="esri_core_MapWindowsGroup"/>
   </tab>
</tabs>
```
<!--
Like controls, a tab’s relevance can be governed using a condition. The **condition** attribute is used to control whether or not the tab is visible, and thus available. Conditions are not used to control tab activation, only tab availability. If no condition is specified, the tab is always visible.

To support accessibility, an appropriate **keytip** should be supplied for each tab. The characters chosen should make sense and should conflict with any existing keytips; keytips can consist of multiple characters to disambiguate if necessary.
-->
コントロールと同様に、タブの関連性はコンディションを使用して管理できます。**condition** 属性は、タブが表示、利用可能であるか否かを制御するために使用されます。コンディションはタブのアクティブ化の制御には使用されず、タブが利用可能かのみを制御します。コンディションが指定されていない場合、タブは常に表示されます。

アクセシビリティをサポートするには、適切なキーチップを各タブに提供する必要があります。選択した文字は意味があり、既存のキーチップと異なる必要があります。キーチップは、必要に応じて曖昧さをなくすために複数の文字で構成できます。

<!--
### Tab groups
-->
### タブグループ

<!--
Collections of related tabs can be grouped together in colored, named groups to improve clarity. These collections are called tab groups. In the ribbon displayed below, there is a tab group containing three tabs called FEATURE LAYER. 
-->
関連するタブのコレクションは、色分けされた名前の付いたグループにまとめてグループ化して、明確にすることができます。これらのコレクションはタブ グループと呼ばれます。下に表示されているリボンには、FEATURE LAYER という3つのタブを含むタブ グループがあります。

![TabGroup](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/FeatureLayer2.png)

<!--
Tab groups are declared within a tabGroups collection element and consist of an **ID**, a **color**, and a **caption**. Tabs are associated with a tab group using the **tabGroupID** attribute. The DAML below creates the tabs and tab group as displayed above. 
-->
タブ グループは tabGroups コレクション要素内で宣言され、ID、色、およびキャプションで構成されます。タブは、tabGroupID 属性を使用してタブ グループに関連付けられます。以下の DAML は、上に表示されているようなタブとタブ グループを作成します。

```xml
<tabGroups>
   <tabGroup caption="Feature Layer" id="esri_mapping_featureLayerTabGroup">
      <color A="255" R="238" G="170" B="90" />
      <borderColor A="0" R="251" G="226" B="195" />
   </tabGroup>
</tabGroups>
<tabs>
   <tab id="esri_mapping_featureLayerAppearanceTab" caption="Appearance" condition="esri_mapping_onlyFeatureLayersSelectedCondition" tabGroupID="esri_mapping_featureLayerTabGroup">
      <group refID="esri_mapping_layerScaleVisibilityGroup"/>
      <group refID="esri_mapping_layerEffectsGroup" />
      <group refID="esri_mapping_layerSymbology" />
      <group refID="esri_mapping_layerExtrusion" />
      <group refID="esri_mapping_layer3DGroup" />
   </tab>
   <tab id="esri_mapping_labelingTab" caption="Labeling" condition="esri_mapping_onlyFeatureLayersSelectedCondition" tabGroupID="esri_mapping_featureLayerTabGroup">
      <group refID="esri_mapping_labelingLayerGroup" />
      <group refID="esri_mapping_labelingLabelClassGroup" />
      <group refID="esri_mapping_labelingScalesGroup" />
      <group refID="esri_mapping_labelingTextSymbolGroup" />
      <group refID="esri_mapping_labelingPlacementStyleGroup" />
      <group refID="esri_mapping_labelingMapGroup" />
   </tab>
   <tab id="esri_mapping_featureLayerDataTab" caption="Data" condition="esri_mapping_onlyFeatureLayersSelectedCondition" tabGroupID="esri_mapping_featureLayerTabGroup">
      <group refID="esri_mapping_layerDefQueryGroup" />
      <group refID="esri_mapping_featureLayerAttributeGroup" />
      <group refID="esri_mapping_layerSelectionGroup"/>
      <group refID="esri_mapping_designViewGroup"/>
      <group refID="esri_mapping_layerRelationshipsGroup"/>
      <group refID="esri_mapping_layerToolsGroup"/>
   </tab>
</tabs>
```

<!--
Tab groups are typically used in situations where the user temporarily enters a mode, such as editing graphic elements. Tab groups are not typically used with tabs that are always visible (global tabs).
-->
通常、タブ グループは、グラフィック エレメントの編集など、ユーザーが一時的なモードに入る状況で使用されます。通常、タブ グループは、常に表示されるタブ（グローバル タブ）では使用されません。

<!--
### Toolbars
-->
### ツールバー
<!--
The ribbon group supports an inner collection and grouping of buttons into a toolbar. Toolbars are purely declarative and support multiple groups. The group definition describes what the toolbar looks like. Use the appropriate control element with a refID to specify the elements you want to appear in the toolbar. The example below shows a toolbar with several comboboxes and buttons.
-->
リボン グループは、ツールバーへのボタンの内部コレクションとグループ化をサポートします。ツールバーは純粋に宣言型であり、複数のグループをサポートしています。グループ定義は、ツールバーの外観を設定します。適切なコントロール要素を refID とともに使用して、ツールバーに表示する要素を指定します。以下の例は、いくつかのコンボボックスとボタンを備えたツールバーを示しています。

![Toolbar](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/Toolbar2.png)

```xml
<toolbars>
   <toolbar id="esri_mapping_labelTextSymbolFontToolbar">
      <group>
         <comboBox refID="esri_mapping_labelTextSymbolFontFamilyComboBox" />
         <comboBox refID="esri_mapping_labelTextSymbolFontSizeComboBox" size="small" />
         <button refID="esri_mapping_labelTextSymbolIncreaseSizeButton" size="small" />
         <button refID="esri_mapping_labelTextSymbolDecreaseSizeButton" size="small" />
      </group>
      <group>
         <customControl refID="esri_mapping_labelTextSymbolColorPicker" size="small" />
         <button refID="esri_mapping_labelTextSymbolBoldButton" size="small" />
         <button refID="esri_mapping_labelTextSymbolItalicButton" size="small" />
         <button refID="esri_mapping_labelTextSymbolUnderlineButton" size="small" />
      </group>
   </toolbar>
</toolbars>
```

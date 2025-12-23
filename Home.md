## ArcGIS Pro 3.6 SDK for .NET
```
ArcGIS Pro Version: 3.6.0.59527
```
<!--
Extend ArcGIS Pro with the ArcGIS Pro SDK for Microsoft .NET.  The ArcGIS Pro SDK provides four main extensibility patterns:  add-ins, managed configurations, plugin datasources and CoreHost applications.  You can leverage modern .NET features and patterns such as Task Asynchronous Programming (TAP), LINQ, WPF Binding, and MVVM to build integrated 2D and 3D add-ins with the ArcGIS Pro APIs.
-->
ArcGIS Pro SDK for Microsoft .NET を使用して ArcGIS Pro を拡張することができます。 ArcGIS Pro SDK には、アドイン、構成管理、プラグイン データソース、および CoreHost アプリケーションという 4 つの主要な拡張パターンが用意されています。タスク非同期プログラミング（TAP）、LINQ、WPF バインディング、MVVM などの最新の .NET 機能およびパターンを活用し、ArcGIS Pro API を使用して 2D および 3D アドインを構築することができます。

********

<!--
**In this topic**    
-->
**トピック**
<!--
* [Overview of the ArcGIS Pro SDK](#overview-of-the-arcgis-pro-sdk)
   * [Requirements](#requirements)
   * [ArcGIS Pro API](#arcgis-pro-api)
       * [Core](#core)
       * [Extensions](#extensions)
       * [Extensions with no public API](#extensions-with-no-public-api)
       * [ArcGIS Pro Extensions NuGet](#arcgis-pro-extensions-nuget)
* [What's New for Developers at 3.6](#whats-new-for-developers-at-36)
  * [ArcGIS Pro 3.3.3 and 3.4.1 Patches](#arcgis-pro-333-and-341-patches)
* [Installing ArcGIS Pro SDK for .NET](#installing-arcgis-pro-sdk-for-net)
* [Release notes](#release-notes)
   * [ArcGIS Pro SDK for .NET components](#arcgis-pro-sdk-for-net-components)
       * [ArcGIS Pro SDK for .NET templates](#arcgis-pro-sdk-for-net-templates)
       * [ArcGIS Pro SDK for .NET utilities](#arcgis-pro-sdk-for-net-utilities)
       * [ArcGIS Pro SDK for .NET Migration](#arcgis-pro-sdk-for-net-migration)
   * [Previous versions](#previous-versions)
* [Resources](#resources) 

-->

- [ArcGIS Pro 3.5 SDK for .NET](#arcgis-pro-35-sdk-for-net)
- [ArcGIS Pro SDK の概要](#arcgis-pro-sdk-の概要)
  - [開発要件](#開発要件)
    - [ArcGIS Pro](#arcgis-pro)
    - [サポートするオペレーティング システム](#サポートするオペレーティング-システム)
    - [サポートする .NET](#サポートする-net)
    - [サポートする統合開発環境](#サポートする統合開発環境)
    - [サードパーティー アセンブリー](#サードパーティー-アセンブリー)
  - [ArcGIS Pro API](#arcgis-pro-api)
    - [Core](#core)
    - [エクステンション](#エクステンション)
    - [パブリック API を持たないエクステンション](#パブリック-api-を持たないエクステンション)
    - [ArcGIS Pro Extensions NuGet](#arcgis-pro-extensions-nuget)
- [3.6 での開発者向けの新機能](#36-での開発者向けの新機能)
    - [1. API の機能拡張:](#1-api-の機能拡張)
    - [2. SDK リソース](#2-sdk-リソース)
    - [ArcGIS Pro 3.3.3 および 3.4.1 のパッチ](#arcgis-pro-333-および-341-のパッチ)
- [ArcGIS Pro SDK for .NET のインストール](#arcgis-pro-sdk-for-net-のインストール)
- [リリースノート](#リリースノート)
  - [ArcGIS Pro SDK for .NET コンポーネント](#arcgis-pro-sdk-for-net-コンポーネント)
    - [ArcGIS Pro SDK for .NET テンプレート](#arcgis-pro-sdk-for-net-テンプレート)
    - [ArcGIS Pro SDK for .NET ユーティリティー](#arcgis-pro-sdk-for-net-ユーティリティー)
    - [ArcGIS Pro SDK for .NET 移行](#arcgis-pro-sdk-for-net-移行)
  - [過去バージョン](#過去バージョン)
- [開発リソース](#開発リソース)


<!--
## Overview of the ArcGIS Pro SDK
-->
## ArcGIS Pro SDK の概要

<!--
### Requirements
-->
### 開発要件

#### ArcGIS Pro

* ArcGIS Pro 3.6

<!--
#### Supported platforms
-->
#### サポートするオペレーティング システム

* Windows 11 Home, Pro, Enterprise (64 bit)

<!--
#### Supported .NET
-->
#### サポートする .NET

<!--
* Microsoft .NET Runtime 8.0.0 or better. [Download .NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
-->
Microsoft .NET Runtime 8.0.0 または それ以上が必要です。[.NET 8.0 のダウンロード](https://dotnet.microsoft.com/ja-jp/download/dotnet/8.0)

<!--
#### Supported IDEs
-->
#### サポートする統合開発環境

<!--
* Visual Studio 2022 (v17.13 or higher)  
   * Community Edition  
   * Professional Edition  
   * Enterprise Edition  
-->
* Visual Studio 2022 (バージョン 17.13 以降)
   * Community Edition  
   * Professional Edition  
   * Enterprise Edition  

<!--
#### Third party assemblies
-->
#### サードパーティー アセンブリー
_**Newtonsoft Json**_  
<!--
* At 3.6, ArcGIS Pro is using version 13.0.3.27908 of the Newtonsoft Json NuGet. If you require Newtonsoft NuGet in your add-ins it is recommended to use the same version.  
-->
* ArcGIS Pro 3.6 では、Newtonsoft Json NuGet のバージョン 13.0.3.27908 を使用しています。アドイン で Newtonsoft NuGet が必要な場合は、同じバージョンの Newtonsoft Json を使うことを推奨します。

_**WebView2**_  
<!--
* Add-in developers can use the new WebViewBrowser control based on Microsoft Edge WebView2. Microsoft Edge WebView2 Runtime version 132 or later is required.
-->
* アドイン開発者は、Microsoft Edge WebView2 ベースの新しい WebViewBrowser コントロールを使用できます。 Microsoft Edge WebView2 Runtime バージョン 132 以降が必要です。

<!--
[ArcGIS Pro system requirements](https://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm) 
-->
[ArcGIS Pro システム要件](https://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm)

### ArcGIS Pro API

<!--
The ArcGIS Pro APIs are _managed .NET assemblies_ which are installed with each ArcGIS Pro installation. Intermediary assemblies containing .NET metadata or PIAs (Primary Interop Assemblies) are not required.

Add any of the ArcGIS Pro managed assemblies that comprise its API as references directly in your Visual Studio add-in projects.
-->

ArcGIS Pro API は、ArcGIS Pro のインストールごとにインストールされる _マネージド .NET アセンブリー_ です。.NET メタデータまたは PIA (Primary Interop Assemblies) を含む中間アセンブリーは必要ありません。

API を構成する ArcGIS Pro マネージド アセンブリーを、Visual Studio アドイン プロジェクトで直接参照として追加します。
<!--
A complete list of the ArcGIS Pro assemblies in the public API is provided below. Consult the online [API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference) for specific details of each assembly:
-->
パブリックAPI に含まれる ArcGIS Pro アセンブリ の完全なリストを以下に示します。各アセンブリーの具体的な詳細については、オンラインの [API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference) を参照してください。

#### Core

<!--
Core assemblies are located in the {ArcGIS Pro Installation folder}\bin.
-->
Core アセンブリーは {ArcGIS Pro インストール フォルダ}\bin にあります。

<!--
Assembly           | Description
------------------------| -------------
ArcGIS.Core.dll        | Provides CIM, Geodatabase, Geometry and Utility Network APIs.
ArcGIS.CoreHost.dll | Provides Host.Initialize to initialize ArcGIS.Core.dll for stand-alone use.
ArcGIS.Desktop.Framework.dll        | Provides the application framework to include add-in contracts, DAML support, and base classes. This assembly **must be referenced** by every add-in.
ESRI.ArcGIS.ItemIndex.dll       | Provides functionality to create and work with Custom items.


-->
アセンブリ           | 説明
------------------------| -------------
ArcGIS.Core.dll        | Provides CIM, Geodatabase, Geometry Utility Network API を提供します。
ArcGIS.CoreHost.dll | スタンド アロンで利用するために ArcGIS.Core.dll を初期化するための Host.Initialize を提供します。
ArcGIS.Desktop.Framework.dll        | アドイン コントラクト、DAMLサポート、および基本クラスを含めるめのアプリケーション フレームワークを提供します。このアセンブリは、すべてのアドインによって**参照される必要があります**。
ESRI.ArcGIS.ItemIndex.dll       | カスタム アイテムを作成および操作する機能を提供します。


<!--
#### Extensions
-->
### エクステンション

<!--
Major subsystems within ArcGIS Pro are organized into units called extensions. Extension assemblies are located in the {ArcGIS Pro Installation folder}\bin\Extensions folder in their own individual subfolder. 
Extension subfolder names are logically named for the unit of functionality they represent, for example, Mapping, Editing, Layout, and so on.
-->
ArcGIS Pro 内の主要なサブシステムは、エクステンションと呼ばれる単位で構成されています。Extension アセンブリは、{ArcGIS Pro インストール フォルダ}\bin\Extensions フォルダ内の個々のサブフォルダにあります。
Extension サブフォルダは、例えば、Mapping, Editing, Layout などのように、それらが表す機能単位に合わせて論理的に命名されています。

<!--
Assembly           | Description
------------------------| -------------
ArcGIS.Desktop.Catalog.dll   | Provides access to project content items (map items, layout items, style items, folder items, and so on).
ArcGIS.Desktop.Core.dll    | Provides functionality to create and manage projects, access to events associated with the current project, and the ability to execute geoprocessing tools.
ArcGIS.Desktop.DataReviewer.dll | Provides functionality to establish and manage Reviewer results, sessions, and batch jobs in a project. **(Deprecated)**
ArcGIS.Desktop.Editing.dll        | Provides access to the editing environment and core editing functionality required for custom edit tool implementations.
ArcGIS.Desktop.Extensions.dll        | Provides extension methods for other ArcGIS Pro classes. Provides a base class for custom map tools.
ArcGIS.Desktop.Geoprocessing.dll        | Provides access to geoprocessing history items stored in the project. (Note: Adds a reference to ArcGIS.Desktop.Core.dll to execute geoprocessing tools.)
ArcGIS.Desktop.KnowledgeGraph.dll        | Provides access to KnowledgeGraphs in maps and link charts.
ArcGIS.Desktop.Layouts.dll        | Provides functionality for manipulating elements on a layout and exporting to a variety of image formats.
ArcGIS.Desktop.Mapping.dll        | Provides types to create maps and layers, label features, perform query operations, and visualize them in 2D or 3D. Provides a raster API to create raster layers and customize raster rendering, and an API to manage styles, style items, and symbols.
ArcGIS.Desktop.TaskAssistant.dll        | Provides the Tasks framework, allowing developers to access, open, close, or export task items.
ArcGIS.Desktop.Workflow.Client.dll       | Provides functionality to retrieve job id and connection information for Workflow Manager.


-->
アセンブリ           | 説明
------------------------| -------------
ArcGIS.Desktop.Catalog.dll   | プロジェクト コンテンツ アイテム（マップ アイテム、レイアウト アイテム、スタイル アイテム、フォルダー アイテムなど）へのアクセスを提供します。
ArcGIS.Desktop.Core.dll    | プロジェクトを作成および管理する機能、現在のプロジェクトに関連付けられているイベントへのアクセス、およびジオプロセシング ツールを実行する機能を提供します。
ArcGIS.Desktop.DataReviewer.dll | プロジェクトのレビュアーの結果、セッション、およびバッチ ジョブを確立および管理する機能を提供します。**(非推奨)**
ArcGIS.Desktop.Editing.dll        | カスタム編集ツールの実装に必要な編集環境とコア編集機能へのアクセスを提供します。
ArcGIS.Desktop.Extensions.dll        | 他の ArcGIS Pro クラスのエクステンション メソッドを提供します。カスタム マップ ツールの基本クラスを提供します。
ArcGIS.Desktop.Geoprocessing.dll        | プロジェクトに保存されているジオプロセシングの履歴アイテムへのアクセスを提供します。（注：ジオプロセシング ツールを実行するための ArcGIS.Desktop.Core.dll への参照を追加）
ArcGIS.Desktop.KnowledgeGraph.dll        | KnowledgeGraph のマップやリンク チャートにアクセスできます。
ArcGIS.Desktop.Layouts.dll        | レイアウト上の要素を操作し、さまざまな画像形式にエクスポートするための機能を提供します。
ArcGIS.Desktop.Mapping.dll        | マップとレイヤーの作成、フィーチャのラベル付け、クエリー操作の実行、およびそれらを2Dまたは3Dで視覚化するための型を提供します。ラスター レイヤーを作成してラスター レンダリングをカスタマイズするためのラスター API と、スタイル、スタイル アイテム、およびシンボルを管理するための API を提供します。
ArcGIS.Desktop.TaskAssistant.dll        | タスク フレームワークを提供し、開発者がタスク アイテムにアクセス、開く、閉じる、またはエクスポートできるようにします。
ArcGIS.Desktop.Workflow.Client.dll       | Workflow Manager のジョブ ID と接続情報を取得する機能を提供します。

<!--
#### Extensions with no public API
-->
### パブリック API を持たないエクステンション

<!--
There are extension assemblies in {ArcGIS Pro Installation folder}\bin\Extensions subfolders) that do not have a public API. They are currently for Esri internal use only.
-->
{ArcGIS Pro インストール フォルダ}\bin\Extensions サブフォルダには、パブリック API を持たない Extension アセンブリがあります。これらは現在 Esri 内部でのみ使用されています。

* ArcGIS.Desktop.Analyst3D.dll
* ArcGIS.Desktop.Assistant.dll
* ArcGIS.Desktop.Aviation.dll
* ArcGIS.Desktop.Bathymetry.dll
* ArcGIS.Desktop.BusinessAnalyst.dll
* ArcGIS.Desktop.CAD.dll
* ArcGIS.Desktop.Charts.dll
* ArcGIS.Desktop.DataEngineering.dll
* ArcGIS.Desktop.DataSourcesRaster.dll
* ArcGIS.Desktop.Defense.dll
* ArcGIS.Desktop.DefenseMapping.dll
* ArcGIS.Desktop.Editing.PushPull.dll
* ArcGIS.Desktop.FullMotionVideo.dll
* ArcGIS.Desktop.GAWizard.dll
* ArcGIS.Desktop.GeoProcessing.BDC.dll
* ArcGIS.Desktop.GeoProcessing.SAModels.dll
* ArcGIS.Desktop.Geostatistics.dll
* ArcGIS.Desktop.Indoors.dll
* ArcGIS.Desktop.Intelligence.dll
* ArcGIS.Desktop.Intelligence.Common.dll
* ArcGIS.Desktop.LocationReferencing.dll
* ArcGIS.Desktop.Maritime.dll
* ArcGIS.Desktop.Metadata.dll
* ArcGIS.Desktop.MotionImagery.dll
* ArcGIS.Desktop.NeighborhoodExplorer.dll
* ArcGIS.Desktop.NetworkAnalysis.Facility.dll
* ArcGIS.Desktop.NetworkAnalysis.NetworkDiagrams.dll
* ArcGIS.Desktop.NetworkAnalysis.Transportation.dll
* ArcGIS.Desktop.Search.dll
* ArcGIS.Desktop.Sharing.dll
* ArcGIS.Desktop.SpaceTimeCube.dll
* ArcGIS.Desktop.TerritoryDesign.dll

<!--
Note: Static string resource properties and image resources included within the public API assemblies are for Esri internal use only. They are not intended for use in third-party add-ins. 
-->
注: パブリック API アセンブリーに含まれる静的文字列リソース プロパティおよびイメージ リソースは、Esri 内部での使用のみを目的としています。サードパーティのアドインでの使用は意図していません。

#### ArcGIS Pro Extensions NuGet

<!--
The ArcGIS Pro Extensions NuGet contains all the Pro API assemblies needed to compile your Add-ins and Configurations and offers an alternate way to reference the ArcGIS Pro assemblies in your add-in and configuration over traditional file based references. 
-->
ArcGIS Pro Extensions NuGet には、アドイン や 構成 のコンパイルに必要なすべての Pro API アセンブリーが含まれており、従来のファイル ベースの参照に代わり、アドイン や 構成 で ArcGIS Pro アセンブリーを参照する方法を提供します。

<!--
To use the ArcGIS Pro Extensions NuGet, set the NuGet Package Management format setting in Visual Studio to be PackageReference.
-->
ArcGIS Pro Extensions の NuGet を使用するには、Visual Studio の NuGet パッケージ管理形式の設定を PackageReference にします。

<!--
[ProGuide: ArcGIS Pro Extensions NuGet](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet)

-->
[ProGuide: ArcGIS Pro Extensions NuGet](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet)

<!--
## What's New for Developers at 3.6
-->
## 3.6 での開発者向けの新機能


<!--
#### 1. API enhancements
-->
#### 1. API の機能拡張:
<!--
At 3.6 you can take advantage of API enhancements for: <br/>
-->
3.6 では、以下のような API の機能拡張を利用することができます: <br/>

**Knowledge Graph:**
<!--
* Knowledge Graph analytical functions to include Centrality and Filtered Find Paths, FFP, computations.
* Editing enhancements for adding relationships and provenance.
-->
* ナレッジ グラフ解析機能に中心性分析およびフィルタリングされたパス探索 (FFP) 計算を追加
* リレーションシップと来歴の追加に関する編集機能の強化

**3D Analyst:**
<!--
* Selection of LAS points via a spatial filter.
-->
* 空間フィルターを用いた LAS ポイントの選択

**Editing:**
<!--
* Activation of default template without changing the current active tool.
* Add Z vertex changes to sketch update/modified events.
* Activate single workspace editing mode.
-->
* 現在アクティブなツールを変更せずにデフォルト テンプレートを有効化
* Z 頂点の変更をスケッチの更新/変更イベントに追加
* 単一ワークスペース編集モードを有効

**Framework:**
<!--
* Support Side-by-Side loading of addins to support isolation.
* Support addin sign-in using an Azure key vault.
-->
* 隔離をサポートするため、アドインの並列読み込みをサポート
* Azure Key Vault を使用したアドインのサインインをサポート

**Geometry:**
<!--
* ProjectEx performance improvements.
* Use of .gsb's (grid based files) for specifying geographic transformations.
-->
* ProjectEx のパフォーマンス向上
* 地理変換を指定するための .gsb (グリッドベースファイル) の使用

**Map Authoring:**
<!--
* Add finer-grained control of layer properties with Bulk Layer Create via use of LayerCreationParams derived classes to set additional properties.
* Addition of Feature drawing order functionality to the api.
* Use of arcade expressions with class break renderers.
* Use of non-recycling cursors for search.
* Export map scene contents to glTF.
-->
* レイヤー プロパティのより細かい制御を追加するため、LayerCreationParams 派生クラスを使用した一括レイヤー作成により追加プロパティを設定
* API にフィーチャ描画順序機能を追加
* クラス別レンダラーでの Arcade 式の使用
* 検索用非リサイクル カーソルの使用
* マップ シーンを glTF 形式でエクスポート

**Layout and Reports:**
<!--
* Configure custom report templates.
-->
*  カスタム レポート テンプレートの設定

**Data Reviewer:**
<!--
* Data quality workflows and related tools based on the Reviewer Workspace are deprecated. As a result, the Data Reviewer Assembly and Namespaces will be removed at an ArcGIS Pro 4.0, the next major release. Starting at 3.6, it is recommended that users migrate to ArcGIS Data Reviewer attribute rules-based workflows. [Learn more about migrating to attribute rules](https://www.esri.com/arcgis-blog/products/data-reviewer/data-management/migrating-to-attributes-rules-using-arcgis-data-reviewer/)
-->
* Reviewer Workspace に基づくデータ品質ワークフローおよび関連ツールは非推奨となります。その結果、Data Reviewer アセンブリーおよびネームスペースは、次期メジャー リリースである ArcGIS Pro 4.0 で削除されます。3.6 以降、ユーザーは ArcGIS Data Reviewer の属性ルールベースのワークフローへの移行を推奨します。[属性ルールへの移行について詳しくはこちら](https://www.esri.com/arcgis-blog/products/data-reviewer/data-management/migrating-to-attributes-rules-using-arcgis-data-reviewer/)

<!--
A complete list of the API enhancements is provided in the [API Changes section of the API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15120.html).
-->
API の機能強化の完全なリストは、[API リファレンスの API Changes セクション](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15120.html)で確認できます。

<!--
#### 2. SDK Resources
-->
#### 2. SDK リソース
<!--
There are many ProConcepts, ProGuide, ProSnippets, and samples to help you get up and running with the new SDK features. Updates to the SDK Resources include, but are not limited to: 
-->
Pro のコンセプト、ガイド、スニペット、サンプルが多数用意されており、SDK の新機能を使いこなすのに役立ちます。SDK リソースの更新内容は以下の通りですが、これらに限定されるものではありません。
<!--
* [ProConcepts: Develop Add-ins with Copilot](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-develop-addins-with-copilot)
* [ProGuide: Writing an Add-in with Copilot](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-writing-an-addin-with-copilot)
* [ProConcepts: Editing](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Editing)
* [ProConcepts Geodatabase](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase)
* [ProConcepts: Map Authoring](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Map-Authoring)
* [ProConcepts: 3D-Analyst Layers](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3D-Analyst-Layers)
* [ProConcepts: Knowledge Graph](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Knowledge-Graph)
* [ProSnippets: Knowledge Graph](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-KnowledgeGraph)
* The [Pro Community Samples](https://github.com/Esri/arcgis-pro-sdk-community-samples) and [Snippets](https://github.com/Esri/arcgis-pro-sdk-snippets)
-->
* [ProConcepts: Develop Add-ins with Copilot](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-develop-addins-with-copilot)
* [ProGuide: Writing an Add-in with Copilot](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-writing-an-addin-with-copilot)
* [ProConcepts: Editing](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Editing)
* [ProConcepts Geodatabase](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase)
* [ProConcepts: Map Authoring](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Map-Authoring)
* [ProConcepts: 3D-Analyst Layers](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3D-Analyst-Layers)
* [ProConcepts: Knowledge Graph](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Knowledge-Graph)
* [ProSnippets: Knowledge Graph](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-KnowledgeGraph)
* The [Pro Community Samples](https://github.com/Esri/arcgis-pro-sdk-community-samples) and [Snippets](https://github.com/Esri/arcgis-pro-sdk-snippets)

<!--
#### ArcGIS Pro 3.3.3 and 3.4.1 Patches
-->
#### ArcGIS Pro 3.3.3 および 3.4.1 のパッチ

<!--
**AllSource 1.2 and 1.3 users**:
For users installing both the ArcGIS Pro and AllSource patches (whether 3.3.3 and 1.2.1 or 3.4.1 and 1.3.1) you may encounter an issue with the RegisterAddin.exe file association for `.esriAddinX` and `.proConfigX` files being broken. Please refer to this KB article for more information: [Restore RegisterAddin.exe file association for ArcGS Pro SDK Addins and Configurations](https://support.esri.com/en-us/knowledge-base/restore-registeraddin-file-association-for-arcgs-pro-sd-000034714)

**ArcGIS Pro Extensions NuGet Users**:
If you are using ArcGIS Pro Extensions NuGet with ArcGIS Pro 3.3 or 3.4, and you install the ArcGIS Pro 3.3.3 or 3.4.1 patch you may encounter an issue where the addin or configuration is no longer registered to the default well-known folder during compilation. This will affect your ability to debug your addins and configurations. To fix this issue, please upgrade your Esri.ArcGISPro.Extensions30 NuGet to either of Esri.ArcGISPro.Extensions30 3.3.3 or 3.4.1 depending on your ArcGIS Pro release.

-->
**AllSource 1.2 および 1.3 ユーザー**：
ArcGIS Pro と AllSource の両方のパッチ（3.3.3 と 1.2.1、または 3.4.1 と 1.3.1）をインストールする場合、RegisterAddin.exe の `.esriAddinX` ファイルと `.proConfigX` ファイルの関連付けが壊れるという問題が発生する可能性があります。詳細については、この KB 記事を参照してください： [ArcGS Pro SDK Addins and Configurations の RegisterAddin.exe ファイルの関連付けを復元する](https://support.esri.com/en-us/knowledge-base/restore-registeraddin-file-association-for-arcgs-pro-sd-000034714)

**ArcGIS Pro Extensions NuGet ユーザー**：
ArcGIS Pro 3.3 または 3.4 で ArcGIS Pro Extensions NuGet を使用している場合、ArcGIS Pro 3.3.3 または 3.4.1 パッチをインストールすると、コンパイル時にアドインまたは構成がデフォルトの既知のフォルダに登録されなくなる問題が発生する可能性があります。この問題は、アドインや構成のデバッグに影響します。この問題を解決するには、ArcGIS Pro のリリースに応じて、Esri.ArcGISPro.Extensions30 NuGet を Esri.ArcGISPro.Extensions30 3.3.3 または 3.4.1 のいずれかにアップグレードしてください。

<!--
## Installing ArcGIS Pro SDK for .NET
-->
## ArcGIS Pro SDK for .NET のインストール

<!--
ArcGIS Pro SDK for .NET can be downloaded and installed from within Visual Studio. There will be 2 separate extensions you can install: 
* ArcGIS Pro SDK for .NET, 
* ArcGIS Pro SDK for .NET (Utilities) 

**Notes:**
Moving to ArcGIS Pro 3.6 SDK (or 3.0 SDK) from 2.x is not an upgrade. To install,
1. Consult [Migrating from 2.x](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade#migrating-from-2x) if you want to install ArcGIS Pro 3.6 SDK and you are on 2.x, **_not_** 3.x.
2. If you are migrating a 2.x add-in to 3.6 you can install the migration tool to help automate the conversion process. Moving from 2.x to 3.x is a **_breaking change_**. Refer to the migration guide [ProConcepts: 3.0 Migration Guide](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide) and  [ProGuide:.NET 8 Upgrade](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-NET-8-Upgrade) for more details.

Read the [ProGuide: Installation and Upgrade](http://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade) for detailed installation instructions.

-->
ArcGIS Pro SDK for .NET は Visual Studio からダウンロードし、インストールすることができます。インストールできるエクステンションは 2 つに分かれます。
* ArcGIS Pro SDK for .NET
* ArcGIS Pro SDK for .NET (Utilities)

** 注: **
2.x から ArcGIS Pro 3.6 SDK (または 3.0 SDK) への移行は、アップグレードではありません。インストールするには、
1. ArcGIS Pro 3.6 SDK をインストールする場合、2.x を使用していて 3.x を使用していない場合は、[2.x からの移行](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade#2x-からの移行) を参照してください。
2. 2.x のアドインを 3.6 に移行する場合、移行ツールをインストールすることで、変換処理を自動化することができます。詳細は移行ガイド [ProConcepts: 3.0 移行ガイド](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide) および [ProGuide:.NET 8 Upgrade](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-NET-8-Upgrade) を参照してください。

詳しいインストール方法は、[ProGuide: インストール](http://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade) を参照してください。

<!--
## Release notes
-->
## リリースノート

<!--
### ArcGIS Pro SDK for .NET components
-->
### ArcGIS Pro SDK for .NET コンポーネント

<!--
The following table summarizes the functionality of each .vsix file included in the SDK download:
-->
次の表は、ダウンロードする SDK の各 .vsix ファイルの機能をまとめたものです：

<!--
| Name|File|Functionality|
| ------------- | ------------- |------------- |
| ArcGIS Pro SDK for .NET | proapp-sdk-templates.vsix | A collection of project and item templates to create ArcGIS Pro add-ins|
| ArcGIS Pro SDK for .NET (Utilities)  | proapp-sdk-utilities.vsix  | A collection of utilities to help create ArcGIS Pro add-ins|
| ArcGIS Pro SDK for .NET (Migration)  | proapp-sdk-migration.vsix  | Migrates ArcGIS Pro SDK 2.x extensions to ArcGIS Pro SDK 3.x for .NET|


-->
| 名称|ファイル|機能|
| ------------- | ------------- |------------- |
| ArcGIS Pro SDK for .NET | proapp-sdk-templates.vsix | ArcGIS Pro アドインを作成するための、プロジェクトとアイテム テンプレートのコレクション|
| ArcGIS Pro SDK for .NET (Utilities)  | proapp-sdk-utilities.vsix  | ArcGIS Pro アドインの作成に役立つユーティリティのコレクション|
| ArcGIS Pro SDK for .NET (Migration)  | proapp-sdk-migration.vsix  | ArcGIS Pro SDK 2.x のエクステンションを ArcGIS Pro SDK 3.x for .NET に移行|


<!--
#### ArcGIS Pro SDK for .NET templates 
-->
#### ArcGIS Pro SDK for .NET テンプレート
<!--
Package: proapp-sdk-templates.vsix  
-->
パッケージ: proapp-sdk-templates.vsix

<!--
ArcGIS Pro SDK for .NET provides the following project and item templates:
-->
ArcGIS Pro SDK for .NET は次のプロジェクトとアイテム テンプレートを提供しています:
<!--
<table>
<tr><th>C# </th> <th> VB</th><th> Name</th> </tr>
<tr><td><span title="ArcGIS Pro Add-in C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleC32.png"></span> </td><td> <span title="ArcGIS Pro Add-in VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleVB32.png"></span> </td><td> ArcGIS Pro Module Add-in Project template </td></tr>
<tr><td><span title="ArcGIS Pro Configurations C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConfigurationsC32.png"></span> </td><td> <span title="ArcGIS Pro Configurations VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConfigurationsVB32.png"></span> </td><td> ArcGIS Pro Managed Configurations Project template </td></tr>
<tr><td><span title="ArcGIS Pro Plugin C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPluginC32.png"></span> </td><td> N/A</td><td> ArcGIS Pro Plugin Project template </td></tr>
<tr><td><span title="ArcGIS Pro CoreHost Application"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCoreHostC32.png"></span> </td><td> N/A</td><td> ArcGIS Pro CoreHost Application Project template </td></tr>
<tr><td><span title="ArcGIS AllSource Add-in"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleC32.png"></span> </td><td> N/A</td><td> ArcGIS AllSource Add-in Project template </td></tr>
<tr><td><span title="ArcGIS Pro Backstage Tab C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabC32.png"></span></td><td> <span title="ArcGIS Pro Backstage Tab VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabVB32.png"></span> </td><td> ArcGIS Pro Backstage Tab </td></tr>
<tr><td><span title="ArcGIS Pro Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonC32.png"></span> </td><td> <span title="ArcGIS Pro Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonVB32.png"></span> </td><td> ArcGIS Pro Button </td></tr>
<tr><td><span title="ArcGIS Pro Button Palette C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteC32.png"></span> </td><td> <span title="ArcGIS Pro Button Palette VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteVB32.png"></span> </td><td> ArcGIS Pro Button Palette</td></tr>
<tr><td><span title="ArcGIS Pro Combo Box C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxC32.png"></span> </td><td> <span title="ArcGIS Pro Combo Box VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxVB32.png"></span> </td><td> ArcGIS Pro Combo Box</td></tr>
<tr><td><span title="ArcGIS Pro Construction Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolC32.png"></span> </td><td> <span title="ArcGIS Pro Construction Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolVB32.png"></span> </td><td> ArcGIS Pro Construction Tool</td></tr>
<tr><td><span title="ArcGIS Pro Custom Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlC32.png"></span> 
</td>
<td> <span title="ArcGIS Pro Custom Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlVB32.png"> </span></td>
<td> ArcGIS Pro Custom Control </td></tr>
<tr><td><span title="ArcGIS Pro Custom Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomItemC32.png"></span> 
</td>
<td> N/A</td>
<td> ArcGIS Pro Custom Item</td></tr>
<tr><td><span title="ArcGIS Pro Custom Project Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomProjectItemC32.png"></span> 
</td>
<td> N/A</td>
<td> ArcGIS Pro Custom Project Item</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro Dockpane</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane with Burger Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane with Burger Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro Dockpane with Burger Button</td></tr>
<tr><td><span title="ArcGIS Pro Drop Handler C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerC32.png"></span> </td><td> <span title="ArcGIS Pro Drop Handler VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerVB32.png"></span> </td><td> ArcGIS Pro Drop Handler</td></tr>
<tr><td><span title="ArcGIS Pro Embeddable Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlC32.png"></span> </td><td> <span title="ArcGIS Pro Embeddable Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlVB32.png"></span> </td><td> ArcGIS Pro Embeddable Control</td></tr>
<tr><td><span title="ArcGIS Pro Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryVB32.png"></span> </td><td> ArcGIS Pro Gallery</td></tr>
<tr><td><span title="ArcGIS Pro Inline-Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Inline-Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryVB32.png"></span> </td><td> ArcGIS Pro Inline-Gallery</td></tr>
<tr><td><span title="ArcGIS Pro Layout Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProLayoutToolC32.png"></span> </td><td> <span title="ArcGIS Pro Layout Tool">N/A</td><td> ArcGIS Pro Layout Tool</td></tr>
<tr><td><span title="ArcGIS Pro Layout Tray Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProLayoutTrayC32.png"></span> </td><td> <span title="ArcGIS Pro Layout Tray Button">N/A</td><td> ArcGIS Pro Layout Tray Button</td></tr>
<tr><td><span title="ArcGIS Pro Map Pane Impersonation C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Map Pane Impersonation VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneVB32.png"></span> </td><td> ArcGIS Pro Map Pane Impersonation</td></tr>
<tr><td><span title="ArcGIS Pro Map Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolC32.png"></span> </td><td> <span title="ArcGIS Pro Map Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolVB32.png"></span> </td><td> ArcGIS Pro Map Tool</td></tr>
<tr><td><span title="ArcGIS Pro Map Tray Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapTrayC32.png"></span> </td><td> <span title="ArcGIS Pro Table Construction Tool">N/A</td><td> ArcGIS Pro Map Tray Button</td></tr>
<tr><td><span title="ArcGIS Pro Menu C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMenuC32.png"></span> </td><td> <span title="ArcGIS Pro Menu VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMenuVB32.png"></span> </td><td> ArcGIS Pro Menu</td></tr>
<tr><td><span title="ArcGIS Pro Pane C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Pane VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPaneVB32.png"></span> </td><td> ArcGIS Pro Pane</td></tr>
<tr><td><span title="ArcGIS Pro Property Sheet C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPropertySheetC32.png"></span> </td><td> <span title="ArcGIS Pro Property Sheet VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPropertySheetVB32.png"></span> </td><td> ArcGIS Pro Property Sheet </td></tr>
<tr><td><span title="ArcGIS Pro ProWindow C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProWindowC32.png"></span> </td><td> <span title="ArcGIS Pro ProWindow VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProWindowVB32.png"></span> </td><td> ArcGIS Pro ProWindow</td></tr>
<tr><td><span title="ArcGIS Pro Split Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProSplitButtonC32.png"></span> </td><td> <span title="ArcGIS Pro Split Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProSplitButtonVB32.png"></span> </td><td> ArcGIS Pro Split Button</td></tr>
<tr><td><span title="ArcGIS Pro Table Construction Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProTableConstToolC32.png"></span> </td><td> <span title="ArcGIS Pro Table Construction Tool">N/A</td><td> ArcGIS Pro Table Construction Tool</td></tr>
</table>
-->
<table>
<tr><th>C# </th> <th> VB</th><th> 名称</th> </tr>
<tr><td><span title="ArcGIS Pro Add-in C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleC32.png"></span> </td><td> <span title="ArcGIS Pro Add-in VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleVB32.png"></span> </td><td> ArcGIS Pro モジュール アドイン プロジェクト テンプレート </td></tr>
<tr><td><span title="ArcGIS Pro Configurations C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConfigurationsC32.png"></span> </td><td> <span title="ArcGIS Pro Configurations VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConfigurationsVB32.png"></span> </td><td> ArcGIS Pro 構成管理 プロジェクト テンプレート </td></tr>
<tr><td><span title="ArcGIS Pro Plugin C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPluginC32.png"></span> </td><td> N/A</td><td> ArcGIS Pro Plugin プロジェクト テンプレート </td></tr>
<tr><td><span title="ArcGIS Pro CoreHost Application"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCoreHostC32.png"></span> </td><td> N/A</td><td> ArcGIS Pro CoreHost アプリケーション プロジェクト テンプレート </td></tr>
<tr><td><span title="ArcGIS AllSource Add-in"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProModuleC32.png"></span> </td><td> N/A</td><td> ArcGIS AllSource アドイン プロジェクト テンプレート </td></tr>
<tr><td><span title="ArcGIS Pro Backstage Tab C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabC32.png"></span></td><td> <span title="ArcGIS Pro Backstage Tab VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabVB32.png"></span> </td><td> ArcGIS Pro バックステージ タブ </td></tr>
<tr><td><span title="ArcGIS Pro Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonC32.png"></span> </td><td> <span title="ArcGIS Pro Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonVB32.png"></span> </td><td> ArcGIS Pro ボタン </td></tr>
<tr><td><span title="ArcGIS Pro Button Palette C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteC32.png"></span> </td><td> <span title="ArcGIS Pro Button Palette VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteVB32.png"></span> </td><td> ArcGIS Pro ボタン パレット</td></tr>
<tr><td><span title="ArcGIS Pro Combo Box C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxC32.png"></span> </td><td> <span title="ArcGIS Pro Combo Box VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxVB32.png"></span> </td><td> ArcGIS Pro コンボ ボックス</td></tr>
<tr><td><span title="ArcGIS Pro Construction Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolC32.png"></span> </td><td> <span title="ArcGIS Pro Construction Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolVB32.png"></span> </td><td> ArcGIS Pro 作図ツール</td></tr>
<tr><td><span title="ArcGIS Pro Custom Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlC32.png"></span></td><td> <span title="ArcGIS Pro Custom Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlVB32.png"> </span></td><td> ArcGIS Pro カスタム コントロール </td></tr>
<tr><td><span title="ArcGIS Pro Custom Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomItemC32.png"></span></td><td> N/A</td><td> ArcGIS Pro カスタム アイテム</td></tr>
<tr><td><span title="ArcGIS Pro Custom Project Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomProjectItemC32.png"></span></td><td> N/A</td><td> ArcGIS Pro カスタム プロジェクト アイテム</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro ドッキング ウィンドウ</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane with Burger Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane with Burger Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro ドッキング ウィンドウ (ハンバーガー ボタン付き)</td></tr>
<tr><td><span title="ArcGIS Pro Drop Handler C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerC32.png"></span> </td><td> <span title="ArcGIS Pro Drop Handler VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerVB32.png"></span> </td><td> ArcGIS Pro ドロップ ハンドラー</td></tr>
<tr><td><span title="ArcGIS Pro Embeddable Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlC32.png"></span> </td><td> <span title="ArcGIS Pro Embeddable Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlVB32.png"></span> </td><td> ArcGIS Pro 埋め込み可能なコントロール</td></tr>
<tr><td><span title="ArcGIS Pro Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryVB32.png"></span> </td><td> ArcGIS Pro ギャラリー</td></tr>
<tr><td><span title="ArcGIS Pro Inline-Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Inline-Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryVB32.png"></span> </td><td> ArcGIS Pro インラインギャラリー</td></tr>
<tr><td><span title="ArcGIS Pro Layout Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProLayoutToolC32.png"></span> </td><td> <span title="ArcGIS Pro Layout Tool">N/A</td><td> ArcGIS Pro レイアウト ツール</td></tr>
<tr><td><span title="ArcGIS Pro Layout Tray Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProLayoutTrayC32.png"></span> </td><td> <span title="ArcGIS Pro Layout Tray Button">N/A</td><td> ArcGIS Pro レイアウト トレイ ボタン</td></tr>
<tr><td><span title="ArcGIS Pro Map Pane Impersonation C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Map Pane Impersonation VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneVB32.png"></span> </td><td> ArcGIS Pro マップ ウィンドウの偽装</td></tr>
<tr><td><span title="ArcGIS Pro Map Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolC32.png"></span> </td><td> <span title="ArcGIS Pro Map Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolVB32.png"></span> </td><td> ArcGIS Pro マップ ツール</td></tr>
<tr><td><span title="ArcGIS Pro Map Tray Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapTrayC32.png"></span> </td><td> <span title="ArcGIS Pro Map Tray Button">N/A</td><td> ArcGIS Pro マップ トレイ ボタン</td></tr>
<tr><td><span title="ArcGIS Pro Menu C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMenuC32.png"></span> </td><td> <span title="ArcGIS Pro Menu VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMenuVB32.png"></span> </td><td> ArcGIS Pro メニュー</td></tr>
<tr><td><span title="ArcGIS Pro Pane C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Pane VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPaneVB32.png"></span> </td><td> ArcGIS Pro ウィンドウ</td></tr>
<tr><td><span title="ArcGIS Pro Property Sheet C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPropertySheetC32.png"></span> </td><td> <span title="ArcGIS Pro Property Sheet VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProPropertySheetVB32.png"></span> </td><td> ArcGIS Pro プロパティシート </td></tr>
<tr><td><span title="ArcGIS Pro ProWindow C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProWindowC32.png"></span> </td><td> <span title="ArcGIS Pro ProWindow VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProWindowVB32.png"></span> </td><td> ArcGIS Pro ProWindow</td></tr>
<tr><td><span title="ArcGIS Pro Split Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProSplitButtonC32.png"></span> </td><td> <span title="ArcGIS Pro Split Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProSplitButtonVB32.png"></span> </td><td> ArcGIS Pro 分割ボタン</td></tr>
<tr><td><span title="ArcGIS Pro Table Construction Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProTableConstToolC32.png"></span> </td><td> <span title="ArcGIS Pro Table Construction Tool">N/A</td><td> ArcGIS Pro Table Construction Tool</td></tr>
</table>

<!--
In general, there is a one-to-one correspondence between a framework UI element extensibility point (e.g. button, tool, menu, dockpane, etc) and an item template. Use the relevant item template to add the corresponding extensibility point to your Add-in. 
-->
一般的に、フレームワークの UI 要素の拡張ポイント（ボタン, ツール, メニュー, ドッキング ウィンドウなど）とアイテム テンプレートの間には 1 対 1 の対応関係があります。
対応する拡張ポイントをアドインに追加するには、関連するアイテム テンプレート を使用します。

<!--
#### ArcGIS Pro SDK for .NET utilities 
-->
#### ArcGIS Pro SDK for .NET ユーティリティー
<!--
Package: proapp-sdk-utilities.vsix  
-->
パッケージ: proapp-sdk-utilities.vsix

<!--
ArcGIS Pro SDK for .NET (Utilities) provides the following utilities that extend the Visual Studio environment:
-->
ArcGIS Pro SDK for .NET (Utilities) は、Visual Studio 環境を拡張する次のようなユーティリティー（日本語 UI: ArcGIS Pro の参照先を修正、ArcGIS Pro の DAML Id を生成）を提供します。

![pro-fix-references](https://Esri.github.io/arcgis-pro-sdk/images/Home/proapp-sdk-utilities.png "ArcGIS Pro SDK(Utilities)") 

<!--
Name               | Description
----------------------------  | --------------------------------------
Pro Fix References utility | Fixes broken references in an ArcGIS Pro add-in, core host, configuration, or plug-in projects. Broken references can be caused when you share add-ins with other colleagues or download add-ins where the ArcGIS Pro assembly references point to a different location from where you installed them. Pro Fix References can be run on individual projects or all projects within a solution.
Pro Generate DAML Ids utility| Converts all of the ArcGIS Pro Desktop Application Markup Language (DAML) string IDs into static string properties organized by DAML element types (for example, Button, Dockpane, Tool, Condition, and so on). This allows you to use the IntelliSense feature of Visual Studio within your source code file to add IDs, rather than having to manually type DAML string IDs).
-->
名称               | 説明
----------------------------  | --------------------------------------
Pro Fix References utility | ArcGIS Pro アドイン、コア ホスト、構成管理、またはプラグイン プロジェクトの壊れた参照を修正します。壊れた参照は、アドイン を他の同僚と共有したり、ArcGIS Pro アセンブリー参照がインストールした場所とは異なる場所を指しているアドインをダウンロードした場合に発生することがあります。Pro Fix References は、ソリューション内の個々のプロジェクトまたはすべてのプロジェクトで実行できます。
Pro Generate DAML Ids utility | ArcGIS Pro Desktop Application Markup Language（DAML）のすべての文字列 ID を、DAML 要素タイプ（Button、Dockpane、Tool、Condition など）によって整理された静的な文字列プロパティに変換します。これにより、DAML 文字列 ID を手動で入力するのではなく、ソース コード ファイル内の Visual Studio の IntelliSense 機能を使用して ID を追加することができます。

<!--
#### ArcGIS Pro SDK for .NET Migration 
-->
#### ArcGIS Pro SDK for .NET 移行
<!--
Package: proapp-sdk-migration.vsix 
-->
パッケージ: proapp-sdk-migration.vsix

![pro-migration](https://Esri.github.io/arcgis-pro-sdk/images/Home/proapp-sdk-migration.png "ArcGIS Pro SDK(Migration)") 

<!--
ArcGIS Pro SDK for .NET (Migration) provides support to migrate ArcGIS Pro SDK 2.x extensions to ArcGIS Pro SDK 3.x for .NET. **Note:** When you migrate your add-in, the dekstopVersion attribute in your config.daml will be set to the current version of ArcGIS Pro installed.
-->
ArcGIS Pro SDK for .NET (Migration) は、ArcGIS Pro SDK 2.x エクステンションを ArcGIS Pro SDK 3.x for .NET に移行するためのサポートを提供します。**注:** アドインを移行すると、config.daml の dekstopVersion 属性が、現在インストールされている ArcGIS Pro のバージョンに設定されます。

<!--
### Previous versions
-->
### 過去バージョン
* [ArcGIS Pro 3.5 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.5.0.57366)
* [ArcGIS Pro 3.4 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.4.0.55405)
* [ArcGIS Pro 3.3 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.3.0.52636)
* [ArcGIS Pro 3.2 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.2.0.49743)
* [ArcGIS Pro 3.1 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.1.0.41833)
* [ArcGIS Pro 3.0 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.0.0.36056)
* [ArcGIS Pro 2.9 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.9.0.32739)
* [ArcGIS Pro 2.8 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.8.0.29751)
* [ArcGIS Pro 2.7 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.7.0.26828)
* [ArcGIS Pro 2.6 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.6.0.24783)
* [ArcGIS Pro 2.5 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.5.0.22081)
* [ArcGIS Pro 2.4 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.4.0.19948)
* [ArcGIS Pro 2.3 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.3.0.15769)
* [ArcGIS Pro 2.2 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.2.0.12813)
* [ArcGIS Pro 2.1 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.1.0.10257)
* [ArcGIS Pro 2.0 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.0.0.8933)
* [ArcGIS Pro 1.4 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/1.4.0.7198)
* [ArcGIS Pro 1.3 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/1.3.0.5861)
* [ArcGIS Pro 1.2 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/1.2.0.5023)
* [ArcGIS Pro 1.1 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/1.1.0.3318)


<!--
## Resources
-->
## 開発リソース

<!--
* [API Reference online](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference)
* [ProSnippets: ready-made snippets of code for your ArcGIS Pro add-ins.](http://github.com/Esri/arcgis-pro-sdk-snippets).
* <a href="https://pro.arcgis.com/en/pro-app/sdk/" target="_blank">ArcGIS Pro SDK for .NET (pro.arcgis.com)</a>
* [arcgis-pro-sdk-community-samples](http://github.com/Esri/arcgis-pro-sdk-community-samples)
-->
* [オンライン API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference)
* [ProSnippets: ArcGIS Pro アドイン用のコード スニペット](http://github.com/Esri/arcgis-pro-sdk-snippets)
* [ArcGIS Pro SDK for .NET (pro.arcgis.com)](https://pro.arcgis.com/en/pro-app/sdk/)
* [arcgis-pro-sdk-community-samples](http://github.com/Esri/arcgis-pro-sdk-community-samples)
<!--
* [ArcGIS Pro DAML ID Reference](http://github.com/Esri/arcgis-pro-sdk/wiki/ArcGIS-Pro-DAML-ID-Reference)
* [FAQ](http://github.com/Esri/arcgis-pro-sdk/wiki/FAQ)
* [ArcGIS Pro SDK icons](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.6.0.59527)
-->
* [ArcGIS Pro DAML ID Reference](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ArcGIS-Pro-DAML-ID-Reference)
* [FAQ](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/FAQ)
* [ArcGIS Pro SDK アイコン](https://github.com/Esri/arcgis-pro-sdk/releases/tag/3.6.0.59527)

<p align = center><a href="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-first.png" target="_blank">
  <img align="center" src="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-first.png"/>
</a></p>
<p align = center><a href="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-second.png" target="_blank">
  <img align="center" src="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-second.png"/>
</a></p>
<p align = center><a href="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-third.png" target="_blank">
  <img align="center" src="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-third.png"/>
</a></p>

<!--
All the above Pro SDK icons are available as XAML resources in ArcGIS.Desktop.Resources.dll. In your addin Config.daml, you can reference the Pro SDK Icons directly from ArcGIS.Desktop.Resources.dll to use as the image for your controls on the Pro Ribbon. The code snippet below provides the syntax to be used in your add-in's config.daml. Note: the string "BexDog32" can be replaced by any of the image names listed in the Pro SDK icon images above.
-->
上記の Pro SDK アイコンは、すべて ArcGIS.Desktop.Resources.dll の XAML リソースとして利用できます。アドインの Config.daml で、ArcGIS.Desktop.Resources.dll から Pro SDK アイコンを直接参照し、Pro リボンのコントロールのイメージとして使用することができます。以下のコード スニペットは、アドインの config.daml で使用される構文です。注:文字列「BexDog32」は、上記の Pro SDK アイコン画像に記載されている画像名のいずれかと置き換えることができます。

```xml
<button...smallImage="BexDog16" largeImage="BexDog32"/>
```

<!--
You can also access these resources as an [ImageSource](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.imagesource?view=windowsdesktop-7.0) in your WPF code-behind. In the following code snippet, the BexDog32 Pro SDK icon is being accessed as the ImageSource for the return value of an ImageSource property in a view model. Note: the string "BexDog32" can be replaced by any of the image names listed in the icon image above.
-->
また、WPF のコードビハインドで [ImageSource](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.media.imagesource?view=windowsdesktop-7.0) としてこれらのリソースにアクセスすることができます。以下のコードでは、BexDog32 Pro SDK のアイコンが、ビューモデルのImageSource プロパティの戻り値の ImageSource としてアクセスされていることが示されています。注:文字列「BexDog32」は、上記のアイコン画像に記載されている画像名のいずれかに置き換えることができます。

```cs
  public ImageSource SomeCustomProperty {
    get {
       return Application.Current.Resources["BexDog32"] as ImageSource;
    ...
```

## ArcGIS Pro 2.9 SDK for .NET
```
ArcGIS Pro Version: 2.9.0.32739
```
<!--
Extend ArcGIS Pro with ArcGIS Pro SDK for .NET. ArcGIS Pro SDK for .NET is based on the add-in and configurations extensibility pattern. Leverage modern .NET features and patterns such as Task Asynchronous Programming (TAP), LINQ, WPF Binding, and MVVM to write integrated 2D/3D add-ins using Pro’s new APIs.
-->
ArcGIS Pro SDK for .NET を使用して ArcGIS Pro を拡張します。ArcGIS Pro SDK for .NET は、アドインおよび構成によるの拡張性パターンに基づいています。
タスク非同期プログラミング（TAP）、LINQ、WPF バインディング、MVVM などの最新の .NET 機能とパターンを活用して、Pro の新しい API を使用して統合された 2D/3D アドインを作成できます。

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
    * [ArcGIS Pro Extensions Nuget](#arcgis-pro-extensions-nuget)
* [What's New for Developers at 2.9](#whats-new-for-developers-at-29) 
* [Release notes](#release-notes) 
  * [Installing ArcGIS Pro SDK for .NET](#installing-arcgis-pro-sdk-for-net) 
  * [ArcGIS Pro SDK for .NET components](#arcgis-pro-sdk-for-net-components)
    * [ArcGIS Pro SDK for .NET templates](#arcgis-pro-sdk-for-net-templates)
    * [ArcGIS Pro SDK for .NET utilities](#arcgis-pro-sdk-for-net-utilities)
  * [Getting started](#getting-started) 
  * [ProSnippets](#prosnippets)  
  * [Deprecation Information](#deprecation-information)
  * [Previous versions](#previous-versions)
  * [Resources](#resources)
-->
* [ArcGIS Pro SDK の概要](#arcgis-pro-sdk-の概要)
  * [開発要件](#開発要件)
  * [ArcGIS Pro API](#arcgis-pro-api)
    * [Core](#core)
    * [エクステンション](#エクステンション)
    * [パブリック API を持たないエクステンション](#パブリック-API-を持たないエクステンション)
    * [ArcGIS Pro Extensions Nuget](#arcgis-pro-extensions-nuget)
* [2.9 での開発者向けの新機能](#29-での開発者向けの新機能) 
* [リリースノート](#リリースノート)
  * [ArcGIS Pro SDK for .NET のインストール](#arcgis-pro-sdk-for-net-のインストール)
  * [ArcGIS Pro SDK for .NET コンポーネント](#arcgis-pro-sdk-for-net-コンポーネント)
    * [ArcGIS Pro SDK for .NET テンプレート](#arcgis-pro-sdk-for-net-テンプレート)
    * [ArcGIS Pro SDK for .NET ユーティリティ](#arcgis-pro-sdk-for-net-ユーティリティ)
  * [Getting Started](#getting-started)
  * [ProSnippets](#prosnippets)
  * [非推奨情報](#非推奨情報)
  * [過去バージョン](#過去バージョン)
  * [開発リソース](#開発リソース)

<!--
## Overview of the ArcGIS Pro SDK
-->
## ArcGIS Pro SDK の概要

<!--
### What is new
-->
### 新機能
<!--
[What's New for Developers at 2.9](#whats-new-for-developers-at-29)
-->
[2.9 での開発者向けの新機能](#29-での開発者向けの新機能)




<!--
### Requirements
-->
### 開発要件

#### ArcGIS Pro

* ArcGIS Pro 2.9

<!--
#### Supported platforms
-->
#### サポートするオペレーティング システム

* Windows 11 (Home, Pro, Enterprise)
* Windows 10 (Home, Pro, Enterprise) (64 bit)
* Windows 8.1 (Pro, and Enterprise) (64 bit) 

<!--
#### Supported .NET framework
-->
#### サポートする .NET framework

* Microsoft .NET Framework 4.8 Developer Pack

<!--
**Note:** ArcGIS Pro 2.9 is the last release with .NET Framework 4.8. ArcGIS Pro **3.0** will introduce support for .NET 6.0, Microsoft's latest edition of .NET. Support for .NET 6.0 will replace support for .NET Framework 4.8. With **3.0**, .NET Framework 4.8 will no longer be supported. This will be **a breaking change**. 
-->
**注：** ArcGIS Pro 2.9 は、.NET Framework 4.8 で動作する最後のリリースとなります。ArcGIS Pro **3.0** では、Microsoft の最新版の .NET である .NET 6.0 がサポートされます。.NET 6.0 のサポートは、.NET Framework 4.8 のサポートを置き換えるものです。**3.0** では、.NET Framework 4.8 はサポートされなくなります。これは **互換性を破る変更** です。

<!--
#### Supported IDEs
-->
#### サポートする統合開発環境

<!--
* Visual Studio 2019 (Professional, Enterprise, and Community Editions)
* Visual Studio 2017 (Professional, Enterprise, and Community Editions)
-->
* Visual Studio 2019 (Professional, Enterprise, Community Editions)
* Visual Studio 2017 (Professional, Enterprise, Community Editions)

<!--
**Note:** ArcGIS Pro 2.9 SDK is the last release with support for Visual Studio 2017 and 2019. The ArcGIS Pro **3.0** SDK will introduce support for Visual Studio 2022, Microsoft's latest edition of its IDE. Support for Visual Studio 2022 will replace support for Visual Studio 2017 and 2019. With **3.0**, Visual Studio 2017 and 2019 will no longer be supported.
-->
**注：** ArcGIS Pro 2.9 SDK は、Visual Studio 2017 および 2019 をサポートする最後のリリースです。ArcGIS Pro **3.0** SDK では、Microsoft の最新版の IDE である Visual Studio 2022 のサポートが導入されます。Visual Studio 2022 のサポートは、Visual Studio 2017 と 2019 のサポートを置き換えることになります。**3.0** では、Visual Studio 2017 と 2019 はサポートされなくなります。

<!--
#### Third party assemblies
-->
#### サードパーティー アセンブリ
_**Newtonsoft Json**_
<!--
* At 2.9 ArcGIS Pro is using version 12.0.1 of the Newtonsoft Json NuGet. If you require Newtonsoft NuGet in your add-ins it is recommended to use the same version.  
-->
* ArcGIS Pro 2.9 では、Newtonsoft Json NuGet のバージョン 12.0.1 を使用しています。アドイン で Newtonsoft NuGet が必要な場合は、同じバージョンの Newtonsoft Json を使うことを推奨します。

_**CefSharp**_
<!--
* At 2.9 ArcGIS is using version 92.0.260 of CefSharp. Pro includes the CefSharp.dll, CefSharp.Core.dll and CefSharp.Wpf.dll in the "C:\Program Files\ArcGIS\Pro\bin\cef" installation location.

* ChromiumWebBrowser has been been deprecated at 2.9. If you are currently using ChromiumWebBrowser control, please switch to using WebViewBrowser instead. [WebViewBrowser control](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#webviewbrowser-control)
-->
* ArcGIS Pro 2.9 では、CefSharp のバージョン 92.0.260 を使用しています。Pro では、CefSharp.dll, CefSharp.Core.dll, CefSharp.Wpf.dll を、"C:\Program Files\ArcGIS\Pro\bin\cef" のインストール先に配置しています。

* ChromiumWebBrowser は、2.9 で非推奨となりました。現在、ChromiumWebBrowser コントロールをお使いの方は、代わりに WebViewBrowser を使うように変更してください。[WebViewBrowser コントロール](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#webviewbrowser-コントロール)

_**WebView2**_
<!--
* Starting at ArcGIS Pro 2.9, addin developers can use the new WebViewBrowser control based on Microsoft Edge WebView2. Consult the WebView2 manifest in the Pro bin\WebView folder for the current WebView2 fixed version runtime in use by ArcGIS Pro.
-->
* ArcGIS Pro 2.9 以降、アドイン開発者は Microsoft Edge WebView2 をベースにした新しい WebViewBrowser コントロールを使用できます。ArcGIS Pro で使用されている現在の WebView2 の固定バージョン ランタイムについては、Pro の bin\WebView フォルダの WebView2 マニフェストを参照してください。

<!--
Note: [ArcGIS Pro system requirements](http://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm) 
-->
注: [ArcGIS Pro システム要件](http://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm) 

### ArcGIS Pro API

<!--
The ArcGIS Pro APIs are managed .NET assemblies which are installed with each ArcGIS Pro installation. Intermediary assemblies containing .NET metadata or PIAs (Primary Interop Assemblies) are not required.

Add any of the ArcGIS Pro managed assemblies that comprise its API as references directly in your Visual Studio add-in projects
-->

ArcGIS Pro API は、ArcGIS Pro のインストールごとにインストールされるマネージド .NET アセンブリです。.NET メタデータまたは PIA (Primary Interop Assemblies) を含む中間アセンブリは必要ありません。

API を構成する ArcGIS Pro マネージド アセンブリを、Visual Studio アドイン プロジェクトで直接参照として追加します。

![pro-references.png](https://Esri.github.io/arcgis-pro-sdk/images/Home/pro-references.png "ArcGIS Pro API References") 

<!--
A complete list of the ArcGIS Pro assemblies in the public API is provided below. Consult the online [API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference) for specific details of each assembly:
-->
パブリックAPI に含まれる ArcGIS Pro アセンブリ の完全なリストを以下に示します。各アセンブリの具体的な詳細については、オンラインの [API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference) を参照してください。

#### Core

<!--
Core assemblies are located in the {ArcGIS Pro Installation folder}\bin.
-->
Core アセンブリは {ArcGIS Pro インストールフォルダ}\bin にあります。

<!--
Assembly           | Description
------------------------| -------------
ArcGIS.Core.dll        | Provides CIM, Geodatabase, Geometry and Utility Network APIs.
ArcGIS.CoreHost.dll | Provides Host.Initialize to initialize ArcGIS.Core.dll for stand-alone use.
ArcGIS.Desktop.Framework.dll        | Provides the application framework to include add-in contracts, DAML support, and base classes. This assembly must be referenced by every add-in.
ESRI.ArcGIS.ItemIndex.dll       | Provides functionality to create and work with Custom items.
-->
アセンブリ           | 説明
------------------------| -------------
ArcGIS.Core.dll        | Provides CIM, Geodatabase, Geometry Utility Network API を提供します。
ArcGIS.CoreHost.dll | スタンドアロンで利用するために ArcGIS.Core.dll を初期化するための Host.Initialize を提供します。
ArcGIS.Desktop.Framework.dll        | アドイン コントラクト、DAMLサポート、および基本クラスを含めるめのアプリケーションフレームワークを提供します。このアセンブリは、すべてのアドインによって参照される必要があります。
ESRI.ArcGIS.ItemIndex.dll       | カスタム アイテムを作成および操作する機能を提供します。


<!--
#### Extensions
-->
### エクステンション

<!--
Major subsystems within ArcGIS Pro are organized into units called extensions. Extension assemblies are located in the {ArcGIS Pro Installation folder}\bin\Extensions folder in their own individual subfolder. 
Extension subfolder names are logically named for the unit of functionality they represent, for example, Mapping, Editing, Layout, and so on.
-->
ArcGIS Pro 内の主要なサブシステムは、エクステンションと呼ばれる単位で構成されています。Extension アセンブリは、{ArcGIS Pro インストールフォルダ}\bin\Extensions フォルダ内の個々のサブフォルダにあります。
Extension サブフォルダは、例えば、Mapping, Editing, Layout などのように、それらが表す機能単位に合わせて論理的に命名されています。

<!--
Assembly           | Description
------------------------| -------------
ArcGIS.Desktop.Catalog.dll   | Provides access to project content items (map items, layout items, style items, folder items, and so on).
ArcGIS.Desktop.Core.dll    | Provides functionality to create and manage projects, access to events associated with the current project, and the ability to execute geoprocessing tools.
ArcGIS.Desktop.DataReviewer.dll | Provides functionality to establish and manage Reviewer results, sessions, and batch jobs in a project.
ArcGIS.Desktop.Editing.dll        | Provides access to the editing environment and core editing functionality required for custom edit tool implementations.
ArcGIS.Desktop.Extensions.dll        | Provides extension methods for other ArcGIS Pro classes. Provides a base class for custom map tools.
ArcGIS.Desktop.Geoprocessing.dll        | Provides access to geoprocessing history items stored in the project. (Note: Adds a reference to ArcGIS.Desktop.Core.dll to execute geoprocessing tools.)
ArcGIS.Desktop.Layouts.dll        | Provides functionality for manipulating elements on a layout and exporting to a variety of image formats.
ArcGIS.Desktop.Mapping.dll        | Provides types to create maps and layers, label features, perform query operations, and visualize them in 2D or 3D. Provides a raster API to create raster layers and customize raster rendering, and an API to manage styles, style items, and symbols.
ArcGIS.Desktop.TaskAssistant.dll        | Provides the Tasks framework, allowing developers to access, open, close, or export task items.
ArcGIS.Desktop.Workflow.dll       | Provides functionality to create, configure, and execute Workflow Manager jobs and queries. Provides functionality to retrieve configuration information from the Workflow Manager database.
-->
アセンブリ           | 説明
------------------------| -------------
ArcGIS.Desktop.Catalog.dll   | プロジェクト コンテンツ アイテム（マップ アイテム、レイアウト アイテム、スタイル アイテム、フォルダー アイテムなど）へのアクセスを提供します。
ArcGIS.Desktop.Core.dll    | プロジェクトを作成および管理する機能、現在のプロジェクトに関連付けられているイベントへのアクセス、およびジオプロセシングツールを実行する機能を提供します。
ArcGIS.Desktop.DataReviewer.dll | プロジェクトのレビュアーの結果、セッション、およびバッチジョブを確立および管理する機能を提供します。
ArcGIS.Desktop.Editing.dll        | カスタム編集ツールの実装に必要な編集環境とコア編集機能へのアクセスを提供します。
ArcGIS.Desktop.Extensions.dll        | 他の ArcGIS Pro クラスのエクステンション メソッドを提供します。カスタム マップ ツールの基本クラスを提供します。
ArcGIS.Desktop.Geoprocessing.dll        | プロジェクトに保存されているジオプロセシングの履歴アイテムへのアクセスを提供します。（注：ジオプロセシングツールを実行するための ArcGIS.Desktop.Core.dll への参照を追加）
ArcGIS.Desktop.Layouts.dll        | レイアウト上の要素を操作し、さまざまな画像形式にエクスポートするための機能を提供します。
ArcGIS.Desktop.Mapping.dll        | マップとレイヤーの作成、フィーチャのラベル付け、クエリ操作の実行、およびそれらを2Dまたは3Dで視覚化するための型を提供します。ラスター レイヤーを作成してラスター レンダリングをカスタマイズするためのラスター API と、スタイル、スタイル アイテム、およびシンボルを管理するための API を提供します。
ArcGIS.Desktop.TaskAssistant.dll        | タスク フレームワークを提供し、開発者がタスク アイテムにアクセス、開く、閉じる、またはエクスポートできるようにします。
ArcGIS.Desktop.Workflow.dll       | ワークフロー マネージャーのジョブとクエリを作成、構成、および実行する機能を提供します。ワークフロー マネージャー データベースから構成情報を取得する機能を提供します。

<!--
#### Extensions with no public API
-->
### パブリック API を持たないエクステンション

<!--
There are extension assemblies in {ArcGIS Pro Installation folder}\bin\Extensions subfolders) that do not have a public API. They are currently for Esri internal use only.
-->
{ArcGIS Pro インストールフォルダ}\bin\Extensions サブフォルダには、パブリックAPI を持たないExtension アセンブリがあります。これらは現在 Esri 内部でのみ使用されています。

* ArcGIS.Desktop.Analyst3D.dll
* ArcGIS.Desktop.Aviation.dll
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
* ArcGIS.Desktop.KnowledgeGraph.dll
* ArcGIS.Desktop.LocationReferencing.dll
* ArcGIS.Desktop.Maritime.dll
* ArcGIS.Desktop.Metadata.dll
* ArcGIS.Desktop.NetworkAnalysis.Facility.dll
* ArcGIS.Desktop.NetworkAnalysis.NetworkDiagrams.dll
* ArcGIS.Desktop.NetworkAnalysis.Transportation.dll
* ArcGIS.Desktop.Search.dll
* ArcGIS.Desktop.Sharing.dll
* ArcGIS.Desktop.TerritoryDesign.dll
* ArcGIS.Desktop.Workflow.Client.dll

<!--
Note: Static string resource properties and image resources included within the public API assemblies are for Esri internal use only. They are not intended for use in third-party add-ins.
-->
注: パブリックAPI アセンブリに含まれる静的文字列リソース プロパティおよびイメージ リソースは、Esri 内部での使用のみを目的としています。サードパーティのアドインでの使用は意図していません。  

#### ArcGIS Pro Extensions Nuget

<!--
The ArcGIS Pro Extensions NuGet contains all the Pro API assemblies needed to compile your Add-ins and Configurations and offers an alternate way to reference the ArcGIS Pro assemblies in your add-in and configuration over traditional file based references. 
-->
ArcGIS Pro Extensions NuGet には、アドイン や 構成 のコンパイルに必要なすべての Pro API アセンブリが含まれており、従来のファイル ベースの参照に代わり、アドイン や 構成 で ArcGIS Pro アセンブリを参照する方法を提供します。

<!--
The ArcGIS Pro Extensions NuGet will only work with:
-->
ArcGIS Pro Extensions NuGet は、次の環境のみで動作します:

<!--
* Visual Studio 2017 update 8 or higher (Professional, Enterprise, and Community Editions)
* NuGet Package Management format setting in Visual Studio must be PackageReference.
* As of Pro 2.5, .Net Target Framework must be set to 4.8. This is important if you are adding the Nuget to a pre 2.5 add-in project.
-->
* Visual Studio 2017 update 8 以上 (Professional, Enterprise, Community Editions)
* Visual StudioでのNuGet パッケージ管理形式は `PackageReference` でなければなりません。  
* Pro 2.5 の時点では、.Net のターゲット フレームワークは 4.8 に設定する必要があります。これは、2.5 より前のアドイン プロジェクトにNuget を追加する場合に重要です。

<!--
[ProGuide: ArcGIS Pro Extensions NuGet](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet)
-->
[ProGuide: ArcGIS Pro Extensions NuGet](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet)

<!--
## What's New for Developers at 2.9
-->
## 2.9 での開発者向けの新機能

<!--
#### 1. API Enhancements
-->  
#### 1. API 拡張
<!--
At 2.9 you can take advantage of API enhancements for:
-->  
2.9 では、以下のような API の強化を利用することができます。

<!--
##### Visual Studio Templates
-->
##### Visual Studio テンプレート
<!--
* The Layout Tool item template creates a layout tool for adding/editing graphics in layout and map views and elements in layout.
* The Table Construction Tool item template creates a table construction tool for creating rows in standalone tables.
-->
* レイアウト ツール アイテム テンプレートは、レイアウト内のグラフィックや、レイアウト内のマップ ビューやエレメントを追加／編集するためのレイアウト ツールを作成します。
* Table Construction Tool アイテム テンプレートは、スタンドアロンのテーブルに行を作成するためのテーブル作成ツールを作成します。
##### Content:
<!--
* Catalog pane enhancements for accessing GDB, file, and CAD data. 
* API access to application options.
-->
* GDB、ファイル、CAD データにアクセスするためのカタログ ウィンドウの強化。
* アプリケーション オプションへの API アクセス。
##### Editing:
<!--
* Table templates, template commands, table editing, and sketch symbology customization.
-->
* テーブル テンプレート、テンプレート コマンド、テーブルの編集、スケッチのシンボルのカスタマイズ。
##### Geodatabase
<!--
* DDL support for annotation layers and mobile geodatabases.
-->
* アノテーション レイヤーやモバイルジオデータベースの DDL サポート。
##### Map Authoring:
<!--
* Add tables to group layers and layer documents (.lyrx), and save map to web map format.
-->
* グループ化されたレイヤーやレイヤー ドキュメント（.lylx）にテーブルを追加したり、Web マップ形式で地図を保存したりすることができます。
##### Map Exploration:
<!--
* Table Control enhancements like “Go to” row, open + customize table pane/view.
-->
* 行番号に “移動“ のようなテーブル コントロールの強化、テーブル ウィンドウ/ビューのオープンとカスタマイズ。
##### Utility Network:
<!--
* Support for retrieving and executing named trace configurations stored as part of a utility network.
* Traverse multiple levels of utility network associations in a single call (crucial for some utility network data models such as telecommunications).
-->
* ユーティリティー ネットワークの一部として保存されている名前付きトレース構成の取得と実行をサポートします。
* 1回のコールで複数レベルのユーティリティー ネットワーク 関連付けを横断することが可能（テレコミュニケーションなど一部のユーティリティー ネットワーク データモデルで重要）。

<!--
For a detailed list of changes to the ArcGIS Pro API refer to the [What's new for developers at 2.9
](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15120.html) topic in the [ArcGIS Pro  API Reference Guide](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic1.html).
-->
ArcGIS Pro API の変更点の詳細については、[ArcGIS Pro API リファレンス ガイド](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic1.html)の [What's new for developers at 2.9](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15120.html) のトピックを参照してください。


<!--
#### 2. .NET 6.0 and .NET Framework 4.8
-->
#### 2. .NET 6.0 と .NET Framework 4.8
<!--
* ArcGIS Pro 2.9 is the last release with .NET Framework 4.8. ArcGIS Pro **3.0** will introduce support for .NET 6.0, Microsoft's latest edition of .NET. Support for .NET 6.0 will replace support for .NET Framework 4.8. With **3.0**, .NET Framework 4.8 will no longer be supported. This will be **a breaking change**.
-->
* ArcGIS Pro 2.9 は、.NET Framework 4.8 で動作する最後のリリースとなります。ArcGIS Pro **3.0** では、Microsoft の最新版の .NET である .NET 6.0 のサポートが導入されます。.NET 6.0 のサポートは、.NET Framework 4.8 のサポートを置き換えるものです。**3.0** では、.NET Framework 4.8 はサポートされなくなります。これは **互換性を破る変更** となります。

<!--
#### 3. Visual Studio 2017, 2019, and 2022
-->
#### 3. Visual Studio 2017, 2019, 2022
<!--
* ArcGIS Pro 2.9 SDK is the last release with support for Visual Studio 2017 and 2019. ArcGIS Pro **3.0** SDK will introduce support for Visual Studio 2022, Microsoft's latest edition of its IDE. Support for Visual Studio 2022 will replace support for Visual Studio 2017 and 2019. With **3.0**, Visual Studio 2017 and 2019 will no longer be supported.
-->
* ArcGIS Pro 2.9 SDK は、Visual Studio 2017 および 2019 をサポートする最後のリリースです。ArcGIS Pro **3.0** SDK は、Microsoft の最新版の IDE である Visual Studio 2022 のサポートを導入します。Visual Studio 2022 のサポートは、Visual Studio 2017 と 2019 のサポートを置き換えることになります。**3.0** では、Visual Studio 2017 と 2019 はサポートされなくなります。

<!--
#### 4. ArcGIS Pro 2.5 and .NET Framework 4.8
-->
#### 4. ArcGIS Pro 2.5 と .NET Framework 4.8

<!--
As with the release of ArcGIS Pro 2.5, the minimum .NET target was switched to 4.8, and is no longer 4.6.1. What does this mean for you and your add-ins?
* Existing add-ins, already deployed, will work at 2.9 with no change to their forward compatibility.
* Existing add-ins which are recompiled at 2.9 (e.g. because a code change was made) will also require the minimum target framework set to 4.8 or they will not compile. Note: As always, if an existing add-in is changed for any reason, the desktopVersion attribute in its Config.daml file should be changed to reflect the version of Pro it was last compiled against, in this case, now 2.9.

To migrate add-ins previously developed with 4.6.1 to 4.8, please consult technical support article [How To: Convert a version 2.0 to 2.4 ArcGIS Pro SDK add-in solution to Pro 2.5 and later versions](https://support.esri.com/en/Technical-Article/000022645) for more information
-->
ArcGIS Pro 2.5 のリリースから、最小の .NET ターゲットは 4.8 に変更され、4.6.1 ではなくなりました。これは、開発者と開発者の作成したアドインで下記ような影響を受けます。
* 既にデプロイされている既存のアドインは、2.9 で動作し、前方互換性に変更はありません。
* 2.9 で再コンパイル（コードの変更など）された既存のアドインは、ターゲット フレームワークの最小値を 4.8 に設定しないとコンパイルできません。注：既存のアドインが何らかの理由で変更された場合は、そのアドインの Config.daml ファイルの desktopVersion 属性を、最後にコンパイルされた Pro のバージョン（この場合は 2.9）に合わせて変更する必要があります。

4.6.1 で開発されたアドインを 4.8 に移行するには、テクニカル サポートの記事 [ArcGIS Pro SDK のバージョン 2.0 ～ 2.4 のアドイン ソリューションを 2.5 以降のバージョンに変換する](https://support.esri.com/en/Technical-Article/000022645) を参照してください。

<!--
#### 5. Target platform has changed from AnyCPU to x64
-->
#### 5. ターゲット プラットフォームを AnyCPU から x64 に変更

<!--
* When recompiling add-ins made with previous versions, it is recommended that you change the Platform Target in Visual Studio from "Any CPU" to "x64". 
* Also starting at 2.8, when opening a user control .xaml using the Visual Studio Designer, it could result in the error "Could not load file or assembly 'ArcGIS.Desktop.Framework". <br/>
Please refer to the [ArcGIS Pro FAQ](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ#when-opening-a-user-control-xaml-using-the-visual-studio-designer-why-do-i-get-the-error-could-not-load-file-or-assembly-arcgisdesktopframework) for more information.
-->
* 以前のバージョンで作成したアドインを再コンパイルする場合は、Visual Studio のプラットフォーム ターゲットを「Any CPU」から「x64」に変更することを推奨します。
* 同じく 2.8 から、Visual Studio Designer を使用してユーザー コントロール .xaml を開くと、「ファイルまたはアセンブリ名 'ArcGIS.Desktop.Framework' が読み込めませんでした。」というエラーが発生することがあります。
詳しくは、[ArcGIS Pro FAQ](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/FAQ#when-opening-a-user-control-xaml-using-the-visual-studio-designer-why-do-i-get-the-error-could-not-load-file-or-assembly-arcgisdesktopframework) をご参照ください。

<!--
#### 6. SDK Resources
-->
#### 6. SDK リソース

<!--
There are many ProConcepts, ProGuide, ProSnippets, and samples to help you get up and running with the new SDK features. Updates to the SDK Resources include, but are not limited to:
-->
Pro のコンセプト、ガイド、スニペット、サンプルが多数用意されており、SDK の新機能を使いこなすのに役立ちます。SDK リソースの更新内容は以下の通りですが、これらに限定されるものではありません。

<!--
* [ProConcepts: Framework](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Framework)
* [ProConcepts: COGO](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-cogo)
* [ProConcepts: Project Content and items](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items)
* [ProConcepts: Editing](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Editing)
* [ProConcepts: Layouts](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Layouts)
* [ProConcepts: Parcel Fabric](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Parcel-Fabric)
* [ProConcepts: Map Authoring](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Map-Authoring)
* [ProConcepts: Reports](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Reports)
* [ProConcepts: Geometry](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geometry)
* [ProGuide: Regression Testing](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Regression-Testing)
* The [Pro Community Samples](https://github.com/Esri/arcgis-pro-sdk-community-samples) and [Snippets](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets) have new samples and snippets.
-->
* [ProConcepts: Framework](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework)
* [ProConcepts: COGO](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-cogo)
* [ProConcepts: Project Content and items](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items)
* [ProConcepts: Editing](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Editing)
* [ProConcepts: Layouts](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Layouts)
* [ProConcepts: Parcel Fabric](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Parcel-Fabric)
* [ProConcepts: Map Authoring](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Map-Authoring)
* [ProConcepts: Reports](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Reports)
* [ProConcepts: Geometry](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Geometry)
* [ProGuide: Regression Testing](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Regression-Testing)
* [Pro Community Samples](https://github.com/Esri/arcgis-pro-sdk-community-samples) と [Snippets](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProSnippets) には新しいサンプルとスニペットがあります。

<!--
## Release notes
-->  
## リリースノート

<!--
### Installing ArcGIS Pro SDK for .NET
-->
### ArcGIS Pro SDK for .NET のインストール

<!--
ArcGIS Pro SDK for .NET can be downloaded and installed from within Visual Studio.
-->
ArcGIS Pro SDK for .NET は、以下のいずれかのオプションを使用してダウンロードし、インストールすることができます:

<!--
Read the [ProGuide: Installation and Upgrade](http://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade) for detailed installation instructions.
-->
詳細なインストール方法は、[ProGuide: Installation and Upgrade](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade) をご参照ください。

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
-->
| 名称|ファイル|機能|
| ------------- | ------------- |------------- |
| ArcGIS Pro SDK for .NET | proapp-sdk-templates.vsix | ArcGIS Pro アドインを作成するための、プロジェクトとアイテム テンプレートのコレクション|
| ArcGIS Pro SDK for .NET (Utilities)  | proapp-sdk-utilities.vsix  | ArcGIS Pro アドインの作成に役立つユーティリティのコレクション|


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
<tr><td><span title="ArcGIS Pro Map Pane Impersonation C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Map Pane Impersonation VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneVB32.png"></span> </td><td> ArcGIS Pro Map Pane Impersonation</td></tr>
<tr><td><span title="ArcGIS Pro Map Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolC32.png"></span> </td><td> <span title="ArcGIS Pro Map Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolVB32.png"></span> </td><td> ArcGIS Pro Map Tool</td></tr>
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
<tr><td><span title="ArcGIS Pro Backstage Tab C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabC32.png"></span></td><td> <span title="ArcGIS Pro Backstage Tab VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProBackstageTabVB32.png"></span> </td><td> ArcGIS Pro のバックステージ タブ </td></tr>
<tr><td><span title="ArcGIS Pro Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonC32.png"></span> </td><td> <span title="ArcGIS Pro Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonVB32.png"></span> </td><td> ArcGIS Pro ボタン </td></tr>
<tr><td><span title="ArcGIS Pro Button Palette C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteC32.png"></span> </td><td> <span title="ArcGIS Pro Button Palette VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProButtonPaletteVB32.png"></span> </td><td> ArcGIS Pro ボタン パレット</td></tr>
<tr><td><span title="ArcGIS Pro Combo Box C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxC32.png"></span> </td><td> <span title="ArcGIS Pro Combo Box VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProComboBoxVB32.png"></span> </td><td> ArcGIS Pro コンボ ボックス</td></tr>
<tr><td><span title="ArcGIS Pro Construction Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolC32.png"></span> </td><td> <span title="ArcGIS Pro Construction Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProConstructionToolVB32.png"></span> </td><td> ArcGIS Pro 作図ツール</td></tr>
<tr><td><span title="ArcGIS Pro Custom Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlC32.png"></span> 
</td>
<td> <span title="ArcGIS Pro Custom Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomControlVB32.png"> </span></td>
<td> ArcGIS Pro カスタム コントロール </td></tr>
<tr><td><span title="ArcGIS Pro Custom Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomItemC32.png"></span> 
</td>
<td> N/A</td>
<td> ArcGIS Pro カスタム アイテム</td></tr>
<tr><td><span title="ArcGIS Pro Custom Project Item C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProCustomProjectItemC32.png"></span> 
</td>
<td> N/A</td>
<td> ArcGIS Pro カスタム プロジェクト アイテム</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro ドッキング ウィンドウ</td></tr>
<tr><td><span title="ArcGIS Pro Dockpane with Burger Button C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Dockpane with Burger Button VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDockPaneVB32.png"></span> </td><td> ArcGIS Pro ドッキング ウィンドウ (ハンバーガー ボタン付き)</td></tr>
<tr><td><span title="ArcGIS Pro Drop Handler C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerC32.png"></span> </td><td> <span title="ArcGIS Pro Drop Handler VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProDropHandlerVB32.png"></span> </td><td> ArcGIS Pro ドロップ ハンドラー</td></tr>
<tr><td><span title="ArcGIS Pro Embeddable Control C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlC32.png"></span> </td><td> <span title="ArcGIS Pro Embeddable Control VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProEmbeddableControlVB32.png"></span> </td><td> ArcGIS Pro 埋め込み可能なコントロール</td></tr>
<tr><td><span title="ArcGIS Pro Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProGalleryVB32.png"></span> </td><td> ArcGIS Pro ギャラリー</td></tr>
<tr><td><span title="ArcGIS Pro Inline-Gallery C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryC32.png"></span> </td><td> <span title="ArcGIS Pro Inline-Gallery VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProInLineGalleryVB32.png"></span> </td><td> ArcGIS Pro インラインギャラリー</td></tr>
<tr><td><span title="ArcGIS Pro Layout Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProLayoutToolC32.png"></span> </td><td> <span title="ArcGIS Pro Layout Tool">N/A</td><td> ArcGIS Pro レイアウト ツール</td></tr>
<tr><td><span title="ArcGIS Pro Map Pane Impersonation C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneC32.png"></span> </td><td> <span title="ArcGIS Pro Map Pane Impersonation VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapPaneVB32.png"></span> </td><td> ArcGIS Pro マップ ウィンドウの偽装</td></tr>
<tr><td><span title="ArcGIS Pro Map Tool C#"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolC32.png"></span> </td><td> <span title="ArcGIS Pro Map Tool VB"><img src="https://Esri.github.io/arcgis-pro-sdk/images/VisualStudioTemplates/ArcGISProMapToolVB32.png"></span> </td><td> ArcGIS Pro マップ ツール</td></tr>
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
Note: For the following item templates a further description may be useful:
-->
注：さらに詳しい説明がある以下のアイテム テンプレートは、便利かもしれません。

<!--
##### Drop Handler
-->
##### ドロップ ハンドラー
<!--
The ArcGIS Pro Framework supports drag and drop via two virtual functions: [OnDragOver](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10438.html) and [OnDrop](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10439.html). Use the Drop Handler template to add basic implementations of these methods to your add-in to help get you started with drag and drop support for your custom panes and dockpanes.  
[Excel Drop Handler sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Content/ExcelDropHandler)
-->
ArcGIS Pro Framework では、2 つの仮想関数によるドラッグ&ドロップがサポートされています。それは、[OnDragOver](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10438.html) と [OnDrop](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10439.html) です。これらのメソッドの基本的な実装をアドインに追加し、カスタム ウィンドウやドッキング ウィンドウでドラッグ&ドロップの機能をサポートを開始するのに、ドロップ ハンドラー テンプレートを使用して下さい。  
[Excel Drop Handler サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Content/ExcelDropHandler)

<!--
##### Embeddable Control
-->
##### 埋め込み可能なコントロール
<!--
Use the Embeddable Control template to add a pop-up or similar UI to your custom map tools. When a map tool is activated, its associated embeddable control (if it has one) is displayed on-top-of the active map view. When the map tool is de-activated, the embeddable control is hidden.
[ProGuide: Using Embeddable Controls](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Using-Embeddable-Controls)  
[Basic Map Tool sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/BasicMapTool)  
[Map Tool with OverlayControl Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/MapToolWithOverlayControl)
-->
ポップアップ などの UI をカスタム マップツールに追加するには、埋め込み可能なコントロール テンプレートを使用して下さい。マップツールをアクティブにすると、もし存在する場合、関連した埋め込み可能なコントロールがアクティブなマップ ビュー上に表示されます。マップツールが非アクティブになると、埋め込み可能なコントロールは非表示になります。
[ProGuide: Using Embeddable Controls](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Using-Embeddable-Controls)  
[Basic Map Tool サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/BasicMapTool)  
[Map Tool with OverlayControl サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/MapToolWithOverlayControl)

<!--
##### Map Pane Impersonation
-->
##### マップ ウィンドウの偽装
<!--
If you want your custom pane to "use" the map TOC content control (and not a custom content control) then you must "impersonate" the map pane. Run this template to generate the necessary code to implement a custom pane with map pane impersonation.  
[ProGuide: Map Pane Impersonation](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Map-Pane-Impersonation)  
[ImpersonateMapPane Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/ImpersonateMapPane)
-->
マップ TOC コンテンツ コントロール（カスタム コンテンツ コントロールではなく）を "使用" したい場合は、マップ ウィンドウを "偽装" する必要があります。
マップ ウィンドウの偽装でカスタム ウィンドウを実装するのに必要なコードを生成するには、このテンプレートを実行します。  
[ProGuide: Map Pane Impersonation](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Map-Pane-Impersonation)  
[ImpersonateMapPane サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/ImpersonateMapPane)

<!--
#### ArcGIS Pro SDK for .NET utilities
-->
#### ArcGIS Pro SDK for .NET ユーティリティ
<!--
Package: proapp-sdk-utilities.vsix  
-->
パッケージ: proapp-sdk-utilities.vsix  

<!--
ArcGIS Pro SDK for .NET (Utilities) provides the following utilities that extend the Visual Studio environment:
-->
ArcGIS Pro SDK for .NET (Utilities) は、Visual Studio 環境を拡張する次のようなユーティリティ（日本語UI: ArcGIS Pro の参照先を修正、ArcGIS Pro の DAML Id を生成）を提供します。

![pro-fix-references](https://Esri.github.io/arcgis-pro-sdk/images/Home/proapp-sdk-utilities.png "ArcGIS Pro SDK(Utilities)") 

<!--
Name               | Description
----------------------------  | --------------------------------------
Pro Fix References utility | Fixes broken references in an ArcGIS Pro add-in, core host, configuration, or plug-in projects. Broken references can be caused when you share add-ins with other colleagues or download add-ins where the ArcGIS Pro assembly references point to a different location from where you installed them. Pro Fix References can be run on individual projects or all projects within a solution.
Pro Generate DAML Ids utility| Converts all of the ArcGIS Pro Desktop Application Markup Language (DAML) string IDs into static string properties organized by DAML element types (for example, Button, Dockpane, Tool, Condition, and so on). This allows you to use the IntelliSense feature of Visual Studio within your source code file to add IDs, rather than having to manually type DAML string IDs).
-->
名称               | 説明
----------------------------  | --------------------------------------
Pro Fix References utility | ArcGIS Pro アドイン、コア ホスト、構成管理、またはプラグイン プロジェクトの壊れた参照を修正します。壊れた参照は、アドイン を他の同僚と共有したり、ArcGIS Pro アセンブリ参照がインストールした場所とは異なる場所を指しているアドインをダウンロードした場合に発生することがあります。Pro Fix References は、ソリューション内の個々のプロジェクトまたはすべてのプロジェクトで実行できます。
Pro Generate DAML Ids utility | ArcGIS Pro Desktop Application Markup Language（DAML）のすべての文字列 ID を、DAML 要素タイプ（Button、Dockpane、Tool、Condition など）によって整理された静的な文字列プロパティに変換します。これにより、DAML 文字列 ID を手動で入力するのではなく、ソース コード ファイル内の Visual Studio の IntelliSense 機能を使用して ID を追加することができます。

<!--
### Getting started
-->
### Getting Started

<!--
See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) for step-by-step instructions on creating a basic button that appears on the ArcGIS Pro ribbon.
-->
ArcGIS Pro のリボンに表示されるボタンの作成方法は、[ProGuide: Build your first add-in](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) をご参照ください。

### ProSnippets

<!--
ProSnippets are ready-made snippets of code you can quickly insert into your ArcGIS Pro add-in. [List of available ProSnippets](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets).
-->
ProSnippets はArcGIS Pro アドインにすばやく挿入できるコード スニペットです。利用可能なスニペットの一覧は[利用可能な ProSnippets のリスト](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProSnippets) にあります。

<!--
### Deprecation Information
-->
### 非推奨情報
<!--
* ArcGIS Pro 2.9 is the last release with .NET Framework 4.8. ArcGIS Pro **3.0** will introduce support for .NET 6.0, Microsoft's latest edition of .NET. Support for .NET 6.0 will replace support for .NET Framework 4.8. With **3.0**, .NET Framework 4.8 will no longer be supported. This will be **a breaking change**.
* ArcGIS Pro 2.9 SDK is the last release with support for Visual Studio 2017 and 2019. The ArcGIS Pro **3.0** SDK will introduce support for Visual Studio 2022, Microsoft's latest edition of its IDE. Support for Visual Studio 2022 will replace support for Visual Studio 2017 and 2019. With **3.0**, Visual Studio 2017 and 2019 will no longer be supported..
* ChromiumWebBrowser has been been deprecated at 2.9. If you are currently using ChromiumWebBrowser control, please switch to using WebViewBrowser instead. [WebViewBrowser control](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#webviewbrowser-control)
-->
* ArcGIS Pro 2.9 は、.NET Framework 4.8 で動作する最後のリリースとなります。ArcGIS Pro **3.0** では、Microsoft の最新版の .NET である .NET 6.0 のサポートが導入されます。.NET 6.0 のサポートは、.NET Framework 4.8 のサポートを置き換えるものです。**3.0** では、.NET Framework 4.8 はサポートされなくなります。これは **互換性を破る変更** となります。
* ArcGIS Pro 2.9 SDK は、Visual Studio 2017 および 2019 をサポートする最後のリリースです。ArcGIS Pro **3.0** SDK では、Microsoft の最新版の IDE である Visual Studio 2022 のサポートが導入されます。Visual Studio 2022 のサポートは、Visual Studio 2017 と 2019 のサポートを置き換えることになります。**3.0** では、Visual Studio 2017 および 2019 はサポートされなくなります。
* ChromiumWebBrowser は 2.9 で非推奨となりました。現在、ChromiumWebBrowser コントロールを使用している場合は、代わりに WebViewBrowser を使用するように変更してください。[WebViewBrowser コントロール](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#webviewbrowser-コントロール)

<!--
### Previous versions
-->
### 過去バージョン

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
### Resources
-->
### 開発リソース

<!--
* [API Reference online](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference)
-->
* [オンライン API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference)
* <a href="http://pro.arcgis.com/en/pro-app/sdk/" target="_blank">ArcGIS Pro SDK for .NET (pro.arcgis.com)</a>
* [arcgis-pro-sdk-community-samples](http://github.com/Esri/arcgis-pro-sdk-community-samples)
<!--
* [ArcGIS Pro DAML ID Reference](http://github.com/Esri/arcgis-pro-sdk/wiki/ArcGIS-Pro-DAML-ID-Reference)
* [FAQ](http://github.com/Esri/arcgis-pro-sdk/wiki/FAQ)
* [ArcGIS Pro SDK icons](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.9.0.32739)
-->
* [ArcGIS Pro DAML ID Reference](http://github.com/EsriJapan/arcgis-pro-sdk/wiki/ArcGIS-Pro-DAML-ID-Reference)
* [FAQ](http://github.com/EsriJapan/arcgis-pro-sdk/wiki/FAQ)
* [ArcGIS Pro SDK アイコン](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.9.0.32739)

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
You can use the above Pro SDK Icons as the image for your controls on the Pro Ribbon. Code snippet below provides the pack URI to be used in your add-in's config.daml.
-->
上記の Pro SDK アイコンは、Pro リボン上のコントロールのイメージとして使用できます。以下のコードスニペットは、アドインの config.daml で使用するパック URI を提供しています。

```xml
<button...largeImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/<ImageNameHere>"/>
```
<!--The icons below are new at ArcGIS Pro 2.8. To use these icons, download the Icons.zip from this link: [ArcGIS Pro SDK Icons](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.8.0.29751)    
<p align = center><a href="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-third.png" target="_blank">
  <img align="center" src="https://Esri.github.io/arcgis-pro-sdk/images/Home/Image-of-icons-third.png"/>
</a></p> -->
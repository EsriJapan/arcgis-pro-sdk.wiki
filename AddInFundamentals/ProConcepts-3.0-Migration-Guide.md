<!-- 
ArcGISPro 3.0 is a breaking change release. The 3.0 API breaking changes and migration procedure for 2.x add-ins, configurations, core host applications, and plugin datasource extensions are discussed within this document. The migration procedures in this document apply to migrating a 2.x add-in to any 3.x release.
-->
ArcGISPro 3.0 は、変更点の多いリリースです。3.0 API の変更点および 2.x アドイン、構成管理、コアホスト アプリケーション、およびプラグイン データソース エクステンションの移行手順については、このドキュメントで説明します。このドキュメントの移行手順は、2.x アドインを任意の 3.x リリースに移行する場合に適用されます。

```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          04/20/2026
ArcGIS Pro:    3.7
Visual Studio: 2026
```

********

<!--
**In this topic**

* [Overview](#overview)
  * [Pro Document Version Change](#pro-document-version-change)
  * [Forwards Compatibility](#forwards-compatibility)
  * [Registering add-ins](#registering-add-ins)
  * [Add-in and Configuration Does Not Load](#add-in-and-configuration-does-not-load)
  * [Build Server use of ArcGISSignAddIn.exe](#build-server-use-of-arcgissignaddinexe)
* [Migrating to Pro 3.0](#migrating-to-pro-30)
  * [Install Pro and the Pro SDK for 3.x](#install-pro-and-the-pro-sdk-for-3x)
  * [Step 1 Conversion](#step-1-conversion)
    * [Conversion Notes](#conversion-notes)
      * [Target Framework](#target-framework)
      * [Config.daml desktopVersion and Config.xml version Attributes](#configdaml-desktopversion-and-configxml-version-attributes)
      * [Config.xml language Attribute](#configxml-language-attribute)
      * [AddinContent](#addincontent)
      * [Target "AfterBuild"](#target-afterbuild)
      * [Other Custom Content](#other-custom-content)
      * [XAML Resources Marked As Page](#xaml-resources-marked-as-page)
      * [3rd Party References and Non Esri DLLs](ProConcepts-3.0-Migration-Guide#3rd-party-references-and-non-esri-dlls)
      * [NotUsed Files](#notused-files)
      * [Copy Local Not Working](#copy-local-not-working)
  * [Step 2 Recompile and Fix API Breaking Changes](#step-2-recompile-and-fix-api-breaking-changes)
    * [.NET 6](#net-6)
      * [Microsoft Windows Compatibility Pack](#microsoft-windows-compatibility-pack)
    * [Deprecated Types and Members](#deprecated-types-and-members)
    * [64-bit Object IDs](#64-bit-object-ids)
    * [Additional API Breaking Changes](#additional-api-breaking-changes)
    * [Additional Resources](#additional-resources)
* [Breaking Changes By Assembly](#breaking-changes-by-assembly)
  * [ArcGIS.Core.dll](#arcgiscoredll)
  * [ArcGIS.CoreHost.dll](#arcgiscorehostdll)
  * [ArcGIS.Desktop.Catalog.dll](#arcgisdesktopcatalogdll)
  * [ArcGIS.Desktop.Core.dll](#arcgisdesktopcoredll)
  * [ArcGIS.Desktop.DataReviewer.dll](#arcgisdesktopdatareviewerdll)
  * [ArcGIS.Desktop.Editing.dll](#arcgisdesktopeditingdll)
  * [ArcGIS.Desktop.Extensions.dll](#arcgisdesktopextensionsdll)
  * [ArcGIS.Desktop.Framework.dll](#arcgisdesktopframeworkdll)
  * [ArcGIS.Desktop.Geoprocessing.dll](#arcgisdesktopgeoprocessingdll)
  * [Esri.ArcGIS.ItemIndex.dll](#esriarcgisitemindexdll)
  * [ArcGIS.Desktop.Layout.dll](#arcgisdesktoplayoutdll)
  * [ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll)
  * [ArcGIS.Desktop.TaskAssistant.dll](#arcgisdesktoptaskassistantdll)
  * [ArcGIS.Desktop.Workflow.dll](#arcgisdesktopworkflowdll)
* [CIM Persistence](#cim-persistence)
  * [Converting CIM Xml Previously Persisted at 2.x](#converting-cim-xml-previously-persisted-at-2x)
  * [Custom CIMGenericView and ViewXML](#custom-cimgenericview-and-viewxml)
  * [Map, Layout, and Layer Files and Packages](#map-layout-and-layer-files-and-packages)
  * [Map, Layout, and Layer URIs](#map-layout-and-layer-uris)
* [Additional Migration Notes](#additional-migration-notes)
  * [Custom Project Properties](#custom-project-properties)
  * [Custom Application Properties](#custom-application-properties)
  * [Embedded Python Toolbox](#embedded-python-toolbox)


-->
**トピック**

* [概要](#概要)
  * [Pro ドキュメントのバージョン変更](#pro-ドキュメントのバージョン変更)
  * [前方互換性](#前方互換性)
  * [アドインの登録](#アドインの登録)
  * [アドインと構成が読み込まれない](#アドインと構成が読み込まれない)
  * [ビルド サーバーでの ArcGISSignAddIn.exe の使用](#ビルド-サーバーでの-ArcGISSignAddIn.exe-の使用)
* [Pro 3.x への移行](#Pro-3.x-への移行)
  * [Pro と Pro SDK for 3.x のインストール](#Pro-と-Pro-SDK-for-3.x-のインストール)
  * [ステップ 1 変換](#ステップ-1-変換)
    * [変換メモ](#変換メモ)
      * [ターゲット フレームワーク](#ターゲット-フレームワーク)
      * [Config.daml の desktopVersion と Config.xml の version 属性](#Config.daml-の-desktopVersion-と-Config.xml-の-version-属性)
      * [Config.xml の language 属性](#Config.xml-の-language-属性)
      * [AddinContent](#addincontent)
      * [ターゲット "AfterBuild"](#ターゲット-AfterBuild)
      * [その他のカスタム コンテンツ](#その他のカスタム-コンテンツ)
      * [ページとしてマークされた XAML リソース](#ページとしてマークされた-XAML-リソース)
      * [サードパーティのリファレンスと Esri 以外の DLL](#サードパーティのリファレンスと-Esri-以外の-DLL)
      * [未使用のファイル](#未使用のファイル)
      * [ローカルにコピー機能が動作しない](#ローカルにコピー機能が動作しない)
  * [ステップ 2 再コンパイルと API の重大な変更点の修正](#ステップ-2-再コンパイルと-API-の重大な変更点の修正)
    * [.NET 6](#net-6)
      * [Microsoft Windows 互換機能パック](#Microsoft-Windows-互換機能パック)
    * [非推奨の型とメンバー](#非推奨の型とメンバー)
    * [64 ビットのオブジェクト ID](#64-ビットのオブジェクト-ID)
    * [追加の API の重大な変更点](#追加の-API-の重大な変更点)
    * [その他のリソース](#その他のリソース)
* [アセンブリの重大な変更点](#アセンブリの重大な変更点)
  * [ArcGIS.Core.dll](#arcgiscoredll)
  * [ArcGIS.CoreHost.dll](#arcgiscorehostdll)
  * [ArcGIS.Desktop.Catalog.dll](#arcgisdesktopcatalogdll)
  * [ArcGIS.Desktop.Core.dll](#arcgisdesktopcoredll)
  * [ArcGIS.Desktop.DataReviewer.dll](#arcgisdesktopdatareviewerdll)
  * [ArcGIS.Desktop.Editing.dll](#arcgisdesktopeditingdll)
  * [ArcGIS.Desktop.Extensions.dll](#arcgisdesktopextensionsdll)
  * [ArcGIS.Desktop.Framework.dll](#arcgisdesktopframeworkdll)
  * [ArcGIS.Desktop.Geoprocessing.dll](#arcgisdesktopgeoprocessingdll)
  * [Esri.ArcGIS.ItemIndex.dll](#esriarcgisitemindexdll)
  * [ArcGIS.Desktop.Layout.dll](#arcgisdesktoplayoutdll)
  * [ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll)
  * [ArcGIS.Desktop.TaskAssistant.dll](#arcgisdesktoptaskassistantdll)
  * [ArcGIS.Desktop.Workflow.dll](#arcgisdesktopworkflowdll)
* [CIM の永続性](#CIM-の永続性)
  * [2.x 以前で保持されていた CIM Xml の変換](#2.x-以前で保持されていた-CIM-Xml-の変換)
  * [カスタム CIMGenericView と ViewXML](#カスタム-CIMGenericView-と-ViewXML)
  * [マップ、レイアウト、およびレイヤー ファイルとパッケージ](#マップ-レイアウト-およびレイヤー-ファイルとパッケージ)
  * [マップ、レイアウト、レイヤーの URI](#マップ-レイアウト-レイヤーの-URI)
* [追加の移行に関する注意事項](#追加の移行に関する注意事項)
  * [カスタム プロジェクト プロパティ](#カスタム-プロジェクト-プロパティ)
  * [カスタム アプリケーション プロパティ](#カスタム-アプリケーション-プロパティ)
  * [組み込み Python ツールボックス](#組み込み-Python-ツールボックス)

<!--
## Overview  

At 3.0, ArcGIS Pro moved to .NET **6**, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. This is a breaking release change meaning that:
  * Add-ins, configurations, plugin datasources, and core host applications compiled on version 2.x of Pro will not **work** with Pro 3.0 or better
  * The public APIs (of Pro) are subject to **_change_**
  * The major version increment of Pro is changing from 2.x to 3.x.

Note: At ArcGIS Pro **3.3**, Pro moved to .NET 8 from .NET 6. If you are migrating from Pro 2.x at ArcGIS Pro 3.3+, then, generally speaking, substitute .NET **8** for occurrences of .NET 6 within the procedures described in this document.

Note: At ArcGIS Pro **3.7**, Pro moved to .NET 10 from .NET 8. If you are migrating from Pro 3.3 at ArcGIS Pro 3.7+, then, generally speaking, substitute .NET **10** for occurrences of .NET 8 within the procedures described in this document.


-->
## 概要

ArcGIS Pro は 3.0 で、.NET **6** に移行しました。これは Microsoft の最新バージョンの .NET (旧称「.NET Core」) であり、長期サポート (LTS) が適用されます。これは、次のことを意味する重大なリリース変更です。
  * Pro のバージョン 2.x でコンパイルされたアドイン、構成管理、プラグイン データソース、およびコアホスト アプリケーションは、Pro 3.0 以降では **動作しません**。
  * パブリック API (Pro の) は **_change_** の対象となります。
  * Pro のメジャー バージョンのインクリメントは 2.x から 3.x に変更されます。

注: ArcGIS Pro **3.3** で Pro は .NET 6 から .NET 8 に移行しました。ArcGIS Pro 3.3 以降 で Pro 2.x から移行する場合は、一般的に、このドキュメントに記載されている手順内で .NET 6 の代わりに .NET **8** を使用してください。

注: ArcGIS Pro **3.7** で Pro は .NET 8 から .NET 10 に移行しました。ArcGIS Pro 3.7 以降 で Pro 3.3 から移行する場合は、一般的に、このドキュメントに記載されている手順内で .NET 8 の代わりに .NET **10** を使用してください。

<!-- 
### Pro Document Version Change

At ArcGIS Pro 3.0, the document version of ArcGIS Pro Projects, project templates, packages, layer and map files (.aprx, .ppkx, .aptx, .pagx, .lyrx, .mapx, etc.) was also changed to 3.0. Any project, template, package, etc. created or _saved_ using ArcGIS Pro 3.0 will be saved with a document version of 3.0. This includes a file, package, template, etc. with a document version of 2.x opened in 3.0. Consult the [ArcGIS Pro migration help topic](https://doc.esri.com/en/arcgis-pro/latest/get-started/migrate-2x-to-3.html) in the Pro help for more detailed information.

Note: Map, Layout, and Layer (.mapx, .pagx, .lyrx) and packages (.mpkx, .lpkx), created at 2.x, can be read by public API at 3.0 **with no changes**. This is covered in the [Map, Layout, and Layer Files and Packages](#map-layout-and-layer-files-and-packages) section of this document.

-->
### Pro ドキュメントのバージョン変更

ArcGIS Pro 3.0 では、ArcGIS Pro プロジェクト、プロジェクト テンプレート、パッケージ、レイヤー、およびマップ ファイル (.aprx、.ppkx、.aptx、.pagx、.lyrx、.mapx など) のドキュメント バージョンも 3.0 に変更されました。ArcGIS Pro 3.0 を使用して作成または _保存_ されたプロジェクト、テンプレート、パッケージなどは、ドキュメント バージョン 3.0 で保存されます。これには、ドキュメント バージョン 2.x を 3.0 で開いたファイル、パッケージ、テンプレートなどが含まれます。詳細については、Pro ヘルプの [ArcGIS Pro 移行ヘルプ トピック](https://doc.esri.com/en/arcgis-pro/latest/get-started/migrate-2x-to-3.html) を参照してください。

注: 2.x で作成されたマップ、レイアウト、およびレイヤー (.mapx、.pagx、.lyrx) およびパッケージ (.mpkx、.lpkx) は、3.0 で **変更なしに** 公開 API から読み込むことができます。これについては、このドキュメントの [マップ、レイアウト、およびレイヤー ファイルとパッケージ](#マップ-レイアウト-およびレイヤー-ファイルとパッケージ) セクションで説明されています。

<!--
### Forwards Compatibility

Add-ins, configurations, and plugin datasources are forwards compatible across **minor releases** of Pro only. They are not forwards compatible across major releases. As the move from 2.9 to 3.0 is a **major** release, add-ins, configurations, plugin datasources, and core host applications compiled against a 2.x version of Pro must be **migrated** to Pro 3.x and **recompiled**.

The migration procedure is detailed below in the [Migrating to Pro 3.0](#migrating-to-pro-30) section.

-->
### 前方互換性

アドイン、構成管理、およびプラグイン データソースは、Pro の **マイナー リリース** 間でのみ前方互換性があります。メジャー リリース間での前方互換性はありません。2.9 から 3.0 への移行は **メジャー** リリースであるため、Pro の 2.x バージョンに対してコンパイルされたアドイン、構成管理、プラグイン データソース、およびコアホスト アプリケーションは、Pro 3.x に **移行** し **再コンパイル** する必要があります。

移行手順については、以下の [Pro 3.0 への移行](#Pro-3.0-への移行) セクションで詳しく説明しています。

<!--
### Registering add-ins

Attempting to register a 2.x add-in, configuration, or plugin datasource against Pro 3.x will fail though it will still be deployed. RegisterAddin.exe will pop-up a warning message alerting you that the add-in or configuration you are attempting to install won't be loaded because it is incompatible with the current version of Pro.

![reg-addin-failed.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/reg-addin-failed.png "Register Add-In Failed")

Proceeding with the installation deploys the archive file to the respective folder but when Pro starts it will not be loaded.

-->
### アドインの登録

2.x のアドイン、構成、またはプラグイン データソースを Pro 3.x に対して登録しようとすると、展開はされますが登録に失敗します。RegisterAddin.exe は、インストールしようとしているアドインまたは構成が現在のバージョンの Pro と互換性がないため、警告メッセージをポップアップ表示します。

![reg-addin-failed.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/reg-addin-failed.png "アドインの登録に失敗しました")

インストールを続行すると、アーカイブ ファイルがそれぞれのフォルダーに展開されますが、Pro の起動時に読み込みはされません。

<!-- 
### Add-in and Configuration Does Not Load

In many cases you may already have add-ins or configurations installed on your machine from a 2.x release when you upgrade Pro to 3.x. When you run Pro, previously installed add-ins, configurations, and plugin datasources from a 2.x release will not load in Pro 3.x. Any add-in that is incompatible with the current release will be shown as disabled on the Add-in Manager backstage tab of Pro. The add-ins must be [migrated to Pro 3.0](#migrating-to-pro-30) or better before they can be loaded. The same is true for configurations, plugin datasources, and core host applications*.

![addin-did-not-load.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-did-not-load.png "Add-In Did Not Load")

&#42;Core host applications must be migrated but they are not loaded by, nor registered with, Pro.

-->
### アドインと構成管理が読み込まれない

多くの場合、Pro を 3.x にアップグレードするときに、2.x リリースからすでにアドインまたは構成管理がマシンにインストールされている可能性があります。2.x リリースからインストールされたアドイン、構成管理、およびプラグインデータソースは、Pro 3.x では読み込まれません。現在のリリースと互換性のないアドインは、Pro のアドイン マネージャーのバックステージ タブに無効と表示されます。アドインは、ロードする前に [Pro 3.x に移行](#Pro-3.x-への移行) する必要があります。構成管理、プラグイン データソース、およびコアホスト アプリケーションについても同様です*。

![addin-did-not-load.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-did-not-load.png "アドインが読み込まれませんでした")

&#42;コア ホスト アプリケーションは移行する必要がありますが、Pro によって読み込まれたり、登録されたりすることはありません。

<!-- 
### Build Server use of ArcGISSignAddIn.exe

Note: per [ProConcepts Advanced Topics, manual configuration of a build server](ProConcepts-Advanced-Topics#method-2-manual-configuration-of-build-server), configuring a build server to use ArcGISSignAddIn.exe at 2.x (without installing ArcGIS Pro) required that the DADFLib.dll and zlibwap.dlls also be available in the server's Pro bin folder being referenced (for compilation purposes).

At 3.x, to sign the add-in using ArcGISSignAddIn.exe, _now_ copy ArcGISSignAddIn.exe, ArcGISSignAddIn.dll, ArcGISSignAddIn.runtimeconfig.json and DADFLib.dll to your server's Pro bin folder. Refer to the previously mentioned [ProConcepts Advanced Topics](ProConcepts-Advanced-Topics#method-2-manual-configuration-of-build-server) for more information.

-->
### ビルド サーバーでの ArcGISSignAddIn.exe の使用

注: [ProConcepts Advanced Topics, manual configuration of a build server](ProConcepts-Advanced-Topics#method-2-manual-configuration-of-build-server) に従って、ArcGISSignAddIn.exe を 2.x で (ArcGIS Pro をインストールせずに) 使用するようビルド サーバを構成するには、参照するサーバーの Pro bin フォルダーにも DADFLib.dll と zlibwap.dll を用意 (コンパイルの目的で) することが必要になりました。

3.x で、ArcGISSignAddIn.exe を使用してアドインに署名するには、ArcGISSignAddIn.exe、ArcGISSignAddIn.dll、ArcGISSignAddIn.runtimeconfig.json、および DADFLib.dll をサーバーの Pro bin フォルダーにコピーします。詳細については、前述の [ProConcepts Advanced Topics](ProConcepts-Advanced-Topics#method-2-manual-configuration-of-build-server) を参照してください。

<!-- 
## Migrating to Pro 3.0

Any 2.x Add-ins, configurations, plugin datasources, and core host application must be migrated to Pro 3.x before they can be run in (or on) the Pro application. The process of _migration_ is the main subject of this document and generally follows a two-step process:
  1. Add-ins, configurations, plugin datasources, and core host applications must be converted from .NET Framework 4.x to .NET 6
  1. Add-ins, configurations, plugin datasources, and core host applications must be recompiled against 3.x and resulting compilation errors (from API breaking changes) must be fixed.

For the remainder of this document the 4 extensibility patterns of Pro - Add-ins, configurations, plugin datasources, and core host applications - will be collectively referred to as "add-ins" unless there is a particular nuance or idiosyncrasy of one of the extensibility patterns that requires it be specifically mentioned for particular attention.

-->
## Pro 3.x への移行

2.x のアドイン、構成管理、プラグイン データソース、およびコア ホスト アプリケーションは、Pro アプリケーションで (または Pro アプリケーション上で) 実行する前に、Pro 3.x に移行する必要があります。移行のプロセスは、このドキュメントの主題であり、通常、次の 2 つのステップに従います。
  1. アドイン、構成管理、プラグイン データソース、およびコア ホスト アプリケーションは、.NET Framework 4.x から .NET 6 に変換する必要があります。
  1. アドイン、構成管理、プラグイン データソース、およびコア ホスト アプリケーションを 3.x に対して再コンパイルし、結果として生じるコンパイル エラー (API の重大な変更による) を修正する必要があります。

このドキュメントでは、Pro の 4 つの拡張パターン - アドイン、構成管理、プラグイン データソース、およびコア ホスト アプリケーション - をまとめて「アドイン」と呼びます。特別な注意のために具体的に言及されています。

<!--
### Install Pro and the Pro SDK for 3.x

To migrate your add-ins at 3.0 or better you must install the 3.x Pro SDK. Minimum [requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements) for the Pro SDK at 3.x are **Visual Studio 2022** and **.NET 6**. Moving to ArcGIS Pro 3.x SDK from 2.x is not an upgrade. To install ArcGIS Pro 3.x SDK when coming from 2.x, you must use the Extensions > Manage Extensions > Online and search for the Pro SDK VSIXs from the Visual Studio marketplace. Use the search string "ArcGIS Pro SDK". There will be 3 separate extensions you can install:

 * ArcGIS Pro SDK for .NET,
 * ArcGIS Pro SDK for .NET (Utilities)
 * ArcGIS Pro SDK for .NET (Migration).

Some things to keep in mind: ArcGIS Pro 3.x SDKs require Visual Studio 2022. Make sure you search for the ArcGIS Pro SDK inside Visual Studio 2022 or you will find ArcGIS Pro 2.9 SDK. Also ensure you have .NET 6.0.5 installed or [better](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md). There will not be an update notification from Visual Studio even if you have a previous version of the SDK installed and "Automatic updates" turned on.

-->

### Pro と Pro SDK for 3.0 のインストール

3.0 以上のアドインを移行するには、3.x Pro SDK をインストールする必要があります。3.x の Pro SDK の最小[要件](https://github.com/EsriJapan/arcgis-pro-sdk/wiki#開発要件)は **Visual Studio 2022** と **.NET 6** です。2.x から ArcGIS Pro 3.x SDK への移行は、アップグレードではありません。2.x から ArcGIS Pro 3.x SDK をインストールするには、エクステンション > エクステンションの管理 > オンラインを使用して、Visual Studio マーケットプレイスから Pro SDK vsixs を検索する必要があります。検索文字列は「ArcGIS Pro SDK」を使用します。インストールできるエクステンションは 3 つに分かれます：

* ArcGIS Pro SDK for .NET,
* ArcGIS Pro SDK for .NET (Utilities)
* ArcGIS Pro SDK for .NET (Migration).

いくつか注意点があります： ArcGIS Pro 3.x SDK には Visual Studio 2022 が必要です。Visual Studio 2022 内で ArcGIS Pro SDK を検索しないと、ArcGIS Pro 2.9 SDK が表示されることを確認してください。また、.NET 6.0.5 がインストールされているか、[それ以上](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md)であることを確認してください。旧バージョンの SDK をインストールし、「自動更新」をオンにしていても、Visual Studio からの更新通知はありません。

<!--
### Step 1 Conversion

Migration to Pro 3.x begins by converting your Add-ins from the .NET Framework to .NET 6. It is perfectly acceptable to migrate your add-in to .NET 6 **by hand**. In this case, simply use the Pro SDK Templates to create a new add-in (or configuration, or plugin, or corehost) project and copy over relevant source files, 3rd party dependencies (updated as needed to support .NET), NuGet references, etc. to re-construct a 3.x version of your 2.x project. This may be desirable if your add-in has particular idiosyncrasies or special settings that require manual reconfiguring for .NET. Otherwise, use the "Pro Migrate Project" utility which is the focus of the rest of this particular section.

Note: add-in developers should make whatever backups or copies of the pre-converted project as they require before running the conversion utility. Run **Pro Fix References** (from the proapp-sdk-utilities.vsix) to update the assembly paths within your 2.x .csproj/.vbproj _before_ running the migration tool if the add-in assembly paths need to be updated (e.g. you copied the 2.x add-in from another machine).

To install "Pro Migrate Project", run the "proapp-sdk-migration.vsix" that comes with the Pro SDK at 3.0 and 3.1. This will add the utility to the Visual Studio 2022 project context menu (alongside the other Pro SDK context menu options). 

![MigrateUtility.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/MigrateUtility.png "Migration Utility")

To run the migration utility, open the respective add-in, configuration, plugin datasource, or core host application project in Visual Studio **2022**. Next, right-click and run the "Pro Migrate Project" option to convert the add-in project (whether add-in, configuration, plugin datasource, or core host application) to .NET 6. The conversion utility can be used to convert both C# and VB.Net 2.x add-in projects. 

When the "Pro Migrate Project" conversion utility is run it prompts the user as to whether or not they want to proceed:

![MigrateUtility_YesNo.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/MigrateUtility_YesNo.png "Migration Utility Yes No")

Assuming "Yes" is selected, the conversion utility performs the relevant conversion of the add-in project to .NET 6. The user should acknowledge the "migration completed successfully" prompt and click "Reload" on the Visual Studio prompt to reload the project. Post conversion:

* The target framework will have been changed to .NET 6.0
* The output add-in .csproj or .vbproj will be converted to .NET project format (which is significantly different from the .NET Framework format)
  * The project References folder will have been changed to a .NET Dependencies folder
* The `desktopVersion` attribute in the Config.daml will have been changed to 3.x
* For plugins, the `version` attribute will have been changed to 3.x
* For plugins, the `language` attribute will have been changed to `CLR:PluginDS`.
* Build Action "AddinContent" will have been changed to Build Action "Content" &#40;refer to [AddinContent](#addincontent) for more information&#41;
* Custom Targets are copied over unchanged except for `<Target Name="AfterBuild" ...>`. It will be changed to `<Target Name="SignAddin" ...>`.
* Pro SDK Nuget references are updated to the reference the 3.x Nuget. Refer to [ProGuide ArcGIS Pro Extensions Nuget](ProGuide-ArcGIS-Pro-Extensions-NuGet) for more information on the 3.x Pro SDK Nuget.
* Project xaml resource dictionaries will have been changed from Build Action "Resource" to Build Action "Page"
* External links will remain as external links
* 3rd party DLL references are not converted. They must be added back by hand, as needed.&#42;

At the conclusion of the migration, a migration status report (in both an html and txt format) will have been added to the Visual Studio project TOC. Review the migration status report for any outstanding conversion issues the migrate tool identified that need to be resolved by hand. For example, updating the Pro SDK Nuget reference to 3.x.

&#42;Any Add-ins making use of 3rd party Nuget packages or particular custom or non-Microsoft .NET Framework libraries and dlls in their 2.x Visual Studio projects will have to make whatever changes may be needed to reference appropriate .NET 6 equivalents **by hand**.

Before and After conversion view of the Visual Studio TOC of a 2.x Add-In:

![addin-before-after2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-before-after2.png "Add-in Before and After Conversion")

-->
### ステップ 1 変換

Pro 3.x への移行は、アドインを .NET Framework から .NET 6 に変換することから始まります。アドインを **手動** で .NET 6 に移行しても問題ありません。この場合、Pro SDK テンプレートを使用して新しいアドイン (または構成、プラグイン、またはコアホスト) プロジェクトを作成し、関連するソース ファイル、サード パーティーの依存関係 (.NET をサポートするために必要に応じて更新)、Nuget 参照などをコピーし、2.x プロジェクトの 3.x バージョンを再構築します。これは、アドインに特定の特異性がある場合や、.NET 用に手動で再構成する必要がある特別な設定がある場合に適しています。それ以外の場合は、この特定のセクションの残りの部分で焦点を当てている「Pro Migrate Project」ユーティリティーを使用してください。

注: アドイン開発者は、migration utility を実行する前に、必要に応じて、変換前のプロジェクトのバックアップまたはコピーを作成する必要があります。アドインのアセンブリ パスを更新する必要がある場合 (2.x アドインを他のマシンからコピーした場合など)、移行ツールを実行する前に **Pro Fix References** (proapp-sdk-utilities.vsix より) を実行して 2.x.csproj/.vbproj のアセンブリ パスを更新してください。

「Pro Migrate Project」をインストールするには、Pro SDK 3.x に付属の「proapp-sdk-migration.vsix」を実行します。これにより、Visual Studio 2022 プロジェクトのコンテキスト メニューにユーティリティーが追加されます (他の Pro SDK コンテキスト メニュー オプションと共に)。

![MigrateUtility.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/MigrateUtility.png "Migration Utility")

migration utility を実行するには、Visual Studio **2022** でそれぞれのアドイン、構成管理、プラグイン データソース、またはコア ホスト アプリケーション プロジェクトを開きます。次に、右クリック > [Pro Migrate Project] オプションを実行し、アドイン プロジェクト (アドイン、構成、プラグイン データソース、またはコアホスト アプリケーション) を .NET 6 に変換します。変換ユーティリティーを使用して、C# と VB.Net の両方の 2.x アドイン プロジェクトを変換できます。

「Pro Migrate Project」変換ユーティリティーを実行すると、続行するかどうかをユーザーに確認するメッセージが表示されます。

![MigrateUtility_YesNo.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/MigrateUtility_YesNo.png "Migration Utility Yes No")

[Yes] が選択されている場合、変換ユーティリティーは、アドイン プロジェクトから .NET 6 への関連する変換を実行します。ユーザーは、[migration completed successfully] プロンプトを確認し、Visual Studio プロンプトで [Reload] をクリックしてプロジェクトを再読み込みする必要があります。変換後:

* 対象フレームワークは .NET 6.0 に変更されます。
* 出力アドイン .csproj または .vbproj は .NET プロジェクト形式に変換されます (.NET Framework 形式とは大きく異なります)。
  * プロジェクトの References フォルダーは .NET Dependencies フォルダーに変更されます。
* Config.daml の `desktopVersion` 属性が 3.x に変更されます
* プラグインの場合、`version` 属性は 3.x に変更されます
* プラグインの場合、`language` 属性は `CLR:PluginDS` に変更されます。
* Build Action "AddinContent" は Build Action "Content" に変更されます。&#40;詳細については、[AddinContent](#addincontent) を参照してください&#41;
* カスタム ターゲットは、`<Target Name="AfterBuild" ...>` を除いて変更されずにコピーされます。`<Target Name="SignAddin" ...>` に変更されます。
* Pro SDK Nuget リファレンスは、3.x Nuget リファレンスに更新されます。Pro SDK 3.x Nuget の詳細については、[ProGuide ArcGIS Pro Extensions Nuget](ProGuide-ArcGIS-Pro-Extensions-NuGet) を参照してください。
* プロジェクトの xaml リソース ディクショナリは、ビルド アクション "Resource" からビルド アクション "Page" に変更されます。
* 外部リンクは外部リンクのままです。
* サード パーティーの DLL 参照は変換されません必要に応じて、手動で追加する必要があります。&#42;

移行の最後に、移行ステータス レポート (html および txt 形式の両方) が Visual Studio プロジェクト TOC に追加されます。 手動で解決する必要がある、移行ツールが特定した未解決の変換の問題がないか、移行ステータス レポートを確認します。 例えば、Pro SDK Nuget リファレンスを 3.x に更新します。

&#42;2.x Visual Studio プロジェクトでサード パーティの Nuget パッケージ、または特定のカスタムまたは Microsoft 以外の .NET Framework ライブラリと dll を使用するすべてのアドインは、適切な .NET 6 相当物を参照するために必要な変更を **手動で** 行う必要があります。

2.x アドインの Visual Studio TOC の変換前と変換後のビュー:

![addin-before-after2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-before-after2.png "変換前後のアドイン")

<!--
### Conversion Notes

Additional notes concerning add-in conversion.

-->
### 変換メモ

アドインの変換に関する追加の注意事項。

<!--
#### Target Framework

The target framework of add-in .csproj's and .vbproj's must be changed to .NET 6 from which ever version of .NET Framework it is currently using at 2.x (most likely .NET Framework version 4.8). The Pro Migrate Project utility will automatically change the target framework for you, otherwise it will need to be changed by hand*. 

&#42;There are structural differences between a Visual Studio .NET Framework project and a Visual Studio .NET (or ".NET Core") project. It may be that, if you choose not to use the Pro Migrate Project utility, you have to make a new Visual Studio add-in project with the .NET 6 target framework set and then copy the relevant 2.x add-in content "over" manually. 

-->
#### ターゲット フレームワーク

アドイン .csproj および .vbproj のターゲット フレームワークは、現在 2.x で使用している .NET Framework のバージョン (ほとんどの場合、.NET Framework バージョン 4.8) から .NET 6 に変更する必要があります。Pro Migrate Project ユーティリティーは、ターゲット フレームワークを自動的に変更します。それ以外の場合は、手動で変更する必要があります*。

&#42;Visual Studio .NET Framework プロジェクトと Visual Studio .NET (または ".NET Core") プロジェクトの間には構造上の違いがあります。Pro Migrate Project ユーティリティを使用しないことを選択した場合は、.NET 6 ターゲット フレームワーク セットを使用して新しい Visual Studio アドイン プロジェクトを作成し、関連する 2.x アドイン コンテンツを手動でコピーする必要があります。

<!-- 
#### Config.daml desktopVersion and Config.xml version Attributes

Add-ins and configurations created prior to 3.0 will have a `desktopVersion` value in their Config.daml of 2.9 or less. Plugin datasources created prior to 3.0 will have a `version` attribute on the `<Target ...>` element in their Config.xml of 2.9 or less. The conversion utility will change the Config.daml `desktopVersion` and Config.xml `version` (for plugin datasources) to 3.x, otherwise these changes must be made by hand.

Refer to [Pro Concepts Advanced Topics, Add-in Versioning](ProConcepts-Advanced-Topics#add-in-versioning) for more information on versioning.

Additionally, if you are using the Pro Migrate Project utility to migrate a 2.x add-in to **3.2**, the desktopVersion attribute in your config.daml may be being set incorrectly. At 3.2, the migration tool may be writing the build number into the desktopVersion attribute _twice_. For example, in the snippet below notice that the build number in the `desktopVersion` attribute has been duplicated - `3.2.0.49743.49743` whereas it should be `3.2.0.49743`: 
-->
#### Config.daml の desktopVersion と Config.xml の version 属性

3.0 より前に作成されたアドインと構成管理では、Config.daml の「desktopVersion」値が 2.9 以下になります。3.0 より前に作成されたプラグイン データソースには、2.9 以下の Config.xml の `<Target ...>` 要素に `version` 属性があります。変換ユーティリティーは、Config.daml `desktopVersion` および Config.xml `version` (プラグイン データソース用) を 3.x に変更します。それ以外の場合、これらの変更は手動で行う必要があります。

バージョン管理の詳細については、[Pro Concepts Advanced Topics, Add-in Versioning](ProConcepts-Advanced-Topics#add-in-versioning) を参照してください。

さらに、Pro Migrate Project ユーティリティーを使用して 2.x アドインを **3.2** に移行する場合、config.daml の desktopVersion 属性が正しく設定されていない可能性があります。3.2 では、移行ツールが desktopVersion 属性にビルド番号を 2 回書き込んでいる可能性があります。例えば、以下のスニペットでは、`desktopVersion` 属性のビルド番号が `3.2.0.49743` であるべきところ、`3.2.0.49743.49743` と重複していることに注意してください。


```xml
<AddInInfo id="{xxxx-xxx}" version="1.0" desktopVersion="3.2.0.49743.49743">
```

<!-- 
To fix this issue, simply remove the duplicate value of the build number in the `desktopVersion` attribute.  The snippet below shows the correct format for the desktopVersion attribute (the duplicate build number has been removed):
-->
この問題を解決するには、単に `desktopVersion` 属性のビルド番号の重複した値を削除します。以下のスニペットは、desktopVersion 属性の正しいフォーマットを示しています（ビルド番号の重複は削除されています）

```xml
<AddInInfo id="{xxxx-xxx}" version="1.0" desktopVersion="3.2.0.49743">
```

<!--
Note: this issue has only been observed with the Pro Migrate Project utility at 3.2. This issue has not been observed at 3.0 or 3.1.
-->
注：この問題は、3.2 の Pro Migrate Project ユーティリティでのみ確認されています。この問題は 3.0 または3.1 では確認されていません。


<!-- 
#### Config.xml Language Attribute

At 3.0 or better, the 2.x  `<AddIn language="CLR4.X.X" ...>` attribute in the Config.xml must be changed to `CLR:PluginDS`. The conversion utility will make this change automatically to the Config.xml, otherwise the change must be made by hand.
-->
#### Config.xml の language 属性

3.0 以降では、2．x のConfig.xml の `<AddIn language="CLR4.X.X" ...>` 属性を `CLR:PluginDS` に変更する必要があります。変換ユーティリティーは、この変更を Config.xml に自動的に行います。それ以外の場合は、手動で変更する必要があります。

```xml
Config.xml
<!-- before at 2.x -->
<AddIn language="CLR4.7.2" library="AcmePluginDatasource.dll" namespace="AcmePluginDatasource">
    <ArcGISPro>
      ...

<!-- at 3.x  -->
<AddIn language="CLR:PluginDS" library="AcmePluginDatasource.dll" namespace="AcmePluginDatasource">
    <ArcGISPro>
      ...
```

<!-- 
#### AddinContent

At 3.0 and better, the custom Visual Studio build action **AddinContent** is no longer supported. To embed custom content within the add-in archive, add-ins should use the built-in build action **Content** instead. 

![addin-content2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-content2.png "AddinContent type deprecated")

The Pro SDK "Pro Migrate Project" tool will automatically convert AddinContent types to Content in the converted .csproj and .vbproj, otherwise the change must be made by hand.
-->
#### AddinContent

3.0 以降では、カスタム Visual Studio ビルド アクション **AddinContent** はサポートされなくなりました。 アドイン アーカイブ内にカスタム コンテンツを埋め込むには、アドインは代わりに組み込みのビルド アクション **Content** を使用する必要があります。

![addin-content2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/addin-content2.png "非推奨となった AddinContent タイプ")

Pro SDK の "Pro Migrate Project" ツールは、変換された .csproj および .vbproj で AddinContent タイプを Content に自動的に変換します。それ以外の場合、変更は手動で行う必要があります。

```xml
<!-- At 2.x -->
 <ItemGroup>
   <AddInContent Include="ReadMe.md" />
 </ItemGroup>

<!-- At 3.x -->
<ItemGroup>
  <Content Include="ReadMe.md" />
</ItemGroup>
```

<!-- 
#### Target "AfterBuild"

If your add-in or configuration is using a `<Target Name="AfterBuild" ...>` element within your .csproj or .vbproj &#40;i.e. as documented in the [ProGuide Digitally Signed Add-ins and Configurations](ProGuide-Digitally-signed-add-ins-and-configurations) for **2.x**&#41; then _that_ Target element will be changed from: `<Target Name="AfterBuild" DependsOnTargets="PackageArcGISContents">` to `<Target Name="SignAddIn" AfterTargets="PackageArcGISContents">`. This change is likewise reflected in the previously mentioned ProGuide for 3.x.

All other `<Target ...>` elements are copied over unchanged. The contents of **all** Target elements, to include the above mentioned `<Target Name="AfterBuild" ...>`, are also copied over unchanged (eg any `<Exec ...>` elements). These may or may not need to be modified by hand depending on the idiosyncrasies of the Target content itself relevant to .NET.

For more information on the use of a Target element with MSBuild consult [Target Element - MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/target-element-msbuild?view=vs-2022)

 -->
#### ターゲット "AfterBuild"

アドインまたは構成が .csproj または .vbproj 内で `<Target Name="AfterBuild" ...>` 要素を使用している場合 &#40;つまり [ProGuide Digitally Signed Addins and Configrations](ProGuide-Digitally-signed-add-ins-and-configurations) **2.x**&#41; に記載されているとおりの場合、_その_ ターゲット要素は、`<Target Name="AfterBuild" DependsOnTargets="PackageArcGISContents">` から `<Target Name="SignAddIn" AfterTargets="PackageArcGISContents">` に変更されます。この変更は、前述の ProGuide for 3.x にも同様に反映されています。

他のすべての `<Target ...>` 要素は変更されずにコピーされます。上記の `<Target Name="AfterBuild" ...>` を含む **all** ターゲット要素の内容も、変更されずにコピーされます (例えば、すべての `<Exec ...>` 要素)。これらは、.NET に関連するターゲット コンテンツ自体の特異性に応じて、手動で変更する必要がある場合とない場合があります。

MSBuild での Target 要素の使用の詳細については、[Target Element - MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/target-element-msbuild?view=vs-2022) を参照してください。

<!-- 
#### Other Custom Content

Any custom .csproj or .vbproj content added as _Resource_, _Content_, _AddinContent_ (see above), or _None_ will be migrated into the converted .csproj or .vbproj by the migration tool. The "Copy to Output Directory" setting is also preserved&#42;.

![converted-content.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/converted-content.png "Converted Content")

&#42; There is a bug with Visual Studio version 17.0.0 - 17.1.2. Copy to Output Directory always shows "None" in the item properties window. To determine if the Copy to Output Directory is properly set, view the item definition in the .csproj or .vbproj file. It should look similar to the below xml:
-->
#### その他のカスタム コンテンツ

_Resource_、_Content_、_AddinContent_ (上記参照)、または _None_ として追加されたカスタム .csproj または .vbproj コンテンツは、移行ツールによって変換された .csproj または .vbproj に移行されます。「出力ディレクトリにコピー」設定も保持されます&#42;。

![converted-content.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/converted-content.png "変換されたコンテンツ")

&#42; Visual Studio バージョン 17.0.0 ～ 17.1.2 にバグがあります。 出力ディレクトリにコピーすると、アイテムのプロパティ ウィンドウに常に「なし」と表示されます。 [出力ディレクトリにコピー] が適切に設定されているかどうかを判断するには、.csproj または .vbproj ファイルのアイテム定義を表示します。 以下の xml のようになります。

```xml
<!-- content type None, CopyToOutputDirectory 'Copy Always' -->
<ItemGroup>
    <None Include="Content\MS_Word_Doc.docx">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>

<!-- content type None, CopyToOutputDirectory 'Copy if Newer' -->
<ItemGroup>
    <None Include="Content\MS_Word_Doc.docx">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
```

<!-- 
#### XAML Resources Marked As Page

With Visual Studio 2019 | 2017 and .NET _Framework_ projects, xaml resources (i.e. 'Resource Dictionaries') are added to a project with a build action of type "Resource". For Visual Studio 2022 and _.NET 6_, xaml resources must be marked as build action "Page". This includes xaml templates for DAML galleries and combo boxes. Xaml templates still marked as "Resource" in a .NET 6 project will not load and the pack Uri will return _null_.

When migrating from 2x to 3.x, the migration tool will make the xaml resource build action change for you automatically, however, if converting your addins by hand, ensure that your xaml resources are changed to build action "Page". 

![resource-page.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/resource-page.png "Xaml Resource build action 'Page'")

When adding a new Resource Dictionary at 3.x via the Visual Studio 2022 item template, Visual Studio will automatically set the correct build action for you so new xaml resource references do not have to be changed.

-->
#### ページとしてマークされた XAML リソース

Visual Studio 2019 | 2017 および .NET _Framework_ プロジェクトでは、xaml リソース (つまり、「リソース ディクショナリ」) が「Resource」タイプのビルド アクションでプロジェクトに追加されます。Visual Studio 2022 および _.NET 6_ の場合、xaml リソースはビルド アクション「Page」としてマークする必要があります。これには、DAML ギャラリーとコンボ ボックスの xaml テンプレートが含まれます。.NET 6 プロジェクトで「Resource」としてマークされたままの Xaml テンプレートは読み込まれず、パック Uri は _null_ を返します。

2x から 3.x に移行する場合、移行ツールによって xaml リソースのビルド アクションが自動的に変更されますが、アドインを手動で変換する場合は、xaml リソースがビルド アクション「Page」に変更されていることを確認してください。

![resource-page.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/resource-page.png "Xaml リソース ビルド アクション「Page」")

Visual Studio 2022 項目テンプレートを介して 3.x で新しいリソース ディクショナリーを追加すると、Visual Studio は自動的に正しいビルド アクションを設定するため、新しい xaml リソース参照を変更する必要はありません。

<!--
#### 3rd Party References and Non-Esri DLLs

The migration tool cannot discern if a given DLL reference is compatible with .NET or not. Therefore all 3rd party references (i.e. non-Esri) are excluded from the converted .csproj/.vbproj. The add-in developer should add the relevant references back to the converted project by hand. Developers may also have to similarly add back in Nuget package references for the same reason.
-->
#### サードパーティのリファレンスと Esri 以外の DLL

移行ツールは、特定の DLL 参照が .NET と互換性があるかどうかを識別できません。したがって、すべてのサード パーティーの参照 (つまり、Esri 以外) は、変換された .csproj/.vbproj から除外されます。アドイン開発者は、関連する参照を変換されたプロジェクトに手動で追加する必要があります。 開発者は、同じ理由で Nuget パッケージ参照を同様に追加し直す必要がある場合もあります。
<!--
#### NotUsed Files

In .NET 6 and Visual Studio 2022, all source files in the project folder are automatically included in the build **_by default_**. In .NET Framework Visual Studio 2017/2019 projects, source files that are present in the project folder, but are not _explicitly_ referenced in the 2.9 project file, are ignored by the build or "not used". Therefore, if the migration tool finds source files in the project folder that are "not used", it will add a ".NotUsed" extension to ensure they remain excluded from the .NET 6/3.x build. Refer to [MSBuild EnableDefaultItems](https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#enabledefaultitems) for more information on enabling or disabling default content.
-->
#### 未使用のファイル

.NET 6 および Visual Studio 2022 では、**_既定で_** プロジェクト フォルダー内のすべてのソース ファイルが自動的にビルドに含まれます。.NET Framework Visual Studio 2017/2019 プロジェクトでは、プロジェクト フォルダーに存在するが、2.9 プロジェクト ファイルで _明示的に_ 参照されていないソース ファイルは、ビルドによって無視されるか、「使用されません」。そのため、移行ツールがプロジェクト フォルダー内に "未使用" のソース ファイルを見つけた場合、それらが .NET 6/3.x ビルドから除外されたままになるように ".NotUsed" 拡張子が追加されます。 詳細については、[MSBuild EnableDefaultItems](https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#enabledefaultitems) を参照してください。

<!--
#### Copy Local Not Working

Copy Local is not working correctly with Microsoft Visual Studio 2022 versions 17.1.6 or earlier. In ArcGIS Pro, we use a setting of "CopyLocal=No" to prevent ArcGIS Pro assemblies being written out into the add-in archive. Essentially, we do not want the Pro assembly references to be written out to the add-in assembly cache at runtime. Instead, we want the add-in to use the Pro assemblies that the Pro application has already loaded (from the Pro bin folder). Additionally, "CopyLocal=No" drastically reduces the size of the add-in archive as the assemblies are not included in it.

To fix this issue, it is recommended that you upgrade your Visual Studio 2022 to 17.**2** or better. After upgrading your Visual Studio 2022, “clean” the add-in project and ensure that the “obj” folder, within the project, is deleted. Check all Pro assembly reference properties in the .csproj or .vbproj and ensure that CopyLocal is set to No. Rebuild the project.

If you remain on 17.1.6 or less, the migration tool will "fix" the copy local behavior for assembly references already in the add-in project being migrated. However, if you do add additional assembly references - including non-Esri references - to the project _after_ running the migration, and CopyLocal=No, then they must be fixed manually (unless you upgrade your Visual Studio 2022 to 17.1.2).

To fix an assembly reference with CopyLocal=No, edit the .csproj/.vbproj entry for the relevant assembly|assemblies and add a `<Private>False</Private>` to the entry to enforce the CopyLocal=No behavior (note: CopyLocal Yes\No is stored as True|False in the project file). `<Private>` is the proper [documented tag in MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022) to use to control Copy Local. A `<CopyLocal>` tag, if present, will be **_ignored_**.

Here are some before and after examples of Assembly References without and then with the fix:

This is the default - no Copy Local specified so the behavior will default to **true** or "Yes":
-->
#### ローカルにコピー機能が動作しない

ローカル コピーは、Microsoft Visual Studio 2022 バージョン 17.1.6 以前では正しく機能しません。ArcGIS Pro では、"CopyLocal=No" の設定を使用して、ArcGIS Pro アセンブリがアドイン アーカイブに書き出されないようにします。基本的に、実行時に Pro アセンブリ参照がアドイン アセンブリ キャッシュに書き込まれることは望ましくありません。代わりに、Pro アプリケーションが (Pro bin フォルダーから) 既に読み込んでいる Pro アセンブリをアドインで使用する必要があります。さらに、"CopyLocal=No" は、アセンブリがアドイン アーカイブに含まれないため、アドイン アーカイブのサイズを大幅に削減します。

この問題を解決するには、Visual Studio 2022 を 17.**2** 以上にアップグレードすることをお勧めします。 Visual Studio 2022 をアップグレードした後、アドイン プロジェクトを "クリーン" し、プロジェクト内の "obj" フォルダーが削除されていることを確認します。.csproj または .vbproj 内のすべての Pro アセンブリ参照プロパティを確認し、CopyLocal が No に設定されていることを確認します。プロジェクトを再構築します。

17.1.6 以下を使用している場合、移行ツールは、移行中のアドイン プロジェクトに既に存在するアセンブリ参照のコピー ローカル動作を "修正" します。ただし、追加のアセンブリ参照 (Esri 以外の参照を含む) を移行の実行後にプロジェクトに追加し、CopyLocal = No の場合は、手動で修正する必要があります (Visual Studio 2022 を 17.1.2 にアップグレードしない限り)。

CopyLocal=No でアセンブリ参照を修正するには、関連するアセンブリ|アセンブリの .csproj/.vbproj エントリを編集し、エントリに `<Private>False</Private>` を追加して、CopyLocal=No の動作を強制します (注: CopyLocal Yes\No はプロジェクト ファイルに True|False として保存されます)。`<Private>` は、Copy Local を制御するために使用する適切な [MSBuild のドキュメント化されたタグ](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022) です。`<CopyLocal>` タグが存在する場合、**_ignored_** になります。

修正前と修正後のアセンブリ参照の前後の例を次に示します。

これがデフォルトです - コピー ローカルが指定されていないため、動作はデフォルトで **true** または "Yes" になります。

```xml

<Reference Include="ArcGIS.Desktop.Framework">
  <HintPath>C:\Program Files\ArcGIS\Pro\bin\ArcGIS.Desktop.Framework.dll</HintPath>
</Reference>
```

<!--
In this example, the user, via the VS 2022 UI has set "CopyLocal=No" on the UI - note that VS 2022 has added a `<CopyLocal>False</CopyLocal>` tag to the assembly reference. This will correctly sync the Visual Studio UI but, unfortunately, will be ignored by MSBuild and the assembly will be copied local anyway. This is the Visual Studio **bug** - it adds a "CopyLocal" tag instead of a "Private" tag. It should be using a "Private" tag.
-->
この例では、ユーザーは VS 2022 UI を介して UI で「CopyLocal=No」を設定しています。VS 2022 がアセンブリ参照に「<CopyLocal>False</CopyLocal>」タグを追加していることに注意してください。これにより、Visual Studio UI が正しく同期されますが、残念ながら、MSBuild では無視され、アセンブリはとにかくローカルにコピーされます。これは Visual Studio の **バグ** で、"Private" タグの代わりに "CopyLocal" タグが追加されます。「プライベート」タグを使用する必要があります。

```xml
<Reference Include="ArcGIS.Desktop.Framework">
  <HintPath>C:\Program Files\ArcGIS\Pro\bin\ArcGIS.Desktop.Framework.dll</HintPath>
  <CopyLocal>False</CopyLocal>  <!-- this tag is -ignored- -->
</Reference>
```

<!--
The reference must be fixed by hand to include the missing `<Private>False</Private>` tag to disable copy local. "<Private>" is the [documented tag in MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022) for controlling copy local behavior:
-->
このリファレンスは、コピー ローカルを無効にするために、欠落している `<Private>False</Private>` タグを含むように手作業で修正する必要があります。"<Private>" はコピー ローカルの動作を制御するための [MSBuildで文書化されたタグ](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022) です。

```xml
<Reference Include="ArcGIS.Desktop.Framework">
  <HintPath>C:\Program Files\ArcGIS\Pro\bin\ArcGIS.Desktop.Framework.dll</HintPath>
  <CopyLocal>False</CopyLocal>  <!-- this tag is -ignored- -->
  <Private>False</Private> <!-- to prevent copy local, this tag is -required- -->
</Reference>
```

<!--
Note that the "CopyLocal" tag can also be deleted if you prefer - though the UI CopyLocal selection will show blank (no option selected).
-->
必要に応じて「CopyLocal」タグを削除することもできますが、UI の CopyLocal 選択には空白が表示されます (オプションが選択されていません)。

```xml
<Reference Include="ArcGIS.Desktop.Framework">
  <HintPath>C:\Program Files\ArcGIS\Pro\bin\ArcGIS.Desktop.Framework.dll</HintPath> 
  <!-- to prevent copy local, this tag is -required- -->
  <Private>False</Private> <!-- note: CopyLocal tag has been deleted -->
</Reference>
```

<!-- 
### Step 2 Recompile and Fix API Breaking Changes

Once the add-in has been converted, the second step is to compile the add-in and fix all compiler errors resulting from the conversion to .NET 6. Breaking changes will generally fall into one of 4 categories:

 1. Changes related to the switch from .NET Framework 4.x to .NET 6 (minor). You may need to add the [Microsoft Windows Compatibility Pack](#microsoft-windows-compatibility-pack) nuget to your project.
 1. Classes, methods, and properties previously deprecated at a 2.x release are **deleted** at 3.0
 1. Object IDs are now defined as 64 bit (long) in the Pro APIs at 3.0. This "extra width" in the public APIs is to accommodate any present and future changes to 64 bit oids in the geodatabase and underlying databases.
 1. API Changes related to naming, parameter ordering, etc. to improve consistency, quality, and remove duplicate functionality. This also includes breaking changes related to removal of CIM XML persistence at 3.0.

To fix a compiler error, the old reference (to class, method, property, enum, etc.) must be changed to the new reference. An overview of each of these categories follows.

Note: There may be other changes required, not strictly API (breaking) changes, related to porting custom add-in content such as a python toolbox or custom project and application properties for use with 3.x. These considerations are covered in the [Additional Migration Notes](#additional-migration-notes) section of this document.

-->
### ステップ 2 再コンパイルと API の重大な変更点の修正

アドインが変換されたら、2 番目の手順として、アドインをコンパイルし、.NET 6 への変換に起因するすべてのコンパイラ エラーを修正します。重大な変更は、通常、次の 4 つのカテゴリのいずれかに分類されます。

 1. .NET Framework 4.x から .NET 6 への切り替えに関連する変更 (マイナー)。[Microsoft Windows 互換機能パック](#Microsoft-Windows-互換機能パック) nuget をプロジェクトに追加する必要がある場合があります。
 1. 以前に 2.x リリースで非推奨となったクラス、メソッド、およびプロパティは、3.0 で **削除** されました。
 1. 3.0 の Pro API では、オブジェクト ID が 64 ビット (ロング) として定義されるようになりました。パブリック API のこの「extra width」は、ジオデータベースおよび基盤となるデータベースの 64 ビット oid に対する現在および将来の変更に対応するためのものです。
 1. 一貫性、品質を改善し、重複する機能を削除するための命名、パラメーターの順序などに関連する API の変更。これには、3.0 での CIM XML 永続性の削除に関連する重大な変更も含まれます。

コンパイラ エラーを修正するには、古い参照 (クラス、メソッド、プロパティ、列挙型など) を新しい参照に変更する必要があります。これらの各カテゴリの概要は次のとおりです。

注: Python ツールボックスやカスタム プロジェクト、および 3.x で使用するアプリケーション プロパティなどのカスタム アドイン コンテンツの移植に関連して、厳密には API (重大な) 変更ではなく、他の変更が必要になる場合があります。これらの考慮事項は、このドキュメントの [追加の移行に関する注意事項](#追加の移行に関する注意事項) セクションで説明されています。

<!-- 
### .NET 6

Breaking changes related to the switch to .NET 6 are relatively minor however there are still some breaking changes that may affect you. For example, 3rd party User Controls or 3rd party libraries that use an API or technology that isn't available in .NET will need to be switched to a .NET equivalent control or library. APIs that were not ported, by Microsoft, to .NET because they relied on Windows-specific technology include the Windows registry and GDI+ (eg `System.Drawing`). For a complete list, reference the [Microsoft Breaking changes in .NET 6](https://docs.microsoft.com/en-us/dotnet/core/compatibility/6.0). 

-->
### .NET 6

.NET 6 への切り替えに関連する重大な変更は比較的軽微ですが、影響を受ける可能性のある重大な変更がいくつか残っています。例えば、.NET で利用できない API またはテクノロジを使用するサード パーティのユーザー コントロールまたはサード パーティのライブラリは、.NET の同等のコントロールまたはライブラリに切り替える必要があります。Windows 固有のテクノロジに依存していたため、Microsoft によって .NET に移植されなかった API には、Windows レジストリと GDI+ (例えば、`System.Drawing`) が含まれます。完全なリストについては、[.NET 6 における Microsoft の破壊的変更](https://docs.microsoft.com/ja-jp/dotnet/core/compatibility/6.0) を参照してください。

<!-- 
#### Microsoft Windows Compatibility Pack

Microsoft provides the Windows Compatibility Pack [Nuget](https://www.nuget.org/packages/Microsoft.Windows.Compatibility) that can be added to your projects to automatically address many of the .NET Framework to .NET breaking change issues. You can read more about the Windows Compatibility Pack [here](https://docs.microsoft.com/en-us/dotnet/core/porting/windows-compat-pack) and Microsoft's own migration, or "porting" guide for .NET Framework to .NET [here](https://docs.microsoft.com/en-us/dotnet/core/porting/). The Pro SDK samples and snippets at 3.0 and 3.1 also make use of the Windows Compatibility Pack Nuget. Two of the more common Windows APIs that may be in use within your add-ins that will require the Compatibility Pack are `System.Drawing` and Registry access.
-->
#### Microsoft Windows 互換機能パック

Microsoft が提供する Windows 互換機能パック [Nuget](https://www.nuget.org/packages/Microsoft.Windows.Compatibility) をプロジェクトに追加すると、.NET Framework から .NET への重大な変更の問題の多くに自動的に対処できます。Windows 互換機能パックの詳細については、[こちら](https://docs.microsoft.com/ja-jp/dotnet/core/porting/windows-compat-pack) を、Microsoft の .NET Framework から .NET への移行、または「移植」ガイドをについては [こちら](https://docs.microsoft.com/en-us/dotnet/core/porting/) を参照してください。 Pro SDK 3.x のサンプルとスニペットも、Windows 互換機能パック Nuget を利用しています。アドイン内で使用される可能性のある、より一般的な Windows API のうち、Windows 互換機能パックを必要とするものは `System.Drawing` と Registry access の 2 つです。

<!--
### Deprecated Types and Members

Deprecated types and members were deleted at 3.0. Use of a deprecated type or member will have shown up as a compiler warning previously in Visual Studio. Code that referenced a deprecated type or member must be changed to use its replacement. All types and members previously marked as &#91;Obsolete&#93; have been deleted. Add-ins that were referencing deprecated content at 2.x usually get a [compiler warning](https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0612) if the classes, methods, or property were marked with the [Obsolete attribute](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/general#obsolete-attribute) in the code base.

Breaking changes in the public API are covered in much more detail in the [Breaking Changes By Assembly](#breaking-changes-by-assembly) section. 

-->
### 非推奨の型とメンバー

非推奨の型とメンバーは 3.0 で削除されました。非推奨の型またはメンバーを使用すると、以前は Visual Studio でコンパイラの警告として表示されていました。非推奨の型またはメンバーを参照するコードは、その代わりを使用するように変更する必要があります。以前に &#91;Obsolete&#93 とマークされたすべての型とメンバーは削除されました。クラス、メソッド、またはプロパティがマークされている場合、2.x で非推奨となったコンテンツを参照していたアドインは通常、[コンパイラの警告](https://docs.microsoft.com/ja-jp/dotnet/csharp/misc/cs0612) を受け取ります。コード ベースで [Obsolete 属性](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/attributes/general#obsolete-attribute) を使用します。

パブリック API の重大な変更については、[アセンブリの重大な変更点](#アセンブリの重大な変更点) セクションで詳しく説明しています。

<!--
### 64-bit Object IDs

To accommodate current and future expansion of the Geodatabase to consume 64-bit object ids, or "oids", the public API has switched "oid" parameter references and return values from Int32 to **long**. This also includes row and feature counts returned from methods like `Selection.GetCount()` [topic7637.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic7637.html). This should be a fairly mechanical change for add-in code impacted with this change. For add-ins that favor the use of `var` to [implicitly declare variable type](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/var) there should be no noticeable code change as the compiler will automatically change the implicit type of "var" from int to long. Otherwise, for cases where an oid or "count" variable is explicitly declared as `int`, add-ins should make the appropriate change to declare the relevant variables as `long`. Attempting to assign a long into an int value will result in a compiler error similar to `Cannot implicitly convert type 'long' to 'int'. An explicit conversion exists (are you missing a cast?)`. Add-ins storing oid values in proprietary and/or custom (non-esri) data stores may also need to change the relevant schemas to accommodate long, rather than int values.

-->
### 64 ビットのオブジェクト ID

ジオデータベースの現在および将来の拡張に対応して、64 ビットのオブジェクト ID (oids) を使用できるようにするために、パブリック API は「oid」パラメーターの参照と戻り値を Int32 から **long** に切り替えました。これには、`Selection.GetCount()` [topic7637.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic7637.html)。これは、この変更の影響を受けるアドインのコードでは、かなり機械的な変更になるはずです。[暗黙的に型指定された変数](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/keywords/var) を使用するために `var` を使用するアドインについては、コンパイラが自動的に "var" の暗黙の型を int から long に変更するため、目立ったコードの変化はありません。それ以外の場合、変数 oid や "count" が明示的に `int` として宣言されている場合、アドインは関連する変数を `long` として宣言するように適切な変更を行う必要があります。long を int 値に代入しようとすると、`Cannot implicitly convert type 'long' to 'int'. An explicit conversion exists (are you missing a cast?)` のようなコンパイラ エラーが発生します。独自のデータ ストアやカスタム (非 esri) データ ストアに oid 値を格納するアドインは、関連するスキーマを変更して、int 値ではなく long 値に対応する必要がある場合もあります。

<!--
**Plugin Datasources**  
Plugin datasource custom table template classes must derive from `ArcGIS.Core.Data.PluginDatastore.PluginTableTemplate`. At 3.0 and better, [PluginTableTemplate](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22018.html) also consumes 64-bit object ids. Changes should be made therefore, as needed, to plugin datasource custom code to accommodate 64 bit oids. Specifically, [PluginTableTemplate.GetNativeRowCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22025.html) will return long and the oid values returned in the PluginRow [Values](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22016.html) collection from a [Search](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22028.html) must also be 64 bit (i.e. long). Object ids passed in to the [Search](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22028.html) method, via the query filter [ObjectIDs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19967.html) property, will also be of type long.
-->
**プラグイン データソース**  

プラグイン データソースのカスタム テーブル テンプレート クラスは、`ArcGIS.Core.Data.PluginDatastore.PluginTableTemplate` から派生する必要があります。3.0 以降では、[PluginTableTemplate](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22018.html) も 64 ビット オブジェクト ID を使用します。したがって、必要に応じてプラグイン データソースのカスタム コードに変更を加えて、64 ビット OID に対応する必要があります。具体的には、[PluginTableTemplate.GetNativeRowCount](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22025.html) は long を返し、[Search](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22028.html) から PluginRow の [Values](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22016.html) コレクションに返される oid 値も 64 ビット (つまり long 型) である必要があります。QueryFilter の [ObjectIDs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19967.html) プロパティを介して [Search](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22028.html) メソッドに渡されるオブジェクト ID も long 型になります。

```cs
//At 2.x
 public override int GetNativeRowCount() {  
      //your implementation here...
      ...
 }

//3.x - note the return type
public override long GetNativeRowCount() {  
      //your implementation here...
      ...
 }
```

<!-- 
### Additional API Breaking Changes

Additional API breaking changes (i.e. breaking changes other than those related to .Net 6, deprecated content, and 64 bit oids) include:

 * Name changes or "upper-casing/lower-casing" changes to improve the consistency of the API.
 * Consolidation of many of the overloads and functions created over the course of 2.x releases. The same is also true for Events.
 * Changes to parameters and return values (e.g. from array to IEnumerable or list)
 * In some cases, classes, methods, properties, etc. have been replaced, rather than renamed, to accommodate additional or improved capabilities at 3.0.
 * In some cases, classes have changed namespaces to improve consistency.

The main breaking changes are covered in the following [Breaking Changes By Assembly](#breaking-changes-by-assembly) section. 

There are also changes related to the ArcGIS Pro CIM persistence model changing from xml at 2.x to json at 3.0 or better. Breaking changes related to CIM persistence usage are covered in the [CIM Persistence](#cim-persistence) section.

 -->
### 追加の API の重大な変更点

追加の API の重大な変更 (つまり、.Net 6 での非推奨のコンテンツ、および 64 ビット oid に関連するもの以外の重大な変更) には、次のものがあります。

 * API の一貫性を向上させるための名前の変更または「大文字/小文字」の変更。
 * 2.x リリースの過程で作成された多くのオーバーロードと関数の統合。イベントについても同様です。
 * パラメーターと戻り値の変更 (例: 配列から IEnumerable またはリストへ)
 * 場合によっては、3.0 での追加機能または改善された機能に対応するために、クラス、メソッド、プロパティなどが名前変更ではなく置き換えられています。
 * 場合によっては、一貫性を向上させるためにクラスの名前空間が変更されています。

主な重大な変更については、次の [アセンブリの重大な変更点](#アセンブリの重大な変更点) セクションで説明します。

また、ArcGIS Pro の CIM 永続性モデルが 2.x の xml から 3.0 以降 の json に変更されたことに関連する変更もあります。CIM 永続性の使用に関連する変更については、[CIM の永続性](#CIM-の永続性) セクションで説明します。

<!--
### Additional Resources

Beyond the information provided in this migration guide, add-in developers may find it useful to consult the [Pro SDK Community Samples](https://github.com/esri/arcgis-pro-sdk-community-samples) as well as the [Pro Snippets](https://github.com/Esri/arcgis-pro-sdk-snippets) all of which have been converted to 3.x. 

The [What's New for Developers at 3.0](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference contains the **complete** listing of all API changes that occurred at 3.0.

-->
### その他のリソース
 
この移行ガイドで提供される情報以外にも、アドイン開発者は [Pro SDK Community Samples](https://github.com/esri/arcgis-pro-sdk-community-samples) や [Pro Snippets](https://github.com/Esri/arcgis-pro-sdk-snippets) を参照すると便利です。これらはすべて 3.x に変換されています。

API リファレンスの [What's New for Developers at 3.0](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) には、3.0 で発生したすべての API の変更の **完全な** リストが含まれています。

<!--
## Breaking Changes By Assembly

This section provides an overview of the main breaking changes, per assembly, to assist you in 3.x add-in migration. Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
## アセンブリの重大な変更点

このセクションでは、3.x アドインの移行を支援するために、アセンブリごとに主要な重大な変更の概要を示します。3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Core.dll

**CIM**

<!--
At 3.0, add-ins should use json as the persistence format. To convert serialized CIM xml previously persisted at 2.x to a 3.x CIM object instance, add-ins should use `ArcGIS.Core.CIM.XmlUtils.UpgradeAndDeserializeCIMObject(xml)`, [topic 75062](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75062.html) which was added at 3.0. 

Breaking changes related to CIM persistence usage are covered in detail in the [CIM Persistence](#cim-persistence) section. However, a basic example follows:
-->
3.0 では、アドインは永続化形式として json を使用する必要があります。2.x で保存されていたシリアライズされた CIM xml を 3.x CIM オブジェクト インスタンスに変換するには、アドインは 3.0 で追加された `ArcGIS.Core.CIM.XmlUtils.UpgradeAndDeserializeCIMObject(xml)`, [topic 75062](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75062.html) を使用する必要があります。

CIM 永続性の使用に関する変更点は、[CIM 永続性](#CIM-永続性) のセクションで詳しく説明されています。しかし、基本的な例は次のとおりです。


```cs
 //At 2.x - persistence using xml - cimObject.ToXml()
 simpleRenderer.ToXml()
 //and the derived static CIMObject.FromXml() method
 //eg for CIMSimpleRenderer
 var simpleRenderer = CIMSimpleRenderer.FromXml(xml_string);

 //At 3.x
 //add-ins should use cimObject.ToJson()
 simpleRenderer.ToJson();
 //and the derived static CIMObject.FromJson() method
 //eg for CIMSimpleRenderer
 var simpleRenderer = CIMSimpleRenderer.FromJson(json_string);

//use to convert CIM xml previously persisted at 2.x -consult the 
//CIM Persistence section for more details
 var simpleRenderer = (CIMSimpleRenderer)ArcGIS.Core.CIM.XmlUtils.UpgradeAndDeserializeCIMObject(
                                                               simple_renderer_xml_from_2x);
```

<!--
At 3.0, there were changes to the XML persistence model in use with `CIMGenericView` and implementations of map pane impersonation using custom map pane view models that derive from `TOCMapPaneProviderPane`, [topic 16597](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16597.html). Custom map panes and impersonation map panes are peristed as `CIMGenericView`, [topic 1481](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1481.html), in the .aprx. Consult the [Custom CIMGenericView and ViewXML](#custom-cimgenericview-and-viewxml) section of this document for the relevant changes.
-->
3.0 では、`CIMGenericView` で使用される XML 永続性モデルに変更があり、`TOCMapPaneProviderPane` から派生したカスタム マップ ペイン ビュー モデルを使用したマップ ペイン偽装の実装がありました [トピック 16597](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16597.html)。カスタム マップ ペインと偽装マップ ペインは、[トピック 1481](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1481.html) の `CIMGenericView` として保持されます。.aprx 関連する変更については、このドキュメントの [カスタム CIMGenericView と ViewXML](#カスタム-CIMGenericView-と-ViewXML) セクションを参照してください。

<!--
At 3.0, `ArcGIS.Core.CIM.CIMObjectMarker3D` was removed. Add-ins should use `ArcGIS.Core.CIM.CIMMglTFMarker3D` instead. The GL Transmission Format (.glTF file) is an industry-standard interchange format for the transport of 3D models. You can find more information on .glTF [here](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/gltf-markers.html). Additionally, if you were using the `CIMObjectMarker3D.ExportWeb3DObjectResource()` method to export 3D symbols to json format for use with the 3D Esri Javascript format then you should switch to creating web styles (for those markers) instead. More information on publishing 3D symbols with web styles can be found in the online documentation: [Share a web style](https://doc.esri.com/en/arcgis-pro/latest/help/sharing/overview/share-a-web-style.html). This blog post may also be useful: [How To Publish Web Styles with 3D Symbols](https://www.esri.com/arcgis-blog/products/arcgis-online/3d-gis/how-to-publish-web-styles-with-3d-symbols/).
-->
3.0 では、`ArcGIS.Core.CIM.CIMObjectMarker3D` が削除されました。アドインは、代わりに `ArcGIS.Core.CIM.CIMMglTFMarker3D` を使用する必要があります。 GL Transmission Format (.glTF ファイル) は、3D モデルを転送するための業界標準の交換形式です。.glTF の詳細については、[こちら](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/gltf-markers.html) を参照してください。さらに、`CIMObjectMarker3D.ExportWeb3DObjectResource()` メソッドを使用して 3D Esri Javascript 形式で使用するために 3D シンボルを json 形式にエクスポートしていた場合は、代わりに Web スタイル (これらのマーカー用) の作成に切り替える必要があります。Web スタイルを使用した 3D シンボルの公開の詳細については、次のオンライン ドキュメントを参照してください: [Web スタイルの共有](https://doc.esri.com/en/arcgis-pro/latest/help/sharing/overview/share-a-web-style.html)。また、このブログ記事も参考になります: [3D シンボルを含む Web スタイルを公開する方法](https://www.esri.com/arcgis-blog/products/arcgis-online/3d-gis/how-to-publish-web-styles-with-3d-symbols/)。

**Data / Geodatabase**

<!--
To accommodate current and future expansion of the Geodatabase to consume 64-bit object ids, or "oids", the public API has switched "oid" parameter references and return values from Int32 to **long**. This also includes row and feature counts which are now returned as long also. This was covered in the [64-bit Object IDs](#64-bit-object-ids) section earlier within this document.
-->
ジオデータベースの現在および将来の拡張に対応して、64 ビットのオブジェクト ID (oids) を使用できるようにするために、パブリック API は「oid」パラメーターの参照と戻り値を Int32 から **long** に切り替えました。これには、レコード数とフィーチャ数も含まれ、long としても返されるようになりました。これについては、このドキュメントの前半の [64 ビットのオブジェクト ID](#64-ビットのオブジェクト-ID) セクションで説明しました。

<!--
At 3.0, the Reconcile and Post API was enhanced. A Post can now be performed as a separate action from Reconcile in the public API. This affects code that previously used the `ReconcileDescription` class and `version.Reconcile()` method. Consult [ProConcepts Geodatabase](ProConcepts-Geodatabase) for more information.
-->
3.0 では、Reconcile と Post に関する API が強化されました。Post は、パブリック API で Reconcile とは別のアクションとして実行できるようになりました。これは、以前に `ReconcileDescription` クラスと `version.Reconcile()` メソッドを使用していたコードに影響します。詳細については、[ProConcepts Geodatabase](ProConcepts-Geodatabase) を参照してください。

```cs
 //At 2.x - 
 ReconcileDescription reconcileDescription = new ReconcileDescription(parentVersion);
 reconcileDescription.ConflictResolutionMethod = ConflictResolutionMethod.Continue; //continue if 
 reconcileDescription.WithPost = true;                                              //conflicts are found

 // Reconcile and post
 ReconcileResult reconcileResult = currentVersion.Reconcile(reconcileDescription);
 ReconcileResult.HasConflicts can be checked as-needed


 //At 3.x use ReconcileOptions
 var reconcileOptions = new ReconcileOptions(parentVersion);
 reconcileOptions.ConflictResolutionMethod = ConflictResolutionMethod.Continue; //continue if 
                                                                                //conflicts are found
 reconcileOptions.ConflictDetectionType = ConflictDetectionType.ByRow; //Default
 reconcileOptions.ConflictResolutionType = ConflictResolutionType.FavorTargetVersion;//or FavorEditVersion

 // Reconcile and post as two separate actions
 ReconcileResult reconcileResult = currentVersion.Reconcile(reconcileOptions);
 if (!reconcileResult.HasConflicts) {
   //No conflicts, perform the post
   var postOptions = new PostOptions(parentVersion);
   //var postOptions = new PostOptions(); for default version
   postOptions.ServiceSynchronizationType = ServiceSynchronizationType.Synchronous;//Default
   currentVersion.Post(postOptions);
 }

 //Reconcile and post as a single action (similar to 2.x)
 ReconcileResult reconcileResult = currentVersion.Reconcile(reconcileOptions, postOptions);
 if (reconcileResult.HasConflicts) {
   //TODO resolve conflicts
 }

```

<!--
All geodatabase exception classes deriving from `ArcGIS.Core.Data.GeodatabaseException` and including `ArcGIS.Core.Data.GeodatabaseException` have been moved to a new namespace: [ArcGIS.Core.Data.Exceptions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75133.html) for consistency. 
-->
`ArcGIS.Core.Data.GeodatabaseException` から派生し、`ArcGIS.Core.Data.GeodatabaseException` を含むすべてのジオデータベース例外クラスは、一貫性を保つために新しい名前空間 [ArcGIS.Core.Data.Exceptions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75133.html) に移動されました。

```cs
 //At 2.x
 using ArcGIS.Core.Data;
 ...
 try {
   ...
 } catch(GeodatabaseException ge) {

 //At 3.x
 using ArcGIS.Core.Data;
 using ArcGIS.Core.Data.Exceptions

 try {
   ...
 } catch(GeodatabaseException ge) {//or use explicit reference 
                                   //ArcGIS.Core.Data.Exceptions.GeodatabaseException 
```

**Utility Network**

<!--
The namespace `ArcGIS.Core.Data.UtilityNetwork.NetworkDiagrams` has been replaced with [ArcGIS.Core.Data.NetworkDiagrams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75389.html).
-->
名前空間 `ArcGIS.Core.Data.UtilityNetwork.NetworkDiagrams` は [ArcGIS.Core.Data.NetworkDiagrams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75389.html) に置き換わりました。

**Geometry**

<!--
The geometry and derived geometry classes `ToXML()` method has been renamed to `ToXml()` (note the change in case). Add-ins referencing `ToXML()` will need to change their code to reference  `ToXml()` instead. Additionally, `SpatialReferenceBuilder.FromXML()` has been renamed to `SpatialReferenceBuilder.FromXml()`.
-->
ジオメトリーと派生ジオメトリー クラスの `ToXML()` メソッドは `ToXml()` に名前が変更されました (大文字と小文字の変更に注意してください)。`ToXML()` を参照しているアドインは、代わりに `ToXml()` を参照するようにコードを変更する必要があります。さらに、`SpatialReferenceBuilder.FromXML()` は `SpatialReferenceBuilder.FromXml()` に名前が変更されました。

```cs
 //At 2.x
 var xml = geometry.ToXML();
 var xml = envelope.ToXML();
 var xml = mapPoint.ToXML();
 var xml = polygon.ToXML();
 var xml = polyline.ToXML();

//At 3.x
 var xml = geometry.ToXml();
 var xml = envelope.ToXml();
 var xml = mapPoint.ToXml();
 var xml = polygon.ToXml();
 var xml = polyline.ToXml();
```

<!--
`ArcGIS.Core.Geometry.GeometryException` and derived geometry exceptions have been moved to a new namespace [ArcGIS.Core.Geometry.Exceptions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75914.html). Please change references to existing geometry exceptions accordingly.
-->
`ArcGIS.Core.Geometry.GeometryException` および派生するジオメトリー例外は、新しい名前空間 [ArcGIS.Core.Geometry.Exceptions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75914.html) に移動されました。既存のジオメトリー例外への参照は、それに合わせて変更してください。

```cs
 // At 2.x
 using ArcGIS.Core.Geometry;
 ...
 try {f
   ...
 } catch(GeometryException ge) {

 // At 3.x
 using ArcGIS.Core.Geometry;
 using ArcGIS.Core.Geometry.Exceptions

 try {
   ...
 } catch(GeometryException ge) {//or use explicit reference 
                                //ArcGIS.Core.Data.Exceptions.GeometryException 
```

<!--
At 3.x, geometry enums with the prefix `esri` have been changed to have the prefix `Esri` or have had the `esri` prefix eliminated. This also includes the enum values.
-->
3.x では、接頭辞 `esri` を持つジオメトリ列挙型は接頭辞 `Esri` を持つように変更されるか、接頭辞 `esri` が除去されました。これは、enum の値も含みます。

```cs
enum esriArcOrientation --> enum ArcOrientation  also, `esri` value prefix has been removed
enum esriClothoidCreateMethod -->enum ClothoidCreateMethod
enum esriCurveDensifyMethod -->enum CurveDensifyMethod
enum esriPatchType -->enum PatchType
enum esriTextureCompressionType -->enum TextureCompressionType

enum EsriShapeExportFlags --> all value prefixes changed from `esri` to `Esri`
enum EsriShapeImportFlags --> all value prefixes changed from `esri` to `Esri`

```

<!--
Other enum changes:
-->
その他、enum の変更:

```cs
enum GeometryDimension --> enum GeometryDimensionType
enum JSONExportFlags --> enum JsonExportFlags - all value prefixes changed from `json` to `Json`
enum JSONImportFlags --> enum JsonImportFlags - all value prefixes changed from `json` to `Json`
enum Monotonic --> enum MonotonicType
enum SegmentExtension --> enum SegmentExtensionType
enum WKBExportFlags --> enum WkbExportFlags  - all value prefixes changed from `WKB` to `Wkb`
```

<!--
At 3.0, the older generation of geometry and segment builders were removed. Add-ins constructing geometries and segments using the older builders will need to switch to using the newer "Ex" equivalents. Starting at **2.5+**, the new generation of builders [was introduced](ProConcepts-Geometry#builder-classes) into the public API. These "newer" builders have the suffix "Ex" added to their name, so [PolygonBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72905.html), [PolylineBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72942.html), [EnvelopeBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30173.html), and so on. 
-->
3.0 では、旧世代のジオメトリーおよびセグメント ビルダーは削除されました。旧世代のビルダーを使用してジオメトリーやセグメントを作成するアドインは、新しい「Ex」ビルダーを使用するように変更する必要があります。**2.5+** からは、新世代のビルダー (ProConcepts-Geometry#builder-classes) がパブリック API に導入されています。これらの「新しい」ビルダーは、名前に「Ex」が追加されており、[PolygonBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72905.html), [PolylineBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72942.html), [EnvelopeBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30173.html) といったように、「新しい」ビルダーが追加されています。

<!--
The newer geometry and segment builders remove the requirement for the builder to be created on the MCT*, meaning they can be run on _any thread_, not just the QueuedTask*. Builder "Ex"s are not **IDisposable** so 2.x code that scoped the lifetime of an older builder with a `using(....)` statement must remove the "using" when dealing with the newer builders. 2.x Add-ins already consuming the builder "Ex"s need make _no changes_.

-->
新しいジオメトリー ビルダーとセグメント ビルダーは、ビルダーが MCT* で作成される必要がなくなりました。つまり、QueuedTask* だけでなく、_任意のスレッド_で実行できます。ビルダーの「Ex」は **IDisposable** ではないため、古いビルダーの有効期間を `using(....)` ステートメントでスコープした 2.x コードは、新しいビルダーを扱うときに "using" を削除する必要があります。2.x アドインは既にビルダー「Ex」を使用しており、_変更はありません_。

```cs
//At        2.x          --->        3.0
class MapPointBuilder    --- > class MapPointBuilderEx
class MultipointBuilder  --- > class MultipointBuilderEx
 
class LineBuilder     --- > class LineBuilderEx
class EllipticArcBuilder    --- > class EllipticArcBuilderEx
class CubicBezierBuilder    --- > class CubicBezierBuilderEx
class PolylineBuilder    --- > class PolylineBuilderEx

class EnvelopeBuilder    --- > class EnvelopeBuilderEx
class PolygonBuilder    --- > class PolygonBuilderEx
class GeometryBagBuilder    --- > class GeometryBagBuilderEx

class MultipatchBuilder    --- > class MultipatchBuilderEx

//class SpatialReferenceBuilder is not replaced
```

<!--
Here is an example of 2.x add-in code using the older builders converted to 3.0 code using the builder "Ex" equivalent:
-->
これは、古いビルダーを使用する 2.x アドイン コードの例であり、ビルダーの「Ex」相当を使用して 3.0 コードに変換されます。

```cs
  //2.x
  QueuedTask.Run(() => {
     //Builders at 2.x are IDisposable - can scope lifetime with a "using" block
     using (PolylineBuilder polylineBuilder = new PolylineBuilder(polyline)) { 
       polylineBuilder.ReverseOrientation();
       var reversedPolyline = polylineBuilder.ToGeometry();
     }
  });

   QueuedTask.Run(() => {
     //Run on the MCT
     var circularArc = EllipticArcBuilderEx.CreateEllipticArcSegment(segment1, segment2, maxRadius, hintPoint);
     //etc
   });

 //At 3.x - no using(...) - Builder "Ex" are not IDisposable
 var polylineBuilder = new PolylineBuilderEx(polyline);
 polylineBuilder.ReverseOrientation();
 var reversedPolyline = polylineBuilder.ToGeometry();

  // Most of the BuilderEx convenience methods do not need the MCT.
  var circularArc = EllipticArcBuilderEx.CreateCircularArc(
                          segment1, segment2, maxRadius, hintPoint);

  //However, this particular EllipticArcBuilderEx constructor _does_ need the MCT. Please refer 
  //to the API reference as needed. There are only a handful of such cases
  QueuedTask.Run(() => {
    var cab = new EllipticArcBuilderEx(segment1, segment2, maxRadius, hintPoint);
    var otherCircularArc = cab.ToSegment();
    //etc
  });
```

<!--
Note: [SpatialReferenceBuilder](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8809.html) is not replaced with an "Ex" equivalent. Consult [ProConcepts: Geometry](ProConcepts-Geometry) for more details on the Geometry API.
-->
注: [SpatialReferenceBuilder](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8809.html) は、「Ex」に相当するものに置き換えられません。Geometry API の詳細については、[ProConcepts: Geometry](ProConcepts-Geometry) を参照してください。

<!--
&#42;There are still a handful of builder Ex methods and constructors that require the MCT. This is limited to the [EllipticArcBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74411.html), [PolylineBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72942.html) and [PolygonBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72905.html) classes. The remaining thread affinity will be removed over the coming 3.x releases.
-->
&#42;MCT を必要とするビルダー Ex メソッドとコンストラクターがまだいくつかあります。これは、[EllipticArcBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74411.html)、[PolylineBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72942.html) および [PolygonBuilderEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72905.html) クラスです。残りのスレッド アフィニティーは、今後の 3.x リリースで削除されます。

**Licensing**

<!--
At 3.0, the `LicensingInformation.IsAvailable(licenseCode)` method, deprecated at 2.8, was removed. Add-ins should use the `LicenseInformation.IsCheckedOut(licenseCode)` method,[topic 72618](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72618.html), instead.
-->
3.0 では、2.8 で非推奨となった `LicensingInformation.IsAvailable(licenseCode)` メソッドが削除されました。アドインは、代わりに `LicenseInformation.IsCheckedOut(licenseCode)` メソッド [トピック 72618](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72618.html) を使用する必要があります。

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.CoreHost.dll

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Catalog.dll

<!--
At 3.0, the return value from `ArcGIS.Desktop.Catalog.OpenItemDialog.Items` was changed from `IEnumerable<Item>` to `IList<Item>`.
-->
3.0 では、`ArcGIS.Desktop.Catalog.OpenItemDialog.Items` からの戻り値が `IEnumerable<Item>` から `IList<Item>` に変更されました。

<!--
`ArcGIS.Desktop.Catalog.ItemFilters` [properties](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8983.html) have been camel cased. So, for example:
-->
`ArcGIS.Desktop.Catalog.ItemFilters` [プロパティ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8983.html) はキャメル ケースに変更されています。例えば、次のようになります。

```cs
//      At 2.x                  At 3.x
ItemFilters.annotation => ItemFilters.Annotation
ItemFilters.cad=>         ItemFilters.Cad
ItemFilters.composite_addToMap => ItemFilters.Composite_AddToMap 
...
```

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Core.dll

<!--
Cef and use of Cef sharp was deprecated at 2.9. At 3.0, Cef was no longer supported. The method, `ProApp.InitializeCef()` was removed.
-->
Cef と Cef Sharp の使用は 2.9 で非推奨になりました。3.0 では、Cef はサポートされなくなりました。メソッド `ProApp.InitializeCef()` は削除されました。

<!--
The threading restrictions for`ArcGISPortal` methods have changed:
-->
`ArcGISPortal` メソッドのスレッド制限が変更されました。

<!--
`ArcGIS.Desktop.Core.ArcGISPortal.SignIn()`, [topic 14680](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14680.html), has changed. _Unless_ the caller is within the [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) callback of a Configuration, `SignIn()` must be invoked on the QueuedTask. This thread restriction was not enforced at 2.x.
-->
`ArcGIS.Desktop.Core.ArcGISPortal.SignIn()`, [topic 14680](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14680.html) が変更されました。呼び出し元が構成の [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) コールバック内にない限り、`SignIn()` は QueuedTask で呼び出されます。このスレッド制限は 2.x では適用されませんでした。

<!--
`ArcGIS.Desktop.Core.ArcGISPortal.SignOut()`, [topic 14682](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14682.html), has changed. _Unless_ the caller is within the [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14682.html) callback of a Configuration, `SignOut()` must be invoked on the QueuedTask. This thread restriction was not enforced at 2.x.
-->
`ArcGIS.Desktop.Core.ArcGISPortal.SignOut()`, [topic 14682](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14682.html) が変更されました。呼び出し元が構成の [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14682.html) コールバック内にない限り、`SignOut()` は QueuedTask で呼び出されます。このスレッド制限は 2.x では適用されませんでした。

<!--
`ArcGIS.Desktop.Core.ArcGISPortal.GetSignOnUsername()`, [topic 14676](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14676.html), has changed. _Unless_ the caller is within the [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) callback of a Configuration, `GetSignOnUsername()` must be invoked on the QueuedTask. This thread restriction was not enforced at 2.x.
-->
`ArcGIS.Desktop.Core.ArcGISPortal.GetSignOnUsername()`, [topic 14676](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14676.html) が変更されました。呼び出し元が構成の [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) コールバック内にない限り、`GetSignOnUsername()` は QueuedTask で呼び出されます。このスレッド制限は 2.x では適用されませんでした。

<!--
`ArcGIS.Desktop.Core.ArcGISPortal.GetToken()`, [topic 14677](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14677.html), has changed. _Unless_ the caller is within the [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) callback of a Configuration, `GetToken()` must be invoked on the QueuedTask. This thread restriction was not enforced at 2.x.
-->
`ArcGIS.Desktop.Core.ArcGISPortal.GetToken()`, [topic 14677](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14677.html) が変更されました。呼び出し元が構成の [OnApplicationInitializing](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15036.html) コールバック内にない限り、`GetToken()` は QueuedTask で呼び出されます。このスレッド制限は 2.x では適用されませんでした。

<!--
Refer to [ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll) for changes to `IMappableItem` and `IMappableItemEx` relevant for custom item implementations at 3.0.
-->
3.0 でのカスタム アイテムの実装に関連する `IMappableItem` および `IMappableItemEx` への変更については、[ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll) を参照してください。

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.DataReviewer.dll

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 での API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Editing.dll

<!--
At 3.0, the derived template class `ArcGIS.Desktop.Editing.Templates.EditingFeatureTemplate` &#40;deriving from `ArcGIS.Desktop.Editing.Templates.EditingTemplate`, [topic 9918](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9918.html)&#41; was changed to `ArcGIS.Desktop.Editing.Templates.EditingRowTemplate`, [topic 76314](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76314.html). This is to accommodate the support for templates on standalone tables introduced with 2.9. Edit operation overloads that consumed the underlying CIM definition, `CIMEditingTemplate`, [topic 1174](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1174.html) for the EditingFeatureTemplate class have also changed. The majority of changes are name, spelling, and case changes to improve consistency. This includes the editing template **extension** methods available on the [ArcGIS.Core.CIM.CIMExtensions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76045.html) class within the editing assembly. At 2.x, these methods were available via the `ArcGIS.Core.CIM.EditingTemplateCIMExtensions` class.
-->
3.0 では、&#40;`ArcGIS.Desktop.Editing.Templates.EditingTemplate`, [topic 9918](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9918.html)&#41; から派生した派生テンプレート クラス `ArcGIS.Desktop.Editing.Templates.EditingFeatureTemplate` が `ArcGIS.Desktop.Editing.Templates.EditingRowTemplate`, [topic 76314](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76314.html) に変更されました。これは、2.9 で導入されたスタンドアロン テーブルでのテンプレートのサポートに対応するためです。EditingFeatureTemplate の基になる CIM 定義、`CIMEditingTemplate`, [topic 1174](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1174.html) を使用した編集操作のオーバーロード クラスも変わりました。変更の大部分は、一貫性を向上させるための名前、スペル、および大文字と小文字の変更です。これには、[ArcGIS.Core.CIM.CIMExtensions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76045.html) editing アセンブリ内のクラスで利用可能な編集テンプレートの **extension** メソッドが含まれます。2.x では、これらのメソッドは `ArcGIS.Core.CIM.EditingTemplateCIMExtensions` クラスを介して利用可能でした。

<!--
Add-ins using `CIMFeatureTemplate`, derived from CIMEditingTemplate at 2.x should change their references to `CIMRowTemplate`, [topic 74946](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74946.html) at 3.x.
-->
2.x の CIMEditingTemplate から派生した `CIMFeatureTemplate` を使用しているアドインは、3.x の `CIMRowTemplate`, [topic 74946](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74946.html) に参照を変更する必要があります。

<!--
Examples follow:
-->
例は次のとおりです。

```cs
 using ArcGIS.Desktop.Editing.Templates;
 ...

 // retrieve the CIM edit template definition - CIMEditingTemplate
 var template = mapTool.CurrentTemplate;
 var templateDef = template.GetDefinition();

 //Property and extension method name changes
 //At 2.x 
 templateDef.ToolProgID = toolContentGUID;
 var toolIds = cimEditTemplate.GetExcludedToolDamlIds().ToList();
 cimEditTemplate.SetExcludedToolDamlIds(toolIds.ToArray());
 cimEditTemplate.AllowToolDamlID("esri_editing_SketchLineTool");

 //get a template definition the feature layer
 var resTemplate = featLayer.GetTemplate("Residential");
 var resTempDef = resTemplate.GetDefinition() as CIMFeatureTemplate;
 //use:    var newTemplate = new CIMFeatureTemplate(); to create a new one      

 //EditOperation.Merge(...)
 mergeFeatures.Merge(this.CurrentTemplate as EditingFeatureTemplate, featureLayer, 
                                                       new List<long>() { 10, 96, 12 });

 //At 3.x
 templateDef.DefaultToolGUID = toolContentGUID;
 var toolIds = cimEditTemplate.GetExcludedToolIDs().ToList();
 cimEditTemplate.SetExcludedToolIDs(toolIds.ToArray());
 cimEditTemplate.AllowToolID("esri_editing_SketchLineTool");

 //get a template definition the feature layer
 var resTemplate = featLayer.GetTemplate("Residential");
 var resTempDef = resTemplate.GetDefinition() as CIMRowTemplate;
 //use:    var newTemplate = new CIMRowTemplate(); to create a new one

 //EditOperation.Merge(...)
 mergeFeatures.Merge(this.CurrentTemplate as EditingRowTemplate, featureLayer, 
                                                       new List<long>() { 10, 96, 12 });
```

<!--
At 2.x, the `ArcGIS.Desktop.Editing.Attributes.Inspector` default constructor has removed the optional `bool isFeatureEditing = true` flag. At 3.x, the Inspector will always be instantiated allowing features or rows to be updated.
-->
2.x では、`ArcGIS.Desktop.Editing.Attributes.Inspector` デフォルト コンストラクターからオプションの `bool isFeatureEditing = true` フラグが削除されました。3.0 では、Inspector は常にインスタンス化され、フィーチャまたは行を更新できるようになります。

```cs
 //at 2.x
 var insp = new Inspector(true | false);
 //At 3.x
 var insp = new Inspector();//isFeatureEditing = true is just assumed.

```

<!--
At 3.0, the [EditOperation.Create](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9499.html) overloads were changed to return a `ArcGIS.Desktp.Editing.RowToken`,[topic 19317](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19317.html), instance that can be used to retrieve the ObjectID and GlobalID of the newly created feature (when the edit operation has executed successfully). At 2.x, to retrieve the object id required use of an `Action<long> result` parameter. The action parameter has now been removed at 3.x.
-->
3.0 では、[EditOperation.Create](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9499.html) オーバーロードが `ArcGIS.Desktp.Editing.RowToken` を返すようになり, [topic 19317](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic19317.html)、それを使って新しく作成したフィーチャの ObjectID と GlobalID (編集操作が成功したとき) を取得できるようになりました。2.x では、オブジェクト ID を取得するには、`Action<long> result` パラメータを使用する必要がありました。action パラメーターは 3.x で削除されました。

<!--
Note: retrieving the newly created feature/row object id is required when [chaining](ProConcepts-Editing#chaining-edit-operations) edit operations.
-->
注: [chaining](ProConcepts-Editing#chaining-edit-operations) 編集操作の際には、新しく作成されたフィーチャ/行のオブジェクト ID を取得する必要があります。

```cs
//At 2.x
long newFeatureID = -1;
editOp.Create(featLayer, poly, (oid) => newFeatureID = oid);
if (editOp.Execute()) {
   //operation executed successfully
   WriteToLog($"{featLayer.Name}: new feature: {newFeatureID}");

//At 3.x
long newFeatureID = -1;
var rowToken = editOp.Create(featLayer, poly);
if (editOp.Execute()) {
   //operation executed successfully
   long newFeatureID = (long)rowToken.ObjectID;
   WriteToLog($"{featLayer.Name}: new feature: {newFeatureID}");

```

<!--
At 2.x, multiple EditOperation class methods consumed, as a parameter, an IEnumerable of MapMembers along with a corresponding list of object ids of the form `IEnumerable<KeyValuePair<MapMember,List<long>>>`. For example: EditOperation.Split, EditOperation.Move, EditOperation.Rotate, EditOperation.Reshape, EditOperation.Scale, and EditOperation.Delete amongst others. This IEnumerable parameter matched the selection output from MapView selection methods such as [MapView.SelectFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11992.html), and [MapView.SelectFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22717.html). Starting at 3.0, MapView selections are supported by a [SelectionSet class](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html) rather than by a generic .NET collection. Edit operations that previously consumed the generic .NET collection/IEnumerable at 2.x  have been changed to consume the SelectionSet class at 3.0. `SelectionSet` related changes are also discussed in the [ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll) section.
-->
2.x では、複数の EditOperation クラスのメソッドが、MapMembers の IEnumerable と、対応するオブジェクト ID のリスト `IEnumerable<KeyValuePair<MapMember,List<long>>>` をパラメーターとして使用していました。例: EditOperation.Split、EditOperation.Move、EditOperation.Rotate、EditOperation.Reshape、EditOperation.Scale、EditOperation.Delete など。この IEnumerable パラメーターは、[MapView.SelectFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11992.html) などの MapView の 選択メソッドからの選択出力と一致しました。[MapView.SelectFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22717.html)。3.0 では、MapView の選択は、一般的な .NET コレクションではなく、[SelectionSet クラス](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html) によってサポートされます。2.x でジェネリック .NET コレクション/IEnumerable を使用していた編集操作は、3.0 で SelectionSet クラスを使用するように変更されました。`SelectionSet` 関連の変更については、[ArcGIS.Desktop.Mapping.dll](#arcgisdesktopmappingdll) セクションでも説明しています。

```cs
 //At 2.x - construct an enumerable of key value pairs from the mapview selection
 var selFeatures = MapView.Active.GetFeatures(intersectPolygon).Select(
      k => new KeyValuePair<MapMember, List<long>>(k.Key as MapMember, k.Value));

 //pass to edit operation
 editOp.Split(selFeatures, ...);
 editOp.Move(selFeatures, ...);
 editOp.Rotate(selFeatures, origin, ...);
 editOp.Reshape(selFeatures, ...);
 editOp.Scale(selFeatures, ...);

 //At 3.x, MapView will return SelectionSet
 var selSet = MapView.Active.GetFeatures(intersectPolygon);

 //pass to edit operation
 editOp.Split(selSet, ...);
 editOp.Move(selSet, ...);
 editOp.Rotate(selSet, origin, ...);
 editOp.Reshape(selSet, ...);
 editOp.Scale(selSet, ...);

```

<!--
At 3.0, the `editOperation.IsCancelled` flag was changed to `editOperation.IsCanceled `.
-->
3.0 では、`editOperation.IsCancelled` フラグが `editOperation.IsCanceled` に変更されました。

<!--
At 3.0, `editOperation.Duplicate(...)` was removed. Add-ins using editOperation.Duplicate at 2.x, should use either a copy + move or a create + move edit operation method combination at 3.x.
-->
3.0 では、`editOperation.Duplicate(...)` が削除されました。2.x で editOperation.Duplicate を使用するアドインは、3.x でコピー + 移動または作成 + 移動編集操作メソッドの組み合わせを使用する必要があります。

```cs
 var editOp = new EditOperation();
 editOp.Name = "Duplicate Features";

 //At 2.x
 editOp.Duplicate(featureLayer, oid, 500.0, 500.0, 0.0);

 //At 3.x, use either of a copy + move or a create + move
 //in this example, an inspector is being used to access the feature attributes
 //
 var insp = new Inspector();
 insp.Load(featureLayer, oid);
 
 //make a copy using create + attributes
 var rtoken = editOp.Create(featureLayer, insp.ToDictionary(a => a.FieldName, a => a.CurrentValue));
 if (editOp.Execute())  {
    //do a move - chain to keep the two operations as a single undo
    var modifyOp = editOp.CreateChainedOperation();
    modifyOp.Modify(featureLayer, (long)rtoken.ObjectID, GeometryEngine.Instance.Move(geom, 500.0, 500.0));
    modifyOp.Execute();
 }

```

<!--
At 3.0, `editOperation.Transform(...)` and `editOperation.TransformAffine(...)` was replaced with an overload of `editOperation.Transform(...)`, [topic 9562](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9562.html), that consumes a [TransformMethod](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76186.html). At 3.0 or better, use the derived type of TransformMethod - either [TransformByLinkLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76176.html) or [TransformByLinkLines](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76181.html) - to define the transform parameters. Use [transformMethod.TransformType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76188.html) to define the type of transformation to perform (`TransformMethodType.Affine` or `TransformMethodType.Similarity`).
-->
3.0 では、`editOperation.Transform(...)` と `editOperation.TransformAffine(...)` は、[TransformMethod] を使用する `editOperation.Transform(...)` のオーバーロード ([トピック 9562]) に置き換えられました。
3.0 以降では、TransformMethod の派生型 ([TransformByLinkLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76176.html) または [TransformByLinkLines])(https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76181.html) を使用して変換パラメータを定義します。[transformMethod.TransformType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76188.html) を使用して、実行する変換の種類 (`TransformMethodType.Affine` または `TransformMethodType.Similarity`) を定義します。

```cs
        
 var editOp = new EditOperation();
 editOp.Name = "Transform Features";

 //At 2.x 
 var transformSelection = MapView.Active.GetFeatures(polygon).Select(
                      k => new KeyValuePair<MapMember, List<long>>(k.Key as MapMember, k.Value));
 editOp.Transform(transformSelection, linkLayer);
 //Transform just a layer
 editOp.Transform(featureLayer, linkLayer);
 //Perform an affine transformation
 editOp.TransformAffine(featureLayer, linkLayer);

 //At 3.x
 //Define the transform method
 var affine_transform = new TransformByLinkLayer() {
    LinkLayer = linkLayer,
    TransformType = TransformMethodType.Affine //or TransformMethodType.Similarity
 };
 //Transform a selected set of features
 editOp.Transform(MapView.Active.GetFeatures(polygon), affine_transform);
 //Perform an affine transformation
 editOp.Transform(featureLayer, affine_transform);

 //Execute to execute the operation
 //Must be called within QueuedTask.Run
 editOp.Execute();
 
 //or use async flavor
 //await editOp.ExecuteAsync();

```

<!--
At 2.x, construction tools could use an [EmbeddableControl](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10714.html) to host a custom configurable UI within the create features pane and template UI. The Embeddable control would implement `IEditingCreateToolControl` and `IEditingCreateToolMultiple` to host the embeddable control UI on the create features pane and/or the template property dialog UI.
-->
2.x では、作図ツールは [EmbeddableControl](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10714.html) を使用して、構成可能なカスタム UI をフィーチャ作成ペインとテンプレート UI 内にホストできます。埋め込み可能なコントロールは、`IEditingCreateToolControl` および `IEditingCreateToolMultiple` を実装して、フィーチャ作成ペインおよび/またはテンプレートのプロパティ ダイアログ UI に埋め込み可能なコントロール UI をホストします。

<!--
At 3.0, the `IEditingCreateToolControl` and `IEditingCreateToolMultiple` was removed. Instead, construction tools that have configurable UIs (implemented within an Embeddable control) should derive from [ToolOptionsEmbeddableControl ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26161.html) for their embeddable controls and implement the relevant overrides.
-->
3.0 では、`IEditingCreateToolControl` と `IEditingCreateToolMultiple` が削除されました。その代わりに、 (埋め込み可能なコントロール内に実装されている) 設定可能な UI を持つ作図ツールは、埋め込み可能なコントロールに対して [ToolOptionsEmbeddableControl](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26161.html) から取得し、関連するオーバーライドを実装する必要があります。

```cs

\\At 2.x - embeddable controls associated with construction tools
\\implement IEditingCreateToolControl and IEditingCreateToolMultiple to
\\display configurable UIs
internal class CustomToolToolOptionsViewModel : EmbeddableControl, 
                IEditingCreateToolControl {//most common
   ...

internal class CustomToolToolOptionsViewModel : EmbeddableControl, 
      IEditingCreateToolControl, IEditingCreateToolMultiple {//less common - tool supports multiple templates
  ...


\\At 3.x, derive from ToolOptionsEmbeddableControl, no interfaces needed
internal class CustomToolToolOptionsViewModel : ToolOptionsEmbeddableControl {

 //Occurs when a tool options control is initialized
 public override void OnInitialize(ToolOptions options, bool hostIsActiveTemplatePane) {
    //TODO
    base.OnInitialize(options, hostIsActiveTemplatePane);
  }
  //Occurs when a tool options control is initialized
  public override void OnInitialize(IEnumerable<ToolOptions> optionsCollection, 
                                    bool hostIsActiveTemplatePane) {
    //TODO - handle when the tool options control is initialized
  }

  //Gets and sets the valid state of the tool options - default is true
  public virtual bool IsValid { get; set; } = true;

  //Gets and sets the dirty state of the tool options - default is false
  public virtual bool IsDirty { get; set; }

  //Gets and sets whether the tool options should auto open in the Active Template 
  //pane when the associated tool is activated - default is false
  public virtual bool IsAutoOpen(string toolID) => false;

  //Gets the icon to display when the tool options are displayed in the Active Template pane.
  public override ImageSource SelectorIcon => ... ;

  //Gets a working copy of the ToolOptions
  protected internal ToolOptions ToolOptions { get; }

  // Called at the end of <see cref="OpenAsync"/>, implementations should obtain and interpret the 
  //options stored in the current <see cref="ToolOptions"/> using
  //protected T GetToolOption<T>(string key, T defaultValue, T differentValue = default(T))
  protected override Task LoadFromToolOptions() {
      //eg, this tool checks if it has a stored default value for a "Buffer" option
      double? buffer = GetToolOption<double?>("Buffer", 25.0, null);
      if (buffer.HasValue) {//there is a default
         ...
      }
      return Task.CompletedTask;
    }
```

<!--
For `IEditingCreateToolControl` method implementations at 2.x of:
-->
2.x での `IEditingCreateToolControl` メソッドの実装:
 * `public virtual bool InitializeForActiveTemplate(ToolOptions options)`
 * `public virtual bool AutoOpenActiveTemplatePane(string toolID)`

<!--
use these `ToolOptionsEmbeddableControl` overrides on your Embeddable control:
-->
埋め込み可能なコントロールでこれらの `ToolOptionsEmbeddableControl` オーバーライドを使用します。
 * `public override void OnInitialize(IEnumerable<ToolOptions> optionsCollection, bool hostIsActiveTemplatePane)`
 * `public override bool IsAutoOpen(string toolID)`

<!--
In the Config.daml, the embeddable control is registered in the `esri_editing_tool_options` category and the daml-id is assigned to the `toolOptionsID` attribute in the content tag of the construction tool same as was done at 2.x.
-->
Config.daml では、埋め込み可能なコントロールは `esri_editing_tool_options` カテゴリに登録され、daml-id は 2.x で行われたのと同じ作図ツールの content タグの `toolOptionsID` 属性に割り当てられます。

### ArcGIS.Desktop.Extensions.dll

<!--
At 3.0, the `ArcGIS.Desktop.Extensions.Controls.BurgerButton` control was removed. 2.x add-ins still referencing the BurgerButton control will need to switch over to `ArcGIS.Desktop.Framework.Controls.BurgerButton`. The "Framework" BurgerButton control replaced the original "Extensions" control in the 2.2, 2.3 timeframe. 
-->
3.0 では、`ArcGIS.Desktop.Extensions.Controls.BurgerButton` コントロールが削除されました。 ドッキング ウィンドウ (ハンバーガー ボタン付き) コントロールをまだ参照している 2.x アドインは、`ArcGIS.Desktop.Framework.Controls.BurgerButton` に切り替える必要があります。「Framework」のドッキング ウィンドウ (ハンバーガー ボタン付き) コントロールは、2.2、2.3 タイムフレームで元の「Extensions」コントロールを置き換えました。

<!--
The BurgerButton control is used within dockpanes for a popup menu. It will be referenced in the dockpane UserControl xaml most likely. Here is an example:
-->
ドッキング ウィンドウ (ハンバーガー ボタン付き) コントロールは、ポップアップ メニューのドッキング ウィンドウ内で使用されます。ほとんどの場合、ドッキング ウィンドウ ユーザー コントロール xaml で参照されます。次に例を示します。

```xml
<!-- change this at 2.x -->
<UserControl x:Class="DockPaneBookmarkAdvanced.BookmarkView"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  ...                          
  xmlns:extensionsControls="clr-namespace:ArcGIS.Desktop.Extensions.Controls;assembly=ArcGIS.Desktop.Extensions"
  ... >

<!-- to this at 3.x -->
<UserControl x:Class="DockPaneBookmarkAdvanced.BookmarkView"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  ...                          
  xmlns:extensionsControls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
  ... >
```

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Framework.dll

<!--
At 3.0, the `ArcGIS.Desktop.Framework.Controls.ChromiumWebBrowser` control, which was deprecated at 2.9, was removed. Add-ins should use the `ArcGIS.Desktop.Framework.Controls.WebViewBrowser` [control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74183.html) instead.
-->
3.0 では、2.9 で非推奨となった `ArcGIS.Desktop.Framework.Controls.ChromiumWebBrowser` コントロールが削除されました。アドインは代わりに `ArcGIS.Desktop.Framework.Controls.WebViewBrowser` [コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74183.html) を使用する必要があります。

<!--
At 3.x, the behavior of the application title and name has changed. At 3.x, if a `FrameworkApplication.Title` is specified then the application title bar defaults to just showing the title and the name and sub-title are not shown:

-->
3.x では、アプリケーションのタイトルと名前の動作が変更されました。3.x では、`FrameworkApplication.Title` が指定されている場合、アプリケーションのタイトル バーはデフォルトでタイトルのみを表示し、名前とサブタイトルは表示されません。

```cs
//At 2.x, this code would show Name-Title-Subtitle
//At 3.x, only title will show.
 var date_time = System.DateTime.Now.ToString("g");
 FrameworkApplication.Name = date_time;
 FrameworkApplication.SubTitle = "MyMap";
 FrameworkApplication.Title = Project.Current.Name;

```

<!--
![app-title1.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title1.png "Application Title")
-->
![app-title1.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title1.png "アプリケーション タイトル")

```cs
//At 3.x, title is set to "", title defaults to FrameworkApplication.Name
 var date_time = System.DateTime.Now.ToString("g");
 FrameworkApplication.Name = date_time;
 FrameworkApplication.SubTitle = "MyMap";
 FrameworkApplication.Title = "";//no title

```

<!--
![app-title2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title2.png "Application Name")
-->
![app-title2.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title2.png "アプリケーション名")

```cs
//At 3.x Subtitle is ignored in the bar
 var date_time = System.DateTime.Now.ToString("g");
 FrameworkApplication.Name = "";//no name
 FrameworkApplication.SubTitle = "MyMap";
 FrameworkApplication.Title = "";//no title

```

<!--
![app-title3.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title3.png "Application Subtitle")
-->
![app-title3.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/app-title3.png "アプリケーション サブタイトル")

<!--
At 3.x, for **Configurations** and `ConfigurationManager` the new title behavior has ramifications for how the [ConfigurationManager.ApplicationName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14873.html) is shown in the title bar. At 2.x, the `ConfigurationManager.ApplicationName` could be used to override the title bar text. However, at 3.x, because the title bar only shows the application _title_ (if a title is defined), the configuration ApplicationName is **_ignored_**. To show the ApplicationName at 3.x, configurations should implement the new [TitleBarText](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77926.html) override.
-->
3.x では、**Configurations** と `ConfigurationManager` の新しいタイトルの動作により、[ConfigurationManager.ApplicationName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14873.html) がタイトル バーに表示されます。2.x では、`ConfigurationManager.ApplicationName` を使用してタイトル バーのテキストをオーバーライドできました。ただし、3.x では、タイトル バーにはアプリケーション _title_ (タイトルが定義されている場合) しか表示されないため、構成管理の ApplicationName は **_ignored_** になります。3.x で ApplicationName を表示するには、構成管理で新しい [TitleBarText](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77926.html) のオーバーライドを実装する必要があります。

<!--
Include the `configManager.ApplicationName` as part of the `configManager.TitleBarText` property. This is explained in detail in the [ProConcepts Configurations, TitleBarText](ProConcepts-Configurations#titlebartext) section.
-->
`configManager.TitleBarText` プロパティの一部として `configManager.ApplicationName` を含めます。これについては、[ProConcepts Configurations、TitleBarText](ProConcepts-Configurations#titlebartext) セクションで詳しく説明しています。

<!--
At 3.x, the `ArcGIS.Desktop.Framework.Dialogs.BrowseForFolder` for browsing for folders (as opposed to browsing for _files_) has been removed. Add-ins should use the windows API and the `System.Windows.Forms.FolderBrowserDialog` instead. An example follows:
-->
3.0 では、(_files_ を参照するのではなく) フォルダーを参照するための `ArcGIS.Desktop.Framework.Dialogs.BrowseForFolder` が削除されました。アドインは、代わりに Windows API と `System.Windows.Forms.FolderBrowserDialog` を使用する必要があります。以下に例を示します。

```cs
using System.Windows.Interop;// for WindowInteropHelper


//Get a handle to the Pro app window
var parentWindow = new WindowInteropHelper(
    FrameworkApplication.Current.MainWindow).Handle;

//At 2.x
//using ArcGIS.Desktop.Framework.Dialogs;
//
//var browseDialog = new BrowseForFolder();
//var selectedFolder = browseDialog.SelectFolder(
//      "Please select an output folder", @"C:\\The\\Initial\\Path", IntPtr.Zero);
//....or, use the Pro application window handle
//var selectedFolder = browseDialog.SelectFolder(
//     "Please select an output folder", @"C:\\The\\Initial\\Path", parentWindow);

//At 3.x
using System.Windows.Forms;
...

var parentWindow = new WindowInteropHelper(
    FrameworkApplication.Current.MainWindow).Handle;

var browseDialog = new FolderBrowserDialog() {
  InitialDirectory = @"C:\\The\\Initial\\Path",
  Description = "Please select an output folder",
  UseDescriptionForTitle = true
};
var selectedFolder = "";
if (folderBrowserDialog1.ShowDialog(
      new WindowWrapper(parentWindow)) == DialogResult.OK) {
   selectedFolder = folderBrowserDialog1.SelectedPath;
}
//TODO - use selected folder path
...

// http://stackoverflow.com/questions/315164/how-to-use-a-folderbrowserdialog-from-a-wpf-application
public class WindowWrapper : System.Windows.Forms.IWin32Window {
  IntPtr _handle = IntPtr.Zero;

  public WindowWrapper(IntPtr handle) {
    _handle = handle;
  }
 IntPtr System.Windows.Forms.IWin32Window.Handle => _handle;
}

```


<!-- 
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Geoprocessing.dll

<!--
At 3.0, `ArcGIS.Desktop.Geoprocessing.HistoryProjectItem`, deprecated at 2.1, was removed.
-->
3.0 では、2.1 で非推奨となった `ArcGIS.Desktop.Geoprocessing.HistoryProjectItem` が削除されました。

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### Esri.ArcGIS.ItemIndex.dll

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Layout.dll

<!--
At 3.0, `LayoutElementFactory` was renamed to `ElementFactory`, [topic 76396](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76396.html). 
-->
3.0 では、`LayoutElementFactory` の名前が `ElementFactory` に変更されました, [topic 76396](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76396.html)。

<!--
Also, at 2.x, LayoutElementFactory provided a large number of very coarse-grained macros for `GraphicElement` creation (i.e. point, line, polygon, and text graphic elements). These were consolidated into two, generic, macros: [CreateGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76400.html) for points, lines, and polygons and [CreateTextGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76411.html) for creation of text. `CreateGraphicElement` and `CreateTextGraphicElement` also take a new parameter class at 3.x, [ElementInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76415.html), allowing some initial properties of elements to be specified up-front, at the time of element creation.
-->
また、2.x では、LayoutElementFactory は、`GraphicElement` 作成 (つまり、ポイント、ライン、ポリゴン、およびテキスト グラフィック エレメント) 用の非常に粗い粒度のマクロを多数提供していました。これらのマクロは、2つの汎用マクロに統合されました。ポイント、ライン、ポリゴンは [CreateGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76400.html) 、テキストは [CreateTextGraphicElement](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76411.html) で作成されます。`CreateGraphicElement` と `CreateTextGraphicElement` は、3.x で新しいパラメーター クラスである [ElementInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76415.html) を受け取り、エレメントの作成時に、いくつかの初期プロパティを前もって指定することができるようになりました。

<!--
At 2.x, separate LayoutElementFactory macro overloads were required for use with Layouts, GroupElements, and GraphicsLayer as the different containers. Layout and GroupElement macros had a first argument of type `ILayoutElementContainer` and GraphicsLayer had a first argument of type `GraphicElementContainer`. At 3.x, `ILayoutElementContainer` and `GraphicElementContainer` have been replaced by a single container of type `IElementContainer`, [topic 76912](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76912.html) so there is no need to differentiate between the different containers at 3.x, when using `ElementFactory`.
-->
2.x では、Layouts、GroupElements、GraphicsLayer を異なるコンテナーとして使用するには、個別の LayoutElementFactory マクロのオーバーロードが必要でした。Layout および GroupElement マクロには、`ILayoutElementContainer` 型の第一引数を持ち、GraphicsLayer には、`GraphicElementContainer` 型の第一引数を持っていました。3.0 では、`ILayoutElementContainer` と `GraphicElementContainer` は `IElementContainer` 型の単一のコンテナに置き換えられました, [topic 76912](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76912.html) したがって、`ElementFactory` を使うときに 3.0 で異なるコンテナを区別する必要がなくなりました。

Examples follow:

```cs
//At 2.x
QueuedTask.Run(()=> {
   //Create point, line, polygon graphic elements - we typically match specific geometries 
   //with specific macros. Overloads for layout, group element, graphics layer as the container
   LayoutElementFactory.Instance.CreateGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateGraphicElement(layout, graphic);
   LayoutElementFactory.Instance.CreatePointGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateLineGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreatePolygonGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateBezierCurveGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateCircleGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateEllipseGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateFreehandGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateLassoGraphicElement(layout, ...);
   LayoutElementFactory.Instance.CreateRectangleGraphicElement(layout, ...);

   //At 3.x use CreateGraphicElement with (optional) ElementInfo. No need for separate
   //overloads for layout, group element, graphics layer as the container at 3.x
   var container = ....;//Layout, GroupElement, or GraphicsLayer
   
   ElementFactory.Instance.CreateGraphicElement(container, bezPl, lineSym, "New Bezier Curve");
   ElementFactory.Instance.CreateGraphicElement(container, linePl, lineSym, "New Freehand");
   ElementFactory.Instance.CreateGraphicElement(container, env, polySym, "New Polygon");
   
   //and with ElemInfo...
   var elemInfo = new ElementInfo() {
     Anchor = Anchor.CenterPoint,
     Rotation = 45
   };
   ElementFactory.Instance.CreateGraphicElement(container, env, polySym, "New Polygon", true, elemInfo);

   //Or, instead of a geometry + symbol, use a CIMGraphic
   var graphic = new CIMPointGraphic() { ..... };
   ElementFactory.Instance.CreateGraphicElement(container, graphic);

   //At 2.x - create text graphic elements
   LayoutElementFactory.Instance.CreateCurvedTextGraphicElement(container, ...);
   LayoutElementFactory.Instance.CreatePointTextGraphicElement(container, ...);
   LayoutElementFactory.Instance.CreateCircleParagraphGraphicElement(container, ...);
   LayoutElementFactory.Instance.CreatePolygonParagraphGraphicElement(container, ...);
   LayoutElementFactory.Instance.CreateEllipseParagraphGraphicElement(container, ...);
   LayoutElementFactory.Instance.CreateRectangleParagraphGraphicElement(container, ...);

   //At 3.x - use CreateTextGraphicElement and TextType enum to specify the type of
   //text to create
   ElementFactory.Instance.CreateTextGraphicElement(
      container, TextType.SplinedText, bezPl, sym, "Curved Text", "New Splined Text");
   ElementFactory.Instance.CreateTextGraphicElement(
      container, TextType.RectangleParagraph, poly, sym, text, "New Polygon Text");
   ElementFactory.Instance.CreateTextGraphicElement(
      container, TextType.CircleParagraph, polyCir, sym, text, "New Circle Text");

   //and with ElementInfo
   var elemInfo = new ElementInfo() {
      Anchor = Anchor.CenterPoint,
      Rotation = 45
   };
   ElementFactory.Instance.CreateTextGraphicElement(
          container, TextType.PointText, coord2D.ToMapPoint(), sym, textString, "New Point Text", true, elemInfo);

   //At 2.x - create map frame and associated surrounds
   LayoutElementFactory.Instance.CreateMapFrame(layout, env, mfMap);

   LayoutElementFactory.Instance.CreateLegend(layout, env, mapFrame);
   LayoutElementFactory.Instance.CreateScaleBar(layout, center, mapFrame, sbStyleItm);
   LayoutElementFactory.Instance.CreateNorthArrow(layout, center, mapFrame, naStyleItm);
   LayoutElementFactory.Instance.CreateTableFrame(layout, env, mapFrame, featLayer, layerFields);
   LayoutElementFactory.Instance.CreateChartFrame(layout, ...);

   //At 3.x, use CreateMapFrameElement and CreateMapSurroundElement along with the
   //relevant ArcGIS.Desktop.Layouts.MapSurroundInfo
   var mfElm = ElementFactory.Instance.CreateMapFrameElement(layout, env, map, "New Map Frame");
   
   var legInfo = new LegendInfo() { MapFrameName = mfElm.Name};
   var sbInfo = new ScaleBarInfo() { MapFrameName = mfElm.Name, ScaleBarStyleItem = sbStyleItm};
   var naInfo = new NorthArrowInfo() { MapFrameName = mfElm.Name, NorthArrowStyleItem = naStyleItm};
   var tfInfo = new TableFrameInfo() { MapFrameName = mfElm.Name, 
                                          MapMemberUri = featLayer.URI, FieldNames = layerFields};
   var cfInfo = new ChartFrameInfo() { MapFrameName = mfElm.Name, MapMemberUri = featLayer.URI};

   var legendElm = ElementFactory.Instance.CreateMapSurroundElement(
                         layout, env, legInfo, "New Legend") as Legend;
   var sbElm = ElementFactory.Instance.CreateMapSurroundElement(
                      layout, center.ToMapPoint(), sbInfo, "New Scale Bar") as ScaleBar;
   var arrowElm = ElementFactory.Instance.CreateMapSurroundElement(
                         layout, center.ToMapPoint(), naInfo, "New North Arrow") as NorthArrow;
   var tabFrame = ElementFactory.Instance.CreateMapSurroundElement(
                         layout, env, tfInfo) as TableFrame;
   var chartFrame = ElementFactory.Instance.CreateMapSurroundElement(
                         layout, env, cfInfo) as ChartFrame;

   //At 2.x - CreateGroupElement has an overload that takes a single element (to be "grouped)
   LayoutElementFactory.Instance.CreateGroupElement(container, titleElm);

   //At 3.x, a list of elements to be grouped must be provided
   ElementFactory.Instance.CreateGroupElement(container, new List<Element>() { titleElm });
```

<!--
At 3.x, Layout and element events have been consolidated to reduce the different number of events an add-in developer has to consume (to listen for layout and element state and context changes). At 3.x, add-in developers need only subscribe to three events: `LayoutEvent` [topic76584.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76584.html), `LayoutViewEvent` [topic18642.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18642.html) and `ElementEvent` [topic76570.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76570.html).
-->
3.x では、レイアウトとエレメントのイベントが統合され、アドイン開発者が (レイアウトとエレメントの状態およびコンテキストの変更をリッスンするために) 消費しなければならないイベントの数が減りました。3.x では、アドイン開発者は次の 3 つのイベントにサブスクライブするだけで済みます。`LayoutEvent` [topic76584.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76584.html), `LayoutViewEvent` [topic18642.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18642.html) および `ElementEvent` [topic76570.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76570.html).

<!--
For LayoutAdded and LayoutRemoved equivalency, add-ins should use [ArcGIS.Desktop.Core.Events.ProjectItemsChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9303.html) at 3.x.
-->
LayoutAdded と LayoutRemoved の同等性については、アドインは 3.0 で [ArcGIS.Desktop.Core.Events.ProjectItemsChangedEvent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9303.html) を使用する必要があります。

```cs
 //Layout events
 //   At 2.x         --        At 3.x
 LayoutAddedEvent       ProjectItemsChangedEvent, hint: NotifyCollectionChangedAction.Add
 LayoutRemovedEvent     ProjectItemsChangedEvent, hint: NotifyCollectionChangedAction.Remove
 LayoutChangedEvent     LayoutEvent, hint: LayoutEventArgs.LayoutEventHint
 LayoutClosing          LayoutViewEvent, hint: LayoutViewEventArgs.LayoutViewEventHint.Closing
 LayoutClosed           LayoutViewEvent, hint: LayoutViewEventArgs.LayoutViewEventHint.Closed

 LayoutPauseDrawingChangedEvent       LayoutViewEvent, 
                            hint: LayoutViewEventArgs.LayoutViewEventHint.PauseDrawingChanged

 LayoutViewEvent        LayoutViewEvent, hint: LayoutViewEventArgs.LayoutViewEventHint
 MapSeriesEvent         LayoutEvent, hint: LayoutEventArgs.LayoutEventHint
 PageChangedEvent       LayoutEvent, hint: LayoutEventArgs.LayoutEventHint

 ActiveLayoutViewChangedEvent  LayoutViewEvent, 
                        hint: LayoutViewEventArgs.LayoutViewEventHint.Activated, Deactivated

 ActiveMapFrameEvent    **ElementEvent** (not LayoutViewEvent)
                     hint: ElementEventArgs.ElementEventHint.MapFrameActivated, MapFrameDeactivated

 //Element events
 //   At 2.x         --        At 3.x
 ElementAddedEvent      ElementEvent, hint: ElementEventArgs.ElementEventHint.ElementAdded
 ElementRemovedEvent    ElementEvent, hint: ElementEventArgs.ElementEventHint.ElementRemoved
 ElementsUpdatedEvent   ElementEvent, hint: ElementEventArgs.ElementEventHint

 ElementStyleChangedEvent  ElementEvent, hint: ElementEventArgs.ElementEventHint.StyleChanged
 ElementsPlacementChangedEvent  ElementEvent, hint: ElementEventArgs.ElementEventHint.PlacementChanged

 //At 2.x
 LayoutSelectionChangedEvent    (deprecated at 2.6)
 ArcGIS.Desktop.Mapping.Events.ElementSelectionChangedEvent

 // At 3.x use:
 ElementEvent, hint: ElementEventArgs.ElementEventHint.SelectionChanged

```

<!--
At 3.x, `ReportElementFactory` [macros](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30828.html) has been changed to consume a container of type `IElementContainer`.
-->
3.x では、`ReportElementFactory` [マクロ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic30828.html) が変更され、`IElementContainer` 型のコンテナーを使用するようになりました。

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.

-->
3.0 の API の変更点の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。
### ArcGIS.Desktop.Mapping.dll

<!--
At 3.0, `LayerFactory` create layer macros were consolidated around the use of the [LayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26486.html) class and associated derived creation "param" classes. The "param" classes offer a greater range of creation properties than the original individual create layer macros (that they replace). The populated "param" classes are passed to the CreateLayer&lt;t&gt; [overload](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76685.html) to create the layer. The "T", or templated type, should be replaced with whatever is the layer type to be created (and should match the appropriate layer creation "param" class). Add-ins calling any of the 2.x create "XXX" layer macros will need to switch to using the LayerCreationParam pattern at 3.x.
-->
3.0 では、`LayerFactory` のレイヤー作成マクロが [LayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26486.html) クラスと関連し派生した creation の "param" クラスに統合されました。「param」クラスは、(今回置き換えられた) 初期の個々のレイヤー作成マクロよりも、幅広いcreation プロパティを提供します。設定された「param」クラスは、CreateLayer&lt;t&gt; に渡されます。[オーバーロード](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76685.html) を使用してレイヤーを作成します。「T」またはテンプレート化されたタイプは、作成するレイヤー タイプに置き換える必要があります (適切なレイヤー作成「param」クラスと一致する必要があります)。 2.x の create "XXX" レイヤー マクロのいずれかを呼び出すアドインは、3.0 で LayerCreationParam パターンを使用するように切り替える必要があります。

<!--
At 3.x, [LayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26486.html) now includes [MapMemberIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26101.html) and [MapMemberPosition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26102.html) properties. Previously, at 2.x, these would have been set as individual parameters on the various `LayerFactory` create layer macro overloads.
-->
3.xでは、[LayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26486.html)に[MapMemberIndex](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26101.html)と[MapMemberPosition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26102.html)プロパティが含まれるようになりました。以前、2.x では、これらは様々な `LayerFactory` のレイヤー作成マクロのオーバーロードで個別のパラメータとして設定されていました。

<!--
Examples follow:
-->
例は次のとおりです。

```cs
 //At 2.x CreateLayer<T>(...) does not include a LayerPosition position default parameter
 //At 3.0, add-ins should use the LayerCreationParams MapMemberPosition instead.

 //At 2.x - Add-ins using
 LayerFactory.Instance.CreateLayer(item, ....);
 LayerFactory.Instance.CreateLayer(cimDataConnection, ....);

 //should use layer creation params.
 //Note: set MapMemberIndex or MapMemberPosition on the LayerCreationParams
 //if the add-in was using the relevant parameter at 2.x
 var layerParams = new LayerCreationParams(item | cimDataConnection) { 
                         MapMemberIndex = -1 
                       };
 var layer = LayerFactory.Instance.CreateLayer<Layer>(layerParams, ...);
 
 //Note, 3.x provides the following overload of CreateLayer for scenarios where
 //add-ins want to create a layer via a path or Uri to the underlying data source
 Layer CreateLayer(Uri dataUri, ILayerContainerEdit container, int index = 0, string layerName = "");

 //At 2.x - Add-ins using
 LayerFactory.Instance.CreateFeatureLayer(featClass, ....);
 LayerFactory.Instance.CreateFeatureLayer(item, ....);
 LayerFactory.Instance.CreateFeatureLayer(uri, ....);
 LayerFactory.Instance.CreateFeatureLayer(cimDataConnection, ....);

 //At 3.x
 //use feature layer creation params
 //Note: set MapMemberIndex, MapMemberPosition, and RendererDefinition on the 
 //FeatureLayerCreationParams if the add-in was using the relevant Create method parameter at 2.x
 var layerParams = new FeatureLayerCreationParams(featClass |item | uri | cimDataConnection) { 
                           MapMemberPosition = MapMemberPosition.AddToBottom 
                       };
 var layer = LayerFactory.Instance.CreateLayer<FeatureLayer>(layerParams, ...);

 //At 2.x - Add-ins using
 LayerFactory.Instance.CreateRasterLayer(item, ....);
 LayerFactory.Instance.CreateRasterLayer(uri, ....);
 LayerFactory.Instance.CreateRasterLayer(cimDataConnection, ....);

 //At 3.x, should use raster layer creation params.
 //Note: set MapMemberIndex, MapMemberPosition, and ColorizerDefinition on the 
 //RasterLayerCreationParams if the add-in was using the relevant Create method parameter at 2.x
 var layerParams = new RasterLayerCreationParams(raster |item | uri | cimDataConnection) { 
                           MapMemberPosition = MapMemberPosition.AddToBottom 
                       };
 var layer = LayerFactory.Instance.CreateLayer<BasicRasterLayer>(layerParams, ...);
 
 //At 2.x - Add-ins using
 LayerFactory.Instance.CreateMosaicLayer(item, ....);
 LayerFactory.Instance.CreateMosaicLayer(uri, ....);
 LayerFactory.Instance.CreateMosaicLayer(cimDataConnection, ....);

 //At 3.x, should use mosaic layer creation params.
 //Note: set MapMemberIndex, MapMemberPosition, and ColorizerDefinition on the 
 //MosaicLayerCreationParams if the add-in was using the relevant Create method 
 //parameter at 2.x
 var layerParams = new MosaicLayerCreationParams(item | uri | cimDataConnection) { 
                           MapMemberPosition = MapMemberPosition.AddToBottom 
                       };
 var layer = LayerFactory.Instance.CreateLayer<MosaicLayer>(layerParams, ...);

 //At 3.x CreateGroupLayer is unchanged
 LayerFactory.Instance.CreateGroupLayer(map, 0, "Group 1");//same as was at 2.x

```

<!--
At 3.x, [StandaloneTableFactory](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12275.html) method overloads have been consolidated into a [CreateStandaloneTable](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73854.html) method that consumes [StandaloneTableCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73844.html). The [CreateStandaloneTable](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76792.html) convenience overload that takes a URI still remains at 3.x.
-->
3.x では、[StandaloneTableFactory](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12275.html) メソッドのオーバーロードは [StandaloneTableCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73844.html) を使用する [CreateStandaloneTable](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic73854.html) メソッドに統合されました。URI を受け取る [CreateStandaloneTable](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76792.html) の便利なオーバーロードは、3.x にも引き続き存在します。

<!--
Examples follow:
-->
例は次のとおりです。

```cs
 //At 2.x
 //use a local path uri
 var table = StandaloneTableFactory.Instance.CreateStandaloneTable(
            new Uri(@"C:\Temp\Data\SDK.gdb\EarthquakeDamage", UriKind.Absolute), map);

 //GDB table
 var table2 = StandaloneTableFactory.Instance.CreateStandaloneTable(gdb_table, map);
 //Item
 var item = ItemFactory.Instance.Create(@"C:\Temp\Data\SDK.gdb\ParcelOwners");
 var table3 = StandaloneTableFactory.Instance.CreateStandaloneTable(item, map);

 //StandaloneTableCreationParams, eg with Item
 var tableParams = new StandaloneTableCreationParams(item);
 var table4 = StandaloneTableFactory.Instance.CreateStandaloneTable(tableParams, map);

 //At 3.x
 //use a local path uri
 var table = StandaloneTableFactory.Instance.CreateStandaloneTable(
            new Uri(@"C:\Temp\Data\SDK.gdb\EarthquakeDamage", UriKind.Absolute), map);
 
 //At 3.x
 //Use StandaloneTableCreationParams - Uri, Item, Table, CIMDataConnection, CIMLayerDocument
 var tableCreationParams = new StandaloneTableCreationParams(uri);
 var tableCreationParams2 = new StandaloneTableCreationParams(gdb_table);
 var tableCreationParams3 = new StandaloneTableCreationParams(dc);
 var tableCreationParams4 = new StandaloneTableCreationParams(layerDoc);
        
 var table = StandaloneTableFactory.Instance.CreateStandaloneTable(tableCreationParams, map);

```

<!--
At 3.x, BasicFeatureLayer definition queries have changed. Same as 2.x, definition query functionality is provided via the [ITableDefinitionQueries](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77887.html) interface. Definition queries were edited and defined through that interface using the `CIMDefinitionFilter` class, [topic 21490](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic21490.html). Also at 3.0, the `public CIMDefinitionFilter[] BasicFeatureLayer.DefinitionFilterChoices` property, deprecated at 2.5, has been removed.
-->
3.x では、BasicFeatureLayer のクエリ定義が変更されました。2.x と同様に、クエリ定義の機能は [ITableDefinitionQueries](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77887.html) インターフェイスを介して提供されます。クエリ定義は、このインターフェイスを介し `CIMDefinitionFilter` クラスを使用して、編集および定義されていました [topic 21490](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic21490.html)。また、3.0 では、2.5 で非推奨となった `public CIMDefinitionFilter[] BasicFeatureLayer.DefinitionFilterChoices` プロパティが削除されました。

<!--
At 3.x, CIMDefinitionFilter is still public but a new model class, [DefinitionQuery](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77814.html), very similar in its definition to CIMDefinitionFilter, is utilized to define a definition filter instead.
-->
3.x では、まだ CIMDefinitionFilter は公開されていますが、CIMDefinitionFilter と非常に似た新しいモデル クラス[DefinitionQuery](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77814.html)を、フィルター定義に使用します。

```cs
//At 2.x, using CIMDefinitionFilter
var defFilter = new CIMDefinitionFilter() {
  Name = "California",
  DefinitionExpression = "STATE_NAME = 'California'"
};

//At 3.x, using DefinitionQuery
var defQuery = new DefinitionQuery() {
  Name = "California",
  WhereClause = "STATE_NAME = 'California'"
};
```

<!--
Here are the 2x and 3.x declarations of `ITableDefinitionQueries` for comparison. Note how the 3.x flavor is `DefinitionQuery` based than on `CIMDefinitionFilter` as was in the 2x flavor:DefinitionQuery
-->
比較のために、`ITableDefinitionQueries` の 2.x と 3.x の宣言を次に示します。3.x 版が、2.x 版のように `CIMDefinitionFilter` ではなく、`DefinitionQuery` に基づいていることに注意してください。

```cs
//At 2.x ITableDefinitionQueries uses CIMDefinitionFilter
public class BasicFeatureLayer : Layer, ..., ITableDefinitionQueries {
   //Deprecated at 2.5. Use GetDefinitionFilters()
   public CIMDefinitionFilter[] DefinitionFilterChoices { get; }
}

//Defines required properties and methods for interacting with definition filters
public interface ITableDefinitionQueries {
  CIMDefinitionFilter DefinitionFilter { get; }
  void SetDefinitionFilter(CIMDefinitionFilter activeFilter);
  IReadOnlyList<CIMDefinitionFilter> GetDefinitionFilters();//replaced DefinitionFilterChoices
  void SetDefinitionFilters(IEnumerable<CIMDefinitionFilter> filters, string activeFilterName = null);
  void RemoveDefinitionFilter(string filterName);
  void RemoveAllDefinitionFilters();
}

//At 3.x ITableDefinitionQueries uses DefinitionQuery
public class BasicFeatureLayer : Layer, ..., ITableDefinitionQueries {
  //DefinitionFilterChoices, deprecated at 2.5, is removed...
}

//Defines required properties and methods for interacting with definition filters
public interface ITableDefinitionQueries {
  string DefinitionQuery { get; }
  IReadOnlyList<DefinitionQuery> DefinitionQueries { get; }
  DefinitionQuery SetDefinitionQuery(string whereClause);
  DefinitionQuery ActiveDefinitionQuery { get; } //The def query currently active
  void InsertDefinitionQuery(DefinitionQuery definitionQuery, bool makeActive = false);
  void InsertDefinitionQueries(IEnumerable<DefinitionQuery> queries);
  void RemoveActiveDefinitionQuery();
  void RemoveDefinitionQuery(int index);
  void RemoveDefinitionQueries(IEnumerable<string> queryNames);
  void RemoveAllDefinitionQueries();
}
```

<!--
An example usage follows:
-->
使用例は次のとおりです。

```cs
 var us_states = MapView.Active.Map.GetLayersAsFlattenedList()
                     .OfType<FeatureLayer>().First(lyr => lyr.Name == "US States");

 QueuedTask.Run(() => {
    us_states.SetDefinitionQuery("STATE_NAME = 'Iowa'");
    //equivalent to...
    var def_query = new DefinitionQuery() {
      Name = "A Name that is Unique",
      WhereClause = "STATE_NAME = 'Iowa'"
   };
   us_states.InsertDefinitionQuery(def_query, true);

   var active_def_query = us_states.ActiveDefinitionQuery;
   string where_clause = us_states.DefinitionQuery;//just the where clause string
   
  //remove the active query
  us_states.RemoveActiveDefinitionQuery();

  //remove using name
  us_states.RemoveDefinitionQueries(new List<string> { def_query.Name });

  //use LINQ to get just a specific query
  var def_query = us_states.DefinitionQueries.FirstOrDefault(
                                         dq => dq.Name == "Query def name");
  ...

```

<!--
Note that, at 3.x, the [FeatureLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26423.html) DefinitionFilter property has been changed to [DefinitionQuery](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77822.html) in conjunction with the change from using `CIMDefinitionFilter` to `DefinitionQuery` to define layer definition filters as described above.
-->
なお、3.0 では、レイヤーのフィルター定義が `CIMDefinitionFilter` から `DefinitionQuery` に変更したことに伴い、[FeatureLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26423.html) DefinitionFilter プロパティは [DefinitionQuery](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77822.html) に変更されています。

```cs
//At 2.x, DefinitionFilter was used with FeatureLayerCreationParams to define
//a definition filter upfront
public class FeatureLayerCreationParams : LayerCreationParams {
  ...
  public CIMDefinitionFilter DefinitionFilter { get; set; }

//At 3.x, use DefinitionQuery with FeatureLayerCreationParams instead
public class FeatureLayerCreationParams : LayerCreationParams {
  ...
  public DefinitionQuery DefinitionQuery { get; set; }

//define a definition query on the feat layer params
var featlayerParams = new FeatureLayerCreationParams() {
      DefinitionQuery = new DefinitionQuery("Name = 'Ponderosa Pine'", "My query1"),
      ...

```

<!--
At 3.x, [VoxelLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31005.html) has been changed. At 3.x, the voxel layer API supports interacting with _multiple_ volumes on the voxel layer via its [VoxelLayer.GetVolumes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76851.html) method and via the [voxelLayer.SelectedVariableProfile.Volume](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76987.html) property. Slices and sections are now accessed of their associated volume at 3.x (and not off the voxel layer as was the case at 2.x). The following examples summarize the voxel layer API changes:
-->
3.x では、[VoxelLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31005.html) が変更されました。3.x では、ボクセル レイヤーの API は、[VoxelLayer.GetVolumes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76851.html) メソッドおよび [voxelLayer.SelectedVariableProfile.Volume](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76987.html) プロパティを介してボクセル レイヤーの _multiple_ ボリュームとの相互作用をサポートしています。スライスとセクションは、3.0 で関連付けられたボリュームにアクセスできるようになりました (2.x の場合のようにボクセル レイヤーからではありません)。次の例は、ボクセル レイヤー API の変更をまとめたものです。

```cs
//At 2.x this was the common pattern - most everything off the layer
var voxelLayer = ...
var vol_size = voxelLayer.GetVolumeSize();
var section = voxelLayer.GetSections().First();
var slice = voxelLayer.GetSlices().First();
... etc...
//At 3.x, most everything is off the volume - so this is the most common pattern:
var voxelLayer = ...
var volume = voxelLayer.SelectedVariableProfile.Volume;
var vol_size = volume.GetVolumeSize();
var section = volume.GetSections().First();
var slice = volume.GetSlices().First();
... etc...
```

<!--
More examples:  
-->
その他の例:

```cs

 //At 2.x
 var volume = voxelLayer.GetVolumeSize();
 var x_max = volume.Item1;
 var y_max = volume.Item2;
 var z_max = volume.Item3;

 //At 3.x, there can be more than one volume - use GetVolumes()
 var x_max = voxelLayer.GetVolumes().Max(v => v.GetVolumeSize().X);
 var y_max = voxelLayer.GetVolumes().Max(v => v.GetVolumeSize().Y);
 var z_max = voxelLayer.GetVolumes().Max(v => v.GetVolumeSize().Z);

 //At 2.x
 //use voxelLayer to get slices, create slices
 var slices = voxelLayer.GetSlices();
 ...
 voxelLayer.UpdateSlice(slice);//Update slice via its layer

 //Create a slice on the voxel layer
 voxelLayer.CreateSlice(new SliceDefinition() {
     Name = "Middle Slice",
     VoxelPosition = new Coordinate3D(volume.Item1 / 2, volume.Item2 / 2, volume.Item3 / 2),
     ...

 //Create a section on the voxel layer
 voxelLayer.CreateSection(new SectionDefinition() {
      Name = $"Diagonal {s + 1}",
      VoxelPosition = new Coordinate3D(end_pt.X, end_pt.Y, volumeSize.Item3),
      ....

 //Access sections from the voxel layer
 foreach (var section in voxelLayer.GetSections()) {
    //set each normal to 45.0 orientation and tilt
    section.Normal = voxelLayer.GetNormal(45.0, 45.0);
    //apply the change via the voxel layer
    voxelLayer.UpdateSection(section);

 //Get a list of sections from the voxel layer that are 
 //not currently visible 
 var sections = voxelLayer.GetSections().Where(s => !s.IsVisible);

				
 //At 3.x, 
 //Use the SelectedVariableProfile to get the slices currently in the TOC
 //via its associated volume
 var volume = voxelLayer.SelectedVariableProfile.Volume;
 var slices = volume.GetSlices();
 ...
 volume.UpdateSlice(slice);//Update slice via its volume

 //Create a slice on the voxel -volume-
 var volume = voxelLayer.SelectedVariableProfile.Volume;
 var vol_size = volume.GetVolumeSize();

 volume.CreateSlice(new SliceDefinition() {
    Name = "Middle Slice",
    VoxelPosition = new Coordinate3D(vol_size.X / 2, vol_size.Y / 2, vol_size.Z/ 2),
    ...

 //Create a section on the voxel -volume-
 volume.CreateSection(new SectionDefinition() {
      Name = $"Diagonal {s + 1}",
      VoxelPosition = new Coordinate3D(end_pt.X, end_pt.Y, volumeSize.Z),
      ....

 //Access sections from the voxel -volume-
 foreach (var section in volume.GetSections()) {
    //set each normal to 45.0 orientation and tilt
    section.Normal = voxelLayer.GetNormal(45.0, 45.0);
    //apply the change via the voxel layer
    volume.UpdateSection(section);

 //Get a list of sections from the voxel -volume- that are 
 //not currently visible 
 var sections = volume.GetSections().Where(s => !s.IsVisible);

```

<!--
At 3.x, the `variable.GetVariableStatistics()` method has been removed. Use the [VoxelVariableProfile.Statistics](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76986.html) property to access voxel variable profile statistics instead.
-->
3.x では、`variable.GetVariableStatistics()` メソッドが削除されました。代わりに [VoxelVariableProfile.Statistics](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76986.html) プロパティを使用して、ボクセル変数のプロファイル統計にアクセスします。

```cs

 //At 2.x
 var variable = voxel.SelectedVariableProfile;
 var min = variable.GetVariableStatistics().MinimumValue;
 var max = variable.GetVariableStatistics().MaximumValue;

 //At 3.x
 var variable = voxel.SelectedVariableProfile;
 var min = variable.Statistics.MinimumValue;
 var max = variable.Statistics.MaximumValue;

```

<!--
At 3.x, the `ArcGIS.Desktop.Mapping.Events.MapMemberPropertiesChangedEvent`, the args.EventHints property, the hint `MapMemberEventHint.VoxelSelectedVariableProfileIndex` has been changed to `MapMemberEventHint.VoxelSelectedVariable`.
-->
3.x では、`ArcGIS.Desktop.Mapping.Events.MapMemberPropertiesChangedEvent`、args.EventHints プロパティ、ヒント `MapMemberEventHint.VoxelSelectedVariableProfileIndex` が `MapMemberEventHint.VoxelSelectedVariable` に変更されました。

```cs
//At 2.x
  MapMemberPropertiesChangedEvent.Subscribe((args) => {
     var voxel = args.MapMembers.OfType<VoxelLayer>().FirstOrDefault();
     if (voxel == null)
       return;
  //Anything changed on a voxel layer?
  if (args.EventHints.Any(hint => hint == 
         MapMemberEventHint.VoxelSelectedVariableProfileIndex)) {
    ...

//At 3.x
  MapMemberPropertiesChangedEvent.Subscribe((args) => {
     var voxel = args.MapMembers.OfType<VoxelLayer>().FirstOrDefault();
     if (voxel == null)
       return;
  //Anything changed on a voxel layer?
  if (args.EventHints.Any(hint => hint == 
         MapMemberEventHint.VoxelSelectedVariable)) {
   ...
```

<!--
At 3.x, `ElevationSurface` and `ElevationSource` are removed and Elevation surfaces are no longer retrieved from a scene as `CIMMapElevationSurface` instances. At 3.x, Elevation surfaces and sources are represented by [ElevationSurfaceLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76646.html) and (generic) layers (eg a raster, TIN, etc.) respectively. An ElevationSurfaceLayer is derived from [CompositeLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11534.html) and can contain one or more child elevation source layers. 
-->
3.x では、`ElevationSurface` と `ElevationSource` が削除され、シーンから `CIMMapElevationSurface` インスタンスとして標高サーフェスを取得することができなくなりました。3.x では、標高サーフェスとソースはそれぞれ [ElevationSurfaceLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76646.html) と (ラスター、TIN などの) 汎用レイヤーで表現されます。ElevationSurfaceLayer は [CompositeLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11534.html) から派生し、1 つ以上の子標高ソース レイヤーを含むことができます。

<!--
At 3.x, the `MapElevationSurfaceDefinition` class is removed. Use [LayerFactory.Create&lt;T&gt;](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76685.html) with an [ElevationLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76633.html) class instance instead.
-->
3.x では、`MapElevationSurfaceDefinition` クラスは削除されました。代わりに、[ElevationLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76633.html) クラスインスタンスを指定して [LayerFactory.Create&lt;T&gt;](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76685.html) を使用してください。

```cs
 //At 2.x - 
 //If you used....
 var cimSurfaces = map.GetElevationSurfaces() ; //IReadOnlyList<CIMMapElevationSurface> 
 var cimSurface = map.GetGroundElevationSurface() ; //CIMMapElevationSurface

 map.SetElevationSurface(cimSurface);//or mapElevationSurfaceDefinition.ToCIM()
 map.SetElevationSurfaces(cimSurfacesList);

 map.RemoveElevationSurface(cimSurface);
 map.ClearElevationSurfaces();
 
 //At 3.x use ElevationSurfaceLayer
 var surfaceLayers = map.GetElevationSurfaceLayers();

 var surfaceLayer = map.GetGroundElevationSurfaceLayer();

 //At 3.x Create surfaces using LayerFactory and ElevationLayerCreationParams
 //Surfaces will be created as ElevationMode.CustomSurface
 LayerFactory.Instance.CreateLayer<ElevationSurfaceLayer>(
       new ElevationLayerCreationParams(source_uri), scene);

 //Or create a new scene from scratch with a ground elevation source
 var scene = MapFactory.Instance.CreateScene(
                "My scene", groundSourceUri, MapViewingMode.SceneGlobal);

 //At 3.x, use map.RemoveLayer(s)(...) or ClearElevationSurfaceLayers
 map.RemoveLayer(surfaceLayer);//Cannot remove ground
 map.RemoveLayers(map.GetElevationSurfaceLayers()); //Ground will not be removed

 map.ClearElevationSurfaceLayers();

```

<!--
At 3.x, [map.GetZsFromSurfaceAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14900.html) overloads have been changed. At 2.x, certain of the overloads consumed a`surfaceName` for the surface to be used (if other than ground) for the elevation query. Now, at 3.x, for the relevant overloads, use the particular `elevationSurfaceLayer` instance identifying the relevant surface instead.
-->
3.0 では、[map.GetZsFromSurfaceAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14900.html) のオーバーロードが変更されました。2.x では、一部のオーバーロードが標高クエリーに使用されるサーフェス (地面以外の場合) の `surfaceName` を使用していました。3.0 では、関連するオーバーロードに対して、代わりに関連するサーフェスを識別する特定の `elevationSurfaceLayer` インスタンスを使用します。

```cs

//At 2.x - if using elevation surface -name-...
var surfaceZResult = await map.GetZsFromSurfaceAsync(
                             pt_location, "custom_elevation_surface");

//At 3.x - use elevation surface -layer-
var elevSurfaceLayer = map.GetElevationSurfaceLayers()
                             .First(sl => sl.Name == "custom_elevation_surface");
var surfaceZResult = await map.GetZsFromSurfaceAsync(pt_location, elevSurfaceLayer);

```

<!--
At 3.x, the interface `ISceneLayerInfo` has been removed. Add-ins previously using the `ISceneLayerInfo.SceneServiceLayerType` property should use the class type of the layer and/or [FeatureSceneLayerType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76671.html) &#40;in the case of [FeatureSceneLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26436.html)&#41; at 3.x. Also at 3.x, `GetDataSourceType()` and `GetDataConnection()` can be accessed off the layer directly.
-->
3.x では、`ISceneLayerInfo` インターフェースが削除されました。これまで `ISceneLayerInfo.SceneServiceLayerType` プロパティを使用していたアドインは、レイヤーのクラス タイプ および/または &#40;[FeatureSceneLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26436.html) の場合、 [FeatureSceneLayerType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76671.html) を使用する必要があります&#41; また、3.x では `GetDataSourceType()` と `GetDataConnection()` はレイヤーから直接アクセスできるようになりました。

<!--
At 3.x, [PointCloudSceneLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26560.html) `QueryAvailableClassCodesAndLabels`, `QueryAvailableClassFlagsAndLabels`, and `QueryAvailablePointCloudRendererFields` methods are renamed to `GetAvailableClassCodesAndLabels`, `GetAvailableClassFlagsAndLabels`, and `GetAvailablePointCloudRendererFields` respectively.
-->
3.x では、[PointCloudSceneLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26560.html)の `QueryAvailableClassCodesAndLabels`, `QueryAvailableClassFlagsAndLabels`, `QueryAvailablePointCloudRendererFields` メソッドはそれぞれ `GetAvailableClassCodesAndLabels`, `GetAvailableClassFlagsAndLabels`, `GetAvailablePointCloudRendererFields` へ名前が変更になりました。

<!--
At 3.x, [BuildingScenelayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22587.html) `QueryAvailableFieldsAndValues` is renamed to  `GetAvailableFieldsAndValues`. `SetFilter` method is renamed to `UpdateFilter`.
-->
3.x では、[BuildingScenelayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22587.html) `QueryAvailableFieldsAndValues` は `GetAvailableFieldsAndValues` に名前が変更されました。`SetFilter` メソッドは `UpdateFilter` に名前が変更されました。

```cs
  //At 2.x - using ISceneLayerInfo, eg on PointCloudSceneLayer
  var slInfo = pointCloudLayer as ISceneLayerInfo;
  if (slInfo.SceneServiceLayerType == SceneServiceLayerType.PointCloud) {
    //TODO - access Point cloud scene layer...

  var dataSourceType = slInfo.GetDataSourceType();
  var dc = slInfo.GetDataConnection();

 //At 2.x 
 var classCodesAndLabels = pcsl.QueryAvailableClassCodesAndLabels();
 var classFlagsAndLabels = pcsl.QueryAvailableClassFlagsAndLabels();
 var flds = pcsl.QueryAvailablePointCloudRendererFields(PointCloudRendererType.UniqueValueRenderer);

 //At 2.x BuildingScenelayer
 var classFieldsAndValues = bsl.QueryAvailableFieldsAndValues();

 var filterBlock = new FilterBlockDefinition();
 filterBlock.FilterBlockMode = Object3DRenderingMode.Wireframe;
 var selValues = new Dictionary<string, List<string>>();
 selValues ["Category"] = new List<string>() { ... };
 filterBlock.SelectedValues =  selValues;
 ...
 var filter1 = bsl.GetFilter(filter_id);
 filter1.Name = "Updated Filter";
 filter1.FilterBlockDefinitions = new List<FilterBlockDefinition>() { filterBlock };
 //At 2.x
 bsl.SetFilter(filter1);
 
 //At 3.x - ISceneLayerInfo is deleted. Use the layer class directly.
  var slInfo = pointCloudLayer as ISceneLayerInfo;
  if (sceneLayer is PointCloudSceneLayer pcsl) {
    //TODO - access Point cloud scene layer...

  var dataSourceType = pcsl.GetDataSourceType();//Off layer
  var dc = pcsl.GetDataConnection();//Off layer

 //At 3.x
 var classCodesAndLabels = pcsl.GetAvailableClassCodesAndLabels();
 var classFlagsAndLabels = pcsl.GetAvailableClassFlagsAndLabels();
 var flds = pcsl.GetAvailablePointCloudRendererFields(PointCloudRendererType.UniqueValueRenderer);

 //At 3.x BuildingScenelayer
 var classFieldsAndValues = bsl.GetAvailableFieldsAndValues();

 var filterBlock = new FilterBlockDefinition();
 filterBlock.FilterBlockMode = Object3DRenderingMode.Wireframe;
 var selValues = new Dictionary<string, List<string>>();
 selValues ["Category"] = new List<string>() { ... };
 filterBlock.SelectedValues =  selValues;
 ...
 var filter1 = bsl.GetFilter(filter_id);
 filter1.Name = "Updated Filter";
 filter1.FilterBlockDefinitions = new List<FilterBlockDefinition>() { filterBlock };
 //At 3.x
 bsl.UpdateFilter(filter1);

```

<!--
At 3.x, the `IMappableItem` and `IMappableItemEx` interfaces for use by Custom Items have been replaced with a single [IMappableItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26341.html) interface. Notice that the return type from the OnAddToMap overloads has been changed to type `List<string>`. Custom items should change their implementations of IMappableItem and IMappableItemEx at 2.x to the 3.x definition of IMappableItem. At 3.x, add-ins should return, from [OnAddToMap](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26346.html), a list of the map member URIs that were added &#40;in OnAddToMap&#41;. Refer to [ProConcepts, Custom-Items adding item content to the map](ProConcepts-Custom-Items#adding-item-content-to-the-map) for more details.
-->
3.x では、カスタム アイテムで使用する `IMappableItem` と `IMappableItemEx` インターフェースは、単一の [IMappableItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26341.html) インターフェースに置き換わりました。OnAddToMap オーバーロードの戻り値の型が `List<string>` に変更されたことに注意してください。カスタム アイテムは、2.x の IMappableItem と IMappableItemEx の実装を 3.x の IMappableItem の定義に変更する必要があります。3.x では、アドインは [OnAddToMap](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26346.html) から、OnAddToMap&#41; で &#40;追加されたマップ メンバーの URI のリストを返す必要があります。詳細については [ProConcepts, Custom-Items adding item content to the map](ProConcepts-Custom-Items#adding-item-content-to-the-map) を参照してください。

```cs
 //At 2.x
 interface IMappableItem
 public bool CanAddToMap(MapType? mapType)
 public void OnAddToMap(Map map)
 public void OnAddToMap(Map map, ILayerContainerEdit groupLayer, int index)
 
 interface IMappableItemEx
 public string[] OnAddToMapEx(Map map)
 public string[] OnAddToMapEx(Map map, ILayerContainerEdit groupLayer, int index)

 //At 3.x -single (consolidated) interface IMappableItem
 interface IMappableItem
 public bool CanAddToMap(MapType? mapType)//No change
 public List<string> OnAddToMap(Map map)
 public List<string> OnAddToMap(Map map, ILayerContainerEdit groupLayer, int index)

  public bool CanAddToMap(MapType? mapType) {
    ... //No change

  public List<string> OnAddToMap(Map map) {
    return OnAddToMap(map, null, -1);
  }

  public List<string> OnAddToMap(Map map, ILayerContainerEdit groupLayer, int index) {
    //Create map member content - eg layers
    var layer = LayerFactory.Instance.CreateLayer(.....);
    //return list of URIs of layers that were added (to the map or group layer)
    return new List<string>() { layer.URI };
 }

```

<!--
At 3.x, various class methods and properties that used parameters of type _Array_, or were defined as type _Array_, now use **List** or **IEnumerable**. Additionally, certain methods that _returned_ type Array now return type List or IReadOnlyList. Change affected code as needed. Certain methods that were asynchronous (i.e. have a return type of `Task`), but did not have an "Async" suffix, now do have an "Async" suffix added (e.g. see LineOfSight class below).
-->
3.x では、_Array_ 型のパラメーターを使用したり、_Array_ 型として定義されていたさまざまなクラス メソッドとプロパティが、**List** または **IEnumerable** を使用するようになりました。さらに、Array 型を _returned_ した特定のメソッドは、List 型または IReadOnlyList 型を返すようになりました。影響を受けるコードを必要に応じて変更します。非同期だった (つまり、`Task` の戻り値の型を持つ) 特定のメソッドには "Async" 接尾辞がありませんでしたが、現在は "Async" 接尾辞が追加されています (例えば、以下の LineOfSight クラスを参照してください)。

<!--
At 3.x, the [LineOfSight](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22655.html) class "Get" methods now include an additional "Async" suffix to correctly reflect that these methods return type of `Task`. Additionally, the "Set" methods, at 2.x, returned type `void`. Now, at 3.x, they are all awaitable and return type of `Task` and include an "Async" suffix. Note: `GetObserver()` and `SetObserver(camera)` are unchanged.
-->
3.x では、[LineOfSight](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22655.html) クラスの「Get」メソッドに追加の「Async」接尾辞が含まれるようになりました。これらのメソッドが `Task` の型を返すことを正しく反映しています。さらに、「Set」メソッドは、2.x で型「void」を返していました。現在、3.x では、それらはすべて待機可能で、`Task` の型を返し、"Async" 接尾辞が含まれています。
注: `GetObserver()` と `SetObserver(camera)` は変更されていません。

<!--
At 3.x, QueryDrawingOutline is now [GetDrawingOutline](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76623.html)
-->
3.x では、QueryDrawingOutline は [GetDrawingOutline](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76623.html) になりました。

```cs
 //At 2.x, use array
 var rendererDefn1 = new UniqueValueRendererDefinition(new string[] { "field1", "field2" });
 //At 3.x, use list
 var rendererDefn1 = new UniqueValueRendererDefinition(new List<string> { "field1", "field2" });
 
 //At 2.x - various properties use Array
 var colorizerDef = new ColormapColorizerDefinition() {
     Colors = new List<CIMColor>() { ....... }.ToArray(),
     ...

 //At 3.x - corresponding properties changed to use type List
 var colorizerDef = new ColormapColorizerDefinition() {
     Colors = new List<CIMColor>() { ....... },
     ...

 //At 2.x, lineOfSight Get methods do not have 'Async' suffix
 var color = await lineOfSight.GetVisibleColor();
 var color2 = await lineOfSight.GetNotVisibleColor();
 var color3 = await lineOfSight.GetOutOfRangeColor();
 ...
 //At 3.x they do
 var color = await lineOfSight.GetVisibleColorAsync();
 var color2 = await lineOfSight.GetNotVisibleColorAsync();
 var color3 = await lineOfSight.GetOutOfRangeColorAsync();
 ...

 //At 2.x LineOfSight static "Set" methods are not awaitable
 LineOfSight.SetVisibleColor(color);
 LineOfSight.SetNotVisibleColor(color2);
 LineOfSight.SetOutOfRangeColor(color3);

 //At 3.x LineOfSight static "Set" methods are awaitable and have
 //an Async suffix
 await LineOfSight.SetVisibleColorAsync(color);//can await (optional)
 await LineOfSight.SetNotVisibleColorAsync(color2);//can await (optional)
 //not awaited...
 LineOfSight.SetOutOfRangeColorAsync(color3);//can await (optional)
 
 //At 2.x, use "Query...."
 var mask_geom = featLayer.QueryDrawingOutline(oid, mv, DrawingOutlineType.Exact);
 //At 2.x3.0, use "Get...."
 var mask_geom = featLayer.GetDrawingOutline(oid, mv, DrawingOutlineType.Exact);
```

<!--
At 3.x, `featureLayer.SetDisplayCacheType(...)` has been removed. Add-ins should use the new `featureLayer.SetCacheOptions()` [method](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76683.html) instead.
-->
3.0 では、`featureLayer.SetDisplayCacheType(...)` が削除されました。アドインでは、代わりに新しい `featureLayer.SetCacheOptions()` [メソッド](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76683.html) を使用する必要があります。

```cs
 // change the layer cache type to maximum age
 QueuedTask.Run(() => {
   //At 2.x
   featureLayer.SetDisplayCacheType(ArcGIS.Core.CIM.DisplayCacheType.MaxAge);
   featureLayer.SetDisplayCacheMaxAge(TimeSpan.FromMinutes(2));

   //At 3.x
   featureLayer.SetCacheOptions(LayerCacheType.MaxAge);
   featureLayer.SetDisplayCacheMaxAge(TimeSpan.FromMinutes(2));  
```

<!--
At 3.x, `ArcGIS.Desktop.Mapping.Snapping` snap modes have changed. SetSnapModes(...) at 2.x consumed a variable set of zero or more (comma-separated) SnapMode parameters. At 3.x, [SetSnapModes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12228.html) consumes an IEnumerable of snap modes.
-->
3.x では、`ArcGIS.Desktop.Mapping.Snapping` スナップ モードが変更されました。2.x の SetSnapModes(...) は、0 個以上の (カンマ区切りの) SnapMode パラメータの可変セットを使用していました。3.x では、[SetSnapModes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12228.html) はスナップ モードの IEnumerable を使用します。

<!--
At 3.x, certain `ArcGIS.Desktop.Mapping.SnappingOptions` [properties](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12232.html) have changed. This is mostly for renaming purposes to improve consistency. Note: 2.x snapping options properties GeometricSnapping, SnapRequestType, VisualFeedbackColor, and VisualSnapping have been removed and are no longer supported. Also at 3.x, `SnapResult.OID` has been renamed to `SnapResult.ObjectID`.
-->
3.x では、一部の `ArcGIS.Desktop.Mapping.SnappingOptions` [プロパティ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic12232.html) が変更されました。これは主に、一貫性を向上させるために名前を変更するためのものです。
注: 2.x スナップ オプション プロパティの GeometrySnapping、SnapRequestType、VisualFeedbackColor、および VisualSnapping は削除され、サポートされなくなりました。 また、3.x では、`SnapResult.OID` の名前が `SnapResult.ObjectID` に変更されました。

<!--
An example follows:
-->
以下に例を示します。

```cs
 // set only Point and Edge snapping modes, clear everything else
 //At 2.x
 ArcGIS.Desktop.Mapping.Snapping.SetSnapModes(SnapMode.Point, SnapMode.Edge);
 ArcGIS.Desktop.Mapping.Snapping.SetSnapModes(); //to clear all snap modes

 //At 3.x
 ArcGIS.Desktop.Mapping.Snapping.SetSnapModes(new List<SnapMode>(){ SnapMode.Point, SnapMode.Edge});
 ArcGIS.Desktop.Mapping.Snapping.SetSnapModes(null); //to clear all snap modes

 //Set snapping options via get/set options
 var snapOptions = ArcGIS.Desktop.Mapping.Snapping.GetOptions(myMap);

 //At 2.x
 snapOptions.SnapToSketchEnabled = true;
 snapOptions.ZToleranceEnabled = true;
 snapOptions.GeometricFeedbackColor = ColorFactory.Instance.RedRGB;

 //At 3.x
 snapOptions.IsSnapToSketchEnabled = true;
 snapOptions.IsZToleranceEnabled = true;
 snapOptions.SnapTipColor = ColorFactory.Instance.RedRGB;

 ArcGIS.Desktop.Mapping.Snapping.SetOptions(snapOptions);

//At 2.x - 
//snapOptions.GeometricSnapping,  snapOptions.SnapRequestType,  snapOptions.VisualFeedbackColor, 
//snapOptions.VisualSnapping are removed at 3.x
      
```

<!--
At 2.x, feature selections against the [MapView.GetFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11956.html),[MapView.GetFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22710.html), [MapView.SelectFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11992.html), and [MapView.SelectFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22717.html) methods on the MapView were returned as a generic LINQ collections of type `Dictionary<BasicFeatureLayer, List<long>>` and `Dictionary<Layer, List<long>>` respectively. Various methods in the public API at 2.x consumed the returned selection set Dictionary - for example `MapView.ZoomTo(IReadOnlyDictionary<BasicFeatureLayer,List<long>>,...)`, and many of the EditOperation macros such as `EditOperation.Move(IEnumerable<KeyValuePair<MapMember,List<long>>>,...)`, `EditOperation.Reshape(IEnumerable<KeyValuePair<MapMember,List<long>>>,...)`, `EditOperation.Rotate(IEnumerable<KeyValuePair<MapMember,List<long>>>,...)` etc. &#40;refer to [ArcGIS.Desktop.Editing.dll](#arcgisdesktopeditingdll) changes for more information.&#41;
-->
2.x では、MapView の [MapView.GetFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11956.html)、[MapView.GetFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22710.html)、[MapView.SelectFeatures](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11992.html)、[MapView.SelectFeaturesEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22717.html) メソッドは、それぞれ `Dictionary<BasicFeatureLayer, List<long>>` および `Dictionary<Layer, List<long>>` 型の汎用 LINQ コレクションとして返されていました。2.x のパブリック API のさまざまなメソッドが、返されたSelectionSetの Dictionary を使用していました。- 例えば `MapView.ZoomTo(IReadOnlyDictionary<BasicFeatureLayer,List<long>>,...)` や、多くの EditOperation のマクロ、例えば `EditOperation.Move(IEnumerable<KeyValuePair<MapMember,List<long>>,...)`、`EditOperation.Reshape(IEnumerable<KeyValuePair<MapMember,List<long>>,...)` 、`EditOperation.Rotate(IEnumerable<KeyValuePair<MapMember,List<long>>,...>)` などがあります。&#40;詳細は [ArcGIS.Desktop.Editing.dll](#arcgisdesktopeditingdll) の変更点を参照してください(&#41)。

<!--
At 3.x, the returned LINQ collection has been replaced with a [SelectionSet class](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html). The corresponding methods in the public API that consumed the 2.x selected set as a Dictionary now consume the new SelectionSet class. For those add-ins that were using LINQ to filter the returned selection set Dictionary at 2.x, the `SelectionSet` class provides a [ToDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28476.html) conversion method. `ToDictionary()` converts the SelectionSet into a LINQ Dictionary collection which can then be manipulated via LINQ same as was possible at 2.x. Some examples follow:
-->
3.0 では、返される LINQ コレクションが [SelectionSet クラス](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html) に変更されました。2.x のSelectionSetを Dictionary として使用していたパブリック API に対応するメソッドは、現在、新しい SelectionSet クラスを使用しています。2.x で LINQ を使って返されたSelectionSet Dictionary をフィルタリングしていたアドインのために、`SelectionSet` クラスは [ToDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28476.html) 変換メソッドを提供します。`ToDictionary()` は SelectionSet を LINQ Dictionary コレクションに変換し、2.x と同じように LINQ で操作できるようにします。

```cs
 //At 2.x -
 QueuedTask.Run(()=> {
    var sel_poly = .... ;//Polygon to use for selection

    //zoom to the extent of the retrieved set of features
    MapView.Active.ZoomTo(MapView.Active.GetFeatures(sel_poly));

    //move the selected set of features
    var editOp = new EditOperation() { ..... };
    editOp.Move(MapView.Active.SelectFeatures(sel_poly), 500.0, 500.0);
    editOp.Execute();

    //rotate
    var editOp = new EditOperation() { ..... };
    editOp.Rotate(MapView.Active.SelectFeatures(sel_poly), origin, 35.0);
    editOp.Execute();
   
    //get the geometry of the first selected feature.
    var dict_sel = MapView.Active.GetFeatures(sel_poly);
    var insp = new Inspector();
    insp.Load(dict_sel.Keys.First(), dict_sel.Values.First());
    var selGeom = insp.Shape;

    //Get the list of object ids from SelectFeaturesEx for a particular layer using LINQ
    var sname = "Points of Interest";
    var dict_sel = MapView.Active.SelectFeaturesEx(env);
    var oids1 = dict_sel.Where(kvp => kvp.Key.Name == sname).First().Value;
    //TODO - use the object ids
 });

 //At 3.x
 QueuedTask.Run(() => {
     var sel_poly = .... ;//Polygon to use for selection

    //zoom to the extent of the retrieved set of features - No change
    MapView.Active.ZoomTo(MapView.Active.GetFeatures(sel_poly));

    //move the selected set of features - No change
    var editOp = new EditOperation() { ..... };
    editOp.Move(MapView.Active.SelectFeatures(sel_poly), 500.0, 500.0);
    editOp.Execute();

    //rotate - no change
    var editOp = new EditOperation() { ..... };
    editOp.Rotate(MapView.Active.SelectFeatures(sel_poly), origin, 35.0);
    editOp.Execute();
   
    //get the geometry of the first selected feature. Use ToDictionary()
    //to apply LINQ
    var selSet = MapView.Active.GetFeatures(sel_poly);
    var insp = new Inspector();
    insp.Load(selSet.ToDictionary().Keys.First(), selSet.ToDictionary().Values.First());
    var selGeom = insp.Shape;

    //Get the list of object ids from SelectFeaturesEx for a particular layer. Use ToDictionary()
    //to apply LINQ
    var sname = "Points of Interest";
    var selSet = MapView.Active.SelectFeaturesEx(env);
    var oids1 = selSet.ToDictionary().Where(kvp => kvp.Key.Name == sname).First().Value;
    //TODO - use the object ids

    //Create a selection set from a list of object ids
    //using FromDictionary
    var addToSelection = new Dictionary<MapMember, List<long>>(); 
    addToSelection.Add(us_zips, new List<long> { 1506, 2696, 2246, 1647, 948 }); 
    var sset = SelectionSet.FromDictionary(addToSelection); 
    //TODO - use sset
    //etc
 });

```

<!--
At 3.x, the SelectElements method on MapView has been changed to match the [SelectElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76922.html) definition on `IElementContainer` which returns `void` and not `IReadOnlyList<Element>` as at 2.x. To retrieve the selected elements from executing `mapView.SelectElements(...)`, query either the specified graphics layer or all GraphicsLayers in the TOC, depending on which overload of SelectElements you are/were using:
-->
3.x では、MapView の SelectElements メソッドが、2.x のように `IReadOnlyList<Element>` ではなく `void` を返す `IElementContainer` の [SelectElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76922.html) 定義に一致するように変更されました。`mapView.SelectElements(...)` を実行して選択された要素を取得するには、使用している SelectElements のオーバーロードに応じて、指定したグラフィック レイヤーまたは TOC 内のすべてのグラフィック レイヤーをクエリします。

```cs

//At 2.x
//Either - select from all graphics layers
var sel_elems = MapView.Active.SelectElements(
   sel_geom, SelectionCombinationMethod.New, false);
// Or - select just from the specified graphics layer
var gl = mapView.Map.GetLayersAsFlattenedList().OfType<GraphicsLayer>().First();
var sel_elems = MapView.Active.SelectElements(
   gl, sel_geom, SelectionCombinationMethod.New, false);

//At 3.x
MapView.Active.SelectElements(
   sel_geom, SelectionCombinationMethod.New, false);//returns void
//or
var graphicsLayer = mapView.Map.GetLayersAsFlattenedList().OfType<GraphicsLayer>().First();
MapView.Active.SelectElements(
   graphicsLayer, sel_geom, SelectionCombinationMethod.New, false);//returns void

//Get the selected elements
// - if a specific GraphicsLayer was specified then use it
var sel_elems = graphicsLayer.GetSelectedElements();

//No GraphicsLayer was specified, collect selection from all GraphicsLayers
var graphicsLayers = mapView.Map.GetLayersAsFlattenedList().OfType<GraphicsLayer>() ??
				new List<GraphicsLayer>();

var sel_elems = new List<Element>();
foreach (var graphicsLayer in graphicsLayers) {
  sel_elems.AddRange(graphicsLayer.GetSelectedElements());
}

//can also use map.TargetGraphicsLayer
var map = MapView.Active.Map;
var sel_elems = map.TargetGraphicsLayer.GetSelectedElements();

```

<!--
At 3.x, the MapView methods to interact with `ArcGIS.Desktop.Mapping.ExploratoryAnalysis` now have an "Async" suffix. `mapView.RemoveExploratoryAnalysis()` and `mapView.AddExploratoryAnalysis()` are now `mapView.RemoveExploratoryAnalysisAsync()` and `mapView.AddExploratoryAnalysisAsync()` respectively.
-->
3.x では、`ArcGIS.Desktop.Mapping.ExploratoryAnalysis` と対話する MapView メソッドに「Async」 接尾辞が付きました。`mapView.RemoveExploratoryAnalysis()` と `mapView.AddExploratoryAnalysis()` は、それぞれ `mapView.RemoveExploratoryAnalysisAsync()` と `mapView.AddExploratoryAnalysisAsync()` になりました。


<!--
At 3.x, there are changes to the XML persistence model in use with `CIMGenericView` and implementations of map pane impersonation using custom map pane view models that derive from `TOCMapPaneProviderPane`, [topic 16597](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16597.html). Custom map panes and impersonation map panes are persisted as `CIMGenericView`, [topic 1481](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1481.html), in the .aprx. Consult the [Custom CIMGenericView and ViewXML](#custom-cimgenericview-and-viewxml) section of this document for the relevant changes.
-->
3.x では、`CIMGenericView` で使用される XML 永続性モデルに変更があり、`TOCMapPaneProviderPane` から派生したカスタム マップ ペイン ビュー モデルを使用したマップ ペイン偽装の実装があります, [topic 16597](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16597.html)。カスタム マップ ペインと偽装マップ ペインは、[topic 1481](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1481.html) の `CIMGenericView` として永続化されます。.aprx に関連する変更については、このドキュメントの [カスタム CIMGenericView と ViewXML](#カスタム-CIMGenericView-と-ViewXML) セクションを参照してください。

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.TaskAssistant.dll

<!--
At 3.x, `TaskAssistantModule` is now **internal**. Methods previously accessed off TaskAssistantModule at 2.x should be accessed off the new [TaskAssistantFactory](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77021.html) class at 3.x.
-->
3.x では、`TaskAssistantModule` は **内部** になりました。2.x で TaskAssistantModule からアクセスしていたメソッドは、3.x で新しい [TaskAssistantFactory](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic77021.html) クラスからアクセスする必要があります。

<!--
Examples follow:
-->
例は次のとおりです。

```cs
 //At 2.x
 //Access to tasks and task items via TaskAssistantModule
 var taskItem = Project.Current.GetItems<TaskProjectItem>().FirstOrDefault();
 //open a project task item
 await TaskAssistantModule.OpenTaskItemAsync(taskItem.TaskItemGuid);

 //Get task item information
 string taskFile = @"c:\Tasks\Get Started.esriTasks";
 var taskItemInfo = await TaskAssistantModule.GetTaskItemInfoAsync(taskFile);

 // find the first task in the task item
 var taskInfo = taskItemInfo.GetTasks().FirstOrDefault();
 //open the task
 await TaskAssistantModule.OpenTaskAsync(taskFile, taskInfo.Guid);

 //export
 await TaskAssistantModule.ExportTaskAsync(taskItem.TaskItemGuid, @"c:\temp");//also ImportTaskAsync
 ...
 //Close it and remove from project
 TaskAssistantModule.CloseTaskAsync(taskItem.TaskItemGuid);


 //At 3.x
 //use TaskAssistantFactory
 var taskItem = Project.Current.GetItems<TaskProjectItem>().FirstOrDefault();
 //open a project task item
 await TaskAssistantFactory.Instance.OpenTaskItemAsync(taskItem.TaskItemGuid);

 //Get task item information
 string taskFile = @"c:\Tasks\Get Started.esriTasks";
 var taskItemInfo = await TaskAssistantFactory.Instance.GetTaskItemInfoAsync(taskFile);

 // find the first task in the task item
 var taskInfo = taskItemInfo.GetTasks().FirstOrDefault();
 //open the task - notice -OpenTaskFileAsync-
 await TaskAssistantFactory.Instance.OpenTaskFileAsync(taskFile, taskInfo.Guid);

 //export - ExportTaskItemAsync
 await TaskAssistantFactory.Instance.ExportTaskItemAsync(taskItem.TaskItemGuid, @"c:\temp");
 //also ImportTaskFileAsync ...
 ...
 //Close it and remove from project - notice -CloseTaskItemAsync
 TaskAssistantFactory.Instance.CloseTaskItemAsync(taskItem.TaskItemGuid);

```

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。

### ArcGIS.Desktop.Workflow.dll

<!--
Consult [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) in the API reference for the complete list of API changes at 3.0.
-->
3.0 の API の変更の完全なリストについては、API リファレンスの [What's New](https://pro.arcgis.com/en/pro-app/3.0/sdk/api-reference/topic15120.html) を参照してください。


<!--
## CIM Persistence
-->
## CIM の永続性

<!--
At 3.x, xml serialization methods for CIM objects **have been removed**. Add-ins, at 2.x, using XML serialization and deserialization via the `cimObject.ToXml()` and `CIMObject.FromXml()` method pair will need to switch to using JSON at 3.x. The switch in the CIM persistence model to json provides for a more compact serialization format reducing the size of the Pro .aprx and is faster than xml when it comes to serialize/deserialize performance
-->
3.x では、CIM オブジェクトの xml シリアライズ メソッドは **削除されました**。`cimObject.ToXml()` と `CIMObject.FromXml()` メソッドのペアを介して XML シリアライゼーションとデシリアライゼーションを使用する 2.x のアドインは、3.x で JSON を使用するように切り替える必要があります。CIM 永続性モデルの json への切り替えにより、よりコンパクトなシリアル化形式が提供され、Pro の .aprx のサイズが縮小され、シリアライズ/デシリアライズのパフォーマンスに関しては xml よりも高速になります。

<!--
To persist (or serialize) CIM objects at 3.x developers should now use the overridden `cimObject.ToJson()` instance method, [topic 24486](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24486.html), on the relevant derived CIM class. To deserialize CIM json, add-ins should use the static derived `CIMObject.FromJson(json_string)` class method, [topic 74865](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74867.html) (on the relevant CIM class).
-->
3.x で CIM オブジェクトを永続化 (またはシリアライズ) するには、開発者は関連する派生 CIM クラスについてオーバーライドされた `cimObject.ToJson()` インスタンスのメソッド [topic 24486](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24486.html) を使用する必要があります。CIM json をデシリアライズするには、アドインは静的な `CIMObject.FromJson(json_string)` 派生クラスのメソッド [topic 74867](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74867.html)(関連する CIM クラスで) を使用する必要があります。

<!--
Below is an example of CIM persistence at 3.x using json:
-->
以下は、json を使用した 3.x での CIM 永続性の例です。

```cs
 //assume we have a feature layer ....
 var map = MapView.Active.Map;
 var fl = map.GetLayersAsFlattenedList().OfType<FeatureLayer>().First();
			
 QueuedTask.Run(() => {
    //get a cim definition to be serialized - eg the renderer definition
    var simple_renderer = fl.GetRenderer() as CIMSimpleRenderer;

    //To persist serialized state at 3.x, use json
    var renderer_json = original_object.ToJson();//No ToXml() at 3.x
    
    //deserialize json to get back to original object
    var simple_renderer2 = CIMSimpleRenderer.FromJson(renderer_json);//No FromXml() at 3.x

     //Apply to the layer
    fl.SetRenderer(original_object2);
    ...
```

<!--
Geometry instance serialization to/and from xml at 3.x is still supported.
-->
3.x での xml との間の Geometry インスタンスのシリアライゼーションは引き続きサポートされています。

<!--
### Converting CIM XML Previously Persisted at 2.x
-->
### 2.x 以前で保持されていた CIM XML の変換

<!--
Addins using persisted xml CIM strings previously stored in files, custom databases, or other storage locations that were serialized at **2.x**, should use the `ArcGIS.Core.CIM.XmlUtils.UpgradeAndDeserializeCIMObject(xml)` method, [topic 75062](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75062.html), to do a one-way conversion of the persisted 2.x CIM object to a 3.x compliant object. `UpgradeAndDeserializeCIMObject` will do both the necessary deserialization from xml as well as any necessary upgrade conversion of the persisted CIM object to its proper 3.x version. 
-->
ファイル、カスタム データベース、または他のストレージに保存された、**2.x** でシリアライズされた永続化 xml の CIM 文字列を使用するアドインは、[topic 75062](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic75062.html) の `ArcGIS.Core.CIM.XmlUtils.UpgradeAndDeserializeCIMObject(xml)` メソッドを使用して、永続化された 2.x の CIM オブジェクトを 3.x 準拠のオブジェクトに一方的に転換することが推奨されています。`UpgradeAndDeserializeCIMObject` は、必要な xml からのデシリアライゼーションと、必要なアップグレード変換の両方を行い、CIM オブジェクトを適切な 3.x バージョンにアップグレードします。

<!--
Note: there is no backwards compatibility meaning 2.x CIM xml converted to a 3.x CIM object cannot be back-ported to its original 2.x format. Deserialization and upgrade to 3.x is one-way.
-->
注: 後方互換性はありません。つまり、3.0 の CIM オブジェクトに変換された 2.x の CIM xml は、元の 2.x 形式にバックポートできません。デシリアライゼーションと 3.0 へのアップグレードは一方向です。

<!--
The following example shows how to use `UpgradeAndDeserializeCIMObject` to deserialize and upgrade 2.x CIM xml:
-->
次の例は、`UpgradeAndDeserializeCIMObject` を使用して 2.x の CIM xml をデシリアライズおよびアップグレードする方法を示しています。

```cs
using ArcGIS.Core.CIM;
...

 //assume we have a feature layer ....
 var map = MapView.Active.Map;
 var fl = map.GetLayersAsFlattenedList().OfType<FeatureLayer>().First();
			
 QueuedTask.Run(() => {
    //2.x CIM xml retrieved from a file, proprietary database, etc.
    var simple_renderer_xml = ... ;
    
    //use XmlUtils.UpgradeAndDeserializeCIMObject(xml) to hydrate the CIM object 
    //at 3.x from 2.x xml - it will do a one-way conversion and upgrade to a 3.x CIMObject
    //No CIMObject.FromXml() at 3.x
    var simple_renderer = (CIMSimpleRenderer)XmlUtils.UpgradeAndDeserializeCIMObject(simple_renderer_xml);

    //Apply to the layer
    fl.SetRenderer(simple_renderer);

    //TODO - change renderer properties, etc. 
    ...
    //persist renderer in json to save back in proprietary database, file on disk, etc.
    var renderer_json = fl.GetRenderer().ToJson();
    //From this point on, add-in uses json for CIM persistence workflows
```

<!--
### Custom CIMGenericView and ViewXML
-->
### カスタム CIMGenericView と ViewXML

<!--
At 3.x, the `view.ViewXML` string property has been removed. At 2.x add-ins could persist custom view state into the `view.ViewXML` property (as well as a `view.ViewProperties` dictionary). . Custom views must switch to using the CIMGenericView `view.ViewProperties` [dictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1490.html) to persist custom content at 3.x. Custom content written into the ViewProperties dictionary can be persisted into the aprx whenever the project is saved. Persistence is implemented via a callback to the overridden `public override CIMView ViewState` property, [topic 9234](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9234.html), on the view's view model (all custom view view models derive from the `ArcGIS.Desktop.Core.ViewStatePane` base class). Note: By default `view.ViewProperties` is **null**. Instantiate as needed before use.
-->
3.x では、`view.ViewXML` 文字列プロパティは削除されました。2.x では、アドインはカスタム ビューの状態を `view.ViewXML` プロパティ (および `view.ViewProperties` ディクショナリ) に保存することができました。カスタム ビューは、3.x でカスタム コンテンツを保持するために、CIMGenericView の `view.ViewProperties` [dictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1490.html) を使用するように変更する必要があります。ViewProperties ディクショナリに書き込まれたカスタム コンテンツは、プロジェクトが保存されるたびに、aprxに永続化されます。永続化は、ビューのモデル (すべてのカスタム ビュー モデルは `ArcGIS.Desktop.Core.ViewStatePane` ベース クラスから派生します) のオーバーライドされた `public override CIMView ViewState` プロパティ, [topic 9234](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9234.html) へのコールバックを通じて実装されます。注意: デフォルトでは、`view.ViewProperties`は **null** です。使用する前に、必要に応じてインスタンス化してください。

<!--
Examples follow:
-->
例は次のとおりです。

<!--
Change all occurences of `view.ViewXML` to CIMGenericView `view.ViewProperties[...]` (with an appropriate key) in your custom views:
-->
カスタム ビューで、すべての `view.ViewXML` を CIMGenericView `view.ViewProperties[...]` (適切なキーを使用) に変更します。

```cs
 //At 2.x
 view.ViewXML = new XDocument(new XElement("Root",
               new XElement("custom", "custom value"))).ToString(
                                                    SaveOptions.DisableFormatting);

 //At 3.x
 //Use CIMGenericView ViewProperties Dictionary
 if (view.ViewProperties == null)
   view.ViewProperties = new Dictionary<string, object>();
 view.ViewProperties["My_Custom_Content"] = "Custom content -xml or otherwise";

```

<!--
In this example, a custom view was using `view.ViewXML` in an (internal) static "factory" Create method that is now replaced with the `view.ViewProperties` dictionary:
-->
この例では、カスタム ビューは (内部の) 静的な "factory" Create メソッドで `view.ViewXML` を使用していましたが、現在は `view.ViewProperties` ディクショナリに置き換えられています。

```cs

 internal class CustomPaneViewModel : ViewStatePane, IContentsProvider, IContentsControl {
   private const string _viewPaneID = "....";
   ...
   public CustomPaneViewModel(CIMView view) : base(view) {
     ...
   /// <summary>
   /// Create a new instance of the pane.
   /// </summary>
   internal static CustomPaneViewModel Create() {
      var view = new CIMGenericView();
      view.ViewType = _viewPaneID;
      //At 2.x
      // view.ViewXML = 
      //   "<Root><LastChanged>" + DateTime.Now.ToString("HH:mm:ss tt") + "</LastChanged></Root>";

      //At 3.x, Use ViewProperties
      view.ViewProperties = new Dictionary<string, object>();
      view.ViewProperties["LastChanged"] = DateTime.Now.ToString("HH:mm:ss tt");

      return FrameworkApplication.Panes.Create(
          _viewPaneID, new object[] { view }) as CustomPaneViewModel;
  }
  ...

 /// <summary>
 /// Button implementation to create a new instance of the pane and activate it.
 /// </summary>
 internal class CustomPane_OpenButton : Button {
   protected override void OnClick() {
     CustomPaneViewModel.Create();
   }
 }

```

<!--
In this example, a custom view has switched to using ViewProperties in its ViewState property callback (accessed when the project is being saved). The content written into `view.ViewProperties` will be peristed in the aprx:
-->
この例では、カスタム ビューは ViewState プロパティのコールバック (プロジェクトの保存時にアクセス) で ViewProperties を使用するように切り替えられています。`view.ViewProperties` に書き込まれたコンテンツは aprx に保存されます:

```cs
internal class AcmeCustomMapPaneViewModel : TOCMapPaneProviderPane {
  private const string _viewPaneID = "....";
  private string _customValue = "....";
  ...

  /// <summary>
  /// Must be overridden in child classes used to persist the state of the view to the CIM.
  /// </summary>
  public override CIMView ViewState {
      get {
        //If we are here, the project is being saved
        _cimView.InstanceID = (int)InstanceID;
       //At 2.x
       // _cimView.ViewXML = 
       //   "<Root><LastChanged>" + DateTime.Now.ToString("HH:mm:ss tt") + "</LastChanged></Root>";

       //At 3.x, Use ViewProperties
       if (((CIMGenericView)_cimView).ViewProperties == null)
          ((CIMGenericView)_cimView).ViewProperties = new Dictionary<string, object>();

       ((CIMGenericView)_cimView).ViewProperties["LastChanged"] = DateTime.Now.ToString("HH:mm:ss tt");

       //Store anything else that the custom view requires
       //Note: this code works at 2.x as well
       ((CIMGenericView)_cimView).ViewProperties["foo"] = "bar";
       ((CIMGenericView)_cimView).ViewProperties["custom"] = _customValue;
       //can also include serialized content
       ((CIMGenericView)_cimView).ViewProperties["self"] = _cimView.ToJson();
       //etc
       return _cimView;
    }

```

<!--
If a 2.x project is being opened with custom view state **_previously persisted_** in the `view.ViewXML`, it can be retrieved from the `view.ViewProperties` dictionary using the reserved key "ViewXML" (assuming that the custom view add-in has been migrated to 3.x). Note: Custom views at 2.x, migrated to 3.x, that were already using the `view.ViewProperties` dictionary (rather than `view.ViewXML`) do not need to make any changes (beyond whatever other changes are needed for migration).
-->
2.x プロジェクトが `view.ViewXML` でカスタム ビュー ステート **_以前に永続化された_** で開かれている場合、予約済みのキー「ViewXML」を使用して `view.ViewProperties` ディクショナリーから取得できます (カスタム ビュー アドインは 3.x に移行されました)。注: 3.x に移行された 2.x のカスタム ビューは、既に (view.ViewXML ではなく) view.ViewProperties ディクショナリーを使用していましたが、変更を行う必要はありません (移行に必要なその他の変更以外)。

<!--
This example illustrates a "before and after" implementation of a custom view using `view.ViewXML` at 2.x and switching to use of `view.ViewProperties["ViewXML"]` at 3.x. Notice how the 3.x version of the custom view checks for the presence of `view.ViewProperties["ViewXML"]`. 
-->
この例は、2.x で `view.ViewXML` を使用し、3.x で `view.ViewProperties["ViewXML"]` の使用に切り替えるカスタム ビューの「前後」の実装を示しています。カスタム ビューの 3.x バージョンが、`view.ViewProperties["ViewXML"]` の存在をチェックする方法に注目してください。

<!--
Recall, a `view.ViewProperties["ViewXML"]` value will be added to the view.ViewProperties dictionary **_if_** a 2.x aprx is being opened in 3.x **_and_** it contains custom view content (for your view) previously persisted via the `view.ViewXML` property.
-->
2.x の aprx を 3.x で開いたときに、以前に `view.ViewXML` プロパティで保持した (あなたのビューの) カスタム ビュー コンテンツが含まれていると、`view.ViewProperties["ViewXML"]` 値がビュー プロパティのディクショナリーに追加されることを覚えていてください。

```cs

//At 3.x. view.ViewXML has been removed. Use view.ViewProperties for persistence
internal class AcmeCustomMapPaneViewModel : TOCMapPaneProviderPane {
  private const string _viewPaneID = "....";
  private string _lastChangeToProperties = "";
  private string _customContent = "";
  private string _bar = "";
  /// <summary>
  /// Must be overridden in child classes used to persist the state of the view to the CIM.
  /// </summary>
  public override CIMView ViewState {
      get {
        //If we are here, the project is being saved
        _cimView.InstanceID = (int)InstanceID;

         //At 3.x - use view.ViewProperties. There is no ViewXML
        _lastChangeToProperties = DateTime.Now.ToString("HH:mm:ss tt");

        if (((CIMGenericView)_cimView).ViewProperties == null)
          ((CIMGenericView)_cimView).ViewProperties = new Dictionary<string, object>();

        ((CIMGenericView)_cimView).ViewProperties["LastChanged"] = 
                                      _lastChangeToProperties ;
        ((CIMGenericView)_cimView).ViewProperties["foo"] = _bar;
        ((CIMGenericView)_cimView).ViewProperties["custom"] = _customValue;
        //can also include serialized content
        ((CIMGenericView)_cimView).ViewProperties["self"] = _cimView.ToJson();
        //etc
        return _cimView;
      }
    }
 
 //read in any of our previously persisted state/content
 protected async override Task InitializeAsync() {
   if (((CIMGenericView)_cimView).ViewProperties == null)
        return;

   var uri = ((CIMGenericView)_cimView).ViewProperties["MAPURI"] as string;

   //use ViewProperties same as in 2.x
   if (((CIMGenericView)_cimView).ViewProperties.ContainsKey("LastChanged"))
     _lastSave = ((CIMGenericView)_cimView).ViewProperties["LastChanged"] as string;

   if (((CIMGenericView)_cimView).ViewProperties.ContainsKey("foo"))
     _bar = ((CIMGenericView)_cimView).ViewProperties["foo"] as string;

   if (((CIMGenericView)_cimView).ViewProperties.ContainsKey("custom"))
     ... etc, etc,...

   //Now check if this a 2.x project being opened in 3.0 that had previously used view.ViewXML.... 
   //If so, at 3.x, it will have a "special" "ViewXML" key that will have been added to the
   //ViewProperties containing the legacy content...
   //...
   if (((CIMGenericView)_cimView).ViewProperties.ContainsKey("ViewXML")) { //Legacy content
       var previous_custom_content = ((CIMGenericView)_cimView).ViewProperties["ViewXML"] as string;
       //TODO Process the custom content that was persisted at 2.x
       
       string customContentFromViewXML = .... ;
       //Ok to delete "ViewXML" once its been read (but not required)
       ((CIMGenericView)_cimView).ViewProperties.Remove("ViewXML");
    }

```

<!--
Once 2.x content has been read from `ViewProperties["ViewXML"]`, the key can be safely removed if desired.
-->
`ViewProperties["ViewXML"]` から 2.x コンテンツが読み取られると、必要に応じてキーを安全に削除できます。

<!--
### Map, Layout, and Layer Files and Packages
-->
### マップ、レイアウト、およびレイヤー ファイルとパッケージ

<!--
Map, Layout, and Layer (.mapx, .pagx, .lyrx) and packages (.mpkx, .lpkx), created at 2.x, can be used with the public API at 3.0 **with no changes**. They will automatically be converted to 3.0 format when they are consumed by the API. 
-->
2.x で作成されたマップ、レイアウト、レイヤー (.mapx、.pagx、.lyrx) およびパッケージ (.mpkx、.lpkx) は、3.0 のパブリック API で **変更なし** で使用できます。API によって消費されると、自動的に 3.0 形式に変換されます。

<!--
For example:
-->
例えば：

```cs
 //At 3.x, consume 2.x files and packages in the public API
 QueuedTask.Run(()=> {
    //Create a map using a 2.x map file or package
    var mapx_path = @"E:\Data\SDK\Migration\Crimes_Map_29.mapx";//or package
    MapFactory.Instance.CreateMap(new Uri(mapx_path));

    //Create a layout using a 2.x layout file
    var lytx_path = @"E:\Data\SDK\Migration\Crimes_Layout_29.pagx";
    var lytx_item = ItemFactory.Instance.Create(lytx_path) as IProjectMultiItem;
    Project.Current.ImportItem(lytx_item, false, true);
 });

```

<!--
In this example, the add-in is reading in a 2.x layer file, or layer package, that is being used to create a new layer via the `FeatureLayerCreationParams` class, [topic 26495](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26495.html):
-->
この例では、アドインは 2.x のレイヤー ファイル、またはレイヤー パッケージを読み込み、`FeatureLayerCreationParams`クラスを通して新しいレイヤーを作成するために使用されています[topic 26495](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26495.html):

```cs
  var map = MapView.Active.Map;

  QueuedTask.Run(() => {
    //Use 2.x Layer files (.lyrx) or packages (.lpkx) at 3.x
    var layer_file_29 = @"E:\Data\SDK\Migration\Crimes_29.lyrx";//or .lpkx

    var fl_params = new FeatureLayerCreationParams(new Uri(layer_file_29)) {
      IsVisible = true,
      Name = "From_Layer_File",
      MapMemberPosition = MapMemberPosition.AddToTop
    };

    //Create the new layer. 
    //2.x file/package is automatically converted to 3.x
    LayerFactory.Instance.CreateLayer<FeatureLayer>(fl_params, map);
    ...
```

<!--
In the last example, an add-in is using a 2.x layer file to create a `LayerDocument`, [topic 26521](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26521.html). The LayerDocument is being used to customize the symbology of the resulting layer.
-->
最後の例では、アドインが 2.x のレイヤー ファイルを使って `LayerDocument`, [topic 26521](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26521.html) を作成しています。`LayerDocument` は、結果として得られるレイヤーのシンボルをカスタマイズするために使用されています。

```cs
  var map = MapView.Active.Map;

  QueuedTask.Run(() => {
    //Use 2.x Layer files (.lyrx) with LayerDocument class at 3.x
    //Note: LayerDocument class does not support use with .lpkx files
    var layer_file_29 = @"E:\Data\SDK\Migration\Crimes_29.lyrx";

   //Create the 3.x layer document with the 2.x layer file
   //The 2.x layer file is automatically converted
   var layerDoc = new LayerDocument(layer_file_29);

   //Get the CIMLayerDocument from the layer document and
   //customize the layer doc properties - eg visibility and renderer
   var cimLayerDoc = layerDoc.GetCIMLayerDocument();

   var layerDefinitions = cimLayerDoc.LayerDefinitions;
   var layerDef = layerDefinitions[0] as CIMFeatureLayer;
   layerDef.Visibility = false;
   layerDef.Renderer = new CIMSimpleRenderer() {
      Symbol = SymbolFactory.Instance.ConstructPointSymbol(
                   CIMColor.CreateRGBColor(200, 0, 200)).MakeSymbolReference()
   };

  //Use the modified CIM layerdoc to create a layer and add it to the map
  var fl_params = new FeatureLayerCreationParams(cimLayerDoc);
  LayerFactory.Instance.CreateLayer<FeatureLayer>(fl_params2, map);
  ...
```

<!--
### Map, Layout, and Layer URIs
-->
### マップ、レイアウト、レイヤーの URI

<!--
The URI format on Map, Layout, and Layer models at 3.x has changed from the general format of `CIMPATH=map/<object identifier or name>.xml` for maps and layers and `CIMPATH=layout/<object identifier or name>.xml` for layouts to `CIMPATH=map/<object identifier or name>.json` and `CIMPATH=layout/<object identifier or name>.json` respectively. Notice the change in suffix from ".xml" at 2.x to ".json" at 3.x. Add-in code that consumes or references a URI will not need to change unless it was depending on the URI string suffix of ".xml" directly for some reason.
-->
3.x でのマップ、レイアウト、およびレイヤー モデルの URI 形式は、マップおよびレイヤーの一般的な形式である `CIMPATH=map/<オブジェクト識別子または名前>.xml` および `CIMPATH=layout/<オブジェクト識別子または名前>.xml` から、それぞれ `CIMPATH=map/<オブジェクト識別子または名前>.json` および `CIMPATH=layout/<オブジェクト識別子または名前>.json` に変更されました。接尾辞が 2.x の ".xml" から 3.x の ".json" に変更されていることに注意してください。何らかの理由で「.xml」の URI 文字列の接尾辞に直接依存していない限り、URI を使用または参照するアドイン コードを変更する必要はありません。


<!--
## Additional Migration Notes
-->
## 追加の移行に関する注意事項

<!--
There are a number of different implementation patterns and content types that can be implemented, or in use, within 2.x addins. Migration considerations for these patterns are further discussed in this section.
-->
2.x アドイン内で実装または使用できるさまざまな実装パターンとコンテンツ タイプが多数あります。これらのパターンの移行に関する考慮事項については、このセクションで詳しく説明します。

<!--
### Custom Project Properties
-->
### カスタム プロジェクト プロパティ

<!--
Addins can store custom properties within ArcGIS Pro .aprx project files. Custom properties are accessed when the specific project containing the custom properties is opened _and_ the add-in that persisted the custom project properties has been loaded. To access custom project properties, as long as the add-in has been [migrated to 3.x](#migrating-to-pro-30) no further action is required. When a 2.x project file is opened in 3.x, it will also include any custom add-in properties. Saving the project file (to 3.x) will persist the custom project properties into the 3.x version (of the aprx).
-->
アドインは、ArcGIS Pro の .aprx プロジェクト ファイル内にカスタム プロパティを格納できます。カスタム プロパティは、カスタム プロパティを含む特定のプロジェクトが開かれ、カスタム プロジェクト プロパティを永続化するアドインが読み込まれたときにアクセスされます。カスタム プロジェクト プロパティにアクセスするには、アドインが [3.x に移行](#migrating-to-pro-30) されている限り、それ以上の操作は必要ありません。2.x プロジェクト ファイルを 3.x で開くと、カスタム アドイン プロパティも含まれます。プロジェクト ファイルを (3.x に) 保存すると、カスタム プロジェクト プロパティが (aprx の) 3.x バージョンに保持されます。

<!--
For more information on custom project properties, refer to [ProGuide, Custom Settings](ProGuide-Custom-settings)
-->
カスタム プロジェクト プロパティの詳細については、[ProGuide, Custom Settings](ProGuide-Custom-settings) を参照してください。

<!--
### Custom Application Properties
-->
### カスタム アプリケーション プロパティ

<!--
Addins can store custom properties within the application user.config file. These are accessed via the Microsoft auto-generated Settings class, (derived from `System.Configuration.ApplicationSettingsBase`). To migrate your custom application properties to the ArcGIS Pro 3.x user.config, add-in developers must:
-->
アドインは、アプリケーションの user.config ファイル内にカスタム プロパティを格納できます。これらは、Microsoft の自動生成された設定クラス (`System.Configuration.ApplicationSettingsBase` から派生) を介してアクセスされます。カスタム アプリケーション プロパティを ArcGIS Pro 3.x user.config に移行するには、アドイン開発者は次のことを行う必要があります。

 <!--
 * Migrate the add-in [to 3.x](#migrating-to-pro-30)
 * Define a boolean property in your add-in custom settings called **UpgradeNeeded** with a default value if **true**.
-->
 * アドインを [3.x に](#migrating-to-pro-30) 移行する。
 * アドインのカスタム設定で **UpgradeNeeded** というブール値のプロパティを定義し、既定値を **true** に設定します。

<!--
The name of the boolean property is arbitrary, but the usual convention is to call it **UpgradeNeeded**. In your derived settings class constructor, check the value of the UpgradeNeeded property. If it is true, call the base class [Upgrade](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.applicationsettingsbase.upgrade?redirectedfrom=MSDN&view=dotnet-plat-ext-6.0#System_Configuration_ApplicationSettingsBase_Upgrade) method which will migrate your custom settings into the Pro 3.x user.config. The code in your settings file constructor should be similar to:
-->
ブール型プロパティの名前は任意ですが、通常は **UpgradeNeeded** と呼びます。派生の設定クラス コンストラクターで、UpgradeNeeded プロパティの値を確認します。true の場合は、基本クラスの [Upgrade](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.applicationsettingsbase.upgrade?redirectedfrom=MSDN&view=dotnet-plat-ext-6.0#System_Configuration_ApplicationSettingsBase_Upgrade) メソッドをを呼び出して、カスタム設定を Pro 3.x user.config に移行します。設定ファイル コンストラクターのコードは次のようになります。

```cs
public Settings() {
   if (UpgradeRequired) {
      UpgradeRequired = false;//store a value of false in the user.config
      Save();//save the settings
      Upgrade();//base class Upgrade - this does the migration
   }
 }
```

<!--
The procedure is further detailed in [ProGuide Custom Settings](ProGuide-Custom-settings#step-7-optional-persist-application-settings-across-multiple-pro-versions). The procedure is also detailed in this [stack overflow post](https://stackoverflow.com/questions/534261/how-do-you-keep-user-config-settings-across-different-assembly-versions-in-net).
-->
手順については、[ProGuide Custom Settings](ProGuide-Custom-settings#step-7-optional-persist-application-settings-across-multiple-pro-versions) で詳しく説明しています。手順は、この [stack overflow の投稿](https://stackoverflow.com/questions/534261/how-do-you-keep-user-config-settings-across-different-assembly-versions-in-net) でも詳しく説明されています。

<!--
### Embedded Python Toolbox
-->
### 組み込み Python ツールボックス

<!--
The [add-in migration tool](#migrating-to-pro-30) will migrate the add-in as well as the custom toolbox content to 3.x. No further action is required. However, as previously mentioned [earlier](#addincontent) in this document, the special content tag "[AddinContent](#addincontent)" is no longer supported at 3.x. The migration tool converts all of the toolbox content previously marked as AddinContent at 2.x to the built-in type "Content" (see below). The built-in Content type behaves in exactly the same way as did AddinContent. 
-->
[アドイン移行ツール](#migrating-to-pro-30) は、アドインとカスタム ツールボックスのコンテンツを 3.x に移行します。これ以上のアクションは必要ありません。ただし、このドキュメントで [前に](#addincontent) 述べたように、特別なコンテンツ タグ "[AddinContent](#addincontent)" は 3.x でサポートされなくなりました。移行ツールは、以前に 2.x で AddinContent としてマークされていたすべてのツールボックス コンテンツを組み込みタイプの「Content」に変換します (以下を参照)。 組み込みのコンテンツ タイプは、AddinContent とまったく同じように動作します。

<!--
![toolbox-after.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/toolbox-after.png "Converted Python Toolbox")
-->
![toolbox-after.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/toolbox-after.png "変換された Python ツールボックス")

<!--
Run the toolbox add-in.
-->
ツールボックス アドインを実行します。

<!--
![toolbox-running-3.0.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/toolbox-running-3.0.png "Run the Python Toolbox")
-->
![toolbox-running-3.0.png](https://Esri.github.io/arcgis-pro-sdk/images/Migration/toolbox-running-3.0.png "Python ツールボックスを実行する")

<!--
Open the converted .csproj or .vbproj, to view the changed the toolbox content types:
-->
変換された .csproj または .vbproj を開き、ツールボックスのコンテンツ タイプが変更されていることを確認します。

```xml

<!-- Before migration-->
<ItemGroup>
    <AddInContent Include="Toolboxes\arcpy\DeepThought.py" />
    <AddInContent Include="Toolboxes\toolboxes\answer.py" />
    <AddInContent Include="Toolboxes\toolboxes\sixbynine.py" />
    <AddInContent Include="Toolboxes\help\gp\Answer_deepthought.xml" />
    <AddInContent Include="Toolboxes\help\gp\deepthought_toolbox.xml" />
    <AddInContent Include="Toolboxes\help\gp\messages\messages.xml" />
    <AddInContent Include="Toolboxes\help\gp\toolboxes\DeepThought.xml" />
    <AddInContent Include="Toolboxes\toolboxes\DeepThought.tbx" />
  </ItemGroup>

<!-- After migration-->
<ItemGroup>
    <Content Include="Toolboxes\arcpy\DeepThought.py" />
    <Content Include="Toolboxes\toolboxes\answer.py" />
    <Content Include="Toolboxes\toolboxes\sixbynine.py" />
    <Content Include="Toolboxes\help\gp\Answer_deepthought.xml" />
    <Content Include="Toolboxes\help\gp\deepthought_toolbox.xml" />
    <Content Include="Toolboxes\help\gp\messages\messages.xml" />
    <Content Include="Toolboxes\help\gp\toolboxes\DeepThought.xml" />
    <Content Include="Toolboxes\toolboxes\DeepThought.tbx" />
  </ItemGroup>

```

<!--
Consult the [ProGuide Content and Image Resources, Python Toolboxes](ProGuide-content-and-image-resources#embedding-toolboxes) for more information on custom content, embedding python toolboxes.
-->
カスタム コンテンツ、Python ツールボックスの埋め込みについては、[ProGuide Content and Image Resources, Python Toolboxes](ProGuide-content-and-image-resources#embedding-toolboxes) を参照してください。

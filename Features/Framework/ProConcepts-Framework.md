<!--
ArcGIS Pro is a highly configurable and extensible application. All software modifications and enhancements are achieved using add-ins. The add-in model provides a declaratively-based framework for creating a collection of customizations conveniently packaged in a single compressed file. Add-ins are easily shared, as they do not require installation programs or registration; add-ins are added to a system by simply copying them to a well-known folder and removed by deleting them from this folder. Add-ins can also be shared between users within an organization using a centralized network share.  

Add-ins are authored using .NET along with Esri’s Desktop Application Markup Language (DAML). The DAML (an XML language created by Esri) describes the customizations; the .NET classes provide the custom behavior. The ArcGIS Pro software development kit (SDK) includes an Add-In Wizard that integrates with Microsoft Visual Studio to simplify development.  
-->

ArcGIS Pro は、高度に構成可能で拡張可能なアプリケーションです。すべてのソフトウェアの変更と拡張は、アドインを使用して実現されます。アドイン モデルは、単一の圧縮ファイルに便利にパッケージ化されたカスタマイズのコレクションを作成するための宣言ベースのフレームワークを提供します。アドインは、インストール プログラムや登録を必要としないため、簡単に共有できます。アドインは、既知のフォルダーにコピーするだけでシステムに追加され、このフォルダーから削除することで削除されます。アドインは、一元化されたネットワーク共有を使用して、組織内のユーザー間で共有することもできます。

アドインは、.NET と Esri のデスクトップ アプリケーション マークアップ言語（DAML）を使用して作成されます。DAML（Esri によって作成された XML 言語）はカスタマイズを記述します。.NET クラスはカスタム動作を提供します。ArcGIS Pro ソフトウェア開発キット（SDK）には、Microsoft Visual Studio と統合して開発を簡素化するアドイン ウィザードが含まれています。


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
-->
**トピック**

<!--
* [Add-in extensibility points](#add-in-extensibility-points)
* [Configurations](#configurations)
* [Plugin Datasource](#plugin-datasource)
* [Local vs Shared Addins](#local-vs-shared-addins)
* [Loading 3rd Party Assembly References](#loading-3rd-party-assembly-references)
* [Side by Side Loading to Resolve Addin Dependencies](#side-by-side-loading-to-resolve-addin-dependencies)
* [Display End user license agreement, EULA, with Addin installation](#display-end-user-license-agreement-eula-with-addin-installation)
* [Introduction to DAML (Desktop Application Markup Language)](#introduction-to-daml-desktop-application-markup-language)
  * [Module Plug-in](#module-plug-in)
  * [Modules](#modules)
    * [Declaring Modules in DAML](#declaring-modules-in-daml)
    * [Delegate Commands](#delegate-commands)
    * [Configurable Extensions](#configurable-extensions)
    * [JIT Loading](#jit-loading)
  * [Conditions and State](#conditions-and-state)
    * [Declaring State and Condition](#declaring-state-and-condition)
    * [State Activation](#state-activation)
    * [Implicit and Explicit State](#implicit-and-explicit-state)
    * [Locality of State](#locality-of-state)
  * [Component Categories](#component-categories)
    * [categoryRefID](#categoryrefid)
    * [insertComponent](#insertcomponent)
    * [Custom Categories](#custom-categories)
* [DAML Elements](#daml-elements)
  * [Backstage](#backstage)
  * [Container controls](#container-controls)
    * [Gallery](#gallery)
    * [Menu](#menu)
      * [Context menu](#context-menu)
        * [Context Menu Item Keytip Access](#context-menu-item-keytip-access)
      * [Retrieving Context](#retrieving-context)
    * [Palette (button and tool)](#palette-button-and-tool)
    * [Split button](#split-button)
  * [Controls](#controls)
    * [Overview](#overview)
      * [Extended Captions](#extended-captions)
    * [Button](#button)
    * [Check box](#check-box)
    * [Combo box](#combo-box)
    * [Custom control](#custom-control)
    * [Dynamic menu](#dynamic-menu)
    * [Edit box](#edit-box)
    * [Label Control](#labelcontrol)
    * [Spinner](#spinner)
    * [Tool](#tool)
  * [Dock pane](#dock-pane)
  * [Pane](#pane)
    * [Pane Captions with Count](#pane-captions-with-count)
  * [Property sheet and page](#property-sheet-and-page)
  * [Tab and group](#tab-and-group)
    * [Tab conditions](#tab-conditions)
    * [Subgroups](#subgroups)
    * [Scaling controls using sizePriorities](#scaling-controls-using-sizepriorities)
  * [Toolbar](#toolbar)
  * [Custom Toolbar](#custom-toolbar)
* [Command search](#command-search)
   * [Suggested commands](#suggested-commands)
* [Command filters](#command-filters)
* [UI controls](#ui-controls)
  * [Burger button](#burger-button)
  * [DateTimePicker control](#datetimepicker-control)
  * [Circular animation](#circular-animation)
  * [Info button](#info-button)
  * [Message label](#message-label)
  * [Search textbox](#search-textbox)
  * [TabIndicator](#tabindicator)
  * [Waiting cursor](#waiting-cursor)
  * [WebViewBrowser control](#webviewbrowser-control)
* [XAML Icons](#xaml-icons)
* [Runtime API](#runtime-api)
  * [Add-in metadata](#add-in-metadata)
  * [Events](#events)
    * [Publishing](#publishing)
    * [Subscribing](#subscribing)
    * [Subscribing using Strong References](#subscribing-using-strong-references)
  * [RelayCommand](#relaycommand)
  * [Check-in and Check-out licences](#check-in-and-check-out-licences)
  * [Undo/Redo framework](#undoredo-framework)
  * [Drag and drop](#drag-and-drop)
    * [Drop support](#drop-support)
      * [Dropping-on-a-pane](#dropping-on-a-pane)
      * [Dropping on a control](#dropping-on-a-control)
      * [Dropping on a Pro window](#dropping-on-a-pro-window)
      * [Custom drop handlers in DAML](#custom-drop-handlers-in-daml)
    * [Drag support](#drag-support)
  * [Quick Access Toolbar, QAT](#quick-access-toolbar-qat)
  * [Notifications](#notifications)
    * [Toast notifications](#toast-notifications)
    * [Notifications dockpane](#notifications-dockpane)
  * [Diagnostic Mode (event logging)](#diagnostic-mode-event-logging)
    * [Diagnostic Counters](#diagnostic-counters)
  * [Working with Multithreading in ArcGIS Pro](#working-with-multithreading-in-arcgis-pro)
    * [Challenges for the Multithreading Programmer](#challenges-for-the-multithreading-programmer)
    * [The ArcGIS Pro Internal Threading Model](#the-arcgis-pro-internal-threading-model)
    * [Tasks and the Task Asynchronous Pattern](#tasks-and-the-task-asynchronous-pattern)
    * [Using Run](#using-run)
    * [Using QueuedTask](#using-queuedtask)
    * [Using BackgroundTask](#using-backgroundtask)
    * [Locking Guidelines](#locking-guidelines)
    * [Progress and cancellation](#progress-and-cancellation)
    * [Example Method Implementation Using Cancellation](#example-method-implementation-using-cancellation)
    * [Using the Integrated Progress Dialog within Asynchronous Methods](#using-the-integrated-progress-dialog-within-asynchronous-methods)
    * [Common Complications](#common-complications)
    * [Further Reading](#further-reading)
-->

- [アドインの拡張性ポイント](#アドインの拡張性ポイント)
- [構成管理](#構成管理)
- [プラグイン データソース](#プラグイン-データソース)
- [ローカル アドイン VS 共有 アドイン](#ローカル-アドイン-vs-共有-アドイン)
- [サードパーティー製アセンブリー リファレンスの読み込み](#サードパーティー製アセンブリー-リファレンスの読み込み)
- [アドインの依存関係を解決するためのサイドバイサイド ローディング](#side-by-side-loading-to-resolve-addin-dependencies)
- [アドイン インストール時にエンド ユーザー使用許諾契約書（EULA）を表示する](#アドイン-インストール時にエンド-ユーザー使用許諾契約書eulaを表示する)
- [DAML（Desktop Application Markup Language）の概要](#damldesktop-application-markup-languageの概要)
  - [モジュール プラグイン](#モジュール-プラグイン)
  - [モジュール](#モジュール)
    - [DAML でのモジュールの宣言](#daml-でのモジュールの宣言)
    - [デリゲート コマンド](#デリゲート-コマンド)
  - [構成可能なエクステンション](#構成可能なエクステンション)
  - [JIT 読み込み](#jit-読み込み)
  - [コンディションとステート](#コンディションとステート)
    - [ステートとコンディションの宣言](#ステートとコンディションの宣言)
    - [ステートのアクティブ化](#ステートのアクティブ化)
    - [暗黙的および明示的なステート](#暗黙的および明示的なステート)
    - [ステートの場所](#ステートの場所)
  - [コンポーネント カテゴリ](#コンポーネント-カテゴリ)
    - [categoryRefID](#categoryrefid)
    - [insertComponent](#insertcomponent)
    - [カスタム カテゴリー](#カスタム-カテゴリー)
- [Daml 要素](#daml-要素)
- [バックステージ](#バックステージ)
- [コンテナー コントロール](#コンテナー-コントロール)
  - [ギャラリー](#ギャラリー)
  - [メニュー](#メニュー)
    - [コンテキスト メニュー](#コンテキスト-メニュー)
    - [コンテキスト メニュー項目のキー チップへのアクセス](#コンテキスト-メニュー項目のキー-チップへのアクセス)
    - [コンテキストの取得](#コンテキストの取得)
  - [パレット（ボタンとツール）](#パレットボタンとツール)
  - [分割ボタン](#分割ボタン)
- [コントロール](#コントロール)
  - [概要](#概要)
    - [拡張キャプション](#拡張キャプション)
    - [簡略化モード](#簡略化モード)
  - [ボタン](#ボタン)
  - [チェック ボックス](#チェック-ボックス)
  - [コンボ ボックス](#コンボ-ボックス)
  - [カスタム コントロール](#カスタム-コントロール)
  - [ダイナミック メニュー](#ダイナミック-メニュー)
  - [編集ボックス](#編集ボックス)
  - [ラベル コントロール](#ラベル-コントロール)
  - [スピナー](#スピナー)
  - [ツール](#ツール)
- [ドッキング ペイン](#ドッキング-ペイン)
- [ペイン](#ペイン)
  - [カウント付きペイン キャプション](#カウント付きペイン-キャプション)
- [プロパティ シートとページ](#プロパティ-シートとページ)
- [タブとグループ](#タブとグループ)
  - [タブ コンディション](#タブ-コンディション)
  - [サブグループ](#サブグループ)
  - [sizePriorities を使用したスケーリングのコントロール](#sizepriorities-を使用したスケーリングのコントロール)
- [ツールバー](#ツールバー)
- [カスタム ツールバー](#カスタム-ツールバー)
- [コマンドの検索](#コマンドの検索)
  - [コマンドのサジェスト](#コマンドのサジェスト)
- [コマンド フィルター](#コマンド-フィルター)
- [UI コントロール](#ui-コントロール)
  - [ハンバーガー ボタン](#ハンバーガー-ボタン)
  - [円形アニメーション](#円形アニメーション)
  - [DateTimePicker コントロール](#datetimepicker-コントロール)
  - [Info ボタン](#info-ボタン)
  - [メッセージ ラベル](#メッセージ-ラベル)
  - [検索テキストボックス](#検索テキストボックス)
  - [TabIndicator](#tabindicator)
  - [待機カーソル](#待機カーソル)
  - [WebViewBrowser コントロール](#webviewbrowser-コントロール)
- [XAML アイコン](#xaml-アイコン)
- [Runtime API](#runtime-api)
- [アドイン メタデータ](#アドイン-メタデータ)
- [イベント](#イベント)
  - [パブリッシュ](#パブリッシュ)
  - [サブスクライビング](#サブスクライビング)
  - [強力な参照を使用してサブスクライブする](#強力な参照を使用してサブスクライブする)
- [RelayCommand](#relaycommand)
- [ライセンスのチェック インとチェック アウト](#ライセンスのチェック-インとチェック-アウト)
- [Undo/Redo フレームワーク](#undoredo-フレームワーク)
- [ドラッグ アンド ドロップ](#ドラッグ-アンド-ドロップ)
  - [ドロップのサポート](#ドロップのサポート)
  - [ペインにドロップ](#ペインにドロップ)
    - [コントロールにドロップ](#コントロールにドロップ)
    - [Pro ウィンドウにドロップ](#pro-ウィンドウにドロップ)
    - [DAML のカスタム ドロップ ハンドラー](#daml-のカスタム-ドロップ-ハンドラー)
  - [ドラッグのサポート](#ドラッグのサポート)
- [通知](#通知)
  - [トースト通知](#トースト通知)
  - [クイック アクセス ツールバー（QAT）](#クイック-アクセス-ツールバーqat)
  - [通知ドッキング ペイン](#通知ドッキング-ペイン)
- [診断モード（イベント ログ）](#診断モードイベント-ログ)
  - [診断カウンター](#診断カウンター)
- [ArcGIS Pro でのマルチスレッドの操作](#arcgis-pro-でのマルチスレッドの操作)
  - [マルチスレッド プログラマーにとっての課題](#マルチスレッド-プログラマーにとっての課題)
  - [ArcGIS Pro の内部スレッドモデル](#arcgis-pro-の内部スレッドモデル)
  - [タスクとタスクの非同期パターン](#タスクとタスクの非同期パターン)
  - [Run の使用](#run-の使用)
  - [QueuedTask の使用](#queuedtask-の使用)
  - [BackgroundTask の使用](#backgroundtask-の使用)
  - [ロック ガイドライン](#ロック-ガイドライン)
- [Progress と Cancellation](#progress-と-cancellation)
  - [Cancellation を使用したメソッド実装の例](#cancellation-を使用したメソッド実装の例)
  - [非同期メソッド内での統合された進行状況ダイアログの使用](#非同期メソッド内での統合された進行状況ダイアログの使用)
  - [よくある問題](#よくある問題)
  - [参考文献](#参考文献)

*********

<!--
## Add-in extensibility points  
-->
## アドインの拡張性ポイント

<!--
The ArcGIS Pro add-in framework supports a host of extensibility points for add-ins. The following list shows the most common customizations:  
-->
ArcGIS Pro アドイン フレームワークは、アドインの多数の拡張ポイントをサポートしています。次のリストは、最も一般的なカスタマイズを示しています。

* Ribbon    
	 * Tabs/Contextual Tabs
	* Groups
	* Controls
		* Buttons
		* Split buttons
		* Button palettes
		* Tools (including tray tools and construction tools)
		* Tool palettes
		* Toolbars
		* Galleries
		* Combobox
		* Editbox
		* Menus
		* Dynamic menus
		* Custom controls
* Panes
* DockPanes
* Property sheets/pages
* Backstage tabs
* Component categories
* ProWindow (for modal and modeless dialogs)

<!--
## Configurations
-->
## 構成管理

<!--
An ArcGIS Pro configuration is an advanced customization of the application. Configurations are similar to add-ins but offer more ways to extend the application, helping you design a version of ArcGIS Pro that reflects your organization’s brand and workflows. Some of the key things you can do with configurations include the following:
*	Make a custom splash screen and a custom start page
*	Change the application title and icon
*	Rearrange or remove infrequently-used controls; insert new controls
*	Inject logic during startup to check licensing or alter the user interface depending on user roles
*	Control which add-ins load
*	Filter commands (command notification and the option to disable them ).

A configuration can also expose new functionality like modules, buttons, and dock panes, exactly like an add-in.

More information on Configurations can be found in [ProConcepts Configurations](ProConcepts-Configurations) and [ProGuide Configurations](ProGuide-Configurations)

-->

ArcGIS Pro の構成管理は、アプリケーションの高度なカスタマイズです。構成管理はアドインに似ていますが、アプリケーションを拡張するためのより多くの方法を提供し、組織のブランドとワークフローを反映するバージョンの ArcGIS Pro を設計するのに役立ちます。構成管理で実行できる重要なことには、次のようなものがあります。

* カスタム スプラッシュ画面とカスタム スタート ページを作成する
* アプリケーションのタイトルとアイコンを変更する
* 使用頻度の低いコントロールを再配置または削除する。新しいコントロールを挿入する
* 起動時にロジックを挿入して、ライセンスを確認したり、ユーザーの役割に応じてユーザー インターフェイスを変更する
* どのアドインをロードするかを制御する
* コマンドをフィルタリングする（コマンド通知とそれらを無効にするオプション）

構成管理では、アドインとまったく同じように、モジュール、ボタン、ドッキング ペインなどのような新しい機能を公開することもできます。

構成の詳細については、[ProConcepts Configurations](ProConcepts-Configurations) と [ProGuide Configurations](ProGuide-Configurations) を参照してください。


<!--
## Plugin Datasource
-->
## プラグイン データソース

<!--
Plugin Datasource was a pattern first released in ArcObjects to allow 3rd parties to integrate custom ("unsupported") data sources into Esri software. Starting at 2.3, the Pro framework was extended to incorporate custom plugin data sources into Pro. Whereas in ArcObjects, plugin data source (or "workspace") implementations are COM dlls, in Pro, plugin data sources are **_addins_**. As _addins_ they enjoy many of the same benefits such as double-click registration via RegisterAddin.exe, xcopy-style deployment to well-known folders, forward compatibility, and, implementation in .NET using the ArcGIS.Core.Data API.

The underlying Geodatabase structure of a plugin is explained in [ProConcepts Plugin Datasource](ProConcepts-Plugin-Datasources) and a step-by-step guide on how to implement a Plugin Datasource is explained in [ProGuide Plugin Datasource](ProGuide-Plugin-Datasources). The Pro SDK, since 2.3, provides a project template, **in C# only**, for generating a Plugin Datasource .csproj from scratch.
-->

プラグイン データソースは、サード パーティーがカスタム（「サポートされていない」）データ ソースを Esri ソフトウェアに統合できるようにするために ArcObjects で最初にリリースされたパターンでした。2.3 以降、Pro フレームワークが拡張され、カスタム プラグイン データソースが Pro に組み込まれました。ArcObjects では、プラグイン データソース（または「ワークスペース」）の実装は COM dll ですが、Pro では、プラグイン データソースは**アドイン**です。アドインとして、RegisterAddin.exe によるダブル クリック登録、既知のフォルダーへの xcopy スタイルの展開、上位互換性、ArcGIS.Core.Data API を使用した .NET での実装などの多くの同じ利点を享受できます。

プラグインの基礎となるジオデータベース構造は [ProConcepts Plugin Datasource](ProConcepts-Plugin-Datasources) で説明されており、プラグイン データソースの実装方法に関するステップ バイ ステップのガイドは [ProGuide Plugin Datasource](ProGuide-Plugin-Datasources) で説明されています。2.3 以降の Pro SDK は、プラグイン データソース .csproj を最初から生成するためのプロジェクト テンプレートを **C# でのみ**提供します。

![plugin-template-vs2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/plugin-template-vs2019.png)


<!--
Custom plugin data sources are implemented **entirely in .NET**. They have a .esriPlugin extension and are deployed to the same well-known folder location as "regular" Pro add-ins with one exception. Whereas Pro addins are copied to a versionless "ArcGISPro" folder, the default plugin deployment folder _is_ versioned (ArcGISPro2.4, ArcGISPro2.5, ArcGISPro2.6, ...). However, plugins still have the same loading characteristics as regular addins - such as previous versions will be loaded by later versions of Pro, Pro assembly references are automatically forwarded, latest version of a plugin wins, etc. The versioned default deployment folder is an idiosyncrasy of the way plugins are loaded in Pro.
-->

カスタム プラグイン データソースは、**完全に .NET に**実装されています。これらは .esriPlugin 拡張子を持ち、1 つの例外を除いて、「通常の」Pro アドインと同じ既知のフォルダーの場所にデプロイされます。Pro アドインはバージョンのない「ArcGISPro」フォルダーにコピーされますが、デフォルトのプラグイン展開フォルダーはバージョン管理されています（ArcGISPro2.4、ArcGISPro2.5、ArcGISPro2.6 など）。ただし、プラグインには通常のアドインと同じ読み込み特性があります。たとえば、以前のバージョンは新しいバージョンの Pro によって読み込まれ、Pro アセンブリ参照は自動的に転送され、最新バージョンのプラグインが優先されます。バージョン管理されたデフォルトのデプロイメント フォルダーは、プラグインが Pro にロードされる方法の特異性です。

![DefaultAddinFolder.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/DefaultAddinFolder.png)

<!--
Plugins are loaded by the native (c++) code of Pro and the native code uses versioned addin folders (same as was with Arcobjects 10x) to discover addins (or "plugins", as in this case). Plugins are loaded by native code to allow them to integrate with both managed _and_ native clients though this is an implementation detail that is not important for implementing or interacting with plugins in your addin code. Managed clients include the Pro application itself as well as 3rd party addins. Native code integration is restricted to the Pro application c++ tier to allow it to integrate with a feature class or table generated from the plugin data source (note: 3rd parties **_always_** interact with Pro plugins via .NET). As plugins are loaded by the native tier of Pro they do not show up in the Addin Manager tab on backstage. Consult [ArcGIS Pro Plugin Registry Keys](ArcGIS-Pro-Registry-Keys#pro-plugin-registry-keys) for the Plugin specific user and machine settings.

Custom plugin data sources outwardly appear as Geodatabase feature classes and tables in Pro, so they can be used as a data source for layers and stand alone tables in the application. If a project is saved that contains a layer or standalone table sourced from a plugin table, then when that project re-opens, the map or scene will automatically hydrate the underlying plugin table (from the custom plugin data source) same as it would do for any feature class or table from a core Datastore. Feature layers sourced on a plugin table can be drawn, identified, queried, symbolized, etc. same as any (feature) layer but their source (plugin) data cannot be edited.

Plugins contain a `Config.xml` **not** a `Config.daml`. Daml elements (buttons, tools, dockpanes, menus, property sheets, etc) cannot be added to a plugin. They are not supported. Plugins are headless and contain the custom plugin data source implementation only. Attempting to add a button, tool, dockpane, etc or other daml element to a plugin project via the SDK item templates will result in an error "Invalid ArcGIS Pro add-in project". 
-->

プラグイン Pro のネイティブ（c++）コードによってロードされ、ネイティブ コードはバージョン管理されたアドイン フォルダー（ArcObjects 10x と同じ）を使用してアドイン（またはこの場合は「プラグイン」）を検出します。プラグインはネイティブ コードによって読み込まれ、マネージ クライアントとネイティブ クライアントの両方と統合できるようになりますが、これは実装の詳細であり、アドイン コードでプラグインを実装または操作するために重要ではありません。管理対象クライアントには、Pro アプリケーション自体とサード パーティのアドインが含まれます。ネイティブ コードの統合は、プラグイン データソースから生成されたフィーチャ クラスまたはテーブルと統合できるように、Pro アプリケーションのc++層に制限されています（注：サード パーティは**常に** .NET を介して Pro プラグインと対話します）。プラグインは Pro のネイティブ層によってロードされるため、[アドイン マネージャー]タブには表示されません。プラグイン固有のユーザーとマシンの設定については、[ArcGIS Pro Plugin Registry Keys](ArcGIS-Pro-Registry-Keys#pro-plugin-registry-keys) を参照してください。

カスタム プラグイン データ ソースは、Pro ではジオデータベース フィーチャ クラスおよびテーブルとして外部に表示されるため、アプリケーションのレイヤーおよびスタンド アロン テーブルのデータ ソースとして使用できます。プラグイン テーブルから供給されたレイヤーまたはスタンド アロン テーブルを含むプロジェクトが保存されている場合、そのプロジェクトを再度開くと、マップまたはシーンは、コア データストアのフィーチャ クラスまたはテーブルの場合と同じように、（カスタム プラグイン データ ソースからの）基になるプラグイン テーブルを自動的にハイドレートします。プラグイン テーブルをソースとするフィーチャ レイヤーは、他の（フィーチャ）レイヤーと同じように描画、識別、クエリ、シンボル化などができますが、それらのソース（プラグイン）データは編集できません。

プラグインには `Config.daml` **ではなく** `Config.xml` が含まれています。Daml要素（ボタン、ツール、ドッキング ペイン、メニュー、プロパティ シートなど）をプラグインに追加することはできません。それらはサポートされていません。プラグインはヘッドレスであり、カスタム プラグイン データソースの実装のみが含まれています。SDK アイテム テンプレートを介してプラグイン プロジェクトにボタン、ツール、ドッキング ペインなど、またはその他の DAML 要素を追加しようとすると、「無効な ArcGIS Pro アドイン プロジェクト」というエラーが発生します。

![PluginErrorMessage.png](https://Esri.github.io/arcgis-pro-sdk/images/Common/PluginErrorMessage.png)

<!--
Within the plugin itself, only the Pro ArcGIS.Core APIs can be accessed (with regards to the Pro assemblies). Attempting to access class instances from the `ArcGIS.Desktop.xxxxx` extension APIs will crash the Pro application. `ArcGIS.Desktop.xxxxx` extension API dll references should not be added to Plugins to include the Pro SDK NuGet. Accessing a plugin (e.g. to create a layer, query to retrieve rows from the plugin, etc) requires a separate, Pro addin that instantiates the plugin via the `ArcGIS.Core.Data` API. Consult the [Simple Point Plugin](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin/SimplePointPluginTest) sample for a fully implemented plugin and addin that illustrate this pattern.
-->

プラグイン自体の中では、Pro ArcGIS.Core API のみにアクセスできます（Pro アセンブリーに関して）。`ArcGIS.Desktop.xxxxx` エクステンション API からクラスインスタンスにアクセスしようとすると、Pro アプリケーションがクラッシュします。`ArcGIS.Desktop.xxxxx` エクステンション API dll 参照をプラグインに追加して、Pro SDK NuGet を含めることはできません。プラグインにアクセスするには（たとえば、レイヤーを作成するため、プラグインから行を取得するためのクエリなど）、ArcGIS.Core.Data API を介してプラグインをインスタンス化する別の Pro アドインが必要です。このパターンを説明する完全に実装されたプラグインとアドインについては、[Simple Point Plugin](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin/SimplePointPluginTest) サンプルを参照してください。

<!-- 
## Local vs Shared Addins
 -->
## ローカル アドイン VS 共有 アドイン

<!--
Any addin loaded from the user's default addin folder: `C:\Users\<username>\Documents\ArcGIS\AddIns\ArcGISPro` will be considered a "local" addin and will appear in the list of "My Add-ins" on the Add-In Manager backstage tab. Conversely, any add-in loaded from a well-known folder will be considered as a "shared add-in" and will appear in the "Shared Add-ins" list&#42; Shared Add-Ins cannot be deleted using the Add-In Manager page. You can delete these add-ins using File Explorer, if you have write permission to do so. Consult [Manage add-ins](https://doc.esri.com/en/arcgis-pro/latest/get-started/manage-add-ins.html) in the Pro help for more information.

&#42;Prior to 3.4, addins loaded from well-known folders would be loaded into the "My Add-Ins" list.
-->
ユーザーのデフォルト アドイン フォルダー (`C:\Users\<username>\Documents\ArcGIS\AddIns\ArcGISPro`) からロードされたすべてのアドインは「ローカル」アドインとみなされ、アドイン マネージャーのバックステージ タブの「My Add-ins」リストに表示されます。 逆に、よく知られたフォルダーからロードされたアドインは「共有アドイン」とみなされ、「Shared Add-ins」リスト&#42;に表示されます。共有アドインは、アドイン マネージャー ページを使用して削除することはできません。 書き込み権限があれば、ファイル エクスプローラーを使用してこれらのアドインを削除できます。 詳細については、Pro ヘルプの[アドインの管理](https://doc.esri.com/en/arcgis-pro/latest/get-started/manage-add-ins.html)を参照してください。

&#42; 3.4 以前では、よく知られたフォルダーからロードされたアドインは 「My Add-Ins」 リストに表示されました。

<!--
## Loading 3rd Party Assembly References
-->
## サードパーティー製アセンブリー リファレンスの読み込み

<!--
Please refer to the [ProConcepts Advanced Topics, Loading 3rd Party Assembly References](ProConcepts-Advanced-Topics#loading-3rd-party-assembly-references) for more information.
-->
詳細については、[ProConcepts Advanced Topics, Loading 3rd Party Assembly References](ProConcepts-Advanced-Topics#loading-3rd-party-assembly-references) を参照してください。

<!--
## Side by Side Loading to Resolve Addin Dependencies
-->
## アドインの依存関係を解決するためのサイドバイサイド ローディング

<!--
Please refer to the [ProConcepts Advanced Topics, Side by Side Loading to Resolve Addin Dependencies](ProConcepts-Advanced-Topics#side-by-side-loading-to-resolve-addin-dependencies) for more information.
-->
詳細については、[ProConcepts Advanced Topics, Side by Side Loading to Resolve Addin Dependencies](ProConcepts-Advanced-Topics#side-by-side-loading-to-resolve-addin-dependencies) を参照してください。

<!--
## Display End user license agreement, EULA, with Addin installation  
-->
## アドイン インストール時にエンド ユーザー使用許諾契約書（EULA）を表示する


<!--
To display an End user license agreement (EULA) when an Add-in or a Configuration is being installed, add your EULA information to the root of the add-in .csproj or .vbproj as a EULA.rtf file. The file must be an rtf. It must be named "EULA". Set the Build Content property of the Eula.rtf to Content. When the add-in is installed using RegisterAddin.exe (as opposed to simply copying it) the EULA file will be extracted from the Add-In metadata and displayed in the Esri ArcGIS Add-In installation utility dialog. The end user will have to click the "I agree" check box in order to enable the "Install Add-In" button and proceed with your installation
-->
アドインまたは構成管理のインストール時にエンド ユーザー使用許諾契約書（EULA）を表示するには、EULA 情報をアドイン .csproj または .vbproj のルートに EULA.rtf ファイルとして追加します。ファイルは rtf である必要があります。「EULA」という名前にする必要があります。Eula.rtf の Build Content プロパティを Content に設定します。アドインが RegisterAddin.exe を使用してインストールされると（単にコピーするのではなく）、EULA ファイルがアドイン メタデータから抽出され、Esri ArcGIS アドイン インストール ユーティリティ ダイアログに表示されます。エンド ユーザーは、[アドインのインストール] ボタンを有効にしてインストールを続行するために、[同意する] チェック ボックスをクリックする必要があります。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/eula-addin-install-en.png" width="50%">
<br/>
<br/>  

<!--
Consult the [Pro Concepts Advanced Topics](ProConcepts-Advanced-Topics), Display End user license agreement, EULA, with Addin installation section for further information.
-->

詳細については、[Pro Concepts Advanced Topics](ProConcepts-Advanced-Topics) の「Display End user license Agreement、EULA、withAddin installation」セクションを参照してください。

<!--
## Introduction to DAML (Desktop Application Markup Language)  
-->  
## DAML（Desktop Application Markup Language）の概要

<!--
Add-ins and configurations have declarative and active aspects. The declarative portion of an add-in and configuration is defined within a DAML file containing a collection of framework elements (mostly plug-ins) that describe the customizations in application terms. For example, an add-in might be comprised of a dock pane and a new tab with two groups and a collection of buttons. These DAML elements also describe the static aspects of the components including their captions, toolTips, images, and layout (position) details. The declarative portion also contains information needed by the framework to activate (create) the associated objects when appropriate. This portioning into declarative and programmatic aspects increases flexibility, simplifies the deployment and distribution of customizations, decreases the amount of code that needs to be written, and better leverages the just-in-time (JIT) strategy for intelligent activation and resource utilization.  

The following DAML shows the beginnings of a new add-in; in this case, a new tab with a single button is added to the application.  
-->  

アドインと構成管理には、宣言的でアクティブな側面があります。アドインと構成の宣言部分は、アプリケーション用語でカスタマイズを記述するフレームワーク要素（主にプラグイン）のコレクションを含む DAML ファイル内で定義されます。たとえば、アドインは、ドッキング ペインと2つのグループとボタンのコレクションを持つ新しいタブで構成されている場合があります。これらの DAML 要素は、キャプション、ツールチップ、画像、レイアウト（位置）の詳細など、コンポーネントの静的な側面も記述します。宣言部分には、必要に応じて関連オブジェクトをアクティブ化（作成）するためにフレームワークが必要とする情報も含まれています。宣言的側面とプログラム的側面へのこの分割により、柔軟性が向上し、カスタマイズの展開と配布が簡素化されます。

次の DAML は、新しいアドインの始まりを示しています。この場合、ボタンが 1 つある新しいタブがアプリケーションに追加されます。

```xml
<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="Acme.dll"
        defaultNamespace="Acme"
        xmlns="http://schemas.esri.com/DADF/Registry" 
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:schemaLocation="http://schemas.esri.com/DADF/Registry
		file:///C:/Program%20Files/ArcGIS/Pro/bin/ArcGIS.Desktop.Framework.xsd">

  <AddInInfo id="{3329a7d3-9f16-4642-9a70-475b421c77b5}" 
             version="1.0" desktopVersion="3.0.34791">
    <Name>Acme</Name>
    <Description>Acme Extension</Description>
    <Image>Images\AddinDesktop32.png</Image>
    <Company>Acme</Company>
    <Date>1/10/2020 10:28:50 AM, 2019</Date>
    <Subject>Mapping</Subject>
  </AddInInfo>

  <modules>
    <insertModule id="acme_MainModule" className="MainModule" 
                  autoLoad="false" caption="Acme">
      <tabs>
        <tab id="acme_MainTab" caption="Acme Tools" keytip="AT">
          <group refID="acme_mainGroup"/>
        </tab>
      </tabs>
      <groups>
        <group id="acme_mainGroup" caption="Tools" keytip="G1">
          <button refID="acme_FullExtent" size="large" />
        </group>
      </groups>
      <controls>
        <button id="acme_FullExtent" caption="FullExtent "
                className="FullExtent" loadOnClick="true"
                smallImage="Images\FullExtent16.png" 
                largeImage="Images\FullExtent32.png"
                condition="esri_mapping_mapPane"
				keytip="B1">
          <tooltip heading="Full Extent">
            Displays the current map at its full extent.<disabledText />
          </tooltip>
        </button>
      </controls>
    </insertModule>
  </modules>
</ArcGIS>
```

<!--
Note: DAML elements within one file can alter or remove elements in other files. For example, an add-in may simply inject a single button into a ribbon group defined by another add-in. The following example shows a button being added to a group in an existing tab in the mapping module.  The button is positioned before a specific control:  
-->

注：1 つのファイル内の DAML 要素は、他のファイル内の要素を変更または削除できます。たとえば、別のアドインによって定義されたリボン グループに 1 つのボタンを挿入するだけのアドインです。次の例は、マッピング モジュールの既存のタブのグループにボタンを追加するものです。ボタンは特定のコントロールの前に配置されます。

```xml
<updateModule refID="esri_mapping">
  <groups>
    <updateGroup refID="esri_mapping_navigateGroup">
      <insertButton refID="acme_FullExtent" 
                    insert="before" 
                    placeWith="esri_mapping_zoomFullButton" 
                    separator="true"/>
    </updateGroup>
  </groups>
</updateModule>
```

<!--
All DAML elements must fall under the root ArcGIS element. The first child node is the *AddInInfo* element, which holds the metadata about the add-in itself. This includes a unique GUID identifier, its version, a name, and a description.
-->

すべての DAML 要素はルート ArcGIS 要素に分類される必要があります。最初の子ノードは *AddInInfo* 要素であり、アドイン自体に関するメタデータを保持します。これには、一意の GUID 識別子、そのバージョン、名前、および説明が含まれます。

```xml
  <AddInInfo id="{3329a7d3-9f16-4642-9a70-475b421c77b5}" 
             version="1.0" desktopVersion="3.1">
    <Name>Acme</Name>
    <Description>Acme Extension</Description>
    <Image>Images\AddinDesktop32.png</Image>
    <Company>Acme</Company>
    <Date>5/28/2015 10:28:50 AM, 2015</Date>
    <Subject>Framework</Subject>
  </AddInInfo>
```

<!--
Customizations follow and are broken up into several main classifications including modules, categories, conditions, propertySheets, backstage, and dropHandlers. As you’ll see, most customizations appear under the modules element.  

All root nodes perform one or more of three distinct actions: inserts, updates, and deletes. The type of operation is determined by the element name. For example, a new module is declared using the *insertModule* element; similarly, a module is updated using the *updateModule* element. Note, in cases where no other operation except inserts is valid, the insert prefix has been dropped.  
-->

カスタマイズが続き、modules, categories, conditions, propertySheets, backstage, dropHandlers などのいくつかの主要な項目に分類されます。ご覧のとおり、ほとんどのカスタマイズは modules 要素の下に表示されます。

すべてのルート ノードは、insert, update, delete の 3 つの異なるアクションの1つ以上を実行します。操作の種類は、要素名によって決まります。たとえば、新しいモジュールは、*insertModule* 要素を使用して宣言されます。同様に、モジュールは *updateModule* 要素を使用して更新されます。insert 以外の操作が有効でない場合、insert プレフィックスは削除されていることに注意してください。

```xml
  <modules>
    <insertModule id="acme_mainModule" caption="Acme" 
                  className="MainModule" autoLoad="false">
      ...
    </insertModule>
  </modules>
```

<!--
Each type of customization must be assigned a unique ID by the author. IDs are established when the element is inserted; customizations are referenced by their ID when they are being updated or deleted.  

In the following excerpt, the caption of a previously inserted button is updated using the *updateButton* element. Note that the *id* attribute is used when declaring new objects, while the *refID* attribute is used to reference existing elements.  
-->

カスタマイズの種類ごとに、作成者が一意の ID を割り当てる必要があります。ID は、要素が挿入されるときに確立されます。カスタマイズは、更新または削除されるときに ID によって参照されます。

次の抜粋では、以前に挿入されたボタンのキャプションが *updateButton* 要素を使用して更新されています。*id* 属性は新しいオブジェクトを宣言するときに使用され、*refID* 属性は既存の要素を参照するために使用されることに注意してください。

```xml
  <updateButton refID="esri_SubSystem_Button1" caption="New Caption"/>
```

<!--
Similarly, a button would be deleted using *deleteButton*.
-->
同様に、ボタンは *deleteButton* を使用して削除されます。

```xml
  <deleteButton refID="esri_SubSystem_Button1"/>
```

<!--
DAML instructions (insertions, updates, and deletes) are processed from a variety of sources and combined by the framework at run time into a single in-memory representation for all customizations submitted by all parties without altering any of the original DAML files. To examine the complete DAML for each session of ArcGIS Pro add the command line option `/dumpcombineddaml` to ArcGISPro.exe:
-->

DAML 命令（insert, update, delete）は、さまざまなソースから処理され、実行時にフレームワークによって結合されて、元の DAML ファイルを変更せずに、すべての関係者によって提示されたすべてのカスタマイズの単一のメモリ内表現になります。ArcGIS Pro の各セッションの完全な DAML を調べるには、コマンドラインオプション `/dumpcombineddaml` を ArcGISPro.exe に追加します。
```
  ArcGISPro.exe /dumpcombineddaml
```

<!--
### Module Plug-in
-->
### モジュール プラグイン

<!--
Some customizations, such as menus, are purely declarative; their definition in DAML is all that is necessary for the framework to create and present them. Most customizations, however, have an active (code-behind) component and most of these inherit from the common base class *PlugIn.*  
-->
メニューなどの一部のカスタマイズは、純粋に宣言型です。DAML での定義は、フレームワークがメニューを作成して表示するために必要なすべてです。ただし、ほとんどのカスタマイズにはアクティブな（コード ビハインド）コンポーネントがあり、これらのほとんどは共通の基底クラス *PlugIn* から継承します。

```C#
  public abstract class PlugIn : PropertyChangedBase
  {
    public string Caption { get; set; }
    public string DisabledTooltip { get; set; }
    public bool Enabled { get; set; }
    public string ID { get; }
    public object LargeImage { get; set; }
    public object SmallImage { get; set; }
    public string Tooltip { get; set; }
    public string TooltipHeading { get; set; }

    protected internal virtual void OnUpdate();
  }
```

<!--
Many of the methods and properties on *PlugIn* and its derived classes do not need to be overridden or implemented by the developer; for instance, the implementation of the Caption property—found on many plug-ins—is provided by the framework and will return whatever caption was supplied when the plug-in was declared using DAML. Only the protected virtual overrides where a specific behavior is required—such as OnClick—need be supplied by the developer.  

As previously mentioned, all plug-ins require an alphanumeric identifier (ID). This ID is specified within the plug-in DAML when the plug-in is declared and is conceptually similar to the GUID used to uniquely name COM coclasses.  

All plug-ins with an active component use the class and assembly attributes to connect the DAML to the managed code. The class name is the full class name, which includes the namespace. The assembly is expected to reside in the same folder as the DAML file, so do not provide a path. Note, the root ArcGIS node has the *defaultNamespace* and *defaultAssembly* attributes to mitigate unnecessarily repeating this information throughout the DAML.  
--> 

*PlugIn* とその派生クラスのメソッドとプロパティの多くは、開発者がオーバーライドまたは実装する必要はありません。たとえば、多くのプラグインに見られる Caption プロパティの実装はフレームワークによって提供され、プラグインが DAML を使用して宣言されたときに提供されたキャプションを返します。開発者は、OnClick などの特定の動作が必要な保護された仮想オーバーライドのみを提供する必要があります。

前述のように、すべてのプラグインには英数字の識別子（ID）が必要です。このIDは、プラグインが宣言されたときにプラグイン DAML 内で指定され、COM コクラスに一意の名前を付けるために使用される GUID と概念的に類似しています。

アクティブなコンポーネントを持つすべてのプラグインは、クラス属性とアセンブリ属性を使用して、DAML をマネージコードに接続します。クラス名は、名前空間を含む完全なクラス名です。アセンブリは DAML ファイルと同じフォルダーにあると想定されるため、パスを指定しないでください。ルート ArcGIS ノードには*defaultNamespace*属性と *defaultAssembly* 属性があり、DAML 全体でこの情報が不必要に繰り返されるのを軽減することに注意してください。

```xml
<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="Acme.dll"
        defaultNamespace="Acme"
```

<!--
If your plug-in belongs to a different namespace, specify it as part of the class name. If the namespace is part of the default namespace, provide only the missing portion. In the following example, the *FullExtentButton* class is added to the *Acme.Controls* namespace; since the default name is Acme, the DAML class entry needs to read *Controls.FullExtentButton.*  
--> 

プラグインが別の名前空間に属している場合は、クラス名の一部として指定してください。名前空間がデフォルトの名前空間の一部である場合は、欠落している部分のみを指定してください。次の例では、*FullExtentButton* クラスが *Acme.Controls* 名前空間に追加されています。デフォルト名は Acme であるため、DAML クラスエントリは *Controls.FullExtentButton* を読み取る必要があります。

```C#
namespace Acme.Controls
{
  sealed class FullExtentButton : Button
  {
  }
}
```
```xml
<button id="acme_FullExtent" caption="Full Extent" className="Controls.FullExtentButton" 
        loadOnClick="true" 
        smallImage="Images\GenericButtonBlack16.png" 
        largeImage="Images\GenericButtonBlack32.png">
</button>
```

<!--
The following Pro UI elements derive from Plugin:
--> 
次の Pro UI 要素はプラグインから派生しています。

 * Button
 * ComboBox
 * CustomControl
 * DynamicMenu
 * EditBox
 * Gallery
 * Pane
 * DockPane
 * Spinner

<!--
### Modules  
--> 
### モジュール

<!--
Modules act as the hub and central access point for their subsystem; if you need access to the functionality within a subsystem, you start with the module. Modules are singletons that are instantiated automatically by the framework when access is explicitly requested in executing code, or when the module becomes “relevant” due to a context shift.  All program elements that are part of the module are explicitly declared as such; these elements include ribbon buttons, tools, galleries, combo boxes, edit boxes, palettes, and other controls, as well as application panes and docking panes. The well-defined relationship between a module and its associated components lets the application initialize, un-initialize, and remove entire subsystems as a whole.  

Most of the logic at the UI level should reside in a module or a helper (non-UI) class that the module directly manages. For example, when writing a button, the button class itself should have no business logic in it; all the logic should be centralized in its parent module. Centralizing the business logic reduces the spaghetti-effect. For example, instead of several buttons each listening to a particular event, it’s better to have one module listen to the event and each button instead polls the module in *OnUpdate*.  

Modules also support several patterns to make centralizing business logic much easier; for instance, modules automatically load whenever one of their plug-ins load. For example, in most cases, a button on the ribbon doesn’t load until it's clicked. When this happens, the button’s parent module is also loaded; similarly, when a dock pane loads, its parent module also loads.  

Modules are loaded automatically when one of their constituent items is created. For example, if a button is created because a user clicked on it, its parent module will also be instantiated. Modules can also be loaded based on context; if a module specifies a condition, the framework will automatically create the module when the application state satisfies its condition. Loading a module based on a condition is helpful in scenarios where you want to load based on an event in the application but you don’t want to create an object (and load your dll) to listen for the event.

Modules also have a pattern for working with panes. Modules are automatically notified whenever one of its panes is activated, deactivated, opened, or closed. This means your module doesn’t have to listen to the framework’s *ActivePaneChanged* event and filter for the relevant panes; instead, modules are given direct notification that one of their panes changed.

To receive notifications, override:
--> 

モジュールは、サブシステムのハブおよび中央アクセス ポイントとして機能します。サブシステム内の機能にアクセスする必要がある場合は、モジュールから始めます。モジュールはシングルトンであり、コードの実行時にアクセスが明示的に要求されたとき、またはコンテキスト シフトのためにモジュールが「関連」になったときに、フレームワークによって自動的にインスタンス化されます。モジュールの一部であるすべてのプログラム要素は、そのように明示的に宣言されています。これらの要素には、リボン ボタン、ツール、ギャラリー、コンボ ボックス、編集ボックス、パレット、その他のコントロール、およびアプリケーション ペインとドッキング ペインが含まれます。モジュールとそれに関連するコンポーネントの間の明確に定義された関係により、アプリケーションはサブシステム全体を初期化、初期化解除、および削除できます。

UI レベルのロジックのほとんどは、モジュールまたはモジュールが直接管理するヘルパー（非 UI）クラスに存在する必要があります。たとえば、ボタンを作成する場合、ボタン クラス自体にビジネス ロジックを含めることはできません。すべてのロジックは、その親モジュールに集中化する必要があります。ビジネス ロジックを一元化すると、スパゲッティ現象が減少します。たとえば、それぞれが特定のイベントをリッスンする複数のボタンの代わりに、1 つのモジュールにイベントをリッスンさせ、代わりに各ボタンが *OnUpdate* でモジュールをポーリングすることをお勧めします。

モジュールは、ビジネス ロジックの集中化をはるかに容易にするいくつかのパターンもサポートします。たとえば、モジュールは、プラグインの 1 つがロードされるたびに自動的にロードされます。たとえば、ほとんどの場合、リボンのボタンはクリックされるまで読み込まれません。これが発生すると、ボタンの親モジュールもロードされます。同様に、ドッキング ペインが読み込まれると、その親モジュールも読み込まれます。

モジュールは、その構成アイテムの1つが作成されると、自動的にロードされます。たとえば、ユーザーがボタンをクリックしたためにボタンが作成された場合、その親モジュールもインスタンス化されます。モジュールは、コンテキストに基づいてロードすることもできます。モジュールがコンディションを指定する場合、アプリケーションのステートがそのコンディションを満たしたときに、フレームワークは自動的にモジュールを作成します。コンディションに基づいてモジュールをロードすると、アプリケーションのイベントに基づいてロードしたいが、イベントをリッスンするオブジェクトを作成（および dll をロード）したくないシナリオで役立ちます。

モジュールには、ペインを操作するためのパターンもあります。モジュールは、そのペインの1つがアクティブ化、非アクティブ化、開かれる、または閉じられるたびに自動的に通知されます。これは、モジュールがフレームワークの *ActivePaneChanged* イベントをリッスンして、関連するペインをフィルタリングする必要がないことを意味します。代わりに、モジュールには、ペインの1つが変更されたことが直接通知されます。

通知を受信するには、以下をオーバーライドします。

```c#

  protected override void OnPaneClosing(Pane pane, CancelRoutedEventArgs e);
  protected override void OnPaneClosed(Pane pane);
  protected override void OnPaneOpened(Pane pane);
  protected override void OnPaneActivated(Pane incomingPane);
  protected override void OnPaneDeactivated(Pane outgoingPane);

```

<!--
Consult the [ArcGIS Pro API Reference Guide](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/) for further information.
--> 
詳細については、[ArcGIS Pro API Reference Guide](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/) を参照してください。

<!--
#### Declaring Modules in DAML
--> 
#### DAML でのモジュールの宣言

<!--
Modules are declared within the root ArcGIS element but must be further enclosed within a module's container element. The *autoLoad* attribute is used to control whether the module is loaded just-in-time (JIT)—the default—or automatically when the application starts. In almost all cases, *autoLoad* should be set to false.  
-->
モジュールはルート ArcGIS 要素内で宣言されますが、モジュールのコンテナ要素内でさらに囲む必要があります。*autoLoad*属性は、モジュールが自動的にジャスト イン タイム（JIT）-デフォルト-、または、アプリケーションの起動時にロードされているかどうかを制御するために使用されます。ほとんどすべての場合、*autoLoad* は false に設定する必要があります。

```xml
  <modules>
    <insertModule id="acme_mainModule" caption="Acme" 
                  className="MainModule" autoLoad="false">
      <!--Declare additional customizations here..-->
    </insertModule>
  </modules>
```
<!--
If declaring a new module, all constituent plug-in declarations contained within the *insertModule* element are implicitly inserts, so the insert prefix on element names can be omitted (for example, *insertButton* becomes simply button). 
-->
新しいモジュールを宣言する場合、*insertModule* 要素内に含まれるすべての構成プラグイン宣言は暗黙的に挿入されるため、要素名の insert プレフィックスは省略できます（たとえば、*insertButton* は単純な button になります）。

<!--
#### Delegate Commands
-->
#### デリゲート コマンド

<!--
Modules support DelegateCommands which are a pattern for simplifying the creation of buttons in the ribbon. Instead of writing a complete button plug-in class that inherits from the abstract button class, you can instead declare that your button is really just a _static_ method on the module class. 

In the sample below we are implementing a DelegateCommand using a static method (on the Module1 class) named `OnCustomButtonClick`. In the DAML, the button element's className attribute holds the id of the Module plus the name of the static method to call separated by a colon ':'.
-->
モジュールは、リボン内のボタンの作成を簡素化するためのパターンであるDelegateCommands をサポートします。抽象ボタンクラスを継承する完全なボタン プラグイン クラスを作成する代わりに、ボタンが実際にはモジュール クラスの静的メソッドにすぎないことを宣言できます。

以下のサンプルでは、​​`OnCustomButtonClick` という名前の静的メソッド（Module1 クラス上）を使用して DelegateCommand を実装しています。DAML では、ボタン要素の className 属性は、モジュールの ID に加えて、コロン '：' で区切られた呼び出す静的メソッドの名前を保持します。

```xml
  <insertModule id="MyAddIn_Module" className="Module1" autoLoad="false" caption="Module1">
     <tabs>...</tabs>
     <groups>...</groups>
     <controls>
        <button id="MyAddIn_Module_Button" className="MyAddIn_Module:OnCustomButtonClick" 
           caption="Button1" largeImage="Images\GenericButtonBlack32.png" 
            smallImage="Images\GenericButtonBlack16.png">
           <tooltip>Tooltip text</tooltip>
       </button>
     </controls>
  </insertModule> 

```

<!--
In Module1.cs, our static method `OnCustomButtonClick` implements the OnClick handler: 
-->
Module1.cs では、静的メソッド `OnCustomButtonClick` は OnClick ハンドラーを実装します。

```c#
  internal class Module1 : Module {
     //Delegate command OnClick handler
     internal static void OnCustomButtonClick() {
          System.Diagnostics.Debug.WriteLine("Button clicked");
     }
   
```

<!--
Note that DelegateCommand “response” methods should normally be private or internal.

DelegateCommands can additionally support OnUpdate functionality via a static property that returns **bool**. The property must have the same name as the DelegateCommand OnClick method with the prefix **_Can_**. 

In this example, the OnClick method is called OnCustomButtonClick so the property must be called **_Can_**OnCustomButtonClick. 
-->
DelegateCommand の「応答」メソッドは通常、プライベートまたはインターナルである必要があることに注意してください。

DelegateCommands は、**bool** を返す静的プロパティを介して OnUpdate 機能を追加でサポートできます。プロパティは、プレフィックス **_Can_** が付いたDelegateCommand OnClick メソッドと同じ名前である必要があります。

この例では、OnClick メソッドは OnCustomButtonClick と呼ばれるため、プロパティは **_Can_**OnCustomButtonClick と呼ばれる必要があります。

```c#
  internal class Module1 : Module {
     private static bool _isEnabled = true;
  
     //Delegate command OnClick handler
     internal static void OnCustomButtonClick() {
          System.Diagnostics.Debug.WriteLine("Button clicked");
     }
  
     //Delegate command OnUpdate implementation
     internal static bool CanOnCustomButtonClick {
        get {
            //Module1 code must keep '_isEnabled' current
            return _isEnabled;
        }
     }

``` 

<!--
#### Configurable Extensions
-->
#### 構成可能なエクステンション

<!--
Add-in developers wanting to implement proprietary licensing logic can do so by implementing a **_Configurable Extension_**. Configurable extensions were introduced in 10.x and allowed developers to add their Add-ins to the Arcmap Extensions dialog box. ArcGIS Pro provides the same framework for Pro Add-in developers.

Add-ins that implement the configurable extension pattern in Pro are shown on the licensing tab on the ArcGIS Pro application backstage as an External Extension.
-->
プロプライエタリ ライセンス ロジックを実装したいアドイン開発者は、**_構成可能なエクステンション_** を実装することで実装できます。構成可能なエクステンションは10.x で導入され、開発者はアドインを ArcMap エクステンション ダイアログ ボックスに追加できるようになりました。ArcGIS Pro は、Pro アドイン開発者に同じフレームワークを提供します。

Pro で構成可能なエクステンション パターンを実装するアドインは、ArcGIS Pro アプリケーションのバックステージの[ライセンス]タブに外部エクステンションとして表示されます。

![Licensing_1_Backstage.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Licence-your-add-in/LicensingPre1.png "Licensing backstage")  

<!--
When a user attempts to enable a configurable extension from backstage, the 3rd party developer can execute custom licensing code via `IExtensionConfig` (same as at 10x) to determine whether or not the enabling action is authorized.
-->
ユーザーがバックステージから構成可能なエクステンションを有効にしようとすると、サードパーティの開発者は IExtensionConfig（10.xと同じ）を介してカスタム ライセンス コードを実行し、有効化アクションが許可されているかどうかを判断できます。

![Licensing_2_Enabled.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Licence-your-add-in/LicensingPre2.png "Click to enable") 

<!--
Implementing a configurable extension for you Add-in is a two step process:

1. Add an `<extensionConfig .../>` element to your Config.daml file within the `<insertModule ...></insertModule>` element.
2. Implement `IExtensionConfig` on your Module class (**_optional_**, it is not required).

The `<extensionConfig .../>` DAML element controls the content of the licensing tab External Extension list entry for your Add-in. Product name and message can be dynamically updated (eg to indicate a status) within your IExtensionConfig implementation. Product name and message are refreshed each time the enabled checkbox (for your list entry) is clicked.

For example, the DAML shown below results in the following External Extension list entry:
-->

アドインの構成可能なエクステンションの実装は、2段階のプロセスです。

1. Config.daml ファイルの`<insertModule ...></insertModule>`要素内に`<extensionConfig .../>`要素を追加します。
2. `IExtensionConfigModule`クラスに実装します（**_オプション_** 、必須ではありません）。

`<extensionConfig .../>`DAML要素は、あなたのアドインのライセンス タブ外部エクステンション リスト エントリの内容を制御します。製品名とメッセージは、IExtensionConfig 実装内で動的に更新できます（ステータスを示すなど）。製品名とメッセージは、（リスト エントリの）有効なチェック ボックスがクリックされるたびに更新されます。

たとえば、以下に示す DAML は、次の外部エクステンション リスト エントリになります。

![Licensing_3_Extension.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Licence-your-add-in/LIcensing_3_Extension.png "Licensing Extension") 

<!--
Notice that the extensionConfig  `hasExtendedInfo` attribute is set to true. This tells Pro that the Add-in has an `IExtensionConfig` implementation on the Add-in Module. Failure to set the `hasExtendedInfo` attribute to true means that any `IExtensionConfig` implementation on your Add-in Module will be ignored. Add-ins with an `<extensionConfig ... hasExtendedInfo="false"/>` element in the DAML are listed on the licensing tab as permanently enabled (and they cannot be disabled).

Implementing `IExtensionConfig` is covered in detail in the [ProGuide License Your Add-in](ProGuide-License-Your-Add-in).
-->
extensionConfig `hasExtendedInfo` 属性が true に設定されていることに注意してください。これはアドインがアドイン モジュールに `IExtensionConfig` が実装されていることを Pro に通知します。`hasExtendedInfo` 属性を true に設定しないと、アドイン モジュールの `IExtensionConfig` 実装はすべて無視されます。DAML の `<extensionConfig ... hasExtendedInfo="false"/>` 要素を持つアドインは、[ライセンス]タブに永続的に有効になっているものとして一覧表示されます（無効にすることはできません）。

`IExtensionConfig` 実装については、[ProGuide License Your Add-in](ProGuide-License-Your-Add-in) で詳しく説明されています。

<!--
#### JIT Loading
-->
#### JIT 読み込み

<!--
By default, Add-in modules are JIT loaded (`<modules><insertModule .... autoLoad="false">...`). Add-ins that are configurable extensions can also be JIT loaded and do not have to be autoloaded (i.e. `autoLoad="true"`). JIT loaded Add-ins implement custom enabling (or licensing) logic when they are activated. Activation will occur when:

1. Any of your custom UI components is clicked on the UI (button, tab, etc) or shown (e.g. dockpane, pane)
2. The licensing tab of ArcGIS Pro is opened on the backstage.

A convenient place to execute enabling or licensing logic would be in the constructor of your Add-in module. Add-in extension state can be set to one of three values:

* Enabled: Developers should enable underlying add-in functionality.
* Disabled: Developers should disable add-in functionality.
* Unavailable: The extension is disabled and cannot be enabled via backstage. Developers should disable add-in functionality for the entire Pro session (that is, a restart should be required to clear an Unavailable state).

The add-in developer is responsible for determining how the corresponding extension state is propagated within the add-in. The recommended method is to use a condition to enable or disable your Add-in functionality.

For more information on how to implement a configurable extension please consult [ProGuide License Your Add-in](ProGuide-License-Your-Add-in)

-->

デフォルトでは、アドイン モジュールは JIT でロードされます（`<modules><insertModule .... autoLoad="false">...`）。構成可能なエクステンションであるアドインも JIT でロードでき、自動ロードする必要はありません（つまり `autoLoad="true"`）。JIT がロードされたアドインは、アクティブ化されたときにカスタムの有効化（またはライセンス）ロジックを実装します。アクティベーションは次の場合に発生します。

1. カスタム UI コンポーネントのいずれかが UI（ボタン、タブなど）をクリックされるか、表示されます（ドッキング ペイン、ペインなど）
2. ArcGIS Pro の[ライセンス]タブがバックステージで開きます。

有効化またはライセンス ロジックを実行するのに便利な場所は、アドイン モジュールのコンストラクターです。アドイン エクステンション ステートは、次の3つの値のいずれかに設定できます。

* Enabled：開発者は、基盤となるアドイン機能を有効にする必要があります。
* Disabled：開発者はアドイン機能を無効にする必要があります。
* Unavailable：エクステンションは無効になっており、バックステージから有効にすることはできません。開発者は、Pro セッション全体でアドイン機能を無効にする必要があります（つまり、Unavailable ステートをクリアするには再起動が必要です）。

アドイン開発者は、対応するエクステンション ステートがアドイン内でどのように伝播されるかを決定する責任があります。推奨される方法は、コンディションを使用してアドイン機能を有効または無効にすることです。

構成可能なエクステンションを実装する方法の詳細については、[ProGuide License Your Add-in](ProGuide-License-Your-Add-in)を参照してください。


<!--
### Conditions and State
-->
### コンディションとステート

<!--
The framework incorporates a mechanism for triggering the activation of customizations based on user-defined conditions. Unlike classic events or callbacks, the binding between condition and customizations is provided statically—declaratively—using DAML. This mechanism provides a simplified and declarative means for expressing when various GUI elements such as ribbon tabs, dock panes, buttons, and tools should and shouldn’t be visible or enabled within the application. The goal here is to present an uncluttered user interface “tuned” for the activity currently at hand. Using conditions also ensures that code modules and their associated resources are loaded and consumed only when they are relevant. The use of conditions and state also simplifies coding by greatly reducing the need for complex and largely redundant event wiring associated with more traditional models.  

Before discussing how context triggered activation actually works, two important terms need to be defined:  

**State**—States are named Boolean values that symbolize a particular aspect of the application’s overall status; for example, whether a particular view is active, or whether a particular type of feature is selected. States are declared using ordinary character strings. To avoid name collisions, they are typically named using the PlugIn naming convention.   

**Condition**—Conditions are DAML expressions composed of one or more states, such as (A or B), where both A and B are states. Conditions themselves are named so that they can be referenced by those DAML elements that permit the use of conditions; for instance, a custom ribbon tab can automatically become visible when a map view is active, and hidden when any other type of view is active.   

-->
フレームワークには、ユーザー定義のコンディションに基づいてカスタマイズのアクティブ化をトリガーするメカニズムが組み込まれています。従来のイベントやコールバックとは異なり、コンディションとカスタマイズの間のバインディングは、DAML を使用して静的に（宣言的に）提供されます。このメカニズムは、リボン タブ、ドッキング ペイン、ボタン、ツールなどのさまざまな GUI 要素をアプリケーション内で表示または有効にする必要がある場合としない場合を表すための簡略化された宣言型の手段を提供します。ここでの目標は、現在進行中のアクティビティに合わせて「調整」された整頓されたユーザー インターフェイスを提示することです。コンディションを使用すると、コード モジュールとそれに関連するリソースが、関連する場合にのみロードおよび消費されるようになります。

コンテキスト トリガー アクティベーションが実際にどのように機能するかを説明する前に、2 つの重要な用語を定義する必要があります。

**State**—ステートは、アプリケーションの全体的な状況の特定の側面を象徴するブール値を命名しています。たとえば、特定のビューがアクティブであるかどうか、または特定のタイプのフィーチャが選択されているかどうかです。ステートは通常の文字列を使用して宣言されます。名前の衝突を避けるために、通常、プラグインの命名規則を使用して名前が付けられます。

**Condition**—コンディションは、（A または B）などの 1 つ以上のステートで構成されるDAML式であり、A と B の両方がステートです。コンディション自体は、コンディションの使用を許可する DAML 要素から参照できるように名前が付けられています。たとえば、カスタム リボン タブは、マップ ビューがアクティブな場合は自動的に表示され、他のタイプのビューがアクティブな場合は非表示になります。


<!--
#### Declaring State and Condition  
--> 
#### ステートとコンディションの宣言

<!--
State and condition are declared using DAML elements as follows:  

A simple condition (consisting of only one state):
--> 
 ステートとコンディションは、次のように DAML 要素を使用して宣言されます。

単純なコンディション（1 つのステートのみで構成される）：

```xml
  <conditions>
    <insertCondition id="aSimpleCondition">
      <state id="someState"/>
    </insertCondition>
  </conditions>
  
  A more complex condition:
  
  <conditions>
    <insertCondition id="aMoreComplexCondition">
      <and>
        <state id="someState"/>
        <or>
          <state id="someOtherState"/>
          <state id="yetAnotherState"/>
        </or>
      </and>
    </insertCondition>
  </conditions>
```

<!--
The above condition evaluates to (someState AND (someOtherState OR yetAnotherState)).   

Conditions are defined at the root level in the DAML file—outside the scope of any module block—since they are simply expressions (without an active aspect) and do not need to be associated with any controlling module. Conditions should be considered global in scope. The Boolean operators And, Or, and Not can be combined recursively to form complex conditional expressions if necessary, but conditions themselves cannot be used (recursively) in place of states within another condition block.    

Conditions are associated with a particular plug-in using the *condition* attribute. The following XML fragment specifies that this tab should appear whenever the active view is a map view:  
--> 

上記のコンディションは、「someState AND (someOtherState OR yetAnotherState)」と評価されます。

コンディションは、モジュール ブロックのスコープ外の DAML ファイルのルート レベルで定義されます。これは、コンディションが単なる式（アクティブなアスペクトなし）であり、モジュールのコントロールに関連付ける必要がないためです。コンディションは、範囲がグローバルであると見なす必要があります。ブール演算子 And、Or、Not は、必要に応じて再帰的に組み合わせて複雑な条件式を形成できますが、別のコンディション ブロック内のステートの代わりにコンディション自体を（再帰的に）使用することはできません。

コンディションは、*condition* 属性を使用して特定のプラグインに関連付けられます。次の XML フラグメントは、アクティブなビューがマップビューである場合は常に、このタブが表示されるように指定しています。

```xml
  <tab id="myTab" caption="New Tab" condition="esri_mapping_MapView"/>
```

<!--
#### State Activation
--> 
#### ステートのアクティブ化

<!--
The framework defines a fixed set of activation behaviors that can be triggered using conditions. States are maintained in state tables, where state is said to be _activated_ if the state exists in the table, and _deactivated_ otherwise. While the application runs, the state tables within the framework are periodically monitored for changes. When a change is detected, the tables are matched against any conditions currently defined, and the appropriate activation (or deactivation) is triggered in response.  

The following table summarizes the currently defined activation behaviors along with the type of Plugins they apply to:  
-->
フレームワークは、コンディションを使用してトリガーできるアクティブ化動作の固定セットを定義します。ステートはステート テーブルで維持されます。ステートはステートがテーブルに存在する場合は _activated_ 、それ以外の場合は _deactivated_ と呼ばれます。アプリケーションの実行中、フレームワーク内のステート テーブルは定期的に変更がないか監視されます。変更が検出されると、テーブルは現在定義されているコンディションと照合され、それに応じて適切なactivated（またはdeactivated）がトリガーされます。

次の表は、現在定義されているアクティベーション動作と、それらが適用されるプラグインのタイプをまとめたものです。

<!--
<table>
	<tr>
		<th width ="25%">Plugin Type</th><th width="75%">Framework Provided Activation</th>
	</tr>
         <tr>
		<td>BackStage</td><td>BackStage tabs, like Controls, are disabled if they specify a condition that is not satisfied.</td>
	</tr>
        <tr>
		<td>Controls (Buttons, Tools, etc.)</td><td>Control plug-ins are enabled and disabled based on their associated condition. The Control Plugin object will not be loaded or created until the condition is initially met, and thereafter, OnUpdate will not be called unless the supplied context is currently satisfied. Note that the loadOnClick attribute is checked after the condition, so loadOnClick controls will still appear disabled if their condition hasn’t yet been satisfied. <br> Buttons and check boxes also have a checkedCondition whereby their checked state is automatically set based on their specified condition.</td>
	</tr>      
        <tr>
		<td>Module</td><td>A module can load based on a condition. Instead of listening for an event which requires an active object, a module can automatically load when a state becomes active. Modules are not unloaded when the state deactivates.</td>
	</tr>
        <tr>
		<td>Property Sheet Page</td><td>Pages that specify a condition will not appear in a property sheet if the condition is not met.</td>
	</tr>
	<tr>
		<td>Ribbon Tab</td><td>Tab is shown or hidden based on the associated condition.  When the tab first appears, other objects that appear on the tab may load if they are visible.</td>
	</tr>
</table>

-->
<table>
	<tr>
		<th width ="25%">プラグイン タイプ</th><th width="75%">フレームワークが提供するアクティベーション</th>
	</tr>
         <tr>
		<td>バックステージ</td><td>コントロールなどのバックステージ タブは、満たされないコンディションを指定すると無効になります。
</td>
	</tr>
        <tr>
		<td>コントロール（ボタン、ツールなど）</td><td>コントロール プラグインは、関連するコンディションに基づいて有効または無効になります。Control Plugin オブジェクトは、コンディションが最初に満たされるまでロードまたは作成されません。その後、指定されたコンテキストが現在満たされない限り、OnUpdate は呼び出されません。loadOnClick 属性はコンディションの後にチェックされるため、loadOnClick コントロールは、コンディションがまだ満たされていない場合でも無効になっているように見えることに注意してください。<br> ボタンとチェックボックスにも checkedCondition があり、指定されたコンディションに基づいてチェック状態が自動的に設定されます。</td>
	</tr>      
        <tr>
		<td>モジュール</td><td>モジュールは、コンディションに基づいてロードできます。アクティブ オブジェクトを必要とするイベントをリッスンする代わりに、ステートがアクティブになるとモジュールを自動的にロードできます。 ステートが非アクティブ化されても、モジュールはアンロードされません。</td>
	</tr>
        <tr>
		<td>プロパティ シート ページ</td><td>コンディションが満たされない場合、コンディションを指定するページはプロパティ シートに表示されません。
</td>
	</tr>
	<tr>
		<td>リボン タブ</td><td>タブは、関連するコンディションに基づいて表示または非表示になります。タブが最初に表示されたときに、タブに表示されている他のオブジェクトが表示されている場合は、それらが読み込まれることがあります。</td>
	</tr>
</table>

<!--
#### Implicit and Explicit State  
-->
#### 暗黙的および明示的なステート  

<!--
States can be either implicit or explicit. Implicit states are those that are intrinsically defined and controlled by the framework itself; these states are activated and deactivated automatically.   

The framework currently defines the following implicit states:  
-->
ステートは暗黙的または明示的のいずれかです。暗黙のステートとは、フレームワーク自体によって本質的に定義およびコントロールされるステートです。これらのステートは自動的にアクティブ化および非アクティブ化されます。

<!--
<table>
	<tr>
		<th width="25%">Implicit State</th><th width="75%"">Details</th>
	</tr>
	<tr>
		<td>Active Pane</td><td>The ID of the active pane is designated as an implicit state and activated when the pane is active.</td>
	</tr>
        <tr>
		<td>Active Tab</td><td>The ID of the active Tab is designated as an implicit state and activated when the tab is active.</td>
	</tr>
        <tr>
		<td>Active Tool</td><td>The ID of the active tool is designated as an implicit state and activated when the tool is active.</td>
	</tr>
	<tr>
		<td>Module Loaded</td><td>When a module is loaded, its ID is designated as an implicit state and activated. When unloaded, its ID is deactivated.</td>
	</tr>
</table>

-->
<table>
	<tr>
		<th width="25%">暗黙的なステート</th><th width="75%">詳細</th>
	</tr>
	<tr>
		<td>アクティブ ペイン</td><td>アクティブなペインの ID は暗黙的なステートとして指定され、ペインがアクティブになるとアクティブになります。
</td>
	</tr>
        <tr>
		<td>アクティブ タブ</td><td>アクティブなタブの ID は暗黙的なステートとして指定され、タブがアクティブになるとアクティブになります。
</td>
	</tr>
        <tr>
		<td>アクティブ ツール</td><td>アクティブなツールの ID は暗黙的なステートとして指定され、ツールがアクティブになるとアクティブになります。
</td>
	</tr>
	<tr>
		<td>モジュール ロード</td><td>モジュールがロードされると、その ID は暗黙的なステートとして指定され、アクティブ化されます。アンロードされると、その ID は非アクティブ化されます。</td>
	</tr>
</table>

<!--
Explicit states are set manually using developer supplied code. The meanings of these states are usually defined by the developer and used to identify more specific types of context such as custom modes (“I’m editing”) or a custom status (“a raster layer is selected in the TOC”).   
-->
明示的なステートは、開発者が提供するコードを使用して手動で設定されます。これらのステートの意味は通常、開発者によって定義され、カスタム モード（「編集中」）やカスタム ステータス（「ラスター レイヤーが TOC で選択されている」）など、より具体的なタイプのコンテキストを識別するために使用されます。

<!--
Explicit state changes are made by calling Activate or Deactivate on the State object:  
-->
明示的なステート変更は、State オブジェクトで Activate または Deactivate を呼び出すことによって行われます。

```C#
  // Called when a raster layer is selected.
  State.Activate("esri_core_RasterLayerSelected");  
  
  // Called when editing mode is exited.
  State.Deactivate("esri_core_EditingModeExited");  
```

<!--
#### Locality of State  

--> 
#### ステートの場所 
<!--
State tables are maintained at two levels within the framework: application level state, and pane level state. Each pane may have state that is relevant only to that instance and should not be altered if the user simply switches to another pane—for example, the current selection or current tool. For this reason, each pane instance maintains its own state table accessible via the Pane class:  
--> 
ステート テーブルは、フレームワーク内の2つのレベル（アプリケーション レベルのステートとペイン レベルのステート）で維持されます。各ペインには、そのインスタンスにのみ関連するステートが含まれている場合があり、ユーザーが単に別のペイン（現在の選択や現在のツールなど）に切り替えた場合は変更しないでください。このため、各ペイン インスタンスは、Pane クラスを介してアクセスできる独自のステート テーブルを維持します。

```C#
  // Deactivate a state associated with a particular view.
  Pane.State.Deactivate("esri_mapping_FeatureSelected");  
```

<!--
Application level state contains global state relevant to the application as a whole such as the currently active view, or whether a particular module is currently loaded.  Application level state is accessed via the *Application* class.
--> 
アプリケーション レベルのステートには、現在アクティブなビューや、特定のモジュールが現在ロードされているかどうかなど、アプリケーション全体に関連するグローバル ステートが含まれます。アプリケーションレベルのステートには、*Application* クラスを介してアクセスします。

```C#
  // Activate a state associated the application as a whole.
  Application.State.Activate("esri_mapping_DigitizerEnabled");  
```

<!--
During condition matching, the framework will always consider the state associated with application level, as well as the state associated with the currently active pane. Thus, a condition will be satisfied if its expression evaluates positively on the combination of these two tables. It is important to activate or deactivate state at the appropriate level (depending on the type of state). 

Consult the [ConditionQuery](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConditionQuery) community sample to find out more about conditions and states. 
--> 
コンディションの一致中、フレームワークは常にアプリケーション レベルに関連付けられたステートと、現在アクティブなペインに関連付けられたステートを考慮します。したがって、その式がこれら2つのテーブルの組み合わせで肯定的に評価される場合、コンディションは満たされます。適切なレベルでステートをアクティブ化または非アクティブ化することが重要です（ステートのタイプに応じて）。

コンディションとステートの詳細については、[ConditionQuery](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConditionQuery) コミュニティ サンプルを参照してください。


<!--
### Component Categories
--> 
### コンポーネント カテゴリ

<!--
The framework supports a mechanism for registering components in a specific category. This mechanism relies on DAML declarations instead of registry settings. Pro contains a set of predefined categories (such as `esri_editing_construction_point`, `esri_editing_construction_polyline`, `esri_editing_construction_polygon` which are used in the creation of construction tools) but developers can also create their own categories.
--> 

フレームワークは、特定のカテゴリにコンポーネントを登録するためのメカニズムをサポートしています。このメカニズムは、レジストリ設定ではなく DAML 宣言に依存しています。Pro は（作図ツールの作成に使用される `esri_editing_construction_point`, `esri_editing_construction_polyline`, `esri_editing_construction_polygon` のような）定義済みカテゴリのセットが含まれていますが、開発者は独自のカテゴリを作成することができます。

#### categoryRefID  

<!--
To register a DAML command (such as a button) within a Pro category use the `categoryRefID` attribute which should contain the id of the target category. In the example below, a tool is registering in the Editor construction tools category for polygons:
--> 
Pro カテゴリ内にDAMLコマンド（ボタンなど）を登録するには、ターゲットカテゴリのIDを含む必要がある`categoryRefID`属性を使用します。以下の例では、ツールがポリゴンの編集作図ツールカテゴリに登録されています。

```xml
 <controls>
   <tool ... categoryRefID="esri_editing_construction_polygon" caption="Buffered Line">
     <tooltip heading="Buffered Line">
               Create a polygon with a fixed buffer.<disabledText /></tooltip>
     <content toolOptionsID="ConstructionToolWithOptions_BufferedLineToolOptions" />
   </tool>
 ...
```

<!--
At runtime, the editor will scan its construction tool categories (for point, polyline, polygon, etc.) and add instances of the construction tools it finds to the appropriate construction tool palettes on the create features dockpane. This use of categories allows Pro to dynamically configure various of its menus and options depending on which commands it finds registered in which categories.
-->
実行時に、編集は作図ツールのカテゴリ（ポイント、ポリライン、ポリゴンなど）をスキャンし、見つかった作図ツールのインスタンスを、フィーチャ作成ドッキング ペインの適切な作図ツール パレットに追加します。このカテゴリの使用により、Pro は、どのコマンドがどのカテゴリに登録されているかによって、さまざまなメニューとオプションを動的に構成できます。

![Editor construction tool sample](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/ConstructionToolOptions_1.png)


<!--
A particular category may also allow participants in the category to provide custom data in the form of a `<content .../>` xml subelement. What that custom data is and its format is _category dependent_. Returning to our Editor construction tool example, construction tool commands can provide a `toolOptionsID` via the (category) "content" subelement. The Editor will launch (your) construction tool options view (assuming you provided one) using the provided `toolOptionsID` to lookup the view in its `esri_editing_tool_options` category. The DAML entry in the Config.daml looks similar to this:
-->
特定のカテゴリでは、カテゴリの参加者が `<content .../>`xml サブ要素の形式でカスタムデータを提供することもできます。そのカスタムデータは何か、その形式はカテゴリによって異なります。編集作図ツールの例に戻ると、作図ツールコマンドは`toolOptionsID`、（カテゴリ）「content」サブ要素を介して提供されます。編集は、提供された `toolOptionsID` を使用して（提供されたものを想定して）作図ツールオプションビューを起動し、その `esri_editing_tool_options` カテゴリでビューを検索します。Config.damlのDAMLエントリは次のようになります。

```xml
 <controls>
    <controls>
   <tool ... categoryRefID="esri_editing_construction_polygon" caption="Buffered Line">
     ...
     <content toolOptionsID="ConstructionToolWithOptions_BufferedLineToolOptions" />
   </tool>
 ...
    ...
    </controls>
   </insertModule>
<modules/>
<categories>
    <!-- the options view model + view are registered in the "esri_editing_tool_options" 
         category -->
    <updateCategory refID="esri_editing_tool_options">
      <insertComponent id="ConstructionToolWithOptions_BufferedLineToolOptions" ...>
        <content className="BufferedLineToolOptionsView" />
      </insertComponent>
  ...
```

<!--
&#40;The complete example can be found in the [Editor Construction Tool With Options sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Editing/ConstructionToolWithOptions/Config.daml)&#41;
-->
&#40;完全な例は [Editor Construction Tool With Options sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Editing/ConstructionToolWithOptions/Config.daml) にあります&#41;

#### insertComponent  
<!--
While commands use the `categoryRefID` attribute (basically most any DAML element that can be hosted on the ribbon is considered a command but the most common commands are buttons and tools), custom content that needs to register in a category uses an `<insertComponent ...>` element. 

Note that the custom "BufferedLineToolOptions" uses an `<insertComponent ...>` element to register its custom UI within the `esri_editing_tool_options` category &#40;BufferedLineToolOptions is using an "embeddable control" - see [ProGuide Using Embeddable Controls](ProGuide-Using-Embeddable-Controls) for more information&#41;. To add components into a category add a `<categories>` section to the Config.daml containing an `<updateCategory ...>` child element identified with the id or "refID" of the category to be updated and add an <insertComponent ...> child element, one per content element to be registered. 

If the content being registered consists of a "ViewModel-View" pair as is the case with embeddable controls then the `<insertComponent ...>` element id will identify the **ViewModel**. It must have a child `<content...>` element with a `className` attribute to identify the **View**.
-->
コマンドは `categoryRefID` 属性を使用しますが（基本的に、リボンでホストできるほとんどのDAML要素はコマンドと見なされますが、最も一般的なコマンドはボタンとツールです）、カテゴリに登録する必要があるカスタムコンテンツは `<insertComponent ...>` 要素を使用します。

カスタムの「BufferedLineToolOptions」は `<insertComponent ...>` 要素を使用してカスタム UI を `esri_editing_tool_options` カテゴリ内に登録することに注意してください（BufferedLineToolOptions は「埋め込み可能なコントロール」を使用しています。詳細については、[ProGuide Using Embeddable Controls](ProGuide-Using-Embeddable-Controls) を参照してください）。コンポーネントをカテゴリに追加するには、更新するカテゴリの ID または「refID」で識別される `<updateCategory ...>` 子要素を含む `<categories>` セクションを Config.daml に追加し、登録するコンテンツ要素ごとに1つずつ <insertComponent ...> 子要素を追加します。

埋め込み可能なコントロールの場合のように、登録されているコンテンツが「ViewModel-View」ペアで構成されている場合、`<insertComponent ...>` 要素 ID は**ViewModel** を識別します。**View** を識別するには `className` 属性を持つ子 `<content...>` 要素が必要です。

```xml
<categories>
  <!-- A custom embeddable control is added to the "esri_editing_tool_options" category to
      allow the Buffered Line construction tool to show a custom options UI on the 
      create dock pane -->
    <updateCategory refID="esri_editing_tool_options">
      <!-- This is the View model -->
      <insertComponent id="ConstructionToolWithOptions_BufferedLineToolOptions" 
          className="BufferedLineToolOptionsViewModel">
        <!-- This is the View (User Control) -->
        <content className="BufferedLineToolOptionsView" />
      </insertComponent>
```

<!--
When the buffered line tool is activated on the create features dockpane its `esri_editing_tool_options` embeddable control is activated by the editor allowing users to type in a specific buffer distance:
-->
バッファー ライン ツールがフィーチャ作成ドッキング ペイン`esri_editing_tool_options` でアクティブ化されると、その埋め込み可能なコントロールが編集によってアクティブ化され、ユーザーは特定のバッファ距離を入力できるようになります。

![Editor construction tool sample](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/ConstructionToolOptions_2.png)

<!--
#### Custom Categories
-->
#### カスタム カテゴリ

<!--
Developers can make their own categories in DAML and can register their own components within them. First the custom category is declared in the DAML. The category is **purely declarative** — it has **no active portion (code behind)**. The following DAML fragment shows an example category declaration for a category called "ProjectContainers":  
-->
開発者は、DAML で独自のカテゴリを作成し、その中に独自のコンポーネントを登録できます。最初に、カスタム カテゴリがDAMLで宣言されます。カテゴリは**純粋な宣言型**であり、**アクティブな部分（コードビハインド）はありません**。次の DAML フラグメントは、「ProjectContainers」と呼ばれるカテゴリのカテゴリ宣言の例を示しています。

```xml
  <categories>
    <insertCategory id="ProjectContainers"/>
  </categories>
```

<!--
Custom components (whether generic C# classes, embeddable controls, etc.) register their type in the category within their config.daml using the `<insertComponent ...>` element as previously described. The requirements for what it "means" to be registered in your category, i.e. the contract, are defined by the category creator (i.e. "you"). The contract can be defined as an abstract class or an interface. In this example, the ProjectContainers category uses an abstract class, ProjectItemContainers, for the contract from which category components must derive and implement/override. The name is completely arbitrary.
-->
カスタム コンポーネント（汎用 C# クラス、埋め込み可能なコントロールなど）は、前述のように `<insertComponent ...>` 要素を使用して、config.daml 内のカテゴリにタイプを登録します。カテゴリに登録されると「定める」要件、つまりコントラクトは、カテゴリの作成者（つまり「あなた」）によって定義されます。コントラクトは、抽象クラスまたはインターフェースとして定義できます。この例では、ProjectContainers カテゴリは、カテゴリ コンポーネントが派生し、実装/オーバーライドする必要があるコントラクトに抽象クラス ProjectItemContainers を使用します。名前は完全に任意です。

```cs
//ProjectContainers components must derive from "ProjectItemContainers"
public abstract class ProjectItemContainers {
   public virtual string Foo(string name, string path, string type, string data);
}
```

<!--
To create a category component for ProjectContainers, we implement our custom MapContainer class and it must inherit from ProjectItemContainers. It implements (overrides) the relevant virtual methods - `Foo()` in this case. If an interface were being used as the contract the MapContainer class would be expected to implement the interface.
-->
ProjectContainers のカテゴリ コンポーネントを作成するには、カスタム MapContainer クラスを実装し、ProjectItemContainers から継承する必要があります。この場合、これは関連する仮想メソッド `Foo()` を実装（オーバーライド）します。インターフェイスがコントラクトとして使用されている場合、MapContainer クラスはインターフェイスを実装することが期待されます。

```cs
  //Derive from ProjectItemContainer 
  public sealed class MapContainer : ProjectItemContainer {
    . . .

    public override Item Foo(string name, string path, string type, string data) {
       //TODO implement Foo as required
    }
```

<!--
The completed MapContainer class in our add-in is registered with the category in the config.daml within a `<categories>` section and `<insertComponent ...>` element as previously described.
-->
アドインで完成した MapContainer クラスは、前述のように、`<categories>` セクションと `<insertComponent ...>` 要素内の config.daml のカテゴリに登録されます。

```xml
<categories>
  <updateCategory refID="ProjectContainers">
    <!-- our custom MapContainer class that derives from ProjectItemContainer -->
    <insertComponent id="MapContainer" className="MapContainer">
      <content type="Map" displayName="Maps"/>
    </insertComponent>
  </updateCategory>
</categories>
```

<!--
At run time, the creator of the ProjectContainers category enumerates all registered components using the framework provided [Categories.GetComponentElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10080.html) method. The components can be in the same or different add-ins. The `Categories.GetComponentElements` is typically called early in an add-in's lifecycle (eg within Module.Initialize) and _should only be called **once**_. Components cannot dynamically register themselves within a category so there is no point calling this method repeatedly within a session. Pass in the id to your component category as the parameter to the GetComponentElements method ("ProjectContainers" in this case). GetComponentElements returns a  `ArcGIS.Desktop.Framework.ComponentElement` instance &#40;API reference [topic10086.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10086.html)&#41; for each entry it finds within the given category.

Test each returned component element for the presence of your contract (whether interface or abstract class or both). When a component is returned, you can also call `ComponentElement.GetContent()` to get a `Systm.DAML.Linq.XElement` for the content subelement node (if present) or use `component.ReadAttribute` to read an attribute value directly off the content element. Call `ComponentElement.CreateComponent()` to instantiate a new instance of the component (in this case an instance of our "MapContainer" class). If the CreateComponent call fails, an exception will be thrown.
-->
実行時に、ProjectContainers カテゴリの作成者は、フレームワークが提供する[Categories.GetComponentElements](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10080.html) メソッドを使用して、登録されているすべてのコンポーネントを列挙します。コンポーネントは、同じまたは異なるアドインに含めることができます。`Categories.GetComponentElements` は通常、アドインのライフサイクルの早い段階（Module.Initialize 内など）で呼び出され、_**1回**だけ呼び出す必要があります_。コンポーネントはカテゴリ内で動的に登録できないため、セッション内でこのメソッドを繰り返し呼び出す意味はありません。GetComponentElements メソッド（この場合は「ProjectContainers」）のパラメーターとして、ID をコンポーネントカテゴリに渡します。GetComponentElements は、指定されたカテゴリ内で見つかったエントリごとに、`ArcGIS.Desktop.Framework.ComponentElement`インスタンス&#40;API リファレンス [topic10086.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10086.html) &#41;を返します。

返された各コンポーネント要素をテストして、コントラクトの存在を確認します（インターフェイスまたは抽象クラス、あるいはその両方）。コンポーネントが返されるときに、`ComponentElement.GetContent()` を呼び出して `Systm.DAML.Linq.XElement` コンテンツ サブ要素ノード（存在する場合）を取得するか、`component.ReadAttribute` を使用してコンテンツ要素から直接属性値を読み取ることもできます。コンポーネントの新しいインスタンス（この場合は「MapContainer」クラスのインスタンス）をインスタンス化するために `ComponentElement.CreateComponent()` を呼び出します。CreateComponent 呼び出しが失敗した場合、例外がスローされます。

```C#
  Collection<ArcGIS.Desktop.Framework.ComponentElement> components;
  components = Categories.GetComponentElements("ProjectContainers");
  
  // Check the components
  foreach (ComponentElement component in components)
  {
    //read the value of the <content type="" ...> attribute
    string value = component.ReadAttribute("type");
    if (value != key)
      continue;//category components that do not provide a "type" are skipped
  
    //ProjectItemContainers have a two stage creation mechanism
    ProjectItemContainer container = null;
    try
    {
      //test the component element for "ProjectItemContainer"
      container = component.CreateComponent() as ProjectItemContainer;
      if (container == null) {//"container" is NOT a ProjectItemContainer
        continue;//Skip component - throw exception etc
      //TODO - hold on to the instance of your ProjectItemContainer, eg in 
      //a list...
```

<!--
Two fully worked examples of custom categories are available in the Pro SDK Samples:
-->
カスタム カテゴリの 2 つの完全に機能する例は Pro SDK サンプルにあります。
 * [Configure Gallery](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigureGallery)
 * [Custom Categories](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CustomCategories)


<!--
**Configure Gallery** shows implementation of a custom category to configure the loading of buttons and tools into a gallery on Pro's ribbon. **Custom Categories** shows implementation of a custom category to configure a Pro Window.
-->
**Configure Gallery** は、ボタンとツールを Pro のリボンのギャラリーに構成ロードするためのカスタム カテゴリの実装を示しています。**Custom Categories** は、Pro ウィンドウを構成するためのカスタム カテゴリの実装を示しています。

<!--
## Daml Elements  
-->
## Daml 要素

<!--
### Backstage  
-->
### バックステージ

<!--
Backstage is a full-screen user interface view that exposes additional functionality for the application and current project. Backstage consists of tabs and buttons. Each tab is scoped to a particular task and presents its own user interface. Buttons are simply commands that perform an operation and have no additional user interface in the backstage.  
-->
バックステージは、アプリケーションと現在のプロジェクトの追加機能を公開するフル スクリーンのユーザー インターフェイス ビューです。バックステージはタブとボタンで構成されています。各タブは特定のタスクにスコープされ、独自のユーザー インターフェイスを表示します。ボタンは、操作を実行する単なるコマンドであり、バックステージに追加のユーザー インターフェイスはありません。

![BackstageNew.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/BackstageNew.png "Backstage tabs and buttons")  
 
<!-- 
Backstage tabs are also contextual and will appear disabled if they specify a condition that has not been satisfied.  

Like panes, dock panes, and property pages, a custom backstage tab has two components: a component class that derives from *BackstageTab* and a view class that derives from *FrameworkElement*, typically a UserControl. Backstage tabs must be defined in DAML.  
-->
バックステージのタブも状況に応じて表示され、満たされていないコンディションを指定すると無効になります。

ペイン、ドッキング ペイン、およびプロパティ ページと同様に、カスタムのバックステージ タブには、2 つのコンポーネントがあります。*BackstageTab* から派生するコンポーネント クラスと、*FrameworkElement* から派生するビュー クラス（通常はUserControl）です。バックステージ タブは DAML で定義する必要があります。

```xml
  <backstage>
    <insertButton refID="acme_Save"/>
    <insertTab id="acme_Open"
                caption="Open"
                className="AcmeOpenProjectCmd"
                keytip="OO">
      <content className="AcmeOpenProjectView"/>
    </insertTab>
    <insertButton refID="acme_Exit"/>
  </backstage>
```

<!--
### Container controls
-->
### コンテナ コントロール

<!--
All the ribbon controls you've seen so far have been declared under the controls element as they represent individual controls. The remaining ribbon controls are container controls, meaning they hold a collection of controls. For example, a menu is a list of controls. Each type of container control has its own section in DAML.
-->
目に見えるすべてのリボン コントロールは、個々のコントロールを表すため、controls要素の下で宣言されています。残りのリボン コントロールはコンテナ コントロールです。つまり、コントロールのコレクションを保持します。たとえば、メニューはコントロールのリストです。各タイプのコンテナ コントロールには、DAML に独自のセクションがあります。

<!--
#### Gallery
-->
#### ギャラリー

<!--
A Gallery is a control that displays a collection of related items or commands on the ribbon. If there are too many items in the gallery, an expand arrow is provided to display the rest of the collection in an expanded pane. Galleries typically provide a richer representation of the choices offered, each often representing a preview of the result if chosen. Galleries can be organized to show multiple rows and columns simultaneously and are excellent choices when you don’t want to be constrained by the smaller one dimensional area offered by a menu.  

The following image shows the Basemap drop-down gallery:  
-->
ギャラリーは、関連するアイテムまたはコマンドのコレクションをリボンに表示するコントロールです。ギャラリー内のアイテムが多すぎる場合は、展開矢印が表示され、コレクションの残りの部分が展開されたペインに表示されます。ギャラリーは通常、提供される選択肢のより豊富な表現を提供し、それぞれが選択された場合の結果のプレビューを表すことがよくあります。ギャラリーは、複数の行と列を同時に表示するように編成でき、メニューによって提供される小さな1次元領域に制約されたくない場合に最適です。

次の画像は、ベースマップのドロップ ダウン ギャラリーを示しています。

![Basemap2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Basemap2.png "Basemap drop-down gallery")  

<!--
Galleries can present a condensed grid on the ribbon using the in-line gallery representation. The items presented in this fashion are often either the most common or most recently used items depending on the implementation. The following image shows the Layer Templates in-line gallery:  
-->
ギャラリーは、インライン ギャラリー表現を使用して、リボン上に凝縮されたグリッドを表示できます。この方法で提示されるアイテムは、実装に応じて、最も一般的なアイテムまたは最近使用されたアイテムのいずれかであることがよくあります。次の画像は、レイヤー テンプレートのインライン ギャラリーを示しています。

![LayerTemplates2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/LayerTemplates2.png "Layer Templates inline gallery")  

<!--
The actual contents of a gallery are populated at run time. Relatively static aspects such as the caption, drop-down image, item size constraint, ToolTip, and so on, are specified declaratively. The *itemSizeString* is used to specify the maximum width of items displayed in the gallery.
-->
ギャラリーの実際のコンテンツは、実行時に入力されます。キャプション、ドロップ ダウン イメージ、アイテム サイズの制約、ツール チップなどの比較的静的な側面は、宣言的に指定されます。*itemSizeString* がギャラリーに表示される項目の最大幅を指定するために使用されます。

```xml
 <gallery id="esri_mapping_basemapGallery" className="Ribbon.BasemapGalleryViewModel"
   caption="Basemap" extendedCaption="Choose basemap" keytip="BM" 
   itemsInRow="3" helpContextID="" loadingMessage="Loading..." 
   itemWidth="140" itemHeight="115" 
   dataTemplateFile=
     "pack://application:,,,/ArcGIS.Desktop.Mapping;component/Map/Ribbon/GalleryTemplates.xaml"
   templateID="BaseMapTemplate" showItemCaption="true" showItemCaptionBelow="true"
   resizable="true" condition="esri_mapping_BasemapGalleryCondition"
   largeImage="Images/Basemap32.png">
   <tooltip heading="">
    Choose a basemap for your map. The basemap is the reference data that displays under the notes and other 
    GIS data you have added to the map.<disabledText></disabledText>
   </tooltip>
 </gallery>
```

<!--
Gallery items are typically modeled through the *GalleryItem* class. *GalleryItems* have the following properties: *Icon, LargeIcon, Text, Group, and Tooltip*. Custom *GalleryItems* can be created through inheritance to encapsulate any additional properties and/or behavior as needed. Gallery items are represented in the UI via an ItemTemplate.

To better support a responsive UI experience, the framework provides a waiting spinner and loading message on the gallery’s drop-down list when it's trying to asynchronously load a large number of items. The *LoadingMessage* can be updated at run time or set statically using the *loadingMessage* attribute. Note, to get this default behavior, no heavy code should be put in the gallery’s constructor since it will block the UI thread and prevent the spinner from appearing. The loading message only appears in drop-down galleries (not in in-line galleries).  

All items added to the ItemCollection must be created on the main UI thread as these ultimately become the content of buttons added to the gallery pop-up control.  

Galleries are declared in DAML under the *galleries* element.  
-->
ギャラリー アイテムは通常、*GalleryItem* クラスを介してモデル化されます。*GalleryItem* には、*Icon, LargeIcon, Text, Group, Tooltip* のプロパティがあります。カスタム *GalleryItems* は、必要に応じて追加のプロパティや動作をカプセル化するために継承を通じて作成できます。ギャラリー アイテムは、ItemTemplate を介して UI に表示されます。

レスポンシブ UI エクスペリエンスをより適切にサポートするために、フレームワークは、多数のアイテムを非同期でロードしようとしているときに、待機中のスピナーとロード メッセージをギャラリーのドロップ ダウン リストに提供します。*LoadingMessage* は、実行時に更新するか、*LoadingMessage* 属性を使用して静的に設定できます。このデフォルトの動作を取得するには、UI スレッドをブロックし、スピナーが表示されないようにするため、ギャラリーのコンストラクターに重いコードを配置しないでください。読み込みメッセージは、ドロップ ダウン ギャラリーにのみ表示されます（インライン ギャラリーには表示されません）。

ItemCollection に追加されたすべてのアイテムは、最終的にギャラリー ポップアップ コントロールに追加されたボタンのコンテンツになるため、メイン UI スレッドで作成する必要があります。

ギャラリーは、DAML の *galleries* 要素の下で宣言されます。

```xml
  <gallery id="acme_MapGallery" 
     className="acme_Maps"    
     caption="Maps" 
     itemsInRow="3" 
     itemWidth="140" 
     dataTemplateFile="pack://application:,,,/Acme;component/Styles/GalleryTemplates.xaml" 
     templateID="BaseMapTemplate" 
     showItemCaption="true" 
     resizable="true" 
     largeImage="Images\Basemap32.png">
    <tooltip>Choose a map.</tooltip>
    <button refID="acme_Button1"/>
    <button refID="acme_Button2"/>
  </gallery>
```

<!--
Galleries can also have a menu presenting additional options. This menu can contain another nested gallery.  

Galleries are implemented by inheriting from the framework Gallery base class.   
-->
ギャラリーには、追加のオプションを表示するメニューを含めることもできます。このメニューには、別のネストされたギャラリーを含めることができます。

ギャラリーは、フレームワークの Gallery 基底クラスから継承することによって実装されます。
```C#
  sealed class MapGallery : ArcGIS.Desktop.Framework.Contracts.Gallery
  {
    private bool _initialized;
  
    protected override void OnDropDownOpened()
    {
      LoadItems();
    }
  
    private void LoadItems()
    {
      if (_initialized)
        return;
  
      for (int x = 0; x < 28; x++)
      {
        GalleryItem galleryItem = new GalleryItem("GalleryItem " + x.ToString(), 
              null, "tip: " + x.ToString());
        this.Add(galleryItem);
      }
      _initialized = true;
    }
  
    protected override void OnClick(GalleryItem item)
    {
      System.Windows.MessageBox.Show(item.Text);
    }
  }
```

<!--
Galleries can specify a custom template in their declaration. A simple default template is used for all galleries that do not specify one. This template assumes a collection of *GalleryItems*; if you're using your own item template, you can fill the collection with whatever type is appropriate. Note, when specifying a custom template, you must list the file and its key. 

Given the previous example:
-->
ギャラリーは、宣言でカスタム テンプレートを指定できます。単純なデフォルト テンプレートは、1 つを指定しないすべてのギャラリーに使用されます。このテンプレートは、*GalleryItems* のコレクションを想定しています。独自のアイテム テンプレートを使用している場合は、適切なタイプでコレクションを埋めることができます。カスタム テンプレートを指定するときは、ファイルとそのキーをリストする必要があることに注意してください。

前の例を考えると：

```xml
  <gallery id="esri_mapping_basemapGallery" ...
   dataTemplateFile="pack://application:,,,/ArcGIS.Desktop.Mapping;component/Map/Ribbon/GalleryTemplates.xaml"
   templateID="BaseMapTemplate">
       <tooltip heading="">
              ...
       </tooltip>
  </gallery>
``` 

<!--
This gallery uses a DataTemplate `GalleryTemplates.xaml` that has the key `BaseMapTemplate`. The template might look something like this:
-->
このギャラリーは、キー `BaseMapTemplate` を持つ DataTemplate `GalleryTemplates.xaml` を使用します。テンプレートは次のようになります。

```xml
  <!-- In GalleryTemplates.xaml -->
  
  <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation">
  
  <DataTemplate x:Key="BaseMapTemplate">
    <Grid>
      <StackPanel Orientation="Vertical" Margin="5,0,5,0">
        <Grid Margin="5">
          <Image Source="{Binding Thumbnail}" MaxHeight="87" MaxWidth="120">
            <Image.Effect>
              <DropShadowEffect Color="#FF565454" Opacity="0.4" />
            </Image.Effect>
          </Image>
        </Grid>
        <TextBlock Text="{Binding Title}" HorizontalAlignment="Center" />
      </StackPanel>
    </Grid>
  </DataTemplate>
  
  ...
```

<!--
Alternatively, you can create a public DataTemplateSelector and specify its resource key as templateID if you have more than one data template for your data.  To do that, you need to implement a [DataTemplateSelector](https://msdn.microsoft.com/en-us/library/system.windows.controls.datatemplateselector(v=vs.110).aspx) class, for example:
-->
または、データに複数のデータ テンプレートがある場合は、パブリック DataTemplateSelector を作成し、そのリソース キーを templateID として指定できます。これを行うには、次のような [DataTemplateSelector](https://msdn.microsoft.com/en-us/library/system.windows.controls.datatemplateselector(v=vs.110).aspx) クラスを実装する必要があります。

```c#
  public class BaseMapTemplateSelector : System.Windows.Controls.DataTemplateSelector
  {
    public DataTemplate BaseMapTemplate { get; set; }
    public DataTemplate OtherMapTemplate { get; set; }

    public BaseMapTemplateSelector(){}
    ///<summary>When overridden in a derived class, returns a System.Windows.DataTemplate 
    ///based on custom logic.</summary>
    ///<returns>Returns a System.Windows.DataTemplate or null. The default value is null.
    ///</returns>    
    public override DataTemplate SelectTemplate(object item, DependencyObject container)
    {
      BaseMap basemap = item as BaseMap;
      if (basemap != null)
        return this.BaseMapTemplate;

      return this.OtherMapTemplate;
    }
  }

```

<!--
The DataTemplateSelector will specify which template to use in GalleryTemplates.xaml
-->
DataTemplateSelector は、GalleryTemplates.xaml で使用するテンプレートを指定します。

```xml
  <DataTemplate x:Key="BaseMapTemplate">
    ...
  </DataTemplate>
  <DataTemplate x:Key="OtherMapTemplate">
   ...
  </DataTemplate>
  
  <testAppGallery:BaseMapTemplateSelector 
       BaseMapTemplate="{StaticResource BaseMapTemplate}"
       OtherMapTemplate="{StaticResource OtherMapTemplate}"
       x:Key="BaseMapTemplateSelector"/>
  
```

<!--
Now specify the resource key as the *templateID*: templateID="BaseMapTemplateSelector".
-->
次に、リソース キーを *templateID*: templateID="BaseMapTemplateSelector" として指定します。

```xml
  <!-- DAML -->
  <gallery id="esri_mapping_basemapGallery" ... 
     dataTemplateFile="..." templateID="BaseMapTemplateSelector">
  </gallery>
```

<!--
Note data template or template selector can also be set in Gallery or ComboBox’s baseclass through:
-->
データ テンプレートまたはテンプレート セレクターは、Gallery または ComboBox の基底クラスで次の方法で設定することもできます。

```c#
  public object ItemTemplate { get; set; }
```

<!--
To specify tooltips for gallery items and not just the in-ribbon gallery itself, use the ActiPro ScreenTipService Attached Property in a gallery data template.
-->
リボン内ギャラリー自体だけでなく、ギャラリー アイテムのツールチップを指定するには、ギャラリー データ テンプレートで ActiPro ScreenTipService 添付プロパティを使用します。

```xml
  <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:ribbon="http://schemas.actiprosoftware.com/winfx/xaml/ribbon">
  
     <DataTemplate x:Key="BaseMapTemplate">
        <Grid ... 
        ribbon:ScreenTipService.ScreenTipHeader="{Binding Name}" 
        ribbon:ScreenTipService.ScreenTipDescription="Some description">
  
       ...
       <!--<Grid.ToolTip> DO NOT DEFINE TOOLTIP IN THIS WAY
          <TextBlock Width="Auto" Text="{Binding Name}" />
       </Grid.ToolTip>-->
       ...

```

<!--
#### Menu
-->
#### メニュー

<!--
Menus are purely declarative and are added under the menus element. Menus can hold a variety of controls including buttons, dynamic menus, galleries, and other menus.  When declared, menus are assigned an ID, a caption, and an image.  
When initially defined, all menu items are simply listed within the menu element in the order they should appear.
-->
メニューは純粋に宣言型であり、menus 要素の下に追加されます。メニューには、ボタン、動的メニュー、ギャラリー、その他のメニューなど、さまざまなコントロールを含めることができます。宣言されると、メニューには ID、キャプション、および画像が割り当てられます。
最初に定義されたとき、すべてのメニュー項目は、表示される順序でメニュー要素内に単純にリストされます。

```xml
  <menu id="acme_mainMenu"
        caption="Main Menu"
        largeImage="Images\MenuImage32.png"
        smallImage="Images\MenuImage16.png">
    <button refID="acme_paste"/>
    <button refID="acme_pasteSpecial"/>          
  </menu>
```

<!--
Existing menus can be easily modified using DAML.  The example below adds a new menu item just after menuItem2
-->
既存のメニューは、DAML を使用して簡単に変更できます。以下の例では、menuItem2 の直後に新しいメニュー項目を追加しています

```xml
  <menus>
    <updateMenu refID="exampleMenu">
      <insertButton refID="menuItem2a" placeWith="menuItem2" insert="after"/>
    </updateMenu>
  </menus>  
```

<!--
By referencing a menu and setting the attribute *inline*="true", the same menu can be shared by other menus
-->
メニューを参照し、属性 *inline*="true" を設定することで、同じメニューを他のメニューと共有できます。

```xml
  <menu id="changeCase" caption="Change case">
    <button refID="bold"/>
    <gallery refID="pasteGallery" inline="true"/>
    <button refID="Save"/>
  </menu>
  
  <menu id="mainMenu" caption="MainMenu">
    <menu refID="changeCase" inline="true"/>
    <button refID="ShowPeopleSheet" separator="true"/>
  </menu>
  <menu id="AnotherMenu" caption="AnotherMenu">
    <button refID="Save" separator="true" />
    <gallery refID="pasteGallery"/>
    <menu refID="changeCase" inline="true"/>
    <button refID="ShowPeopleSheet" separator="true"/>
    <dynamicMenu refID="dynoMenu"/>
  </menu>
```

<!--
##### Context Menu

-->
##### コンテキスト メニュー
<!--
A context menu is a menu that is retrieved programmatically. It is defined in the DAML using a `<menu ...></menu>` element. Pro context menus can be bound to XAML elements to have the Pro Framework retrieve the context menu. For example, given this context menu definition in the Config.daml:
-->
コンテキスト メニューは、プログラムで取得されるメニューです。これは、`<menu ...></menu>` 要素を使用して DAML で定義されます。Pro コンテキスト メニューを XAML 要素にバインドして、Pro フレームワークにコンテキスト メニューを取得させることができます。たとえば、Config.daml でこのコンテキスト メニュー定義を指定すると、次のようになります。

```xml
  <!-- in the Config.daml -->
  <menu id="acme_module_ContextMenu" caption="Context Menu">
    <button refID="acme_module_Save" separator="true" />
    ...
```

<!--
we define a context menu property "GetMenu" in our view model
-->
ビュー モデルでコンテキスト メニュー プロパティ「GetMenu」を定義します。

```cs
 public System.Windows.Controls.ContextMenu GetMenu {
   //Create the context menu as needed
   get { return FrameworkApplication.CreateContextMenu("acme_module_ContextMenu"); }
 }
```

<!--
In our WPF UI (eg a user control on a dock pane) we bind the view model property to the `ContextMenu` of a WPF element (a stackpanel in this case):
-->
WPF UI（ドッキング ペインのユーザー コントロールなど）では、ビュー モデル プロパティを `ContextMenu` 要素（この場合はスタックパネル）のプロパティにバインドします。


```xml
<StackPanel Orientation="Horizontal" ContextMenu="{Binding GetMenu}">
```

<!--
Now, whenever the context menu is requested via the UI (e.g. right click on this element), the context menu defined in our config.daml will be shown. Having the framework create a ContextMenu instead of declaring one inline in XAML, means it can be easily extended with DAML. Consult [FrameworkElement.ContextMenu Property](https://msdn.microsoft.com/en-us/library/system.windows.frameworkelement.contextmenu(v=vs.110).aspx) in the MSDN for more information on ContextMenu.
-->
これで、UI を介してコンテキスト メニューが要求されると（たとえば、この要素を右クリックする）、config.daml で定義されているコンテキスト メニューが表示されます。フレームワークに XAML で 1 つのインラインを宣言する代わりに ContextMenu を作成させることは、DAML で簡単に拡張できることを意味します。ContextMenu の詳細については、MSDN の [FrameworkElement.ContextMenu Property](https://msdn.microsoft.com/en-us/library/system.windows.frameworkelement.contextmenu(v=vs.110).aspx) を参照してください。

<!--
###### Context Menu Item Keytip Access
-->
###### コンテキスト メニュー項目のキー チップへのアクセス

<!--
A shortcut key can be assigned to an item on context menu through DAML using the "keytip" attribute. It is usually one of the letters of the menu item's caption. When the context menu pops up, the first matching letter of the caption will be underlined. When the key is pressed, the corresponding command will be invoked. Note that collision should be avoided when defining keytips for items on the same context menu.
-->
ショートカットキーは "keytip" 属性を使って DAML を通してコンテキスト メニューの項目に割り当てることができます。それは通常、メニュー項目のキャプションの文字の1つです。コンテキスト メニューがポップアップすると、キャプションの最初の文字に下線が引かれます。キーが押されると、対応するコマンドが起動されます。同じコンテキスト メニューの項目に対してキー チップを定義する場合は、衝突を避けるべきであることに注意してください。

![KeyTipShortcut.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/context-menu-item.png "Context Panes")  

```xml
<menus>
  <menu id="exampleMenu" caption="SomeMenu" >
    <button refID="menuItem1"/>
    <button refID="menuItem2"/>
    <button refID="menuItem3"/>
  <menu/>
</menus>

<button id="menuItem1" caption="Example" className="SomeClass" keytip="E"/>
```

<!--
##### Retrieving Context
-->
##### コンテキストの取得

<!--
Context menus can access context ("what is selected") from the Catalog Pane, Catalog View, and the Contents pane (a.k.a "TOC"). The Contents pane provides context only for maps and scenes. Layout context is not currently supported.
-->
コンテキスト メニューは、カタログ ペイン、カタログ ビュー、およびコンテンツ ペイン（別名「TOC」）からコンテキスト（「選択されたもの」）にアクセスできます。[コンテンツ]ペインには、マップとシーンのコンテキストのみが表示されます。レイアウト コンテキストは現在サポートされていません。

![ContextPanes.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/ContextPanes.png "Context Panes")  

<!--
To get the catalog context, first retrieve the active window from the framework application. This will be whichever dockpane or view pane currently has focus. Cast the window to `IProjectWindow` (using "as"). If the active window is either the Catalog Pane or a Catalog View, the cast will succeed otherwise the window will be null. 

`
var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow;
`

What is currently selected can be accessed off the `IProjectWindow.SelectedItems` member. 0 or more items can be selected. Note: If the item(s) is a project content item, it can be further cast to the relevant "ProjectItem" class (i.e. "project items" like map, style, layout, scene, toolbox, etc.). Refer to [ProConcepts Content and Items](ProConcepts-Content-and-Items#project-content).
-->
カタログ コンテキストを取得するには、最初にフレームワーク アプリケーションからアクティブ ウィンドウを取得します。これは、現在フォーカスがあるドッキング ペインまたはビュー ペインのいずれかになります。ウィンドウを `IProjectWindow` にキャストします（「as」を使用）。アクティブなウィンドウがカタログ ペインまたはカタログ ビューのいずれかである場合、キャストは成功します。そうでない場合、ウィンドウは null になります。

`
var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow;
`

現在選択されているものは、`IProjectWindow.SelectedItems` メンバーからアクセスできます。0 個以上選択できます。注：アイテムがプロジェクト コンテンツ アイテムである場合は、関連する「ProjectItem」クラス（つまり、マップ、スタイル、レイアウト、シーン、ツール ボックスなどの「プロジェクト アイテム」）にさらにキャストできます。[ProConcepts Content and Items](ProConcepts-Content-and-Items#project-content) を参照してください。

```cs
 //get the currently selected item(s) in the catalog pane (note: more
 //than one item can be selected) window will be null if the ActiveWindow is not the 
 //Catalog dock pane or a Catalog view.
 var window = FrameworkApplication.ActiveWindow as ArcGIS.Desktop.Core.IProjectWindow;
 var item = window?.SelectedItems.First();

```

<!--
To get the context off the map or scene TOC, use the `MapView.Active.GetSelectedLayers()` member to get the list of currently selected layers and `MapView.Active.GetSelectedStandaloneTables()` to get the currently selected stand-alone tables.
-->
マップまたはシーンの TOC からコンテキストを取得するには、`MapView.Active.GetSelectedLayers()` メンバーを使用して現在選択されているレイヤーのリストを取得し、`MapView.Active.GetSelectedStandaloneTables()` を使用して現在選択されているスタンドアロン テーブルを取得します。

<!--
#### Palette (button and tool)

-->
#### パレット（ボタンとツール）
<!--
Tool palettes are ostensibly menus, but designed specifically for grouping a set of related tools together. When a tool is selected from the palette of tools, it becomes the active tool and is displayed as the new palette button. Like split buttons, palettes are purely declarative, only the actual buttons and tools have an active portion.  
-->
ツールパレットは表面上はメニューですが、関連するツールのセットをグループ化するために特別に設計されています。ツールのパレットからツールを選択すると、そのツールがアクティブなツールになり、新しいパレットボタンとして表示されます。分割ボタンと同様に、パレットは純粋に宣言型であり、実際のボタンとツールのみがアクティブな部分を持っています。

```xml
  <palettes>
    <toolPalette id="examplePalette" caption="Example">
      <tool refID="tool1"/>
      <tool refID="tool2"/>
    </toolPalette>
  </palettes> 
```
<!--
The first tool listed in the palette is the initial tool displayed in the panel. 
-->
パレットにリストされている最初のツールは、パネルに表示される最初のツールです。

<!--
#### Split button

-->
#### 分割ボタン
<!--
Split buttons group related buttons together. The associated group is displayed when the arrow portion of the split button is clicked. The first button listed should be the most commonly used button in the collection, and it is presented directly on the ribbon. The remaining buttons are used less frequently and are added to a drop-down menu. Split buttons are purely declarative, they have no associated action portion. Each button participating in the control has an active portion but not the split button itself.  

Once a control is selected from the drop-down list, it becomes the active control in the split button. Split Buttons can contain either simple button controls, menus, dynamic menus or galleries.
-->
分割ボタンは、関連するボタンをグループ化します。分割ボタンの矢印部分をクリックすると、関連するグループが表示されます。リストされている最初のボタンは、コレクションで最も一般的に使用されているボタンであり、リボンに直接表示されます。残りのボタンはあまり使用されておらず、ドロップ ダウン メニューに追加されます。分割ボタンは純粋に宣言型であり、関連するアクション部分はありません。コントロールに参加している各ボタンにはアクティブな部分がありますが、分割ボタン自体はありません。

ドロップダウン リストからコントロールが選択されると、そのコントロールがスプリット ボタンのアクティブ コントロールになります。スプリット ボタンには、シンプルなボタン コントロール、メニュー、ダイナミック メニュー、ギャラリーのいずれかを含めることができます。

![Paste.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Paste.png "Framework_Guide Paste.png")   

```xml
  <splitButtons>
    <splitButton id="acme_pasteSplitBtn">
      <button refID="acme_paste" />
      <button refID="acme_pasteSpecial" />
      <button refID="acme_pasteWithFormatting" />
    </splitButton>  
    <insertSplitButton id ="exampleSplitButton">
      <button refID="button1"/>
      <gallery refID="gallery1"/>
      <menu refID="menu1" inline="true" />
      <dynamicMenu refID="dynamicMenu2" inline="false"/>
    </insertSplitButton>
  </splitButtons>
```
<!--
Instead of a collection of less commonly used buttons, split buttons can instead present a gallery. The first element is still a button. As you’ll see later, galleries can additionally present their own menu of buttons.  
-->
あまり使用されないボタンのコレクションの代わりに、分割ボタンでギャラリーを表示できます。最初の要素はまだボタンです。後で見るように、ギャラリーはさらに独自のボタンメニューを表示できます。

![gallery1.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/gallery1.png "Split buttons")  

```xml 
  <splitButtons>
    <splitButton id="acme_pasteSplitBtn">
      <button refID="acme_paste" />
      <gallery refID="acme_pasteGallery" />
    </splitButton>
  </splitButtons>
```


<!--
### Controls
-->
### コントロール

<!--
#### Overview
-->
#### 概要
<!--
Controls include any of the simple widgets that can appear on the application ribbon, including Button, Tool, CheckBox, ComboBox, EditBox, LabelControl, DynamicMenu, and CustomControl. All simple ribbon controls are declared in a module’s controls element. Although controls are declared in a controls section, they are referenced when defining a group. This allows the same control to appear in multiple groups without having to re-declare the entire control.  

The following declaration includes a few of the most common attributes associated with buttons:  
-->
コントロールには、Button、Tool、CheckBox、ComboBox、EditBox、LabelControl、DynamicMenu、CustomControlなど、アプリケーションリボンに表示できる任意のシンプルなウィジェットが含まれます。すべての単純なリボンコントロールは、モジュールのコントロール要素で宣言されます。コントロールはコントロールセクションで宣言されますが、グループを定義するときに参照されます。これにより、コントロール全体を再宣言しなくても、同じコントロールを複数のグループに表示できます。

次の宣言には、ボタンに関連する最も一般的な属性のいくつかが含まれています。

```xml
  <insertModule id="acme_MainModule" className="AcmeMain" caption="Acme">
    <controls>
      <button id="acme_AddFromFileButton"
              className=" AddFromFile"
              caption="From File"
              largeImage="Images\AddFromFile32.png"
              smallImage="Images\AddFromFile16.png">
        <tooltip heading="Add from file" image="Images\AddFromFile16.png">
          Add spatial data files to the project
          <disabledText>Requires an open project with a map</disabledText>
        </tooltip>
      </button>
    </controls>
  </insertModule>
```

<!--
As previously stated, framework plug-ins are not permitted to exist untethered and must be linked with a module.  In the case illustrated above, a new button—made by ACME—is declared and added to a module. This logically links the button to the ACME Module. If at some point, the framework determines that the module should be unloaded, the newly added button will also be unloaded.   

Existing controls can also be updated or deleted using a plug-in configuration file, but not all attributes can be updated. Those that might alter the runtime behavior of the plug-in (such as class, assembly, and condition) can only be set through an insert.  

The following example updates the caption on the button added in the previous example:  
-->
前述のように、フレームワーク プラグインは、自由に存在することは許可されておらず、モジュールとリンクする必要があります。上に示したケースでは、ACME によって作成された新しいボタンが宣言され、モジュールに追加されます。これにより、ボタンがACME モジュールに論理的にリンクされます。ある時点で、フレームワークがモジュールをアンロードする必要があると判断した場合、新しく追加されたボタンもアンロードされます。

プラグイン構成ファイルを使用して既存のコントロールを更新または削除することもできますが、すべての属性を更新できるわけではありません。プラグインの実行時の動作（クラス、アセンブリ、コンディションなど）を変更する可能性のあるものは、insert を介してのみ設定できます。

次の例では、前の例で追加したボタンのキャプションを更新します。

```xml
  <updateModule refID="acme_MainModule">
    <controls>
      <updateButton refID=" acme_mapping_AddFromFileButton" caption="New Caption"/>
    </controls>
  </updateModule>
```
<!--
All control elements share several attributes. The *loadOnClick* attribute determines when the button should be created by the framework. By default, controls appear enabled but are not actually instantiated until they are clicked. This simple JIT strategy improves resource utilization and startup time by deferring the instantiation of controls until they are initiated by the end user. Non-visible controls are never loaded until they become visible (or are executed programmatically), regardless of the value assigned to *loadOnClick.*  

ToolTips are defined using the ToolTip sub-element and can span as many lines as necessary. The image attribute is used to supply an image that will appear next to the tip text. Command ToolTips also support a *disabledText* element; this string becomes the ToolTip whenever the command is disabled.  

Most controls support multiple sizes in the ribbon. For example, a button can render small (small icon only), middle (small icon with text), and large (large icon over text). Use the *smallImage* and *largeImage* attributes to specify unique images for the different sizes. Images don’t have to be graphics, you can also use XAML. Note, images are not flipped when running right to left; if the image should flip when running in this mode (for example, arrow buttons), set the *flipImageRTL* attribute to true. You can also use *overlayLargeImage* and *overlaySmallImage* to draw a graphic or XAML overtop of the corresponding images.

The following image shows three buttons (in red squares) in the three supported sizes:  
-->
すべてのコントロール要素はいくつかの属性を共有します。*loadOnClick* のボタンは、フレームワークによって作成されなければならない時に属性が決定されます。デフォルトでは、コントロールは有効になっているように見えますが、クリックされるまで実際にはインスタンス化されません。この単純な JIT ストラテジーは、コントロールのインスタンス化をエンド ユーザーが開始するまで延期することにより、リソースの使用率と起動時間を改善します。非表示のコントロールは、*loadOnClick* に割り当てられた値に関係なく、表示されるまで（またはプログラムで実行されるまで）ロードされません。

ToolTips は、ToolTip サブ要素を使用して定義され、必要な数の行にまたがることができます。image 属性は、チップ テキストの横に表示される画像を提供するために使用されます。コマンド ツール チップは、*disabledText* 要素もサポートしています。この文字列は、コマンドが無効になっている場合は常にツール チップになります。

ほとんどのコントロールは、リボンで複数のサイズをサポートしています。たとえば、ボタンは、small（小さいアイコンのみ）、middle（テキスト付きの小さいアイコン）、large（テキスト上の大きいアイコン）をレンダリングできます。異なるサイズのユニークな画像を指定するには *smallImage* と *largeImage* 属性を使用します。画像はグラフィックである必要はありません。XAML を使用することもできます。右から左に実行する場合、画像は反転しないことに注意してください。このモードで実行しているときに画像が反転する必要がある場合（矢印ボタンなど）、*flipImageRTL* 属性を true に設定します。また、*overlayLargeImage* と *overlaySmallImage* を使用して、対応する画像の上にグラフィックまたは XAML を描画することもできます。

次の画像は、サポートされている 3 つのサイズの 3 つのボタン（赤い四角）を示しています。

![Ribbon2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Ribbon2.png "Button sizes")  

```xml

 <button refID="esri_mapping_zoomFullButton" size="small" />
 <button refID="esri_core_editCutButton" size="middle" />
 <button refID="esri_geoprocessing_selectByAttributeButton" size="large"/>

```

<!--
The *disableIfBusy* element is used to signal that the control should be disabled whenever the primary worker thread is busy. This prevents work from queuing up. This element is true by default. Controls that always need to be enabled should set this to false.  

All control declarations support a *condition* attribute allowing the assignment of a condition. If the specified condition isn’t met, the control will be automatically disabled by the framework. In addition, controls remain unloaded until their condition is met. If no condition is specified, the control is assumed to be always relevant. See the Conditions and state section for more information.  

Controls are implemented by inheriting from the appropriate plug-in derived base class.  

The Button class shown below is typical of controls: The virtual *OnClick* is overridden by the leaf class and used to perform whatever custom behavior is desired.  
-->
*disableIfBusy* 要素は、主ワーカー スレッドがビジー状態である時はいつでもコントロールが無効であることを知らせるために使用されます。これにより、作業がキューに入れられるのを防ぎます。この要素はデフォルトで true です。常に有効にする必要があるコントロールは、これを false に設定する必要があります。

すべてのコントロール宣言は、コンディションの割り当てを可能にする *condition* 属性をサポートします。指定されたコンディションが満たされない場合、コントロールはフレームワークによって自動的に無効になります。さらに、コントロールは、コンディションが満たされるまでアンロードされたままになります。コンディションが指定されていない場合、コントロールは常に関連していると見なされます。詳細については、「コンディションとステート」セクションを参照してください。

コントロールは、適切なプラグインから派生した基底クラスから継承することによって実装されます。

以下に示すButtonクラスは、典型的なコントロールです。仮想 *OnClick* は、リーフ クラスによってオーバーライドされ、必要なカスタム動作を実行するために使用されます。

```C#
  sealed class ShowPeopleSheet : ArcGIS.Desktop.Framework.Contracts.Button
  {
    protected override void OnClick()
    {
      User user = new User();
      user.FirstName = "Michael";
      user.LastName = "Faraday";
      PropertySheet.Show("UserManager", null, user);
    }
  }
```

<!--
Controls can update their properties—for example, caption and ToolTip—at run time, and these changes will automatically reflect in the application.   
-->
コントロールは、実行時にプロパティ（たとえば、キャプションやツール チップ）を更新でき、これらの変更はアプリケーションに自動的に反映されます。

```C#
  protected override void OnClick()
  {
    this.Caption = "New Caption";
    this.Tooltip = "New Tooltip";
    this.Checked = true;
  }
```
<!--
All controls can be accessed and updated at run time using the *FrameworkApplication.GetPlugInWrapper* function. The *Checked* property is used by buttons and checkboxes to show a checked appearance.
-->
*FrameworkApplication.GetPlugInWrapper* 関数を使用して、実行時にすべてのコントロールにアクセスして更新できます。*Checked* プロパティは、チェックされた外観を表示するためにボタンとチェック ボックスで使用されます。

```C#
  protected override void OnClick()
  {
    IPlugInWrapper wrapper = FrameworkApplication.GetPlugInWrapper("acme_ZoomBtn");
    wrapper.Caption = "New Caption";
    wrapper.Tooltip = "New Tooltip";
  }
```
<!--
To support accessibility, an appropriate *keytip* should be supplied for each control. The character or characters chosen should make sense and should not conflict with any existing keytips (for controls on the same ribbon); keytips can consist of multiple characters to disambiguate if necessary.
-->
アクセシビリティをサポートするには、各コントロールに適切な*キーチップ*を提供する必要があります。選択した1つまたは複数の文字は意味があり、既存のキーチップ（同じリボン上のコントロールの場合）と競合しないようにする必要があります。キーチップは、必要に応じて明確にするために複数の文字で構成できます。

<!--
##### Extended Captions
-->
##### 拡張キャプション
<!--
Many captions are ambiguous and can be duplicated many times; e.g. FORMAT. To resolve this, use the *extendedCaption* attribute to provide more details. The extendedCaption appears alongside the caption _in parentheses_ in the Customize the Ribbon and Task dialogs.
-->
多くのキャプションはあいまいであり、何度も複製される可能性があります（例：FORMAT）。これを解決するには、*extendedCaption* 属性を使用して詳細を提供します。extendedCaption は、リボンのカスタマイズとタスク ダイアログの _括弧内_ のキャプションの横に表示されます。

```c#
  <tab id="esri_layouts_polygonFormatTab" caption="FORMAT" extendedCaption="polygons" 
              condition="esri_layouts_polygonCondition" 
              tabGroupID="esri_layouts_polygonTabGroup">
      <group refID="esri_layouts_polygonFormatGroup"/>
      <group refID="esri_layouts_textFormatGroup"/>
      <group refID="esri_layouts_sizeAndPositionGroup"/>
  </tab>
```

<!--
##### Simplified Mode
-->
##### 簡略化モード

<!--
When the application ribbon is in simplified mode, controls draw using the small size. To add a caption, use the 'showCaptionOnToolbar' attribute as shown below. Checkboxes and in-ribbon galleries automatically show a caption. Several controls, like ComboBoxes and EditBoxes, do not support showing captions in simplified mode.
-->
アプリケーション リボンが簡略化モードの場合、コントロールは小さいサイズで描画されます。 キャプションを追加するには、以下のように 'showCaptionOnToolbar' 属性を使用します。 チェックボックスとリボン内ギャラリーは自動的にキャプションを表示します。コンボ ボックスやエディット ボックスなどのいくつかのコントロールは、簡略化モードでのキャプションの表示をサポートしていません。

```xml
        <group id="SimplifiedMode_Group1" caption="My Group">
          <splitButton refID="SimplifiedMode_ExploreSplitButton" 
					   size="large" 
					   showCaptionOnToolbar="true" />
        </group>
```

![simplifiedRibbon.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/simplifiedRibbon.png "Simplified Mode")  


<!--
#### Button
-->
#### ボタン

<!--
Buttons are simple controls that respond to an *OnClick* event.
-->
ボタンは、*OnClick* イベントに応答する単純なコントロールです。

```xml
  <button id="acme_AddFromFileButton"
      className=" AddFromFile"
      caption="Add from file"
      keytip="AF"
      largeImage="Images\AddFromFile32.png"
      smallImage="Images\AddFromFile16.pngg">
    <tooltip heading="Add from file" image="Images\AddFromFile16.png">
      Add spatial data files to the project
      <disabledText>Requires an open project with a map</disabledText>
    </tooltip>
  </button>
```

<!--
Buttons are implemented by deriving from the Button base class.
-->
ボタンは、Button 基底クラスから派生することによって実装されます。

```C#
  sealed class AddFromFile : ArcGIS.Desktop.Framework.Contracts.Button
  {
    protected override void OnClick()
    {
      base.OnClick();
    }
  }
```

<!--
You can also use the `overlayLargeImage` and `overlaySmallImage` DAML attributes to draw a graphic or XAML overtop of the corresponding button images. If the image should flip when running right-to-left, e.g. arrow buttons, set the `flipImageRTL` attribute to true.
-->
また、`overlayLargeImage` 属性と `overlaySmallImage` DAML 属性を使用すると、対応するボタン画像の上にグラフィックや XAML を描画することができます。矢印ボタンなど、画像を右から左に反転させたい場合は、`flipImageRTL` 属性を true に設定します。

<!--
#### Check box
-->
#### チェック ボックス

<!--
Check boxes work exactly the same as buttons.  They are defined using a checkbox tag in the DAML and derive from the CheckBox base class. Use the IsChecked property to give a checked appearance. 
-->
チェック ボックスはボタンとまったく同じように機能します。DAML の checkbox タグを使用して定義され、CheckBox ベースクラスから派生しています。IsChecked プロパティを使用すると、チェックされた外観を与えることができます。

```xml
  <checkBox id="acme_AutoSave"
            className="AutoSave"
            caption="Auto Save"
            keytip="AS">
    <tooltip heading="Auto Save" image="Images\AutoSave16.png">Automatically save edits
    </tooltip>
  </checkBox>
```
```C#
  internal class AutoSave: ArcGIS.Desktop.Framework.Contracts.CheckBox
  {
    public AutoSave()
    {
      IsChecked = true;
    }

    protected override void OnClick()
    {
      // TODO - add specific customization here as necessary
    }
  }
```

<!--
#### Combo box
-->
#### コンボ ボックス

<!--
The combo box allows users to select an item from a drop-down list or optionally to enter new text in the text box of the control. ComboBox typically contains a collection of ComboBoxItem objects but can contain a collection of objects of any type (such as string or image).

The *IsEditable* and *IsReadOnly* attributes specify how the ComboBox behaves.  
-->
コンボ ボックスを使用すると、ユーザーはドロップ ダウン リストから項目を選択するか、オプションでコントロールのテキスト ボックスに新しいテキストを入力できます。ComboBox には通常、ComboBoxItem オブジェクトのコレクションが含まれますが、任意のタイプ（文字列や画像など）のオブジェクトのコレクションを含めることができます。

*IsEditable* と *IsReadOnly* 属性は、ComboBox の動作を指定します。

<!--
<table>
<tr>
<th></th><th>IsReadOnly true</th><th>IsReadOnly false</th>
</tr>
<tr>
<th rowspan="4">IsEditable true</th>
<td>Cannot select an item in the ComboBox by entering a string.</td>
<td>Can select an item in the ComboBox by entering a string.</td>
</tr>
<tr>
<td>Cannot enter a string that does not correspond to an item in the ComboBox.</td>
<td>Can enter a string that does not correspond to an item in the ComboBox.</td>
</tr>
<tr>
<td>Can select part of the string in the ComboBox text box.</td>
<td>Can select part of the string in the ComboBox text box. </td>
</tr>
<tr>
<td>Can copy the string in the ComboBox text box but cannot paste a string into the ComboBox text box.</td>
<td>Can copy or paste the string in the ComboBox text box.</td>
</tr>
<tr>
<th rowspan="4">IsEditable false</th>
<td>Can select an item in the ComboBox by entering a string. </td>
<td>Can select an item in the ComboBox by entering a string. </td>
</tr>
<tr>
<td>Cannot enter a string that does not correspond to an item in the ComboBox. </td>
<td>Cannot enter a string that does not correspond to an item in the ComboBox. </td>
</tr>
<tr>
<td>Cannot select part of the string in the ComboBox. </td>
<td>Cannot select part of the string in the ComboBox. </td>
</tr>
<tr>
<td>Cannot copy or paste the string in the ComboBox.</td>
<td>Cannot copy or paste the string in the ComboBox.</td>
</tr>
</table>
-->
<table>
<tr>
<th></th><th>IsReadOnly true</th><th>IsReadOnly false</th>
</tr>
<tr>
<th rowspan="4">IsEditable true</th>
<td>文字列を入力して ComboBox の項目を選択することはできません。</td>
<td>文字列を入力して、ComboBox の項目を選択できます。</td>
</tr>
<tr>
<td>ComboBox の項目に対応しない文字列を入力することはできません。</td>
<td>ComboBox の項目に対応しない文字列を入力できます。</td>
</tr>
<tr>
<td>ComboBox テキスト ボックスで文字列の一部を選択できます。</td>
<td>ComboBox テキスト ボックスで文字列の一部を選択できます。</td>
</tr>
<tr>
<td>ComboBox テキスト ボックスの文字列をコピーできますが、ComboBox テキスト ボックスに文字列を貼り付けることはできません。</td>
<td>ComboBox テキスト ボックスに文字列をコピーまたは貼り付けることができます。</td>
</tr>
<tr>
<th rowspan="4">IsEditable false</th>
<td>文字列を入力して、ComboBox の項目を選択できます。	</td>
<td>文字列を入力して、ComboBox の項目を選択できます。</td>
</tr>
<tr>
<td>ComboBox の項目に対応しない文字列を入力することはできません。</td>
<td>ComboBox の項目に対応しない文字列を入力することはできません。</td>
</tr>
<tr>
<td>ComboBox で文字列の一部を選択できません。</td>
<td>ComboBox で文字列の一部を選択できません。</td>
</tr>
<tr>
<td>文字列をコピーしたり、ComboBox に貼り付けたりすることはできません。</td>
<td>文字列をコピーしたり、ComboBox に貼り付けたりすることはできません。</td>
</tr>
</table>

<!--
In most cases, combo boxes are filled with **ComboBoxItem** objects, but you can fill them with any object you’d like. When custom items are added to a combo box, a custom item template is usually used.
-->
ほとんどの場合、コンボボックスは ComboBoxItem オブジェクトで埋められますが、任意のオブジェクトで埋めることができます。カスタム アイテムがコンボ ボックスに追加されるとき、通常、カスタム アイテム テンプレートが使用されます。

```xml
  <comboBox id="acme_ComboBox1" 
            caption="ComboBox 1" 
            className="ComboBox1" 
            itemWidth="140" 
            isEditable="false"
            isReadOnly="true" 
            resizable="true">
    <tooltip heading="Tooltip Heading">Tooltip text<disabledText /></tooltip>
  </comboBox>
```

<!--
Combo boxes are implemented by deriving from the ComboBox base class.
-->
コンボ ボックスは、ComboBox 基底クラスから派生することによって実装されます。

```C#
  sealed class AcmeCombo : ArcGIS.Desktop.Framework.Contracts.ComboBox
  {
    public AcmeCombo()
    {
      FillCombo();
    }
  
    private void FillCombo()
    {
      // Add 6 items to the combobox
      for (int i = 0; i < 6; i++)
      {
        string name = string.Format("Item {0}", i);
        Add(new ComboBoxItem(name));
      }
  
      // Select first item
      SelectedItem = ItemCollection.FirstOrDefault();
    }
  
    protected override void OnSelectionChange(ComboBoxItem item)
    {
      // Do work    
    }
  }
```

<!--
#### Custom Control
-->
#### カスタム コントロール

<!--
To create a custom control, write a general WPF System.Windows.Controls.UserControl and associate it with a customControl tag in the Config.DAML. For example:
-->
カスタム コントロールを作成するには、一般的な WPF System.Windows.Controls.UserControl を記述し、それを Config.DAML の customControl タグに関連付けます。例えば、

```xml
  <customControl id="Module1_CustomControl1" caption="A Custom Control" 
                 className="CustomControlViewModel" loadOnClick="false">
            <content className="CustomControlView"/>
            <tooltip heading="">Illustrates a Custom Control</tooltip>
  </customControl>

```

<!--
and in the Add-in add the custom control ViewModel and View that are referenced in the DAML (CustomControlViewModel and CustomControlView in the above example). For example, this would be the definition of the CustomControlView xaml:
-->
アドイン内に DAML で参照されているカスタム コントロールの ViewModel と View を追加します（上記の例では CustomControlViewModel と CustomControlView）。例えば、これは CustomControlView xaml の定義になります。

```xml
  <UserControl x:Class="CustomControlView"
               xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
               xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
               xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
               xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
               mc:Ignorable="d" 
               d:DesignHeight="68" d:DesignWidth="90">
      <Grid>
          ...
      </Grid>
  </UserControl>
```

<!--
Custom controls support an *isDropDown* attribute in DAML which signals the framework to draw the custom control as the pop-up window part of a drop down button. This is very similar to a drop down gallery except the author has complete control over the pop-up UI. Custom control should have a height of 22 pixels for the small group item size and 68 pixels for the large group item size.
-->
カスタム コントロールは、DAML の *isDropDown* 属性をサポートします。これは、カスタム コントロールをドロップ ダウン ボタンのポップアップ ウィンドウ部分として描画するようにフレームワークに通知します。これは、作成者がポップアップ UI を完全に制御できることを除いて、ドロップ ダウン ギャラリーと非常によく似ています。カスタム コントロールの高さは、small グループのアイテム サイズの場合は 22 ピクセル、 large グループのアイテム サイズの場合は 68 ピクセルにする必要があります。

<!--
#### Dynamic menu
-->
#### ダイナミック メニュー

<!--
Unlike regular menus, which are purely declarative (defined only in DAML), dynamic menus are populated at run time. Derived classes must add items in their *OnPopup* override, which is invoked before the menu opens. Dynamic menus can contain simple items consisting of a caption and image, or references to existing DAML controls including other dynamic menus. The *OnClick* override is invoked with the specified index when an item is clicked. All menu items are cleared after the pop-up closes.  

Dynamic menus can reside directly on the ribbon or on other menus. If the dynamic menu is on a menu and the *inline* attribute is set to true, the items will be added directly onto the hosting menu instead of being added to a pull-right submenu.   
-->
純粋に宣言型（DAMLでのみ定義）である通常のメニューとは異なり、ダイナミック メニューは実行時に入力されます。派生クラスは、メニューが開く前に呼び出される*OnPopup* オーバーライドにアイテムを追加する必要があります。ダイナミック メニューには、キャプションと画像で構成される単純なアイテム、または他のダイナミック メニューを含む既存の DAML コントロールへの参照を含めることができます。*OnClick*オーバーライドは、アイテムがクリックされたときに指定されたインデックスで呼び出されます。ポップアップが閉じると、すべてのメニュー項目がクリアされます。

ダイナミック メニューは、リボンまたは他のメニューに直接配置できます。ダイナミック メニューがメニュー上にあり、*inline* 属性が true に設定されている場合、アイテムはプルライト サブメニューに追加されるのではなく、ホスティング メニューに直接追加されます。
```xml
  <dynamicMenu caption="Acme Menu"
                className="DynoMenu"
                id="acme_dynoMenu"
                largeImage="Images\MenuImage32.png"
                smallImage="Images\MenuImage16.png" >
    <tooltip heading="Heading" image="Images\MenuImage16.png">Some text</tooltip>
  </dynamicMenu>
```

<!--
Dynamic menus are implemented by deriving from the DynamicMenu base class. The following example shows three types of buttons being added: a delegate menu item, a regular menu item, and several DAML buttons:  
-->
ダイナミック メニューは、DynamicMenu 基底クラスから派生することによって実装されます。次の例は、追加される 3 つのタイプのボタンを示しています。デリゲート メニュー項目、通常のメニュー項目、およびいくつかの DAML ボタンです。

```cs
  sealed class DynoMenu : ArcGIS.Desktop.Framework.Contracts.DynamicMenu
  {
    internal delegate void MathAction(double number);
  
    protected override void OnPopup()
    {
      double angle = 28.0;
  
      MathAction action = Test;
  
      this.Add("item 1", @"pack://application:,,,/Images/Image1.png", true, true, 
               false, action, angle);
      this.Add("item 2", @"pack://application:,,,/Images/Image2.png");
      this.AddSeparator();
      this.AddReference("acme_basicButton");
      this.AddReference("acme_basicMenu");
      this.AddReference("acme_basicGallery");
    }
  
    protected override void OnClick(int index)
    {
      switch (index)
      {
        case 1:
          System.Windows.MessageBox.Show("2nd item");
          break;
      }
    }
  
    private void Test(double angle)
    {
      System.Windows.MessageBox.Show(angle.ToString());
    }
  }
```

<!--
#### Edit box
-->
#### 編集ボックス

<!--
Edit boxes provide a convenient means for users to enter text within a control on a ribbon tab. The edit box can be configured to appear with or without a caption. The *sizeString* attribute is used to establish the width of the control through a string that is representative of the kind of input that will appear in the control; the edit hint can also be updated at run time. Use the *DataType* attribute (string, double, or int) to specify the type of edit box and the format attribute to control the representation of numeric values.  
-->
編集ボックスは、ユーザーがリボン タブのコントロール内にテキストを入力するための便利な手段を提供します。編集ボックスは、キャプション付きまたはキャプションなしで表示されるように構成できます。*sizeString* 属性は、コントロールに表示される入力の種類を表している文字列を介してコントロールの幅を確立するために使用されます。編集ヒントは、実行時に更新することもできます。*DataType* 属性（string、double、int）を使用して編集ボックスのタイプを指定し、format 属性を使用して数値の表現を制御します。

```xml
  <editBox id="acme_Currency" caption="Currency:"
           className="CurrencyEditBox"
           dataType="double"
           format="C" keytip="CC" 
           sizeString="$9.99"/>
```

<!--
Edit box controls are implemented by deriving from the EditBox base class.  
-->
編集ボックス コントロールは、EditBox 基底クラスから派生することによって実装されます。

```C#
  sealed class CurrencyEditBox : ArcGIS.Desktop.Framework.Contracts.EditBox
  {
    protected override void OnEnter()
    {
      // Do work
    }
  }
```

<!--
C# format examples:  
-->
C# 形式の例：

```C#
  decimal value = 123.456m;
  Console.WriteLine(value.ToString("C2"));
  // Displays $123.46

  value = -12345;
  Console.WriteLine(value.ToString("D"));
  // Displays -12345
  Console.WriteLine(value.ToString("D8"));
  // Displays -00012345
```

<!--
#### LabelControl
-->
#### ラベル コントロール

<!--
If you just want to add a string to the ribbon, you can use LabelControl.
-->
リボンに文字列を追加するだけの場合は、LabelControl を使用できます。

```xml
  <labelControl id="acme_label" 
                caption="the quick brown fox jumps over the lazy dog" 
                hasTwoLines="true"/>
```
![AddinTab2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/AddinTab2.png "LabelControl")  


<!--
#### Spinner
-->
#### スピナー

<!--
The Spinner control is like an edit box, except it additionally provides increment and decrement buttons and supports a range established with *minimum* and *maximum* attributes. You can also specify default and *increment* values. Use the *format* attribute to control how the double is displayed. For example, use "C" to present a currency or F4 for a double with four decimals. In addition, use the *suffix* attribute to tag on a trailing string such as a percent sign (%).  

Spinners do not support delay loading with *loadOnClick*, they are instantiated when they become visible.
-->
スピナー コントロールは、編集ボックスのようですが、インクリメント ボタンとデクリメント ボタンを追加で提供し、*minimum* 属性と *maximum* 属性で確立された範囲をサポートします。デフォルト値と増分値を指定することもできます。*format* 属性を使用して、倍精度浮動小数点数の表示方法を制御します。たとえば、「C」を使用して通貨を表示したり、F4 を使用して小数点以下 4 桁の倍精度浮動小数点数を表示したりします。さらに、*suffix* 属性を使用して、パーセント記号（％）などの末尾の文字列にタグを付けます。

スピナーは、*loadOnClick* による遅延ロードをサポートしていません。スピナーは、表示されるとインスタンス化されます。

```xml
  <spinner id="acme_spinner" 
           caption="Spin" 
           className="RotateSpinner" 
           format="F1" 
           defaultValue="45"
           maximum="90" 
           minimum="0"
           increment="1" 
           keytip="dz" 
           suffix="&#176;">
    <tooltip image="Images\Angle16.png" heading="Rotate">Specify rotation angle
      <disabledText>No item selected.</disabledText>
    </tooltip>
  </spinner>
```
![Spinner.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Spinner.png "Spinner")  

<!--
Spinner controls are implemented by deriving from the Spinner base class.
-->
スピナー コントロールは、スピナー 基底クラスから派生することによって実装されます。

```C#
  sealed class RotateSpinner : ArcGIS.Desktop.Framework.Contracts.Spinner
  {
    protected override void OnValueChanged(double? value)
    {
      // Do work
    }
  }
```

<!--
#### Tool
-->
#### ツール

<!--
Tools look very similar to buttons, except they automatically stay checked after being selected. Tools also work in conjunction with the current pane.
-->
ツールはボタンと非常によく似ていますが、選択後に自動的にチェックされたままになる点が異なります。ツールは、現在のペインと連携して機能します。

```xml
  <tool id="acme_zoomTool"
        caption="Zoom"
        className="ZoomTool"
        keytip="ZT">
    <tooltip heading="Zoom" image="Images\Zoom16.png">Zoom the map.
      <disabledText>No active map.</disabledText>
    </tooltip>
  </tool>
```
<!--
Tools are implemented by deriving from the Tool base class. Tools can opt to override the mouse and keyboard events if need be. In this example, the Tool wants to receive the `OnMouseUp` event so it must first signal to Pro that it is handling the `OnMouseDown` otherwise Pro will consume the message.
-->
ツールは、Tool 基底クラスから派生することによって実装されます。ツールは、必要に応じて、マウスとキーボードのイベントをオーバーライドすることを選択できます。この例では、ツールは `OnMouseUp` イベントを受信する必要があるため、最初に `OnMouseDown` を処理していることをProに通知する必要があります。そうしないと、Pro がメッセージを消費します。

```C#
  sealed class ZoomTool : ArcGIS.Desktop.Framework.Contracts.Tool
  {
    protected override void OnMouseDown(MouseButtonEventArgs e)
    {
      // Do work - set handled to true to receive mouse messages
      e.Handled = true;
    }
  
    protected override void OnMouseUp(MouseButtonEventArgs e)
    {
      switch (e.ChangedButton)
      {
        case MouseButton.Right:
          e.Handled = true;
          ContextMenu menu = FrameworkApplication.CreateContextMenu("acme_AddDataMenu");
          menu.IsOpen = true;
          break;
        // etc …
        }
    }
  }
```
<!--
A default tool can be assigned when declaring a pane; this tool will be automatically selected when an instance of the pane is created. When working with multiple panes, the active tool may change automatically to reflect the incoming pane. When returning to the original pane, the system will try to re-activate the most recently used tool for the pane type.    
-->
ペインを宣言するときに、デフォルトのツールを割り当てることができます。このツールは、ペインのインスタンスが作成されるときに自動的に選択されます。複数のペインを操作する場合、アクティブなツールが自動的に変更され、入力ペインが反映される場合があります。元のペインに戻ると、システムはペイン タイプで最後に使用したツールを再度アクティブ化しようとします。

<!--
### Dock pane
-->
### ドッキング ペイン

<!--
Dock panes are modeless dialog boxes that can be docked at the top, right, left, or bottom of the view area within the application. Dock panes can also be grouped with other dock panes and docked relative to each other (that is, below, above, and so on) and can also be un-docked and floated. Finally, dock panes support being pinned and un-pinned so that they slide back into the application frame to save space. The application framework persists and preserves the docking state of each dock pane so that when shown in subsequent sessions, they appear in the same position.  

Dock panes are singletons—there is never more than one instance of a particular dock pane—and once created, they are not destroyed until the application is closed.  

Dock panes are defined in the same fashion as panes. When the framework creates a dock pane, it will also create its content class and set the content’s data context to the dock pane. This automatic binding allows you to use the MVVM pattern when developing panes and dock panes. For example, a well-designed dock pane will have as little logic as possible in its XAML code behind; instead, all of the controls in the XAML should be bound to properties in the dock pane base class. The dock pane and pane bases classes can be regarded as view models.  
-->
ドッキング ペインは、アプリケーション内のビュー領域の上部、右側、左側、または下部にドッキングできるモードレス ダイアログ ボックスです。ドッキング ペインは、他のドッキング ペインとグループ化して、相互にドッキングすることもできます（つまり、下、上など）。また、ドッキングを解除してフロートすることもできます。最後に、ドッキング ペインは、固定および固定解除をサポートしているため、スペースを節約するためにアプリケーション フレームに戻ります。アプリケーション フレームワークは、各ドッキング ペインのドッキング状態を保持するため、後続のセッションで表示されたときに、同じ位置に表示されます。

ドッキング ペインはシングルトンであり（特定のドッキング ペインのインスタンスが複数存在することはありません）、一度作成されると、アプリケーションが閉じられるまで破棄されません。

ドッキング ペインは、ペインと同じ方法で定義されます。フレームワークがドッキング ペインを作成すると、そのコンテンツ クラスも作成され、コンテンツのデータ コンテキストがドッキング ペインに設定されます。この自動バインドにより、ペインおよびドッキング ペインを開発するときに MVVM パターンを使用できます。たとえば、適切に設計されたドッキング ペインでは、XAML コード ビハインドのロジックが可能な限り少なくなります。代わりに、XAML のすべてのコントロールは、ドッキング ペインの基底クラスのプロパティにバインドする必要があります。ドッキング ペインとペイン基底クラスは、ビュー モデルと見なすことができます。

```xml
  <dockPanes>
    <dockPane id="acme_TOCDockPane" 
              caption="Contents" 
              className="TOCDockPaneViewModel" 
              smallImage="AttributesWindow16"
              dock="group"  
              dockWith="esri_core_ProjectDockPane">
      <content className="TOCDockPaneView"/>
    </dockPane>
  </dockPanes>
```

<!--
Dock panes can be declared so that they are positioned relative to other dock panes using the *dockWith* attribute. In the example above, the dock pane declares that the first time it appears it should be grouped with the esri_coreProjectDockPane dock pane. Note, from here on, every time this dock pane is presented, its location will come from its persisted dock state to support user relocation.  Assign an image to the dockpane with the "smallImage" attribute.


All dock panes must derive from the *DockPane* base class which in turn inherits from the *PlugIn* base class. Dock panes are managed by the *DockPaneManager* class available via *FrameworkApplication.Dockpanes*. Dock panes are found rather than created since they are logically singletons. Use *FrameworkApplication.DockPanes*.Find to find and create dock panes.
-->
ドッキング ペインは、*dockWith* 属性を使用して、他のドッキング ペインに対して相対的に配置されるように宣言できます。上記の例では、ドッキング ペインは、最初に表示されたときに esri_coreProjectDockPane ドッキング ペインとグループ化する必要があることを宣言しています。これ以降、このドッキング ペインが表示されるたびに、ユーザーの再配置をサポートするために、その場所は永続化されたドッキング状態から取得されることに注意してください。

すべてのドッキング ペインは、*DockPane* 基底クラスから派生する必要があります。*DockPane* 基底クラスは、*PlugIn* 基底クラスから継承します。ドッキング ペインは、*FrameworkApplication.Dockpanes* から利用できる *DockPaneManager* クラスによって管理されます。ドッキング ペインは論理的にシングルトンであるため、作成されるのではなく検出されます。*FrameworkApplication.DockPanes*.Find を使用して、ドッキング ペインを検索および作成します。

```cs
  class TOCDockPaneViewModel : ArcGIS.Desktop.Framework.Contracts.DockPane
  {
    protected override Task InitializeAsync()
    {
      // Initialize instance...
      return Task.FromResult(0);
    }
  
    protected override Task UninitializeAsync()
    {
      // Uninitialize instance...
      return Task.FromResult(0);
    }
  
    protected override void OnActivate(bool isActive)
    {
      // Called when activated/deactivated
    }
  }
```

<!--
### Pane
-->
### ペイン

<!--
The framework supports multiple panes, allowing users to display and interact with multiple subjects. Only one pane can be active at a time. The active pane establishes what is available on the ribbon; switching between different panes can result in changes to what tabs and controls are available. The active pane represents what the user is working with at any given time and therefore provides the primary context for the application. You can open many panes at the same time, and they can be grouped, tiled (horizontally or vertically), or floated - but only interactively. Panes cannot be placed programmatically.   
-->
フレームワークは複数のペインをサポートしているため、ユーザーは複数のサブジェクトを表示して操作できます。一度にアクティブにできるペインは 1 つだけです。アクティブなペインは、リボンで使用できるものを確立します。異なるペインを切り替えると、使用可能なタブとコントロールが変更される可能性があります。アクティブなペインは、いつでもユーザーが操作しているものを表します。したがって、アプリケーションのプライマリ コンテキストを提供します。同時に多くのペインを開くことができ、それらはグループ化、タイル化（水平または垂直）、またはフロートすることができます(ただし、インタラクティブな操作のみ)。

![DockPane2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/DockPane2.png "Multiple panes")  
 
<!--
Panes are declared within a panes collection element:  
-->
ペインは、ペイン コレクション要素内で宣言されます。

```xml
  <panes>
    <pane id="acme_MapPane" 
          caption="Map" 
          className="MapPane" 
          smallImage="Images\Map16.png" 
          loadingMessage="Initialize..."
          defaultTab="acme_MapTab" 
          defaultTool="acme_ZoomTool">
      <content className="MapPaneView"/>
    </pane>
  </panes>
```

<!--
Panes can be associated with a default tab, and/or a default tool, so that if no other relevant tool or tab is already selected, the default will automatically be selected when the pane is activated.   

Panes are composed of three parts: a DAML definition, a controller, and a view. The controller is similar to what you’ve seen with custom controls and must inherit from the framework Pane base class. The view component is the custom appearance of the control, and this class typically derives from a WPF UserControl. The DAML *className* attribute defines the controller, and the content element defines the view. When the pane in instantiated, the controller is set as the data context of the view. This allows for a view/view-model relationship and all the benefits that accompany this pattern.  
-->
ペインはデフォルトのタブやデフォルトのツールに関連付けることができるため、他の関連するツールやタブがまだ選択されていない場合は、ペインがアクティブ化されたときにデフォルトが自動的に選択されます。

ペインは、DAML 定義、コントローラー、およびビューの3つの部分で構成されています。コントローラは、カスタム コントロールで見たものと似ており、フレームワークのPane 基底クラスから継承する必要があります。ビュー コンポーネントはコントロールのカスタム外観であり、このクラスは通常、WPFUserControl から派生します。DAML *className* 属性はコントローラーを定義し、content 要素はビューを定義します。ペインがインスタンス化されると、コントローラーがビューのデータ コンテキストとして設定されます。これにより、ビュー/ビュー モデルの関係と、このパターンに伴うすべての利点が可能になります。

```C#
  class MapPane : ArcGIS.Desktop.Framework.Contracts.Pane
  {
    protected override Task InitializeAsync()
    {
      // Initialize instance...
      return Task.FromResult(0);
    }
  
    protected override Task UninitializeAsync()
    {
      // Uninitialize instance...
      return Task.FromResult(0);
    }
  
    protected override void OnActivate(bool isActive)
    {
      // Called when activated/deactivated
    }
  }
```

<!--
Panes are managed by the *PaneCollection* class, which is available via *FrameworkApplication.Panes*. Panes are created programmatically using the *PaneCollection.Create* method. This method has an additional overload that allows the caller to pass user defined data; the appropriate constructor will be called on the pane derived class depending on which version of Create is called. After the pane’s constructor is called, the pane’s *InitializeAsync* function is called to give it a chance to initialize asynchronously if necessary. Similarly, when a pane is closed, its *UninitializeAsync* function is called. The *PaneCollection* class also holds the *ActivePane* and has methods for finding and activating existing panes.  

Each pane instance has an associated instance identifier `InstanceID` that allows users to differentiate between multiple instances of the same pane. Panes can further override `ContentID` to provide a custom identifier. `ContentID` correlates to the id defined on the `<pane ...></pane>` element in the DAML.

Panes directly receive mouse and keyboard events; if not handled, the events are forwarded to the current tool if active.  

As you’ll see in more detail in the Undo/Redo section, Panes and DockPanes play a critical role in governing application operations.  

-->
ペインは、*FrameworkApplication.Panes* を介して利用できる *PaneCollection* クラスによって管理されます。ペインは、*PaneCollection.Create* メソッドを使用してプログラムで作成されます。このメソッドには、呼び出し元がユーザー定義データを渡すことを可能にする追加のオーバーロードがあります。呼び出されるCreateのバージョンに応じて、適切なコンストラクターがペイン派生クラスで呼び出されます。ペインのコンストラクターが呼び出された後、ペインの *InitializeAsync* 関数が呼び出され、必要に応じて非同期で初期化する機会が与えられます。同様に、ペインを閉じると、その *UninitializeAsync* 関数が呼び出されます。*PaneCollection* クラスは *ActivePane* も保持し、既存のペインを検索してアクティブ化するためのメソッドを備えています。

各ペイン インスタンスには、ユーザーが同じペインの複数のインスタンスを区別できるようにするインスタンス識別子 `InstanceID` が関連付けられています。ペインはさらに `ContentID` をオーバーライドして、カスタム識別子を提供できます。`ContentID` は、DAML の `<pane ...></pane>` 要素で定義された ID に相関します。

ペインは、マウスとキーボードのイベントを直接受け取ります。処理されない場合、イベントはアクティブであれば現在のツールに転送されます。

Undo/Redo セクションで詳しく説明するように、ペインとドッキング ペインは、アプリケーションの操作を管理する上で重要な役割を果たします。
<!--
#### Pane Captions with Count
-->
#### カウント付きペイン キャプション
<!--
In certain cases, it proves helpful for a pane's caption to reflect the count of other panes of the same type that are currently opened (e.g., 1 of 2). For instance, if multiple instances of the same pane is opened, updating the captions to display "1/2" and "2/2", etc allows users to easily identify and differentiate between the open instances. To accomplish this, set the [GroupID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18517.html) property of the Pane to a unique value. The application keeps track of the number of Panes opened with the same GroupID and this count is presented in the Pane captions; for example, 'MyMap (1/2)' and 'MyMap (2/2)'. Refer to [CustomPaneWithContents Sample](https://github.com/eSRI/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/CustomPaneWithContents) for a complete implementation that demonstrates this.
-->
場合によっては、ペインのキャプションに、現在開いている同じタイプの他のペインの数を反映させると便利です（例:2つのうち1つ）。たとえば、同じペインの複数のインスタンスが開いている場合、キャプションを更新して "1/2" や "2/2" などと表示すると、ユーザーは開いているインスタンスを簡単に識別して区別できます。これを実現するには、ペインの [GroupID](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18517.html) プロパティを一意の値に設定します。アプリケーションは同じ GroupID で開かれたペインの数を記録し、この数はペインのキャプションに表示されます。これを示す完全な実装は、[CustomPaneWithContents Sample](https://github.com/eSRI/arcgis-pro-sdk-community-samples/tree/master/Map-Exploration/CustomPaneWithContents) を参照してください。

```cs
var customPane = FrameworkApplication.Panes.Create(...);
customPane.GroupID = "My Custom Pane";
```

![PaneNumbering.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/PaneNumbering.png "Pane numbering")  


<!--
### Property sheet and page
-->
### プロパティ シートとページ

<!--
Property sheets hold a collection of individual unrelated property pages. Each page contains controls for setting a group of related properties. A property sheet can be shown modal or modeless. 
-->
プロパティ シートには、関連のない個々のプロパティ ページのコレクションが含まれています。各ページには、関連するプロパティのグループを設定するためのコントロールが含まれています。プロパティ シートは、モーダルまたはモードレスで表示できます。

![Layerproperties2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Layerproperties2.png "Property sheet and pages")   

<!--
By default Property Sheets have their own unique size and position, but by setting the `instanceID` attribute one can group Property Sheets to share the same size and position.

Property sheets are purely declarative; they are defined only in DAML and have no corresponding managed class. Property pages, like panes and dock panes, have both declarative and active components; the active portion of all property pages must derive from the *ArcGIS.Desktop.Framework.Contracts.Page* class. The view class typically derives from the WPF *UserControl*.
-->
デフォルトでは、プロパティシートはそれぞれ固有のサイズと位置を持ちますが、`instanceID` 属性を設定することで、プロパティ シートをグループ化して同じサイズと位置を共有することができます。

プロパティ シートは純粋に宣言型です。これらは DAML でのみ定義され、対応する管理対象クラスはありません。ペインやドッキング ペインなどのプロパティ ページには、宣言型コンポーネントとアクティブ コンポーネントの両方があります。すべてのプロパティ ページのアクティブな部分は、*ArcGIS.Desktop.Framework.Contracts.Page* クラスから派生する必要があります。ビュー クラスは通常、WPF *UserControl* から派生します。

```xml
  <propertySheets>
    <insertSheet id="acme_mainSheet"
                  caption="Options">
      <page id="acme_mainOptions"
            caption="Settings"
            className="SettingsPage">
        <content className="SettingsPageView"/>
      </page>
              
    </insertSheet>      
  </propertySheets>
```

<!--
Property pages only load when they become visible. They are not loaded when the sheet loads—the page has to be visited. When a page does load, its *Page.IsLoading* property is first set to true. Next, its *Page.InitializeAsync* function is executed. When the returned task completes, its *IsLoading* property is reset to false.  

Property pages have the option of being conditional. If a condition has been specified for the page in DAML, the page will not appear with the sheet unless its condition is currently satisfied.  

Pages can also be grouped within a sheet by setting the sheet's *hasGroups* attribute to true and specifying a group heading by setting the page's group attribute.  

When a property sheet is displayed with either *PropertySheet.Show* or *PropertySheet.ShowDialog*, data can be passed in as one of the arguments, and all of its pages can access the data using their *Page.Data* property. 

The property sheet dialog box includes a title bar and several buttons: OK, Cancel, and Apply. The Apply button is only presented when the sheet is modeless. The OK button remains enabled as long as all pages report that they are valid *(Page.IsValid)*. The Apply button enables once any page in the sheet sets its *Page.IsModified* property to true and all page are valid. Once Apply or OK are clicked, each page that has set its *IsModified* flag to true will have its *CommitAsync* invoked. Similarly, if the Cancel button is clicked, *CancelAsync* is invoked.  Property pages can optionally show a “Reset Page” button by overriding their CanReset property to return true. When the page is modified, the Reset Page button will be enabled. Clicking on it invokes their override function `ResetAsync()` which should reset the page to defaults.

Finally, when a property sheet closes, each loaded page will have its *Page.Uninitialize* invoked where it can perform any necessary cleanup.

-->
プロパティ ページは、表示されたときにのみ読み込まれます。シートが読み込まれるときには読み込まれません。ページにアクセスする必要があります。ページが読み込まれると、その *Page.IsLoading* プロパティが最初に true に設定されます。次に、その*Page.InitializeAsync* 関数が実行されます。返されたタスクが完了すると、その *IsLoading* プロパティは false にリセットされます。

プロパティページには、条件付きにするオプションがあります。DAMLでページにコンディションが指定されている場合、そのコンディションが現在満たされていなければ、ページはシートに表示されません。

シートの *hasGroups* 属性を true に設定し、ページの group 属性を設定してグループ見出しを指定することにより、ページをシート内でグループ化することもできます。

プロパティシートが *PropertySheet.Show* または *PropertySheet.ShowDialog* のいずれかで表示される場合、データを引数の 1 つとして渡すことができ、そのすべてのページが *Page.Data* プロパティを使用してデータにアクセスできます。

プロパティ シート ダイアログ ボックスには、タイトル バーと、[OK]、[キャンセル]、[適用]のいくつかのボタンがあります。[適用]ボタンは、シートがモードレスの場合にのみ表示されます。ページが有効 *(Page.IsValid)* であると報告している限り、[OK] ボタンは有効のままです。[適用]ボタンは、シート内のいずれかのページがその*Page.IsModified* プロパティを true に設定し、すべてのページが有効になると有効になります。[適用]または[OK]をクリックすると、*IsModified* フラグが true に設定されている各ページで、*CommitAsync* が呼び出されます。同様に、[キャンセル]ボタンをクリックすると、*CancelAsync* が呼び出されます。プロパティ ページは、CanReset プロパティが true を返すようにオーバーライドすることで、オプションで「ページのリセット」ボタンを表示することができます。ページが変更されると、"Reset Page" ボタンが有効になります。このボタンをクリックすると、オーバーライド関数 `ResetAsync()` が呼び出され、ページがデフォルトにリセットされます。

最後に、プロパティ シートを閉じると、読み込まれた各ページの *Page.Uninitialize* が呼び出され、必要なクリーン アップを実行できます。

<!--
### Tab and group
-->
### タブとグループ

<!--
You’ll note that declaring a control does not establish where and how the control will actually appear. The location of controls on the ribbon, including their size and relative placement, is established using the *group* and *tab* elements.  

ArcGIS Pro uses the ribbon paradigm popularized by newer versions of Microsoft Office. The ribbon consists of a single fixed toolbar containing one or more tabs. The number of available (visible) tabs can vary dynamically depending on the state of the application. Tabs are activated through user interaction (clicks), or when directed by code running within the application.  

Each tab is composed of one or more groups, small rectangular regions having a caption and containing one or more controls. The representation of controls within groups varies depending on how frequently the control is expected to be used, and it is configured declaratively in the DAML. Frequently used controls should be large and obvious, while less frequently used tools should be smaller. In addition, controls are typically paired with a caption to make their function more obvious.  
-->
コントロールを宣言しても、コントロールが実際に表示される場所と方法は確立されないことに注意してください。サイズや相対的な配置など、リボン上のコントロールの位置は、*group* と *tab* 要素を使用して確立されます。

ArcGIS Pro は、新しいバージョンの MicrosoftOffice で普及しているリボン パラダイムを使用します。リボンは、1つ以上のタブを含む単一の固定ツール バーで構成されています。使用可能な（表示される）タブの数は、アプリケーションの状態に応じて動的に変化する可能性があります。タブは、ユーザーの操作（クリック）によって、またはアプリケーション内で実行されているコードによって指示されたときにアクティブになります。

各タブは1つ以上のグループで構成され、小さな長方形の領域にはキャプションがあり、1つ以上のコントロールが含まれています。グループ内のコントロールの表現は、コントロールが使用されると予想される頻度によって異なり、DAML で宣言的に構成されます。頻繁に使用するコントロールは大きくてわかりやすいものにする必要がありますが、あまり使用しないツールは小さくする必要があります。さらに、コントロールは通常、機能をより明確にするためにキャプションとペアになっています。

![Tabs2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Tabs2.png "Tab")  
 
<!--
Groups can optionally support a “dialog launcher” button—a small link widget located next to the group caption—which is used to bring up a dialog box where more obscure functions can be accessed. This is specified using the *launcherButtonID* attribute. Groups are declared as lists of controls within a *groups* container element.  
-->
グループは、オプションで「ダイアログ ランチャー」ボタン（グループ キャプションの横にある小さなリンク ウィジェット）をサポートできます。このボタンは、見えない機能にアクセスできるダイアログ ボックスを表示するために使用されます。これは、*launcherButtonID* 属性で指定します。グループは、*groups* コンテナ要素内のコントロールのリストとして宣言されます。

```xml
 <groups>
   <group id="esri_mapping_navigateGroup" caption="Navigate" 
           launcherButtonID="esri_mapping_navigationOptionsButton" 
           smallImage="Images/3DNavigationTool16.png" 
           launcherKeytip="NG">
     <tool refID="esri_mapping_exploreSplitButton" size="large"/>
     <button refID="esri_mapping_zoomFullButton" size="small"/>
     <button refID="esri_mapping_fixedZoomInButton" size="small"/>
     <button refID="esri_mapping_prevExtentButton" size="small"/>
     <button refID="esri_mapping_zoomToSelectionButton" size="small"/>
     <button refID="esri_mapping_fixedZoomOutButton" size="small"/>
     <button refID="esri_mapping_nextExtentButton" size="small"/>
     <gallery refID="esri_mapping_bookmarksNavigateGallery" inline="false" size="large"/>
   </group>  
   <group id="esri_mapping_labelingLayerGroup" caption="Layer"
         smallImage="Images/LabelingRibbonLayer16.png" keytip="ZL">
     <button refID="esri_mapping_labelLayerEnableButton" size="large"/>
   </group>
    <group id="esri_mapping_labelingGroup" caption="Labeling"
           smallImage="Images/MapRibbonLabeling16.png" keytip="ZL">
      <button refID="esri_mapping_labelPauseButton" size="middle" />
      <button refID="esri_mapping_labelViewUnplacedButton" size="middle"/>
      <menu refID="esri_mapping_labelingOptionsMenu" size="middle"/>         
    </group>
 </groups>
```

<!--
In the example above, several groups are declared, and each group lists its contents. Note that the elements refer to previously declared controls. Notice how buttons, for example, specify their image in their declaration under controls, but their size is specified in the group. This is because the same control can appear differently in more than one group (large in group A, but small in group B). Use a label control to provide additional textual information for a group; use a separator to segregate multiple controls in the same group.  

The visibility of the group can be controlled via its "condition" attribute. If the associated condition is true then the group will be visible (on a tab or menu when the tab or menu is visible). If the condition is false then the group will not be visible (when the tab or menu is visible). Using conditions on groups, therefore, it is possible to toggle group visibility in response to different actions or events within the Pro session.  

The group element has an "appearsOnAddInTab" attribute. If this attribute is set to "true" all controls defined within that group will be placed in the ADD-IN tab. This is a quick method to get your controls onto the Pro ribbon without the need to define a new Tab.  The code snippet below creates a "Dynamic Menu" group with one "Tool" on the ADD-IN tab.
-->
上記の例では、いくつかのグループが宣言されており、各グループはその内容をリストしています。要素は以前に宣言されたコントロールを参照することに注意してください。たとえば、ボタンがコントロール下の宣言で画像を指定しているのに、サイズがグループで指定されていることに注意してください。これは、同じコントロールが複数のグループで異なって表示される可能性があるためです（グループ A では large だが、グループ B では small）。ラベル コントロールを使用して、グループに追加のテキスト情報を提供します。セパレータを使用して、同じグループ内の複数のコントロールを分離します。

グループの可視性は、その「condition」属性を介して制御できます。関連するコンディションが true の場合、グループが表示されます（タブまたはメニューが表示されている場合はタブまたはメニューに表示されます）。コンディションが false の場合、グループは表示されません（タブまたはメニューが表示されている場合）。したがって、グループのコンディションを使用すると、Pro セッション内のさまざまなアクションまたはイベントに応じてグループの可視性を切り替えることができます。

group 要素には「appearsOnAddInTab」属性があります。この属性が「true」に設定されている場合、そのグループ内で定義されているすべてのコントロールがアドイン タブに配置されます。これは、新しいタブを定義することなく、コントロールを Pro リボンに配置するための簡単な方法です。以下のコード スニペットは、アドイン タブに1つの「ツール」を持つ「ダイナミック メニュー」グループを作成します。

```xml
  <group id="DynamicMenu_Group1" caption="Dynamic Menu" appearsOnAddInTab="true">
    <!-- host controls within groups -->
    <tool refID="DynamicMenu_FeatureSelectionDynamic" size="large" />
  </group>
```

<!--
When adding controls to a group, use the size attribute to define the control's sizing behavior. The application will automatically choose the most appropriate size for the control based on the application's width and the value of the size attribute.

* default: large, middle, or small
* small: always small
* middle: middle or small (never large, for backward compatibility)
* large: always large
* neverSmall: large or middle
* neverMiddle: large or small
* neverLarge: middle or small

When a group is being constructed, each incoming control is added to an internal group as long as its size matches the previous control up to a count of three. An incoming control with a different size starts a new internal group.  For example, three consecutive buttons all with size 'default', may appear large (side-by-side) if the application is wide but will collapse into a single tower as the application width shrinks.

Like controls, existing groups can be modified in DAML. The following example inserts a new button into an existing group and removes a button:  
-->
グループにコントロールを追加する場合、size 属性を使用してコントロールのサイズ設定を定義します。アプリケーションは、アプリケーションの幅と size 属性の値に基づいて、コントロールに最も適したサイズを自動的に選択します。

* default：大、中、小
* small: 常に小
* middle: 中または小（後方互換性のため、決して大にはなりません。）
* large: 常に大
* neverSmall: 大または中
* neverMiddle: 大または小
* neverLarge: 中または小

グループが構築されるとき、各入力コントロールは、そのサイズが前のコントロールと一致する限り、3 カウントまで内部グループに追加される。異なるサイズのコントロールが入力されると、新しい内部グループが開始される。 例えば、サイズが「default」である 3 つの連続したボタンは、アプリケーションの幅が広い場合は大きく（横に並んで）表示されますが、アプリケーションの幅が狭くなると 1 つのタワーに折りたたまれます。

コントロールと同様に、既存のグループは DAML で変更できます。次の例では、新しいボタンを既存のグループに挿入し、ボタンを削除します。

```xml
  <updateModule refID="esri_mapping">
    <groups>
      <updateGroup refID="esri_mapping_navigateGroup">
        <insertButton refID="acme_FullExtent" 
                      insert="before" 
                      placeWith="esri_mapping_zoomFullButton" 
                      separator="true"/>
        <deleteButton refID="esri_mapping_fixedZoomOutButton"/>
      </updateGroup>
    </groups>
  </updateModule>
```

<!--
Once a group is declared, it can be referenced and placed on tabs. Tabs are declared as lists of groups within a tab's collection element. In the following example, the previously declared groups are added to a new tab with an id “esri_mapping_homeTab”:  
-->
グループが宣言されると、それを参照してタブに配置できます。タブは、タブのコレクション要素内のグループのリストとして宣言されます。次の例では、以前に宣言されたグループが、id が「esri_mapping_homeTab」の新しいタブに追加されています。 

```xml
  <tabs>
    <tab id="esri_mapping_homeTab" 
         caption="MAP" 
         condition="esri_mapping_pane_core" 
         keytip="M">
      <group refID="esri_core_clipboardGroup" />
      <group refID="esri_mapping_navigateGroup" />
      <group refID="esri_mapping_mapGroup" />
      <group refID="esri_mapping_selectionGroup" />
      <group refID="esri_mapping_inquiryGroup" />
      <group refID="esri_mapping_labelingGroup" />
    </tab>
  </tabs>
```

<!--
Like controls, a tab’s relevance can be governed using a condition. The condition attribute is used to control whether or not the tab is visible, and thus available. Conditions are not used to control tab activation, only tab availability. If no condition is specified, the tab will always be visible.  

Collections of related tabs can be grouped together to improve clarity. These collections are called tab groups. On the ribbon displayed below, there is a tab group containing three tabs:   
-->
コントロールと同様に、タブの関連性はコンディションを使用して管理できます。コンディション属性は、タブが表示され、使用可能かどうかを制御するために使用されます。コンディションはタブのアクティブ化を制御するために使用されるのではなく、タブの可用性のみを制御します。コンディションが指定されていない場合、タブは常に表示されます。

関連するタブのコレクションは、わかりやすくするために、グループ化できます。これらのコレクションはタブ グループと呼ばれます。以下に表示されるリボンには、3つのタブを含むタブ グループがあります。

![TabGroup.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/TabGroup.png "Tab group")  

<!--
Tab groups are declared within a *tabGroups* collection element and consist of an id. Tabs are associated with a tab group using the *tabGroupID* attribute. Previously at 2x the tab groups supported a caption and a background color, now they have a background color of Esri_White.
-->
タブ グループは、*tabGroups* コレクション要素内で宣言され、ID で構成されます。タブは、*tabGroupID* 属性を使用してタブ グループに関連付けられます。以前は 2.x タブ グループはキャプションと背景色をサポートしていましたが、現在は Esri_White の背景色に変更されています。

```xml
  <tabGroups>
    <tabGroup id="esri_mapping_featureLayerTabGroup">
    </tabGroup>
  </tabGroups>
  
  <tab id="esri_mapping_featureLayerAppearanceTab" 
       caption="APPEARANCE" 
       condition="esri_mapping_onlyFeatureLayersSelectedCondition" 
       tabGroupID="esri_mapping_featureLayerTabGroup" 
       keytip="JA">
    <group refID="esri_mapping_layerScaleVisibilityGroup"/>
    <group refID="esri_mapping_layerEffectsGroup" />
    <group refID="esri_mapping_layerSymbology" />
    <group refID="esri_mapping_layerExtrusion" />
    <group refID="esri_mapping_layer3DGroup" />
  </tab>
```
<!--
Tab groups are typically used in situations where the user temporarily enters a mode, such as “editing graphic elements.” Tab groups are not usually used with tabs that are perpetually visible (global tabs). Tabs in a tab group should have the same *condition*. If any tab in a tab group has a relevant condition, the entire tab group is displayed.  
-->
タブ グループは通常、「グラフィック エレメントの編集」など、ユーザーが一時的にモードに入る状況で使用されます。タブ グループは通常、永続的に表示されるタブ（グローバル タブ）では使用されません。タブ グループ内のタブは同じコンディションである必要があります。タブ グループ内のいずれかのタブに関連するコンディションがある場合、タブ グループ全体が表示されます。

<!--
#### Tab Conditions
-->
#### タブ コンディション

<!--
Like controls, a tab’s relevance can be governed using a condition. The condition attribute is used to control whether or not the tab is visible, and thus available. Conditions are not used to control tab activation, only tab availability. If no condition is specified, the tab will always be visible. Groups within tabs are also conditional. This should prevent the need for creating multiple tabs that look nearly identical.

To support accessibility, an appropriate keytip should be supplied for each Tab. The character/s chosen should make sense and should not conflict with any existing keytips; keytips can consist of multiple characters to disambiguate if necessary.
-->
コントロールと同様に、タブの関連性はコンディションを使用して管理できます。コンディション属性は、タブが表示され、使用可能かどうかを制御するために使用されます。コンディションはタブのアクティブ化を制御するために使用されるのではなく、タブの可用性のみを制御します。コンディションが指定されていない場合、タブは常に表示されます。タブ内のグループもコンディションを含みます。これにより、ほぼ同じように見える複数のタブを作成する必要がなくなります。

アクセシビリティをサポートするには、タブごとに適切なキー チップを提供する必要があります。選択した文字は意味があり、既存のキー チップと競合しないようにする必要があります。キー チップは、必要に応じて明確にするために複数の文字で構成できます。

<!--
#### Subgroups
-->
#### サブグループ
<!--
Subgroups are optionally declared inside groups. Subgroups provide finer control over ribbon scaling and ensure that the user experience is optimal when the application window is resized. Each subgroup can hold up to 3 controls. A subgroup has two attributes: `size` and `verticalAlignment`

If the automatic grouping of controls discussed above is undesirable, use a 'subgroup' to provide finer control. For example, if you have four buttons in your group, you may want two stacks of two instead of three and one. Each subgroup can hold up to 3 controls. A subgroup has two attributes: `size` and `verticalAlignment`
-->
サブグループは、オプションでグループ内で宣言されます。サブグループは、リボンのスケーリングをより細かく制御し、アプリケーション ウィンドウのサイズが変更されたときにユーザーエクスペリエンスが最適になるようにします。各サブグループは、最大 3 つのコントロールを保持できます。サブグループには `size` と `verticalAlignment` の 2 つの属性があります。

上述したコントロールの自動グループ化が望ましくない場合は、「サブグループ」を使ってより細かいコントロールを行います。 例えば、グループ内に 4 つのボタンがある場合、3 つと 1 つではなく、2 つのスタックを 2 つにすることができます。各サブグループは、最大 3 つのコントロールを保持できます。サブグループには `size` と `verticalAlignment` の 2 つの属性があります。

```xml
<subgroups>
    <!-- Can only have 3 items in a subgroup-->
    <subgroup id="esri_core_editBtns" size="MediumThenSmallWhenSmall" 
                                          verticalAlignment="Center" >
      <button refID="esri_core_editCutButton"/>
      <button refID="esri_core_editCopyButton"/>
      <button refID="esri_core_editCopyPaths"/> 
    </subgroup>
</subgroups>
```

<!--
verticalAlignment can be "Center" or "Top" (Default)

size can be one of the following:
-->
verticalAlignment は、「Center」または「Top」（デフォルト）を設定できます。

サイズは次のいずれかになります。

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
| MediumThenSmallWhenSmall            | リボン サイズが *Large* または *Medium* の場合、子コントロールは *Medium* 可変サイズを使用します。リボン サイズが *Small* である場合、*Small* 可変サイズに変更されます。   																																				| 

Large  
![subGroups2_new.png](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/subGroups2_new.png "Subgroups")

Medium  
![subGroups3_new.png](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/subGroups3_new.png "Subgroups")

Small   
![subGroups4_new.png](https://Esri.github.io/arcgis-pro-sdk/images/RibbonTabsandGroups/subGroups4_new.png "Subgroups")

<!--
Multiple subgroups can be declared within a group. 
-->
グループ内で複数のサブグループを宣言できます。

```xml
<subgroups>
  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup1" 
         verticalAlignment="Top" size="Default">
    <button refID="esri_datasourcesraster_georefAutoFitToRefButton"/>
    <button refID="esri_datasourcesraster_georefImportControlPointsButton"/>
    <button refID="esri_datasourcesraster_georefAddControlPointsButton" 
          separator="false" />
  </subgroup>
  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup2" 
         verticalAlignment="Center" size="LargeThenSmallWhenMedium">
    <gallery refID="esri_datasourcesraster_georefXformTypesGallery"/>
    <button refID="esri_datasourcesraster_georefAutoAdjustButton" 
          separator="false" />	
  </subgroup>        
  <subgroup id="esri_datasourcesraster_georefAdjustSubGroup3" 
         verticalAlignment="Top" size="MediumThenSmallWhenSmall">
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
<group id="esri_datasourcesraster_georefAdjustGroup" caption="Adjust" 
  smallImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/RasterGeoRefTransform16.png">
  <subgroup refID="esri_datasourcesraster_georefAdjustSubGroup1"/>
  <subgroup refID="esri_datasourcesraster_georefAdjustSubGroup2"/>
  <subgroup refID="esri_datasourcesraster_georefAdjustSubGroup3"/>
</group>
```

<!--
#### Scaling controls using sizePriorities
-->
#### sizePriorities を使用したスケーリングのコントロール

<!--
The `group` DAML element has a `sizePriorties` property that can be used to prioritize collapsing of groups when shrinking the application. By default, controls within groups start shrinking from right to left. This default behavior can be changed by configuring the `sizePriorties` attribute of the group element. 

A lower priority means that the size variant (large, medium, small, collapsed) will be applied sooner (large controls) and a larger priority means that the variant will be applied later (small controls). The priority number is in relation to the other groups, so specific numbers don't mean anything, just higher or lower. The first number in the array is used for comparison. The priorities are large to medium, medium to small, and finally small to collapsed. It is recommended to use `subgroups` to control how groups collapse.

In the DAML code snippet below, 3 groups are defined.  The group element with id `SizePrioritiesTesting_Group2` has the lowest priority of the 3 groups since it has the lowest first number in the sizePriorities attribute value array (10,70,110) with a value of 10. So this group will be the first group to shrink, followed by the group with id `SizePrioritiesTesting_Group1`. The last group to shrink is group with id `SizePrioritiesTesting_Group3`.
-->
`group` DAML 要素には `sizePriorties` プロパティがあり、アプリケーションを縮小するときにグループの折りたたみを優先するために使用できます。デフォルトでは、グループ内のコントロールは右から左に縮小し始めます。このデフォルトの動作は、グループ要素の `sizePriorties` 属性を構成することで変更できます。

優先度が低い（大きなコントロール）ほど、サイズのバリエーション（大、中、小、折りたたみ）が早く適用され、優先度が高い（小さなコントロール）ほど、バリエーションが後で適用されます。優先順位番号は他のグループに関連しているため、特定の番号は何の意味も持たず、単に高いか低いかです。配列の最初の数値が比較に使用されます。優先順位は、大から中、中から小、そして最後に小から折りたたみです。グループの折りたたみ方法を制御するには、`subgroups` を使用することをお勧めします。

以下の DAML コード スニペットでは、3 つのグループが定義されています。ID が `SizePrioritiesTesting_Group2` のグループ要素は、sizePriorities 属性値の配列（10,70,110）の最初の番号が 10 で最小であるため、3 つのグループの中で最も低い優先度を持っています。したがって、このグループは縮小する最初のグループになります。その後に `SizePrioritiesTesting_Group1` という ID を持つグループが続きます。最後に縮小するグループは、ID が `SizePrioritiesTesting_Group3` のグループです。

```xml
      <groups>
        <group id="SizePrioritiesTesting_Group1" caption="2nd to shrink" sizePriorities="20,60,100">
          <subgroup refID="sub1a" />
          <subgroup refID="sub1b" />
        </group>
        <group id="SizePrioritiesTesting_Group2" caption="1st to shrink" sizePriorities="10,70,110" >
          <subgroup refID="sub2a" />
          <subgroup refID="sub2b" />
        </group>
        <group id="SizePrioritiesTesting_Group3" caption="Last to shrink" sizePriorities="30,80,120">
          <subgroup refID="sub3a" />
          <subgroup refID="sub3b" />
        </group>
      </groups>
      <subgroups>
        <subgroup id="sub1a" size="Default">
        ...
```

![sizePriorities](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/sizePriorities.PNG "sizePriorities")

<!--	
### Toolbar
-->
### ツールバー

<!--
The ribbon group supports an inner collection/grouping of controls into a toolbar. Toolbars are purely declarative, and their definition describes what the toolbar looks like according to how much space is available on the ribbon. Toolbars are designed to draw as one long control; if there are size constraints, the toolbar will stack its groups to save real estate. For example, when there is a lot of room on the ribbon, such as when the user expands the main window, all of the toolbar’s groups appear in one long row. As the application shrinks, the toolbar will move successive groups under one another. Only one toolbar should be declared in a group. The following example shows a toolbar with several combo boxes and buttons:  
-->
リボン グループは、ツールバーへのコントロールの内部コレクション/グループ化をサポートします。ツール バーは純粋に宣言型であり、その定義は、リボンで使用可能なスペースの量に応じてツール バーがどのように見えるかを示します。ツール バーは、1つの長いコントロールとして描画するように設計されています。サイズの制約がある場合、ツールバーはそのグループを積み重ねてスペースを節約します。たとえば、ユーザーがメイン ウィンドウを展開したときなど、リボンに多くのスペースがある場合、ツール バーのすべてのグループが 1 つの長い行に表示されます。アプリケーションが縮小すると、ツール バーは連続するグループを相互に移動します。グループで宣言するツール バーは1つだけです。次の例は、いくつかのコンボ ボックスとボタンを備えたツール バーを示しています。

```xml
  <toolbars>
    <toolbar id="esri_mapping_labelTextSymbolFontToolbar">
      <group>
        <comboBox refID="esri_mapping_labelTextSymbolFontFamilyComboBox" />
        <comboBox refID="esri_mapping_labelTextSymbolFontSizeComboBox"/>
        <button refID="esri_mapping_labelTextSymbolIncreaseSizeButton"/>
        <button refID="esri_mapping_labelTextSymbolDecreaseSizeButton" />
      </group>
      <group>
        <comboBox refID="esri_mapping_labelTextSymbolFontStyleComboBox" />
        <customControl refID="esri_mapping_labelTextSymbolColorPicker"/>
      </group>
    </toolbar>
  </toolbars>
```

<!--	
### Custom Toolbar
-->
### カスタム ツールバー

<!--	
New at ArcGIS Pro 3.7 is the concept of a custom toolbar, aka "system" toolbars in the Pro UI help documentation. Custom toolbars can be added to Pro views (technically, Pro elements defined as "panes"). This can be existing views such as a Map View, or the Attribute table or a custom Pane created using ArcGIS Pro SDK. Custom toolbars should contain tools that are relevant to the view and related workflows. 
-->
ArcGIS Pro 3.7 の新機能として、カスタムツールバー（Pro UI ヘルプドキュメントでは「システム」ツールバーとも呼ばれます）の概念が導入されました。カスタムツールバーは、Pro ビュー（厳密には「ペイン」として定義される Pro 要素）に追加できます。これは、マップビューや属性テーブルなどの既存のビュー、または ArcGIS Pro SDK を使用して作成したカスタムペインに追加できます。カスタムツールバーには、ビューおよび関連するワークフローに関連するツールを含める必要があります。

<!--	
Custom toolbars are defined within the new `<customToolbars>...</customToolbars>` section in the Config.daml. There is no code behind. Custom toolbars can include buttons, split buttons, tools, menus, button palettes, and so forth - much the same as a tab on the ribbon. Custom toolbars also come with a "built-in" UI customization experience which is described in the Pro help here: [Customize toolbars on a view](https://doc.esri.com/en/arcgis-pro/latest/get-started/customize-toolbars.html). Once defined, a custom toolbar reference can be added to a view/pane declaration within the Config.daml. The `<pane...>` element, starting at 3.7, can now contain a child `<toolbars>` element that contains the relevant custom toolbar reference or references. Note: Adding multiple toolbars to a pane will 'stack' them on the view. The code snippet below shows adding a custom toolbar reference to a view/pane:
-->
カスタムツールバーは、Config.daml の新しい `<customToolbars>...</customToolbars>` セクションで定義します。コードは不要です。カスタムツールバーには、ボタン、分割ボタン、ツール、メニュー、ボタンパレットなどを含めることができます。これは、リボンのタブとほぼ同じです。カスタムツールバーには、Pro ヘルプの [ビューのツールバーをカスタマイズする](https://doc.esri.com/en/arcgis-pro/latest/get-started/customize-toolbars.html) で説明されている「組み込み」の UI カスタマイズ機能も備わっています。カスタムツールバーを定義すると、Config.daml 内のビュー/ペイン宣言にカスタムツールバー参照を追加できます。バージョン 3.7 以降では、`<pane...>` 要素に、関連するカスタムツールバー参照を含む子要素 `<toolbars>` を追加できるようになりました。注: ペインに複数のツールバーを追加すると、ビュー上にツールバーが「積み重ねて」表示されます。以下のコードスニペットは、ビュー/ペインにカスタムツールバー参照を追加する方法を示しています。

```xml

<modules>
  <insertModule ...>
    <tabs>...
    </tabs>
    <controls>
      <button id="CustomToolbarsOnPanes_Button1Toolbar" ....</button>
      <button id="CustomToolbarsOnPanes_Button2Toolbar" ....</button>
      ....
   </controls>
  ...
   <customToolbars>
   <!-- custom toolbars must be declared within the "customToolbars" element -->
     <toolbar id="CustomToolbarsOnPanes_Toolbar1" caption="Custom Toolbar 1" >
       <button refID="CustomToolbarsOnPanes_Button1Toolbar" size="middle" />
       <button refID="CustomToolbarsOnPanes_Button2Toolbar" size="middle" />
       <button refID="CustomToolbarsOnPanes_Button3Toolbar" size="middle" />
       <button refID="CustomToolbarsOnPanes_Button4Toolbar" size="middle" />
       <splitButton refID="CustomToolbarsOnPanes_SplitButton1" />
     </toolbar>
   </customToolbars>
     ...
   <panes>
     <!-- custom pane declared by the addin - note the child  "toolbars\toolbar" element referencing
            the custom toolbar -->
     <pane id="CustomToolbarsOnPanes_Pane1" caption="Pane 1" className="Pane1ViewModel" 
           smallImage="GenericButtonGreen16"   defaultTab="esri_mapping_homeTab" 
           defaultTool="esri_mapping_navigateTool">
          <content className="Pane1View" />
          <toolbars>
            <toolbar refID="CustomToolbarsOnPanes_Toolbar1" />
          </toolbars>
     </pane>
  </panes>
```

![CustomtoolbarsOnCustomPane.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideCustomToolbars/CustomtoolbarsOnCustomPane.png)

<!--	
Refer to the [ProGuide Custom toolbars for view panes](ProGuide-Custom-toolbars-for-view-panes) for more details.
-->
詳細については、[ProGuide Custom toolbars for view panes](ProGuide-Custom-toolbars-for-view-panes) を参照してください。

<!--
## Wizard

Wizards are somewhat like Property sheets, they are declared at the root level (outside of a module). Wizards are themselves purely declarative, you just have to create and list the pages. You cannot update a wizard. Wizards can either hide or show a list of their page constituents (see graphics below). If the list of pages is visible, users can jump to any page at any time unless CanJumpTo on the target page objects. A subtle red underscore indicates the currently invalid pages – the page tooltips also signal invalidity. When the page list is hidden, users cannot advance to the next page until the current page is valid. Finish is enabled only when all the pages are valid.

This DAML example shows the definition for the geodatabase "New Feature Class" wizard:

```xml
<wizards>
    <insertWizard id="esri_Geodatabase_FeatureClassWizard" caption="New Feature Class"
                  pageHeight="400" pageWidth="600"
                  isPageListVisible="true"
                  resizable="true">
      <page id="esri_Geodatabase_FeatureClassPage1" caption="Name" 
              className="Wizards.WizardPage1">
        <tooltip>Step 1</tooltip>
        <content className="Wizards.WizardView1"/>
      </page>
  </wizards>
```

![wizard](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Wizard1.png "Wizard")

Use the static `FrameworkApplication.ShowWizard` method to open a wizard. Pass the id as well as any data you want the pages to work with. If the wizard is cancelled, false is returned; Finish returns true.

```cs
protected override void OnClick()
{
  bool? success = FrameworkApplication.ShowWizard("esri_Geodatabase_FeatureClassWizard", 
                                                     new TestData());
  ...
```

You create pages for the wizard by inheriting from WizardPage

```cs
 internal class CustomWizardPage1 : ArcGIS.Desktop.Framework.Contracts.WizardPage {
   ...
 }

```
-->

<!--
## Command Search
-->
## コマンドの検索

<!--
The "Command Search control" located next to the applciation title in ArcGIS Pro’s ribbon can be used to quickly find and execute commands by typing keywords into the edit box located on the control.  When plugins such as a button or tool control are added to Pro's UI using an add-in, they are automatically "discoverable" by the Command Search control on the application's ribbon.  

In the screenshot below, "Create Multi-Point Graphics" button has been added to the SDK tab on Pro's ribbon using an add-in. The button control is listed in the Command Search control's result when a search string (DAML button ID in this case) is supplied to the control. _**Note:**_ The plugin's DAML ID, Caption or Tooltip can be used as search strings in the Command Search control.
-->
ArcGIS Pro のリボン内のアプリケーション タイトルの横にある「コマンド検索コントロール」を使用して、コントロールにある編集ボックスにキーワードを入力することで、コマンドをすばやく見つけて実行できます。ボタンやツール コントロールなどのプラグインがアドインを使用して Pro の UI に追加されると、それらはアプリケーションのリボンのコマンド検索コントロールによって自動的に「検索可能」になります。

下のスクリーンショットでは、アドインを使用して、Pro のリボンの SDK タブに「Create Multi-Point Graphics」ボタンが追加されています。 ボタン コントロールは、検索文字列（この場合は DAML ボタン ID）がコントロールに提供されると、コマンド検索コントロールの結果にリストされます。 _**注:**_ プラグインの DAML ID、キャプション、またはツール チップは、コマンド検索コントロールの検索文字列として使用できます。

![command-search.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/command-search.png)

<!--
To exclude commands from appearing in the Command Search results, use the daml attribute `hidden="true"`. This is an optional attribute, the default value is "false". Button and tools created by an add-in are automatically "discoverable" by the Command Search control.
-->
コマンド検索結果にコマンドが表示されないようにするには、daml 属性 `hidden="true"` を使用します。 これはオプションの属性で、デフォルト値は「false」です。 アドインによって作成されたボタンとツールは、コマンド検索コントロールによって自動的に「検索可能」になります。

```xml
<button id="CommandSearchTesting_Multi_Point_Graphics" hidden="true" caption="Create Multi-Point Graphics" 
                className="CommandSearchButton" loadOnClick="true" 
                smallImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/EvilGenius16.png" 
                largeImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/EvilGenius32.png">
 <tooltip heading="Create Multi-Point Graphics">Sketch a line to create multi-point graphics<disabledText />
 </tooltip>
</button> 
```

<!--
Refer to the [Pro Guide Command Search](ProGuide-Command-Search) for more information on Command Search.
-->
コマンド検索の詳細については、[Pro Guide Command Search](ProGuide-Command-Search) を参照してください。

<!--
### Suggested Commands
-->
### コマンドのサジェスト

<!--
When focus is initially shifted to within the Command Search control by clicking or tabbing into it, recently used commands and a composite list of suggested commands are visible. The suggested items listed will vary depending on the currently active tab. 
-->
クリックまたはタブでコマンド検索コントロール内に最初にフォーカスを移動すると、最近使用したコマンドと提案されたコマンドの複合リストが表示されます。リストされているサジェスト項目は、現在アクティブなタブによって異なります。

![suggested-commands2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/suggested-commands2.png)

<!--
The list of suggested commands is determined at runtime rather than statically using DAML in order to provide a more appropriately tuned list to the state the application is within. Each ribbon tab is declared within the scope of a module, and it is the parent module that determines the suggested command list. While a particular tab may contain groups associated with a diverse array of functionality (associated with other modules), it remains the responsibility of the module that initially _declared_ the tab to act as a representative of all the groups and provide an appropriate list.

Modules are coded to provide the suggested command list through the [GetSuggestedCMDIDs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72395.html) override on the Module class; the method is called on the appropriate module whenever the user switches the active ribbon tab. If the module associated with the currently active tab does not implement this override, the global default list (statically defined by the application) will be presented to the user. For a better user experience, it is important for developers to provide an appropriate list by implementing this override.

The example below demonstrates a module which provides different lists of suggestions depending on the specified tab ID.
-->
サジェストされるコマンドのリストは、アプリケーションが置かれている状態により適切に調整されたリストを提供するために、DAML を静的に使用するのではなく、実行時に決定されます。各リボン タブはモジュールのスコープ内で宣言され、サジェストされるコマンド リストを決定するのは親モジュールです。特定のタブには、さまざまな機能（他のモジュールに関連付けられている）に関連付けられたグループが含まれている場合がありますが、すべてのグループの代表として機能し、適切なリストを提供することは、を最初にタブを _宣言_ したモジュールの責任です。

モジュールは、モジュール クラスの [GetSuggestedCMDIDs](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic72395.html) オーバーライドを通じてサジェスト コマンド リストを提供するようにコーディングされています。このメソッドは、ユーザーがアクティブなリボン タブを切り替えるたびに、適切なモジュールで呼び出されます。現在アクティブなタブに関連付けられているモジュールがこのオーバーライドを実装していない場合、（アプリケーションによって静的に定義された）グローバル デフォルト リストがユーザーに表示されます。ユーザー エクスペリエンスを向上させるには、開発者がこのオーバーライドを実装して適切なリストを提供することが重要です。

以下の例は、指定されたタブ ID に応じて異なるサジェスト リストを提供するモジュールを示しています。

```cs
  public override string[] GetSuggestedCMDIDs(string activeTabID) 
  {
    if (string.Compare(activeTabID, "CommandSearchTesting_Tab1", true) == 0)
    {
      return new[] { "CommandSearchTesting_Multi_Point_Graphics", 
                     "esri_core_showOptionsSheetButton", "esri_mapping_clearSelectionButton" };
    }
    else
    {
      return new string[] { "esri_core_openProjectButton", "esri_core_showProjectView" };
    }
  }
```

<!--
## Command filters
-->
## コマンド フィルター

<!--
"Command filters" is a mechanism that allows developers to intercept (or "filter") DAML commands (such as Buttons or Tools) before they are executed and/or disable the command's button on the UI. This is useful when you want to prevent a command from executing based on certain conditions, such as the current state of the application or the user's permissions.

To implement a "Command Filter" you have to create a class that is derived from the abstract ArcGIS Pro API class `ArcGIS.Desktop.Framework.Contracts.CustomizationFilter` and also implements `IDisposable`.
This new "Command Filter" class can then override two virtual methods: `OnCanExecuteCommand` and `OnExecuteCommand`. The `OnCanExecuteCommand` method is called to define the Command's UI state: return 'true' to enable the Command's UI, return 'false' to disable the Command's UI. The `OnExecuteCommand` method is called when a command is clicked on the UI. If the method returns true, the command is executed and if the method returns false the command is not executed.

**Note:** For your "Command Filter" class to work, the class must be registered with ArcGIS Pro using the `ArcGIS.Desktop.Framework.FrameworkApplication.RegisterCustomizationFilter` method.

-->
「コマンド フィルター」は、開発者が DAML コマンド（ボタンやツールなど）を実行する前にインターセプト（または「フィルター」）したり、UI 上でコマンドのボタンを無効にしたりすることを可能にするメカニズムです。これは、アプリケーションの現在の状態やユーザーの権限など、特定の条件に基づいてコマンドの実行を阻止したい場合に便利です。

「コマンド フィルター」を実装するには、ArcGIS Pro API の抽象クラス `ArcGIS.Desktop.Framework.Contracts.CustomizationFilter` から派生し、`IDisposable` を実装したクラスを作成する必要があります。
この新しい「Command Filter」クラスは、2 つの仮想メソッド `OnCanExecuteCommand` と `OnExecuteCommand` をオーバーライドできます。 OnCanExecuteCommand` メソッドはコマンドの UI の状態を定義するために呼び出されます。コマンドの UI を有効にするには 'true' を返し、コマンドの UI を無効にするには 'false' を返します。'OnExecuteCommand` メソッドはコマンドが UI 上でクリックされると呼び出されます。このメソッドが true を返せばコマンドは実行され、false を返せばコマンドは実行されません。

**注:** 「Command Filter」クラスを動作させるには、`ArcGIS.Desktop.Framework.FrameworkApplication.RegisterCustomizationFilter` メソッドを使用して ArcGIS Pro にクラスを登録する必要があります。

<!--
## UI controls
-->
## UI コントロール

<!--
### Burger button
-->
### ハンバーガー ボタン

<!--
ArcGIS Pro has a few UI controls that can be used in your add-ins and configurations.  They are listed below:

The [burger button](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15037.html) is a menu for settings or advanced features. It is typically in the right-hand corner of dockpanes. This control has a dependency on `ArcGIS.Desktop.Shared.WPF.dll` from {ArcGIS Pro Installation folder}\bin folder.
-->
ArcGIS Proには、アドインと構成で使用できる UI コントロールがいくつかあります。それらは以下にリストされています。

[ハンバーガー ボタン](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15037.html)は、設定や高度な機能のためのメニューです。通常、ドッキング ペインの右隅にあります。このコントロールは、{ArcGIS Pro インストール フォルダー}\bin フォルダーの `ArcGIS.Desktop.Shared.WPF.dll` に依存しています。

```xml
xmlns:frameworkControls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
            <frameworkControls:BurgerButton>
                <frameworkControls:BurgerButton.PopupMenu>
                    <ContextMenu>
                        <MenuItem Header="Item 1"/>
                        <MenuItem Header="Item 2"/>
                    </ContextMenu>
                </frameworkControls:BurgerButton.PopupMenu>
     </frameworkControls:BurgerButton>
```

![burgercontrol](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/burgercontrol.png "Burger button control")

<!--
### DateTimePicker Control
-->
### DateTimePicker コントロール

<!--
The [DateTimePickerControl](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14715.html) provides a UI for displaying or choosing a date/time. The Date picker control allows the user to select a date/time by either typing it into a text field or by using a drop-down in the calendar. 
-->
[DateTimePickerControl](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14715.html) は、日付/時刻を表示または選択するための UI を提供します。DateTimePicker コントロールを使用すると、ユーザーは日付/時刻をテキスト フィールドに入力するか、カレンダーのドロップ ダウンを使用して選択できます。

```xml
xmlns:mapping="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
<mapping:DateTimePickerControl x:Name="DateTimePickerControl" />
```

<!--
This control has a [Mode property](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18525.html) that can be used to display the date only, time only, date and time only or Date with the Time offset. You can also display a text box with the selected date by setting the [ShowTextBox](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14716.html)  property on the control to `true`.
-->
このコントロールには、日付のみ、時刻のみ、日付と時刻のみ、または時刻オフセット付きの日付を表示するために使用できる [Mode プロパティ](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18525.html) があります。また、コントロールの [ShowTextBox](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic14716.html) プロパティを `true` に設定することで、選択した日付を含むテキスト ボックスを表示することもできます。

<!--
### Circular animation
-->
### 円形アニメーション

<!--
The [circular animation control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15043.html) is a simple animation control. It is a ring of circles with different opacity. The animation occurs when we rotate the ring.
-->
 [円形アニメーション コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15043.html) は、単純なアニメーション コントロールです。異なる透明度の円の輪です。リングを回転させるとアニメーションが発生します。

```xml
xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
<controls:CircularAnimationControl Foreground="Maroon" SpeedRatio="0.5" Visibility="Visible"/>

```

![CircularAnimation](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/circular-animation.png "Circular Animation control")

<!--
### Info button
-->
### Info ボタン

<!--
The [Info button control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74500.html) is a 'more information' button showing a simple tooltip. 
-->
[Info ボタン コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74500.html) は、シンプルなツール チップを表示する「詳細情報」ボタンです。

```xml
xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
<controls:InfoButton Margin="5" Header="Max Scale" 
   Description="This is the maximum amount of detail available at that extent for vector tile layers"/>

```

![InfoButton](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/info-button.png "Info Button control")



<!--
### Message label
-->
### メッセージ ラベル

<!--
[ArcGIS message label control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15049.html) is a custom label control for displaying Error, Warning, Confirmation and Information messages.
-->
[ArcGIS メッセージ ラベル コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15049.html) は、エラー、警告、確認、および情報メッセージを表示するためのカスタム ラベル コントロールです。

```xml
xmlns:frameworkControls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"

<frameworkControls:MessageLabel MessageType="Confirmation" Severity="High" ShowHelp="True" 
Content="Please enter an integer" Width="300" Visibility="Visible" />

```

![MessageLabel](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/MessageLabel.png "Message Label control")


<!--
### Search textbox
-->
### 検索テキストボックス

<!--
The [Search TextBox control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15061.html) is a custom search control in ArcGIS.Desktop.Framework.dll that provides an optional search history menu.
-->
 [検索テキストボックス コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15061.html) はオプションの検索履歴メニューを提供する ArcGIS.Desktop.Framework.dll のカスタム検索コントロールです。

```xml
xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
<controls:SearchTextBox InfoText="Search features" SearchMode="Manual" 
    Search="SearchTextBox_Search" Width="200"/>
```
![SearchTextBox-Manual](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/searchtextbox-manual.png "Search Text box: Manual")

```xml
xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
<controls:SearchTextBox InfoText="Search features" SearchMode="Auto" ShowHistory="True" Search="SearchTextBox_Search" Width="200" />
```

![SearchTextBox-Auto](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/searchtextbox-auto.png "Search Text box: Auto")


### TabIndicator

<!--
Pro uses the TabIndicator [topic20582.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20582.html) on its content panes to display a collection of images. These images are presented in a horizontal view at the top of the dockpane with a custom indicator embellishment.  You can click on the images to view the options for that choice.
-->
Proは、コンテンツ ペインで TabIndicator [topic20582.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20582.html) を使用して、画像のコレクションを表示します。これらの画像は、カスタム インジケーターの装飾が施されたドッキング ペインの上部に水平方向のビューで表示されます。画像をクリックすると、その選択肢のオプションが表示されます。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/ProSubPanelIndicator.png" width="40%">

<!--
You can create your own content panes (Dockpane, etc..) and include the TabIndicator custom control to get the same look and feel as ArcGIS Pro.  The TabIndicator will display your collection of items with the images.  
-->
独自のコンテンツ ペイン（ドッキング ペインなど）を作成し、TabIndicator カスタム コントロールを含めて、ArcGIS Pro と同じルック アンド フィールを取得できます。TabIndicator は、アイテムのコレクションを画像とともに表示します。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/CustomSubPanelIndicator.png" width="40%">


```xml
  ...
 <UserControl.Resources>
   <ResourceDictionary>
      <!--Datatemplate to view the items in the  Sub Panel Indicator list box control-->
      <DataTemplate x:Key="SubPanelListItem" DataType="{x:Type localMenu:OptionsMenuItem}">
         <Image Stretch="Fill" Width="24" Height="24" Source="{Binding Path=ImageSource}" >
            <Image.ToolTip>
              <ToolTip Content="{Binding Path=OptionString}"/>
            </Image.ToolTip>
          </Image>
       </DataTemplate>
  ...
...
 <Grid>
        <StackPanel Grid.Row="0">
            <frameworkControls:TabIndicator HorizontalAlignment="Stretch"
                    Margin="0,0,6,0"
                    HorizontalContentAlignment="Left"
                    ItemTemplate="{StaticResource SubPanelListItem}"
                    ItemsSource="{Binding OptionsMenu}" 
                    SelectedItem="{Binding SelectedOption}">
            </frameworkControls:TabIndicator>
...
```


<!--
### Waiting cursor
-->
### 待機カーソル

<!--
The [waiting cursor control](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15067.html) is a custom waiting indicator control in ArcGIS.Desktop.Framework.dll. The animation starts when the control is loaded and stops when invisible or unloaded.
-->
[待機カーソル コントロール](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15067.html)は ArcGIS.Desktop.Framework.dll のカスタム待機インジケーター コントロールです。アニメーションは、コントロールがロードされると開始し、非表示またはアンロードされると停止します。

```xml
```


![WaitingCursor](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/custom-controls/waitingcursor.png "Waiting cursor")

<!--
### WebViewBrowser control
-->
### WebViewBrowser コントロール

<!--
ArcGIS Pro [WebViewBrowser](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74182.html) control is a thin wrapper based on Microsoft's WebView2 control and is provided for use in your add-in UIs. To use the control:  
 * Add references to the following **ArcGIS Pro** Microsoft WebView2 assemblies (do not use the WebView2 NuGet):
   * &lt;ArcGIS Pro Install Folder&gt;\bin\Microsoft.Web.WebView2.Core.dll
   * &lt;ArcGIS Pro Install Folder&gt;\bin\Microsoft.Web.WebView2.Wpf.dll

Set Copy Local = **false** on the assembly references. Note: Consult the WebView2 manifest in the Pro bin\WebView folder for the current WebView2 fixed version runtime in use by ArcGIS Pro. Additionally, regardless of the [side by side](ProConcepts-Advanced-Topics#side-by-side-loading-to-resolve-addin-dependencies) loading behavior you select for your addin, ensure that your WebView assembly versions both match that of Pro.

 * Add a reference to the Pro WebViewBrowser control in your add-in UI xaml where needed (eg on a dockpane):
-->
ArcGIS Pro の [WebViewBrowser](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic74182.html) コントロールは、Microsoft の WebView2 コントロールをベースにした薄いラッパーであり、アドインの UI で使用するために提供されます。このコントロールを使用するには、以下のようにします。 
 * 以下の **ArcGIS Pro** Microsoft WebView2 アセンブリへの参照を追加します (WebView2 NuGet は使用しないでください)。
   * &lt;ArcGIS Pro Install Folder&gt;\bin\Microsoft.Web.WebView2.Core.dll
   * &lt;ArcGIS Pro Install Folder&gt;\bin\Microsoft.Web.WebView2.Wpf.dll

アセンブリ参照の Copy Local = **false** を設定します。注：ArcGIS Pro で使用されている現在の WebView2 固定バージョンのランタイムについては、Pro bin\WebView フォルダー内の WebView2 マニフェストを参照してください。さらに、アドインに対して選択した [side by side](ProConcepts-Advanced-Topics#side-by-side-loading-to-resolve-addin-dependencies) の読み込み動作に関係なく、WebView アセンブリのバージョンが両方とも Pro のバージョンと一致していることを確認してください。

* 必要に応じて、アドイン UI xaml に Pro WebViewBrowser コントロールへの参照を追加します（例：ドッキング ペイン上）。

```xml
 <UserControl x:Class="..."
   ...
   xmlns:fwk="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
   ...>
   <UserControl.Resources>...</UserControl.Resources>
   <Grid>
     <Border BorderBrush="Red" BorderThickness="2,2">
       <fwk:WebViewBrowser Source="{Binding SourceUri, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
     </Border>
   </Grid>
 </UserControl>
```
<!--
and in the code behind (View Model):
-->
そして、そのコード ビハインド（View Model）。

```cs
private const string StartUri = "https://www.esri.com";
private Uri _sourceUri = new Uri(StartUri);
/// <summary>
/// SourceUri is used to interface with the WebViewBrowser control
/// </summary>
public Uri SourceUri
{
	get { return _sourceUri; }
	set
	{
		SetProperty(ref _sourceUri, value, () => SourceUri);
		if (_sourceUri.AbsoluteUri != _navInput)
		{
			_navInput = _sourceUri.AbsoluteUri;
			NotifyPropertyChanged(() => NavInput);
		}
	}
}

private string _navInput = "https://www.esri.com";
/// <summary>
/// NavInput is used to provide a text input field for navigation in the UI
/// </summary>
public string NavInput
{
	get { return _navInput; }
	set
	{
		SetProperty(ref _navInput, value, () => NavInput);
	}
}
```

<!--
**Note:** User data such as cookies, permissions, and cached resources of the WebViewBrowser Control goes to the user's data folder. Each user data folder is unique to a user and is created automatically by Microsoft's WebView2. The user data folder for WebView2 usually goes to `\{LocalApplicationData}\{ProductName}\WebView`. WebView's user data folder in ArcGIS Pro, therefore, is typically found at `C:\Users\{UserName}\AppData\Local\ESRI\ArcGISPro\WebView` depending on the path of your respective `{LocalApplicationData}` folder.

A sample using the WebViewBrowser Control can be found at [WebViewBrowser Control](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/WebViewBrowser).
-->
**注:** WebViewBrowser Control のクッキー、パーミッション、キャッシュされたリソースなどのユーザー データは、ユーザーのデータ フォルダーに入ります。各ユーザー データ フォルダーはユーザーに固有のもので、Microsoft の WebView2 によって自動的に作成されます。WebView2 のユーザー データ フォルダーは、通常、`\{LocalApplicationData}\{ProductName}\WebView` になります。ArcGIS Pro における WebView のユーザー データのフォルダーは、`C:Users\{UserName}\AppDataLocal\ArcGISPro\WebView` となります（`{LocalApplicationData}` フォルダーのパスに依存します）。

WebViewBrowser コントロールを使用したサンプルは、[WebViewBrowser コントロール](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/WebViewBrowser) にあります。

<!--
## XAML Icons
-->
## XAML アイコン

<!--
To better support high resolution monitors, ArcGIS Pro uses vector icon images (xaml) to display content on the ribbon as these scale much better than rasters. High resolution monitors will always use xaml icons, when available, whereas low resolution monitors “typically use” xaml icons when scaling is set at 125% or more. Add-in developers can also continue to use png (raster) images as icons in the UI Controls on the ArcGIS Pro ribbon as normal. 

The following steps describe how to use vector xaml icons in your add-ins for the ribbon using a DAML `<button ...>` as the example. The complete example can be found in the [XAML-Icons sample.](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Framework/XAML-Icons/Config.daml) 

1.	Create your icons as vector based xaml icons – Example: EvilGenius16.xaml and EvilGenius32.xaml in the [XAML-Icons sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Framework/XAML-Icons/Config.daml). These are the icons you want to use on your custom button on ArcGIS Pro’s ribbon.  You will need 2 versions of the xaml icons to support ArcGIS Pro dark and light themes. 
2.	Add your dark theme xaml icons to the DarkImages folder. Add your light theme xaml icons to the Images folder (An Add-In or Configuration project in Visual Studio contains both an Images and a DarkImages folder.)  You should add regular pngs as well to support lower resolution scenarios.
3.	Set the Build Action property of these xaml files to be “Content”.
4.	In your project’s Config.daml, locate the button element.  Change the button element’s smallImage and largeImage attributes from the default set by the SDK template to your `Images\<YourVectorImage><16 or 32>.xaml` (note: reference your xaml icons in the _**Images**_ folder not the DarkImages folder - also note the use of a backslash `\` for the path separator).
-->
高解像度モニターをより適切にサポートするために、ラスターよりもはるかに優れたスケーリングを行うため、ArcGIS Pro はベクター アイコン イメージ（xaml）を使用して、リボンにコンテンツを表示します。高解像度モニターは、使用可能な場合は常に xaml アイコンを使用しますが、低解像度モニターは、スケーリングが 125 ％以上に設定されている場合、xaml アイコンを使用します。アドイン開発者は、通常どおり、ArcGIS Pro リボンの UI コントロールのアイコンとして png（ラスター）画像を引き続き使用できます。

次の手順では、例として DAML `<button ...>` を使用して、リボンのアドインでベクター xaml アイコンを使用する方法について説明します。完全な例は、 [XAML-Icons サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Framework/XAML-Icons/Config.daml) 
にあります。

1.	ベクター ベースの xaml アイコンとしてアイコンを作成します。例：[XAML-Icons サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/Framework/XAML-Icons/Config.daml) の EvilGenius16.xaml と EvilGenius32.xaml。これらは、ArcGIS Pro のリボンのカスタム ボタンで使用するアイコンです。ArcGIS Pro の暗色テーマと淡色テーマをサポートするには、2 つのバージョンの xaml アイコンが必要です。
2.	暗色テーマの xaml アイコンを DarkImages フォルダーに追加します。淡色テーマの xaml アイコンを Images フォルダーに追加します（Visual Studio のアドインまたは構成プロジェクトには Images フォルダーと DarkImages フォルダーの両方が含まれます）。低解像度のシナリオをサポートするには、通常の png も追加する必要があります。
3.	これらの xaml ファイルのビルド アクション プロパティを「Content」に設定します。
4.	プロジェクトの Config.daml で、button 要素を見つけます。ボタン要素の smallImage 属性と largeImage 属性を SDK テンプレートで設定されたデフォルトから `Images\<ベクター イメージ><16 または 32>.xaml` に変更します（注：DarkImages フォルダーではなく _**Images**_ フォルダーの xaml アイコンを参照してください。パス区切り文字に `\` を使用していることにも注意してください）。

```xml     
 <controls>
  <!-- add your controls here -->
  <!--This button uses a vector based XAML Icon-->
  <button id="XAML_Icons_XAMLIcons" caption="Button 1" className="XAMLIcon" 
           loadOnClick="true" smallImage="Images\EvilGenius16.xaml" 
                              largeImage="Images\EvilGenius32.xaml">
    <tooltip heading="XAML Icon">This button uses a vector based XAML Icon<disabledText/>
    </tooltip>
   </button>
 </controls>
```

<!--
When ArcGIS Pro loads your add-in, it will create the button with your vector xaml icon(s).  Since your add-in includes the vector xaml icons for dark and light themes in the Images and DarkImages folder, your button will automatically show the correct icon for the theme being used by the application.
-->
ArcGIS Pro がアドインを読み込むと、ベクター xaml アイコンが付いたボタンが作成されます。アドインの Images と DarkImages フォルダーには、淡色テーマと暗色テーマとのベクター xaml アイコンが含まれているため、ボタンには、アプリケーションで使用されているテーマの正しいアイコンが自動的に表示されます。

## Runtime API

<!--
### Add-in metadata
-->
### アドイン メタデータ

<!--
Add-ins that want to interrogate the metadata for all probed add-ins (for the given session) can use the `FrameworkApplication.GetAddInInfos()` method which returns a collection of `ArcGIS.Desktop.Framework.AddinInfo`s.

Each `AddinInfo` provides the following metadata per add-in:  
-->
（指定されたセッションの）すべてのプローブされたアドインのメタデータを問い合わせたい場合は、`ArcGIS.Desktop.Framework.AddinInfo` のコレクションを返す `FrameworkApplication.GetAddInInfos()` メソッドを使用できます。

それぞれの `AddinInfo` が、アドインごとに次のメタデータを提供します。

```cs
public class AddInInfo : PropertyChangedBase
  {
    public AddInInfo();

    public string Name { get; set; }        //<AddInInfo ..><Name>
    public string Description { get; set; } //<AddInInfo ..><Description>
    public string ImagePath { get; set; }   //<AddInInfo ..><Image>
    public string Author { get; set; }      //<AddInInfo ..><Author>
    public string Company { get; set; }     //<AddInInfo ..><Company>
    public string Date { get; set; }        //<AddInInfo ..><Date>
    public string Version { get; set; }     //<AddInInfo version="...">
    public string FullPath { get; set; }    //The well-known folder location
    public string DigitalSignature { get; set; } //the signature or "None"
    public bool IsCompatible { get; set; } 
    public bool IsDeleted { get; set; }
    public string TargetVersion { get; set; } //<AddInInfo desktopVersion="...">
    public string ErrorMsg { get; set; }
    public string ID { get; set; }            //<AddInInfo id="...">
    public ImageSource Image { get; set; }
  }

```

<!--
If the system contains no addins then the returned list can contain a single _null_ entry. Here is an example showing the proper handling:
-->
システムにアドインが含まれていない場合、返されるリストには単一の null エントリを含めることができます。適切な処理を示す例を次に示します。

```cs

  //retrieve add-in metadata for the current session:
  var addin_infos = FrameworkApplication.GetAddInInfos();
  StringBuilder sb = new StringBuilder();

  foreach (var info in addin_infos)
  {
     if (info == null)
        break;//no addins probed

     //Get the add-in metadata
     sb.AppendLine($"Addin: {info.Name}");
     sb.AppendLine($"Description {info.Description}");
     //etc
  }
  MessageBox.Show(sb.ToString(), "Addin Infos");
```

<!--
### Events
-->
### イベント

<!--
The framework provides an event mechanism that enables communication between loosely coupled components in the application. This mechanism allows publishers and subscribers to communicate through events without having a direct reference to each other. This helps with application modularization.  

The framework maintains a weak delegate reference to the subscriber’s handler on subscription. This means the reference that the framework holds to the subscriber will not prevent garbage collection of the subscriber. The weak delegate reference relieves the subscriber from the need to unsubscribe to enable proper garbage collection. This should be regarded as a safety net; however, it is recommended that subscribers should unsubscribe.  
-->
フレームワークは、アプリケーション内の疎結合コンポーネント間の通信を可能にするイベント メカニズムを提供します。このメカニズムにより、パブリッシャーとサブスクライバーは、相互に直接参照することなく、イベントを介して通信できます。これは、アプリケーションのモジュール化に役立ちます。

フレームワークは、サブスクリプション時にサブスクライバーのハンドラーへの弱いデリゲート参照を維持します。これは、フレームワークがサブスクライバーに対して保持する参照が、サブスクライバーのガベージ コレクションを妨げないことを意味します。弱いデリゲート参照により、サブスクライバーは、適切なガベージコレクションを有効にするためにサブスクライブを解除する必要がなくなります。これはセーフティ ネットと見なされるべきです。しかしながら、サブスクライバーはサブスクライブを解除することをおすすめします。

<!--
#### Publishing
-->
#### パブリッシュ

<!--
Publishers raise an event by retrieving the event from the **EventAggregator** and calling the **Publish** or **PublishAsync** methods. For example, the following code demonstrates publishing the **LayerSelectionChanged** event:
-->
パブリッシャーは、**EventAggregator** からイベントを取得し、**Publish** メソッドまたは **PublishAsync** メソッドを呼び出すことによってイベントを発生させます。 たとえば、次のコードは、**LayerSelectionChanged** イベントのパブリッシュを示しています。

```C#
  LayerSelectionEventArgs layerSelectionChangedArgs = new LayerSelectionEventArgs(
                                                        _layer, _toc.LayerSelection);
  
  FrameworkApplication.EventAggregator.GetEvent<LayerSelectionChangedEvents>().Publish(
                                                              layerSelectionChangedArgs);
```

<!--
The PublishAsync method returns the caller a Task that does not need to process immediately. This is useful in cases where the event sinks need to make asynchronous calls in reaction to the event, and you as the publisher need to wait until all of the child tasks have completed and responded before continuing.  
-->
PublishAsync メソッドは、すぐに処理する必要のないタスクを呼び出し元に返します。これは、イベント シンクがイベントに応答して非同期呼び出しを行う必要があり、パブリッシャーとしてのあなたがすべての子タスクが完了して応答するまで待ってから続行する必要がある場合に役立ちます。

<!--
#### Subscribing
-->
#### サブスクライビング

<!--
For a minimal or default subscription, the subscriber must provide a callback method with the appropriate signature that receives the event notification. For example, the handler for the **LayerSelectionChangedEvent** requires the method take a string parameter as shown here:  

-->
最小またはデフォルト サブスクリプションの場合、サブスクライバーは、イベント通知を受信する適切な署名を使用してコールバック メソッドを提供する必要があります。たとえば、**LayerSelectionChangedEvent** のハンドラーでは、次のようにメソッドが文字列パラメーターを受け取る必要があります。
```C#
  FrameworkApplication.EventAggregator.GetEvent<LayerSelectionChangedEvents>().Subscribe(
                                                                  OnLayerSelectionChanged);
  
  public void OnLayerSelectionChanged(LayerSelectionEventArgs e)
  {
    …
  }
```

<!--
#### Subscribing using Strong References
-->
#### 強力な参照を使用してサブスクライブする

<!--
If you're raising multiple events in a short period of time and have noticed performance concerns with them, you may need to subscribe with strong delegate references and manually unsubscribe from the event when disposing the subscriber.  
-->  
短期間に複数のイベントを発生させていて、それらのパフォーマンスの問題に気付いた場合は、強力なデリゲート参照を使用してサブスクライブし、サブスクライバーを破棄するときにイベントから手動でサブスクライブを解除する必要があります。

```C#
  bool keepSubscriberReferenceAlive = true;
  
  FrameworkApplication.EventAggregator.GetEvent<LayerSelectionChangedEvents>().Subscribe(
                                   OnLayerSelectionChanged, keepSubscriberReferenceAlive);
```
### RelayCommand

<!--
One of the important components of the Model-View-ViewModel (MVVM) programming pattern is the Command. Commands allow a separation between the view (user interface) and the command handler method via data binding.  Commands implement Microsoft's [ICommand](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) interface which is part of the .NET Framework. ArcGIS Pro framework provides the `RelayCommands` class [topic10252](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10252.html) to implement a Command's "Execute" and "CanExecute" functionality. 

The framework's RelayCommand implementation is different from other RelayCommand implementations in that by default it will add the command to the Pro application's main message pump meaning its `CanExecute` function ([topic10265](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10265.html)) will automatically be called several times a second. If you do not need this behavior, set `supportsOnUpdate` parameter to false in the appropriate constructor. If you do use this behavior, make sure you `Disconnect` ([topic10266](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10266.html)) the command from the pump when your dialog closes.

RelayCommands automatically disable whenever the primary worker thread is busy. To override this behavior set `disableWhenBusy` parameter to false in the appropriate constructor.

Note, RelayCommands in the message pump are automatically disabled once the Pro application begins to shutdown.

-->
Model-View-ViewModel（MVVM）プログラミング パターンの重要なコンポーネントの1つは、コマンドです。コマンドを使用すると、データ バインディングを介して、ビュー（ユーザー インターフェイス）とコマンド ハンドラー メソッドを分離できます。コマンドは、.NETFramework の一部である Microsoft の [ICommand](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) インターフェイスを実装します。ArcGIS Pro フレームワークは、コマンドの「Execute」と「CanExecute」機能を実装するための `RelayCommands` クラス[topic10252](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10252.html)を提供します。

フレームワークの RelayCommand 実装は、デフォルトで Pro アプリケーションのメイン メッセージ ポンプにコマンドを追加するという点で他の RelayCommand 実装とは異なります。つまり、その `CanExecute` 関数（[topic10265](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10265.html)）は 1 秒間に数回自動的に呼び出されます。この動作が必要ない場合 `supportsOnUpdate` は、適切なコンストラクターでパラメーターを false に設定します。この動作を使用する場合は、ダイアログが閉じたときにポンプからのコマンド `Disconnect`（[topic10266](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10266.html)） を確認してください。

RelayCommands は、プライマリ ワーカー スレッドがビジー状態になると自動的に無効になります。この動作をオーバーライドするには、適切なコンストラクターで `disableWhenBusy` パラメーターを false に設定します。

Pro アプリケーションがシャットダウンを開始すると、メッセージ ポンプの RelayCommands は自動的に無効になることに注意してください。

<!--
### Check-in and Check-out licences
-->
### ライセンスのチェックインとチェックアウト

<!--
For scenarios where the Pro application is using [concurrent use licensing](https://doc.esri.com/en/arcgis-pro/latest/get-started/concurrent-use-licenses.html) add-ins can check out and in licenses from and to the shared pool of licenses respectively.

License management within the concurrent use scenario is provided by the [ArcGIS.Core.Licensing.LicenseInformation](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8900.html) static class. Use `LicenseInformation` to check the availability of licenses, their expiration date, and to check them out and in. Calls to `LicenseInformation` to check out and in licenses in a non-concurrent use environment are ignored.

In the following examples, all the available licenses are checked out via `LicenseInformation.CheckoutLicense` and stored in a list of licenses. A message box is opened showing the list of licenses checked out as well as any whose checkout failed. When the user acknowledges the message box all the checked out licenses are checked back in again via `LicenseInformation.CheckinLicense`.
-->
Pro アプリケーションが[同時使用ライセンス](https://doc.esri.com/en/arcgis-pro/latest/get-started/concurrent-use-licenses.html) を使用しているシナリオの場合、ライセンス アドインは、ライセンスの共有プールとの間でそれぞれライセンスをチェックアウトおよびチェックインできます。

同時使用シナリオでのライセンス管理は、[ArcGIS.Core.Licensing.LicenseInformation](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic8900.html) 静的クラスによって提供されます。`LicenseInformation` を使用して、ライセンスの可用性と有効期限を確認し、それらをチェックアウトおよびチェックインします。非同時使用環境でライセンスをチェックアウトおよびチェックインするための `LicenseInformation` の呼び出しは無視されます。

次の例では、使用可能なすべてのライセンスが `LicenseInformation.CheckoutLicense` 経由でチェックアウトされ、ライセンスのリストに保存されます。チェックアウトされたライセンスのリストと、チェックアウトに失敗したライセンスのリストを示すメッセージ ボックスが開きます。ユーザーがメッセージ ボックスを確認すると、チェックアウトされたすべてのライセンスが `LicenseInformation.CheckinLicense` を介して再度チェックインされます。

```c#

using ArcGIS.Core.Licensing;

internal class CheckoutButton : Button
{
  protected override void OnClick()
  {
    StringBuilder sb = new StringBuilder();
    StringBuilder sb2 = new StringBuilder();

    List<LicenseCodes> checkedOut = new List<LicenseCodes>();
    foreach (LicenseCodes lc in Enum.GetValues(typeof(LicenseCodes)))
    {
      var count = LicenseInformation.GetAvailabilityCount(lc);
      if (count > 0)
      {
        if (LicenseInformation.CheckoutLicense(lc))
        {
          checkedOut.Add(lc);
          sb.AppendLine($"{lc.ToString()} successfully checked out");
        }
        else
        {
          sb2.AppendLine($"{lc.ToString()} IsAvailable but check out failed");
        }
      }
    }
    //User must acknowledge messagebox
    System.Windows.MessageBox.Show(sb.ToString() + "\r\n\r\n" + sb2.ToString(),
                                                       "Extensions checked out");

    //check all the licenses back in again
    foreach (var lc in checkedOut)
      LicenseInformation.CheckinLicense(lc);

  }
}
```

<!--
A message box similar to the following would be shown. It's exact content would be determined by your individual concurrent licensing setup:
-->
次のようなメッセージ ボックスが表示されます。正確な内容は、個々の同時ライセンス設定によって決定されます。

![checkout_msg.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/checkout_msg.png "Checked out licenses")   


<!--
### Undo/Redo framework
-->
### Undo/Redo フレームワーク

<!--
To participate in the undo/redo framework, an operation must be created and added to the appropriate **ArcGIS.Desktop.Framework.OperationManager**. Within the application, each pane and dock pane can have its own OperationManager that will determine how its operations are managed. For example, different maps have their own operation stack; deleting a feature in one map will not be undoable if the focus switches to a different map. Although each pane and dock pane are given the opportunity to provide their own *OperationManager*, most panes of a particular type elect to share the same one. For example, all map panes rely on an *OperationManager* managed by a Map object and, similarily, layout panes share the *OperationManager* managed by the Layout object. This way, all the map panes for the same map and all the panes for the same layout each share the same *OperationManager*. For example, deleting a feature will show up in the undo/redo stack for all map panes showing _that_ map and, similarly, deleting an element from a layout would show in the undo/redo stack for all layout panes showing _that_ layout.  

To create an operation, add a class that derives from Operation, and call *Do()* or *DoAsync()* on the applicable *OperationManager*. If your operation requires data, pass this in using a constructor override.  

Operations can also be categorized so that operations belonging only to a specific category can be undone. For example, ArcGIS Pro has editing and mapping operations; if these operations are intermixed, users can elect to undo the editing operations and skip the mapping operations. Categorized operations must be mutually exclusive.  
-->
Undo/Redo（元に戻す/やり直し）フレームワークに参加するには、操作を作成して適切な **ArcGIS.Desktop.Framework.OperationManager** に追加する必要があります。アプリケーション内で、各ペインとドッキング ペインは、操作の管理方法を決定する独自の OperationManager を持つことができます。たとえば、異なるマップには独自の操作スタックがあります。フォーカスが別のマップに切り替わった場合、あるマップのフィーチャを削除しても元に戻すことはできません。各ペインとドッキング ペインには独自 *OperationManager* を提供する機会が与えられますが、特定のタイプのほとんどのペインは同じペインを共有することを選択します。たとえば、すべてのマップ ペインは、Map オブジェクトによって管理される *OperationManager* に依存しており、同様に、レイアウトペインはLayoutオブジェクトによって管理される*OperationManager*を共有します。このように、同じマップのすべてのマップペインと同じレイアウトのすべてのペインは、それぞれ同じ*OperationManager* を共有します。たとえば、フィーチャを削除すると、そのマップを表示しているすべてのマップ ペインの Undo/Redo スタックに表示され、同様に、レイアウトから要素を削除すると、そのレイアウトを表示しているすべてのレイアウト ペインのUndo/Redoスタックに表示されます。

操作を作成するには、Operation から派生するクラスを追加し、該当する *OperationManager* で *Do()* または *DoAsync()* を呼び出します。操作にデータが必要な場合は、コンストラクター オーバーライドを使用してこれを渡します。

特定のカテゴリにのみ属する操作を元に戻すことができるように、操作を分類することもできます。たとえば、ArcGIS Pro には編集およびマッピング操作があります。これらの操作が混在している場合、ユーザーは編集操作を元に戻し、マッピング操作をスキップすることを選択できます。分類された操作は、相互に排他的である必要があります。

<!--
### Drag and drop
-->
### ドラッグ アンド ドロップ

<!--
Drag-and-drop commonly refers to a method of data transfer that involves using a mouse (or some other pointing device) to select one or more objects, dragging these objects over some desired drop target in the user interface (UI), and dropping them. Drag and drop behavior always involves two parties: The _drag_ source from which the source object being dragged originates and the _drop_ target which is the intended recipient (of the source). The drag source and drop target can be the same or different windows. See [Drag and Drop in WPF](http://www.wpftutorial.net/DragAndDrop.html) for details on implementing drag and drop from scratch and [Drag and Drop Overview](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/drag-and-drop-overview) for additional background information.

Details of Pro support for drag and drop within add-ins follows:
-->
ドラッグ アンド ドロップとは、通常、マウス（またはその他のポインティング デバイス）を使用して 1 つ以上のオブジェクトを選択し、これらのオブジェクトをユーザー インターフェイス（UI）の目的のドロップ ターゲットにドラッグして、それらにドロップするデータ転送方法を指します。ドラッグ アンド ドロップの動作には、常に 2 つの関係があります。ドラッグされているソース オブジェクトの発信元である _ドラッグ_ ソースと、（ソースの）目的の受信者である _ドロップ_ ターゲットです。ドラッグ ソースとドロップ ターゲットは、同じウィンドウでも異なるウィンドウでもかまいません。ドラッグ アンド ドロップを最初から実装する方法の詳細については、 [Drag and Drop in WPF](http://www.wpftutorial.net/DragAndDrop.html)を、追加の背景情報については、 [Drag and Drop Overview](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/drag-and-drop-overview) を参照してください。

アドイン内でのドラッグ アンド ドロップに対する Pro のサポートの詳細は次のとおりです。

<!--
#### Drop support
-->
#### ドロップのサポート

<!--
##### Dropping on a pane
-->
##### ペインにドロップ

<!--
Panes and Dockpanes inherit two virtual methods *OnDragOver* and *OnDrop* from `ArcGIS.Desktop.Framework.Contracts.PaneBase`. For panes, OnDragOver and OnDrop is always called. However, dock panes must explicitly set themselves as drop targets by adding `isDropTarget="true"` to their DAML declaration*.
-->
ペインとドッキング ペインは、`ArcGIS.Desktop.Framework.Contracts.PaneBase` から2つの仮想メソッド *OnDragOver* と *OnDrop* を継承します。ペインの場合、OnDragOver と OnDrop は常に呼び出されます。ただし、ドッキング ペインは、DAML 宣言に `isDropTarget="true"` を追加して、自身をドロップ ターゲットとして明示的に設定する必要があります。

```xml
 <!-- declaring a drop-able dockpane in the config.daml -->
  <dockPanes>
    <dockPane id="DragAndDrop_DropDockpane1" caption="Drop Dockpane" className="..." 
           ... isDropTarget="true">
          <content className="DropDockpane1View" />
        </dockPane>
      </dockPanes>
```

<!--
*`isDropTarget="true"` sets the entire dock pane as a drop target. See [Dropping on a control](#dropping-on-a-control) for configuring individual controls to be drop targets (in which case, isDropTarget="**false**").
-->
*`isDropTarget="true"` はドッキング ペイン全体をドロップ ターゲットとして設定します。個々のコントロールをドロップ ターゲットとして構成するには、[コントロールにドロップ](#コントロールにドロップ) を参照してください（この場合、isDropTarget="**false**"）。

**OnDragOver**  
<!--
OnDragOver allows your UI to preview the dragged data when the mouse cursor passes over the top of your pane or dockpane. Whatever is being dragged is contained within the `dropInfo.Data` parameter. For example, if you support drop of file geodatabase folders you might want to examine the data to determine if it contained the path to a file geodatabase folder. Additionally, if the drag originated within the Pro application (as opposed, to say, from the Windows Explorer), the associated `dropInfo.DragInfo` can provide information on the source of the drag. If the payload is not relevant the add-in should set the `dropInfo.Effects` to `DragDropEffects.None` otherwise it should set the `dropInfo.Effects` accordingly.
-->
OnDragOver を使用すると、マウス カーソルがペインまたはドッキング ペインの上部を通過したときに、ドラッグされたデータを UI でプレビューできます。ドラッグされているものはすべて `dropInfo.Data` パラメータに含まれます。たとえば、ファイル ジオデータベース フォルダーの削除をサポートしている場合は、データを調べて、ファイル ジオデータベース フォルダーへのパスが含まれているかどうかを確認できます。さらに、ドラッグが（Windows エクスプローラーからではなく）Pro アプリケーション内で発生した場合、関連付けられた `dropInfo.DragInfo` はドラッグのソースに関する情報を提供できます。ペイロードが関連していない場合アドインは `dropInfo.Effects` を `DragDropEffects.None` に設定する必要があります。それ以外の場合は、それに応じて `dropInfo.Effects` を設定する必要があります。

**OnDrop**  

<!-- 
Assuming the `dropInfo.Effects` was set to something other than `DragDropEffects.None` in `OnDragOver` and the payload is "dropped" over your pane/dockpane, `OnDrop(DropInfo dropInfo)` is called. Add-ins typically process two potential sources of data in their OnDrop implementation: data dragged from Pro catalog and data dragged from Windows Explorer. Data dragged from Pro catalog will be formatted as one or more `ArcGIS.Desktop.Core.ClipboardItem`s. Data dragged from Windows Explorer will consist of one or more strings. Each string will contain the full path to the source data (being dragged). Data is extracted from the dropInfo and handled by your add-in logic as needed. OnDrop should set `dropInfo.Handled = true` to prevent the drop from being further processed. 

Here is an example of an OnDragOver and OnDrop override:
-->
`DropInfo.Effects` が `OnDragOver` で `DragDropEffects.None` 以外に設定されていて、ペイロードがペイン/ドッキング ペインに「ドロップ」されているとすると、`OnDrop(DropInfo dropInfo)` が呼び出されます。 アドインは通常、OnDrop 実装で 2 つの潜在的なデータ ソースを処理します。Pro カタログからドラッグされたデータと Windows エクスプローラーからドラッグされたデータです。Pro カタログからドラッグされたデータは、1つ以上の `ArcGIS.Desktop.Core.ClipboardItem` としてフォーマットされます。Windows エクスプローラーからドラッグされたデータは、1 つ以上の文字列で構成されます。各文字列には、（ドラッグされている）ソース データへのフルパスが含まれます。データは dropInfo から抽出され、必要に応じてアドイン ロジックによって処理されます。OnDrop は、`dropInfo.Handled = true` を設定して、ドロップがそれ以上処理されないようにする必要があります。

OnDragOver および OnDrop オーバーライドの例を次に示します。

```cs
  //just assume we handle it
  public override void OnDragOver(DropInfo dropInfo) {
      dropInfo.Effects = DragDropEffects.All;
  }

 public override async void OnDrop(DropInfo dropInfo) {
   //check for List<ClipboardItem> - this is a drag originating with Catalog
   string data_path = "";
   if (dropInfo.Data is List<ClipboardItem> clipboardItems)
   {
     //in this example, we handle just the first item if there are multiples being dragged
     var thisItem = clipboardItems.First();
     data_path = thisItem.CatalogPath;
   } 
   //Dragged from Windows Explorer?
   else if (dropInfo.DragEventArgs.Data.GetDataPresent(DataFormats.FileDrop))
   {
     data_path = dropInfo.Items[0].Data.ToString();//just the first in this example
   }
   if (string.IsNullOrEmpty(data_path))
     return;//we don't handle this
   //TODO
   //process the drop
   ...

   //set to true indicating we handled the drop
   dropInfo.Handled = true;
}
```

<!--
##### Dropping on a control
-->
##### コントロールにドロップ

<!--
Dock panes have the option of allowing the drop target to either be the entire DockPane itself or confining it to one or more "inner" controls such as Textboxes, ListBoxes, TreeViews, ListViews, etc. To confine the drop target to just one or more specific controls:

 1. Set `isDropTarget = false` on the dockpane declaration in the config.daml. 
 1. Add the attached properties `DragDrop.IsDropTarget` and `DragDrop.DropHandler` (from the `ArcGIS.Desktop.Framework.DragDrop` namespace) to each control on the dockpane for which you want drop supported. DragDrop.DropHandler should bind to the property on the dockpane that provides the implementation for `OnDragOver` and `OnDrop`. This can be the dockpane itself or a separate class that derives from `ArcGIS.Desktop.Framework.Contracts.DropHandlerBase`. 

Assume the dockpane provides the "DropHandler" implementation:
-->
ドッキング ペインには、ドロップ ターゲットをドッキング ペイン自体全体にするか、テキスト ボックス、リスト ボックス、ツリー ビュー、リスト ビューなどの 1 つ以上の「内部」コントロールに限定するオプションがあります。ドロップ ターゲットを 1 つ以上の特定のコントロールに限定するには、

1. config.daml のドッキング ペイン宣言で `isDropTarget = false` を設定します。
2. ドロップをサポートするドッキング ペインの各コントロールに、アタッチされたプロパティ `DragDrop.IsDropTarget` と `DragDrop.DropHandler`（`ArcGIS.Desktop.Framework.DragDrop` 名前空間から）を追加します。DragDrop.DropHandler は、OnDragOver と OnDrop の実装を提供するドッキング ペインのプロパティにバインドする必要があります。これは、ドッキング ペイン自体、または `ArcGIS.Desktop.Framework.Contracts.DropHandlerBase` から派生した別のクラスにすることができます。

ドッキング ペインが「DropHandler」実装を提供すると仮定します。

```xml
<UserControl x:Class="DropDockpane1View"  ...
   xmlns:dragDrop="clr-namespace:ArcGIS.Desktop.Framework.DragDrop;
                   assembly=ArcGIS.Desktop.Framework">
  ...
  <!-- we allow drop on a text box - the dockpane implements OnDragOver and OnDrop-->
  <TextBox MinWidth="250" Text="{Binding ...}" 
          dragDrop:DragDrop.IsDropTarget" Value="True"
          dragDrop:DragDrop.DropHandler" Value="{Binding}" />
```

```cs
  //drop is implemented by the dockpane (OnDragOver and OnDrop)
  //drop allowed on the textbox only so isDropTarget=false in the config.daml
  internal class DropDockpane1 : DockPane {
    public override void OnDragOver(DropInfo dropInfo) {
       ...
    public override void OnDrop(DropInfo dropInfo) {
```

<!--
In this example, assume the "DropHandler" implementation is provided by a separate DropHandlerBase implementation instead of the dockpane (notice the difference in the DropHandler **Binding** statement)
-->
この例では、「DropHandler」実装がドッキング ペインではなく別の DropHandlerBase 実装によって提供されていると想定しています（DropHandler **Binding** ステートメントの違いに注意してください）。

```xml

  <!-- we allow drop on a text box - a DropHandlerBase implements OnDragOver and OnDrop-->
  <TextBox MinWidth="250" Text="{Binding ...}" 
          dragDrop:DragDrop.IsDropTarget" Value="True"
          dragDrop:DragDrop.DropHandler" Value="{Binding DropHandler}" />
```
```cs
  //provide a DropHandlerBase implementation in the add-in
  public class MyCustomHandler : DropHandlerBase {
     
    public override void OnDragOver(DropInfo dropInfo) {
       ...
    public override void OnDrop(DropInfo dropInfo) {

  //expose the DropHandlerBase on the dock pane
  //drop allowed on the textbox only so isDropTarget=false in the config.daml
  internal class DropDockpane1 : DockPane  {
         ...
         public MyCustomHandler DropHandler => _dropHandler;
```

<!--
The implementation of OnDragOver and OnDrop is the same as before. 

Rather than adding the attached properties directly to the individual control(s), they can be also be within a style per control type and the style(s) referenced instead. Which approach you use is really just a matter of preference. Here's an example that uses a style to assign the attached "drop" properties to the textbox:
-->
OnDragOver と OnDrop の実装は以前と同じです。

アタッチされたプロパティを個々のコントロールに直接追加するのではなく、コントロール タイプごとのスタイル内に配置し、代わりにスタイルを参照することもできます。どのアプローチを使用するかは、実際には好みの問題です。次に、スタイルを使用して、添付されたドロップ プロパティをテキスト ボックスに割り当てる例を示します。

```xml
 <!-- define drop support as a style. Apply the style to the textbox -->
 <Style x:Key="MyTextBoxStyle" TargetType="{x:Type TextBox}">
        <Setter Property="dragDrop:DragDrop.IsDropTarget" Value="True" />
        <Setter Property="dragDrop:DragDrop.DropHandler" Value="{Binding}" />
 </Style>

 <!-- any Textbox that is to support drop references the style -->
 <TextBox MinWidth="250" Text="{Binding ...}" Style="{StaticResource MyTextBoxStyle}" />
```

<!--
Drag and drop for a dock pane is also covered in the [ProGuide Dockpanes](ProGuide-Dockpanes#support-drag-and-drop)
-->
ドッキング ペインのドラッグ アンド ドロップも [ProGuide Dockpanes](ProGuide-Dockpanes#support-drag-and-drop) でカバーされています。


<!--
##### Dropping on a Pro window 
-->
##### Pro ウィンドウにドロップ

<!--
The framework also support drag and drop operations in Pro windows (i.e. dialogs). The steps are similar to those described above, only, in this case you are adding the attached properties to either the Pro window itself or one or more child controls within it.   
-->
フレームワークは、Pro ウィンドウ（ダイアログなど）でのドラッグ アンド ドロップ操作もサポートしています。手順は上記の手順と似ていますが、この場合、添付されたプロパティを Pro ウィンドウ自体またはその中の 1 つ以上の子コントロールに追加します。

```xml
  <controls:ProWindow x:Class="DropExample.CustomProWindow"
               xmlns:dragDrop="clr-namespace:ArcGIS.Desktop.Framework.DragDrop;
				assembly=ArcGIS.Desktop.Framework"
               ...>
    <Grid>...
      <TextBox Text={Binding ...} dragDrop:DragDrop.IsDropTarget="True"
               dragDrop:DragDrop.DropHandler="{Binding WindowDropHandler}" .../>
```

<!--
Pro windows derive from `ArcGIS.Desktop.Framework.Controls.ProWindow` which does not provide `OnDragOver` and `OnDrop` overrides. Therefore, drop behavior for a Pro window must be handled via a drop handler implementation exposed as a property on the window's view model:
-->
Proウィンドウは、`OnDragOver` および `OnDrop` オーバーライドを提供しない `ArcGIS.Desktop.Framework.Controls.ProWindow` から派生しています。 したがって、Pro ウィンドウのドロップ動作は、ウィンドウのビュー モデルのプロパティとして公開されているドロップ ハンドラーの実装を介して処理する必要があります。

```cs
  //provide a DropHandlerBase implementation in the add-in
  public class MyCustomHandler : DropHandlerBase {
     //implemented as before with the dockpane
     ...
 
 //expose the drop handler on the window view model.
 public partial class CustomProWindow: ProWindow, INotifyPropertyChanged {

    public CustomProWindow() {
      InitializeComponent();
      (this.Content as FrameworkElement).DataContext = this;
      ...

   //drophandler referenced in the xaml via dragDrop:DragDrop.DropHandler
   public MyCustomHandler WindowDropHandler => _dropHandler;

```

<!--
##### Custom drop handlers in DAML
-->
##### DAML のカスタム ドロップ ハンドラー

<!--
A custom drop handler can be registered within your config.daml to override the default drop behavior of Pro panes and/or dockpanes. This can be useful if you want your add-in to augment the default drop behavior for a map to handle a proprietary data type or any spatial data type not handled "out of the box" when dropped on a map in Pro. The custom drop handler registers the data types it supports (typically a collection of file suffixes) within the config.daml. When a file of _that_ specified file type is being dragged over Pro, your custom drop handler will be invoked _before_ the underlying Pro pane to handle, or _not_ handle, the drop. The same rules apply as previously discussed for handling `OnDragOver` and `OnDrop`. If the handler does not handle the drop then it is passed on to the underlying pane or dockpane.

In this example, a custom DropHandler is registered in the config.daml for excel datatypes.
-->
カスタム ドロップ ハンドラーを config.daml 内に登録して、Pro のペインやドッキング ペインのデフォルトのドロップ動作をオーバーライドできます。これは、Pro でマップにドロップしたときに、独自のデータ型または「out of the box」で処理されない空間データ型を処理するように、アドインでマップのデフォルトのドロップ動作を強化する場合に役立ちます。カスタム ドロップ ハンドラーは、サポートするデータ型（通常はファイル サフィックスのコレクション）を config.daml 内に登録します。その指定されたファイルタイプのファイルが Pro 上にドラッグされている場合、カスタム ドロップ ハンドラーが基になる Pro ペインの前に呼び出され、ドロップを処理、または、処理しません。`OnDragOver` および `OnDrop` の処理について前述したものと同じルールが適用されます。ハンドラーがドロップを処理しない場合は、下にあるペインまたはドッキング ペインに渡されます。

この例では、Excel データ型のカスタム DropHandler が config.daml に登録されています。

```xml
  <dropHandlers>
    <insertHandler id="DragDropExample_ExcelDropHandler" 
         className="ExcelDropHandler" dataTypes=".XLSX|.xlsx|.XLS|.xls" />
  </dropHandlers>
```

<!--
The full implementation of a custom handler for excel data can be found in the Pro SDK samples: [ExcelDropHandler](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Content/ExcelDropHandler)

Note: The Pro SDK provides an item template [ArcGIS Pro Drop Handler](https://github.com/Esri/arcgis-pro-sdk/wiki#arcgis-pro-sdk-for-net-templates) that will automatically generate the Config.daml entry and stubs out the associated DropHandlerBase implementation.
-->
Excel データのカスタム ハンドラーの完全な実装は、Pro SDK の [ExcelDropHandler](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Content/ExcelDropHandler) サンプルにあります。

注：Pro SDK は、Config.daml エントリを自動的に生成し、関連する DropHandlerBase 実装をスタブ化するアイテム テンプレート [ArcGIS Pro ドロップ ハンドラー](https://github.com/Esrijapan/arcgis-pro-sdk/wiki#arcgis-pro-sdk-for-net-%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)を提供します。

<!--
#### Drag support
-->
#### ドラッグのサポート

<!--
Drag support can be added to a dockpane (or pane but that is unusual) and/or individual controls on the dockpane using the `DragDrop.IsDragSource` and `DragDrop.DragHandler` attached properties in conjunction with an implementation of `ArcGIS.Desktop.Framework.DragDrop.IDragSource`.  
IDragSource can be implemented on the dockpane directly or on a separate custom drag handler (which can be the same class that implements drop behavior via the `DropHandlerBase` base class if desired). IDragSource can be added to any class and does not require a specific inheritance hierarchy as is the case with drop.

`IDragSource.StartDrag` is invoked on the drag source when dragging has been initiated. Withing StartDrag, the `IDragSource` can check what is being dragged via the `dragInfo.SourceItem` property (or via its own context mechanism). If the drag is being initiated on something the drag source supports, your `IDragSource` allows it to continue otherwise the drag is stopped.  
It is the responsibility of the IDragSource to ensure that the `dragInfo.Data` is correctly set when the drag is allowed to continue. The `dragInfo.Data` will be null when it is passed in to your `StartDrag` callback. `dragInfo.Data` can be set to any format, however, to support drag off your dockpane to one of _Pro_'s dockpanes or panes (eg the Map, Catalog, etc), the data payload should be formatted as a list of `ClipboardItem`s. `StartDrag` must also set the `dragInfo.Effects` to something other than `System.Windows.DragDropEffects.None`. Leaving `dragInfo.Effects` set to DragDropEffects.None (the default) effectively terminates the drag.

Assume in the below example, there is a treeview on a custom Dockpane that is displaying the feature classes and tables contained within a file geodatabase. Items in the treeview are represented by a custom `GDBBaseItem` class defined in the add-in. Each `GDBBaseItem` provides the path to, and name of, a feature class or table shown in the tree view.

Users drag any file geodatabase onto the custom dockpane to populate the treeview. Users can likewise drag off any feature class or table from the treeview and onto the map. The map's default drop handler adds the dropped data as a layer (or standalone table).
-->
ドラッグ サポートは、`ArcGIS.Desktop.Framework.DragDrop.IDragSource` の実装と組み合わせて、`DragDrop.IsDragSource` および `DragDrop.DragHandler` の添付プロパティを使用して、ドッキング ペイン（またはペインですが、それは稀です）および/またはドッキング ペインの個々のコントロールに追加できます。
IDragSourceは、ドッキング ペインに直接実装することも、別のカスタム ドラッグ ハンドラーに実装することもできます（必要に応じて、`DropHandlerBase` 基底クラスを介してドロップ動作を実装するのと同じクラスにすることができます）。IDragSource は任意のクラスに追加でき、drop の場合のように特定の継承階層を必要としません。

`IDragSource.StartDrag` ドラッグが開始されると、ドラッグ ソースで呼び出されます。StartDragIDragSource を使用すると、`IDragSource` は `dragInfo.SourceItem` プロパティを介して（または独自のコンテキスト メカニズムを介して）ドラッグされているものを確認できます。ドラッグ ソースがサポートするものでドラッグが開始されている場合は、`IDragSource` で続行できます。それ以外の場合は、ドラッグが停止します。
ドラッグの続行が許可されたときに `dragInfo.Data` が正しく設定されていることを確認するのは、IDragSource の責任です。`dragInfo.Data` は、`StartDrag` コールバックに渡されると null になります。`dragInfo.Data` は任意の形式に設定できますが、ドッキング ペインから _Pro_ のドッキング ペインまたはペイン（マップ、カタログなど）の 1 つへのドラッグをサポートするには、データ ペイロードを `ClipboardItem` のリストとしてフォーマットする必要があります。`StartDrag` は、`dragInfo.Effects` を `System.Windows.DragDropEffects.None` 以外に設定する必要もあります。`dragInfo.Effects` を DragDropEffects.None （デフォルト）に設定したままにしておくと、ドラッグが効果的に終了します。

以下の例では、ファイル ジオデータベース内に含まれるフィーチャ クラスとテーブルを表示しているカスタム ドッキング ペインにツリー ビューがあると想定します。ツリー ビューのアイテムは、GDBBaseItem アドインで定義されたカスタム クラスによって表されます。それぞれの `GDBBaseItem` が、ツリー ビューに表示されるフィーチャ クラスまたはテーブルへのパスと名前を提供します。

ユーザーは、ファイル ジオデータベースをカスタム ドッキング ペインにドラッグして、ツリー ビューにデータを入力します。同様に、ユーザーは任意のフィーチャ クラスまたはテーブルをツリー ビューからマップにドラッグできます。マップのデフォルトのドロップ ハンドラーは、ドロップされたデータをレイヤー（またはスタンドアロン テーブル）として追加します。

```xaml
 <!-- enable drag on our treeview -->
 <TreeView ItemsSource="{Binding GDBItems}" ...
           dragDrop:DragDrop.IsDragSource="True"
           dragDrop:DragDrop.DragHandler="{Binding}">
```
<!--
and in the code behind:
-->
コード ビハインド：

```cs
  //our custom wrapper of a feature class or table for the treeview
  public class GDBBaseItem {
      public string Path ...
      public string Name ...

      //get an iteminfovalue for use with the ClipboardItem
      public virtual ItemInfoValue GetItemInfoValue() {
         var uri = Path + @"\" + Name;  //i.e. a "catalog" path format
         var gdb_item = ItemFactory.Instance.Create(uri);

         //ClipboardItem needs an ItemInfoValue
         return new ItemInfoValue() {
            name = gdb_item.Name,
            title = gdb_item.Name,
            catalogPath = gdb_item.Path,
            type = gdb_item.Type,
            typeID = gdb_item.TypeID,
            isContainer = "false"
         };
       }
    
 //Custom drag for the dockpane - note the IDragSource declaration
 internal class DragDockpane1ViewModel : DockPane, IDragSource {

   //IDragSource implementation
   public void StartDrag(DragInfo dragInfo)
    {
      if (dragInfo.SourceItem == null)
        return;
      var gdbItem = dragInfo.SourceItem as GDBBaseItem;
      ...
      //Add the drag content as a List<ClipboardItem>
      List<ClipboardItem> clip_items = new List<ClipboardItem>();
      clip_items.Add(new ClipboardItem() {
        ItemInfoValue = gdbItem.GetItemInfoValue()
      });
      dragInfo.Data = clip_items;
      dragInfo.Effects = DragDropEffects.Copy;
    }

```

<!--
The complete sample of DragAndDrop shown above can be accessed here: [DragAndDrop](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DragAndDrop)

Note: You can optionally change the drag adorner, which is a transparent image that shows a preview of the data being dragged, by setting the attached property *DragAdornerTemplate*.
-->
上に示したドラッグ アンド ドロップの完全なサンプルは、[DragAndDrop](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DragAndDrop) からアクセスできます。

注：添付プロパティ *DragAdornerTemplate* を設定することにより、ドラッグされているデータのプレビューを表示する透明な画像であるドラッグ装飾をオプションで変更できます。
```xml
  dragDrop:DragDrop.DragAdornerTemplate="{StaticResource LayerDragAdorner}"
```

<!--
### Quick Access Toolbar, QAT
-->
### クイック アクセス ツールバー（QAT）

<!--
The Quick Access Toolbar (QAT) is a small, customizable toolbar that exposes a collection of commands that are specified by the application or selected by a user. The toolbar appears by default in the top-left corner of the application but users can move it below the ribbon. The QAT also has a pull-down menu where users can hide (or show) commands on the toolbar.
-->
クイック アクセス ツールバー（QAT）は、アプリケーションによって指定された、またはユーザーによって選択されたコマンドのコレクションを公開する、小さくカスタマイズ可能なツールバーです。ツールバーはデフォルトでアプリケーションの左上隅に表示されますが、ユーザーはリボンの下に移動できます。QAT には、ユーザーがツールバーのコマンドを非表示（または表示）できるプル ダウン メニューもあります。

![QAT1.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/QAT1.png "Quick Access Toolbar")   

<!--
The QAT is modified interactively via the **Customize Quick Access Toolbar** QAT menu. Selecting "More Commands..." opens the Project Options property page from which you can select additional commands to be added to the QAT or remove existing ones.
-->
QAT は、**クイック アクセス ツールバーのカスタマイズ** QAT メニューを介してインタラクティブに変更されます。[その他のコマンド...] を選択すると、プロジェクト オプション プロパティ ページが開き、QAT に追加する追加のコマンドを選択したり、既存のコマンドを削除したりできます。

![QAT2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/QAT2.png "Quick Access Toolbar2")

<!--
The QAT cannot be modified via DAML though it is possible to modify the QAT within a Configuration by overriding its [ConfigurationManager.OnCreateQuickAccessToolbar](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22373.html) callback. Please refer to the [ProConcepts Configurations OnCreateQuickAccessToolbar](ProConcepts-Configurations#oncreatequickaccesstoolbar) for more information.
-->
 [ConfigurationManager.OnCreateQuickAccessToolbar](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22373.html) コールバックをオーバーライドすることで構成内の QAT を変更することは可能ですが、QAT を DAML 経由で変更することはできません。詳細については、[ProConcepts Configurations OnCreateQuickAccessToolbar](ProConcepts-Configurations#oncreatequickaccesstoolbar) を参照してください。


<!--
### Notifications
-->
### 通知 

<!--
#### Toast notifications
-->
#### トースト通知

<!--
Toast notifications appear as transient popups in the upper right corner of the screen and are used to make the user aware of some change in the system.  Notifications can come in from multiple points within the software and will stack up to four levels deep, appearing for a short time or until the user clicks on the notification.  Notifications are queued so that even if more than four come in during a short period, they all will eventually appear.

Notifications can be associated with a title, a caption, and an image.  You also handle the click notification so that the Toast performs a particular action when clicked. Create a Notification using the `ArcGIS.Desktop.Framework.Notification` class, [topic10177.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10177.html). Add the notification to Pro via the static `ArcGIS.Desktop.Framework.FrameworkApplication.AddNotification()` method, [topic10141.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10141.html).
-->
トースト通知は、画面の右上隅に一時的なポップアップとして表示され、システムの変更をユーザーに知らせるために使用されます。通知は、ソフトウェア内の複数のポイントから受信でき、最大 4 レベルでスタックされ、短時間またはユーザーが通知をクリックするまで表示されます。通知はキューに入れられるため、短期間に 4 つを超える通知が届いた場合でも、最終的にはすべて通知が表示されます。

通知は、タイトル、キャプション、および画像に関連付けることができます。また、クリック通知を処理して、トーストがクリックされたときに特定のアクションを実行するようにします。`ArcGIS.Desktop.Framework.Notification` クラス（[topic10177.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10177.html)）を使用して通知を作成します。静的な `ArcGIS.Desktop.Framework.FrameworkApplication.AddNotification()` メソッド（ [topic10141.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10141.html)）を介して Pro に通知を追加します。

```cs
  Notification toast = new Notification();
  toast.Title = "Attention!";
  toast.Message = "This is an example notification";
  toast.ImageSource = Application.Current.Resources["ToastLicensing32"] as ImageSource;

  FrameworkApplication.AddNotification(toast);
```

<!--
With ArcGIS Pro 3.1, more complex content can be rendered within the toast notification area. This would include hyper links, texts with various styles, sizes, and colors applied.
-->
ArcGIS Pro 3.1 では、より複雑なコンテンツをトースト通知エリア内に表示できます。これには、ハイパー リンク、さまざまなスタイル、サイズ、カラーが適用されたテキストが含まれます。

```cs
  Notification toast = new Notification();
  toast.Title = "Attention!";
  toast.Message = "{\\rtf1{\\colortbl ;\\red33\\green181\\blue54;}" +
                "This is a message\\par{\\b {\\field{\\*\\fldinst{HYPERLINK \"https://www.esri.com/\" }}" +
                "{\\fldrslt{\\ul\\cf1 Hyperlink\\cf0 }}}}}";
  toast.ImageSource = Application.Current.Resources["ToastLicensing32"] as ImageSource;           
  
  FrameworkApplication.AddNotification(toast);

```

![toast.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/toast.png "RTF Toast notification")   

<!--
#### Notifications dockpane
-->
#### 通知ドッキング ペイン

<!--
The Notifications dockpane provides a central place for users to see application and project notifications. Notifications are used throughout Pro and include software updates, display warnings, layer and package updates, and general messages.   
Notifications are organized into two categories: Application and Project. To submit a notification to the Notifications Dockpane, use the `ArcGIS.Desktop.Framework.NotificationItem` class, [topic18271](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18271.html), and add the NotificationItem to the `ArcGIS.Desktop.Framework.NotificationManager` via `NotificationManager.AddNotification()`, [topic18300.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18300.html).  NotificationItems can specify a message, a longer detailed message, an image, a date, an action (i.e. a callback), and even a context menu item. The custom callback (if specified) controls what happens when a notification is clicked.  
When a notification is received by the NotificationManfager, the Notifications button in the upper-right corner of the Pro application has a blue dot indicating that notifications are available. Clicking on the button will show the Notification dockpane if it is not already visible. Refer to [ArcGIS Pro Notifications](https://doc.esri.com/en/arcgis-pro/latest/help/projects/arcgis-pro-notifications.html).
-->
通知ドッキング ペインは、ユーザーがアプリケーションとプロジェクトの通知を表示するための中心的な場所を提供します。通知は Pro 全体で使用され、ソフトウェアの更新、表示の警告、レイヤーとパッケージの更新、および一般的なメッセージが含まれます。
通知は、アプリケーションとプロジェクトの 2 つのカテゴリに分類されます。通知ドッキング ペインに通知を送信するには、 `ArcGIS.Desktop.Framework.NotificationItem` クラス（[topic18271](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18271.html)）を使用し、`NotificationManager.AddNotification()`（[topic18300.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18300.html)）を介して、NotificationItem を `ArcGIS.Desktop.Framework.NotificationManager` に追加します。NotificationItems は、メッセージ、より詳細なメッセージ、画像、日付、アクション（つまり、コールバック）、さらにはコンテキスト メニュー項目を指定できます。カスタム コールバック（指定されている場合）は、通知がクリックされたときに何が起こるかを制御します。
NotificationManfager が通知を受信すると、Pro アプリケーションの右上隅にある[通知]ボタンに、通知が利用可能であることを示す青い点が表示されます。通知ドッキング ペインがまだ表示されていない場合は、ボタンをクリックすると通知ドッキング ペインが表示されます。[ArcGIS Pro Notifications](https://doc.esri.com/en/arcgis-pro/latest/help/projects/arcgis-pro-notifications.html) を参照してください。

![Notifications2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/notifications2.png "Notifications button")   

![Notifications.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/notifications.png "Notifications dockpane") 

<!--
This code example creates a project-level notification item and a custom `delegate` for when the notification item is clicked. When the notification item is clicked, the delegate will be invoked (showing a message box in this particular case).
-->
このコード例では、プロジェクト レベルの通知アイテムと、通知アイテムがクリックされたときのカスタム `デリゲート`を作成します。通知項目をクリックすると、デリゲートが呼び出されます（この特定のケースではメッセージ ボックスが表示されます）。

```cs
   //delegate is custom - your design (name, params, functionality, etc)
    public delegate void MyCustomDelegate(int x);

   ...
    //Elsewhere....the callback itself for when the notification item is clicked
    private void ShowMessage(int x)
    {
      System.Windows.MessageBox.Show("This is the delegate. Param x: " + x.ToString());
    }
    ...
   
    //Create a Notification Item in response to whichever event or circumstance
    //
    var custom_delegate = new MyCustomDelegate(ShowMessage);//optional - for callback

    //Note: 2nd param: isApplicationLevel = true for application level, 
    //                 isApplicationLevel = false for Project level
    var ni = new NotificationItem("Module1_CustomNotification", false, "Custom Item", 
                                  NotificationType.Custom, "some details here", true, 
                                  DateTime.Now, "", "View Item", custom_delegate, 
                                  new object[] { 3 }));

    //add the notification item to the manager
    //a blue dot will appear on the notifications icon on the Pro ribbon
    NotificationManager.AddNotification(ni);
    ...
    
```

<!--
### Diagnostic Mode (event logging)
-->
### 診断モード（イベント ログ）

<!--
ArcGISPro supports a diagnostic mode which is enabled through the following command line switch:
-->
ArcGIS Pro は、次のコマンド ライン スイッチを介して有効にする診断モードをサポートしています。

    /enablediagnostics

<!--
The mode provides a simple, single application wide logging facility (file based). Each logged event is simply a string with a time stamp and a type: warning, error, or information.  The log format and usage is similar to the Windows Event log but stored within an independent XML file.  Event strings can contain carriage returns and will be formatted neatly within the XML log file accordingly (see example below).

Events written to the event log should be clear and unambiguous since they are intended to aid external users or developers in diagnosing issues. Like exception strings, diagnostic mode event strings are English only.

WARNING: You should never log strings to the event log that might contain identifying information, passwords, or confidential information.

A *fresh* empty log file is created each time the application is started. The log file is created within the user’s Documents folder under an ArcGIS\\Diagnostics subfolder.  The log file itself is called ArcGISProLog.xml.  If the log ever exceeds 10 MB, older entries will be aged out of the log.

Example contents of a log:
-->
このモードは、シンプルな単一アプリケーション全体のロギング機能（ファイル ベース）を提供します。ログに記録される各イベントは、タイム スタンプとタイプ（警告、エラー、または情報）を含む単純な文字列です。ログの形式と使用法は Windows イベント ログに似ていますが、独立した XML ファイルに保存されます。イベント文字列にはキャリッジ リターンを含めることができ、それに応じて XML ログ ファイル内で適切にフォーマットされます（以下の例を参照）。

イベント ログに書き込まれるイベントは、外部ユーザーまたは開発者が問題を診断するのを支援することを目的としているため、確実で明確である必要があります。例外文字列と同様に、診断モードのイベント文字列は英語のみです。

注意：識別情報、パスワード、または機密情報を含む可能性のある文字列をイベントログに記録しないでください。

新しい空のログ ファイルは、アプリケーションを起動するたびに作成されます。ログ ファイルは、ArcGIS\\Diagnostics サブフォルダーの下のユーザーのドキュメント フォルダー内に作成されます。ログ ファイル自体は ArcGISProLog.xml と呼ばれます。ログが 10MB を超えると、古いエントリはログから削除されます。

ログの内容の例：

```xml
<?xml version="1.0"?>
<EventLog ver="1">
  <Event time="Wed Oct 14 10:12:31 2015" type="Info">Application startup.</Event>
  <Event time="Wed Oct 14 10:12:38 2015" type="Error">
      An error was encountered when importing document “junk.mxd”.
      One or more layers were invalid.
  </Event>
</EventLog>
```

<!--
3rd parties can add their own output to the event log using the [EventLog](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11016.html) static class exposed from `ArcGIS.Desktop.Framework.Utilities`.  Note that calling `EventLog.Write()` is a no-op if diagnostic mode hasn’t been enabled. Therefore there is no need to write logic into your add-in to determine if you are in diagnostic mode or not. Events written to the log will be flushed to disk at application shutdown (even when an exception brings the app down), however, you have the option of writing them immediately if you want them to appear in the log file while the application is still running.
-->
サード パーティは、`ArcGIS.Desktop.Framework.Utilities` から公開された [EventLog](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic11016.html) 静的クラスを使用して、独自の出力をイベント ログに追加できます。`EventLog.Write()` 診断モードが有効になっていない場合、呼び出しは無処理であることに注意してください。したがって、診断モードであるかどうかを判断するために、アドインにロジックを書き込む必要はありません。ログに書き込まれたイベントは、アプリケーションのシャット ダウン時にディスクにフラッシュされます（例外によってアプリがダウンした場合でも）。ただし、アプリケーションの実行中にログ ファイルに表示する場合は、すぐに書き込むオプションがあります。

```cs
  //class located in ArcGIS.Desktop.Framework.Utilities
  public static class EventLog
  {
    public enum EventType
    {
      Debug,
      Error,
      Warning,
      Information 
    }

    public static bool IsEnabled
    public static void Write(EventType type, string entry, bool flush)
    public static void Write(EventType type, string entry, uint elapsed, bool flush)
    public static void Write(EventType type, string entry, string func, string code, uint elapsed, bool flush)
  }
```

<!--
In addition, three optional arguments can be written using overloads of the Write method.

* elapsed: an unsigned integer containing the number of milliseconds that have elapsed performing the operation associated with the event.
* func: the name of the function associated with the event.
* code: a generic code associated with the specified function.

If specified, these optional bits of information will appear as attributes on the event entry. Note that whenever possible, these events should be used instead of encoding similar information into the information argument, as this standardizes the format and makes it much easier to perform queries based on these fields later on during log analysis.
-->
さらに、Write メソッドのオーバーロードを使用して、3 つのオプションの引数を書き込むことができます。

* elapsed：イベントに関連付けられた操作の実行に経過したミリ秒数を含む符号なし整数。
* func: イベントに関連付けられた関数の名前。
* code: 指定された関数に関連付けられた汎用コード。

指定した場合、これらのオプションの情報ビットは、イベント エントリの属性として表示されます。可能な場合は常に、同様の情報を information 引数にエンコードする代わりに、これらのイベントを使用する必要があります。これにより、形式が標準化され、後でログ分析中にこれらのフィールドに基づいてクエリを実行するのがはるかに簡単になります。

```cs
  EventLog.Write(EventLog.EventType.Warning, 
    String.Format(
      "Add-In {0} has been disabled due to an exception thrown during component initialization.", 
         id));
```

<!--
#### Diagnostic Counters
-->
#### 診断カウンター

<!--
The EventLog class also includes diagnostic counter methods which let you associate a count (or numeric value) with a named counter.  When the application running in diagnostic mode terminates, all of the currently registered counters will appear in a report at the end of the log.
-->
EventLog クラスには、カウント（または数値）を名前付きカウンターに関連付けることができる診断カウンター メソッドも含まれています。診断モードで実行されているアプリケーションが終了すると、現在登録されているすべてのカウンターがログの最後のレポートに表示されます。

```cs
EventLog.IncrementCounter("MyCounterName");
```


<!--
### Working with Multithreading in ArcGIS Pro 
-->
### ArcGIS Pro でのマルチスレッドの操作

<!--
ArcGIS Pro differs markedly from existing ArcGIS for Desktop applications in that it is built with a multithreaded architecture designed to leverage modern CPUs/GPUs with multiple execution cores. For the add-in developer extending ArcGIS Pro, this means an altered programming model and the need to familiarize yourself with a few new concepts that may appear puzzling at first. As with anything new, working with these patterns will gradually become easier, and the benefits of multithreading will become increasingly clear.  There is also a [Pro Concepts Asynchronous Programming in ArcGIS Pro](ProConcepts-Asynchronous-Programming-in-ArcGIS-Pro) that can be consulted for more information.
-->
ArcGIS Proは、複数の実行コアを備えた最新のCPU/GPUを活用するように設計されたマルチスレッド アーキテクチャで構築されているという点で、既存の ArcGIS for Desktop アプリケーションとは大きく異なります。ArcGIS Pro を拡張するアドイン開発者にとって、これはプログラミング モデルの変更と、最初は不可解に見えるかもしれないいくつかの新しい概念に精通する必要があることを意味します。新しいものと同様に、これらのパターンでの作業は徐々に簡単になり、マルチスレッドの利点はますます明らかになります。詳細については、[Pro Concepts Asynchronous Programming in ArcGIS Pro](ProConcepts-Asynchronous-Programming-in-ArcGIS-Pro) を参照することもできます。

<!--
#### Challenges for the Multithreading Programmer  
-->  
#### マルチスレッド プログラマーにとっての課題

<!--
The following four key differences distinguish any multithreaded application—including ArcGIS Pro—from a classic single threaded application:  

* To ensure a responsive user experience, the graphical user interface (GUI) thread must be able to take input from the user and produce graphical output smoothly and without interruption. This means that the execution of coded actions must be performed asynchronously on separate worker threads; the GUI thread should never perform work or blocking waits of any kind. This is in contrast to the existing ArcGIS for Desktop applications where most work is performed directly on a single GUI thread.  

* While work is executing on background threads, users must be presented with a logically consistent and informative user interface. Commands, tools, and various other parts of the user interface should be enabled or disabled appropriately based on what operations are executing, and appropriate feedback should be provided. If a long running operation is logically cancellable, an option to cancel should be offered.  

* Conflicting operations should not be executed simultaneously and should always be performed in an appropriate logical sequence. For example, operations on a map cannot be executed while the project that contains the map is still in the process of loading, and a selected set of features cannot be deleted until the selection itself has been fully computed. Most operations initiated through user interaction are logically order dependent and should be executed serially. 

* Care must be taken to ensure that access to volatile state—that is, access to non-constant variables within the program—is properly synchronized when such state is shared between threads. For example, if a collection object is shared between a worker thread and the GUI thread, both threads need to coordinate access to the collection so that one thread isn’t reading items from the collection while the other is simultaneously adding or removing items. This kind of protective coding is common to all kinds of multithreaded programing and is normally accomplished using a lock. In an application where multiple independent parties can extend the application behavior, coordinating operations can become unworkably complex without a common framework to manage how components work together.   

A full treatment of multithreaded programming is beyond the scope of this document, but the following information will cover the most common patterns along with how Esri’s APIs and threading model should be used to tackle each of the previously listed challenges.

-->  
次の 4 つの主な違いは、ArcGIS Pro を含むマルチスレッド アプリケーションを、従来のシングルスレッド アプリケーションと区別します。

* 応答性の高いユーザー エクスペリエンスを確保するには、グラフィカル ユーザー インターフェイス（GUI）スレッドがユーザーからの入力を受け取り、中断することなくスムーズにグ​​ラフィック出力を生成できる必要があります。つまり、コード化されたアクションの実行は、別々のワーカー スレッドで非同期に実行する必要があります。GUI スレッドは、いかなる種類の作業やブロック待機も実行しないでください。これは、ほとんどの作業が単一の GUI スレッドで直接実行される既存の ArcGIS for Desktop アプリケーションとは対照的です。

* 作業がバックグラウンド スレッドで実行されている間、ユーザーには論理的に一貫性のある有益なユーザー インターフェイスを提示する必要があります。コマンド、ツール、およびユーザー インターフェイスの他のさまざまな部分は、実行中の操作に基づいて適切に有効または無効にし、適切なフィードバックを提供する必要があります。長時間実行されている操作が論理的にキャンセル可能な場合は、キャンセルするオプションを提供する必要があります。

* 競合する操作は同時に実行するべきではなく、常に適切な論理シーケンスで実行する必要があります。たとえば、マップを含むプロジェクトがまだロード中の間は、マップの操作を実行できません。また、選択自体が完全に処理されるまで、選択したフィーチャのセットを削除することはできません。ユーザー操作によって開始されるほとんどの操作は、論理的順序に依存するため、順次実行する必要があります。

* 揮発性状態へのアクセス、つまりプログラム内の非定数変数へのアクセスが、そのような状態がスレッド間で共有されるときに適切に同期されるように注意する必要があります。たとえば、コレクション オブジェクトがワーカー スレッドと GUI スレッドの間で共有されている場合、両方のスレッドがコレクションへのアクセスを調整して、一方のスレッドがコレクションからアイテムを読み取らないようにし、もう一方のスレッドが同時にアイテムを追加または削除するようにする必要があります。この種の保護コーディングは、すべての種類のマルチスレッド プログラミングに共通であり、通常はロックを使用して実行されます。複数の独立した関係者がアプリケーションの動作を拡張できるアプリケーションでは、コンポーネントの連携方法を管理するための共通のフレームワークがないと、調整操作が機能しなくなる可能性があります。

マルチスレッド プログラミングの完全な取り扱いはこのドキュメントの範囲を超えていますが、以下の情報では、Esri の API とスレッド モデルを使用して前述の各課題に取り組む方法とともに、最も一般的なパターンについて説明します。

<!--
#### The ArcGIS Pro internal threading model
--> 
#### ArcGIS Pro の内部スレッドモデル

<!--
Esri engineers have placed a high priority on making ArcGIS Pro as easy to program against as possible in the new multithreaded architecture. To this end, ArcGIS Pro incorporates the latest asynchronous language features from Microsoft along with new application-specific threading infrastructure tailored to reduce coding complexity.  

In most cases, add-in developers should only need to contend with two threads: the user interface thread, and a single specialized worker thread provided by the application. Internally, ArcGIS Pro uses a large number of threads for purposes including rasterization, graphics rendering, data loading, and select geoprocessing algorithms that leverage parallelism to speed computation. To keep all of these activities running smoothly and without conflicts requires a considerable amount of coordination and associated complexity; for this reason, these threads are entirely internal and isolated from developers within the implementation of the public SDK.  When a method in the public API is called, the internal implementation may—when applicable—split the operation up and delegate fragments to one or more of these specialized internal threads, or queue operations that will ultimately be executed within an external process or web service.  
--> 
Esri のエンジニアは、新しいマルチスレッド アーキテクチャで ArcGIS Pro を可能な限り簡単にプログラミングできるようにすることを最優先しています。この目的のために、ArcGIS Pro には、コーディングの複雑さを軽減するように調整された新しいアプリケーション固有のスレッドインフラストラクチャとともに、Microsoft の最新の非同期言語機能が組み込まれています。

ほとんどの場合、アドイン開発者は、ユーザー インターフェイス スレッドと、アプリケーションによって提供される単一の専用ワーカー スレッドの 2 つのスレッドとのみ競合する必要があります。内部的には、ArcGIS Pro は、ラスタライズ、グラフィック レンダリング、データの読み込み、並列処理を活用して計算を高速化するジオプロセシング アルゴリズムの選択などの目的で、多数のスレッドを使用します。これらすべてのアクティビティをスムーズに、競合することなく実行し続けるには、かなりの量の調整とそれに関連する複雑さが必要です。このため、これらのスレッドは完全に内部にあり、パブリック SDK の実装内の開発者から分離されています。パブリック API のメソッドが呼び出されると、内部実装は、該当する場合、操作を分割し、フラグメントをこれらの特殊な内部スレッドの1つ以上に委任する場合があります。

![Threadingmodel.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/Threadingmodel.png "ArcGIS Pro internal threading model")  

<!--
#### Tasks and the task asynchronous pattern
-->
#### タスクとタスクの非同期パターン

<!--
Methods within ArcGIS Pro SDK fall into three categories:

* Asynchronous methods that can be called on any thread. Methods of this type are named using an **Async** suffix and usually return Tasks. In some cases, both a synchronous and an asynchronous version of a method may be provided.  

* Synchronous methods that should be called on the worker thread only. Methods of this type are annotated within the API reference, and a code tip will appear when hovering over the method.  

* Synchronous methods that should be called on the GUI thread only. These types of methods are usually associated with WPF.  

If a method on a particular object is called on the wrong thread, the call will generate an **_ArcGIS.Core.CalledOnWrongThreadException_** exception. If unsure about a particular case, you can refer to the SDK component help or Microsoft provided help to determine whether a particular method or property has a restriction.  

Within the SDK—particularly within the ArcGIS.Core namespace—worker thread bound methods and properties tend to be very fine grained. To reduce the overhead associated with scheduling and thread context switches, these methods are synchronous and must be coded using tasks.   

Microsoft’s .NET Task Parallel Library **_TPL_** and the associated programming pattern known as the Task Asynchronous Pattern **_TAP_** simplify the authoring of asynchronous code within a multithreaded application.  The Task class is used to represent an operation executed asynchronously.  

In the following example, the PrintReportAsync method is invoked and immediately returns a Task object to the caller. Meanwhile, the printing function continues to run in the background on another thread.  
-->
ArcGIS Pro SDK 内のメソッドは、次の 3 つのカテゴリに分類されます。

* 任意のスレッドで呼び出すことができる非同期メソッド。このタイプのメソッドは、**Async** サフィックスを使用して名前が付けられ、通常はタスクを返します。場合によっては、メソッドの同期バージョンと非同期バージョンの両方が提供されることがあります。

* ワーカー スレッドでのみ呼び出す必要がある同期メソッド。このタイプのメソッドは API リファレンス内で注釈が付けられており、メソッドにカーソルを合わせるとコードのヒントが表示されます。

* GUI スレッドでのみ呼び出す必要のある同期メソッド。これらのタイプのメソッドは通常、WPF に関連付けられています。

特定のオブジェクトのメソッドが間違ったスレッドで呼び出された場合、その呼び出しによって **_ArcGIS.Core.CalledOnWrongThreadException_** 例外が生成されます。特定のケースについて不明な点がある場合は、SDK コンポーネントのヘルプまたは Microsoftが提供するヘルプを参照して、特定のメソッドまたはプロパティに制限があるかどうかを判断できます。

SDK 内（特に ArcGIS.Core 名前空間内）では、ワーカー スレッドにバインドされたメソッドとプロパティは非常にきめ細かい傾向があります。スケジューリングとスレッドコンテキスト スイッチに関連するオーバーヘッドを減らすために、これらのメソッドは同期的であり、タスクを使用してコーディングする必要があります。

Microsoft の .NET タスク並列ライブラリ **_TPL_** と、タスク非同期パターン **_TAP_** と呼ばれる関連するプログラミング パターンにより、マルチスレッド アプリケーション内での非同期コードの作成が簡素化されます。Task クラスは、非同期で実行される操作を表すために使用されます。

次の例では、PrintReportAsync メソッドが呼び出され、すぐに Task オブジェクトが呼び出し元に返されます。その間、印刷機能は別のスレッドのバックグラウンドで実行され続けます。

```C#
  private void Button_Click(object sender, RoutedEventArgs e)
  {
    Task t = PrintReportAsync("HP1");
    // Wait until the task is done.
    t.Wait();
    MessageBox.Show("Printed report is ready!");
  }
```

<!--
The author of the example wants to show a message when the printing is complete and uses the Wait method on the returned Task object to suspend the calling thread until the task is done. This approach has two major problems: First, since the calling thread cannot do anything else while it is waiting, it’s actually less efficient than simply calling a synchronous version of the print function. Second, since the calling thread is a GUI thread in this case, the user interface will freeze. A suspended thread obviously cannot process user input, render graphical elements, or do anything at all for that matter. For these reasons, you should never use the Wait method on a GUI thread.  

Luckily, .NET introduced the language features **_async_** and **_await_**. The **async** modifier marks the method so that the compiler knows that the method is asynchronous and will be using the await operator. The **await** operator is most helpful, as this is used to call methods asynchronously and afterward, force the calling thread to automatically return to the next line and continue execution once the asynchronous operation has completed. The calling thread—normally the GUI thread—is not blocked and is free to take other actions while the Task on the worker thread is still running.  

Note that the author now accomplishes the original goal with very little change, but doesn’t hang the user interface.   
-->
例の作成者は、印刷が完了したときにメッセージを表示したいと考えており、返された Task オブジェクトで Wait メソッドを使用して、タスクが完了するまで呼び出しスレッドを一時停止します。このアプローチには 2 つの大きな問題があります。1 つは、呼び出し元のスレッドが待機中に他に何もできないため、実際には、単に同期バージョンの print 関数を呼び出すよりも効率が悪いことです。次に、この場合、呼び出し元のスレッドは GUI スレッドであるため、ユーザー インターフェイスがフリーズします。中断されたスレッドは、明らかにユーザー入力を処理したり、グラフィック要素をレンダリングしたり、そのことに関して何もすることはできません。これらの理由から、GUI スレッドで Wait メソッドを使用しないでください。

幸いなことに、.NETは言語機能 **_async_** と **_await_** を導入しました。**async**修飾子はメソッドをマークして、コンパイラーがメソッドが非同期であり、await演算子を使用することを認識できるようにします。**await**演算子は、メソッドを非同期で呼び出した後、呼び出し元のスレッドを自動的に次の行に戻し、非同期操作が完了したら実行を継続するために使用されるため、最も役立ちます。呼び出し元のスレッド（通常は GUI スレッド）はブロックされず、ワーカー スレッドのタスクの実行中に他のアクションを自由に実行できます。

作成者はほとんど変更を加えることなく元の目標を達成しましたが、ユーザー インターフェイスをハング アップさせないことに注意してください。

```C#
  private async void Button_Click(object sender, RoutedEventArgs e)
  {
    Task t = PrintReportAsync("HP1");
    // Wait (without blocking) until the task is done.
    await t;
    // Return here when task is done.
    MessageBox.Show("Printed report is ready!");
  }
```

<!--
#### Using Run
-->
#### Run の使用

<!--
When an asynchronous function is unavailable, you can easily write your own wrapper functions that internally execute one or more synchronous methods. The following sample uses the static Run method to queue the execution of the function WorkFunc to a random thread in the Task thread pool. Note that the click method immediately returns to the caller, while the WorkFunc continues to execute on the worker thread.  
-->
非同期関数が使用できない場合は、1 つ以上の同期メソッドを内部的に実行する独自のラッパー関数を簡単に作成できます。次のサンプルでは、​​静的 Run メソッドを使用して、関数 WorkFunc の実行をタスク スレッド プール内のランダム スレッドにキューイングします。WorkFunc がワーカー スレッドで実行を継続している間、click メソッドはすぐに呼び出し元に戻ることに注意してください。

```C#
  private void Button_Click(object sender, RoutedEventArgs e)
  {
    Task t = Task.Run((Action)WorkFunc);
  }
  private void WorkFunc()
  {
    // Do Work
  }
```

<!--
Instead of using a separate function, an *anonymous* function—called a lambda—can be employed. Using lambdas keeps the worker code within the same function and lets you use arguments and local variables within the lambda as if they were part of the containing function.   
-->
別の関数を使用する代わりに、ラムダと呼ばれる*無名*関数を使用できます。ラムダを使用すると、ワーカー コードが同じ関数内に保持され、ラムダ内で引数とローカル変数を、それらが含まれている関数の一部であるかのように使用できます。

```C#
  private void Button_Click(object sender, RoutedEventArgs e)
  {
    int steps = GetSteps();
    Task t = Task.Run(() =>
    {
      // I can use the variable “steps” here even though I'm in a
      // different function running on a different thread!
      // Do work
    });
  }
```
<!--
Tasks can also be parameterized to return a particular type, as the result of whatever the lambda computes.  
-->
ラムダが計算した結果として、タスクをパラメーター化して特定の型を返すこともできます。

```C#
  Task<double> t = Task.Run<double>(()=>
  {
    double result;        
    // Compute floating point result here...
    return result;
  });
```
<!--
The **await** operator can also be used in-line to obtain the result of the asynchronous function, and without having to extract it from the returned Task.  
-->
**await** 演算子をインラインで使用して、非同期関数の結果を取得することもできます。返されたタスクから結果を抽出する必要はありません。

```C#
  private async void Button_Click(object sender, RoutedEventArgs e)
  {
    double computedValue = await Task.Run<double>(()=>
    {
      double result = 42.0;        
      // Compute floating point result here...
      return result;
    });
    // Execution automatically resumes here when the Task above completes!
    MessageBox.Show(String.Format("Result was {0}",  computedValue.ToString()));
  }
```
<!--
There is a small overhead associated with **await**, so it’s always more efficient to call multiple synchronous methods within your own lambda than to call many asynchronous functions using await. This is particularly true when coding loops, where the cost of using await through hundreds or thousands of iterations will become substantial.  
-->
**await** に関連するオーバーヘッドは小さいため、await を使用して多くの非同期関数を呼び出すよりも、独自のラムダ内で複数の同期メソッドを呼び出す方が常に効率的です。これは、コーディングループの場合に特に当てはまります。この場合、数百または数千回の反復でawaitを使用するコストがかなり大きくなります。

<!--
#### Using QueuedTask   
-->
#### QueuedTask の使用

<!--
While Tasks are a regular fixture within any add-in code, Tasks need to be *dispatched* in ArcGIS Pro differently from traditional TAP. The framework provides a custom Task scheduler that should be used when dispatching Tasks that make calls to synchronous methods within ArcGIS Pro SDK. Rather than calling Task.Run however, add-in developers should call QueuedTask.Run instead.  
-->
タスクはアドイン コード内の通常のフィクスチャですが、タスクは従来の TAP とは異なる方法で ArcGIS Pro に*ディスパッチ*する必要があります。フレームワークは、ArcGIS Pro SDK 内の同期メソッドを呼び出すタスクをディスパッチするときに使用する必要があるカスタム タスク スケジューラを提供します。ただし、アドイン開発者はTask.Runを呼び出すのではなく、代わりに QueuedTask.Run を呼び出す必要があります。

```C#
  Task t = QueuedTask.Run(()=>
  {
    // Call synchronous SDK methods here
  });
```
<!--
The QueuedTask class is used instead of the Task class for the following reasons: 
-->
次の理由により、Task クラスの代わりに QueuedTask クラスが使用されます。

<!--
**Queuing and concurrency control**
-->
**キューイングと同時実行制御**

<!--
When Tasks are dispatched using Task.Run, the associated Task will execute on a random thread in the managed thread pool each time it’s called. If a subsequent call to Task.Run is called from anywhere else in the application, the new Task will start running immediately on yet another thread—potentially while the first Task is still running on the first thread. Going back to the list of challenges inherent in multithreaded code, it should be obvious that executing unorganized operations concurrently is likely to lead to crashes and corruption of application state. The queuing behavior of QueuedTask.Run ensures the proper ordering of calls and reduces the risk of conflicts. Remember that the parallelism going on within ArcGIS Pro is accomplished internally; this simplifies the public programming model and greatly reduces the likelihood of conflicts.  
-->
Task.Run を使用してタスクがディスパッチされると、関連付けられたタスクは、呼び出されるたびに、管理対象スレッド プール内のランダムなスレッドで実行されます。その後の Task.Run の呼び出しがアプリケーションの他の場所から呼び出された場合、新しいタスクはさらに別のスレッドですぐに実行を開始します。最初のタスクがまだ最初のスレッドで実行されている可能性があります。マルチスレッド コード固有の課題のリストに戻ると、組織化されていない操作を同時に実行すると、アプリケーションの状態がクラッシュしたり破損したりする可能性があることは明らかです。QueuedTask.Run のキューイング動作により、呼び出しの適切な順序が保証され、競合のリスクが軽減されます。ArcGIS Pro 内で行われている並列処理は、内部で実行されることに注意してください。これにより、パブリック プログラミング モデルが簡素化され、競合の可能性が大幅に減少します。

<!--
**Affinity and state**
-->
**アフィニティとステート**

<!--
For performance reasons, ArcGIS Pro maintains considerable state on specific threads and in many cases, uses objects that have thread affinity. Thread affinity means that an object is tied to a particular thread and should not be interacted with from any thread but the thread it has affinity with. Affinity constraints are common in operating systems and components, including database connections, windows, controls, input queues, timers, WPF Bitmaps, and COM servers. In WPF for example, calling methods on any object derived from the WPF DependencyObject class will result in an exception if the call is made from a thread the object wasn’t created on.   

Threads in the managed thread pool are also incompatible with most COM components, so you should not attempt to use Task.Run with code that might execute COM components directly or indirectly.   
-->
パフォーマンス上の理由から、ArcGIS Pro は特定のスレッドでかなりのステートを維持し、多くの場合、スレッド アフィニティを持つオブジェクトを使用します。スレッド アフィニティとは、オブジェクトが特定のスレッドに関連付けられており、どのスレッドからも相互作用してはならず、そのスレッドが親和性を持っていることを意味します。アフィニティの制約は、データベース接続、ウィンドウ、コントロール、入力キュー、タイマー、WPF Bitmap、COM サーバーなどのオペレーティングシステムとコンポーネントで一般的です。たとえば、WPF では、WPF DependencyObject ラスから派生したオブジェクトのメソッドを呼び出すと、オブジェクトが作成されていないスレッドから呼び出された場合に例外が発生します。

管理対象スレッドプール内のスレッドもほとんどの COM コンポーネントと互換性がないため、COM コンポーネントを直接または間接的に実行する可能性のあるコードで Task.Run を使用しないでください。

<!--
**Application integration**
-->
**アプリケーション統合**

<!--
When Tasks are dispatched using QueuedTask.Run, they are automatically integrated with various features within the application as follows:


* The extended Progress/Cancellation framework where progress, including the programmable progress dialog, is displayed and hidden automatically and where cancellation state is properly communicated between relevant parts of the application.  

* The application busy state system where UI elements such as buttons and tools are automatically enabled and disabled when Tasks are running. Task execution can also be coordinated with critical phases such as view creation and application shutdown.

* Queued Tasks are enlisted in the framework’s diagnostic facilities, when enabled. This lets developers monitor the sequence of running Tasks, the functions Tasks are executing, and the duration of execution. This kind of information is invaluable in debugging and performance analysis.

-->
タスクが QueuedTask.Run を使用してディスパッチされると、タスクは次のようにアプリケーション内のさまざまな機能と自動的に統合されます。

* プログラム可能な進行状況ダイアログを含む進行状況が自動的に表示および非表示になり、キャンセル ステートがアプリケーションの関連部分間で適切に伝達される、拡張された進行状況/キャンセル フレームワーク。

* タスクの実行時にボタンやツールなどの UI 要素が自動的に有効または無効になるアプリケーション ビジー ステート システム。タスクの実行は、ビューの作成やアプリケーションのシャットダウンなどの重要なフェーズと調整することもできます。

* キューに入れられたタスクは、有効になっている場合、フレームワークの診断機能に登録されます。これにより、開発者は、実行中のタスクのシーケンス、タスクが実行している機能、および実行期間を監視できます。この種の情報は、デバッグやパフォーマンス分析において非常に貴重です。

<!--
**Blocking the Gui Thread**
-->
**GUI スレッドのブロック**

<!--
Care should be taken when writing the code that will be passed to the `QueuedTask.Run` within the lambda. Once inside the lambda, any code that triggers a popup or prompt (such as a `MessageBox`) or other UI window (e.g. a modal dialog) that _requires an acknowledgement_ from the user should be avoided. Displaying any such UI from within the `QueuedTask.Run` will block the QueuedTask (and all other operations queued on the QueuedTask) from proceeding. The only UI that should be shown from within a `QueuedTask.Run` is either Progress or Cancelable Progress. Both of these run asynchronously without blocking the QueuedTask. Refer to the [Progress and cancellation](#progress-and-cancellation) section below.
-->
ラムダ内の `QueuedTask.Run` に渡されるコードを記述するときは注意が必要です。ラムダ内に入ると、ポップアップやプロンプト（`MessageBox` など）、ユーザーからの _承認を必要とする_ UI ウィンドウ（モーダル ダイアログなど）をトリガーするコードは避けるべきです。`QueuedTask.Run` 内からそのような UI を表示すると、QueuedTask（および QueuedTask でキューに入れられた他のすべての操作）の続行がブロックされます。`QueuedTask.Run` 内から表示する必要がある唯一の UI は、Progress または CancelableProgress のいずれかです。 これらは両方とも、QueuedTask をブロックせずに非同期で実行されます。 下記の [Progress と Cancellation](#progress-と-cancellation) セクションを参照してください。

<!--
**Acceptable cases for using Task.Run**
-->
**Task.Run を使用する好ましいケース**

<!--
There are cases where the use of Task.Run is acceptable—such as when executing independent background operations consisting entirely of managed code—so long as the particular managed components in use do not have thread affinity. The developer takes full responsibility for handling cancellation, displaying progress, enabling/disabling the UI appropriately, coordinating operations, and handling logical conflicts.   
-->
使用中の特定のマネージ コンポーネントにスレッド アフィニティーがない限り、完全にマネージ コードで構成される独立したバックグラウンド操作を実行する場合など、Task.Run を使用するのが好ましいケースがあります。開発者は、キャンセルの処理、進行状況の表示、UIの適切な有効化/無効化、操作の調整、および論理的な競合の処理について全責任を負います。

<!--
#### Using BackgroundTask
-->
#### BackgroundTask の使用

<!--
Introduced at 2.6 is the `ArcGIS.Core.Threading.Tasks.BackgroundTask`. [BackgroundTask](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29050.html), similar to the QueuedTask, can be used to schedule and dispatch tasks that are compatible for use with Pro's underlying COM components. However, unlike the QueuedTask, the BackgroundTask does not manage concurrency by ordering, or "sequencing", the underlying tasks. Instead, BackgroundTask gives add-in developers access to Pro's background thread pool (as opposed to the QueuedTask "managed" CIM Thread Pool) and is appropriate for non-modal operations that _must meet_ the following criteria:

 * The operation should not rely on continual access to application or CIM state; though it can for instance, read CIM state at the beginning via a "GetDefinition()" call on the relevant model object. CIM state should be written, however, on a _QueuedTask_.

 * The operation should *not* alter any application or CIM state while running (eg adding or modifying project, map, or layout content) and should not enforce a modal user experience; For example, it should not show a modal progress dialog or disable the entire user interface.

 * The operation does not require any input from the user once it is running.

Operations running within the context of a `BackgroundTask.Run` cannot make any assumptions concerning what the user may do while the background operation is running (in other words, unlike with a QueuedTask, an operation cannot assume a _static application state_). The application busy state system does *not* disable UI elements such as buttons and tools when a BackgroundTask operation is running (unlike when a QueuedTask operation is running and UI elements _are_ disabled). This means users are free to unload the current project, delete data, or make alterations to any aspect of application or CIM state. Operations running via a Background Task, therefore, must be robust enough to handle such cases. The operation should also be able to react to state changes that can logically cancel the running background task.
-->
2.6 で導入されたのは `ArcGIS.Core.Threading.Tasks.BackgroundTask` です。[BackgroundTask](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29050.html) は、QueuedTask と同様に、Pro の基盤となる COM コンポーネントとの使用に互換性のあるタスクをスケジュールおよびディスパッチするために使用できます。ただし、QueuedTask とは異なり、BackgroundTask は、基になるタスクの順序付けまたは優先順位付けによって並行性を管理しません。代わりに、BackgroundTask は、アドイン開発者に（QueuedTask のマネージド CIM スレッド プールではなく）Pro のバックグラウンド スレッド プールへのアクセスを提供し、次の基準を満たす必要がある非モーダル操作に適しています。

 * 操作は、アプリケーションまたは CIM ステートへの継続的なアクセスに依存するべきではありません。たとえば、関連するモデル オブジェクトの GetDefinition() 呼び出しを介して、最初に CIM ステートを読み取ることができます。ただし、CIM ステートは QueuedTask に書き込む必要があります。

 * 操作は、実行中にアプリケーションまたは CIM ステートを変更してはならず（プロジェクト、マップ、またはレイアウト コンテンツの追加または変更など）、モーダル ユーザー エクスペリエンスを強制してはなりません。たとえば、モーダル プログレス ダイアログを表示したり、ユーザー インターフェイス全体を無効にしたりしないでください。

 * この操作は、実行後にユーザーからの入力を必要としません。

`BackgroundTask.Run` のコンテキスト内で実行されている操作は、バックグラウンド操作の実行中にユーザーが実行できることを想定できません（つまり、QueuedTask とは異なり、操作は静的なアプリケーション ステートを想定できません）。アプリケーション ビジー ステート システムは、BackgroundTask 操作が実行されているときにボタンやツールなどの UI 要素を無効にしません（QueuedTask 操作が実行されていて UI 要素が無効になっている場合とは異なります）。これは、ユーザーが現在のプロジェクトをアンロードしたり、データを削除したり、アプリケーションや CIM ステートのあらゆる側面を変更したりできることを意味します。したがって、バックグラウンド タスクを介して実行される操作は、このような場合を処理するのに十分な堅牢性を備えている必要があります。操作は、実行中のバックグラウンド タスクを論理的にキャンセルできるステートの変化にも対応できる必要があります。 

**TaskPriority**  

<!--
The shared background thread pool is divided into a normal and high priority part. The normal priority pool is intended for most operations and is appropriate for moderate to long running operations. The high priority pool is strictly reserved for short duration operations which are computational in nature and do not involve I/O operations. If you are unable to reliably determine if a particular request will be short or long running, assume long and use the normal priority pool. 

Task priority can be specified via a `ArcGIS.Core.Threading.Tasks.TaskPriority` parameter passed as the first argument to BackgroundTask.Run(). The default, if no [TaskPriority](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29020.html) is specified, is to use the normal priority pool. If an operation has thread affinity concerns and needs to run on a consistent background thread then `TaskPriority.single` can be used. Use of TaskPriority.single has a similar semantic to a `QueuedTask.Run` in that only one "single" operation can run on the background thread pool at any given time effectively queueing the background task operations.
-->
共有バックグラウンド スレッド プールは、通常の部分と優先度の高い部分に分けられます。通常の優先度プールは、ほとんどの操作を対象としており、中程度から長時間実行される操作に適しています。優先度の高いプールは、本質的に計算であり、I/O操作を伴わない短期間の操作用に厳密に予約されています。特定のリクエストが短時間で実行されるのか長時間実行されるのかを確実に判断できない場合は、長時間と想定して、通常の優先度プールを使用してください。

タスクの優先度は BackgroundTask.Run() の最初の引数として渡される `ArcGIS.Core.Threading.Tasks.TaskPriority` パラメーターを介して指定できます。[TaskPriority](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29020.html) が指定されていない場合、デフォルトでは通常の優先度プールが使用されます。操作にスレッド アフィニティの懸念があり、一貫したバックグラウンド スレッドで実行する必要がある場合は、`TaskPriority.single` を使用できます。TaskPriority.single の使用はバックグラウンド タスク操作を効果的にキューイングするために常に 1 つの「単一」操作のみをバックグラウンド スレッド プールで実行できるという点で、`QueuedTask.Run` と同様のセマンティクスを持っています。

```cs
  Task t = BackgroundTask.Run(()=>
  {
    //Default is to run on the background normal priority pool
  });

  Task t2 = BackgroundTask.Run(ArcGIS.Core.Threading.Tasks.TaskPriority.high, ()=>
  {
    //Short duration operation being run on the background high priority pool
  });

  Task t3 = BackgroundTask.Run(ArcGIS.Core.Threading.Tasks.TaskPriority.single, ()=>
  {
    //Operation with thread affinity requirements being run sequentially on the 
    //background pool
  });
  
```

<!--
BackgroundTask.Run can optionally use a [ArcGIS.Core.Threading.Tasks.BackgroundProgressor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29022.html). The BackgroundProgressor differs from the ArcGIS.Desktop.Framework.Threading.Task.Progressor and derived classes in that BackgroundProgressor does **not** support a progress dialog.

Background operations should _never_ put the application into a modal state and so progress dialogs are not allowed. BackgroundProgressors cannot be created directly and instead are obtained from the associated source object, [BackgroundProgressorSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29033.html).
-->
BackgroundTask.Run は、オプションで [ArcGIS.Core.Threading.Tasks.BackgroundProgressor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29022.html) を使用できます。BackgroundProgressor は、ArcGIS.Desktop.Framework.Threading.Task.Progressor および派生クラスとは異なり、BackgroundProgressor は進行状況ダイアログをサポートしていません。

バックグラウンド操作によってアプリケーションがモーダル状態になることはないため、進行状況ダイアログは許可されません。 BackgroundProgressors は直接作成することはできず、代わりに関連するソース オブジェクト [BackgroundProgressorSource](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29033.html) から取得されます。

<!--
#### Locking Guidelines
-->
#### ロック ガイドライン

<!--
Here are a few basic recommendations for using locks safely.  This is not a definitive list and there are exceptions to some of these rules in very particular scenarios, but adherence will reduce the risk of problems such as GUI hangs, deadlocks, and crashes.

1.	Never make cross-thread blocking calls from inside a lock. This includes `Dispatcher.Invoke` methods.
2.	Never call any kind of function from inside a lock if you don’t have complete knowledge and control over what that function does. This includes publishing an event or invoking an abstract callback.  
3.	Locks should be placed as close to the resource they protect as possible, not in a method that calls a method, that calls another, that ultimately accesses the resource; it’s too easy to miss a code path where the lock is skipped.
4.	Operations within a lock should be short in duration and should not depend on another lock. Never enter a lock for an extended period of time as the UI might be waiting on that lock and you’ll hang the GUI as a result.  Consider fine grained locking, or chunked operations using block copies to handle longer processing times associated with a protected resource.
5.	Code should enter and leave a lock within the same function; i.e. never author a method that only enters or only leaves a lock, and relies on subsequent calls to yet another function to leave it.
6.	Locks need to be placed around both reads and writes on a protected resource.
7.	Use a lock guard, i.e. `lock(_lock){...}`, to ensure that locks are properly exited if an exception occurs while code is executing within a locked region. 
8.	Do not enter locks or make cross thread calls from the constructors/destructors of global or static objects.

Also be careful with what you do in `ObservableCollection<T>::CollectionChanged` events published from collections with an established binding lock (via `BindingOperations.EnableCollectionSynchronization(collection,_lock)` for instance). These events will actually be fired from _within_ the lock (refer to recommendation 2).  

-->

ロックを安全に使用するためのいくつかの基本的な推奨事項を次に示します。これは決定的なリストではなく、非常に特定のシナリオではこれらのルールの一部に例外がありますが、遵守することでGUIのハング、デッドロック、クラッシュなどの問題のリスクが軽減されます。

1.	ロック内からクロス スレッド ブロッキング呼び出しを行わないでください。これには `Dispatcher.Invoke` メソッドが含まれます。
2.	関数の機能に関する完全な知識と管理がない場合は、ロック内からいかなる種類の関数も呼び出さないでください。これには、イベントの公開または抽象コールバックの呼び出しが含まれます。
3.	ロックは、メソッドを呼び出すメソッド、別のメソッドを呼び出すメソッド、最終的にリソースにアクセスするメソッドではなく、保護するリソースのできるだけ近くに配置する必要があります。ロックがスキップされるコードパスを見逃すのは簡単です。
4.	ロック内の操作は、期間が短く、別のロックに依存しないようにする必要があります。UI がそのロックを待機している可能性があり、その結果 GUI がハングする可能性があるため、長時間ロックを入力しないでください。保護されたリソースに関連するより長い処理時間を処理するために、きめ細かいロック、またはブロック コピーを使用したチャンク操作を検討してください。
5.	コードは、同じ関数内でロックを開始および終了する必要があります。つまり、ロックに入るだけ、またはロックを離れるだけのメソッドを作成せず、さらに別の関数への後続の呼び出しに依存してロックを解除します。
6.	ロックは、保護されたリソースの読み取りと書き込みの両方の周囲に配置する必要があります。
7.	ロック ガードを使用して（つまり `lock(_lock){...}`）、コードがロックされた領域内で実行されているときに例外が発生した場合に、ロックが適切に終了するようにします。
8.	グローバル オブジェクトまたは静的オブジェクトのコンストラクタ/デストラクタからロックを入力したり、クロス スレッド呼び出しを行ったりしないでください。

また、バインディングロックが確立されたコレクションから公開された `ObservableCollection<T>::CollectionChanged`イベントで行うことにも注意してください（たとえば、`BindingOperations.EnableCollectionSynchronization(collection,_lock)`を介して）。これらのイベントは、実際にはロック内から発生します（推奨事項 2 を参照）。

<!--
#### Progress and cancellation
-->
#### Progress と Cancellation

<!--
Asynchronous methods may sometimes accept a Progressor argument, an object that is used by the caller to configure the progress dialog box and cancellation settings, and to coordinate communication between the caller and callee. Asynchronous methods that are not cancelable take a Progressor class, while cancelable methods take a CancelableProgressor class.  

Progressor objects follow the pattern established by Microsoft’s CancellationToken and cannot be created directly; instead, the developer must create a ProgressorSource or CancelableProgressorSource.  

The “source” objects allow you to configure how the progressor will handle progress without exposing these settings to external code, which might access the progressor. The ProgressorSource object exposes the following constructors: 
-->
非同期メソッドは、進行状況ダイアログ ボックスとキャンセル設定を構成し、呼び出し元と呼び出し先の間の通信を調整するために呼び出し元が使用するオブジェクトである Progressor 引数を受け入れる場合があります。キャンセルできない非同期メソッドは Progressor クラスを取り、キャンセル可能なメソッドは CancelableProgressor クラスを取ります。

Progressor オブジェクトは、MicrosoftのCancellationToken によって確立されたパターンに従い、直接作成することはできません。代わりに、開発者は ProgressorSource またはCancelableProgressorSource を作成する必要があります。

Source オブジェクトを使用すると、Progressor にアクセスする可能性のある外部コードにこれらの設定を公開することなく、Progressor が progress を処理する方法を構成できます。ProgressorSource オブジェクトは、次のコンストラクターを公開します。

```C#
  public ProgressorSource(Action<Progressor> callback)
  public ProgressorSource(ProgressDialog progDlg) 
  public ProgressorSource(string message, bool delayedShow = false)
```

<!--
The first override takes a delegate that will be called at regular intervals while the task is running. This option is appropriate when you want to provide specialized feedback during task execution.  

The second override takes a separately constructed progress dialog object. If not already shown, the progressor will automatically show this progress dialog box when the task starts executing and automatically hide it when the task completes. If the dialog box is already visible, the progressor will update the contents of the dialog box while running, and it will be the developer’s duty to hide the progress dialog box when appropriate. This option is appropriate when you want to manually control progress dialog box visibility, such as when you need to keep the progress dialog box up across several separate tasks.  

The third override will automatically create and show a progress dialog box when the task starts executing and hide it when the task completes. The delayedShow parameter controls whether the progress dialog box should show immediately or delay its appearance to allow quick tasks to complete and avoid appearing at all if unnecessary.  If the task is expected to execute quickly, set this parameter to true. If you expect the task to take more than a second or two to complete, set delayedShow to false so that the progress dialog box appears immediately to convey a more responsive feel.  

CancelableProgressors require an additional argument that specifies what the cancel message should say. The cancel message will appear as soon as the user clicks the Cancel button on the dialog box.  
-->
最初のオーバーライドは、タスクの実行中に定期的に呼び出されるデリゲートを取ります。このオプションは、タスクの実行中に特殊なフィードバックを提供する場合に適しています。

2 番目のオーバーライドは、個別に作成された進行状況ダイアログ オブジェクトを取ります。まだ表示されていない場合、Progressor は、タスクの実行開始時にこの進行状況ダイアログボックスを自動的に表示し、タスクの完了時に自動的に非表示にします。ダイアログ ボックスがすでに表示されている場合、Progressor は実行中にダイアログ ボックスの内容を更新し、必要に応じてプログレス ダイアログ ボックスを非表示にするのは開発者の義務です。このオプションは、進行状況ダイアログ ボックスを複数の個別のタスクにわたって維持する必要がある場合など、進行状況ダイアログ ボックスの表示を手動で制御する場合に適しています。

3 番目のオーバーライドは、タスクの実行開始時に進行状況ダイアログ ボックスを自動的に作成して表示し、タスクの完了時に非表示にします。delaydShow パラメーターは、進行状況ダイアログ ボックスをすぐに表示するか、表示を遅らせるかを制御して、迅速なタスクを完了し、不要な場合はまったく表示されないようにします。タスクが迅速に実行されることが予想される場合は、このパラメーターをtrueに設定します。タスクが完了するまでに1〜2秒以上かかると予想される場合は、delayedShow を false に設定して、進行状況ダイアログ ボックスがすぐに表示され、より応答性の高い感覚を伝えます。

CancelableProgressors には、キャンセル メッセージの内容を指定する追加の引数が必要です。ユーザーがダイアログ ボックスのキャンセル ボタンをクリックするとすぐにキャンセル メッセージが表示されます。

```C#
  public CancelableProgressorSource(Action<CancelableProgressor> callback);
  public CancelableProgressorSource(ProgressDialog progDlg);
  public CancelableProgressorSource(string message, string cancelMessage, 
             bool delayedShow = false);
```

<!--
#### Example Method Implementation Using Cancellation  
-->
#### Cancellation を使用したメソッド実装の例

<!--
The specialized CancelableProgressor exposes a CancellationToken property that can be used to communicate cancellation. Within the method’s implementation, code running in loops should check the IsCancellationRequested property and exit the method by throwing an OperationCanceledException (which acknowledges the request for cancellation) as demonstrated below:    
-->
特殊な CancelableProgressor は、キャンセルの通知に使用できる CancellationToken プロパティを公開します。メソッドの実装内で、ループで実行されているコードは、IsCancellationRequested プロパティを確認し、以下に示すように、OperationCanceledException（キャンセルの要求を確認する）をスローしてメソッドを終了する必要があります。

```C#
  public Task<long> CalcFactorialAsync(int x, CancelableProgressor progressor)
  {
    return QueuedTask.Run<long>(() =>
    {
      long result = 1;
  
      for (int i = 1; i < x; ++i)
      {
        if (progressor.CancellationToken.IsCancellationRequested)
          throw new OperationCanceledException();
  
        result *= i;
      }
  
      return result;
    });
  }
```

<!--
#### Using the Integrated Progress Dialog within Asynchronous Methods  
-->  
#### 非同期メソッド内での統合された進行状況ダイアログの使用

<!--
If the Progressor has been configured to show progress, the running task can update what information is displayed on the progress dialog box using the progressor (both Progressor and CancelableProgressor support progress dialogs):  
--> 
Progressor が進行状況を表示するように構成されている場合、実行中のタスクは、Progressor を使用して進行状況ダイアログ ボックスに表示される情報を更新できます（Progressor と CancelableProgressor の両方が進行状況ダイアログをサポートします）。

```C#
  public Task<long> CalcFactorialAsync(int x, Progressor progressor)
  {
    return QueuedTask.Run<long>(() =>
    {
      long result = 1;
  
      for (int i = 1; i < x; ++i)
      {
        progressor.Message = string.Format("Working on step:{0}", i);
  
        result *= i;
      }
  
      return result;
    }, progressor);
  }
```
 
<!--
#### Common complications
--> 
#### よくある問題

<!--
**Constant state assumptions**
--> 
**一定なステートの想定**

<!--
Consider the following example authored by an add-in developer. This call is invoked from the GUI thread, and the intent here is to delete the specified layer from the active view’s map.  
-->
アドイン開発者によって作成された次の例について考えてみます。この呼び出しは GUI スレッドから呼び出されます。ここでの目的は、アクティブなビューのマップから指定されたレイヤーを削除することです。

```C#
  private Task DeleteSelectedLayerAsync(Layer layer)
  {
    return QueuedTask.Run(() =>
    {
        MapView.Active.Map.RemoveLayer(layer);
    });
  }
```

<!--
Though straightforward in appearance, this function will occasionally result in an exception when put into use within the application. The mistake here was to assume that the state of the system remains static across threads. Previously queued operations may be running, and these need to complete before another operation can start executing. During that time, the state of the application may change due to user interaction or the result of operations still running. In this case, the active view may have become a table before the lambda actually started executing, in which case, the map will be null resulting in an exception. The safe approach is to avoid “chaining” calls on member variables or variables passed between threads; use local variables as a snapshot of the application state when the method was called since they won’t change out from under you.  
--> 
見た目は単純ですが、この関数をアプリケーション内で使用すると、例外が発生する場合があります。ここでの間違いは、システムのステートがスレッド間で静的なままであると想定することでした。以前にキューに入れられた操作が実行されている可能性があり、別の操作の実行を開始する前にこれらを完了する必要があります。その間、ユーザーの操作や実行中の操作の結果により、アプリケーションのステートが変化する場合があります。この場合、ラムダが実際に実行を開始する前にアクティブなビューがテーブルになっている可能性があります。その場合、マップは null になり、例外が発生します。安全なアプローチは、メンバー変数またはスレッド間で渡される変数に対する「チェーン」呼び出しを回避することです。

```C#
  private Task DeleteSelectedLayerAsync(Layer layer)
  {
    // Take a “snapshot” of the map on the active view.
    Map m = MapView.Active.Map;
    return QueuedTask.Run(() =>
    {
        m.RemoveLayer(layer);
    });
  }
```

<!--
Programmers in a multithreaded environment should also code defensively. Consider a task that alters how a particular layer is symbolized. If such a task ends up queued *behind* another task that happens to remove this same layer from the map, the second operation is logically invalidated by the first. To handle this properly, the second task should be coded to display a warning, or abort the operation silently when it learns that the layer was deleted.  
--> 
マルチスレッド環境のプログラマーも、防御的にコーディングする必要があります。特定のレイヤーのシンボル化方法を変更するタスクについて考えてみます。そのようなタスクが、マップからこの同じレイヤーを削除する別のタスクの後ろにキューに入れられた場合、2 番目の操作は最初の操作によって論理的に無効になります。これを適切に処理するには、警告を表示するように 2 番目のタスクをコーディングするか、レイヤーが削除されたことを認識したときに操作をサイレントに中止する必要があります。


<!--
**Thread safe data binding with WPF**
-->
**WPF を使用したスレッドセーフなデータ バインディング**

<!--
By default, WPF data bound collections must be modified on the thread where the bound WPF control was created. This limitation becomes a problem when you want to fill the collection from a worker thread to produce a nice experience. For example, a search result list should be gradually filled as more matches are found, without forcing the user to wait until the whole search is complete.  

To get around this limitation, WPF provides a static BindingOperations class that lets you establish an association between a lock and a collection (e.g., ObservableCollection\<T>). This association allows bound collections to be updated from threads outside the main GUI thread, in a coordinated manner without generating the usual exception.  
-->
既定では、WPF データ バインド コレクションは、バインドされた WPF コントロールが作成されたスレッドで変更する必要があります。この制限は、ワーカー スレッドからコレクションを埋めて、優れたエクスペリエンスを生成する場合に問題になります。たとえば、検索結果リストは、検索全体が完了するまでユーザーを待たせることなく、一致するものが見つかるにつれて徐々に埋められる必要があります。

この制限を回避するために、WPF は、ロックとコレクション（ObservableCollection\<T> など）の間の関連付けを確立できる静的な BindingOperations クラスを提供します。この関連付けにより、バインドされたコレクションを、通常の例外を生成することなく、調整された方法でメイン GUI スレッドの外部のスレッドから更新できます。

```C#
  BindingOperations.EnableCollectionSynchronization(Items, _lockObj); 
```

<!--
In the example above, the _lockObj member variable—of type Object—is typically instantiated when the containing class is created and will serve as the coordinating lock. Once EnableCollectionSynchronization is called, WPF will enter the specified lock whenever reading from or writing to the bound collection. As the owner of the collection, you are likewise obligated to enter the lock when reading from or writing to the collection.    

ReadOnlyObservableCollection wrappers are commonly used to enforce read-only semantics on observable collection properties. To properly set up the multithreaded synchronization, you’ll need to call EnableCollectionSynchronization on the wrapper instead of the collection itself, since it’s the wrapper that WPF will actually be binding to.   
-->
上記の例では、オブジェクト型の _lockObj メンバー変数は、通常、包含クラスが作成されたときにインスタンス化され、調整ロックとして機能します。EnableCollectionSynchronization が呼び出されると、バインドされたコレクションの読み取りまたは書き込みを行うたびに、WPF は指定されたロックに入ります。コレクションの所有者は、コレクションの読み取りまたは書き込み時に同様にロックを入力する義務があります。

ReadOnlyObservableCollection ラッパーは、通常、監視可能なコレクションプロパティに読み取り専用のセマンティクスを適用するために使用されます。マルチスレッド同期を適切に設定するには、コレクション自体ではなく、ラッパーで EnableCollectionSynchronization を呼び出す必要があります。これは、WPF が実際にバインドするラッパーであるためです。
```C#
  internal class HelloWorld
  {
    private ObservableCollection<string> _items = new ObservableCollection<string>();
    private ReadOnlyObservableCollection<string> _itemsRO;
    private Object _lockObj = new Object();
    internal HelloWorld()
    {
      _itemsRO = new ReadOnlyObservableCollection<string>(_items);
      BindingOperations.EnableCollectionSynchronization(_itemsRO, _lockObj);
    }
  // The public property used for binding 
  public ReadOnlyObservableCollection<string> Items { get { return _itemsRO; } }

  //Within the worker function below, the lock is entered before altering the collection:
  public void FillCollectionAsync()
  {
    QueuedTask.Run(() =>
    {
      // Reads and Writes should be made from within the lock
      lock (_lockObj)
      {
         _items.Add( GetData() );
      }
    });
  }
```

<!--
**“Live” objects as properties**
-->
**プロパティとしてのライブオブジェクト**

<!--
Care should be taken when exposing objects—especially collections—as public properties if the collection is likely to change on a separate thread. If someone gets and holds such a property and later starts enumerating through it thread A, an exception may be generated if your own code modifies the collection on thread B since there is no lock to collaborate with. Handing out read-only snapshots of the collection is safer.  
-->
コレクションが別のスレッドで変更される可能性がある場合は、オブジェクト（特にコレクション）をパブリック プロパティとして公開する場合は注意が必要です。誰かがそのようなプロパティを取得して保持し、後でスレッド A を介して列挙を開始した場合、コラボレーションするロックがないため、独自のコードがスレッド B のコレクションを変更すると、例外が生成される可能性があります。コレクションの読み取り専用スナップショットを配布する方が安全です。

<!--
**Invoking code on the GUI thread**
-->
**GUI スレッドでコードを呼び出す**

<!--
There are occasionally instances where, while your code is running along on a worker thread, you encounter a situation where you need to ask for input from the user before proceeding. You should not try to present a dialog directly from the worker thread as windows have thread affinity. A window or dialog created on the worker thread will not connect to the GUI thread’s input queue and will not honor the z-order and focus policy set by the GUI thread. In general, you can execute code on the GUI thread from a worker thread using the application’s dispatcher object.   

This can be done synchronously.
-->
コードがワーカースレッドで実行されているときに、続行する前にユーザーに入力を求める必要がある状況が発生する場合があります。ウィンドウにはスレッド アフィニティがあるため、ワーカー スレッドから直接ダイアログを表示しようとしないでください。ワーカー スレッドで作成されたウィンドウまたはダイアログは、GUI スレッドの入力キューに接続せず、GUI スレッドによって設定された Z オーダーおよびフォーカス ポリシーを尊重しません。一般に、アプリケーションのディスパッチャー オブジェクトを使用して、ワーカー スレッドから GUI スレッドでコードを実行できます。

これは同期的に実行できます。
```C#
  FrameworkApplication.Current.Dispatcher.Invoke(()=>
  {
    // Do something on the GUI thread
    System.Windows.MessageBox.Show("Ready!");
  });
```
<!--
Or asynchronously:
-->
または非同期的に実行できます。
```cs
  FrameworkApplication.Current.Dispatcher.BeginInvoke(()=>
  {
    // Do something on the GUI thread
    System.Windows.MessageBox.Show("Ready!");
  });
```

<!--
Developers should try to collect needed information from the user on the GUI thread before executing work so that you don’t have to use this trick. Blocking calls made between threads risk deadlocks and hold up operations running on the worker thread.   
-->
開発者は、このトリックを使用する必要がないように、作業を実行する前に GUI スレッドでユーザーから必要な情報を収集するようにしてください。スレッド間で行われた呼び出しをブロックすると、デッドロックが発生し、ワーカー スレッドで実行されている操作が停止するリスクがあります。

<!--
**Asynchronous exception handling**
-->
**非同期例外処理**

<!--
Like synchronous functions, asynchronous functions can throw exceptions. This introduces an interesting problem since the caller provides the try/catch on one thread, and the exception is thrown on another. In addition, the calling frame isn’t usually still on the stack when the exception is thrown.   

However, .NET allows you to use async/await with try/catch so that if an exception is thrown by the code executing within the task, you’ll be able to catch back where the asynchronous function was called. Note that the asynchronous function must return Task or Task\<T> for asynchronous exceptions to be properly conveyed (not void).   
-->
同期関数と同様に、非同期関数は例外をスローできます。呼び出し元が1つのスレッドで try/catch を提供し、別のスレッドで例外がスローされるため、これは興味深い問題を引き起こします。さらに、例外がスローされたとき、呼び出し元のフレームは通常、まだスタック上にありません。

ただし、.NET では、try/catch で async/await を使用できるため、タスク内で実行されているコードによって例外がスローされた場合に、非同期関数が呼び出された場所をキャッチ バックできます。非同期例外が適切に伝達されるためには、非同期関数が Task または Task\<T> を返す必要があることに注意してください（void ではなく）。
```C#
  try
  {
    var result = await PrintMapAsync();
  }
  catch (Exception e)
  {
    // handle exception.
  }
```

<!--
If an exception is thrown from the worker and you didn’t provide a try/catch around where you awaited the call, the .NET runtime will plug the exception—as an inner exception—into a UnobservedException.

Unobserved exceptions usually show up only when the exception object is collected by .NET’s garbage collection thread, nowhere near where the exception actually occurred. If you get one of these, examine the inner exception to obtain the faulting call stack. In VisualStudio’s watch window, you can use the $exception pseudo variable to examine the current exception object.  
-->
ワーカーから例外がスローされ、呼び出しを待機した場所で try/catch を指定しなかった場合、.NET ランタイムは例外を（内部例外として）UnobservedException にプラグインします。

監視されない例外は通常、例外オブジェクトが.NET のガベージ コレクション スレッドによって収集された場合にのみ表示され、例外が実際に発生した場所の近くにはありません。これらのいずれかを取得した場合は、内部例外を調べて、障害のあるコールスタックを取得します。VisualStudio の監視ウィンドウで、$exception 疑似変数を使用して、現在の例外オブジェクトを調べることができます。

<!--
**Freezable Objects**
-->
**Freezable オブジェクト**

<!--
WPF defines a pattern where certain kinds of objects can be “frozen.”  Once an object is frozen, changes cannot be made to the object without generating an exception.  Freezing objects can improve performance in some situations, and it also lets you share the object between threads (see thread affinity).  For example, if a BitmapImage is created on a worker thread, you cannot later use it on the GUI thread unless you freeze it first.  

Consider a common case where databinding is used in conjunction with images that have been generated on a worker thread.  The example class VM below, is exposes a property called **Img**:
-->
WPF は、特定の種類のオブジェクトを「凍結」できるパターンを定義します。オブジェクトが凍結すると、例外を生成せずにオブジェクトに変更を加えることはできません。オブジェクトを凍結すると、状況によってはパフォーマンスが向上する可能性があります。また、スレッド間でオブジェクトを共有することもできます（スレッド アフィニティを参照）。たとえば、BitmapImage がワーカー スレッドで作成された場合、最初に凍結しない限り、後で GUI スレッドで使用することはできません。

データ バインディングがワーカー スレッドで生成された画像と組み合わせて使用​​される一般的なケースを考えてみましょう。以下のクラス VM の例は、**Img** というプロパティを公開しています。
```c#
  public class VM : INotifyPropertyChanged
  {
    public BitmapImage Img { get { return _image; } }
    ...
  }

```

<!--
This property returns an instance of BitmapImage (a Freezable object) which is then databound to a button in XAML:
-->
このプロパティは、BitmapImage（Freezable オブジェクト）のインスタンスを返します。このインスタンスは、XAML のボタンにデータ バインドされます。

```xml
  <Button>
    <Image Source="{Binding Img}"></Image>
  </Button>
```

<!--
The underlying bitmap is periodically updated on the worker thread as follows; note that the bitmap will be created on the worker thread:
-->
基になる bitmap は、次のようにワーカー スレッドで定期的に更新されます。bitmap はワーカー スレッドで作成されることに注意してください。

```c#
  public Task Refresh()
  {
    return QueuedTask.Run(()=>
    {
      var uri = GenerateThumbnail();
      Img = new BitmapImage(uri);
    });
  }

```

<!--
In the process of rendering the user interface, WPF will attempt to access the bitmap property from the GUI thread… but this will result in an exception because the Bitmap is still unfrozen and thus anchored to its parent worker thread.  This issue can be resolved by simply Freezing the Bitmap after updating it.
-->
ユーザー インターフェイスをレンダリングするプロセスで、WPF は GUI スレッドから bitmap プロパティにアクセスしようとしますが、bitmap はまだ凍結されておらず、親ワーカースレッドに固定されているため、例外が発生します。この問題は、bitmap を更新した後に凍結するだけで解決できます。

```c#
  var uri = GenerateThumbnail();
  Img = new BitmapImage(uri);
  Img.Freeze();
```

<!--
Note: not all classes that inherit from System.Windows.Freezable can be frozen.  Use the CanFreeze property to verify.
-->
注：System.Windows.Freezable から継承するすべてのクラスを凍結できるわけではありません。CanFreeze プロパティを使用して確認します。

<!--
#### Further reading
-->
#### 参考文献

[Task Asynchronous Pattern - MSDN](https://msdn.microsoft.com/en-us/library/hh873175%28v=vs.110%29.aspx "Task Asynchronous Pattern - MSDN")

[Best practices in Asynchronous Programming – Stephen Cleary](https://msdn.microsoft.com/en-us/magazine/jj991977.aspx "Best practices in Asynchronous Programming – Stephen Cleary")

[The MVVM design pattern - MSDN](https://msdn.microsoft.com/en-us/library/hh848246.aspx)


<!--
## Inter-application messaging

The broadcast message API, provided by the Pro framework, allows message strings to be sent between running Pro instances on the same machine. The broadcast message API uses a publish/subscribe pattern.  Messages are transmitted across channels which establish a simple context for message passing.  Clients that are interested in receiving notifications of a particular type listen to the channel that interested parties have agreed on for the particular kind of event. 

Messages consist of a channel, a message ID (user defined integer), and a message string. Subscribers will only receive messages associated with the channel (or channels) they have subscribed to. Developers define their own channels. 

![Broadcast2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/broadcast2.png "Broadcast channel") 

Messages are broadcast asynchronously, and can be both published and subscribed from any thread within the Pro process.  The process that publishes a message will not receive that same message (only other processes that are subscribed to the channel).  You cannot return information from Publish, but a subscriber can reply with its own message to accomplish two way, asynchronous communication.  

### Publishing

Publishing is accomplished using the static `ArcGIS.Desktop.Framework.Utilities.Broadcast` class, [topic16039.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16039.html), and its [Publish](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16044.html) method.

Publishers must define their own unique channel identifier. This can be done by using a Guid or a pre-determined string identifier (whichever is preferred). Subscribers will use this same identifier to receive messages from the channel. Publishing is accomplished by specifying the channel along with the message ID and message string via the `Broadcast.Publish()` method. 

```cs

//Define the channel
Guid module1_channel = typeof(Module1).GUID;

// Send a message to all processes listening to module1_channel
Broadcast.Publish(module1_channel, 101, "Hello There!"); 

```

### Subscribing

Subscription is accomplished using the static `Broadcast.Subscribe` method, [topic16045.html](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic16045.html).

The subscriber passes the channel id to which it will be subscribed along with a lambda to be called when a message is received on the matching channel.  The meaning of the integer and message arguments are entirely up to the implementor who defined the channel. Here is a complete implementation of publish and subscribe

```cs
using ArcGIS.Desktop.Framework.Utilities;

Guid module1_channel = typeof(Module1).GUID;//some arbitrary unique identifier

// Send a message to all processes listening to module1_channel
Broadcast.Publish(module1_channel, 101, "Hello There!"); 
...

//This will be received when the Add-in is in another process
Broadcast.Subscribe(module1_channel, (int msgID, string message) =>
{
  // Respond to message here.
});
```

The Subscribe method returns an integer cookie which can be used later to unsubscribe (same as with the subscription pattern for Pro composite events).  All subscriptions are automatically terminated for a particular process when it is shutdown, so it isn’t necessary to unsubscribe unless you do not want your subscription to last for the life of a given Pro process.

Broadcast messages come from a separate process, so a subscription lambda can be called at an inconvenient time such as when a modal dialog is open, or while the receiving application is in the busy state. It is the responsibility of the subscriber to handle these situations correctly especially if the subscription lambda requires user interaction (eg acknowledging a message box or other prompt).

In this example, the subscriber checks to see if the application is busy or if the current thread it is being executed on is busy with a modal dialog. It the subscriber is busy, it pops a notification in the notification dock pane. If it is not busy, it pops a message box directly.

```cs
  using ArcGIS.Desktop.Framework.Utilities;
  using ArcGIS.Desktop.Internal.Framework;
  ...

  private Guid _module1_channel = typeof(Module1).GUID;
  private ulong _token = 0;
  private static readonly object _lock = new object();

  //Custom wrapper around Broadcast.Publish
  public void PublishMessage(string message, NotificationType importance = NotificationType.Confirmation) {
     Broadcast.Publish(_module1_channel, (int)importance, message);
  }

  //Custom delegate for the Notification Item used when the app is busy
  public delegate void MyCustomDelegate(string text, string caption, string id);
  private MyCustomDelegate _delegate = new MyCustomDelegate(ShowMessage);
  private static int _count = 1;

  //Start listening is executed from a button click, initialize event, some project 
  //event, etc...
  public void StartListening() {
    lock(_lock) {
      if (_token == 0) {
        //Subscribe to the channel
         _token = Broadcast.Subscribe(_module1_channel, (importance, message) => {

         //this is our subscribe lambda
         NotificationType msgType = (NotificationType)importance;
         string caption = $"{this.Caption} Sample";
         string text = $"{msgType}: {message}";

         //deal with situation when the application is busy
         //or user is interacting with modal dialog.
         if (ArcGIS.Desktop.Framework.FrameworkApplication.IsBusy || 
                System.Windows.Interop.ComponentDispatcher.IsThreadModal) {

           //We'll show the message in the Notification dockpane. User can
           //acknowledge it there
           var id = $"Module1_Item{_count++}";
           var ni = new NotificationItem(id, false, caption,
                          msgType, message,
                          _delegate, new object[] { text, caption, id});
           NotificationManager.AddNotification(ni);
         }
         else {
           //We're not busy - just pop it
           MessageBox.Show(text, caption);
         }
       });
     }
   }     
 }
 ...

  //Elsewhere - this is the Notification Item callback
  private static void ShowMessage(string text, string caption, string id) {
     MessageBox.Show(text, caption);
     //Remove the notification once the user has clicked on it
     NotificationManager.RemoveNotification(id);
  }
```

-->

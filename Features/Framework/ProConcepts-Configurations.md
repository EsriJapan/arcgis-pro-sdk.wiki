<!--
## About Configurations
-->
## 構成管理について

<!--
An ArcGIS Pro configuration is similar to add-ins but offers additional ways to extend the application. It can help you design a version of ArcGIS Pro that more closely reflects your organization’s brand and workflows.
-->
ArcGIS Pro 構成管理はアドインに似ていますが、アプリケーションを拡張するための追加の方法を提供します。これにより、組織のブランドやワークフローをより厳密に反映したバージョンの ArcGIS Pro を設計するのに役立ちます。

```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8  
IDE:           Visual Studio 2026, Visual Studio Code
 ```

<!--
**In this topic**
-->
**トピック**

<!--
* [Overview](#overview)
* [Structure](#structure)
* [Compilation](#compilation)
* [Runtime](#runtime)
* [Installation](#installation)
* [DAML Schema](#daml-schema)
  * [Configuration Element](#configuration-element)
  * [Configuration Child Elements](#configuration-child-elements)
    * [ConfigurationManager Element](#configurationmanager-element)
    * [Addins Element](#addins-element)
      * [AddIns Child Elements](#addins-child-elements)
* [Configuration Manager](#configuration-manager)
  * [Configuration Callbacks](#configuration-callbacks)
      * [Pre-initializing](#pre-initializing)
        * [OnShowSplashScreen](#onshowsplashscreen)
        * [RuntimeDamlFile](#runtimedamlfile)
      * [Initializing](#initializing)
        * [OnApplicationInitializing](#onapplicationinitializing)
        * [OnCreateDaml](#oncreatedaml)
        * [ApplicationName](#applicationname)
        * [OnUpdateDatabase](#onupdatedatabase)
        * [Icon](#icon)
        * [OnValidateLicense](#onvalidatelicense)
        * [TitleBarText](#titlebartext)
        * [OnShowStartPage](#onshowstartpage)
        * [Options Reset](#options-reset)
      * [Ready](#ready)
        * [OnApplicationReady](#onapplicationready)
        * [OnCreateQuickAccessToolbar](#oncreatequickaccesstoolbar)
        * [OnShowAboutPage](#onshowaboutpage)
        * [OnCanExecuteCommand](#oncanexecutecommand)
        * [OnExecuteCommand](#onexecutecommand)
  * [Subscribing to Application Events](#subscribing-to-application-events)


-->
* [概要](#概要)
* [構造](#構造)
* [コンパイル](#コンパイル)
* [実行時](#実行時)
* [インストール](#インストール)
* [DAML スキーマ](#daml-スキーマ)
  * [Configuration 要素](#Configuration-要素)
  * [Configuration の子要素](#Configuration-の子要素)
    * [ConfigurationManager 要素](#configurationmanager-要素)
    * [Addins 要素](#addins-要素)
      * [AddIns の子要素](#addins-child-elements)
* [Configuration Manager](#configuration-manager)
  * [構成管理のコールバック](#構成管理のコールバック)
      * [初期化前](#初期化前)
        * [OnShowSplashScreen](#onshowsplashscreen)
        * [RuntimeDamlFile](#runtimedamlfile)
      * [初期化](#初期化)
        * [OnApplicationInitializing](#onapplicationinitializing)
        * [OnCreateDaml](#oncreatedaml)
        * [ApplicationName](#applicationname)
        * [OnUpdateDatabase](#onupdatedatabase)
        * [Icon](#icon)
        * [OnValidateLicense](#onvalidatelicense)
        * [OnShowStartPage](#onshowstartpage)
        * [オプションのリセット](#オプションのリセット)
      * [Ready](#ready-state)
        * [OnApplicationReady](#onapplicationready)
        * [OnCreateQuickAccessToolbar](#oncreatequickaccesstoolbar)
        * [OnShowAboutPage](#onshowaboutpage)
        * [OnCanExecuteCommand](#oncanexecutecommand)
        * [OnExecuteCommand](#onexecutecommand)
  * [アプリケーションイベント登録](#アプリケーションイベント登録)


<!--
## Overview
-->
## 概要

<!--
Managed Configurations are a higher-level of customization than an Add-in. Whereas the customizations of an Add-in are primarily restricted to ArcGIS Pro UI enhancements, configuration customizations can go much deeper. Configurations can raise the add-in security level and add non-admin specified well-known folders. Configurations can provide more extensive customizations than Add-ins as well as runtime modifications to the DAML - perhaps based on logged on user role. 
-->
構成管理ではアドインよりも高レベルでのカスタマイズが可能です。アドインのカスタマイズは、主に ArcGIS Pro の UI の拡張に限定されますが、構成管理のカスタマイズはより詳細に行うことができます。構成管理により、アドインのセキュリティレベルを上げ、管理者以外が指定した既知のフォルダーを追加することができます。構成管理は、アドインよりも広範囲なカスタマイズが可能であり、DAML 実行時の変更（ログインしたユーザーの役割に基づく）も提供します。

<!--
Only one configuration (i.e. solution) can be run per session of ArcGIS Pro though multiple configurations can be installed to an individual machine. This is different from add-ins where multiple add-ins can be both installed **_and_** loaded per session.
-->
個々のマシンに複数の構成管理をインストールすることはできますが、ArcGIS Pro のセッションごとに実行できる構成管理 (つまりソリューション) は 1 つのみです。これは、セッションごとに複数のアドインをインストールおよびロードできるアドインとは異なります。

<!--
Some of the key things you can do with configurations include:
-->
構成管理でできることには次のようなものがあります。
<!--
*	Make a custom splash screen and a custom start page
-->
*	カスタムスプラッシュスクリーンとカスタムスタートページの作成
<!--
*	Change the application icon, application name, and title bar text
-->
*	アプリケーション アイコン、名前、タイトルバーテキストの変更
<!--
*	Rearrange or remove infrequently-used controls; insert new controls
-->
* 使用頻度の低いコントロールの再配置や削除、新しいコントロールの挿入
<!--
*	Inject logic during startup to check licensing or alter the user interface depending on user roles
-->
*	起動時にロジックを挿入し、ユーザーの役割に応じてライセンスチェックやユーザーインターフェースの変更を行う
<!--
*	Control which add-ins load
-->
* アドインの読み込みを制御する
<!--
*	Filter commands (command notification and the option to disable them ).
-->
*	フィルターコマンド (コマンドの通知とそれを無効にするオプション)

<!--
A configuration can also expose new functionality like modules, buttons, and dock panes, exactly like an add-in.
-->
構成管理は、アドインと同様に、モジュール、ボタン、ドックペインなどの新しい機能を公開することもできます。

<!--
## Structure
-->
## 構造

<!--
A configuration is a zip archive file with extension .proConfigX and an internal structure identical to an add-in. It (and an add-in) is composed of a number of parts including: 
-->
構成管理ファイルは zip アーカイブファイルで、拡張子は .proConfigX、内部構造はアドインと同じです。構成管理 (およびアドイン) は、次のようないくつかの部分で構成されます。

 <!--
 * A DAML (Desktop Architecture Markup Language) file that describes the configuration as well as its customizations
 -->
 * 構成管理とそのカスタマイズ内容を記述した DAML (Desktop Architecture Markup Language) ファイル

<!--
 * Compiled code (for the configuration manager and its associated module)
-->
 * コンパイルされたコード (コンフィグレーション・マネージャーとその関連モジュール用)
<!--
 * Images
-->
 * 画像
<!-- 
 * Resources
-->
 * リソース
<!-- 
 * Any 3rd party assemblies
 -->
* サードパーティのアセンブリ

<!--
## Compilation
-->
## コンパイル

<!--
The ArcGIS Pro SDK Managed Configuration project template generates a configuration project including DAML and configuration manger and module class files. Build the project to generate the configuration archive file (eg ProConfiguration1.proConfigX) and install it to the default well-known folder (`C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`). For the most part, a configuration's DAML is authored using the same set of ArcGIS Pro SDK item templates used for Add-ins (for instance to add a button, map tool, dockpane, etc. to the configuration).
-->
ArcGIS Pro 構成管理プロジェクト テンプレートは、DAML、構成管理およびモジュール クラス ファイルを含む構成管理プロジェクトを生成します。プロジェクトをビルドして構成管理アーカイブファイル (例：ProConfiguration1.proConfigX) を生成し、デフォルトの既知のフォルダ (C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations) にインストールします。ほとんどの場合、構成管理の DAML は、アドインに使用される ArcGIS Pro SDK アイテム テンプレートと同じセットを使用して作成されます (たとえば、ボタン、マップ ツール、ドックパネルなどを構成管理に追加する場合など)。

![ManagedConfiguration](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration1.png "Managed Configuration project template")

<!--
## Runtime
-->
## 実行時

<!--
Configurations are singletons. Although any number of configurations can be installed on a single system, **only one configuration can ever be active**. A configuration is activated by specifying it on the ArcGISPro.exe command line with the /config:{Configuration_name} command-line option. For example: `C:\ArcGIS\bin\ArcGISPro.exe /config:Acme` will start ArcGISPro with the Acme.proConfigX configuration active. 
-->
構成管理はシングルトンです。1 つのシステムにはいくつでも構成管理をインストールすることができますが、アクティブにできる構成管理は1つだけです。構成管理は、ArcGISPro.exe のコマンド ラインで /config:{構成管理名} コマンド ライン オプションを使用して指定することでアクティブになります。例：C:\ArcGIS\bin\ArcGISPro.exe /config:Acme とすると Acme.proConfigX の設定を有効にして ArcGISPro を起動します。

<!--
Typically, you create a desktop short-cut per configuration you wish to run. Each shortcut contains the relevant /config:{Configuration_name} argument to make launching the different configurations trivial; this also allows you to easily jump between different configurations and the default application simply by starting Pro with a different desktop shortcut.
-->
通常、実行する構成管理ごとにデスクトップのショートカットを作成します。各ショートカットには、さまざまな構成管理の起動を簡単にするための関連する/config:{Configuration_name} 引数が含まれています。これにより、異なるデスクトップのショートカットで Pro を起動するだけで、異なる構成管理とデフォルトのアプリケーションを簡単に切り替えることができます。

<!--
A configuration can also be specified in the registry. When the registry is used, the configuration named in the registry is _always_ run for every session of Pro. The registry overrides any configuration specified on the command line. Consult [ArcGIS Pro Registry Keys, ConfigurationName](ArcGIS-Pro-Registry-Keys#configurationname) and [ArcGIS Pro Registry Keys, Configuration Folders](ArcGIS-Pro-Registry-Keys#configuration-folders)  for more details.
-->
構成管理は、レジストリで指定することもできます。レジストリを使用すると、Pro のすべてのセッションでレジストリに指定された構成管理が常に実行されます。レジストリは、コマンドラインで指定された構成管理を上書きします。詳細は、[ArcGIS Pro Registry Keys, ConfigurationName](ArcGIS-Pro-Registry-Keys#configurationname) および [ArcGIS Pro Registry Keys, Configuration Folders](ArcGIS-Pro-Registry-Keys#configuration-folders) を参照してください。

<!--
## Installation
-->
## インストール

<!--
Configurations use the same installation pattern as add-ins. Double-click the .proConfigX file to run "RegisterAddin.exe". "RegisterAddin.exe" validates the configuration and copies it to the configurations' well-known folder: `C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`. Users are given an opportunity to review the author, description, version, and digital signature information of the configuration before proceeding. If a configuration has the same name as an existing configuration installed to the same folder (default folder or well-known folder), the existing configuration will be overwritten.
-->
構成管理は、アドインと同じインストールパターンです。.proConfigX ファイルをダブルクリックして "RegisterAddin.exe" を実行します。"RegisterAddin.exe" は、構成管理を検証し、構成管理が保存されているフォルダにコピーします。C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations.ユーザーは、先に進める前に、構成管理の作成者、説明、バージョン、デジタル署名の情報を確認する機会が与えられます。同じフォルダー (デフォルトフォルダーまたは既存のフォルダー) にインストールされている既存の構成管理と同じ名前の構成管理がある場合、既存の構成管理が上書きされます。


![configuration-install.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-install.png "Configuration Installation Utility")

<!--
## DAML Schema
-->
## DAML スキーマ

<!--
Configurations are declared in Config.daml within a `<Configuration ...></Configuration>` section specified as a child of the root `<ArcGIS ...></ArcGIS>` element.
-->
構成管理は Config.daml の中で、ルートの<ArcGIS ...></ArcGIS>要素の子として指定された<Configuration ...></Configuration>セクションの中で宣言されます。

```xml
<ArcGIS defaultAssembly="ProConfiguration1.dll"
        defaultNamespace="ProConfiguration1"
        xmlns="http://schemas.esri.com/DADF/Registry"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://schemas.esri.com/DADF/Registry file:///C:/arcgis/bin/ArcGIS.Desktop.Framework.xsd">

  <AddInInfo ...>
    ...
  </AddInInfo>

  <Configuration blockAddInTab="true" blockCustomizeDialog="false" blockPerfMeter="true" 
                                   checkForUpdatesAtStartup="false">
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns securityLevel="1">
      <AdditionalWellKnownFolder>\\NetworkShare\public\add-ins</AdditionalWellKnownFolder>
    </AddIns>
  </Configuration>
  <modules>
    <insertModule id="...." ... >
```

<!--
### Configuration Element
-->
### Configuration 要素

<!--
There can only be one Configuration element per DAML. The Configuration element has four optional attributes: _blockAddInTab_, _blockCustomizeDialog_, _blockPerfMeter_, and _checkForUpdatesAtStartup_
-->
DAML ごとに存在できる構成管理の要素は1つしかありません。構成管理の要素は _blockAddInTab_,_blockCustomizeDialog_, _blockPerfMeter_, および _checkForUpdatesAtStartup_ の 4 つのオプション属性があります。

**blockAddInTab**

<!--
Default value: false
-->
デフォルト値：false

<!--
When set to true, the `blockAddInTab` attribute hides the _Add-In_ tab in the ribbon. Note: Add-Ins will still load, but the _Add-In_ tab will not be visible.
-->
true に設定すると、`blockAddInTab` 属性はリボンの _Add-In_ タブを非表示にします。
注: アドインはロードされますが、_Add-In_ タブは表示されません。

**blockCustomizeDialog**

<!--
Default value: false
-->
デフォルト値：false

<!--
When set to true, the `blockCustomizeDialog` attribute removes the “Customize the Ribbon” option from the ArcGIS Pro options property sheet. This blocks all user level customizations made from the ‘Customize the Ribbon’ page in the ‘Options’ property sheet. 
-->
`blockCustomizeDialog` 属性が true に設定されると、ArcGIS Pro の [オプション] から [リボンのカスタマイズ] オプションが削除されます。これにより、[オプション] の [リボンのカスタマイズ] ページから行ったユーザーレベルのカスタマイズがすべてブロックされます。


![configuration-options.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-options.png "Customize the ribbon options")

<!--
"Customize the Ribbon" will be removed when `blockCustomizeDialog="true"`.
-->
`blockCustomizeDialog="true"`の場合、"リボンのカスタマイズ"は削除されます。

**blockPerfMeter**

<!--
Default value: false
-->
デフォルト値：false

<!--
When set to true, the `blockPerfMeter` attribute blocks users from being able to start the ArcGIS Monitor.
-->
`blockPerfMeter` 属性が true に設定されると、ユーザーがArcGIS Monitor を起動できないようにブロックします。

**CheckForUpdatesAtStartup**

<!--
Default value: true
-->
デフォルト値：true

<!--
When set to false, the `checkForUpdatesAtStartup` attribute unchecks the "Check for updates at startup" check box in the ArcGIS Pro backstage About tab.
-->
`checkForUpdatesAtStartup` 属性が false に設定されると、ArcGIS Pro のバックステージにある [バージョン情報] タブの [起動時に更新を確認] チェック ボックスのチェックを外します。

<!--
### Configuration Child Elements
-->
### Configuration の子要素

<!--
#### ConfigurationManager Element
-->

#### ConfigurationManager 要素

<!--
The `ConfigurationManger` element is **required**.  This class provides several, optional, extensibility points to help create your configuration. The extensibility points are implemented as callbacks which are overridden in your derived ConfigurationManager class.
-->
`ConfigurationManger` 要素は必須です。このクラスは、構成管理を作成するのに役立ついくつかの、オプションの拡張ポイントを提供します。拡張ポイントはコールバックとして実装され、派生したConfigurationManager クラスでオーバーライドされます。


<!--
The ConfigurationManger element has a single required attribute _className_.
-->
ConfigurationManger 要素には、1つの必須属性 className があります。

**className**

<!--
Default value: none
-->
デフォルト値：none

<!--
Specifies the ConfigurationManager class. The ConfigurationManager class must derive from the [ArcGIS.Desktop.Framework.Contracts.ConfigurationManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10384.html) contract class.
-->
ConfigurationManager クラスを指定します。ConfigurationManager クラスは、[ArcGIS.Desktop.Framework.Contracts.ConfigurationManager](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10384.html) コントラクト クラスを継承する必要があります。

```xml
  <Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
  </Configuration>
```

<!--
#### Addins Element
-->
#### Addins 要素

<!--
The Addins element can be used to specify an add-in security level or raise the existing add-in security levels* and add additional admin well-known folders.
-->
Addins 要素を使って、アドインのセキュリティレベルを指定したり、既存のアドインのセキュリティレベル*を上げたり、管理者の既知のフォルダを追加したりすることができます。

**securityLevel**

<!--
Default value: 0
-->
デフォルト値：0

<!--
The `securityLevel` attribute can be set with an integer value from 0 to 5 specifying the add-in security level. These levels are identical to the [BlockAddins](ArcGIS-Pro-Registry-Keys#blockaddins) add-in security levels that can be set in the registry. 
-->
`securityLevel` 属性には、アドインのセキュリティレベルを示す 0～5 の整数値を設定できます。これらのレベルは、レジストリで設定できる [BlockAddins](ArcGIS-Pro-Registry-Keys#blockaddins) アドインのセキュリティレベルと同じです。

<!--
&#42;BlockAddins security levels (both HKLM and HKCU) can only be raised by a configuration. They cannot be lowered. A `securityLevel` value lower than a BlockAddin security level is ignored.
-->
&#42;BlockAddins のセキュリティレベル (HKLM と HKCU の両方)は、設定によってのみ上げることができます。BlockAddin のセキュリティレベルよりも低い `securityLevel` の値は無視されます。


```xml
 <Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns securityLevel="1"/>
  </Configuration>
```

<!--
Sets the add-in security level to 1 (signed add-ins only).
-->
アドインのセキュリティレベルを 1 に設定します (署名付きアドインのみ)。

<!--
##### AddIns Child Elements
-->
##### AddIns の子要素

###### AdditionalWellKnownFolder

<!--
Default value: none
-->
デフォルト値：none

<!--
Provides the full path to a local folder or network share that will be treated as an admin add-in folder. Zero or more `AdditionalWellKnownFolder` child elements may be specified. `AdditionalWellKnownFolders` are probed for add-ins before any other folders (whether specified in the registry or otherwise).
-->
管理者用アドインフォルダーとして扱われるローカルフォルダーまたはネットワーク共有のフルパスを指定します。0 個以上の `AdditionalWellKnownFolder` 子要素を指定できます。`AdditionalWellKnownFolders` は、他のフォルダ (レジストリで指定されているかどうかに関わらず) よりも先にアドインの有無を確認します。

```xml

<Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns>
      <AdditionalWellKnownFolder>\\AddInShare\Public\Add-Ins</AdditionalWellKnownFolder>
      <AdditionalWellKnownFolder>C:\Data\Common\Add-Ins</AdditionalWellKnownFolder>
   </AddIns>
</Configuration>

```

<!--
Adds the folders `\\AddInShare\Public\Add-Ins` and `C:\Data\Common\Add-Ins` to the list of admin add-in folders.
-->
管理者用アドインフォルダーのリストに、`\\AddInShare\Public\Add-Ins` と `C:\Data\Common\Add-Ins`を追加します。

## Configuration Manager

<!--
All configurations must implement a configuration manager class that derives from `ArcGIS.Desktop.Framework.Contracts.ConfigurationManager`. ConfigurationManager callbacks are optional. Override only those ones for which you want to override _that_ aspect of ArcGIS Pro. By default, the SDK Managed Configuration template generates a configuration manager class for you that implements default overrides for the application name, icon, start page, splash screen, and about page content callbacks.
-->
すべての構成管理は、`ArcGIS.Desktop.Framework.Contracts.ConfigurationManager` から派生した設定マネージャクラスを実装する必要があります。ConfigurationManager コールバックはオプションです。ArcGIS Pro のアスペクトをオーバーライドしたいものだけをオーバーライドします。デフォルトでは、ArcGIS Pro 構成管理 テンプレートは、アプリケーション名、アイコン、スタートページ、スプラッシュ画面、およびページ コンテンツのコールバックについてデフォルトのオーバーライドを実装した ConfigurationManager クラスを生成します。

<!--
Configurations are instantiated very early on in the startup sequence of Pro. The active configuration is loaded before any other module (Core or otherwise). Many of the configuration callbacks are executed before the host WPF application has been constructed and the underlying window and background threads of ArcGIS Pro have been started. This means that implementing configurations imposes rigid constraints on developers when executing custom code in callbacks during the Pro startup sequence relevant to the underlying application state. 
-->
構成管理は、Pro の起動シーケンスの非常に早い段階でインスタンス化されます。アクティブな構成管理は、他のモジュール (Coreまたはその他) よりも先にロードされます。構成管理コールバックの多くは、ホスト WPF アプリケーションが構築され、ArcGIS Pro の基となるウィンドウとバックグラウンド スレッドが開始される前に実行されます。つまり、構成管理を実装すると、アプリケーションの状態に関連する Pro 起動時のコールバックでカスタムコードを実行する際に、開発者に厳しい制約が課せられることになります。

<!--
Failure to follow these constraints **will** crash the Pro application. Correct handling of the callbacks is described in the following sections.
-->
これらの制約に従わないと、Pro アプリケーションがクラッシュします。コールバックの正しい処理については、次のセクションで説明します。

```cs
 //The ConfigurationManager contract
 public class ArcGIS.Desktop.Framework.Contracts.ConfigurationManager {

    //Gets a replacement DAML file at run-time.
    protected internal virtual string RuntimeDamlFile { get; }

    //Gets the new application name
    protected internal virtual string ApplicationName { get; }

    //Gets the title bar text (New at 3.0)
    protected internal virtual string TitleBarText { get; }

    //Gets the new application icon
    protected internal virtual ImageSource Icon { get; }

    //Called when the application is initializing. Denotes it is now safe to 
    //communicate with Portal at this time. The DAML records have not been processed 
    //at this point.
    //
    //cancelEventArgs: false signals a problem has occurred. The application will shut down.
    protected internal virtual void OnApplicationInitializing(CancelEventArgs cancelEventArgs);

    //Called when the application has fully initialized.
    protected internal virtual void OnApplicationReady();

    //CommandFilter - gives a configuration the ability to disable commands.
    //
    //cmdID: The DAML ID of the command about to execute.
    //moduleID: The command's parent module DAML ID.
    protected internal virtual bool OnCanExecuteCommand(string cmdID, string moduleID);

    //Opportunity for the configuration to provide DAML at run-time.
    //
    // Returns: The DAML to process in the form on an XML string.
    protected internal virtual string OnCreateDaml();

    //Opportunity for the configuration to provide a list of commands to show in the 
    //quick access toolbar. It occurs after the start page has been closed and the first
    //project is opening.
    //
    // Returns: A list of commands to be used on the QAT
    protected internal virtual List<Tuple<string, bool>> OnCreateQuickAccessToolbar();

    //CommandFilter - gives a configuration the ability to reject a command's execution
    //cmdID: The DAML ID of the executing command.
    //moduleID: The command's parent module DAML ID.
    protected internal virtual bool OnExecuteCommand(string cmdID, string moduleID);

    // Allows the configuration to inject some custom user interface into the about page.
    //
    // Returns: The element to add to the about page.
    protected internal virtual FrameworkElement OnShowAboutPage();

    //The custom splash screen for the configuration.
    //
    // Returns: The custom window to show during startup.
    protected internal virtual Window OnShowSplashScreen();

    //The custom start page (landing page) to show once the application starts.
    //
    // Returns: The start page
    protected internal virtual FrameworkElement OnShowStartPage();

    //The last chance for the configuration to manipulate the DAML before it is processed.
    //
    //database: The entire merged DAML database.
    //
    //Remarks:
    //  A configuration may find it necessary to edit the raw database to achieve a desired
    //  look. For example, a configuration may want to delete all the tabs in the system
    //  except for its own. This is the raw DAML database in XML form, edit with extreme caution.
    protected internal virtual void OnUpdateDatabase(XDocument database);
        
    //License validation
    //
    //Remarks:
    //  Gives the configuration the chance to perform its own license checking. Returning
    //  false signals a licensing problem has occurred. The application will shut down.
    protected internal virtual bool OnValidateLicense();
}
```

<!--
### Configuration Callbacks
-->
### 構成管理のコールバック

<!--
Configuration callbacks fall into three categories relevant to the ArcGIS Pro application state: Pre-initializing, Initializing, and Ready. In the pre-initializing state no Pro API modules are loaded and there is no UI. Within initializing, the Pro WPF application is created and any portal or online connections are initialized. Finally, during ready, the application is fully loaded. The application state only goes forward. Once the application transitions to the ready state it stays in the ready state for the duration of the session.
-->
構成管理コールバックは、ArcGIS Pro アプリケーションの状態に関連する、初期化前、初期化中、準備完了の 3 つのカテゴリに分類されます。初期化前の状態では、Pro API モジュールはロードされず、UI もありません。初期化中では、Pro WPF アプリケーションが作成され、ポータルやオンライン接続が初期化されます。最後に準備完了の状態で、アプリケーションが完全にロードされます。アプリケーションの状態は先に進むのみです。アプリケーションが準備完了状態に移行すると、セッションの間、準備完了状態が維持されます。


<!--
The configuration callbacks are listed below in the **exact** order in which they are called. With the exception of `OnShowAboutPage`, `OnCanExecuteCommand`, and `OnExecuteCommand`, callbacks are called **only once** per session &#40;with one exception - refer to [Options Reset](#options-reset)&#41;.
-->
構成管理のコールバックは、以下のように呼び出される正確な順に記載されています。`OnShowAboutPage`、`OnCanExecuteCommand`、`OnExecuteCommand` を除いて、コールバックは 1 つのセッションにつき 1 回しか呼び出されません (例外もあります - [オプションのリセット](#options-reset)を参照してください)。

 <!--
 1. Pre-initializing Callbacks
 -->
 1. コールバックの事前初期化
    * OnShowSplashScreen
    * RuntimeDamlFile
 <!--
 1. Initializing Callbacks
 -->
 2. コールバックの初期化
    *  OnApplicationInitializing
    *  OnCreateDaml
    *  ApplicationName&#42;
    *  OnUpdateDatabase
    *  Icon
    *  OnValidateLicense
    *  TitleBarText&#42;
    *  OnShowStartPage  
<!--
      --- the application window becomes visible here ---
-->
      --- アプリケーションウィンドウがここに表示されます ---
      
<!--
 1. Ready Callbacks
-->
 3. コールバックの準備
    * OnApplicationReady  
<!--
     --- your start page is shown  ---
-->
     --- スタートページが表示されます ---
    * OnCreateQuickAccessToolbar()
    * OnShowAboutPage (not ordered*)
    * OnCanExecuteCommand (not ordered*)
    * OnExecuteCommand (not ordered*)

<!--
&#42;occurs in response to a UI event. May be invoked multiple times per session, `TitleBarText` in particular.
-->
&#42;UIイベントに応答して発生します。特に `TitleBarText` は1回のセッションで複数回起動することができます。

<!--
The transition between the three application states is demarcated by two callbacks: `OnApplicationInitializing` and `OnApplicationReady`. `OnApplicationInitializing` marks the transition from Pre-initializing to Initializing. `OnApplicationReady` marks the transition from Initializing to Ready.
-->
3 つのアプリケーションの状態の遷移は、`OnApplicationInitializing` と `OnApplicationReady` の 2 つのコールバックによって区別されます。`OnApplicationInitializing` は初期化前から初期化への移行を示します。`OnApplicationReady` は初期化から準備完了への移行を示します。

<!--
#### Pre-initializing
-->
#### 初期化前

<!--
The only thing you should really do in pre-initializing is provide a splash screen (if you choose to override the default). You are very early in the Pro lifecycle at this stage. The Pro WPF application has not been started yet so making any calls that assume there is a functioning UI thread (eg showing a message box) will crash the application. As none of the Pro extension assemblies have been loaded yet, making any Pro API calls during pre-initialization will crash the application.
-->
初期化で実際に行うべきことは、スプラッシュ スクリーンを提供することだけです (デフォルトをオーバーライドする場合)。この段階では、Pro のライフサイクルの非常に早い段階にあります。Pro WPF アプリケーションはまだ起動していないため、機能している UI スレッドがあることを前提とした呼び出し (メッセージボックスの表示など) を行うと、アプリケーションがクラッシュします。Pro 拡張アセンブリがまだ 1 つもロードされていないため、初期化前の段階で Pro API を呼び出すとアプリケーションがクラッシュします。

<!--
During pre-initializating do:
-->
初期化前は以下を行います。

<!--
 * Show a custom splash screen
-->
 * カスタムスプラッシュスクリーンの表示

<!--
During Pre-initializing, do **not**:
-->
初期化前は以下を行わないでください。

<!--
 * Call **any** Pro API method to include `QueuedTask.Run`
-->
 * `QueuedTask.Run` を含む任意の Pro API メソッドの呼び出し
 
 <!--
 * Access any Pro WPF resource (style, brush, color, icon, image)
 -->
 * 任意の Pro WPF リソース (スタイル、ブラシ、カラー、アイコン、イメージ) へのアクセス
 
<!--
 * Subscribe to any Pro events (this includes in your ConfigurationManager constructor)
-->
 * Proのイベントを登録する (ConfigurationManager のコンストラクタも含む)

<!--
 * Make **any** WPF call that depends on a UI thread (eg `Dispatcher.Invoke`)
-->
 * UI スレッドに依存する WPF の呼び出しを行う (`Dispatcher.Invoke` など)
 
<!--
 * Show any custom UI (eg Message Boxes)
-->
 * 任意のカスタムUI (メッセージボックスなど) の表示

##### OnShowSplashScreen

<!--
Override this function to display a custom splash screen on startup. The splash screen should be a borderless WPF window. The ArcGIS Pro SDK Configuration template adds a splash screen window to your Configuration that can be customized. If a null Window is returned Pro’s default splash screen is displayed.
-->
この関数をオーバーライドして、起動時にカスタムスプラッシュスクリーンを表示します。スプラッシュスクリーンは、ボーダーレスの WPF ウィンドウでなければなりません。ArcGIS Pro SDK 構成管理テンプレートは、カスタマイズ可能なスプラッシュ スクリーン ウィンドウを構成管理に追加します。null のウィンドウが返された場合は、Pro のデフォルトのスプラッシュスクリーンが表示されます。

![configuration-splash.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-splash.png "Custom splash screen")

##### RuntimeDamlFile 
<!--
Override this function if you want your configuration’s DAML to come from a different XML file (than the default Config.daml). DAML returned from `RunTimeDamlFile` superseeds any DAML read from the default Config.daml (it is a replace, not a "combine"). If you want to supply DAML content based on logic that requires the Pro API you should use `OnCreateDAML` instead.
-->
構成管理の DAML を (デフォルトの Config.daml とは) 異なるXML ファイルから生成したい場合は、この関数をオーバーライドします。`RunTimeDamlFile` から返された DAML は、デフォルトの Config.daml から読み込まれた DAML を上書きします (これは「結合」ではなく「置換」です)。Pro API を必要とするロジックに基づいて DAML コンテンツを提供したい場合は、代わりに `OnCreateDAML` を使用する必要があります。

<!--
#### Initializing
-->

#### 初期化

<!--
Within Initializing, the configuration typically has two tasks:
-->
初期化中では、構成管理には通常 2 つのタスクがあります。

<!--
 * Perform any modifications to the Pro UI based on configuration workflows, permissions, roles, etc.
-->
 * 構成管理ワークフロー、権限、ロールなどに基づいて Pro UI に変更を加えます。
<!--
 * Provide a start page to initiate the Pro session. Your start page is shown only **once**.
 -->
 * Pro のセッションを開始するためのスタートページを用意します。スタートページは一度だけ表示されます。

<!--
Initializing begins with the `OnApplicationInitializing` callback. Initializing is the first time you get access to the Pro API but it is still limited. You can safely call `EsriHttpClient`, `ArcGISPortalManager`, and `ArcGISPortal` in the API but that's about it. You can use the `OnApplicationInitializing` callback as a convenient location to consolidate your code for accessing portal and online. For example, if your configuration needs to access portal content or portal settings, roles, etc. to influence the configuration of the upcoming Pro session.
-->
初期化は `OnApplicationInitializing` コールバックで始まります。初期化することで、初めて Pro API にアクセスできるようになりますが、まだ制限があります。API では、`EsriHttpClient`、`ArcGISPortalManager`、`ArcGISPortal`を安全に呼び出すことができますが、それだけのことです。ポータルやオンラインにアクセスするためのコードを集約する便利な場所として、`OnApplicationInitializing`コールバックを使うことができます。例えば、構成管理がポータルのコンテンツやポータルの設定、ロールなどにアクセスして、今後の Pro セッションの構成管理に影響を与える必要がある場合です。

<!--
None of the other aspects of Pro are instantiated during Initializing (there are no maps, layers, projects, etc. in existence at this time) and there is still no parent WPF application though it will be created during Initializing and shown immediately after the `OnShowStartPage` callback. The Pro main background thread or "MCT" or `QueuedTask` **must not** be used to wrap any portal calls related to sign in/sign out or this will hang the app. This is indicated in the summary comments for the relevant methods. For example, note the comment for `portal.SignIn()`. 
-->
Pro の他の機能は初期化中にはインスタンス化されず (この時点ではマップ、レイヤー、プロジェクトなどは存在しません)、親のWPF アプリケーションもまだありませんが、初期化中に作成され、`OnShowStartPage` コールバックの直後に表示されます。Pro のメインバックグラウンドスレッド"MCT" または `QueuedTask` は、サインイン/サインアウトに関連するポータル呼び出しをラップするために使用しないでください。このことは関連するメソッドの概要コメントに記載されています。例えば、`portal.SignIn()`のコメントに注目してください。

![configuration-sign-in.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-sign-in.png "Sign in uses the Main Thread")

<!--
Notice the instruction to call SignIn on the Main Thread and not the QueuedTask when within the OnApplicationInitializing callback of a configuration. This is the same code snippet as shown in the screen shot. It will cause the OAuth dialog to "pop" if the current user is **_not_** signed in and his/her credentials are not cached.
-->
構成管理の OnApplicationInitializing コールバック内で、SignIn を QueuedTask ではなくMain Thread で呼び出すように指示していることに注目してください。これはスクリーンショットに示したのと同じコードスニペットです。このコードでは、現在のユーザーがサインインしておらず、資格情報がキャッシュされていない場合、OAuth ダイアログが "pop" されます。

```cs
protected override void OnApplicationInitializing(CancelEventArgs cancelEventArgs) {
  var portal = ArcGISPortalManager.Current.GetActivePortal();
  if (portal != null)
  {
     if (!portal.IsSignedOn())
        portal.SignIn();
  }
}

```

<!--
In general, no custom UI should be shown _during_ Pro Initializing as it can hang the app. There are some exceptions, for example: you require a login be made to a resource (database, website, etc.) and failure to login requires your configuration to terminate the app (Similarly, the underlying Pro licensing and portal classes can trigger an OAuth popup during startup whenever authentication is required). You can show your UI during Initializing as long as it does not use Pro WPF resources in the xaml.
-->
一般的に、アプリが停止する可能性があるため、Pro の初期化中にカスタム UI を表示しないでください。例えば、リソース (データベース、ウェブサイトなど) へのログインが必要で、ログインに失敗するとアプリを終了させるような設定が必要な場合です (同様に、基盤となる Pro ライセンスやポータルクラスは、認証が必要な場合はいつでも起動時に OAuth ポップアップをトリガーすることができます)。xaml の Pro WPF リソースを使用していない限り、初期化中にUIを表示することができます。xaml で Pro WPF リソースを使用していない限り、初期化中に UI を表示することができます。

<!--
The `OnShowStartPage` is the last callback within Initializing. After the start page callback returns the application continues to load, shows the main WPF window, completes the loading of the API extensions, starts the MCT, and concludes by showing your start page if you provided one. Your start page is actually shown in the Pro _Ready_ state even though it was _requested_ during Initializing. Because your start page is shown during Ready, it is safe to use Pro WPF styles, brushes, and colors and you can safely access any Pro API method in your start page logic. However, as the UI thread has now started, the normal rules of QueuedTask usage apply. Be aware that when accessing the Pro API in your start page, many classes and properties that you normally expect to be instantiated when coding typical add-in logic will still be null.
-->
`OnShowStartPage` は、初期化中の最後のコールバックです。スタートページコールバックが返された後、アプリケーションは引き続き読み込みを行い、WPF のメインウィンドウを表示し、API 拡張機能の読み込みを完了し、MCT を起動し、スタートページを提供していればそれを表示して終了します。スタートページは初期化中に要求された場合でも、実際には準備完了の状態で表示されています。スタートページは準備完了時に表示されるため、Pro WPF のスタイル、ブラシ、カラーを使用しても問題なく、スタートページのロジックで任意の Pro API のメソッドに安全にアクセスすることができます。しかし、UI スレッドが開始された場合、QueuedTask の通常の使用ルールが適用されます。スタートページから Pro API にアクセスする場合、通常のアドインロジックをコーディングする際にインスタンス化されることが期待される多くのクラスやプロパティは NULL のままであることに注意してください。

<!--
If you provide a start page then your start page takes responsibility for initiating the Pro session. Start the session either by creating a new project or opening an existing one. You do not have to close the start page. That happens automatically when the session is started. Your start page is only shown **once** at the initiation of the Pro session.
-->
スタートページを提供する場合、スタートページが Pro セッションを開始する役割を担います。セッションを開始するには、新しいプロジェクトを作成するか、既存のプロジェクトを開きます。スタート ページを閉じる必要はありません。これは、セッションが開始されたときに自動的に行われます。スタート ページは、Pro セッションの開始時に一度だけ表示されます。

<!--
During Initializing do:
-->
初期化時は以下を行います。

 <!--
 * Call portal or online using the Pro API (without using the QueuedTask)
 -->
 * Pro API を使用して (QueuedTask を使用せずに) ポータルまたはオンラインを呼び出す
 
 <!--
 * Provide custom DAML (if needed)
 -->
 * カスタム DAML の提供 (必要に応じて)
 
 <!--
 * Modify the DAML database (if needed)
 -->
 * DAML データベースの変更 (必要に応じて)
 
 <!--
 * Provide a custom start page if you want custom logic and UI for initiating the Pro session
 -->
 * Pro セッションを開始するためのロジックや UI をカスタマイズしたい場合は、カスタム スタート ページを提供します。

<!--
 * Use Pro WPF styles, etc. within your start page
-->
 * スタート ページで Pro WPF のスタイルなどを使用する
 
<!--
 * Call any Pro API aspect in your start page logic (using the QueuedTask when required)
-->
 * スタート ページのロジックで任意の Pro API アスペクトを呼び出す (必要に応じて QueuedTask を使用)。

<!--
During Initializing, do not:
-->
初期化時は以下を行わないでください。

<!--
 * Call **any** Pro API method not in `ArcGIS.Desktop.Core` to include `QueuedTask.Run`.
-->
 * `ArcGIS.Desktop.Core` 以外の Pro API メソッド (`QueuedTask.Run` を含む) の呼び出し

<!--
 * Attempt to access any plugins, panes, dockpanes, or any UI element, or other modules.
-->
 * プラグイン、ペイン、ドッキングペイン、または UI 要素、その他のモジュールへのアクセス

<!--
 * Subscribe to any Pro events
-->
 * すべての Pro イベントに登録

<!--
 * Access any Pro WPF resource (style, brush, color, icon, image) except in your start page.
-->
 * スタート ページ以外の Pro WPF リソース (スタイル、ブラシ、カラー、アイコン、イメージ) へのアクセス


<!--
 * Make **any** WPF call that depends on a UI thread (eg `Dispatcher.Invoke`).
-->
 * UI スレッドに依存する WPF の呼び出し (例：`Dispatcher.Invoke`)。


<!-- 
 * Show any custom UI
-->
 * 任意のカスタム UI を表示

<!--
Failure to follow these constraints will crash the application.
-->
これらの制約に従わないと、アプリケーションがクラッシュします。

<!--
 &#42;See [Subscribing to Application Events](#subscribing-to-application-events) for how to subscribe to Pro events in a configuration prior to application Ready.<br/>
-->
 &#42;アプリケーションの準備が整う前に構成管理内の Pro イベントを登録する方法については、[アプリケーション イベントの登録](#subscribing-to-application-events) を参照してください。<br/>

<!--
 &#42;The startup page [[is]] safe to show.<br/>
-->
 &#42;スタート ページは表示しても問題ありません。

<!--
 &#42;A custom login UI or similar is appropriate as needed. Do not use Pro WPF resources.  
-->
 &#42;必要に応じて、カスタムログイン UI などが適切です。 Pro WPF リソースを使用しないでください。

##### OnApplicationInitializing

<!--
This function is the first opportunity the ConfigurationManager has to call into a few parts of the application the most important of which is the API for Online and Portal communication. This callback is also passed a `CancelEventArgs` and if its Cancel property is set to true the application will immediately shutdown.
-->
この関数は、ConfigurationManager がアプリケーションのいくつかの部分を呼び出す最初の機会であり、その中で最も重要なのは、オンラインおよびポータル通信用の API です。このコールバックにも、`CancelEventArgs` が渡され、その Cancel プロパティが true に設定される場合、アプリケーションは直ちにシャットダウンします。

##### OnCreateDaml

<!--
Override this function to provide DAML in the form of an XML string at run-time. For example, if you’ve determined previously in `OnApplicationInitializing` that the current user has the role of Editor versus Manager (eg via a query to portal or online), and this role requires different DAML be provided. DAML provided via OnCreateDaml will superseed any DAML previously read from the Configuration (with the exception of the Configuration DAML element itself - that cannot be changed after the fact).
-->
実行時に DAML を XML 文字列の形で提供するには、この関数をオーバーライドします。たとえば、`OnApplicationInitializing` で現在のユーザーが編集者と管理者の役割を持っていると判断した場合 (ポータルまたはオンラインへのクエリなど)、この役割には異なる DAML　を提供する必要があります。OnCreateDaml を介して提供された DAML は、以前に構成管理から読み込まれた DAML よりも優先されます (構成管理の DAML 要素自体は例外ですが、これは後から変更することはできません)。

##### ApplicationName
<!--
Override this property to specify the name for the application title bar. Application name can be called more than once. Note: At 3.0, the application defaults to _only showing the title_ if a title string is present. Application name isn't shown. 
-->
このプロパティをオーバーライドして、アプリケーションのタイトルバーの名前を指定します。ApplicationName は複数回呼び出せます。
Note：3.0 では、タイトル文字列が存在する場合、アプリケーションのデフォルトはタイトルのみ表示されます。アプリケーション名は表示されません。

![configuration-just-title.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-just-title.png "Just title in title bar")

<!--
By default, the title will be the current open project name. Refer to [TitleBarText](#titlebartext) for how to show the ApplicationName on the title bar at 3.0.
-->
デフォルトでは、現在開いているプロジェクト名がタイトルとして表示されます。3.0 でのタイトルバーにApplicationName を表示する方法は、[TitleBarText](#titlebartext)を参照してください。

##### OnUpdateDatabase
<!--
During startup, all of the DAML files from Pro (bin\Extensions), detected add-ins, and the configuration, are merged into one DAML database (XML). That XML database is passed as the parameter to this function. You can modify the final merged database in `OnUpdateDatabase` before it is processed to define the Pro UI. As an example, the following implementation of `OnUpdateDatabase` deletes all of the tabs from the Pro Ribbon except those of the configuration.
-->
起動時に、Pro (bin\Extensions) からの DAML ファイル、検出されたアドイン、および設定のすべてが 1 つの DAML データベース (XML) にマージされます。その XML データベースは、この関数のパラメータとして渡されます。Pro の UI を定義するために処理される前に、`OnUpdateDatabase` で最終的にマージされたデータベースを修正することができます。例として、以下の `OnUpdateDatabase` の実装では、Pro のリボンから設定以外のすべてのタブが削除されます。

```c#
protected override void OnUpdateDatabase(XDocument database) {

   var nsp = database.Root.Name.Namespace;
   // select all elements that are tabs
   var tabElements = from seg in database.Root.Descendants(nsp + "tab") select seg;
   // collect all elements that need to be removed
   var elements = new HashSet<XElement>();
   foreach (var tabElement in tabElements)
   {
       // skip root and backstage elements
       if (tabElement.Parent == null
           || tabElement.Parent.Name.LocalName.StartsWith("backstage"))
           continue;
       var id = tabElement.Attribute("id");
       if (id == null || id.Value.StartsWith("MyConfiguration")) continue;//Skip our tabs - "MyConfiguration"
       elements.Add(tabElement);
   }
   // remove the elements
   foreach (var element in elements)
   {
       element.Remove();
   }
}
```

<!--
Refer to [ProGuide Configurations](ProGuide-Configurations) for a more in-depth example.
-->
より詳細な例については、[ProGuide Configurations](ProGuide-Configurations) を参照してください。

##### Icon
<!--
Override this property to customize the application icon in the application title bar. Icon can be called more than once.
-->
このプロパティをオーバーライドすると、アプリケーションのタイトルバーに表示されるアプリケーションのアイコンをカスタマイズすることができます。アイコンは複数回呼び出すことができます。

##### OnValidateLicense
<!--
This callback gives the configuration a chance to perform its own license checking at start-up. Return false to signal a licensing problem has occurred. Returning false will terminate the application startup and the application will shut down.
-->
このコールバックは、構成管理が起動時に独自のライセンスチェックを行う機会を与えます。ライセンスの問題が発生した場合は、false を返します。false を返すと、アプリケーションの起動が終了し、アプリケーションがシャットダウンします。

##### TitleBarText
<!--
Override this property to specify the application title bar text. TitleBarText will be called each time the application title bar text needs updating. Even though TitleBarText is called (for the first time) _before_ the start page is shown, a title isn't actually shown on the application title bar until a project is opened. 
--> 

このプロパティをオーバーライドして、アプリケーションのタイトルバーテキストを指定します。TitleBarTextは、アプリケーション タイトルバーのテキストを更新する必要があるたびに呼び出されます。TitleBarText は、スタートページが表示される前に (初めて) 呼び出されますが、プロジェクトが開かれるまで、アプリケーションのタイトルバーには実際にタイトルは表示されません。

![configuration-notitle.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-notitle.png "No title on start page")

<!--
At 2.x, all three components of the title were shown, namely: Name - Title - Subtitle. However, at **3.0**, by default _only the title is shown_. If there is no application title string or the application title string is null, the default application behavior is to default to just the Name (which, in the case of a configuration, would be `ApplicationName`).
-->

2.x では、Name - Title - Subtitle といったタイトルの 3 つの構成要素がすべて表示されていました。しかし、**3.0** では、デフォルトでタイトルだけが表示されます。アプリケーションのタイトル文字列がない場合、またはアプリケーションのタイトル文字列が NULLの場合、アプリケーションのデフォルトの動作は Name(設定の場合、`ApplicationName`となります) のみとなります。

<!--
To show all three title components together, Name - Title - Subtitle, same as was shown at 3.0, use the following implementation of TitleBarText:
-->

3.0 で示したものと同じように、Name - Title - Subtitle の 3 つのタイトルの要素をまとめて表示するには、以下の TitleBarText の実装を使用します。

```cs
     protected override string ApplicationName
     {
       get { return "MyConfiguration"; }
     }
 
     protected override string TitleBarText
     {
       get 
       {
         string title = ApplicationName;
         if (!string.IsNullOrEmpty(FrameworkApplication.Title))
           title += " - " + FrameworkApplication.Title;
         if (!string.IsNullOrEmpty(FrameworkApplication.SubTitle))
           title += " - " + FrameworkApplication.SubTitle;
         return title; 
       }
     }
```

2.x style title:

![configuration-with-title.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-with-title.png "2.x style title")

##### OnShowStartPage
<!--
The custom startup page (landing page) to show once the application is ready. If a null FrameworkElement is returned Pro’s default startup page is displayed. The startup page can safely reference ArcGIS Pro resources in its xaml.
-->
アプリケーションの準備ができたときに表示するカスタムスタートアップページ (ランディングページ) です。null の FrameworkElement が返された場合は、Pro のデフォルトのスタートアップページが表示されます。スタートアップ ページは、その xaml で ArcGIS Pro リソースを安全に参照できます。

<!--
Refer to [ProGuide Configurations](ProGuide-Configurations) for an example.
-->
例については、[ProGuide Configurations](ProGuide-Configurations) を参照してください。

<!--
Note: Your start page is _requested_ during Initializing and _shown_ in _Ready_.
-->
注：初期化中にスタートページが要求され、Ready に表示されます。

<!--
##### Options Reset  
-->
##### オプションのリセット  

<!--
Users can customize the appearance of the application via the (project) Options property page accessible from the Pro Backstage (use `<Configuration blockCustomizeDialog="false" ...>` to prevent ribbon customization). If users change the ribbon or Quick Access Toolbar, QAT, or reset customizations on the ribbon or QAT they have previously made (during the session on the options dialog) then the application re-initializes the ribbon and/or QAT resulting in your `OnApplicationInitializing`, `OnCreateDaml` and `OnUpdateDatabase` callbacks being called as well as the application name and icon. This allows your configuration to respond to customization changes made via the application UI once it is already up and running and re-apply any modifications, etc. 
-->
ユーザーは、Pro Backstage からアクセスできる(プロジェクトの) オプション プロパティ ページを使って、アプリケーションの外観をカスタマイズすることができます (リボンをカスタマイズしないようにするには、`<Configuration blockCustomizeDialog="false" ...>` を使用します)。ユーザーがリボンやクイックアクセスツールバー (QAT) を変更したり、以前に行ったリボンや QAT のカスタマイズをリセットしたりすると(セッション中にオプションダイアログで)、アプリケーションはリボンや QAT を再初期化し、`OnApplicationInitializing`、`OnCreateDaml`、`OnUpdateDatabase` のコールバックが呼び出され、アプリケーション名とアイコンが表示されます。これにより、すでに稼働しているアプリケーションの UI を介して行われたカスタマイズの変更に対応し、修正を再適用するなどの構成が可能になります。

#### Ready

<!--
**Application State**  
-->
**アプリケーションの状態**

<!--
When the application is completely initialized and the startup page (whether custom or default) is shown, the application is said to be _ready_. The ready state begins with the `OnApplicationReady` callback. It is now safe to access the entire system.
-->
アプリケーションが完全に初期化され、スタートアップページ (カスタムでもデフォルトでも) が表示されると、アプリケーションの準備が整ったと言えます。準備が整った状態は、`OnApplicationReady` コールバックから始まります。これでシステム全体に安全にアクセスできるようになりました。

<!--
During Ready state there are no restrictions. 
-->
Ready 状態の間は、制限はありません。

<!--
Note: just because it is safe to call a Pro API aspect does not mean, necessarily, that many properties or classes will not be null. For example, if a project has not been opened yet the `Project.Current` and `MapView.Active` properties will be null even though they can now be safely accessed.
-->
注：Pro API のアスペクトを呼び出しても安全だからといって、必ずしも多くのプロパティやクラスが NULL にならないとは限りません。例えば、プロジェクトがまだ開かれていない場合、`Project.Current` と `MapView.Active` のプロパティは、安全にアクセスできるようになったとしても、NULL となります。

##### OnApplicationReady
<!--
Called after the application has fully initialized. This is called right after the `ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent` and right before the `ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent` are published. Both events represent, for all intents and purposes, the same thing as `OnApplicationReady`.
-->
アプリケーションが完全に初期化された後に呼び出されます。これは、`ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent`が発行された直後と、`ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent`が発行される直前に呼び出されます。これらのイベントは、どこから見ても `OnApplicationReady` と同じことを表しています。

##### OnCreateQuickAccessToolbar

<!--
Called after the application has closed the start page and is opening the first project of the session. Use the OnCreateQuickAccessToolbar to overwrite the default configuration of the application [Quick Access Toolbar](ProConcepts-Framework#quick-access-toolbar-qat). The purpose of the OnCreateQuickAccessToolbar is to provide _**an initial configuration**_ of the QAT. The configuration of the QAT that your Configuration Manager provides via the callback is persisted to a `C:\Users\username\AppData\Local\ESRI\{ApplicationName}Settings.xml` file by the application after the first time the configuration has been run. 
-->
アプリケーションがスタートページを閉じて、セッションの最初のプロジェクトを開いているときに呼び出されます。OnCreateQuickAccessToolbar を使って、アプリケーション [クイックアクセスツールバー](ProConcepts-Framework#quick-access-toolbar-qat) のデフォルトの設定を上書きします。OnCreateQuickAccessToolbar の目的は、QAT の初期設定を行うことです。Configuration Manager がコールバックを介して提供する QAT の構成管理は、初回の構成管理実行後に、アプリケーションによって `C:Users\[ユーザー名]AppData\Local\ESRI{ApplicationName}Settings.xml` ファイルに永続化されます。

<!--
After the configuration has been run the first time, the Pro application _will use the persisted `{ApplicationName}Settings.xml` file for the QAT configuration for subsequent sessions running under your Configuration Manager (not its OnCreateQuickAccessToolbar callback even though it will still be called). Changes made to the QAT via the options dialog (by users) on the Pro backstage will be saved to _that_ settings file (so they can be re-applied the next time the Pro application is started under your Configuration Manager). 
-->
構成管理が最初に実行された後、Pro アプリケーションは、構成管理マネージャーの下で実行される以降のセッションの QAT 構成管理に対して、永続化された `{ApplicationName}Settings.xml` ファイルを使用します(OnCreateQuickAccessToolbar コールバックは呼び出されますが、使用されません)。Pro のバックステージにあるオプションダイアログ (ユーザーによる) で QAT に加えられた変更は、その構成管理ファイルに保存されます (そのため、「Configuration Manager」で「Pro」アプリケーションを次回起動したときに、再度適用することができます)。

<!--
For example, given the following OnCreateQuickAccessToolbar implementation:
-->
例えば、次のようなOnCreateQuickAccessToolbar の実装があるとします。

```cs
protected override List<Tuple<string, bool>> OnCreateQuickAccessToolbar()
    {
      List<Tuple<string, bool>> cmds = new List<Tuple<string, bool>>();
      //set the second argument "true" ("ischecked") to add to the QAT toolbar otherwise the
      //command will only show on the QAT pulldown menu. 
      Tuple<string, bool> item1 = new Tuple<string, bool>("esri_mapping_clearSelectionButton", true);
      Tuple<string, bool> item2 = new Tuple<string, bool>("esri_core_newProjectButton", true);
      Tuple<string, bool> item3 = new Tuple<string, bool>("esri_core_saveProjectButton", true);
      Tuple<string, bool> item4 = new Tuple<string, bool>("esri_core_undoSplitButton", true);

      cmds.Add(item1);
      cmds.Add(item2);
      cmds.Add(item3);
      cmds.Add(item4);
      return cmds;
    }
```

<!--
The QAT will be as shown:
-->
QAT は図のようになります。

![configuration-qat.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/configuration-qat.png "QAT")

<!--
The application will persist the following `{ApplicationName}Settings.xml` file to be used on subsequent sessions (using the given Configuration Manager):
-->
アプリケーションは次の `{ApplicationName}Settings.xml` ファイルを永続化し、(与えられた 構成管理マネージャーを使用して) 後続のセッションで使用されます。

```xml
<?xml version="1.0" encoding="utf-8"?>
<ArcGIS>
  <QAT>
   <Commands>esri_mapping_clearSelectionButton;esri_core_newProjectButton;esri_core_saveProjectButton;esri_core_undoSplitButton;</Commands>
    <Position>1</Position>
    <IsRibbonCollapsed>False</IsRibbonCollapsed>
  </QAT>
</ArcGIS>
```

<!--
Resetting the QAT configuration on the (project) Options will reset the QAT to the QAT configuration persisted in the `{ApplicationName}Settings.xml` file for the given Configuration Manager.
-->
(プロジェクト) オプションで QAT 構成管理をリセットすると、QAT は指定された構成管理マネージャーの `{ApplicationName}Settings.xml` ファイルに保存されている QAT 構成管理にリセットされます。

##### OnShowAboutPage
<!--
Return a user control that will add "about" information into the application’s About page. This callback is invoked each time the Pro about page tab is accessed. The ArcGIS Pro SDK Managed Configuration template adds a user control to your Configuration that can be customized to provide your about page information.
-->
アプリケーションのバージョン情報ページに"about" 情報を追加するユーザーコントロールを返します。このコールバックは、Pro バージョン情報タブがアクセスされるたびに呼び出されます。ArcGIS Pro SDK 構成管理テンプレートは、構成管理にユーザー コントロールを追加し、カスタマイズしてバージョン情報ページを提供することができます。

![about-page](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration7.png "About Page")

<!--
Refer to [ProGuide Configurations](ProGuide-Configurations) for an example.
-->
例については [ProGuide Configurations](ProGuide-Configurations) を参照してください。

##### OnCanExecuteCommand
<!--
`OnCanExecuteCommand` and `OnExecuteCommand` callbacks act as a command filter. Command filters can be implemented to prevent execution of relevant commands. The `OnCanExecuteCommand` callback is passed the DAML ID of the command and its parent module each time the user "mouses over" an underlying command button on the Ribbon. `OnCanExecuteCommand` can return false to disable the given command. A false value will override the underlying enabled state of the command. Returning true is the default return value which does **not** modify the underlying enable/disable state of the command. Therefore if the command was enabled, it remains enabled. If the command was disabled then it remains disabled.
-->
`OnCanExecuteCommand` と `OnExecuteCommand` コールバックは、コマンド フィルターとして動作します。コマンド フィルターを実装することで、関連するコマンドの実行を防ぐことができます。`OnCanExecuteCommand` コールバックは、ユーザーがリボン上の基礎となるコマンドボタンを "マウスオーバー" するたびに、コマンドの DAML ID とその親モジュールが渡されます。OnCanExecuteCommand は、指定されたコマンドを無効にするために false を返すことができます。false を設定すると、コマンドの基本的な有効状態が上書きされます。false を設定すると、コマンドの基本的な有効状態が上書きされます。true を返すことは、コマンドの基本的な有効/無効の状態を変更しないデフォルトの戻り値です。したがって、コマンドが有効である場合は、有効なままです。コマンドが無効の場合は、無効のままです。

##### OnExecuteCommand
<!--
This callback is passed the DAML ID of the command and its parent module prior to each OnClick event. Return false to prevent execution of the command (OnClick is not executed). Return true to allow execution to proceed.
-->
このコールバックには、各 OnClick イベントの前に、コマンドとその親モジュールの DAML ID が渡されます。false を返すと、コマンドの実行が阻止されます (OnClick は実行されません)。

<!--
Note: Add-ins can implement a limited form of the command filter pattern. Consult the [Command Filter](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CommandFilter) community sample.
-->
注：アドインは、コマンドフィルターパターンの限定的な形式を実装することができます。[Command Filter](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CommandFilter) のコミュニティサンプルを参照してください。

<!--
### Subscribing to Application Events
-->
### アプリケーション イベントの登録

<!--
Do [[not]] attempt to subscribe to any ArcGIS Pro events in any of the ConfigurationManager callbacks or constructor prior to application Ready. If you need to subscribe to early events like `ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent` and `ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent` subscribe to them in your configuration **module** class in its overriden `Initialize` method and set `autoLoad="true"` in the DAML.
-->
アプリケーションの準備が完了する前に、ConfigurationManager のコールバックやコンストラクタで ArcGIS Pro のイベントを登録しようとしないでください。`ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent` や `ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent` のような初期のイベントを登録する必要がある場合は、構成管理モジュール クラスのオーバーライドされた`Initialize` メソッドで登録し、DAML で`autoLoad="true"` を設定します。

```c#
internal class Module1 : Module {

   protected override bool Initialize() {
     
     //Immediately preceeds OnApplicationReady callback
      ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent.Subscribe((a) => {
         Debug.WriteLine("ApplicationReadyEvent");
      });

     //Immediately follows OnApplicationReady callback
      ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent.Subscribe((a) => {
         Debug.WriteLine("ApplicationStartupEvent");
      });
      return true;
   }
```

<!--
and in the Config.daml:
-->
Config.daml 内:

```xml
  <modules>
    <insertModule id="..." className="Module1" autoLoad="true" ...>
```


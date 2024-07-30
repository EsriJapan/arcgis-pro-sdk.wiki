<!--
This document provides a brief introduction to development with the ArcGIS Pro SDK and an overview of considerations and resources for developers migrating traditional ArcGIS Desktop customizations to Pro.
-->
このドキュメントでは、ArcGIS Pro SDK を使用した開発についての簡単な紹介と、従来の ArcGIS Desktop のカスタマイズを Pro に移行する開発者向けの考慮事項およびリソースの概要について説明します。

```
    Language:      C#
    Subject:       Framework
    Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
    Organization:  Esri, http://www.esri.com
    Date:          04/04/2024 
    ArcGIS Pro:    3.3  
    Visual Studio: 2022
```

<!-- This title is REQUIRED - DO NOT CHANGE -->
<!--
#### In this topic
-->
#### トピック

<!-- 
 * [Overview](#overview)
 * [Transitioning to ArcGIS Pro](#Transitioning-to-ArcGIS-Pro)
 * [Customization Options](#Customization-Options)
 * [Extensibility Patterns](#Extensibility-Patterns)
 * [Programming Patterns](#Programming-Patterns)
 * [Learning the Pro SDK](#Learning-the-Pro-SDK)



-->
 * [概要](#概要)
 * [ArcGIS Pro への移行](#arcgis-pro-への移行)
 * [カスタマイズ オプション](#カスタマイズ-オプション)
 * [拡張パターン](#拡張パターン)
 * [プログラミング パターン](#プログラミング-パターン)
 * [ArcGIS Pro SDK の学習](#arcgis-pro-sdk-の学習)


<!--
## Overview 
-->
## 概要
<!--
This document provides a brief introduction to development with the ArcGIS Pro SDK for .NET, and an overview of considerations and resources for developers migrating traditional ArcGIS Desktop customizations to Pro.
-->
このドキュメントでは、ArcGIS Pro SDK for .NET での開発について簡単に紹介し、従来の ArcGIS Desktop のカスタマイズを Pro に移行する開発者向けの考慮事項およびリソースの概要を説明します。

<!--
**NOTE:**  ArcGIS Pro 3.0 includes changes for Pro 2.x add-in code.  Consult the [ProConcepts 3.0 Migration Guide](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide) for more information.  For other ArcGIS Pro 2.x project and file migration information, see the [Migration from ArcGIS Pro 2.x to 3.0](https://pro.arcgis.com/en/pro-app/latest/get-started/migrate-2x-to-3.htm) document.
-->
**ノート:**  ArcGIS Pro 3.0 では、Pro 2.x のアドイン コードが変更されています。 詳細については、[ProConcepts 3.0 移行ガイド](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide) を参照してください。その他の ArcGIS Pro 2.x プロジェクトおよびファイルの移行情報については、[ArcGIS Pro 2.x から 3.0 への移行](https://pro.arcgis.com/en/pro-app/latest/get-started/migrate-2x-to-3.htm) ドキュメントを参照してください。

<!--
This document includes the following sections:

* **Transitioning to ArcGIS Pro** – Links to resources for learning ArcGIS Pro to better understand the many differences from traditional Desktop, before you get started with development.

* **Customization Options** – A review of the customization options available with ArcGIS Pro.

* **Extensibility Patterns** – The key Pro SDK extensibility patterns for customizing ArcGIS Pro.

* **Programming Patterns** – The programming patterns used when programming with the Pro SDK, such as using the Pro APIs, WPF, MVVM, asynchronous programming and related considerations.

* **Learning the Pro SDK** – Tips and resources for learning the Pro SDK, with suggestions on getting started.
-->
このドキュメントには、以下の項目があります。

* **ArcGIS Pro への移行** - 開発を開始する前に、従来の Desktop との多くの違いを理解するために ArcGIS Pro を学習するためのリソースのリンク。
* **カスタマイズ オプション** - ArcGIS Pro で利用可能なカスタマイズ オプションの説明。
* **拡張パターン** - ArcGIS Pro をカスタマイズするための主要な Pro SDK の拡張パターン。
* **プログラミング パターン** - Pro API の使用、WPF、MVVM、非同期プログラミング、および関連する考慮事項など、Pro SDK でプログラミングする際に使用されるプログラミング パターン。
* **Pro SDK の学習** - Pro SDK を学ぶためのヒントとリソース。

<!--
## Transitioning to ArcGIS Pro
-->
## ArcGIS Pro への移行
<!--
This section includes considerations links to resources for learning ArcGIS Pro to better understand the many differences from traditional Desktop.

As you begin to plan your migration, you'll want to consider how you can take advantage of the many advances and capabilities in Pro that can enhance your existing solution. You may also want to think about how you might address workflows with core, out-of-the-box functionality where needed.  For example, consider how your users will interact with Pro and how the contextual ribbon UI will change the way in which your UIs need to be implemented. It's helpful to have a good understanding of the Pro application before getting too far into the design of your add-in.

To help you get familiar with the new Pro UI elements and terminology, there is a comprehensive set of Pro training, documentation and quick start guide resources:

-->
このセクションでは、従来の ArcGIS Desktop との多くの違いを理解するために、ArcGIS Pro を学習するためのリソースのリンクを紹介します。

移行の計画を始めるにあたり、既存のソリューションを強化できる ArcGIS Pro の多くの進化と機能をどのように利用できるかを検討することをお勧めします。また、必要に応じてコアのすぐに使える機能を使用して、ワークフローに対処する方法についても検討する必要があります。たとえば、ユーザーが ArcGIS Pro をどのように操作するか、また、コンテキスト リボン UI によって UI の実装がどのように変わるかを検討してください。アドインの設計に取りかかる前に、ArcGIS Pro アプリケーションを十分に理解しておくと役に立ちます。

新しい ArcGIS Pro の UI 要素や用語に慣れるために、ArcGIS Pro　のトレーニング、ドキュメント、クイック スタートガイドの包括的なリソースが用意されています。

<!--
* [**ArcGIS Training Catalog**](https://www.esri.com/training/catalog/search/) – Explore the many ArcGIS Pro training courses available

* [**ArcGIS Pro Resources**](http://www.esri.com/en/arcgis/products/arcgis-pro/resources/arcgis-pro-resources) – Leverage quick-start tutorials and migration guides 

* [**Migrating to ArcGIS Pro**](https://www.esri.com/training/catalog/5c75849a80f09e4bb8561394/arcgis-pro-migration-guide/) – Find migration information and videos

* [**ArcGIS Pro Documentation**](https://pro.arcgis.com/en/pro-app/help/main/welcome-to-the-arcgis-pro-app-help.htm) – Get access to all the documentation

* [**What's New in ArcGIS Pro**](https://pro.arcgis.com/en/pro-app/latest/get-started/whats-new-in-arcgis-pro.htm) - Review new functionality in Pro and the product roadmap

* [**ArcGIS Pro Terminology Guide**](https://www.esri.com/training/catalog/5949c0c3debdf6699b595553/arcgis-pro-terminology-guide/) – Learn Pro terminology

* [**Esri Press**](http://esripress.esri.com/display/index.cfm) – Find books on learning ArcGIS Pro



-->
* [**ArcGIS トレーニング カタログ**](https://www.esri.com/training/catalog/search/) – 利用可能な多くの ArcGIS Pro トレーニング コースを調べる

* [**ArcGIS Pro リソース**](https://www.esri.com/ja-jp/arcgis/products/arcgis-pro/resources) – クイックスタート チュートリアルと移行ガイドを活用する 

* [**ArcGIS Pro への移行**](https://www.esri.com/training/catalog/5c75849a80f09e4bb8561394/arcgis-pro-migration-guide/) – 移行情報とビデオを探す

* [**ArcGIS Pro ドキュメント**](https://pro.arcgis.com/en/pro-app/help/main/welcome-to-the-arcgis-pro-app-help.htm) – すべてのドキュメントにアクセスする

* [**ArcGIS Pro 新機能**](https://pro.arcgis.com/en/pro-app/latest/get-started/whats-new-in-arcgis-pro.htm) - ArcGIS Pro の新機能と製品のロードマップの紹介

* [**ArcGIS Pro 用語ガイド**](https://www.esri.com/training/catalog/5949c0c3debdf6699b595553/arcgis-pro-terminology-guide/) – ArcGIS Pro の用語を学ぶ

* [**Esri Press**](http://esripress.esri.com/display/index.cfm) – ArcGIS Pro の学習に関する書籍を探す

<!--
## Customization Options
-->
## カスタマイズ オプション

<!--
When migrating, it’s helpful to consider the options for customizing Pro in terms of level of effort and complexity.  You have three general options or approaches you can take in customizing Pro, listed from lowest to highest complexity:

* **Configure UI through settings, and workflows through Tasks.** This low complexity approach works best when the functionality you need is covered by existing Pro tools and capabilities, and you want to organize your Pro project and workflow. In this case you may just need to make some modifications to the UI, such as in [customizing the Pro ribbon](https://pro.arcgis.com/en/pro-app/get-started/customize-the-ribbon.htm). You can also use Pro [Tasks](https://pro.arcgis.com/en/pro-app/help/tasks/whatistask.htm), which allow you to configure repeatable workflows and embed Pro's out of the box tools, geoprocessing tools, and your own geoprocessing models.  These types of updates can meet many organizations needs and are easy to manage when upgrading your version of Pro.

* **Automate using geoprocessing and Python.** The next approach, is the creation of geoprocessing models with [ModelBuilder](https://pro.arcgis.com/en/pro-app/help/analysis/geoprocessing/modelbuilder/what-is-modelbuilder-.htm), and the development of Python scripts using [ArcPy](https://pro.arcgis.com/en/pro-app/arcpy/get-started/what-is-arcpy-.htm). With this approach, you can create powerful, repeatable scripts for the automating of common tasks and operations.  Using GP and Python in Pro is extremely powerful, and it is important to note that many aspects of working with Pro in processes and routines, are only possible via this option.  With this said, GP tools and Python scripts can also be integrated with Tasks and larger workflows with the Pro SDK.

* **Extend with your own custom tools and solutions using the Pro SDK.**  The most advanced approach is development of your own add-ins with the [ArcGIS Pro SDK](https://pro.arcgis.com/en/pro-app/latest/sdk/).  Using Microsoft Visual Studio and .NET, it’s possible to develop sophisticated Pro customizations integrated directly into the Pro UI to provide a streamlined workflow and user experience.  Pro SDK developers can choose from the four Pro extensibility patterns, building on the SDK project templates to develop either an add-in, managed configuration, plugin datasource or CoreHost app.  Each of the patterns are discussed in the next section.

In evaluating the above customization options, there are some implementation trade-offs with each. For example, the easier "Configure" option will leverage core, out-of-the-box tools with some configuration steps, such as using Tasks. This approach can be easier and faster to implement and maintain.  Sometimes, using a set of core, out of the box tools configured in a set of steps within a task may be all you require.  From a project standpoint, that approach is usually easiest to implement and maintain as no programming or development time is required. Future upgrades of Pro will usually not require rework as there are no custom code changes to consider. Configuration can also be a simple way for a small team to get started quickly, confirm if the workflow steps and information products are indeed required for the solution, and then later consider improvements.  

If your workflow is used frequently, or involves a large number of complex steps, it may become somewhat unwieldy for your users. They may prefer a solution that is more tailored, allowing them to complete their tasks faster, and in a more automated way. This is a good opportunity to consider advancing your approach and automate steps with Python or geoprocessing, or consider developing a custom add-in with the Pro SDK.

Still, when you require new Pro tools which involve interaction with maps, scenes, etc. and go beyond basic configuration and automation, or require customizing the Pro UI, this is when you should consider extending Pro with the Pro SDK.  Developing an add-in with the SDK can be an excellent choice for accuracy and productivity.  Also, when you want to consistently refine or streamline the Pro UI, and provide new, unique and time-saving capabilities, this is where an add-in can be very beneficial.


-->
移行する際には、労力と複雑さの観点から、ArcGIS Pro のカスタマイズ オプションを検討するのが役に立ちます。ArcGIS Pro のカスタマイズには、3 つの一般的なオプションまたはアプローチがあり、複雑度の低いものから高いものへと記載しています。

* **設定を使用して UI を構成し、タスクを使用してワークフローを構成する。** この複雑度の低いアプローチは、必要な機能が既存の ArcGIS Pro ツールおよび機能によってカバーされており、ArcGIS Pro プロジェクトとワークフローを整理したい場合に最適です。この場合、[Pro リボンのカスタマイズ](https://pro.arcgis.com/ja/pro-app/get-started/customize-the-ribbon.htm) のように、UI を少し変更するだけでよい場合もあります。また、ArcGIS Pro の [タスク](https://pro.arcgis.com/ja/pro-app/help/tasks/whatistask.htm) を使用すると、繰り返し使用できるワークフローを構成し、ArcGIS Pro の標準ツール、ジオプロセッシング ツール、および独自のジオプロセシング モデルを埋め込むことができます。これらのタイプのアップデートは、多くの組織のニーズを満たすことができ、ArcGIS Pro のバージョンをアップグレードする際に簡単に管理することができます。

* **ジオプロセシングと Python を使用して自動化する。** 次に、[ModelBuilder](https://pro.arcgis.com/ja/pro-app/help/analysis/geoprocessing/modelbuilder/what-is-modelbuilder-.htm) によるジオプロセシング モデルの作成と、[ArcPy](https://pro.arcgis.com/en/pro-app/arcpy/get-started/what-is-arcpy-.htm) による Python スクリプトの開発について説明します。このアプローチでは、一般的なタスクや操作を自動化するための強力で反復可能なスクリプトを作成することができます。ArcGIS Pro  でジオプロセシングと Python を使用することは非常に強力であり、プロセスやルーチンで ArcGIS Pro を使用する多くの側面は、このオプションを介してのみ可能であることに注意することが重要です。このように、ジオプロセシングツールや Python スクリプトは、ArcGIS Pro SDK を使用してタスクやより大きなワークフローと統合することもできます。

* **ArcGIS Pro SDK を使用して、独自のカスタム ツールとソリューションで拡張する。** 最も高度なアプローチは、[ArcGIS Pro SDK](https://pro.arcgis.com/ja/pro-app/latest/sdk/) を使用した独自のアドイン開発です。Microsoft Visual Studio と .NET を使用して、Pro UI に直接統合された高度な ArcGIS Pro カスタマイズを開発し、効率的なワークフローとユーザー エクスペリエンスを提供することが可能です。ArcGIS Pro SDK の開発者は、SDK プロジェクト テンプレートを基に、アドイン、構成管理、プラグイン データソース、CoreHost アプリケーションのいずれかの ArcGIS Pro 拡張パターンを選択し開発することができます。各パターンについては、次のセクションで説明します。

上記のカスタマイズ オプションでは、それぞれで実装上のトレードオフがあります。たとえば、より簡単な「構成」オプションは、タスクの使用など、いくつかの構成ステップでコア、すぐに使えるツールを活用します。この方法は、実装と保守がより簡単かつ迅速に行える可能性があります。時には、タスク内の一連のステップで構成された、コアですぐに使えるツールのセットを使用することが、必要なことのすべてかもしれません。プロジェクトの観点からは、このアプローチは、プログラミングや開発の時間が不要なため、通常、実装と維持が最も簡単です。ArcGIS Pro の将来のアップグレードでは、カスタムコードの変更を考慮する必要がないため、通常、手直しは不要です。また、構成は、小規模なチームが迅速に着手し、ワークフローの手順と製品がソリューションに本当に必要であるかどうかを確認し、後で改善を検討するための簡単な方法となり得ます。 

ワークフローの使用頻度が高い場合や、複雑なステップが多い場合、ユーザーにとって使い勝手が悪くなる可能性があります。ユーザーは、より速く、より自動化された方法でタスクを完了することができる、よりカスタマイズされたソリューションを好むかもしれません。このような場合には、Python やジオプロセシングを使用してステップを自動化したり、ArcGIS Pro SDK を使用してカスタム アドインを開発することを検討する良い機会です。

しかし、マップやシーンなどとのインタラクションを伴う新しい ArcGIS Pro ツールが必要で、基本的な構成と自動化を超える場合、または ArcGIS Pro UI のカスタマイズが必要な場合は、ArcGIS Pro SDK を使用して ArcGIS Pro を拡張することを検討する必要があります。SDK を使用してアドインを開発することは、精度と生産性の面で優れた選択肢となり得ます。 また、ArcGIS Pro の UI を一貫して改良または合理化し、新しい独自の機能や時間節約につながる機能を提供したい場合、アドインが非常に有益な手段となります。

<!--
## Extensibility Patterns
-->
## 拡張パターン

<!--
The ArcGIS Pro SDK is based on the add-in extensibility pattern, first introduced with ArcGIS 10.0, and leverages modern .NET features and patterns. 
There are four Pro extensibility patterns which can be built with the SDK:

* Module Add-in (.esriAddinX file) – provides extensive Pro customization capabilities to build new tools and functionality.  These customizations are packaged within a single, compressed, zip file which can be easily shared and installed.  

* Managed Configuration (.proConfigX file) – provides all the capabilities of traditional module add-ins, plus additional customization of the Pro UI and user experience.

* Plugin Datasource (.esriPlugin) – a specialized pattern which allows developers to build custom data source integration with Pro.  

* CoreHost Application – (.exe) - another specialized pattern which allows developers to build stand-alone WPF and console apps with a subset of the Pro assemblies, for 64-bit geodatabase and geometry access. 

We'll now take a look at each of the patterns.

-->
ArcGIS Pro SDK は、ArcGIS 10.0 で初めて導入されたアドイン拡張パターンに基づいており、最新の .NET 機能とパターンを活用しています。
SDK を使用して構築できる ArcGIS Pro の拡張パターンは 4 つあります。

* モジュール アドイン (.esriAddinX ファイル) - 新しいツールや機能を構築するための広範な ArcGIS Pro カスタマイゼーション機能を提供します。これらのカスタマイズは、簡単に共有およびインストールできる単一の圧縮された zip ファイルにパッケージ化されています。

* 構成管理 (.proConfigX ファイル) - 従来のモジュール アドインのすべての機能に加えて、ArcGIS Pro UI とユーザーエクスペリエンスの追加カスタマイズを提供します。

* プラグイン データソース (.esriPlugin) - 開発者が ArcGIS Pro とカスタム データソースの統合を構築できるようにする特化型パターンです。 

* CoreHost アプリケーション (.exe) - 64 ビットのジオデータベースとジオメトリにアクセスするための ArcGIS Pro アセンブリのサブセットを使用して、スタンドアロンの WPF およびコンソール アプリケーションを構築するための、もう 1 つの特別なパターンです。

それでは、それぞれのパターンを見ていきましょう。

<!--
### Module Add-in
-->
## モジュール アドイン
<!--
The module add-in is the most popular extensibility pattern as it provides the developer with flexibility and many capabilities.  Use the add-in pattern to create new tools and commands with custom functionality which access the Pro APIs, geoprocessing tools, modify the Pro Ribbon by creating custom tabs and add/move/remove tools, and make a workflow in Pro more efficient.

The development of a module add-ins is discussed in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) document, where foundational concepts are introduced for new developers.  Add-ins are normally intended for more focused functionality, such as a specific tool or set of tools, a specific UI customization or a custom workflow.

Opportunities with add-ins:
* Powerful, and provide most of what your users are looking for  
* Developers can customize the UI by building new custom tools, buttons and panes
* Build custom processes with .NET
* Integrate third party libraries

_Screenshot of the [QA Review Tool SDK Sample](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/QAReviewTool) 
![ArcGIS Pro Add-In](https://user-images.githubusercontent.com/16566600/171522889-9d7173ad-8b51-467e-aaa1-3a3daebd837d.jpg)_


Considerations for using one of the more specialized SDK patterns:
* Do you need full control over Pro's start-up process?  >> Explore Managed configurations
* Do you have a data format that you want to use as a layer or table?  >>  Explore Plugin datasources 
* Do you need to run a scheduled geodatabase process?  >> Explore CoreHost apps


-->
モジュール アドインは、開発者に柔軟性と多くの機能を提供するため、最も人気のある拡張パターンです。アドイン パターンを使用して、ArcGIS Pro API、ジオプロセシング ツールにアクセスするカスタム機能を持つ新しいツールやコマンドを作成したり、カスタム タブや追加/移動/削除ツールを作成して ArcGIS Pro リボンを変更したり、ArcGIS Pro のワークフローをより効率的にすることができます。

モジュール アドインの開発については、[ProConcepts: フレームワーク](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework) ドキュメントで、新規開発者向けに基礎となるコンセプトが紹介されています。 アドインは通常、特定のツールまたはツールセット、特定の UI カスタマイズ、カスタム ワークフローなど、より焦点を絞った機能を目的としています。

アドインがもたらす可能性
* 強力で、ユーザーが求めているもののほとんどを提供することができます。 
* 開発者は、新しいカスタム ツール、ボタン、ペインを構築することにより、UI をカスタマイズすることができます。
* .NET を使用したカスタム プロセスの構築
* サードパーティー ライブラリーの統合

_[QA Review Tool SDK サンプル](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/QAReviewTool) のスクリーンショット_
![ArcGIS Pro Add-In](https://user-images.githubusercontent.com/16566600/171522889-9d7173ad-8b51-467e-aaa1-3a3daebd837d.jpg)


より専門的な SDK のパターンを使用する場合の考慮事項。
* ArcGIS Pro のスタートアップ プロセスを完全に制御する必要がある場合 >> 構成管理を検討
* レイヤーまたはテーブルとして使用したいデータフォーマットがある場合 >> プラグイン データソースを検討
* スケジュールされたジオデータベース プロセスを実行する必要がある場合 >> CoreHost アプリケーションを検討

<!--
### Managed Configuration
-->
### 構成管理
<!--
Managed Configurations are discussed in detail in the [ProConcepts Configurations](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations) document.

Opportunities with managed configurations:
* _Branding of the Pro UI_ – you can create a highly customized UI and start-up user experience for Pro, with a custom splash screen, start up page, application icon, and more
* _Conditional / role-based customization_ – allows you to build logic into the Pro start-up experience and tailor the Pro UI ribbon based on conditions, logins, etc.
* _Add-in capabilities_ – configurations provide the standard customization capabilities of add-ins
* _Control over add-ins_ – you can choose how and which add-ins are loaded in Pro

_Screenshot of the [ConfigWithStartWizard SDK Sample](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithStartWizard)_
![ArcGIS Pro Configuration](https://user-images.githubusercontent.com/16566600/171525209-825e089c-b682-40c6-afbd-3d4e24c1eba4.jpg)


In addition to the above managed configuration sample, the [ConfigWithMap configuration sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap), provides developers with a view of all of the unique UI/UX capabilities possible with the pattern.  You can also consult the ProGuide

Also with configurations, developers can provide a single configuration that support multiple user roles. Although only one managed configuration can be used per Pro session, the same Pro session can include multiple add-ins.  This can provide more flexible extensibility options within your Pro sessions. Also, as a managed configuration can define the loading order of add-ins, this allows you another level of control over how those add-ins get used and displayed within the Pro UI.  

This brings up the topic of how to implement a solution with multiple add-ins, which you may want to do in order to enhance the capabilities of an existing add-in, or perhaps incrementally release functionality across a set of add-ins.  This is described in the [ProConcepts Advanced Topics](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics) document.  In that document you can also find guidance on controlling the startup of your configuration and different options for handling it such as registry settings or a desktop shortcut.  

For a walk-through on creating your first configuration, see the [ProGuide Configurations](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-Configurations) document.


-->
構成管理については、[ProConcepts: 構成管理](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Configurations) のドキュメントで詳しく説明されています。

構成管理を使用すると、次のような利点があります。
* _ArcGIS Pro UI のブランディング_ - カスタムのスプラッシュ画面、スタートアップ ページ、アプリケーション アイコンなど、高度にカスタマイズされた UI と ArcGIS Pro のスタートアップ ユーザー エクスペリエンスを作成することができます。
* _条件/ロールベースのカスタマイズ_ - ArcGIS Pro のスタートアップ エクスペリエンスにロジックを組み込んで、条件、ログインなどに基づいて ArcGIS Pro の UI リボンを調整することができます。
* _アドイン機能_ - 設定により、アドインの標準的なカスタマイズ機能が提供されます。
* _アドインのコントロール_ - ArcGIS Pro でどのように、どのアドインを読み込むかを選択できます。

_[ConfigWithStartWizard SDK サンプル](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithStartWizard)のスクリーンショット_
![ArcGIS Pro Configuration](https://user-images.githubusercontent.com/16566600/171525209-825e089c-b682-40c6-afbd-3d4e24c1eba4.jpg)


上記の構成管理のサンプルに加え、[ConfigWithMap 構成サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap) では、このパターンで可能なユニークな UI/UX 機能のすべてを開発者に提供しています。また、ArcGIS Pro のガイドも参照してください。

また、構成管理では、開発者は複数のユーザー ロールをサポートする単一の構成を提供することができます。ArcGIS Pro セッションごとに使用できる構成は 1 つだけですが、同じ ArcGIS Pro セッションに複数のアドインを含めることができます。これにより、ArcGIS Pro セッションでより柔軟な拡張性オプションを提供できます。また、構成管理ではアドインのロード順序を定義できるため、ArcGIS Pro UI でのアドインの使用方法と表示方法を別のレベルで制御することができます。 

既存のアドインの機能を強化するため、または一連のアドインの機能を段階的にリリースするために、複数のアドインを使用してソリューションを実装する方法については、[ProConcepts: Advanced Topics](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics) ドキュメントで説明されています。このドキュメントでは、構成の起動を制御する方法、およびレジストリ設定やデスクトップ ショートカットなど、設定を処理するためのさまざまなオプションについても説明されています。 

最初の構成を作成する際の手順については、[ProGuide: 構成管理](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Configurations) ドキュメントを参照してください。


<!--
### Plugin Datasource
-->
### プラグイン データソース
<!--
Plugin datasources provide custom data integration with Pro.  Developers can use this to bring their own custom dataset into Pro and use them like read-only feature layers or tables.  Also, plugin datasources allow developers to integrate data sources like relational databases such as MySQL, non-relational databases and other proprietary and file-based data stores such as image files and GPS data.

Access to your data in Pro is in the form of tables or feature classes, and is read-only.  You can interact with the data in standard ways in Pro, although to edit your custom data, you would need to develop your own tools in Pro.

_Screenshot of the [ProDataReader SDK Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin/ProDataReader)_ 
![ArcGIS Pro Plugin Datasource](https://user-images.githubusercontent.com/16566600/171680405-e8356408-343c-46fd-bc60-096fb04e5ff0.jpg)


For details, see the [ProConcepts Plugin Datasources](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Plugin-Datasources) and the [ProGuide Plugin Datasource](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-Plugin-Datasources) documents.

You can find all the [plugin datasource samples here](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin) as well.


-->
プラグイン データソースは、ArcGIS Pro とのカスタムデータ統合を提供します。開発者はこれを使用して、独自のカスタム データセットを ArcGIS　Pro に取り込み、読み取り専用のフィーチャ レイヤーやテーブルのように使用することができます。また、プラグイン データソースにより、開発者は MySQL などのリレーショナル データベース、非リレーショナル データベース、画像ファイルや GPS データなどの独自データやファイルベースのデータストアなどのデータソースを統合することができます。

ArcGIS Pro でのデータへのアクセスは、テーブルまたはフィーチャクラスの形式で行われ、読み取り専用となります。ArcGIS Pro では、標準的な方法でデータを操作できますが、カスタム データを編集するには、ArcGIS Pro で独自のツールを開発する必要があります。

_[ProDataReader SDK サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin/ProDataReader) のスクリーンショット_
![ArcGIS Pro Plugin Datasource](https://user-images.githubusercontent.com/16566600/171680405-e8356408-343c-46fd-bc60-096fb04e5ff0.jpg)


詳しくは、[ProConcepts: Plugin Datasources](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Plugin-Datasources) および [ProGuide: Plugin Datasource](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Plugin-Datasources) のドキュメントをご覧ください。

[プラグイン データソースのサンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Plugin) にも解説があります。

<!--
### CoreHost Application
-->
### CoreHost アプリケーション
<!--
The last pattern is the CoreHost Application, which allows developers to build standalone console and WPF applications with access to Pro’s Geodatabase and Geometry API functionality. To run these apps, ArcGIS Pro needs to be installed on the machine, but there’s no interaction with the Pro UI required to run and use the .exe application.  

As described in the  document, it's important to remember that the API access is limited to ArcGIS.Core with its 64-bit access to the Geodatabase and Geometry classes. CoreHost apps can be used for scheduled geodatabase update routines or viewing and updating tables in standalone mode.

_Screenshot of the [CoreHostGDB SDK Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost/CoreHostGDB)_ 
![ArcGIS Pro CoreHost Apps](https://user-images.githubusercontent.com/16566600/171685025-a2346db3-75a5-4a09-9f19-afc2484352bf.jpg)


See the [ProConcepts CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) document for information and resources.
You can find all the [CoreHost App samples here](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost) as well.


**For further information on the four patterns** -- Explore the ArcGIS Pro SDK [Documentation site](https://github.com/esri/arcgis-pro-sdk/wiki) and the [Approaches for Pro Extensibility](https://devsummit2022.esri.com/flow/esri/epcds/2022devsummitproceedings/page/proceedings/session/1645210557903001j78e) session, one of the many [Dev Summit 2022 Technical Sessions](https://www.esri.com/arcgis-blog/products/arcgis-pro-net/developers/arcgis-pro-sdk-sessions-available-from-dev-summit-2022/).



-->
最後のパターンは CoreHost アプリケーションで、開発者は ArcGIS Pro の Geodatabase および Geometry API 機能にアクセスするスタンドアロン コンソールおよび WPF アプリケーションを構築することができます。これらのアプリケーションを実行するには、ArcGIS Pro がマシンにインストールされている必要がありますが、.exe アプリケーションを実行して使用するために必要な ArcGIS Pro UI のインタラクションはありません。 

ドキュメントに記載されているように、API アクセスは Geodatabase クラスおよび Geometry クラスへの 64 ビット アクセスを持つ ArcGIS.Core に限定されています。CoreHost アプリケーションは、スケジュールされたジオデータベースの更新ルーチンや、スタンドアロン モードでのテーブルの表示や更新に使用することができます。

_[CoreHostGDB SDK サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost/CoreHostGDB) のスクリーンショット_
![ArcGIS Pro CoreHost Apps](https://user-images.githubusercontent.com/16566600/171685025-a2346db3-75a5-4a09-9f19-afc2484352bf.jpg)


情報およびリソースについては、[ProConcepts: CoreHost](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/proconcepts-CoreHost) ドキュメントを参照してください。
[CoreHost アプリケーションのサンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost) にも解説があります。


**4つのパターンの詳細について** -- ArcGIS Pro SDK の [ドキュメント サイト](https://github.com/EsriJapan/arcgis-pro-sdk/wiki) および [Developer Summit 2022 Technical Sessions](https://www.esri.com/arcgis-blog/products/arcgis-pro-net/developers/arcgis-pro-sdk-sessions-available-from-dev-summit-2022/) の中の [Approaches for Pro Extensibility](https://devsummit2022.esri.com/flow/esri/epcds/2022devsummitproceedings/page/proceedings/session/1645210557903001j78e) セッションを参照してください。
<!--
## Programming Patterns
-->
## プログラミング パターン

<!--
This section provides general information on some of the programming patterns used with the Pro SDK and links to resources.

-->
このセクションでは、ArcGIS Pro SDK で使用されるいくつかのプログラミング パターンに関する一般的な情報およびリソースへのリンクを紹介します。

<!--
### WPF and MVVM
-->
### WPF と MVVM

<!--
The ArcGIS Pro SDK is built on Microsoft .NET.  Development is performed within the Microsoft Visual Studio Integrated Development Environment (IDE) using [Windows Presentation Foundation (WPF)](https://www.visualstudio.com/vs/wpf/) which provides capabilities for modern desktop application development.  Along with WPF, a best practice pattern used with the SDK is Model-View-ViewModel (MVVM). These patterns can be seen implemented within the Pro SDK documentation and samples.
-->
ArcGIS Pro SDK は、Microsoft .NET をベースに構築されています。 開発は Microsoft Visual Studio 統合開発環境（IDE）内で、最新のデスクトップ アプリケーション開発のための機能を提供する [Windows Presentation Foundation (WPF)](https://www.visualstudio.com/vs/wpf/) を使用して実行されます。WPF とともに、SDK で使用されるベストプラクティスのパターンは、Model-View-ViewModel (MVVM) です。これらのパターンは、ArcGIS Pro SDK のドキュメントとサンプルで実装方法を確認できます。

<!--
MVVM is a popular design pattern for XAML-based development and separates the UI components of your add-in from the data and business logic components.  The Pro SDK uses MVVM to implement custom panes, dockpanes, dialogs, property sheets, and embedded controls. The ArcGIS Pro SDK item templates generate much of the required code for the MVVM pattern.  A good introduction is provided in this [Microsoft document](https://docs.microsoft.com/en-us/windows/uwp/data-binding/data-binding-and-mvvm), which describes the benefits.  There are other good sources of information on the MVVM pattern on the web, and the [ProConcept Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) doc provides important guidance for implementing with the SDK.
-->
MVVM は、XAML ベースの開発でよく使われるデザイン パターンで、アドインの UI コンポーネントとデータおよびビジネス ロジックのコンポーネントを分離します。 ArcGIS Pro SDK では、MVVM を使用してカスタム ペイン、ドックペイン、ダイアログ、プロパティシート、および埋め込みコントロールを実装します。ArcGIS Pro SDK のアイテム テンプレートは、MVVM パターンに必要なコードの大部分を生成します。この [Microsoft ドキュメント](https://docs.microsoft.com/ja-jp/windows/uwp/data-binding/data-binding-and-mvvm) は、その利点について説明している良い入門書です。また、[ProConcept: フレームワーク](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework) では、SDK で実装するための重要なガイダンスを提供しています。

<!--
### Desktop Application Markup Language (DAML)
-->
### デスクトップ アプリケーション マークアップ言語 (DAML)

<!--
Desktop Application Markup Language, DAML, is introduced and discussed in depth in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#introduction-to-daml-desktop-application-markup-language) document. DAML is defined in an add-in project's Config.daml file. It is used to declare the buttons, tools, menus, tabs and other controls that will be positioned on the Pro ribbon and UI in general.  As Pro starts, its UI is updated based on the DAML code from your item templates and other elements you've defined in the Config.daml of your add-in. 

-->
デスクトップ アプリケーション マークアップ言語 (DAML) は、[ProConcepts: フレームワーク](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#introduction-to-daml-desktop-application-markup-language) ドキュメントで詳しく説明されています。DAML は、アドイン プロジェクトの Config.daml ファイルで定義されます。これは、ArcGIS Pro のリボンや UI に配置されるボタン、ツール、メニュー、タブ、その他のコントロールを宣言するために使用されます。ArcGIS Pro が起動すると、アイテム テンプレートからの DAML コードと、アドインの Config.daml で定義したその他の要素に基づいて、UI が更新されます。

<!--
With the Config.daml, you can also develop contextual behavior in the Pro UI using States and Conditions.  These are introduced in their own section in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#declaring-state-and-condition) document, and there is a walk-through provided in the [ProGuide Code Your Own States and Conditions](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Code-Your-Own-States-and-Conditions).
-->
Config.daml を使用すると、State と Conditions を使用して ArcGIS Pro UI のコンテキスト動作を開発することもできます。これらについては、[ProConcepts: フレームワーク](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#declaring-state-and-condition) のドキュメントのセクションで紹介されており、[ProGuide Code Your Own States and Conditions](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Code-Your-Own-States-and-Conditions) でウォークスルーが提供されています。

<!--
### Asynchronous Programming
-->
### 非同期プログラミング

<!--
One of the key features of the Pro SDK is asynchronous development.  Coming from traditional Desktop development, this is an important capability and pattern to implement to keep the UI responsive and build a great user experience.

The best resources to get started with are the [Working with Multithreading in ArcGIS Pro](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#working-with-multithreading-in-arcgis-pro) section of the ProConcepts Framework document, and building on that is the [ProConcepts Asynchronous Programming in ArcGIS Pro](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Asynchronous-Programming-in-ArcGIS-Pro) document.  

It is important to become familiar with using the [QueuedTask class](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#using-queuedtask). Most of your code will be executed using QueuedTask and will run in the background on Pro's Main CIM Thread (MCT), also called the background or worker thread. Functionality executed using QueuedTask is "queued" and executed _sequentially_ in the background, leaving the UI responsive. Whatever is being executed on the QueuedTask must complete before anything else on the QueuedTask can be executed. Your functionality will execute asynchronously _but_ in a predictable, sequential, order which is crucial when coding multi-step workflows.

Microsoft also has a number of resources including [this article](https://docs.microsoft.com/en-us/dotnet/csharp/async) on asynchronous programming. 

-->
ArcGIS Pro SDK の主な機能の 1 つに非同期開発があります。従来のデスクトップ開発では、UI の応答性を維持し、優れたユーザー エクスペリエンスを構築するために、これは重要な機能であり、実装すべきパターンです。

「ProConcepts: フレームワーク」のドキュメントの [ArcGIS Pro でのマルチスレッドの操作](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#arcgis-pro-%E3%81%A7%E3%81%AE%E3%83%9E%E3%83%AB%E3%83%81%E3%82%B9%E3%83%AC%E3%83%83%E3%83%89%E3%81%AE%E6%93%8D%E4%BD%9C) セクションや、それをベースにした [ProConcepts: ArcGIS Pro での非同期プログラミング](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Asynchronous-Programming-in-ArcGIS-Pro) ドキュメントが最適なリソースとなります。 

[QueuedTask クラス](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework#queuedtask-%E3%81%AE%E4%BD%BF%E7%94%A8) の使い方に慣れることが重要です。ほとんどのコードは QueuedTask を使用して実行され、バックグラウンドまたはワーカスレッドとも呼ばれる ArcGIS Pro のメイン CIM スレッド（MCT）上でバックグラウンドで実行されます。QueuedTask を使用して実行される機能は "キュー" に入れられ、バックグラウンドで逐次実行され、UI は反応したままです。QueuedTask 上で実行されているものは、QueuedTask 上で他のものが実行される前に完了する必要があります。この機能は、非同期で実行されますが、予測可能で連続的な順序で実行されます。

Microsoft は、非同期プログラミングについて、[このドキュメント](https://docs.microsoft.com/ja-jp/dotnet/csharp/async) を含む多くのリソースを提供しています。

<!--
### Styling
-->
### スタイル

<!--
The Pro SDK provides a number of styles, brushes, and colors that you can use in your custom UIs. Use the ArcGIS Pro SDK styles on your WPF UI elements to the greatest extent possible to have your add-ins blend in with Pro.  Pro styles will automatically flip to the correct color scheme whenever the corresponding light or dark theme of Pro is changed. The resources listed below provide specifics to consider on styling the main WPF controls with Pro styles in a custom UI:
-->
ArcGIS Pro SDK には、カスタム UI で使用できる多数のスタイル、ブラシ、およびカラーが用意されています。アドインが ArcGIS Pro に溶け込むように、可能な限り WPF UI 要素に ArcGIS Pro SDK のスタイルを使用してください。ArcGIS Pro の対応するライトまたはダーク テーマを変更すると、ArcGIS Pro スタイルは自動的に正しい配色に切り替わります。以下のリソースでは、カスタム UI でメインの WPF コントロールを ArcGIS Pro スタイルでスタイリングする際に考慮すべき詳細を説明しています。

<!--
* [ProGuide Style Guide](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-style-guide) – This ProGuide provides styling considerations for each of the different WPF UI controls.
* [Esri Brushes](https://ArcGIS.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html) – This page lists the Esri XAML brushes.
* [Esri Colors](https://ArcGIS.github.io/arcgis-pro-sdk/content/brushescolors/colors.html) – This page lists the Esri XAML colors.
* [ProGuide – Applying Custom Styles](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-applying-custom-styles) – This ProGuide provides a walk-through of custom styling to support both light and dark themes.
* [Custom Styling community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CustomStyling) – This community sample provides a dockpane with a custom Pro user control which has been styled to support both light and dark themes.

-->
* [ProGuide: Style Guide](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/proguide-style-guide) – この ProGuide では、異なる WPF UI コントロールのそれぞれのスタイリングに関する考慮事項を説明しています。
* [Esri Brushes](https://ArcGIS.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html) – このページでは、Esri XAML ブラシの一覧を表示します。
* [Esri Colors](https://ArcGIS.github.io/arcgis-pro-sdk/content/brushescolors/colors.html) – このページでは、 Esri XAML カラーの一覧を表示します。
* [ProGuide: Applying Custom Styles](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/proguide-applying-custom-styles) – この ProGuide では、ライトとダークの両方のテーマをサポートするカスタム スタイリングのウォークスルーを提供しています。
* [Custom Styling コミュニティ サンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CustomStyling) – このコミュニティ サンプルでは、ライトとダークの両方のテーマをサポートするようにスタイリングされたカスタム ArcGIS Pro ユーザー コントロールを備えたドックペインを提供しています。

<!--
### Esri Cartographic Information Model
-->
### Esri Cartographic Information Model

<!--
The Esri Cartographic Information Model, or CIM, is a map content specification used to document how information that describes various project components is persisted when saved, read, referenced, or opened.  The specification is represented as JSON and is used for maps, scenes, layouts, layers, symbols, and styles in ArcGIS applications and APIs.  

A good introduction to using the CIM with the SDK can be found in this Dev Summit technical session with [slides](http://www.esri.com/content/dam/esrisites/en-us/events/conferences/2020/developer-summit/enhancing-the-managed-api-using-the-cim.pdf) and [video](https://www.youtube.com/watch?v=pfhNawGFc7M&list=PLaPDDLTCmy4Ys8vfmC7DbX3FHSsyosvh7&index=125&t=0s).  Also, an SDK guide that walks through a workflow in getting started working with the CIM is the [ProGuide Templates](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Templates) document.  Also, the [ArcGIS.Core.CIM Namespace in the API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic44.html) provides a list of CIM objects.

Also, see the [CIM Resources](https://github.com/Esri/arcgis-pro-sdk/wiki/CIM-Resources) document for links to other CIM resources.

-->
Esri Cartographic Information Model (CIM) は、さまざまなプロジェクトのコンポーネントを記述する情報を、保存、読み取り、参照、または開く際にどのように保持するかを文書化するために使用されるマップ コンテンツの仕様です。この仕様は JSON で表され、ArcGIS アプリケーションおよび API のマップ、シーン、レイアウト、レイヤー、シンボル、およびスタイルに使用されます。 

CIM を SDK で使用する方法については、Developer Summit のテクニカル セッションの [スライド](http://www.esri.com/content/dam/esrisites/en-us/events/conferences/2020/developer-summit/enhancing-the-managed-api-using-the-cim.pdf) と [ビデオ](https://www.youtube.com/watch?v=pfhNawGFc7M&list=PLaPDDLTCmy4Ys8vfmC7DbX3FHSsyosvh7&index=125&t=0s) で紹介されています。また、CIM の使用を開始する際のワークフローを説明する SDK ガイドとして、[ProGuide: Templates](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Templates) ドキュメントがあります。 また、[ArcGIS.Core.CIM Namespace in the API Reference](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic44.html) には、CIM オブジェクトのリストが記載されています。

また、他の CIM リソースへのリンクについては、[CIM リソース](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/CIM-Resources) ドキュメントを参照してください。

<!--
### Implementing Licensing
-->
### ライセンシングの実装

<!--
In some cases, such as productizing an add-in or configuration that you wish to sell, it will be important to consider a licensing approach and manage access to your add-in.

As a Pro add-in developer, you are free to build your own licensing mechanism in .NET, or you can also acquire and integrate third-party .NET licensing components.  Many third-party options exist which you can research and choose from.

In terms of migration, if you developed a licensing approach for your traditional Desktop add-in, it is possible that you may be able to leverage that approach for your new Pro add-in.  

In terms of implementation, there are two approaches – one for add-ins, and one for configurations.

**Module Add-ins:**  For add-ins, you have API access to control the enabling and disabling of your add-in UI components on the Pro ribbon using the [IExtensionConfig](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic10297.html) interface.  The resources for learning include the [ProGuide: License Your Add-In](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-License-Your-Add-in) document, and the associated [Licensing Community Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/Licensing).

**Managed configurations:**  For configurations, you have API access to the [OnValidateLicense](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations#onvalidatelicense) override which gives the configuration a chance to perform a license check at start-up.  If the check returns false, this will terminate the application startup and the Pro application will shut down.  See the [ProConcepts Configurations](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations) document for further information.


-->
アドインや設定を製品化して販売したい場合など、ライセンス方式を検討し、アドインへのアクセスを管理することが重要になる場合があります。

ArcGIS Pro アドイン開発者は、.NET で独自のライセンシング メカニズムを自由に構築することができます。また、サードパーティの .NET ライセンス コンポーネントを入手して統合することもできます。多くのサードパーティ製オプションが存在するので、調査して選択することができます。

移行に関しては、従来の Desktop アドインのためにライセンス アプローチを開発した場合、新しい ArcGIS Pro アドインにそのアプローチを活用できる可能性があります。 

実装に関しては、アドイン用と構成管理用の2つのアプローチがあります。

**モジュール アドイン:** アドインについては、[IExtensionConfig](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic10297.html) インターフェースを使用して、ArcGIS Pro リボン上のアドイン UI コンポーネントの有効化と無効化を制御する API アクセスがあります。 学習用のリソースとしては、[ProGuide: License Your Add-In](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-License-Your-Add-in) ドキュメント、および関連する [Licensing コミュニティ サンプル](https://github.com/EsriJapan/arcgis-pro-sdk-community-samples/tree/master/Framework/Licensing) があります。

**構成管理:** 構成管理については、起動時にライセンスチェックを行う機会を構成管理に与える [OnValidateLicense](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Configurations#onvalidatelicense) オーバーライドへの API アクセスがあります。チェックが false を返した場合、アプリケーションの起動が終了し、ArcGIS Pro アプリケー ションはシャットダウンします。 詳細については、[ProConcepts: 構成管理](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Configurations) ドキュメントを参照してください。


<!--
## Learning the Pro SDK
-->
### ArcGIS Pro SDK の学習

<!--
The following are links to resources in getting started and learning the Pro SDK.

* [**Documentation**](https://github.com/esri/arcgis-pro-sdk/wiki) - This is the site you are currently on. Consult the Table of Contents along the right-hand margin for the many ProConcept and ProGuide documents, code snippets, and other resource links.  Tip: When getting started, review the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) document first.

* [**API Reference**](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic1.html) – The complete ArcGIS Pro API reference.

* [**Tutorials**](https://developers.arcgis.com/documentation/arcgis-add-ins-and-automation/arcgis-pro/#tutorials) - The Pro SDK tutorials offer easy, walk-through steps for getting started building add-ins with code samples.

* [**Code Samples**](https://github.com/esri/arcgis-pro-sdk-community-samples) – Use the many ready-to-compile samples to get started and understand best practices.  You can also integrate the samples into your own project.  Samples are categorized by Pro functional area – Framework, Content, Editing, Geodatabase, etc. following the SDK topic areas seen in the documentation.  Also, download the [sample data](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases) for use with the samples. There is a helpful guide on how to begin to use the samples [here](https://github.com/Esri/arcgis-pro-sdk-community-samples/wiki/ProConcepts-ArcGIS-Pro-Add-in-Samples).

* [**Code Snippets**](https://github.com/esri/arcgis-pro-sdk/wiki/ProSnippets) – This is the full listing of code snippets by SDK topic area.

* [**FAQ**](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ) – Be sure to review the “Migration from 10x” section.

* [**ArcGIS Pro SDK Group on the Esri Community**](https://community.esri.com/t5/arcgis-pro-sdk-questions/bd-p/arcgis-pro-sdk-questions) – This is the Pro SDK developer community space on the Esri Community.  Collaborate with the community, post your questions and search by keyword for existing threads from earlier posts which can help guide you to previously answered question threads.  You can also post your feedback and requests for new SDK features. 

* [**Videos**](https://community.esri.com/t5/arcgis-pro-sdk-videos/bd-p/arcgis-pro-sdk-videos) – Here you can find a series of playlists on the Pro SDK Community with the recordings of technical sessions from past Esri Developer Summits, hosted on YouTube and the Esri Videos channel.

* [**Blog posts**](https://www.esri.com/arcgis-blog/?s=#ArcGIS+Pro&products=arcgis-pro-net) – The ArcGIS Blog and Esri Community group above contain helpful updates and resource links.


-->
以下は、ArcGIS Pro SDK の使用開始と学習におけるリソースへのリンクです。

* [**ドキュメント**](https://github.com/EsriJapan/arcgis-pro-sdk/wiki) - 現在ご覧になっているサイトです。ProConcept と ProGuide のドキュメント、コードスニペット、およびその他のリソース リンクについては、右側の目次を参照してください。Tips: はじめに、[ProConcepts: フレームワーク](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Framework) のドキュメントを確認してください。

* [**API リファレンス**](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic1.html) - ArcGIS Pro API の完全なリファレンスです。

* [**チューリアル**](https://developers.arcgis.com/documentation/arcgis-add-ins-and-automation/arcgis-pro/#tutorials) - ArcGIS Pro SDK チュートリアルは、コード サンプルを使用してアドインを構築するための簡単な手順を提供します。

* [**コードサンプル**](https://github.com/esri/arcgis-pro-sdk-community-samples) - すぐにコンパイルできる多くのサンプルを使用して、アドインを実行し、ベストプラクティスを理解することができます。また、サンプルを自分のプロジェクトに統合することもできます。サンプルは、ドキュメントにある SDK のトピックに従って、フレームワーク、コンテンツ、編集、ジオデータベースなど、ArcGIS Pro の機能ごとに分類されています。また、サンプルで使用するための[サンプルデータ](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases) をダウンロードしてください。サンプルを使い始めるには、[こちら](https://github.com/EsriJapan/arcgis-pro-sdk-community-samples/wiki/ProConcepts-ArcGIS-Pro-Add-in-Samples) が参考になります。

* [**コードスニペット**](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProSnippets) - SDK のトピックごとのコードスニペットの完全なリストです。

* [**FAQ**](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/FAQ) - 「Migration from 10x」セクションを必ずご確認ください。

* [**Esri Community の ArcGIS Pro SDK グループ**](https://community.esri.com/t5/arcgis-pro-sdk-questions/bd-p/arcgis-pro-sdk-questions) - Esri Community の ArcGIS Pro SDK 開発者コミュニティ スペースです。コミュニティとのコラボレーション、質問の投稿、キーワード検索による過去のスレッドの質問回答の確認ができます。また、新しい SDK の機能に関するフィードバックや要望を投稿することもできます。

* [**ビデオ**](https://community.esri.com/t5/arcgis-pro-sdk-videos/bd-p/arcgis-pro-sdk-videos) - 過去の Esri Developer Summits の技術セッションを録画した ArcGIS Pro SDK コミュニティのプレイリストを YouTube と Esri Videos チャンネルで見ることができます。

* [**ブログ記事**](https://www.esri.com/arcgis-blog/?s=#ArcGIS+Pro&products=arcgis-pro-net) - 左記の ArcGIS ブログと Esri Community グループには、役立つ最新情報やリソース リンクが掲載されています。

<!--
### User Feedback
-->
### ユーザー フィードバック

<!--
The growth of the Pro SDK is driven by user needs and feedback.  You can send your feedback in a post via the [ArcGIS Pro SDK Group on the Esri Community](https://community.esri.com/t5/arcgis-pro-sdk-questions/bd-p/arcgis-pro-sdk-questions) or post a new idea to the [ArcGIS Pro Ideas](https://community.esri.com/t5/arcgis-pro-ideas/idb-p/arcgis-pro-ideas) site using the "SDK" label.
-->
ArcGIS Pro SDK の成長は、ユーザのニーズとフィードバックによって推進されます。[Esri Community の ArcGIS Pro SDK グループ](https://community.esri.com/t5/arcgis-pro-sdk-questions/bd-p/arcgis-pro-sdk-questions) を通じてフィードバックを投稿するか、[ArcGIS Pro Ideas](https://community.esri.com/t5/arcgis-pro-ideas/idb-p/arcgis-pro-ideas) サイトに「SDK」ラベルを使用して新しいアイデアを投稿することができます。

<!--
### The ArcGIS Marketplace
-->
### ArcGIS Marketplace

<!--
Esri Partners can list their add-in products on the [ArcGIS Marketplace](https://www.esri.com/en-us/arcgis-marketplace/products?product=ArcGISProAdd-In).  It's also helpful for all Pro users to explore the listing for ideas on available products and opportunities with ArcGIS Pro add-ins built with the SDK.
-->
Esri パートナーは、自社のアドイン製品を [ArcGIS Marketplace](https://www.esri.com/ja-jp/arcgis-marketplace/products) に公開することができます。また、すべての ArcGIS Pro ユーザは、SDK を使用して構築された ArcGIS Pro アドインで利用可能な製品や機会に関するアイデアを得るために、このリストを探索することができます。

<!--
### ArcGIS Pro Trial
-->
### ArcGIS Pro トライアル

<!--
If you’re in need of an ArcGIS Pro trial to get started, you can register for a [free trial here](http://www.esri.com/en/arcgis/products/arcgis-pro/trial).
-->
ArcGIS Pro を使い始めるためにトライアルが必要な場合は、[無料トライアル](https://www.esrij.com/products/trials/) にお申込みください。

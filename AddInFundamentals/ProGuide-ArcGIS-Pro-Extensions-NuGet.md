```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          9/28/2021
ArcGIS Pro:    2.9
Visual Studio: 2017, 2019
```
#### ArcGIS Pro Extensions Nuget

<!--
Beginning with ArcGIS Pro 2.4, an ArcGIS Pro Extensions NuGet is available on the Nuget Gallery. [Esri.ArcGISPro.Extensions](https://www.nuget.org/packages/Esri.ArcGISPro.Extensions). The Pro Nuget contains all the Pro API assemblies needed to compile your Add-ins and Configurations. Use of file-based references will work in your Add-ins without change and we will continue to use file-based references as the default behavior of the Pro SDK templates when creating new Add-ins.
--> 

ArcGIS Pro 2.4以降、ArcGIS Pro Extensions NuGetはNugetギャラリーで利用できます（ [Esri.ArcGISPro.Extensions](https://www.nuget.org/packages/Esri.ArcGISPro.Extensions)）。 Pro Nugetには、アドインと構成をコンパイルするために必要なすべてのPro APIアセンブリが含まれています。ファイルベースの参照の使用は、変更なしでアドインで機能し、新しいアドインを作成するときのPro SDKテンプレートのデフォルトの動作としてファイルベースの参照を引き続き使用します。

<!--
##### In this topic
-->
##### トピック

<!--
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Install instructions](#install-instructions)
  * [Signing Add-ins on a Build Server](#signing-add-ins-on-a-build-server)
* [Using the ArcGIS Pro Extensions NuGet](#using-the-the-arcgis-pro-extensions-nuget)
* [Benefits of the ArcGIS Pro Extension NuGet](#benefits-of-the-arcgis-pro-extension-nuget)
* [Use 2.4 NuGet with older versions of ArcGIS Pro SDK projects](#use-24-nuget-with-older-versions-of-arcgis-pro-sdk-projects)
-->

* [イントロダクション](#イントロダクション)
* [要件](#要件)
* [インストール手順](#インストール手順)
  * [ビルドサーバーでのアドインの署名](#ビルドサーバーでのアドインの署名)
* [ArcGIS Pro Extensions NuGet の使用](#arcgis-pro-extensions-nuget-の使用)
* [ArcGIS Pro Extensions NuGet の利点](#arcgis-pro-extensions-nuget-の利点)
* [古いバージョンの ArcGIS Pro SDK プロジェクトで 2.4 NuGet を使用する](#古いバージョンの-arcgis-pro-sdk-プロジェクトで-24-nuget-を使用する)

***

<!--
### Introduction 
-->
### イントロダクション

<!--
 The ArcGIS Pro Extensions NuGet contains all the Pro API assemblies needed to compile your Add-ins and Configurations and offers an alternate way to reference the ArcGIS Pro assemblies in your add-in and configuration over traditional file based references. To use the Nuget, simply delete out the existing Pro API assembly references and replace them with a reference to the Pro Nuget (per the installation instructions below). The guide will step you through the process of switching out the existing file based references with the Nuget as well as minimum requirements to use the Nuget and some additional benefits of using it as well.
 -->
ArcGIS Pro Extensions NuGetには、アドインと構成をコンパイルするために必要なすべてのPro APIアセンブリが含まれており、アドインと構成でArcGIS Pro アセンブリを参照する従来のファイルベースの参照とは別の方法を提供します。 Nugetを使用するには、既存のPro APIアセンブリ参照を削除し、それらをPro Nugetへの参照に置き換えるだけです（以下のインストール手順を参照）。このガイドでは、Nugetを使用して既存のファイルベースの参照を切り替えるプロセス、Nugetを使用するための最小要件、およびNugetを使用することのいくつかの利点について説明します。

<!--
### Requirements 
-->
### 要件

<!--
The ArcGIS Pro Extensions NuGet will only work with:
* **Visual Studio 2017 update 8 or higher** (Professional, Enterprise, and Community Editions)
* NuGet Package Management format setting in Visual Studio must be `PackageReference`.  
* As of Pro 2.5, .Net Target Framework must be set to 4.8. This is important if you are adding the Nuget to a pre 2.5 add-in project. 
-->
ArcGIS Pro Extensions NuGetは、次でのみ機能します:
**Visual Studio 2017 update 8 以降**（Professional、Enterprise および Community Edition）
* Visual StudioのNuGetパッケージ管理形式の設定は `PackageReference` である必要があります。
* Pro 2.5以降、.Net のターゲット フレームワークは4.8に設定する必要があります。これは、2.5より前のアドインプロジェクトにNugetを追加する場合に重要です。


<!--
The default NuGet Package Management format in Visual Studio needs to be `PackageReference` in order for the ArcGIS Pro Assemblies in the Nuget to be included correctly as references in your add-in or configuration project (the default is `Packages.config` which is incorrect). Within Visual Studio Select "Tools-&gt;Options-&gt;NuGet Package Manager-&gt;General" and change the Default package management format to `PackageReference`: 
-->
NugetのArcGIS Proアセンブリをアドインまたは構成プロジェクトの参照として正しく含めるには、Visual Studioの既定のNuGetパッケージ管理形式を `PackageReference` にする必要があります（デフォルトは `Packages.config` です）。 Visual Studio内で "ツール-&gt;オプション-&gt;NuGet パッケージ マネージャ-&gt;全般"を選択し、既定のパッケージ管理形式を `PackageReference` に変更します。

![PackageReference](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/PackageManager.png)

<!--
This is also covered in Step 4 of the install instructions below. Use of `PackageReference` as the default Package Management format mimics the same semantics for the Nuget assemblies as if `Copy Local=False` were set on the individual assemblies directly. We (you) do **not** want copies of the Nuget assemblies copied into the local add-in Visual Studio project and the Pro assembly cache i.e. `Copy Local=True` semantics which is the default Nuget behavior if the Package Management format is set to `Packages.config`.  Refer to [ArcGIS Pro Assembly references in your project](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) for more information on Pro API assembly references and Copy Local.
-->
これは、以下のインストール手順のステップ4でも説明されています。デフォルトのパッケージ管理形式として `PackageReference` を使用すると、個々のアセンブリに `Copy Local=False` が直接設定されている場合と同じ、Nugetアセンブリのセマンティクスが模倣されます。Nuget アセンブリのコピーをローカル アドインの Visual Studio プロジェクトと Pro アセンブリ キャッシュにコピーすることは**望ましくありません**。つまり、パッケージ管理形式が `Packages.config` に設定されている場合のデフォルトのNuget動作である `Copy Local=True` セマンティクスです。Pro API アセンブリ リファレンスと Copy Local の詳細については [ArcGIS Pro Assembly references in your project](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) を参照してください。

<!--
### Install instructions 
-->
### インストール手順

<!--
The following provides detailed instructions for installing the ArcGIS Pro Extensions NuGet with your Add-In or Configuration project. 
-->
以下に、アドインまたは構成プロジェクトで ArcGIS Pro Extensions NuGet をインストールするための詳細な手順を示します。

<!--
1. In Visual Studio, with your add-in or Configuration project open, expand the References node.
-->
1. Visual Studioで、アドインまたは構成プロジェクトを開いた状態で、[参照]ノードを展開します

<!--
1. Select all the ArcGIS.* assembly references, right click and pick "Remove" from the context menu.  This will remove all the ArcGIS Pro file based references from your project. You are going to replace these references with the ArcGIS Pro Extensions NuGet. (Steps below)
-->
2. すべての ArcGIS.* アセンブリ参照を選択し、右クリックしてコンテキストメニューから[削除]を選択します。これにより、ArcGIS Proファイルベースのすべての参照がプロジェクトから削除されます。これらの参照をArcGIS Pro Extensions NuGetに置き換えます。（以下の手順）

<!--
1. From the Visual Studio Tools menu, select NuGet Package Manager > Package Manager Setting menu item.
-->
3. Visual Studioの[ツール]メニューから、[NuGet パッケージマ ネージャー] > [パッケージ マネージャー設定] メニューを選択します。


<!--
1. In the Options dialog, under NuGet Package Manager, select PackageReference from the drop-down for "Default Package Reference Format".  Click OK to dismiss the Options dialog. 
-->
4. [オプション] ダイアログの [NuGet パッケージ マネージャー]で、[既定のパッケージ管理形式] のドロップダウンから [PackageReference] を選択します。 [OK] をクリックして、[オプション] ダイアログを閉じます。
     ![PackageReferences.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/PackageReferences.png "Package References")

<!--
1. Right click the project node and select "Manage NuGet Packages.." from the context menu. 
-->
5. プロジェクトノードを右クリックし、コンテキストメニューから[NuGet パッケージの管理..]を選択します。

<!--
1. In the NuGet Package Manager dialog, confirm that the Package Source is set to "nuget.org" in the upper right corner. 
-->
6. [NuGet パッケージ マネージャー] ダイアログで、右上隅のパッケージソースが「nuget.org」に設定されていることを確認します。

<!--
1. Select the Browse tab. 
-->
7. [参照] タブを選択します。

<!--
1. Type "ArcGIS Pro Extensions" in the Search text box. 
-->
8. [検索] テキストボックスに「ArcGIS Pro Extensions」と入力します。
    ![SearchNuGetGallery.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/SearchNuGetGallery.png "Search NuGet")

<!--
1. Select the Esri.ArcGISPro.Extensions NuGet package. 
-->
9. Esri.ArcGISPro.Extensions NuGet パッケージを選択します。 

<!--
1. Confirm that the version drop down lists the "Latest Stable xxxx" version.  Click the Install button. 
-->
10. バージョン ドロップダウンに「最新の安定板 xxxx」バージョンが表示されていることを確認します。 [インストール] ボタンをクリックします。
    ![LatestStable.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/LatestStable.png "Latest Stable") 

<!--
1. View the License Agreement and click 'I Accept' assuming you want to complete the download and installation of the ArcGIS Pro Extensions. 
-->
11. ライセンスへの同意を表示し、ArcGIS Pro Extensionsのダウンロードとインストールを完了する場合は、[同意する]をクリックします。

<!--
1. Close the NuGet Package manager dialog. 
-->
12. NuGet パッケージ マネージャー ダイアログを閉じます。

<!--
1. In your Solution Explorer in Visual Studio, expand the References node.  Notice that the Esri.ArcGISPro.Extensions is now listed as a **NuGet reference**.   
-->
13. Visual Studioのソリューション エクスプローラーで、[参照] ノードを展開します。 Esri.ArcGISPro.Extensionsが **NuGet参照** としてリストされていることに注意してください。
   <img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/ReferenceNuGet.png" width="50%">
<!--
1. Compile your Add-in or Configuration project. The compilation will now use the ArcGIS Pro Extensions NuGet. 
  **Note:** if, after adding the Nuget, you do **not** see a package reference but instead see a `packages.config` has been added to the project as well as copies of the ArcGIS Pro API assemblies check your NuGet Package Manager default package format (as explained in Step 4 and in the Requirements section above). Make sure the default package format is set to `PackageReference`. If it **is** set to `PackageReference` check your Visual Studio update level. It must be 8 or better.
  -->
14. アドインまたは構成プロジェクトをコンパイルします。コンパイルでは、ArcGIS Pro Extensions NuGetが使用されます。
  **注：** Nugetを追加した後、パッケージ参照が**表示されない**場合は、代わりに `packages.config` がプロジェクトに追加され、ArcGIS Pro API アセンブリのコピーが表示されます。NuGet パッケージ マネージャーのデフォルトのパッケージ形式（手順4および上記の要件セクションを参照）を確認してください。
  デフォルトのパッケージ形式が `PackageReference` に設定されていることを確認してください。`PackageReference` に設定されている場合は、Visual Studioのupdateレベルを確認してください。update 8 以上である必要があります。

<!--
#### Signing Add-ins on a Build Server 
-->
#### ビルドサーバーでのアドインの署名

<!--
If you sign your add-in or configuration during the compilation process on your build server, you will also need `ArcGISSignAddIn.exe`. This executable is part of the standard ArcGIS Pro installation and is not included with the Nuget. To sign an add-in on a build server configuration, copy ArcGISSignAddIn.exe, and its two dependencies: DADFLib.dll and zlibwapi.dll, to your build server (the folder location is irrelevant just make sure they are copied together). Note: If you do not want to reference `ArcGISSignAddIn.exe` with a fully qualified path make sure whichever folder you copy it and its dependencies to gets added to the server's  `Path` environment variable.  
Alternatively, you can download the [ArcGISSignAddIn.zip](https://github.com/Esri/arcgis-pro-sdk/releases) file from the [ArcGIS Pro SDK Resource download location](https://github.com/Esri/arcgis-pro-sdk/releases).  This zip file contains the files you will need to sign the add-in/configuration on a build server. Unzip to a folder location of your choice and (optionally) add the location to the server's `Path` environment variable. 
-->

ビルドサーバーでのコンパイルプロセス中にアドインまたは構成に署名する場合は、`ArcGISSignAddIn.exe` も必要になります。この実行可能ファイルは、標準のArcGIS Proインストールの一部であり、Nugetには含まれていません。ビルドサーバー構成でアドインに署名するには、ArcGISSignAddIn.exe とその2つの依存関係（DADFLib.dllとzlibwapi.dll）をビルドサーバーにコピーします（フォルダーの場所は関係ありません。これらが一緒にコピーされていることを確認してください）。注：完全修飾パスで `ArcGISSignAddIn.exe` を参照したくない場合は、コピーするフォルダーとその依存関係がサーバーの `Path` 環境変数に追加されていることを確認してください。
または、[ArcGIS Pro SDK リソースのダウンロードページ](https://github.com/Esri/arcgis-pro-sdk/releases) から[ArcGISSignAddIn.zip](https://github.com/Esri/arcgis-pro-sdk/releases) ファイルをダウンロードすることもできます。このzipファイルには、ビルドサーバーでアドイン/構成に署名するために必要なファイルが含まれています。選択したフォルダの場所で解凍し、（オプションで）その場所をサーバーの `Path` 環境変数に追加します。

<!--
### Using the the ArcGIS Pro Extensions NuGet 
-->
### ArcGIS Pro Extensions NuGet の使用 

<!--
The ArcGIS Pro Extensions NuGet is intended for use with ArcGIS Pro add-ins and configurations **only**. As the Nuget contains the Pro public extension apis, it should not be referenced in core host applications and Pro plugins which are intended for use with the ArcGIS.Core geodatabase and geometry apis and not the Pro extensions.   
-->
ArcGIS Pro Extensions NuGet は、ArcGIS Pro のアドインと構成**のみ**での使用を目的としています。Nuget には Pro パブリック エクステンション API が含まれているため、Pro エクステンションではなく ArcGIS.Core のジオデータベースおよびジオメトリ API を使用するコアホスト アプリケーションおよび Pro プラグインで参照しないでください。

<!--
_Technically_ speaking, if a core host application or a Pro Plugin does use the Nuget, it _will still compile_. However, if they reference any of the extension apis (contained in the Nuget) within their code then they will crash at runtime.   
-->
技術的には、コアホスト アプリケーションまたは Pro プラグインが Nuget を使用する場合でも、コンパイルされます。ただし、コード内でエクステンション API（Nugetに含まれている）のいずれかを参照している場合、実行時にクラッシュします。

<!--
### Benefits of the ArcGIS Pro Extension NuGet: 
-->
### ArcGIS Pro Extensions NuGet の利点

<!--
There are a few benefits to using a NuGet package reference over file-based references other than a personal preference of one over the other: 
-->
ファイルベースの参照ではなくNuGetパッケージ参照を使用することには、いくつかの利点があります。

<!--
* **Sharing code**: The Nuget package reference mechanism automatically handles resolving references via each user’s global Nuget cache. This enables sharing code amongst multiple developers, each with potentially different Pro installation locations (eg a D: drive vs a C: drive, etc.). With file based references the file references have to be "fixed" when projects are shared to accommodate the different Pro API assembly paths. 
-->
* **共有コード**：Nugetパッケージ参照メカニズムは、各ユーザーのグローバルNugetキャッシュを介して参照の解決を自動的に処理します。これにより、Proのインストール場所が異なる可能性のある複数の開発者間でコードを共有できます（たとえば、D: ドライブと C: ドライブなど）。ファイルベースの参照では、プロジェクトを共有するときにファイル参照を修正して、さまざまなPro APIアセンブリパスに対応する必要があります。

<!--
* **Build-server and Continuous build scenarios**:  Since the ArcGIS Pro Extensions Nuget replaces the file based Pro assembly references, an installation of ArcGIS Pro is not required to build add-ins and configurations (as the references are self-contained in the Nuget rather than having to be physically located in an `ArcGIS\bin\Extensions` folder). 
-->
* **ビルドサーバーおよび継続的なビルドシナリオ**：ArcGIS Pro Extensions NugetはファイルベースのProアセンブリ参照を置き換えるため、アドインと構成をビルドするためにArcGIS Proをインストールする必要はありません（Nugetでは参照は自己完結型であるため `ArcGIS\bin\Extensions`フォルダーに物理的に配置する必要はありません）。
     <!--
     *  This is for _build_ only. _Registering_ your Add-in always requires the presence of RegisterAddin.exe and a Pro install.
     -->
     * これは_ビルド_専用です。アドインを_登録_するには、常に RegisterAddin.exe と Proのインストールが必要です。
     <!--
     *  If you build an add-in or configuration project without ArcGIS Pro installed, you will get a warning that ArcGIS.Desktop.Framework.xsd schema is not found. This is the schema that is used for the Config.daml file included in the add-in and configuration project. This should not affect the compilation process.    
     -->
     * ArcGIS Proをインストールせずにアドインまたは構成プロジェクトをビルドすると、ArcGIS.Desktop.Framework.xsdスキーマが見つからないという警告が表示されます。これは、アドインおよび構成プロジェクトに含まれるConfig.damlファイルに使用されるスキーマです。これはコンパイルプロセスに影響を与えるものではありません。
          <img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/schemawarning.png"> 
<!--
* **Build add-ins easily against different versions of ArcGIS Pro**:  Assuming that, over time, multiple versions of the ArcGIS Pro Extensions Nuget become available, the NuGet package manager in Visual Studio makes switching between different versions of the NuGet easy to accomplish. On the "Manage Nuget Packages for Solution..." tab select the ArcGIS Pro Extensions Nuget and toggle between available versions using the "**Version:**" combo on the tab.
-->
* **異なるバージョンのArcGIS Proに対して簡単にアドインを構築する**：時間の経過とともに複数のバージョンのArcGIS Pro Extensions Nugetを利用すると仮定すると、Visual StudioのNuGetパッケージマネージャーを使用すると、異なるバージョンのNuGetを簡単に切り替えることができます。 [ソリューションの Nuget パッケージ管理...]タブで、ArcGIS Pro Extensions Nugetを選択し、[**バージョン：**] を使用して使用可能なバージョンを切り替えます。

<!--
### Use 2.4 NuGet with older versions of ArcGIS Pro SDK projects
-->
### 古いバージョンの ArcGIS Pro SDK プロジェクトで 2.4 NuGet を使用する

<!--
If you have an add-in or configuration project that was created with an older version of the Pro SDK (older than 2.3), you can still use the **2.4**&#42; ArcGIS Pro Extensions NuGet by following the steps below to modify your project file. 
-->
古いバージョンのPro SDK（2.3より古い）で作成されたアドインまたは構成プロジェクトがある場合でも、**2.4**&#42; ArcGIS Pro Extensions NuGet を使用して、以下の手順に従ってプロジェクトファイルを変更します。

<!--
1. In Visual Studio in the Solution Explorer, right click the add-in or configuration project node. Select `Unload Project` from the context menu. 
-->
1. Visual Studioのソリューション エクスプローラーで、アドインまたは構成プロジェクト ノードを右クリックします。コンテキストメニューから「プロジェクトのアンロード」を選択します。

<!--
1. After the project is unloaded, right click the project node again to access the context menu. Click `Edit <Project Name>` menu item.   
-->
2. プロジェクトがアンロードされたら、プロジェクト　ノードをもう一度右クリックしてコンテキスト　メニューにアクセスします。プロジェクトの編集メニューをクリックします。
<!--
1. The <ProjectName>.csproj (or .vbproj) file will open in Visual Studio editor. Scroll to the bottom of this file and locate the action that checks for the existence of the Esri.ProApp.SDK.Desktop.targets file within the "Before Build" target. It should look like this:
-->
3. <ProjectName>.csproj（または.vbproj）ファイルがVisual Studioエディターで開かれます。このファイルの一番下までスクロールし、"BeforeBuild" ターゲット内に Esri.ProApp.SDK.Desktop.targets ファイルが存在するかどうかを確認するアクションを見つけます。次のように見えるはずです。

     ```xml
      <Target Name="BeforeBuild">
      <Error Text="C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets not found." Condition="!Exists('C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets')" />
      </Target>
     ```
<!--
1. The Error action above needs to be commented so that it does not execute.  To comment out this, modify these lines so it looks likes the code snippet below:
-->
4. 上記のエラーアクションは、実行されないようにコメントにする必要があります。これをコメントアウトするには、以下のコードスニペットのように変更します。

      ```xml
      <!--<Target Name="BeforeBuild">
      <Error Text="$arcgis$bin\Esri.ProApp.SDK.Desktop.targets not found." Condition="!Exists('$arcgis$bin\Esri.ProApp.SDK.Desktop.targets') AND !Exists('Esri.ArcGISPro.Extensions.targets')" />
      </Target>-->
      ```
<!--
1. Save your edits to the project file.
-->
5. 編集内容をプロジェクトファイルに保存します。

<!--
1. Right click the project node again in Solution Explorer and select `Reload project`.
-->
6. ソリューション エクスプローラーでプロジェクト ノードをもう一度右クリックし、[プロジェクトの再読み込み]を選択します。

<!--
1. Delete the references to the Esri.* Pro assemblies and install the ArcGIS Pro Extensions NuGet using the [Installation Instructions](#install-instructions).
-->
7. Esri.* Pro アセンブリへの参照を削除し、[インストール手順](#インストール手順) を使用してArcGIS Pro Extensions NuGetをインストールします。

<!--
1. Build your project.
-->
8. プロジェクトをビルドします。

<!--
Note: to maintain consistent Add-in desktop versioning you should change the `desktopVersion` in your add-in Config.daml to **2.4**. Consult [ProConcepts Advanced Topics &quot;Add-in-versioning&quot;](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#add-in-versioning) for details.
-->
注：一貫したアドイン デスクトップ バージョン管理を維持するには、アドイン Config.daml の `desktopVersion` を**2.4** に変更する必要があります。詳細については、[ProConcepts Advanced Topics &quot;Add-in-versioning&quot;](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#add-in-versioning) を参照してください。

<!--
* To use the Pro 2.5 Nuget or better you must also change your add-in project .Net Target Framework to **4.8**.
* It is recommended to target the x64 platform when compiling add-ins with ArcGIS Pro 2.8.
-->
* Pro 2.5 Nuget 以降を使用するには、アドイン プロジェクトの .Net ターゲット フレームワークを **4.8** に変更する必要もあります。
* ArcGIS Pro 2.8 でアドインをコンパイルするときは、x64 プラットフォームをターゲットにすることを推奨します。
```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          4/11/2022
ArcGIS Pro:    3.0
Visual Studio: 2022
```
#### ArcGIS Pro Extensions30 NuGet

<!--
An ArcGIS Pro Extensions30 NuGet ([Esri.ArcGISPro.Extensions30](https://www.nuget.org/packages/Esri.ArcGISPro.Extensions30)) is available on the NuGet Gallery. The Pro NuGet contains all the Pro API assemblies needed to compile your Add-ins and Configurations. Use of file-based references will work in your Add-ins without change and we will continue to use file-based references as the default behavior of the Pro SDK templates when creating new Add-ins.

**Note:** At ArcGIS Pro 3.0, there is a new ArcGIS Pro extensions NuGet called Esri.ArcGISPro.Extensions30.  If you are migrating an Add-in or Configuration from 2.x to 3.0 using the [Pro Migration tool](ProConcepts-3.0-Migration-Guide#migrating-to-pro-30), and if the project includes the 2.x NuGet, the NuGet reference will be automatically be updated to Esri.ArcGISPro.Extensions30.
--> 

ArcGIS Pro Extensions30 NuGet ([Esri.ArcGISPro.Extensions30](https://www.nuget.org/packages/Esri.ArcGISPro.Extensions30)) はNuGetギャラリーで利用できます。Pro NuGetには、アドインと構成をコンパイルするために必要なすべてのPro APIアセンブリが含まれています。ファイルベースの参照の使用は、変更なしでアドインで機能し、新しいアドインを作成するときのPro SDKテンプレートのデフォルトの動作としてファイルベースの参照を引き続き使用します。

**ノート:** ArcGIS Pro 3.0 では、新たに Esri.ArcGISPro.Extensions30 という ArcGIS Pro エクステンションの NuGet が追加されました。[Pro Migration ツール](ProConcepts-3.0-Migration-Guide#migrating-to-pro-30) を使用してアドインまたは構成を 2.x から 3.0 に移行する場合、プロジェクトに 2.x の NuGet が含まれていると、その NuGet 参照が自動的に Esri.ArcGISPro.Extensions30 に更新されます。
<!--
##### In this topic
-->
##### トピック

<!--
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Install instructions](#install-instructions)
  * [Signing Add-ins on a Build Server](#signing-add-ins-on-a-build-server)
* [Using the ArcGIS Pro Extensions30 NuGet](#using-the-the-arcgis-pro-extensions30-nuget)
* [Benefits of the ArcGIS Pro Extension NuGet](#benefits-of-the-arcgis-pro-extension-nuget)

-->

* [イントロダクション](#イントロダクション)
* [要件](#要件)
* [インストール手順](#インストール手順)
  * [ビルドサーバーでのアドインの署名](#ビルドサーバーでのアドインの署名)
* [ArcGIS Pro Extensions NuGet30 の使用](#arcgis-pro-extensions-nuget30-の使用)
* [ArcGIS Pro Extensions NuGet の利点](#arcgis-pro-extensions-nuget-の利点)
***

<!--
### Introduction 
-->
### イントロダクション

<!--
 ArcGIS Pro Extensions30 NuGet contains the ArcGIS Pro extension assemblies needed to compile your Add-ins and Configurations for ArcGIS Pro versions 3.0 and higher. The NuGet offers an alternate way to reference the ArcGIS Pro assemblies in your add-in and configuration over traditional file based references. To use the NuGet, simply delete the existing Pro API assembly references and replace them with a reference to the Pro NuGet (per the installation instructions below). The guide will step you through the process of switching out the existing file based references with the NuGet as well as minimum requirements to use the NuGet and some additional benefits of using it as well.
 -->
ArcGIS Pro Extensions30 NuGetには、ArcGIS Pro バージョン 3.0 以降でアドインと構成をコンパイルするために必要な ArcGIS Pro エクステンション アセンブリが含まれています。NuGet はアドインと構成でArcGIS Pro アセンブリを参照する従来のファイルベースの参照とは別の方法を提供します。NuGetを使用するには、既存のPro APIアセンブリ参照を削除し、それらをPro NuGetへの参照に置き換えるだけです（以下のインストール手順を参照）。このガイドでは、Nugetを使用して既存のファイルベースの参照を切り替えるプロセス、NuGetを使用するための最小要件、およびNuGetを使用することのいくつかの利点について説明します。

<!--
### Requirements 
-->
### 要件

<!--
The ArcGIS Pro Extensions30 NuGet will only work with the NuGet Package Management format setting in Visual Studio must be `PackageReference`.  
-->
ArcGIS Pro Extensions30 NuGetは、Visual Studio の NuGet パッケージ管理形式の設定が `PackageReference` である場合のみ動作するようになります。

<!--
The NuGet Package Management format in Visual Studio needs to be `PackageReference` in order for the ArcGIS Pro Assemblies in the NuGet to be included correctly as references in your add-in or configuration project (the default is `Packages.config` which is incorrect). Within Visual Studio Select "Tools-&gt;Options-&gt;NuGet Package Manager-&gt;General" and change the Default package management format to `PackageReference`: 
-->
NuGetのArcGIS Proアセンブリをアドインまたは構成プロジェクトの参照として正しく含めるには、Visual StudioのNuGetパッケージ管理形式を `PackageReference` にする必要があります（デフォルトは `Packages.config` です）。 Visual Studio内で "ツール-&gt;オプション-&gt;NuGet パッケージ マネージャ-&gt;全般"を選択し、既定のパッケージ管理形式を `PackageReference` に変更します。

![PackageReference](https://Esri.github.io/arcgis-pro-sdk/images/ProGuideNuGets/PackageManager.png)

<!--
This is also covered in Step 4 of the install instructions below. Use of `PackageReference` as the default Package Management format mimics the same semantics for the NuGet assemblies as if `Copy Local=False` were set on the individual assemblies directly. We (you) do **not** want copies of the NuGet assemblies copied into the local add-in Visual Studio project and the Pro assembly cache i.e. `Copy Local=True` semantics which is the default NuGet behavior if the Package Management format is set to `Packages.config`.  Refer to [ArcGIS Pro Assembly references in your project](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) for more information on Pro API assembly references and Copy Local.
-->
これは、以下のインストール手順のステップ4でも説明されています。デフォルトのパッケージ管理形式として `PackageReference` を使用すると、個々のアセンブリに `Copy Local=False` が直接設定されている場合と同じ、NuGetアセンブリのセマンティクスが模倣されます。NuGet アセンブリのコピーをローカル アドインの Visual Studio プロジェクトと Pro アセンブリ キャッシュにコピーすることは**望ましくありません**。つまり、パッケージ管理形式が `Packages.config` に設定されている場合のデフォルトのNuGet動作である `Copy Local=True` セマンティクスです。Pro API アセンブリ リファレンスと Copy Local の詳細については [ArcGIS Pro Assembly references in your project](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) を参照してください。

<!--
### Install instructions 
-->
### インストール手順

<!--
The following provides detailed instructions for installing the ArcGIS Pro Extensions30 NuGet with your Add-In or Configuration project. 
-->
以下に、アドインまたは構成プロジェクトで ArcGIS Pro Extensions30 NuGet をインストールするための詳細な手順を示します。

<!--
1. In Visual Studio, with your add-in or Configuration project open, expand the Dependencies > Assemblies node.
-->
1. Visual Studioで、アドインまたは構成プロジェクトを開いた状態で、[依存関係] > [アセンブリ] ノードを展開します

<!--
1. Select all the ArcGIS.* assembly references, right click and pick "Remove" from the context menu. Also select the ESRI.ArcGIS.ItemIndex assembly, right click and pick "Remove".  This will remove all the ArcGIS Pro file based references from your project. You are going to replace these references with the ArcGIS Pro Extensions30 NuGet. (Steps below)
-->
2. すべての ArcGIS.* アセンブリ参照を選択し、右クリックしてコンテキストメニューから[削除]を選択します。また、ESRI.ArcGIS.ItemIndex アセンブリ参照を選択して右クリックし、[削除]を選択します。これにより、ArcGIS Proファイルベースのすべての参照がプロジェクトから削除されます。これらの参照をArcGIS Pro Extensions30 NuGetに置き換えます。（以下の手順）

<!--
1. From the Visual Studio Tools menu, select NuGet Package Manager > Package Manager Setting menu item.
-->
3. Visual Studioの[ツール]メニューから、[NuGet パッケージマ ネージャー] > [パッケージ マネージャー設定] メニューを選択します。


<!--
1. In the Options dialog, under NuGet Package Manager, select PackageReference from the drop-down for "Default Package Reference Format".  Click OK to dismiss the Options dialog. 
-->
4. [オプション] ダイアログの [NuGet パッケージ マネージャー]で、[既定のパッケージ管理形式] のドロップダウンから [PackageReference] を選択します。 [OK] をクリックして、[オプション] ダイアログを閉じます。
     ![PackageReferences.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuideNuGets/PackageReferences.png "Package References")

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
1. Type "ArcGIS Pro Extensions30" in the Search text box. 
-->
8. [検索] テキストボックスに「ArcGIS Pro Extensions30」と入力します。
    ![SearchNuGetGallery.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuideNuGets/SearchNuGetGallery.png "Search NuGet")

<!--
1. Select the Esri.ArcGISPro.Extensions30 NuGet package. 
-->
9. Esri.ArcGISPro.Extensions30 NuGet パッケージを選択します。 

<!--
1. Confirm that the version drop down lists the "Latest Stable xxxx" version.  Click the Install button. 
-->
10. バージョン ドロップダウンに「最新の安定板 xxxx」バージョンが表示されていることを確認します。 [インストール] ボタンをクリックします。
    ![LatestStable.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuideNuGets/LatestStable.png "Latest Stable") 

<!--
1. View the License Agreement and click 'I Accept' assuming you want to complete the download and installation of the ArcGIS Pro Extensions30. 
-->
11. ライセンスへの同意を表示し、ArcGIS Pro Extensions30のダウンロードとインストールを完了する場合は、[同意する]をクリックします。

<!--
1. Close the NuGet Package manager dialog. 
-->
12. NuGet パッケージ マネージャー ダイアログを閉じます。

<!--
1. In your Solution Explorer in Visual Studio, expand the Dependencies > Packages node.  Notice that the Esri.ArcGISPro.Extensions is now listed as a **NuGet reference**.   
-->
13. Visual Studioのソリューション エクスプローラーで、[依存関係] > [パッケージ] ノードを展開します。 Esri.ArcGISPro.Extensionsが **NuGet参照** としてリストされていることに注意してください。
   <img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuideNuGets/ReferenceNuGet.png" width="50%">
<!--
1. Compile your Add-in or Configuration project. The compilation will now use the ArcGIS Pro Extensions30 NuGet. 
  **Note:** if, after adding the NuGet, you do **not** see a package reference but instead see a `packages.config` has been added to the project as well as copies of the ArcGIS Pro API assemblies check your NuGet Package Manager default package format (as explained in Step 4 and in the Requirements section above). Make sure the default package format is set to `PackageReference`.
  -->
14. アドインまたは構成プロジェクトをコンパイルします。コンパイルでは、ArcGIS Pro Extensions30 NuGetが使用されます。
  **注：** NuGetを追加した後、パッケージ参照が**表示されない**場合は、代わりに `packages.config` がプロジェクトに追加され、ArcGIS Pro API アセンブリのコピーが表示されます。NuGet パッケージ マネージャーのデフォルトのパッケージ形式（手順4および上記の要件セクションを参照）を確認してください。
  デフォルトのパッケージ形式が `PackageReference` に設定されていることを確認してください。

<!--
#### Signing Add-ins on a Build Server 
-->
#### ビルドサーバーでのアドインの署名

<!--
If you sign your add-in or configuration during the compilation process on your build server, you will also need `ArcGISSignAddIn.exe`. This executable is part of the standard ArcGIS Pro installation and is not included with the NuGet. To sign an add-in on a build server configuration, copy ArcGISSignAddIn.exe, ArcGISSignAddIn.dll, ArcGISSignAddIn.runtimeconfig.json and DADFLib.dll to your build server bin folder (the folder location is irrelevant just make sure they are copied together). Note: If you do not want to reference `ArcGISSignAddIn.exe` with a fully qualified path make sure whichever folder you copy it and its dependencies to gets added to the server's `Path` environment variable.  
Alternatively, you can download the [ArcGISSignAddIn.zip](https://github.com/Esri/arcgis-pro-sdk/releases) file from the [ArcGIS Pro SDK Resource download location](https://github.com/Esri/arcgis-pro-sdk/releases).  This zip file contains the files you will need to sign the add-in/configuration on a build server. Unzip to a folder location of your choice and (optionally) add the location to the server's `Path` environment variable. 
-->

ビルドサーバーでのコンパイルプロセス中にアドインまたは構成に署名する場合は、`ArcGISSignAddIn.exe` も必要になります。この実行可能ファイルは、標準のArcGIS Proインストールの一部であり、NuGetには含まれていません。ビルドサーバー構成でアドインに署名するには、ArcGISSignAddIn.exe, ArcGISSignAddIn.dll, ArcGISSignAddIn.runtimeconfig.json, DADFLib.dll をビルドサーバーの bin フォルダにコピーします（フォルダーの場所は関係ありません。これらが一緒にコピーされていることを確認してください）。注：完全修飾パスで `ArcGISSignAddIn.exe` を参照したくない場合は、コピーするフォルダーとその依存関係がサーバーの `Path` 環境変数に追加されていることを確認してください。
または、[ArcGIS Pro SDK リソースのダウンロードページ](https://github.com/Esri/arcgis-pro-sdk/releases) から[ArcGISSignAddIn.zip](https://github.com/Esri/arcgis-pro-sdk/releases) ファイルをダウンロードすることもできます。このzipファイルには、ビルドサーバーでアドイン/構成に署名するために必要なファイルが含まれています。選択したフォルダの場所で解凍し、（オプションで）その場所をサーバーの `Path` 環境変数に追加します。

<!--
### Using the the ArcGIS Pro Extensions30 NuGet 
-->
### ArcGIS Pro Extensions30 NuGet の使用 

<!--
The ArcGIS Pro Extensions30 NuGet is intended for use with ArcGIS Pro add-ins and configurations **only**. As the NuGet contains the Pro public extension APIs, it should not be referenced in core host applications and Pro plugins which are intended for use with the ArcGIS.Core geodatabase and geometry APIs and not the Pro extensions.   
-->
ArcGIS Pro Extensions30 NuGet は、ArcGIS Pro のアドインと構成**のみ**での使用を目的としています。NuGet には Pro パブリック エクステンション API が含まれているため、Pro エクステンションではなく ArcGIS.Core のジオデータベースおよびジオメトリ API を使用するコアホスト アプリケーションおよび Pro プラグインで参照しないでください。

<!--
_Technically_ speaking, if a core host application or a Pro Plugin does use the NuGet, it _will still compile_. However, if they reference any of the extension APIs (contained in the NuGet) within their code then they will crash at runtime.   
-->
技術的には、コアホスト アプリケーションまたは Pro プラグインが NuGet を使用する場合でも、コンパイルされます。ただし、コード内でエクステンション API（NuGetに含まれている）のいずれかを参照している場合、実行時にクラッシュします。

<!--
### Benefits of the ArcGIS Pro Extension NuGet: 
-->
### ArcGIS Pro Extensions NuGet の利点

<!--
There are a few benefits to using a NuGet package reference over file-based references other than a personal preference of one over the other: 
-->
ファイルベースの参照ではなくNuGetパッケージ参照を使用することには、いくつかの利点があります。

<!--
* **Sharing code**: The NuGet package reference mechanism automatically handles resolving references via each user’s global NuGet cache. This enables sharing code amongst multiple developers, each with potentially different Pro installation locations (eg a D: drive vs a C: drive, etc.). With file based references the file references have to be "fixed" when projects are shared to accommodate the different Pro API assembly paths. 
-->
* **共有コード**：NuGetパッケージ参照メカニズムは、各ユーザーのグローバルNuGetキャッシュを介して参照の解決を自動的に処理します。これにより、Proのインストール場所が異なる可能性のある複数の開発者間でコードを共有できます（たとえば、D: ドライブと C: ドライブなど）。ファイルベースの参照では、プロジェクトを共有するときにファイル参照を修正して、さまざまなPro APIアセンブリパスに対応する必要があります。

<!--
* **Build-server and Continuous build scenarios**:  Since the ArcGIS Pro Extensions30 NuGet replaces the file based Pro assembly references, an installation of ArcGIS Pro is not required to build add-ins and configurations (as the references are self-contained in the NuGet rather than having to be physically located in an `ArcGIS\bin\Extensions` folder). 
-->
* **ビルドサーバーおよび継続的なビルドシナリオ**：ArcGIS Pro Extensions30 NuGetはファイルベースのProアセンブリ参照を置き換えるため、アドインと構成をビルドするためにArcGIS Proをインストールする必要はありません（NuGetでは参照は自己完結型であるため `ArcGIS\bin\Extensions`フォルダーに物理的に配置する必要はありません）。
     <!--
     *  This is for _build_ only. _Registering_ your Add-in always requires the presence of RegisterAddin.exe and a Pro install.
     -->
     * これは_ビルド_専用です。アドインを_登録_するには、常に RegisterAddin.exe と Proのインストールが必要です。
     <!--
     *  If you build an add-in or configuration project without ArcGIS Pro installed, you will get a warning that ArcGIS.Desktop.Framework.xsd schema is not found. This is the schema that is used for the Config.daml file included in the add-in and configuration project. This should not affect the compilation process.    
     -->
     * ArcGIS Proをインストールせずにアドインまたは構成プロジェクトをビルドすると、ArcGIS.Desktop.Framework.xsdスキーマが見つからないという警告が表示されます。これは、アドインおよび構成プロジェクトに含まれるConfig.damlファイルに使用されるスキーマです。これはコンパイルプロセスに影響を与えるものではありません。
          <img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuideNuGets/schemawarning.png"> 
<!--
* **Build add-ins easily against different versions of ArcGIS Pro**:  Assuming that, over time, multiple versions of the ArcGIS Pro Extensions30 NuGet become available, the NuGet package manager in Visual Studio makes switching between different versions of the NuGet easy to accomplish. On the "Manage NuGet Packages for Solution..." tab select the ArcGIS Pro Extensions30 NuGet and toggle between available versions using the "**Version:**" combo on the tab.
-->
* **異なるバージョンのArcGIS Proに対して簡単にアドインを構築する**：時間の経過とともに複数のバージョンのArcGIS Pro Extensions30 NuGetを利用すると仮定すると、Visual StudioのNuGetパッケージマネージャーを使用すると、異なるバージョンのNuGetを簡単に切り替えることができます。 [ソリューションの NuGet パッケージ管理...]タブで、ArcGIS Pro Extensions30 NuGetを選択し、[**バージョン：**] を使用して使用可能なバージョンを切り替えます。





```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          10/02/2023
ArcGIS Pro:    3.2
Visual Studio: 2022
```

<!--
This ProGuide explains how to install and uninstall ArcGIS Pro SDK for .NET.
-->
この ProGuide では、ArcGIS Pro SDK for .NET のインストールおよびアンインストール方法について説明します。

<!--
##### In this topic
-->

<!--
* [Install ArcGIS Pro SDK for .NET](#install-arcgis-pro-sdk-for-net)
  * [Migrating from 2.x](#migrating-from-2x)
* [Upgrade ArcGIS Pro SDK for .NET](#upgrade-arcgis-pro-sdk-for-net)  
* [Uninstall ArcGIS Pro SDK for .NET](#uninstall-arcgis-pro-sdk-for-net)
* [Distribute ArcGIS Pro SDK for .NET using a private gallery](#distribute-arcgis-pro-sdk-for-net-using-a-private-gallery)
-->
- [ArcGIS Pro SDK for .NET のインストール](#arcgis-pro-sdk-for-net-のインストール)
  * [2.x からの移行](#2x-からの移行)
- [ArcGIS Pro SDK for .NET のアップグレード](#arcgis-pro-sdk-for-net-のアップグレード)
- [ArcGIS Pro SDK for .NET のアンインストール](#arcgis-pro-sdk-for-net-のアンインストール)
- [プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布](#プライベートギャラリーを使用したarcgis-pro-sdk-for-net-の配布)

*** 
<!--
## Overview
-->
## 概要
<!--
ArcGIS Pro SDK for .NET provides the following 3 Visual Studio extensions (.vsix files):  
* **ArcGIS Pro SDK for .NET:** A collection of project and item templates to create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Utilities):**  A collection of utilities to help create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Migration):**  Migrates ArcGIS Pro SDK 2.x extensions to ArcGIS Pro SDK 3.0 for .Net

You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. 

-->
ArcGIS Pro SDK for .NET は、以下の 3 つの Visual Studio 拡張機能（.vsix ファイル）を提供します。 
* **ArcGIS Pro SDK for .NET：** ArcGIS Pro アドインを作成するためのプロジェクト テンプレートとアイテム テンプレートのコレクションです。
* **ArcGIS Pro SDK for .NET (Utilities):** ArcGIS Pro アドインの作成を支援するユーティリティのコレクションです。
* **ArcGIS Pro SDK for .NET (Migration):** ArcGIS Pro SDK 2.x エクステンションを ArcGIS Pro SDK 3.0 for .Net に移行します。

ArcGIS Pro SDK for .NET をインストールするには、管理者アクセス権限または昇格されたユーザ権限は必要ありません。

<!--
### Visual Studio 2022
-->

<!--
Pro SDK for .NET extensions can be integrated into Visual Studio 2022 only. We recommend version 17.2 or higher. ArcGIS Pro 3.2 SDK requires ArcGIS Pro 3.2 and **.NET 6.0.5** or [better](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md). Refer to the [Requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements) section of the wiki for a detailed list of requirements to work with the SDK.  
-->
Pro SDK for .NET エクステンションは Visual Studio 2022 にのみ統合可能です。バージョン 17.2 以上を推奨します。ArcGIS Pro 3.1 SDK は ArcGIS Pro 3.1 と **.NET 6.0.5**  または [それ以上](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md) が必要です。本 SDK を使用するための要件の詳細については、Wiki の [開発要件](https://github.com/EsriJapan/arcgis-pro-sdk/wiki#開発要件) のセクションを参照してください。 

<!--
## Install ArcGIS Pro SDK for .NET
-->
## ArcGIS Pro SDK for .NET のインストール

<!--
To install ArcGIS Pro SDK for .NET, complete the following steps:
-->
ArcGIS Pro SDK for .NET をインストールするには、以下の手順を実行します。

<!--
1. Start Visual Studio.
-->
1. Visual Studio を起動します。

<!--
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog.
-->
2. **[拡張機能]** メニュー、**[拡張機能の管理]** を選択します。これにより、[拡張機能の管理] ダイアログが表示されます。  
<!--
1. Expand the **Online** folder on the left and choose **Visual Studio Marketplace**.  
-->
3. 左側の **Online** フォルダを展開し、**Visual Studio Marketplace** を選択します。  
    ![Online_Option1.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Marketplace")  
<!--
1. Type **ArcGIS Pro SDK** in the search box in the upper right corner.  Among the search results found, the items you will need are ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) as shown in the following screen shot:  
-->
4. 右上の検索ボックスに **ArcGIS Pro SDK** と入力します。  検索結果の中で必要なアイテムは、以下のスクリーン ショットのように、ArcGIS Pro SDK for .NET、ArcGIS Pro SDK for .NET (Utilities)、ArcGIS Pro SDK for .NET (Migration) です。  
    ![Search1.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  
<!--
1. Choose the ArcGIS Pro SDK for .NET package and click the **Download** button. Optionally, choose ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) and click the Download button for each of these extensions.  This will allow you to download and install all three extensions in one step.
-->
5. ArcGIS Pro SDK for .NET パッケージを選択し、**ダウンロード** ボタンをクリックします。オプションで、ArcGIS Pro SDK for .NET (Utilities) と ArcGIS Pro SDK for .NET (Migration) を選択し、それぞれのエクステンションの [ダウンロード] ボタンをクリックします。これにより、3 つのエクステンションを 1 つのステップでダウンロードおよびインストールすることができます。
<!--
1. ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio windows are closed. 
-->
6. Visual Studio のウィンドウを閉じると、ArcGIS Pro SDK for .NET のインストールがスケジュールされます。  
    ![SDK_Install.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  
<!--
1. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation.  
-->
7. VSIX インストーラ ダイアログが表示されます。**[Modify]** をクリックして ArcGIS Pro SDK for .NET をインストールします。VSIX インストール ウィザードを進めて、インストールを完了させます。  
     ![SDK_Install.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-2.png "ArcGIS Pro SDK Install")    
<!--
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio.  
    * Access the **Create New Project** option from the Visual Studio start window.   
-->
8. ArcGIS Pro SDK for .NET テンプレート および ユーティリティが Visual Studio にインストールされていることを確認します。  
    * Visual Studio のスタート ウィンドウから、**新しいプロジェクトの作成** にアクセスします。    

    ![CreateNewProject_VS2019.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject_VS2019.png "Create New Project")  
<!--
    Filter all the available Project templates by using custom **ArcGIS Pro SDK** _Project Type_ Filter.  You should see ArcGIS Pro SDK templates. 
-->
    利用可能な全てのプロジェクト テンプレートから、**ArcGIS Pro SDK** _プロジェクトタイプ_ フィルターを利用して、テンプレートをフィルタリングします。そうすると、ArcGIS Pro SDK テンプレートが表示されるはずです。 
    ![ArcGIS_Pro_Addins_VS2019.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_VS2019.png "ArcGIS Pro SDK templates filter") 
<!--
Note: After installation, the Manage Extensions dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.
-->
注: インストール後、[拡張機能の管理] ダイアログ ボックスを使用して、ArcGIS Pro SDK for .NET パッケージの有効化、無効化、更新、またはアンインストールを行うことができます。

<!--
See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.   
-->
ArcGIS Pro をカスタマイズして拡張するためのアドインの作成方法については [ProGuide: Build your first add-in](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) を参照してください。  

<!--
### Migrating from 2.x
-->
### 2.x からの移行

<!--
Moving to ArcGIS Pro 3.2 SDK (or 3.0 SDK) from 2.x is not an upgrade. To install ArcGIS Pro 3.2 SDK when coming from 2.x, you must use the Extensions > Manage Extensions > Online and search for it from the Visual Studio marketplace. Use the search string "ArcGIS Pro SDK". There will be 3 separate extensions you can install:

 * ArcGIS Pro SDK for .NET,
 * ArcGIS Pro SDK for .NET (Utilities)
 * ArcGIS Pro SDK for .NET (Migration).

Some things to keep in mind: ArcGIS Pro 3.0, 3.1 and 3.2 SDKs require Visual Studio 2022. Make sure you search for the ArcGIS Pro SDK inside Visual Studio 2022 or you will find ArcGIS Pro 2.9 SDK. Also ensure you have .NET 6.0.5 installed or [better](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md). There will not be an update notification from Visual Studio even if you have a previous version of the SDK installed and "Automatic updates" turned on.

-->
2.x から ArcGIS Pro 3.1 SDK (または 3.0 SDK) への移行は、アップグレードではありません。2.x から ArcGIS Pro 3.0 SDK をインストールするには、[拡張機能] > [拡張機能の管理] > [オンライン] を使用して、Visual Studio  Marketplace から検索を行う必要があります。検索文字列は「ArcGIS Pro SDK」を使用します。インストールできるエクステンションは 3 つに分かれます。 

 * ArcGIS Pro SDK for .NET
 * ArcGIS Pro SDK for .NET (Utilities) 
 * ArcGIS Pro SDK for .NET (Migration)

いくつか注意点があります。ArcGIS Pro 3.0/3.1 SDK には Visual Studio 2022 が必要です。必ず Visual Studio 2022 内で ArcGIS Pro SDK を検索してください。2022 でない場合、ArcGIS Pro 2.9 SDK が検索されます。また、.NET 6.0.5 または [それ以上](https://github.com/dotnet/core/blob/main/release-notes/6.0/README.md) がインストールされていることを確認してください。以前のバージョンの SDK をインストールし、「自動更新」をオンにしていても、Visual Studio からの更新通知はありません。

<!--
## Upgrade ArcGIS Pro SDK for .NET
-->
## ArcGIS Pro SDK for .NET のアップグレード

<!--
**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you will already have the newer version of ArcGIS Pro SDK for .NET on your machine. 
-->
**注**： Visual Studio で **この拡張機能を自動的に更新する** オプションをチェックしている場合、新しいバージョンの ArcGIS Pro SDK for .NET がすでにマシンにインストールされていることになります。

 ![auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
<!--
**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you will encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  Enable/disable auto-updates per extension in **Extension -> Manage Extensions**.  Enable/disable auto-updates at a global level through **Tools -> Options**.

**Note:** Auto-update of selected extensions can be turned off. We recommend that you use this feature to turn off the update of ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) extension packages.
-->
**この機能はオフにしておくことをお勧めします**。Visual Studio のこの拡張機能の自動更新では、古いバージョンの ArcGIS Pro を新しいバージョンの ArcGIS Pro SDK（Visual Studio で自動的に更新されたもの）で使用している状態になることがあります。この場合、SDK を使用して ArcGIS Pro アドインを作成しようとすると、エラーが発生します。 **拡張機能 -> 拡張機能の管理** でエクステンションごとに自動更新を有効化/無効化できます。 **ツール -> オプション** でグローバル レベルで自動更新を有効化/無効化できます。

**注:** 選択した拡張機能の自動更新をオフにすることができます。ArcGIS Pro SDK for .NET および ArcGIS Pro SDK for .NET (Utilities) エクステンション パッケージの更新をオフにするために、この機能を使用することをお勧めします。

 ![turn-off-auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/turn-off-auto-update.png "Automatically update extensions")

<!--
If you do not have the **Automatically update extensions** option checked in Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:
 
1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Expand the **Updates** folder on the left and choose **Visual Studio Marketplace**.
1. When an update for these products are available, ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.
1. Choose ArcGIS Pro SDK for .NET and click the **Update** button.
1. ArcGIS Pro SDK for .NET will be scheduled for update when Visual Studio windows are closed. Click Close to dismiss the dialog and exit Visual Studio.  The VSIX Installer dialog will appear. Click Modify to update ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the update installation.
1. Choose the ArcGIS Pro SDK for .NET (Utilities) package from **Visual Studio Marketplace**. Click the **Update** button. Update the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  
1. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are updated in Visual Studio by checking the version of the packages on the  **Manage Extensions** dialog box in Visual Studio.  
-->
Visual Studio で **この拡張機能を自動的に更新する** オプションをチェックしていない場合は、以下の手順で ArcGIS Pro SDK for .NET を新しいバージョンに更新してください：
 
1. Visual Studio を起動します。
1. メニューの **拡張機能** で **拡張機能の管理** を選択します。 これにより、[拡張機能の管理] ダイアログが表示されます。
1. 左側の **更新プログラム** フォルダを展開し、**Visual Studio Marketplace** を選択します。
1. これらの製品の更新がある場合、ArcGIS Pro SDK for .NET と ArcGIS Pro SDK for .NET（Utilities）は更新可能なパッケージとして表示されます。
1. ArcGIS Pro SDK for .NET を選択し、**更新** ボタンをクリックします。
1. ArcGIS Pro SDK for .NET は、Visual Studio のウィンドウが閉じられたときに更新がスケジュールされます。[閉じる] をクリックしてダイアログを閉じ、Visual Studio を終了します。 VSIX Installer ダイアログが表示されます。[Modify] をクリックして ArcGIS Pro SDK for .NET を更新します。VSIX インストール ウィザードを進めて、更新のインストールを完了します。
1. ArcGIS Pro SDK for .NET (Utilities) パッケージを **Visual Studio Marketplace** から選択します。**更新** ボタンをクリックします。ArcGIS Pro SDK for .NET（Utilities）パッケージも同様にアップデートします。 
1. Visual Studio の **拡張機能の管理** ダイアログ ボックスでパッケージのバージョンを確認し、新しい ArcGIS Pro SDK for .NET テンプレートとユーティリティが Visual Studio で更新されていることを確認します。
    ![new-version-vsix.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")

<!--
## Uninstall ArcGIS Pro SDK for .NET
-->
## ArcGIS Pro SDK for .NET のアンインストール

<!--
1. Start Visual Studio. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Expand the **Installed** folder on the left and choose **All**.   
1. Find the ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Migration) and ArcGIS Pro SDK for .NET (Utilities) packages and click the **Uninstall** button.  
-->
1. Visual Studio を起動します。**[拡張機能]** メニューで **[拡張機能の管理]** を選択します。これにより[拡張機能の管理] ダイアログが表示されます。
1. 左側の **インストール済み** フォルダを展開して、**すべて** を選択します。
1. ArcGIS Pro SDK for .NET、ArcGIS Pro SDK for .NET (Migration)、ArcGIS Pro SDK for .NET (Utilities) パッケージを探索して、**アンインストール** ボタンをクリックします。  
 ![vsix-uninstall.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

<!--
## Distribute ArcGIS Pro SDK for .NET using a private gallery
-->
##  プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布

![private-gallery.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/private-gallery.png "Private gallery")

<!--
You can share ArcGIS Pro SDK for .NET by posting the VSIX  packages to a private gallery on the intranet for your organization.  Use the instructions from Visual Studio's [Private Galleries](https://docs.microsoft.com/en-us/visualstudio/extensibility/private-galleries) documentation to set up your own portal from which your users can install ArcGIS Pro SDK for .NET.
-->
組織のイントラネット上のプライベートギャラリーに VSIX パッケージを追加することで、ArcGIS Pro SDK for .NET を共有することができます。Visual Studio からユーザーが ArcGIS Pro SDK for .NET をインストールできるように独自のポータルを設定するには、[プライベートギャラリー](https://docs.microsoft.com/ja-jp/visualstudio/extensibility/private-galleries) のドキュメントの説明を参照してください。

<!--
You can download ArcGIS Pro SDK for .NET from "My Esri" (http://my.esri.com) or from [Visual Studio Marketplace](https://marketplace.visualstudio.com/).
-->
ArcGIS Pro SDK for .NET は、"My Esri" (http://my.esri.com) もしくは　[Visual Studio Marketplace](https://marketplace.visualstudio.com/) からダウンロード可能です。

 
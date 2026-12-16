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
This ProGuide explains how to install and uninstall ArcGIS Pro SDK for .NET for Visual Studio 2026 and Visual Studio Code.
-->
この ProGuide では、Visual Studio 2026 および Visual Studio Code 向けに、ArcGIS Pro SDK for .NET をインストールおよびアンインストールする方法について説明します。

<!--
Beginning with ArcGIS Pro 3.8, ArcGIS Pro SDK for .NET supports add-in development in two integrated development environments: Visual Studio 2026 and Visual Studio Code. Below are the installation, upgrade, and uninstall instructions for each development environment. Follow the section for the development environment you use.
-->
ArcGIS Pro 3.8 以降、ArcGIS Pro SDK for .NET では、Visual Studio 2026 および Visual Studio Code という 2 つの統合開発環境（IDE）でのアドイン開発がサポートされます。以下に、各開発環境におけるインストール、アップグレード、およびアンインストール手順を説明します。ご使用の開発環境に対応するセクションを参照してください。

<!--
##### In this topic
-->
##### トピック

<!--
* [Visual Studio 2026](#visual-studio-2026)
    * [Install ArcGIS Pro SDK for .NET](#install-arcgis-pro-sdk-for-net)
    * [Upgrade ArcGIS Pro SDK for .NET](#upgrade-arcgis-pro-sdk-for-net)
    * [Uninstall ArcGIS Pro SDK for .NET](#uninstall-arcgis-pro-sdk-for-net)
    * [Distribute ArcGIS Pro SDK for .NET using a private gallery](#distribute-arcgis-pro-sdk-for-net-using-a-private-gallery)
* [Visual Studio Code](#visual-studio-code)
    * [Install ArcGIS Pro SDK for .NET in Visual Studio Code](#install-arcgis-pro-sdk-for-net-in-visual-studio-code)
    * [Upgrade ArcGIS Pro SDK for .NET in Visual Studio Code](#upgrade-arcgis-pro-sdk-for-net-in-visual-studio-code)
    * [Uninstall ArcGIS Pro SDK for .NET from Visual Studio Code](#uninstall-arcgis-pro-sdk-for-net-from-visual-studio-code)
* [Upgrade to .NET 10.0](#upgrade-to-net-100)
* [Migrating from 2.x](#migrating-from-2x)
-->
- [Visual Studio 2026](#visual-studio-2026)
  - [ArcGIS Pro SDK for .NET のインストール](#arcgis-pro-sdk-for-net-のインストール)
  - [ArcGIS Pro SDK for .NET のアップグレード](#arcgis-pro-sdk-for-net-のアップグレード)
  - [ArcGIS Pro SDK for .NET のアンインストール](#arcgis-pro-sdk-for-net-のアンインストール)
  - [プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布](#プライベートギャラリーを使用したarcgis-pro-sdk-for-net-の配布)
- [Visual Studio Code](#visual-studio-code)
  - [Visual Studio Code に ArcGIS Pro SDK for .NET をインストールする](#Visual-Studio-Code-に-ArcGIS-Pro-SDK-for-NET-をインストールする)
  - [Upgrade ArcGIS Pro SDK for .NET in Visual Studio Code](#Visual-Studio-Code-で-ArcGIS-Pro-SDK-for-NET-をアップグレードする)
  - [Uninstall ArcGIS Pro SDK for .NET from Visual Studio Code](#Visual-Studio-Code-から-ArcGIS-Pro-SDK-for-NET-をアンインストールする)
- [.NET 10.0 へのアップデート](#NET-100-へのアップグレード)
- [2.x からの移行](#2x-からの移行)

*** 

## Visual Studio 2026

<!--
### Overview
-->
### 概要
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
Pro SDK for .NET extensions can be integrated into Visual Studio 2026 **v18.4.1 or higher** only. ArcGIS Pro 3.8 (and higher versions) SDK requires **.NET 10** or [better](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Refer to the [Requirements](Home#requirements) section of the wiki for a detailed list of requirements to work with the SDK.

-->
Pro SDK for .NET 拡張機能は、Visual Studio 2026 **v18.4.1 以降** のみに統合可能です。ArcGIS Pro 3.8 (およびそれ以降のバージョン) SDK には、**.NET 10** または [それ以降](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) が必要です。本 SDK を使用するための詳細な要件リストは、Wiki の [開発要件](Home#requirements) セクションを参照してください。

<!--
### Install ArcGIS Pro SDK for .NET

-->
### ArcGIS Pro SDK for .NET のインストール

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
1. Confirm that the "Browse Location" is set to **Visual Studio Marketplace**.  
-->
3. "閲覧場所" が **Visual Studio Marketplace** に設定されていることを確認します。   
    ![Online_Option1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Marketplace")  
<!--
1. Type **ArcGIS Pro SDK** in the search box.  Among the search results found, the items you will need are ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) as shown in the following screen shot:  
-->
4. 検索ボックスに **ArcGIS Pro SDK** と入力します。  検索結果の中で必要なアイテムは、以下のスクリーン ショットのように、ArcGIS Pro SDK for .NET、ArcGIS Pro SDK for .NET (Utilities)、ArcGIS Pro SDK for .NET (Migration) です。  
    ![Search1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  
<!--
1. Choose the ArcGIS Pro SDK for .NET package and click the **Install** button. Optionally, choose ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) and click the Install button for each of these extensions.  This will allow you to download and install all three extensions in one step.
-->
5. ArcGIS Pro SDK for .NET パッケージを選択し、**インストール** ボタンをクリックします。オプションで、ArcGIS Pro SDK for .NET (Utilities) と ArcGIS Pro SDK for .NET (Migration) を選択し、それぞれのエクステンションの [インストール] ボタンをクリックします。これにより、3 つのエクステンションを 1 つのステップでダウンロードおよびインストールすることができます。
<!--
1. ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio windows are closed. 
-->
6. Visual Studio のウィンドウを閉じると、ArcGIS Pro SDK for .NET のインストールがスケジュールされます。  
    ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  
<!--
1. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation.  
-->
7. VSIX インストーラ ダイアログが表示されます。**[Modify]** をクリックして ArcGIS Pro SDK for .NET をインストールします。VSIX インストール ウィザードを進めて、インストールを完了させます。  
     ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-2.png "ArcGIS Pro SDK Install")    
<!--
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio.  
    * Access the **Create New Project** option from the Visual Studio start window.   
-->
8. ArcGIS Pro SDK for .NET テンプレート および ユーティリティが Visual Studio にインストールされていることを確認します。  
    * Visual Studio のスタート ウィンドウから、**新しいプロジェクトの作成** にアクセスします。    

    ![CreateNewProject.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject.png "Create New Project")  
<!--
    Filter all the available Project templates by using custom **ArcGIS Pro SDK** _Project Type_ Filter.  You should see ArcGIS Pro SDK templates. 
-->
    利用可能な全てのプロジェクト テンプレートから、**ArcGIS Pro SDK** _プロジェクトタイプ_ フィルターを利用して、テンプレートをフィルタリングします。そうすると、ArcGIS Pro SDK テンプレートが表示されるはずです。 
    ![ArcGIS_Pro_Addins.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins.png "ArcGIS Pro SDK templates filter") 
<br/>
<!--
Note: After installation, the Manage Extensions dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.
-->
注: インストール後、[拡張機能の管理] ダイアログ ボックスを使用して、ArcGIS Pro SDK for .NET パッケージの有効化、無効化、更新、またはアンインストールを行うことができます。

<!--
See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.  

-->
ArcGIS Pro をカスタマイズして拡張するためのアドインの作成方法については [ProGuide: Build your first add-in](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) を参照してください。  


<!--
### Upgrade ArcGIS Pro SDK for .NET
-->
### ArcGIS Pro SDK for .NET のアップグレード

<!--
**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you will already have the newer version of ArcGIS Pro SDK for .NET on your machine. 
-->
**注**： Visual Studio で **この拡張機能を自動的に更新する** オプションをチェックしている場合、新しいバージョンの ArcGIS Pro SDK for .NET がすでにマシンにインストールされていることになります。

 ![auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
<!--
**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you will encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  Enable/disable auto-updates per extension in **Extension -> Manage Extensions**.  Enable/disable auto-updates at a global level through **Tools -> Options**.

-->
**この機能はオフにしておくことをお勧めします**。Visual Studio のこの拡張機能の自動更新では、古いバージョンの ArcGIS Pro を新しいバージョンの ArcGIS Pro SDK（Visual Studio で自動的に更新されたもの）で使用している状態になることがあります。この場合、SDK を使用して ArcGIS Pro アドインを作成しようとすると、エラーが発生します。 **拡張機能 -> 拡張機能の管理** でエクステンションごとに自動更新を有効化/無効化できます。 **ツール -> オプション** でグローバル レベルで自動更新を有効化/無効化できます。
<!--
If you do not have the **Automatically update extensions** option checked in Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:
 
1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Click the **Updates** tab on the top.
1. When an update for these products are available, ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.
1. Choose ArcGIS Pro SDK for .NET and click the **Update** button.
1. ArcGIS Pro SDK for .NET will be scheduled for update when Visual Studio windows are closed. Click Close to dismiss the dialog and exit Visual Studio.  The VSIX Installer dialog will appear. Click Modify to update ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the update installation.
1. Choose the ArcGIS Pro SDK for .NET (Utilities) package from **Visual Studio Marketplace**. Click the **Update** tab. Update the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  
1. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are updated in Visual Studio by checking the version of the packages on the  **Manage Extensions** dialog box in Visual Studio.  
-->
Visual Studio で **この拡張機能を自動的に更新する** オプションをチェックしていない場合は、以下の手順で ArcGIS Pro SDK for .NET を新しいバージョンに更新してください：
 
1. Visual Studio を起動します。
1. メニューの **拡張機能** で **拡張機能の管理** を選択します。 これにより、[拡張機能の管理] ダイアログが表示されます。
1. 上部の **更新プログラム** タブをクリックします。
1. これらの製品の更新がある場合、ArcGIS Pro SDK for .NET と ArcGIS Pro SDK for .NET（Utilities）は更新可能なパッケージとして表示されます。
1. ArcGIS Pro SDK for .NET を選択し、**更新** ボタンをクリックします。
1. ArcGIS Pro SDK for .NET は、Visual Studio のウィンドウが閉じられたときに更新がスケジュールされます。[閉じる] をクリックしてダイアログを閉じ、Visual Studio を終了します。 VSIX Installer ダイアログが表示されます。[Modify] をクリックして ArcGIS Pro SDK for .NET を更新します。VSIX インストール ウィザードを進めて、更新のインストールを完了します。
1. ArcGIS Pro SDK for .NET (Utilities) パッケージを **Visual Studio Marketplace** から選択します。**更新プログラム** タブをクリックします。ArcGIS Pro SDK for .NET（Utilities）パッケージも同様にアップデートします。 
1. Visual Studio の **拡張機能の管理** ダイアログ ボックスでパッケージのバージョンを確認し、新しい ArcGIS Pro SDK for .NET テンプレートとユーティリティが Visual Studio で更新されていることを確認します。
   <!-- ![new-version-vsix.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version") -->


<!--
### Uninstall ArcGIS Pro SDK for .NET
-->
### ArcGIS Pro SDK for .NET のアンインストール

<!--
1. Start Visual Studio. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Click the **Installed** tab at the top.   
1. Find the ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Migration) and ArcGIS Pro SDK for .NET (Utilities) packages and click the ellipsis button and select **Uninstall**.  
-->
1. Visual Studio を起動します。**[拡張機能]** メニューで **[拡張機能の管理]** を選択します。これにより[拡張機能の管理] ダイアログが表示されます。
1. 上部の **インストール済み** タブをクリックします。
1. ArcGIS Pro SDK for .NET、ArcGIS Pro SDK for .NET (Migration)、ArcGIS Pro SDK for .NET (Utilities) パッケージを探索して [・・・] をクリックし、**アンインストール** を選択します。  
 ![vsix-uninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

<!--
### Distribute ArcGIS Pro SDK for .NET using a private gallery
-->
###  プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布

![private-gallery.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/private-gallery.png "Private gallery")

<!--
You can share ArcGIS Pro SDK for .NET by posting the VSIX  packages to a private gallery on the intranet for your organization.  Use the instructions from Visual Studio's [Private Galleries](https://docs.microsoft.com/en-us/visualstudio/extensibility/private-galleries) documentation to set up your own portal from which your users can install ArcGIS Pro SDK for .NET.
-->
組織のイントラネット上のプライベートギャラリーに VSIX パッケージを追加することで、ArcGIS Pro SDK for .NET を共有することができます。Visual Studio からユーザーが ArcGIS Pro SDK for .NET をインストールできるように独自のポータルを設定するには、[プライベートギャラリー](https://docs.microsoft.com/ja-jp/visualstudio/extensibility/private-galleries) のドキュメントの説明を参照してください。

<!--
You can download ArcGIS Pro SDK for .NET from "My Esri" (https://my.esri.com) or from [Visual Studio Marketplace](https://marketplace.visualstudio.com/).
-->
ArcGIS Pro SDK for .NET は、"My Esri" (https://my.esri.com) もしくは　[Visual Studio Marketplace](https://marketplace.visualstudio.com/) からダウンロード可能です。

***

## Visual Studio Code


<!--
### Visual Studio Code overview
-->
### Visual Studio Code の概要
<!--

Beginning with ArcGIS Pro 3.8, ArcGIS Pro SDK for .NET supports Visual Studio Code currently at v1.140 at the time of this writing. ArcGIS Pro SDK 3.8 requires **.NET 10** or [better](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Refer to the [Requirements](Home#requirements) section of the wiki for a detailed list of requirements to work with the SDK.

ArcGIS Pro SDK for .NET provides one Visual Studio Code extension (`.vsix` file):
-->
ArcGIS Pro 3.8 以降、ArcGIS Pro SDK for .NET は Visual Studio Code（本稿執筆時点ではv1.140）をサポートしています。ArcGIS Pro SDK 3.8 を使用するには、**.NET 10** 以上(https://dotnet.microsoft.com/en-us/download/dotnet/10.0) が必要です。SDK を利用するための要件の詳細については、Wiki の [要件](Home#開発要件) セクションを参照してください。

ArcGIS Pro SDK for .NET は、1 つの Visual Studio Code 拡張機能（`.vsix` ファイル）を提供します。

<!--
* **ArcGIS Pro SDK for .NET:** A collection of all ArcGIS Pro SDK project templates, item templates, and the **Pro Fix References** command.

Only this one extension is required for ArcGIS Pro SDK development in Visual Studio Code. You do not need to install separate Utilities extensions. You do not need administrative access or elevated user permissions to install the extension.
-->
* **ArcGIS Pro SDK for .NET:** は ArcGIS Pro SDK のすべてのプロジェクトテンプレート、アイテムテンプレート、および **Pro Fix References** コマンドをまとめたものです。

Visual Studio Code で ArcGIS Pro SDK 開発を行うために必要な拡張機能は、これ 1 つだけです。別途ユーティリティ関連の拡張機能をインストールする必要はありません。また、この拡張機能のインストールに、管理者権限や昇格されたユーザー権限は必要ありません。

<!--
### Install ArcGIS Pro SDK for .NET in Visual Studio Code
-->
### Visual Studio Code に ArcGIS Pro SDK for .NET をインストールする

<!--
To install ArcGIS Pro SDK for .NET, complete the following steps:

1. Start Visual Studio Code.
1. Open the **Extensions** view by clicking the Extensions button on the Activity Bar or pressing **Ctrl+Shift+X**.<br/>
   ![Extensions.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/Extensions.png "Visual Studio Code Extensions")  
1. Type **ArcGIS Pro SDK** in the Marketplace search box.
1. Select **ArcGIS Pro SDK for .NET**, confirm that the publisher is Esri, and click **Install**.
1. If prompted, restart Visual Studio Code.
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio Code:
    * Open the Command Palette by pressing **Ctrl+Shift+P**.
    * Type **ArcGIS Pro SDK**.
    * Confirm that the ArcGIS Pro SDK commands are listed, including **New Project**, **New Item**, and **Fix References**. <br/>
    ![ProSDKCommands.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKCommands.png "ArcGIS Pro SDK Commands")  

If your organization provides the extension as a downloaded `.vsix` file, open the **Extensions** view, click the **Views and More Actions** ellipsis button, select **Install from VSIX...**, and select the ArcGIS Pro SDK for .NET `.vsix` file.

Note: After installation, the Extensions view can be used to enable, disable, update, or uninstall ArcGIS Pro SDK for .NET.

See [ProGuide: Visual Studio Code](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Visual-Studio-Code) to learn how to create, build, and debug ArcGIS Pro add-ins in Visual Studio Code.

-->
ArcGIS Pro SDK for .NET をインストールするには、以下の手順を実行します:

1. Visual Studio Codeを起動します。
2. アクティビティーバーの [拡張機能] ボタンをクリックするか、**Ctrl + Shift + X** キーを押して、「拡張機能」ビューを開きます。<br/>
   ![Extensions.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/Extensions.png "Visual Studio Code Extensions") 
3. マーケットプレイスの検索ボックスに **ArcGIS Pro SDK** と入力します。
4. **ArcGIS Pro SDK for .NET** を選択し、発行元が Esri であることを確認して、**インストール** をクリックします。
5. メッセージが表示されたら、Visual Studio Code を再起動してください。
6. Visual Studio Codeに、ArcGIS Pro SDK for .NETのテンプレートおよびユーティリティがインストールされていることを確認します:
    * **Ctrl + Shift + P** キーを押してコマンド パレットを開きます。
    * **ArcGIS Pro SDK** と入力します。
    * ArcGIS Pro SDK コマンド（ **New Project**、**New Item**、**Fix References** など）が一覧に含まれていることを確認します。<br/>
    ![ProSDKCommands.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKCommands.png "ArcGIS Pro SDK Commands")  

組織から拡張機能がダウンロード可能な（`.vsix`）ファイルとして提供されている場合は、**[拡張機能]** ビューを開き、**[ビューとその他のアクション]**（省略記号のボタン）をクリックして **[VSIX からインストール...]** を選択し、ArcGIS Pro SDK for .NET の（`.vsix`）ファイルを選択します。

注: インストール後、[拡張機能]ビューを使用して、ArcGIS Pro SDK for .NET の有効化、無効化、更新、またはアンインストールを行うことができます。

Visual Studio Code で ArcGIS Pro アドインを作成、ビルド、デバッグする方法については、[ProGuide: Visual Studio Code](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Visual-Studio-Code) を参照してください。

<!--
### Upgrade ArcGIS Pro SDK for .NET in Visual Studio Code
-->
### Visual Studio Code で ArcGIS Pro SDK for .NET をアップグレードする

<!--
**Warning**: Visual Studio Code updates extensions automatically by default. An automatic update can result in an older version of ArcGIS Pro being used with a newer version of ArcGIS Pro SDK for .NET. If this happens, you can encounter errors when you create or build an ArcGIS Pro add-in. To prevent a version mismatch, disable automatic updates for the ArcGIS Pro SDK for .NET extension.

To upgrade ArcGIS Pro SDK for .NET manually, complete the following steps:

1. Start Visual Studio Code.
1. Open the **Extensions** view by pressing **Ctrl+Shift+X**.
1. Select **ArcGIS Pro SDK for .NET** in the Installed extensions list.
1. If an **Update** button is available, click it to install the update.
1. If prompted, restart Visual Studio Code.
1. Verify the updated version on the extension details page.

If your organization provides the extension as a `.vsix` file, obtain the updated ArcGIS Pro SDK for .NET `.vsix` file from your administrator and use **Install from VSIX...** to install it.

-->
**警告**: Visual Studio Code では、デフォルトで拡張機能が自動的に更新されるようになっています。自動更新によって、古いバージョンの ArcGIS Pro が、新しいバージョンの ArcGIS Pro SDK for .NET で使用される場合があります。このような状況では、ArcGIS Pro アドインの作成時やビルド時にエラーが発生する恐れがあります。バージョンの不整合を防ぐため、ArcGIS Pro SDK for .NET 拡張機能の自動更新を無効にしてください。

ArcGIS Pro SDK for .NET を手動でアップグレードするには、以下の手順を実行します:

1. Visual Studio Code を起動します。
2. **Ctrl + Shift + X** を押して、**拡張機能**ビューを開きます。
3. インストール済みの拡張機能リストから **ArcGIS Pro SDK for .NET** を選択します。
4. **更新**ボタンが表示されている場合は、それをクリックして更新をインストールします。
5. メッセージが表示されたら、Visual Studio Code を再起動してください。
6. 拡張機能の詳細ページで、更新されたバージョンを確認します。

組織が拡張機能を `.vsix` ファイルとして提供している場合は、管理者から更新版の ArcGIS Pro SDK for .NET の `.vsix` ファイルを入手し、[VSIX からインストール...] を使用してインストールしてください。

<!--
### Uninstall ArcGIS Pro SDK for .NET from Visual Studio Code
-->

### Visual Studio Code から ArcGIS Pro SDK for .NET をアンインストールする

<!--

1. Start Visual Studio Code.
1. Open the **Extensions** view by pressing **Ctrl+Shift+X**.
1. Select **ArcGIS Pro SDK for .NET** in the Installed extensions list.
1. Click the gear button and select **Uninstall**. <br/>
   ![ProSDKUninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKUninstall.png "Pro SDK Uninstall") 
1. If prompted, restart Visual Studio Code.

-->
1. Visual Studio Code を起動します。
2. **Ctrl + Shift + X** を押して、**拡張機能**ビューを開きます。
3. インストール済みの拡張機能リストから **ArcGIS Pro SDK for .NET** を選択します。
4. 歯車ボタンをクリックし、**アンインストール**を選択します。 <br/>
   ![ProSDKUninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKUninstall.png "Pro SDK Uninstall") 
5. メッセージが表示されたら、Visual Studio Code を再起動してください。

<!--
## Upgrade to .NET 10.0
-->
## .NET 10.0 へのアップグレード

<!--
Starting at release 3.7, ArcGIS Pro moved to .NET 10.0, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. This is **_not_** a breaking change but will require an update of Visual Studio 2026 to version 18.4.1+ and .NET 8 to .NET 10.0. Consult the [ProGuide: .NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information.
 -->
ArcGIS Pro は、リリース 3.7 以降、Microsoft の最新バージョンの .NET (旧称 ".NET Core") である .NET 10.0 に移行しました。これは長期サポート (LTS) 付きです。これは互換性を損なう変更ではありませんが、Visual Studio 2026 をバージョン 18.4.1 以降に、.NET 8 を .NET 10.0 にアップグレードする必要があります。詳細については、[ProGuide: .NET 10 アップグレード](ProGuide-NET-10-Upgrade) を参照してください。

<!--
## Migrating from 2.x
-->
## 2.x からの移行

<!--
If you have an addin created using version 2.x and the .NET Framework, follow the procedure in the [ProConcepts: 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) to convert your project to Pro 3.0+ and .NET 6+ (from .NET Framework) **_first_** and _then_ follow the procedure in the [ProGuide: .NET 10.0 Upgrade](ProGuide-NET-10-Upgrade), as necessary, to re-compile on Pro 3.8+ and .NET 10.0.
-->
バージョン 2.x と .NET Framework を使用して作成されたアドインがある場合は、まず [ProConcepts: 3.0 移行ガイド](ProConcepts-3.0-Migration-Guide) の手順に従ってプロジェクトを Pro 3.0 以降および .NET 6 以降 (.NET Framework から) に変換し、必要に応じて [ProGuide: .NET 10.0 アップグレード](ProGuide-NET-10-Upgrade) の手順に従って Pro 3.8 以降および .NET 10.0 で再コンパイルしてください。
 
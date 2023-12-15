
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
An ArcGIS Pro Managed Configuration is an advanced customization pattern for the application. Configurations are similar to add-ins except they have several additional opportunities to configure and extend the application. This ProGuide is split into two parts:

 1. Using Managed Configurations for Organizational Branding
 1. Using Configurations to Customize the User Interface and Functionality  

Please refer to the [ProConcepts: Configurations](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations) for more detailed information.

-->
ArcGIS Pro 構成管理は、アプリケーションの高度なカスタマイズパターンです。構成は、アプリケーションを構成および拡張するためのいくつかの追加の機会があることを除いて、アドインに似ています。このProGuideは、次の2つの部分に分かれています。

1. 組織のブランディングのための管理された構成の使用
1. 構成を使用してユーザーインターフェイスと機能をカスタマイズする

詳細については、[ProConcepts: Configurations](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProConcepts-Configurations) を参照してください。

<!--
#### In this ProGuide
-->
#### このProGuideでは以下を紹介します。

<!--
 * [Using Configurations for Organizational Branding](#using-configurations-for-organizational-branding)
 * [Using Configurations to Customize the User Interface and Functionality](#using-configurations-to-customize-the-user-interface-and-functionality)
-->
 * [組織のブランディングのための構成の使用](#組織のブランディングのための構成の使用)
 * [構成を使用してユーザーインターフェイスと機能をカスタマイズする](#構成を使用してユーザーインターフェイスと機能をカスタマイズする)

<!--
## Using Configurations for Organizational Branding
-->
## 組織のブランディングのための構成の使用

<!--
 In order to demonstrate organizational branding we create a new Configuration using the Pro SDK's **Managed Configuration** template.  _Organizational branding_ in the context of Managed Configurations means that I can customize user interface elements like application icons, splash screen, startup screen, and about page to reflect my organization's brand.  This section demonstrates how to customize these UI elements.  

**Note:** The process to create a new project has changed in Visual Studio 2019.  This guide shows the steps to create a new project using Visual Studio 2017.  To create a new project using Visual Studio 2019, refer to this link: [Create new project using Visual Studio 2019](FAQ#how-can-i-create-a-new-arcgis-pro-sdk-visual-studio-project-with-visual-studio-2019)
-->

組織のブランディングを示すために、Pro SDKの**構成管理**テンプレートを使用して新しい構成を作成します。構成管理のコンテキストでの _組織のブランディング_ とは、アプリケーションアイコン、スプラッシュ画面、起動画面、「ArcGIS Pro について」ページなどのユーザーインターフェイス要素をカスタマイズして、組織のブランドを反映できることを意味します。このセクションでは、これらのUI要素をカスタマイズする方法を示します。

**注：** 新しいプロジェクトを作成するプロセスは、Visual Studio 2019で変更されました。このガイドでは、Visual Studio 2017を使用して新しいプロジェクトを作成する手順を示します。Visual Studio 2019を使用して新しいプロジェクトを作成するには、次のリンクを参照してください：[Create new project using Visual Studio 2019](FAQ#how-can-i-create-a-new-arcgis-pro-sdk-visual-studio-project-with-visual-studio-2019)

<!--
### Step 1: Create a new Configuration using the Managed Configurations template
-->
### ステップ 1：構成管理テンプレートを使用して新しい構成を作成する

<!--
Open Visual Studio, select File | New | Project, drill down to Installed | Templates | Visual C# | ArcGIS | ArcGIS Pro Add-ins | ArcGIS Pro Managed Configuration. Name the solution "MyConfiguration".  
-->
Visual Studio を開き、ファイル | 新規作成 | プロジェクト、インストール済みを展開 | テンプレート | Visual C# | ArcGIS | ArcGIS Pro アドイン | ArcGIS Pro 構成管理を選択します。ソリューション名を"MyConfiguration"とします。 

![ProGuide: Configuration Manager - Organizational Branding - Create New Project](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration1.png "Configuration Manager - Organizational Branding - Create New Project")

<!--
### Step 2: Debugging a Configuration project
-->
### ステップ 2: 構成プロジェクトのデバッグ

<!--
In Visual Studio build the project and open the properties page of the MyConfiguration project, select the Debug tab.  Note that the ArcGISPro.exe is run using the `/config:{configuration name}` ArcGIS Pro command line parameter.
-->
Visual Studioでプロジェクトをビルドし、MyConfigurationプロジェクトのプロパティページを開いて、デバッグ タブを選択します。ArcGISPro.exeは、 `/config:{configuration name}` コマンドライン パラメーターを使用して実行されることに注意してください

![ProGuide: Configuration Manager - Debugging and using a Configuration](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration2.png "Configuration Manager - Debugging and using a Configuration")

<!--
The Managed Configuration template adds the correct command line parameter to your project automatically. When the project is built, a configuration package with a .ProConfigX file extension is installed to the default location for configurations: `C:\Users\<Username>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`. 

Note: If you change the name of your configuration in the project you _must also change the name of the configuration_ in the command line switch on the Debug tab.

To debug, set breakpoints as normal and click 'start' to run the configuration (ensuring your active Visual Studio configuration is `Active (Debug)`).

-->
構成管理テンプレートは、正しいコマンドライン パラメーターをプロジェクトに自動的に追加します。プロジェクトがビルドされると、.ProConfigX ファイル拡張子を持つ構成パッケージが構成のデフォルトの場所（`C:\Users\<ユーザー名>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`）にインストールされます。

注：プロジェクトで構成の名前を変更する場合は、 _デバッグ タブのコマンドラインスイッチでも構成の名前を変更する_　必要があります。

デバッグするには、ブレークポイントを通常どおりに設定し、「開始」をクリックして構成を実行します（アクティブなVisual Studio構成が `アクティブな (Debug)` であることを確認してください）。

<!--
### Step 3: Overriding the Splash Screen
-->

### ステップ 3: スプラッシュ画面を上書きする
<!--
Open "ConfigurationManager1.cs".  Scroll to the `OnShowSplashScreen` override method. The Managed Configurations template will have added a default implementation of a splash screen window for you in "SplashScreen.xaml" that you can customize (or delete the callback or return null to retain the stock splash screen).
-->
「ConfigurationManager1.cs」を開きます。`OnShowSplashScreen`オーバーライドメソッドまでスクロールします。構成管理テンプレートには、カスタマイズ可能なスプラッシュ画面ウィンドウのデフォルトの実装が「SplashScreen.xaml」に追加されます（または、コールバックを削除するか、nullを返して元のスプラッシュ画面を保持します）。

![ProGuide: Configuration Manager - Overriding the Splash Screen](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration3.png "Configuration Manager - Overriding the Splash Screen")

<!--
### Step 4: Overriding the Startup Page
-->

### ステップ 4: スタートアップページを上書きする
<!--
Open "ConfigurationManager1.cs".  Scroll to the `OnShowStartPage` override method. The Managed Configurations template adds a default implementation of a startup page for you in "StartPage.xaml" that you can customize (or delete the callback or return null to retain the stock startup page).  Configurations use the Model-View-ViewModel, MVVM, pattern so the startup page view also has a companion view model: "StartPageViewModel.cs". It is your responsibility to initialize the startup page datacontext with the view model for purposes of binding as shown here:
-->
「ConfigurationManager1.cs」を開きます。`OnShowStartPage`オーバーライドメソッドまでスクロールします。構成管理テンプレートは、カスタマイズ可能なスタートアップページのデフォルト実装を「StartPage.xaml」に追加します（または、コールバックを削除するか、nullを返して元のスタートアップページを保持します）。構成ではModel-View-ViewModel、MVVM、パターンを使用するため、スタートアップページ ビューにもコンパニオン ビューモデル「StartPageViewModel.cs」があります。次に示すように、バインドの目的で、スタートアップページのデータコンテキストをビューモデルで初期化するのはユーザーの責任です。

```cs
	if (_vm == null)
	{
	  _vm = new StartPageViewModel();
	}
	var page = new StartPage();
	page.DataContext = _vm;//Initialize the datacontext
	return page;
```

<!--
Your startup page is **automatically** closed when an ArcGIS Pro project file is opened. You do not have to close it:
-->
ArcGIS Pro プロジェクトファイルを開くと、スタートアップページは自動的に閉じられます。あなたはそれを閉じる必要はありません：

```cs
	if (dlg.ShowDialog() ?? false)
	{
	  var item = dlg.Items.FirstOrDefault();
	  if (item != null)
	  {
	    Project.OpenAsync(item.Path);//Automatically closes the startup page
	  }
	}
```  

![ProGuide: Configuration Manager - Overriding the Startup Screen](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration4.png "Configuration Manager - Overriding the Startup Screen")

<!--
To see a variety of startup page implementations please refer to following community sample:  

[ConfigWithStartWizard community sample code](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithStartWizard) 

A number of UI controls are provided in the API to help you create a custom start page providing a similar look and feel to the standard Pro start page.  See [SignOn control](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#sign-on), [Recent Projects control](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#recent-projects) and [Recent Templates control](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#recent-templates) for more information. 

*The Open project and New project backstage tabs should also be replaced to ensure a consistent user experience. These are separate views from the start up page. Delete the existing backstage tabs via standard DAML (i.e. `<deleteTab .... />`) and add _custom_ Open and New Project tabs to your Configuration using the "ArcGIS Pro Backstage Tab" template.

-->
さまざまなスタートアップページの実装を確認するには、次のコミュニティサンプルを参照してください。

[ConfigWithStartWizard コミュニティ サンプル コード](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithStartWizard) 

標準の Pro スタートページと同様のルック＆フィールを提供するカスタム スタートページを作成するのに役立つ多くのUIコントロールがAPIで提供されています。詳しくは、[SignOn コントロール](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#sign-on)、[Recent Projects コントロール](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#recent-projects)、[Recent Templates コントロール](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Content-and-Items#recent-templates)を参照してください。

*一貫したユーザーエクスペリエンスを確保するために、プロジェクトを開くと新しいプロジェクトのバックステージタブも置き換える必要があります。これらは、スタートアップページとは別のビューです。標準のDAML（つまり`<deleteTab .... />`）を使用して既存のバックステージタブを削除し、「ArcGIS Pro のバックステージタブ」テンプレートを使用して、 _カスタム_ の開くと新しいプロジェクトタブを構成に追加します。

<!--
### Step 5: Overriding the Application Icon
-->

### ステップ 5: アプリケーション アイコンを上書きする
<!--
Open "ConfigurationManager1.cs". Scroll to the `Icon` and override it. By default, it shows the "favico.ico" that comes with the "new Configuration" template. The icon in the title bar is changed (it will revert back to the Pro icon though when the configuration is not run) but the icon in the Windows task bar is **not** changed. The task bar always shows the Pro icon. Changing the Icon is optional. Delete the property to use the Pro application default icon.
-->
「ConfigurationManager1.cs」を開きます。`Icon` のところまでスクロールして、上書きしてください。デフォルトでは、"new Configuration" テンプレートに付属している "favico.ico" が表示されます。タイトルバーのアイコンは変更されますが（構成が実行されていない場合はProのアイコンに戻ります）、Windowsタスクバーのアイコンは**変更されません**。タスクバーには常にProのアイコンが表示されます。アイコンの変更は任意です。Proアプリケーションのデフォルト アイコンを使用するには、このプロパティを削除してください。

<!--
The Application Icon on Startup  
--> 
起動時のアプリケーション アイコン

![ProGuide: Configuration Manager - The Application Icon on Startup](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration5.png "Configuration Manager - The Application Icon on Startup")

<!--
The Application Icon with a Project Open  
--> 
プロジェクトを開いた状態でのアプリケーション アイコン
![ProGuide: Configuration Manager - The Application Icon and Name with a Project Open](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration6.png "Configuration Manager - The Application Icon and Name with a Project Open")

<!--
Note: Use the full pack URI format as shown below. Set the icon file's build action to "Resource" in your Visual Studio project:
-->
注：以下に示すように、完全なパックURI形式を使用してください。Visual 　Studioプロジェクトで、アイコンファイルのビルドアクションを「Resource」に設定します。

```cs
protected override ImageSource Icon
{
    get
    {
        return new BitmapImage(
             new Uri(
               @"pack://application:,,,/MyConfiguration;component/Images/favicon.ico"));
    }
}
```

<!--
### Step 6: Overriding the About Page
-->

### ステップ 6: バージョン情報ページを上書きする
<!--
Open "ConfigurationManager1.cs".  Scroll to the `OnShowAboutPage` override method.  Optionally override this method to return a `System.Windows.FrameworkElement` (usually a User Control) that is hosted within the Pro about tab. The Managed Configurations template adds a default implementation of about page content for you in "AboutPage.xaml" that you can customize (or delete the callback to leave the stock about page unchanged).
-->
「ConfigurationManager1.cs」を開きます。`OnShowAboutPage`オーバーライドメソッドまでスクロールします。オプションで、このメソッドをオーバーライドして、「Pro について」タブ内でホストされている`System.Windows.FrameworkElement`（通常はユーザーコントロール）を返します。構成管理テンプレートは、カスタマイズ可能な「AboutPage.xaml」にアバウトページ コンテンツのデフォルト実装を追加します（またはコールバックを削除して、元のアバウトページを変更しないでください）。

![ProGuide: Configuration Manager - Overriding the About Page](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration7.png "Configuration Manager - Overriding the About Page")  


<!--
## Using Configurations to Customize the User Interface and Functionality
-->
## 構成を使用してユーザーインターフェイスと機能をカスタマイズする

<!--
We will use the MyConfiguration solution we created in the previous steps for Organizational Branding. A reference implementation is also provided with the following community sample:
 
 [ConfigWithMap community sample code](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap)
-->
組織のブランディングのために前のステップで作成したMyConfigurationソリューションを使用します。リファレンス実装は、次のコミュニティサンプルでも提供されています。

 [ConfigWithMap コミュニティ サンプル コード](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap)

<!--
### Step 1: Customizing the UI of MyConfiguration
-->

### ステップ 1: MyConfigurationのUIをカスタマイズする
<!--
Open the MyConfiguration solution we built in the previous section. Click the Start button in Visual Studio to start a debug session. Note the default ArcGIS Pro Ribbon is unchanged (assuming other add-ins are not installed on your system).  
-->
前のセクションで作成したMyConfigurationソリューションを開きます。Visual Studioのスタート ボタンをクリックして、デバッグセッションを開始します。デフォルトのArcGIS Pro リボンは変更されていないことに注意してください（他のアドインがシステムにインストールされていないことを前提としています）。

![ProGuide: Configuration Manager - Default ArcGIS Pro UI](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration8.png "Configuration Manager - Default ArcGIS Pro UI")  
<!--

Close ArcGIS Pro and stop debugging.  
-->
ArcGIS Proを閉じて、デバッグを停止します。

<!--
### Step 2: Delete All the Tabs on the Ribbon
-->
### ステップ 2: リボンのすべてのタブを削除する

<!--
Note: To examine the complete DAML for each session of ArcGIS Pro add the following command line option `/dumpcombineddaml` to ArcGISPro.exe:
-->

注：ArcGIS Proの各セッションの完全なDAMLを調べるには、次のコマンドラインオプション `/dumpcombineddaml` をArcGISPro.exeに追加します。

```
ArcGISPro.exe /config:MyConfiguration /dumpcombineddaml
```

<!--
Open "ConfigurationManager1.cs". Within ConfigurationManager1, add an override for the `OnUpdateDatabase` method:
-->
「ConfigurationManager1.cs」を開きます。ConfigurationManager1内で、`OnUpdateDatabase` メソッドのオーバーライドを追加します。


```cs
#region Override DAML Database

protected override void OnUpdateDatabase(XDocument database)
{
}

#endregion
```	

<!--
Notice that `OnUpdateDatabase` override method takes a single parameter `XDocument database`. During startup, all of the DAML files from Pro (bin\Extensions), detected add-ins, and the configuration, are merged into a single DAML database (i.e. XML) (this database can be examined using the previously mentioned `/dumpcombineddaml` command line option). We are going to add code in our `OnUpdateDatabase` callback to remove all the tab elements on the Ribbon. Use extreme caution when editing this XML in your configurations. It defines the entire application UI.

The code snippet below collects all the tab elements from the XML database into a HashSet and then removes them. Insert this snippet into your OnUpdateDatabase override method.  
-->
`OnUpdateDatabase`オーバーライドメソッドは単一のパラメーター `XDocument database`を取ることに注意してください。起動時に、Pro（bin\Extensions）からのすべてのDAMLファイル、検出されたアドイン、および構成が単一のDAMLデータベース（つまりXML）にマージされます（このデータベースは、前述の`/dumpcombineddaml`コマンドラインオプションを使用して調べることができます）。`OnUpdateDatabase`コールバックにコードを追加して、リボンのすべてのタブ要素を削除します。構成でこのXMLを編集するときは、細心の注意を払ってください。アプリケーションUI全体を定義します。

以下のコードスニペットは、XMLデータベースからすべてのタブ要素をHashSetに収集してから、それらを削除します。このスニペットをOnUpdateDatabaseオーバーライドメソッドに挿入します。

```cs
using System.Xml.Linq;
...
...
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
     //Add your own id prefix here to skip deleting your own tabs
     if (id == null) continue;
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
### Step 3: Add Custom Tabs
-->
### ステップ 3: カスタム タブを追加する

<!--
We are going to add some custom controls and tabs to the Pro UI. Right click on the MyConfiguration project and select **Add | New Item** from the project context menu.  Add an ArcGIS Pro Button to the configuration (select **Visual C# Items | ArcGIS | ArcGIS Pro Add-ins | ArcGIS Pro Button**). Name the button "TestUserInterface".  

Open the newly added "TestUserInterface.cs" file. Add a `MessageBox.Show("test");` line to its OnClick method.  

Edit the project's "Config.daml" file.  Add a new tab to the Config.daml. Ensure it contains a reference to the `MyConfiguration_Group1` group:
-->
Pro UIにいくつかのカスタムコントロールとタブを追加します。 MyConfigurationプロジェクトを右クリックし、プロジェクトのコンテキストメニューから **追加 | 新しい項目** を選択します。
構成にArcGIS Proボタンを追加します（**Visual C# 項目 | ArcGIS | ArcGIS Pro アドイン | ArcGIS Pro ボタン** の順に選択します）。ボタンに「TestUserInterface」という名前を付けます。

新しく追加された「TestUserInterface.cs」ファイルを開きます。OnClickメソッドに`MessageBox.Show("test");`行を追加します。

プロジェクトの「Config.daml」ファイルを編集します。Config.damlに新しいタブを追加します。`MyConfiguration_Group1`グループへの参照が含まれていることを確認します。

```xml
<tabs>
  <tab id="MyConfiguration_Tab1" caption="Test UI Tab" keytip="Z0">
    <group refID="MyConfiguration_Group1"/>
  </tab>
</tabs>
```

<!--
Change `appearsOnAddInTab="true"` to `appearsOnAddInTab="false"` on the `<group ...>` element. We do not want to show the Add-ins tab on the Ribbon:
-->
`<group ...>`要素で`appearsOnAddInTab="true"`を`appearsOnAddInTab="false"`に変更します。リボンにアドイン タブを表示しないようにします。

```xml
<groups>
  <group id="MyConfiguration_Group1" caption="Group 1" appearsOnAddInTab="false">
    <button refID="MyConfiguration_TestUserInterface" size="large" />
  </group>
</groups>
```

<!--
Next, we want to exclude our newly added tab from our removal code in our `OnUpdateDatabase` override. Notice the `//Add your own id prefix here to skip deleting your own tabs` comment in the OnUpdateDatabase override. Replace the existing `if (id == null) continue;` expression with `if (id == null || id.Value.StartsWith("MyConfiguration")) continue;` to skip our own tab element. Note: Change `...StartsWith("MyConfiguration")` to be whatever is your own tab id prefix if it is different:
-->
次に、新しく追加したタブを `OnUpdateDatabase` のオーバーライドの削除コードから除外したいと思います。OnUpdateDatabase オーバーライドの `//Add your own id prefix here to skip deleting your own tabs` コメントに注目してください。既存の `if (id == null) continue;` 式を `if (id == null || id.Value.StartsWith("MyConfiguration")) continue;` に置き換え、独自のタブ要素をスキップするようにします。ノート: `...StartsWith("MyConfiguration")` を、自分のタブ ID のプレフィックスが異なる場合は、その値に変更します。


```cs

protected override void OnUpdateDatabase(XDocument database)
{
   ...
   foreach (var tabElement in tabElements)
   {
      ...
      //Add your own id prefix here to skip deleting your own tabs
      if (id == null || id.Value.StartsWith("MyConfiguration")) continue;//Skip our tabs
```

<!--
Save your changes and Build the project. Run the application from Visual Studio. Open a project. Verify that you see your "Test UI Tab" displayed on the Ribbon. Verify that all of Pros other standard tabs have been deleted from the ribbon. Click your custom TestUserInterface button. Your message box should be displayed.

-->
変更を保存してプロジェクトをビルドします。Visual Studioからアプリケーションを実行します。プロジェクトを開きます。リボンに「Test UI Tab」が表示されていることを確認します。Proの他の標準タブがすべてリボンから削除されていることを確認します。カスタムTestUserInterfaceボタンをクリックします。メッセージボックスが表示されます。

![ProGuide: Configuration Manager - Customized Pro UI and functionality](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-ConfigMgr/Configuration9.png "Configuration Manager - Customized Pro UI and functionality")  

<!--
We have now changed the ArcGIS Pro user interface and functionality using a Managed Configuration.  You can download the complete sample from [ConfigWithMap community sample code](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap)
-->
構成管理を使用して、ArcGIS Proのユーザーインターフェイスと機能を変更しました。[ConfigWithMap コミュニティ サンプル コード](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap)から完全なサンプルをダウンロードできます
 


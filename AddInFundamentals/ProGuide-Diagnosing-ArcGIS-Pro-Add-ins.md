```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:  Esri, http://www.esri.com  
Date:          11/24/2020  
ArcGIS Pro:    2.7  
Visual Studio: 2017, 2019  
```


<!-- In this guide, you'll find solutions to the following issues sometimes encountered when developing with ArcGIS Pro add-ins: -->
このガイドでは、ArcGIS Pro アドインを使用して開発を行う際に時々遭遇する以下の問題の解決策を紹介します。

* [Visual Studio でビルドした後に ArcGIS Pro でアドインが読み込まれない](#Visual-Studio-でビルドした後に-ArcGIS-Pro-でアドインが読み込まれない)
* [ArcGIS.Core.CalledOnWrongThreadException の例外が発生する](#ArcGIS-Core-CalledOnWrongThreadException-の例外が発生する)
* [ArcGIS Pro でアドインが読み込まれない](#arcgis-pro-cannot-load-your-add-in)
* [ボタン コントロールで画像が読み込まれない](#image-does-not-load-on-a-button-control)
* [アセンブリ名の不一致により、Visual Studio でコンパイル時の警告が表示される](#assembly-name-mismatch-causes-visual-studio-to-display-a-compile-warning)
* [名前空間 (ネームスペース) の不一致により、コントロールが動作しなかったり消えたりする](#namespace-mismatch-causes-controls-to-not-work-or-disappear)
* [アドインにより起動時に Pro がクラッシュする](#add-in-causes-pro-to-crash-on-start-up)
* [ArcGIS Pro コントロールでの操作中に Visual Studio Designer でエラーが発生する](#error-in-visual-studio-designer-while-working-with-arcgis-pro-controls)
* [Visual Studio で ArcGIS Pro SDK テンプレートが見つからない](#arcgis-pro-sdk-templates-not-found-in-visual-studio)
* アドインのトラブルシューティング ユーティリティ:
  * [起動時に読み込まれた DAML 要素を表示する: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
  * [ダイナミックモードのイベント ログを有効にする: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)



#### Visual Studio でビルドした後に ArcGIS Pro でアドインが読み込まれない

###### 問題  
<!-- You launch ArcGIS Pro using the Visual Studio debugger or directly. Your add-in does not load in ArcGIS Pro and is missing from the ribbon. -->
Visual Studio のデバッガーを使用して ArcGIS Pro を起動するか、直接 ArcGIS Pro を起動すると、アドインが ArcGIS Pro で読み込まれず、リボンに表示されない。

<!-- There are multiple causes for this issue. -->
この問題の原因はいくつかあります。

###### 原因 1   
<!-- * You've deleted the add-in file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder. -->
* C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダ内のアドインファイル (\*.esriAddinX ファイル) を削除した。
<!-- * Without making any code changes, you build the add-in project in Visual Studio and start ArcGIS Pro or click the Start button in Visual Studio to start the debugger. -->
* コードを変更せずに、Visual Studio でアドイン プロジェクトをビルドして ArcGIS Pro を起動するか、Visual Studio の [開始] ボタンをクリックしてデバッガーを起動する。

###### 解決策     
<!-- From the Visual Studio Build menu, click the Rebuild Solution menu item. This creates the add-in file (*.esriAddinX file) under the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder. When you start ArcGIS Pro, your add-in will now load. -->
Visual Studio の [ビルド] メニューから [ソリューションのリビルド] をクリックします。これにより、C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダにアドインファイル (*.esriAddinX ファイル) が作成されます。ArcGIS Pro を起動するとアドインが読み込まれます。

<!-- When you Build the add-in project, Visual Studio performs an incremental build. This means that if there are no code changes since the last build, the assemblies and add-ins are not recreated. Since you've deleted the add-in file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder, ArcGIS Pro cannot load it.  A Rebuild in Visual Studio will remove all the intermediary and compiled files (including C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\\*.esriAddinX file) and recreate them after compilation. -->
アドインプロジェクトをビルドすると Visual Studio はインクリメンタル ビルドを実行します。これは、前回のビルドからコードの変更がない場合、アセンブリとアドインは再作成されないことを意味します。C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダからアドインファイル (*.esriAddinX ファイル) を削除したため ArcGIS Pro で読み込むことができません。Visual Studio でリビルドすると、すべての中間ファイルとコンパイル済みファイル (C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\\\*.esriAddinX ファイルを含む) が削除され、コンパイル後に再作成されます。

###### 原因 2   
<!-- The add-in you are attempting to load has a higher (newer) `desktopVersion` attribute value in the config.daml file than the ArcGIS Pro version on your machine. For example, you have ArcGIS Pro 2.0 on your machine, but the add-in you're loading was created using ArcGIS Pro 2.2 SDK. You can find the version of the add-in from the `desktopVersion` attribute value in the config.daml file. -->
読み込もうとしているアドインの、config.daml ファイルの `desktopVersion` 属性値がマシンの ArcGIS Pro バージョンよりも高い (新しい) 値になっている。例えば、マシンに ArcGIS Pro 2.0 がインストールされているが、読み込むアドインは ArcGIS Pro 2.2 SDK を使用して作成されている。アドインのバージョンは、config.daml ファイルの `desktopVersion` 属性値で確認することができます。

```xml
...
 <AddInInfo id="{979319f4-267c-4bf9-981b-a7e41c0cc9cc}" version="1.0" desktopVersion="2.2.xxxx">
    <Name>ProAppModule1</Name>   
    <Description>ProAppModule2 description</Description>
    <Image>Images\AddinDesktop32.png</Image>
```

###### 解決策  
<!-- Upgrade the ArcGIS Pro version on your machine to match the add-in version. The add-in could be using API calls that are available only in the newer version of ArcGIS Pro.  -->
マシンの ArcGIS Pro のバージョンをアドインのバージョンに一致するようアップグレードします。アドインは新しいバージョンの ArcGIS Pro でのみ利用可能な API を使用している可能性があります。

<!-- > The following two utilities can be used to troubleshoot issues with ArcGIS Pro add-ins: -->
> 以下の 2 つのユーティリティを使用して、ArcGIS Pro アドインでの問題のトラブルシューティングを行うことができます。

> * [起動時に読み込まれたDAML要素を表示する: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
> * [ダイナミックモードのイベント ログを有効にする: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)

<!-- Note: if the add-in you are attempting to load has a `desktopVersion` attribute value in the config.daml file of 1.4 or _earlier_ you must migrate your add-in to 2.0 or later. 2.0 was a breaking change release. You may incur compiler errors when migrating your add-in that will have to be fixed. Consult the [ProConcepts 2.0 Migration Guide, Migration Procedure](ProConcepts-2.0-Migration-Guide#migration-procedure) for the migration procedure. -->
注：読み込もうとしているアドインの config.daml ファイルの `desktopVersion` 属性値が 1.4 またはそれ以下の場合、アドインを 2.0 以降に移行する必要があります。2.0 は重大な変更があるリリースでした。アドインを移行する際に修正が必要なコンパイラエラーが発生する可能性があります。移行手順については [ProConcepts 2.0 Migration Guide, Migration Procedure](ProConcepts-2.0-Migration-Guide#migration-procedure) をご参照ください。

###### 原因 3
<!-- The add-in you are attempting to load might not be digitally signed.  ArcGIS Pro on your system could be configured to load only digitally signed add-ins.  These settings are defined in ArcGIS Pro using the Add-In Manager. Add-In Manager can be accessed from Pro's backstage.  Using the Add-In Manager you can configure ArcGIS Pro to load only digitally signed add-ins.   -->
読み込もうとしているアドインがデジタル署名されていない可能性があります。システム上の ArcGIS Pro は、デジタル署名されたアドインのみをロードするように構成できます。これらの設定は、ArcGIS Pro でアドイン マネージャーを使用して定義されます。アドイン マネージャーには Pro の設定からアクセスできます。アドイン マネージャを使用して、デジタル署名されたアドインのみを読み込むように ArcGIS Pro を構成できます。

###### 解決策  

<!-- To check the settings defined in the Add-In Manager, launch ArcGIS Pro. From the start-up page access the backstage by clicking on "About ArcGIS Pro".  Click on the "Add-In Manager" tab.  Click on Options. You can see the different settings that can be used to control the loading of add-ins.  Check to see if you have either one of the first two radio button options checked on. -->
アドイン マネージャで定義された設定を確認するには、ArcGIS Pro を起動します。スタートアップ ページから、[ArcGIS Pro について] をクリックして設定にアクセスします。[アドイン マネージャー] タブをクリックします。[オプション] をクリックします。アドインの読み込みを制御するために使用できるさまざまな設定を確認することができます。最初の 2 つのラジオボタンのオプションのいずれかがオンになっているかどうかを確認します。

![add-in-manager.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/add-in-manager.png "Add-In Manager")

<!-- >Note: You can also perform some [advanced configurations of ArcGIS Pro to control loading of Add-ins using registry keys](ArcGIS-Pro-Registry-Keys#blockaddins).   -->
> 注：また、ArcGIS Pro のいくつかの高度な設定を実行して、[レジストリ キー](ArcGIS-Pro-Registry-Keys#blockaddin)を使用しアドインの読み込みを制御することもできます。

#### ArcGIS.Core.CalledOnWrongThreadException の例外が発生する

###### 問題   
<!-- When you're debugging or using an add-in, you receive an ArcGIS.Core.CalledOnWrongThreadException error. -->
デバッグまたはアドインを使用しているときに、ArcGIS.Core.CalledOnWrongThreadException エラーが発生する。

![called-on-wrong-thread-exception.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/called-on-wrong-thread-exception.png "Called on wrong thread exception")

###### 原因   
<!-- If an API method on a particular object in your add-in is called on the wrong thread, the call generates an ArcGIS.Core.CalledOnWrongThreadException exception. Refer to [Tasks and the task asynchronous pattern](ProConcepts-Framework#tasks-and-the-task-asynchronous-pattern) topic in the [ProConcepts: Framework](ProConcepts-Framework). -->
アドイン内の特定のオブジェクトの API メソッドが間違ったスレッドで呼び出された場合、その呼び出しによって ArcGIS.Core.CalledOnWrongThreadException エラーが発生します。[ProConcepts: Framework](ProConcepts-Framework) の [タスクとタスクの非同期パターン](ProConcepts-Framework#tasks-and-the-task-asynchronous-pattern) を参照してください。

###### 解決策  
<!-- The ArcGIS Pro framework provides a custom Task scheduler that should be used when dispatching Tasks that make calls to synchronous methods within ArcGIS Pro SDK. Add-in developers should call QueuedTask.Run. -->
ArcGIS Pro フレームワークには、ArcGIS Pro SDK 内の同期メソッドへの呼び出しを行うタスクをディスパッチする際に使用するカスタム タスク スケジューラが提供されています。アドイン開発者は、QueuedTask.Run を呼び出す必要があります。

```cs    
  Task t = QueuedTask.Run(()=>
      {
        // Call synchronous SDK methods here
      });
```

<!-- The method in your add-in that is throwing this error is a synchronous method.  Synchronous methods should be called on the worker thread only. Methods of this type are annotated within the API reference, and a code tip will appear when hovering over the method. The code tip will say "This method must be called on the MCT. Use QueuedTask.Run." -->
このエラーをスローしているアドインのメソッドは同期メソッドです。同期メソッドはワーカースレッドでのみ呼び出される必要があります。このタイプのメソッドは、APIリファレンス内で注釈が付けられており、メソッド上にカーソルを合わせるとコードのヒントが表示されます。コードのヒントには、「このメソッドは MCT で呼び出す必要があります。QueuedTask.Run を使用してください。」と表示されます。

![mct.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/MCT.png "MCT")

#### ArcGIS Pro でアドインが読み込まれない  

###### 問題 
<!-- * Your add-in has been successfully installed on a client machine -->
* アドインがクライアント マシンに正常にインストールされました。
<!-- * Your add-in worked fine on a previous release -->
* アドインは以前のリリースでは問題なく動作しました。
<!-- * Your add-in is no longer being loaded by Pro, even after you have deleted the assembly cache folder for the add-in. -->
* アドインのアセンブリキャッシュフォルダを削除した後でも、アドインはProによってロードされなくなります。

###### 原因   
<!-- Copy Local on at least one of your ArcGIS Pro assembly references is set to **true**. -->
ArcGIS Pro アセンブリ参照の少なくとも 1 つでのローカルのコピーが **true** に設定されています。

###### 解決策  
<!-- Check the properties of all your ArcGIS Pro assembly references in your add-in project. Ensure the Copy Local setting is set to **false**. By default, whenever a .NET assembly reference is added to your project, the default Visual Studio behavior is to set "Copy Local" to true (You cannot change this default behavior in Visual Studio). Whenever you manually add an ArcGIS Pro assembly reference to your add-in project make sure to set Copy Local to **false**. This is detailed in [ProConcepts Advanced Topics, ArcGIS Pro Assembly references in your project](ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) -->
アドイン プロジェクト内のすべての ArcGIS Pro アセンブリ参照のプロパティを確認します。ローカルコピーの設定が **false** に設定されていることを確認してください。デフォルトでは、.NET アセンブリ参照がプロジェクトに追加されるたびに、Visual Studio のデフォルトの動作では、[Copy Local] を true に設定されます (Visual Studio では、このデフォルトの動作を変更することはできません)。ArcGIS Pro アセンブリ参照をアドイン プロジェクトに手動で追加する場合は、[Copy Local] を **false** に設定してください。詳細は [ProConcepts Advanced Topics, ArcGIS Pro Assembly references in your project](ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) を参照してください。

#### ボタン コントロールで画像が読み込まれない

###### 問題    
<!-- * You add an image file to your add-in project in Visual Studio.  -->
* Visual Studio のアドインプロジェクトに画像ファイルを追加します。
<!-- * You then reference your image in the config.daml file to be used by the button element like this: -->
* 次に、config.daml ファイルで画像を参照し、次のように button 要素で使用するようにします。

```xml
<button id="MyButton" caption="MyButton" className="MyButton" loadOnClick="true" 
       smallImage="Images\CustomImage16.png" 
       largeImage="Images\CustomImage32.png">
       <tooltip heading="Tooltip Heading">Tooltip text<disabledText /></tooltip>
        </button>
```

<!-- * You compile your add-in and start ArcGIS Pro. You notice that the button loaded on the ArcGIS Pro ribbon does not display the custom image. -->
* アドインをコンパイルして ArcGIS Pro を起動します。ArcGIS Pro リボンにロードされたボタンにカスタム イメージが表示されていないことがわかる。

###### 原因   
<!-- The Build Action property of the image in your Visual Studio project is set as "Resource." -->
* Visual Studio プロジェクトの画像の Build Action プロパティが "Resource" に設定されています。

###### 解決策  
<!-- Change the Build Action property for the image file to "AddInContent". -->
 画像ファイルの Build Action プロパティを"AddInContent" に変更します。

![addincontent.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/AddInContent.png "Build Action: AddInContent")

<!-- Custom images used by a button control in ArcGIS Pro need to be added to the Visual Studio add-in project as "AddInContent." By default, an image added to a WPF project (ArcGIS Pro add-in project) in Visual Studio has the Build Action set as "Resource."   -->
ArcGIS Pro のボタン コントロールで使用されるカスタム イメージは、Visual Studio のアドイン プロジェクトに "AddInContent" として追加する必要があります。デフォルトでは、Visual Studio の WPF プロジェクト (ArcGIS Pro アドイン プロジェクト) に追加されたイメージは、ビルド アクションが "Resource" として設定されています。

<!-- When ArcGIS Pro starts, it does not auto-load the add-in's dll (by default). Hence, images included as "resources" in the add-in's assembly are not available when ArcGIS Pro starts. Only the UI elements defined in the add-in's config.daml are loaded by ArcGIS Pro at start-up. If the image is included in the add-in by setting its "Build Action" to "AddInContent," ArcGIS Pro will extract the image from within the add-in (\*.esriAddInX file) and load it on the ribbon. -->
ArcGIS Pro の起動時には、アドインの dll が自動的にロードされません (デフォルトでは)。そのため、アドインのアセンブリに "resources" として含まれるイメージは、ArcGIS Pro の起動時には使用できません。アドインの config.daml で定義された UI 要素のみが、ArcGIS Pro の起動時に読み込まれます。"Build Action" を "AddInContent" に設定してアドインに画像が含まれている場合、ArcGIS Pro は、アドイン (\*.esriAddInX ファイル) 内から画像を抽出し、リボン上にロードします。

#### アセンブリ名の不一致により、Visual Studio でコンパイル時の警告が表示される 

###### 問題  
<!-- When you compile an add-in project, you get a warning in Visual Studio that says "\<AddInAssembly.dll> was not found. The value of the defaultAssembly attribute in the config.daml should match the name of the of the assembly for the add-in project." -->
アドイン・プロジェクトをコンパイルすると、Visual Studioで 「\<AddInAssembly.dll>が見つかりませんでした 。config.daml の defaultAssembly 属性の値は、アドインプロジェクトのアセンブリの名前と一致する必要があります。」という警告が表示されます。

![defaultAssembly.png](https://Esri.github.io/arcgis-pro-sdk/images/Home/defaultAssembly.png "Missing default assembly")

###### 原因   
<!-- The config.daml file in an ArcGIS Pro add-in specifies the name of the assembly using the defaultAssembly attribute. If the assembly does not exist in the add-in package (.esriAddInX file), a warning appears in Visual Studio when the add-in is compiled. -->
ArcGIS Pro アドインの config.daml ファイルは、defaultAssembly 属性を使用してアセンブリの名前を指定します。アセンブリがアドイン パッケージ (.esriAddInX ファイル) に存在しない場合、アドインのコンパイル時に Visual Studio で警告が表示されます。

###### 解決策  
 <!-- Find the defaultAssembly attribute value listed in your config.daml file. Access your add-in project's Properties page through its context menu. Confirm that the entry in the Assembly Name text box matches the defaultAssembly attribute value from the config.daml file. -->
config.daml ファイルにリストされている defaultAssembly 属性値を見つけます。コンテキスト メニューからアドインプロジェクトの [プロパティ] にアクセスします。[アセンブリ名] テキストボックス内の名称が config.daml ファイルの defaultAssembly 属性値と一致していることを確認します。

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="MyRenamedAssembly.dll" defaultNamespace="MyRenamedAssembly" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

![project-assembly.png](https://Esri.github.io/arcgis-pro-sdk/images/Home/project-assembly.png "Project's default assembly")

#### 名前空間 (ネームスペース) の不一致により、コントロールが動作しなかったり消えたりする

###### 問題  
<!-- When you click a button on the ArcGIS Pro ribbon created by your add-in, the button disappears.  -->
アドインで作成した ArcGIS Pro のリボン上のボタンをクリックすると、ボタンが消えてしまいます。

###### 原因   
<!-- The button's class (or code behind) is not found by the ArcGIS Pro add-in framework. This is most likely because the namespace declared in the config.daml file and the namespace of the button’s class file do not match. -->
ボタンのクラス (またはコードビハインド) が ArcGIS Pro アドイン フレームワークで見つかりません。これは、config.daml ファイルで宣言されたネームスペースとボタンのクラスファイルのネームスペースが一致しないことが原因である可能性が高いです。

###### 解決策  

<!-- Find the defaultNamespace attribute value listed in your config.daml file.  -->
config.daml ファイルに記載されているdefaultNamespace 属性値を探します。

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="ProAppModule1.dll" defaultNamespace="MyRenamedAddin" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

<!-- Access your add-in project's Properties page through its context menu. Confirm that the entry in the Default Namespace text box matches the defaultNamespace attribute value from the config.daml file. All newly added classes receive the default namespace specified in the project’s properties. -->
コンテキストメニューからアドインプロジェクトのプロパティページにアクセスします。Default Namespace テキスト・ボックスのエントリが config.daml ファイルの defaultNamespace 属性値と一致していることを確認します。新しく追加されたクラスはすべて、プロジェクトのプロパティで指定されたデフォルトの名前空間を受け取ります。

![project-namespace.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/project-namespace.png "Project's default namespace")

<!-- If your button class (or any ArcGIS Pro Control) is inside a folder in the add-in project or inside a nested namespace, enter the fully qualified class name for the button's className attribute in the config.daml file. The following example shows a button class in the "RenderingAddin.Ribbon.ActivateButton" namespace: -->
ボタン クラス (または任意の ArcGIS Pro コントロール) がアドイン プロジェクトのフォルダ内、または入れ子になったネームスペース内にある場合は、config.daml ファイルにボタンの className 属性に完全修飾クラス名を入力します。次の例は、"RenderingAddin.Ribbon.ActivateButton" ネームスペース内のボタン クラスを示しています。

```xml

  <button id="RenderingAddin_Ribbon_ActivateButton"
caption="ActivateButton" 
        className="RenderingAddin.Ribbon.ActivateButton"...


```
#### アドインにより起動時に Pro がクラッシュする

###### 問題
<!-- An add-in that had previously worked on the previous *2.x* release of Pro crashes the application after an upgrade of Pro. -->
以前の 2.x でリリースされた Pro で動作していたアドインが、Pro をアップグレードするとアプリケーションがクラッシュします。

###### 原因
<!-- Assuming that this is *not* a coding issue (null variable, bad path or name in your code, etc,etc), check your Pro API assembly references in the Visual Studio IDE. The most common cause of unexplained add-in crashes after a Pro upgrade are Pro API assembly references with the `Copy Local` property set to *true*. By default, Visual Studio sets Copy Local = true for _**any**_ assembly reference added to a .NET project. There is no way to change this default behavior. Any assembly with Copy Local = true semantics is copied to the Pro add-in (or configuration or plug-in) assembly cache at runtime. If the Pro API assembly copied is the wrong version then when the add-in loads it, it (and Pro) will crash. -->
コーディングの問題 (null 変数、コード内の不正なパスや名前など) ではないと仮定して、Visual Studio IDE で Pro API アセンブリ参照をチェックしてください。Pro のアップグレード後に原因不明のアドインがクラッシュする最も一般的な原因は、"Copy Local" プロパティが "true" に設定された Pro API アセンブリ参照です。デフォルトでは、Visual Studio は、.NET プロジェクトに追加されたアセンブリ参照に対して、Copy Local = true を設定します。このデフォルトの動作を変更する方法はありません。Copy Local = true セマンティクスを持つアセンブリは、実行時に Pro アドイン (または構成やプラグイン) のアセンブリキャッシュにコピーされます。コピーされた Pro API アセンブリのバージョンが間違っている場合、アドインがロードされると、Pro も含めクラッシュします。


###### 解決策

<!-- In Visual Studio, check your Pro API assembly properties. Change any Copy Local = true settings to Copy Local = false. Recompile and redeploy your add-in (double-click, xcopy, if it was being loaded from a well-known folder) -->
Visual Studio で、Pro API アセンブリのプロパティを確認します。Copy Local = true の設定を Copy Local = false に変更します。アドインを再度コンパイルして再配置します (既知のフォルダからロードされている場合は、ダブルクリックして xcopy を実行します)。

<!-- Note: The Pro SDK project templates ensure that Pro API references automatically added (by the template) when a project (.csproj or .vbproj) is created have Copy Local = false. Copy Local = true only occurs for references you add "by hand" at some point after the project has been created. -->
注: Pro SDK プロジェクト テンプレートは、プロジェクト (.csproj または .vbproj) が作成されたときに、Pro API 参照が (テンプレートによって) 自動的に追加されるように、Copy Local = false になっています。Copy Local = true は、プロジェクトが作成された後のある時点で "手動で" 追加した参照に対してのみ発生します。

#### ArcGIS Pro コントロールでの操作中に Visual Studio Designer でエラーが発生する

###### 問題
<!-- For certain controls ([Coordinate System picker](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15082.html)) you will get the following error in the Visual Studio designer: "Cannot create an instance of CoordinateSystemsControl". -->
特定のコントロール ([Coordinate System picker](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15082.html)) では、Visual Studio デザイナーで「CoordinateSystemsControl のインスタンスを作成できません。」というエラーが発生します。


![controls-design-dependencies.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/controls-design-dependencies.png "Error in designer")


###### 原因   
<!-- This error is caused because of missing references in your project that are required by the control to view them in the Visual Studio designer.   -->
このエラーは、Visual Studio のデザイナーで表示するためにコントロールが必要とするプロジェクト内の参照が欠落しているために発生します。 

###### 解決策

<!-- If you are having problems viewing these controls in the Visual Studio Designer, you may need to add these additional dependencies from the ArcGIS Pro installation folder to your Visual Studio project. Note: Esri.ArcGIS.ItemIndex.dll has a dependecy on System.Web.dll. None of these are required for run-time. -->
Visual Studio デザイナーでこれらのコントロールを表示する際に問題が発生した場合は、ArcGIS Pro のインストール フォルダから Visual Studio プロジェクトにこれらの依存関係を追加する必要がある場合があります。
注: Esri.ArcGIS.ItemIndex.dll は System.Web.dll に依存しています。これらはいずれも実行時には必要ありません。


* ArcGIS.Desktop.Shared.WPF.dll
* ArcGIS.Desktop.DataGrid.Contrib.Wpf.dll
* Esri.ArcGIS.itemIndex.dll
* System.Web.dll

#### Visual Studio で ArcGIS Pro SDK テンプレートが見つからない

###### 問題

<!-- In Visual Studio, when you attempt to create a new Add-in\Configurations project you are not able to see the templates listed under the ArcGIS Pro Add-ins folder. -->
Visual Studio では、新しいアドインプロジェクトや Configurations プロジェクトを作成しようとすると、ArcGIS Pro アドインフォルダの下にリストされているテンプレートが表示されません。

###### 原因  

<!-- The .NET Framework version selected in the New Project dialog does not meet the minimum required version for the ArcGIS Pro SDK. -->
[新しいプロジェクト] ダイアログで選択された .NET Framework のバージョンが、ArcGIS Pro SDK に必要な最小バージョンを満たしていません。

###### 解決策
<!-- ArcGIS Pro SDK requires .NET Framework 4.8.0 or higher.  In the New Project dialog in Visual Studio, select .NET Framework 4.8.0 in the combo box. You will now be able to see the ArcGIS Pro Add-in project types. -->
ArcGIS Pro SDK を使用するには、.NET Framework 4.8.0 以上が必要です。 Visual Studio の [新しいプロジェクト] ダイアログで、コンボ ボックスで .NET Framework 4.8.0 を選択します。これで、ArcGIS Pro アドインのプロジェクト タイプが表示されます。

![NETfwkReqCorrect.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/NETfwkReqCorrect.png ".NET Framework version")

<!-- If .NET Framework 4.8.0 is not available and you are using Visual Studio 2017, you have to download and install the ".NET Framework 4.8 Developer Pack".  If .NET Framework 4.8.0 is not available and you are using Visual Studio 2019, you can use the Visual Studio Installer, choose to "modify Installation Details", check the ".NET Framework 4.8 development tools" checkbox, and then click "Modify" as shown here:   -->
.NET Framework 4.8.0 が利用できず、Visual Studio 2017 を使用している場合は、「.NET Framework 4.8 Developer Pack」をダウンロードしてインストールする必要があります。 .NET Framework 4.8.0 が利用できず、Visual Studio 2019 を使用している場合は、Visual Studio Installer を使用し、[インストールの詳細を変更] を選択し、[.NET Framework 4.8 開発ツール] にチェックを入れ、以下のように [変更] をクリックします。


![NETfwkInstall.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/NETfwkInstall.png ".NET Framework installation")

<!-- Please consult technical support article [How To: Convert a version 2.0 to 2.4 ArcGIS Pro SDK add-in solution to Pro 2.5 and later versions](https://support.esri.com/en/Technical-Article/000022645) for more information -->

詳細はテクニカル サポートの [How To: Convert a version 2.0 to 2.4 ArcGIS Pro SDK add-in solution to Pro 2.5 and later versions](https://support.esri.com/en/Technical-Article/000022645) を参照してください。
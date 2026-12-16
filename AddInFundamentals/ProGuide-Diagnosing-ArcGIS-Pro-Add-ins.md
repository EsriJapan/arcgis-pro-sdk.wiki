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
In this guide, you'll find solutions to the following issues sometimes encountered when developing with ArcGIS Pro addins:
-->
このガイドでは、ArcGIS Pro アドインを使用して開発を行う際に時々遭遇する以下の問題の解決策を紹介します。

<!--
* [3.3 - 3.6 Add-in does not compile in ArcGIS Pro 3.7](#33---36-add-in-does-not-compile-in-arcgis-pro-37)
* [Compiling in 3.7 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error](#compiling-in-37-gives-me-a-the-specified-runtimeidentifier-win10-x64-is-not-recognized-error)
* [Changing the NuGet package to 3.7 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error](#changing-the-nuget-package-to-37-gives-me-a-nu1202-package-esriarcgisproextensions30-is-not-compatible-error)
* [3.0 - 3.2 Add-in does not compile in ArcGIS Pro 3.3](#30---32-add-in-does-not-compile-in-arcgis-pro-33)
* [Compiling in 3.3 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error](#compiling-in-33-gives-me-a-the-specified-runtimeidentifier-win10-x64-is-not-recognized-error)
* [Changing the NuGet package to 3.3 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error](#changing-the-nuget-package-to-33-gives-me-a-nu1202-package-esriarcgisproextensions30-is-not-compatible-error)
* [2.x Add-in not loaded by ArcGIS Pro 3.0](#2x-addin-not-loaded-by-arcgis-pro-30)
* [2.x Add-in does not compile in ArcGIS Pro 3.0](#2x-addin-does-not-compile-in-arcgis-pro-30)
* [Add-in not loaded by ArcGIS Pro after building it in Visual Studio](#addin-not-loaded-by-arcgis-pro-after-building-it-in-visual-studio)
* [ArcGIS.Core.CalledOnWrongThreadException exception occurs](#arcgiscorecalledonwrongthreadexception-exception-occurs)
* [ArcGIS Pro cannot load your Add-in](#arcgis-pro-cannot-load-your-addin)
* [Image does not load on a Button control](#image-does-not-load-on-a-button-control)
* [Assembly name mismatch causes Visual Studio to display a compile warning](#assembly-name-mismatch-causes-visual-studio-to-display-a-compile-warning)
* [Namespace mismatch causes controls to not work or disappear](#namespace-mismatch-causes-controls-to-not-work-or-disappear)
* [Add-in causes Pro to crash on start-up](#addin-causes-pro-to-crash-on-start-up)
* [Copy-local=No is not working](#copy-localno-is-not-working)
* Utilities to troubleshoot add-ins:
  * [View the DAML elements loaded at startup: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
  * [Enable dynamic mode event logging: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)


-->

* [3.3 - 3.6 アドインが ArcGIS Pro 3.7 でコンパイルされない](#33---36-アドインが-arcgis-pro-37-でコンパイルされない)
* [3.7 でコンパイルすると "The specified RuntimeIdentifier win10-x64 is not recognized" エラーが発生する](#37-でコンパイルすると-the-specified-runtimeidentifier-win10-x64-is-not-recognized-エラーが発生する)
* [NuGet パッケージを 3.7 に変更すると "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" エラーが表示される](#nuget-パッケージを-37-に変更すると-nu1202-package-esriarcgisproextensions30-is-not-compatible-エラーが表示される)
* [3.0 - 3.2 アドインが ArcGIS Pro 3.3 でコンパイルされない](#30---32-アドインが-arcgis-pro-33-でコンパイルされない)
* [3.3 でコンパイルすると "The specified RuntimeIdentifier win10-x64 is not recognized" エラーが発生する](#33-でコンパイルすると-the-specified-runtimeidentifier-win10-x64-is-not-recognized-エラーが発生する)
* [NuGet パッケージを 3.3 に変更すると "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" エラーが表示される](#nuget-パッケージを-33-に変更すると-nu1202-package-esriarcgisproextensions30-is-not-compatible-エラーが表示される)
* [2.x アドインが ArcGIS Pro 3.0 で読み込まれない](#2.x-アドインが-ArcGIS-Pro-3.0-で読み込まれない)
* [2.x アドインが ArcGIS Pro 3.0 でコンパイルされない](#2.x-アドインが-ArcGIS-Pro-3.0-でコンパイルされない)
* [Visual Studio でビルドした後に ArcGIS Pro でアドインが読み込まれない](#Visual-Studio-でビルドした後に-ArcGIS-Pro-でアドインが読み込まれない)
* [ArcGIS.Core.CalledOnWrongThreadException の例外が発生する](#ArcGIS-Core-CalledOnWrongThreadException-の例外が発生する)
* [ArcGIS Pro でアドインが読み込まれない](#ArcGIS-Pro-でアドインが読み込まれない)
* [ボタン コントロールで画像が読み込まれない](#ボタン-コントロールで画像が読み込まれない)
* [アセンブリ名の不一致により、Visual Studio でコンパイル時の警告が表示される](#アセンブリ名の不一致により、Visual-Studio-でコンパイル時の警告が表示される)
* [名前空間 (ネームスペース) の不一致により、コントロールが動作しなかったり消えたりする](#名前空間-(ネームスペース)-の不一致により、コントロールが動作しなかったり消えたりする)
* [アドインにより起動時に Pro がクラッシュする](#アドインにより起動時に-Pro-がクラッシュする)
* [Copy-local=No が機能しない](#copy-localno-が機能しない)
* アドインのトラブルシューティング ユーティリティ:
  * [起動時に読み込まれた DAML 要素を表示する: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
  * [ダイナミックモードのイベント ログを有効にする: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)



<!--
## 3.3 - 3.6 Add-in does not compile in ArcGIS Pro 3.7
-->
## 3.3 - 3.6 アドインが ArcGIS Pro 3.7 でコンパイルされない

<!-- 
If you are seeing errors similar to the following:
-->
以下のようなエラーが表示される場合：

```xml
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.3.7.0, Culture=neutral, 
   PublicKeyToken=8fc3cc631e44ad86' uses 'System.Runtime, Version=10.0.0.0, Culture=neutral, 
   PublicKeyToken=b03f5f7f11d50a3a' which has a higher version than referenced assembly 'System.Runtime' 
   with identity 'System.Runtime, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'  
   "YourProjectName here" ...
```

<!-- 
Change your target framework to .NET 10. At 3.7, ArcGIS Pro has moved to .NET 10.0. Consult [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information
-->
ターゲット フレームワークを .NET 10 に変更します。3.7 で ArcGIS Pro は .NET 10.0 に移行しました。詳しくは [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) をご参照ください。


<!--
## Compiling in 3.7 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error 
-->
## 3.7 でコンパイルすると "The specified RuntimeIdentifier win10-x64 is not recognized" エラーが発生する 

<!--
With .NET 10, you may need to change the value of your .csproj or .vbproj `<RuntimeIdentifier>`. Open your .csproj and ensure the following lines show the correct content. Change as needed:
-->
.NET 10 では、.csproj または.vbproj の`<RuntimeIdentifier>` の値を変更する必要があるかもしれません。.csproj を開き、以下の行が正しい内容を示していることを確認してください。必要に応じて変更してください。

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->

```

<!--
Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information
-->
詳しくは [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) をご参照ください。


<!--
## Changing the NuGet package to 3.7 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error
-->
## NuGet パッケージを 3.7 に変更すると "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" エラーが表示される

<!--
When changing the NuGet package reference at 3.7, I get the following error:
-->
3.7 で NuGet パッケージの参照を変更すると、以下のエラーが発生します。

```xml
Error	NU1202	Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx is not compatible with net10.0-windows7.0 
(.NETCoreApp,Version=v8.0). Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx supports: net10.0-windows7.0 
(.NETCoreApp,Version=v8.0) AcmeAddin C:\Users\tester\source\AcmeAddin\AcmeAddin.csproj
```

<!--
You need to change your target framework to .NET 10. At 3.7, ArcGIS Pro has moved to .NET 10.0. Consult [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information
-->
ターゲット フレームワークを .NET 10 に変更する必要があります。3.7 で ArcGIS Pro は .NET 10.0 に移行しました。詳しくは [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) をご参照ください。

<!--
## 3.0 - 3.2 Add-in does not compile in ArcGIS Pro 3.3
-->
## 3.0 - 3.2 アドインが ArcGIS Pro 3.3 でコンパイルされない

<!-- 
If you are seeing errors similar to the following:
-->
以下のようなエラーが表示される場合：

```xml
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.3.0.0, Culture=neutral, 
   PublicKeyToken=8fc3cc631e44ad86' uses 'System.Runtime, Version=8.0.0.0, Culture=neutral, 
   PublicKeyToken=b03f5f7f11d50a3a' which has a higher version than referenced assembly 'System.Runtime' 
   with identity 'System.Runtime, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'  
   "YourProjectName here" ...
```

<!-- 
Change your target framework to .NET 8. At 3.3, ArcGIS Pro has moved to .NET 8.0. Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information
-->
ターゲット フレームワークを .NET 8 に変更します。3.3 で ArcGIS Pro は .NET 8.0 に移行しました。詳しくは [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) をご参照ください。

<!--
## Compiling in 3.3 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error 
-->
## 3.3 でコンパイルすると "The specified RuntimeIdentifier win10-x64 is not recognized" エラーが発生する 

<!--
With .NET 8, you may need to change the value of your .csproj or .vbproj `<RuntimeIdentifier>`. Open your .csproj and ensure the following lines show the correct content. Change as needed:
-->
.NET 8 では、.csproj または.vbproj の`<RuntimeIdentifier>` の値を変更する必要があるかもしれません。.csproj を開き、以下の行が正しい内容を示していることを確認してください。必要に応じて変更してください。

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->

```

<!--
Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information
-->
詳しくは [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) をご参照ください。

<!--
## Changing the NuGet package to 3.3 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error
-->
## NuGet パッケージを 3.3 に変更すると "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" エラーが表示される

<!--
When changing the NuGet package reference at 3.3, I get the following error:
-->
3.3 で NuGet パッケージの参照を変更すると、以下のエラーが発生します。

```xml
Error	NU1202	Package Esri.ArcGISPro.Extensions30 3.3.0.52579 is not compatible with net6.0-windows7.0 
(.NETCoreApp,Version=v6.0). Package Esri.ArcGISPro.Extensions30 3.3.0.52579 supports: net8.0-windows7.0 
(.NETCoreApp,Version=v8.0) AcmeAddin C:\Users\tester\source\AcmeAddin\AcmeAddin.csproj
```

<!--
You need to change your target framework to .NET 8. At 3.3, ArcGIS Pro has moved to .NET 8.0. Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information
-->
ターゲット フレームワークを .NET 8 に変更する必要があります。3.3 で ArcGIS Pro は .NET 8.0 に移行しました。詳しくは [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) をご参照ください。

<!--
## 2.x Addin not loaded by ArcGIS Pro 3.0
-->
## 2.x アドインが ArcGIS Pro 3.0 で読み込まれない

<!--
Addins are not forwards compatible across major releases. You will have to [migrate you add-in to 3.0](ProConcepts-3.0-Migration-Guide)
-->
アドインは、メジャーリリース間で前方互換性がありません。アドインを 3.0 に移行する必要があります.
詳細は [migrate you add-in to 3.0](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide) をご参照ください

<!--
## 2.x Addin does not compile in ArcGIS Pro 3.0
-->
## 2.x アドインが ArcGIS Pro 3.0 でコンパイルされない

<!--
ArcGIS Pro 3.0 is a **breaking change release**. ArcGIS Pro 3.0 has moved from .NET Framework 4.8 to .NET 6.0. You will have to [migrate you add-in to 3.0](ProConcepts-3.0-Migration-Guide), recompile, and fix any breaking changes.

-->

ArcGIS Pro 3.0 は **重大な変更を伴うリリース** です。ArcGIS Pro 3.0 は .NET Framework 4.8 から .NET 6.0 に移行しています。このため、[アドインを 3.0 に移行](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide)し、再コンパイルし、変更箇所を修正する必要があります。

<!--
## Addin not loaded by ArcGIS Pro after building it in Visual Studio
-->
## Visual Studio でビルドした後に ArcGIS Pro でアドインが読み込まれない

<!--
### Issue  
-->
### 問題  

<!--
You launch ArcGIS Pro using the Visual Studio debugger or directly. Your addin does not load in ArcGIS Pro and is missing from the ribbon.

-->
Visual Studio のデバッガーを使用して ArcGIS Pro を起動するか、直接 ArcGIS Pro を起動すると、アドインが ArcGIS Pro で読み込まれず、リボンに表示されない。

<!--
There are multiple causes for this issue.
-->
この問題の原因はいくつかあります。


<!--
### Cause 1   
-->
### 原因 1

<!--
* You've deleted the addin file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder.
-->
* C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダ内のアドインファイル (\*.esriAddinX ファイル) を削除した。


<!--
* Without making any code changes, you build the add-in project in Visual Studio and start ArcGIS Pro or click the Start button in Visual Studio to start the debugger.

-->
* コードを変更せずに、Visual Studio でアドイン プロジェクトをビルドして ArcGIS Pro を起動するか、Visual Studio の [開始] ボタンをクリックしてデバッガーを起動する。

<!--
### Solution     
-->
### 解決策

<!--
From the Visual Studio Build menu, click the Rebuild Solution menu item. This creates the add-in file (*.esriAddinX file) under the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder. When you start ArcGIS Pro, your add-in will now load.

-->
Visual Studio の [ビルド] メニューから [ソリューションのリビルド] をクリックします。これにより、C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダにアドインファイル (*.esriAddinX ファイル) が作成されます。ArcGIS Pro を起動するとアドインが読み込まれます。

<!--
When you Build the addin project, Visual Studio performs an incremental build. This means that if there are no code changes since the last build, the assemblies and addins are not recreated. Since you've deleted the addin file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder, ArcGIS Pro cannot load it.  A Rebuild in Visual Studio will remove all the intermediary and compiled files (including C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\\*.esriAddinX file) and recreate them after compilation.

-->
アドインプロジェクトをビルドすると Visual Studio はインクリメンタル ビルドを実行します。これは、前回のビルドからコードの変更がない場合、アセンブリとアドインは再作成されないことを意味します。C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro フォルダからアドインファイル (*.esriAddinX ファイル) を削除したため ArcGIS Pro で読み込むことができません。Visual Studio でリビルドすると、すべての中間ファイルとコンパイル済みファイル (C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\\*.esriAddinX ファイルを含む) が削除され、コンパイル後に再作成されます。

<!--
### Cause 2
-->
### 原因 2

<!--
The addin you are attempting to load has a higher (newer) `desktopVersion` attribute value in the config.daml file than the ArcGIS Pro version on your machine. For example, you have ArcGIS Pro 2.6 on your machine, but the addin you're loading was created using ArcGIS Pro 2.9 SDK. You can find the version of the addin from the `desktopVersion` attribute value in the config.daml file.
-->
読み込もうとしているアドインの、config.daml ファイルの `desktopVersion` 属性値がマシンの ArcGIS Pro バージョンよりも高い (新しい) 値になっている。例えば、マシンに ArcGIS Pro 2.6 がインストールされているが、読み込むアドインは ArcGIS Pro 2.9 SDK を使用して作成されている。アドインのバージョンは、config.daml ファイルの `desktopVersion` 属性値で確認することができます。

```xml
...
 <AddInInfo id="{979319f4-267c-4bf9-981b-a7e41c0cc9cc}" version="1.0" desktopVersion="2.2.xxxx">
    <Name>ProAppModule1</Name>   
    <Description>ProAppModule2 description</Description>
    <Image>Images\AddinDesktop32.png</Image>
```

<!--
### Solution  
-->
### 解決策

<!--
Upgrade the ArcGIS Pro version on your machine to match the addin version. The addin could be using API calls that are available only in the newer version of ArcGIS Pro. 

-->
マシンの ArcGIS Pro のバージョンをアドインのバージョンに一致するようアップグレードします。アドインは新しいバージョンの ArcGIS Pro でのみ利用可能な API を使用している可能性があります。

<!--
> The following two utilities can be used to troubleshoot issues with ArcGIS Pro addins:
-->
> 以下の 2 つのユーティリティを使用して、ArcGIS Pro アドインでの問題のトラブルシューティングを行うことができます。

<!--
> * [View the DAML elements loaded at startup: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
> * [Enable dynamic mode event logging: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)
-->
> * [起動時に読み込まれたDAML要素を表示する: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
> * [ダイナミックモードのイベント ログを有効にする: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)


<!--
Note: ArcGIS Pro **3.0** is a breaking change release. All 2.x addins must be [migrated to 3.0](ProConcepts-3.0-Migration-Guide) before they can be run on ArcGIS Pro 3.0.

-->
注: ArcGIS Pro **3.0** は重大な変更を伴うリリースです。すべての 2.x アドインは、ArcGIS Pro 3.0 で実行する前に [3.0 に移行](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-3.0-Migration-Guide)する必要があります。

<!--
### Cause 3
-->
### 原因 3

<!--
The addin you are attempting to load might not be digitally signed.  ArcGIS Pro on your system could be configured to load only digitally signed add-ins.  These settings are defined in ArcGIS Pro using the Add-In Manager. Add-In Manager can be accessed from Pro's backstage.  Using the Add-In Manager you can configure ArcGIS Pro to load only digitally signed addins.  

-->
読み込もうとしているアドインがデジタル署名されていない可能性があります。システム上の ArcGIS Pro は、デジタル署名されたアドインのみをロードするように構成できます。これらの設定は、ArcGIS Pro でアドイン マネージャーを使用して定義されます。アドイン マネージャーには Pro の設定からアクセスできます。アドイン マネージャを使用して、デジタル署名されたアドインのみを読み込むように ArcGIS Pro を構成できます。

<!--
### Solution  
-->
### 解決策  

<!--
To check the settings defined in the Add-In Manager, launch ArcGIS Pro. From the start-up page access the backstage by clicking on "About ArcGIS Pro".  Click on the "Add-In Manager" tab.  Click on Options. You can see the different settings that can be used to control the loading of addins.  Check to see if you have either one of the first two radio button options checked on.
-->
アドイン マネージャで定義された設定を確認するには、ArcGIS Pro を起動します。スタートアップ ページから、[ArcGIS Pro について] をクリックして設定にアクセスします。[アドイン マネージャー] タブをクリックします。[オプション] をクリックします。アドインの読み込みを制御するために使用できるさまざまな設定を確認することができます。最初の 2 つのラジオボタンのオプションのいずれかがオンになっているかどうかを確認します。

![addin-manager.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/addin-manager.png "Add-In Manager")

<!--
>Note: You can also perform some [advanced configurations of ArcGIS Pro to control loading of Add-ins using registry keys](ArcGIS-Pro-Registry-Keys#blockaddins).
-->
> 注：また、ArcGIS Pro のいくつかの高度な設定を実行して、[レジストリ キー](ArcGIS-Pro-Registry-Keys#blockaddin)を使用しアドインの読み込みを制御することもできます。

<!--
### Cause 4
-->
### 原因 4

<!--
* Double check that RegisterAddin.exe was able to successfully register your addin. RegisterAddin.exe registers your addin after each compile/build. It will write the status of the registration (success/failure) to the Visual Studio output window. If you do not see a status message then check the verbosity setting for builds in your Visual Studio "Options". Go to Tools->Options->Projects and Solutions->Build and Run->MSBuild project build output verbosity. Make sure it is set to "Normal" or better.
-->
* RegisterAddin.exe がアドインを正常に登録できたことを再確認してください。RegisterAddin.exe は、コンパイル/ビルドごとにアドインを登録します。登録のステータス (成功/失敗) が Visual Studio のウィンドウに表示されます。ステータス メッセージが表示されない場合は、Visual Studio の[オプション]でビルドの詳細設定を確認してください。[ツール] -> [オプション] -> [プロジェクトとソリューション] -> [ビルドと実行] -> [MSBuild プロジェクト ビルド出力の詳細] に移動します。「通常」以上に設定されていることを確認してください。

```
PackageType: Addin
1>  Deploying Addin...
1>  ArcGISFolder Name: C:\ProgramData\EsriProCommon\...
Execute RegisterAddIn.exe "E:\Data\SDK\TestAddin\bin\Debug\net8.0-windows\TestAddin.esriAddinX" /s...
1>
1>Done building project "TestAddin.csproj".
1>
1>Build succeeded.
```

<!--
### Solution 
-->
### 解決策

<!--
Examine why RegisterAddin.exe registration failed and correct the issue. It may be that the location of your MyDocuments folder is invalid, especially if you are using a custom path or setting - you can consult [Configuration of the My Documents folder](https://support.microsoft.com/en-us/topic/configuration-of-the-my-documents-folder-dfd9a90d-8f80-18d6-e7cc-f1566fc3b10b) for more information on how Windows configures "My Documents".
-->
RegisterAddin.exeの登録に失敗した原因を調べ、問題を解決してください。 MyDocumentsフォルダの場所が無効である可能性があります。特に、カスタムパスやカスタム設定を使用している場合、Windowsが「マイドキュメント」をどのように構成するかについての詳細は、[マイドキュメントフォルダの構成](https://support.microsoft.com/en-us/topic/configuration-of-the-my-documents-folder-dfd9a90d-8f80-18d6-e7cc-f1566fc3b10b)を参照してください。

<!--
## ArcGIS.Core.CalledOnWrongThreadException exception occurs
-->
## ArcGIS.Core.CalledOnWrongThreadException の例外が発生する

<!--
### Issue   
-->
### 問題

<!--
When you're debugging or using an add-in, you receive an ArcGIS.Core.CalledOnWrongThreadException error.
-->
デバッグまたはアドインを使用しているときに、ArcGIS.Core.CalledOnWrongThreadException エラーが発生する。

![called-on-wrong-thread-exception.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/called-on-wrong-thread-exception.png "Called on wrong thread exception")

<!--
### Cause   
-->
### 原因

<!--
If an API method on a particular object in your add-in is called on the wrong thread, the call generates an ArcGIS.Core.CalledOnWrongThreadException exception. Refer to [Tasks and the task asynchronous pattern](ProConcepts-Framework#tasks-and-the-task-asynchronous-pattern) topic in the [ProConcepts: Framework](ProConcepts-Framework).
-->
アドイン内の特定のオブジェクトの API メソッドが間違ったスレッドで呼び出された場合、その呼び出しによって ArcGIS.Core.CalledOnWrongThreadException エラーが発生します。[ProConcepts: Framework](ProConcepts-Framework) の [タスクとタスクの非同期パターン](ProConcepts-Framework#tasks-and-the-task-asynchronous-pattern) を参照してください。

<!--
### Solution  
-->
### 解決策

<!--
The ArcGIS Pro framework provides a custom Task scheduler that should be used when dispatching Tasks that make calls to synchronous methods within ArcGIS Pro SDK. Add-in developers should call QueuedTask.Run.
-->
ArcGIS Pro フレームワークには、ArcGIS Pro SDK 内の同期メソッドへの呼び出しを行うタスクをディスパッチする際に使用するカスタム タスク スケジューラが提供されています。アドイン開発者は、QueuedTask.Run を呼び出す必要があります。

```cs    
  Task t = QueuedTask.Run(()=>
      {
        // Call synchronous SDK methods here
      });
```

<!--
The method in your add-in that is throwing this error is a synchronous method.  Synchronous methods should be called on the worker thread only. Methods of this type are annotated within the API reference, and a code tip will appear when hovering over the method. The code tip will say "This method must be called on the MCT. Use QueuedTask.Run."
-->
このエラーをスローしているアドインのメソッドは同期メソッドです。同期メソッドはワーカースレッドでのみ呼び出される必要があります。このタイプのメソッドは、API リファレンス内で注釈が付けられており、メソッド上にカーソルを合わせるとコードのヒントが表示されます。コードのヒントには、「このメソッドは MCT で呼び出す必要があります。QueuedTask.Run を使用してください。」と表示されます。

![mct.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/MCT.png "MCT")

<!--
## ArcGIS Pro cannot load your Addin  
-->
## ArcGIS Pro でアドインが読み込まれない  

<!--
### Issue 
-->
### 問題

<!--
* Your addin has been successfully installed on a client machine
-->
* アドインがクライアント マシンに正常にインストールされました。

<!--
* Your addin worked fine on a previous release
-->
* アドインは以前のリリースでは問題なく動作しました。

<!--
* Your addin is no longer being loaded by Pro, even after you have deleted the assembly cache folder for the addin.
-->
* アドインのアセンブリキャッシュフォルダを削除した後でも、アドインは Pro によってロードされなくなります。

<!--
### Cause   
-->
### 原因  

<!--
Copy Local on at least one of your ArcGIS Pro assembly references is set to **true**.
-->
ArcGIS Pro アセンブリ参照の少なくとも 1 つでのローカルのコピーが **true** に設定されています。

<!--
### Solution  
-->
### 解決策  

<!--
Check the properties of all your ArcGIS Pro assembly references in your add-in project. Ensure the Copy Local setting is set to **false**. By default, whenever a .NET assembly reference is added to your project, the default Visual Studio behavior is to set "Copy Local" to true (You cannot change this default behavior in Visual Studio). Whenever you manually add an ArcGIS Pro assembly reference to your add-in project make sure to set Copy Local to **false**. This is detailed in [ProConcepts Advanced Topics, ArcGIS Pro Assembly references in your project](ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project)
-->
アドイン プロジェクト内のすべての ArcGIS Pro アセンブリ参照のプロパティを確認します。ローカルコピーの設定が **false** に設定されていることを確認してください。デフォルトでは、.NET アセンブリ参照がプロジェクトに追加されるたびに、Visual Studio のデフォルトの動作では、[Copy Local] を true に設定されます (Visual Studio では、このデフォルトの動作を変更することはできません)。ArcGIS Pro アセンブリ参照をアドイン プロジェクトに手動で追加する場合は、[Copy Local] を **false** に設定してください。詳細は [ProConcepts Advanced Topics, ArcGIS Pro Assembly references in your project](ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project) を参照してください。

<!--
## Image does not load on a Button control
-->
## ボタン コントロールで画像が読み込まれない

<!--
Consult [ProGuide Content and Image Resources, Image Content](ProGuide-content-and-image-resources#image-content) on options for including image content with an add-in.
-->
アドインで画像コンテンツを含めるためのオプションについては、[ProGuide Content and Image Resources, Image Content](ProGuide-content-and-image-resources#image-content) を参照してください。

<!--
## Assembly name mismatch causes Visual Studio to display a compile warning 
-->
## アセンブリ名の不一致により、Visual Studio でコンパイル時の警告が表示される 

<!--
### Issue  
-->
### 問題  

<!--
When you compile an add-in project, you get a warning in Visual Studio that says "\<AddInAssembly.dll> was not found. The value of the defaultAssembly attribute in the config.daml should match the name of the of the assembly for the add-in project."
-->
アドイン・プロジェクトをコンパイルすると、Visual Studioで 「\<AddInAssembly.dll>が見つかりませんでした 。config.daml の defaultAssembly 属性の値は、アドインプロジェクトのアセンブリの名前と一致する必要があります。」という警告が表示されます。

![default-assembly.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/default-assembly.png "Missing default assembly")

<!--
### Cause   
-->
### 原因   
<!--
The config.daml file in an ArcGIS Pro add-in specifies the name of the assembly using the defaultAssembly attribute. If the assembly does not exist in the add-in package (.esriAddInX file), a warning appears in Visual Studio when the add-in is compiled.
-->
ArcGIS Pro アドインの config.daml ファイルは、defaultAssembly 属性を使用してアセンブリの名前を指定します。アセンブリがアドイン パッケージ (.esriAddInX ファイル) に存在しない場合、アドインのコンパイル時に Visual Studio で警告が表示されます。

<!--
### Solution  
-->
### 解決策  

<!--
 Find the defaultAssembly attribute value listed in your config.daml file. Access your add-in project's Properties page through its context menu. Confirm that the entry in the Assembly Name text box matches the defaultAssembly attribute value from the config.daml file.
-->
config.daml ファイルにリストされている defaultAssembly 属性値を見つけます。コンテキスト メニューからアドインプロジェクトの [プロパティ] にアクセスします。[アセンブリ名] テキストボックス内の名称が config.daml ファイルの defaultAssembly 属性値と一致していることを確認します。

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="ChangedAssemblyName.dll" defaultNamespace="ChangedAssemblyName" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

<!--
Notice that the `defaultAssembly` and `defaultNamespace` attribute values in the Config.daml do **not** match the corresponding assembly name and default namespace name shown below in the Visual Studio project properties in this example. So either the Config.daml or the Visual Studio values would need to be changed so that they match.
-->
Config.daml の `defaultAssembly` と `defaultNamespace` 属性の値は、この例では Visual Studio プロジェクトのプロパティにある、対応するアセンブリ名とデフォルト名前空間名に一致していないことに注意してください。そのため、Config.daml または Visual Studio の値が一致するように変更する必要があります。

![project-assembly.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/project-assembly.png "Project's default namespace")

<!--
## Namespace mismatch causes controls to not work or disappear
-->
## 名前空間 (ネームスペース) の不一致により、コントロールが動作しなかったり消えたりする

<!--
### Issue  
-->
### 問題  

<!--
When you click a button on the ArcGIS Pro ribbon created by your add-in, the button disappears. 
-->
アドインで作成した ArcGIS Pro のリボン上のボタンをクリックすると、ボタンが消えてしまいます。

<!--
### Cause   
-->
### 原因 
  
<!--
The button's class (or code behind) is not found by the ArcGIS Pro add-in framework. This is most likely because the namespace declared in the config.daml file and the namespace of the button’s class file do not match.
-->
ボタンのクラス (またはコードビハインド) が ArcGIS Pro アドイン フレームワークで見つかりません。これは、config.daml ファイルで宣言されたネームスペースとボタンのクラスファイルのネームスペースが一致しないことが原因である可能性が高いです。

<!--
**Note:** As of Visual Studio 2022, Visual Studio uses the following macro to determine the default namespace name based on the name of the .csproj/.vbproj: `$(MSBuildProjectName.Replace(" ", "_"))`
-->
**Note:** Visual Studio 2022 では、.csproj/.vbproj の名前に基づいてデフォルトのネームスペース名を決定するために、以下のマクロを使用します。
 `$(MSBuildProjectName.Replace(" ", "_"))`

<!--
This macro can cause a mismatch if you change the name of your project file in addition to the `defaultNamespace` in the Config.daml. Also notice that the default namespace macro will remove underscored "_" if they are present in the project name. Using underscores, therefore, in the project name should be avoided.
-->
このマクロは、Config.daml の `defaultNamespace` に加えて、プロジェクトファイルの名前も変更すると、ミスマッチを起こす可能性があります。また、デフォルト名前空間マクロは、プロジェクト名にアンダースコア "_" がある場合、それを削除することに注意してください。このため、プロジェクト名にアンダースコアを使用することは避けてください。

<!--
### Solution  
-->
### 解決策  

<!--
Find the defaultNamespace attribute value listed in your config.daml file. 
-->
config.daml ファイルに記載されているdefaultNamespace 属性値を探します。

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="ProAppModule1.dll" defaultNamespace="ChangedAssemblyName" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

<!--
Access your addin project's Properties page through its context menu. Make sure that the `defaultNamespace` attribute in the Config.daml matches the Default Namespace in the Visual Studio project properties. Notice that, in this case, the Config.daml `defaultNamespace` is set to `ChangedAssemblyName` whereas the Default Namespace for the project is set to `ProAppModule1`. Therefore, to fix this issue, either the value in the Config.daml or the value in the Visual Studio properties would need to be changed so that they match.
-->
アドインプロジェクトのコンテキストメニューから、プロパティ ページにアクセスします。Config.daml の `defaultNamespace` 属性が、Visual Studio プロジェクトのプロパティにある Default Namespace と一致することを確認します。この場合、Config.daml の `defaultNamespace` は `ChangedAssemblyName` に設定されていますが、プロジェクトの Default Namespace は `ProAppModule1` に設定されていることに注意してください。したがって、この問題を解決するには、Config.daml の値または Visual Studio のプロパティの値が一致するように変更する必要があります。

![project-assembly.png](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/project-assembly.png "Project's default namespace")

<!--
If your button class (or any ArcGIS Pro Control) is inside a folder in the addin project or inside a nested namespace, enter the fully qualified class name for the button's className attribute in the config.daml file. The following example shows a button class in the "ProAppModule1.Ribbon.ActivateButton" namespace:
-->
ボタン クラス (または任意の ArcGIS Pro コントロール) がアドイン プロジェクトのフォルダ内、または入れ子になったネームスペース内にある場合は、config.daml ファイルにボタンの className 属性に完全修飾クラス名を入力します。次の例は、"ProAppModule1.Ribbon.ActivateButton" ネームスペース内のボタン クラスを示しています。

```xml

  <button id="ProAppModule1_Ribbon_ActivateButton"
caption="ActivateButton" 
        className="ProAppModule1.Ribbon.ActivateButton"...

```

<!--
## Addin causes Pro to crash on start-up
-->
## アドインにより起動時に Pro がクラッシュする

<!--
### Issue
-->
### 問題
<!--
An addin that had previously worked on the previous *3.x* release of Pro crashes the application after an upgrade of Pro.
-->
以前の 3.x でリリースされた Pro で動作していたアドインが、Pro をアップグレードするとアプリケーションがクラッシュします。

<!--
### Cause
-->
### 原因

<!--
Assuming that this is *not* a coding issue (null variable, bad path or name in your code, etc,etc), check your Pro API assembly references in the Visual Studio IDE. The most common cause of unexplained add-in crashes after a Pro upgrade are Pro API assembly references with the `Copy Local` property set to *true*. By default, Visual Studio sets Copy Local = Yes for _**any**_ assembly reference added to a .NET project. There is no way to change this default behavior. Any assembly with Copy Local = true semantics is copied to the Pro add-in (or configuration or plug-in) assembly cache at runtime. If the Pro API assembly copied is the wrong version then when the addin loads it, it (and Pro) will crash.
-->
コーディングの問題 (null 変数、コード内の不正なパスや名前など) ではないと仮定して、Visual Studio IDE で Pro API アセンブリ参照をチェックしてください。Pro のアップグレード後に原因不明のアドインがクラッシュする最も一般的な原因は、"Copy Local" プロパティが "true" に設定された Pro API アセンブリ参照です。デフォルトでは、Visual Studio は、.NET プロジェクトに追加されたアセンブリ参照に対して、Copy Local = Yes を設定します。このデフォルトの動作を変更する方法はありません。Copy Local = true セマンティクスを持つアセンブリは、実行時に Pro アドイン (または構成やプラグイン) のアセンブリキャッシュにコピーされます。コピーされた Pro API アセンブリのバージョンが間違っている場合、アドインがロードされると、Pro も含めクラッシュします。

<!--
### Solution
-->
### 解決策

<!--
In Visual Studio, check your Pro API assembly properties. Change any Copy Local = Yes settings to Copy Local = No. Recompile and redeploy your add-in (double-click, xcopy, if it was being loaded from a well-known folder)
-->
Visual Studio で、Pro API アセンブリのプロパティを確認します。Copy Local = Yes の設定を Copy Local = No に変更します。アドインを再度コンパイルして再配置します (既知のフォルダからロードされている場合は、ダブルクリックして xcopy を実行します)。

<!--
Note: The Pro SDK project templates ensure that Pro API references automatically added (by the template) when a project (.csproj or .vbproj) is created have Copy Local = false. Copy Local = true only occurs for references you add "by hand" at some point after the project has been created.
-->
注: Pro SDK プロジェクト テンプレートは、プロジェクト (.csproj または .vbproj) が作成されたときに、Pro API 参照が (テンプレートによって) 自動的に追加されるように、Copy Local = false になっています。Copy Local = true は、プロジェクトが作成された後のある時点で "手動で" 追加した参照に対してのみ発生します。

<!--
## Copy Local=No Is Not Working
-->
## Copy Local=No が機能しない

<!--
### Issue
-->
### 問題

<!--
Setting the Copy Local=No assembly property has no effect. The assembly is still copied locally (and is deployed with the addin)
-->
Copy Local=No アセンブリ プロパティを設定しても、効果はありません。アセンブリはローカルにコピーされたままです(アドインと一緒にデプロイされます)。

<!--
### Cause
-->
### 原因

<!--
MSBuild actually uses a "<Private>False</Private>" tag to control the copy local behavior. See [MSBuild project items](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022).
-->
MSBuildは、実際には「<Private>False</Private>」タグを使って、コピーローカルの動作を制御しています。[MSBuild project items](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022)を参照してください。

<!--
### Solution
-->
### 解決策

<!--
At the time of writing, 4/25/22, Visual Studio 2022 v17.1.6 or less does not currently add a `<Private>False | True</Private>` tag into the .csproj/.vbprj to control copy local behavior. If you are experiencing issues with the copy local behavior of Visual Studio 2022, try adding a `<Private>` tag to the relevant assembly reference in the .csproj/.vbprj.
-->
4/25/22 執筆時点では、Visual Studio 2022 v17.1.6 以下では、現在、.csproj/.vbprj に `<Private>False | True</Private>` タグを追加してローカルコピー動作を制御することはできないようです。Visual Studio 2022 のローカルコピー動作に問題がある場合、.csproj/.vbprj の関連するアセンブリ参照に `<Private>` タグを追加してみてください。

```xml
<!-- Before -->
 <Reference Include="SomeCustom3rdparty">
      <HintPath>C:\Data\bin\SomeCustom3rdparty.dll</HintPath>
      <CopyLocal>False</CopyLocal>
 </Reference>

<!-- After -->
<Reference Include="SomeCustom3rdparty">
      <HintPath>C:\Data\bin\SomeCustom3rdparty.dll</HintPath>
      <CopyLocal>False</CopyLocal>
      <Private>False</Private>
 </Reference>

```


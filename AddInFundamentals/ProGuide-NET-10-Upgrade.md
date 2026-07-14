```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          04/20/2026
ArcGIS Pro:    3.7
Visual Studio: 2026
```

<!-- 
- [Overview](#overview)
- [Migrating from .NET 8 to .NET 10](#migrating-from-net-8-to-net-10)  
  - [Migrating Add-ins and Configurations](#migrating-add-ins-and-configurations)  
  - [Migrating CoreHost Applications](#migrating-corehost-applications)  
  - [Building CoreHost applications with forward compatibility](#building-corehost-applications-with-forward-compatibility)
    - [Deployment Mode](#deployment-mode)
    - [Assembly Resolving](#assembly-resolving)
    - [Dotnet exec](#dotnet-exec)
- [Migrating from .NET Framework to .NET 10](#migrating-from-net-framework-to-net-10)  
- [Developing new Add-ins for 3.7 and newer releases](#developing-new-add-ins-for-37-and-newer-releases)
- [Drag/Drop Changes for .NET 10](#dragdrop-changes-for-net-10)
-->

- [概要](#overview)
- [.NET 8 から .NET 10 への移行](#net-8-から-net-10-への移行)  
  - [アドインと構成管理の移行](#アドインと構成管理の移行)  
  - [コアホスト アプリケーションの移行](#コアホスト-アプリケーションの移行)  
  - [将来的な互換性を考慮したコアホスト アプリケーションの構築](#将来的な互換性を考慮したコアホスト-アプリケーションの構築)
    - [デプロイメント モード](#デプロイメント-モード)
    - [アセンブリー の解決](#アセンブリー-の解決)
    - [Dotnet exec](#dotnet-exec)
- [.NET Framework から .NET 10 への移行](#net-framework-から-net-10-への移行)  
- [バージョン 3.7 以降のリリース向けの新しいアドインの開発](#バージョン-37-以降のリリース向けの新しいアドインの開発)
- [.NET 10 におけるドラッグ＆ドロップ機能の変更点](#net-10-におけるドラッグドロップ機能の変更点)

<!--
## Overview
-->
## 概要

<!--
At release 3.7, ArcGIS Pro moved to **.NET 10**, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. 

1. This is **not** a breaking change.
1. There are no changes to Pro APIs that require re-compilation
1. Add-ins deployed on ArcGIS Pro 3.0 - 3.6 will run on 3.7 and newer 3.x releases without re-compilation*.

&#42;Please see the section on Copy/Paste in .Net 10
-->
バージョン 3.7 のリリースに伴い、ArcGIS Pro は、Microsoft の最新版であり長期サポート (LTS) が提供される .NET (旧称「.NET Core」) である **.NET 10** へ移行しました。

1. これは **互換性を損なう変更** ではありません
2. 再コンパイルを必要とする Pro API の変更はありません
3. ArcGIS Pro 3.0 ～ 3.6 にデプロイされたアドインは、再コンパイルなしに 3.7 およびそれ以降の 3.x リリースで動作します*。

&#42;.NET 10 におけるコピー/貼り付けに関するセクションをご覧ください

<!-- 
## Migrating from .NET 8 to .NET 10
### Migrating Add-ins and Configurations
-->
## .NET 8 から .NET 10 への移行
### アドインと構成管理の移行

<!--
For your ArcGIS Pro SDK .NET development going forward at 3.7+, to re-compile an Add-ins (or Managed Configuration) that was built on 3.3 through 3.6 against Pro 3.7+, please consult the following migration procedure. It generally applies to all .NET 8 Pro SDK 3.3 to 3.6 Add-ins and Configurations development projects even though only "add-ins" are explicitly mentioned. To recompile an add-in that was built on 3.0 through 3.2 (i.e. on .NET 6) it is recommended that you consult [ProGuide .NET 8 Upgrade Migrating from .NET 6 to .NET 8](ProGuide-NET-8-Upgrade#migrating-from-net-6-to-net-8) first.

Assuming that Pro 3.7+ has been installed...

1. Upgrade your Visual Studio 2022 to Visual Studio version 18.4.1 or better &#40;please refer to [ArcGIS Pro SDK requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)&#41;. Ensure that you install .NET 10 as part of the Visual Studio update process.
1. Change the target framework in your existing Visual Studio project to .NET 10

![ChangingTargetFramework.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/ChangingTargetFramework.png)

3. Open the Config.daml file and change the desktopVersion attribute on the add-in Info tag to 3.7

![desktopVersion.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/desktopVersion.png)

4. If your project is using the Pro SDK "Esri.ArcGISPro.Extensions" NuGet package, upgrade it to version 3.7 or better. If you get a `NU1202 Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx is not compatible with net8.0-windows7.0` error, it means you forgot to change your target framework to .NET 10 first.
1. If you are using the Microsoft.Windows.Compatibility NuGet, update it to version 10.0.5 or better.
1. If your project is using any other NuGet packages, ensure they are compatible with .NET 10.&nbsp;&nbsp;Update as needed.
1. If needed, run the "Fix Pro References" Pro SDK tool on your add-in.
1. Recompile.

Note: if you see errors similar to the following:
-->

今後、ArcGIS Pro SDK .NET 3.7 以降での開発において、3.3 から 3.6 でビルドされたアドイン (または構成管理) を Pro 3.7 以降向けに再コンパイルする場合は、以下の移行手順を参照してください。本文では「アドイン」のみが明示的に言及されていますが、この手順は基本的に、.NET 8 Pro SDK 3.3～3.6 を使用したすべてのアドインおよび構成管理の開発プロジェクトに適用されます。バージョン 3.0 から 3.2 (つまり .NET 6) でビルドされたアドインを再コンパイルする場合は、まず [ProGuide .NET 8 Upgrade Migrating from .NET 6 to .NET 8](ProGuide-NET-8-Upgrade#migrating-from-net-6-to-net-8) を参照することをお勧めします。

Pro 3.7 以降がインストールされていることを前提として

1. Visual Studio 2022 を Visual Studio バージョン 18.4.1 以降にアップグレードしてください（[ArcGIS Pro SDK の要件](https://github.com/EsriJapan/arcgis-pro-sdk/wiki#開発要件)を参照してください）。Visual Studio の更新プロセスの一環として、.NET 10 を必ずインストールしてください。
2. 既存の Visual Studio プロジェクトのターゲット フレームワークを .NET 10 に変更します
![ChangingTargetFramework.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/ChangingTargetFramework.png)
3. Config.daml ファイルを開き、アドインの Info タグにある desktopVersion 属性を 3.7 に変更します
![desktopVersion.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/desktopVersion.png)
4. プロジェクトで Pro SDK の NuGet パッケージ「Esri.ArcGISPro.Extensions」を使用している場合は、バージョン 3.7 以降にアップグレードしてください。`NU1202 Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx is not compatible with net8.0-windows7.0` というエラーが表示された場合は、まずターゲット フレームワークを .NET 10 に変更するのを忘れていることを意味します。
5. Microsoft.Windows.Compatibility NuGet を使用している場合は、バージョン 10.0.5 以降に更新してください。
6. プロジェクトで他の NuGet パッケージを使用している場合は、それらが .NET 10 と互換性があることを確認してください。必要に応じて更新してください。
7. 必要に応じて、アドインに対して Pro SDK ツールの「Fix Pro References」を実行してください。
8. 再コンパイルしてください。
注: 以下のようなエラーが表示される場合：

```
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.7.0.0, Culture=neutral, PublicKeyToken=8fc3cc631e44ad86' 
uses 'System.Runtime, Version=10.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' which has 
a higher version than referenced assembly 'System.Runtime' with identity 'System.Runtime, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
   "YourProjectName here" ...
```
<!--
You have forgotten to change the target framework of your project from .NET 8 to .NET 10. 
-->
プロジェクトのターゲット フレームワークを .NET 8 から .NET 10 に変更してください。

<!--
### Migrating CoreHost applications
-->
### コアホスト アプリケーションの移行

<!--
In order to migrate a CoreHost C# project that was developed for an older release of ArcGIS Pro, you simply have to change the project's "Target Framework" setting to the .NET release required by you current ArcGIS Pro release (see step 2. under the previous section).  The following ArcGIS Pro releases require the following corresponding .NET releases when developing using the ArcGIS Pro SDK:
* ArcGIS Pro 3.7: .NET 10 is required  
* ArcGIS Pro 3.3 - 3.6 require .NET 8  
* ArcGIS Pro 3.0 - 3.2 require .NET 6  
Note that once you rebuild under a new Target Framework you lose backward compatibility with any previous releases of ArcGIS Pro.
-->
以前のバージョンの ArcGIS Pro 向けに開発された コアホスト C# プロジェクトを移行するには、プロジェクトの「ターゲット フレームワーク」設定を、現在使用している ArcGIS Pro のバージョンで必要とされる .NET のリリースに変更するだけで済みます (前のセクションのステップ 2 を参照)。ArcGIS Pro SDK を使用して開発する場合、以下の ArcGIS Pro の各バージョンには、対応する以下の .NET のリリースが必要です：
* ArcGIS Pro 3.7: .NET 10 が必要です
* ArcGIS Pro 3.3 - 3.6: .NET 8 が必要です
* ArcGIS Pro 3.0 - 3.2: .NET 6 が必要です
新しい「ターゲット フレームワーク」で再ビルドすると、以前のバージョンの ArcGIS Pro との下位互換性が失われる点に注意してください。

<!--
### Building CoreHost applications with forward compatibility
-->
### 将来的な互換性を考慮したコアホスト アプリケーションの構築

<!--
The following discussion provides some guidelines you can follow to achieve forward compatibility with newer 3.x releases with your CoreHost standalone applications. To recap, "CoreHost" applications are simply .NET application exe's compiled against a target .NET framework matching the .NET version of the installed `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` assemblies (at the time of compilation). They are named 'CoreHost' applications because of the dependency on the `ArcGIS.CoreHost.dll` to initialize the underlying Pro licensing and native libraries.
-->
以下の説明では、コアホスト スタンドアロン アプリケーションにおいて、新しい 3.x リリースとの前方互換性を確保するためのガイドラインをいくつか紹介します。要約すると、「コアホスト」アプリケーションとは、インストール済みの `ArcGIS.Core.dll` および `ArcGIS.CoreHost.dll` アセンブリーの .NET バージョン (コンパイル時点) に一致するターゲット .NET Framework に対してコンパイルされた、単なる .NET アプリケーションの EXE ファイルのことです。これらが「コアホスト」アプリケーションと呼ばれるのは、基盤となる Pro ライセンスおよびネイティブ ライブラリを初期化するために `ArcGIS.CoreHost.dll` に依存しているためです。

<!--
#### Deployment Mode
-->
#### デプロイメント モード

<!--
The default deployment mode in Visual Studio is [Framework-dependent deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/?pivots=visualstudio#framework-dependent-deployment). In Framework-dependent deployment, FDD, the resulting exe is configured to target a _specific_ version of .NET and _that_ targeted .NET runtime is required to be on the environment when the app (i.e. your "CoreHost" exe) runs. This is the most convenient way to compile and publish an exe as the app simply uses the runtime on the machine, assuming it is compatible, but does have the disadvantage in that it needs to be recompiled if the target runtime _changes_. In FDD, the [`dotnet.exe` executable](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) acts as the host for FDD applications. Dotnet.exe finds the correct runtime version, loads it, and then executes the application's entry point. 

The converse publishing method is called [Self-Contained Deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/?pivots=visualstudio#self-contained-deployment), SCD, in which the application is compiled and published with all of the required .NET libraries, target runtime, and any app dependencies included with the exception of any native dependencies. SCDs have the advantage of not requiring the required .NET runtime to be installed on the target machine but they are much larger than an FDD application and probably need a custom installer to deploy them. Given that the Pro application _must_ already be deployed on the target machine on which your CoreHost app exe will be running, the required .NET runtime will also be deployed, along with the `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` assemblies, rendering any advantage of the self contained deployment method moot. SCD should **not** be used for CoreHost applications.
-->
Visual Studio のデフォルトのデプロイ モードは、[フレームワーク依存のデプロイ](https://learn.microsoft.com/ja-jp/dotnet/core/deploying/?pivots=visualstudio#framework-dependent-deployment) です。フレームワーク依存のデプロイ (FDD) では、生成される EXE ファイルは特定のバージョンの .NET をターゲットとするように構成され、アプリ (つまり「CoreHost」EXE) を実行する際には、そのターゲットとした .NET ランタイムが環境に存在している必要があります。これは、互換性があればアプリがマシン上のランタイムを単純に利用するため、exe をコンパイルして公開する上で最も便利な方法ですが、ターゲットとなるランタイムが変更された場合に再コンパイルが必要になるという欠点があります。FDD では、[`dotnet.exe` 実行ファイル](https://learn.microsoft.com/ja-jp/dotnet/core/tools/dotnet)が FDD アプリケーションのホストとして機能します。dotnet.exe は適切なランタイムのバージョンを検出し、それをロードしてから、アプリケーションのエントリポイントを実行します。

これとは対照的なデプロイ方法は、[自己完結型のデプロイ](https://learn.microsoft.com/ja-jp/dotnet/core/deploying/?pivots=visualstudio#self-contained-deployment) (SCD) と呼ばれ、アプリケーションは、ネイティブ依存関係をすべて除き、必要なすべての .NET ライブラリー、ターゲット ランタイム、およびアプリケーションの依存関係を含めてコンパイルおよびデプロイされます。SCD には、ターゲットマシンに必要な .NET ランタイムをインストールする必要がないという利点がありますが、FDD アプリケーションよりもはるかにサイズが大きく、デプロイにはカスタム インストーラーが必要になる可能性が高いです。コアホスト アプリケーションの EXE ファイルが実行されるターゲット マシンには、Pro アプリケーションがすでにデプロイされている必要があるため、必要な .NET ランタイムも `ArcGIS.Core.dll` および `ArcGIS.CoreHost.dll` アセンブリと共にデプロイされることになります。その結果、自己完結型デプロイメント方式の利点は無意味になってしまいます。したがって、コアホスト アプリケーションには SCD を使用**しないでください**。

<!--
#### Assembly Resolving
-->
#### アセンブリー の解決

<!--
Your CoreHost application requires references to the following ArcGIS Pro assemblies: ArcGIS.Core and ArcGIS.CoreHost. For purposes of forward compatibility, assembly resolution should be handled at runtime with an assembly resolver. To implement assembly resolving, you should:

1. Set the Copy Local attribute to 'No'. The default is 'Yes'. (Right click on the `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll` dependencies in the VS solution explorer and select 'Properties')
1. Make sure 'Specific Version' is blank or set to 'No'.
1. Do **not** add _any_ Pro dependent code into your `Main(string[] args)` method. Instead, delete the default `Host.Initialize();` line added in automatically by the CoreHost application project template and place it in a new method that your "Main" method will invoke.
1. Add the assembly resolution code from the [CoreHostResolveAssembly](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/CoreHost/CoreHostResolveAssembly/Program.cs) sample into your application. Specifically, the line in Main that registers the assembly resolver: `currentDomain.AssemblyResolve += new ResolveEventHandler(ResolveProAssemblyPath);` and the method/methods that contain the actual resolution code itself.
1. To update the target framework, the target framework should be changed in the Application properties and the CoreHost application _recompiled_. 
-->

コアホスト アプリケーションでは、ArcGIS.Core および ArcGIS.CoreHost という 2 つの ArcGIS Pro アセンブリーへの参照が必要です。将来的な互換性を確保するため、アセンブリーの解決は実行時にアセンブリー解決ツールを使用して行う必要があります。アセンブリー解決を実装するには、以下の手順を実行してください。
1. 「Copy Local」属性を「No」に設定します。デフォルトは「Yes」です。(VS のソリューション エクスプローラーで `ArcGIS.Core.dll` および `ArcGIS.CoreHost.dll` の依存関係を右クリックし、「プロパティ」を選択します)
2. 「Specific Version」が空白であるか、「No」に設定されていることを確認します。
3. `Main(string[] args)` メソッドに、Pro 依存のコードを**一切**追加しないでください。代わりに、コアホスト アプリケーション プロジェクト テンプレートによって自動的に追加されたデフォルトの `Host.Initialize();` 行を削除し、それを「Main」メソッドから呼び出す新しいメソッドに配置してください。
4. [CoreHostResolveAssembly](https://github.com/Esri/arcgis-pro-sdk-community-samples/blob/master/CoreHost/CoreHostResolveAssembly/Program.cs) サンプルにあるアセンブリー解決コードをアプリケーションに追加してください。具体的には、Main 内のアセンブリリゾルバを登録する行 `currentDomain.AssemblyResolve += new ResolveEventHandler(ResolveProAssemblyPath);` および、実際の解決コード自体を含むメソッドです。
5. ターゲット フレームワークを更新するには、アプリケーションのプロパティでターゲット フレームワークを変更し、CoreHost アプリケーションを再コンパイルする必要があります。

<!--
#### Dotnet exec
-->
#### Dotnet exec

<!--
Assuming you have followed all of the above steps for building your CoreHost app for forwards compatibility, you can potentially* avoid recompilation by invoking your (FDD) CoreHost application** directly from the command line or a script or shortcut via the [`dotnet exec`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) command. Two options you can use with `dotnet exec` for this purpose are:

* `--fx-version <version>` - where "version" is the (exact) installed .NET version to use to run the application. Use `dotnet --list-runtimes --X64` to list the installed runtimes.
* `--roll-forward <value>` where "value" is one of `LatestPatch`,`Minor`,`LatestMinor`,`Major`,`LatestMajor`,`Disable`. Microsoft describes each value as follows:
  * LatestPatch: Rolls forward to the highest patch version with the same major and minor version.  
  * Minor: Rolls forward to the highest minor version if the requested minor version is missing.  
  * Major: Rolls forward to the highest major and minor version if the requested major version is missing.  
  * LatestMinor: Rolls forward to the highest available minor version, even if the requested version is present.  
  * LatestMajor: Rolls forward to the highest available major version, even if the requested version is present.  
  * Disable: Disables roll-forward; the application will only run if the exact specified version is found. 

Generally speaking, "fx-version" will probably be the preferred option to use.

&#42;It depends on what assemblies, NuGets, etc your application may be dependent on and "their" dependencies.

&#42;&#42;You will be invoking the CoreHost output **.dll**, not the exe. When you compile a .NET application, there is both an output dll _and_ exe. The dll is actually your compiled application code while the exe is the platform specific wrapper to launch it.

Here are some command line examples. The CoreHost application is called `MyCoreHostApp`. Refer to [Select the .NET version to use](https://learn.microsoft.com/en-us/dotnet/core/versions/selection) for more information:
-->
前方互換性を確保するために上記のすべての手順に従ってコアホスト アプリをビルドした場合、コマンドラインやスクリプト、ショートカットから[`dotnet exec`](https://learn.microsoft.com/ja-jp/dotnet/core/tools/dotnet)コマンドを使用して (FDD) コアホスト アプリケーション**を直接実行することで、再コンパイルを回避できる可能性があります*。この目的で `dotnet exec` と共に使用できる 2 つのオプションは次のとおりです：

* `--fx-version <version>` - ここで「version」は、アプリケーションの実行に使用する (正確な) インストール済みの .NET バージョンです。インストール済みのランタイムの一覧を表示するには、`dotnet --list-runtimes --X64` を使用してください。
* `--roll-forward <value>` ここで、「value」は `LatestPatch`、`Minor`、`LatestMinor`、`Major`、`LatestMajor`、`Disable` のいずれかです。Microsoft は各値を次のように説明しています:
  
  * LatestPatch: メジャー バージョンとマイナー バージョンが同じで、最も新しいパッチ バージョンにロールフォワードします。  
  * Minor: 指定されたマイナー バージョンが存在しない場合、最も新しいマイナー バージョンにロールフォワードします。  
  * Major: 指定されたメジャー バージョンが存在しない場合、利用可能な最も新しいメジャー バージョンとマイナー バージョンにロールフォワードします。  
  * LatestMinor: 指定されたバージョンが存在する場合でも、利用可能な最も新しいマイナー バージョンにロールフォワードします。
  * LatestMajor: 要求されたバージョンが存在する場合でも、利用可能な最高メジャー バージョンにロールフォワードします。  
  * Disable: ロールフォワードを無効にします。指定された正確なバージョンが見つかった場合のみ、アプリケーションが実行されます。

```
//Run MyCoreHostApp.dll using .NET version 10.0.5 - assumes 10.0.5 is installed on the machine or
//fx-version will fail
>dotnet exec --fx-version "10.0.5" "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Run MyCoreHostApp.dll using .NET with the highest patch version with the same major and minor version 
//as MyCoreHostApp targets installed on the machine - assumes there is a patched version 
//of the requested .NET MyCoreHostApp targets -with the same major and minor version- or "roll-forward" fails
>dotnet exec --roll-forward LatestPatch "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Run MyCoreHostApp.dll using .NET with whatever is the highest major version regardless of what the
//MyCoreHostApp targets. This will fail if the latest version of .NET on the machine is not compatible
//with MyCoreHostApp.dll
>dotnet exec --roll-forward LatestMajor "C:\Data\SDK\Test\MyCoreHostApp\bin\MyCoreHostApp.dll"

//Note:
//dotnet.exe is typically located at C:\Program Files\dotnet\dotnet.exe. If "C:\Program Files\dotnet" is 
//not in your PATH you will have to add it or give a fullpath reference to dotnet.exe
```
 
<!-- 
**Note:**
The community samples repository contains a command line app that allows you to automate the process of finding the correct release of .NET in order to ensure forward compatibility of your CoreHost application.  You can find the sample here: [RunCoreHostApp](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost/RunCoreHostApp)
-->
**Note:**
コミュニティのサンプル リポジトリには、コアホスト アプリケーションの前方互換性を確保するために、適切な .NET リリースを自動的に特定するコマンドラインアプリが含まれています。サンプルはこちらからご覧いただけます：[RunCoreHostApp](https://github.com/esri/arcgis-pro-sdk-community-samples/tree/master/CoreHost/RunCoreHostApp)

<!--
## Migrating from .NET 6 to .NET 10
-->
## .NET 6 から .NET 10 への移行

<!--
Note: You may need to follow the procedure in [ProGuide NET 8 Upgrade, Migrating from .NET 6 to .NET 8](ProGuide-NET-8-Upgrade#migrating-from-net-6-to-net-8) to migrate to .NET 8 _first_. Otherwise, simply follow the steps above substituting .NET 6 for .NET 8.

If you are re-compiling a CoreHost console .exe that was created in .NET *_6_* and you see an error similar to the following:
-->
Note：まず最初に .NET 8 へ移行するには、[ProGuide NET 8 Upgrade, Migrating from .NET 6 to .NET 8](ProGuide-NET-8-Upgrade#migrating-from-net-6-to-net-8)の手順に従う必要がある場合があります。それ以外の場合は、上記の手順に従い、.NET 8 を .NET 6 に置き換えて実行してください。

.NET *_6_* で作成されたコアホスト コンソール .exe を再コンパイルする際、次のようなエラーが表示される場合：

```
Error  NETSDK1083
The specified RuntimeIdentifier `win10-x64` is not recognized. See https://aka.ms/netsdk1083 for more information.
```

<!--
Open your .csproj and ensure the following lines show the correct content. Change as needed:
-->
.csproj ファイルを開き、以下の行の内容が正しいことを確認してください。必要に応じて変更してください：

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->
```

<!--
For more information consult [NETSDK1083: The specified RuntimeIdentifier is not recognized](https://learn.microsoft.com/en-us/dotnet/core/tools/sdk-errors/netsdk1083)
-->

詳細については、[NETSDK1083: 指定された RuntimeIdentifier が認識されません](https://learn.microsoft.com/ja-jp/dotnet/core/tools/sdk-errors/netsdk1083) をご覧ください。

<!--
## Migrating from .NET Framework to .NET 10
-->
## .NET Framework から .NET 10 への移行

<!--
If you have an add-in created using version 2.x and the .NET Framework, you will need to follow the procedure in the [ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) to convert your project to Pro 3.x and .NET 6 **_first_**. Moving from 2.x to 3.x is a breaking change. With your add-in converted to a 3.x add-in, follow the procedure above, as necessary, to re-compile on Pro 3.7+ and .NET 10.
-->
バージョン 2.x および .NET Framework を使用して作成されたアドインをお持ちの場合は、**_まず_**、[ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) の手順に従って、プロジェクトを Pro 3.x および .NET 6 に変換する必要があります。2.x から 3.x への移行は、互換性を損なう変更となります。アドインを 3.x アドインに変換したら、必要に応じて上記の手順に従い、Pro 3.7 以降および .NET 10 で再コンパイルを行ってください。


<!--
## Developing new Add-ins for 3.7 and newer releases
-->
## バージョン 3.7 以降のリリース向けの新しいアドインの開発

<!--
1. Upgrade Visual Studio to 18.4.1 at a minimum and make sure that .NET 10 is included &#40;please refer to [ArcGIS Pro SDK requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)&#41;.
1. Upgrade your Pro and Pro SDK versions to 3.7+
1. Create a new ArcGIS Pro SDK project in Visual Studio using the appropriate Pro SDK project template.
-->
1. Visual Studio を 18.4.1 以上にアップグレードし、.NET 10 が含まれていることを確認してください（[ArcGIS Pro SDK の要件](https://github.com/EsriJapan/arcgis-pro-sdk/wiki#開発要件)を参照してください）。
2. Pro および Pro SDK のバージョンを 3.7 以降にアップグレードしてください。
3. Visual Studio で、適切な Pro SDK プロジェクト テンプレートを使用して、新しい ArcGIS Pro SDK プロジェクトを作成してください。

<!--
## Drag/Drop Changes for .NET 10
-->
## .NET 10 におけるドラッグ＆ドロップ機能の変更点

<!--
Starting at .NET 9, and now at .NET 10, Microsoft .NET no longer includes support for the BinaryFormatter. This is due to security and vulnerability considerations: [Microsoft BinaryFormatter migration guide](https://learn.microsoft.com/en-us/dotnet/standard/serialization/binaryformatter-migration-guide/) and [Announcement: BinaryFormatter is being removed in .NET 9 #98245](https://github.com/dotnet/runtime/issues/98245). The BinaryFormatter was commonly used across the .NET platform for drag and drop and copy/paste. What this means in practice is that .NET code like the following, which interacts with the clipboard, will no longer work:
-->
.NET 9 以降、そして現在の .NET 10 において、Microsoft .NET は BinaryFormatter のサポートを終了しました。これは、セキュリティおよび脆弱性に関する考慮事項によるものです： [Microsoft BinaryFormatter 移行ガイド](https://learn.microsoft.com/ja-jp/dotnet/standard/serialization/binaryformatter-migration-guide/) および [お知らせ: .NET 9 で BinaryFormatter が削除されます #98245](https://github.com/dotnet/runtime/issues/98245)。BinaryFormatter は、.NET プラットフォーム全体でドラッグ＆ドロップやコピー＆ペーストに広く使用されていました。これは実際には、クリップボードとやり取りを行う以下のような .NET コードが、今後動作しなくなることを意味します：

```cs
IDataObject dataObj = Clipboard.GetDataObject(); 
ArrayList array = dataObj.GetData(typeof(ArrayList)) as ArrayList; // Returns null in .NET 9+
...
```

<!--
However, content can be serialized to the clipboard as text. So, for example, the following code does work to retrieve content copied to the clipboard as text: ```Clipboard.GetText()``` and/or ```Clipboard.GetText(TextDataFormat.UnicodeText)```. Obviously, any custom add-in code using the clipboard will also be affected and would have to be recoded to work with .NET 10.

Specifically, when dealing with the [dragInfo.Data](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10794.html) property on the ```ArcGIS.Desktop.Framework.DragDrop.DragInfo``` class, the same behavior described above will be observed. As ```dragInfo.Data``` "points" to the underlying ```System.Windows.IDataObject``` object that was placed on the clipboard (via copy/paste or drag/drop), dragInfo.Data will no longer contain binary data, same as the underlying System.Windows.IDataObject it points to. Therefore, to support drag/drop between Pro instances, between an add-in and the Catalog view, and/or between an add-in and content dragged off Windows Explorer, the source and target must use text starting at .NET 10. Note, inter-application drag/drop from the map or layout TOC to an add-in is not affected. To be compatible with Pro, text being used to write to the clipboard must be the serialized/deserialized xml of the object or objects being dragged/dropped or copy/pasted.

The following code snippet shows the pattern 3.7+ add-ins should use when accessing ```dragInfo.Data```. This code snippet was taken from the [ArcGIS Pro SDK 'DragAndDrop' community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DragAndDrop). Note the following line: ```else if (dropInfo.Data is string xml) {```. If the dropInfo.Data contains text, if it is xml, it can be deserialized into an array of ```ArcGIS.Desktop.Core.ClipboardItem``` before being accessed. In 3.6, and earlier, the array of ClipboardItem could be accessed directly - ```dropInfo.Data is List<ClipboardItem> clipboardItems```. In 3.7+ and .NET 10, that line will always return *false*.

Here is the complete implementation of the Drop handler routine taken from the custom ```DragAndDropDockpane1ViewModel``` dock pane view model class in the Framework DragAndDrop sample:
-->
ただし、コンテンツはテキストとしてクリップボードにシリアル化することができます。したがって、たとえば、以下のコードを使用すれば、テキストとしてクリップボードにコピーされたコンテンツを取得することができます：```Clipboard.GetText()``` および／または ```Clipboard.GetText(TextDataFormat.UnicodeText)```。当然のことながら、クリップボードを使用するカスタム アドインのコードも影響を受けるため、.NET 10 で動作するように書き直す必要があります。

具体的には、```ArcGIS.Desktop.Framework.DragDrop.DragInfo``` クラスの [dragInfo.Data](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10794.html)プロパティを扱う際、前述と同じ挙動が確認されます。```dragInfo.Data``` は、(コピー / 貼り付けまたはドラッグ / ドロップによって) クリップボードに配置された基底の ```System.Windows.IDataObject``` オブジェクトを「指し示す」ため、dragInfo.Dataは、それが指し示す基底の System.Windows.IDataObject と同様に、バイナリデータを含まなくなります。したがって、Pro インスタンス間、アドインとカタログビュー間、および/またはアドインと Windows エクスプローラーからドラッグされたコンテンツ間のドラッグ＆ドロップをサポートするには、.NET 10 以降において、ソースとターゲットはテキストを使用する必要があります。なお、マップまたはレイアウトの TOC からアドインへのアプリケーション間ドラッグ＆ドロップには影響ありません。Pro との互換性を保つため、クリップボードへの書き込みに使用されるテキストは、ドラッグ＆ドロップまたはコピー＆ペーストされるオブジェクトのシリアル化 / デシリアル化された XML でなければなりません。

以下のコードスニペットは、3.7 以降のアドインが ```dragInfo.Data``` にアクセスする際に使用すべきパターンを示しています。このコードスニペットは、[ArcGIS Pro SDK「DragAndDrop」コミュニティサンプル](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/DragAndDrop) から引用したものです。次の行に注意してください：```else if (dropInfo.Data is string xml) {```。dropInfo.Data にテキストが含まれており、それが XML である場合、アクセスする前に ```ArcGIS.Desktop.Core.ClipboardItem``` の配列にデシリアライズすることができます。バージョン 3.6 以前では、ClipboardItem の配列に直接アクセスすることができました (```dropInfo.Data is List<ClipboardItem> clipboardItems```)。バージョン 3.7 以降および .NET 10 では、この行は常に *false* を返します。

以下は、Framework DragAndDrop サンプル内のカスタム ```DragAndDropDockpane1ViewModel``` ドックペイン・ビューモデル・クラスから抜粋した、Drop ハンドラ・ルーチンの完全な実装です：

```cs
public override async void OnDrop(DropInfo dropInfo)
{
  //eg, if you are accessing a dropped file
  string filePath = dropInfo.Items[0].Data.ToString();
  if (dropInfo.Data is List<ClipboardItem> clipboardItems) //Dropped from Catalog in 3.6 or earlier
                                                           //Will always be _false_ at 3.7 or later
  {
    var thisItem = clipboardItems.FirstOrDefault();
    var itemInfo = thisItem.ItemInfoValue.typeID;
    if (itemInfo != "database_fgdb") //Not a file gdb
    {
      dropInfo.Handled = false;
      ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show($"Drag and drop File GDB only here");
      return;
    }
    Name = thisItem.CatalogPath;
  }
  else if (dropInfo.Data is string xml) //This is new for 3.7+!!! Note that it checks for type of "string"
                                        //-not- binary format as above
  {
    var serializer = new XmlSerializer(typeof(ClipboardItem[]));//Deserialize
    using (var reader = new StringReader(xml))
    {
      var clipBoardItems = (ClipboardItem[])serializer.Deserialize(reader);//returns null if dropInfo.Data 
                                                                           //did not come from Pro
      // Use clipBoardItems as needed
      // For example, you can process the first item:
      var thisItem = clipBoardItems?.FirstOrDefault();
      if (thisItem != null)
      {
        var itemInfo = thisItem.ItemInfoValue.typeID;
        if (itemInfo != "database_fgdb") //Not a file gdb
        {
          dropInfo.Handled = false;
          ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show($"Drag and drop File GDB only here");
          return;
        }
        Name = thisItem.CatalogPath;
      }
    }
  }
  else //Dropped from File Explorer
  {
    FileInfo file = new FileInfo(filePath);
    if (string.Compare(file.Extension, ".gdb", true) == 0) //.gdb
    {
      Name = filePath;
      dropInfo.Handled = true;
    }
    else //Not a .gdb
    {
      dropInfo.Handled = false;
      ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show($"Drag and drop File GDB only here");
      return;
    }
  }

  GDBItems = await GetGDBItemsAsync();
  //set to true if you handled the drop
  dropInfo.Handled = true;

}
```

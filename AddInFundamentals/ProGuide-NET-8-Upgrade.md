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
* [Overview](#overview)
* [Migrating from .NET 6 to .NET 8](#migrating-from-net-6-to-net-8)
* [Migrating from .NET Framework to .NET 8](#migrating-from-net-framework-to-net-8)
* [Developing new Add-ins for 3.3 and newer releases](#developing-new-add-ins-for-33-and-newer-releases)


-->

- [概要](#概要)
- [.NET 6 から .NET 8 への移行](#net-6-から-net-8-への移行)
- [.NET Framework から .NET 8 への移行](#net-framework-から-net-8-への移行)
- [3.3 以降の新しいアドインの開発](#33-以降の新しいアドインの開発)


<!--
## Overview  
-->
## 概要

<!--
At release 3.3, ArcGIS Pro moved to **.NET 8**, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. 

1. This is **not** a breaking change.
1. There are no changes to Pro APIs that require re-compilation
1. Addins deployed on ArcGIS Pro 3.0 - 3.2 will run on 3.3 and newer 3.x releases without re-compilation.

-->
リリース 3.3 で、ArcGIS Pro は Microsoft の .NET の最新バージョン（旧称「.NET Core」）である **.NET 8** に移行し、Long Term Support（LTS）が提供されました。


1. これは **変更ではありません**。
2. Pro API には、再コンパイルが必要な変更はありません。
3. ArcGIS Pro 3.0 ～ 3.2 にデプロイされたアドインは、3.3 およびそれ以降の 3.x リリースでも再コンパイルなしで実行できます。

<!--
## Migrating from .NET 6 to .NET 8
-->
## .NET 6 から .NET 8 への移行

<!--
For your ArcGIS Pro SDK .NET development going forward at 3.3+, to re-compile an addin that was built on 3.0 through 3.2 against Pro 3.3+, please consult the following migration procedure. It generally applies to all .NET 6 Pro SDK 3.0 to 3.2 development projects even though only "addins" are specifically mentioned. 

Assuming that Pro 3.3+ has been installed...

1. Upgrade your Visual Studio 2022 to version 17.13 or better &#40;please refer to [ArcGIS Pro SDK requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)&#41;. Ensure that you install .NET 8 as part of the Visual Studio update process.
1. Change the target framework in your existing Visual Studio 2022 project to .NET 8
-->
ArcGIS Pro SDK .NET 開発を 3.3+ で進める場合、3.0 から 3.2 でビルドされたアドインを Pro 3.3+ に対して再コンパイルするには、次の移行手順を参照してください。これは、「アドイン」のみが特に言及されていますが、一般的にすべての .NET 6 Pro SDK 3.0 ～ 3.2 開発プロジェクトに適用されます。

Pro 3.3+ がインストールされていると仮定すると...

1. Visual Studio 2022 をバージョン 17.13 以降にアップグレードします ([ArcGIS Pro SDK の要件](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)を参照してください。)。Visual Studio の更新プロセスの一環として、.NET 8 がインストールされていることを確認する。
2. 既存の Visual Studio 2022 プロジェクトのターゲット フレームワークを .NET 8 に変更します。

![ChangingTargetFramework.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/ChangingTargetFramework.png)

<!--
3. Open the Config.daml file and change the desktopVersion attribute on the AddInInfo tag to 3.3
 -->

3. Config.daml ファイルを開き、AddInInfo タグの desktopVersion 属性を 3.3 に変更する。

![desktopVersion.png](https://Esri.github.io/arcgis-pro-sdk/images/Upgrades/desktopVersion.png)

<!-- 
4. If your project is using the Pro SDK "Esri.ArcGISPro.Extensions" NuGet package, upgrade it to version 3.3 or better. If you get a `NU1202 Package Esri.ArcGISPro.Extensions30 3.3.0.52579 is not compatible with net6.0-windows7.0` error, it means you forgot to change your target framework to .NET 8 first.
1. If you are using the Microsoft.Windows.Compatibility Nuget, update it to version 8.0.3 or better.
1. If your project is using any other NuGet packages, ensure they are compatible with .NET 8.&nbsp;&nbsp;Update as needed.
1. If needed, run the "Fix Pro References" Pro SDK tool on your addin.
1. Recompile.

Note: if you see errors similar to the following:
-->
4. プロジェクトで Pro SDK「Esri.ArcGISPro.Extensions」NuGet パッケージを使用している場合は、バージョン 3.3 以降にアップグレードします。`NU1202 Package Esri.ArcGISPro.Extensions30 3.3.0.52579 is not compatible with net6.0-windows7.0` というエラーが表示される場合は、最初にターゲット フレームワークを .NET 8 に変更し忘れていることを意味します。
5. Microsoft.Windows.Compatibility Nuget を使用している場合は、バージョン 8.0.3 以上に更新してください。
6. プロジェクトが他の NuGet パッケージを使用している場合、それらが .NET 8 と互換性があることを確認して、必要に応じて更新してください。
7. 必要に応じて、アドインで "Fix Pro References" Pro SDK ツールを実行します。
8. リコンパイルします。

注意: 以下のようなエラーが表示された場合：

```
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.3.0.0, Culture=neutral, 
   PublicKeyToken=8fc3cc631e44ad86' uses 'System.Runtime, Version=8.0.0.0, Culture=neutral, 
   PublicKeyToken=b03f5f7f11d50a3a' which has a higher version than referenced assembly 'System.Runtime' 
   with identity 'System.Runtime, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'  
   "YourProjectName here" ...
```

<!--
You have forgotten to change the target framework of your project from .NET 6 to .NET 8. You may also see an error similar to the following, especially if you are re-compiling a CoreHost console .exe:
-->
プロジェクトのターゲット フレームワークを .NET 6 から .NET 8 に変更し忘れています。また、特に CoreHost コンソール .exe を再コンパイルしている場合、次のようなエラーが表示されることがあります：

```
Error  NETSDK1083
The specified RuntimeIdentifier `win10-x64` is not recognized. See https://aka.ms/netsdk1083 for more information.
```

<!--
Open your .csproj and ensure the following lines show the correct content. Change as needed:
 -->
.csproj を開き、以下の行が正しい内容になっていることを確認してください。必要に応じて変更してください：

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->
```

<!--
For more information consult [NETSDK1083: The specified RuntimeIdentifier is not recognized](https://learn.microsoft.com/en-us/dotnet/core/tools/sdk-errors/netsdk1083)
 -->
詳細は [NETSDK1083: 指定された RuntimeIdentifier は認識されません](https://learn.microsoft.com/ja-jp/dotnet/core/tools/sdk-errors/netsdk1083)を参照してください。

<!-- 
## Migrating from .NET Framework to .NET 8
-->

## .NET Framework から .NET 8 への移行
<!-- 
If you have an addin created using version 2.x and the .NET Framework, you will need to follow the procedure in the [ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) to convert your project to Pro 3.x and .NET 6 **_first_**. Moving from 2.x to 3.x is a breaking change. With your add-in converted to a 3.x addin, follow the procedure above, as necessary, to re-compile on Pro 3.3+ and .NET 8.
 -->
バージョン2.x と .NET Framework を使用して作成されたアドインをお持ちの場合、**_最初に_**、[ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) の手順に従って、プロジェクトをPro 3.xと.NET 6 に変換する必要があります。2.x から 3.x への移行は破壊的な変更です。アドインを 3.x アドインに変換した後、必要に応じて上記の手順に従って、Pro 3.3+ と .NET 8 で再コンパイルしてください。

<!-- 
## Developing new Add-ins for 3.3 and newer releases
 -->
## 3.3 以降の新しいアドインの開発

<!-- 
1. Upgrade Visual Studio 2022 to 17.13 at a minimum and make sure that .NET 8 is included &#40;please refer to [ArcGIS Pro SDK requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)&#41;.
1. Upgrade your Pro and Pro SDK versions to 3.3+
1. Create a new ArcGIS Pro SDK project in Visual Studio 2022 using the appropriate Pro SDK project template.
-->
1. Visual Studio 2022 を最低でも 17.13 にアップグレードし、.NET 8 が含まれていることを確認してください ([ArcGIS Pro SDK の要件](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)を参照してください。)。
2. Pro および Pro SDK のバージョンを 3.3+ にアップグレードしてください。
3. 適切な Pro SDK プロジェクト テンプレートを使用して、Visual Studio 2022 で新しい ArcGIS Pro SDK プロジェクトを作成します。


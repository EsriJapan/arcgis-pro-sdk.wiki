<!--
Functionality that uses the fine-grained Geodatabase API. Geodatabase API functionality is found in ArcGIS.Core.dll. The Geodatabase API is commonly used in conjunction with map exploration, map authoring, and editing.
-->
粒度の細かい Geodatabase API を使用する機能。Geodatabase API の機能は、ArcGIS.Core.dll にあります。Geodatabase API は通常、マップの探索、マップのオーサリング、および編集と組み合わせて使用​​されます。

```
Language:      C#
Subject:       Geodatabase
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          10/30/2025
ArcGIS Pro:    3.6
Visual Studio: 2022
```

<!-- Do not remove this sub-title -->
<!--
#### In this topic
-->
#### トピック

<!-- TO DO: Create a list of relative links for the sub-topics in this section.  For example:-->

<!--
* [Architecture](#architecture)</br>
  * [Resource Management](#resource-management)</br>
  * [Namespaces and Extension Methods](#namespaces-and-extension-methods) </br>
  * [Geodatabase Items](#geodatabase-items)</br>
* [Datastore](#datastore)</br>
  * [Geodatabase](#mygeodatabase)</br>
    * [QueryDef](#querydef) </br>
    * [QueryTable](#querytable) </br>
  * [Database](#database)
    * [Query layers](#query-layers)
  * [Feature service](#feature-services)</br>
  * [Shapefile](#shapefile)</br>
    * [ObjectIDs vs FeatureIDs](#objectids-vs-featureids)</br>
    * [Field and index restrictions](#field-and-index-restrictions)</br>
  * [CAD Files](#cad-files) </br>
* [Working with feature data](#working-with-feature-data)</br>
  * [Datasets](#datasets) </br>
    * [Table](#table) </br>
    * [Feature class](#feature-class) </br>
    * [Feature dataset](#feature-dataset) </br>
    * [Relationship class](#relationship-class) </br>
    * [Attributed relationship classes](#attributed-relationship-classes) </br>
    * [Realtime dataset](#realtime-dataset)
  * [Definitions](#definitions)</br>
  * [Fields](#fields)</br>
    * [64-bit ObjectId and BigInteger](#64-bit-objectid-and-biginteger)</br>
    * [DateOnly and Timeonly](#dateonly-and-timeonly)</br>
    * [TimestampOffset](#timestampoffset)</br>
    * [Precision and Scale](#precision-and-scale)</br>
  * [Domains](#domains)</br>
  * [Subtypes](#subtypes)</br>
  * [Querying data](#querying-data)</br>
    * [QueryFilter](#queryfilter)</br>
      * [Where clause](#where-clause)</br>
      * [ObjectID Queries](#objectid-queries)</br>
      * [Selection](#selection)</br>
      * [Search](#search)</br>
      * [Pagination](#pagination)</br>
      * [Working with rows and features](#working-with-rows-and-features) </br>
      * [Recycling](#recycling) </br>
      * [FullText Expression](#fulltext-expression)</br>
    * [SQL Syntax](#sql-syntax) </br>
    * [Joins](#joins) </br>
    * [Sorting Tables](#sorting-tables)</br>
    * [Calculating Statistics](#calculating-statistics)</br>
    * [When to use different query constructs](#when-to-use-different-query-constructs) </br>
  * [Versioning](#versioning) </br>
    * [Partial Posting](#partial-posting) </br>
    * [Conflicts](#conflicts) </br>
  * [Archiving and historical versions](#archiving-and-historical-versions)</br>
  * [Working with relationship classes](#working-with-relationship-classes) </br>
  * [Attachments](#attachments) </br>
    * [Adding attachments](#adding-attachments) </br>
    * [Accessing attachments](#accessing-attachments) </br>
    * [Updating attachments](#updating-attachments) </br>
    * [Deleting attachments](#deleting-attachments) </br>
  * [Attribute Rules](#attribute-rules) </br>
  * [Contingent Values](#contingent-values) </br>
* [Editing datastores](#editing-datastores) </br>
  * [Editing in add-in mode](#editing-in-add-in-mode) </br>
  * [Editing in stand-alone mode](#editing-in-stand-alone-mode) </br>
* [Miscellaneous Topics](#miscellaneous-topics)</br>
  * [Executing SQL](#executing-sql) </br>
  * [MCT exclusions](#mct-exclusions) </br>
  * [Unique instancing](#unique-instancing) </br>
  * [Using Geodatabase objects with Geoprocessing](#using-geodatabase-objects-with-geoprocessing) </br>
-->
* [アーキテクチャー](#アーキテクチャー)</br>
  * [リソース管理](#リソース管理)</br>
  * [名前空間と拡張メソッド](#名前空間と拡張メソッド)</br>
  * [ジオデータベース アイテム](#geodatabase-items)</br>
* [データストア](#データストア)</br>
  * [ジオデータベース](#ジオデータベース)</br>
    * [QueryDef](#querydef)</br>
    * [QueryTable](#querytable)</br>
  * [データベース](#データベース)</br>
    * [クエリー レイヤー](#クエリー-レイヤー)</br>
  * [フィーチャ サービス](#フィーチャ-サービス)</br>
  * [シェープファイル](#シェープファイル)</br>
    * [ObjectIDs vs FeatureIDs](#objectids-vs-featureids)</br>
    * [フィールドとインデックスの制限](#フィールドとインデックスの制限)</br>
  * [CAD ファイル](#cad-ファイル)</br>
* [フィーチャ データの操作](#フィーチャ-データの操作)</br>
  * [データセット](#データセット)</br>
    * [テーブル](#テーブル)</br>
    * [フィーチャクラス](#フィーチャクラス)</br>
    * [フィーチャ データセット](#フィーチャ-データセット)</br>
    * [リレーションシップ クラス](#リレーションシップ-クラス)</br>
    * [属性付きのリレーションシップ クラス](#属性付きのリレーションシップクラス)</br>
    * [リアルタイム データセット](#リアルタイム-データセット)</br>
  * [Definition](#definition)</br>
  * [フィールド](#フィールド)</br>
    * [64 ビット ObjectId と BigInteger](#64-ビット-objectid-と-biginteger)</br>
    * [DateOnly と Timeonly](#dateonly-と-timeonly)</br>
    * [TimestampOffset](#timestampoffset)</br>
    * [Precision と Scale](#precision-と-scale)</br>
  * [ドメイン](#ドメイン)</br>
  * [サブタイプ](#サブタイプ)</br>
  * [データのクエリー](#データのクエリー)</br>
    * [QueryFilter](#queryfilter)</br>
      * [Where 句](#where-句)</br>
      * [ObjectID のクエリー](#objectid-のクエリー)</br>
      * [選択](#選択)</br>
      * [検索](#検索)</br>
      * [ページネーション](#ページネーション)</br>
      * [行とフィーチャの操作](#行とフィーチャの操作)</br>
      * [リサイクル](#リサイクル)</br>
      * [FullText Expression](#fulltext-expression)</br>
    * [SQL 構文](#sql-構文)</br>
    * [結合](#結合)</br>
    * [テーブルのソート](#テーブルのソート)</br>
    * [統計計算](#統計計算)</br>
    * [異なるクエリー構文を使用する場合](#異なるクエリー構文を使用する場合)</br>
  * [バージョニング](#バージョニング)</br>
    * [パーシャル ポスト](#パーシャル-ポスト)</br>
    * [コンフリクト](#コンフリクト)</br>
  * [アーカイブと履歴管理](#アーカイブと履歴管理)</br>
  * [リレーションシップクラスの操作](#リレーションシップ-クラスの操作)</br>
  * [添付ファイル](#添付ファイル)</br>
    * [添付ファイルの追加](#添付ファイルの追加)</br>
    * [添付ファイルへのアクセス](#添付ファイルへのアクセス)</br>
    * [添付ファイルの更新](#添付ファイルの更新)</br>
    * [添付ファイルの削除](#添付ファイルの削除)</br>
  * [条件値](#条件値) </br>
  * [属性ルール](#属性ルール)</br>
* [データストアの編集](#データストアの編集)</br>
  * [アドイン モードでの編集](#アドイン-モードでの編集)</br>
  * [スタンドアロン モードでの編集](#スタンドアロン-モードでの編集)</br>
* [その他のトピック](#その他のトピック)</br>
  * [SQL の実行](#sql-の実行)</br>
  * [MCT の除外項目](#mct-の除外項目)</br>
  * [ユニークなインスタンス化](#ユニークなインスタンス化)</br>
  * [ジオプロセシングでのジオデータベース オブジェクトの使用](#ジオプロセシングでのジオデータベース-オブジェクトの使用)</br>

<!-- Do not delete the asterisk. It is a line formatting. -->

***

<!-- TO DO: Write your concept content here. Use the tool bar at the top of this wiki editor to create links, images, code blocks, formatting, etc.--> 
<!-- Refer to https://devtopia.esri.com/ArcGISPro-SDK/knowledge-base/wiki/ArcGIS-Pro-SDK-Contribution-Guide for detailed help on working on these pages. -->

<!--
## Architecture
-->
## アーキテクチャー

<!--
* The [ArcGIS.Core.Data API](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6813.html) is primarily focused on DML (Data Manipulation Language). Limited DDL (Data Definition Language) capabilities are described in the [DDL ProConcepts document](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-DDL). 

* Almost all of the methods in the ArcGIS.Core.Data API should be called on the Main CIM Thread (MCT), as stated in the API reference. These method calls should be wrapped inside the QueuedTask.Run call. Failure to do so will result in [ConstructedOnWrongThreadException](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic12.html) being thrown.
-->
* [ArcGIS.Core.Data API](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6813.html) は、主に DML（データ操作言語）に重点を置いています。限定的な DDL（データ定義言語）機能については、[DDL ProConcepts ドキュメント](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-DDL) で説明されています。

API リファレンスに記載されているように、ArcGIS.Core.Data API のほとんどすべてのメソッドは、メイン CIM スレッド（MCT）で呼び出す必要があります。これらのメソッド呼び出しは、QueuedTask.Run 呼び出し内にラップする必要があります。そうしないと、[ConstructedOnWrongThreadException](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic12.html) がスローされます。

<!--
### Resource Management
-->
### リソース管理

<!--
In the majority of cases you can safely rely on the built-in garbage collection provided by .NET to handle memory management issues. The garbage collector, when it runs, reclaims all the memory from “dead” .NET objects as well as compacting the memory used by “live” objects to reduce the size of the managed heap (you can read more about garbage collection [here](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)). However, because the Pro SDK Core.Data API uses unmanaged resources (i.e. resources not managed by garbage collection), they must be explicitly released by the application. Unmanaged resources include file locks, database connections, and network connections, amongst others.

There are two patterns in .NET for handling unmanaged resources, [an implicit control pattern that uses Object.Finalize](https://docs.microsoft.com/en-us/dotnet/api/system.object.finalize?view=netframework-4.7.1#System_Object_Finalize), and [an explicit control pattern that uses IDisposable.Dispose](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netframework-4.7.1#System_IDisposable_Dispose). The ArcGIS.Core.Data API provides both. The preferred pattern is to explicitly release the underlying unmanaged resources by calling Dispose once you are done using them. Dispose frees up the unmanaged resources releasing any underlying file locks or active database connections (You can also use a “using” construct that will call Dispose for you - there are many examples of “using” in the Pro snippets and samples). 

The implicit control pattern that uses Finalize should be considered a fail-safe to allow unmanaged resources to still be freed even if the developer forgets to call Dispose or chooses not to. However, the unmanaged resources will not be freed until the object is garbage collected (at some future point in time) and so any file locks or database connections held by the object will remain in use until it is finalized. Depending on the implicit release of unmanaged resources can lead to unexpected behavior, such as resources still being locked, or connections consumed even though the object that acquired them has since gone out of scope.

Although the usage of Dispose may appear obvious, developers should be careful about code that unintentionally acquires Core.Data instances. For example, consider code that chains together sequences of .NET calls to navigate across the geodatabase hierarchy. The following two statements that appear to be convenient and compact are actually problematic:  
-->
ほとんどの場合、メモリー管理の問題を処理するために、.NET によって提供される組み込みのガベージコレクションに安全に依存できます。ガベージコレクターは、実行時に、デッド .NET オブジェクトからすべてのメモリを再利用し、ライブ オブジェクトが使用するメモリーを圧縮して、マネージヒープのサイズを縮小します（ガベージコレクションの詳細については、[こちら](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) をご覧ください）。ただし、Pro SDK Core.Data API は管理されていないリソース（つまり、ガベージコレクションによって管理されていないリソース）を使用するため、アプリケーションによって明示的に解放される必要があります。管理されていないリソースには、ファイルロック、データベース接続、ネットワーク接続などがあります。

アンマネージリソースを処理するための .NET には、[Object.Finalizeを使用する暗黙的な制御パターン](https://docs.microsoft.com/en-us/dotnet/api/system.object.finalize?view=netframework-4.7.1#System_Object_Finalize) と [IDisposable.Disposeを使用する明示的な制御パターン](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netframework-4.7.1#System_IDisposable_Dispose) の2つのパターンがあります。
ArcGIS.Core.Data API は、両方を提供します。推奨されるパターンは、使用が終了したら Dispose を呼び出して、基になるアンマネージリソースを明示的に解放することです。Dispose は、アンマネージリソースを解放して、基になるファイルロックまたはアクティブなデータベース接続を解放します（Dispose を呼び出す「using」構造を使用することもできます。Pro スニペットとサンプルには「using」の例が多数あります）。

Finalize を使用する暗黙の制御パターンは、開発者が Dispose の呼び出しを忘れたり、呼び出さないことを選択した場合でも、アンマネージリソースを解放できるようにするためのフェイルセーフと見なす必要があります。ただし、アンマネージリソースは、オブジェクトがガベージコレクションされるまで（将来のある時点で）解放されないため、オブジェクトによって保持されているファイルロックまたはデータベース接続は、ファイナライズされるまで使用され続けます。アンマネージリソースの暗黙的な解放によっては、リソースがまだロックされている、またはリソースを取得したオブジェクトがスコープ外になった場合でも接続が消費されるなど、予期しない動作が発生する可能性があります。

Dispose の使用法は明白に見えるかもしれませんが、開発者は意図せずに Core.Data インスタンスを取得するコードに注意する必要があります。たとえば、.NET 呼び出しのシーケンスをチェーンして、ジオデータベース階層をナビゲートするコードについて考えてみます。便利でコンパクトに見える次の2つのステートメントは、実際には問題があります。

```cs
Geodatabase gdb = featureLayer.GetFeatureClass().GetDatastore() as Geodatabase;
```

<!--
and 
-->
そして

```cs
var id = row.GetTable().GetID();
```

<!--
In the first case, a feature class instance is acquired and in the second case, a table instance is acquired and neither of them is disposed.  The developer is probably unaware that they indirectly instantiated a feature class and/or table instance that will hold on to their unmanaged resources until such a time as they are garbage collected. Instead, the correct way to code these statements is to explicitly acquire the Core.Data instances as variables and Dispose of them after their use. A using statement is a convenient way of accomplishing this:
-->
前者の場合、フィーチャクラス インスタンスが取得され、後者の場合、テーブル インスタンスが取得され、どちらも破棄されません。開発者は、ガベージ コレクションが行われるまで、管理されていないリソースを保持するフィーチャクラスやテーブルインスタンスを間接的にインスタンス化したことにおそらく気づいていません。代わりに、これらのステートメントをコーディングする正しい方法は、Core.Data インスタンスを変数として明示的に取得し、使用後にそれらを破棄することです。using ステートメントは、これを実現するための便利な方法です。
 
```cs
using (FeatureClass featureClass = featureLayer.GetFeatureClass())
using (Geodatabase gdb = featureClass.GetDatastore() as Geodatabase)
{
  // etc.
}
```

```cs
using (Table table = row.GetTable())
{
  var id = table.GetID();
  // etc.
}	
```

<!--
Another benefit to the using statement is that it will ensure Dispose is called even if your code, executing within the scope of the using, throws an exception.

Another use case to consider is when an API method returns a list of Core.Data objects.  For example, consider `Table.GetControllerDatasets()`, which returns an `IReadOnlyList<Dataset>`.  In this case, a using statement is not sufficient, and each of the list items must be individually disposed.
-->
using ステートメントのもう1つの利点は、using のスコープ内で実行されているコードが例外をスローした場合でも、Dispose が確実に呼び出されることです。

考慮すべきもう1つのユースケースは、API メソッドが Core.Data オブジェクトのリストを返す場合です。たとえば、`IReadOnlyList <Dataset>` を返す `Table.GetControllerDatasets()` について考えてみます。この場合、using ステートメントでは不十分であり、各リスト項目を個別に破棄する必要があります。
```cs
  IReadOnlyList<Dataset> controllerDatasets = table.GetControllerDatasets();

  // Do something with the list

  foreach (Dataset dataset in controllerDatasets)
  {
    dataset.Dispose();
  }
```

<!--
Once Dispose has been called on an instance, calling any of its methods or properties that access the unmanaged resource(s) (which is just about all of them) will result in an `ArcGIS.Core.ObjectDisconnectedException`.
-->

インスタンスで Dispose が呼び出されると、アンマネージリソース（ほぼすべて）にアクセスするメソッドまたはプロパティのいずれかを呼び出すと、`ArcGIS.Core.ObjectDisconnectedException` が発生します。
<!--
### Namespaces and Extension Methods
-->
### 名前空間と拡張メソッド

<!--
Most of the classes in the geodatabase API reside in the `ArcGIS.Core.Data` namespace.  There are some cases where the objects in `ArcGIS.Core.Data` need to integrate with ArcGIS Pro at a higher level in the architectural stack. In these cases, C# extension methods are provided. To use these extension methods:

* Add a reference to `ArcGIS.Desktop.Extensions` to your solution
* Add `using ArcGIS.Core.Data.Extensions;` to the top of your source files

These steps allow these extension methods to appear as if they were regular methods on geodatabase classes.  

These extension methods are intended for use in ArcGIS Pro Add-ins, and cannot be used with [CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) applications.

-->
Geodatabase API のほとんどのクラスは、`ArcGIS.Core.Data` 名前空間に存在します。`ArcGIS.Core.Data` の必要なオブジェクトを、アーキテクチャー スタックの上位レベルで ArcGIS Pro と統合する必要がある場合があります。このような場合、C# 拡張メソッドが提供されます。これらの拡張メソッドを使用するには：

* `ArcGIS.Desktop.Extensions` への参照をソリューションに追加します
* `using ArcGIS.Core.Data.Extensions;` をソースファイルの先頭に追加します

これらの手順により、これらの拡張メソッドを、ジオデータベース クラスの通常のメソッドであるかのように表示できます。

これらの拡張メソッドは、ArcGIS Pro アドインでの使用を目的としており、[CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) アプリケーションでは使用できません。

<!--
### Geodatabase Items
-->
### ジオデータベース アイテム

<!--
Within Pro, geodatabase content can be browsed or searched on disk either via folder connections, file paths, or the browse dialog. In all cases, browsing or searching for geodatabase content results in `ArcGIS.Desktop.Core.Items` being retrieved. To access the underlying geodatabase dataset from an Item, please refer to [ProConcepts Content and Items](ProConcepts-Content-and-Items#geodatabase-content)
-->
Pro 内では、ジオデータベース コンテンツは、フォルダー接続、ファイルパス、または参照ダイアログのいずれかを介してディスク上で参照または検索できます。いずれの場合も、ジオデータベース コンテンツを参照または検索すると、`ArcGIS.Desktop.Core.Items` が取得されます。アイテムから基になるジオデータベース データセットにアクセスするには、[ProConcepts Content and Items](ProConcepts-Content-and-Items#geodatabase-content) を参照してください。

<!--
## Datastore
-->
## データストア

<!--
A [datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) is a container of spatial and non-spatial datasets, such as feature classes, raster datasets, and tables.

In the ArcGIS.Core.Data API, [Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) is an abstract class that represents any object that serves as a container for datasets. For example, [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) inherits from [Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) and supports the file geodatabase, mobile geodatabase, enterprise geodatabase as well as [feature service](#feature-services) geodatabase Datastore types. It is important to note that not all `Datastore` types support all types of attribute fields or storage type properties. The [`GetDatastoreProperties()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic22423.html) method returns the `DatastoreProperties` class that specifies which properties are supported by which `Datastore` type. Similarly, some `Datastore` types may not support datastore properties at all. You can check if they are supported by calling the `Datastore.AreDatastorePropertiesSupported` property.
-->
[Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) は、フィーチャクラス、ラスター データセット、およびテーブルのような空間および非空間データセットのコンテナです。

ArcGIS.Core.Data API では、[Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) はデータセットのコンテナとして機能するあらゆるオブジェクトを表す抽象クラスです。例えば、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) は [Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) を継承し、ファイル ジオデータベース、モバイル ジオデータベース、エンタープライズ ジオデータベース、および [feature service](#feature-services) ジオデータベースの Datastore タイプをサポートします。すべての `Datastore` タイプがすべてのタイプの属性フィールドやストレージ タイプ プロパティをサポートしているわけではないことに注意することが重要です。[`GetDatastoreProperties()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic22423.html) メソッドは `DatastoreProperties` クラスを返し、どの `Datastore` タイプがどのプロパティをサポートしているかを指定する。同様に、 `Datastore` 型の中にはデータストアのプロパティをサポートしていないものもあります。サポートされているかどうかは `Datastore.AreDatastorePropertiesSupported` プロパティを呼び出すことで確認できます。

```C#
// Check if a datastore supports datastore properties
bool areDatastorePropertiesSupported = geodatabase.AreDatastorePropertiesSupported();

if (areDatastorePropertiesSupported)
{
	DatastoreProperties datastoreProperties = geodatabase.GetDatastoreProperties();

	// Supports 64-bit integer field
	bool supportsBigInteger = datastoreProperties.SupportsBigInteger;

	// Supports pagination
	bool supportsQueryPagination = datastoreProperties.SupportsQueryPagination;

	// Supports datastore edit 
	bool canEdit = datastoreProperties.CanEdit;

	// Supports 64-bit Object ID
	bool supportsBigObjectId = datastoreProperties.SupportsBigObjectID;

	// Supports DateOnly field
	bool supportsDateOnly = datastoreProperties.SupportsDateOnly;

	// Supports TimeOnly field
	bool supportsTimeOnly = datastoreProperties.SupportsTimeOnly;

	// Supports TimestampOffset field
	bool supportsTimestampOffset = datastoreProperties.SupportsTimestampOffset;
}
```

<!--
>Note: Datastore is an abstraction that is conceptually equivalent to Workspace in the ArcObjects API.
-->

>注：Datastore は、ArcObjects API の Workspace と概念的に同等の抽象化です。

<a id="mygeodatabase"></a>
<!--
### Geodatabase 
-->
### ジオデータベース
<!--
Conceptually, an ArcGIS geodatabase is a collection of geographic datasets of various types held in a common file system folder, administered by a REST service, or stored in a multiuser relational DBMS (such as Oracle, Microsoft SQL Server, PostgreSQL, SAP HANA, or IBM DB2). Geodatabases come in many sizes, have varying numbers of users, and can scale from small, single-user databases built on files up to larger workgroup, department, and enterprise geodatabases accessed by many users.
-->
概念的には、ArcGIS ジオデータベースは、共通のファイルシステムフォルダーに保持されている、REST サービスによって管理されている、またはマルチユーザー リレーショナル DBMS（Oracle、Microsoft SQL Server、PostgreSQL、SAP HANA、IBM DB2 等）に格納されているさまざまなタイプの地理データセットのコレクションです。ジオデータベースには様々なサイズがあり、ユーザー数も様々で、ファイルをベースにした小規模なシングルユーザーのデータベースから、多くのユーザーがアクセスする大規模なワークグループ、部門、企業のジオデータベースまで幅広く対応しています。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/GeodatabaseDiagram.PNG" align="center"></a>

<!--
In the ArcGIS.Core.Data API, the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) class represents the native data structure for ArcGIS and is the primary data format used for editing and data management. While ArcGIS works with geographic information in numerous geographic information system (GIS) file formats, it is designed to work with and leverage the capabilities of the geodatabase.

File geodatabases, mobile geodatabases, enterprise geodatabases and [feature service](#feature-services) geodatabases can be opened using the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) class, which exposes an overloaded list of constructors to support different types of geodatabases.  

To open a file geodatabase, an instance of [FileGeodatabaseConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) should be passed to the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14999.html) constructor as follows:
-->
ArcGIS.Core.Data API では、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) クラスは ArcGIS のネイティブデータ構造を表し、編集とデータ管理に使用される主要なデータ形式です。ArcGISは、多数の地理情報システム（GIS）ファイル形式の地理情報を処理しますが、ジオデータベースの機能を操作して活用するように設計されています。

ファイル ジオデータベース、モバイル ジオデータベース、エンタープライズ ジオデータベース、および [フィーチャ サービス](#フィーチャ-サービス) ジオデータベースは、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) クラスを使用して開くことができます。このクラスは、さまざまなタイプのジオデータベースをサポートするために、オーバーロードされたコンストラクターのリストを公開します。

ファイル ジオデータベースを開くには、次のように [FileGeodatabaseConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) のインスタンスを [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14999.html) コンストラクターに渡す必要があります。

```cs
Geodatabase fileGeodatabase = 
  new Geodatabase(new FileGeodatabaseConnectionPath(new Uri(@"path\to\the\file\geodatabase")));
```

<!--
To open a mobile geodatabase, an instance of [MobileGeodatabaseConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72301.html) should be passed to the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72300.html) constructor as follows:
-->
モバイル ジオデータベースを開くには、 [MobileGeodatabaseConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72301.html) のインスタンスを次のように [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72300.html) コンストラクターに渡す必要があります。

```cs
Geodatabase mobileGeodatabase = 
  new Geodatabase(new MobileGeodatabaseConnectionPath(new Uri(@"path\to\the\mobile\geodatabase")));
```

<!--
There are two ways to open an enterprise geodatabase, via an [SDE connection file](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6936.html) or a set of [connection properties](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14997.html):
-->
[SDE 接続ファイル](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6936.html) または一連の [接続プロパティ](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14997.html) を使用してエンタープライズジオデータベースを開くには、次の2つの方法があります。

```cs
Geodatabase enterpriseGeodatabaseViaConnectionFile = 
   new Geodatabase(new DatabaseConnectionFile(new Uri(@"path\to\the\sde\file")));

DatabaseConnectionProperties connectionProperties = 
   new DatabaseConnectionProperties(EnterpriseDatabaseType.SQLServer)
{
  AuthenticationMode = AuthenticationMode.DBMS,
  Instance           = "machineName\\instanceName",
  Database           = "databaseName",
  User               = "username",
  Password           = "Not1234"
  Version            = "dbo.DEFAULT"
};

Geodatabase enterpriseGeodatabaseViaConnectionProperties = new Geodatabase(connectionProperties);
```

<!--
As an aside, if you have a connection file and wish to extract the connection properties, this can be accomplished with the static method [DatabaseClient.GetDatabaseConnectionProperties()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19545.html).  This can be useful if you wish to replace the User and Password properties inside a connection file. You cannot open a connection to an enterprise geodatabase with a connection file that is missing user name and password information.
-->
余談ですが、接続ファイルがあり、接続プロパティを抽出したい場合は、静的メソッド[DatabaseClient.GetDatabaseConnectionProperties()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19545.html) を使用してこれを実行できます。これは、接続ファイル内のユーザープロパティとパスワードプロパティを置き換える場合に役立ちます。ユーザー名とパスワードの情報が欠落している接続ファイルを使用して、エンタープライズ ジオデータベースへの接続を開くことはできません。

<!--
To connect to a Feature Service use a [`ServiceConnectionProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7642.html) along with the feature service url. URLs can include federated and non-federated feature services. Federated services include those published to online as well as to portal. Additionally, federated services can include [hosted](https://enterprise.arcgis.com/en/portal/latest/use/hosted-web-layers.htm) and those that [reference](https://enterprise.arcgis.com/en/portal/11.5/use/publish-to-federated-servers.htm) user-maintained data stores (sometimes called "by ref" services).
-->
フィーチャ サービスに接続するには、フィーチャ サービスの URL とともに [`ServiceConnectionProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7642.html) を使用します。URL には、フェデレーションされたフィーチャ サービスと非フェデレーションされたフィーチャ サービスを含めることができます。フェデレーションされたサービスには、オンライン サービスとポータル サービスの両方に公開されるサービスが含まれます。さらに、フェデレーション サービスには、[hosted](https://enterprise.arcgis.com/en/portal/latest/use/hosted-web-layers.htm) や、ユーザーが管理するデータ ストアを [reference](https://enterprise.arcgis.com/en/portal/11.5/use/publish-to-federated-servers.htm) するサービス (「by ref」サービスと呼ばれることもあります) が含まれます。

```cs
await QueuedTask.Run(() =>
{
   Uri nonFederatedServerURL = new Uri(
   "https://arcgis.server.example.com:6443/arcgis/rest/services/FeatureServiceName/FeatureServer");

   // Note that for non-federated ArcGIS Server hosted feature services,
   // the username and password have to be specified always.
   ServiceConnectionProperties nonFederatedArcGISServer =
     new ServiceConnectionProperties(nonFederatedServerURL)
     {
      User = "serverUser",
      Password = "serverPassword"
     };

   using (Geodatabase nonFederatedServerFeatureService =
      new Geodatabase(nonFederatedArcGISServer))
   {
      // Use the feature service geodatabase.
   }

   //Hosted (or published "by value")
   Uri federatedServerURL = new Uri(
      "http://federated.with.portal.example.com/server/rest/services/Hosted/FeatureServiceName/FeatureServer");
   //Published "by reference"
   //Uri federatedServerURL = new Uri(
   //"http://federated.with.portal.example.com/server/rest/services/FeatureServiceName/FeatureServer");

   // Note that for feature services hosted on ArcGIS Server federated with
   // ArcGIS Portal, the username and password cannot be specified through the API. 
   // Even if the username and password were specified, they will be disregarded.
   // Instead the Portal authorization has to be configured by adding the Portal to
   // ArcGIS Pro with the user with which the connection should be established.
   // To connect to a Portal from a CoreHost application, use the
   // ArcGIS.Core.SystemCore.ArcGISSignOn class to authenticate with the Portal.

   ServiceConnectionProperties federatedArcGISServer =
      new ServiceConnectionProperties(federatedServerURL);

   using (Geodatabase federatedServerFeatureService =
      new Geodatabase(federatedArcGISServer))
   {
      // Use the feature service geodatabase.
   }

   Uri arcgisOnlineURL = new Uri(
      "http://services1.arcgis.com/47GG2ga246DGaLwa/arcgis/rest/services/FeatureServiceName/FeatureServer");
   //or
   //https://sampleserver6.arcgisonline.com/arcgis/rest/services/LocalGovernment/Recreation/FeatureServer
   //etc

   // Similar to Federated Feature Services, note that for feature services
   // hosted on ArcGIS Online, the username and password cannot be specified through
   // the API. Even if the username and password were specified, they will be
   // disregarded. Instead the connection will be established based on the ArcGIS
   // Online user credentials used to login to ArcGIS Pro at startup.

   ServiceConnectionProperties arcGISOnline =
      new ServiceConnectionProperties(arcgisOnlineURL);

   using (Geodatabase arcGISOnlineFeatureService =
      new Geodatabase(arcGISOnline))
   {
      // Use the feature service geodatabase.
   }
});

```

<!--
Another way of obtaining the Geodatabase object is through [ArcGIS.Core.Data.Dataset.GetDatastore()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6963.html). This returns the [ArcGIS.Core.Data.Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) reference. If the underlying datastore is a geodatabase, you can cast it to a Geodatabase to access the Geodatabase interface.
-->
ジオデータベース オブジェクトを取得する別の方法は、[ArcGIS.Core.Data.Dataset.GetDatastore()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6963.html) を使用することです。これにより、[ArcGIS.Core.Data.Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) 参照が返されます。 基になるデータストアがジオデータベースである場合は、それをジオデータベースにキャストして、ジオデータベース インターフェイスにアクセスできます。

#### QueryDef

<!--
QueryDef is a construct that allows for querying the Geodatabase Datastore to obtain a cursor. QueryDefs can be used to generate a cursor from a single table based on a query with a where clause, prefix clause, postfix clause, subfields, and the table on which the query should be executed. They can also be used to create a join between two or more tables within the geodatabase.

The [QueryDef](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14111.html) class provides the properties to specify the [query details](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14113.html). The [Evaluate](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14110.html) method on the Geodatabase class takes a QueryDef object and returns the [RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html) providing access to the rows that satisfy the query. The Evaluate method also has a Boolean parameter to specify whether recycling should be used while returning the successive rows from the cursor.
-->
QueryDef は、ジオデータベース データストアにクエリーを実行してカーソルを取得できるようにする構造です。QueryDef を使用すると、where 句、prefix 句、postfix 句、サブフィールド、およびクエリーを実行するテーブルを含むクエリーに基づいて、単一のテーブルからカーソルを生成できます。また、ジオデータベース内の2つ以上のテーブル間の結合を作成するために使用することもできます。

 [QueryDef](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14111.html) クラスは、[クエリの詳細](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14113.html) を指定するためのプロパティを提供します。Geodatabase クラスの [Evaluate](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14110.html) メソッドは、QueryDef オブジェクトを受け取り、クエリーを満たす行へのアクセスを提供する [RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html) を返します。Evaluate メソッドには、カーソルから連続する行を返すときにリサイクルを使用するかどうかを指定するブール パラメーターもあります。

```cs
QueryDef queryDef = new QueryDef
{
  Tables      = "Highways",
  WhereClause = "TYPE = 'Paved Undivided'",
};

using (RowCursor rowCursor = geodatabase.Evaluate(queryDef, false))
{
  while (rowCursor.MoveNext())
  {
    using (Row row = rowCursor.Current)
    {
      Feature feature = row as Feature;
      Geometry shape  = feature.GetShape();

      string type = Convert.ToString(row["TYPE"]); // Will be "Paved Undivided" for each row.
	
      try
      {
        Table table = row.GetTable(); // Will always throw exception because rows retrieved from QueryDef do not have a parent table.
      }
      catch (NotSupportedException exception)
      {
        // Handle not supported exception.
      }
    }
  }
}
```

<!--
The following are some things to consider when performing a QueryDef evaluation:

* There cannot be more than one column of the same name in the subfields in the QueryDef for enterprise geodatabases. 
* Field Aliases are not supported in the Subfields property on the QueryDef.
* When there is a Shape field specified in the subfields, the objects returned from the [RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) are Feature objects.
* When there is a join involved, only the Shape field of the left side table in the join is supported for QueryDef evaluation.

> Note: Since geometries are [immutable](ProConcepts-Geometry#immutable-geometries), they are managed by the .NET Garbage Collector. They are not recyclable in the same sense as Row, which implements IDisposable (recycling expects that the processing for the object is completed before the memory is reclaimed, and this becomes impossible in a multithreaded environment since it can be used concurrently). In future releases, support may be added for recycling geometries.
-->
以下は、QueryDef の評価を実行する際に考慮すべきいくつかの事項です。

* エンタープライズ ジオデータベースの QueryDef のサブフィールドには、同じ名前の列を複数含めることはできません。
* フィールドエイリアスは、QueryDef の Subfields プロパティではサポートされていません。
* サブフィールドに Shape フィールドが指定されている場合、[RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) から返されるオブジェクトは Feature オブジェクトです。
* 結合が含まれている場合、QueryDef の評価では、結合の左側のテーブルの Shape フィールドのみがサポートされます。

> 注：ジオメトリーは [不変](ProConcepts-Geometry#immutable-geometries) であるため、.NET ガベージコレクタによって管理されます。IDisposable を実装する Row と同じ意味でリサイクル可能ではありません（リサイクルでは、メモリが再利用される前にオブジェクトの処理が完了することが想定されます。マルチスレッド環境では、同時に使用できるため、これはできません）。将来のリリースでは、ジオメトリーのリサイクルのサポートが追加される可能性があります。

#### QueryTable

<!--
Query tables are virtual tables that represent queries involving one or more tables from the **same** geodatabase. When the query table is created, it is returned as a read-only table or feature class depending on whether or not a shape column is involved. Some of the intended primary uses for the query table are adding the query table to the map as a layer, using it as any other read-only table or feature class to perform a search, and using the table to work with geoprocessing analysis tools. Selections against QueryTables are not supported on enterprise geodatabases. When added to the map, query tables are persisted within the project when saved. If changes are made to the tables involved in the query, they are reflected in the query table since it is a virtual table.

To create a query table, the first step is to create a [QueryDef](#querydef).  The QueryDef is then used to create a [QueryTableDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14547.html). Other properties that can be set include the name of the query table, and a comma-delimited list of key fields to manufacture the ObjectID. When the MakeCopy boolean property is set to true, and the key fields are not set, a local client-side copy of the data is used to generate the query table. Finally, the QueryTableDescription is used to obtain an ArcGIS.Core.Data.Table by invoking  [Geodatabase.OpenQueryTable(QueryTableDescription)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14519.html).
-->
クエリーテーブルは、**同じ** ジオデータベースの1つ以上のテーブルを含むクエリーを表す仮想テーブルです。クエリーテーブルが作成されると、shape 列が含まれているかどうかに応じて、読み取り専用テーブルまたはフィーチャクラスとして返されます。クエリーテーブルの主な用途のいくつかは、クエリーテーブルをレイヤーとしてマップに追加し、他の読み取り専用テーブルまたはフィーチャクラスとして使用して検索を実行し、テーブルを使用してジオプロセシング分析ツールを操作することです。QueryTable に対する選択は、エンタープライズ ジオデータベースではサポートされていません。マップに追加すると、クエリーテーブルは保存時にプロジェクト内に保持されます。クエリーに含まれるテーブルに変更が加えられた場合、それは仮想テーブルであるため、クエリーテーブルに反映されます。

クエリーテーブルを作成するための最初のステップは、[QueryDef](#querydef) を作成することです。次に、QueryDef を使用して [QueryTableDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14547.html) を作成します。設定できるその他のプロパティには、クエリーテーブルの名前、および ObjectID を作成するためのキーフィールドのコンマ区切りリストが含まれます。MakeCopy ブール プロパティが true に設定されていて、キーフィールドが設定されていない場合、データのローカル クライアント側のコピーがクエリーテーブルの生成に使用されます。最後に、QueryTableDescription を使用して、[Geodatabase.OpenQueryTable(QueryTableDescription)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14519.html) を呼び出して ArcGIS.Core.Data.Table を取得します。

```cs
using (Geodatabase geodatabase = new Geodatabase(new FileGeodatabaseConnectionPath(new Uri("path\\to\\gdb"))))
{
  QueryDef queryDef = new QueryDef
  {
    Tables    = "CommunityAddress JOIN MunicipalBoundary on CommunityAddress.Municipality = MunicipalBoundary.Name",
    SubFields = "CommunityAddress.OBJECTID, CommunityAddress.Shape, CommunityAddress.SITEADDID, CommunityAddress.ADDRNUM, CommunityAddress.FULLNAME, CommunityAddress.FULLADDR, CommunityAddress.MUNICIPALITY, MunicipalBoundary.Name, MunicipalBoundary.MUNITYP, MunicipalBoundary.LOCALFIPS",
  };

  QueryTableDescription queryTableDescription = new QueryTableDescription(queryDef)
  {
    Name        = "CommunityAddrJounMunicipalBoundr",
    PrimaryKeys = geodatabase.GetSQLSyntax().QualifyColumnName("CommunityAddress", "OBJECTID")
  };
  
  Table queryTable = geodatabase.OpenQueryTable(queryTableDescription);
}
```

<!--
### Database
-->
### データベース

<!--
The [Database](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6911.html) Datastore represents an enterprise database or a [SQLite database](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6919.html). It provides access to database capabilities such as opening tables and feature classes, obtaining definitions, listing tables, and so on, but it does not support geodatabase functionality such as versioning, archiving, validation, relationship classes, and so on.  While an enterprise _geodatabase_ could be opened through the Database Datastore, this approach is not recommended because it would only provide access to the capabilities associated with the database.

An instance of Database Datastore can be opened using one of the three constructors that take the following type of [Connector](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14983.html) -- [DatabaseConnectionProperties](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6943.html), [DatabaseConnectionFile](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6936.html) or [SQLiteConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7688.html).

DatabaseConnectionProperties specifies the enterprise database platform (specified by the [EnterpriseDatabaseType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6819.html) enum), and the connection details specific to that platform can be specified using the properties on DatabaseConnectionProperties. 
-->
[Database](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6911.html) データストアは、エンタープライズ データベースまたは [SQLite データベース](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6919.html) を表します。テーブルとフィーチャクラスを開く、定義の取得、テーブルの一覧表示などのデータベース機能へのアクセスを提供しますが、バージョン管理、アーカイブ、整合チェック、リレーションシップクラスなどのジオデータベース機能はサポートしていません。エンタープライズ ジオデータベースはデータベース データストアを介して開くことができますが、データベースに関連付けられた機能へのアクセスのみを提供するため、このアプローチはお勧めしません。

データベース データストアのインスタンスは、次のタイプの [Connector](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14983.html) を使用する3つのコンストラクタのいずれかを使用して開くことができます -- [DatabaseConnectionProperties](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6943.html)、 [DatabaseConnectionFile](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6936.html)、 [SQLiteConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7688.html)。

DatabaseConnectionProperties は、エンタープライズ データベース プラットフォーム（[EnterpriseDatabaseType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6819.html) 列挙型で指定）を指定し、そのプラットフォームに固有の接続の詳細は、DatabaseConnectionProperties のプロパティを使用して指定できます。

```cs
// SQL Server
DatabaseConnectionProperties databaseConnectionProperties = new DatabaseConnectionProperties(EnterpriseDatabaseType.SQLServer)
{
  AuthenticationMode = AuthenticationMode.DBMS,
  Instance           = "machine\\instance",
  Database           = "database",
  User               = "username",
  Password           = "password"
};

Database database = new Database(databaseConnectionProperties); 
```

<!--
DatabaseConnectionFile accepts a Uri to the file location of a .sde connection file.
-->
DatabaseConnectionFile は、.sde 接続ファイルのファイルの場所への URI を受け取ります。

```cs
Database database = new Database(new DatabaseConnectionFile(new Uri("path\\to\\.sde\\file")));
```

<!--
SQLiteConnectionPath accepts a Uri to the SQLite database file location.
-->
SQLiteConnectionPath は、SQLite データベースファイルの場所への URI を受け取ります。

```cs
Database database = new Database(new SQLiteConnectionPath(new Uri("path\\to\\sqlite\\file")));
```

<!--
#### Query layers
-->
#### クエリー レイヤー

<!--
A query layer allows the results of a SQL query to be accessed as a read-only table or feature class. The following steps are used to create a query layer:

1. Create a [QueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7517.html) using [Database.GetQueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6923.html). QueryDescription is described in more detail later in this section.
2. Modify the QueryDescription (may not be required, depending on the query) with details such as object ID columns, shape type, SR ID, and spatial reference.
3. Pass the QueryDescription to [Database.OpenTable](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6928.html) to get a table or feature class representing a query layer

One requirement of a query layer is that it must have a unique ID. This can be a natural unique ID (an existing field used as the Object ID in ArcGIS) or a mapped unique ID (a virtual field created by mapping the values of one or more existing fields to an integer). The results of a query must have one of the following:

* A non-nullable integer field (a natural unique ID)
* A combination of one or more integer, string, or GUID fields that result in a unique tuple (a mapped unique ID)

In the following table, a query result with a string field and an integer field that are not individually unique but form unique tuples (and contain no null values) can be used for ID mapping:
-->
クエリー レイヤーを使用すると、SQL クエリーの結果に読み取り専用のテーブルまたはフィーチャクラスとしてアクセスできます。次の手順を使用して、クエリー レイヤーを作成します。

1.  [Database.GetQueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6923.html) を使用して [QueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7517.html) を作成します。QueryDescription については、このセクションの後半で詳しく説明します。
2. オブジェクト ID 列、shape タイプ、SR ID、空間参照などの詳細を使用して、QueryDescription を変更します（クエリーによっては不要な場合があります）。
3. QueryDescription を [Database.OpenTable](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6928.html) に渡して、クエリー レイヤーを表すテーブルまたはフィーチャクラスを取得します。

クエリー レイヤーの要件の1つは、一意の ID が必要であることです。これは、自然なユニーク ID（ArcGIS でオブジェクト ID として使用される既存のフィールド）またはマップされた一意の ID（1つ以上の既存のフィールドの値を整数にマッピングすることによって作成された仮想フィールド）にすることができます。クエリーの結果には、次のいずれかが含まれている必要があります。

* null を許可しない整数フィールド（自然なユニーク ID）
* 一意のタプル（マップされた一意の ID）になる1つ以上の整数、文字列、または GUID フィールドの組み合わせ

次の表では、個別に一意ではないが、一意のタプルを形成する（null 値を含まない）文字列フィールドと整数フィールドを含むクエリ結果を ID マッピングに使用できます。

| County        | State         |  ESRI_OID  |
| ------------- |:-------------:|:----------:|
| Adams         | Colorado      | 0          |
| Adams         | Ohio          | 1          |
| Addison       | Vermont       | 2          |

<!--
The following requirements and restrictions apply:

* Uniqueness—If a single field is used (natural or mapped), all values must be unique. If multiple fields are used, the tuples in each row must be unique. If non-unique values are used for mapping, no error will be raised, but unexpected behavior can occur and analysis results may be incorrect.
* No null values—If a mapped ID is used, none of the fields used to create the ID can contain a null value. If a null value is used, an error will occur during mapping.
* Negative natural values—If a natural unique ID is used, the field should not contain negative values. Rows with a natural unique ID less than 0 are ignored.
* Geometry fields—A geometry field is not required; a maximum of one geometry field can be in the result set.

One special case to keep in mind is multiple geometry types in the same shape field. This is generally not valid in ArcGIS Pro, but a query layer can be created by specifying that only rows of one type should be used. For example, if there are both point and polygon geometries in the shape column, the [QueryDescription.SetShapeType(GeometryType)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7533.html) method can be used to specify which geometry type should be considered for this query layer.

A QueryDescription is an intermediate object used in the creation of a table or feature class representing a query layer. As explained previously, a QueryDescription is obtained from the [Database.GetQueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6923.html) method. This method auto-detects the properties of the query description if possible. For example, if a non-nullable integer field is found in the query result, the [QueryDescription.IsObjectIDMappedColumnRequired()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7530.html) will be false and the [QueryDescription.GetObjectIDField()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75097.html) specifies the integer field selected. When ID mapping is required and an appropriate mapping field cannot be determined automatically, the [QueryDescription.IsObjectIDMappedColumnRequired()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7530.html) will be true and the [QueryDescription.SetObjectIDFields()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7532.html) must be used to specify the mapped unique ID before it can be used to create a query class.

The GetQueryDescription method has the following three overloads:

* GetQueryDescription(string tableName)—Creates a QueryDescription object associated with the single (i.e., standalone) table specified by the _tableName_ argument.  In other words, the resulting object will cause a query layer to be created with all the fields of a database table with default inferences for parameters such as ShapeType, SpatialReference, and so on.
* GetQueryDescription(ArcGIS.Core.Data.Table)—Given a reference to an ArcGIS.Core.Data.Table, this method can be used to discover the parameters of the corresponding query layer represented by the Table reference. This can also be useful to customize the query description before creating another table or feature class representing another query layer.
* GetQueryDescription(string queryStatement, string queryLayerName)—When a query layer with custom fields or joins between _multiple_ tables is needed, the first parameter to this method is the string that specifies the required query and the second parameter is the name of the resulting query layer.

The QueryDescription object defines several getters that can be used to determine what the query result will look like; for example, the [QueryDescription.GetFields()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7522.html) method returns a read-only list for the query result. QueryDescription also defines the following getters/setters that can be used to define how the query layer will be created:

* GetSpatialReference/SetSpatialReference—The spatial reference that will be applied to the feature class when it is created; to define a spatial reference, the SetSpatialReference method should be used.
* GetShapeType/SetShapeType—The type of geometry found in the shape field. If the shape field contains multiple geometry types, setting this property specifies which subset of rows will be retrieved from the query class (only rows matching a single geometry type can be used).
* GetObjectIDFields/SetObjectIDFields—If a natural ID column is found, GetObjectIDFields will return its name. If mapping is required, the SetObjectIDFields method should be used to specify the field(s) to use.
* GetSRID/SetSRID—The SRID corresponding to the spatial reference that will be applied to the feature class when it is created; to specify an SRID, SetSRID should be used.

-->

次の要件と制限が適用されます。

* 一意性 - 単一のフィールド（自然またはマップ）を使用する場合、すべての値が一意である必要があります。複数のフィールドを使用する場合、各行のタプルは一意である必要があります。一意でない値がマッピングに使用されている場合、エラーは発生しませんが、予期しない動作が発生し、分析結果が正しくない可能性があります。
* null 値なし - マップされた ID が使用されている場合、ID の作成に使用されるフィールドに null 値を含めることはできません。null 値を使用すると、マッピング中にエラーが発生します。
* 負の自然値 - 自然なユニーク ID を使用する場合、フィールドに負の値を含めることはできません。自然なユニーク ID が0未満の行は無視されます。
* ジオメトリー フィールド-ジオメトリー フィールドは必要ありません。結果セットには、最大1つのジオメトリー フィールドを含めることができます。

覚えておくべき1つの特別なケースは、同じ shape フィールド内の複数のジオメトリー タイプです。これは通常、ArcGIS Pro では無効ですが、1つのタイプの行のみを使用するように指定することでクエリ レイヤーを作成できます。たとえば、shape 列にポイント ジオメトリーとポリゴン ジオメトリーの両方がある場合、[QueryDescription.SetShapeType(GeometryType)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7533.html) メソッドを使用して、このクエリー レイヤーで考慮するジオメトリー タイプを指定できます。

QueryDescription は、クエリー レイヤーを表すテーブルまたはフィーチャクラスの作成に使用される中間オブジェクトです。前に説明したように、QueryDescription は[Database.GetQueryDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6923.html) メソッドから取得されます。このメソッドは、可能であればクエリーの説明のプロパティを自動検出します。たとえば、クエリー結果で null を許可しない整数フィールドが見つかった場合、[QueryDescription.IsObjectIDMappedColumnRequired()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7530.html) は false になり、 [QueryDescription.GetObjectIDField()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75097.html) は選択された整数フィールドを指定します。ID マッピングが必要で、適切なマッピング フィールドを自動的に決定できない場合、[QueryDescription.IsObjectIDMappedColumnRequired()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7530.html) は true になり、[QueryDescription.SetObjectIDFields()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7532.html) を使用して、クエリー クラスの作成に使用する前に、マップされた一意の ID を指定する必要があります。

GetQueryDescription メソッドには、次の3つのオーバーロードがあります。

* GetQueryDescription(string tableName) - tableName 引数で指定された単一の（つまり、スタンドアロンの）テーブルに関連付けられた QueryDescription オブジェクトを作成します。つまり、結果のオブジェクトにより、ShapeType、SpatialReference などのパラメーターのデフォルトの推論を使用して、データベーステーブルのすべてのフィールドを使用してクエリー レイヤーが作成されます。
* GetQueryDescription(ArcGIS.Core.Data.Table) - ArcGIS.Core.Data.Table への参照が与えられた場合、このメソッドを使用して、テーブル参照によって表される対応するクエリー レイヤーのパラメーターを検出できます。これは、別のクエリー レイヤーを表す別のテーブルまたはフィーチャクラスを作成する前に、クエリーの説明をカスタマイズする場合にも役立ちます。
* GetQueryDescription(string queryStatement, string queryLayerName) - カスタムフィールドまたは複数のテーブル間の結合を持つクエリー レイヤーが必要な場合、このメソッドの最初のパラメーターは必要なクエリーを指定する文字列であり、2番目のパラメーターは結果のクエリー レイヤーの名前です。

QueryDescription オブジェクトは、クエリー結果がどのようになるかを決定するために使用できるいくつかのゲッターを定義します。たとえば、[QueryDescription.GetFields()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7522.html) メソッドは、クエリー結果の読み取り専用リストを返します。QueryDescriptionは、クエリー レイヤーの作成方法を定義するために使用できる次のゲッター/セッターも定義します。

* GetSpatialReference/SetSpatialReference - フィーチャクラスが作成されたときに適用される空間参照。空間参照を定義するには、SetSpatialReference メソッドを使用する必要があります。
* GetShapeType/SetShapeType - shape フィールドにあるジオメトリーのタイプ。shape フィールドに複数のジオメトリー タイプが含まれている場合、このプロパティを設定すると、クエリクラスから取得される行のサブセットが指定されます（単一のジオメトリタイプに一致する行のみを使用できます）。
* GetObjectIDFields/SetObjectIDFields - 自然な ID 列が見つかった場合、GetObjectIDFields はその名前を返します。マッピングが必要な場合は、SetObjectIDFields メソッドを使用して、使用するフィールドを指定する必要があります。
* GetSRID/SetSRID - 作成時にフィーチャクラスに適用される空間参照に対応するSRID。SRID を指定するには、SetSRID を使用する必要があります。

<!--
### Feature services
-->
### フィーチャ サービス

<!--
The [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) class can represent a feature service (i.e., web geodatabase) and provide access to the datasets contained in that service. The Geodatabase class has an overloaded constructor which takes a [ServiceConnectionProperties](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7642.html) object, which specifies the URL to the feature service and, optionally, the credentials to connect to the feature service. Whether the credentials are required depends on the feature service deployment type.

The three kinds of environments in which feature services can be hosted are as follows:
* ArcGIS Online
* ArcGIS Server sites federated with an ArcGIS Enterprise portal
* Stand-alone ArcGIS Server sites (not federated with a portal)

For feature services hosted on ArcGIS Online, the feature service connection uses the ArcGIS Online credentials with which the user signed in on ArcGIS Pro. In the case of feature services on ArcGIS Server sites federated with an Enterprise portal, the credentials must be specified by the user when adding the portal connection in ArcGIS Pro. For additional details, see [Add a portal connection](https://pro.arcgis.com/en/pro-app/help/projects/manage-portal-connections-from-arcgis-pro.htm#GUID-E2EB9576-E70B-4878-9541-E411D9AF56A2). 
-->
[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) クラスは、フィーチャ サービス（すなわち、Web ジオデータベース）を表し、そのサービスに含まれるデータセットへのアクセスを提供することができます。Geodatabase クラスには、[ServiceConnectionProperties](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7642.html) オブジェクトを受け取るオーバーロードされたコンストラクターがあります。このコンストラクターは、フィーチャ サービスへの URL と、オプションで、フィーチャ サービスに接続するための資格情報を指定します。資格情報が必要かどうかは、フィーチャ サービスの配置タイプによって異なります。

フィーチャサービスをホストできる3種類の環境は次のとおりです。

* ArcGIS Online
* ArcGIS Enterprise ポータルとフェデレーションされた ArcGIS Server サイト
* スタンドアロンの ArcGIS Server サイト（ポータルとフェデレーションされていない）

ArcGIS Online でホストされているフィーチャ サービスの場合、フィーチャ サービス接続は、ユーザーが ArcGIS Pro にサインインしたときに使用した ArcGIS Online クレデンシャルを使用します。Enterprise ポータルとフェデレーションされた ArcGIS Server サイトのフィーチャ サービスの場合、ArcGIS Pro でポータル接続を追加するときに、ユーザーが資格情報を指定する必要があります。詳細については、 [ポータル接続の追加](https://pro.arcgis.com/en/pro-app/help/projects/manage-portal-connections-from-arcgis-pro.htm#GUID-E2EB9576-E70B-4878-9541-E411D9AF56A2) を参照してください。

```cs
ServiceConnectionProperties serviceConnectionProperties = new ServiceConnectionProperties(new Uri("http://federated-server.com/server/rest/services/Hosted/CampusEditing/FeatureServer"));
Geodatabase geodatabase = new Geodatabase(serviceConnectionProperties);
```

<!--
For feature services hosted on a stand-alone ArcGIS server site (which is not federated with an Enterprise portal), the credentials must be passed in by assigning them to the User and Password properties on the ServiceConnectionProperties object.
-->
スタンドアロンの ArcGIS Server サイト（Enterprise ポータルとフェデレーションされていない）でホストされているフィーチャ サービスの場合、クレデンシャルをServiceConnectionProperties オブジェクトの User プロパティと Password プロパティに割り当てて渡す必要があります。

```cs
ServiceConnectionProperties serviceConnectionProperties = new ServiceConnectionProperties(new Uri("https://non-federated-server.com/arcgis/rest/services/UnitedStatesWest/FeatureServer"))
{
  User     = "username",
  Password = "password",
};
Geodatabase geodatabase = new Geodatabase(serviceConnectionProperties);
```

<!--
### Shapefile
-->
### シェープファイル

<!--
A shapefile is a simple, non-topological format for storing the geometric location and attribute information of geographic features. Geographic features in a shapefile can be represented by points, lines, or polygons (areas). The datastore containing shapefiles can also contain dBASE tables, which can store additional attributes that can be joined to a shapefile's features.

The only data types supported by shapefile via the [FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) are [tables](#table) and [feature classes](#feature-class). Other than feature classes and tables, most dataset types are not supported by shapefile data stores. For example, neither [relationship classes](#relationship-class) nor [feature datasets](#feature-dataset) can be opened in shapefile datastores, and, by extension, neither can datasets that require feature datasets (such as topologies and utility networks).

The following include some limitations you should take into consideration:

* Alias and model names are not supported (this includes datasets as well as fields).
* Length and area fields are not maintained for shapefiles.
* Annotation feature classes and dimension feature class are not supported.
* QueryDefs are not supported.
* Domains and rules are not supported.
* Enabling z-values on a Shapefile also requires enabling m-values. 
* DateTime field values in shapefiles are not true DateTime values; rather, they are only Date values. If a DateTime value is stored in a shapefile DateTime field, the date portion of the value will be maintained correctly, but the time value will not. To model DateTime values in shapefiles, create one or more additional fields to store the time portion of the value. For example, one field could be used to store the number of seconds since midnight, or three fields could be used to store hours, minutes, and seconds separately.
* Null values are not supported by shapefiles. One approach to working around this is to represent nulls using values that would not typically occur in the data. For example, in a shapefile containing cities, a value of –9999 could be used to represent a null (unknown) population.
* Index names are not maintained on shapefiles. They will have the same name as the fields on which they were created.
* The Validate method on the Table/FeatureClass is not supported.
* The Differences method on the Table/FeatureClass is not supported.

A shapefile can be opened using the [FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) constructor, which takes a [FileSystemConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15333.html) whose constructor is specified as [FileSystemDatastoreType.Shapefile](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15327.html):
-->
シェープファイルは、地理的フィーチャの幾何学的位置と属性情報を格納するための単純な非トポロジ形式です。シェープファイルの地理的フィーチャは、ポイント、ライン、またはポリゴン（エリア）で表すことができます。シェープファイルを含むデータストアには、シェープファイルのフィーチャに結合できる追加の属性を格納できる dBASE テーブルを含めることもできます。

[FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) を介してシェープファイルでサポートされるデータ型は、[テーブル](#テーブル) と[フィーチャクラス](#フィーチャクラス) のみです。フィーチャクラスとテーブルを除いて、ほとんどのデータセットタイプはシェープファイル データストアでサポートされていません。たとえば、[リレーションシップクラス](#リレーションシップクラス)も[フィーチャデータセット](#フィーチャデータセット)もシェープファイル データストアで開くことはできません。さらに、フィーチャデータセットを必要とするデータセット（トポロジやユーティリティネットワークなど）も開くことができません。

以下には、考慮すべきいくつかの制限が含まれています。

* エイリアス名とモデル名はサポートされていません（これにはデータセットとフィールドが含まれます）。
* シェープファイルの長さと面積のフィールドは維持されません。
* アノテーション フィーチャクラスとディメンション フィーチャクラスはサポートされていません。
* QueryDef はサポートされていません。
* ドメインとルールはサポートされていません。
* シェープファイルで z 値を有効にするには、m 値も有効にする必要があります。
* シェープファイルの DateTime フィールド値は本当の DateTime 値ではありません。むしろ、それらは日付値のみです。DateTime 値がシェープファイルの DateTime フィールドに格納されている場合、値の日付部分は正しく維持されますが、時間値は維持されません。シェープファイルで DateTime 値をモデル化するには、値の時間部分を格納する1つ以上の追加フィールドを作成します。たとえば、1つのフィールドを使用して深夜からの秒数を格納したり、3つのフィールドを使用して時間、分、秒を個別に格納したりできます。
* Null 値はシェープファイルではサポートされていません。これを回避するための1つのアプローチは、通常はデータで発生しない値を使用して null を表すことです。たとえば、都市を含むシェープファイルでは、値 –9999 を使用して null（不明）の人口を表すことができます。
* インデックス名はシェープファイルでは維持されません。それらは、それらが作成されたフィールドと同じ名前になります。
* Table/FeatureClass の Validate メソッドはサポートされていません。
* Table/FeatureClass の Differences メソッドはサポートされていません。

シェープファイルは、[FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) コンストラクターを使用して開くことができます。このコンストラクターは、[FileSystemDatastoreType.Shapefile](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15327.html) が指定された [FileSystemConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15333.html) を受け取ります。

```cs
FileSystemConnectionPath connectionPath = new FileSystemConnectionPath(new Uri("path\\to\\shapefiles\\directory"), FileSystemDatastoreType.Shapefile);
FileSystemDatastore shapefile = new FileSystemDatastore(connectionPath);
```

<!--
The [OpenDataset&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15345.html) generic method can be used to open a _Table_ or _FeatureClass_.  _T_ must be _Table_ or _FeatureClass_.  If T is any other types, an InvalidOperationException will be thrown. The OpenDataset method can be called on a shapefile with or without the file extension. If the OpenDataset method is called on a .shp file, the object returned is a _FeatureClass_ and can be cast to a FeatureClass reference. If the OpenDataset method is called on a .dbf file (in the absence of a corresponding .shp file), the object returned is a _Table_ object.

To obtain metadata about the shapefile FeatureClass or Table, the [GetDefinition&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15344.html) generic method can be used to obtain the [Definition](#definitions), which provides details such as the fields, indexes, feature class name, object ID field name, and so on. _T_ must be _TableDefinition_ or _FeatureClassDefinition_.  If T is any other types, an InvalidOperationException will be thrown.  The methods on the Definition class obtained from the Shapefile feature class that are not supported are as follows:
-->
 [OpenDataset&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15345.html) ジェネリックメソッドを使用して、_Table_ または _FeatureClass_ を開くことができます。 _T_ は _Table_ または _FeatureClass_ である必要があります。T が他のタイプの場合、InvalidOperationException がスローされます。 OpenDataset メソッドは、ファイル拡張子の有無にかかわらず、シェープファイルで呼び出すことができます。 OpenDataset メソッドが .shp ファイルで呼び出された場合、返されるオブジェクトは _FeatureClass_ であり、FeatureClass 参照にキャストできます。 OpenDataset メソッドが .dbf ファイルで呼び出された場合（対応する .shp ファイルがない場合）、返されるオブジェクトは _Table_ オブジェクトです。

シェープファイル FeatureClass または Table に関するメタデータを取得するには、[GetDefinition&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15344.html) ジェネリックメソッドを使用して、フィールド、インデックス、フィーチャクラス名、オブジェクト ID フィールド名などの詳細を提供する定義を取得できます。 _T_ は _TableDefinition_ または _FeatureClassDefinition_ である必要があります。T が他のタイプの場合、InvalidOperationException がスローされます。シェープファイル フィーチャクラスから取得した Definition クラスのメソッドのうち、サポートされていないものは以下の通りです。

* GetAliasName
* GetModelName
* GetCreatedAtField
* GetCreatorField
* GetDefaultSubtypeCode
* GetSubtypeField
* GetSubtypes
* GetEditedAtField
* GetEditorField
* GetGlobalIDField
* HasGlobalID
* IsEditorTrackingEnabled
* IsTimeInUTC
* GetAreaField
* GetLengthField

```cs
FileSystemConnectionPath connectionPath = new FileSystemConnectionPath(new Uri("path\\to\\shapefiles\\directory"), FileSystemDatastoreType.Shapefile);
FileSystemDatastore shapefile = new FileSystemDatastore(connectionPath);

FeatureClass footPrints = shapefile.OpenDataset<FeatureClass>("BuildingFootprints");
FeatureClass easements = shapefile.OpenDataset<FeatureClass>("Easements.shp"); // The name can be provided with or without the extension.
TableDefinition easementsDefinition = shapefile.GetDefinition<TableDefinition>("Easements");
```

#### ObjectIDs vs FeatureIDs

<!--
Shapefiles always contain a Feature ID (FID) field that can generally be used in the same way as an ObjectID. For example, [Selection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7630.html) objects created from feature classes obtained from shapefiles use FIDs in lieu of ObjectIDs. As with ObjectIDs, FIDs cannot be edited, and the value of IField.Type for FID fields returns a value of esriFieldTypeOID.

The major difference between ObjectIDs and FIDs is that whereas ObjectIDs are permanent identifiers of a feature or row in a geodatabase, FIDs simply represent the current (zero-based) position of a feature or a row in a shapefile. This means that a feature can have different FIDs from one session to the next, even if it has not been modified in any way.

Consider a shapefile with an integer field and three point features as shown in the following table:
-->
シェープファイルには常に、ObjectID と同じ方法で一般的に使用できる Feature ID（FID）フィールドが含まれています。 たとえば、シェープファイルから取得したフィーチャクラスから作成された [Selection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7630.html) オブジェクトは、ObjectID の代わりに FID を使用します。ObjectID と同様に、FID は編集できず、FID フィールドのIField.Type の値は esriFieldTypeOID の値を返します。

ObjectID と FID の主な違いは、ObjectID はジオデータベース内のフィーチャまたは行の永続的な識別子であるのに対し、FID は単にシェープファイル内のフィーチャまたは行の現在の（ゼロベースの）位置を表すことです。これは、フィーチャがまったく変更されていない場合でも、セッションごとに異なる FID を持つことができることを意味します。

次の表に示すように、整数フィールドと3つのポイントフィーチャを持つシェープファイルについて考えてみます。

| Feature ID    | Object ID     |
| ------------- |:-------------:|
| 0             | 0             |
| 1             | 1             |
| 2             | 2             |

<!--
If the feature with an FID of 1 is deleted after edits are stored, the shapefile's attribute table will be changed as shown in the following table:
-->
編集が保存された後に FID が1のフィーチャが削除されると、シェープファイルの属性テーブルは次の表に示すように変更されます。

| Feature ID    | Object ID     |
| ------------- |:-------------:|
| 0             | 0             |
| 1             | 2             |

<!--
When a workflow requires that features have a static identifier, use an integer field other than the FID field.
-->
ワークフローでフィーチャに静的識別子が必要な場合は、FID フィールド以外の整数フィールドを使用してください。

<!--
#### Field and index restrictions
-->
#### フィールドとインデックスの制限

<!--
Shapefiles are restricted in the types of fields that can be used relative to a geodatabase. For example, the following field types are not supported:
* Globally unique identifier (GUID)
* GlobalID
* Binary large object (BLOB)
* Raster

Additionally, field names are restricted to 10 characters, and, as previously mentioned, alias and model names are not supported.

-->
シェープファイルは、ジオデータベースに関連して使用できるフィールドのタイプに制限があります。たとえば、次のフィールドタイプはサポートされていません。

* グローバル一意識別子（GUID）
* GlobalID
* バイナリ ラージ オブジェクト（BLOB）
* ラスター

さらに、フィールド名は 10 文字に制限されており、前述のように、エイリアス名とモデル名はサポートされていません。

<!--
### CAD Files
-->
### CAD ファイル

<!--
The Pro SDK also supports CAD file workspaces, created from a directory containing CAD files.  CAD datasets are read-only, and are based on a single DXF, DWG or DGN file.  CAD files may be related to ancillary files for spatial references (PRJ) or coordinate transformations (WLD).  

A CAD file workspace can be opened using the [FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) constructor, which takes a [FileSystemConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15333.html) whose constructor is specified as [FileSystemDatastoreType.Cad](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15327.html):
-->
Pro SDK は、CAD ファイルを含むディレクトリーから作成される CAD ファイル ワークスペースもサポートしています。 CAD データセットは読み取り専用で、単一の DXF、DWG、DGN ファイルをベースにしています。 CAD ファイルは、空間参照（PRJ）や座標変換（WLD）のための補助ファイルと関連している場合があります。 

CAD ファイルのワークスペースは、[FileSystemDatastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15342.html) のコンストラクタで開くことができます。このコンストラクタは、コンストラクタで [FileSystemDatastoreType.Cad](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15327.html) が指定される [FileSystemConnectionPath](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15333.html) を受け取ります。

```cs
FileSystemConnectionPath connectionPath = new FileSystemConnectionPath(new Uri("path\\to\\CAD \\directory"), FileSystemDatastoreType.Cad);
FileSystemDatastore cadDatastore = new FileSystemDatastore(connectionPath);
```

<!--
The [OpenDataset&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15345.html) generic method can be used to open a a particular CAD file as a [`CadDataset`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73155.html).  _T_ must be _CadDataset_.  If T is any other types, an InvalidOperationException will be thrown. 

CAD datasets are interpreted by default into POINTS, POLYLINES, POLYGON, MULTIPATCH and ANNOTATION feature classes based on their geometric type.  Feature attributes are assembled from select CAD entity properties into memory as a virtual table.  The source geometry may be included in more than one of the default feature classes. For example, all of the features in the POLYGONS feature class are also represented in the POLYLINES feature class.  In the case of AutoCAD files, the DWG file might contain explicit ArcGIS feature classes that were created with ArcGIS for AutoCAD or from data exported from ArcGIS Desktop.  In this case feature attributes are encoded from the original GIS feature attribute data, or GIS data added from ArcGIS for AutoCAD.

Metadata about the CAD dataset, including the list of available feature classes can be obtained by calling [GetDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15344.html), which returns a [`CadDatasetDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73165.html) object.  The individual feature classes within a CAD file can be opened with the `OpenDataset` method on the `CadDataset`.
-->
[OpenDataset&lt;T&gt;](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15345.html) というジェネリックなメソッドを使うことで、特定の CAD ファイルを [`CadDataset`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73155.html) として開くことができます。_T_ は _CadDataset_ でなければなりません。もし T が他のタイプであると、InvalidOperationException がスローされます。

CAD データセットは、デフォルトでは、ジオメトリー的なタイプに基づいて、POINTS、POLYLINES、POLYGON、MULTIPATCH、ANNOTATION の各フィーチャ クラスに解釈されます。 フィーチャの属性は、選択された CAD エンティティーのプロパティから、仮想テーブルとしてメモリーに組み立てられます。 ソースジオメトリーは、複数のデフォルト フィーチャ クラスに含まれる場合があります。例えば、POLYGONS フィーチャ クラスに含まれる全てのフィーチャは、POLYLINES フィーチャ クラスにも表現されます。 AutoCAD ファイルの場合、DWG ファイルには、ArcGIS for AutoCAD で作成された、または ArcGIS Desktop からエクスポートされたデータから作成された明示的な ArcGIS フィーチャ クラスが含まれている場合があります。この場合、フィーチャ属性は、オリジナルの GIS フィーチャ属性データ、または ArcGIS for AutoCAD から追加された GIS データからエンコードされます。

利用可能なフィーチャ クラスのリストを含む CAD データセットに関するメタデータは、[GetDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15344.html) を呼び出すことで取得でき、[`CadDatasetDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73165.html) オブジェクトが返されます。CAD ファイル内の個々のフィーチャークラスは、`CadDataset` の `OpenDataset` メソッドで開くことができます。

<!--
## Working with feature data
-->
## フィーチャ データの操作

<!--
### Datasets
-->
### データセット

<!--
The [Dataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6958.html) abstract class represents any entity in ArcGIS Pro that is a meaningful and coherent collection of data. For example, [ArcGIS.Core.Data.Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) inherits from Dataset and represents a collection of data that conforms to a specified schema (for example, each row has the same fields).

The classes that represent Dataset entities and inherit from Dataset are described below.
-->
[Dataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6958.html) 抽象クラスは、ArcGIS Pro で意味のある一貫したデータの集合体であるエンティティを表します。たとえば、[ArcGIS.Core.Data.Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) はデータセットを継承し、指定されたスキーマに準拠するデータのコレクションを表します（たとえば、各行には同じフィールドがあります）。

データセット エンティティーを表し、データセットから継承するクラスを以下に説明します。

<!--
#### Table
-->
#### テーブル

<!--
[Tables](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) are a type of dataset containing zero or more rows with one or more columns (or fields). All rows in a table have the same columns and a single value (or no value) associated with each column.

In the geodatabase, attributes are managed in tables based on the following simple, yet essential, relational data concepts:

* Tables contain rows.
* All rows in a table have the same columns.
* Each column has a data type, such as integer, decimal number, character, or date.
* A series of relational functions and operators (such as SQL) is available to operate on the tables and their data elements.
-->
[Tables](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) は、1つ以上の列（またはフィールド）を持つ0個以上の行を含むデータセットのタイプです。テーブル内のすべての行には、同じ列があり、各列に1つの値（または値なし）が関連付けられています。

ジオデータベースでは、属性は、次の単純でありながら不可欠なリレーショナルデータの概念に基づいてテーブルで管理されます。

* テーブルには行が含まれています。
* テーブルのすべての行には同じ列があります。
* 各列には、整数、10進数、文字、日付などのデータ型があります。
* 一連のリレーショナル関数と演算子（SQLなど）を使用して、テーブルとそのデータ要素を操作できます。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/Table.PNG" align="center" />  


<!--
In the ArcGIS.Core.Data API, [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) objects can be obtained in the following ways:

* From the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object:
-->
ArcGIS.Core.Data API では、 [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) オブジェクトは次の方法で取得できます。

* [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトから：

```cs
Table table = geodatabase.OpenDataset<Table>("TableName");
```

<!--
In case of a Geodatabase object representing a FeatureService, the OpenDataset<T> can be called with the string representation of the ID for the table
-->
FeatureService を表す Geodatabase オブジェクトの場合、OpenDataset<T> は、テーブルの ID の文字列表現を使用して呼び出すことができます。

```cs
Table table = geodatabase.OpenDataset<Table>("2");
```

<!--
* From the [FeatureLayer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic11584.html) object:
-->
* [FeatureLayer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic11584.html) オブジェクトから：

```cs
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
  ArcGIS.Core.Data.Table table = (selectedLayer as FeatureLayer).GetTable();
}
```

<!--
* From the [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) object:
-->
* [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) オブジェクトから：

```cs
ArcGIS.Desktop.Editing.Events.RowChangedEvent.Subscribe(args =>
{
  ArcGIS.Core.Data.Row row     = args.Row;
  ArcGIS.Core.Data.Table table = row.GetTable();
}
```

<!--
#### Feature class
-->
#### フィーチャクラス

<!--
[Feature classes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) are homogeneous collections of common features, each having the same spatial representation—such as points, lines, or polygons—and a common set of attribute columns—for example, a line feature class for representing a road centerline. In ArcGIS Pro, the currently supported feature classes that are commonly used in the geodatabase are points, lines, and polygons.

In the following images, points, lines, and polygons are used to represent three datasets for the same area: park and recreation area locations as points, roads as lines, and facility sites as polygons.
-->
[フィーチャクラス](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) は、共通のフィーチャの同種のコレクションであり、それぞれが同じ空間表現（ポイント、ライン、ポリゴンなど）と、共通の属性列のセット（たとえば、道路の中心線を表すラインフィーチャクラス）を持ちます。ArcGIS Pro では、ジオデータベースで一般的に使用されている現在サポートされているフィーチャクラスは、ポイント、ライン、およびポリゴンです。

次の画像では、ポイント、ライン、およびポリゴンを使用して、同じエリアの3つのデータセットを表します。ポイントとしての公園およびレクリエーションエリアの場所、ラインとしての道路、およびポリゴンとしての施設です。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FeatureClass.png" align="center" />

<!--
In the ArcGIS.Core.Data API, the [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) class inherits from the [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) class. Obtaining [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) objects is similar to obtaining [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) objects as shown in the following examples:

* From the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object:
-->
ArcGIS.Core.Data API では、[FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) クラスは [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) クラスから継承します。[FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) オブジェクトの取得は、次の例に示すようにTable オブジェクトの取得に似ています。

 * [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトから：

```cs
FeatureClass table = geodatabase.OpenDataset<FeatureClass>("FeatureClassName");
```

<!--
In case of a Geodatabase object representing a FeatureService, the OpenDataset<T> can be called with the string representation of the ID for the feature class
-->
FeatureService を表すジオデータベースオブジェクトの場合、OpenDataset は、フィーチャクラスの ID の文字列表現を使用して呼び出すことができます。

```cs
FeatureClass featureClass = geodatabase.OpenDataset<FeatureClass>("2");
```

<!--
* From the [FeatureLayer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic11584.html) object:
-->
* [FeatureLayer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic11584.html) オブジェクトから：

```cs
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
  Table table = (selectedLayer as FeatureLayer).GetTable();
  
  if(table is FeatureClass)
  {
    FeatureClass featureClass = table as FeatureClass;
  }
}
```

<!--
* From the [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) object:
-->
* [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) オブジェクトから：

```cs
ArcGIS.Desktop.Editing.Events.RowChangedEvent.Subscribe(args =>
{
  Row row = args.Row;
  
  if(row is Feature)
  {
    FeatureClass featureClass = row.GetTable() as FeatureClass;
  }
}
```

<!--
##### Opening FeatureClass as a table
-->
##### テーブルとして FeatureClass を開く

<!--
You can open a [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) object using the following code:
-->
次のコードを使用して、[FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) オブジェクトを開くことができます。

```cs
Table table = geodatabase.OpenDataset<Table>("FeatureClassName");
```
<!--
The table is an ArcGIS.Core.Data.Table reference, but in reality, it's an ArcGIS.Core.Data.FeatureClass object. You could cast the table reference as a FeatureClass, and the cast would work as expected.
-->
テーブルは ArcGIS.Core.Data.Table 参照ですが、実際には、ArcGIS.Core.Data.FeatureClass オブジェクトです。テーブル参照を FeatureClass としてキャストすると、キャストは期待どおりに機能します。

<!--
#### Feature dataset
-->
#### フィーチャ データセット


<!--
A feature dataset is a collection of related feature classes that share a common coordinate system. Feature datasets are used spatially. Their primary purpose is to organize related feature classes into a common dataset for building a topology, a network dataset, or a terrain dataset. Rather than storing data, it acts as a container for other datasets and maintains the extent of its contained datasets and a common spatial reference.

The [ArcGIS.Core.Data.FeatureDataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7032.html) object can only be obtained from the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object.
-->

フィーチャデータセットは、共通の座標系を共有する関連するフィーチャクラスのコレクションです。フィーチャデータセットは空間的に使用されます。それらの主な目的は、トポロジ、ネットワークデータセット、またはテレイン データセットを構築するための共通のデータセットに関連するフィーチャクラスを編成することです。データを保存するのではなく、他のデータセットのコンテナとして機能し、含まれているデータセットと共通の空間参照の範囲を維持します。

[ArcGIS.Core.Data.FeatureDataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7032.html) オブジェクトは [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトからのみ取得できます。

```cs
FeatureDataset FeatureDataset = geodatabase.OpenDataset<FeatureDataset>("FeatureDatasetName");
```

<!--
#### Relationship class
-->
#### リレーションシップ クラス

<!--
A GIS integrates information about various types of geographic and non-geographic entities, many of which can be related.

* Geographic entities can relate to other geographic entities. For example, a building can be associated with a parcel.
* Geographic entities can relate to non-geographic entities. For example, a parcel of land can be associated with an owner.
* Non-geographic entities can relate to other non-geographic entities. For example, a parcel owner can be assigned a tax code.

Relationship classes in the geodatabase manage the associations between objects in one dataset (feature class or table) and objects in another. Objects at either end of the relationship can be features with geometry or records in a table.

Relationship classes help validate, and in some cases ensure, referential integrity. For example, the deletion or modification of one feature could delete or alter a related feature. Furthermore, a relationship class is stored in the geodatabase, which makes it accessible to anyone who uses the geodatabase. Relationship classes support the following cardinalities:

* One-to-one
* One-to-many 
* Many-to-many

Note: Many-to-many relationship classes are considered attributed relationship classes. They can still be opened as relationship classes, but they can also be opened as [attributed relationship classes](#attributed-relationship-classes).
-->
GIS は、さまざまなタイプの地理的および非地理的エンティティーに関する情報を統合します。これらのエンティティーの多くは関連している可能性があります。

* 地理的エンティティーは、他の地理的エンティティーに関連付けることができます。たとえば、建物を区画に関連付けることができます。
* 地理的エンティティーは、非地理的エンティティーに関連付けることができます。たとえば、土地の区画を所有者に関連付けることができます。
* 非地理的エンティティーは、他の非地理的エンティティーに関連付けることができます。たとえば、区画の所有者に税コードを割り当てることができます。

ジオデータベースのリレーションシップクラスは、あるデータセットのオブジェクト（フィーチャクラスまたはテーブル）と別のデータセットのオブジェクト間の関連付けを管理します。リレーションシップの両端にあるオブジェクトは、テーブル内のジオメトリーまたはレコードを持つフィーチャにすることができます。

リレーションシップクラスは、参照整合性を検証し、場合によっては保証するのに役立ちます。たとえば、1つのフィーチャを削除または変更すると、関連するフィーチャが削除または変更される可能性があります。さらに、リレーションシップクラスはジオデータベースに格納されているため、ジオデータベースを使用するすべてのユーザーがアクセスできます。リレーションシップクラスは、次のカーディナリティーをサポートします。

* 1 対 1
* 1 対多
* 多対多

注：多対多のリレーションシップクラスは、属性付きのリレーションシップクラスと見なされます。これらは引き続きリレーションシップクラスとして開くことができますが、[属性付きのリレーションシップクラス](#属性付きのリレーションシップクラス) として開くこともできます。

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/RelationshipClass.png" align="center" />

<!--
The [ArcGIS.Core.Data.RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) object can be obtained from the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object. If the name of the relationship class is known, it can be opened using the `Geodatabase.OpenDataset<RelationshipClass>` method:
-->
[ArcGIS.Core.Data.RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) オブジェクトは、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトから取得できます。リレーションシップクラスの名前がわかっている場合は、`Geodatabase.OpenDataset<RelationshipClass>` メソッドを使用して開くことができます。

```cs
RelationshipClass relationshipClass = geodatabase.OpenDataset<RelationshipClass>("RelClassName");
```

<!--
Alternatively, you can fetch all of the relationship classes between two tables or feature classes by using the [OpenRelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75085.html) method. The first parameter is the origin table name or object and the second parameter is the destination table name or object. The return value is an IReadOnlyList of `RelationshipClass` objects, because there could be more than one relationship between the specified tables. Note that the order of the parameters makes a difference as to what relationship classes are returned.
-->
または、[OpenRelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75085.html) メソッドを使用して、2つのテーブルまたはフィーチャクラス間のすべてのリレーションシップクラスをフェッチすることもできます。最初のパラメーターは関連元テーブル名またはオブジェクトであり、2番目のパラメーターは関連先テーブル名またはオブジェクトです。指定されたテーブル間に複数の関係が存在する可能性があるため、戻り値は`RelationshipClass` オブジェクトの IReadOnlyList です。パラメータの順序によって、返されるリレーションシップクラスが異なることに注意してください。

```cs
IReadOnlyList<RelationshipClass> relationshipClasses = geodatabase.OpenRelationshipClasses("SourceTableName", "DestinationTableName");
IReadOnlyList<RelationshipClass> relationshipClassesAlternate= geodatabase.OpenRelationshipClasses(sourceTableObject, destinationTableObject);
```

<!--
If using a feature service geodatabase, the table names should be layer ID strings or the names of the feature classes as they are exposed via the feature service.
-->
フィーチャサービス ジオデータベースを使用する場合、テーブル名は、レイヤ ID 文字列、またはフィーチャサービスを介して公開されるフィーチャクラスの名前である必要があります。

```cs
IReadOnlyList<RelationshipClass> srcToDestRelClasses = geodatabase.OpenRelationshipClasses("0", "2"));
IReadOnlyList<RelationshipClass> srcToDestRelClassesAlternate = geodatabase.OpenRelationshipClasses("L3States", "L2Counties");
```

<!--
For more information on working with relationship classes, see [Working with relationship classes](#working-with-relationship-classes).
-->
リレーションシップクラスの操作の詳細については、 [Working with relationship classes](#リレーションシップクラスの操作) を参照してください。

<!--
#### Attributed relationship classes
-->
#### 属性付きのリレーションシップ クラス

<!--
Any relationship class—whether simple or composite and of any particular cardinality—can have attributes. Relationship classes with attributes are stored in a table in the database. This table contains at least the foreign key to the origin feature class or table and the foreign key to the destination feature class or table.

An attributed relationship can also contain other attributes. For example, if you consider an attributed relationship class that relates a feature class that stores water laterals and a feature class that stores hydrants, water lateral objects have their own attributes, and hydrant objects have their own attributes. The relationship class describes which water laterals feed which hydrants. Because you want to store some kind of information about that relationship—such as the type of riser connecting the two—you can store this information as attributes in the relationship class.

In the ArcGIS.Core.Data API, the [AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) class inherits from RelationshipClass. All [RelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) that have an intermediate table are treated as attributed relationship classes, regardless of whether or not user-defined attributes exist. 

The [ArcGIS.Core.Data.AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) object can be obtained from the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object. If the name of the attributed relationship class is known, it can be opened using the `Geodatabase.OpenDataset<AttributedRelationshipClass>` method:
-->
シンプルまたはコンポジットで、特定のカーディナリティーのリレーションシップクラスは、属性を持つことができます。属性を持つリレーションシップクラスは、データベースのテーブルに格納されます。このテーブルには、少なくとも関連元フィーチャクラスまたはテーブルへの外部キーと、関連先フィーチャクラスまたはテーブルへの外部キーが含まれています。

属性付きのリレーションシップには、他の属性を含めることもできます。たとえば、給水管を格納するフィーチャクラスと消火栓を格納するフィーチャクラスを関連付ける属性付きリレーションシップクラスを検討する場合、給水管オブジェクトには独自の属性があり、消火栓オブジェクトには独自の属性があります。リレーションシップクラスは、どの給水管がどの消火栓に給水するかを示します。2つを接続するライザーのタイプなど、そのリレーションシップに関するある種の情報を格納する必要があるため、この情報を属性としてリレーションシップクラスに格納できます。

ArcGIS.Core.Data API では、 [AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) クラスはRelationshipClass から継承します。中間テーブルを持つすべての[RelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) は、ユーザー定義の属性が存在するかどうかに関係なく、属性付きのリレーションシップクラスとして扱われます。

[ArcGIS.Core.Data.AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) オブジェクトは、 [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトから取得できます。属性付きのリレーションシップクラスの名前がわかっている場合は、`Geodatabase.OpenDataset <AttributedRelationshipClass>` メソッドを使用して開くことができます。

```cs
AttributedRelationshipClass attrRelationshipClass = geodatabase.OpenDataset<AttributedRelationshipClass>("AttrRelClassName");
```

<!--
Alternatively, you can fetch all of the relationship classes between two tables or feature classes by using the [OpenRelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75085.html)  method. The first parameter is the origin table name or object and the second parameter is the destination table name or object. The return value is an IReadOnlyList of Relationship class objects, because there could be more than one relationship between the specified tables. Note that the order of the parameters makes a difference as to what relationship classes are returned.
-->
または、[OpenRelationshipClasses](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75085.html) メソッドを使用して、2つのテーブルまたはフィーチャクラス間のすべてのリレーションシップクラスをフェッチすることもできます。最初のパラメーターは関連元テーブル名またはオブジェクトであり、2番目のパラメーターは関連先テーブル名またはオブジェクトです。指定されたテーブル間に複数の関係が存在する可能性があるため、戻り値はRelationship クラスオブジェクトの IReadOnlyList です。パラメーターの順序によって、返されるリレーションシップクラスが異なることに注意してください。

```cs
IReadOnlyList<RelationshipClass> relationshipClasses = geodatabase.OpenRelationshipClasses("SourceTableName", "DestinationTableName");
IReadOnlyList<RelationshipClass> relationshipClassesAlternate= geodatabase.OpenRelationshipClasses(sourceTableObject, destinationTableObject);
```

<!--
If using a feature service geodatabase, the table names should be layer ID strings or the names of the feature classes as they are exposed via the feature service.
-->
フィーチャサービス ジオデータベースを使用する場合、テーブル名は、レイヤー ID 文字列、またはフィーチャサービスを介して公開されるフィーチャクラスの名前である必要があります。

```cs
IReadOnlyList<RelationshipClass> srcToDestRelClasses = geodatabase.OpenRelationshipClasses("0", "2"));
IReadOnlyList<RelationshipClass> srcToDestRelClassesAlternate = geodatabase.OpenRelationshipClasses("L3States", "L2Counties");
```

<!--
For more information on working with relationship classes, see [Working with relationship classes](#working-with-relationship-classes).
-->
リレーションシップクラスの操作の詳細については、[リレーションシップクラスの操作](#リレーションシップクラスの操作) を参照してください。

<!--
#### Realtime dataset
-->
#### リアルタイム データセット

<!--
Realtime dataset and feature class are covered in [ProConcepts Stream Layers](ProConcepts-Stream-Layers)
-->
リアルタイム データセットとフィーチャクラスは、[ProConcepts Stream Layers](ProConcepts-Stream-Layers) でカバーされています

<!--
### Definitions
-->
### Definition

<!--
[Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) is a concept that represents the metadata about the dataset. While the dataset provides a way to access the data that it encapsulates, the definition describes the dataset's schema, unique properties associated with it, and so on.

>Note: Definition is an abstraction that is conceptually equivalent to DataElement in the ArcObjects API.

It should be noted that all the classes that inherit from the [ArcGIS.Core.Data.Dataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6958.html) abstract class have methods, which are unique behaviors expected from that dataset. However, all the metadata must be accessed via the Definition abstract class.

One of the reasons for separating the metadata into a Definition is that opening a [Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) is a lightweight operation when compared to opening a dataset. For example, if you only need information regarding Polyline FeatureClasses, getting and filtering definitions is more efficient than opening all the FeatureClasses to do the same.

The classes that inherit from the Definition abstract class are as follows:

* [TableDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7722.html)—Metadata for an ArcGIS.Core.Data.Table dataset. Some major objects accessible from TableDefinition are Fields, Subtypes, Indexes, names of the ObjectIDField, SubtypeField, GlobalIDField, and so on.
* [FeatureClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html)—Inherits from TableDefinition and has additional access to metadata specific to FeatureClasses, especially methods to access ShapeField, ShapeType, SpatialReference, Area, Length, and so on.
* [FeatureDatasetDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7041.html)—Metadata that provides access to the SpatialReference and Extent of the FeatureDataset.
* [RelationshipClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7576.html)—Metadata for an ArcGIS.Core.Data.RelationshipClass providing access to information such as the cardinality, origin and destination datasets, Origin Foreign Key field, if it's composite, and if it represents the RelationshipClass relating the dataset and its Attachment Table.
* [AttributedRelationshipClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6875.html)—Inherits from RelationshipClassDefinition and provides additional access to the Destination Foreign Key field,  fields representing the Attribute column names, and so on.
* [UnknownDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7751.html)—Represents an attempt to access a definition of a dataset that is not yet supported by the API. This includes geometric networks, cadastral fabrics, and topologies.

The two options for accessing [Definitions](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) are as follows:

* Opening a [Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) from a [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html)—Typically this is used when it is not anticipated that the dataset will be opened.
-->
[Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) は、データセットに関するメタデータを表す概念です。データセットは、カプセル化するデータにアクセスする方法を提供しますが、Definition には、データセットのスキーマ、それに関連付けられた一意のプロパティなどが記述されます。

注：定義は、ArcObjects API の DataElement と概念的に同等の抽象化です。

[ArcGIS.Core.Data.Dataset](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6958.html) 抽象クラスから継承するすべてのクラスには、そのデータセットから期待される固有の動作であるメソッドがあることに注意してください。ただし、すべてのメタデータには、Definition 抽象クラスを介してアクセスする必要があります。

メタデータを Definition に分離する理由の1つは、データセットを開く場合と比較して、[Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) を開くことが軽量な操作であるためです。たとえば、Polyline FeatureClass に関する情報のみが必要な場合は、すべての FeatureClass を開いて同じことを行うよりも、Definition の取得とフィルタリングの方が効率的です。

Definition 抽象クラスから継承するクラスは次のとおりです。

* [TableDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7722.html) - ArcGIS.Core.Data.Table データセットのメタデータ。TableDefinition からアクセスできる主要なオブジェクトには、フィールド、サブタイプ、インデックス、ObjectIDField、SubtypeField、GlobalIDField などの名前があります。
* [FeatureClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) - TableDefinition から継承し、FeatureClass に固有のメタデータ、特に ShapeField、ShapeType、SpatialReference、Area、Length などにアクセスするためのメソッドへの追加アクセスがあります。
* [FeatureDatasetDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7041.html) — FeatureDataset  のSpatialReference およびExtent へのアクセスを提供するメタデータ。
* [RelationshipClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7576.html) - ArcGIS.Core.Data.RelationshipClass の メタデータで、カーディナリティー、関連元と関連先のデータセット、関連元の外部キーフィールド、それがコンポジットかどうか、データセットとそのアタッチメント テーブルを関連付ける RelationshipClass を表しているかどうかなどの情報にアクセスできます。
* [AttributedRelationshipClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6875.html) - RelationshipClassDefinition から継承し、関連先の外部キーフィールド、属性列名を表すフィールドなどへの追加アクセスを提供します。
* [UnknownDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7751.html) - API でまだサポートされていないデータセットの Definition にアクセスしようとしていることを表します。これには、ジオメトリックネットワーク、パーセルファブリック、およびトポロジが含まれます。

[Definitions](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) にアクセスするための2つのオプションは次のとおりです。


* [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) から [Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) を開く - 一般的には、データセットが開かれることが予想されない場合に使用されます。

```cs
FeatureDatasetDefinition definition = geodatabase.GetDefinition<FeatureDatasetDefinition>("FeatureDatasetName");
```

<!--
* Opening the [Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) from the dataset—This is used when the dataset is already open and the reference is accessible.
-->
* データセットから [Definition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6975.html) を開く - これは、データセットがすでに開かれており、参照にアクセスできる場合に使用されます。

```cs
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
  using (Table table = (selectedLayer as FeatureLayer).GetTable())
  {
    TableDefinition definition = table.GetDefinition();
  }
}
```


<!--
### Fields
-->
### フィールド

<!--
Tables, feature classes, and attributed relationship classes are composed of fields, which are synonymous with columns. The fields represent the schema of the corresponding dataset.

In ArcGIS.Core.Data, the fields are always returned as a read-only list of [ArcGIS.Core.Data.Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) objects accessible by calling GetFields() on the following objects:
-->
テーブル、フィーチャクラス、および属性付きのリレーションシップクラスは、列と同義のフィールドで構成されます。フィールドは、対応するデータセットのスキーマを表します。

ArcGIS.Core.Data では、フィールドは常に、以下のオブジェクトの GetFields() を呼び出すことでアクセス可能な  [ArcGIS.Core.Data.Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) オブジェクトの読み取り専用のリストとして返されます。

* [TableDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7722.html)
* [FeatureClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html)
* [AttributedRelationshipClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html)
* [RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html)
* [RowBuffer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7611.html)
* [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html)
* [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html)
* [AttributedRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6849.html)

<!--
For the same dataset, the collection of fields obtained at the same time from the following sets of objects should be equivalent:

* TableDefinition, RowCursor, RowBuffer, and Row
* FeatureClassDefinition, RowCursor, RowBuffer, and Feature
* AttributedRelationshipClassDefinition and AttributedRelationship

After obtaining the read-only collection, you can use [LINQ](https://msdn.microsoft.com/en-us/library/bb397926.aspx) to filter the list as shown below:
-->
同じデータセットの場合、次のオブジェクトのセットから同時に取得されるフィールドのコレクションは同等である必要があります。

* TableDefinition、RowCursor、RowBuffer、Row
* FeatureClassDefinition、RowCursor、RowBuffer、Feature
* AttributedRelationshipClassDefinition、AttributedRelationship

読み取り専用コレクションを取得した後、[LINQ](https://msdn.microsoft.com/en-us/library/bb397926.aspx) を使用して、以下に示すようにリストをフィルター処理できます。

```cs
using (Geodatabase geodatabase = new Geodatabase(new FileGeodatabaseConnectionPath(new Uri("path\\to\\gdb"))))
using (FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.FacilitySite"))
{
  FeatureClassDefinition facilitySiteDefinition = enterpriseFeatureClass.GetDefinition();
  IReadOnlyList<Field> fields = facilitySiteDefinition.GetFields();

  IEnumerable<Field> dateFields = fields.Where(field => field.FieldType == FieldType.Date);
}
```

<!--
#### 64-bit ObjectId and BigInteger
-->
#### 64 ビット ObjectId と BigInteger

<!--
Starting at 3.2, support was added for 64-bit field types: 64-bit ObjectID (OID) and BigInteger. The 64-bit `OID` and `BigInteger` (64-bit integer) fields allow developers to represent larger integer values.

>These 64-bit field types are based on IEEE 754 specifications; the standard allocates 1 bit for the sign, 11 for the exponent, and 52 for the significand. Therefore, the maximum possible integer value to write in a geodatabase's 64-bit data field is `9007199254740991` or `(2^53)-1`, but they can read values up to `18446744073709552000` or `(2^64)`.
-->
3.2から、64ビット フィールド型のサポートが追加されました：64 ビットの ObjectID (OID) と BigInteger です。64ビットの `OID` と `BigInteger` (64ビットの整数) フィールドにより、開発者はより大きな整数値を表現することができます。

>この規格では、符号に1ビット、指数に11ビット、仮数に52ビットが割り当てられています。したがって、ジオデータベースの64ビット データ フィールドに書き込める整数の最大値は `9007199254740991` または `(2^53)-1` ですが、`18446744073709552000` または `(2^64)` までの値を読み込むことができます。

```C#
// Creating a 64-bit Object ID
FieldDescription oidFieldDescription_64 = new FieldDescription("ObjectID", FieldType.OID) 
{
  Length = 8
};

// Creating a  64-bit  integer
FieldDescription bigIntegerFieldDescription = new FieldDescription("BigInt", FieldType.BigInteger);

```
<!--
> The 32-bit ObjectID has a length of 4 bytes, and the 64-bit ObjectID has a length of 8 bytes.
-->
> 32ビットの ObjectID の長さは 4 バイト、64 ビットの ObjectID の長さは8バイトです。


<!--
#### DateOnly and TimeOnly
-->
#### DateOnly と TimeOnly

<!--
The Pro SDK also supports `DateOnly` and `TimeOnly` fields to represent a specific date or time of day, respectively.  

The `DateOnly` field represents a particular date without time. This field is ideal for storing specific dates where we are not interested in the time of the event, such as date of birth.

The `TimeOnly` field represents a time without a date. This field is ideal for storing events where storing a date is irreverent, as it occurs every day.
-->
Pro SDKは、特定の日付や時刻を表す `DateOnly` フィールドと `TimeOnly` フィールドもサポートしています。 

`DateOnly` フィールドは時刻を含まない特定の日付を表します。このフィールドは生年月日など、時刻に関係がない特定の日付を保存するのに適しています。

`TimeOnly` フィールドは日付のない時刻を表します。このフィールドは毎日発生するような、日付を保存することが不適切なイベントの保存に最適です。

```C# 
//Creating fields
// 9/28/2014 (DateOnly)
FieldDescription earthquakeDateOnlyFieldDescription = new FieldDescription("Earthquake_DateOnly", FieldType.DateOnly);

// 1:16:42 AM (TimeOnly)
FieldDescription earthquakeTimeOnlyFieldDescription = new FieldDescription("Earthquake_TimeOnly", FieldType.TimeOnly);

// Creating a row buffer
rowBuffer["Earthquake_DateOnly"] = new DateOnly(2014, 9, 28);
rowBuffer["Earthquake_TimeOnly"] = new TimeOnly(1, 16, 42);
```

<!--
> Note: Oracle Enterprise Geodatabases don't support `DateOnly` and `TimeOnly` fields.
-->
> 注: Oracle Enterprise Geodatabase は、`DateOnly` フィールドと `TimeOnly` フィールドをサポートしていません。

<!--
#### TimestampOffset 
-->
#### TimestampOffset
<!--
The TimeStampOffset field represents a Coordinated Universal Time (UTC) date and time value, with an offset value indicating the difference between the local time and UTC. 
-->
TimeStampOffset フィールドは、協定世界時（UTC）の日付と時刻の値を表し、オフセット値は現地時間と UTC の差を示します。

```C#
// Creating a time stamp offset field
// 9/28/2014 1:16:42.000 AM -09:00 
FieldDescription earthquakeTimestampOffsetFieldDescription = new FieldDescription("Earthquake_TimestampOffset_Local", FieldType.TimestampOffset);

// creating a row buffer 
rowBuffer["Earthquake_TimestampOffset_Local"] = new DateTimeOffset(2014, 9, 28, 1, 16, 42, 0, TimeSpan.FromHours(-9));
```

<!--
Diagram of the date and time data type components.
-->
日付と時刻のデータ型コンポーネントの図。
![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/DateTimeDataType.png "Date and time data type components")

<!--
> Note: Postgres Enterprise Geodatabases don't support `TimestampOffset` field.

See [ArcGIS data types](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/arcgis-field-data-types.htm) for a complete list and additional details about each data type that can be applied to a field using the Pro SDK.
-->
> 注: Postgres Enterprise Geodatabase は `TimestampOffset` フィールドをサポートしていません。

完全なリストと追加の詳細については、[ArcGIS データ タイプ](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/arcgis-field-data-types.htm) をご参照ください。Pro SDK を使用してフィールドに適用できる各データ型について説明しています。

<!--
### Precision and Scale
-->
### Precision と Scale
<!--
The precision property of a field represents the maximum number of a digits in a number. Scale represents the number of digits to the right of the decimal point in a number. For example, the number 4703338.13 has a scale of 2 and a precision of 9.
-->
フィールドの精度プロパティは、数値の最大桁数を表します。スケールは、数値の小数点以下の桁数を表します。例えば、4703338.13 という数値のスケールは 2 で、精度は 9 です。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/PrecisionAndScale.png "Precision and scale properties of a numeric data type")

```C#
 FieldDescription fieldDescription = new FieldDescription("LandArea", FieldType.Double)
 {
    Precision = 9,
    Scale = 2
 };
```
<!--
> File and mobile geodatabases do not support precision or scale values. If you provide a value for precision or scale, it will be ignored.

For date fields, precision refers to their capacity to record millisecond values. A standard date field, [FieldType.Date](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6820.html), with precision value of 1 can store time to the millisecond.
-->
> ファイルおよびモバイル ジオデータベースは精度やスケールの値をサポートしていません。精度やスケールの値を指定しても無視されます。

日付フィールドの場合、精度はミリ秒単位の値を記録する機能を指します。標準的な日付フィールドである[FieldType.Date](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6820.html)の精度値は1であり、ミリ秒単位の時間を記録することができます。


```C#
//Precision applies to the Date field type
FieldDescription highPrecisionDate = new FieldDescription("EarthQuake_Time", FieldType.Date);
highPrecisionDate.Precision = 1;
highPrecisionDate.SetDefaultValue(new DateTime(2023,07,14,14,54,03,105));
```

<!--
### Domains
-->
### ドメイン

<!--
In a geodatabase, you can use rules to enforce different types of constraints on the tables and feature classes. These include rules on attributes and rules on relationships. Rules on attributes are the most common, and they're created using domains. Domains are used to specify permissible values that can be assigned to a field. 

The following are the different types of domains in a geodatabase:
* Coded value—Specifies a list of valid values, each with a string representation.
* Range domains—Specifies a range of valid values through minimum and maximum numeric values.

In the ArcGIS.Core.Data API, a [ArcGIS.Core.Data.Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) is a first-class entity modeled as an abstract class. There are two classes, [RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html) and [CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html), that inherit from the [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) abstract class. The [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) provides access to the Name, FieldType, and Description of the [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html). [RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html) provides additional access to the Min and Max values. The [CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html) provides access to the code-value pairs returned as a C# Generic Sorted List of &lt;object,string&gt; where the key is the code.

Domains can be accessed in two ways.  If a Domain is accessed on the [Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) object's [GetDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7072.html) method. It returns a Domain reference, which has to be safely cast based on the underlying [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) type: [CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html) or [RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html). The [GetDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7072.html) method has an optional Subtype parameter. This can be used to obtain the domain assigned for the field corresponding to that subtype value represented by the Subtype object passed in as the argument. If there is no domain assigned for the specified subtype, a null value is returned. If there is no subtype passed in, the domain returned is the default domain for the field. If no domain is assigned to a field, a null value is returned.

Another way to access Domains is via the Geodatabase object's [GetDomains](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15002.html) method.  Calling this method will return a read-only list of _Domain_ instances whose derived types are _CodedValueDomain_ and _RangeDomain_.
-->
ジオデータベースでは、ルールを使用して、テーブルやフィーチャクラスにさまざまな種類の制約を課すことができます。これには、属性に関するルールとリレーションシップに関するルールがあります。属性に関するルールは最も一般的なもので、ドメインを使用して作成されます。ドメインは、フィールドに割り当てることのできる許容値を指定するために使用されます。

ジオデータベースのドメインには、次のような種類があります。

* コード化された値 - 有効な値のリストを指定し、それぞれを文字列で表現します。
* 範囲ドメイン - 有効な値の範囲を最小値と最大値の数値で指定します。

ArcGIS.Core.Data API では、[ArcGIS.Core.Data.Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) は抽象クラスとしてモデル化されたファーストクラスのエンティティーです。抽象クラスである [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) を継承するクラスとして、[RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html) と [CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html) があります。[Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html)は、[Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) のName、FieldType、Description へのアクセスを提供します。[RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html) では、さらに Min と Max の値へのアクセスが可能です。[CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html) は、コードをキーとする <object,string> の C# Generic Sorted List として返されるコードと値のペアへのアクセスを提供します。

ドメインには2つの方法でアクセスできます。ドメインにアクセスするには、 [Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) オブジェクトの [GetDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7072.html) メソッドを使用します。これはドメインの参照を返すもので、ベースとなる [Domain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6990.html) のタイプ（[CodedValueDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6886.html) または [RangeDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7551.html)）に応じて安全にキャストする必要があります。[GetDomain](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7072.html) メソッドには、オプションで Subtype パラメーターがあります。これは、引数として渡された Subtype オブジェクトで表されるサブタイプの値に対応するフィールドに割り当てられたドメインを取得するために使用できます。指定されたサブタイプに割り当てられたドメインがない場合は、NULL 値が返されます。サブタイプが指定されていない場合は、フィールドのデフォルトのドメインが返されます。フィールドにドメインが割り当てられていない場合は、NULL 値が返されます。

ドメインにアクセスするもう 1 つの方法は、Geodatabase オブジェクトの [GetDomains](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic15002.html) メソッドを使用することです。このメソッドを呼び出すと、派生タイプが _CodedValueDomain_ および _RangeDomain_ である _Domain_ インスタンスの読み取り専用リストが返されます。

```cs
using (Geodatabase geodatabase = new Geodatabase(new FileGeodatabaseConnectionPath(new Uri("path\\to\\gdb"))))
using (FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.FacilitySite"))
{
  FeatureClassDefinition facilitySiteDefinition = enterpriseFeatureClass.GetDefinition();
  IReadOnlyList<Field> fields = facilitySiteDefinition.GetFields();

  Field doubleField = fields.First(field => field.FieldType == FieldType.Double);

  Domain domain = doubleField.GetDomain();

  if (domain is RangeDomain)
  {
    RangeDomain rangeDomain = domain as RangeDomain;
    // The reason we can directly call convert to double because the domain was obtained from a double Field.
    double minValue = Convert.ToDouble(rangeDomain.GetMinValue());
    double maxValue = Convert.ToDouble(rangeDomain.GetMaxValue());
  }

  if (domain is CodedValueDomain)
  {
    CodedValueDomain codedValueDomain = domain as CodedValueDomain;
    SortedList<object, string> codedValuePairs = codedValueDomain.GetCodedValuePairs();
    IEnumerable<KeyValuePair<object, string>> filteredPairs = codedValuePairs.Where(pair => Convert.ToDouble(pair.Key) > 20.0d);
    double code = Convert.ToDouble(codedValueDomain.GetCodedValue("sampleValue"));
    string value = codedValueDomain.GetName(21.45d);
  }
}
```

<!--
### Subtypes
-->
### サブタイプ

<!--
[Subtypes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) are a way to partition objects in a single table into groups with similar rules and behavior. Although subtypes share a common set of fields, each group can have its own attribute and relationship rules, as well as different default values at creation time. An example of this is parcels of land that are often divided into residential, commercial, and industrial subtypes. Subtypes are defined for a single table or feature class and cannot be shared.

Subtypes for the table or feature class can be obtained via [TableDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7722.html) and [FeatureClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html). Using the [GetSubtypes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7740.html) method returns a read-only list of [subtype](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) objects. Each [subtype](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) object provides access to the subtype code and the subtype name.
-->
[Subtypes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) は、単一のテーブル内のオブジェクトを、同様のルールと動作を持つグループに分割する方法です。サブタイプは共通のフィールドセットを共有しますが、各グループは独自の属性とリレーションシップルール、および作成時の異なるデフォルト値を持つことができます。この例は、住宅、商業、および工業用のサブタイプに分割されることが多い土地区画です。サブタイプは単一のテーブルまたはフィーチャクラスに対して定義されており、共有することはできません。

テーブルまたはフィーチャクラスのサブタイプは、[TableDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7722.html) および [FeatureClassDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) を介して取得できます。[GetSubtypes](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7740.html) メソッドを使用すると、[subtype](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) オブジェクトの読み取り専用リストが返されます。各 [subtype](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7695.html) オブジェクトは、サブタイプコードとサブタイプ名へのアクセスを提供します。

```cs
using (Geodatabase geodatabase = new Geodatabase(new FileGeodatabaseConnectionPath(new Uri("path\\to\\gdb"))))
using (FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("Fittings"))
{
  FeatureClassDefinition featureClassDefinition = enterpriseFeatureClass.GetDefinition();
  Subtype bendSubtype = featureClassDefinition.GetSubtypes().First(subtype => subtype.GetName().Equals("BEND"));
  Subtype sleeveSubtype = featureClassDefinition.GetSubtypes().First(subtype => subtype.GetName().Equals("SLEEVE"));

  IReadOnlyList<Field> listOfFields = featureClassDefinition.GetFields();
  int typeCodeDescFieldIndex        = featureClassDefinition.FindField("TYPE_CODE_DESC");
  
  Domain domainForBend      = listOfFields[typeCodeDescFieldIndex].GetDomain(bendSubtype);
  string bendDomainName     = domainForBend.GetName();
  Domain domainForSleeve    = listOfFields[typeCodeDescFieldIndex].GetDomain(sleeveSubtype);
  string sleeveDomainName   = domainForSleeve.GetName();
  Domain domainForNoSubtype = listOfFields[typeCodeDescFieldIndex].GetDomain();
  string masterDomainName   = domainForNoSubtype.GetName();
}
```

<!--
### Querying data
-->
### データのクエリー

<!--
The following are the two ways to query data using this API:

* Selection—Access either the entire list of object IDs or the list object IDs for [rows](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html)/[features](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) matching a criteria. Selection is typically used for obtaining object IDs that satisfy a criteria so that you can, for example, highlight the features on the map. The advantage of using selection is that it's a lightweight operation compared to getting the entire row. Selection is also helpful for combining multiple disparate selections from the same Table/FeatureClass into a single selection.
* Search—Used to access not only the object ID, but also values for all or a subset of fields on the Table/FeatureClass. Search is also required when any editing of data has to be performed.
-->
この API を使用してデータをクエリする2つの方法は次のとおりです。

 * 選択 - オブジェクト ID のリスト全体、または条件に一致する [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) / [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) のオブジェクト ID のリストのいずれかにアクセスします。選択は通常、基準を満たすオブジェクト ID を取得するために使用されます。これにより、たとえば、マップ上のフィーチャを強調表示できます。選択を使用する利点は、行全体を取得する場合に比べて操作が軽量であるということです。選択は、同じTable/FeatureClass からの複数の異なる選択を1つの選択に結合する場合にも役立ちます。
 * 検索 - オブジェクト ID だけでなく、Table/FeatureClass のすべてまたはサブセットのフィールドの値にもアクセスするために使用されます。データの編集を行う必要がある場合にも検索が必要です。

#### QueryFilter

<!--
A query filter is used to restrict the records retrieved from the database during a query (with the QueryFilter.WhereClause property), specify which fields of the query result are populated (with the QueryFilter.SubFields property), order the returned result in a certain order (with the QueryFilter.PostfixClause property), and possibly get only unique/distinct results (using the QueryFilter.PrefixClause property).
Query filters are used to create cursors and selections and are common throughout the Geodatabase API.

[ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) represents the class for creating a query filter. It is one of the very few objects in the ArcGIS.Core.Data API that is thread-agnostic (that is, you can create a [QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) on a non-MCT thread).
-->
クエリーフィルターは、クエリー中にデータベースから取得されるレコードを制限し（QueryFilter.WhereClause プロパティを使用）、クエリー結果のどのフィールドにデータを入力するかを指定し（QueryFilter.SubFields プロパティを使用）、返された結果を特定の順序で並べ替えるために使用されます。（QueryFilter.PostfixClause プロパティを使用して）順序付けし、場合によっては（QueryFilter.PrefixClause プロパティを使用して）一意の/異なる結果のみを取得します。クエリー フィルターはカーソルと選択範囲を作成するために使用され、Geodatabase API 全体で共通です。

[ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) は、クエリー フィルターを作成するためのクラスを表します。これは、ArcGIS.Core.Data API でスレッドに依存しない数少ないオブジェクトの 1 つです（つまり、MCT 以外のスレッドで [QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) を作成できます）。

```cs
QueryFilter queryFilter = new QueryFilter();

string whereClause = "OWNER_NAME = 'ADA IAN'";
queryFilter.WhereClause = whereClause;

string prefixClause = "DISTINCT";
queryFilter.PrefixClause = prefixClause;

string postfixClause = "ORDER BY OWNER_NAME";
queryFilter.PostfixClause = postfixClause;

string subFields = "OBJECTID, OWNER_NAME";
queryFilter.SubFields = subFields;
```

<!--
(Note that using keywords such as `Distinct` in prefix and postifx clauses only work on databases that support these keywords.)

[ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) inherits from [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) and has additional properties to specify the filter geometry and spatial relationship type (using the [ArcGIS.Core.Data.SpatialRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6828.html) enum) to use for the filter geometry to filter the results.
-->
（prefix 句や postfix 句などの `Distinct` キーワードの使用は、これらのキーワードをサポートするデータベースでのみ機能することに注意してください。）

[ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) は、[ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) を継承し、結果をフィルタリングするためのフィルター ジオメトリーと、フィルター ジオメトリーに使用する空間関係タイプ（[ArcGIS.Core.Data.SpatialRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6828.html) 列挙型を使用）を指定するためのプロパティが追加されています。

```cs
MapPoint minPoint = new MapPointBuilder(-123, 41).ToGeometry();
MapPoint maxPoint = new MapPointBuilder(-121, 43).ToGeometry();

SpatialQueryFilter spatialFilter = new SpatialQueryFilter
{
  WhereClause         = "OWNER_NAME = 'ADA IAN'",
  FilterGeometry      = new EnvelopeBuilder(minPoint, maxPoint).ToGeometry(),
  SpatialRelationship = SpatialRelationship.Intersects,
};
```

<!--
##### Where clause
-->
##### Where 句


<!--
A Where clause is a component of a Structured Query Language (SQL) statement that defines attribute constraints on a query. Where clauses are used as properties by QueryFilter and SpatialQueryFilter. Where clauses can consist of one-to-many expressions, linked by logical connectors (AND and OR). The following is the valid format for a Where clause expression:

operand1 predicate operand2

Operands can consist of a field name from a table, a numeric constant, a character string, a simple arithmetic expression, a function call, or a subquery.
-->
Where 句は、Structured Query Language (SQL) ステートメントのコンポーネントで、クエリーの属性制約を定義します。QueryFilter と SpatialQueryFilter では、Where 句がプロパティとして使用されます。Where 句は、論理結合子（AND および OR）で結ばれた 1 対多の式で構成できます。以下は、Where 条件式の有効なフォーマットです。

オペランド 1 述語 オペランド 2

オペランドは、テーブルからのフィールド名、数値定数、文字列、単純な算術式、関数呼び出し、またはサブクエリーで構成されます。
<!--
| Predicate | Meaning | Example |
| ---| --- | --- |
| = | Is equal to | TYPE = 3 |
| <> | Is not equal to | PROVINCE <> 'NS' |
| >= | Is greater than or equal to | POPULATION >= 10000 |
| <= | Is less than or equal to | AVG_TEMP <= 25 |
| > | Is greater than | HEIGHT > 10 |
| < | Is less than | SPD_LIMIT < 65 |
| [NOT] BETWEEN | Is between a minimum and maximum value | DIAMETER BETWEEN 5 AND 10 |
| [NOT] IN | Is in a list or the results of a subquery | TYPE IN ('City', 'Town') |
| [NOT] EXISTS | Checks a subquery for results | EXISTS (SELECT * FROM PARCELS WHERE TYPE='RES') |
| [NOT] LIKE | Matches a string pattern | CITY_NAME LIKE 'Montr_al' |
| IS [NOT] NULL | Is value NULL | WEBSITE IS NULL |

-->
| 述語 | 意味 | 例 |
| ---| --- | --- |
| = | 等しい | TYPE = 3 |
| <> | 等しくない | PROVINCE <> 'NS' |
| >= | 以上 | POPULATION >= 10000 |
| <= | 以下 | AVG_TEMP <= 25 |
| > | より大きい | HEIGHT > 10 |
| < | より少ない | SPD_LIMIT < 65 |
| [NOT] BETWEEN | 最小値と最大値の間にある | DIAMETER BETWEEN 5 AND 10 |
| [NOT] IN | リストまたはサブクエリーの結果に存在する | TYPE IN ('City', 'Town') |
| [NOT] EXISTS | サブクエリーの結果を確認する	 | EXISTS (SELECT * FROM PARCELS WHERE TYPE='RES') |
| [NOT] LIKE | 文字列パターンに一致する	 | CITY_NAME LIKE 'Montr_al' |
| IS [NOT] NULL | 値が NULL | WEBSITE IS NULL |

<!--
The following are the two types of wildcards that can be used with the LIKE predicate: 
* Single-character wildcard (underscore, _)
* Multiple-character wildcard (percent sign, %)

Strings containing single-character wildcards evaluate to true if the wildcard corresponds to a single character in the comparison string, whereas strings containing multiple-character wildcards evaluate to true if the wildcard corresponds with zero-to-many characters in the comparison string. 

The following are example statements:
* 'Belmont' LIKE '%mont' (evaluates to true)
* 'Belmont' LIKE '%elmont%' (evaluates to true)
* 'Belmont' LIKE 'Belmont_' (evaluates to false)
* 'Belmont' LIKE 'Bel_ont' (evaluates to true)

When writing a where clause that tests for a Guid field, you should always format the Guid as follows:
-->
以下は、LIKE 述語で使用できる 2 種類のワイルドカードです。

* 1文字のワイルドカード（アンダースコア、_）
* 複数文字のワイルドカード（パーセント記号、%）

単一文字のワイルドカードを含む文字列は、ワイルドカードが比較文字列の単一文字に対応する場合に true と評価されますが、複数文字のワイルドカードを含む文字列は、ワイルドカードが比較文字列の0から複数の文字に対応する場合に true と評価されます。

以下はステートメントの例です。

* 'Belmont' LIKE '％mont'（true と評価）
* 'Belmont' LIKE '％elmont％'（true と評価）
* 'Belmont' LIKE'Belmont _ '（false と評価）
* 'Belmont' LIKE'Bel_ont '（true と評価）

Guid フィールドをテストする where 句を作成するときは、常に Guid を次のようにフォーマットする必要があります。
```
'{" + guid.ToString().ToUpper() + "}'
```

<!--
The call to `ToUpper` is required because some databases store Guids as a native data type, and some use a capitalized string.
-->

データベースの中には、Guid をネイティブなデータ型として格納し、大文字の文字列を使用するものがあるため、`ToUpper` の呼び出しが必要です。

<!--
##### ObjectID Queries
-->
##### ObjectID のクエリー

<!--
The `ObjectIDs` property on the QueryFilter class provides a shortcut for fetching a set of rows that correspond to a set of ObjectIDs.  Notably, some underlying database systems limit the number of values that can be specified within an SQL `in` clause.  This property works around this limitation by automatically breaking up the request into multiple requests,  as needed. The `ObjectIDs` property  can also be combined with a Where clause.
-->
QueryFilter クラスの `ObjectIDs` プロパティは、ObjectID のセットに対応する一連の行を取得するためのショートカットです。なお、データベースシステムによっては、SQL の `in` 句で指定できる値の数が制限されている場合があります。このプロパティは、必要に応じて要求を自動的に複数の要求に分割することで、この制限を回避します。`ObjectIDs` プロパティは、Where 句と組み合わせることもできます。

```cs
public RowCursor SearchingATable(Table table, IReadOnlyList<long> objectIDs)
{
  QueryFilter queryFilter = new QueryFilter()
  {
    ObjectIDs = objectIDs
  };

  return table.Search(queryFilter);
}
```

<!--
##### Selection
-->
##### 選択

<!--
In the ArcGIS.Core.Data API, to obtain a [Selection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7630.html), the Select method must be called on the Table/FeatureClass or on a Selection object. The Select method takes the following two parameters:

* QueryFilter—Can be either an [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) for Table/FeatureClass or an [ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) for FeatureClass. The default value is null, which means that the [Selection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7630.html) will not filter any object IDs. 
* [SelectionOption](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6825.html)—Takes an enum value that can be SelectionOption.Normal, SelectionOption.None, or SelectionOption.OnlyOne. This is a default parameter with a default value of SelectionOption.Normal.
  * SelectionOption.Normal—Gives all the records that match the filter.
  * SelectionOption.OnlyOne—Gives the first record matching the filter.
  * SelectionOption.None—Gives an empty selection. This is intended to be used for combining multiple selections.
-->
ArcGIS.Core.Data API で、[Selection](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7630.html) を取得するには、Table/FeatureClass または Selection オブジェクトで Select メソッドを呼び出す必要があります。Select メソッドは、次の 2 つのパラメーターを取ります。

* QueryFilter - Table/FeatureClass 用の [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) または FeatureClass 用の [ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) のいずれかを指定します。デフォルト値は null で、Selection はオブジェクト ID をフィルタリングしないことを意味します。
* [SelectionOption](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6825.html) - SelectionOption.Normal、SelectionOption.None、SelectionOption.OnlyOne のいずれかの enum 値を取ります。これはデフォルトのパラメーターで、デフォルト値は SelectionOption.Normal です。
  * SelectionOption.Normal - フィルターに一致するすべてのレコードを提供します。
  * SelectionOption.OnlyOne - フィルターに一致する最初のレコードを提供します。
  * SelectionOption.None - 空の選択を提供します。これは、複数の選択を組み合わせるために使用することを目的としています。

```cs
using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
using (Table enterpriseTable = geodatabase.OpenDataset<Table>("LocalGovernment.GDB.piCIPCost"))
{
  QueryFilter anotherQueryFilter = new QueryFilter { WhereClause = "FLOOR = 1 AND WING = 'E'" };

  // Use SelectionOption.Normal to select all matching entries.
  using (Selection anotherSelection = enterpriseTable.Select(anotherQueryFilter, SelectionType.ObjectID, SelectionOption.Normal))
  {
  }

  // This can be used to get one record that matches the criteria. No assumptions can be made about which record satisfying the criteria is selected.
  using (Selection onlyOneSelection = enterpriseTable.Select(anotherQueryFilter, SelectionType.ObjectID, SelectionOption.OnlyOne))
  {
    // This will always be one.
    int singleRecordCount = onlyOneSelection.GetCount();

    // This will always have one record.
    IReadOnlyList<long> listWithOneValue = onlyOneSelection.GetObjectIDs(); 
  }
  
  // This can be used to obtain an empty selection, which can be used as a container to combine results from different selections.
  using (Selection emptySelection = enterpriseTable.Select(anotherQueryFilter, SelectionType.ObjectID, SelectionOption.Empty))
  {
  }
}
```

<!--
##### Search
-->
##### 検索

<!--
Searching a Table or FeatureClass is necessary for reading and modifying the data in rows matching the query specified by [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) or [ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html).

The result of the search is an [ArcGIS.Core.Data.RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html), which has an interface similar to the System.Collections.IEnumerator interface (with the exception of the Reset method). [RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) returns a Boolean representing whether the last record in the result has been returned. If the result is empty, the first call to [RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) will return false. Typically, to access all the rows in [RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html), MoveNext is used in conjunction with a while loop. If [RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) is true, [RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) gives the [ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) reference. The underlying object is [ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) or [ArcGIS.Core.Data.Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) for a [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) or a [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html), respectively. If the object is really a Feature object, it can be cast to a Feature to access the Shape.

To Search a [Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) or [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html), you can use the [Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) method, which has the following two parameters: 

* [QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html)—Specifies the filter for fetching the rows matching the filter. The default value is null, and a null value fetches all the rows in the table.
* Boolean for Recycling—Specifies whether successive rows obtained from the row cursor will use a new memory location for each row or use the same memory location as MoveNext is called. [Recycling](#recycling) is explained in more detail in later sections. The default is true.

> If you intend to modify a row, do not use `Subfields` in a `QueryFilter`.
-->
[ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) または [ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) で指定したクエリーに一致する行のデータを読み込んで修正するには、Table または FeatureClass の検索が必要です。

検索結果は  [ArcGIS.Core.Data.RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html) で、System.Collections.IEnumerator インターフェイスに似たインターフェイスを持ちます（Reset メソッドを除く）。[RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) は、結果の最後のレコードが返されたかどうかを表すブール値を返します。結果が空の場合、[RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) の最初の呼び出しは false を返します。通常、[RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html) のすべての行にアクセスするには、MoveNext と while ループを組み合わせて使用します。[RowCursor.MoveNext()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) が true の場合、[RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) には  [ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) の参照が与えられます。対象となるオブジェクトは、[Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) の場合は [ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html)、[FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) の場合は [ArcGIS.Core.Data.Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) です。オブジェクトが実際に Feature オブジェクトの場合は、Feature にキャストして Shape にアクセスできます。

[Table](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7702.html) または [FeatureClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7008.html) を検索するには、次の 2 つのパラメーターを持つ [Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) メソッドを使用します。

* [QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) -フィルターにマッチする行をフェッチするためのフィルターを指定します。既定値は NULL で、NULL を指定するとテーブルのすべての行が取得されます。
* リサイクルのブール値 - 行カーソルから取得した連続した行が、行ごとに新しいメモリー位置を使用するか、MoveNext が呼び出されたときに同じメモリー位置を使用するかを指定します。リサイクルについては、後のセクションで詳しく説明します。デフォルトはtrue です。

> 行を変更する場合は、`QueryFilter` で `Subfields` を使用しないでください。

```cs
using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
using (FeatureClass schoolBoundaryFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
{
  // Using a spatial query filter to find all features that have a certain district name and lying within a given Polygon.
  SpatialQueryFilter spatialQueryFilter = new SpatialQueryFilter
  {
    WhereClause    = "DISTRCTNAME = 'Indian Prairie School District 204'",
    FilterGeometry = new PolygonBuilder(new List<Coordinate2D>
    {
      new Coordinate2D(1021880, 1867396),
      new Coordinate2D(1028223, 1870705),
      new Coordinate2D(1031165, 1866844)
    }).ToGeometry(),

    SpatialRelationship = SpatialRelationship.Within
  };

  // Without Recycling
  using (RowCursor indianPrairieCursor = schoolBoundaryFeatureClass.Search(spatialQueryFilter, false))
  {
    while (indianPrairieCursor.MoveNext())
    {
      using (Feature feature = (Feature)indianPrairieCursor.Current)
      {
        int nameFieldIndex  = feature.FindField("NAME");
        string districtName = Convert.ToString(feature["DISTRCTNAME"]);
        double area         = Convert.ToDouble(feature["SCHOOLAREA"]);
        string name         = Convert.ToString(feature[nameFieldIndex]);
        Geometry geometry   = feature.GetShape();
      }
    }
  }
}
```

<!--
Note that if `RowCursor.MoveNext()` returns true, a `Row` (or `Feature`)  object is created. Even if this row (`RowCursor.Current`) is not otherwise needed, it should be properly disposed through a call to `System.IDisposable.Dispose` or with the use of a using statement.
-->
`RowCursor.MoveNext()` が true を返した場合、`Row`（または `Feature`）オブジェクトが作成されることに注意してください。この行（`RowCursor.Current`）が他で必要ない場合でも、`System.IDisposable.Dispose` を呼び出すか、using 文を使用して適切に処分する必要があります。

<!--
##### Pagination
-->
##### ページネーション

<!--
The [QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) supports pagination. It aims to divide a large query result into smaller discrete query results using `Offset` and `Rowcount` properties. The `Offset` specifies how many rows will be skipped from the result of the query.
The `RowCount` specifies how many rows will returned by the query.
-->
[QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html)はページ分割をサポートしています。これは、 `Offset` プロパティと `Rowcount` プロパティを使用して、大きなクエリー結果を小さなクエリー結果に分割することを目的としています。`Offset` はクエリーの結果から何行スキップするかを指定し、 `RowCount` はクエリーによって返される行数を指定します。

```C#
QueryFilter queryFilter = new QueryFilter()
{
  ObjectIDs = objectIDs,
  
  // Number of rows to return (return 100 rows)
  RowCount = 100,

  // Positional offset to skip number of rows (skip 20 rows)
  Offset = 20,

  PostfixClause = "ORDER BY OBJECTID"
};
```

<!--
To prevent arbitrary results in some datastores, the `PostfixClause` property should be used in conjunction with the `Offset` or `RowCount` property.
-->
データストアによっては恣意的な結果にならないように、 `PostfixClause` プロパティを `Offset` プロパティまたは `RowCount` プロパティと組み合わせて使用する必要があります。

<!--
##### Working with rows and features
-->
##### 行とフィーチャの操作

<!--
[ArcGIS.Core.Data.Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) inherits from [ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) and adds the methods for getting and setting the shape on the feature. 

On Row (and Feature), there is an [integer-based indexer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7609.html) and a [string-based indexer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7610.html) for accessing the attributes of the row. If the index of the field is known, the [integer-based indexer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7609.html) is used, and the [string-based indexer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7610.html) is used when the field name is known. The return value is always System.Object and must be cast into the corresponding type based on the field type inferred from the corresponding [Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) object.

To work with geometries, [GetShape()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7004.html) and [SetShape(Geometry)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7006.html) must be used. Something to keep in mind while modifying shapes is that since [Geometry](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic8158.html) is an [immutable](ProConcepts-Geometry#immutable-geometries) object, when you set the Shape to a new geometry, the corresponding Builder needs to be used to [build a new geometry](ProConcepts-Geometry#building-geometries) (possibly using the existing geometry obtained from Feature.GetShape()).
-->
[ArcGIS.Core.Data.Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) は、[ArcGIS.Core.Data.Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) を継承し、フィーチャ上の Shape を取得・設定するメソッドを追加しています。

Row（および Feature）には、行の属性にアクセスするための整数ベースのインデクサーと文字列ベースのインデクサーがあります。フィールドのインデックスがわかっている場合は [整数ベースのインデクサー](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7609.html) が使われ、フィールド名がわかっている場合は [文字列ベースのインデクサー](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7610.html) が使われます。戻り値は常に System.Object で、対応する [Field](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7066.html) オブジェクトから推測されるフィールドタイプに基づいて、対応するタイプにキャストする必要があります。

ジオメトリーを扱うには、[GetShape()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7004.html) と [SetShape(Geometry)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7006.html) を使用する必要があります。[Geometry](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic8158.html) は [不変](ProConcepts-Geometry#immutable-geometries) のオブジェクトであるため、Shape を新しいジオメトリに設定するには、対応するビルダーを使用して [新しいジオメトリーを構築](ProConcepts-Geometry#building-geometries) する必要があります（Feature.GetShape() で取得した既存のジオメトリを使用する場合もあります）。

<!--
##### Recycling
-->
##### リサイクル

<!--
Recycling can be used for better performance while accessing complex and large datasets and is typically used to render the shapes on the map or populate a table in the UI. 

To enable recycling, the second parameter to the [Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) is set to true (which is the default parameter value). When using recycling, for successive [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) references obtained while calling [MoveNext](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) on the [RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html), all references obtained in previous iterations of [MoveNext](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) will point to the current [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) the [RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) is referring to. This means that once [MoveNext](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) is called, the previous row is no longer available. 
-->
リサイクルは、複雑で大規模なデータセットにアクセスする際のパフォーマンスを向上させるために使用することができ、一般的には、マップ上の図形をレンダリングしたり、UI でテーブルを入力したりするために使用されます。

リサイクルを有効にするには、[Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) の2番目のパラメータを true に設定します（デフォルトのパラメータ値です）。リサイクルを使用すると、[RowCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7621.html) で [MoveNext](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) を呼び出したときに取得した連続した [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) 参照に対して、MoveNext の以前の反復処理で取得したすべての参照が、[RowCursor.Current](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7629.html) が参照している現在の [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) を指すようになります。これは、[MoveNext](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7628.html) が呼び出されると、前の行は利用できなくなることを意味します。

```cs
using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
using (FeatureClass schoolBoundaryFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
{
  QueryFilter queryFilter = new QueryFilter
  {
    WhereClause = "DISTRCTNAME = 'Indian Prairie School District 204'"
  };

  using (RowCursor indianPrairieCursor = schoolBoundaryFeatureClass.Search(queryFilter, true))
  {
    try
    {
      Row row1 = null;
	  
      if (indianPrairieCursor.MoveNext())
      {
        row1 = indianPrairieCursor.Current;
      }
        
      Row row2 = null;
      
      if (indianPrairieCursor.MoveNext())
      {
        row2 = indianPrairieCursor.Current;
      }

      // If the code reaches this point, row1 and row2 are referencing the second row object obtained 
      // when the MoveNext was called the second time.
      }
      finally
      {
        if(row1 != null)
          row1.Dispose();
		  
        if(row2 != null)
          row2.Dispose();
      }
    }
}
```

##### FullText Expression

<!--
`QueryFilter` provides full-text search capabilities through the `FullTextExpression` abstract class, which queries text data in full-text indexes.

`FullTextSearchTermExpression` lets you search for words, phrases, and word variations in fields included in full-text indexes. Use the `SearchFields` property to specify fields and the `SearchTerm` property to set search terms.
-->
`QueryFilter` は、フルテキスト インデックス内のテキスト データをクエリする `FullTextExpression` 抽象クラスを通じてフルテキスト検索機能を提供します。

`FullTextSearchTermExpression` を使用すると、フルテキストインデックスに含まれるフィールド内の単語、フレーズ、および単語のバリエーションを検索できます。フィールドを指定するには `SearchFields` プロパティを使用し、検索語句を設定するには `SearchTerm` プロパティを使用します。

``` C#
// Search `copper` in the `Pipe Material` field which is included in the full-text index
FullTextSearchTermExpression copperPipeEx = new FullTextSearchTermExpression()
{
  SearchFields = "Pipe Material",
  SearchTerm = "copper",
  SearchType = FullTextSearchType.Simple
};
```

<!--
The `FullTextSqlExpression` enables searches with SQL statements. Specify the SQL statement using the `WhereClause` property.
-->
`FullTextSqlExpression` を使用すると、SQL 文を使った検索が可能になります。SQL 文は `WhereClause` プロパティを使用して指定します。

```C#
FullTextSqlExpression bigPipeEx = new FullTextSqlExpression()
{
  WhereClause = "Dimension > 6"
};
```

<!--
The `FullTextAndExpression` uses `AND` logic to combine full-text search conditions for the left and right expressions. Conversely, `FullTextOrExpression` uses `OR` logic to connect the left and right expressions.
-->
`FullTextAndExpression` は、`AND` ロジックを使用して、左側の式と右側の式のフルテキスト検索条件を結合します。一方、`FullTextOrExpression` は、`OR` ロジックを使用して、左側の式と右側の式を結合します。

```C#
// Search 'steel'  in the `Pipe Material` field
FullTextSearchTermExpression steelPipeEx = new FullTextSearchTermExpression()
{
  SearchFields = "Pipe Material",
  SearchTerm = "steel",
  SearchType = FullTextSearchType.Simple
};
 
 // Copper or steel search expression 
 FullTextOrExpression copperOrsteelPipeEx = new FullTextOrExpression(copperPipeEx, steelPipeEx);

 // Set full text expression
 QueryFilter queryfilter = new QueryFilter()
 {
   FullTextExpression = copperOrsteelPipeEx
 };
```


<!--
#### SQL Syntax
-->
#### SQL 構文

<!--
While crafting queries, creating new fields, or creating new tables that have to be executed against multiple platforms (such as file geodatabases, SQL Server enterprise geodatabases, Oracle enterprise geodatabases, shapefiles, and so on), there are subtle differences to be taken into consideration.

Some of these considerations are as follows:

* The specific function name for the current flavor of database against which the query is executing
* The correct qualification for the table name or column name
* The owner name for the given fully-qualified table name
* Whether string comparison is case sensitive
* The timestamp, date, or time format accepted or returned
* Whether the table or field name can start with a certain character or contain a certain character
* Whether a given word is considered as a keyword for the database
* What SQL clauses or predicates can be used in the query

These considerations are necessary to be able to develop applications that can work with multiple data platforms.

The [SQLSyntax](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14564.html) class, obtained from the [Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html), provides the capability to answer these questions and write code that will be successful in its execution. See [Using SQLSyntax to form platform agnostic queries](ProSnippets-Geodatabase#using-sqlsyntax-to-form-platform-agnostic-queries) for an example.

-->
複数のプラットフォーム（ファイル ジオデータベース、SQL Server エンタープライズ ジオデータベース、Oracle エンタープライズ ジオデータベース、シェープファイルなど）に対して実行されるクエリの作成、新しいフィールドの作成、新しいテーブルの作成には、考慮すべき微妙な違いがあります。

その一部を紹介します。

* クエリーを実行するデータベースの現在の種類に応じた特定の関数名
* テーブル名やカラム名が正しいかどうか
* 完全修飾されたテーブル名の所有者名
* 文字列比較で大文字小文字を区別するかどうか
* 受け入れるまたは返されるタイムスタンプ、日付、または時間の形式
* テーブル名またはフィールド名が特定の文字で始まるか、特定の文字を含むかどうか
* 指定された単語がデータベースのキーワードとみなされるかどうか
* クエリーの中でどのような SQL 句や述語が使用できるか

複数のデータプラットフォームに対応したアプリケーションを開発するためには、これらの点を考慮する必要があります。

 [Datastore](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6968.html) から取得した [SQLSyntax](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14564.html) クラスは、これらの問い合わせに答え、実行に成功するコードを書くための機能を提供します。例として、[SQLSyntax を使用したプラットフォームに依存しないクエリーの作成](ProSnippets-Geodatabase#using-sqlsyntax-to-form-platform-agnostic-queries) を参照してください。

<!--
#### Joins
-->
#### 結合

<!--
Joins are used to combine fields from two tables into a single table representation. The tables that participate in a Join can be from the same or different datastores. Joins are created from relationship classes. The relationship class can be from a geodatabase or be defined in memory as a virtual relationship class. The virtual relationship class (also used for Relate) is an important concept as it is by this means that a Join can join tables from different datastores. A few examples would be an enterprise feature class joined with a query layer or a feature class in an shapeFile with a feature class in a file geodatabase. The capability of Joins to be performed across datastores separates them from QueryDefs. Joins do not support one-to-many cardinality. Joins are read-only; however, they reflect data changes that are made to the base tables. Creating a Join requires two tables (or feature classes) and a relationship class.

To obtain a [Join](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14520.html) in ArcGIS.Core.Data API, the first step is to obtain the relationship class. This can be a RelationshipClass that is opened from the geodatabase, or you can create an in-memory RelationshipClass using the [VirtualRelationshipClassDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14586.html). To create a VirtualRelationshipClassDescription you need both the left and right tables.  For example,
-->
結合は、2 つのテーブルのフィールドを 1 つのテーブル表現にまとめるために使用されます。結合に参加するテーブルは、同じデータストアからでも、異なるデータストアからでも可能です。結合は、リレーションシップクラスから作成されます。リレーションシップクラスは、ジオデータベースからのものでも、仮想リレーションシップクラスとしてメモリ内に定義されたものでも構いません。仮想リレーションシップクラス（Relate にも使用）は重要な概念であり、これにより結合は異なるデータストアのテーブルを結合することができます。例えば、エンタープライズ フィーチャクラスをクエリー レイヤーと結合したり、シェープファイルのフィーチャクラスをファイル ジオデータベースのフィーチャクラスと結合したりすることができます。結合は、データストア間で実行できるという点で、QueryDef とは異なります。 結合は、一対多のカーディナリティーをサポートしません。結合は読み取り専用ですが、ベース テーブルに加えられたデータ変更は反映されます。結合を作成するには、2つのテーブル（またはフィーチャクラス）とリレーションシップクラスが必要です。

ArcGIS.Core.Data API で [Join](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14520.html) を取得するには、まずリレーションシップクラスを取得する必要があります。これは、ジオデータベースから開かれた RelationshipClass であるか、または [VirtualRelationshipClassDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14586.html) を使用してインメモリーの RelationshipClass を作成することができます。VirtualRelationshipClassDescription を作成するには、左テーブルと右テーブルの両方が必要です。例えば、以下のようになります。

```cs
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
  using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
  using (FeatureClass leftFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
  using (Table rightTable = (selectedLayer as FeatureLayer).GetTable())
  {
    FeatureClassDefinition leftFeatureClassDefinition = leftFeatureClass.GetDefinition();
    IReadOnlyList<Field> listOfFields = leftFeatureClassDefinition.GetFields();

    Field originPrimaryKey      = listOfFields.FirstOrDefault(field => field.Name.Equals("primaryKeyField"));
    Field destinationForeignKey = listOfFields.FirstOrDefault(field => field.Name.Equals("foreignKeyField"));

    VirtualRelationshipClassDescription relationshipClassDescription = new VirtualRelationshipClassDescription(originPrimaryKey, destinationForeignKey, RelationshipCardinality.OneToMany);
    RelationshipClass relationshipClass = leftFeatureClass.RelateTo(rightTable, relationshipClassDescription);
  }
}
```

<!--
Once you have a relationship class, use the JoinDescription to specify the attributes of the Join such as the following:
* RelationshipClass: This is a mandatory argument for the join.
* JoinType: Whether the join is an inner join or a left outer join.
* JoinDirection: Whether the join goes from the left table to the right table (Forward) or right table to the left table (Backward).
* TargetFields: The fields from the left table that must be included. (Note that if the Join is Backward, the target fields are from the right table.)
* QueryFilter: To filter the contents of the Join based on a query.
* Selection: The selection to be used in creating the join.
-->
リレーションシップクラスが決まったら、JoinDescription を使って以下のように結合の属性を指定します。
* リレーションシップクラス: 結合の必須引数
* JoinType: 結合が内部結合か左外部結合か
* JoinDirection: 結合が左のテーブルから右のテーブルに行くのか（Forward）、右のテーブルから左のテーブルに行くのか（Backward）
* TargetFields: 左テーブルのフィールドを含める必要がある（結合が Backward の場合、対象となるフィールドは右テーブルのものであることに注意してください）
* QueryFilter: クエリーに基づいて結合の内容をフィルタリングする
* Selection: 結合を作成する際に使用する選択項目

```cs
JoinDescription joinDescription = new JoinDescription(relationshipClass)
{
  JoinType      = JoinType.LeftOuterJoin,
  JoinDirection = JoinDirection.Backward
};

using (Join join         = new Join(joinDescription))
using (Table joinedTable = join.GetJoinedTable())
{
  // The joinedTable is an ArcGIS.Core.Data.Table reference that can be either an ArcGIS.Core.Data.Table or an
  // ArcGIS.Core.Data.FeatureClass (depending upon whether the join has a Shape column).
}
```

<!--
Some things to keep in mind about Joins:
* Definitions are not supported on Joins since they are temporary in nature.
* Selections on the Table obtained from the join are based on distinct values in the unique identifier column. So, if you have a Join using a relationship class that is a one-to-many relationship class and the same row on the left table matches multiple rows on the right table, the selection will return only one of the matches, but the search will return all of them.
* Every attempt will be made to perform the join on the server side (executing the sql query, which would include the join to return the results) to improve performance. In some cases, this might not be possible (for example, when the left and right tables are from different datastores), and the join will be performed on the client side.
* The `JoinDescription.ErrorOnFailureToProcessJoinOnServerSide` property can be set to force the join to take place on the server.  If the join cannot be executed on the server, an error is returned.

-->
結合について注意すべき点があります。
* Definition は一時的なものなので、結合ではサポートされません。
* 結合から得られるテーブルの選択は、一意の識別子列の異なる値に基づいて行われます。つまり、一対多のリレーションシップクラスを使用した結合で、左のテーブルの同じ行が右のテーブルの複数の行と一致する場合、選択では一致する1つの行しか返されませんが、検索ではすべての行が返されます。
* パフォーマンスを向上させるために、サーバー側で結合を実行する（結合を含む SQL クエリを実行して結果を返す）ようにあらゆる試みが行われます。これができない場合（例えば、左テーブルと右テーブルが異なるデータストアの場合）、結合はクライアント側で実行されます。
* `JoinDescription.ErrorOnFailureToProcessJoinOnServerSide` プロパティを設定すると、強制的にサーバー上で結合を実行することができます。結合がサーバー上で実行できない場合は、エラーが返されます。

<!--
#### Sorting Tables
-->
#### テーブルのソート

<!--
The geodatabase also provides the ability to create row cursors in a sorted order.  This is accomplished through the `Table.Sort()` method.  `Sort` takes a TableSortDescription object as an argument, which combines a QueryFilter and a set of SortDescriptions.
-->
ジオデータベースでは、ソートされた順序で行カーソルを作成する機能もあります。これは、`Table.Sort()` メソッドによって実現されます。`Sort` は、QueryFilter と SortDescription のセットを組み合わせた TableSortDescription オブジェクトを引数として受け取ります。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableSortDescription.png "TableSortDescription class diagram")

<!--
The SortDescription class allows sorting on a particular field.  Properties on this object allow the caller to specify whether the sort is ascending or descending, and case-sensitive or case-insensitive.
-->
SortDescription クラスは、特定のフィールドでのソートを可能にします。このオブジェクトのプロパティにより、呼び出し元は、ソートが昇順か降順か、大文字と小文字を区別するかしないかを指定することができます。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/SortDescriptionClass.png "SortDescription class diagram")

<!--
The following snippet returns a sorts a *World Cities* table by country name, and then city name:
-->
次のスニペットは、*World Cities* テーブルを国名、都市名の順にソートして返します。

```cs
public RowCursor SortWorldCities(FeatureClass worldCitiesTable)
{
  using (FeatureClassDefinition featureClassDefinition = worldCitiesTable.GetDefinition())
  {
    Field countryField = featureClassDefinition.GetFields().First(x => x.Name.Equals("COUNTRY_NAME", StringComparison.OrdinalIgnoreCase));
    Field cityNameField = featureClassDefinition.GetFields().First(x => x.Name.Equals("CITY_NAME", StringComparison.OrdinalIgnoreCase));

    // Create SortDescription for Country field
    SortDescription countrySortDescription = new SortDescription(countryField);
    countrySortDescription.CaseSensitivity = CaseSensitivity.Insensitive;
    countrySortDescription.SortOrder = SortOrder.Ascending;

    // Create SortDescription for City field
    SortDescription citySortDescription = new SortDescription(cityNameField);
    citySortDescription.CaseSensitivity = CaseSensitivity.Insensitive;
    citySortDescription.SortOrder = SortOrder.Ascending;

    // Create our TableSortDescription
    TableSortDescription tableSortDescription = new TableSortDescription(new List<SortDescription>() { countrySortDescription, citySortDescription });

    return worldCitiesTable.Sort(tableSortDescription);
  }
}
```

<!--
#### Calculating Statistics
-->
#### 統計計算

<!--
The geodatabase provides powerful tools to calculate statistics on table fields.  These statistics are computed on the server if supported.  Statistics are calculated by calling the `CalculateStatistics()` method on the Table class.

`CalculateStatistics()` takes a TableStatisticsDescription object to specify how the statistics should be calculated.  
-->
ジオデータベースには、テーブルフィールドの統計を計算する強力なツールがあります。これらの統計は、サポートされている場合はサーバーで計算されます。統計は、Table クラスの `CalculateStatistics()` メソッドを呼び出して計算されます。

`CalculateStatistics()` は、統計の計算方法を指定する TableStatisticsDescription オブジェクトを受け取ります。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableStatisticsDescriptionClass.png "TableStatisticsDescription class diagram")

<!--
The QueryFilter property allows the table rows to be filtered before statistics calculation takes place.  The optional GroupBy property will group the rows together, and the optional OrderBy property will sort those groups.  If the underlying datastore doesn't support Group By and Order By (e.g., shape files), these properties are ignored.  

Finally, the StatisticsDescriptions property contains a set of statistics to calculate.
-->
QueryFilter プロパティを使用すると、統計計算を行う前にテーブルの行をフィルタリングすることができます。オプションの GroupBy プロパティは行をグループ化し、オプションの OrderBy プロパティはそのグループをソートします。データストアが Group By と Order By をサポートしていない場合（例：シェープファイル）、これらのプロパティは無視されます。

最後に、StatisticsDescriptions プロパティには、計算する統計値のセットが含まれています。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/StatisticsDescriptionClass.png "StatisticsDescription class diagram")

<!--
The StatisticsDescription class allows the caller to specify a set of different functions to calculate on a given field.  The classes above can be use to calculate multiple statistics on multiple fields in a single call to `Table.CalculateStatistics()`.

The return value is a set of TableStatisticsResult objects.  If no GroupBy was specified, or if the underlying datastore doesn't support GroupBy, one TableStatisticsResult is returned.  Otherwise, one TableStatisticsResult instance is returned for each field grouping.
-->
StatisticsDescription クラスを使用すると、指定されたフィールドに対して計算するさまざまな関数のセットを呼び出し側で指定することができます。上記のクラスを使用すると、`Table.CalculateStatistics()` を1回呼び出すだけで、複数のフィールドに対する複数の統計情報を計算することができます。

戻り値は、TableStatisticsResult オブジェクトのセットです。GroupBy が指定されていない場合、またはベースとなるデータストアが GroupBy をサポートしていない場合、1つの TableStatisticsResult が返されます。それ以外の場合は、フィールドのグルーピングごとに1つの TableStatisticsResult インスタンスが返されます。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableStatisticsResultClass.png "TableStatisticsResult class diagram")

<!--
The GroupBy property on the TableStatisticsResult object describes the grouping that was returned.  The key-value pair represents the Field and value of that field for the group.  One key-value pair is returned for each field in the original GroupBy.

The StatisticsResults list contains a list of the statistics that were calculated.  
-->
TableStatisticsResult オブジェクトの GroupBy プロパティは、返されたグループ化について説明します。キーと値のペアは、グループの Field とそのフィールドの値を表します。元の GroupBy の各フィールドに対して1つの key-value ペアが返されます。

StatisticsResults リストには、計算された統計情報のリストが含まれています。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/StatisticsResultClass.png "StatisticsResult class diagram")

<!--
In the StatisticsResults object, only the appropriate properties are filled-in, based on which statistics were requested for each field.

For example, consider a Country table that contains three fields of interest— Region, Population_1990, and Population_2000.  There are four regions, "North", "South", "East" and "West."  For each of these regions we want to compute the sum and average of the Population_1990 and Population_2000 fields.  To perform this calculation, assemble a TableStatisticsDescription as follows:
-->
StatisticsResults オブジェクトでは、各フィールドに対してどの統計が要求されたかに基づいて、適切なプロパティのみが入力されます。

例えば、3つのフィールド（Region、Population_1990、Population_2000）を含む Country テーブルを考えてみましょう。4つの地域、"North"、"South"、"East"、"West" があります。これらの地域のそれぞれについて、Population_1990 と Population_2000 フィールドの合計と平均を計算したいと考えます。この計算を行うために、TableStatisticsDescription を以下のように組み立てます。
![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableStatisticsDescriptionExample.png "Example TableStatisticsDescription object")

<!--
The `Table.CalculateStatistics()` method would return a list of TableStatisticsResults objects like the following:
-->
`Table.CalculateStatistics()` メソッドは、以下のような TableStatisticsResults オブジェクトのリストを返します。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableStatisticsResultExample.png "Example TableStatisticsResult object list")

<!--
The following code sample matches the example above:
-->
次のコードサンプルは、上記の例と一致しています。
```cs
// Calculate the Sum and Average of the Population_1990 and Population_2000 fields, grouped and ordered by Region
public void CalculateStatistics(FeatureClass countryFeatureClass)
{
  using (FeatureClassDefinition featureClassDefinition = countryFeatureClass.GetDefinition())
  {
    // Get fields
    Field regionField = featureClassDefinition.GetFields().First(x => x.Name.Equals("Region"));
    Field pop1990Field = featureClassDefinition.GetFields().First(x => x.Name.Equals("Population_1990"));
    Field pop2000Field = featureClassDefinition.GetFields().First(x => x.Name.Equals("Population_2000"));

    // Create StatisticsDescriptions
    StatisticsDescription pop1990StatisticsDescription = new StatisticsDescription(pop1990Field, new List<StatisticsFunction>() { StatisticsFunction.Sum, StatisticsFunction.Average });
    StatisticsDescription pop2000StatisticsDescription = new StatisticsDescription(pop2000Field, new List<StatisticsFunction>() { StatisticsFunction.Sum, StatisticsFunction.Average });

    // Create TableStatisticsDescription
    TableStatisticsDescription tableStatisticsDescription = new TableStatisticsDescription(new List<StatisticsDescription>() { pop1990StatisticsDescription, pop2000StatisticsDescription });
    tableStatisticsDescription.GroupBy = new List<Field>() { regionField };
    tableStatisticsDescription.OrderBy = new List<SortDescription>() { new SortDescription(regionField) };

    // Calculate Statistics
    IReadOnlyList<TableStatisticsResult> statisticsResults = countryFeatureClass.CalculateStatistics(tableStatisticsDescription);

    // Code to process results goes here...
  }
}
```

<!--
#### When to use different query constructs
-->
#### 異なるクエリー構文を使用する場合

<!--
There are many different constructs for querying data such as [searching a table or featureclass](#search), [QueryDefs](#querydef), [QueryTables](#querytable), [Query Layers](#query-layers), and [Joins](#joins). The following shows the advantages of certain constructs in specific scenarios:

* A simple query involving a single registered table in a geodatabase: Table.Search or FeatureClass.Search is the best suited for this purpose.
* A one-off query with a join within a geodatabase to obtain the data: QueryDef is the best suited since it returns a row cursor with the data matching the query.
* Using the same query joining two or more tables within the geodatabase multiple times: QueryTable may be better suited, since there can be performance advantages of doing so, compared to executing the QueryDef evaluation multiple times.
* Adding the result of a query involving a single table within a geodatabase to the map or using the result in a geoprocessing tool: QueryTable is the best suited construct for this purpose. In addition, QueryTable would also work with versioned data (when using a descendant version) or archived data (when using a historical moment).
* Adding the result of a query joining two or more tables within a geodatabase to the map or using the result in a geoprocessing tool: In this case, either a QueryTable or a Join is suitable, since both contructs allow recursive joins (creating a join from a joined table or creating a querytable from a querytable), and they work with versioned and archived data.
* Executing a simple query or a join within a database (without a geodatabase schema): Query Layer is the best suited construct.
* Executing a join that spans across multiple datastores (such as a file geodatabase and a sql server database): Join is the only construct that allows joining data from multiple datastores.

-->
データのクエリーには、[テーブルまたはフィーチャクラスの検索](#検索)、[QueryDef](#querydef)、[QueryTable](#querytable)、[クエリー レイヤー](#クエリー-レイヤー)、[結合](#結合) など、さまざまな構成があります。以下に、特定のシナリオにおける特定の構成要素の利点を示します。

* ジオデータベースに登録されている1つのテーブルを対象とした単純なクエリー: Table.Search や FeatureClass.Search が最も適しています。
* データを取得するためにジオデータベース内で結合を行う単発のクエリー: QueryDef は、クエリーに一致するデータを含む行カーソルを返すので、最も適しています。
* ジオデータベース内の2つ以上のテーブルを結合する同じクエリーを複数回使用する場合: QueryTable の方が適しているかもしれません。QueryDef の評価を複数回実行するのに比べて、パフォーマンス上の利点があるためです。
* ジオデータベース内の1つのテーブルを含むクエリーの結果をマップに追加したり、ジオプロセシングツールで結果を使用したりする場合: この目的には、QueryTable が最も適しています。さらに、QueryTable はバージョン管理されたデータ（子孫バージョンを使用する場合）やアーカイブされたデータ（過去の時点のデータを使用する場合）でも機能します。
* ジオデータベース内の2つ以上のテーブルを結合するクエリーの結果をマップに追加したり、ジオプロセシングツールで結果を使用する: この場合、QueryTable または結合が適しています。どちらの構造も再帰的な結合が可能であり（結合テーブルから結合を作成したり、クエリー テーブルからクエリー テーブルを作成したり）、バージョン管理されたデータやアーカイブされたデータを扱うことができます。
* 単純なクエリーや結合をデータベース内で実行する場合（ジオデータベースのスキーマがない場合）: クエリー レイヤーが最も適した構成です。
* 複数のデータストア（ファイルジオデータベースと SQL Server データベースなど）にまたがる結合を実行する場合: 結合は、複数のデータストアのデータを結合できる唯一の構成要素です。

<!--
### Versioning
-->
### バージョニング

<!--
Versioning allows multiple users to edit spatial and tabular data simultaneously in a long transactional environment. Users can directly modify the database without having to extract data or lock features in advance.

The following are the five primary abilities that are provided by the API:

* Lists all the versions in a geodatabase, including properties of the versions
* Connect to a specific version
* Create a new version
* Lists the differences between Tables and FeatureClasses from different versions
* Reconcile and post

The [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) object can be accessed from the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object. [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) provides access to the currently connected version; a list of historical versions; and a list of all public versions, protected versions, and private versions owned by the currently connected user. [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) is only accessible if the [IsVersioningSupported](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7102.html) method on the [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object returns `true`. The type of versioning in use by a particular geodatabase, branch or traditional, can be determined by calling [`VersionManager.GetVersioningType()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28928.html).  
-->
バージョニングにより、複数のユーザーが長時間のトランザクション環境で空間データや表形式データを同時に編集することができます。ユーザーは、データの抽出やフィーチャのロックを事前に行うことなく、データベースを直接変更することができます。

以下は、API が提供する5つの主要な機能です。

* ジオデータベース内のすべてのバージョンを、バージョンのプロパティを含めて一覧表示する
* 特定のバージョンへの接続
* 新しいバージョンの作成
* 異なるバージョンのテーブルとフィーチャクラスの違いを一覧表示する
* リコンサイルとポスト

[VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) オブジェクトは、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトからアクセスできます。[VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) は、現在接続されているバージョン、履歴バージョンのリスト、および現在接続されているユーザーが所有するすべてのパブリック バージョン、保護されたバージョン、およびプライベート バージョンのリストへのアクセスを提供します。[VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) は、[Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトの [IsVersioningSupported](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7102.html) メソッドが `true` を返した場合にのみアクセス可能です。特定のジオデータベースで使用されているバージョニングのタイプ（ブランチまたはトラディショナル）は、[`VersionManager.GetVersioningType()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28928.html) を呼び出すことで確認できます。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/VersionManagerClassDiagram.png "VersionManager class diagram")

<!--
The `VersionBase` class represents either a [`Version`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) or a  [`HistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7499.html) in a Geodatabase. The [`VersionManager.GetCurrentVersionBaseType()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75126.html) returns whether the current geodatabase is connected to a `Version` or a `HistoricalVersion`. 
-->

`VersionBase` クラスは、ジオデータベース内の [`Version`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) または [`HistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7499.html) を表します。[`VersionManager.GetCurrentVersionBaseType()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75126.html) は、現在のジオデータベースが `Version` または `HistoricalVersion` に接続されているかどうかを返します。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/VersionBaseTypeClassDiagram.png "VersionBaseTypeClassDiagram class diagram")


<!--
The versions returned are [ArcGIS.Core.Data.Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) objects, which provide access to the following:

* Attributes such as name, access type, and description
* Parent version object 
* List of child version objects
* Whether the current user is the owner of the version

To connect to a version represented by a [Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) object obtained from [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html), you can call the [Connect](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7762.html) method on the [Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) object, which returns the corresponding [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) object so that datasets in that version of the geodatabase can be obtained.

-->
返されるバージョンは [ArcGIS.Core.Data.Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) オブジェクトであり、以下へのアクセスが可能です。

* 名前、アクセス タイプ、説明などの属性
* 親バージョン オブジェクト
* 子バージョン オブジェクトのリスト
* 現在のユーザーがそのバージョンの所有者であるかどうか

[VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) から取得した [Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) オブジェクトで表されるバージョンに接続するには、[Version](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) オブジェクトの [Connect](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7762.html) メソッドを呼び出し、対応する [Geodatabase](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7085.html) オブジェクトを返すことで、Geodatabase のそのバージョンのデータセットを取得することができます。

<!--
The [GetVersionDefinitions()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic31711.html) method in the `VersionManager` class returns a list of `VersionDefinition` objects, each containing attributes associated with the version. Similarly, the [GetVersionNames()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28929.html) method provides a list of version names. If the objective is to display a list of applicable versions, this method is quick and efficient. The name can later be used to get the `Version` by calling [VersionManager.GetVersion(string)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17122.html).
-->
`VersionManager` クラスの [GetVersionDefinitions()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic31711.html) メソッドは、バージョンに関連付けられた属性をそれぞれ含む `VersionDefinition` オブジェクトのリストを返します。同様に、[GetVersionNames()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28929.html) メソッドはバージョン名のリストを提供します。適用可能なバージョンのリストを表示することが目的であれば、この方法は迅速かつ効率的です。この名前は、後で [VersionManager.GetVersion(string)](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17122.html) を呼び出して `Version` を取得するために使用できます。

<!--
To create a new version, a [VersionDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17110.html) should be created with the appropriate properties.  This version description is passed to [CreateVersion](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17120.html) on the [VersionManager class](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html).  This creates a new version that is a child of Default.  If using traditional (not branch) versioning, an overload allows versions to be created that are children of other versions.
-->
新しいバージョンを作成するには、適切なプロパティを持つ [VersionDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17110.html) を作成する必要があります。このバージョン説明は、[VersionManager クラス](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) の [CreateVersion](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17120.html) に渡されます。これにより、デフォルトの子となる新しいバージョンが作成されます。トラディショナルな（ブランチではない）バージョニングを使用している場合は、オーバーロードにより、他のバージョンの子であるバージョンを作成することができます。

<!--
To find differences, one workflow could be as follows:

1. Get the Geodatabase object using one of the methods described in [Geodatabase](#mygeodatabase).
2. Use [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) to find the other Version object of interest.
3. Get the Geodatabase object for the other version using [Connect()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7762.html).
4. Open the corresponding Table/FeatureClasses from both Geodatabase objects.
5. Get the [DifferenceCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6982.html) using the Differences method.

-->
違いを見つけるには、以下のようなワークフローが考えられます。

1. [Geodatabase](#mygeodatabase) で説明されているメソッドのいずれかを使用して、Geodatabase オブジェクトを取得します。
2. [VersionManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7772.html) を使用して、対象となる他の Version オブジェクトを見つけます。
3. [Connect()](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7762.html) を使用して、他のバージョンの Geodatabase オブジェクトを取得します。
4. 両方の Geodatabase オブジェクトから対応する Table/FeatureClasses を開きます。
5. Differences メソッドを使用して、[DifferenceCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6982.html) を取得します。

<!--
The type of difference can be specified as a parameter to the [Differences](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7712.html) method using the [ArcGIS.Core.Data.DifferenceType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6818.html) enum.

On feature service workspaces, only branch versioning with ArcGIS Enterprise 10.7 or higher is supported.  The source table must be from a child branch and the target table must be from DEFAULT. The difference type `DeleteNoChange` will return deletions made in the child version, `Insert` will return inserts made in the child version, and `UpdateNoChange` will return all updates in the child version.  No other difference types are supported.
-->
差分のタイプは、[ArcGIS.Core.Data.DifferenceType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6818.html) 列挙体を使用して [Differences](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7712.html) メソッドのパラメーターとして指定できます。

フィーチャ サービス ワークスペースでは、ArcGIS Enterprise 10.7 以降のブランチ バージョニングのみがサポートされます。ソース テーブルは子ブランチのもので、ターゲット テーブルは DEFAULT のものでなければなりません。差分タイプの `DeleteNoChange` は子バージョンで行われた削除を、`Insert` は子バージョンで行われた挿入を、`UpdateNoChange` は子バージョンで行われたすべての更新を返します。その他の差分タイプはサポートされていません。

```cs
using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
using (VersionManager versionManager = geodatabase.GetVersionManager())
{
  IReadOnlyList<Version> versionList = versionManager.GetVersions();
  IReadOnlyList<Version> childVersionList = null;

  try
  {
    IEnumerable<Version> publicVersions = versionList.Where(version => version.GetAccessType() == VersionAccessType.Public);

    // The default version will have a null Parent.
    Version defaultVersion = versionList.First(version => version.GetParent() == null);

    childVersionList = defaultVersion.GetChildren();
    Version qaVersion = childVersionList.First(version => version.GetName().Contains("QA"));

    using (Geodatabase qaVersionGeodatabase = qaVersion.Connect())
    {
      FeatureClass currentFeatureClass = geodatabase.OpenDataset<FeatureClass>("featureClassName");
      FeatureClass qaFeatureClass      = qaVersionGeodatabase.OpenDataset<FeatureClass>("featureClassName");

      DifferenceCursor differenceCursor = currentFeatureClass.Differences(qaFeatureClass, DifferenceType.DeleteNoChange);

      while (differenceCursor.MoveNext())
      {
        // The current row value refers to the row on the source Table/FeatureClass.
        // Thus, for DeleteNoChange differences, the row will be null.
        using (Row current = differenceCursor.Current)
        {
        }

        long objectID = differenceCursor.ObjectID;
	  
        // Do something with the object Id.
      }
    }  
  }
  finally
  {
    if (versionList != null)
    {
      foreach (Version version in versionList)
      {
        version.Dispose();
      }
    }

    if (childVersionList != null)
    {
      foreach (Version version in childVersionList)
      {
        version.Dispose();
      }
    }
  }
}
```

<!--
Reconciling and posting of versions are accomplished by two different methods [`Reconcile`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html) and [`Post`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75116.html) from the [`Version`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) class.

The [`Post`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75116.html) method takes a [`PostOptions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75088.html) object as an argument. The post options object specifies a list of selected features for partial post, service synchronization type (whether or not `Post` should run synchronously), and the target version (use null to specify the default version).

The [`Reconcile`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html) method takes a [`ReconcileOptions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75099.html) object as an argument. The reconcile options object specifies the conflict resolution method (abort or continue if conflicts are found), conflict detection type (by row or by column), and the target version (use null to specify the default version).

To post a version immediately after the reconcile in the same edit session, the overload `Reconcile(ReconcileOptions, PostOptions)` should be used.

>Note: The traditional versioning doesn't support standalone post, `Version.Post(PostOptions)`, so `Version.Reconcile(ReconcileOptions, PostOptions)` must be used for posting. The branch versioning does support the standalone post `Version.Post(PostOptions)` but `Version.Reconcile()` must be called beforehand.
-->
バージョンのリコンサイルとポスティングは、[`Version`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7757.html) クラスの [`Reconcile`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html) と [`Post`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75116.html) という二つの異なるメソッドで実現されます。

[`Post`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75116.html) メソッドは、引数として [`PostOptions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75088.html) オブジェクトを使用します。ポスト オプションオブジェクトは、部分ポストのために選択したフィーチャのリスト、サービス同期タイプ (`Post` を同期して実行するかどうか)、ターゲットバージョン (デフォルトバージョンを指定する場合は null を使用します) を指定します。

[`Reconcile`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html) メソッドは、引数として [`ReconcileOptions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75099.html) オブジェクトを使用します。リコンサイル オプション オブジェクトは、競合の解決方法 (競合が見つかったら中断するか継続するか)、競合の検出タイプ (行単位または列単位)、ターゲットバージョン (デフォルトバージョンを指定する場合は null を使用) を指定します。

同じ編集セッションで、リコンサイルの直後にバージョンをポストするには、オーバーロード `Reconcile(ReconcileOptions, PostOptions)` を使用する必要があります。

>ノート: トラディショナル バージョニングはスタンドアロン ポスト、`Version.Post(PostOptions)` をサポートしないので、ポストには `Version.Reconcile(ReconcileOptions, PostOptions)` を使用しなければなりません。ブランチ バージョニングはスタンドアロン ポスト `Version.Post(PostOptions)` をサポートしますが、`Version.Reconcile()` をあらかじめ呼び出しておく必要があります。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ReconcileOrPostOptionsClassDiagram.png "ReconcileOrPostOptionsClassDiagram class diagram")  

<!--
When using traditional versioning, you can also specify whether to resolve conflicts in favor of the target or edit version by setting the conflict resolution type.

The owner of a branch version can be changed by calling the [`Version.ChangeOwner`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28840.html) routine.

>When you reconcile, the version you are editing gets updated with changes from the target version. It doesn't merge changes into the target version. After finishing the reconciliation and reviewing [conflicts](#conflicts), you complete the merging process by posting your changes to the target version.

-->
トラディショナルのバージョニングを使用する場合、競合解決のタイプを設定することで、ターゲットバージョンと編集バージョンのどちらを優先して競合を解決するかを指定することもできます。

ブランチ バージョンのオーナーを変更するには、[`Version.ChangeOwner`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28840.html) ルーチンを呼び出します。

>リコンサイルを行う際、編集中のバージョンはターゲット バージョンからの変更で更新されます。ターゲット バージョンに変更をマージすることはありません。リコンサイル後、[コンフリクト](#コンフリクト)を確認した後、ターゲット バージョンに変更をポストすることでマージプロセスが完了します。
<!--
#### Partial posting
-->
#### パーシャル ポスト

<!--
Partial posting allows developers to post a subset of changes made in a version. One sample use case is an electric utility that uses a version to design the facilities in a new housing subdivision. At some point in the process, one block of new houses have been completed, while the rest of the subdivision remains unbuilt. Partial posting allows the user to post the completed work, while leaving not yet constructed features in the version to be posted later.  

The `PostOptions.PartialPostSelections` property is used to specify which features should be posted. The property holds a list of ObjectID-based Selections. For updates and inserts, creating these selections is relatively straight-forward. For example, you may use a ConstructedStatus field on your feature classes to indicate that a feature is ready to be posted:
-->
パーシャル ポストすることで、開発者はバージョンで行われた変更のサブセットをポストすることができます。使用例としては、電力会社が新しい分譲住宅の設備を設計するためにバージョンを使用する場合があります。プロセスのある時点で、新しい住宅の1ブロックは完成しているが、残りの分譲地は未建設のままです。部分的にポストすることで、ユーザーは完成した作業をポストする一方で、まだ建設されていないフィーチャをバージョンに残し、後でポストすることができます。 

どのフィーチャをポストするかを指定するには、`PostOptions.PartialPostSelections` プロパティを使います。このプロパティは、ObjectID ベースの選択リストを保持します。更新や挿入の場合、これらの選択項目の作成は比較的簡単です。例えば、フィーチャクラスの ConstructedStatus フィールドを使用して、フィーチャがポストできる状態であることを示すことができます。

```
QueryFilter constructedFilter = new QueryFilter()
{
  WhereClause = "ConstructedStatus = 'True'"
};
Selection constructedSupportStructures = supportStructureFeatureClass.Select(constructedFilter, SelectionType.ObjectID, SelectionOption.Normal);
```

<!--
Specifying which feature deletions you wish to post is slightly trickier, since you cannot issue a query to fetch a set of deleted features. Instead, you must manually build a list of ObjectIDs (Generating this list is up to the developer, of course, but one possible implementation idea would be to log feature deletes using an attribute rule).  Once this list is constructed, you can build a Selection as follows:
-->
削除されたフィーチャのセットを取得するクエリを発行することができないため、ポストしたいフィーチャの削除を指定するのは少し難しいです。代わりに、手動で ObjectID のリストを作成する必要があります（このリストの作成はもちろん開発者次第ですが、属性ルールを使用してフィーチャの削除を記録するという実装案もあります）。このリストを作成したら、次のようにして Selection を作成します。

```
Selection deletedSupportStructures = supportStructureFeatureClass.Select(null, SelectionType.ObjectID, SelectionOption.Empty);
deletedSupportStructures.Add(deletedSupportStructureObjectIDs);
```

<!--
In both cases, the partial post will fail if the selections contain features that have not been changed in the version.  `Table.Differences` can be used to verify changed features, as described in the section above.

> Partial posting is supported with branch versioning on ArcGIS Enterprise 10.9 or later, and is not currently supported with parcel fabrics or topology.

> The Utility Network supports partial posting since ArcGIS Enterprise 11.3 and Pro SDK 3.3.
-->
どちらの場合も、選択項目にそのバージョンで変更されていないフィーチャが含まれていると、パーシャル ポストは失敗します。上記のセクションで説明したように、変更されたフィーチャを確認するために `Table.Differences` を使用することができます。

パーシャル ポストは、ArcGIS Enterprise 10.9 以降のブランチ バージョニングでサポートされており、パーセル ファブリック、トポロジーでは現在サポートされていません。

rcGIS Enterprise 11.3 または Pro SDK 3.3 以降、ユーティリティー ネットワークは、パーシャル ポストをサポートしています。
<!--
#### Conflicts
-->
#### コンフリクト
<!--
During a [reconcile operation](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html), the changes made in the child version  are compared with the target version where you desire to merge. If conflicts exist, the [`Version.GetConflicts()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic22436.html) method returns a list of `Conflict` with the target version. The `Conflict` class contains information about the differences between the two versions by a row's ObjectId including conflict types and before- and after-row values.
-->
[リコンサイル操作](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic19017.html)の間、子バージョンで行われた変更は、マージしたいターゲット バージョンと比較されます。コンフリクトが存在する場合、[`Version.GetConflicts()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic22436.html) メソッドはターゲット バージョンとの `Conflict` のリストを返します。`Conflict` クラスには、コンフリクト タイプや前後の行の値など、行の ObjectId による 2 つのバージョンの違いに関する情報が含まれています。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ConflictClass.png "Conflict Class Diagram")
<!--
> Currently, the `Version.GetConflicts()` method supports conflicts from a branch-versioned datastore.
 -->
> 現在のところ、`Version.GetConflicts()` メソッドはブランチ バージョンのデータ ストアからの競合をサポートしています。
<!--
### Archiving and historical versions
-->
### アーカイブと履歴管理

<!--
Archiving provides the functionality to record and access changes made to all or a subset of data in a geodatabase. Archiving is the mechanism for capturing, managing, and analyzing data change over time.  

Organizations need to preserve the changes made to their data in order to answer common questions such as the following:

* What was the value for a specific attribute at a certain moment?
* How has a particular feature or row changed through time?
* How has a spatial area evolved over time?

Archiving assists you in answering these types of questions by preserving data changes. It is important to understand that archiving maintains change on a dataset from the moment archiving is enabled until archiving is disabled.

Enabling and disabling archiving on datasets is accomplished through Python or geoprocessing tools.  Two routines in the geodatabase API provide access to archiving.  

* `Table.IsArchiveEnabled()` returns true if archiving is enabled on the table.  
* If so, `Table.GetArchiveTable()` can be used to return the actual archive table.

Although you can view individual archived tables as shown above, it is often easier to connect to a *historical version* using routines on the `VersionManager` class.  A historical version provides a read-only representation of what all archived datasets in that geodatabase looked like at a specific time.  Historical versions can be accessed with a date and time, or with a named historical marker.  A historical marker is a particular date and time that has been assigned a name.  For example, a historical marker called “Twin Pines Mall safety incident”, may reference the date and time of 1:15 AM on October 26, 1985. Historical markers can be created using the [`CreateHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic27280.html) method.
-->
履歴管理は、ジオデータベース内のすべてのデータまたは一部のデータに加えられた変更を記録し、アクセスするための機能を提供します。履歴管理は、時間の経過に伴うデータの変化を捉え、管理し、分析するためのメカニズムです。

組織は、以下のような一般的な質問に答えるために、データに加えられた変更を保存する必要があります。

* ある時点での特定の属性の値は何だったのか？
* 特定のフィーチャや行は時間の経過とともにどのように変化したのか？
* ある空間領域は時間とともにどのように変化したのか？

履歴管理は、データの変化を保存することで、このような質問への回答を支援します。履歴管理は、履歴管理が有効になった瞬間から無効になるまで、データセットの変更を維持するということを理解することが重要です。

データセット上の履歴管理の有効化と無効化は、Python またはジオプロセシング ツールによって行われます。ジオデータベース API の 2 つのルーチンが履歴管理へのアクセスを提供します。

* `Table.IsArchiveEnabled()` は、テーブルで履歴管理が有効になっている場合に true を返します。
* 有効な場合は、`Table.GetArchiveTable()` を使用して実際の履歴管理テーブルを返すことができます。

上記のように個々の履歴管理テーブルを表示することもできますが、VersionManager クラスのルーチンを使用して*履歴バージョン*に接続する方が簡単な場合が多いです。履歴バージョンは、ジオデータベース内のすべての履歴管理されたデータセットが特定の時間にどのような状態であったかを示す読み取り専用の表現を提供します。履歴バージョンは、日付と時刻、または名前付きの履歴マーカーを使用してアクセスできます。履歴マーカーとは、名前が付けられた特定の日時のことです。たとえば、「Twin Pines Mall safety incident」という名前の履歴マーカーは、1985 年 10 月 26 日の午前1時15分という日時を参照しています。履歴マーカーの作成には、[`CreateHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic27280.html) メソッドを使用します。

``` CS
HistoricalVersion historicalVersion = versionManager.CreateHistoricalVersion(new HistoricalVersionDescription("Historical marker snapshot at the moment", DateTime.Now));
```
<!--
>  The timestamp must be unique for each historical version. The historical versions are cached with the timestamp as a key.

The [`GetCurrentHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75125.html) method returns the currently selected historical version, and the [`GetHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic27281.html) obtain a historical version object from either a date and time or a historical marker name.   To get a list of all of the historical markers on a geodatabase the [`GetHistoricalVersions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7779.html) method can be used. Once you have obtained the [`HistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7499.html) object, the [`Connect`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7504.html) method returns a geodatabase connection of that particular point in time. 
-->
> タイムスタンプは各履歴バージョンで一意でなければなりません。履歴バージョンは、タイムスタンプをキーとしてキャッシュされます。

[`GetCurrentHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75125.html) メソッドは、現在選択されている履歴バージョンを返します。[`GetHistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic27281.html) は、日時または履歴マーカー名のいずれかから履歴バージョンオブジェクトを取得します。ジオデータベース上のすべての履歴マーカーのリストを取得するには、[`GetHistoricalVersions`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7779.html) メソッドを使用できます。[HistoricalVersion`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7499.html) オブジェクトを取得したら、[`Connect`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7504.html) メソッドはその特定の時点のジオデータベース接続を返します。

```CS
using (Geodatabase geodatabase = new Geodatabase(new DatabaseConnectionFile(new Uri("path\\to\\sde\\file\\sdefile.sde"))))
using (VersionManager versionManager = geodatabase.GetVersionManager())
{
  if (versionManager.GetCurrentVersionBaseType() == VersionBaseType.HistoricalVersion)
  {
    HistoricalVersion historicalVersion = versionManager.GetCurrentHistoricalVersion();
    using (Geodatabase historicalGeodatabase = historicalVersion.Connect())
    {
      //
    }
  }
}
```

<!--
### Working with relationship classes
-->
### リレーションシップクラスの操作

<!--
The following operations can be performed on [RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html):

* Create a relationship—To create a relationship, you need to pass in the references to the origin class row and the destination class row to the [CreateRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7570.html) method on the [RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) object. Keep in mind that the Origin Class Primary Key value (and the Destination Class Primary Key value for attributed relationship classes) must be set for [CreateRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7570.html) to function as expected. See [Creating a Relationship](ProSnippets-Geodatabase#creating-a-relationship) for an example. For attributed relationship classes, the attributes can be added by passing in a RowBuffer as the third argument (which is an optional parameter). The [RowBuffer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7611.html) can be obtained by calling [CreateRowBuffer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6869.html) on the [AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) object.

* Delete a relationship—Similar to creating a relationship, when deleting a relationship, the references to the origin row and the destination row must be passed into the [DeleteRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7571.html) method on [RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html). See [Deleting a Relationship](ProSnippets-Geodatabase#deleting-a-relationship) for an example.

* Find rows related by a given RelationshipClass—Given a list of objectids from the origin class or the destination class, [GetRowsRelatedToOriginRows](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7574.html) or [GetRowsRelatedToDestinationRows](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7573.html), respectively, give the corresponding [row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) objects that are related to the object ids passed in. See [Getting Rows related by RelationshipClass](ProSnippets-Geodatabase#getting-rows-related-by-relationshipclass) for an example.

-->
[RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) では以下の操作を行うことができます。

* リレーションシップの作成 - リレーションシップを作成するには、[RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) オブジェクトの [CreateRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7570.html) メソッドに、関連元クラスの行と関連先クラスの行への参照を渡す必要があります。[CreateRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7570.html) が期待通りに機能するためには、関連元クラスの主キーの値（および帰属するリレーションシップクラスの関連先クラスの主キーの値）が設定されている必要があることに注意してください。例としては、[リレーションシップの作成](ProSnippets-Geodatabase#creating-a-relationship) を参照してください。属性付きのリレーションシップクラスの場合、第3引数に RowBuffer を渡して属性を追加することができます（これはオプションのパラメータです）。[RowBuffer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7611.html) は、 [AttributedRelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6861.html) オブジェクトの [CreateRowBuffer](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6869.html) を呼び出すことで取得できます。

* リレーションシップの削除 - リレーションシップの作成と同様に、リレーションシップを削除する際には、関連元の行と関連先の行への参照を [RelationshipClass](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7565.html) の [DeleteRelationship](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7571.html) メソッドに渡す必要があります。例は、[リレーションシップの削除](ProSnippets-Geodatabase#deleting-a-relationship) を参照してください。

* 指定された RelationshipClass によって関連付けられた行の検索 - 関連元のクラスまたは関連先のクラスのオブジェクト ID のリストが与えられると、[GetRowsRelatedToOriginRows](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7574.html)または [GetRowsRelatedToDestinationRows](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7573.html) はそれぞれ、渡されたオブジェクト ID に関連する対応する行オブジェクトを提供します。例は、[RelationshipClass によって関連付けられた行の取得](ProSnippets-Geodatabase#getting-rows-related-by-relationshipclass) を参照してください。

<!--
### Attachments
-->
### 添付ファイル

<!--
Attachments allow you to add files to individual features and can be images, PDFs, text documents, or any other type of file. For example, if you have a feature representing a building, you could use attachments to add multiple photographs of the building taken from several angles, along with PDF files containing the building's deed and tax information.

To add attachments, you first need to enable attachments on the feature class or table. When you enable attachments, a new table is created to contain the attachment files, and a new relationship class is created to relate the features to the attached files.

Since ArcGIS.Core.Data API is a DML only API, one option to enable attachments programmatically is to use the [Geoprocessing API](ProConcepts-Geoprocessing).
-->
添付ファイルは、個々のフィーチャにファイルを追加するためのもので、画像、PDF、テキスト文書など、さまざまな種類のファイルを追加できます。例えば、建物を表すフィーチャがある場合、添付ファイルを使って、建物を様々な角度から撮影した複数の写真や、建物の権利書や税務情報を含む PDF ファイルを追加することができます。

添付ファイルを追加するには、まず、フィーチャクラスまたはテーブルの添付ファイルを有効にする必要があります。添付ファイルを有効にすると、添付ファイルを格納するための新しいテーブルが作成され、フィーチャと添付ファイルを関連付けるための新しいリレーションシップクラスが作成されます。

ArcGIS.Core.Data API は DML のみの API であるため、プログラムで添付ファイルを有効にするには、[Geoprocessing API](ProConcepts-Geoprocessing) を使用する方法があります。

```cs
IReadOnlyList<string> parameters = Geoprocessing.MakeValueArray("path\\to\\sde\\connection.sde\\FeatureClassName");
IGPResult gpResult = await Geoprocessing.ExecuteToolAsync("management.EnableAttachments", parameters);
```

<!--
Determining whether a table or feature class has attachments enabled can be done using the [IsAttachmentEnabled](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7714.html) property on the Table and FeatureClass objects.
-->
テーブルやフィーチャクラスが添付ファイルを有効にしているかどうかの判断は、Table や FeatureClass オブジェクトの [IsAttachmentEnabled](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7714.html) プロパティを使って行うことができます。

<!--
#### Adding attachments
-->
#### 添付ファイルの追加

<!--
To add an attachment, a new attachment object can be created using the [Attachment constructor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6835.html). The Name, ContentType, and Data can be obtained and set using the methods on the new attachment. Once all the information has been set, the [AddAttachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7595.html) method on the [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) can be called with the newly created [Attachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6830.html) object to add the attachment. An example of adding attachments can be found at [Adding attachments](ProSnippets-Geodatabase#adding-attachments).

To set the data on the attachment, a memory stream must be created from the file on disk. One way of accomplishing this is described in [Obtaining a MemoryStream from a file](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Geodatabase#adding-attachments).
-->
添付ファイルを追加するには、[Attachment constructor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6835.html) を使用して新しい添付ファイル オブジェクトを作成します。Name、ContentType、Data は新しい添付ファイルのメソッドを使って取得、設定できます。すべての情報が設定されたら、新しく作成された[Attachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6830.html) オブジェクトを使って、[Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) の [AddAttachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7595.html) メソッドを呼び出し、添付ファイルを追加します。添付ファイルの追加の例は、[アタッチメントの追加](ProSnippets-Geodatabase#adding-attachments) に記載されています。

添付ファイルにデータを設定するには、ディスク上のファイルからメモリストリームを作成する必要があります。この方法の1つは、[ファイルからの MemoryStream の取得](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Geodatabase#adding-attachments) に記載されています。

<!--
#### Accessing attachments
-->
#### 添付ファイルへのアクセス

<!--
To get attachments, the [GetAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7599.html) method on the Row can be used. If there are no arguments passed in, all the attachments for that row are returned. If there is a list of attachment IDs passed in as the first argument, the attachments matching the IDs are returned. The second argument is a Boolean, which is used to specify whether or not the data of the attachment should be returned. For an example of accessing attachments, see [Updating attachments](ProSnippets-Geodatabase#updating-attachments).
-->
添付ファイルを取得するには、Row の [GetAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7599.html) メソッドを使用できます。引数が渡されていない場合は、その行のすべての添付ファイルが返されます。第1引数に添付ファイルの ID のリストが渡された場合は、ID に一致する添付ファイルが返されます。2 番目の引数は Boolean で、添付ファイルのデータを返すかどうかを指定するのに使われます。添付ファイルへのアクセスの例については、[添付ファイルの更新](ProSnippets-Geodatabase#updating-attachments) を参照してください。

<!--
#### Updating attachments
-->
#### 添付ファイルの更新

<!--
After getting the attachments from the row or feature, the getters and setters on the attachments can be used to set the Name, Content Type, and Data. Then, the updated attachment objects can be used to call [UpdateAttachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7607.html) on the [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) or [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html). For an example of accessing attachments, see [Updating attachments](ProSnippets-Geodatabase#updating-attachments).
-->
行やフィーチャから添付ファイルを取得した後、添付ファイルのゲッターとセッターを使って、Name、Content Type、Data を設定します。そして、更新された添付ファイル オブジェクトを使って、[Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) や [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) の [UpdateAttachment](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7607.html) を呼び出すことができます。添付ファイルへのアクセスの例については、[添付ファイルの更新](ProSnippets-Geodatabase#updating-attachments) を参照してください。

<!--
#### Deleting attachments
-->
#### 添付ファイルの削除

<!--
To delete an attachment, you need to get the attachment from the row first, and use [DeleteAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7597.html) on the [Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) or [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) by passing in a list of attachment IDs to be deleted. The return value is a dictionary of attachment IDs to the exception thrown when the deletion of the corresponding attachment failed. If the dictionary is empty, the requested attachments were deleted successfully. If no arguments are passed to [DeleteAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7597.html), all the attachments for that row are deleted. For an example of deleting attachments, see [Deleting attachments](ProSnippets-Geodatabase#deleting-attachments).
-->

<!--
### Attribute Rules
-->
### 属性ルール

<!--
[Attribute rules](https://pro.arcgis.com/en/pro-app/help/data/geodatabases/overview/an-overview-of-attribute-rules.htm) enhance the editing experience and improve data integrity for geodatabase datasets. They are user-defined rules that can be used to automatically populate attributes, restrict invalid edits during edit operations, and perform quality assurance checks on existing features. Geodatabases support calculation rules to automatically populate attributes, constraint rules to ensure quality data, and validation rules to review existing features.

To determine whether a geodatabase supports attribute rules, use the [`IsAttributeRuleSupported()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21913.html) method on the `Geodatabase` class.
-->
[属性ルール](https://pro.arcgis.com/en/pro-app/help/data/geodatabases/overview/an-overview-of-attribute-rules.htm) は、ジオデータベースのデータセットの編集作業を改善し、データの整合性を高めるものです。属性ルールは、属性を自動的に入力したり、編集操作中に無効な編集を制限したり、既存のフィーチャの整合チェックを行うために使用できる、ユーザ定義のルールです。ジオデータベースは、属性を自動的に入力する計算ルール、データの品質を保証する制約ルール、既存フィーチャを確認する検証ルールをサポートしています。

ジオデータベースが属性ルールをサポートしているかどうかを調べるには、`Geodatabase` クラスの [`IsAttributeRuleSupported()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21913.html) メソッドを使用します。

<!--
#### Attribute Rule Definitions
-->
#### 属性ルールの定義
<!--
Attribute rules are created as a property of feature classes or tables in the geodatabase.  As such, the attribute rules for a dataset can be obtained using the [GetAttributeRules](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17622.html) method on a `TableDefinition`. This returns a read only list of [AttributeRuleDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17346.html) objects.  You can choose to obtain all the attribute rules for a dataset, or you can retrieve the attribute rules of a particular rule type (calculation, constraint or validation).   Once you have the attribute rules you can interrogate their properties.  

Attribute rules have a name and description obtained using the [GetName](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17428.html) and [GetDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17356.html) methods. Use [GetAttributeRuleType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17354.html) to determine the [AttributeRuleType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21880.html). The details of the rule are defined with the script expression which can be retrieved via [GetScriptExpression](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17435.html) and you can determine which events trigger the rule by examining the [GetTriggeringEvents](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17493.html). Depending upon when the rule was authored it may be useful to determine the minimum Arcade version required to execute or evaluate the rule.  Use [GetMinimumArcadeVersion](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17423.html) to obtain this information.  

An error number, error message and severity can be defined for an attribute rule when it is created.  The [GetErrorNumber](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17375.html), [GetErrorMessage](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17373.html) and [GetSeverity](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17452.html) methods can be used to retrieve these. Status properties regarding evaluation can be retrieved using [GetIsBatch](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17403.html), [GetIsEnabled](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17416.html) or [GetExcludeFromClientEvaluation](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17390.html). 


The Pro SDK also provides routines to execute validation rules and batch calculation rules.  The classes for executing these attribute rules are shown in the diagram below.  More details are included in the document sections that follow.
-->
属性ルールはジオデータベースのフィーチャクラスまたはテーブルのプロパティとして作成されます。そのため、データセットの属性ルールは `TableDefinition` の [GetAttributeRules](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17622.html) メソッドを使用して取得できます。これは、[AttributeRuleDefinition](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17346.html) オブジェクトの読み取り専用リストを返します。データセットのすべての属性ルールを取得することもできますし、特定のルール タイプ（計算、制約、整合チェック）の属性ルールを取得することもできます。属性ルールを取得したら、そのプロパティを調べることができます。

属性ルールには、[GetName](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17428.html) メソッドと[GetDescription](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17356.html) メソッドを使用して取得した名前と説明があります。[GetAttributeRuleType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17354.html) を使用して、[AttributeRuleType](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21880.html) を決定します。ルールの詳細は、[GetScriptExpression](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17435.html) で取得できるスクリプト式で定義され、[GetTriggeringEvents](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17493.html) を調べることで、どのイベントがルールをトリガーするかを判断できます。ルールが作成された時期によっては、ルールの実行または評価に必要な Arcade の最小バージョンを確認することが役立ちます。 この情報を取得するには、[GetMinimumArcadeVersion](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17423.html) を使用します。

属性ルールの作成時に、エラー番号、エラーメッセージ、重大度を定義することができます。[GetErrorNumber](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17375.html)、[GetErrorMessage](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17373.html)、[GetSeverity](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17452.html) メソッドを使用して、これらを取得することができます。評価に関するステータス プロパティは、[GetIsBatch](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17403.html)、[GetIsEnabled](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17416.html)、[GetExcludeFromClientEvaluation](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17390.html) を使用して取得できます。

Pro SDK は、整合チェック ルールとバッチ計算ルールを実行するルーチンを提供します。これらの属性ルールを実行するためのクラスを以下の図に示します。詳細については、この後のドキュメントのセクションで説明します。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/AttributeRuleOMD.png "Attribute Rule Object Model Diagram")

<!--
#### The Attribute Rule Manager
-->
#### 属性ルールの管理

<!--
The central class for dealing with attribute rules in the Pro SDK is the [`AttributeRuleManager`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21900.html) class.  This object can be obtained by calling the [`GetAttributeRuleManager()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21912.html) method on the `Geodatabase` class.  The `IsAttributeRuleSupported()` method described above should be first checked to ensure that the geodatabase supports attribute rules.

There are several different types of attribute rules.  Immediate calculation and constraint rules are supported on multiple geodatabase types, and fire automatically when creating, updating, or deleting rows.

Some types of geodatabases support batch calculation and validation rules.  These rules are executed by calling the [`EvaluateInEditOperation()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic76334.html) [extension method](#namespaces-and-extension-methods) on the `AttributeRuleManager` class.  To determine if a database supports evaluation, the  [`IsEvaluationSupported()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21910.html) method should be called before proceeding.

-->

Pro SDK で属性ルールを扱うための中心となるクラスは [`AttributeRuleManager`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21900.html) クラスです。 このオブジェクトは、`Geodatabase` クラスの[`GetAttributeRuleManager()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21912.html) メソッドを呼び出すことで取得できます。 ジオデータベースが属性ルールをサポートしているかどうかは、まず上述の`IsAttributeRuleSupported()` メソッドをチェックする必要があります。

属性ルールにはいくつかの種類があります。 即時計算と制約ルールは、複数のジオデータベースタイプでサポートされており、行の作成、更新、削除の際に自動的に発行されます。

一部のジオデータベースでは、バッチ計算および検証ルールがサポートされています。これらのルールは、`AttributeRuleManager` クラスの [`EvaluateInEditOperation()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic76334.html) [拡張メソッド](#名前空間と拡張メソッド) を呼び出すことで実行されます。データベースが評価をサポートしているかどうかを判断するためには、事前に [`IsEvaluationSupported()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21910.html) メソッドを呼び出す必要があります。

<!--
#### Attribute Rule Evaluation
-->
#### 属性ルールの評価

<!--
The [`EvaluateInEditOperation()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic76334.html) method is used to execute attribute rules.  The parameters passed in to a call to `EvaluateInEditOperation()` are specified by the [`AttributeRuleEvaluationDescription` class](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic23321.html).  Supported combinations are enforced through the use of a limited number of constructors.
-->
属性ルールを実行するには、[`EvaluateInEditOperation()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic76334.html) メソッドを使用します。`EvaluateInEditOperation()` の呼び出しに渡されるパラメータは、[`AttributeRuleEvaluationDescription` クラス](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic23321.html) によって指定されます。 サポートされている組み合わせは、限られた数のコンストラクタを使用して適用されます。

<!--
| Property  | Description  |
| ------------- |:-------------|
| AttributeRuleType  | The [`AttributeRuleType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21880.html) parameter can be used to run batch calculation rules, validation rules, or both.
| Extent |   The extent parameter is used to control which features are evaluated. If missing, the entire extent is evaluated.
| Selections | A list of one of more selections, specifying the features to evaluate. The default value is an empty list.
| VersionEvaluationScope | The [`VersionEvaluationScope`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic25670.html) parameter specifies whether to evaluate all of the rows in the version, or only those rows that have been changed within that version.

-->
| プロパティ  | 説明  |
| ------------- |:-------------|
| AttributeRuleType  | [`AttributeRuleType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21880.html) パラメータは、バッチ計算ルール、検証ルール、またはその両方を実行するために使用できます。
| Extent |   エクステント パラメータは、どのフィーチャを評価するかを制御するために使用されます。見つからない場合は、エクステント全体が評価されます。
| Selections | 評価する機能を指定する、1 つ以上の選択項目のリストです。既定値は空のリストです。
| VersionEvaluationScope | [`VersionEvaluationScope`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic25670.html) パラメーターでは、バージョン内の全ての行を評価するか、あるいはそのバージョン内で変更された行のみを評価するかを指定します。

<!--
  The `EvaluateInEditOperation()` method returns an [`AttributeRuleEvaluationResult`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21894.html) object, which is used to determine the number of errors found.
-->
`EvaluateInEditOperation()` メソッドは、[`AttributeRuleEvaluationResult`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21894.html) オブジェクトを返し、検出されたエラーの数を判別するために使用されます。

<!--
##### Using the Asynchronous Service
-->
##### 非同期サービスの使用

<!--
When called on a feature service, the `EvaluateInEditOperation()` method makes a call to a REST endpoint, which runs synchronously.  This routine has low processing overhead.  Unfortunately, it is also susceptible to server timeouts if processing takes too long.  To work around this, the Evaluate REST endpoint provides an asynchronous version of this routine. Processing is offloaded from the Validation Server to the Geoprocessing Server. While this does cause a performance hit, the Geoprocessing Server is designed to handle long-running jobs and is not susceptible to timeouts. With this service, ArcGIS Pro will poll the service until the operation completes. Because many evaluation calls run against a large number of features, the asynchronous version is the default.

The [`ServiceSynchronizationType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic23333.html) parameter on `AttributeRuleEvaluationDescription` allows control over which version of the service is called.  This uses the [`ServiceSynchronizationType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75127.html) enum, which has two values: `Synchronous` and `Asynchronous`. It's important to note that from a C# developer's perspective, this routine is still a *synchronous* C# method, regardless of this parameter. Like other methods in the API, it blocks the current thread until the operation completes.

> If writing a [CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) application, use the `Evaluate()` base method on the `AttributeRuleManager` class. This routine provides its own transaction management; therefore, it cannot be issued inside an edit operation created by `Geodatabase.ApplyEdits()`.
-->
フィーチャ サービスで呼び出されると、`EvaluateInEditOperation()` メソッドは REST エンドポイントへの呼び出しを行い、同期して実行されます。このルーチンは処理のオーバーヘッドが少ないです。残念ながら、処理に時間がかかりすぎるとサーバーのタイムアウトの影響を受けやすくなります。この問題を回避するために、Evaluate REST エンドポイントはこのルーチンの非同期バージョンを提供しています。処理は、検証サーバーからジオプロセシング サーバーにオフロードされます。これによりパフォーマンスが低下しますが、ジオプロセシング サーバーは長時間実行されるジョブを処理するように設計されており、タイムアウトの影響を受けません。このサービスでは、操作が完了するまで ArcGIS Pro がサービスをポーリングします。多くの評価コールは多数のフィーチャに対して実行されるため、非同期バージョンがデフォルトとなっています。

`AttributeRuleEvaluationDescription` の [`ServiceSynchronizationType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic23333.html) パラメーターは、どのバージョンのサービスを呼び出すかを制御できます。これには 2 つの値を持つ [`ServiceSynchronizationType`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic75127.html) 列挙型を使用します。`Synchronous` と `Asynchronous` です。ここで重要なのは、C# 開発者の視点から見ると、このパラメーターに関わらず、このルーチンは *同期* C# メソッドであるということです。API の他のメソッドと同様に、操作が完了するまで現在のスレッドをブロックします。

> [CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) アプリケーションを書く場合は、`AttributeRuleManager` クラスの `Evaluate()` ベースメソッドを使用してください。このルーチンは独自のトランザクション管理を行うため，`Geodatabase.ApplyEdits()` で作成された編集操作の内部では発行できません。

<!--
#### Attribute Rule Errors
-->
#### 属性ルール エラー

<!--
If attribute rule validation fails, errors are written into a set of error tables.  Likewise, if a problem occurs with running a batch calculation rule, an error is also written to these tables.  There are four error tables that are used, based on the geometry of the source feature class or table.  These error tables are visible in the Pro user interface, and can also be accessed in the Pro SDK with the [`GetErrorTable()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21909.html) method on the `AttributeRuleManager`.   Once obtained, these tables can be read and queried like any other geodatabase table.  Each row in these tables represents an error.  

The [`CreateAttributeRuleError()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21905.html) routine takes a row from one of the error tables and uses it to generate an [`AttributeRuleError`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21884.html) object.  This object provides a more user-friendly view of the table.  One key piece of functionality is that this object can be used to fetch the features that caused the error to be created.  The `OriginClass` property returns the table or feature class name, which can be used to open the table using `Geodatabase.OpenDataset()`.  The `OriginGlobalID` or `OriginObjectID` properties on the `AttributeRuleError` class can be used to fetch the specific row that caused the error.

The attribute rule error tables are, for the most part, read-only.  New rows can only be created by running `EvaluateInEditOperation()` on features that fail validation.  Rows can only be deleting by fixing the underlying problem that caused the error feature and re-running `EvaluateInEditOperation()`.  The only update that can be made to these tables is to mark an error as an *exception*.  This is used to indicate to the system that the error represents an exceptional case, and shouldn’t be treated as an error.  Errors can be marked as exceptions by setting the `IsException` property on the `AttributeRuleError` class and then passing a list of these to the `UpdateErrorsInEditOperation()` extension method on the `AttributeRuleManager`.

> If writing a [CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) application, use the `UpdateErrors()` base method on the `AttributeRuleManager` class. This routine provides its own transaction management; therefore, it cannot be issued inside an edit operation created by `Geodatabase.ApplyEdits()`.

-->
属性ルールの検証に失敗すると、エラーが一連のエラーテーブルに書き込まれます。同様に、バッチ計算ルールの実行で問題が発生した場合も、これらのテーブルにエラーが書き込まれます。使用されるエラー テーブルは、ソースのフィーチャクラスまたはテーブルのジオメトリーに応じて4つあります。これらのエラーテーブルは Pro のユーザー インターフェースで見ることができ、Pro SDK でも `AttributeRuleManager` の [`GetErrorTable()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21909.html) メソッドでアクセスすることができます。これらのテーブルは取得後、他のジオデータベースのテーブルと同様に読み込んだりクエリーすることができます。これらのテーブルの各行はエラーを表しています。 

[`CreateAttributeRuleError()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21905.html) ルーチンは、エラーテーブルの1つから行を取り、それを使って [`AttributeRuleError`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic21884.html) オブジェクトを生成します。このオブジェクトはテーブルをよりユーザーフレンドリーに表示します。機能的に重要なのは、このオブジェクトを使って、エラーの原因となったフィーチャを取り出すことができることです。`OriginClass` プロパティはテーブルまたはフィーチャのクラス名を返します。これは `Geodatabase.OpenDataset()` を使ってテーブルを開くのに使用できます。 `AttributeRuleError` クラスの `OriginGlobalID` または `OriginObjectID` プロパティを使用すると、エラーの原因となった特定の行を取得することができます。

属性ルールのエラーテーブルは、ほとんどの場合、読み取り専用です。 検証に失敗したフィーチャに対して `EvaluateInEditOperation()` を実行することによってのみ、新しい行を作成することができます。行を削除するには、エラーの原因となった根本的な問題を解決し、`EvaluateInEditOperation()` を再度実行する必要があります。これらのテーブルにできる唯一の更新は、エラーを *例外* としてマークすることです。これは、そのエラーが例外的なケースであり、エラーとして扱うべきではないことをシステムに示すために使用されます。エラーを例外としてマークするには、`AttributeRuleError` クラスの `IsException` プロパティを設定して、そのリストを `AttributeRuleManager` の `UpdateErrorsInEditOperation()` エクステンションメソッドに渡します。

> [CoreHost](https://github.com/esri/arcgis-pro-sdk/wiki/proconcepts-CoreHost) アプリケーションを書く場合は、`AttributeRuleManager` クラスの `UpdateErrors()` ベースメソッドを使用してください。このルーチンは独自のトランザクション管理を行うので、`Geodatabase.ApplyEdits()` で作成された編集操作の中では発行できません。


添付ファイルを削除するには、まず行から添付ファイルを取得し、[Row](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7590.html) または [Feature](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6998.html) に対して、削除したい添付ファイルの ID のリストを渡して [DeleteAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7597.html) を使用する必要があります。戻り値は、対応する添付ファイルの削除に失敗したときにスローされる例外に対する添付ファイルの ID のディクショナリです。ディクショナリが空の場合、要求された添付ファイルは正常に削除されたことになります。[DeleteAttachments](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7597.html) に引数が渡されない場合、その行のすべての添付ファイルが削除されます。添付ファイルの削除の例については、[添付ファイルの削除](ProSnippets-Geodatabase#deleting-attachments)を参照してください。

<!--
### Contingent Values

[Contingent values](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/introduction-to-contingent-values.htm) are a data design feature that allows the values of one field to depend on the values of another field.
A field with a domain forces an editor to select from a valid list of values, but with contingent values, you can go a step further to limit the list of values based on other fields. Several fields are linked together in a field group and combinations of contingent values are defined within the field group. When editing, instead of seeing the entire list of domain values, you only see the contingent values.
Thus, contingent values help enforce data integrity by applying additional constraints to reduce the number of valid  inputs.

Contingent values can be accessed from the [`Contingency`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic29226.html) class using the `GetContingentValues()` method, which returns a dictionary of `ContingentValue` by the `FieldGroup` name.
The `ContingentValue` is a base class that defines a possible value for a field participating in a field group. 
A contingent value can be one of the following:

* `ContingentCodedValue` &mdash; A value from a coded value domain.
* `ContingentRangeValue` &mdash; Defines maximum and minimum range domain values.
* `ContingentAnyValue` &mdash; Indicates that any value in the field's domain is considered valid (as well as `null`).
* `ContingentNullValue` &mdash; Indicates that a `null` value is valid for the field.

A `FieldGroup` includes the names of the fields that support contingencies and their restrictions.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ContingencyOMD.png)  

The `GetContingencies()` method in the `TableDefinition` or `FeatureClassDefinition` class returns a list of `Contingency` applied in the dataset.
-->
### 条件値

[条件値](https://pro.arcgis.com/ja/pro-app/latest/help/data/geodatabases/overview/introduction-to-contingent-values.htm) はあるフィールドの値が他のフィールドの値に依存することを可能にするデータ設計機能です。  
ドメインを持つフィールドは、エディターに有効な値のリストから選択することを制限しますが、条件値では、さらに一歩進んで、他のフィールドに基づいて値のリストを制限することができます。いくつかのフィールドはフィールド グループでリンクされ、条件値の組み合わせはフィールド グループ内で定義されます。編集時には、ドメイン値のリスト全体が表示されるのではなく、条件値のみが表示されます。  
このように、条件値は有効な入力の数を減らすために追加の制約を適用することによって、データの整合性を強化するのに役立ちます。

[`Contingency`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic29226.html)クラスの `GetContingentValues()` メソッドを使用することで条件値にアクセスすることができます。このメソッドは、`FieldGroup` 名による `ContingentValue` の辞書を返します。  
`ContingentValue` は、FieldGroup に属するフィールドの可能な値を定義する基本クラスです。  
条件値は次のいずれかです。

* `ContingentCodedValue` &mdash; コード値ドメインの値
* `ContingentRangeValue` &mdash; 最大および最小範囲ドメイン値の定義
* `ContingentAnyValue` &mdash; フィールドのドメインに含まれる任意の値が有効であるとみなされることを示す（`null`も同様）
* `ContingentNullValue` &mdash; `null` 値がフィールドに対して有効であることを示す

`FieldGroup` には、条件値をサポートするフィールド名とその制限が含まれます。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ContingencyOMD.png) 

`TableDefinition` または `FeatureClassDefinition` クラスの `GetContingencies()` メソッドは、データセットに適用された `Contingency` のリストを返します。

```C#
using (TableDefinition tableDefinition = table.GetDefinition())
{
  IReadOnlyList<Contingency> contingencies = tableDefinition.GetContingencies();
  foreach (Contingency contingency in contingencies)
  {
    // Field group 
    FieldGroup filedGroup = contingency.FieldGroup;
    string fieldGroupName = filedGroup.Name;
    IReadOnlyList<string> fieldInFieldGroup = filedGroup.FieldNames;
    bool isEditRestriction = filedGroup.IsRestrictive;

    int contingencyId = contingency.ID;
    Subtype subtype = contingency.Subtype;
    bool isContingencyRetired = contingency.IsRetired;

    // Contingent values 
    IReadOnlyDictionary<string, ContingentValue> contingentValuesByFieldName = contingency.GetContingentValues();
    foreach (KeyValuePair<string, ContingentValue> contingentValueKeyValuePair in contingentValuesByFieldName)
    {
      string attributeFieldName = contingentValueKeyValuePair.Key;

      // Contingent value type associated with the attribute field
      ContingentValue contingentValue = contingentValueKeyValuePair.Value;

      switch (contingentValue)
      {
        case ContingentCodedValue contingentCodedValue:
          string codedValueDomainName = contingentCodedValue.Name;
          object codedValueDomainValue = contingentCodedValue.CodedValue;
          break;
        case ContingentRangeValue contingentRangeValue:
          object rangeDomainMaxValue = contingentRangeValue.Max;
          object rangeDomainMinValue = contingentRangeValue.Min;
          break;
        case ContingentAnyValue contingentAnyValue:
          // Any value type
          break;
        case ContingentNullValue contingentNullValue:
          // Null value
          break;
      }
    }
  }
}

```

<!--
Additionally, the [`Table.GetContingentValues`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic29275.html) method retrieves a list of potential contingent values for a given `RowBuffer` and attribute field.
-->

さらに、[`Table.GetContingentValues`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic29275.html) メソッドは、与えられた `RowBuffer` と属性フィールドの潜在的な条件値のリストを取得します。

```C#
using (RowBuffer rowBuffer = parcels.CreateRowBuffer())
{
  IReadOnlyDictionary<FieldGroup, IReadOnlyList<ContingentValue>> possibleZonings = parcels.GetContingentValues(rowBuffer, "Zone");
  IEnumerable<FieldGroup> possibleFieldGroups = possibleZonings.Keys;
  foreach (FieldGroup possibleFieldGroup in possibleFieldGroups)
  {
    IReadOnlyList<ContingentValue> possibleZoningValues = possibleZonings[possibleFieldGroup];
  }
}
```

<!--
The [`Table.ValidateContingencies`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic29276.html) method validates a row against contingent values and returns the `ContingencyValidationResult`, which provides information about matched (valid) and violated (invalid) contingency constraints.

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ContingencyValidation.png)  
-->

[Table.ValidateContingencies] メソッドは、行を条件値に対して検証し、`ContingencyValidationResult` を返します。この結果には、一致した (有効な) 条件および反した (無効な) 条件に関する情報が含まれます。

```C#
using (RowBuffer rowBuffer = parcels.CreateRowBuffer())
{
  // Insert values in a row buffer
  rowBuffer["Zone"] = "Business";
  rowBuffer["TaxCode"] = "TaxB";

  // Validate contingency values of the parcels' row 
  ContingencyValidationResult contingencyValidationResult = parcels.ValidateContingencies(rowBuffer);

  // Valid contingencies
  IReadOnlyList<Contingency> matchedContingencies = contingencyValidationResult.Matches;
  if (matchedContingencies.Count > 0)
  {
    // Create a row with valid contingency values
    parcels.CreateRow(rowBuffer);
  }

  // Invalid contingencies
  IReadOnlyList<ContingencyViolation> violatedContingencies = contingencyValidationResult.Violations;
  foreach (ContingencyViolation contingencyViolation in violatedContingencies)
  {
    ContingencyViolationType violationType = contingencyViolation.Type;
    Contingency violatedContingency = contingencyViolation.Contingency;
  }
}
```

<!--
> A `Contingency` can be retired. When it retires, it should remain in existing data but not be available for editing.
-->

> `Contingency` は廃止することができます。廃止されると、既存のデータには残りますが、編集には利用できなくなります。

<!--
## Editing datastores
-->
## データストアの編集

<!--
The ArcGIS.Core.Data API provides support for performing multiple edits as a single transaction (also known as long transactions). The following are the two modes under which editing in a transaction can be accomplished:

* Editing in addin mode
* Editing in standalone mode
-->
ArcGIS.Core.Data API は、複数の編集を 1 つのトランザクションとして実行することをサポートしています（ロングトランザクションとも呼ばれます）。トランザクションでの編集には、以下の 2 つのモードがあります。

* アドイン モードでの編集
* スタンドアロン モードでの編集

<!--
### Editing in add-in mode
-->
### アドイン モードでの編集

<!--
This is the normal mode of performing edits in a transaction while authoring add-ins for ArcGIS Pro. The [EditOperation](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic9482.html) class provides the support for editing in a transaction in ArcGIS Pro. For more details, see [Advanced Editing](ProConcepts-Editing#advanced-editing) in the ArcGIS Pro ProConcepts Editing documentation.
-->
これは、ArcGIS Pro のアドインをオーサリングする際にトランザクションで編集を実行する通常のモードです。[EditOperation](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic9482.html) クラスは、ArcGIS Pro でのトランザクション内の編集のサポートを提供します。詳細については、ArcGIS Pro ProConcepts Editing ドキュメントの [高度な編集](ProConcepts-Editing#advanced-editing) を参照してください。

<!--
### Editing in stand-alone mode
-->
### スタンドアロン モードでの編集

<!--
When the ArcGIS.Core API is used outside ArcGIS Pro (for example, in a console application) using the [ArcGIS.CoreHost](proconcepts-CoreHost) API support, it is referred to as stand-alone mode. In this mode, when performing edits in a transaction, the [ArcGIS.Core.Data.Geodatabase.ApplyEdits](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html) method should be used.
-->
ArcGIS.Core API が [ArcGIS.CoreHost](proconcepts-CoreHost) API サポートを使用して ArcGIS Pro の外部（コンソール アプリケーションなど）で使用される場合、これをスタンドアロン モードと呼びます。このモードでは、トランザクションで編集を実行する場合、[ArcGIS.Core.Data.Geodatabase.ApplyEdits](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html) メソッドを使用する必要があります。

```cs
geodatabase.ApplyEdits(() =>
{
  using (RowBuffer rowBuffer = citiesTable.CreateRowBuffer())
  {
    rowBuffer["State"] = "Colorado";

    rowBuffer["Name"] = "Fort Collins";
    rowBuffer["Population"] = 167830;
    citiesTable.CreateRow(rowBuffer).Dispose();

    rowBuffer["Name"] = "Denver";
    rowBuffer["Population"] = 727211;
    citiesTable.CreateRow(rowBuffer).Dispose();

    // etc.
  }
});
```

<!--
As shown in the above example, the `ApplyEdits` method takes an Action delegate, which encapsulates all the edits that must be performed in a transaction. The transaction is commited only if there are no exceptions thrown during the execution of the Action delegate. If there is any unhandled exception thrown during the execution, all the edits made up to that point are rolled back, and the transaction is aborted.

Enterprise geodatabases automatically default to using versioned edit sessions.  If you wish to edit non-versioned data, you should use the `ApplyEdits` overload that takes an additional Boolean parameter to indicate that a non-versioned edit sessions should be used.
-->
上の例で示したように、`ApplyEdits` メソッドは Action デリゲートを受け取ります。Action デリゲートは、トランザクション内で実行しなければならないすべての編集をカプセル化します。トランザクションは、Action デリゲートの実行中にスローされる例外がない場合にのみコミットされます。実行中に処理されない例外が発生した場合は、それまでに行われたすべての編集がロールバックされ、トランザクションは中止されます。

Enterprise ジオデータベースは、デフォルトでバージョン管理された編集セッションを使用するように自動的に設定されます。バージョン管理されていないデータを編集したい場合は、バージョン管理されていない編集セッションを使用することを示す追加のBoolean パラメーターを持つ `ApplyEdits` オーバーロードを使用する必要があります。

```cs
// The non-versioned edit of States feature class that participates in a composite relationship 
geodatabase.ApplyEdits(() =>
{
  using (Table table = geodatabase.OpenDataset<FeatureClass>("States"))
  {
    using (RowCursor cursor = table.Search(queryFilter, false))
    {
      if (cursor.MoveNext())
      {
        using (Feature feature = (Feature)cursor.Current)
        {
          feature["Name"] = "CA";
          feature.Store();
        }
      }
    }
  }
}, false);
```

<!--
Mixing edits against both versioned and unversioned data is a single edit session is not recommended.

The following are the differences between how [EditOperation.ExecuteAsync](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic9521.html) and [Geodatabase.ApplyEdits](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html) work:

* The ApplyEdits method can only be used to make edits within a single geodatabase, while the ExecuteAsync on the EditOperation allows interleaving edits to multiple geodatabases.
* Unlike ExecuteAsync, ApplyEdits does not support Undo/Redo functionality.
* While ExecuteAsync requires a SaveEdits or DiscardEdits call to close the edit session, ApplyEdits implicitly closes both the edit session and edit operation.
* ApplyEdits does not support updating the map.

It should be noted that ApplyEdits is intended for editing outside ArcGIS Pro. For all editing in an add-in, EditOperation should be used.

-->
1 つの編集セッションで、バージョン管理されたデータとバージョン管理されていないデータの両方に対する編集を混在させることは推奨されません。

[EditOperation.ExecuteAsync](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic9521.html) と [Geodatabase.ApplyEdits](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html) の動作の違いを以下に示します。

* ApplyEdits メソッドは、単一のジオデータベース内の編集にのみ使用できますが、EditOperation の ExecuteAsync は、複数のジオデータベースへの編集のインターリーブを可能にします。
* ExecuteAsync とは異なり、ApplyEdits は Undo/Redo 機能をサポートしません。
* ExecuteAsync は、編集セッションを終了するために SaveEdits または DiscardEdits 呼び出しを必要としますが、ApplyEdits は、編集セッションと編集操作の両方を暗黙的に終了します。
* ApplyEdits は、マップの更新をサポートしません。

ApplyEdits は、ArcGIS Pro の外部での編集を目的としていることに注意してください。アドインでのすべての編集には、EditOperation を使用する必要があります。

<!--
#### Editing with Insert Cursors
-->
#### 挿入カーソルによる編集

<!--
If a stand-alone CoreHost application is inserting a large number of rows, use the [InsertCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28917.html) class. This is guaranteed to perform at least as good as the technique shown above. Depending on the kind of feature class or table being used, it has the potential to be many times faster. Some examples of tables that do *not* perform faster are annotation and dimensioning feature classes, tables that partipate in composite relationships, and tables with attachments.
-->
スタンドアロンの CoreHost アプリケーションで大量の行を挿入する場合は、[InsertCursor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28917.html) クラスを使用してください。これは、上記の手法と同等以上のパフォーマンスが保証されています。使用するフィーチャクラスやテーブルの種類によっては、何倍も速くなる可能性があります。速くならないテーブルの例としては、アノテーションやディメンションのフィーチャクラス、コンポジット リレーションシップクラスに参加するテーブル、添付ファイルのあるテーブルなどがあります。

```cs
geodatabase.ApplyEdits(() =>
{
  using (InsertCursor insertCursor = citiesTable.CreateInsertCursor())
  using (RowBuffer rowBuffer = citiesTable.CreateRowBuffer())
  {
    rowBuffer["State"] = "Colorado";

    rowBuffer["Name"] = "Fort Collins";
    rowBuffer["Population"] = 167830;
    insertCursor.Insert(rowBuffer);

    rowBuffer["Name"] = "Denver";
    rowBuffer["Population"] = 727211;
    insertCursor.Insert(rowBuffer);

    // Insert more rows here
    // A more realistic example would be reading source data from a file

    insertCursor.Flush();
  }
});
```


<!--
#### Editing with Update Cursors

The `UpdateCursor` class is designed to update rows fast. It is guaranteed to deliver performance at least as good as making repeated calls to `Table.CreateRow()` and `Row.Store()` methods. In many cases, its performance may be significantly better. 
-->

#### 更新カーソルによる編集

`UpdateCursor` クラスは、行を高速に更新するように設計されています。少なくとも、`Table.CreateRow()` メソッドと `Row.Store()` メソッドを繰り返し呼び出すのと同等以上のパフォーマンスが保証されています。多くの場合、そのパフォーマンスは大幅に向上するでしょう。

```C#
using (UpdateCursor updateCursor = citiesTable.CreateUpdateCursor(queryFilter, false))
{
  if (updateCursor.MoveNext())
  {
    using (Row row = updateCursor.Current)
    {
      int stateIndex = row.FindField("State");
      row[stateIndex] = "Colorado";

      updateCursor.Update(row);
    }
  }
}
```
<!--
Update cursors should be used within an edit operation callback when used in an ArcGIS Pro add-in. For stand-alone CoreHost applications, update cursor usage should be enclosed within a call to [`Geodatabase.ApplyEdits`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html).
-->

ArcGIS Pro アドインで使用する場合、更新カーソルは編集操作のコールバック内で使用する必要があります。スタンドアロンの CoreHost アプリケーションでは、更新カーソルの使用は [`Geodatabase.ApplyEdits`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7093.html) の呼び出し内に囲む必要があります。
<!--
## Miscellaneous topics
-->
## その他のトピック

<!--
### Executing SQL
-->
### SQL の実行

<!--
If a database supports a native programming language such as SQL, statements may be executed using the static [`ExecuteStatement`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6935.html) method on the [`DatabaseClient`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6929.html) class. The statement can be any DDL (data definition language) or DML (data manipulation language) statement but cannot return any result sets. The syntax for the SQL is as required by the underlying database.
-->
データベースが SQL などのネイティブ プログラミング言語をサポートしている場合、[`DatabaseClient`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6929.html) クラスの静的な [`ExecuteStatement`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic6935.html) メソッドを使ってステートメントを実行することができます。ステートメントは DDL（データ定義言語）や DML（データ操作言語）ステートメントであれば何でも構いませんが、結果セットを返すことはできません。SQL の構文は、ベースとなるデータベースで要求されるとおりです。

<!--
### MCT exclusions
-->
### MCT の除外項目

<!--
As explained previously, all methods in the ArcGIS.Core.Data API must be invoked on the Main CIM Thread (MCT). However, some exclusions exist. [ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) and [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) can be constructed on any thread; however, [Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) and [Select](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7716.html) using the QueryFilter still have to be called on the MCT.

When in doubt, refer to the triple-slash document to determine whether the method can be invoked on any thread.
-->
先に説明したように、ArcGIS.Core.Data API のすべてのメソッドは、メイン CIM スレッド（MCT）で呼び出されなければなりません。ただし、いくつかの除外事項が存在します。[ArcGIS.Core.Data.SpatialQueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7679.html) および [ArcGIS.Core.Data.QueryFilter](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7540.html) はどのスレッドでも構築できますが、QueryFilter を使用した [Search](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7715.html) および [Select](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7716.html) は、MCT で呼び出す必要があります。

疑わしい場合は、トリプルスラッシュのドキュメントを参照して、そのメソッドを任意のスレッドで呼び出すことができるかどうかを判断してください。

<!--
### Unique instancing
-->
### ユニークなインスタンス化

<!--
If you have previously developed code in ArcObjects that depends on the unique instancing characteristics of the Geodatabase API, you can use the Handle property on the ArcGIS.Core.Data API to implement the equivalent logic in the Pro SDK. The Handle can be used for efficient use as a dictionary key and for equality checks equivalent to comparing the pointers in ArcObjects. 

As previously mentioned in the opening Architecture section, remember to explicitly Dispose unmanaged resources.  For example, avoid code like the following:  
-->
以前に ArcObjects で Geodatabase API の固有のインスタンス化特性に依存するコードを開発したことがある場合、ArcGIS.Core.Data API の Handle プロパティを使用して、Pro SDK に同等のロジックを実装することができます。Handle は、ディクショナリキーとして効率的に使用したり、ArcObjects のポインターを比較するのと同等の等価チェックに使用できます。

アーキテクチャ セクションの冒頭で述べたように、アンマネージリソースを明示的に Dispose することを忘れないでください。 例えば、以下のようなコードは避けてください。
```cs
  if (row.GetTable().Handle == _handle)
  {
    //etc.
  }
```
<!--
when evaluating an object’s handle . This code will instantiate a managed Core.Data table instance whose reference to unmanaged resources will not be released until it is garbage collected. This could also have additional negative consequences if the code were being called in a loop that was creating millions of table instances that were not being disposed and had to be garbage collected.
 
Instead, an explicit reference to the table should be acquired each time and disposed after its Handle property has been evaluated.
-->
<!--オブジェクトのハンドルを評価するとき。-->
このコードは、管理された Core.Data テーブルインスタンスをインスタンス化します。このテーブルインスタンスは、ガベージコレクションされるまで、アンマネージリソースへの参照が解放されません。このコードが、破棄されずにガベージコレクションされなければならない何百万ものテーブルインスタンスを生成するループの中で呼び出されていた場合には、さらに悪い結果になる可能性もあります。
 
その代わりに、テーブルへの明示的な参照を毎回取得し、Handle プロパティが評価された後に破棄する必要があります。
 
```cs
  using (Table table = row.GetTable())
  {
    if (table.Handle == _handle)
    {
      // etc.
    }
  }
```

<!--
Although the `Row` and `Feature` classes have a `Handle` property, these values can not be used for equivalency checks.  This is because different `Row` objects referring to the same underlying database row can be created using different `RowCursor` objects, and a recycling `RowCursor` object will use the same `Row` to refer to multiple underlying database rows.
-->
`Row` クラスと `Feature` クラスには `Handle` プロパティがありますが、これらの値を等価性チェックに使用することはできません。これは、同じベースとなるデータベースの行を参照する異なる `Row` オブジェクトは、異なる `RowCursor` オブジェクトを使用して作成でき、リサイクルされた `RowCursor` オブジェクトは同じ `Row` を使用して複数のベースとなるデータベースの行を参照するためです。


<!--
### Using Geodatabase objects with Geoprocessing
-->
### ジオプロセシングでのジオデータベース オブジェクトの使用

<!--
There are times when you will wish to use the [Geoprocessing API](ProConcepts-Geoprocessing) with geodatabase objects.  For example, if you wish to perform a DDL (data definition language) operation with a datastore or dataset that is not supported by the DDL API, you will need to use Geoprocessing. The [`Datastore.GetPath()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17393.html) and [`Dataset.GetPath()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28462.html) routines can be used to provide a path to these objects.
-->
ジオデータベース オブジェクトで [Geoprocessing API](ProConcepts-Geoprocessing) を使用したい場合があります。例えば、DDL API でサポートされていないデータストアやデータセットに対して DDL（データ定義言語）操作を行いたい場合には、ジオプロセシングを使用する必要があります。これらのオブジェクトへのパスを提供するために、[`Datastore.GetPath()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic17393.html) および [`Dataset.GetPath()`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic28462.html) ルーチンを使用することができます。


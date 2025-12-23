<!--
The DDL API is used to create and delete geodatabases and geodatabase schema objects.
-->
DDL API は、ジオデータベースおよびジオデータベース スキーマ オブジェクトの作成と削除に使用されます。

```
Language:      C#
Subject:       Geodatabase DDL
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          10/30/2025
ArcGIS Pro:    3.6
Visual Studio: 2022
```
<!----
---
scriban: false
---
-->

<!-- Do not remove this sub-title -->
<!--
#### In this topic
-->
#### トピック

<!-- TO DO: Create a list of relative links for the sub-topics in this section.  For example:-->

<!--
* [Introduction](#introduction)</br>
* [General Usage](#general-usage)</br>
  * [Tokens](#tokens)</br>
* [Tables and Feature Classes](#tables-and-feature-classes)</br>
  * [Creating Tables and Feature Classes](#creating-tables-and-feature-classes)</br>
  * [Modifying and Renaming Tables and Feature Classes](#modifying-and-renaming-tables-and-feature-classes)</br>
  * [Adding or Removing Fields](#adding-or-removing-fields)</br>
  * [Modifying Existing Fields](#modifying-existing-fields)</br>
  * [Deleting Tables and Feature Classes](#deleting-tables-and-feature-classes)</br>
* [Domains](#domains)</br>
  * [Creating domains](#creating-domains)</br>
  * [Modifying and Renaming domains](#modifying-and-renaming-domains)</br>
* [Feature Datasets](#feature-datasets)</br>
* [Annotation](#annotation)</br>
  * [Creating Annotation Feature Classes](#creating-annotation-feature-classes)</br>
  * [Modifying and Renaming Annotation Feature Classes](#modifying-and-renaming-annotation-feature-classes)</br>
  * [Deleting Annotation Feature Classes](#deleting-annotation-feature-classes)</br>
* [Dimension](#dimension)</br>
  * [Creating Dimension Feature Classes](#creating-dimension-feature-classes)</br>
  * [Modifying and Renaming Dimension Annotation Feature Classes](#modifying-and-renaming-dimension-feature-classes)</br>
  * [Deleting Dimension Feature Classes](#deleting-dimension-feature-classes)</br>
* [Subtypes](#subtypes)</br>
  * [Enabling Subtype Support](#enabling-subtype-support)</br>
  * [Modifying Subtypes](#modifying-subtypes)</br>
  * [Disabling Subtype Support](#disabling-subtype-support)</br>
* [Relationships](#relationships)</br>
  * [Creating Relationship Classes](#creating-relationship-classes)</br>
  * [Creating Attributed Relationship Classes](#creating-attributed-relationship-classes)</br>
  * [Modifying Relationship classes](#modifying-relationship-classes)</br>
  * [Deleting Relationship Classes](#deleting-relationship-classes)</br>
* [Indexes](#indexes)</br>
  * [Creating Attribute Indexes](#creating-attribute-indexes)</br>
  * [Creating Spatial Indexes](#creating-spatial-indexes)</br>
  * [Deleting Indexes](#deleting-indexes)</br>  
* [Geodatabases](#geodatabases)</br>
  * [File Geodatabases](#file-geodatabases)</br>
  * [Mobile Geodatabases](#mobile-geodatabases)</br>
  * [Memory Geodatabases](#memory-geodatabases)</br>
-->
* [導入](#導入)</br>
* [一般的な使い方](#一般的な使い方)</br>
  * [トークン](#トークン)</br>
* [テーブルとフィーチャクラス](#テーブルとフィーチャクラス)</br>
  * [テーブルとフィーチャクラスの作成](#テーブルとフィーチャクラスの作成)</br>
  * [テーブルとフィーチャクラス変更と名前の変更](#テーブルとフィーチャクラスの変更と名前の変更)</br>
  * [フィールドの追加または削除](#フィールドの追加または削除)</br>
  * [既存フィールドの変更](#既存フィールドの変更)</br>
  * [テーブルとフィーチャクラスの削除](#テーブルとフィーチャクラスの削除)</br>
* [ドメイン](#ドメイン)</br>
  * [ドメインの作成](#ドメインの作成)</br>
  * [ドメインの変更と名前変更](#ドメインの変更と名前変更)</br>
* [フィーチャ データセット](#フィーチャ-データセット)</br>
* [アノテーション](#アノテーション)</br> 
  * [アノテーション フィーチャクラスの作成](#アノテーション-フィーチャクラスの作成)</br>
  * [アノテーション フィーチャクラスの変更と名前変更](#アノテーション-フィーチャクラスの変更と名前変更)</br>
  * [アノテーション フィーチャクラスの削除](#アノテーション-フィーチャクラスの削除)</br>
* [ディメンション](#ディメンション)</br>
  * [ディメンション フィーチャクラスの作成](#ディメンション-フィーチャクラスの作成)</br>
  * [ディメンション フィーチャクラスの変更と名前変更](#ディメンション-フィーチャクラスの変更と名前変更)</br>
  * [ディメンション フィーチャクラスの削除](#ディメンション-フィーチャクラスの削除)</br>
* [サブタイプ](#サブタイプ)</br>
  * [サブタイプのサポートの有効化](#サブタイプのサポートの有効化)</br>
  * [サブタイプの変更](#サブタイプの変更)</br>
  * [サブタイプのサポートの無効化](#サブタイプのサポートの無効化)</br>
* [リレーションシップ](#リレーションシップ)</br>
  * [リレーションシップ クラスの作成](#リレーションシップ-クラスの作成)</br>
  * [属性付きリレーションシップ クラスの作成](#属性付きリレーションシップ-クラスの作成)</br>
  * [リレーションシップ クラスの変更](#リレーションシップ-クラスの変更)</br>
  * [リレーションシップ クラスの削除](#リレーションシップ-クラスの削除)</br>
* [インデックス](#インデックス)</br>
  * [属性インデックスの作成](#属性インデックスの作成)</br>
  * [空間インデックスの作成](#空間インデックスの作成)</br>
  * [インデックスの削除](#インデックスの削除)</br> 
* [ジオデータベース](#ジオデータベース)</br>
  * [ファイル ジオデータベース](#ファイル-ジオデータベース)</br>
  * [モバイル ジオデータベース](#モバイル-ジオデータベース)</br>
  * [メモリ ジオデータベース](#メモリ-ジオデータベース)</br>

<!-- Do not delete the asterisk. It is a line formatting. -->

***

<!-- TO DO: Write your concept content here. Use the tool bar at the top of this wiki editor to create links, images, code blocks, formatting, etc.-->
<!-- Refer to https://devtopia.esri.com/ArcGISPro-SDK/knowledge-base/wiki/ArcGIS-Pro-SDK-Contribution-Guide for detailed help on working on these pages. -->

<!--
## Introduction
-->
## 導入

<!--
The ArcGIS Pro SDK provides a limited amount of geodatabase DDL (data definition language) functionality.

The following functionalities are available on the specified geodatabase types.
-->
ArcGIS Pro SDK は、限られたジオデータベースの DDL（データ定義言語）機能を提供します。

以下の機能は、指定されたジオデータベース タイプで使用できます。

<!--
| Capability | File Geodatabase | Mobile Geodatabase | Enterprise Geodatabase | Memory Geodatabase |
| -----------| -----------------| -------------------| ---------------------- | ------------------ |
| Tables (create, modify, rename, delete) |✔ | ✔ | ✔ | ✔ |
| Feature classes (create, modify, rename, delete) | ✔ | ✔ | ✔ | ✔ |
| Feature datasets (create, changing contents, rename, delete)| ✔ | ✔ | ✔ | |
| Domains (create, modify, rename, delete) | ✔ | ✔ | ✔ | ✔ |
| Annotation feature classes (create, modify, rename, delete) | ✔ | ✔ | ✔ | |
| Dimension feature classes (create, modify, rename, delete) | ✔ | ✔ | ✔ | ✔ |
| Subtypes (create, modify, delete) |✔ |✔ |✔ |✔ |
| Relationship classes (create, modify, rename, delete) |✔ |✔ | ✔| |
| Indexes (create, delete) |✔ |✔ |✔ | |
| Geodatabases (create, delete) | ✔ | ✔ | | ✔ |

-->
| 機能 | ファイル ジオデータベース | モバイル ジオデータベース |エンタープライズ ジオデータベース | メモリ ジオデータベース |
| -----------| -----------------| -------------------| ---------------------- | ------------------ |
| テーブル（作成、変更、名前の変更、削除）| ✔ | ✔ | ✔ | ✔ |
| フィーチャクラス（作成、変更、名前の変更、削除）| ✔ | ✔ | ✔ | ✔ |
| フィーチャ データセット（作成、コンテンツの変更、名前の変更、削除）| ✔ | ✔ | ✔ | |
| ドメイン（作成、変更、名前の変更、削除）| ✔ | ✔ | ✔ | ✔ |
| アノテーション フィーチャクラス（作成、変更、名前の変更、削除）| ✔ | ✔ | ✔ | |
| ディメンション フィーチャクラス (作成、変更、名前の変更、削除) | ✔ | ✔ | ✔ | ✔ |
| サブタイプ（作成、変更、削除）| ✔ | ✔ | ✔ | ✔ |
| リレーションシップ クラス（作成、変更、名前の変更、削除）| ✔ | ✔ | ✔ | |
| インデックス | ✔ | ✔ | ✔ | |
| ジオデータベース（作成と削除） | ✔ | ✔ | | ✔ |

<!--
No DDL operations are supported on other geodatabase or datastore types.  

This API supports the most-commonly used DDL operations. Additional DDL operations must be performed using the geoprocessing API [Geoprocessing API](ProConcepts-Geoprocessing).

All of the classes described here can be found in the `ArcGIS.Core.Data.DDL` namespace.
-->
他のジオデータベースやデータストア タイプに対する DDL 操作はサポートされていません。 

この API は、最もよく使用される DDL 操作をサポートしています。[Geoprocessing API](ProConcepts-Geoprocessing) を使用して追加の DDL 操作を実行する必要があります。

ここで説明するすべてのクラスは、`ArcGIS.Core.Data.DDL` 名前空間で見つけることができます。

<!--
> <em><strong>For best results, remove the dataset from the map before making any Data Definition Language (DDL) changes. After you finish the DDL operation, add the dataset back to the map. Do not perform DDL operations on a dataset while it is open in the map.
</strong></em>
-->

> <em><strong>最良の結果を得るには、データ定義言語 (DDL) を変更する前に、マップからデータセットを削除します。DDL 操作が完了したら、データセットをマップに戻します。マップ内でデータセットが開いている間は、データセットに対して DDL 操作を実行しないでください。
</strong></em>

<!--
## General Usage
-->
## 一般的な使い方

<!--
As with most of the geodatabase API, the classes and methods detailed here are intended to be called on the Main CIM Thread (MCT) as described in [ProConcepts-Geodatabase](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase).

The DDL routines follow a common pattern.  A `Description` class is used to specify the schema object to be created, modified, or deleted.  For example, a [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) describes a table.  One of the properties of a table description is a list of [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) objects to specify the fields.
-->
ほとんどのジオデータベース API と同様に、ここで詳述されているクラスとメソッドは、[ProConcepts-ジオデータベース](https://github.com/esrijapan/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase) で説明されているように、メイン CIM スレッド（MCT）で呼び出されることを意図しています。

DDL ルーチンは共通のパターンに従います。`Description` クラスは、作成、変更または削除されるスキーマオブジェクトを指定するために使用されます。例えば，[`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) はテーブルを記述します。テーブルの記述のプロパティの1つは、フィールドを指定するための [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) オブジェクトのリストです。

```C#
// Create a FieldDescription for the InspectionDate field
FieldDescription inspectionDateFieldDescription = new FieldDescription("InspectionDate", FieldType.Date)
{
  AliasName = "Inspection Date"
};
```

<!--
Generally, Description objects are either hand-created using a set of properties, or are created using an existing schema object.
-->
一般的に、Description オブジェクトはプロパティのセットを使用して手作業で作成されるか、既存のスキーマオブジェクトを使用して作成されます。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/DescriptionOMD.png "Description object model diagram (open in new tab or window to enlarge)")

<!--
Schema modifications are made using a [`SchemaBuilder`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40912.html) object, which is constructed with a `Geodatabase`.  File, mobile, enterprise, and memory geodatabases support schema operations.
-->
スキーマの変更は [`SchemaBuilder`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40912.html) オブジェクトを使用して行われますが、このオブジェクトは `Geodatabase` を用いて構築されます。スキーマの操作は、ファイ/モバイル/エンタープライズ/メモリー ジオデータベースに対応しています。

```C#
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);
```

<!--
DDL operations for creation are enqueued with the schema builder using a set of calls to `Create` methods.
-->
作成のための DDL 操作は、`Create` メソッドへの一連の呼び出しを使用して、スキーマ ビルダーでキューに入れられます。

```C#
// Add the creation of the table to our list of DDL tasks
schemaBuilder.Create(tableDescription);
```

<!--
The set of DDL operations is then executed with a call to [`Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html).  If the process fails, the [`ErrorMessages`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40935.html) property can be queried to find out what went wrong.
-->
その後、[`Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) を呼び出すことで、一連の DDL 操作が実行されます。処理が失敗した場合には、[`ErrorMessages`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40935.html) プロパティをクエリして、何が問題だったのかを知ることができます。

```C#
// Execute the DDL
bool success = schemaBuilder.Build();
```

<!--
DDL routines can fail for the same reason that the equivalent geoprocessing tool can do so. For example, if a table has outstanding edits, you cannot delete it.

In terms of failures, the `Build` operation is not guaranteed to be atomic.  For example, consider a build operation that creates two tables.  If the second table creation fails, the first table would still be created.  It is the responsibility of the caller to check the `ErrorMessages` property and do any required clean-up in the case of failure.  In the example above, if the second table creation fails, the caller may wish to delete the first table in subsequent DDL operations.

The same `SchemaBuilder` object can be used for multiple sets of DDL operations, each executed by a call to `Build`. If `Build` is called multiple times, only messages from the most recent call can be retrieved with the `ErrorMessages` property.
-->
DDL ルーチンは、同等のジオプロセシングツールと同じ理由で失敗することがあります。例えば、テーブルに未処理の編集がある場合、そのテーブルを削除することはできません。

失敗という点では、`Build` 操作はアトミックであることが保証されていません。例えば、2つのテーブルを作成するビルド操作を考えてみましょう。2つ目のテーブル作成に失敗しても、1つ目のテーブルは作成されてしまいます。失敗した場合に `ErrorMessages` プロパティをチェックして、必要なクリーンアップを行うのは、呼び出し側の責任です。上記の例では、2つ目のテーブルの作成に失敗した場合、呼び出し元は後続の DDL 操作で1つ目のテーブルを削除することができます。

同じ `SchemaBuilder` オブジェクトを複数の DDL 操作に使用することができ、それぞれ `Build` の呼び出しによって実行されます。`Build` が複数回呼び出された場合、`ErrorMessages` プロパティを使用して、最新の呼び出しからのメッセージのみを取得することができます。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/SchemaBuilderOMD.png "SchemaBuilder object model diagram")

<!--
### Tokens
-->
### トークン

<!--
Each `Create` method returns a `Token` object.  These tokens are used when you need to specify dependencies between DDL operations.  For example, the [`Create(FeatureDatasetDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40926.html) routine returns a [`FeatureDatasetToken`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40863.html).  A developer could then create one or more feature classes, using [`Create(FeatureDatasetDescription, FeatureClassDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40923.html).  The `FeatureDatasetDescription` would be created from the `FeatureDatasetToken`.  In this way, a single call to `SchemaBuilder.Build` could create two tables and a relationship class between them. See the [Feature Datasets](#feature-datasets) section below for a code example of this scenario.
-->
各 `Create` メソッドは `Token` オブジェクトを返します。これらのトークンは、DDL 操作間の依存関係を指定する必要がある場合に使用されます。例えば，[`Create(FeatureDatasetDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40926.html) ルーチンは [`FeatureDatasetToken`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40863.html) を返します。開発者は、[`Create(FeatureDatasetDescription, FeatureClassDescription)`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40923.html) を用いて、1つまたは複数のフィーチャクラスを作成することができます。`FeatureDatasetDescription` は `FeatureDatasetToken ` から生成されます。このようにして、`SchemaBuilder.Build` を1回呼び出すだけで、2つのテーブルとそれらの間のリレーションクラスを作成することができます。このシナリオのコード例については、以下の [フィーチャ データセット](#フィーチャ-データセット) セクションを参照してください。

<!--
## Tables and Feature Classes
-->
## テーブルとフィーチャクラス

<!--
### Creating Tables and Feature Classes
-->
### テーブルとフィーチャクラスの作成

<!--
The Pro SDK can be used to create tables and feature classes.  To begin, create a series of [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) objects.  
-->
Pro SDK を使ってテーブルやフィーチャクラスを作成することができます。まず始めに、一連の [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) オブジェクトを作成します。 

 ![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FieldDescription.png "FieldDescription class")

<!--
Each of these represents the definition of a field to be created on the new table.  You can create a `FieldDescription` from an existing `Field` or by individually setting properties.  Static helper routines are provided for creating common types of fields.  Some examples of creating fields are shown below:
-->
これらはそれぞれ、新しいテーブルに作成されるフィールドの定義を表しています。既存の `Field` から `FieldDescription` を作成することもできますし、個別にプロパティを設定することもできます。一般的なタイプのフィールドを作成するための静的なヘルパールーチンが用意されています。以下にフィールド作成の例を示します。

```C#
// Create a FieldDescription for the InspectionDate field
FieldDescription inspectionDateFieldDescription = new FieldDescription("InspectionDate", FieldType.Date)
{
  AliasName = "Inspection Date"
};

// This static helper routine creates a FieldDescription for a Domain field (from a pre-existing domain)
FieldDescription inspectionResultsFieldDescription = FieldDescription.CreateDomainField("InspectionResults", new CodedValueDomainDescription(inspectionResultsDomain));
inspectionResultsFieldDescription.AliasName = "Inspection Results";
```

<!--
After creating the desired set of `FieldDescription` objects, the next step is to create a [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) object representing the definition of the table itself.
-->
必要な `FieldDescription` オブジェクトのセットを作成した後、次のステップとして、テーブル自体の定義を表す [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) オブジェクトを作成します。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableDescription.png "TableDescription class")

<!--
The `TableDescription` is passed to [`SchemaBuilder.Create`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40921.html) and then [`SchemaBuilder.Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) is used to actually create the table.
-->
`TableDescription` は [`SchemaBuilder.Create`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40921.html) に渡され、[`SchemaBuilder.Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) を使って実際にテーブルを作成します。

```C#
// Assemble a list of all of our field descriptions
List<FieldDescription> fieldDescriptions = new List<FieldDescription>() 
  { globalIDFieldDescription, objectIDFieldDescription, inspectionDateFieldDescription, inspectionResultsFieldDescription, inspectionNotesFieldDescription };

// Create a TableDescription object to describe the table to create
TableDescription tableDescription = new TableDescription("PoleInspection", fieldDescriptions);

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the creation of PoleInspection to our list of DDL tasks
schemaBuilder.Create(tableDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

<!--
Although shown above, an ObjectID field is automatically added if one is not passed in.

Creating a feature class follows much of the same principles as creating a table.  One addition is that you must create a [`ShapeDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40936.html) object to represent the defintion of the shape field.
-->
上の図では、ObjectID フィールドが渡されていない場合は、自動的に追加されます。

フィーチャクラスの作成は、テーブルの作成とほぼ同じ原理です。ただし、shape フィールドの定義を表すために、[`ShapeDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40936.html) オブジェクトを作成する必要があります。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FeatureClassDescription.png "FeatureClassDescription class")

<!--
`ShapeDescription` objects can be created from a set of properties or by using the [`FeatureClassDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) of an existing feature class. Set `HasM` and `HasZ` to `true` if you want to use a vertical coordinate system with `Z` values for height or depth, or if you need `M` values (measure) along a line.
-->
`ShapeDescription` オブジェクトは、プロパティ セットから作成することも、既存のフィーチャクラスの [`FeatureClassDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) を使用して作成することもできます。高さまたは深さの `Z` 値を持つ垂直座標系を使用する場合、または線に沿って `M` 値 (測定値) が必要な場合は、`HasM` と `HasZ` を `true` に設定します。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ShapeDescription.png "ShapeDescription class")

```C#
// Create a ShapeDescription object
ShapeDescription shapeDescription = new ShapeDescription(GeometryType.Point, spatialReference);

// Alternatively, ShapeDescriptions can be created from another feature class.  In this case, the new feature class will inherit the same shape properties of the existing class
ShapeDescription alternativeShapeDescription = new ShapeDescription(existingFeatureClass.GetDefinition());
```

<!--
The final step is to create a [`FeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40833.html) and build the feature class using the same pattern described above.
-->
最終的には、[`FeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40833.html) を作成し、上述したのと同じパターンでフィーチャクラスを構築します。

```C#
// Create a FeatureClassDescription object to describe the feature class to create
FeatureClassDescription featureClassDescription = new FeatureClassDescription("Cities", fieldDescriptions, shapeDescription);

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the creation of the Cities feature class to our list of DDL tasks
schemaBuilder.Create(featureClassDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

<!--
### Modifying and Renaming Tables and Feature Classes
-->
### テーブルとフィーチャクラスの変更と名前の変更

<!--
The DDL APIs can be used to modify an existing table or feature class.

First, create a new `Description` object that matches the new definition of the table.  The `Name` property should match the name of an existing table. Then call the `Modify` method on the `SchemaBuilder` class.  The example below shows how to add two fields to an existing feature class.
-->
DDL API を使って、既存のテーブルやフィーチャクラスを変更することができます。

まず、テーブルの新しい定義にマッチする新しい `Description` オブジェクトを作成します。`Name` プロパティは既存のテーブルの名前と一致させます。次に、`SchemaBuilder` クラスの `Modify` メソッドを呼び出します。以下の例では、既存のフィーチャクラスに2つのフィールドを追加する方法を示しています。

```C#
// Adding following fields to the 'Parcels' FeatureClass
//   Tax_Code
//   Parcel_Address      

// The FeatureClass to modify
string featureClassName = "Parcels";

FeatureClassDefinition originalFeatureClassDefinition = geodatabase.GetDefinition<FeatureClassDefinition>(featureClassName);
FeatureClassDescription originalFeatureClassDescription = new FeatureClassDescription(originalFeatureClassDefinition);

// The two new fields to add on the 'Parcels' FeatureClass
FieldDescription taxCodeDescription = FieldDescription.CreateIntegerField("Tax_Code");
FieldDescription addressDescription = FieldDescription.CreateStringField("Parcel_Address", 150);

// Add new fields on the new FieldDescription list
List<FieldDescription> modifiedFieldDescriptions = new List<FieldDescription>(originalFeatureClassDescription.FieldDescriptions);
modifiedFieldDescriptions.Add(taxCodeDescription);
modifiedFieldDescriptions.Add(addressDescription);

// Create a new FeatureClassDescription with additional fields
FeatureClassDescription modifiedFeatureClassDescription = new FeatureClassDescription(originalFeatureClassDescription.Name, modifiedFieldDescriptions, originalFeatureClassDescription.ShapeDescription);

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Update the 'Parcels' FeatureClass with newly added fields
schemaBuilder.Modify(modifiedFeatureClassDescription);
bool modifyStatus = schemaBuilder.Build();

if (!modifyStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

<!--
To rename a table or feature class, create a `Description` object that matches the table you wish to rename.  Then call the [`Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) method on the `SchemaBuilder` class, as shown below:
-->
テーブルやフィーチャクラスの名前を変更するには、名前を変更したいテーブルに一致する `Description` オブジェクトを作成します。そして、以下のように、`SchemaBuilder` クラスの [`Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) メソッドを呼び出します。

```C#
// Renaming a table from 'Original_Table' to 'Renamed_Table'

string tableToBeRenamed = "Original_Table";
string tableRenameAs = "Renamed_Table";

TableDefinition tableDefinition = geodatabase.GetDefinition<TableDefinition>(tableToBeRenamed);

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Table rename 
schemaBuilder.Rename(new TableDescription(tableDefinition), tableRenameAs);
schemaBuilder.Build();
```

<!--
### Adding or Removing Fields
-->
### フィールドの追加または削除

<!--
The `SchemaBuilder.Modify` method is also used to add or remove fields into the dataset. The following example shows how to add additional fields to an existing table.
-->
`SchemaBuilder.Modify` メソッドは、フィールドをデータセットに追加または削除するためにも使用されます。 次の例は、既存のテーブルにフィールドを追加する方法を示しています。
```C#
// Get table description from original table definition
TableDescription tableDescription = new TableDescription(parcelTableDefinition);

// Fields to be exist in the modified table
List<FieldDescription> fieldDescriptions = new List<FieldDescription> (tableDescription.FieldDescriptions);

// Field to be added - 'FloodRiskScale' 
fieldDescriptions.Add(FieldDescription.CreateIntegerField("FloodRiskScale"));

// Modified table description
TableDescription modifiedTableDescription = new TableDescription(tableDescription.Name, fieldDescriptions);

// Update table with newly added fields   
schemaBuilder.Modify(modifiedTableDescription);

// Execute DDL
schemaBuilder.Build();
```

<!--
The example belows shows to remove fields from a table.
-->
以下の例は、テーブルからフィールドを削除する方法を示しています。

```C#
// Get table description from original table definition
TableDescription tableDescription = new TableDescription(parcelTableDefinition);

// Fields to be retained in the modified table
FieldDescription taxFieldToBeRetained = new FieldDescription(parcelTableDefinition.GetFields().First(f => f.Name.Equals("TaxCode")));
List<FieldDescription> fieldsToBeRetained = new List<FieldDescription> { taxFieldToBeRetained };

// Modified table description
TableDescription modifiedTableDescription = new TableDescription(tableDescription.Name, fieldsToBeRetained);

//  Remove all fields except the fields in retained in the list 
schemaBuilder.Modify(modifiedTableDescription);

// Execute DDL
schemaBuilder.Build();
```

<!--
### Modifying Existing Fields
-->
### 既存フィールドの変更

<!--
Field properties such as name, alias name, length, and type of some existing fields in tables or feature classes can be modified using `SchemaBuilder.Modify(TableDescription, String, FieldDescription)` method. The following table summarizes allowed property changes based on geodatabase type.
-->
テーブルまたはフィーチャクラスの一部の既存フィールドの名前、エイリアス名、長さ、タイプなどのフィールド プロパティは、`SchemaBuilder.Modify(TableDescription, String, FieldDescription)` メソッドを使用して変更できます。 次の表は、ジオデータベース タイプに基づいて許可されるプロパティの変更をまとめたものです。

<!--
| Properties  | File Geodatabase | Mobile Geodatabase | Enterprise Geodatabase | Memory Geodatabase |
| -----------| ----------------- | -------------------| ---------------------- | ------------------ |
| Field Name  |       ✔    |   ✔        |       ✔                |                    |
| Field Type (Table must be empty)  |      ✔       |                   |     ✔              ||
| Field Length (Must be String data type)   |       ✔  |    |         ✔         |   ✔                 |
| IsNullable (Table must be empty)    |          ✔      |            ✔    |                      |
| Precision or Scale    |                |               |                      |


-->
| プロパティ | ファイル ジオデータベース | モバイル ジオデータベース | エンタープライズ ジオデータベース | メモリ ジオデータベース |
| -----------| ----------------- | -------------------| ---------------------- | ------------------ |
| フィールド名 |       ✔    |   ✔        |       ✔                |                    |
| フィールド タイプ (テーブルは空である必要がある) |      ✔       |                   |     ✔              ||
| フィールドの長さ (文字列データ型である必要がある) |       ✔  |    |         ✔         |   ✔                 |
| NULL を許可 (テーブルは空である必要がある) |          ✔      |            ✔    |                      |
| 精度 または スケール    |                |               |                      |


<!--
The following fields don't allow name, data type, and length alteration:
* Object ID and Global ID
* Shape, Shape area, and Shape length
* Subtype field
* Relationship class primary and foreign key fields
* Editor tracking fields
* Fields used in attribute rules
* Non-editable fields
* Other required fields

> The maximum alias size is 255 characters long,  and **<i>memory geodatabases don't allow empty strings as aliases</i>**.


The following example shows modifying the 'Parcel_Address' field in  the [Parcels feature class](#modifying-and-renaming-tables-and-feature-classes).
-->

次のフィールドでは、名前、データ型、および長さを変更できません。
* オブジェクトID と グローバルID
* 形状、形状面積、形状長さ
* サブタイプ フィールド
* リレーションシップ クラスのプライマリーおよび外部キー フィールド
* 編集者のトラッキング フィールド
* 属性ルールで使用されるフィールド
* 編集不可フィールド
* その他の必須フィールド

> エイリアスの最大サイズは 255 文字で、**<i>メモリ ジオデータベースでは空の文字列をエイリアスとして使用できません</i>**。


次の例は、[パーセル フィーチャ クラス](#テーブルとフィーチャクラスの変更と名前の変更) の「Parcel_Address」フィールドを変更する方法を示しています。

```C#
Field parcelAddress = featureClassDefinition.GetFields().FirstOrDefault(f => f.Name.Contains("Parcel_Address"));

// Update field's alias name and length
FieldDescription newParcelFieldDescription = new FieldDescription(parcelAddress) 
{
  AliasName = "Physical Property Address",
  Length = 250
};

// Update the default value
newParcelFieldDescription.SetDefaultValue("123 Main St");

schemaBuilder.Modify(new TableDescription(featureClassDefinition), parcelAddress.Name, newParcelFieldDescription);
schemaBuilder.Build();
```

<!--
### Deleting Tables and Feature Classes
-->
### テーブルとフィーチャクラスの削除

<!--
Tables and feature classes can be deleted using the DDL APIs. To do this, create a  `Description` and pass it to the [`SchemaBuilder.Delete`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40928.html) method.  `TableDescription` and `FeatureClassDescription` objects can be easily constructed by passing in the definition of an existing table or feature class.
-->
テーブルやフィーチャクラスは DDL API を使用して削除することができます。これを行うには、`Description` を作成し、それを [`SchemaBuilder.Delete`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40928.html) メソッドに渡します。`TableDescription` や `FeatureClassDescription` オブジェクトは、既存のテーブルやフィーチャクラスの定義を渡すことで簡単に作成できます。

```C#
// Create a TableDescription object
TableDescription tableDescription = new TableDescription(table.GetDefinition());

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the deletion of the table to our list of DDL tasks
schemaBuilder.Delete(tableDescription);

// Execute the DDL
bool success = schemaBuilder.Build();
```

<!--
## Domains
-->
## ドメイン

<!--
Both coded value and range domains can be created with the DDL APIs in the Pro SDK.
-->
コード値と範囲のドメインの両方を Pro SDK の　DDL API で作成することができます。
![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/DomainDescriptionOMD.png "DomainDescription OMD")

<!--
### Creating Domains
-->
### ドメインの作成

<!--
The same pattern for other DDL operations applies here— create a `Description` object and pass it to `SchemaBuilder.Create` method.  This example shows how to create a coded value domain for water pipe types.
-->
他の DDL 操作と同じパターンがここでも適用されます — `Description` オブジェクトを作成して `SchemaBuilder.Create` メソッドに渡します。この例では、水道管の種類のコード値ドメインを作成する方法を示します。

```C#
CodedValueDomainDescription codedValueDomainDescription = new CodedValueDomainDescription("WaterPipeTypes", FieldType.String,
  new SortedList<object, string> { { "Copper", "C_1" }, { "Steel", "S_2" } })
{
  SplitPolicy = SplitPolicy.Duplicate,
  MergePolicy = MergePolicy.DefaultValue
};

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a coded value domain 
CodedValueDomainToken codedValueDomainToken = schemaBuilder.Create(codedValueDomainDescription);
schemaBuilder.Build();
```

<!--
### Modifying and Renaming Domains
-->
### ドメインの変更と名前変更

<!--
The `SchemaBuilder` class can alter both coded value and range domains. First, create a modified description object and then pass it to the `SchemaBuilder.Modify` method to update domain descriptions and add or remove domain values as described below.
-->
`SchemaBuilder` クラスは、コード値ドメインと範囲ドメインの両方を変更できます。最初に、変更された説明オブジェクトを作成し、それを `SchemaBuilder.Modify` メソッドに渡して、ドメインの説明を更新し、以下で説明するようにドメインの値を追加または削除します。

```C#
// Updating description and value of a coded value domain

CodedValueDomain codedValueDomain = geodatabase.GetDomains().First(f => f.GetName().Equals("WaterPipeTypes")) as CodedValueDomain;
CodedValueDomainDescription codedValueDomainDescription = new CodedValueDomainDescription(codedValueDomain);

// Update the domain description
codedValueDomainDescription.Description = "Water Pipe Distribution Types";

// Add a new code/value pair
codedValueDomainDescription.CodedValuePairs.Add("A", "Aluminum");

schemaBuilder.Modify(codedValueDomainDescription);
schemaBuilder.Build();
```

<!--
To rename domains use `SchemaBuilder.Rename`:
-->
ドメインの名前を変更するには、`SchemaBuilder.Rename` を使用します。

```C#
// Renaming range domain from 'WaterMainPipe' to 'WaterDistributionPipe'
RangeDomain rangeDomain = geodatabase.GetDomains().First(f => f.GetName().Equals("WaterMainPipe")) as RangeDomain;

// Assign the new name
schemaBuilder.Rename(new RangeDomainDescription(rangeDomain), "WaterDistributionPipe");
schemaBuilder.Build();
```

<!--
Likewise, domains can be deleted using `SchemaBuilder.Delete`, passing in a [`CodedValueDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40797.html) or [`RangeDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40891.html).  Domains to be deleted cannot be in use by any fields in the geodatabase.
-->
同様に、ドメインは、[`CodedValueDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40797.html) または[`RangeDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40891.html) を渡して、`SchemaBuilder.Delete` を使用して削除できます。削除するドメインは、ジオデータベースのどのフィールドでも使用できません。

```C#
// Deleting 'WaterPipeTypes' domain

CodedValueDomain codedValueDomain = geodatabase.GetDomains().First(f => f.GetName().Equals("WaterPipeTypes")) as CodedValueDomain;
CodedValueDomainDescription codedValueDomainDescription = new CodedValueDomainDescription(codedValueDomain);

schemaBuilder.Delete(codedValueDomainDescription);
schemaBuilder.Build();
```

<!--
## Feature Datasets
-->
## フィーチャ データセット

<!--
Feature datasets can be created and deleted using the same pattern as other DDL operations. 
-->
フィーチャ データセットは、他の DDL 操作と同じパターンを使用して作成および削除できます。

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FeatureDatsetDescriptionClass.png "FeatureDatasetDescription class")

```C#
// Creating a FeatureDataset named as 'Parcel_Information'

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a FeatureDataset named as 'Parcel Information'
FeatureDatasetDescription featureDatasetDescription = new FeatureDatasetDescription("Parcel_Information", SpatialReferences.WGS84);
schemaBuilder.Create(featureDatasetDescription);

// Build status
bool buildStatus = schemaBuilder.Build();

// Build errors
if (!buildStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

<!--
You can also create a feature class directly inside a feature dataset. This example shows creating a feature dataset, and then creating a feature class within that feature dataset (by using a `Token` as described above).
-->
フィーチャ データセットの中に直接フィーチャクラスを作成することもできます。この例では、フィーチャ データセットを作成し、そのフィーチャ データセットの中にフィーチャクラスを作成しています（上述のように `Token` を使用します）。

```C#
// Creating a FeatureDataset named as 'Parcel_Information' and a FeatureClass with name 'Parcels' in one operation

string featureDatasetName = "Parcel_Information";
string featureClassName = "Parcels";

SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a FeatureDataset token
FeatureDatasetDescription featureDatasetDescription = new FeatureDatasetDescription(featureDatasetName, SpatialReferences.WGS84);
FeatureDatasetToken featureDatasetToken = schemaBuilder.Create(featureDatasetDescription);

// Create a FeatureClass description
FeatureClassDescription featureClassDescription = new FeatureClassDescription(featureClassName, 
  new List<FieldDescription>()
  {
    new FieldDescription("Id", FieldType.Integer),
    new FieldDescription("Address", FieldType.String)
  }, 
  new ShapeDescription(GeometryType.Point, SpatialReferences.WGS84));

// Create a FeatureClass inside a FeatureDataset
FeatureClassToken featureClassToken = schemaBuilder.Create(new FeatureDatasetDescription(featureDatasetToken), featureClassDescription);

// Build status
bool buildStatus = schemaBuilder.Build();

// Build errors
if (!buildStatus)
{
  IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
}
```

<!--
Existing feature classes can be added and removed from a feature dataset using [`AddFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40918.html) and [`RemoveFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40933.html) respectively.

Finally, feature datasets can be renamed using [`SchemaBuilder.Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html).
-->
既存のフィーチャクラスをフィーチャ データセットに追加したり削除したりするには、それぞれ [`AddFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40918.html) と [`RemoveFeatureClass`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40933.html) を使います。

最後に、[`SchemaBuilder.Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) を使って、フィーチャ データセットの名前を変更することができます。

<!--
## Annotation
-->
## アノテーション

<!--
### Creating Annotation Feature Classes
-->
### アノテーション フィーチャクラスの作成

<!--
The DDL API also supports the creation of annotation feature classes. Similar to [creating tables and feature classes](#creating-tables-and-feature-classes), creation of the annotation feature class begins with a list of `FieldDescription` objects and a `ShapeDescription` object.
-->
DDL API はアノテーション フィーチャクラスの作成もサポートしています。[テーブルとフィーチャクラスの作成](#テーブルとフィーチャクラスの作成)と同様に、アノテーション フィーチャクラスの作成は、`FieldDescription` オブジェクトと `ShapeDescription` オブジェクトのリストから始まります。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/AnnotationFeatureClassDescriptionClass.PNG "AnnotationFeatureClassDescription class")

```C#
// Create fields
FieldDescription pipeGlobalID = FieldDescription.CreateGlobalIDField();
FieldDescription name = FieldDescription.CreateStringField("PipeName", 255);

// Create a list of all field descriptions
List<FieldDescription> fieldDescriptions = new List<FieldDescription> { pipeGlobalID, name };

// Create a ShapeDescription object
ShapeDescription shapeDescription = new ShapeDescription(GeometryType.Polygon, spatialReference);
```

<!--
After that, create a general placement properties object for the appropriate label engine.

This example shows how a  [`CIMMaplexGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic2956.html) object can be used:
-->
その後、適切なラベルエンジン用の一般的な配置プロパティオブジェクトを作成します。

この例では、[`CIMMaplexGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic2956.html) オブジェクトの使用方法を示しています。

```C#
CIMMaplexGeneralPlacementProperties maplexGeneralPlacementProperties =  new CIMMaplexGeneralPlacementProperties
  {
    AllowBorderOverlap = true,
    PlacementQuality = MaplexQualityType.High,
    DrawUnplacedLabels = true,
    InvertedLabelTolerance = 1.0,
    RotateLabelWithDisplay = true,
    UnplacedLabelColor = new CIMRGBColor { R = 0, G = 255, B = 0, Alpha = 0.5f } 
  };
```

<!--
This example shows how a [`CIMStandardGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic5305.html) object can be used:
-->
この例では、[CIMStandardGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic5305.html) オブジェクトを使用する方法を示しています。

```C#
CIMStandardGeneralPlacementProperties standardGeneralPlacementProperties =  new CIMStandardGeneralPlacementProperties
  {
    DrawUnplacedLabels = true,
    InvertedLabelTolerance = 3.0,
    RotateLabelWithDisplay = true,
    UnplacedLabelColor = new CIMRGBColor { R = 255, G = 0, B = 0, Alpha = 0.5f } 
  };
```

<!--
Next, create a set of annotation label classes that describe how text labels should be created. This example shows creating a label object that uses green Tahoma text:
-->
次に、テキストラベルの作成方法を記述したアノテーション ラベルクラスのセットを作成します。この例では、緑色の Tahoma テキストを使用するラベルオブジェクトを作成しています。


```C#
CIMLabelClass greenLabelClass = new CIMLabelClass
{
Name = "Green",
ExpressionTitle = "Expression-Green",
ExpressionEngine = LabelExpressionEngine.Arcade,
Expression = "$feature.OBJECTID",
ID = 1,
Priority = 0,
Visibility = true,
TextSymbol = new CIMSymbolReference
{
  Symbol = new CIMTextSymbol()
  {
	Angle = 45,
	FontType = FontType.Type1,
	FontFamilyName = "Tahoma",
	FontEffects = FontEffects.Normal,
	HaloSize = 2.0,

	Symbol = new CIMPolygonSymbol
	{
	  SymbolLayers = new CIMSymbolLayer[]
	  {
		new CIMSolidFill
		{
		  Color = CIMColor.CreateRGBColor(0, 255, 0)
		}
	  },
	  UseRealWorldSymbolSizes = true
	}
  },
  MaxScale = 0,
  MinScale = 0,
  SymbolName = "TextSymbol-Green"
},
StandardLabelPlacementProperties = new CIMStandardLabelPlacementProperties
{
  AllowOverlappingLabels = true,
  LineOffset = 1.0
},
MaplexLabelPlacementProperties = new CIMMaplexLabelPlacementProperties
{
  AlignLabelToLineDirection = true,
  AvoidPolygonHoles = true
}
};
```

<!--
Create additional `CIMLabelClass` objects as needed, and add them to a list ([This snippet](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Geodatabase#creating-an-annotation-feature-class) shows a longer example).
-->
必要に応じて追加の `CIMLabelClass` オブジェクトを作成し、リストに追加します（[こちらのスニペット](https://github.com/EsriJapan/arcgis-pro-sdk/wiki/ProSnippets-Geodatabase#creating-an-annotation-feature-class)により長いサンプルがあります）。

```C#
// Create a list of CIM label classes
List<CIMLabelClass> labelClasses = new List<CIMLabelClass> { greenLabelClass, blueLabelClass };
```

<!--
Finally, create an [`AnotationFeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73181.html) and build the annotation feature class using the same DDL create operation pattern described above:
-->
最後に、[`AnotationFeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73181.html) を作成し、上述の DDL 作成操作と同じパターンでアノテーション フィーチャクラスを構築します。

```C#
// Create an annotation feature class description object to describe the annotation feature class to create
AnnotationFeatureClassDescription annotationFeatureClassDescription = new AnnotationFeatureClassDescription("WaterPipeAnnotation", fieldDescriptions, shapeDescription, maplexGeneralPlacementProperties, labelClasses)
{
  IsAutoCreate = true,
  IsSymbolIDRequired = false,
  IsUpdatedOnShapeChange = true
};

// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Add the creation of the Cities annotation feature class to the list of DDL tasks
schemaBuilder.Create(annotationFeatureClassDescription);

// Execute the DDL
schemaBuilder.Build();
```

<!--
To create a feature-linked annotation feature class, the `FeatureClassDescription` of the linked feature class should be passed during `AnnotationFeatureClassDescription` creation.
-->
フィーチャリンクされたアノテーション フィーチャクラスを作成するには、リンクされたフィーチャクラスの `FeatureClassDescription` を `AnnotationFeatureClassDescription` の作成時に渡す必要があります。

```C#
// Create fields for linked feature class 
FieldDescription waterPipeGlobalID = FieldDescription.CreateGlobalIDField();
FieldDescription pipeName = FieldDescription.CreateStringField("PipeName", 255);

// Create a list of water pipe field descriptions
List<FieldDescription> pipeFieldDescriptions = new List<FieldDescription> { waterPipeGlobalID, pipeName };

// Create a linked feature class description
FeatureClassDescription linkedFeatureClassDescription = new FeatureClassDescription("WaterPipe", pipeFieldDescriptions,
new ShapeDescription(GeometryType.Polygon, spatialReference));

// Add the creation of the linked feature class to the list of DDL tasks
FeatureClassToken linkedFeatureClassToken = schemaBuilder.Create(linkedFeatureClassDescription);

// Create a feature-linked annotation feature class description object 
AnnotationFeatureClassDescription annotationFeatureClassDescription =new AnnotationFeatureClassDescription(annotationFeatureClassName, 
fieldDescriptions, shapeDescription,  maplexGeneralPlacementProperties, labelClasses, new FeatureClassDescription(linkedFeatureClassToken))
{
  IsAutoCreate = true,
  IsSymbolIDRequired = false,
  IsUpdatedOnShapeChange = true
}; 
```

<!--
### Modifying and Renaming Annotation Feature Classes
-->
### アノテーション フィーチャ クラスの変更と名前変更

<!--
The `SchemaBuilder.Modify` method modifies a annotation feature class following a similar pattern as modifying a feature class. The following example illustrates adding labels and symbols in an annotation feature class.
-->

`SchemaBuilder.Modify` メソッドは、フィーチャ クラスの変更と同様のパターンに従って、アノテーション フィーチャ クラスを変更します。 次の例は、アノテーション フィーチャクラスにラベルとシンボルを追加する方法を示しています。

```C#
// Modifying annotation feature class' labels and symbols 

// Get original annotation feature class description
AnnotationFeatureClassDescription annotationFeatureClassDescription = new AnnotationFeatureClassDescription(annotationFeatureClassDefinition);

// Get original label classes
IReadOnlyList<CIMLabelClass> labelClasses = annotationFeatureClassDescription.LabelClasses;

List<CIMLabelClass> modifiedLabelClasses = new List<CIMLabelClass>(labelClasses);

// Add a new label class
modifiedLabelClasses.Add(new CIMLabelClass()
{
	Name = "RedSymbol",
	TextSymbol = new CIMSymbolReference
	{
	  Symbol = new CIMTextSymbol()
	  {
		Angle = 45,
		FontType = FontType.Type1,
		FontFamilyName = "Arial",
		FontEffects = FontEffects.Normal,
		HaloSize = 2.0,

		Symbol = new CIMPolygonSymbol { SymbolLayers = new CIMSymbolLayer[] 
		{ new CIMSolidFill { Color = CIMColor.CreateRGBColor(255, 0, 0) } }, UseRealWorldSymbolSizes = true }
	  },
	  MaxScale = 0,
	  MinScale = 0,
	  SymbolName = "TextSymbol-RED"
	},
});

// Add a  new symbol
annotationFeatureClassDescription.Symbols.Add(new CIMSymbolIdentifier()
{
	ID = 1001,
	Name = "ID_10001",
	Symbol = new CIMTextSymbol()
		{
		  Angle = 43,
		  FontEffects = FontEffects.Subscript,
		  FontType = FontType.TTOpenType,
		  FontStyleName = "Regular",
		  FontFamilyName = "Tahoma",
		  TextCase = TextCase.Allcaps
		}
});

// Create modified description object
AnnotationFeatureClassDescription modifiedAnnotationFeatureClassDescription = new AnnotationFeatureClassDescription(annotationFeatureClassDescription.Name, 
	annotationFeatureClassDescription.FieldDescriptions, annotationFeatureClassDescription.ShapeDescription,
	annotationFeatureClassDescription.GeneralPlacementProperties, modifiedLabelClasses);

// Enqueue DDL modification
schemaBuilder.Modify(modifiedAnnotationFeatureClassDescription);

// Execute DDL operations
schemaBuilder.Build();
```

<!--
Following a feature class [rename pattern above](#modifying-and-renaming-tables-and-feature-classes), an annotation feature class can be renamed using [`SchemaBuilder.Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html).
-->
フィーチャクラスの [上記の名前変更パターン](#テーブルとフィーチャクラスの変更と名前の変更) に従って、[`SchemaBuilder.Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) を使用してアノテーション フィーチャクラスの名前を変更できます。

<!--
### Deleting Annotation Feature Classes
-->
### アノテーション フィーチャクラスの削除

<!--
Like [tables and feature classes](#deleting-tables-and-feature-classes), annotation feature classes can be deleted using the same DDL delete operation pattern. First, create an `AnnotationFeatureClassDescription` object and then call `SchemaBuilder.Delete`:
-->
[テーブルとフィーチャクラス](#テーブルとフィーチャクラスの削除)のように、アノテーション フィーチャクラスも同じ DDL の削除操作パターンで削除できます。まず、`AnnotationFeatureClassDescription` オブジェクトを作成してから `SchemaBuilder.Delete` を呼び出します。

```C#
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create an AnnotationFeatureDescription object
AnnotationFeatureClassDescription annotationFeatureClassDescription = new AnnotationFeatureClassDescription(annotationFeatureClass.GetDefinition());

//Add the deletion of annotation feature class to the list of DDL tasks
schemaBuilder.Delete(annotationFeatureClassDescription);

// Execute the DDL
schemaBuilder.Build();
```

<!--
## Dimension
-->
## ディメンション

<!--
### Creating Dimension Feature Classes
-->
### ディメンション フィーチャクラスの作成

<!--
The DDL API also allows for the creation of dimension feature classes. To create a dimension feature class, you start with a list of `FieldDescription` objects and a `ShapeDescription` object, just as you would when creating tables and feature classes.

![](https://esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/DimensionFeatureClassDescription.png "DimensionFeatureClassDescription class")
-->
DDL API では、ディメンション フィーチャクラスを作成することも可能です。ディメンション フィーチャクラスを作成するには、テーブルやフィーチャクラスを作成する際と同様に、`FieldDescription` オブジェクトのリストと `ShapeDescription` オブジェクトから開始します。

```C#
// Create attribute fields for the dimension feature class 
FieldDescription nameFieldDescription = new FieldDescription("Name", FieldType.String);
FieldDescription distanceFieldDescription = new FieldDescription("DistanceMeasure", FieldType.Double);
FieldDescription measurementDateFieldDescription = new FieldDescription("MeasurementDate", FieldType.Date);

// Create a list of field descriptions
List<FieldDescription> fieldDescriptions = new List<FieldDescription> { nameFieldDescription, distanceFieldDescription, measurementDateFieldDescription };
```

<!--
Create polygon shape description.
-->
ポリゴンの形状の記述を作成します。


```C#
// Create a ShapeDescription object
ShapeDescription shapeDescription = new ShapeDescription(GeometryType.Polygon, SpatialReferences.WGS84);
```

<!--
Next, you need to create a list of `CIMDimensionStyle` objects, which define the appearance of the dimensions.
-->
次に、ディメンションの表示方法を定義する `CIMDimensionStyle` オブジェクトのリストを作成する必要があります。

```C#
CIMColor color = CIMColor.CreateRGBColor(10, 20, 30);
CIMPointSymbol beginMarkerSymbol = GetMarkerSymbol(color);
CIMPointSymbol endMarkerSymbol = GetMarkerSymbol(color);
CIMLineSymbol dimensionLineSymbol = GetLineSymbol(color, 0.5);
CIMLineSymbol extensionLineSymbol = GetLineSymbol(color, 0.5);
CIMTextSymbol textSymbol = GetDefaultTextSymbol(10);
textSymbol.Symbol = GetPolygonSymbol(color, color, 0);
textSymbol.HorizontalAlignment = HorizontalAlignment.Center;

CIMDimensionStyle cimDimensionStyle = new CIMDimensionStyle()
{
	Name = "Style 1",
 	ID = 1 ,
	Align = true,
	DisplayUnits = null,
	DisplayPrecision = 0,

	BeginMarkerSymbol = beginMarkerSymbol,
	EndMarkerSymbol = endMarkerSymbol,
	MarkerOption = DimensionPartOptions.Both,
	MarkerFit = DimensionMarkerFit.Text,

	DimensionLineSymbol = dimensionLineSymbol,
	DimensionLineOption = DimensionPartOptions.Both,
	DrawLineOnFit = false,
	ExtendLineOnFit = true,

	BaselineHeight = 0.0,
	ExtensionLineSymbol = extensionLineSymbol,
	ExtensionLineOption = DimensionPartOptions.Both,
	ExtensionLineOvershot = 0.0,
	ExtensionLineOffset = 0.0,

	Expression = "",
	ExpressionParserName = "Arcade",

	TextSymbol = textSymbol,
	TextOption = DimensionTextOption.Only,
	TextFit = DimensionTextFit.MoveBegin,
};

List<CIMDimensionStyle> cimDimensionStyles = [cimDimensionStyle];

private CIMFill DefaultFill(CIMColor color)
{
  return new CIMSolidFill()
  {
	Enable = true,
	Name = "Fill_" + Guid.NewGuid().ToString(),
	ColorLocked = false,
	Color = color
  };
}

private CIMStroke DefaultStroke(CIMColor color, double width = 1)
{
  return new CIMSolidStroke()
  {
	Color = color,
	Name = "Stroke_" + Guid.NewGuid().ToString(),
	CapStyle = LineCapStyle.Round,
	JoinStyle = LineJoinStyle.Round,
	CloseCaps3D = false,
	LineStyle3D = Simple3DLineStyle.Strip,
	MiterLimit = 4,
	Width = width,

	ColorLocked = false,
	Enable = true,
  };
}

private CIMPolygonSymbol GetPolygonSymbol(CIMColor fillColor, CIMColor outlineColor, double outlineWidth)
{
  if ((outlineColor == null) || (outlineWidth <= 0))
	return new CIMPolygonSymbol() { SymbolLayers = new CIMSymbolLayer[1] { DefaultFill(fillColor) } };
  return new CIMPolygonSymbol() { SymbolLayers = new CIMSymbolLayer[2] { DefaultStroke(outlineColor, outlineWidth), DefaultFill(fillColor) } };
}

private CIMLineSymbol GetLineSymbol(CIMColor color, double width)
{
  var stroke = DefaultStroke(color, width);

  return new CIMLineSymbol() { SymbolLayers = new CIMSymbolLayer[1] { stroke } };
}

private Polygon CreateArrowGeometry()
{
  double x = 2.39;
  double y = 1.20;
  double xMod = 0.3;

  var pt1 = new Coordinate2D() { X = -x + xMod, Y = -y };
  var pt2 = new Coordinate2D() { X = x + xMod, Y = 0 };
  var pt3 = new Coordinate2D() { X = -x + xMod, Y = y };
  var coords = new List<Coordinate2D>() { pt1, pt2, pt3 };

  var polygon = PolygonBuilderEx.CreatePolygon(coords);
  return polygon;
}

private CIMPointSymbol GetMarkerSymbol(CIMColor color)
{
  CIMMarkerGraphic graphic = new CIMMarkerGraphic()
  {
	Geometry = CreateArrowGeometry(),
	Symbol = new CIMPolygonSymbol()
	{
	  SymbolLayers = new CIMSymbolLayer[1]
	  {
	new CIMSolidFill()
	{
	  Enable = true,
	  Color = color,
	}
	  },
	  UseRealWorldSymbolSizes = false
	}
  };

  CIMSymbolLayer symbolLayer = new CIMVectorMarker()
  {
	Enable = true,
	Size = 12,
	Frame = new EnvelopeBuilderEx() { XMin = -5, YMin = -3, XMax = 5, YMax = 3 }.ToGeometry() as Envelope,
	MarkerGraphics = new CIMMarkerGraphic[1] { graphic },
	ScaleSymbolsProportionally = true,
	RespectFrame = true
  };

  return new CIMPointSymbol()
  {
	SymbolLayers = new CIMSymbolLayer[1] { symbolLayer },
	HaloSize = 1,
	ScaleX = 1,
	AngleAlignment = AngleAlignment.Map,
  };
}

private CIMTextSymbol GetDefaultTextSymbol(double height)
{
  return new CIMTextSymbol()
  {
	DrawGlyphsAsGeometry = false,
	DrawSoftHyphen = false,
	ExtrapolateBaselines = true,
	FlipAngle = 0.0,
	IndentAfter = 0.0,
	IndentBefore = 0.0,
	IndentFirstLine = 0.0,
	Kerning = true,
	LetterSpacing = 0.0,
	LetterWidth = 100.0,
	Ligatures = true,
	LineGap = 0.0,
	LineGapType = LineGapType.ExtraLeading,
	Underline = false,
	Strikethrough = false,
	OffsetX = 0.0,
	OffsetY = 0.0,
	FontFamilyName = "Tahoma",
	FontStyleName = "Regular",
	WordSpacing = 100.0,
	Height = height
  };
}
```

<!--
Finally, you will create a `DimensionFeatureClassDescription` and use the same DDL create operation pattern described earlier to build the dimension feature class.
-->
最後に、`DimensionFeatureClassDescription` を作成し、以前に説明した DDL 作成操作パターンを使用してディメンション フィーチャクラスを構築します。


```C#
DimensionFeatureClassDescription dimensionFeatureClassDescription = new DimensionFeatureClassDescription("LinesInfo", fieldDescriptions,
shapeDescription, cimDimensionStyles);

DimensionFeatureClassToken dimensionFeatureClassToken = schemaBuilder.Create(dimensionFeatureClassDescription);
bool status = schemaBuilder.Build();
IReadOnlyList<string> errors = schemaBuilder.ErrorMessages;
```

<!--
### Modifying and Renaming Dimension Feature Classes
-->
### ディメンション フィーチャクラスの変更と名前変更

<!--
The `SchemaBuilder.Modify` method modifies a dimension feature class following a similar pattern as modifying a feature class.
-->
`SchemaBuilder.Modify` メソッドは、フィーチャクラスを修正するのと同様のパターンに従って、ディメンション フィーチャクラスを修正します。

```C#
// Update dimension alias name
DimensionFeatureClassDescription updateAliasDimensionDescription = new DimensionFeatureClassDescription(initialDimensionFeatureClassDefinition) 
{
  AliasName = $"DimensionAlias" 
};
schemaBuilder.Modify(updateAliasDimensionDescription);
bool buildStatus = schemaBuilder.Build();
```

<!--
Similarly, the `SchemaBuilder.Rename` method renames a dimension feature class.
-->
同様に、`SchemaBuilder.Rename` メソッドはディメンション フィーチャクラスをリネームします。

<!--
### Deleting Dimension Feature Classes
-->
### ディメンション フィーチャクラスの削除

<!--
Like tables and feature classes, dimension feature classes can be deleted using the same DDL delete operation pattern. First, create an `DimensionFeatureClassDescription` object and then call `SchemaBuilder.Delete`:
-->
テーブルやフィーチャクラスと同様に、ディメンション フィーチャクラスは同じ DDL 削除操作パターンを使用して削除できます。まず、`DimensionFeatureClassDescription` オブジェクトを作成し、次に `SchemaBuilder.Delete` を呼び出します:

```C#
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Create a DimensionFeatureClassDescription object
DimensionFeatureClassDescription dimensionFeatureClassDescription  = new DimensionFeatureClassDescription(dimensionFeatureClass.GetDefinition());

//Add the deletion of the dimension feature class to the list of DDL tasks
schemaBuilder.Delete(dimensionFeatureClassDescription);

// Execute the DDL
schemaBuilder.Build();
```

<!--
## Subtypes
-->
## サブタイプ

<!--
The Pro SDK DDL APIs support the creation of subtypes in a dataset. Subtypes are used as a method to categorize data.  They are a subset of features in a feature class or objects in a table that share the same attributes.
-->
Pro SDK DDL API は、データセットでのサブタイプの作成をサポートしています。 サブタイプは、データを分類する方法として使用されます。 これらは、同じ属性を共有するフィーチャ クラス内のフィーチャまたはテーブル内のオブジェクトのサブセットです。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/SubtypeFieldDescriptionClass.png "SubtypeFieldDescription class")


<!--
### Enabling Subtype Support
-->
### サブタイプのサポートの有効化

<!--
To enable support for subtypes in a table or feature class, the `SubtypeFieldDescription` property of the `TableDescription` or `FeatureClassDescription` should be set and passed to the schema builder method.

The `SubtypeFieldDescription` class defines the subtype field name and the subtype's code/value pair. The snippets below show how to get started with subtypes.

First, create an integer field to hold subtypes.
-->
テーブルまたはフィーチャクラスでサブタイプのサポートを有効にするには、`TableDescription` または `FeatureClassDescription` の `SubtypeFieldDescription` プロパティを設定し、スキーマ ビルダー メソッドに渡す必要があります。

`SubtypeFieldDescription` クラスは、サブタイプ フィールド名とサブタイプのコード/値のペアを定義します。 以下のスニペットは、サブタイプの使用を開始する方法を示しています。

まず、サブタイプを保持する整数フィールドを作成します。

```C#
// Create an integer field named "BuildingType."
FieldDescription buildingType = new FieldDescription("BuildingType", FieldType.Integer);

// Additional field to hold name (optional)
FieldDescription buildingName = new FieldDescription("Name", FieldType.String);
```

<!--
Next, create the subtype field description that defines the subtype field name and the subtypes for a dataset. You should utilize an existing numeric data type field (integer or double) as a subtype field.  
-->
次に、サブタイプ フィールド名とデータセットのサブタイプを定義するサブタイプ フィールドの説明を作成します。 既存の数値データ型フィールド (integer または double) をサブタイプ フィールドとして利用する必要があります。

```C#
// Create 'BuildingType' as a subtype field with three subtypes - Business, Marketing, and Security
SubtypeFieldDescription buildingSubtypeDescription = new SubtypeFieldDescription(buildingType.Name, new Dictionary<int, string> { { 1, "Business" }, { 2, "Marketing" }, { 3, "Security" } })
```

<!--
Then, create the table or feature class description object, set the `SubtypeFieldDescription` property, and pass it to the `SchemaBuilder.Create` method.
-->
次に、テーブルまたはフィーチャクラスの説明オブジェクトを作成し、`SubtypeFieldDescription` プロパティを設定して、それを `SchemaBuilder.Create` メソッドに渡します。

```C#
// Creating a table with two fields
TableDescription tableDescription = new TableDescription("Building", new List<FieldDescription> { buildingName, buildingType });

// Set subtype field 
tableDescription.SubtypeFieldDescription = subtypeFieldDescription;

// Enqueue table with subtype creation
schemaBuilder.Create(tableDescription);

// Execute the DDL
schemaBuilder.Build();
```

<!--
### Modifying Subtypes
-->
### サブタイプの変更

<!--
The DDL APIs also support modifying subtypes using `SchemaBuilder.Modify`. The subtype modification allows you to add or remove subtypes and alter the default subtype code.
-->
DDL API は、`SchemaBuilder.Modify` を使用したサブタイプの変更もサポートしています。 サブタイプの変更により、サブタイプを追加または削除し、デフォルトのサブタイプ コードを変更できます。

```C#
TableDescription tableDescription = new TableDescription(tableDefinition);

// Remove the first subtype from the table
IReadOnlyList<Subtype> subtypes = tableDefinition.GetSubtypes();
tableDescription.SubtypeFieldDescription.Subtypes.Remove(subtypes.First().GetCode());

// Adding a new subtype, 'Utility', in the existing table
tableDescription.SubtypeFieldDescription.Subtypes.Add(4, "Utility");

// Assigning 'Utility' subtype as the default subtype
tableDescription.SubtypeFieldDescription.DefaultSubtypeCode = 4;

// Enqueue subtype modification
schemaBuilder.Modify(tableDescription);

schemaBuilder.Build();
```

<!--
### Disabling Subtype Support
-->
### サブタイプのサポートの無効化

<!--
Disabling subtype support for a feature class or table will remove all subtype values and eliminates the subtype designation of the previous subtype field.

To disable subtype support, you must set the `SubtypeFieldDescription` property of `TableDescription` or `FeatureClassDescription` to `null` and pass the modified description object to the `SchemaBuilder.Modify` method.
-->
フィーチャクラスまたはテーブルのサブタイプのサポートを無効にすると、すべてのサブタイプ値が削除され、以前のサブタイプ フィールドのサブタイプ指定が削除されます。

サブタイプのサポートを無効にするには、`TableDescription` または `FeatureClassDescription` の `SubtypeFieldDescription` プロパティを `null` に設定し、変更された説明オブジェクトを `SchemaBuilder.Modify` メソッドに渡す必要があります。

```C#
FeatureClassDescription featureClassDescription = new FeatureClassDescription(featureClassDefinition);

// Set subtype field to null to remove the subtype field designation 
featureClassDescription.SubtypeFieldDescription = null;

schemaBuilder.Modify(featureClassDescription);
schemaBuilder.Build();
```

<!--
## Relationships
-->
## リレーションシップ

<!--
Relationship classes create an association between fields or features in the origin and destination classes.
-->
リレーションシップ クラスは、関連元クラスと関連先クラスのフィーチャまたはフィールド間の関連付けを作成します。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/RelationshipClassOMD.png "RelationshipClass OMD")

<!--
### Creating Relationship Classes
-->
### リレーションシップ クラスの作成

<!--
The creation of a relationship class begins with an origin and a destination class. In the DDL, the `RelationshipClassDescription` class defines the relationship between classes.

Following the similar DDL creation pattern, a `RelationshipClassDescription` object is passed to  `SchemaBuilder.Create` method, and then `SchemaBuilder.Build` is used to create a relationship class. The following example illustrates creating a relationship class between a 'Building' feature class and a 'BuildingType' table.
-->
リレーションシップ クラスの作成は、関連元クラスと関連先クラスから始まります。DDL では、`RelationshipClassDescription` クラスがクラス間の関係を定義します。

同様の DDL 作成パターンに従って、`RelationshipClassDescription` オブジェクトを `SchemaBuilder.Create` メソッドに渡し、`SchemaBuilder.Build` を使用してリレーションシップ クラスを作成します。 次の例は、「Building」フィーチャ クラスと「BuildingType」テーブルの間のリレーションシップ クラスの作成を示しています。

```C#
// Creating the 'BuildingType' table with two fields - BuildingType and BuildingTypeDescription
FieldDescription buildingType = FieldDescription.CreateIntegerField("BuildingType");
FieldDescription buildingTypeDescription = FieldDescription.CreateStringField("BuildingTypeDescription", 100);

TableDescription buildingTableDescription = new TableDescription("BuildingType", new List<FieldDescription>() { buildingType, buildingTypeDescription });

TableToken buildingTypeTableToken = schemaBuilder.Create(buildingTableDescription);

// Creating the 'Building' feature class with three fields - BuildingId, Address, and BuildingType
FieldDescription buildingId = FieldDescription.CreateIntegerField("BuildingId");
FieldDescription buildingAddress = FieldDescription.CreateStringField("Address", 100);
FieldDescription usageSubType = FieldDescription.CreateIntegerField("UsageSubtype");

FeatureClassDescription featureClassDescription = new FeatureClassDescription("Building", new List<FieldDescription> { buildingId, buildingAddress, buildingType, usageSubType}, 
new ShapeDescription(GeometryType.Polygon, SpatialReferences.WGS84));

// Adding two subtypes- Marketing and Utility
featureClassDescription.SubtypeFieldDescription = new SubtypeFieldDescription(usageSubType.Name, new Dictionary<int, string> {{1,"Marketing"},{2,"Utility"}});

FeatureClassToken buildingToken = schemaBuilder.Create(featureClassDescription);

// Creating a 1:M, composite relationship between the 'Building' feature class and 'BuildingType' table
RelationshipClassDescription relationshipClassDescription = new RelationshipClassDescription("BuildingToBuildingType", new FeatureClassDescription(buildingToken), 
new TableDescription(buildingTypeTableToken), RelationshipCardinality.OneToMany, buildingType.Name, buildingType.Name)
{
  RelationshipType = RelationshipType.Composite
};
```

<!--
A set of relationship rules can be added to a relationship class to refine the cardinality and relationship combinations.  The `RelationshipRuleDescription` class defines a relationship rule. If a subtype exists in the dataset, the relationship rule description constructor takes the subtype code of the origin or the destination class; otherwise, it should be null.
-->
リレーションシップ ルールのセットをリレーションシップ クラスに追加して、カーディナリティとリレーションシップの組み合わせを絞り込むことができます。 `RelationshipRuleDescription` クラスは関係ルールを定義します。 データセットにサブタイプが存在する場合、リレーションシップ ルールの説明コンストラクターは、関連元または関連先クラスのサブタイプ コードを受け取ります。 それ以外の場合は、null にする必要があります。

```C#
// Adding a relationship rule for the building usage subtype ( Marketing)
relationshipClassDescription.RelationshipRuleDescriptions.Add(new RelationshipRuleDescription(1, null));
```

<!--
Finally, call the schema builder's create and build methods to enqueue and execute the DDL operations respectively.
-->
最後に、スキーマ ビルダーの create メソッドと build メソッドを呼び出して、それぞれ DDL 処理をキューに加え、実行します。

```C#
schemaBuilder.Create(relationshipClassDescription);
schemaBuilder.Build();
```

<!--
> Many-to-many (M:M) relationship classes require the relationship class to have its own table in the database. Therefore, you should use `AttributedRelationshipClassDescription` to create a many-to-many relationship.
-->
> 多対多（M:M）リレーションシップ クラスは、リレーションシップ クラスがデータベース内に独自のテーブルを持つことが必要です。したがって、多対多のリレーションシップを作成するには、`AttributedRelationshipClassDescription` を使用する必要があります。

<!--
### Creating Attributed Relationship Classes
-->
### 属性付きリレーションシップ クラスの作成

<!--
Creating an attributed relationship class follows many of the same principles as building a relationship class. The critical difference is that you must provide the destination primary and destination foreign keys.

The `AttributedRelationshipClassDescription` is used to create an attributed relationship class as below.
-->
属性付きリレーションシップ クラスの作成は、リレーションシップ クラスの作成と同じ原則の多くに従います。 重要な違いは、関連先の主キーと外部キーを指定する必要があることです。

`AttributedRelationshipClassDescription` は、以下のように属性付きリレーションシップ クラスを作成するために使用されます。

```C#
// Creating the 'BuildingType' table with two fields - BuildingType and BuildingTypeDescription
FieldDescription buildingType = FieldDescription.CreateIntegerField("BuildingType");
FieldDescription buildingTypeDescription = FieldDescription.CreateStringField("BuildingTypeDescription", 100);

TableDescription buildingTableDescription = new TableDescription("BuildingType", new List<FieldDescription>() { buildingType, buildingTypeDescription });

TableToken buildingTypeTableToken = schemaBuilder.Create(buildingTableDescription);

// Creating the 'Building' feature class with three fields - BuildingId, Address, and BuildingType
FieldDescription buildingId = FieldDescription.CreateIntegerField("BuildingId");
FieldDescription buildingAddress = FieldDescription.CreateStringField("Address", 100);

FeatureClassDescription featureClassDescription = new FeatureClassDescription("Building", new List<FieldDescription> { buildingId, buildingAddress, buildingType }, new ShapeDescription(GeometryType.Polygon, SpatialReferences.WGS84));

FeatureClassToken buildingToken = schemaBuilder.Create(featureClassDescription);

// Creating M:M relationship between the 'Building' feature class and 'BuildingType' table
AttributedRelationshipClassDescription attributedRelationshipClassDescription =
new AttributedRelationshipClassDescription("BuildingToBuildingType", new FeatureClassDescription(buildingToken),
  new TableDescription(buildingTypeTableToken), RelationshipCardinality.ManyToMany, "OBJECTID", "BuildingID", "OBJECTID", "BuildingTypeID");

// Adding attribute field in the relationship table - 'OwnershipPercentage' field (optional)
attributedRelationshipClassDescription.FieldDescriptions.Add(FieldDescription.CreateIntegerField("OwnershipPercentage"));

schemaBuilder.Create(attributedRelationshipClassDescription);
schemaBuilder.Build();
```

<!--
> An attributed relationship table can contain any user defined attributes. </br>

> The relationship table must have fields that act as foreign keys to the origin and destination class. These foreign keys relate to the primary keys on the origin and destination classes.
-->
> 属性付きリレーションシップ テーブルには、任意のユーザー定義属性を含めることができます。 </br>

> リレーションシップ テーブルには、関連元と関連先のクラスへの外部キーとして機能するフィールドが必要です。 これらの外部キーは、関連元クラスと関連先クラスの主キーに関連しています。

<!--
### Modifying Relationship classes
-->
### リレーションシップ クラスの変更

<!--
Once a relationship class is created, it cannot be modified. However, you can add, delete, and refine its rules and update the split policy using `SchemaBuilder.Modify`.

For an attributed relationship class, you can add or remove attribute fields from the intermediate relationship table; see the code snippet below.
-->
リレーションシップ クラスが作成されると、それを変更することはできません。 ただし、`SchemaBuilder.Modify` を使用して、そのルールを追加、削除、および調整し、スプリット ポリシーを更新できます。

属性付きリレーションシップ クラスの場合、中間リレーションシップ テーブルから属性フィールドを追加または削除できます。 以下のコード スニペットを参照してください。

```C#
AttributedRelationshipClassDescription attributedRelationshipClassDescription = new AttributedRelationshipClassDescription(attributedRelationshipClassDefinition);

// Update relationship split policy
attributedRelationshipClassDescription.RelationshipSplitPolicy = RelationshipSplitPolicy.UseDefault;

// Add a field in the relationship table
attributedRelationshipClassDescription.FieldDescriptions.Add(FieldDescription.CreateIntegerField("RelationshipStatus"));

// Add relationship rules based on subtypes,if available assuming origin class has subtype with code 1
attributedRelationshipClassDescription.RelationshipRuleDescriptions.Add(new RelationshipRuleDescription(1, null));

schemaBuilder.Modify(attributedRelationshipClassDescription);
schemaBuilder.Build();
```

<!--
### Deleting Relationship Classes
-->
### リレーションシップ クラスの削除

<!--
The SDK APIs can delete relationship classes by passing the relationship description object to the `SchemaBuilder.Delete` method, as shown below.
-->
SDK API は、以下に示すように、リレーションシップの説明オブジェクトを `SchemaBuilder.Delete` メソッドに渡すことにより、リレーションシップ クラスを削除できます。

```C#
// Relationship description from existing dataset
RelationshipClassDescription relationshipClassDescription = new RelationshipClassDescription(relationshipClassDefinition);

schemaBuilder.Delete(relationshipClassDescription);
schemaBuilder.Build();
```

<!--
Similar to feature classes, relationship classes also can be moved in and out of a feature dataset using `SchemaBuilder.AddRelationshipClass` and `SchemaBuilder.RemoveRelationshipClass` respectively. See the following code snippet for details.
-->
フィーチャクラスと同様に、リレーションシップ クラスも、それぞれ `SchemaBuilder.AddRelationshipClass` と `SchemaBuilder.RemoveRelationshipClass` を使用して、フィーチャ データセットの内外に移動できます。 詳細については、次のコード スニペットを参照してください。

```C#
// Get existing feature dataset and relationship class
FeatureDatasetDescription featureDatasetDescription = new FeatureDatasetDescription(featureDatasetDefinition);

RelationshipClassDescription relationshipClassDescription = new RelationshipClassDescription(relationshipClassDefinition);

// Remove relationship class from the feature dataset
schemaBuilder.RemoveRelationshipClass(featureDatasetDescription, relationshipClassDescription);

// Add relationship class in to the feature dataset
//schemaBuilder.AddRelationshipClass(featureDatasetDescription, relationshipClassDescription);

schemaBuilder.Build();
```

<!--
## Indexes
-->
## インデックス

<!--
The DDL APIs also support creating and removing of both spatial and attribute indexes. The `AttributeIndexDescription` and  `SpatialIndexDescription` classes define attribute and spatial indexes, respectively. The index creation or deletion process follows similar DDL creation and deletion patterns as other DDL operations.
-->
DDL API は、空間インデックスと属性インデックスの両方の作成と削除もサポートしています。 `AttributeIndexDescription` および `SpatialIndexDescription` クラスは、それぞれ属性インデックスと空間インデックスを定義します。インデックスの作成または削除プロセスは、他の DDL 操作と同様の DDL 作成および削除パターンに従います。

![](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/IndexDescriptionOMD.png "IndexDescription OMD")

<!--
### Creating Attribute Indexes
-->
### 属性インデックスの作成

<!--
To create an attribute index description object, the `AttributeIndexDescription` constructor takes the index name, the table dataset where the index is to be built, and a set of table fields participating in the index. The `AttributeIndexDescription` object is then passed to the `SchemaBuilder.Create` method, as illustrated below.
-->
属性インデックスの説明オブジェクトを作成するために、`AttributeIndexDescription` コンストラクターは、インデックス名、インデックスが構築されるテーブル データセット、およびインデックスに参加するテーブル フィールドのセットを受け取ります。 次に示すように、`AttributeIndexDescription` オブジェクトが `SchemaBuilder.Create` メソッドに渡されます。

```C#
// Creating a table with index from scratch

// Table fields
FieldDescription nameFieldDescription = FieldDescription.CreateStringField("Name", 50);
FieldDescription addressFieldDescription = FieldDescription.CreateStringField("Address", 200);

// Creating a table, 'Buildings' with two fields
TableDescription tableDescription = new TableDescription("Buildings", new List<FieldDescription>() { nameFieldDescription, addressFieldDescription });

// Enqueue DDL operation to create a table
TableToken tableToken = schemaBuilder.Create(tableDescription);

// Creating an attribute index named as 'Idx' with two participating fields
AttributeIndexDescription attributeIndexDescription = new AttributeIndexDescription("Idx", new TableDescription(tableToken), 
	new List<string> { nameFieldDescription.Name, addressFieldDescription.Name });

// Enqueue DDL operation to create attribute index
schemaBuilder.Create(attributeIndexDescription);

// Execute build indexes operation
bool isBuildSuccess = schemaBuilder.Build();
```

<!--
### Creating Spatial Indexes
-->
### 空間インデックスの作成

<!--
The `SpatialIndexDescription` constructor takes a feature class description to create a spatial index description object. Then you can call `SchemaBuilder.Create` and `SchemaBuilder.Build` to build the spatial index, as shown below.
-->
`SpatialIndexDescription` コンストラクターは、フィーチャクラスの説明を取得して、空間インデックスの説明オブジェクトを作成します。 次に、以下に示すように、`SchemaBuilder.Create` と `SchemaBuilder.Build` を呼び出して、空間インデックスを構築できます。

```C#
// Creating the spatial index description object
SpatialIndexDescription spatialIndexDescription = new SpatialIndexDescription(new FeatureClassDescription(featureClassDefinition));

// Enqueue DDL operation for spatial index creation
schemaBuilder.Create(spatialIndexDescription);

// Execute build index DDL operation
bool isBuildSuccess = schemaBuilder.Build();
```

<!--
> This operation will recalculate the spatial index if a dataset already has the spatial index.
-->
> データセットに既に空間インデックスがある場合、この操作は空間インデックスを再計算します。

<!--
### Deleting Indexes
-->
### インデックスの削除

<!--
Following the DDL delete pattern, you can use `SchemaBuilder.Delete` to delete indexes.
-->
DDL の削除パターンに従って、`SchemaBuilder.Delete` を使用してインデックスを削除できます。

```C#
#region Removing attribute index
// Find attribute index to be removed 
Index indexToRemove = featureClassDefinition.GetIndexes().First(f => f.GetName().Equals("IndexNameToBeRemoved"));

// Index description of the index to be removed 
AttributeIndexDescription indexDescriptionToRemove = new AttributeIndexDescription(indexToRemove, new TableDescription(featureClassDefinition));

// Enqueue DDL operation to remove attribute index 
schemaBuilder.Delete(indexDescriptionToRemove);
#endregion

# region Removing spatial index
// Create spatial description  
SpatialIndexDescription spatialIndexDescription = new SpatialIndexDescription(new FeatureClassDescription(featureClassDefinition));

// Enqueue DDL operation to remove spaital index 
schemaBuilder.Delete(spatialIndexDescription);
# endregion

// Execute delete indexes operation
bool isDeleteIndexSuccess = schemaBuilder.Build();
```

<!--
## Geodatabases
-->
## ジオデータベース

<!--
### File Geodatabases
-->
### ファイル ジオデータベース

<!--
Creating and deleting file geodatabases follows a slightly different pattern than other DDL operations.  Static routines on the `SchemaBuilder` class called [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72611.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72613.html) are used to create and delete file geodatabases. Both routines take a [`FileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) as an argument.

If a file geodatabase is in use it cannot be deleted.  All geodatabase objects that refer to the file geodatabase, or datasets or rows within it, must be disposed prior to deletion.
-->
ファイル ジオデータベースの作成と削除は、他の DDL 操作とは若干異なるパターンで行われます。ファイル ジオデータベースの作成と削除には、[`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72611.html) と [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72613.html) という SchemaBuilder クラスの静的ルーチンが使用されます。両方のルーチンは、[`FileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) を引数として取ります。

ファイル ジオデータベースが使用されている場合、それを削除することはできません。 ファイル ジオデータベース、またはその中のデータセットや行を参照するすべてのジオデータベース オブジェクトは、削除する前に破棄しなければなりません。

<!--
### Mobile Geodatabases
-->
### モバイル ジオデータベース

<!--
Creating and deleting mobile geodatabases follows a similar pattern as creating and deleting [file geodatabases](#file-geodatabases).  Static routines on the `SchemaBuilder` class called   [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73433.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73434.html) create and delete mobile geodatabases. Both routines take a [`MobileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72301.html) as an argument.

Like a file geodatabase, a mobile geodatabase cannot be deleted if it is in use. All geodatabase objects that refer to the mobile geodatabase, or datasets or rows within it, must be disposed prior to deletion.
-->
モバイル ジオデータベースの作成と削除は、[ファイル ジオデータベース](#ファイル-ジオデータベース)の作成と削除と同様のパターンに従います。[`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73433.html) と [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73434.html) という SchemaBuilder クラスの静的ルーチンがモバイル ジオデータベースの作成と削除を行います。どちらのルーチンも、[`MobileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72301.html) を引数として取ります。

ファイル ジオデータベースのように、モバイル ジオデータベースは使用中であれば削除できません。モバイル ジオデータベース、またはその中のデータセットや行を参照するすべてのジオデータベース オブジェクトは、削除する前に破棄しなければなりません。

<!--
### Memory Geodatabases
-->
### メモリ ジオデータベース

<!--
ArcGIS Pro supports a concept of memory geodatabases.  Memory geodatabases are often significantly faster than writing to on-disk formats.  Data written into memory is temporary and is deleted when the application is closed.  Memory geodatabases are stored in your system’s physical memory, and your system may run low on memory if you write large datasets into the workspace.  

> Geoprocessing supports [two kinds of memory geodatabases](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/the-in-memory-workspace.htm).  The Pro SDK only supports the `memory` variant, not the legacy `in_memory` workspace.

To create a memory geodatabase, first create a [`MemoryConnectionProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72541.html) object.  There are two constructors for this class.  The default constructor returns a pointer to the same `memory` geodatabase used by geoprocessing.  The second constructor takes a string.  Passing in “memory” also returns a pointer to the geoprocessing `memory` workspace.  Passing in another value creates a unique memory geodatabase with the specified name.  (The string “in_memory” generates an error, to avoid any possible confusion with the unsupported `in_memory` workspace.)

Once the `MemoryConnectionProperties` object is created, static routines on the `SchemaBuilder` class, [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72612.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72614.html), can be used to create and delete the memory geodatabase.

After the geodatabase is created, tables and feature classes can be created inside it using the regular DDL routines.

The code below shows an example of creating a memory geodatabase called "MyMemoryGeodatabase":
-->
ArcGIS Pro は、メモリ ジオデータベースの概念をサポートしています。多くの場合、メモリ ジオデータベースは、オンディスク フォーマットへの書き込みよりも大幅に高速です。メモリに書き込まれたデータは一時的なものであり、アプリケーションを閉じると削除されます。メモリ ジオデータベースはシステムの物理メモリに保存されており、大きなデータセットをワークスペースに書き込むと、システムのメモリが不足する可能性があります。

> ジオプロセシングは [2種類のメモリ ジオデータベース](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/the-in-memory-workspace.htm) をサポートしています。Pro SDK は、従来の  `in_memory` ワークスペースではなく、`memory` バリアントのみをサポートします。

メモリ ジオデータベースを作成するには、最初に [`MemoryConnectionProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72541.html) オブジェクトを作成します。このクラスには2つのコンストラクターがあります。デフォルトのコンストラクターは、ジオプロセシングで使用されるのと同じ `memory` ジオデータベースへのポインタを返します。2番目のコンストラクターは文字列を取ります。「memory」を渡すと、ジオプロセシングの `memory` ワークスペースへのポインタも返されます。別の値を渡すと、指定した名前で一意のメモリ ジオデータベースが作成されます。（文字列の「in_memory」は、サポートされていない `in_memory` ワークスペースとの混同を避けるために、エラーを生成します。）

`MemoryConnectionProperties` オブジェクトが作成されると、`SchemaBuilder` クラスの静的ルーチン [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72612.html) および [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72614.html) を使用して、メモリ ジオデータベースを作成および削除できます。

ジオデータベースが作成された後、通常の DDL ルーチンを使用して、ジオデータベース内にテーブルとフィーチャクラスを作成できます。

以下のコードは、「MyMemoryGeodatabase」と呼ばれるメモリ ジオデータベースを作成する例を示しています。

```
// Create the memory connection properties to connect to the memory geodatabase named as 'MyMemoryGeodatabase'

MemoryConnectionProperties memoryConnectionProperties = new MemoryConnectionProperties("MyMemoryGeodatabase");

// Create and use the memory geodatabase
using (Geodatabase geodatabase = new Geodatabase(memoryConnectionProperties))
{
  // Create additional schema here
}
```

<!--
The DDL API is used to create and delete geodatabases and geodatabase schema objects.
-->
DDL API は、ジオデータベースおよびジオデータベース スキーマ オブジェクトの作成と削除に使用されます。

```
Language:      C#
Subject:       Geodatabase DDL
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          05/19/2022
ArcGIS Pro:    3.0
Visual Studio: 2022
```

<!-- Do not remove this sub-title -->
<!--
#### In this topic
-->
#### トピック

<!-- TO DO: Create a list of relative links for the sub-topics in this section.  For example:-->

<!--
* [Introduction](#introduction)<br>
* [General Usage](#general-usage)<br>
  * [Tokens](#tokens)<br>
* [Tables and Feature Classes](#tables-and-feature-classes)<br>
  * [Creating Tables and Feature Classes](#creating-tables-and-feature-classes)<br>
  * [Modifying and Renaming Tables and Feature Classes](#modifying-and-renaming-tables-and-feature-classes)<br>
  * [Deleting Tables and Feature Classes](#deleting-tables-and-feature-classes)<br>
* [Domains](#domains)<br>
* [Feature Datasets](#feature-datasets)<br>
* [Annotation](#Annotation)<br> 
    * [Creating Annotation Feature Classes](#creating-annotation-feature-classes)<br>
    * [Deleting Annotation Feature Classes](#deleting-annotation-feature-classes)<br>
* [Geodatabases](#geodatabases)<br>
  * [File Geodatabases](#file-geodatabases)<br>
  * [Mobile Geodatabases](#mobile-geodatabases)<br>
  * [Memory Geodatabases](#memory-geodatabases)<br>
-->
* [導入](#導入)<br>
* [一般的な使い方](#一般的な使い方)<br>
  * [トークン](#トークン)<br>
* [テーブルとフィーチャクラス](#テーブルとフィーチャクラス)<br>
  * [テーブルとフィーチャクラスの作成](#テーブルとフィーチャクラスの作成)<br>
  * [テーブルとフィーチャクラスの修正と名前の変更](#テーブルとフィーチャクラスの修正と名前の変更)<br>
  * [テーブルとフィーチャクラスの削除](#テーブルとフィーチャクラスの削除)<br>
* [ドメイン](#ドメイン)<br>
* [フィーチャ データセット](#フィーチャ-データセット)<br>
* [アノテーション](#アノテーション)<br> 
    * [アノテーション フィーチャクラスの作成](#アノテーション-フィーチャクラスの作成)<br>
    * [アノテーション フィーチャクラスの削除](#アノテーション-フィーチャクラスの削除)<br>
* [ジオデータベース](#ジオデータベース)<br>
  * [ファイル ジオデータベース](#ファイル-ジオデータベース)<br>
  * [モバイル ジオデータベース](#モバイル-ジオデータベース)<br>
  * [メモリ ジオデータベース](#メモリ-ジオデータベース)<br>

<!-- Do not delete the asterisk. It is a line formatting. -->

***

<!-- TO DO: Write your concept content here. Use the tool bar at the top of this wiki editor to create links, images, code blocks, formatting, etc.--> 
<!-- Refer to https://devtopia.esri.com/ArcGISPro-SDK/knowledge-base/wiki/ArcGIS-Pro-SDK-Contribution-Guide for detailed help on working on these pages. -->

<!--
## Introduction
-->
## 導入

<!--
The ArcGIS Pro SDK provides a limited amount of geodatabase DDL (data definitnion language) functionality.

The following functionalities are available on the specified geodatabase types.
-->
ArcGIS Pro SDK は、限られたジオデータベースの DDL（データ定義言語）機能を提供します。

以下の機能は、指定されたジオデータベース タイプで使用できます。

<!--
| Capability | File Geodatabase | Mobile Geodatabase | Enterprise Geodatabase | Memory Geodatabase |
| -----------| -----------------| -------------------| ---------------------- | ------------------ |
| Creating, modifying, renaming, and deleting tables |✔ | ✔ | ✔ | ✔ |
| Creating, modifying, renaming, and deleting feature classes | ✔ | ✔ | ✔ | ✔ |
| Creating, renaming, and deleting feature datasets; moving feature classes into and out of feature datasets | ✔ | ✔ | ✔ | |
| Creating and deleting domains | ✔ | ✔ | ✔ | ✔ |
| Creating and deleting annotation feature classes | ✔ | ✔ | ✔ | |
| Creating and deleting geodatabases | ✔ | ✔ | | ✔ |
-->
| 機能 | ファイル ジオデータベース | モバイル ジオデータベース |エンタープライズ ジオデータベース | メモリ ジオデータベース |
| -----------| -----------------| -------------------| ---------------------- | ------------------ |
| テーブルの作成、修正、名前の変更、削除 | ✔ | ✔ | ✔ | ✔ |
| フィーチャクラスの作成、修正、名前の変更、削除 | ✔ | ✔ | ✔ | ✔ |
| フィーチャ データセットの作成、名前の変更、削除 / フィーチャクラスをフィーチャ データセットに移動、フィーチャ データセットから削除  | ✔ | ✔ | ✔ | |
| ドメインの作成と削除 | ✔ | ✔ | ✔ | ✔ |
| アノテーション フィーチャクラスの作成と削除 | ✔ | ✔ | ✔ | |
| ジオデータベースの作成と削除 | ✔ | ✔ | | ✔ |

<!--
No DDL operations are supported on other geodatabase or datastore types.  

Our intention is to expand these capabilities in subsequent releases. Until then, additional DDL operations must be performed using the [Geoprocessing API](ProConcepts-Geoprocessing).

All of the classes described here can be found in the `ArcGIS.Core.Data.DDL` namespace.
-->
他のジオデータベースやデータストア タイプに対する DDL 操作はサポートされていません。 

今後のリリースでは、これらの機能を拡張していく予定です。それまでは、[Geoprocessing API](ProConcepts-Geoprocessing) を使用して追加の DDL 操作を実行する必要があります。

ここで説明するすべてのクラスは、`ArcGIS.Core.Data.DDL` 名前空間で見つけることができます。

<!--
## General Usage
-->
## 一般的な使い方

<!--
As with most of the geodatabase API, the classes and methods detailed here are intended to be called on the Main CIM Thread (MCT) as described in [ProConcepts-Geodatabase](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase).

The DDL routines follow a common pattern.  A `Description` class is used to specify the schema object to be created or deleted.  For example, a [`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) describes a table.  One of the properties of a table description is a list of [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) objects to specify the fields.
-->
ほとんどのジオデータベース API と同様に、ここで詳述されているクラスとメソッドは、[ProConcepts-ジオデータベース](https://github.com/esrijapan/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase) で説明されているように、メイン CIM スレッド（MCT）で呼び出されることを意図しています。

DDL ルーチンは共通のパターンに従います。`Description` クラスは，作成または削除されるスキーマオブジェクトを指定するために使用されます。例えば，[`TableDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40950.html) はテーブルを記述します。テーブルの記述のプロパティの1つは、フィールドを指定するための [`FieldDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40868.html) オブジェクトのリストです。
```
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

![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/DescriptionOMD.png "Description object model diagram")

<!--
Schema objects are created and deleted using a [`SchemaBuilder`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40912.html) object, which is constructed with a `Geodatabase`.  The file, mobile, enterprise, and memory geodatabases are supported for the schema creation.
-->
スキーマオブジェクトは [`SchemaBuilder`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40912.html) オブジェクトを使用して作成および削除されますが、このオブジェクトは `Geodatabase` を用いて構築されます。スキーマの作成は、ファイル、モバイル、エンタープライズ、メモリー ジオデータベースに対応しています。

```
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);
```

DDL operations for creation are enqueued with the schema builder using a set of calls to `Create` methods.

```
// Add the creation of the table to our list of DDL tasks
schemaBuilder.Create(tableDescription);
```

<!--
The set of DDL operations is then executed with a call to [`Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html).  If the process fails, the [`ErrorMessages`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40935.html) property can be queried to find out what went wrong.
-->
その後、[`Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) を呼び出すことで、一連の DDL 操作が実行されます。処理が失敗した場合には、[`ErrorMessages`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40935.html) プロパティをクエリして、何が問題だったのかを知ることができます。

```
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

![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/SchemaBuilderOMD.png "SchemaBuilder object model diagram")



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

 ![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FieldDescription.png "FieldDescription class")

<!--
Each of these represents the definition of a field to be created on the new table.  You can create a `FieldDescription` from an existing `Field` or by individually setting properties.  Static helper routines are provided for creating common types of fields.  Some examples of creating fields are shown below:
-->
これらはそれぞれ、新しいテーブルに作成されるフィールドの定義を表しています。既存の `Field` から `FieldDescription` を作成することもできますし、個別にプロパティを設定することもできます。一般的なタイプのフィールドを作成するための静的なヘルパールーチンが用意されています。以下にフィールド作成の例を示します。

```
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

![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/TableDescription.png "TableDescription class")

<!--
The `TableDescription` is passed to [`SchemaBuilder.Create`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40921.html) and then [`SchemaBuilder.Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) is used to actually create the table.
-->
`TableDescription` は [`SchemaBuilder.Create`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40921.html) に渡され、[`SchemaBuilder.Build`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40919.html) を使って実際にテーブルを作成します。

```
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

![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FeatureClassDescription.png "FeatureClassDescription class")

![](http://ARCGIS.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/ShapeDescription.png "ShapeDescription class")

<!--
`ShapeDescription` objects can be created from a set of properties or by using the [`FeatureClassDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) of an existing feature class.
-->
`ShapeDescription` オブジェクトは、プロパティのセットから作成するか、既存のフィーチャクラスの [`FeatureClassDefinition`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic7018.html) を使用して作成することができます。

```
// Create a ShapeDescription object
ShapeDescription shapeDescription = new ShapeDescription(GeometryType.Point, spatialReference);

// Alternatively, ShapeDescriptions can be created from another feature class.  In this case, the new feature class will inherit the same shape properties of the existing class
ShapeDescription alternativeShapeDescription = new ShapeDescription(existingFeatureClass.GetDefinition());
```

<!--
The final step is to create a [`FeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40833.html) and build the feature class using the same pattern described above.
-->
最終的には、[`FeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40833.html) を作成し、上述したのと同じパターンでフィーチャクラスを構築します。

```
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
### テーブルとフィーチャクラスの修正と名前の変更

<!--
The DDL APIs can be used to modify an existing table or feature class.

First, create a new `Description` object that matches the new definition of the table.  The `Name` property should match the name of an existing table. Then call the `Modify` method on the `SchemaBuilder` class.  The example below shows how to add two fields to an existing feature class.
-->
DDL API を使って、既存のテーブルやフィーチャクラスを修正することができます。

まず、テーブルの新しい定義にマッチする新しい `Description` オブジェクトを作成します。`Name` プロパティは既存のテーブルの名前と一致させます。次に、`SchemaBuilder` クラスの `Modify` メソッドを呼び出します。以下の例では、既存のフィーチャクラスに2つのフィールドを追加する方法を示しています。

```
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
To rename a table or feature class, create a `Description` object that matches the table you wish to rename.  Then call the [`Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) method on the SchemaBuilder class, as shown below:
-->
テーブルやフィーチャクラスの名前を変更するには、名前を変更したいテーブルに一致する `Description` オブジェクトを作成します。そして、以下のように、SchemaBuilder クラスの [`Rename`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40934.html) メソッドを呼び出します。

```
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
### Deleting Tables and Feature Classes
-->
### テーブルとフィーチャクラスの削除

<!--
Tables and feature classes can be deleted. To do this, create a  `Description` and pass it to the [`SchemaBuilder.Delete`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40928.html) method.  `TableDescription` and `FeatureClassDescription` objects can be easily constructed by passing in the defintion of an existing table or feature class.
-->
テーブルやフィーチャクラスは削除することができます。これを行うには、`Description` を作成し、それを [`SchemaBuilder.Delete`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40928.html) メソッドに渡します。`TableDescription` や `FeatureClassDescription` オブジェクトは、既存のテーブルやフィーチャクラスの定義を渡すことで簡単に作成できます。

```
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
Both coded value and range domains can be created with the Pro SDK.  The same pattern for other DDL operations applies here- create a `Description` object and call `SchemaBuilder.Create`.  This example shows how to create a coded value domain for water pipes.
-->
コード値と範囲のドメインの両方を Pro SDK で作成することができます。他の DDL 操作と同じパターンがここでも適用されます - `Description` オブジェクトを作成して `SchemaBuilder.Create` を呼び出します。この例では、水道管のコード値ドメインを作成する方法を示します。

```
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
Likewise, domains can be deleted using `SchemaBuilder.Delete`, passing in a [`CodedValueDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40797.html) or [`RangeDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40891.html).  Domains to be deleted cannot be in use by any fields in the geodatabase.
-->
同様に、ドメインは、[`CodedValueDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40797.html) または[`RangeDomainDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic40891.html) を渡して、`SchemaBuilder.Delete` を使用して削除できます。削除するドメインは、ジオデータベースのどのフィールドでも使用できません。

<!--
## Feature Datasets
-->
## フィーチャ データセット

<!--
Feature datasets can be created and deleted using the same pattern as other DDL operations.  
-->
フィーチャ データセットは、他の DDL 操作と同じパターンを使用して作成および削除できます。

```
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

```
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
DDL API はアノテーション フィーチャークラスの作成もサポートしています。[テーブルとフィーチャクラスの作成](#テーブルとフィーチャクラスの作成)と同様に、アノテーション フィーチャークラスの作成は、`FieldDescription` オブジェクトと `ShapeDescription` オブジェクトのリストから始まります。

![](https://arcgis.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/AnnotationFeatureClassDescriptionClass.PNG "AnnotationFeatureClassDescription class")

```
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

This example shows how a 	[`CIMMaplexGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic2956.html) object can be used:
-->
その後、適切なラベルエンジン用の一般的な配置プロパティオブジェクトを作成します。

この例では、[`CIMMaplexGeneralPlacementProperties`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic2956.html) オブジェクトの使用方法を示しています。
```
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
```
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


```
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

```
// Create a list of CIM label classes
List<CIMLabelClass> labelClasses = new List<CIMLabelClass> { greenLabelClass, blueLabelClass };
```

<!--
Finally, create an [`AnotationFeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73181.html) and build the annotation feature class using the same DDL create operation pattern described above:
-->
最後に、[`AnotationFeatureClassDescription`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73181.html) を作成し、上述の DDL 作成操作と同じパターンでアノテーション フィーチャクラスを構築します。

```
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
フィーチャーリンクされたアノテーション フィーチャークラスを作成するには、リンクされたフィーチャークラスの `FeatureClassDescription` を `AnnotationFeatureClassDescription` の作成時に渡す必要があります。

```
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
### Deleting Annotation Feature Classes
-->
### アノテーション フィーチャクラスの削除
<!--
Like [tables and feature classes](#deleting-tables-and-feature-classes), the annotation feature classes can be deleted using the same DDL delete operation pattern. First, create an `AnnotationFeatureClassDescription` object and then call `SchemaBuilder.Delete`:
-->
[テーブルとフィーチャークラス](#テーブルとフィーチャクラスの削除)のように、アノテーション フィーチャクラスも同じ DDL の削除操作パターンで削除できます。まず、`AnnotationFeatureClassDescription` オブジェクトを作成してから `SchemaBuilder.Delete` を呼び出します。

```
// Create a SchemaBuilder object
SchemaBuilder schemaBuilder = new SchemaBuilder(geodatabase);

// Createa an AnnotationFeatureDescription object
AnnotationFeatureClassDescription annotationFeatureClassDescription = new AnnotationFeatureClassDescription(annotationFeatureClass.GetDefinition());

//Add the deletion of annotation feature class to the list of DDL tasks
schemaBuilder.Delete(annotationFeatureClassDescription);

// Execute the DDL
schemaBuilder.Build();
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
Creating and deleting file geodatabases follow a slightly different pattern than the other DDL operations.  Static routines on the `SchemaBuilder` class called [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72611.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72613.html) are used to create and delete file geodatabases. Both routines take a [`FileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) as an argument.

If a file geodatabase is in use, it cannot be deleted.  All geodatabase objects that refer to the file geodatabase, or datasets or rows within it, must be disposed prior to deletion.
-->
ファイル ジオデータベースの作成と削除は、他の DDL 操作とは若干異なるパターンで行われます。ファイル ジオデータベースの作成と削除には、[`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72611.html) と [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72613.html) という SchemaBuilder クラスの静的ルーチンが使用されます。両方のルーチンは、[`FileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic14990.html) を引数として取ります。

ファイル ジオデータベースが使用されている場合、それを削除することはできません。 ファイル ジオデータベース、またはその中のデータセットや行を参照するすべてのジオデータベース オブジェクトは、削除する前に破棄しなければなりません。

<!--
### Mobile Geodatabases
-->
### モバイル ジオデータベース
<!--
Creating and deleting mobile geodatabases follow a similar pattern as creating and deleting [file geodatabases](#file-geodatabases).  Static routines on the `SchemaBuilder` class called   [`CreateGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73433.html) and [`DeleteGeodatabase`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic73434.html) create and delete mobile geodatabases. Both routines take a [`MobileGeodatabaseConnectionPath`](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/topic72301.html) as an argument.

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
// Create the memory connection properties to connect to  default memory geodatabase
MemoryConnectionProperties memoryConnectionProperties = new MemoryConnectionProperties("MyMemoryGeodatabase");

// Create and use the memory geodatabase
using (Geodatabase geodatabase = SchemaBuilder.CreateGeodatabase(memoryConnectionProperties))
{
  // Create additional schema here
}
```


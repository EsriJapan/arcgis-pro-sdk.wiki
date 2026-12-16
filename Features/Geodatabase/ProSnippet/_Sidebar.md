[Home](../wiki)

### ProSnippets: GeoDatabase


### [Geodatabases and Datastores](ProSnippets-GeoDatabase#geodatabases-and-datastores)

* [Example of handling missing datasets in a geodatabase.](ProSnippets-GeoDatabase#example-of-handling-missing-datasets-in-a-geodatabase)<br>
* [Opening a File Geodatabase given the path](ProSnippets-GeoDatabase#opening-a-file-geodatabase-given-the-path)<br>
* [Opening a Mobile Geodatabase given the path](ProSnippets-GeoDatabase#opening-a-mobile-geodatabase-given-the-path)<br>
* [Opening an Enterprise Geodatabase using connection properties](ProSnippets-GeoDatabase#opening-an-enterprise-geodatabase-using-connection-properties)<br>
* [Connect to the ArcGISServer using a connection file](ProSnippets-GeoDatabase#connect-to-the-arcgisserver-using-a-connection-file)<br>
* [Connecting to a Feature Service using a URL](ProSnippets-GeoDatabase#connecting-to-a-feature-service-using-a-url)<br>
* [Connecting to Different Types of Feature Services](ProSnippets-GeoDatabase#connecting-to-different-types-of-feature-services)<br>
* [Get the Data Connection Properties from a Feature Service](ProSnippets-GeoDatabase#get-the-data-connection-properties-from-a-feature-service)<br>
* [Obtaining Geodatabase from Project Item](ProSnippets-GeoDatabase#obtaining-geodatabase-from-project-item)<br>
* [Getting Database Connection Properties from a Connection File](ProSnippets-GeoDatabase#getting-database-connection-properties-from-a-connection-file)<br>
* [Obtaining Geodatabase from FeatureLayer](ProSnippets-GeoDatabase#obtaining-geodatabase-from-featurelayer)<br>
* [Executing SQL Statements](ProSnippets-GeoDatabase#executing-sql-statements)<br>

### [Definitions](ProSnippets-GeoDatabase#definitions)

* [Obtaining Definition from Geodatabase](ProSnippets-GeoDatabase#obtaining-definition-from-geodatabase)<br>
* [Obtaining List of Definitions from Geodatabase](ProSnippets-GeoDatabase#obtaining-list-of-definitions-from-geodatabase)<br>
* [Obtaining Definitions from a Feature Service by Layer ID](ProSnippets-GeoDatabase#obtaining-definitions-from-a-feature-service-by-layer-id)<br>
* [Obtaining Related Definitions from Geodatabase](ProSnippets-GeoDatabase#obtaining-related-definitions-from-geodatabase)<br>
* [Getting a Table Definition from a Layer](ProSnippets-GeoDatabase#getting-a-table-definition-from-a-layer)<br>

### [Datasets](ProSnippets-GeoDatabase#datasets)

* [Opening datasets from Geodatabase](ProSnippets-GeoDatabase#opening-datasets-from-geodatabase)<br>
* [Opening datasets from a Feature Service by Layer ID](ProSnippets-GeoDatabase#opening-datasets-from-a-feature-service-by-layer-id)<br>
* [Checking for the existence of a Table](ProSnippets-GeoDatabase#checking-for-the-existence-of-a-table)<br>
* [Checking for the existence of a Feature Class](ProSnippets-GeoDatabase#checking-for-the-existence-of-a-feature-class)<br>
* [Opening RelationshipClass between two Tables](ProSnippets-GeoDatabase#opening-relationshipclass-between-two-tables)<br>
* [Obtaining related Feature Classes from a Relationship Class](ProSnippets-GeoDatabase#obtaining-related-feature-classes-from-a-relationship-class)<br>
* [Opening a FeatureClass from a ShapeFile Datastore](ProSnippets-GeoDatabase#opening-a-featureclass-from-a-shapefile-datastore)<br>
* [Opening a CAD Datastore](ProSnippets-GeoDatabase#opening-a-cad-datastore)<br>

### [Queries](ProSnippets-GeoDatabase#queries)

* [Searching a Table using QueryFilter](ProSnippets-GeoDatabase#searching-a-table-using-queryfilter)<br>
* [Searching a Table for non-Latin characters](ProSnippets-GeoDatabase#searching-a-table-for-non-latin-characters)<br>
* [Searching a Table using a set of ObjectIDs](ProSnippets-GeoDatabase#searching-a-table-using-a-set-of-objectids)<br>
* [Searching a FeatureClass using SpatialQueryFilter](ProSnippets-GeoDatabase#searching-a-featureclass-using-spatialqueryfilter)<br>
* [Selecting Rows from a Table](ProSnippets-GeoDatabase#selecting-rows-from-a-table)<br>
* [Selecting Features from a FeatureClass](ProSnippets-GeoDatabase#selecting-features-from-a-featureclass)<br>
* [Gets the count of a Table or FeatureClass](ProSnippets-GeoDatabase#gets-the-count-of-a-table-or-featureclass)<br>
* [Sorting a Table](ProSnippets-GeoDatabase#sorting-a-table)<br>
* [Calculating Statistics on a Table](ProSnippets-GeoDatabase#calculating-statistics-on-a-table)<br>
* [Evaluating a QueryDef on a single table](ProSnippets-GeoDatabase#evaluating-a-querydef-on-a-single-table)<br>
* [Evaluating a QueryDef on a Join using WHERE Clause](ProSnippets-GeoDatabase#evaluating-a-querydef-on-a-join-using-where-clause)<br>
* [Evaluating a QueryDef on a OUTER JOIN](ProSnippets-GeoDatabase#evaluating-a-querydef-on-a-outer-join)<br>
* [Evaluating a QueryDef on a INNER join](ProSnippets-GeoDatabase#evaluating-a-querydef-on-a-inner-join)<br>
* [Evaluating a QueryDef on a nested - INNER  and  OUTER join](ProSnippets-GeoDatabase#evaluating-a-querydef-on-a-nested---inner--and--outer-join)<br>
* [Create Default QueryDescription for a Database table and obtain the ArcGIS.Core.Data.Table for the QueryDescription](ProSnippets-GeoDatabase#create-default-querydescription-for-a-database-table-and-obtain-the-arcgiscoredatatable-for-the-querydescription)<br>
* [Create QueryDescription from a custom query for a Database table](ProSnippets-GeoDatabase#create-querydescription-from-a-custom-query-for-a-database-table)<br>
* [Create QueryDescription from a join query where there is no non-nullable unique id column](ProSnippets-GeoDatabase#create-querydescription-from-a-join-query-where-there-is-no-non-nullable-unique-id-column)<br>
* [Create QueryDescription from a query for a Database table which has more than one shape type](ProSnippets-GeoDatabase#create-querydescription-from-a-query-for-a-database-table-which-has-more-than-one-shape-type)<br>
* [Create QueryDescription from a query for an SQLite Database table](ProSnippets-GeoDatabase#create-querydescription-from-a-query-for-an-sqlite-database-table)<br>
* [Using SQLSyntax to form platform agnostic queries](ProSnippets-GeoDatabase#using-sqlsyntax-to-form-platform-agnostic-queries)<br>
* [Fulltext search query](ProSnippets-GeoDatabase#fulltext-search-query)<br>
* [Joining a file geodatabase feature class to an Oracle database query layer feature class with a virtual relationship class](ProSnippets-GeoDatabase#joining-a-file-geodatabase-feature-class-to-an-oracle-database-query-layer-feature-class-with-a-virtual-relationship-class)<br>
* [Joining two tables from different geodatabases](ProSnippets-GeoDatabase#joining-two-tables-from-different-geodatabases)<br>
* [Creating a QueryTable using a query which joins two versioned tables in a geodatabase](ProSnippets-GeoDatabase#creating-a-querytable-using-a-query-which-joins-two-versioned-tables-in-a-geodatabase)<br>
* [Checking a field value for null](ProSnippets-GeoDatabase#checking-a-field-value-for-null)<br>
* [Get domain string from a field](ProSnippets-GeoDatabase#get-domain-string-from-a-field)<br>
* [Get datastore or workspace properties](ProSnippets-GeoDatabase#get-datastore-or-workspace-properties)<br>
* [Pagination in QueryFilter](ProSnippets-GeoDatabase#pagination-in-queryfilter)<br>
* [Illustrate version conflict information from a reconcile operation](ProSnippets-GeoDatabase#illustrate-version-conflict-information-from-a-reconcile-operation)<br>
* [Explore contingent attribute values](ProSnippets-GeoDatabase#explore-contingent-attribute-values)<br>
* [Validate contingent attribute values](ProSnippets-GeoDatabase#validate-contingent-attribute-values)<br>
* [Get possible contingent values](ProSnippets-GeoDatabase#get-possible-contingent-values)<br>

### [Editing](ProSnippets-GeoDatabase#editing)

* [Creating a Row](ProSnippets-GeoDatabase#creating-a-row)<br>
* [Creating a Feature](ProSnippets-GeoDatabase#creating-a-feature)<br>
* [Modifying a Row](ProSnippets-GeoDatabase#modifying-a-row)<br>
* [Modifying a Feature](ProSnippets-GeoDatabase#modifying-a-feature)<br>
* [Writing a value into a Guid column](ProSnippets-GeoDatabase#writing-a-value-into-a-guid-column)<br>
* [Deleting a Row/Feature](ProSnippets-GeoDatabase#deleting-a-rowfeature)<br>
* [Split a feature by geometry](ProSnippets-GeoDatabase#split-a-feature-by-geometry)<br>
* [Adding Attachments](ProSnippets-GeoDatabase#adding-attachments)<br>
* [Updating Attachments](ProSnippets-GeoDatabase#updating-attachments)<br>
* [Deleting Attachments](ProSnippets-GeoDatabase#deleting-attachments)<br>
* [Writing a Blob field](ProSnippets-GeoDatabase#writing-a-blob-field)<br>
* [Reading a Blob field](ProSnippets-GeoDatabase#reading-a-blob-field)<br>
* [Getting Rows related by RelationshipClass](ProSnippets-GeoDatabase#getting-rows-related-by-relationshipclass)<br>
* [Creating a Relationship](ProSnippets-GeoDatabase#creating-a-relationship)<br>
* [Deleting a Relationship](ProSnippets-GeoDatabase#deleting-a-relationship)<br>
* [Using an Insert Cursor](ProSnippets-GeoDatabase#using-an-insert-cursor)<br>
* [Creating a new Annotation Feature in an Annotation FeatureClass using a RowBuffer](ProSnippets-GeoDatabase#creating-a-new-annotation-feature-in-an-annotation-featureclass-using-a-rowbuffer)<br>

### [Versioning](ProSnippets-GeoDatabase#versioning)

* [Connecting to a Version](ProSnippets-GeoDatabase#connecting-to-a-version)<br>
* [Reconciling and Posting a Version with its Parent in separate edit sessions](ProSnippets-GeoDatabase#reconciling-and-posting-a-version-with-its-parent-in-separate-edit-sessions)<br>
* [Reconciling and Posting a Version with its Parent in the same edit session](ProSnippets-GeoDatabase#reconciling-and-posting-a-version-with-its-parent-in-the-same-edit-session)<br>
* [Working with Versions](ProSnippets-GeoDatabase#working-with-versions)<br>
* [Working with the Default Version](ProSnippets-GeoDatabase#working-with-the-default-version)<br>
* [Creating a Version](ProSnippets-GeoDatabase#creating-a-version)<br>
* [Creating a Historical version](ProSnippets-GeoDatabase#creating-a-historical-version)<br>
* [Switching between versions](ProSnippets-GeoDatabase#switching-between-versions)<br>
* [Partial Posting](ProSnippets-GeoDatabase#partial-posting)<br>
* [Iterate datasets inside a feature dataset](ProSnippets-GeoDatabase#iterate-datasets-inside-a-feature-dataset)<br>
* [Get attribute rules of a dataset](ProSnippets-GeoDatabase#get-attribute-rules-of-a-dataset)<br>
* [Creating  a row buffer from a template row](ProSnippets-GeoDatabase#creating--a-row-buffer-from-a-template-row)<br>

### [Extension Ids](ProSnippets-GeoDatabase#extension-ids)

* [Table Extension Ids](ProSnippets-GeoDatabase#table-extension-ids)<br>

### [DDL](ProSnippets-GeoDatabase#ddl)

* [64-bit Integer field](ProSnippets-GeoDatabase#64-bit-integer-field)<br>
* [ObjectID field](ProSnippets-GeoDatabase#objectid-field)<br>
* [DateOnly, TimeOnly, and TimestampOffset  field](ProSnippets-GeoDatabase#dateonly-timeonly-and-timestampoffset--field)<br>
* [Creating a Table](ProSnippets-GeoDatabase#creating-a-table)<br>
* [Creating a feature class](ProSnippets-GeoDatabase#creating-a-feature-class)<br>
* [Deleting a Table](ProSnippets-GeoDatabase#deleting-a-table)<br>
* [Deleting a Feature Class](ProSnippets-GeoDatabase#deleting-a-feature-class)<br>
* [Opens a memory geodatabase](ProSnippets-GeoDatabase#opens-a-memory-geodatabase)<br>
* [Creating a memory Geodatabase](ProSnippets-GeoDatabase#creating-a-memory-geodatabase)<br>
* [Deleting a memory Geodatabase](ProSnippets-GeoDatabase#deleting-a-memory-geodatabase)<br>
* [Creating a File Geodatabase](ProSnippets-GeoDatabase#creating-a-file-geodatabase)<br>
* [Deleting a File Geodatabase](ProSnippets-GeoDatabase#deleting-a-file-geodatabase)<br>
* [Creating a Mobile Geodatabase](ProSnippets-GeoDatabase#creating-a-mobile-geodatabase)<br>
* [Deleting a Mobile Geodatabase](ProSnippets-GeoDatabase#deleting-a-mobile-geodatabase)<br>
* [Creating a Range domain](ProSnippets-GeoDatabase#creating-a-range-domain)<br>
* [Creating a CodedValue domain](ProSnippets-GeoDatabase#creating-a-codedvalue-domain)<br>
* [Creating a FeatureDataset](ProSnippets-GeoDatabase#creating-a-featuredataset)<br>
* [Deleting a FeatureDataset](ProSnippets-GeoDatabase#deleting-a-featuredataset)<br>
* [Renaming a FeatureDataset](ProSnippets-GeoDatabase#renaming-a-featuredataset)<br>
* [Creating a FeatureDataset with a FeatureClass in one operation](ProSnippets-GeoDatabase#creating-a-featuredataset-with-a-featureclass-in-one-operation)<br>
* [Creating a FeatureClass in existing FeatureDataset](ProSnippets-GeoDatabase#creating-a-featureclass-in-existing-featuredataset)<br>
* [Adding a FeatureClass to a FeatureDataset](ProSnippets-GeoDatabase#adding-a-featureclass-to-a-featuredataset)<br>
* [Renaming a Table](ProSnippets-GeoDatabase#renaming-a-table)<br>
* [Adding fields to a FeatureClass](ProSnippets-GeoDatabase#adding-fields-to-a-featureclass)<br>
* [Adding a Field that uses a domain](ProSnippets-GeoDatabase#adding-a-field-that-uses-a-domain)<br>
* [Removing fields from a Table](ProSnippets-GeoDatabase#removing-fields-from-a-table)<br>
* [Creating an annotation feature class](ProSnippets-GeoDatabase#creating-an-annotation-feature-class)<br>
* [Creating a feature-linked annotation feature class](ProSnippets-GeoDatabase#creating-a-feature-linked-annotation-feature-class)<br>
* [Creating an annotation feature class inside feature dataset](ProSnippets-GeoDatabase#creating-an-annotation-feature-class-inside-feature-dataset)<br>
* [Creating  a dimension feature class](ProSnippets-GeoDatabase#creating--a-dimension-feature-class)<br>
* [Creating the memory geodatabase](ProSnippets-GeoDatabase#creating-the-memory-geodatabase)<br>
* [Spatial query filter with DE9-IM spatial relationships](ProSnippets-GeoDatabase#spatial-query-filter-with-de9-im-spatial-relationships)<br>
* [Check if table is versioned](ProSnippets-GeoDatabase#check-if-table-is-versioned)<br>
* [Creating a table with index from scratch](ProSnippets-GeoDatabase#creating-a-table-with-index-from-scratch)<br>
* [Adding indexes in pre-existing dataset](ProSnippets-GeoDatabase#adding-indexes-in-pre-existing-dataset)<br>
* [Removing attribute index](ProSnippets-GeoDatabase#removing-attribute-index)<br>
* [Removing spatial index](ProSnippets-GeoDatabase#removing-spatial-index)<br>
* [Modifying domain](ProSnippets-GeoDatabase#modifying-domain)<br>
* [Rename domain](ProSnippets-GeoDatabase#rename-domain)<br>
* [Delete domain](ProSnippets-GeoDatabase#delete-domain)<br>
* [Creating table with subtypes](ProSnippets-GeoDatabase#creating-table-with-subtypes)<br>
* [Removing subtype field designation](ProSnippets-GeoDatabase#removing-subtype-field-designation)<br>
* [Modifying subtypes](ProSnippets-GeoDatabase#modifying-subtypes)<br>
* [Creating relationship class](ProSnippets-GeoDatabase#creating-relationship-class)<br>
* [Creating attributed relationship class](ProSnippets-GeoDatabase#creating-attributed-relationship-class)<br>
* [Add relationship rules to a relationship class](ProSnippets-GeoDatabase#add-relationship-rules-to-a-relationship-class)<br>
* [Deleting a relationship class](ProSnippets-GeoDatabase#deleting-a-relationship-class)<br>
* [Adding/Removing Relationship class in/out of a feature dataset](ProSnippets-GeoDatabase#addingremoving-relationship-class-inout-of-a-feature-dataset)<br>
* [Modifying annotation labels and symbols](ProSnippets-GeoDatabase#modifying-annotation-labels-and-symbols)<br>
* [Rename annotation feature class](ProSnippets-GeoDatabase#rename-annotation-feature-class)<br>
* [Modifying an existing field](ProSnippets-GeoDatabase#modifying-an-existing-field)<br>

 
This ProConcepts covers the KnowledgeGraph API. Knowledge graphs, also known as graph networks, consist of nodes (or "entities") linked by relationships. Knowledge graphs support both relational GDB (sql) queries and openCypher graph network queries.  The classes and methods discussed here are delivered through the ArcGIS.Core, ArcGIS.Desktop.Mapping and ArcGIS.Desktop.KnowledgeGraph assemblies. 

```text
Language:      C#
Subject:       Knowledge Graph
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          04/20/2026
ArcGIS Pro:    3.7
Visual Studio: 2026
 ```

<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Background](#background)
 * [Overview](#overview)
 * [KnowledgeGraph Datastore](#knowledgegraph-datastore)
 * [KnowledgeGraphInvestigation class](#knowledgegraphinvestigation-class)
   * [Creating and Displaying Investigations](#creating-and-displaying-investigations)
   * [Retrieving and Displaying Existing Investigations](#retrieving-and-displaying-existing-investigations)
   * [Investigation Items](#investigation-items)
 * [KnowledgeGraphInvestigationView class](#knowledgegraphinvestigationview-class)
   * [Activate an Existing View](#activate-an-existing-view)
   * [Open a New View](#open-a-new-view)
   * [Viewing items](#viewing-items)
 * [KnowledgeGraph Layer](#knowledgegraph-layer)
   * [Creating a KnowledgeGraph Layer for a Map](#creating-a-knowledgegraph-layer-for-a-map)
   * [KnowledgeGraph Layer ID Sets](#knowledgegraph-layer-id-sets)
     * [Creating KnowledgeGraph Layer ID Sets](#creating-knowledgegraph-layer-id-sets)
     * [Using KnowledgeGraph Layer ID Sets](#using-knowledgegraph-layer-id-sets)
 * [KnowledgeGraph Link Charts](#knowledgegraph-link-charts)
   * [Creating a Link Chart](#creating-a-link-chart)
   * [Link Chart Layers](#link-chart-layers)
   * [KnowledgeGraphLayer in Link Chart](#knowledgegraphlayer-in-link-chart)
   * [Appending data to a Link Chart](#appending-data-to-a-link-chart)
   * [Setting data content in a Link Chart](#setting-data-in-a-link-chart)
   * [Link Chart Layout Algorithm](#link-chart-layout-algorithm)
   * [Other Link Chart Functions](#other-link-chart-functions)
 * [KnowledgeGraph Graph Data Model](#knowledgegraph-graph-data-model)
   * [KnowledgeGraph Graph Data Model Types](#knowledgegraph-graph-data-model-types)
 * [KnowledgeGraph Graph Queries and Text Search](#knowledgegraph-graph-queries-and-text-search)
   * [KnowledgeGraph SubmitQuery and KnowledgeGraphQueryFilter](#knowledgegraph-submitquery-and-knowledgegraphqueryfilter)
   * [KnowledgeGraphQueryFilter Bind Parameters](#knowledgegraphqueryfilter-bind-parameters)
   * [KnowledgeGraph SubmitSearch and KnowledgeGraphSearchFilter](#knowledgegraph-submitsearch-and-knowledgegraphsearchfilter)
   * [KnowledgeGraphCursor WaitForRowsAsync](#knowledgegraphcursor-waitforrowsasync)
     * [KnowledgeGraphCursor WaitForRowsAsync Cancellation](#knowledgegraphcursor-waitforrowsasync-cancellation)
   * [KnowledgeGraph Graph Query and Text Search Results](#knowledgegraph-graph-query-and-text-search-results)
 * [KnowledgeGraph Centrality](#knowledgegraph-centrality)
   * [Centrality Measures](#centrality-measures)
   * [Computation Options](#computation-options)
   * [Sub-graph](#sub-graph)
   * [Centrality Results](#centrality-results)
 * [KnowledgeGraph Filtered Find Path or "FFP"](#knowledgegraph-filtered-find-path-or-ffp)
   * [FFP Configuration](#ffp-configuration)
     * [FFP Configuration Origin and Destination Entity Filters](#ffp-configuration-origin-and-destination-entity-filters)
     * [FFP Configuration Path Filters](#ffp-configuration-path-filters)
   * [FFP Analysis Operations](#ffp-analysis-operations)
     * [Expand and Filtered Expand](#expand-and-filtered-expand)
     * [Connect](#connect)
     * [Find Between](#find-between)
   * [FFP Results](#ffp-results)
     * [Adding FFP Results to a Link Chart](#adding-ffp-results-to-a-link-chart)
 * [KnowledgeGraph Editing](#knowledgegraph-editing)
   * [Create an Entity or Relationship Row](#create-an-entity-or-relationship-row)
   * [Create Entity Rows Together With a New Relationship Row](#create-entity-rows-together-with-a-new-relationship-row)
   * [Create a Document Row](#create-a-document-row)
   * [Create a Provenance Row](#create-a-provenance-row)
   * [Modify an Entity or Relationship](#modify-an-entity-or-relationship)
   * [Delete an Entity or Relationship](#delete-an-entity-or-relationship)
   * [Additional Considerations for Row Events and Link Chart Edits](#additional-considerations-for-row-events-and-link-chart-edits)
 * [KnowledgeGraph Construction Tools](#knowledgegraph-construction-tools)
 * [KnowledgeGraph Schema Editing](#knowledgegraph-schema-editing)
   * [Additional Considerations For Modifying Fields and Properties](#additional-considerations-for-modifying-fields-and-properties)
   * [Additional Considerations For Adding Indexes to Fields and Properties](#additional-considerations-for-adding-indexes-to-fields-and-properties)
 * [Additional Reading](#additional-reading)


## Background

A knowledge graph, also known as a semantic network or graph network, is a representation of a network consisting of nodes (i.e. "entities") and the links or relationships between them (ideally in a "human-understandable" form). Knowledge graphs are usually implemented to bring together diverse sets of information, much of it non-spatial, to help users extract knowledge from the knowledge graph data. Knowledge graphs are also very efficient at discovering related content. As they store relationships _together_ with the entity data, knowledge graphs can follow the path of a given relationship very quickly - much quicker than relational systems where the relationships have to be derived (usually from shared primary/foreign key values). Knowledge graphs can also acquire and integrate adjacent information through additional relationships to derive new knowledge (for the user).

Knowledge graphs are stored in graph databases &#40;[like Neo4j](https://neo4j.com/)&#41; and visualized as a graph structure, prompting the term knowledge “graph.” They can be made up of datasets from many different sources and each can differ in structure. The knowledge graph data model defines the types of entities and relationships that can exist in the knowledge graph along with their properties. Entities in the model represent real-world objects, concepts, or events such as a harbor, a test plan, and/or a scheduled maintenance activity or repair. Relationships in the model express how entities are associated with each other as well as the correct context. Having the correct context, for example, allows the knowledge graph to determine the difference between, say, "Apple", the brand, and "apple", the fruit. A knowledge graph allows you to discover how parts of the system are connected, which factors in the system have the biggest impact, and which hidden connections have more influence than expected. Entities with a spatial location can be connected with other entities that do not. Additionally, a special type of entity, called "Document", can be added to an ArcGIS knowledge graph. "Documents" can provide additional context for an entity (or a relationship in which it participates) as well as provide authoritative sources for the facts stored in the properties of entities and relationships. Documents can be pictures, presentations, text or Adobe Acrobat PDF files, websites, and so on.

In the ArcGIS Platform, knowledge graphs are stored in a "Graph Store". A graph store is the database that the portal's ArcGIS Knowledge Server uses to store the entities and relationships that compose the knowledge graph. Knowledge graphs can be stored as [hosted knowledge graphs](https://enterprise.arcgis.com/en/portal/11.1/administer/windows/create-data-store.html) that are entirely managed by ArcGIS Knowledge in an Enterprise portal. Alternatively, knowledge graphs can be stored in a [NoSQL user-managed data store](https://enterprise.arcgis.com/en/portal/11.1/use/data-store-items.html) in [Neo4j](https://neo4j.com/). A user-managed data store must be registered with a portal's ArcGIS Knowledge Server site. There will be one registered NoSQL data store for each knowledge graph (requires ArcGIS Pro 3.0 or later). As content is added to the knowledge graph, users can explore the relationships between entities in the investigation, document their findings, create maps and link charts, and use different forms of analysis to improve their understanding of the system. Consult [Get started with ArcGIS Knowledge](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/get-started-with-arcgis-knowledge.html) in the ArcGIS Pro documentation for more information.

An ArcGIS knowledge graph also supports both a (traditional) relational (gdb) model _and_ a graph model for its entities, relationships, and documents. Within the relational gdb model, entities and relationships with a spatial location are represented as features in feature classes (and feature layers) and entities and relationships with no spatial location are represented as rows in tables. Knowledge graph feature classes and tables support all the standard geodatabase functionality, such as search, select, and edit sessions.

## Overview

At Pro 3.2, the public API provides the following capabilities:

 * Access to the KnowledgeGraph gdb data store and gdb data model (i.e. "relational") and support for relational queries.
 * KnowledgeGraph queries using [openCypher](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf) query language to find subsets of the entities, relationships, documents, and provenance it contains and identify how different entities are connected.
 * KnowledgeGraph text searches against indexed entity and relationship types.
 * Access to the KnowledgeGraph data model and metadata to describe the different entity and relationship _types_, their associated properties and provenance (provenance describes the origin of the information used to create entities and relationships).
 * Adding knowledge graphs to a map or scene to create a knowledge graph layer. 

At Pro 3.3, the second release of the Knowledge Graph API, the following capabilities have been added:

* Bind parameters on knowledge graph queries
* Creating and retrieving knowledge graph layer ID sets
* Knowledge graph layer creation enhancements using ID sets
* Create and append to link charts
* Changing the link chart layout algorithm

## KnowledgeGraph Datastore

The [KnowledgeGraph](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20190.html) datastore and associated core data model objects can be found in the `ArcGIS.Core.Data.Knowledge` namespace within the ArcGIS.Core assembly. Accessing a `KnowledgeGraph` datastore follows the same pattern as other supported relational data stores, namely:

 * Creation of a `KnowledgeGraph` datastore connection using a connection property object - [KnowledgeGraphConnectionProperties](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20210.html). The `KnowledgeGraphConnectionProperties` should point to the URI of the KnowledgeGraph service being connected to or "opened".
 * Access and retrieval of all contained datasets (there is one dataset per spatial and non-spatial entity and relationship type). Use the standard `T OpenDataset<T>(string name)` method on the (knowledge graph) data store where "T" is either a `FeatureClass` or `Table`.
 * Access and retrieval of dataset _definitions_ via the standard `IReadOnlyList<T> GetDefinition<T>()` and `IReadOnlyList<T> GetDefinitions<T>()` data store methods where "T" can be either `FeatureClassDefinition` or `TableDefinition`. 

** Only feature classes, feature class definitions, tables, and table definitions are supported in a knowledge graph

KnowledgeGraph datastores also have a `SpatialReference` accessed via a [GetSpatialReference](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20198.html) method. All feature classes within a knowledge graph must share a common coordinate system.

The following snippet shows creating a connection to a KnowledgeGraph datastore and retrieving all of its datasets and dataset definitions:

```cs
string URL = @"https://acme.com/server/rest/services/Hosted/Acme_KG/KnowledgeGraphServer";

var kg_props = 
  new KnowledgeGraphConnectionProperties(new Uri(URL));
using(var kg = new KnowledgeGraph(kg_props)) //connect
{
  var fc_names = new List<string>();
  var tbl_names = new List<string>();
  int c = 0;

  //get "relational" definitions and datasets - only feature classes, tables,
  //and associated definitions are supported
  System.Diagnostics.Debug.WriteLine("\r\nFeatureClassDefinitions:");

  var fc_defs = kg.GetDefinitions<FeatureClassDefinition>();
  foreach (var fc_def in fc_defs)
  {
    System.Diagnostics.Debug.WriteLine(
     $"  FeatureClassDefinition[{c++}] {fc_def.GetName()}, {fc_def.GetAliasName()}");
    fc_names.Add(fc_def.GetName());
  }

  System.Diagnostics.Debug.WriteLine("\r\nFeature classes:");

  c = 0;
  foreach (var fc_name in fc_names)
  {
    using (var fc = kg.OpenDataset<FeatureClass>(fc_name))
     System.Diagnostics.Debug.WriteLine(
      $"  FeatureClass[{c++}] {fc.GetName()}");
  }

  System.Diagnostics.Debug.WriteLine("\r\nTableDefinitions:");

  c = 0;
  var tbl_defs = kg.GetDefinitions<TableDefinition>();
  foreach (var tbl_def in tbl_defs)
  {
    System.Diagnostics.Debug.WriteLine(
      $"  TableDefinitions[{c++}] {tbl_def.GetName()}, {tbl_def.GetAliasName()}");
    tbl_names.Add(tbl_def.GetName());
  }

  System.Diagnostics.Debug.WriteLine("\r\nTables:");

  c = 0;
  foreach (var tbl_name in tbl_names)
  {
    using(var tbl = kg.OpenDataset<Table>(tbl_name))
     System.Diagnostics.Debug.WriteLine(
       $"  Table[{c++}] {tbl.GetName()}");
  }
}
```

## KnowledgeGraphInvestigation class

A [KnowledgeGraphInvestigation](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31936.html) provides access to the entities, relationships and other items in a knowledge graph. When working with investigations, one of the primary steps is to either reference an existing investigation or create a new investigation. A project can contain zero to many investigations. 

Within the application, existing investigations appear in the Catalog pane as individual project items, or as open views. Investigation views are associated with a single investigation. You can have multiple views for a single investigation. For a project, only one view can be active at a time. The active view may, or may not be an investigation view.

### Creating and Displaying Investigations

You can create a new knowledge graph investigation using the SDK with the [KnowledgeGraphInvestigationFactory.Instance.CreateInvestigation](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31950.html) method.  There are two overloads allowing you to create an investigation using either a service uri or a CIMWorkspaceConnection.   

```cs
public class KnowledgeGraphInvestigationFactory : IKnowledgeGraphInvestigationFactory {

   //Create a knowledge graph investigation using the service
   public KnowledgeGraphInvestigation CreateInvestigation(string knowledgeGraphServiceUri, string name);

   //Create a knowledge graph investigation using the data connection
   public KnowledgeGraphInvestigation CreateInvestigation(CIMWorkspaceConnection dataConnection, string name);
```

At the conclusion of the `KnowledgeGraphInvestigationFactory.Instance.CreateInvestigation()`, an investigation has been created and added to the Investigations folder collection in the Catalog window, however the investigation has not been opened. To open an investigation, create a [KnowledgeGraphInvestigationView](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31964.html) to host the investigation using [FrameworkApplication.Panes.CreateInvestigationPaneAsync(investigation)](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31904.html). The investigation view pane will open and display its associated investigation. The TOC will be populated with the investigation content.

```cs

  var URL = @"https://acme.com/server/rest/services/Hosted/Acme_KG/KnowledgeGraphServer";

  QueuedTask.Run(() =>
  {
    var investigation = KnowledgeGraphInvestigationFactory.Instance.CreateInvestigation(URL, "myInvestigation");

    ProApp.Panes.CreateInvestigationPaneAsync(investigation);
  });
```

### Retrieving and Displaying Existing Investigations

To retrieve an investigation stored in a project (and open it) use [Project.Current.GetItems<T>()](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9198.html), where "T" is of type [KnowledgeGraphInvestigationProjectItem](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31956.html). Use LINQ to filter the returned collection to just the investigation item you are looking for. Next, call [investigationProjectItem.GetInvestigation()](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31960.html) to retrieve the investigation. The investigation, once retrieved, can be passed to `FrameworkApplication.Panes.CreateInvestigationPaneAsync` to open the investigation.

```cs
  // open an existing investigation
  var investigationProjectItems = Project.Current.GetItems<KnowledgeGraphInvestigationProjectItem>();
  var investigationProjectItem = investigationProjectItems.FirstOrDefault(ipi => ipi.Name.Equals("myInvestigation")); 
  await QueuedTask.Run(async () =>
  {
    KnowledgeGraphInvestigation investigation = investigationProjectItem.GetInvestigation();
    await ProApp.Panes.CreateInvestigationPaneAsync(investigation);
  });
```

Once an investigation is open and an investigation view is the active view, addins can use the application context via the [KnowledgeGraphInvestigationView.Active](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31980.html) static property to get a handle to the current active investigation view (it will return null if there is no active investigation view) and `KnowledgeGraphInvestigationView.Active.Investigation` to access the investigation:

```cs
  // access the currently active knowledge graph investigation view
  KnowledgeGraphInvestigationView activeView = KnowledgeGraphInvestigationView.Active;
  KnowledgeGraphInvestigation investigation = activeView?.Investigation;
  if (investigation != null)
  {
    // perform some action
  }

```

### Investigation Items

The `KnowledgeGraphInvestigation` can contain a focused set of query definitions to query and identify the knowledge graph's entities and relationships. These query definitions are represented by a [CIMKnowledgeGraphQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24071.html) and contain a [Name](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24089.html), an [OpenCypherQuery](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24091.html) and a flag indicating [ProvenanceBehavior](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24092.html).  When a query definition is saved to an investigation it is stored in the Investigations <b>Queries Collection</b> folder.  

At 3.7, the API supports retrieving, adding, renaming, updating and deleting query definitions from the investigation.   Use [GetAllQueryDefinitions](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36327.html) to retrieve all the `CIMKnowledgeGraphQueryDefinition` objects stored with the investigation. Or retrieve a specific `CIMKnowledgeGraphQueryDefinition` by name using the [GetQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36329.html) method. 

```cs
await QueuedTask.Run(() =>
{
  // get all the query defintiions
  var queries = investigation.GetAllQueryDefinitions();

  // get a specific query definition
  var myQuery = investigation.GetQueryDefinition("Query1");
});
```

Add a new query definition using [AddQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36322.html).  Note that query definition names must be unique within an investigation. If the name of the query definition to be added already exists in the investigation, then a numerical suffix is applied to the query definition name to ensure it is unique. This check is case sensitive.

```cs
var newQueryDefinition = new CIMKnowledgeGraphQueryDefinition();
newQueryDefinition.Name = "Query1";
newQueryDefinition.ProvenanceBehavior = ProvenanceBehavior.Include;
newQueryDefinition.OpenCypherQuery = "MATCH (n) RETURN n LIMIT 10\"";     // return the first 10 entities

await QueuedTask.Run(() =>
{
  // add the new query defintiion
  investigation.AddQueryDefinition(newQueryDefinition);
});

```

There are two overloads available for updating an existing query definition.  If you are just need to update the open cypher query use this [UpdateQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36335.html) method with the query definition name and the new open cypher query.  Otherwise to update the other query definition properties (with the exception of the query definition name) use the second [UpdateQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36336.html) method. 

```cs
await QueuedTask.Run(() =>
{
  // return the first 20 entities
  var newOpenCypherQuery = "MATCH (n) RETURN n LIMIT 20\"";

  // update the open cypher query for a query definition
  investigation.UpdateQueryDefinition("Query1", newOpenCypherQuery);


  // or update other properties
  var myQuery = investigation.GetQueryDefinition("Query1");
  if (myQuery != null)
  {
    myQuery.ProvenanceBehavior = ProvenanceBehavior.Exclude;
    myQuery.OpenCypherQuery = "MATCH (n) RETURN n LIMIT 30\"";

    investigation.UpdateQueryDefinition(myQuery);
  }
});
```

To change the query definition name use the [RenameQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36332.html) method. Note that an `InvalidOperationException` will be thrown if the original query definition name does not exist in the investigation or if the new query definition name already exists in the investigation. 

```cs
await QueuedTask.Run(() =>
{
  // rename the query definition
  investigation.RenameQueryDefinition("Query1", "EntityQuery");
});
```

To delete a query definition, use the [DeleteQueryDefinition](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36324.html) method. 

```cs
await QueuedTask.Run(() =>
{
  // delete the query definition
  investigation.DeleteQueryDefinition("Query1");
});
```


An investigation can also contain a set of [CIMFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23413.html) which allow users to store and retrieve frequently used filtered find paths configuration settings.  See [KnowledgeGraph Filtered Find Path or "FFP"](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Knowledge-Graph#knowledgegraph-filtered-find-path-or-ffp) for additional information on Filtered Find Paths.  When these are saved to an investigation, they are stored in the Investigations <b>Filtered Find Paths Configurations</b> folder.  

You can retrieve the filtered find paths configurations in the investigation using [GetAllFilteredFindPathsConfigurations](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36326.html) or retrieve a specific one by name using the [GetFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36328.html) method. 

```cs
await QueuedTask.Run(() =>
{
  // get all the configurations
  var configurations = investigation.GetAllFilteredFindPathsConfigurations();

  // get a specific FFP configuration
  var myConfiguration = investigation.GetFilteredFindPathsConfiguration("FFPConfig1");
});
```

Other methods exist to add, rename, update and delete filtered find paths configurations.  As with query definitions, the name of the filtered find paths configuration must be unique within an investigation.  Here are the methods available - [AddFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36321.html), [RenameFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36331.html), [UpdateFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36333.html) and [DeleteFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36323.html). 

Here are some code snippets

```cs

// to add
var newFFPConfig = new CIMFilteredFindPathsConfiguration();
newFFPConfig.Name = "FFPConfig1";
//Limit the set of origin entities to all entities of type POI and Supplier
var poi_entity = new CIMFilteredFindPathsEntity();
poi_entity.EntityTypeName = "POI";
var supp_entity = new CIMFilteredFindPathsEntity();
supp_entity.EntityTypeName = "Supplier";

var originEntities = new List<CIMFilteredFindPathsEntity>();
originEntities.Add(poi_entity);
originEntities.Add(supp_entity);

//Apply to the configuration origin entities filter
newFFPConfig.OriginEntities = originEntities.ToArray();

// access the currently active knowledge graph investigation view
await QueuedTask.Run(() =>
{
  // add the new FFPConfig
  investigation.AddFilteredFindPathsConfiguration(newFFPConfig);
});


// to update
await QueuedTask.Run(() =>
{
  // update FFPConfig properties
  var myFFPConig = investigation.GetFilteredFindPathsConfiguration("FFPConfig1");
  if (myFFPConig != null)
  {
    //Limit the set of origin entities to just a specific POI entity
    var poi_entity = new CIMFilteredFindPathsEntity();
    poi_entity.EntityTypeName = "POI";
    poi_entity.ID = "{EC2A2D91-B09C-4CF6-93A3-51D6527CF51E}";//upper case guid with "{}"s

    var originEntities = new List<CIMFilteredFindPathsEntity>();
    originEntities.Add(poi_entity);

    //Apply to the configuration origin entities filter
    myFFPConig.OriginEntities = originEntities.ToArray();

    investigation.UpdateFilteredFindPathsConfiguration(myFFPConig);
  }
});


// to rename
await QueuedTask.Run(() =>
{
  // rename the FFPConfig
  investigation.RenameFilteredFindPathsConfiguration("FFPConfig1", "FFPConfig_POI");
});


// to delete
await QueuedTask.Run(() =>
{
  // delete the FFPConfig
  investigation.DeleteFilteredFindPathsConfiguration("FFPConfig1");
});

```

Additionally you can import and export filtered find paths configurations to a file with extension .ffpcfg. [ExportFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36325.html) and [ImportFilteredFindPathsConfiguration](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36330.html). 

```cs

if (investigation != null)
{
  string pathName = @"d:\data\EntityFFPConfig.ffpcfg";
  // import from ffpcfg
  var ffpConfig = await investigation.ImportFilteredFindPathsConfiguration(pathName);
}

// or export
await QueuedTask.Run(() =>
{
  // update FFPConfig properties
  var myFFPConig = investigation.GetFilteredFindPathsConfiguration("FFPConfig1");
  if (myFFPConig != null)
  {
    string pathName = @"d:\data\EntityFFPConfig.ffpcfg";
    // export to ffpcfg
    investigation.ExportFilteredFindPathsConfiguration(myFFPConig, pathName, true);
  }
});
```

## KnowledgeGraphInvestigationView class

A [KnowledgeGraphInvestigationView](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31964.html) is simply a view of a knowledge graph investigation.  Investigation views are the primary interface used to display, navigate and select data in an investigation. The investigation being visualized in the view can be accessed via the Investigation property. 

### Activate an Existing View

In the [Retrieving and Displaying Existing Investigations](#retrieving-and-displaying-existing-investigations) section there is a sample that shows how to reference an investigation associated with the active investigation view. But another scenario involves making an already open investigation view active. This requires that you iterate through the pane collection available to the [FrameWorkApplication](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic10134.html) class, isolate the pane of interest, and then activate it.  Note that KnowledgeGraphInvestigationView panes are of type [IKnowledgeGraphInvestigationPane](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32009.html).

```cs
 //Confirm if investigation exists as a project item
 KnowledgeGraphInvestigationProjectItem investigationItem = Project.Current.GetItems<KnowledgeGraphInvestigationProjectItem>().
                                                     FirstOrDefault(item => item.Name.Equals("myInvestigation"));
 if (investigationItem != null)
 {
   KnowledgeGraphInvestigation investigation = await QueuedTask.Run(() => investigationItem.GetInvestigation());

   // see if a view is already open that references the same investigation
   foreach (var investigationPane in ProApp.Panes.OfType<IKnowledgeGraphInvestigationPane>())
   {
     //if there is a match, activate the view
     if (investigationPane.InvestigationView.Investigation == investigation)
     {
       (investigationPane as Pane).Activate();
       return;
     }
   }
 }

```

### Open a New View

As previously mentioned, when a knowledge graph investigation is created using the SDK, a knowledge graph investigation view is not automatically generated. You must open the investigation in a new view using the [CreateInvestigationPaneAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31904.html) method. Be sure to call this on the main GUI thread and use the await statement.

```cs
  //Must be on the UI thread
  await ProApp.Panes.CreateInvestigationPaneAsync(investigation);
  return;
```

### Viewing items

Once the view has been opened, it displays the content of the investigation in the TOC, including the types of entities and relationships defined in the investigation's knowledge graph data model. 

You can view specific entity type or relationship type records by modifying the selection of named object types in the TOC.  Use the [SelectEntities](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31972.html), [SelectRelationships](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31974.html), or [SelectNamedObjectTypes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31973.html) methods to select a group of named object types. The view will display records of those object types. [ClearTOCSelection](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31967.html) will remove any selection. Obtain the set of selected named object types with the [GetSelectedEntities](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31969.html) and [GetSelectedRelationships](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31971.html) methods. 

```cs
  // get the active investigation view
  var iv = KnowledgeGraphInvestigationView.Active;

  // clear any TOC selection
  iv.ClearTOCSelection();

  // select entities
  List<string> entities = new List<string>();
  entities.Add("Person");
  entities.Add("Org");
  iv.SelectEntities(entities);

  // or select relationships
  List<string> relationships = new List<string>();
  relationships.Add("HasEmployee");
  iv.SelectRelationships(relationships);

  // or select a combination
  List<string> namedObjectTypes =  new List<string>();
  namedObjectTypes.Add("Person");
  namedObjectTypes.Add("Org");
  namedObjectTypes.Add("HasEmployee");
  iv.SelectNamedObjectTypes(namedObjectTypes);
```

You can also customize the set of selected records within the contents list to view specific details and properties of the entity or relationship records. Start by creating an "id set" or a [KnowledgeGraphLayerIDSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24482.html) (explained in detail in the [KnowledgeGraph Layer ID Sets](#knowledgegraph-layer-id-sets) section) which contains a set of entries, one for each entity and/or relate type along with a list of ids for each type (in the id set) for the collection of records to be selected. Then use the [SetSelectedRecords](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31976.html) method to make the selection. 

```cs
  // get the active investigation view 
  var iv = KnowledgeGraphInvestigationView.Active;
  var serviceUri = iv.Investigation.ServiceUri;

  // build a dictionary of records
  var dict = new Dictionary<string, List<long>>();
  //Each entry consists of the type name and corresponding lists of ids
  dict.Add(first_entity, new List<long>() { 1, 5, 18, 36, 78 });

  //Create the id set...
  var idSet = KnowledgeGraphLayerIDSet.FromDictionary(new Uri(serviceUri), dict);

  // select the records on the investigation view
  iv.SetSelectedRecords(idSet, SelectionCombinationMethod.New);

```

Retrieve the currently selected items with [GetSelectedRecords](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31970.html).  Use the resulting set of records as an input for a new link chart for further investigation. 

```cs
  // get the active investigation view
  var iv = KnowledgeGraphInvestigationView.Active;

  QueuedTask.Run(() =>
  {
    // get the investigation
    var inv = iv.Investigation;

    // get the set of selected records
    var idSet = iv.GetSelectedRecords();

    // view these records in a link chart
    var map = MapFactory.Instance.CreateLinkChart("myLinkChart", new Uri(inv.ServiceUri), idSet);
    ProApp.Panes.CreateMapPaneAsync(map);
  });
```

Additional functionality will be added to the `KnowledgeGraphInvestigationView` in future releases. 

## KnowledgeGraph Layer

A [KnowledgeGraphLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20552.html), KG layer, is a composite layer with a knowledge graph as its data source. Knowledge graphs can be added to either a map, scene, or [link chart](#knowledgegraph-link-charts).  In a map, the KG layer will contain one child feature layer per entity and relationship type with a spatial column ("shape") and one child standalone table for each entity and relationship type that does not. In a link chart, the KG layer will contain one child aggregation layer (a "LinkChartFeatureLayer") per relate and entity type. Regardless of the type of child layers, all child feature layers of the KG layer share the same spatial reference and can be manipulated via the UI and API with certain restrictions (see next paragraph). Their behavior and appearance can be controlled by modifying their [properties](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/set-layer-properties.html) and [symbology](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/symbolization.html) respectively.

With regards to restrictions, KG layer child layers (whether feature layers and standalone tables in a map or aggregation sub-layers within a link chart) can only be added as children of their parent KG layer during KG layer creation. You cannot "re-parent" a KG child layers or standalone tables (for example, by attempting to move them into a different group layer or add them as child content of the map container directly). In addition, other layers can not be "moved" into a KG layer - either via code or interactively on the UI (eg via drag/drop).  Essentially the KG layer is a fixed container. Sub-layers within link charts are explained in more detail here: [KnowledgeGraphLayer in Link Chart](#knowledgegraphlayer-in-link-chart).

Additionally, within a map or scene, attempting to create a feature layer or standalone table using an entity or relationship type feature class or table as its source will fail with an `ArgumentException` and `LayerFactory.Instance.CanCreateLayer | CanCreateStandaloneTable` will return false. Feature layers and standalone tables sourced on KG datasets can only be created as children of the KG layer itself.

There are also a few differences between the way KG layers behave on a map vs on a link chart. Mostly it is to do with how empty entity and relate types are represented. As you will see in the discussions for [KnowledgeGraph Layer ID Sets](#knowledgegraph-layer-id-sets) and [KnowledgeGraph Link Charts](#knowledgegraph-link-charts), KG layers within maps cannot be empty. They must always contain at least one child feature layer layer or table _that has content_. KG layers within maps do **not** contain empty layers or standalone tables (unless modified after the fact by a query definition, for example) in the TOC. Empty child layers/tables are simply not added to the KG layer when it is created. KG layers within link charts, however, always contain all their child layers - one per entity and relate type - whether they are empty (i.e. are displaying no records) or not. Additional content can be "appended" to the KG layer over its lifetime. This usually leads to a different looking TOC for the same KG layer when it is added to a map vs added to a link chart - even if its underlying [id set](#knowledgegraph-layer-id-sets) is the same.

The specifics of creating KG layers and id sets for KG Layers are explained further in the following sections.

### Creating a KnowledgeGraph Layer for a Map

As with all other layer types, there is a [KnowledgeGraphLayerCreationParams](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20732.html) class to use with the [LayerFactory.Instance.CreateLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76685.html) method to add a KnowledgeGraph layer to a map. The `KnowledgeGraphLayerCreationParams` has constructors for specifying the KnowledgeGraph with either its server URI or knowledge graph datastore. Set the templated type on the `LayerFactory.Instance.CreateLayer<T>` call to be `KnowledgeGraphLayer`.  By default, the layer will contain all the data in the KnowledgeGraph.

Note that using the `LayerFactory.Instance.CreateLayer` method to add a KnowledgeGraph layer when the hosting map is a link chart will throw an exception. Instead use a `MapFactory.Instance.CreateLinkChart` method to add a KnowledgeGraph layer to a new link chart. Refer to [Creating a Link Chart](#creating-a-link-chart).

The following code shows how to create a knowledge graph layer in a map:

```cs

string URL = @"https://acme.com/server/rest/services/Hosted/Acme_KG/KnowledgeGraphServer";
var map = MapView.Active.Map;

//Use a KnowledgeGraphLayerCreationParams with a KnowledgeGraph
QueuedTask.Run(() => { 
  var kg_props = new KnowledgeGraphConnectionProperties(new Uri(URL));
  using(var kg = new KnowledgeGraph(kg_props)) {
     //Can also use the URI of the KG service as the parameter...
     // var kg_params = new KnowledgeGraphLayercreationParams(new Uri(URL))
     var kg_params = new KnowledgeGraphLayercreationParams(kg) {
        Name = "Acme KnowledgeGraph"
     }
     //By default, this creates a KG layer with a child feature layer/standalone table
     //per entity and relate type (excluding provenance)
     var kg_layer = LayerFactory.Instance.CreateLayer<KnowledgeGraphLayer>(kg_params, map);

```

To create a KG layer containing just a subset of the entity and relate types, first create an "id set" or [KnowledgeGraphLayerIDSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24482.html) - explained in detail in the [KnowledgeGraph Layer ID Sets](#knowledgegraph-layer-id-sets) section. KG layer id sets are similar to "Selection Sets" - they contain a list of the entity and relate types to be added to the KG layer along with a list of ids for each type (in the id set). The KnowledgeGraphLayer's component child layer and table content in the map will be limited to just those types and records specified in the id set. For example:

```cs
QueuedTask.Run(() => {

 //create a KG layer with just two types - one entity type and one relate type in this case
 using(var kg = ....) {
   
   //Get the names of the types to be added as a subset to the (new) KG Layer
   var kg_datamodel = kg.GetDataModel();
   var first_entity = kg_datamodel.GetEntityTypes().Keys.First();//arbitrarily first entity type name
   var first_relate = kg_datamodel.GetRelationshipTypes().Keys.First();//arbitrarily first relate type name

  //create the dictionary for the entries
  var dict = new Dictionary<string, List<long>>();
  //Each entry consists of the type name and corresponding lists of ids
  //Empty or null list means "add all records" - saves having to retrieve all the ids just to add "all records"
  dict.Add(first_entity, new List<long>());//Empty list means all records
  dict.Add(first_relate, null);//Null list means all records
  //or specific records - however the ids are obtained
  //dict.Add(entity_or_relate_name, new List<long>() { 1, 5, 18, 36, 78});

  //Create the id set...
  var idSet = KnowledgeGraphLayerIDSet.FromDictionary(kg, dict);

  //Create the layer params and assign the id set
  var kg_params = new KnowledgeGraphLayerCreationParams(kg) {
     Name = "KG_With_ID_Set",
     IsVisible = false,
     IDSet = idSet //assign to the "IDSet" property
   };
   //KG Layer will be created in the map containing just the "child" types present in the id set
   var kg_layer = LayerFactory.Instance.CreateLayer<KnowledgeGraphLayer>(
     kg_params, map);
   //Note: A KG Layer within a link chart always includes an entry for all its child content 
   //whether it was specified as part of its id set or not. 

```

Attempting to create a feature layer (or standalone table) sourced with a child entity/relate type will throw an exception. KG child feature layers and standalone tables can only be added as a child component of a KG layer in a map as part of the KG layer creation. For example:

```cs

  QueuedTask.Run(() => {
    //Feature class and/or standalone tables representing KG entity and
    //relate types can only be added to a map (or link chart) as a child
    //of a KnowledgeGraph layer (as part of the KnowledgeGraphLayer creation)....

    //For example:
    using(var kg = ....) {

      var fc = kg.OpenDataset<FeatureClass>("Some_Entity_Or_Relate_Name");
      try
      {
        //Attempting to create a feature layer containing the returned KG fc
        //is NOT ALLOWED - can only be a child of a KG layer
        var fl_params_w_kg = new FeatureLayerCreationParams(fc);
        //CanCreateLayer will return false
        if (!(LayerFactory.Instance.CanCreateLayer<FeatureLayer>(
           fl_params_w_kg, map)))
        {
          System.Diagnostics.Debug.WriteLine(
            $"Cannot create a feature layer for {fc.GetName()}");
          return;
        }
        //Attempting to call "CreateLayer" will throw an exception - same is true
        //for standalone tables
        LayerFactory.Instance.CreateLayer<FeatureLayer>(fl_params_w_kg, map);
      }
      catch (Exception ex)
      {
        System.Diagnostics.Debug.WriteLine(ex.ToString());
      }

      //To add only the specific entity or relate type, use a KG layer create params and id set...
      var dict = new Dictionary<string, List<long>>();
      dict.Add(fc.GetName(), new List<long>());//default to all records

      var kg_params = new KnowledgeGraphLayerCreationParams(kg)
      {
        Name = $"KG_With_Just_{fc.GetName()}",
        IsVisible = false,
        IDSet = KnowledgeGraphLayerIDSet.FromDictionary(kg, dict)
      };
      //KG layer will contain just the specified child feature layer in this case
      var kg_layer = LayerFactory.Instance.CreateLayer<KnowledgeGraphLayer>(
        kg_params, map);
      ...
```

To retrieve the currently connected KnowledgeGraph datastore from the knowledge graph (composite) layer use the [GetDataStore](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22903.html) method:

```cs

 var kg_layer =  MapView.Active.Map.GetLayersAsFlattenedList()
                      .OfType<ArcGIS.Desktop.Mapping.KnowledgeGraphLayer>()
                      .FirstOrDefault();

 QueuedTask.Run(() => {
   //use the KG layer...
   using(var kg = kg_layer.GetDatastore()) {
     ...

```

Refer to [Creating a Link Chart](#creating-a-link-chart) for how to create a KG layer within a link chart.

### KnowledgeGraph Layer ID Sets

All KG layers (regardless of whether they are a contained in a map or a link chart) include an id set. The id set, or [KnowledgeGraphLayerIDSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24482.html), acts as a filter and contains a set of entries, one for each entity and/or relate type that contains the records to be included in the KG layer. The id set is not unlike a selection set in this regard. 

ID sets contain both a list of object ids and a list of the underlying entity and relate uuids (ie "guids"). In the special case of NoSQL user-managed knowledge graphs in Neo4j, where there may be no persisted object ids, the object ids will be created synthetically by the underlying Geodatabase workspace/datastore. As a result, object ids retrieved from id sets of layers in NoSQL user-managed graphs, which do not store an object id internally, _**can**_ change from session to session. Uuids, for all graph types, are _always_ permanent and never change. Object ids can be extracted from an id set via a [KnowledgeGraphLayerIDSet.ToOIDDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24505.html) call and uuids ("guid" strings) can be extracted via a [KnowledgeGraphLayerIDSet.ToUIDDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24507.html) call.

You can retrieve the id set for a KG layer using the [GetIDSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24478.html) method: 

```cs
  QueuedTask.Run(() =>
  {
    var idSet = kgLayer.GetIDSet();

    // is the set empty?
    var isEmpty = idSet.IsEmpty;
    // get the count of named object types
    var countNamedObjects = idSet.NamedObjectTypeCount;
    // does it contain the entity "Species";
    var contains = idSet.Contains("Species");

    // get the idSet as a dictionary of namedObjectType and oids
    var oidDict = idSet.ToOIDDictionary();
    var speciesOIDs = oidDict["Species"];

    // alternatively get the idSet as a dictionary of 
    // namedObjectTypes and uuids
    var uuidDict = idSet.ToUIDDictionary();
    var speciesUuids = uuidDict["Species"];
  });
```

#### Creating KnowledgeGraph Layer ID Sets

Id sets can created in one of three ways:

 1. Using pre-sets from the [KnowledgeGraphFilterType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24541.html) enum with [KnowledgeGraphLayerIDSet.FromKnowledgeGraph](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24497.html)
 1. Using a dictionary containing the list of the type names and their corresponding id values (of the records to be included) that is converted to an id set via one of the [KnowledgeGraphLayerIDSet.FromDictionary](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24485.html) methods.
 1. From a [SelectionSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html) directly using the static [KnowledgeGraphLayerIDSet.FromSelectionSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24501.html) method.

Three examples follow. First, using the presets. In the following code an id set that contains all the entity data in the knowledge graph is being created with `KnowledgeGraphFilterType.AllEntities` and `KnowledgeGraphLayerIDSet.FromKnowledgeGraph`:

```cs

 string url =
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";

 QueuedTask.Run(() =>
 { 
   try
   {
     using (var kg = new KnowledgeGraph(new KnowledgeGraphConnectionProperties(new Uri(url))))
     {
       //or use AllRelationships for just relationship or AllNamedObjects for all content to be included
       var idSet = KnowledgeGraphLayerIDSet.FromKnowledgeGraph(kg, KnowledgeGraphFilterType.AllEntities);

       //Todo - use the id set to create a KnowledgeGraphLayer in a map or a new link chart 
     };
   }
   catch (Exception ex) {
      System.Diagnostics.Debug.WriteLine(ex.ToString());
   }
 });

```

Second, an id set is being constructed using a dictionary. The dictionary contains the explicit list of types and corresponding records to be included and is converted to an id set using `KnowledgeGraphLayerIDSet.FromDictionary(...)`. Specifying a null or empty list for a named type means include every record for that named type rather than having to explicitly specify all the records in the list. Here the type names are hardcoded but could, instead, be retrieved from a query or selection: 

```cs
  var dict = new Dictionary<string, List<long>>();
  dict.Add("person", new List<long>());  //Empty list means all records
  dict.Add("made_call", null);  //null list means all records
  
  // or specific records - however the ids are obtained
  dict.Add("phone_call", new List<long>() { 1, 5, 18, 36, 78});

  var idSet = KnowledgeGraphLayerIDSet.FromDictionary(kg, dict);
```

Third, the final way of constructing an id set is from a [SelectionSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic76768.html) using the static [KnowledgeGraphLayerIDSet.FromSelectionSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24501.html) method. If the selection set does not contain any selections for KG entity and/or relate types then `KnowledgeGraphLayerIDSet.FromSelectionSet` will return null.

```cs
QueuedTask.Run(() =>
{
  // get the selection set
  var sSet = map.GetSelection();

  // translate to an IDSet
  //  if the selectionset does not contain any KG entity or relationship records
  //    then idSet will be null  
  var idSet = KnowledgeGraphLayerIDSet.FromSelectionSet(sSet);

  // if there was no KG data in the selection set then don't proceed
  if (idSet == null)
    return;
  //etc
});
```

#### Using KnowledgeGraph Layer ID Sets

Id sets are used to define a KG's layer content in three distinct scenarios:
1. Creating a KG layer on a map
2. Creating a KG layer on a new link chart
3. Modify the data content of an existing KG layer in a link chart 


Firstly, when creating a KG layer on a map, use the [IDSet](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24480.html) property on the `KnowledgeGraphLayerCreationParams` object. See [Creating a KnowledgeGraph Layer for a Map](#creating-a-knowledgegraph-layer-for-a-map) for discussion and snippets.  By default the `IDSet` property is set to retrieve all data from the knowledge graph.  Modify this property to populate the KG layer with a subset of the knowledge graph data. 

Note: You **cannot** assign a null or empty id set to the `KnowledgeGraphLayerCreationParams.IDSet` parameter: Attempting to use a KnowledgeGraphLayerCreationParams where the IDSet parameter has been nulled out or assigned an empty id set will cause an exception to be thrown when it is used to create a new KG layer with `LayerFactory.Instance.CreateLayer<T>(...)` and `LayerFactory.Instance.CanCreateLayer` will return false. Empty KG layers cannot be added to a map.

Secondly, to create a KG layer on a new link chart; specify the id set as a parameter to one of the `MapFactory.CreateLinkChart` methods.  Refer to [Creating a Link Chart](#creating-a-link-chart) for discussion on how to create a KG layer within a link chart.

Specifying a null or empty id set to the `MapFactory.CreateLinkChart` method is valid.  It will create a KG layer containing child layers for each of the entity and relate types in the knowledge graph. But these child layers will be empty "placeholder" layers - they will not contain any content. 

Finally, to modify the data content of an existing KG layer in a link chart; specify the id set as a parameter to the [AppendToLinkChart](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24431.html) method or the [SetLinkChartContent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36341.html).  Refer to [Appending data to a Link Chart](#appending-data-to-a-link-chart) or [Setting data in a Link Chart](#setting-data-in-a-link-chart) for more information.

As with creating a KG layer on a map, you **cannot** pass a null or empty id set to the `AppendToLinkChart` method.  Attempting to do so will cause an exception to be thrown.  Use the `CanAppendToLinkChart` method prior to calling AppendToLinkChart and the `CanSetLinkChartContent` method prior to calling SetLinkChartContent.

 
In all of the above situations, the named types in an id set entry are case-sensitive. A [KnowledgeGraphLayerException](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24407.html) exception will be thrown when the id set is used if there are named types specified in the id set that do not match the named types in the knowledge graph. A KnowledgeGraphLayerException exception, if thrown, will contain a list of any named object type names that were invalid.

```
// running on QueuedTask

var dict = new Dictionary<string, List<long>>();
dict.Add("person", new List<long>());  //Empty list means all records
dict.Add("made_call", null);  //null list means all records

// or specific records - however the ids are obtained
dict.Add("phone_call", new List<long>() { 1, 5, 18, 36, 78 });

// make the id set
var idSet = KnowledgeGraphLayerIDSet.FromDictionary(kg, dict);

try
{
  //Create the link chart and show it
  var linkChart = MapFactory.Instance.CreateLinkChart(
                    "KG With ID Set", kg, idSet);
  FrameworkApplication.Panes.CreateMapPaneAsync(linkChart);
}
catch (KnowledgeGraphLayerException e)
{
  // get the invalid named types
  //   remember that the named types are case-sensitive
  var invalidNamedTypes = e.InvalidNamedTypes;

  // do something with the invalid named types 
  // for example - log or return to caller to show message to user
}
```


**Empty Lists**

Empty id lists within an id set are interpreted differently when creating a KG layer vs retrieving an id set from an existing KG layer in a map or link chart.

* When creating a KG layer on a map or a link chart, setting the id list to empty or null for a given type means "add all records for that type". The intent being to make it easy for addin developers to create an id set to be used to add all records for a given type. Addin developers can simply use an empty or null list for this purpose without having to extract all ids for all records of a particular type from the database.  However, an id set containing an empty or null list for a particular type is processed differently depending upon whether the KG layer is to be created on a link chart or on a map.  In the case of creating a KG layer on a link chart, internally, the id set is translated to an explicit list of all ids present in the graph for the given type _at the time of the operation_.  If the id set is used to create a KG layer on a map, then a null or empty list for a type is not translated and remains empty and always means all records for that type. 

* When retrieving an id set, the content of the id set can be different depending on whether the KG layer is in a map (or scene) vs in a link chart. For a map, if all records for a particular type were added to the KG layer, then, same as on the create, the retrieved list of ids for "that" type will be empty. However, if an id set is retrieved from a KG layer on a link chart, the lists of ids will always be populated with the explicit records being displayed regardless of whether the id set was created using null or empty id lists or not.

The key reason for this difference comes down to how a KG layer behaves in a map versus in a link chart _when the underlying graph is **changed**_. Assume that a KG layer on a map and on a link chart includes all records for the same number of child entity and relate types in the graph. Both layers were created with an id set using null/empty for each of the particular id lists. The lists of ids for the various types in the id set extracted from the KG layer in the map will still be empty (count = 0) whereas the lists of ids for the same types in the id set extracted from the KG layer in the link chart will now be populated with the specific ids of the records for all of the types (count = n).

At some point in time additional records are added to the graph (eg via an edit). On a refresh, the new content will automatically be displayed on the map but will **_not_** be displayed on the link chart. As the id set on the KG layer uses empty lists for "all records", it always _implicitly_ includes all records in the graph (for the relevant types), even though some of the records were added _after_ the KG layer was created. However, because the id set on the KG layer in the link chart uses _an explicit list of ids_ per type, no new records will be shown. Only the records explicitly listed in the id set are displayed. To display additional content on a link chart, additional ids have to be added or "appended" to the id set of the layer in order to be shown. Appending records to a link chart is covered in [Appending data to a Link Chart](#appending-data-to-a-link-chart). 

In this example, an id set is retrieved from a KG layer which includes all "default" content (ie all records for all types in the graph) - first from a map first and then from a link chart

```cs
  //at an earlier point in time, one id set was defined for use in creating
  //both a KG layer on a map and a KG layer on a link chart...

  //We create the two KG layers with _all_ records for
  //_all_ entity and relate types in the graph with our id set...
  var idSet = KnowledgeGraphLayerIDSet.FromKnowledgeGraph(
                 kg, KnowledgeGraphFilterType.AllNamedObjects);


  //We retrieve the newly created KG layers from both the map and link 
  //chart and examine the count of ids in their respective id set 
  //id lists per type...
 
  //Get the KG layer from the map first...
  var kg_layer_in_a_map = map.GetLayersAsFlattenedList()
                      .OfType<KnowledgeGraphLayer>().First();
  
  //assume the KG layer includes all content for the graph
  var idset = kglayer.GetIDSet();
  var dict = idset.ToOIDDictionary();//convert to a dictionary
  //print out the names of all types + count of records per type in the id set
  var entries = new List<string>();
  foreach(var kvp in dict)
    entries.Add( $"{kvp.Key} {kvp.Value.Count} recs");

  //In the case of the map, the id set contains an empty list for each type, same 
  //as was on the input - i.e. "kvp.Value.Count" above evaluates to "0" for all types.
  System.Diagnostics.Debug.WriteLine(string.Join(",", entries.ToArray()));

  //repeat for the link chart
  //note: link chart uses the "map" class, same as a 2d map or 3d scene
  var kg_layer_in_a_link_chart = mapLinkChart.GetLayersAsFlattenedList()
                      .OfType<KnowledgeGraphLayer>().First();
  
  //as before, the KG layer on the link chart includes all content for the graph
  var idset = kg_layer_in_a_link_chart.GetIDSet();
  var dict = idset.ToOIDDictionary();//convert to a dictionary
  //print out the names of all types + count of records per type in the id set
  var entries = new List<string>();
  foreach(var kvp in dict)
    //entries from the link chart include all of the ids listed explicitly
    entries.Add( $"{kvp.Key} {kvp.Value.Count} recs");
  //In the case of the link chart, the id set contains an populated lists for each type - 
  //even though empty lists were used to create it. "kvp.Value.Count" = "n" for each type
  System.Diagnostics.Debug.WriteLine(string.Join(",", entries.ToArray()));

```

Note: Because an empty or null list means "add all records" for "that" type when creating a KG layer, you cannot explicitly define an empty "type" in an id set. To define an empty type in a new id list, simply omit an entry for that type in the id set and no records for it will be added to the KG layer.

## KnowledgeGraph Link Charts

A link chart can be created to visualize, analyze, and explore a knowledge graph's content. Link charts are explained in great detail in the ArcGIS Pro online help: [ArcGIS Pro Help, Link Charts](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/what-is-a-link-chart.html).

Within the ArcGIS Pro SDK, the link chart is modelled as a special type of `Map` and has a `MapType` equal to `MapType.LinkChart`. Just like a standard map and map view, the link chart view appears in the Maps folder collection in the Catalog pane and Catalog view. Use the standard `Map`, `MapView` and `MapProjectItem` model classes to access link charts, making use of the MapType property as appropriate. 

Here is an example showing how to retrieve link charts items from the project.

```cs
  // find all the project items that are link charts
  var linkChartItems = Project.Current.GetItems<MapProjectItem>().Where(pi => pi.MapType == MapType.LinkChart);

  // find a link chart project item by name
  var linkChartItem = Project.Current.GetItems<MapProjectItem>()
          .FirstOrDefault(pi => pi.Name == "Acme Link Chart");
```

Once you have the project item, use the GetMap method to obtain the link chart map (same as with a "regular" map or scene):

```cs
  // must be on the MCT - used QueuedTask.Run
  
  // find a link chart project item by name
  var linkChartMapItem = Project.Current.GetItems<MapProjectItem>()
                         .FirstOrDefault(pi => pi.Name == "Acme Link Chart");
  var linkChartMap = linkChartMapItem.GetMap();  

  if (linkChartMap.MapType != MapType.LinkChart)
    return;

```
 
Here's an example of determining if the active map view contains a link chart:

```cs
  // get the active map
  var map = MapView.Active.Map;
  // check the MapType to determine if it's a link chart map
  var isLinkChart = map.MapType == MapType.LinkChart;
  // or you could use the following
  // var isLinkChart = map.IsLinkChart;
```

Here's another example of finding a link chart map from the set of open panes in the application; this time using the [MapView.IsLinkChartView](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22925.html) function:

```cs
  var mapPanes = FrameworkApplication.Panes.OfType<IMapPane>().ToList();
  var mapPane = mapPanes.FirstOrDefault(
      mp => mp.MapView.IsLinkChartView && mp.MapView.Map.Name == "Acme Link Chart");
  var linkChartMap = mapPane.MapView.Map;
```

There are a few key differences between a KG layer in a link chart versus in a map:

1. A link chart MUST always contain a KG layer. It is not possible to remove this KG layer from the link chart (either via the application or the API).  
1. A link chart can contain one, and only one KG layer. Not only can you **_not_** delete the KG layer from a link chart, you cannot add another KG layer to the link chart as well. There is, however, no limit to the number of KG layers you can add to a map beyond whatever are relevant practical considerations.
1. A KG layer in a link chart always shows child (aggregation*) layer entries in the TOC for all its child content to include empty content not specified in the id set (id sets do not include entries for "empty" types). In a map, a KG layer omits entries from its TOC for child content that is empty same as is done in the id set. &#40;*Aggregation layers in link charts are used for controlling the grouping and symbology of the relationships between entities - refer to [KnowledgeGraphLayer in Link Chart](#knowledgegraphlayer-in-link-chart)&#41;.

The following sections discuss link charts in more detail including how to create a link chart. 

### Creating a Link Chart

Use one of the [MapFactory.Instance.CreateLinkChart](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22924.html) methods to create a new link chart.  These methods will create a new link chart map and add it to the Maps folder collection in the Catalog window in the project.  It will **also** automatically add a KG layer into the link chart map.  Note that an empty link chart map can NOT exist; it must contain a KG layer.  Create and populate a `KnowledgeGraphLayerIDSet` to control the content of the Knowledge Graph layer and pass this as a parameter to the CreateLinkChart method.  As with map creation, open a newly created link chart map via the `FrameworkApplication.Panes.CreateMapPaneAsync(map)` method. 

Note: You cannot use `MapFactory.Instance.CreateMap` (with `MapType.LinkChart`) to create a link chart. MapFactory.Instance.CreateMap will throw an `ArgumentException` when used with `MapType.LinkChart` - you must use `MapFactory.Instance.CreateLinkChart(...)` instead. 

Here are some examples of how to create a link chart. 

To create a link chart with all content from the KnowledgeGraph, create a `KnowledgeGraphLayerIDSet` using the `KnowledgeGraphFilterType.AllNamedObjects` value.

```cs
  string url = 
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";
  var uri = new Uri(url);

  // create and open a new link chart 
  Map linkChart = await QueuedTask.Run(() => {
    //build the idSet using KnowledgeGraphFilterType.AllNamedObjects
    var idSet = KnowledgeGraphLayerIDSet.FromKnowledgeGraph(
                                 uri, KnowledgeGraphFilterType.AllNamedObjects);
    // create a new link chart 
    Map lc = MapFactory.Instance.CreateLinkChart(
          "Acme Link Chart", uri, idSet);

    return lc;
  });
  //should be called on the UI
  await ProApp.Panes.CreateMapPaneAsync(linkChart);

```

To create an empty KG layer on the link chart pass in null for the id set parameter. An empty KG layer will contain all relevant sub-layers/aggregation layers for each entity and relationship in the KnowledgeGraph but the sublayers will have no content.  Recall: An empty KG layer is _valid_ for a link chart (but is **_not_** valid for a map):

```cs

// create and open a new link chart 
  Map emptyLinkChart = await QueuedTask.Run(() => {
    return MapFactory.Instance.CreateLinkChart("Empty Link Chart", uri, null);
  });
  await ProApp.Panes.CreateMapPaneAsync(emptyLinkChart);

```


To create a link chart with just the entities from the KnowledgeGraph create a `KnowledgeGraphLayerIDSet` using the `KnowledgeGraphFilterType.AllEntities` value:

```cs
  string url = 
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";
  var uri = new Uri(url);

  // create and open a new link chart 
  Map linkChart = await QueuedTask.Run(() => {
    // build the idSet of all entities
    var idSet = KnowledgeGraphLayerIDSet.FromKnowledgeGraph(uri, KnowledgeGraphFilterType.AllEntities);

    // create a new link chart using the idSet 
    var lc = MapFactory.Instance.CreateLinkChart(
          "Just Entities Link Chart", uri, idSet);

    return lc;
  });
  //should be called on the UI
  await ProApp.Panes.CreateMapPaneAsync(linkChart);
```

To create a link chart with a mixture of entity and relate records, build a more complex `KnowledgeGraphLayerIDSet` from a dictionary of named object types and their corresponding list of record ids (similar to how a selection set is constructed). 

```cs
  string url = 
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";
  var uri = new Uri(url);

  // create and open a new link chart 
  Map linkChart = await QueuedTask.Run(() =>
  {
    // build the dictionary of named object types and records
    var IDDict = new Dictionary<string, List<long>>();
    IDDict.Add("entity1", null);   // adds all records of entity1
    IDDict.Add("entity2", new List<long>() {1, 2, 34, 5});//adds records explicitly
    IDDict.Add("relationship1", new List<long>());  // adds all records of relationship1

    // build the idSet from the dictionary
    var idSet = KnowledgeGraphLayerIDSet.FromDictionary(uri, IDDict);

    // create a new link chart using the idSet 
    var lc = MapFactory.Instance.CreateLinkChart(
          "Acme Link Chart", uri, idSet);

    return lc;
  });
  //should be called on the UI
  await ProApp.Panes.CreateMapPaneAsync(linkChart);
```

You can also create an id set from a `SelectionSet` and add those entities and relationship to a new link chart. 

```cs
  string url = 
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";
  var uri = new Uri(url);

  // create and open a new link chart 
  Map linkChart = await QueuedTask.Run(() => {
    // get the selection set
    var sSet = map.GetSelection();

    // translate to an id set. note that if the selectionset does not contain any 
    //KG entity or relationship records then the resulting idSet will be null  
    var idSet = KnowledgeGraphLayerIDSet.FromSelectionSet(sSet);
    if (idSet == null)
      return;

    // create a new link chart using the idSet 
    var lc = MapFactory.Instance.CreateLinkChart(
          "Acme Link Chart", uri, idSet);

    return lc;
  });
  //should be called on the UI
  await ProApp.Panes.CreateMapPaneAsync(linkChart);
```

By default, the entities and relationships added to the new link chart are arranged using the layout algorithm "standard organic", `KnowledgeLinkChartLayoutAlgorithm.Organic_Standard`. However, the CreateLinkChart method also gives you the option to use an _existing link chart_ as a template (for formatting, labeling, popups, etc.) in order to create a link chart using the layout in use by the template link chart. The layout currently in use on the template will be applied to the new link chart, to include its symbology. The KG layer referenced in the link chart template map item must point to the same KnowledgeGraph service as the new KG layer being created otherwise an `ArgumentException` will be thrown.

Here is a code example showing how to create a link chart using an existing link chart as a template:

```cs
  string url =
        @"https://acme.server.com/server/rest/services/Hosted/AcmeKnowledgeGraph/KnowledgeGraphServer";

  QueuedTask.Run(() => {
    // find the existing link chart by name
    var projectItem = Project.Current.GetItems<MapProjectItem>()
             .FirstOrDefault(pi => pi.Name == "Acme Link Chart");
    var linkChartMap = projectItem?.GetMap();
    if (linkChartMap == null)
      return;

    // Create a connection properties
    var kg_props =
          new KnowledgeGraphConnectionProperties(new Uri(url));

    try
    {
      //Open a connection
      using (var kg = new KnowledgeGraph(kg_props))
      {
        //Create the new link chart and show it
        var newLinkChart = MapFactory.Instance.CreateLinkChart(
                          "KG from Template", kg, idSet, linkChartMap.URI);
        FrameworkApplication.Panes.CreateMapPaneAsync(newLinkChart);
      }
    }
    catch (Exception ex)
    {
      System.Diagnostics.Debug.WriteLine(ex.ToString());
    }
  });

```

Note:  Names of named object types within an id set entry are case-sensitive.  Passing an id set containing invalid named object type names to `MapFactory.Instance.CreateLinkChart` will throw a `KnowledgeGraphLayerException` with an "Invalid named types" message. The `KnowledgeGraphLayerException` will contain a list of any invalid named object type names.  

### Link Chart Layers

Many of the API functions that are available on the Map and MapView objects (for example zoom, pan, accessing layers etc.) apply to link charts same as for 2D and 3D maps.  There are however a couple of key differences; notably when it comes to layer manipulation &#40;some of these were previously mentioned in the [KnowledgeGraph Link Charts](#knowledgegraph-link-charts) overview&#41;:

 -  A link chart map can contain only 1 KG layer whereas a map may contain any number of KG layers (from the same or different knowledge graph datastores).
 - You cannot remove the KG layer from the link chart map. `Map.RemoveLayer` will throw an exception and `Map.CanRemoveLayer` will return false.   
 - You cannot add any other layers to a link chart map unless the map view it is being displayed on has its layout algorithm set to `KnowledgeLinkChartLayoutAlgorithm.Geographic_Organic_Standard` - otherwise `LayerFactory.Instance.CreateLayer` will throw an exception when the input container is a map of map type LinkChart. 
 - You cannot alter the TOC order of _any_ layers in a link chart map unless the map view it is being displayed on has its layout algorithm set to `KnowledgeLinkChartLayoutAlgorithm.Geographic_Organic_Standard`.  

```cs
QueuedTask.Run(()=> {
  //check the layout algorithm for a particular link chart...
  var linkChartMap = ... ;

  var mapPanes = FrameworkApplication.Panes.OfType<IMapPane>().ToList();
  var mapPane = mapPanes.FirstOrDefault(
		mp => mp.MapView.IsLinkChartView && 
		      mp.MapView.Map.URI == linkChartMap.URI);
  if (mapPane == null)
   //no pane is currently open for the link chart
   return;

  var layout_algorithm = mapPane.MapView.GetLinkChartLayout();
  if (layout_algorithm == 
    KnowledgeLinkChartLayoutAlgorithm.Geographic_Organic_Standard) {
    //TODO - manipulate the link chart
  }
  ...
}
```
 
The sublayers of a KG layer are defined differently between a map and link chart. This is discussed below. 

### KnowledgeGraphLayer in Link Chart

Within a link chart, the KG layer is comprised of one sub-layer/aggregation layer for each entity type and relationship type in the KG regardless of whether the sub layer contains content or not. Entities are represented as point features and the relationships as lines. KG layers and child sub-layer or aggregation layers are detailed in the ArcGIS Pro help documentation: [Knowledge graph layer and link chart layer](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/what-is-a-link-chart.html).

On the link chart, each sub-layer is a composite layer of type [LinkChartFeatureLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic22913.html). LinkChartFeatureLayers are used to control the grouping and symbolizing of the entities and relates between them. This is different from a KG layer that is in a map, where each of the sublayers is a `FeatureLayer` (or `StandaloneTable`). LinkChartFeatureLayers are not specified as part of the KG layer's id set. A LinkChartFeatureLayer/aggregation layer is always added to the KG layer in the link chart for each entity and relate type. Sub-layers for entity and relate types not specified in the id set will be empty.

Here is a snippet showing how to access the sub-layers of a KG layer:

```cs
  var map = MapView.Active.Map;
  var kgLayer = map.GetLayersAsFlattenedList().OfType<KnowledgeGraphLayer>().FirstOrDefault();
  if (kgLayer == null)
    return;

  if (map.MapType == MapType.LinkChart)
  {
    // if map is of MapType.LinkChart then the first level children of the kgLayer are of 
    //type LinkChartFeatureLayer
    var childLayers = kgLayer.Layers;
    foreach (var childLayer in childLayers)
    {
      if (childLayer is LinkChartFeatureLayer lcFeatureLayer)
      {
        var isEntity = lcFeatureLayer.IsEntity;
        var isRel = lcFeatureLayer.IsRelationship;
 
        // TODO - continue processing
      }
    }
  }
  else if (map.MapType == MapType.Map)
  {
    // if map is of MapType.Map then the children of the kgLayer are the standard Featurelayer 
    //and StandAloneTable
    var chidlren = kgLayer.GetMapMembersAsFlattenedList();
    foreach (var child in chidlren)
    {
      if (child is FeatureLayer fl)
      {
        // TODO - process the feature layer
      }
      else if (child is StandaloneTable st)
      {
        // TODO - process the standalone table
      }
    }
  }
```

### Appending data to a Link Chart

Once a link chart has been created and populated, to visualize and investigate different information you must either create a new link chart or append data to the existing KG layer.  You cannot create another KG layer in the same link chart (recall: a link chart can only contain one KG layer). Calling `LayerFactory.Instance.CreateLayer` in an attempt to create a KG layer on a map of map type "link chart"  will throw an exception. 

Append data to a link chart using an id set, same as with create. To append data, create an id set (`KnowledgeGraphLayerIDSet`) that contains the additional information to be appended. Add an entry to the id set for each Named Object type to be appended along with a list of its/their relevant records.  Specify a null or empty list for a given entry to include all the records for that particular type same as with create. With the id set populated, call [CanAppendToLinkChart](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24433.html) followed by the [AppendToLinkChart](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24431.html) methods on the link chart map. 

`CanAppendToLinkChart` will check that the map is of type MapType.LinkChart; that the id set is neither null or empty; and that the id set does not contain any invalid named object type names.  Named object type names in an id set entry are case-sensitive. `AppendToLinkChart` method will throw a [KnowledgeGraphLayerException](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24407.html) if there are named object type names specified in the id set that do not match the named object type names in the knowledge graph. A KnowledgeGraphLayerException exception, if thrown, will contain a list of any named object type names that were invalid.

```cs

  // We create an id set to contain the records to be appended
  var dict = new Dictionary<string, List<long>>();
  dict["Suspects"] = new List<long>();

  // In this case, via results from a query...
  var qry2 = "MATCH (s:Suspects) RETURN s";

  QueuedTask.Run(async () => {
    using (var kg = kg_layer.GetDatastore())
    {
      var graphQuery = new KnowledgeGraphQueryFilter()
      {
        QueryText = qry2
      };

      using (var kgRowCursor = kg.SubmitQuery(graphQuery))
      {
        while (await kgRowCursor.WaitForRowsAsync())
        {
          while (kgRowCursor.MoveNext())
          {
            using (var graphRow = kgRowCursor.Current)
            {
              var obj_val = graphRow[0] as KnowledgeGraphNamedObjectValue;
              var oid = (long)obj_val.GetObjectID();
              dict["Suspects"].Add(oid);
            } 
          }
        }
      }
   
      // make an id Set to append to the LinkChart
      var idSet = KnowledgeGraphLayerIDSet.FromDictionary(kg, dict);

      // Get the relevant link chart to which records will be
      // appended....
      var mapPanes = FrameworkApplication.Panes.OfType<IMapPane>().ToList();
      var mapPane = mapPanes.FirstOrDefault(
          mp => mp.MapView.IsLinkChartView && mp.MapView.Map.Name == "Acme Link Chart");
      var linkChartMap = mapPane.MapView.Map;

      // Call AppendToLinkChart with the id set
      if (linkChartMap.CanAppendToLinkChart(idSet))
        linkChartMap.AppendToLinkChart(idSet);
    }
  });
```

### Setting data in a Link Chart

At 3.7, there are additional ways to modify the content of a link chart in addition to appending as discussed in the previous section. The [SetLinkChartContent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36341.html) method provides numerous options for changing the content of the KG layer.  The [IDSetCombinationMethod](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36342.html) parameter allows you to specify whether you wish to Add, Subtract or create New content for the layer.  As with appending data, you need to define a `KnowledgeGraphLayerIDSet` that contains the information to be used. Add an entry to the id set for each Named Object type to be set along with a list of its/their relevant records. Specify a null or empty list for a given entry to include (or exclude in the case of Subtract) all the records for that particular type. Once the id set has been populated, call [CanSetLinkChartContent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36339.html) followed by the `SetLinkChartContent` method on the link chart map. 

The `CanSetLinkChartContent` will check that the map is of type MapType.LinkChart; that the id set is neither null or empty; and that the id set does not contain any invalid named object type names.  Named object type names in an id set entry are case-sensitive. `SetLinkChartContent` method will throw a [KnowledgeGraphLayerException](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24407.html) if there are named object type names specified in the id set that do not match the named object type names in the knowledge graph. A KnowledgeGraphLayerException exception, if thrown, will contain a list of any named object type names that were invalid.

Here's an example showing how to set only the selected features to be the content of the link chart. 

```cs
  if (!MapView.Active?.Map?.IsLinkChart == true)
    return;

  await QueuedTask.Run(() =>
  {
    var map = MapView.Active.Map;
    var sel_set = map.GetSelection();
    if (sel_set.Count > 0)
    {
      var kg_layer_id_set = KnowledgeGraphLayerIDSet.FromSelectionSet(sel_set);
      if (map.CanSetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.New))				
        map.SetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.New);
    }
  });
```

Or how to remove a set of features from a link chart

```cs
  if (!MapView.Active?.Map?.IsLinkChart == true)
    return;

  await QueuedTask.Run(() =>
  {
    var map = MapView.Active.Map;
    var sel_set = map.GetSelection();
    if (sel_set.Count > 0)
    {
      var kg_layer_id_set = KnowledgeGraphLayerIDSet.FromSelectionSet(sel_set);
      
      if (map.CanSetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.Subtract))
        map.SetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.Subtract);
    }
  });
```

Here's a more involved example showing how to append data using the `SetLinkChartContent` method with a `IDSetCombinationMethod.Add`.

```cs
if (!MapView.Active?.Map?.IsLinkChart == true)
  return;

// Assume we have a set of features in an entity type 'Species' and an entity
// type 'Observation' that we want to append to an existing link chart...
// Create a dictionary containing the entity uids to be added...
var dict = new Dictionary<string, List<object>>();
dict["Species"] = new List<object>();
dict["Observation"] = new List<object>();

dict["Species"].Add("{4478D960-A4D6-4930-A151-51A2C6140509}");
dict["Species"].Add("{97E011A0-C140-4EA9-84E6-19413F6FCEE3}");
dict["Observation"].Add("{18E1DB21-9F61-4CBE-A488-71AC8B24B605}");
dict["Observation"].Add("{E378F1B1-FF5E-4EDD-808A-1C395A4857AD}");

await QueuedTask.Run(() =>
{
  var map = MapView.Active.Map;

  //Get the knowledge graph layer from the link chart
  var kg_layer = MapView.Active?.Map?.GetLayersAsFlattenedList()?
                            .OfType<ArcGIS.Desktop.Mapping.KnowledgeGraphLayer>()?
                            .First();

  //arbitrarily get the first feature layer that is a child of the kg layer
  var fl = kg_layer?.GetLayersAsFlattenedList()?
              .OfType<FeatureLayer>()?.First();

  //Get the kg from the kg layer
  using (var kg = kg_layer.GetDatastore())
  {

    //Create a kg layer id set
    var id_set = KnowledgeGraphIDSet.FromDictionary(kg, dict);
    var kg_layer_id_set = KnowledgeGraphLayerIDSet.FromKnowledgeGraphIDSet(id_set);

    //set the content of the link chart using the id set and the Add combination method
    if (map.CanSetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.Add))
    {
      map.SetLinkChartContent(kg_layer_id_set, IDSetCombinationMethod.Add);
      //Set the newly added records selected...
      map.SetSelection(SelectionSet.FromKnowledgeGraphLayerIDSet(map, kg_layer_id_set));
    }
  }
});
```


Finally, you can also clear the link chart content.  Use the [CanClearLinkChartContent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36338.html) and [ClearLinkChartContent](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic36340.html) methods to clear content from the Knowledge Graph layer. 

```cs
  await QueuedTask.Run(() =>
  {
    //Clear all content from the link chart
    if (linkChartMap.CanClearLinkChartContent())
      linkChartMap.ClearLinkChartContent();
  });
```



### Link Chart Layout Algorithm

When a new link chart is created the content is arranged using the layout algorithm `KnowledgeLinkChartLayoutAlgorithm.Organic_Standard` by default: [KnowledgeLinkChartLayoutAlgorithm.Organic_Standard](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24237.html).  You can obtain the link chart's current layout algorithm from the MapView displaying it via the map view [GetLinkChartLayout](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24435.html) extension method. Alter the layout pattern on the MapView via [SetLinkChartLayoutAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24878.html) along with the [desired layout algorithm enum](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24237.html) as the input param.  Use the [SetLinkChartLayoutAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24879.html) overload with a value of `forceLayoutUpdate=true` to force an update. 
 
```cs
  var mv = MapView.Active;
  var map = mv.Map;
  var isLinkChart = map.MapType == MapType.LinkChart;
  if (!isLinkChart)
    return;

  QueuedTask.Run(() => {
    // get the layout algorithm
    var layoutAlgorithm = mv.GetLinkChartLayout();

    // toggle the value
    if (layoutAlgorithm == KnowledgeLinkChartLayoutAlgorithm.Geographic_Organic_Standard)
      layoutAlgorithm = KnowledgeLinkChartLayoutAlgorithm.Organic_Standard;
    else
      layoutAlgorithm = KnowledgeLinkChartLayoutAlgorithm.Geographic_Organic_Standard;

    // set it
    mv.SetLinkChartLayoutAsync(layoutAlgorithm);

    // OR set it and force a redraw / update
    // await mv.SetLinkChartLayoutAsync(layoutAlgorithm, true);
  });
```

### Other Link Chart Functions

Other functions available on the link chart allow you to manipulate the root nodes in the view and also to modify the display of spatial and non-spatial data. 

**Root Nodes**

When you use a tree, radial, or hierarchical layout in a link chart, you can optionally specify a specific entity and use it as the root of the tree. You can specify more than one root entity, but this is only meaningful when there are disjoined sets of content on the link chart that form more than one tree. Use the following API methods to manipulate the root nodes in the view.  

To set or determine whether root nodes are displayed for the link chart view use the [SetShowRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28354.html) and [GetShowRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28308.html) methods.  You can assign a set of records to be the root nodes in the view by using the [SetRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28351.html) method. If you wish to select the current set of root nodes use [SelectAllRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28335.html). Alternatively you can set **and** select root nodes in a single operation by using the [SelectRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28338.html) method. Finally clear the root nodes by using [ClearRootNodes](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic28301.html). 

Here are some code examples

```cs

  await QueuedTask.Run(() =>
  {
    // turn on the root node display
    MapView.Active.SetShowRootNodes(true);

    // get the current link chart (map) selection
    var mapSel = MapView.Active.Map.GetSelection();
    // assign those items to be root nodes
    MapView.Active.SetRootNodes(mapSel);
});
```

```cs
  await QueuedTask.Run(() =>
  {
    // assign a set of items to be root nodes (and select them)
    var dict = new Dictionary<MapMember, List<long>>();
    dict.Add(entityLayer, oids);
    MapMemberIDSet mmIDSet = MapMemberIDSet.FromDictionary(dict);

    MapView.Active.SelectRootNodes(mmIDSet);
  });
```

**Show Spatial or Non Spatial Data**

Manipulate the link chart view to show or hide non-spatial data by using the [SetShowNonSpatialData](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32018.html) method. When non-spatial data is displayed, you may wish to separately select the spatial and non-spatial data for different processing purposes.  Use the [SelectNonSpatialData](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32016.html) method to select the non-spatial data and [SelectSpatialData](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32017.html) to select the spatial data. 

```cs

  await QueuedTask.Run(() =>
  {
    // display non spatial data
    MapView.Active.SetShowNonSpatialData(true);

    // select the current set of non spatial data
    var selNonSpatial = MapView.Active.SelectNonSpatialData();
    // perform some action
    .....

    // select the current set of spatial data
    var selSpatial = MapView.Active.SelectSpatialData();
    // perform some other action
    .....
});
```


## KnowledgeGraph Graph Data Model

A `KnowledgeGraph` datastore also provides access to the components of the _graph_ data model (in addition to the afore mentioned gdb relational model components). Graph data model components are retrieved via openCypher graph query and (text) search results. The KnowledgeGraph datastore provides a `KnowledgeGraphDataModel` that can be traversed for the metadata that describes the individual knowledge graph "graph" entity and relationship _types_ within the graph data model as well as their provenance (if any). The graph data model is detailed in the following section.

### KnowledgeGraph Graph Data Model Types

The knowledge graph data model defines the types of entities and relationships that exist in the knowledge graph and their properties. Entities typically represent people, places, and things, and relationships define how the entities are associated or "connected". Entities and relationships can be spatial or non-spatial. Their _properties_ define/describe their characteristics. A special type of entity, called a _Document_ can be added to any ArcGIS knowledge graph to provide additional context for an entity or a relationship (in which it participates). Documents can be pictures, presentations, text or Adobe Acrobat PDF files, website links, and so on. Knowledge graph can also contain provenance. Provenance can be added to a knowledge graph to describe entity and relationship "origins" or "lineage". Provenance can describe which organizations, people, sensors, etc. may have been involved with an associated entity or relationship between entities (i.e. provenance is a "chain of custody" of sorts). Provenance is only ever stored as entities "itself".

The different types of entities present within a knowledge graph are represented by **entity types**. An entity type defines a homogeneous collection of entities with a common set of properties and a spatial feature type (if the given entity type is spatially enabled). A **relationship type** performs a similar role for relationships. Each relationship type defines a homogenous collection of relationships that can exist between two entity types, with a common set of properties and a spatial feature type (if the given relationship type is spatially enabled). A property, similar to a GDB field, has a name and value type. Properties each have a role, identified by the `public KnowledgeGraphPropertyRole GetRole()` method. `KnowledgeGraphPropertyRole` can be: a "regular" role meaning the property is an attribute or "characteristic" of an entity or relationship; the role can be a document property role (self-explanatory); or a role indicating the property is associated with provenance. 

The `KnowledgeGraphDataModel` and primary associated classes (and enums) are diagrammed and described below:

![kg_data_model](https://Esri.github.io/arcgis-pro-sdk/images/Common/kg_data_model2.png "Knowledge graph data model")

 * **KnowledgeGraphDataModel** represents the data model for the knowledge graph, including but not limited to entity and relationship types, spatial reference, and information about generation of unique identifiers. Access via a `knowledgeGraph.GetDataModel()` method call.
 * **KnowledgeGraphNamedObjectType** is the abstract base class for all entity and relationship types. Named object types contain metadata about the entity and relationship types in the knowledge graph including their role and properties.
 * **KnowledgeGraphEntityType** derives from `KnowledgeGraphNamedObjectType`. There is one KnowledgeGraphEntityType per individual entity type (or "category") in the graph. All entities stored in the knowledge graph must belong to a `KnowledgeGraphEntityType`. Entity instances will each have a type name value that matches the entity type name of which they are a part&#42;
 * **KnowledgeGraphRelationshipType** derives from `KnowledgeGraphNamedObjectType`. There is one KnowledgeGraphRelationshipType per individual relationship "type" in the graph. All relationships stored in the knowledge graph must belong to a `KnowledgeGraphRelationshipType`. Relationship instances will each have a type name value that matches the relate type name of which they are a part. Relationship types also store a collection of end points represented as a `KnowledgeGraphEndPoint`. An end point stores the type names of the origin and destination entity types that participate in the relationship.
 * **KnowledgeGraphProperty** describes a property or "attribute" of an entity or a relationship. Properties are stored in the knowledge graph as key/value pairs (similar to a .NET dictionary) where the key is a unique (string) name within the set of properties for the given type. Property descriptions are retrieved off either an entity or relationship type (via the abstract base class `KnowledgeGraphNamedObjectType` "`GetProperties()`" method). The key of a given property _value_ within an entity or relationship will match the name of its corresponding `KnowledgeGraphProperty` "type" (retrieved from the relevant KnowledgeGraphEntityType or KnowledgeGraphRelationshipType). Properties also have a role, identified by the `KnowledgeGraphPropertyRole` enum accessed via `kg_prop.GetRole()`. The role can be Regular, Document, or Provenance.
 * **KnowledgeGraphEndPoint** is associated with `KnowledgeGraphRelationshipType`. KnowledgeGraphRelationshipTypes have a collection of end points from which the entity type names for the origin and destination entity types participating in a given relationship can be retrieved.

&#42;Knowledge graphs can contain two special "entity" types:
 * An entity type with the role `KnowledgeGraphNamedObjectTypeRole.Document`. There can only be **one** document entity type per knowledge graph - meaning all documents stored in a knowledge graph will be entities of _that_ same entity type. The **name** of the document entity type is the name of "the" `KnowledgeGraphEntityType` with the document role. There is always a Document entity type defined in a knowledge graph unless it uses a [NoSQL data store with user-managed data](https://enterprise.arcgis.com/en/portal/11.1/use/data-store-items.html) in [Neo4j](https://neo4j.com/).
 * An entity type with the role `KnowledgeGraphNamedObjectTypeRole.Provenance`. The provenance type is stored in the knowledge graph **meta** entity type collection which is accessed via `kg_dm.GetMetaEntityTypes()` (note the "meta" in the method name) and **not** via `kg_dm.GetEntityTypes()`. Provenance is the only entity type that is currently stored in the knowledge graph meta entity type collection. Provenance represents origin and/or chain of custody information related to graph entities and relationships. Unlike Documents, the ability to capture provenance within a knowledge graph is **not** enabled by default.

Additional knowledge graph data model descriptions can be found in the [Essential ArcGIS Knowledge vocabulary](https://enterprise.arcgis.com/en/knowledge/latest/introduction/essential-arcgis-knowledge-vocabulary.html). The following examples show how to get the names of the Document and Provenance entity types, if present:

```cs

 protected string GetDocumentEntityTypeName(KnowledgeGraphDataModel kg_dm)  {
   var entity_types = kg_dm.GetEntityTypes();
   foreach (var entity_type in entity_types){
     if entity_type.Value.GetRole() == KnowledgeGraphNamedObjectTypeRole.Document)
        return entity_type.Value.GetName();
   }
   return "";//prob a Neo4j user managed KG
 }

 protected string GetProvenanceEntityTypeName(KnowledgeGraphDataModel kg_dm) {
   var entity_types = kg_dm.GetMetaEntityTypes();
   foreach (var entity_type in entity_types) {
      if (entity_type.Value.GetRole() == KnowledgeGraphNamedObjectTypeRole.Provenance)
         return entity_type.Value.GetName();
   }
   return "";//Not all knowledge graphs have Provenance
 }

```

Addins can also access the [KnowledgeGraphPropertyInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic27063.html) class from the Knowledge Graph data store for information about the Document and Provenance entities. Use the [SupportsDocuments](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31797.html) to ensure that the knowledge graph supports documents, the [DocumentTypeName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31796.html) property to obtain the Document entity type name, the  [HasDocumentTypeName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33015.html) property to obtain the HasDocument relationship type name and the [DocumentPropertyInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31795.html) property to retrieve the individual property names used within the Document entity type. 

Similarly the `KnowledgeGraphPropertyInfo` class has [SupportsProvenance](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29283.html), [ProvenanceTypeName](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29282.html) and [ProvenancePropertyInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29281.html) properties which provides information about the Provenance entity type. 

See the snippet below. 

```cs
  // use the KnowledgeGraphPropertyInfo
  var propInfo = kg.GetPropertyNameInfo();

  // documents
  var supportsDocs = propInfo.SupportsDocuments;
  var documentType = propInfo.DocumentTypeName;
  var hasDocumentType = propInfo.HasDocumentTypeName;   // available at Pro 3.6 only
  var documentInfo = propInfo.DocumentPropertyInfo;

  // provenance
  var supportsProvenance = propInfo.SupportsProvenance;
  var provenanceTypeName = propInfo.ProvenanceTypeName;
  var provenanceInfo = propInfo.ProvenancePropertyInfo;
```

The KnowledgeGraphDataModel also contains meta data describing how unique identifiers in the knowledge graph are generated (not shown in the above class diagram). Identifier metadata can be accessed off the KnowledgeGraphDataModel via the `public KnowledgeGraphIdentifierInfo GetIdentifierInfo()` method. KnowledgeGraphIdentifierInfo is the abstract base class for knowledge graph identifier information. There are two concrete classes that derive from KnowledgeGraphIdentifierInfo: `KnowledgeGraphNativeIdentifier` meaning that the knowledge graph is using a database native identifier as the unique identifier for entities and relationships, or a `KnowledgeGraphUniformIdentifier` meaning that the knowledge graph is using a specific property as the unique identifier for entities and relationships.

The following example illustrates how to retrieve data model information from the knowledge graph:

```cs

//Utility method showing how to access named object type metadata
private void ProcessKGNamedObjectType(
   int level, KnowledgeGraphNamedObjectType kg_no_type,
   string prefix) {
   var spaces = new string(' ', level);
   var indent = $"{spaces}{prefix}";

   var end_points = new List<KnowledgeGraphEndPoint>()
       as IReadOnlyList<KnowledgeGraphEndPoint>;

   switch (kg_no_type)
   {
      case KnowledgeGraphEntityType kg_e_type:
         break;
      case KnowledgeGraphRelationshipType kg_r_type:
         end_points = kg_r_type.GetEndPoints();
         break;
   }

   System.Diagnostics.Debug.WriteLine($"{indent} Name: '{kg_no_type.GetName()}'");
   System.Diagnostics.Debug.WriteLine($"{indent} Role: {kg_no_type.GetRole()}");
   System.Diagnostics.Debug.WriteLine($"{indent} AliasName: '{kg_no_type.GetAliasName()}'");
   System.Diagnostics.Debug.WriteLine($"{indent} HasObjectID: {kg_no_type.GetHasObjectID()}");
   System.Diagnostics.Debug.WriteLine(
     $"{indent} ObjectIDPropertyName: {kg_no_type.GetObjectIDPropertyName()}");
   System.Diagnostics.Debug.WriteLine($"{indent} IsStrict: {kg_no_type.GetIsStrict()}");

   System.Diagnostics.Debug.WriteLine($"{indent} Properties:\r\n{indent} ---------------");
   var kg_props = kg_no_type.GetProperties();
   var prop = 0;
   foreach (var kg_prop in kg_props) {
      System.Diagnostics.Debug.WriteLine($"{indent} Property[{prop}]:");
      System.Diagnostics.Debug.WriteLine(
                $"{indent}   DefaultVisibility: {kg_prop.GetHasDefaultVisibility()}");
      System.Diagnostics.Debug.WriteLine(
                $"{indent}   IsSystemMaintained: {kg_prop.GetIsSystemMaintained()}");
      System.Diagnostics.Debug.WriteLine(
                $"{indent}   Role: {kg_prop.GetRole()}");
      prop++;
   }

   if (end_points.Count == 0)
      return;

   System.Diagnostics.Debug.WriteLine($"{indent} EndPoints:");

   foreach (var end_point in end_points) {
      System.Diagnostics.Debug.WriteLine(
          $"{indent}   " +
          $"OriginEntityTypeName: '{end_point.GetOriginEntityTypeName()}', " +
          $"DestinationEntityTypeName: '{end_point.GetDestinationEntityTypeName()}'");
   }
}

//Utility method showing how to access knowledge graph identifier info
private void ProcessKGIdentifierInfo(KnowledgeGraphIdentifierInfo kg_id_info) {
   var kg_id_gen = kg_id_info.GetIdentifierGeneration();
   if (kg_id_info is KnowledgeGraphNativeIdentifier kg_ni) {
     System.Diagnostics.Debug.WriteLine($"IdentifierInfo is KnowledgeGraphNativeIdentifier");
   }
   else if (kg_id_info is KnowledgeGraphUniformIdentifier kg_ui) {
     System.Diagnostics.Debug.WriteLine($"IdentifierInfo is KnowledgeGraphUniformIdentifier");
     System.Diagnostics.Debug.WriteLine($"IdentifierName {kg_ui.GetIdentifierName()}");
   }
   System.Diagnostics.Debug.WriteLine($"Identifier MethodHint {kg_id_gen.GetMethodHint()}");
}
...

//elsewhere - retrieve the KG graph data model from the KnowledgeGraph via "GetDataModel()"
using(var kg = new KnowledgeGraph(
                     new KnowledgeGraphConnectionProperties(new Uri(kg_service_uri)))) {

    var kg_name = System.IO.Path.GetFileName(
                     System.IO.Path.GetDirectoryName(kg_service_uri));

   //Get the graph data model
   var kg_dm = kg.GetDataModel();

   System.Diagnostics.Debug.WriteLine($"\r\n'{kg_name}' Datamodel:\r\n-----------------");
   var time_stamp = kg_dm.GetTimestamp();
   var sr = kg_dm.GetSpatialReference();

   System.Diagnostics.Debug.WriteLine($"Timestamp: {time_stamp}");
   System.Diagnostics.Debug.WriteLine($"Sref {sr.Wkid}");
   System.Diagnostics.Debug.WriteLine($"IsStrict: {kg_dm.GetIsStrict()}");
   System.Diagnostics.Debug.WriteLine($"OIDPropertyName: {kg_dm.GetOIDPropertyName()}");
   System.Diagnostics.Debug.WriteLine($"IsArcGISManaged: {kg_dm.GetIsArcGISManaged()}");
 
   //Write out KG identifier info
   var kg_id_info = kg_dm.GetIdentifierInfo();
   System.Diagnostics.Debug.WriteLine("");
   ProcessKGIdentifierInfo(kg_id_info);

   //Write out KG Meta Entity Type info - i.e. Provenance, if there is any
   System.Diagnostics.Debug.WriteLine("\r\n MetaEntityTypes:\r\n ------------");

   var dict_types = kg_dm.GetMetaEntityTypes();
   var key_count = 0;
   foreach(var kvp in dict_types)
   {
     System.Diagnostics.Debug.WriteLine($"\r\n MetaEntity ({key_count++}): '{kvp.Key}'");
     ProcessKGNamedObjectType(1, kvp.Value, "  ");
   }

   //Write out KG Entity Type info (includes Document entity type)
   System.Diagnostics.Debug.WriteLine("\r\n EntityTypes:\r\n ------------");

   dict_types = kg_dm.GetEntityTypes();
   key_count = 0;
   foreach (var kvp in dict_types)
   {
     System.Diagnostics.Debug.WriteLine($"\r\n Entity ({key_count++}): '{kvp.Key}'");
     ProcessKGNamedObjectType(1, kvp.Value, "  ");
   }

   //Write out KG Relationship Type info
   System.Diagnostics.Debug.WriteLine("\r\n RelationshipTypes:\r\n ------------");

   var dict_rel_types = kg_dm.GetRelationshipTypes();
   key_count = 0;
   foreach (var kvp in dict_rel_types)
   {
     System.Diagnostics.Debug.WriteLine($"\r\n Relationship ({key_count++}): '{kvp.Key}'");
     ProcessKGNamedObjectType(1, kvp.Value, "  ");
   }
}
```

##  KnowledgeGraph Graph Queries and Text Search

The KnowledgeGraph API supports both graph query and text searches. Graph queries via the API are based on the [openCypher](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf) declarative query language. Text searches via the API use the [Apache Lucene - Query Parser](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html) syntax. Graph queries and text searches are asynchronous and both use a similar pattern derived from the [RealtimeCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic25744.html), via [KnowledgeGraphCursor](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20216.html) to retrieve query or text search results. Similar to real-time/stream layer queries, when a graph query or text search has been specified, callers wait or "a-wait" for rows to be returned (asynchronously) from the server. Returned rows can contain either primitives (such as ints, strings, doubles, etc.) or knowledge graph values of type [KnowledgeGraphValue](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic20542.html). 

The general pattern for processing queries and searches is as follows:

```cs
 //submitting either of a query or search returns a KG row cursor...
 using(var kgRowCursor = kg.SubmitQuery(qryFilter) | kg.SubmitSearch(srchFilter) {
    //Wait for the server to process rows and call back on WaitForRowsAsync() with _true_
    //note also, WaitForRowsAsync is cancellable
    while(await kgRowCursor.WaitForRowsAsync()) { //non-blocking await
      //Rows are available - process the returned rows
      while (kgRowCursor.MoveNext())  {
         //process each row
         using (var graph_row = kgRowCursor.Current)  {
            //get the row values from the KG row array
            var val1 = graph_row[0];
            var val2 = graph_row[1]; //etc - cast as necessary
            ...
         }
      }
    }//call WaitForRowsAsync
  //If we are here there are no (more) rows...
  ...
```

Generally speaking, the pattern is very similar to processing results from a traditional GDB - namely, submit the query and iterate through the returned rows until MoveNext returns false. The current row will be available in the KG row ".Current" property (also similar to a GDB row cursor). The two primary differences are the use of "WaitForRowsAsync" and the array index notation used to extract values from the KG row. 

As queries are processed asynchronously on the KG service server, clients need to wait for rows to be returned. This is accomplished with "WaitForRowsAsync". Note also the use of "await" allowing clients to "a-wait" returned rows, or, perform a non-blocking wait meaning the Pro UI remains responsive while the addin is waiting for rows. When a batch of rows is ready, WaitForRowsAsync completes and returns true. Addins can then process the returned rows in much the same way as with a GDB. When the batch of rows has been processed (and MoveNext returns false), the addin should call "WaitForRowsAsync" _again_ - a-waiting the next batch of rows. When the next batch is returned, they are processed same as before. The processing of rows and repetitive calls to "WaitForRowsAsync" continues until "WaitForRowsAsync" returns false, in which case, the addin exits the while loop. "WaitForRowsAsync" can also return false up-front (without ever returning true) if a given query or search results in no rows. WaitForRowsAsync is described in more detail within the [KnowledgeGraphCursor WaitForRowsAsync](#knowledgegraphcursor-waitforrowsasync) section.

When a row is ready, MoveNext on the KG row cursor provisions the KG row cursor ".Current" property with _that_ row (same as with a GDB row cursor and its .Current property). The biggest difference with the KG row cursor (as compared to the GDB row cursor) is that _its_ .Current property is actually a value _array_. OpenCypher queries can contain multiple return values - depending on the nature of the query "RETURN" statement. For example, this query "MATCH .... WHERE .... RETURN e1" has one return value whereas this query "MATCH .... WHERE .... RETURN e1, e2, e3" has three ("e1", "e2", and "e3" whatever the given aliases represent). The number of values returned in each "row" of the row array will always match the number of return values specified in the query. Text searches will only return single values per row in the row array even though each individual value, per row, can be either an entity or a relate. For a query, the individual return values can be almost anything. Here are a few examples:

```cs
   //assume e1 is an alias for an entity type
   var qry = @"MATCH ... RETURN e1";
   ...
   var graph_row = kgRowCursor.Current//Current row
   //Only one value in the array - a because the RETURN only specified a single
   //return value "e1"
   var entity_val = graph_row[0] as KnowledgeGraphEntityValue;
   
   //Multiple return values...
   //assume 'e's for entity types and 'e's for relate types
   var qry = @"MATCH ... RETURN e1, r1, e2, r2";
   ...
   var graph_row = kgRowCursor.Current//Current row
   var entity_val = graph_row[0] as KnowledgeGraphEntityValue; //e1
   var relate_val = graph_row[1] as KnowledgeGraphRelateValue; //r1
   var entity_val2 = graph_row[2] as KnowledgeGraphEntityValue; //e2
   var relate_val2 = graph_row[3] as KnowledgeGraphRelateValue; //r2

   //Multiple values consisting of primitives _and_ "types"
    var qry = @"MATCH ... RETURN e1.FULL_NAME, e1.START_DATE, e1.DURATION, e2, r1";
   ...
   var graph_row = kgRowCursor.Current//Current row
   var full_name = (string)graphRow[0];         //e1.FULL_NAME
   var call_date = (DateTimeOffset)graphRow[1]; //e1.START_DATE
   var call_mins = (long)graphRow[2];           //e1.DURATION
   var entity_val2 = graph_row[3] as KnowledgeGraphEntityValue; //e2
   var relate_val1 = graph_row[4] as KnowledgeGraphRelateValue; //r1

  //etc.
```

Entity and relate types, as was briefly discussed in the [KnowledgeGraph Graph Data Model Types](#knowledgegraph-graph-data-model-types) section, store their values as properties - the corollary in the GDB being rows and features storing their values as fields. Properties have a name and a value, the value can be any of the supported esri value types (strings, date and time types, numeric values, shapes, identifiers, and blobs). Accessing the value for a given entity or relate uses the same indexer notation as with a GDB feature or row, namely: `entity["PROPERTY_NAME_HERE"]` followed by the appropriate cast of the value (from "object" which is the default return value type). Assuming an entity type has three string properties "NAME", "PHONE_NUMBER", and "CITY", retrieving the values would be:

```cs
  var person = graphRow[0] as KnowledgeGraphEntityValue;
  var person_name = (string)person_called["NAME"];
  var cell_num = (string)person_called["PHONE_NUMBER"];
  var city = (string)person_called["CITY"];
```

which is identical (with the exception of the row array accessor) to the syntax that would be used to retrieve corresponding field values from a row or feature. More details on return values and how to process values returned in the `KnowledgeGraphRow` are provided in the [KnowledgeGraph Graph Query and Text Search Results](#knowledgegraph-graph-query-and-text-search-results) section.

### KnowledgeGraph SubmitQuery and KnowledgeGraphQueryFilter

To submit a graph query, addins instantiate a knowledge graph query filter of type `KnowledgeGraphQueryFilter` with a `kg_query_filter.QueryText` using an [openCypher](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf) formatted query string. openCypher borrows quite a lot of syntax from SQL and, similar to SQL, is built using clauses. Clauses can use keywords like WHERE and ORDER BY, familiar to users of SQL, and a construct, not found in SQL, called MATCH. MATCH clauses specify which entities, relationships, and properties are to be searched _for_ in the query - (similar to a SQL SELECT). The Neo4j primer on their [Cypher](https://neo4j.com/developer/cypher/intro-cypher/) query language is also an excellent resource for the syntax and usage of graph queries (note: ArcGIS Knowledge graph queries can only retrieve values. Graph query clauses that can update values are not supported.)

ArcGIS has extended the cypher language with its own spatial operators that can be added to graph query expressions. ArcGIS Knowledge supports the following custom spatial operators for use in graph queries:

 * ST_Equals—Returns entities with equal geometries. The syntax is `esri.graph.ST_Equals(geometry1, geometry2)`.
 * ST_Intersects—Returns entities with intersecting geometries. The syntax is `esri.graph.ST_Intersects(geometry1, geometry2)`.
 * ST_Contains—Returns entities whose geometries are contained by the specified geometry. The syntax is `esri.graph.ST_Contains(geometry1, geometry2)`.

ArcGIS Knowledge also provides a `datetime(DATE-TIME-VALUE-HERE)` method that can be combined into a knowledge graph graph query to convert dates and times to coordinated universal time (UTC). Within an ArcGIS knowledge graph date-time values must **_always_** be expressed in coordinated universal time (UTC). As the knowledge graph does not convert dates and times within queries to UTC automatically, the datetime() utility should be used to do the conversion. More information on the `datetime()` utility and spatial operators can be found in [ArcGIS Enterprise Query a knowledge graph](https://enterprise.arcgis.com/en/knowledge/latest/introduction/query-a-knowledge-graph.html). More general information on cypher support for date and time types can be found on the [Cypher Property Graph Query Language](https://github.com/opencypher/openCypher/tree/master#the-cypher-property-graph-query-language) github [here](https://github.com/opencypher/openCypher/blob/master/cip/2.testable/CIP2015-08-06-date-time.adoc#accessing-components-of-temporal-values)

Addins can also specify a `kg_query_filter.ProvenanceBehavior` to determine whether or not provenance entities should be included in the query results **_if_** the knowledge graph contains provenance information. To include provenance in the results, specify `kg_query_filter.ProvenanceBehavior = KnowledgeGraphProvenanceBehavior.Include`. The default is "Exclude". Specifying `KnowledgeGraphProvenanceBehavior.Include` for a query against a knowledge graph that has **no** provenance will result in an empty result set (i.e. `graph_row_cursor.MoveNext()` will return **false**). To check for provenance, use the following routine:

```cs
protected string GetProvenanceEntityTypeName(KnowledgeGraphDataModel kg_dm) {
   //same example as provided above in the data model section...
   var entity_types = kg_dm.GetMetaEntityTypes();
   foreach (var entity_type in entity_types) {
      if (entity_type.Value.GetRole() == KnowledgeGraphNamedObjectTypeRole.Provenance)
        return entity_type.Value.GetName();
   }
   return "";
 }

 protected bool SupportsProvenance(KnowledgeGraph kg) {
   //if there is a provenance entity type then the KnowledgeGraph
   //supports provenance
   return !string.IsNullOrEmpty(GetProvenanceEntityTypeName(kg.GetDataModel()));
 }

 //elsewhere...usage...
 private bool _includeProvenance = ...;

 var kg_qf = new KnowledgeGraphQueryFilter() {
   QueryText = query,
 };
 //do we have provenance that can be included?
 if (_includeProvenance && SupportsProvenance(kg)) {
    //Only use "Include" if the Knowledge graph _has_ provenance
    kg_qf.ProvenanceBehavior = KnowledgeGraphProvenanceBehavior.Include;
 }

```

An output spatial reference for all returned geometries can be specified via `KnowledgeGraphQueryFilter.OutputSpatialReference`. However, this parameter is currently **ignored**. It is added for use in a future release. Currently, geometry values are returned in the spatial reference of the underlying knowledge graph and must be projected to a different spatial reference by the addin code (regardless of the OutputSpatialReference value).

In the following example provenance is specified as being included in the returned values if the knowledge graph (being queried) has provenance. Processing the query follows the same basic pattern outlined in the [KnowledgeGraph Graph Queries and Text Search](#knowledgegraph-graph-queries-and-text-search) overview:

```cs
 //Define a query - select the first 10 entities
 var kg_qf = new KnowledgeGraphQueryFilter() {
   QueryText = "MATCH (n) RETURN n LIMIT 10",
   ProvenanceBehavior = SupportsProvenance(kg) ? 
                   KnowledgeGraphProvenanceBehavior.Include :
                   KnowledgeGraphProvenanceBehavior.Exclude
 };

 //Submit the graph query
 using (var kg_rc = kg.SubmitQuery(kg_qf)) {

   //Do a non-blocking await waiting for rows to be retrieved
   while (await kg_rc.WaitForRowsAsync()) {
     //Rows are available
     while (kg_rc.MoveNext())  {
         //process each row
         using (var graph_row = kg_rc.Current)  {
           int val_count = (int)graph_row.GetCount();
           for (int i = 0; i < val_count; i++) {
              var row_val = graph_row[i];
              //TODO - process value
              //...
           }
        }
     }
   }//keep looping until there are no more rows
 }
```

Note again a couple of key differences in the logic for processing Knowledge Graph query and search results as compared to relational GDB queries:

* The code is loopoing on successive calls to kg_rc.WaitForRowsAsync() (with "await")
* The returned row is an array - note `int val_count = (int)graph_row.GetCount()` and `var row_val = graph_row[i]`.


### KnowledgeGraphQueryFilter Bind Parameters

Bind parameters allow the use of substitution variables within the open cypher query text. Most commonly, a bind parameter is used when the value to be used in the query will be determined "dynamically" when the application is already running, for example, a list of ids or a geometry. Bind parameters are referenced in the query using an arbitrary variable name identified by a "leading" dollar-sign "$", such as $ids, $extent, $list_of_movie_titles, $city_name, and so on. The value, or values, must be assigned to variable before the query is executed and are assigned via the `KnowledgeGraphQueryFilter.BindParameters` dictionary property. Bind parameters are assigned as key/value pairs. The key must match the name of the relevant variable, without the "$", and the value will be the value to be assigned to the bind parameter when the query is executed. If a value represents a collection (eg a list or array of ids, names, dates, etc), then the collection must be converted to a `KnowledgeGraphArrayValue` first or the query will fail. Bind parameters can not be used to substitute any values that will be included in the query plan (eg table or property names). Some examples:

```cs
  //a query is specified with a bind parameter for a "TO BE" list of ids...
  var qry = @"MATCH (p:PhoneNumber) " +
          @" WHERE p.objectid IN $object_ids " +
          @"RETURN p";

  //Create a KG query filter
  var kg_qry_filter = new KnowledgeGraphQueryFilter() {
    QueryText = qry //includes the bind param "$object_ids"
  };

  //The list of ids must be provisioned before the query is executed...
  //perhaps from a selection...
  var sel_set = MapView.Active.SelectFeatures(...);
  var dict = ss.ToDictionary();
  var ids = dict.First(mm => mm.Key.Name == "PhoneNumber").Value;

  //Because the ids use a collection, it must be converted to a KnowledgeGraphArrayValue first
  var kg_oid_array = new KnowledgeGraphArrayValue();
  kg_oid_array.AddRange(oids);

  //Assign the ids to the bind parameter of the KG query filter
  //use the name of the variable for the assignment without the "$"
  kg_qry_filter.BindParameters["object_ids"] = kg_oid_array;

  //submit the query in the usual way
  using (var kgRowCursor = kg.SubmitQuery(kg_qry_filter)) {
   ...

```

Geometry bind parameters can also be used with the Esri custom spatial operators. For example:

```cs
  //a query is specified with a bind parameter for a "TO BE" list of ids
  //and a "TO BE" geometry to be used w/ the intersects operator
  var qry = @"MATCH (p:PhoneNumber) " +
          @"WHERE p.objectid IN $object_ids AND " +
          @"esri.graph.ST_Intersects($sel_geom, p.shape) " +
          @"RETURN p";

  ...

  //The ids are provisioned same as before..
  kg_qry_filter.BindParameters["object_ids"] = kg_oid_array;
  //The geometry is provisioned and must be in the same projection as the kg
  var poly = ... ;
  var sr = kg.GetSpatialReference();
  var proj_poly = GeometryEngine.Instance.Project(poly, sr);
  
  //Create a bind param for the geometry
  kg_qry_filter.BindParameters["sel_geom"] = proj_poly;

  //submit the query in the usual way
  using (var kgRowCursor = kg.SubmitQuery(kg_qry_filter)) {
   ...
  
```

### KnowledgeGraph SubmitSearch and KnowledgeGraphSearchFilter

Text searches can be submitted against a knowledge graph using a `KnowledgeGraphSearchFilter`. Addins specify the `kg_search_filter.SearchText` to be used for the search. All text property values of all entities and/or relates in the graph will be searched. The simplest type of query can consist of a single term or phrase like "book", "Car", or "cats and dogs". More complex search strings can be constructed using boolean operators, fields, wildcards, and so forth incorporating the Apache Lucene - Query Parser syntax. Consult the [Apache Lucene - Query Parser](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html) syntax reference for more information. A `kg_search_filter.SearchTarget` of type `KnowledgeGraphNamedTypeCategory` should be specified to control what will be the target of the search. Entities, relationships, entities and relationships, and provenance can all be specified. The default search target will be `KnowledgeGraphNamedTypeCategory.Entity` if a SearchTarget is not specified. A limit on the number of returned rows can be specified via `kg_search_filter.MaxRowCount`. The default is 100. Use `kg_search_filter.Offset` to skip rows (in the results). The Offset sets the index of the first result to be returned. The Offset can be used in conjunction with the MaxRowCount to return results in "batches".

In this example, a text search is implemented that looks for all entities with a name or property value of "Redlands". Notice that, with the exception of calling "SubmitSearch" (rather than "SubmitQuery"), the workflow for processing a text search is the same as the workflow for processing a graph query:

```cs
 var kg_sf = new KnowledgeGraphSearchFilter() {
    SearchTarget = KnowledgeGraphNamedTypeCategory.Entity,
    SearchText = "Redlands",
    ReturnSearchContext = true,
    MaxRowCount = 10
 };

 //Submit the text search
 using (var kg_rc = kg.SubmitSearch(kg_sf)) {

    //Same workflow for a search as w/ processing a query...
    while (await kg_rc.WaitForRowsAsync()) {
      //Rows are available
      while (kg_rc.MoveNext())  {
         //process each row
         using (var graph_row = kg_rc.Current)  {
           int val_count = (int)graph_row.GetCount();
           for (int i = 0; i < val_count; i++) {
              var row_val = graph_row[i];
              //TODO - process value
              //...
           }
        }
      }
    }//keep looping until there are no more rows
 }

```

### KnowledgeGraphCursor WaitForRowsAsync

Once a query or text search has been submitted, callers perform a non-blocking wait, or "a-wait" via the returned KG row cursor and a `kg_row_cursor.WaitForRowsAsync()` method call. WaitForRowsAsync has a built-in timeout of (approximately) 30 seconds - this is the maximum amount of time it will wait on an open connection to receive a batch of rows from the server and is **not** configurable. Once a batch of rows is retrieved (within the built-in timeout duration), the WaitForRowsAsync Task completes and returns **true**. Clients can then call `kg_row_cursor.MoveNext()` to retrieve and process the returned rows (same as with a relational gdb query). Once the rows have been processed, the caller makes another call to WaitForRowsAsync to retrieve the next batch, and so-on until WaitForRowsAsync returns **false** meaning there are no more rows. WaitForRowsAsync will also return false when a search or query has no results. 

Each call to WaitForRowsAsync resets the 30 second timeout and callers "a-wait" (i.e. do a non-blocking wait for) the next batch of rows. If the full 30 second elapses before any rows are retrieved on the open connection, the connection is closed and no further rows can be retrieved for the given search or query.

Looking back at the general pattern for processing row results for both searches and queries given in preceding examples, we see the outer loop on WaitForRowsAsync until it returns false:

```cs
   //note the "await"
   while (await kg_rc.WaitForRowsAsync()) {//true means we have rows
      //Rows are available
      while (kg_rc.MoveNext())  {
         //process each row
         using (var graph_row = kg_rc.Current)  {
           ...
         }
      }
   }//loop again
   
   //if we are here, WaitForRowsAsync has returned false meaning we are done

```

#### KnowledgeGraphCursor WaitForRowsAsync Cancellation

Even though the default timeout duration is not configurable, clients can build-in their _own_ timeout using the overload of [WaitForRowsAsync](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic18375.html) that takes a [CancellationToken](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-task-and-its-children) constructed with a user defined timeout. When the timeout specified for the CancellationToken has been reached, the current WaitForRowsAsync Task is cancelled and completes immediately and a [TaskCanceledException](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskcanceledexception?view=netframework-4.8) is thrown from WaitForRowsAsync to indicate that the awaited WaitForRowsAsync Task was cancelled (due to the timeout). Note: The cancelled Task will complete _regardless_ of whether the underlying streaming connection is still retrieving rows. A user defined timeout defined within a CancellationToken can not be reset. The only way to reset the timeout is to construct a new CancellationToken. 

In the following example, an addin is specifying a user defined timeout of 20 seconds. If the _total_ row retrieval and processing time exceeds 20 seconds, the CancellationToken will timeout and throw a TaskCanceledException halting the row retrieval regardless of whether the client is still processing rows or not.

```cs
 //assume a knowledge graph row cursor has been returned from a SubmitQuery 
 //or SubmitSearch...

 //auto-cancel after 20 seconds
 var cancel = new CancellationTokenSource(new TimeSpan(0, 0, 20));

 //wrap the WaitForRowsAsync call with a try/catch for a
 //TaskCanceledException
 try {
   //wait for rows. Monitor for TaskCanceledException
   //successive calls to WaitForRowsAsync will _not_ reset a cancellation
   //token timeout if one was specified...
   while (await kg_rc.WaitForRowsAsync(cancel.Token))
   {
     //process retrieved rows...
     while (kg_rc.MoveNext())
     {
       
     }
   }
 }
 catch(TaskCanceledException tce)
 {
   //TODO - we were cancelled! A TaskCanceledException 
   //will be thrown if row retrieval and processing exceeds
   //the specified user-defined timeout (if there was one)
 }
 finally
 {
   //Clean up, etc.
 }

```

Additional information on [WaitForRowsAsync](ProConcepts-Stream-Layers#waitforrowsasync) and [cancellation](ProConcepts-Stream-Layers#cancellation) can be found in the ProConcepts StreamLayers document.

### KnowledgeGraph Graph Query and Text Search Results

Results returned from graph queries and text searches are in the form of "graph values" and/or primitives. The biggest difference when dealing with KG query and search results, as compared to the GDB, is that the returned `KnowledgeGraphRow` is an _array_ value. As open cypher queries can contain multiple (arbitrary) return values **per row**, the returned row must be able to accommodate that. For queries, returned values (per row) can be a mix of primitives (ints, doubles, dates, ids, strings, geometries, etc.) as well as object values (entities, relationships, and paths). Rows returned from searches will only ever contain single values (either entities or relates depending on the specified search target). For example &#40; from the earlier [KnowledgeGraph Graph Queries and Text Search](#knowledgegraph-graph-queries-and-text-search) overview section&#41;:

```cs
   //Multiple values consisting of primitives _and_ "types"
    var qry = @"MATCH ... RETURN e1.FULL_NAME, e1.START_DATE, e1.DURATION, e2, r1";
   ...
   var graph_row = kgRowCursor.Current//Current row
   var full_name = (string)graphRow[0];         //e1.FULL_NAME
   var call_date = (DateTimeOffset)graphRow[1]; //e1.START_DATE
   var call_mins = (long)graphRow[2];           //e1.DURATION
   var entity_val2 = graph_row[3] as KnowledgeGraphEntityValue; //e2
   var relate_val1 = graph_row[4] as KnowledgeGraphRelateValue; //r1

```

Note how each value specified in the RETURN statement of the open cypher query above matches a corresponding "slot" in the returned row array. [Open Cypher](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf) queries have a huge amount of flexibility that they can use to specify what values are to be returned. For example, the return statement `... RETURN [1,2,3,4,5]` returns a list/array of literals and `... RETURN [p, p.name]` returns an array of (presumably) and entity or relate aliased as "p" and "p.name", its name property. Note the use of "[]" -square brackets- in the RETURN statement in both cases indicating an _array_ is to be returned. This leads to another aspect of return values - they can, themselves, also be arrays (same as the KG row). For example, given:

```cs

  var graphQuery = new KnowledgeGraphQueryFilter() {
    QueryText = @"MATCH (p:Person) RETURN [p, p.name, p.age]"
  ...
```

The number of returned values in the row array will be **_1_** (not 3) -  `(int)graphRow.GetCount()` equals "1". Even though the RETURN statement does indeed specify that _three values are to be returned_, it is using "[]" in the return statement to enclose the 3 values meaning that the 3 values will be, themselves, returned within an array (within the row array). The returned array, within the row array, would itself need to be iterated to process the contained values. Thus, returned KG row array values may need to be processed _recursively_ depending on what they are. At the end of this main section, a complete example is given showing one way of recursively processing returned values - specifically the custom utility method called "ProcessKnowledgeGraphRowValue(...)" in the example.

In the below example, the returned array (within the row array) is being processed "directly" or in a loop (not recursively):

```cs
  var graphQuery = new KnowledgeGraphQueryFilter() {
    QueryText = @"MATCH (p:Person) RETURN [p, p.name, p.age]" //values returned within an array
  ...
  //KnowledgeGraphRow contains a single value, an array...
  var kg_array = graphRow[0] as KnowledgeGraphArrayValue;//retrieve the returned array
 
  //Pull the values out of the returned array directly
  var person = kg_array[(ulong)0] as KnowledgeGraphEntityValue;//p
  var name = (string)kg_array[(ulong)1]; //p.name
  var age = (int)kg_array[(ulong)2]; //p.age

  //or use a loop...
  var count = (int)kg_array.GetSize();
  for (int i = 0; i < count; i++) {
    var array_val = kg_array[(ulong)i];
    ...
  }

```

Note: The current row being processed is always available in the KnowledgeGraphCursor's **_current graph row_** `kg_cursor.Current` property.  

Graph queries can also return "paths". Graph queries that take the general form of `MATCH p=(e1)-[]->(e2)` describe a relationship, or "path" "p", between two or more entities (in this case, a "directed" relationship or path between "e1" and "e2" - note the "->" pointing to e2 and the "p=" at the front of the MATCH statement) - the use of "p" as the path variable is completely arbitrary, "foo=" or "bar=" could equally have been used. The series of connected nodes and relationships that result from this type of query form the _path_. Paths are returned as a `KnowledgeGraphPathValue`. KnowledgeGraphPathValues can contain a collection of entities and relationships (depending on how the path was specified in the graph query). Both collections in the path value must be enumerated to evaluate all returned knowledge graph values. Typically, when executing queries via _code_, rather than interactively via the UI, it is more straightforward to specify the individual values to be returned in the RETURN statement as a comma-separated list (same as previous examples) rather than via a path variable (specified in the MATCH clause)

The complete KnowledgeGraphValue data model in the `ArcGIS.Core.Data.Knowledge` namespace is shown below:

![kg_graph_value](https://Esri.github.io/arcgis-pro-sdk/images/Common/kg_graph_value.png "Knowledge graph value")

 * **KnowledgeGraphValue** is the abstract base class for all derived knowledge graph values. Examine `public KnowledgeGraphValueType KnowledgeGraphValueType` to determine the value type and/or check using a cast (to the derived type).
 * **KnowledgeGraphPrimitiveValue** can wrap any (supported) primitive value - text, numeric, data/time, guid, geometry, blob. The primitive value itself can be retrieved via the `public object GetValue()` method. Note: queries and searches return primitive values directly (as ints, longs, strings, doubles, etc.). They do not use `KnowledgeGraphPrimitiveValue`. `KnowledgeGraphPrimitiveValue` is for future use in the API.
 * **KnowledgeGraphPathValue** represents a series of connected entities and relationships usually described by an openCypher query of the form `p=(e1)-[]->(e2), p=(e1)-[]->(e2)<-[]->(e3)` and so on. Entities and relationships connected by a path can be retrieved via the `public KnowledgeGraphEntityValue GetEntity(ulong index)` and `public KnowledgeGraphRelationshipValue GetRelationship(ulong index)` methods respectively.
 * **KnowledgeGraphArrayValue** can contain an array of 0 or more `KnowledgeGraphValue` values and/or primitive values depending on the nature of the query. 
 * **KnowledgeGraphObjectValue** is the base class for any object value in the knowledge graph. An object value stores values as properties (not unlike the fields of a row or feature). Each property consists of a key|value pair. The value can be any `KnowledgeGraphValue` or primitive. The list of property keys can be retrieved via the `public IReadOnlyList<string> GetKeys()` method. Use the keys with the object value indexer `public object this[string key]` to retrieve the corresponding property value. Queries typically return named objects like entities and relationships (_derived_ from `KnowledgeGraphObjectValue`), however, `KnowledgeGraphObjectValue` instances _themselves_ can be returned in queries when the query defines an anonymous type "on-the-fly". For example, the query string `MATCH (b:Beer) RETURN { Xbeer: { Xname: b.name, Xid: b.id } }` defines an anonymous type "XBeer" (based on the entity "Beer") which would be returned as a KnowledgeGraphObjectValue (and not as an entity).
 * **KnowledgeGraphNamedObjectValue** is the base class for named object values and derives from `KnowledgeGraphObjectValue`. Named objects include entities and relationships. In addition to being able to store property values, named objects (can) also have an id (usually a guid) that uniquely identifies them, an object id, and a "type". The "type" describes the type or category for the particular named object value and corresponds to their associated underlying geodatabase table name and corresponding `KnowledgeGraphNamedObjectType` contained in the `KnowledgeGraphDataModel` &#40;refer to the [data model](#knowledgegraph-graph-data-model)) section&#41;
 * **KnowledgeGraphEntityValue** derives from `KnowledgeGraphNamedObjectValue`. All entities, therefore, have values stored as properties, a unique id, can have an object id, and have a (string) type. Entities also have an arbitrary string label retrieved via `public string GetLabel()`. Entities that have a geometry can be accessed as features from a feature class whose name is the same as the `*KnowledgeGraphNamedObjectValue` type string. Entities that do not have a geometry can be accessed as rows from a table (whose name is the same as the `*KnowledgeGraphNamedObjectValue` type string).
 * **KnowledgeGraphRelationshipValue** derives from `KnowledgeGraphNamedObjectValue`, same as entities, meaning that relationships in a graph model can also have properties, a unique id, an object id, and have a (string) type. Relationships too are accessible as features or rows from the knowledge graph datastore depending on whether they have a geometry or not. Relationships contain an origin and destination id identifying the origin and destination entities associated with the relationship. The ids can be retrieved via the `public object GetOriginID()` and `public virtual object GetDestinationID()` methods respectively.

An example of a general pattern for processing any supported value retrieved from the `KnowledgeGraphRow` array is shown below. Note the use of GetCount() and the KnowledgeGraphRow indexer to retrieve all values from the returned row array as well as the use of recursion to handle any "nested" values such as within KnowledgeGraphArrayValues and KnowledgeGraphPathValues (the custom "ProcessKnowledgeGraphRowValue" method is provided further below in this section):

```cs

 KnowledgeGraph kg = .... ;

 var kg_qf = new KnowledgeGraphQueryFilter() {
   QueryText = "....",
   ProvenanceBehavior = SupportsProvenance(kg) ? 
             KnowledgeGraphProvenanceBehavior.Include :
             KnowledgeGraphProvenanceBehavior.Exclude
 };

 //Submit the graph query
 using (var kg_rc = kg.SubmitQuery(kg_qf)) {//Same workflow for SubmitSearch

   //Do a non-blocking await waiting for rows to be retrieved
   while (await kg_rc.WaitForRowsAsync()) {

     //Rows are available
     while (kg_rc.MoveNext())  {
         //process each row
         using (var graph_row = kg_rc.Current) {
           int val_count = (int)graph_row.GetCount();
           for (int i = 0; i < val_count; i++) {
              var row_val = graph_row[i];
              //recursively process...
              ProcessKnowledgeGraphRowValue(0, row_val);//can be a KG Value or primitive
           }
        }
     }
   }//loop for the next batch
 }
 ...
 ...

#region KG Utilities

protected string GetDocumentEntityTypeName(KnowledgeGraphDataModel kg_dm)  {
   var entity_types = kg_dm.GetEntityTypes();
   foreach (var entity_type in entity_types){
     if entity_type.Value.GetRole() == KnowledgeGraphNamedObjectTypeRole.Document)
        return entity_type.Value.GetName();
   }
   return "";//prob a Neo4j user managed KG
 }

 protected string GetProvenanceEntityTypeName(KnowledgeGraphDataModel kg_dm) {
   var entity_types = kg_dm.GetMetaEntityTypes();
   foreach (var entity_type in entity_types) {
      if (entity_type.Value.GetRole() == KnowledgeGraphNamedObjectTypeRole.Provenance)
         return entity_type.Value.GetName();
   }
   return "";//Not all knowledge graphs have Provenance
 }

 protected bool SupportsProvenance(KnowledgeGraph kg) {
   //if there is a provenance entity type then the KnowledgeGraph
   //supports provenance
   return !string.IsNullOrEmpty(GetProvenanceEntityTypeName(kg.GetDataModel()));
}

 protected bool GetEntityIsProvenance(KnowledgeGraphEntityValue entity, 
                                               string provenanceName = "") {
   if (string.IsNullOrEmpty(provenanceName))
      return false;
   return entity.GetTypeName() == provenanceName;
 }

#endregion KG Utilities

#region Read KG Values
//All entities and relationships, including Documents and Provenance
private void PrintGraphNamedObjectValue(int level,
   KnowledgeGraphNamedObjectValue kg_named_obj_val) {
   var spaces = new string(' ', level);
   var indent = $"{spaces}";

   if (kg_named_obj_val is KnowledgeGraphEntityValue kg_entity) {
      var is_doc = false;
      var is_provenance = false;
      if (!string.IsNullOrEmpty(_kg_DocName)) {
         is_doc = GetEntityIsDocument(kg_entity, _kg_DocName);
      }
      if (!string.IsNullOrEmpty(_kg_ProvenanceName)){
         is_provenance = GetEntityIsProvenance(kg_entity, _kg_ProvenanceName);
      }
      System.Diagnostics.Debug.WriteLine($"{indent} IsDocument: {is_doc}");
      System.Diagnostics.Debug.WriteLine($"{indent} IsProvenance: {is_provenance}");

      var label = kg_entity.GetLabel();
      System.Diagnostics.Debug.WriteLine($"{indent} Label: '{label}'");
    }
    else if (kg_named_obj_val is KnowledgeGraphRelationshipValue kg_rel) {
      var has_entity_ids = kg_rel.GetHasRelatedEntityIDs();
      System.Diagnostics.Debug.WriteLine($"{indent} HasRelatedEntityIDs: {has_entity_ids}");
      if (has_entity_ids) {
         var origin_id = kg_rel.GetOriginID();
         var dest_id = kg_rel.GetDestinationID();
         System.Diagnostics.Debug.WriteLine($"{indent} OriginID: {origin_id}");
         System.Diagnostics.Debug.WriteLine($"{indent} DestinationID: {dest_id}");
      }
    }
    var id = kg_named_obj_val.GetID();
    var oid = kg_named_obj_val.GetObjectID();
    var type_name = kg_named_obj_val.GetTypeName();

    System.Diagnostics.Debug.WriteLine($"{indent} ID: {id}");
    System.Diagnostics.Debug.WriteLine($"{indent} ObjectID: {oid}");
    System.Diagnostics.Debug.WriteLine($"{indent} TypeName: '{type_name}'");
 }

 //Base class for named objects (e.g. entities and relationships) _and_ 
 //anonymous objects
 private void ProcessGraphObjectValue(
   int level, KnowledgeGraphObjectValue kg_obj_val, string prefix = "") {

   var spaces = new string(' ', level);
   var indent = $"{spaces}{prefix}";

   switch (kg_obj_val) {
      case KnowledgeGraphEntityValue kg_entity:
         PrintGraphNamedObjectValue(level + 1, kg_entity);
         break;
      case KnowledgeGraphRelationshipValue kg_rel:
         PrintGraphNamedObjectValue(level + 1, kg_rel);
         break;
      default:
         break;
   }

   var keys = kg_obj_val.GetKeys();

   var key_names = new List<string>();
   foreach (var key in keys)
        key_names.Add($"'{key}'");
   var key_string = string.Join(',', key_names.ToArray());
   System.Diagnostics.Debug.WriteLine($"{indent} Keys: {key_string}");

   var count = 0;
   foreach (var key2 in keys) {
       var key_val = kg_obj_val[key2];
       //Recurse to process property key values
       ProcessKnowledgeGraphRowValue(level + 1, key_val, $"({count++})['{key2}'] = ");
   }
 }

 //All graph value types
 private void ProcessGraphValue(
   int level, KnowledgeGraphValue kg_val, string prefix = "") {

   var spaces = new string(' ', level);
   var indent = $"{spaces}{prefix}";

   switch (kg_val) {
      case KnowledgeGraphPrimitiveValue kg_prim:
         //We should not get a KG Primitive Value from a Query or Search
         System.Diagnostics.Debug.WriteLine($"{indent} Primitive:");
         var val = kg_prim.GetValue();
         ProcessKnowledgeGraphRowValue(level + 1, val, " ");//Recurse
         return;
      case KnowledgeGraphArrayValue kg_array:
         System.Diagnostics.Debug.WriteLine($"{indent} Array:");
         var count = (int)kg_array.GetSize();
         for (int i = 0; i < count; i++) {
            var array_val = kg_array[(ulong)i];
            ProcessKnowledgeGraphRowValue(level + 1, array_val, $"[{i}] = ");//Recurse
         }
         System.Diagnostics.Debug.WriteLine("");
         return;
      case KnowledgeGraphPathValue kg_path:
         System.Diagnostics.Debug.WriteLine($"{indent} Path:");
         //Entities:
         var entity_count = (long)kg_path.GetEntityCount();
         System.Diagnostics.Debug.WriteLine($"{indent} Entities - count: {entity_count}:");
         for (long i = 0; i < entity_count; i++) {
            ProcessGraphObjectValue(
                  level + 2, kg_path.GetEntity((ulong)i), $" e[{i}]:");//Recurse
         }

         //Relationships
         var relate_count = (long)kg_path.GetRelationshipCount();
         System.Diagnostics.Debug.WriteLine($"\r\n{indent} Relationships - count: {relate_count}:");
         for (long i = 0; i < relate_count; i++)
         {
            ProcessGraphObjectValue(
                  level + 2, kg_path.GetRelationship((ulong)i), $" r[{i}]:");//Recurse
         }
         return;
      case KnowledgeGraphObjectValue kg_object:
         //Anonymous
         ProcessGraphObjectValue(level, kg_object, " object:");//Recurse
         return;
      default:
         //Should never get here
         var type_string = kg_val.GetType().ToString();
         System.Diagnostics.Debug.WriteLine($"{indent} Unknown: '{type_string}'");
         return;
   }
 }

 //Process all primitives and graph values
 private void ProcessKnowledgeGraphRowValue(
   int level, object value, string prefix = ""){

   var spaces = new string(' ', level + 1);
   var indent = $"{spaces}{prefix}";

   if (null == value) {
       System.Diagnostics.Debug.WriteLine($"{indent} null");
       return;
   }

   switch (value) {
      //Graph values
      case KnowledgeGraphValue kg_val:
         var kg_type = kg_val.KnowledgeGraphValueType.ToString();
         System.Diagnostics.Debug.WriteLine($"{indent} KnowledgeGraphValue: '{kg_type}'");
         ProcessGraphValue(level + 1, kg_val, " ");//Recurse
         return;
      //Primitives
      case System.DBNull dbn:
         System.Diagnostics.Debug.WriteLine($"{indent} DBNull.Value");
         return;
      case string str:
         System.Diagnostics.Debug.WriteLine($"{indent} '{str}' (string)");
         return;
      case long l_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {l_val} (long)");
         return;
      case int i_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {i_val} (int)");
         return;
      case short s_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {s_val} (short)");
         return;
      case double d_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {d_val} (double)");
         return;
      case float f_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {f_val} (float)");
         return;
      case DateTime dt_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {dt_val} (DateTime)");
         return;
      case DateOnly dt_only_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {dt_only_val} (DateOnly)");
         return;
      case TimeOnly tm_only_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {tm_only_val} (TimeOnly)");
         return;
      case DateTimeOffset dt_tm_offset_val:
         System.Diagnostics.Debug.WriteLine($"{indent} {dt_tm_offset_val} (DateTimeOffset)");
         return;
      case System.Guid guid_val:
         var guid_string = guid_val.ToString("B");
         System.Diagnostics.Debug.WriteLine($"{indent} '{guid_string}' (Guid)");
         return;
      case Geometry geom_val:
         var geom_type = geom_val.GeometryType.ToString();
         var is_empty = geom_val.IsEmpty;
         var wkid = geom_val.SpatialReference?.Wkid ?? 0;
         System.Diagnostics.Debug.WriteLine(
            $"{indent} geometry: {geom_type}, empty: {is_empty}, sr_wkid {wkid} (shape)");
         return;
      default:
         //Blob?, others?
         var type_str = value.GetType().ToString();
         System.Diagnostics.Debug.WriteLine($"{indent} Primitive: {type_str}");
         return;
   }
 }

#endregion Read KG Values

```

## KnowledgeGraph Centrality

In ArcGIS Pro KnowledgeGraph, "knowledge graph centrality" refers to the process of using graph analytics on a knowledge graph to identify the most influential or connected entities within the network. The resulting centrality scores provide rankings of the entities depending on their position in the graph and the nature of their relationships with other entities. Centrality scores can be used to identify the most influential person in a social network, the events involved in spreading a disease, the critical infrastructure node in an urban network, and so on. Centrality for a knowledge graph is calculated via the [`knowledgeGraph.ComputeCentrality(...)`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33069.html) extension method.

The centrality scores are computed for the content of a specific knowledge graph identified by the input `CIMKnowledgeGraphSubGraph`. The centrality scores that will be calculated are input as an `ArcGIS.Core.CIM.CentralityMeasure` array of "centrality measures" along with a set of computation "options" specified by the `CIMKnowledgeGraphCentralityConfiguration`. The score for each entity depends on its position in the (sub) graph relative to the other entities and whichever relationships are present. Adding or removing entity content or changing the set of relationships in the sub graph via the `CIMKnowledgeGraphSubGraph` settings will change the scores.

### Centrality Measures

There are 9 different centrality measures available. Each one is represented by an [ArcGIS.Core.CIM.CentralityMeasure](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32751.html) enum value. Measures fall in two broad categories:

 * Degree based measures: Degree, InDegree, OutDegree, PageRank, Eigenvector, and Coreness
 * Shortest Path based* measures: Betweenness, Closeness, and Harmonic

&#42; Relationship cost can also be used by the shortest path based measures via `config.DefaultRelationshipCost` and `config.RelationshipCostProperty`

Degree-based measures are calculated based on the number of relationships in which an entity participates. Whereas, the shortest path based measures are calculated based on the length of the path or cost of the path from an entity to all the other entities in the subgraph. The shortest paths between two entities is the path that contain the fewest edges or "relationships". The least cost path is equivalent to the path whose sum of the costs of the relationships is the least. Cost of a relationship is either equivalent to the `config.DefaultRelationshipCost` (if set) or the value of the `config.RelationshipCostProperty` on a given relate (if a RelationshipCostProperty has been set). When considering edge (or "relationship") weights, the (weighted) shortest paths are those with the lowest total weight sum. More details on the measures follow:

**Degree-based**  
 * **CentralityMeasure.Degree**: Computes the total number of subgraph relationships in which an entity participates
 * **CentralityMeasure.InDegree**: Computes the total number of subgraph relationships that are incoming to the entity - i.e. where an entity is at the destination of a relationship*
 * **CentralityMeasure.OutDegree**: Computes the total number of subgraph relationships that are outgoing from the entity - i.e. where an entity is at the origin of a relationship
 * **CentralityMeasure.Coreness**: Runs a k-core analysis*. The k-Core algorithm finds the largest connected subgraph where every node has at least degree k. It is commonly employed to identify tightly connected groups in a graph for further analysis.
 * **CentralityMeasure.Eigenvector**: Eigenvector centrality quantifies an entity's influence within a graph. An entity's importance is determined by its neighbors—it is both influenced by them and exerts influence on them. The Eigenvector centrality score reflects not only how many connections an entity has, but how important those connections are within the subgraph. In other words, the more connected a given entity is to other highly influential entities, the greater its Eigenvector centrality score. Eigenvector centrality scores are normalized to be between 0 to 1 with 1 being the most influential.
* **CentralityMeasure.PageRank**: The PageRank centrality score is calculated in a similar manner to the Eigenvector score. As with Eigenvector, an entity's score reflects not only how many connections it has, but also how many connections those neighbor entities have within the subgraph. An entity has a higher score when it has many connected entities that in turn have many connections. When relationship direction is accounted for, use the PageRank score instead of the Eigenvector score.

Note: Both Eigenvector and PageRank computations are recursive and, depending on the size and complexity of the subgraph can be quite intensive to compute.  

&#42;The k-Core algorithm treats all relationships as undirected, ignoring their original direction. Coreness, therefore, can only be used with `CentralityRelationshipInterpretation.Undirected` otherwise an exception will be thrown.

**Shortest-path/Least cost**  
 * **CentralityMeasure.Betweenness**: The Betweenness centrality score is calculated based on the shortest path/least cost between an entity and other entities in the graph. It measures the likelihood of an entity being on the shortest paths between any two other entities. This metric effectively identifies "bridge" entities that facilitate connectivity between different parts of a subgraph. Betweenness centrality values range from 0 to 1, with higher scores indicating entities that exert greater influence over the flow and connectivity of the network. For example, in a graph representing a social network, this score can determine how effective a Person entity can be in passing information to all other Person entities in the graph. 
 * **CentralityMeasure.Closeness**: The Closeness centrality score is calculated as the average shortest distance/cost from a given entity to all other reachable entities in the subgraph. Closeness centrality values range from 0 to 1.  For example, in a graph representing a social network, a Person entity with a high Closeness score can communicate more directly to other Person entities in the graph.
* **CentralityMeasure.Harmonic**: Harmonic centrality score is calculated by considering the inverse distance of the shortest path/least cost. Harmonic centrality gives better results when the graph has disjoined subgraphs because there are portions of the graph that cannot be reached. Harmonic centrality values also range from 0 to 1 with higher scores indicating that an entity is closer to other entities in the graph.

### Computation Options

Centrality computation options are specified via the ComputeCentrality [`CIMKnowledgeGraphCentralityConfiguration`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33069.html) parameter. The computation options are as follows:

 * **RelationshipsInterpretation**: Relationships have an inherent direction from the origin entity to the destination entity. Centrality scores can be calculated in a manner that considers the direction of relationships when the direction is relevant to your investigation via this property. RelationshipsInterpretation can be set to one of three [`ArcGIS.Core.CIM.CentralityRelationshipInterpretation`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24219.html) enum values: _Directed_ - meaning relationships are considered directed from origin to destination. _Reversed_, which is the exact opposite - relationships are considered from destination to origin and _Undirected_. _Undirected_ is the default and means direction is not considered.  
 * **DefaultRelationshipCost**: Relationship cost is used to describe the cost of traversing a relationship and is used by Betweenness, Closeness, and Harmonic centrality measures. The default cost is 1.0.
 * **RelationshipCostProperty**: The name of a relationship property that will be used to define the cost of a relationship. If no property is specified, or a property is specified that doesn't exist or has a null value, then the `DefaultRelationshipCost` is used. Negative property values are ignored and replaced by zero.
 * **DefaultRelationshipImportance**: Relationship importance is used to describe the relevance of a relationship and is used by Degree, Eigenvector, and PageRank centrality measures. The default importance is 1.0.
 * **RelationshipImportanceProperty**: The name of a relationship property that will be used to define the importance of a relationship. If no property is specified, or a property is specified that doesn't exist or has a null value, then the `DefaultRelationshipImportance` is used. Negative property values are ignored and replaced by zero.
 * **MultiedgeFactor**: In centrality computations, parallel relationships in the subgraph are reduced to a single edge. The `MultiedgeFactor`, therefore, determines the importance of a single edge (within a set of parallel edges/relationships). If the `MultiedgeFactor` is 0 (default), the importance of the single edge is the average of the parallel relationships. Conversely, if the `MultiedgeFactor` is 1, the importance of the single edge is the sum of the importances of the parallel relationships. For `MultiedgeFactor` values between 0 and 1, the importance of the single edge is linearly interpolated. This setting has no impact on centrality scores when only one relationship exists between two entities.
 * **Normalization**: When centrality scores are calculated, they are calculated for the subgraph as a whole and the raw scores are returned by default. Using the `Normalization` setting, centrality scores can be normalized as a ratio of the maximum score. For example, if `CentralityMeasure.Degree` is computed and the maximum score was 6, it would be given a value of 1.0 and all scores less than 6 would have a corresponding score of less than one (e.g. 5/6, 2/6, 1/6, etc for scores of 5, 2, and 1 respectively). `Normalization` can be set to one of three  [`ArcGIS.Core.CIM.CentralityScoresNormalization`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24221.html) enum values: _None_ (default) - meaning no normalization is done. _Global_ - centrality scores are normalized relative to the scores calculated for all entities and relationships in the subgraph. _ByComponent_ - centrality scores are normalized relative to the entities and relationships that participate within each disjoined subgraph.

### Sub-graph

Centrality computations can be run on the entire knowledge graph or just a sub-set of entities and relationships known as a "subgraph". The subgraph is configured via the [`ArcGIS.Core.CIM.CIMKnowledgeGraphSubGraph`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32691.html) parameter. CIMKnowledgeGraphSubGraph contains two sets of filters - [EntityFilters](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32700.html) and [RelationshipFilters](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic32701.html), both of which can be configured with zero or more `CIMKnowledgeGraphNamedTypeFilter` entries to define the desired entity and relationship filtering for the subgraph. 

The simplest subgraph configuration is a CIMKnowledgeGraphSubGraph with an empty set of entity and relationship filters - meaning the entire knowledge graph will be included in the subgraph - simply: `var kg_subgraph = new CIMKnowledgeGraphSubGraph();`. The entity and relationship filters, when set, can be used to include or exclude entities and relationships by type, by uid, and by a property filter predicate (essentially, an open cypher query expression). Including or excluding specific entity types and relationship types can be accomplished via the derived classes `CIMKnowledgeGraphNamedTypeFilterByInstances` and `CIMKnowledgeGraphNamedTypeFilterByType`. Use `CIMKnowledgeGraphNamedTypeFilterByInstances` to filter entities and relationships via instance ids. Use `CIMKnowledgeGraphNamedTypeFilterByType` to filter entities and relationships by type name and an optional filter predicate to select via individual property values. Either filter type - select by instance ids or select by types can be used to Include or Exclude entity and relationship types. To "include", set the (base class) `CIMKnowledgeGraphNamedTypeFilter.FilterType` property to `KGFilterType.Include`. To "exclude", set the FilterType to `KGFilterType.Exclude`. The default is always "include" if a FilterType is not specified.

The collection of filters must be set on the respective `CIMKnowledgeGraphSubGraph.EntityFilters` or `CIMKnowledgeGraphSubGraph.RelationshipFilters` collections in order to be applied to the subgraph. The following are some filter examples. Additional examples can be found in the [ProSnippets KnowledgeGraph](ProSnippets-KnowledgeGraph#configure-centrality-entity-subgraph-filters). 

For the following examples, assume that a knowledge graph contains entity types "A" and "B" and relationship types "R1" and "R2", then:

Example 1 - include all entities from A and all relationships from R1 in the subgraph
```cs

 //With no filters specified, all entities and all relationships are implicitly included
 //in the subgraph
 var kg_subgraph = new CIMKnowledgeGraphSubGraph();

 //Include all entitles from A
 var kg_filter = new CIMKnowledgeGraphNamedTypeFilterByInstances()
 {
    FilterType = KGFilterType.Include,
    NamedType = "A"
 };
 //To exclude, use KGFilterType.Exclude
 //kg_filter.FilterType = KGFilterType.Exclude;

 //Include all relationships from R1
 var kg_filter_rel = new CIMKnowledgeGraphNamedTypeFilterByInstances()
 {
    FilterType = KGFilterType.Include,
    NamedType = "R1",
 };

 //Create a collection of entity filters
 var entity_filters = new List<CIMKnowledgeGraphNamedTypeFilter>();
 entity_filters.Add(kg_filter);//Add our filter

 //Create a collection of relationship filters
 var rel_filters = new List<CIMKnowledgeGraphNamedTypeFilter>();
 rel_filters.Add(kg_filter_rel);//Add our relationship filter

 //Add the entity and relationship filter(s) to the subgraph
 kg_subgraph.EntityFilters = entity_filters.ToArray();
 kg_subgraph.RelationshipFilters = rel_filters.ToArray();

 //Invoke centrality with the subgraph
 var kg_centrality_results = kg.ComputeCentrality(kg_config, kg_subgraph, measures);
 ...
```

Example 2 - exclude a set of specific entities from A and all relationships from R1 in the subgraph
```cs

 var kg_subgraph = new CIMKnowledgeGraphSubGraph();

 //Exclude a set of specific entities from A
 var kg_filter = new CIMKnowledgeGraphNamedTypeFilterByInstances()
 {
    FilterType = KGFilterType.Exclude,
    NamedType = "A",
    InstancesIDs = list_of_ids.ToArray() //list_of_ids contains desired uids for "A"
                                         //to exclude. note: -if list_of_ids is empty then -no-
                                         //instances of A will be excluded.
 };

 //Exclude all relationships from R1
 var kg_filter_rel = new CIMKnowledgeGraphNamedTypeFilterByInstances()
 {
    FilterType = KGFilterType.Exclude,
    NamedType = "R1",
 };

 //Create a collection of entity filters
 var entity_filters = new List<CIMKnowledgeGraphNamedTypeFilter>();
 entity_filters.Add(kg_filter);//Add our filter

 //Create a collection of relationship filters
 var rel_filters = new List<CIMKnowledgeGraphNamedTypeFilter>();
 rel_filters.Add(kg_filter_rel);//Add our relationship filter

 //Add the entity and relationship filter(s) to the subgraph
 kg_subgraph.EntityFilters = entity_filters.ToArray();
 kg_subgraph.RelationshipFilters = rel_filters.ToArray();

 //Invoke centrality with the subgraph
 var kg_centrality_results = kg.ComputeCentrality(kg_config, kg_subgraph, measures);
 ...
```

Example 3 - include a set of specific entities from A and B using a predicate. Do not specify a relationship filter. By default, therefore, all relationships (from R1 and R2) will be included.

```cs

 var kg_subgraph = new CIMKnowledgeGraphSubGraph();

 //Include a set of specific entities from A using a predicate
 var kg_filter = new CIMKnowledgeGraphNamedTypeFilter()
 {
    FilterType = KGFilterType.Include,
    NamedType = "A",
    PropertyFilterPredicate = "a.Name = 'Foo'" //expression must use a prefix
                                               //can be anything. In this case "a"
 };

 //Include a set of specific entities from B using a predicate
 var kg_filter2 = new CIMKnowledgeGraphNamedTypeFilter()
 {
    FilterType = KGFilterType.Include,
    NamedType = "B",
    PropertyFilterPredicate = "bar.Location = 'Los Angeles'" //expression must use a prefix
                                               //can be anything. In this case "bar"
 };

 //We do not specify a relationship filter so all (relationship) types will be implicitly
 //included...

 //Create a collection of entity filters
 var entity_filters = new List<CIMKnowledgeGraphNamedTypeFilter>();
 entity_filters.Add(kg_filter);//Add our filters
 entity_filters.Add(kg_filter2);

 //Add the entity filter(s) to the subgraph
 kg_subgraph.EntityFilters = entity_filters.ToArray();

 //Invoke centrality with the subgraph
 var kg_centrality_results = kg.ComputeCentrality(kg_config, kg_subgraph, measures);
 ...
```

### Centrality Results

Centrality results are returned as a [`KnowledgeGraphCentralityResults`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33019.html) containing the centrality scores accessible via its `KnowledgeGraphCentralityResults.Scores` property of type [`KnowledgeGraphCentralityScores`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33027.html).

The results contains a lot of diverse information:
 * A list of all of the entity named types for which scores were returned via its `NamedTypes` property
 * An array of all of the entity uids for all of the named types in `NamedTypes` accessible via its `RawUids` property
 * The centrality measure scores themselves via the `KnowledgeGraphCentralityScores` instance on the `Scores` property

Using the results it is possible to get scores collated/organized in many different ways:
 * By named type
 * By entity uid*
 * By measure

*Centrality results are computed on entities, not relationships.
 
Additional sorting strategies can be applied by addins to do their own analysis such as finding maximum and minimum scores, average scores, and so on. The "raw scores" themselves are returned from centrality as a flat array in `KnowledgeGraphCentralityScores.RawScores`. They are organized sequentially by measure, by entity uid. For example, if centrality computes 3 measures for 1000 entities (spread across however many named types) then the raw scores will contain 1000 uids x 3 measures = 3000 scores. The first 1000 scores will be for the 1st measure, the 2nd 1000 for the 2nd measure, and the 3rd 1000 for the 3rd measure. The measure scores are organized in `RawScores` in the same order as the measures in the input `kg.ComputeCentrality(...)` measure array parameter. The measures are also available, in the same order, in the `KnowledgeGraphCentralityScores.CentralityMeasures` array. 

Addins wanting to do their own indexing into the `RawScores` array can use the following formula: `score = ([measure_index * entity_count] + entity_index)` where:
 * score = the desired measure score
 * measure_index = the 0-based index of the measure in the CentralityMeasures array
 * entity_count = total number of entities for which there are scores
 * entity_index = the 0-based index of the given entity uid in the `KnowledgeGraphCentralityResults.RawUids` array

So, for example, find the 2nd measure score for the 5th entity returned from the compute centrality:

 * measure_index = 1 (i.e. `KnowledgeGraphCentralityScores.CentralityMeasures[1]` = the 2nd measure, say "CentralityMeasure.Betweenness")
 * entity_count = 1000 (i.e. `KnowledgeGraphCentralityResults.RawUids.Length` = 1000)
 * entity_index =  4 (i.e. `KnowledgeGraphCentralityResults.RawUids[4]` = the 5th entity uid)

Gives: `score = results.Scores.RawScores[(1 * 1000) + 4)];` (i.e. index 1004).

For the most part, addins may find using the built in KnowledgeGraphCentralityResults and KnowledgeGraphCentralityScores functionality easier than writing their own indexing logic. KnowledgeGraphCentralityScores provides an indexer (`KnowledgeGraphCentralityScores: double[] this[object uid]`) to retrieve all scores for each entity uid. KnowledgeGraphCentralityResults provides a `GetUidsForNamedType(namedType)` method to retrieve all uids per named type. This allows addins to return scores organized by named type, by entity uid.

For example:

```cs
 //Return the array of measure scores for a given entity uid
 var results = kg.ComputeCentrality(kgConfig, kgSubgraph, measures);
 var uid = KnowledgeGraphCentralityResults.RawUids[4]; //Get the uid of the 5th entity
 var measure_scores = results.Scores[uid];

 //Return the measure scores organized by named type then by uid
 var results = kg.ComputeCentrality(kgConfig, kgSubgraph, measures);
 foreach (var named_type in results.NamedTypes) {
   foreach (var uid in results.GetUidsForNamedType(named_type)) {
     var scores = results.Scores[uid];
     for (int m = 0; m < results.Scores.Measures.Length; m++) {
       var measure = results.Scores.Measures[m];
       var score = scores[m];
       var result_string = $"{named_type} uid:{uid.ToString()} has {measure.ToString()} score = {score}";
       ...
```

Consult the KnowledgeGraph ProSnippets for further examples:
 * [Get Max and Min Centrality Result Scores No Sort or LINQ](ProSnippets-KnowledgeGraph#get-max-and-min-centrality-result-scores-no-sort-or-linq)
 * [Get Max and Min Centrality Result Scores with Sort and LINQ](ProSnippets-KnowledgeGraph#get-max-and-min-centrality-result-scores-with-sort-and-linq)
 * [Get Top or Bottom N Centrality Result Scores](ProSnippets-KnowledgeGraph#get-top-or-bottom-n-centrality-result-scores)
 * [Get The NamedType for a Given UID in Result Scores](ProSnippets-KnowledgeGraph#get-the-namedtype-for-a-given-uid-in-result-scores)

## KnowledgeGraph Filtered Find Path or "FFP"

Filtered Find Path, FFP, analyzes the knowledge graph to retrieve all solutions for paths that connect entities within the graph. To run FFP, use the [`kg.RunFilteredFindPaths(kg_ffpConfig)`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33539.html) extension method. FFP can find all paths, just the shortest paths, or just the paths with the lowest cost depending on how the FFP is configured (see below). All paths found (between the respective origin and destination entities) are included in the output [`KnowledgeGraphFilteredFindPathsResults`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33418.html) results. The paths include their cost (whether from shortest path or from lowest cost), origin and destination entities, connecting edges (i.e. relationships), any "intermediate" entities or "waypoints" if such were specified in the input configuration. FFP Results can also be added to a link chart to visualize the computed paths.

### FFP Configuration

There are multiple ways to configure FFP and to apply constraints to the computation via the RunFilteredFindPaths [`CIMFilteredFindPathsConfiguration`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23414.html) input parameter. The FFP `CIMFilteredFindPathsConfiguration` parameter includes the following properties:

* **PathMode**: Controls whether the filtered find paths algorithm searches for shortest paths, for lowest cost paths or for all paths. Use `KGPathMode.Shortest`, `KGPathMode.LowestCost`, or `KGPathMode.All` respectively. Default, if not specified, is `KGPathMode.Shortest`. When computing shortest path, the path length is calculated as the number of relationships in the path. When using lowest cost, the length is calculated as the sum of the costs of the relationships in the path. The default cost of a relationship is 1.0 (same as the count). KGPathMode.All will derive all paths between entities whether shortest, lowest cost, or not (which can be very intensive to compute).
* **DefaultRelationshipCost**: A default relationship cost to use for PathMode = `KGPathMode.LowestCost` (default is 1.0 if not specified).
* **RelationshipCostProperty**: A property name to be used to retrieve the relationship cost for PathMode `KGPathMode.LowestCost`. If the property is not found or the value is null, the cost defaults to `DefaultRelationshipCost`. If the value is negative, the value will be converted to a positive value based on the `NegativeCostBehaviour`.
* **NegativeCostBehaviour**: Configure the negative cost behavior when a cost value is found to be negative. Negative values can be converted to 0, 1, or 2 via the `KGNegativeCostBehaviour` enum. Default is `KGNegativeCostBehaviour.ReplaceByZero`.
* **MinPathLength**: Sets the minimum length of the paths to be included in the results for `KGPathMode.Shortest`. The default is 1.
* **MaxPathLength**: Sets the maximum length of the paths to be included in the results for `KGPathMode.Shortest`. The default is 0 meaning that the length can be unlimited*.
* **MinPathCost**: Sets the minimum cost of the paths to be included in the results for `KGPathMode.LowestCost`. The default is 1.0.
* **MaxPathCost**: Sets the maximum cost of the paths to be included in the results for `KGPathMode.LowestCost`. The default is -1.0 meaning that the cost can be unlimited. A maximum cost is only considered when the value is positive.
* **ClosedPathPolicy**: A closed path is a path whose origin and destination entity are the same. Set the ClosedPathPolicy to specify whether the FFP will forbid, allow, or require closed paths via `KGClosedPathPolicy.Forbid` (default), `KGClosedPathPolicy.Allow`, and `KGClosedPathPolicy.Require` respectively.
* **DefaultTraversalDirectionType**: The traversal direction to consider. Default is `KGTraversalDirectionType.Any`. To consider only relationships from origin to destination use `KGTraversalDirectionType.Forward`. To consider only destination to origin, use `KGTraversalDirectionType.Backward`.
* **TraversalDirections**: Allows the addin to specify specific constraints/conditions for relationship types, and or specific relationship instances. Multiple TraversalDirections can be specified. Traversal directions can be configured using an array of [`CIMKGTraversalDirection`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23719.html) instances. In each `CIMKGTraversalDirection` specify the name of the relationship type and the traversal direction constraint (default is "any"). Add one `CIMKGTraversalDirection` per relationship named type for which you want to specify a traversal direction constraint. The default value for `TraversalDirections` is _null_ meaning there are no traversal direction constraints (other than what is specified in the `DefaultTraversalDirectionType` property).
* **EntityUsage**: EntityUsage specifies how origin and destination entities will be used in the FFP algorithm. The default is `FilteredFindPathsEntityUsage.AnyOriginAnyDestination` meaning that FFP finds the paths with the shortest length/lowest cost for origin and destination entities. Other options include `AnyOriginAllDestinations`, `AllOriginsAnyDestination`, `AllOriginsAllDestinations`, and `EachPair`. All are different variations/combinations of the resulting paths for origin and destination entities.
* **TimeFilter**: If the knowledge graph contains time/event information, FFP results can be constrained via a `CIMKGTimeFilter`. Time filters can ise one of 3 possible constraints: Constraints that are applied to all events of the path via a `CIMKGTimeWindow`; to durative events of the path (i.e. those with a start _and_ a stop time) via a `CIMKGDurativeEventsDurationConstraint`; to all pairs of consecutive events of a given path via a `KGPathTimeFlow` and `CIMKGConsecutiveEventsRestrictions`.
* **OriginEntities**: Configure origin entity filters (see below).
* **DestinationEntities**: Configure destination entity filters (see below).
* **PathFilters**: Configure the FFP to include or exclude specific entities and relationships in the resulting paths (see below).

&#42;The ArcGIS Pro UI sets a default MaxPathLength of 8 to avoid very long searches.

#### FFP Configuration Origin and Destination Entity Filters

FFP filters can be set to constrain the set of origin and destination entities as well as which other entities and relationships can be considered as being part of the computed paths (or not). 

The set of origin and destination entities to be considered in the FFP can be set using the [`CIMFilteredFindPathsEntity`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23459.html) class. The `CIMFilteredFindPathsEntity` filter can specify an entity type via `EntityTypeName`, a specific entity id within the specified type via `ID`, or a predicate expression to identify a set of entities based on one or more (of their) property values via `PropertyFilterPredicate` (similar to the `CIMKnowledgeGraphNamedTypeFilter.PropertyFilterPredicate` used for centrality, discussed above). `CIMFilteredFindPathsEntity` filters are applied to the following CIMFilteredFindPathsConfiguration properties:

* **OriginEntities**: An array of one or more CIMFilteredFindPathsConfiguration to include or exclude a specific set of entity types/and or entities as origin entities for FFP computed paths. The default is null meaning any entities in the graph can be origin entities.
* **DestinationEntities**: An array of one or more CIMFilteredFindPathsConfiguration to include or exclude a specific set of entity types/and or entities as destination entities for FFP computed paths. The default is null meaning any entities in the graph can be destination entities.

Some examples follow:

```cs
 //initialize an FFP config
 var ffp_config = new CIMFilteredFindPathsConfiguration();

 //Limit the set of origin entities to all entities of type POI and Supplier
 var poi_entity = new CIMFilteredFindPathsEntity();
 poi_entity.EntityTypeName = "POI";
 var supp_entity = new CIMFilteredFindPathsEntity();
 supp_entity.EntityTypeName = "Supplier";

 var originEntities = new List<CIMFilteredFindPathsEntity>();
 originEntities.Add(poi_entity);
 originEntities.Add(supp_entity);

 //Apply to the configuration origin entities filter
 ffp_config.OriginEntities = originEntities.ToArray();
```

Destination entities are configured in exactly the same way:

```cs
 //initialize an FFP config
 var ffp_config = new CIMFilteredFindPathsConfiguration();

 //Limit the set of destination entities to all entities of type POI and Supplier
 var poi_entity = new CIMFilteredFindPathsEntity();
 poi_entity.EntityTypeName = "POI";
 var supp_entity = new CIMFilteredFindPathsEntity();
 supp_entity.EntityTypeName = "Supplier";

 var destEntities = new List<CIMFilteredFindPathsEntity>();
 destEntities.Add(poi_entity);
 destEntities.Add(supp_entity);

 //Apply to the configuration destination entities filter
 ffp_config.DestinationEntities = destEntities.ToArray();
```

To set an entity filter on just a specific entity or entities, use the entity UID and the `ID` property. The UID (that is assigned) must be upper-cased and include opening and closing `{` and `}` brackets.

```cs
 //initialize an FFP config
 var ffp_config = new CIMFilteredFindPathsConfiguration();

 //Limit the set of origin entities to just two specific POI entities
 var poi_entity = new CIMFilteredFindPathsEntity();
 poi_entity.EntityTypeName = "POI";
 poi_entity.ID = "{EC2A2D91-B09C-4CF6-93A3-51D6527CF51E}";//upper case guid with "{}"s

 var poi_entity2 = new CIMFilteredFindPathsEntity();
 poi_entity2.EntityTypeName = "POI";
 poi_entity2.ID = "{EC2A2D91-B09C-4CF6-93A3-51D6527CF51E}";//upper case guid with "{}"s
 
 var originEntities = new List<CIMFilteredFindPathsEntity>();
 originEntities.Add(poi_entity);
 originEntities.Add(poi_entity2);

 //Apply to the configuration origin entities filter
 ffp_config.OriginEntities = originEntities.ToArray();

```

Destination entities would be configured in exactly the same way:

```cs
 //assuming that the CIMFilteredFindPathsEntity are configured the same as in the
 //previous example...
 var poi_entity = ...;
 var poi_entity2 = ...;

 //apply them to the DestinationEntities filter to configure the destination entities...
 var destEntities = new List<CIMFilteredFindPathsEntity>();
 destEntities.Add(poi_entity);
 destEntities.Add(poi_entity2);

 ffp_config.DestinationEntities = destEntities.ToArray();

```

Origin and Destination entities can also be constrained using a predicate expression. Note: the CIMFilteredFindPathsEntity's `ID` and `PropertyFilterPredicate` properties are _mutually exclusive_. The ID property takes precedence. Therefore, if both are set, then the predicate filter expression will be ignored. Predicate filter expressions must use a prefix for all property names in the open cypher predicate expression. The prefix itself is arbitrary.

```cs

 //initialize an FFP config
 var ffp_config = new CIMFilteredFindPathsConfiguration();

 //Configure entity filters using a predicate...
 var poi_entity = new CIMFilteredFindPathsEntity();
 poi_entity.EntityTypeName = "POI";
 //prefix can be anything - foo, bar, fred, n, x, etc.
 poi_entity.PropertyFilterPredicate = "n.name = 'Robert Johnston'";
 //note: ID property must be blank or null otherwise the predicate is ignored

 var energy_entity = new CIMFilteredFindPathsEntity();
 energy_entity.EntityTypeName = "EnergySource";
 //prefix can be anything - foo, bar, fred, n, x, s, etc.
 energy_entity.PropertyFilterPredicate = "s.Source_Name = 'natural gas'";

 var entity_filters = new List<CIMFilteredFindPathsEntity>();
 entity_filters.Add(poi_entity);
 entity_filters.Add(energy_entity);

 //Apply filters to the origin entity filters to constrain origin entities and to
 //the destination filters to constrain destination entities
 ffp_config.OriginEntities = entity_filters.ToArray();
 //ffp_config.DestinationEntities = entity_filters.ToArray();

```

Refer to [ProSnippets-KnowledgeGraph KnowledgeGraph FFP](ProSnippets-KnowledgeGraph#knowledgegraph-ffp) for additional examples.

#### FFP Configuration Path Filters

It may be that, when configuring FFP, you need to either traverse or avoid specific entities and/or relationships. This is accomplished via the [`kgConfig.PathFilters`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23440.html) property of type [`CIMFilteredFindPathsPathFilter`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23494.html) class. A specific filter can be configured for an entity or relationship be setting the `path_filter.ItemType` property to either `KGPathFilterItemType.Entity` or `KGPathFilterItemType.Relationship`. The default is `KGPathFilterItemType.Entity` if no ItemType is specified. Which entities to include or exclude can be configured in the same way as with a `CIMFilteredFindPathsEntity` (described above) - namely: by entity or relationship type, by specific entity or relationship uid, or by a range of property values using a predicate expression. The role, or "intent", of the filter is set via the [`path_filter.FilterType`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic23508.html) property and can be one of four values specified via the [`KGPathFilterType`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic24229.html) enum:

 * **KGPathFilterType.IncludeOnly**: When computing paths, FFP can _only consider_ paths that contain included types and/or specific instances (depending on the filter configuration). IncludeOnly is the default if no `path_filter.FilterType` is set.
 * **KGPathFilterType.Exclude**: When computing paths, FFP can _only consider_ paths that do **_not_** contain excluded types and/or specific instances (depending on the filter configuration).
 * **KGPathFilterType.MandatoryWaypoint**: Use this option to specify individual entities only that must be present on all paths. This option cannot be used with a `path_filter.ItemType = KGPathFilterItemType.Relationship`.
 * **KGPathFilterType.OptionalWaypoint**: Use this option to specify entities or relationships where at least one of the optional waypoints must be present on the resulting paths.

A `CIMFilteredFindPathsPathFilter` is being set in the following example:

```cs
 var ffp_config = new CIMFilteredFindPathsConfiguration();

 //set origin entities as needed
 //set destination entities as needed

 //set path filters
 var pathFilters = new List<CIMFilteredFindPathsPathFilter>();

 var path_filter = new CIMFilteredFindPathsPathFilter();
 path_filter.ItemTypeName = "POI";
 path_filter.ItemType = KGPathFilterItemType.Entity;
 //To select specific entities, set the ID property or provide a filter predicate
 //path_filter.ID = "{B1C2D3E4-F5A6-7B8C-9D0E-1F2A3B4C5D6E}";//set a specific id
 //...or...use a predicate
 //path_filter.PropertyFilterPredicate = "n.name = 'Robert Johnston'";

 //Use IncludeOnly to only consider entities of this type in the path
 path_filter.FilterType = KGPathFilterType.IncludeOnly;
 //Use Exclude to ignore paths that contain excluded types
 path_filter.FilterType = KGPathFilterType.Exclude;
 //Use MandatoryWaypoint if you have specific entities/entity types through
 //which all paths must pass through at least one entity of this type
 path_filter.FilterType = KGPathFilterType.MandatoryWaypoint;
 //Use OptionalWaypoint if you have specific entities/entity types through
 //which all paths must pass through at least one entity from any of the
 //optional waypoints
 path_filter.FilterType = KGPathFilterType.OptionalWaypoint;
 //Add the path filter(s) to the collection
 pathFilters.Add(path_filter);
 ffp_config.PathFilters = pathFilters.ToArray();
 ...				
```

### FFP Analysis Operations

Within the Pro Linkchart UI, on the Link Chart tab, are a number of pre-configured FFP analysis operations (within the "Scope" group), each designed to explore different relationships and patterns between entities on the link chart. Each of these pre-canned analysis operations can be configured using the `CIMFilteredFindPathsConfiguration` and are provided below.

![kg_linkchart_ffp_operations](https://Esri.github.io/arcgis-pro-sdk/images/Common/kg_linkchart_ffp_operations.png "Knowledge graph link chart analysis operations")


* Expand and Filtered Expand: Discovers related entities (whether on the link chart or not) to whichever entities are currently selected. Filtered Expand gives you the option of selecting the specific type of relationships you want to use to discover entities [Pro Help - Expand link chart content](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/expand-link-chart-content.html)
* Connect: Discover relationships that _directly_  connect (any) two entities together [Pro Help - Add entities and relationships missing from the link chart - Connect associated entities](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/add-relationships-missing-between-entities-in-the-link-chart.html)
* Find Between: Discover entities that are _directly_ connected to two or more selected entities in the link chart. At least two, and no more than ten, entities must be selected. [Pro Help - Add entities and relationships missing from the link chart - Find entities between entities](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/add-relationships-missing-between-entities-in-the-link-chart.html)

#### Expand and Filtered Expand

First, at least one entity must be selected to expand _from_. Second, to mimic the built-in Expand (or Filtered Expand) operation limit the maximum length of all discovered paths to be **_1_**. Direction is not important so that can stay as `KGTraversalDirectionType.Any`. Entities can be either origin or destination on discovered shortest paths so we leave the entity usage as `FilteredFindPathsEntityUsage.AnyOriginAnyDestination`. As we want to consider all entity types as possible destinations we configure the `ffp_config.DestinationEntities` using all the entity types pulled from the data model rather than from the link chart as the link chart content may currently only be including a subset of the available entity types.

```cs
 internal List<string> GetEntityTypeNames(KnowledgeGraph kg) {
    using (var kg_dm = kg.GetDataModel())
      return kg_dm.GetEntityTypes().Keys.ToList();
 }

internal string FormatID(string id)
{
  id = id.ToUpperInvariant();
  if (!id.StartsWith('{'))
    id = '{' + id;
  if (!id.EndsWith('}'))
    id += '}';
  return id;
}

 var ffp_config = new CIMFilteredFindPathsConfiguration();
 ffp_config.Name = "Expand";

 //Get the ids of the selected features
 var map_sel = linkChart.GetSelection();
 var kg_id_set = map_sel.ToKnowledgeGraphIDSet();

 var dict_uids_by_type = kg_id_set.ToUIDDictionary();
 var all_type_names = kg_id_set.GetEntityRelationshipTypeNames();

 //Configure Origin and Destination Entities
 var originEntities = new List<CIMFilteredFindPathsEntity>();
 var destEntities = new List<CIMFilteredFindPathsEntity>();

 //Add in origins and destinations
 foreach (var entity_type_name in all_type_names.entityTypeNames)
 {
  var uids = dict_uids_by_type[entity_type_name];
  foreach (var uid in uids)//Something has to be selected
  {
    //Add in the selected entities as the origins
    var sel_entity = new CIMFilteredFindPathsEntity();
    sel_entity.EntityTypeName = entity_type_name;
    sel_entity.ID = FormatID(uid.ToString());

    originEntities.Add(sel_entity);
  }
 }

 var kg_layer = linkChart.GetLayersAsFlattenedList()
  .OfType<KnowledgeGraphLayer>().First();

 //Add all entity types in as destination types
 var dest_entities = GetEntityTypeNames(kg_layer.GetDatastore());
 foreach(var dest_entity in dest_entities)
 {
  //Add all entity types in as destination types
  var dest_entity_ffp = new CIMFilteredFindPathsEntity();
  dest_entity_ffp.EntityTypeName = dest_entity;
  destEntities.Add(dest_entity_ffp);
 }

 ffp_config.OriginEntities = originEntities.ToArray();
 ffp_config.DestinationEntities = destEntities.ToArray();

 //Path filters
 ffp_config.PathFilters = [];
 //Traversal
 ffp_config.TraversalDirections = [];

 ffp_config.RelationshipCostProperty = "";
 ffp_config.DefaultRelationshipCost = 1.0;
 ffp_config.DefaultTraversalDirectionType = KGTraversalDirectionType.Any;
 ffp_config.EntityUsage = FilteredFindPathsEntityUsage.AnyOriginAnyDestination;
 ffp_config.PathMode = KGPathMode.Shortest;
 ffp_config.MinPathLength = (int)1;
 ffp_config.MaxPathLength = (int)1;//Max length is also only 1 for expand
 ffp_config.MaxCountPaths = (int)100000;
 ffp_config.ClosedPathPolicy = KGClosedPathPolicy.Forbid;
 ffp_config.TimeFilter = null;

 //TODO- use the config
```

For Filtered Expand, the only difference is that we configure the FFP configuration `ffp_config.PathFilters` property with a path filter added for each relationship type to be included in the search. The selected entities, therefore will only _expanded_ using relationships identified in the `ffp_config.PathFilters`

```cs
 
 var ffp_config = GetTheExpandConfig(linkChart);
 ffp_config.Name = "Filtered Expand";

 var pathFilters = new List<CIMFilteredFindPathsPathFilter>();
 //For filtered expand, identify the relationships to be considered in
 //the FFP analysis.
 var path_filter = new CIMFilteredFindPathsPathFilter();
 path_filter.ItemTypeName = "ObservedIn"; //We are going to consider connections using the "ObservedIn"
                                          //relationship type only.
 path_filter.ItemType = KGPathFilterItemType.Relationship;
 path_filter.FilterType = KGPathFilterType.IncludeOnly;
 pathFilters.Add(path_filter);
 ffp_config.PathFilters = pathFilters.ToArray();

 //TODO use the config
```

#### Connect

Connect is very similar to Expand. We are only interested in _direct_ connections between entities so, same as with Expand, we limit the maximum length of all discovered paths to be **_1_**. Direction is `KGTraversalDirectionType.Any` and entity usage is `FilteredFindPathsEntityUsage.AnyOriginAnyDestination`. However, we do allow entities to be conencted to themselves so the `ffp_config.ClosedPathPolicy` is set to `KGClosedPathPolicy.Allow` to allow cycles. If any entities are selected, we use them to configure the `ffp_config.OriginEntities`, otherwise all entity types are in play. We extract the list of possible entity types from the data model, same as with Expand.

```cs
 internal List<string> GetEntityTypeNames(KnowledgeGraph kg) {
    using (var kg_dm = kg.GetDataModel())
      return kg_dm.GetEntityTypes().Keys.ToList();
 }

internal string FormatID(string id)
{
  id = id.ToUpperInvariant();
  if (!id.StartsWith('{'))
    id = '{' + id;
  if (!id.EndsWith('}'))
    id += '}';
  return id;
}

var ffp_config = new CIMFilteredFindPathsConfiguration();
ffp_config.Name = "Connect";

//Configure Origin and Destination Entities
var originEntities = new List<CIMFilteredFindPathsEntity>();
var destEntities = new List<CIMFilteredFindPathsEntity>();

//Get the ids of the selected features
var map_sel = linkChart.GetSelection();
//Get the KG layer in the link chart
var kg_layer = linkChart.GetLayersAsFlattenedList()
		.OfType<KnowledgeGraphLayer>().First();

Dictionary<string, List<object>> dict_uids = null;
IReadOnlyList<string> entityTypeNames = null;

if (map_sel.Count > 0)
{
  //Get what is selected in the link chart
  var kg_id_set = map_sel.ToKnowledgeGraphIDSet();
  dict_uids = kg_id_set.ToUIDDictionary();
  entityTypeNames = kg_id_set.GetEntityRelationshipTypeNames().entityTypeNames;
  foreach (var entity_type_name in entityTypeNames)
  {
    //Add the selected entities to the list
    var uids = dict_uids[entity_type_name];
    foreach (var uid in uids)
    {
      var sel_entity = new CIMFilteredFindPathsEntity();
      sel_entity.EntityTypeName = entity_type_name;
      sel_entity.ID = FormatID(uid.ToString());
      originEntities.Add(sel_entity);
    }
  }
}

//Get everything currently in the data model for the destinations
var dest_entities = GetEntityTypeNames(kg_layer.GetDatastore());
foreach (var dest_entity in dest_entities)
{
  //Add all entity types in as destination types
  var dest_entity_ffp = new CIMFilteredFindPathsEntity();
  dest_entity_ffp.EntityTypeName = dest_entity;
  destEntities.Add(dest_entity_ffp);
}

//Was anything selected? If not, set origins = destinations
if (map_sel.Count == 0)
  originEntities = destEntities.ToList();

ffp_config.OriginEntities = originEntities.ToArray();
ffp_config.DestinationEntities = destEntities.ToArray();

//Path filters
ffp_config.PathFilters = [];
//Traversal
ffp_config.TraversalDirections = [];

ffp_config.RelationshipCostProperty = "";
ffp_config.DefaultRelationshipCost = 1.0;
ffp_config.DefaultTraversalDirectionType = KGTraversalDirectionType.Any;
ffp_config.EntityUsage = FilteredFindPathsEntityUsage.AnyOriginAnyDestination;
ffp_config.PathMode = KGPathMode.Shortest;
ffp_config.MinPathLength = (int)1;
ffp_config.MaxPathLength = (int)1;//Max length is also only 1 for connect
ffp_config.MaxCountPaths = (int)100000;
ffp_config.ClosedPathPolicy = KGClosedPathPolicy.Allow;//Cycles are allowed
ffp_config.TimeFilter = null;

//TODO - use the config
```

#### Find Between

Find Between is a slightly different analysis pattern in that we are not interested in direct connections. Instead we want to identify any entities that are connected to two or more of the (selected) entities already in the link chart. At least two, and no more than ten, entities must be selected. As we are interested in discovering entities _between_ the selected entities, we limit the `ffp_config.MinPathLength` to **_2_**. `ffp_config.MaxPathLength` remains at the default setting which is _8_. Same as with Connect, we do allow cycles so the `ffp_config.ClosedPathPolicy` is set to `KGClosedPathPolicy.Allow`.

```cs
 internal List<string> GetEntityTypeNames(KnowledgeGraph kg) {
    using (var kg_dm = kg.GetDataModel())
      return kg_dm.GetEntityTypes().Keys.ToList();
 }

internal string FormatID(string id)
{
  id = id.ToUpperInvariant();
  if (!id.StartsWith('{'))
    id = '{' + id;
  if (!id.EndsWith('}'))
    id += '}';
  return id;
}

var ffp_config = new CIMFilteredFindPathsConfiguration();
ffp_config.Name = "Find Between";

//Get the ids of the selected features
var map_sel = linkChart.GetSelection();
var kg_id_set = map_sel.ToKnowledgeGraphIDSet();

var dict_uids_by_type = kg_id_set.ToUIDDictionary();
var all_type_names = kg_id_set.GetEntityRelationshipTypeNames();

//Configure Origin and Destination Entities
var originEntities = new List<CIMFilteredFindPathsEntity>();
var destEntities = new List<CIMFilteredFindPathsEntity>();

//Add in origins and destinations
foreach (var entity_type_name in all_type_names.entityTypeNames)
{
   var uids = dict_uids_by_type[entity_type_name];
   foreach (var uid in uids)//Something has to be selected
   {
     //Add in the selected entities as the origins and destinations
     var sel_entity = new CIMFilteredFindPathsEntity();
     sel_entity.EntityTypeName = entity_type_name;
     sel_entity.ID = FormatID(uid.ToString());

     originEntities.Add(sel_entity);
     destEntities.Add(sel_entity);
   }
}

ffp_config.OriginEntities = originEntities.ToArray();
ffp_config.DestinationEntities = destEntities.ToArray();

//Path filters
ffp_config.PathFilters = [];
//Traversal
ffp_config.TraversalDirections = [];

ffp_config.RelationshipCostProperty = "";
ffp_config.DefaultRelationshipCost = 1.0;
ffp_config.DefaultTraversalDirectionType = KGTraversalDirectionType.Any;
ffp_config.EntityUsage = FilteredFindPathsEntityUsage.AnyOriginAnyDestination;
ffp_config.PathMode = KGPathMode.Shortest;
ffp_config.MinPathLength = (int)2;//At least 2 for between
ffp_config.MaxPathLength = (int)8;
ffp_config.MaxCountPaths = (int)100000;
ffp_config.ClosedPathPolicy = KGClosedPathPolicy.Allow;//Cycles allowed
ffp_config.TimeFilter = null;

 //TODO use the config
```

### FFP Results

Resulting paths are returned from FFP as a `KnowledgeGraphFilteredFindPathsResults`. All paths, just specific paths, and/or the entities and relationships comprising the resulting paths can all be extracted from the KnowledgeGraphFilteredFindPathsResults. KnowledgeGraphFilteredFindPathsResults uses a compact representation, [`ResultPath`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33466.html), for the resulting paths. A result "path" is represented as a sequence of relationship groups. In any given group there may be multiple parallel relationships - i.e. relationships that occur in multiple paths that are between the same two entities. For example, the two paths `(A)-[r1]->(B)-[r2]->(C)` and `(A)-[r1]->(B)-[r3]->(C)` both have the same parallel "component" `(A)-[r1]->(B)`. These two resulting paths would be represented as a single ResultPath containing a collection of two `PathRelationshipGroup` instances. `PathRelationshipGroup[0]` would represent the `(A)-[r1]->(B)` path component while `PathRelationshipGroup[1]` would represent both the `(B)-[r2]->(C)` and the `(B)-[r3]->(C)` components.  

Parallel relationships can always be grouped (within a relationship group) when the parallel relationships can be modelled as a single edge. However, this grouping may not always be possible with more complex constraints, especially time. If a set of relationships were defined as time events, say with a constraint of `timeFilter.KGPathTimeFlow = KGPathTimeFlow.Forward`, then it is possible to have the same set of relationships resulting in a different grouping with and without the time constraint. Without the time constraint all paths might be valid and could be grouped. With the time constraint, some of the same paths could be invalid (because they flow in the wrong direction). The resulting grouping, therefore, would be different (than without the time constraint) resulting in more ResultPaths.

In this following example, consider a set of entities ("nodes") {A,B,C,D,E,F,G}. To simplify the number of possible solutions, let's say that A is defined as the origin and D as the destination within the CIMFilteredFindPathsConfiguration. B and C are defined as mandatory way points while E, F, G are excluded from consideration - all via input CIMFilteredFindPathsPathFilters, also set on the input FFP configuration. FFP discovers the following valid paths between entities A and D:
 
```
(A) -[r1]-> (B) -[r2]-> (C) -[r3]-> (D)
(A) -[r1]-> (B) -[r2]-> (C) -[r6]-> (D)
(A) -[r1]-> (B) -[r5]-> (C) -[r3]-> (D)
(A) -[r1]-> (B) -[r5]-> (C) -[r6]-> (D)
 
(A) -[r4]-> (B) -[r2]-> (C) -[r3]-> (D)
(A) -[r4]-> (B) -[r2]-> (C) -[r6]-> (D)
(A) -[r4]-> (B) -[r5]-> (C) -[r3]-> (D)
(A) -[r4]-> (B) -[r5]-> (C) -[r6]-> (D)
```

So, in this scenario, FFP discovered eight paths total between A and D. Because of the parallel nature of the relationships between the resulting paths, the results can be combined into a _single_ result path with 3 relationship groups:

```cs

 var rel_group1 = resultPath.RelationshipGroups[0];
 rel_group1.FirstEntity - (A) 
 rel_group1.SecondEntity - (B)
 rel_group1.Relationships - { r1, r4 } //i.e. (A) -[r1]-> (B), (A) -[r4]-> (B)
 rel_group1.Relationships[0].SameDirectionAsPath - true //i.e. FirstEntity is origin, SecondEntity is destination
 rel_group1.Relationships[1].SameDirectionAsPath - true //false is the reverse i.e. (A) <-[r1]- (B)
                                                        //so FirstEntity wld be destination and SecondEntity wld
                                                        //be origin
 
 var rel_group2 = resultPath.RelationshipGroups[1];
 rel_group2.FirstEntity - (B)
 rel_group2.SecondEntity - (C)
 rel_group2.Relationships - { r2, r5 } //i.e. (B) -[r2]-> (C), (B) -[r5]-> (C)
 rel_group2.Relationships[0].SameDirectionAsPath - true
 rel_group2.Relationships[1].SameDirectionAsPath - true

 var rel_group3 = resultPath.RelationshipGroups[2];
 rel_group3.FirstEntity - (C)
 rel_group3.SecondEntity - (D)
 rel_group3.Relationships - { r3, r6 } //i.e. (C) -[r3]-> (D), (C) -[r6]-> (D)
 rel_group3.Relationships[0].SameDirectionAsPath - true
 rel_group3.Relationships[1].SameDirectionAsPath - true

```

Paths can also be extracted using some built-in ordering based on the array of `results.PathMetrics`, namely Length, MinCost, and MaxCost. The metrics are calculated based on the input `KGPathMode` setting (All, LowestCost, or Shortest) set in the input `CIMFilteredFindPathsConfiguration`. Minimum and Maximum cost can be different in those cases where a given relationship group contains more than relationship and (some of) those relationships have different costs. The built-in ordering of paths includes sorting by:

 * Increasing maximum cost meaning that the least "max" cost path is first, the largest "max" cost path is last via `results.PathIndicesOrderedByIncreasingMaxPathCost`
 * Increasing minimum cost, same as increasing max cost only ordering is via the path minimum cost via `results.PathIndicesOrderedByIncreasingMinPathCost`
 * Increasing length meaning that the shortest path is first and the longest path is last via `results.PathIndicesOrderedByIncreasingPathLength`

Use the returned array of path indices to "materialize" individual paths using the [`results.MaterializePath(pathIndex)`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33421.html) function.

```cs

 //Retrieve the FFP results
 var results = kg.RunFilteredFindPaths(ffp_config);

 //extract paths by increasing length
 var path_by_len_indices = results.PathIndicesOrderedByIncreasingPathLength;
 foreach (var path_idx in path_by_len_indices) {
   //use the index to materialize each path
   var result_path = (ResultPath)results.MaterializePath(path_idx.index);
 
   StringBuilder sb = new StringBuilder();
   sb.AppendLine(
     $"Path[{path_idx.index}] length: {path.Length}, min: {path.MinCost} max: {path.MaxCost}");
   System.Diagnostics.Debug.WriteLine(sb.ToString());//print out metrics per path
   ...
```

This example shows "re-constructing" the individual paths from the relationship groups in the FFP ResultPaths:

```cs
 var results = kg.RunFilteredFindPaths(ffp_config);
 if (results.CountPaths == 0)
   return;

 //print out paths by increasing length
 StringBuilder sb = new StringBuilder();
 var path_by_len_indices = results.PathIndicesOrderedByIncreasingPathLength;
 sb.AppendLine($"Paths by length: {path_by_len_indices.Length}\r\n");

 foreach (var path_idx in path_by_len_indices)
 {
   var path = (ResultPath)results.MaterializePath(path_idx.index);
   if (path.RelationshipGroups.Count > 2)//Change this as needed - currently restricting output
   {                                     //to just those paths with more than two relationships
      //"PrintAsString(...)" is a custom method...
      var path_by_len_str = path.PrintAsString(path_idx.index);
      System.Diagnostics.Debug.WriteLine(path_by_len_str);
   }
 }

```

The custom extension method `PrintAsString(pathIndex)` (and supporting helper methods) is defined as follows:

```cs
public static class PrintResultPathHelper
{

   public static string PrintAsString(this ResultPath resultPath, long index = 0)
   {
      var final_paths = new List<BuildPathAsString>();
      StringBuilder sb = new StringBuilder();
      sb.AppendLine(
      $"ResultPath[{index}] len: {resultPath.Length}, min: {resultPath.MinCost} max: {resultPath.MaxCost}");

      foreach (var rel_group in resultPath.RelationshipGroups)
      {
         var first_group = final_paths.Count == 0;
         var paths_temp = new List<BuildPathAsString>();

         foreach (var relation in rel_group.Relationships)
         {
            //This is the first group so start the new paths
            if (first_group)
            {
               var new_path = new BuildPathAsString();
               new_path.Append(rel_group.FirstEntity, rel_group.SecondEntity, relation);
               paths_temp.Add(new_path);
            }
            else //Append the relation to each of the existing paths
            {
               foreach (var path in final_paths)
               {
                  var new_path = new BuildPathAsString(path);
                  new_path.Append(rel_group.FirstEntity, rel_group.SecondEntity, relation);
                  paths_temp.Add(new_path);
               }
            }
         }
         final_paths.Clear();
         final_paths.AddRange(paths_temp);//Collect the paths we are building
      }
      //Print them out
      int p = 0;
      foreach(var path in final_paths)
         sb.AppendLine($" Path[{p++}]" + path.PathString);
   
      return sb.ToString();
   }
}

public class BuildPathAsString
{
   public string PathString { get; private set; }

   public BuildPathAsString()
   {
      PathString = "";
   }

   public BuildPathAsString(BuildPathAsString copy)
   {
      PathString = copy.PathString;
   }

   public void Append(Entity first, Entity second, PathRelationship path_relation)
   {

      var A = $"({first.TypeName}:{FFPUtils.FormatID(first.Uid.ToString())})";
      var B = $"({second.TypeName}:{FFPUtils.FormatID(second.Uid.ToString())})";

      if (string.IsNullOrEmpty(PathString))
         PathString = A;

      var rel = path_relation.Relationship;
      var rel_uid = FFPUtils.FormatID(rel.Uid.ToString());
      var rel_string = $"[{rel.TypeName}:{rel_uid}]";

      if (path_relation.SameDirectionAsPath)
         rel_string = $"-{rel_string}->{B}";
      else
         rel_string = $"<-{rel_string}-{B}";

      PathString += rel_string;
   }
}

public static class FFPUtils
{
   public static string FormatID(string id)
   {
      id = id.ToUpperInvariant();
      if (!id.StartsWith('{'))
         id = '{' + id;
      if (!id.EndsWith('}'))
         id += '}';
      return id;
   }
}

```

This gives output similar to the following (where `->` and `<-` indicates the direction of the relationships):

```cs

ResultPath[0] len: 3, min: 3 max: 3
 Path[0](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})-[near_facility:{DF592F5C-4C84-4D98-A88B-89E4E9DA1EBE}]->
    (Supplier:{F6477421-C6D9-4A6A-B545-3A2D0BD3E3B8})<-[raw_supplies:{4AB26ED0-5CD4-4156-B29B-A8982B5EBEC6}]-(Supplier:{FB77BF38-12C0-472C-B16F-9E110B4DA01C})-[raw_supplies:{3E9F1EAF-FFE7-4865-9F01-5DBB94AE5E1A}]->(Supplier:{8E6C060A-8A94-4EE4-8700-AB43DC2660A4})

ResultPath[1] len: 3, min: 3 max: 3
 Path[0](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})-[near_facility:{DF592F5C-4C84-4D98-A88B-89E4E9DA1EBE}]->
    (Supplier:{F6477421-C6D9-4A6A-B545-3A2D0BD3E3B8})<-[raw_supplies:{2E4F8761-176E-456C-986E-9188DC871BF0}]-(Supplier:{CD8D0EF9-F885-43B4-9814-D07696EE76D6})-[raw_supplies:{CCAC6E6A-029F-4E07-8B37-59FB337A6656}]->(Supplier:{C87BC42A-8748-4026-9D2D-403E475BB9F0})

ResultPath[2] len: 3, min: 3 max: 3
 Path[0](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})-[near_facility:{DF592F5C-4C84-4D98-A88B-89E4E9DA1EBE}]->
    (Supplier:{F6477421-C6D9-4A6A-B545-3A2D0BD3E3B8})-[supplies:{025D4949-A2D0-4AE2-A03C-213181408326}]->
      (Supplier:{B9153BFE-3519-4137-AEAB-62356AF4A20E})<-[supplies:{2C439815-7FA0-43AA-9846-30C161A830A7}]-(Supplier:{ADB367BE-0EE2-4B80-8EBF-4804B0CFA35B})
 Path[1](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})-[near_facility:{DF592F5C-4C84-4D98-A88B-89E4E9DA1EBE}]->
    (Supplier:{F6477421-C6D9-4A6A-B545-3A2D0BD3E3B8})-[supplies:{25A90345-7582-4E6B-A132-DC66ED8EA3A8}]->
       (Supplier:{B9153BFE-3519-4137-AEAB-62356AF4A20E})<-[supplies:{2C439815-7FA0-43AA-9846-30C161A830A7}]-(Supplier:{ADB367BE-0EE2-4B80-8EBF-4804B0CFA35B})
 Path[2](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})-[near_facility:{DF592F5C-4C84-4D98-A88B-89E4E9DA1EBE}]->...
 ...
ResultPath[3] len: 3, min: 3 max: 3
 Path[0](POI:{0570B483-E4D9-437E-BE3E-82D207A768FF})...
 ...
ResultPath[4] len: 3, min: 3 max: 3
 ...

```

#### Adding FFP Results to a Link Chart

Similar to the operation of the [Filtered Find Paths](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/add-relationships-missing-between-entities-in-the-link-chart.html) dockpane in the UI, addins may also want to add the FFP results to a link chart. For this purpose, `KnowledgeGraphFilteredFindPathsResults` provides the `results.ExtractPathsEntitiesAndRelationships(filterPathIndices)` method which returns the path results as a [`PathsEntitiesAndRelationships`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33443.html) instance. The returned 
PathsEntitiesAndRelationship contains information for all of the entity and relationship type names and uids used by the input paths (identified by the input sorted list of path index ids passed to ExtractPathsEntitiesAndRelationships(...). Note: passing in null or an empty list for `filterPathIndices` is equivalent for asking for all PathsEntitiesAndRelationship information for all paths in the FFP results.
 
PathsEntitiesAndRelationship support conversion to a knowledge graph id set, via its [`ToKnowledgeGraphIDSet(resultContent)`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33445.html), for all origin and destination entities, including path origin entities (which can be used to configure link chart root nodes when using the hierarchical layout algorithms). Addins can specify the content of the returned id set via the input [`KGResultContentFromFFP`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33462.html) parameter. The returned knowledge graph id sets from PathsEntitiesAndRelationship can be converted to knowledge graph _layer_ id sets via [`KnowledgeGraphLayerIDSet.FromKnowledgeGraphIDSet(kgIdSet)`](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33815.html). Knowledge graph layer ids sets can then be used with `MapFactory.Instance.CreateLinkChart("KG Link Chart", kg, kgLayerIdSet)` to create a new link chart and with `map.AppendToLinkChart(kgLayerIdSet)` to append the relevant content to an existing one.

Consult the [Create Link Chart from FFP Results](ProSnippets-KnowledgeGraph#create-link-chart-from-ffp-results) and [Append to Link Chart from FFP Results](ProSnippets-KnowledgeGraph#append-to-link-chart-from-ffp-results) snippets for examples.

## KnowledgeGraph Editing

To create and update knowledge graph data use the same `EditOperation`&#42; patterns in conjunction with datasets or map members as with any other geodatabase data. The application context can be a map, an investigation, or a link chart. Map members, including feature layers and standalone tables that represent knowledge graph entity and relationship data (added to a map or link chart), as well as datasets including feature classes and tables, that also represent knowledge graph entity and relationship data (retrieved from the knowledge graph datastore), can be used as inputs to edit operations. The named object types (i.e. the data model constructs used by the graph) namely `KnowledgeGraphEntityType` and `KnowledgeGraphRelationshipType` cannot be used with edit operation (or the attribute inspector).

&#42;`ArcGIS.Desktop.Editing.Attributes.Inspector` can also be used.

### Create an Entity or Relationship Row

If the context is a map or a link chart, you can use the relevant map members as input to the edit operation, otherwise if there are no KnowledgeGraph map members within the table of contents (which could be the case in a map) or the context is an investigation, retrieve the datasets to be edited from the (relevant) KnowledgeGraph data source. A create edit operation can be configured in the usual way. When creating a relationship record, the two global ids of the source and destination entities must be provided as attributes for the new relationship row. The knowledge graph class `KnowledgeGraphPropertyInfo` and its `kg_prop_info.OriginIDPropertyName` and `kg_prop_info.DestinationIDPropertyName` properties can be used to avoid hardcoding of a relationship's origin and destination id property names. Examples follow.

```cs
 //Create a new entity record
 await QueuedTask.Run(() => {
    
    //Instantiate an operation for the Create
    var edit_op = new EditOperation() { .... };
    
    //Get a reference to the KnowledgeGraph
    using(var kg = ... ) {

      //Open the feature class or Table to be edited  -in this case the entity
      //type "Organization"
      var org_fc = kg.OpenDataset<FeatureClass>("Organization");

      //Alternatively, use the feature layer for 'Organization' if your context is a map
      //Get the parent KnowledgeGraphLayer - "mv" is the current MapView
      var kg_layer = mv.Map.GetLayersAsFlattenedList()?
              .OfType<ArcGIS.Desktop.Mapping.KnowledgeGraphLayer>().First();
      //From the KG Layer get the relevant child feature layer
      var org_fl = kg_layer.GetLayersAsFlattenedList().OfType<FeatureLayer>()
                .First(child_layer => child_layer.Name == "Organization");

      //Define attributes
      var attribs = new Dictionary<string, object>();
      attribs["Name"] = "Acme Ltd.";
      attribs["Description"] = "Specializes in household items";
      attribs["SHAPE"] = org_location;// org_location is a geometry - usually a MapPoint

      edit_op.Create(org_fc, attribs);//Configure the edit op create
      //....or use the feature layer/stand alone table if preferred and available
      //edit_op.Create(org_fl, attribs);
      ...
      if (edit_op.Execute()) {
        //TODO - operation succeeded
      }
    }
 });

```

```cs
 //Create a new relationship record
 //The primary difference is that we need the global ids of the entities that
 //are to be related...
 var src_global_id = src_entity_row.GetGlobalID();
 var dest_global_id = dest_entity_row.GetGlobalID();

 //Use the KnowledgeGraphPropertyInfo to get the names of the id fields for the relate
 var kg_prop_info = kg.GetPropertyNameInfo();
 
 //assign attributes
 var attribs = new Dictionary<string, object>();
 attribs[kg_prop_info.OriginIDPropertyName] = src_global_id;//required
 attribs[kg_prop_info.DestinationIDPropertyName] = dest_global_id;//required

 //Add any extra attribute information for the relation as needed
 attribs["Foo"] = "Bar";
 
 //Add a create for the relationship to the operation
 edit_op.Create(emp_tbl, attribs);

 ...
 if (edit_op.Execute()) {
   //TODO - operation succeeded
 }
 ...
```

### Create Entity Rows Together With a New Relationship Row

This is a common scenario in knowledge graph editing where the user wants to create two or more entities and a relationship/relationships to relate them together within a single operation. The challenge here being that the entities must be created _before_ they can be related. There are two ways:

 * Use a chained edit operation (similar to the workflow for creating a row/feature with an associated attachment)
 * Use a `ArcGIS.Desktop.Editing.KnowledgeGraphRelationshipDescription` class (modeled after associations used in utility network feature creation workflows) to create the relationship row(s).

**Chained Edit Operation**  
When using a chained edit operation, two or more edit operations are involved. The first edit operation creates the entity records and a second edit operation (or more) is created that is "chained" to the first operation to create the relationship row(s). Any edit operations that are chained will end up as a single undo/redo item on the application undo stack. Therefore, when the original edit is undone, all chained edits are undone along with it. Ditto for a redo. 

When each "Create" operation is invoked, the addin code _must_ hold on to the returned `RowToken`. Each rowtoken returned from a "Create" operation call will act as a "placeholder" for the entity "to be" created. A second edit operation to create the relationship rows is chained to the first edit operation by executing a special method call called `editOperation.CreateChainedOperation()` _on the **first**_ edit operation. CreateChainedOperation is called _after_ the first edit operation has executed successfully and will "chain" the subsequent operation to the first (one). 

When `editOperation.Execute()` is called on the first edit operation, the rowtoken oids and global ids (for the new entities) are all provisioned (assuming the first "execute" succeeeded) and can be safely referenced in the addin code. The second "chained" operation uses the global id values from the associated rowtokens to create the relevant relationship rows. The second operation is executed by using a standard "editOperation.Execute()" call. The general pattern looks like this:

```cs
  //hold on to the rowtokens returned when calling editOperation.Create
  //Assume 3 "source" entities are being related to a 4th "destination: entity
  //Perhaps "persons" related to an "organization" via an "IsEmployee" relationship
  var rowToken1 = edit_op.Create(src_entity_fl_or_fc1, attribs);//person1
  var rowToken2 = edit_op.Create(src_entity_fl_or_fc1, attribs2);//person2
  var rowToken3 = edit_op.Create(src_entity_fl_or_fc1, attribs3);//person3
  var rowToken4 = edit_op.Create(dest_entity_fl_or_fc1, attribs4);//org1

  //Note: referring to a rowtoken oid or global id before "Execute" has been 
  //called will return null...
  var oid = rowToken1.ObjectID; //null
  var gid = rowToken1.GlobalID; //null

  //Create the entities
  if (edit_op.Execute()) {//Call execute on the edit operation

     //The entities were created successfully
     //Create the relevant relationship records using a chained edit operation
     //allowing the entity and relationship creates to be undone together

     var chained_edit_op = edit_op.CreateChainedOperation();//Chain a 2nd operation to the 1st
     ...
     //Create the relationship features using the relevant Global IDs from the row tokens
     //provisioned by the first edit operation .Execute call.
     var kg_prop_info = kg.GetPropertyNameInfo();
     ...
     attribs_rel1[kg_prop_info.OriginIDPropertyName] = rowtoken1.GlobalID;//person1
     attribs_rel2[kg_prop_info.OriginIDPropertyName] = rowtoken2.GlobalID;//person2
     attribs_rel3[kg_prop_info.OriginIDPropertyName] = rowtoken3.GlobalID;//person3
     
     attribs_rel1[kg_prop_info.DestinationIDPropertyName] = rowtoken4.GlobalID;//org1
     attribs_rel2[kg_prop_info.DestinationIDPropertyName] = rowtoken4.GlobalID;//org1
     attribs_rel3[kg_prop_info.DestinationIDPropertyName] = rowtoken4.GlobalID;//org1

     //Configure creates for the relationship rows w/ the chained edit op
     chained_edit_op.Create(rel_dataset, attribs_rel1);
     chained_edit_op.Create(rel_dataset, attribs_rel2);
     chained_edit_op.Create(rel_dataset, attribs_rel3);

     //Create the relationship rows
     chained_edit_op.Execute();
```

More information about chaining edits and row tokens can be found here [ProConcepts-Editing Chaining Edit Operations](ProConcepts-Editing#chaining-edit-operations) and [ProConcepts-Editing RowTokens](ProConcepts-Editing#rowtokens).

**KnowledgeGraphRelationshipDescription**  
The edit operation also provides a Create overload that consumes a [KnowledgeGraphRelationshipDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic29935.html). A `KnowledgeGraphRelationshipDescription` instance can be used in lieu of using a second "chained" edit operation. Instead of chaining, the KnowledgeGraphRelationshipDescription instance acts as the placeholder for the "To Be" relate allowing relationship rows to be defined _before_ the entities that are being related have been created. The entities and relationships, therefore, all get created together as part of a single edit operation `.Execute` call.

The addin instantiates an edit operation in the usual way and, as before with the chained edit operation pattern, invokes `.Create` on the edit operation for each of the entities to be created holding on to the returned row tokens. Next, the addin instantiates a `KnowledgeGraphRelationshipDescription` objecg for each relationship row that is also to be created. In order to use the entity row tokens to specify the relationships (note the entity row token global ids are still null since an Execute has yet to occur), the addin code wraps the tokens in a `RowHandle`. The `RowHandle` acts as a placeholder for the "To Be" created entity rows, using the rowtokens, in much the same way as the rowtoken oid and global id acts as a placeholder for the "To Be" created entity id values. The RowHandles are used to instantiate a `KnowledgeGraphRelationshipDescription` which is passed to the relevant edit operation `.Create` overload. When execute is called, the entities are created. The RowHandles are provisioned with the newly created entity and relationship rows, defined by the `KnowledgeGraphRelationshipDescription` instances. The general pattern looks like this:

```cs
  //Same as when we are "chaining", hold on to the rowtokens returned when calling 
  //editOperation.Create
  //Assume 3 "source" entities are being related to a 4th "destination: entity
  //Perhaps "persons" related to an "organization" via an "IsEmployee" relationship
  var rowToken1 = edit_op.Create(src_entity_fl_or_fc1, attribs);//person1
  var rowToken2 = edit_op.Create(src_entity_fl_or_fc1, attribs2);//person2
  var rowToken3 = edit_op.Create(src_entity_fl_or_fc1, attribs3);//person3
  var rowToken4 = edit_op.Create(dest_entity_fl_or_fc1, attribs4);//org1

  //Note: referring to a rowtoken oid or global id before "Execute" has been 
  //called will return null...
  var oid = rowToken1.ObjectID; //null
  var gid = rowToken1.GlobalID; //null

  //Define the relevant relationship features using a KnowledgeGraphRelationshipDescription.
  //Provision the KnowledgeGraphRelationshipDescription using RowHandles created w/ the
  //returned rowtokens from the preceding edit_op.Create calls
  var rel_desc1 = new KnowledgeGraphRelationshipDescription(
                       new RowHandle(rowtoken1), new RowHandle(rowtoken4), attribs_rel1);
  var rel_desc2 = new KnowledgeGraphRelationshipDescription(
                       new RowHandle(rowtoken2), new RowHandle(rowtoken4), attribs_rel2);
  var rel_desc3 = new KnowledgeGraphRelationshipDescription(
                       new RowHandle(rowtoken3), new RowHandle(rowtoken4), attribs_rel3);
  
  //Add the relate descriptions to the _same_ edit operation being used to create the
  //entities...
  edit_op.Create(rel_dataset, rel_desc1);
  edit_op.Create(rel_dataset, rel_desc2);
  edit_op.Create(rel_dataset, rel_desc3);

  //Call execute to create all the entities and relationship rows _together_
  edit_op.Execute();

```

In the situations where the rowToken of the relationship record is required (perhaps you need to add provenance records for this relationship row), use one of the [CreateEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33532.html) overloaded method on the `EditOperation` class that consumes a `KnowledgeGraphRelationshipDescription` and returns a RowToken. 


### Create a Document Row

Creating a document follows the same process as [Create an Entity or Relationship Row](#create-an-entity-or-relationship-row). An entity must exist (to which the document is related) and "Enable documents" must be [configured on the knowledge graph](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/configure-a-knowledge-graph.html). 

Documents are stored in a special entity, typically called "Documents", and are related to the "owning" entity via a "HasDocument" relationship. The origin id for the relationship will be the global id of the entity and the destination id will be the global id of the document (being related to the entity). Same as with adding other entities or relationship rows, either the datasets or relevant map members can be used with the edit operation. 

The document entity type uses a set of default fields for the name, title, extension, type of document, and so forth but the names (of the default fields) can be customized by the user. When creating a document row, addins should provide, as a minimum, values for the `name`, `url`, and `contentType` fields. The [Pro help documentation](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/configure-a-knowledge-graph.html) provides the following descriptions for the document entity type fields:

 * **name**: The file name of the document.
 * **text**: Any text in a document is extracted and stored in this property.
 * **url**: The location of the document. The value can be a URL or file path.
 * **contentType**: The type of data stored as a Multipurpose Internet Mail Extensions (MIME) type.
 * **title**: A document title.
 * **fileExtension**: A file extension is recorded when the referenced document is a file (as opposed to a stream).
 * **keywords**: Specify any keywords to help search for the document.
 * **metadata**: Specify any relevant metadata that describes the document.

Documents may also have a Shape field which would store the document location, if there is one. 

To avoid having to hard-code the names of the Document fields, addins can use the knowledge graph `KnowledgeGraphPropertyInfo.DocumentPropertyInfo` (retrieved via a `KnowledgeGraph.GetPropertyNameInfo()` call). This returns a [DocumentPropertyInfo](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31783.html) class (available at ArcGIS Pro 3.5+). 

There are two ways to create a Document record. 

 * Use the standard EditOperation.Create method with a dictionary of attributes 
 * Use a `ArcGIS.Desktop.Editing.KnowledgeGraphDocumentDescription` class and a new EditOperation.Create overload (available at ArcGIS Pro 3.5+). 

Creating the HasDocument relationship can be achieved in two ways:

 * Use a chained edit operation 
 * Use a `ArcGIS.Desktop.Editing.KnowledgeGraphRelationshipDescription` class to create the relationship row(s).

The first example shows how to create the Document and HasDocument rows using a dictionary of attributes and a chained edit operation. 

```cs
 await QueuedTask.Run(() => {
   using (var kg = ...) {

     var edit_op = new EditOperation() {
       Name = "Create Document Example",
       SelectNewFeatures = true
     };

     //Could also use map members if the app context is a map...
     var doc_tbl = kg.OpenDataset<Table>("Document");//Can also be a feature class
     var doc_rel_tbl = kg.OpenDataset<Table>("HasDocument");

     var related_entity_global_id = .... ;//Gid of the entity who/which "has" the document
     
     //Set document entity properties
     var attribs = new Dictionary<string, object>();

     //These should always be provided
     attribs["name"] = System.IO.Path.GetFileName(url);
     attribs["url"] = @"E:\Temp\HelloWorld.txt";
     attribs["contentType"] = @"text/plain";
     //Add geometry if relevant
     //attribs["Shape"] = doc_location;

     //optional
     attribs["title"] = System.IO.Path.GetFileNameWithoutExtension(url);//Arbitrary
     attribs["fileExtension"] = System.IO.Path.GetExtension(url);
     attribs["text"] = System.IO.File.ReadAllText(url);
     attribs["keywords"] = @"text,file,example";//Arbitrary
     attribs["metadata"] = "";

     //Specify any additional custom attributes added to the document
     //entity schema by the user....
     //attribs["custom_attrib"] = "Foo";
     //attribs["custom_attrib2"] = "Bar";

     //Create the document row/feature
     var rowtoken = edit_op.Create(doc_tbl, attribs);
     if (edit_op.Execute())
     {
       //Create the relationship row using a chained edit operation
       attribs.Clear();
       //Chain the relationship create to the entity create edit operation
       var edit_op_rel = edit_op.CreateChainedOperation();

       //we need the names of the origin and destination relation properties
       var kg_prop_info = kg.GetPropertyNameInfo();
       //Specify the origin entity (i.e. the document 'owner') and
       //the document being related to (i.e. the document 'itself')
       attribs[kg_prop_info.OriginIDPropertyName] = origin_org_id;//entity
       attribs[kg_prop_info.DestinationIDPropertyName] = rowtoken.GlobalID;//document

       //Specify any custom attributes added to the has document
       //schema by the user....
       //attribs["custom_attrib"] = "Foo";
       //attribs["custom_attrib2"] = "Bar";

       //Create the relationship row
       edit_op_rel.Create(doc_rel_tbl, attribs);
       edit_op_rel.Execute();
       
```

**KnowledgeGraphDocumentDescription**  
A [KnowledgeGraphDocumentDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31847.html) can be used to simplify adding a document entity. In the most simple scenario, specify the path of the document to the `KnowledgeGraphDocumentDescription` constructor and use with an `EditOperation.Create` overload that consumes it. 

```cs
  var url = @"E:\Data\Temp\HelloWorld.txt";

  // create the KnowledgeGraphDocumentDescription
  var kgDocDesc = new KnowledgeGraphDocumentDescription(url);

  var rowToken = edit_op.Create(doc_tbl, kgDocDesc);
```

The Create method will auto-populate the Url, Name, FileExtension and contentType fields of the document row from the path supplied. Use the `Text` property in the KnowledgeGraphDocumentDescription to specify custom text. If no value is supplied and text can be extracted from the document (for example a .txt file), then the Text field will be auto-populated with this extracted value. Specify values for the `Title`, `Keywords` and `Metadata` properties to populate values in those fields when the row is created if required.

Additional constructors exist if the Document entity has a shape field or if there are additional custom fields. 

```cs
  var url = @"E:\Data\Temp\HelloWorld.txt";

  // create the KnowledgeGraphDocumentDescription
  var customDocAtts = new Dictionary<string, object>();
  customDocAtts.Add("custom_attrib", "Foo");
  customDocAtts.Add("custom_attrib2", "Bar");
  var kgDocDesc = new KnowledgeGraphDocumentDescription(url, geometry, customDocAtts);
```

In the scenario where you wish to only assign notes to an entity (no document is actually involved), use the default constructor and specify the notes in the Text property. 

```cs
  var kgDocDesc = new KnowledgeGraphDocumentDescription();
  kgDocDesc.Text = "my notes for an entity";
```
 
As with all the `EditOperation.Create` methods, the one using a `KnowledgeGraphDocumentDescription` returns a `RowToken`; a placeholder for the "To Be" created document row.  This rowToken can be wrapped in a `RowHandle` and used within a `KnowledgeGraphRelationshipDescription` with the "owning" entity to create the "hasDocuments" or relationship row. The "owning" entity can either be an existing row (wrapped in a RowHandle) or a "To Be" created row. The following example illustrates the `KnowledgeGraphDocumentDescription` used in conjunction with a `KnowledgeGraphRelationshipDescription`.  

```cs

  var url = @"E:\Data\Temp\HelloWorld.txt";

  // create the KnowledgeGraphDocumentDescription
  var kgDocDesc = new KnowledgeGraphDocumentDescription(url);

  /// The Create method will auto-populate the Url, Name, FileExtension and contentType fields of the document row
  /// from the path supplied.  
  var rowDocToken = edit_op.Create(doc_tbl, kgDocDesc);

  // create the "owning" entity  
  var rowToken1 = edit_op.Create(src_entity_fl_or_fc1, attribs);  //person1

  // set up the row handles
  var originHandle = new RowHandle(rowToken1);             // entity
  var destinationHandle = new RowHandle(rowDocToken);      // document

  // create the KnowledgeGraphRelationshipDescription between the entity and the document
  var rd = new KnowledgeGraphRelationshipDescription(originHandle, destinationHandle);

  // create the "HasDocument" relationship
  edit_op.Create(hasDoc_tbl, rd); 

  //Call execute to create all the entities and relationship rows _together_
  edit_op.Execute();
```

Some background information on adding documents within the Pro application can be found in [Add documents to a knowledge graph](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/add-documents-to-a-knowledge-graph.html) in the Pro help.

### Create a Provenance Row

Creating a provenance record follows the same process as [Create an Entity or Relationship Row](#create-an-entity-or-relationship-row). An entity must exist (to which the provenance is related) and "Enable provenance" must be [configured on the knowledge graph](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/configure-a-knowledge-graph.html). Provenance is never added to a map by default so access for editing purposes is usually via the provenance dataset, a special entity type called "Provenance".

The provenance entity type uses a set of default fields created by default when provenance is enabled on the knowledge graph. However, the default names can be customized by the user. To avoid having to hard-code the names of the Provenance fields, addins can use the knowledge graph `KnowledgeGraphPropertyInfo.ProvenancePropertyInfo` (retrieved via a `KnowledgeGraph.GetPropertyNameInfo()` call). The provenance `instanceID` field must store the global id of the entity or relationship row to which the provenance is related and the `propertyName` field must store the name of the field/property on the entity or relationship which is associated with the provenance. The [Pro help documentation](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/configure-a-knowledge-graph.html) provides the following descriptions for the provenance entity type fields:

* **instanceID**: The global ID value of the entity or relationship associated with the provenance record.
* **propertyName**: This property identifies the property of the entity or relationship associated with the provenance record. For example, if the provenance record establishes the birth date of a person, the property name birthDate would be stored. The default property name is propertyName.
* **typeName**: This property stores the type of entity or relationship type associated with the provenance record
* **sourceType**: The type of source material associated with the provenance record. `sourceType` uses the `esri__provenanceSourceType` coded value domain. The supported source type values are "Document", "URL", and "String"&#42;. The values are case sensitive.
* **sourceName**: The name for the source material. When the sourceType is "Document", this value should be set to the Document entity's `name` property. When the sourceType is URL or String, this value can be arbitrarily set to the name of the website, the name of the person providing the provenance, etc., etc. It is somewhat arbitrary.
* **source**: Identifies the source of the provenance information.
* **comment**: Arbitrary value. Can be used to store additional information relevant to the source material or the entity or relationship associated with the provenance record

An example follows:

```cs
 await QueuedTask.Run(() => {
   using (var kg = ...) {

     var edit_op = new EditOperation() {
       Name = "Create Provenance Example",
       SelectNewFeatures = true
     };

   //lets get the provenance table
   var provenance_tbl = kg.OpenDataset<Table>("Provenance");

   var instance_id = .... ;//Gid of the entity/relationship who/which "has" the provenance
   var entity_or_relate_property_name = ... ; //Name of the property associated with the provenance

   //Define the provenance attributes - we can get the names
   //of the provenance fields/properties from the KG ProvenancePropertyInfo
   var kg_prop_info = kg.GetPropertyNameInfo();
   var ppi = kg_prop_info.ProvenancePropertyInfo;

   var attribs = new Dictionary<string, object>();
   //Add in the id of the provenance owner
   attribs[ppi.ProvenanceInstanceIDPropertyName] = instance_id;
   attribs[ppi.ProvenanceTypeNamePropertyName] = "Person";//entity or relationship "type"
   attribs[ppi.ProvenanceFieldNamePropertyName] = entity_or_relate_property_name;//Must be a property/field on the entity
   attribs[ppi.ProvenanceSourceNamePropertyName] = "Annual Review 2024";//can be anything - can be null
   //Source type is controlled by the CodedValueDomain "esri__provenanceSourceType"
   attribs[ppi.ProvenanceSourceTypePropertyName] = "Document";//one of ["Document", "String", "URL"].
   attribs[ppi.ProvenanceSourcePropertyName] = "HR records";//can be anything, not null
   attribs[ppi.ProvenanceCommentPropertyName] = "Rock star";//can be anything - can be null

   //Specify any additional custom attributes added to the provenance
   //schema by the user as needed....
   //attribs["custom_attrib"] = "Foo";
   //attribs["custom_attrib2"] = "Bar";

   //Create the provenance row
   edit_op.Create(provenance_tbl, attribs);
   edit_op.Execute();

```

**KnowledgeGraphProvenanceDescription**  
A [KnowledgeGraphProvenanceDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31860.html) can be used to simplify adding a provenance record.  As with previous discussions on adding relationship and document rows there is an `EditOperation.Create` overload which takes a `KnowledgeGraphProvenanceDescription` object. 

As mentioned above, there are three types of sourceType which can be used for the provenance record.  Within the `KnowledgeGraphProvenanceDescription` these are represented with the [KnowledgeGraphSourceType](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic31874.html) enumeration. 

Here are some examples showing how to create provenance records.

```cs
  var originHandle = ... // a RowHandle around an existing entity/relationship row which "has" the provenance

  // add provenance of type string to the "name" field of the originHandle record
  var pd = new KnowledgeGraphProvenanceDescription(originHandle, "name", KnowledgeGraphSourceType.String, "Name identified manually);
  edit_op.Create(pd);

  // add provenance of type URL to the "org" field of the originHandle record
  var pd2 = new KnowledgeGraphProvenanceDescription(originHandle, "org", KnowledgeGraphSourceType.URL, "Https://www.myMagicCompany.com");
  edit_op.Create(pd2);

  // add provenance of type Document to the "address" field of the originHandle record
  // use an existing Document row
  var docHandle = ... //  a RowHandle around an existing Document row
  var pd3 = new KnowledgeGraphProvenanceDescription(sourceHandle, "address", docHandle);
  edit_op.Create(pd3);

  edit_op.Execute();
```

In the situations where the rowToken of the provenance record is required, use the [CreateEx](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic33535.html) method on the `EditOperation` class that consumes a `KnowledgeGraphProvenanceDescription` and returns a RowToken. 


Here's a complete example showing how to create an entity, a Document, a HasDocument and a provenance record all within the one EditOperation

```cs
 
  // create the entity
  var personToken = edit_op.Create(personLayer, personAtts);

  // create the document
  var kgDocDesc = new KnowledgeGraphDocumentDescription(@"D:\Data\BirthCertificate.jpg");
  var docToken = edit_op.Create(docLayer, kgDocDesc);

  // create RowHandles from the returned RowTokens
  var personHandle = new RowHandle(personToken);
  var docHandle = new RowHandle(docToken);

  // create the "hasDocument" relationship
  var rd = new KnowledgeGraphRelationshipDescription(personHandle, docHandle);
  edit_op.Create(hasDocLayer, rd);
  
  // create the provenance record for the person entity using the document entity
  // provenance record is on the "name" field 
  var pd = new KnowledgeGraphProvenanceDescription(personHandle, "name", docHandle, "", "comments");
  edit_op.Create(pd);

  // execute - create all the entities and relationship rows _together_
  edit_op.Execute();
```


Some background information on adding documents within the Pro application can be found in [Add provenance to a knowledge graph](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/add-provenance-to-a-knowledge-graph.html) in the Pro help.

### Modify an Entity or Relationship

As with creating entity and relationship rows, either map members or datasets relevant for the entity and relationship types in question can be used with an edit operation to modify entity and relationship data. Edit operations contain a number of different operators for modifying features and rows including both geometry and attributes. The editor attribute inspector can also be used (same as with geodatabase features and rows). In this example, the addin code is using the general purpose "Modify" operation but addins can use any of the available edit operation operators as appropriate.

```cs

 var edit_op = new EditOperation() {
   Name = "Modify an Entity and Relationship record",
   SelectModifiedFeatures = true
 };

 //We are  going to use mapmembers in this example, assume the application
 //context is a map
 var kg_layer = mv.Map.GetLayersAsFlattenedList()?
              .OfType<ArcGIS.Desktop.Mapping.KnowledgeGraphLayer>().First();
 //Entity
 var org_fl = kg_layer.GetLayersAsFlattenedList().OfType<FeatureLayer>()
                .First(child_layer => child_layer.Name == "Organization");
 //and/or Relationship
 var rel_stbl = kg_layer.GetStandaloneTablesAsFlattenedList()
                .First(child_layer => child_layer.Name == "HasEmployee");

 //Get the entity feature oid to be modified
 long org_oid = ....; //set to the oid of the organization record to be modified
 long rel_oid = ...; //set to the oid of the relation record to be modified

 var attribs = new Dictionary<string, object>();

 //Specify whichever attributes are to be updated
 attribs["Name"] = "Acme Ltd.";
 attribs["Description"] = "Specializes in household items";
 attribs["SHAPE"] = org_updated_location;

 //Add to the edit operation
 edit_op.Modify(org_fl, org_oid, attribs);

 attribs.Clear();//re-use the dictionary

 //add relate row updates to the edit operation
 attribs["StartDate"] = new DateTimeOffset(DateTime.Now);
 attribs["custom_attrib"] = "Foo";
 attribs["custom_attrib2"] = "Bar";
 //Add to the edit operation
 edit_op.Modify(rel_stbl, rel_oid, attribs);

 //do the update(s)
 edit_op.Execute();

```

### Delete an Entity or Relationship

As with creating and updating entity and relationship rows, either map members or datasets relevant for the entity and relationship types in question can be used with the delete edit operation. There is no cascading delete so if addins want to delete entities and their relationship records within a single operation, they need to select the relevant associated relationship records as part of their delete workflow.

```cs
await QueuedTask.Run(() => {

  var edit_op = new EditOperation() {
    Name = "Delete an Entity record"
  };

 //We are  going to use mapmembers in this example, assume the application
 //context is a map
 var kg_layer = mv.Map.GetLayersAsFlattenedList()?
              .OfType<ArcGIS.Desktop.Mapping.KnowledgeGraphLayer>().First();
 //Entity
 var org_fl = kg_layer.GetLayersAsFlattenedList().OfType<FeatureLayer>()
                .First(child_layer => child_layer.Name == "Organization");
 //and/or Relationship
 var rel_stbl = kg_layer.GetStandaloneTablesAsFlattenedList()
                .First(child_layer => child_layer.Name == "HasEmployee");

 //Get the entity feature(s) to delete
 long org_oid = -1;
 var org_gid = Guid.Empty;
 var qf = new QueryFilter() {
    WhereClause = "name = 'Acme'",
    SubFields = "*"
 };
 using (var rc = org_fl.Search(qf)) {
   if (!rc.MoveNext())
      return;//nothing to delete
   org_oid = rc.Current.GetObjectID();
   org_gid = rc.Current.GetGlobalID();
 } 

  edit_op.Delete(org_fl, org_oid);

  //Select any associated relationship records as/if needed
  //if the addin wants to include them within the context of the
  //same edit operation - let's assume the origin id of the relate holds
  //the organization ids in this case.
  var kg_prop_info = kg.GetPropertyNameInfo();
  var qf2 = new QueryFilter() {
    WhereClause = $"{kg_prop_info.OriginIDPropertyName} = '{org_gid.ToString("B").ToUpper()}'",
    SubFields = "*"
  };

  using (var rc = rel_stbl.Search(qf)) {
    while(rc.MoveNext()) {
      edit_op.Delete(rel_stbl, rc.Current.GetObjectID());
    }
  }
  edit_op.Execute();//Do the delete
```

### Additional Considerations for Row Events and Link Chart Edits

Within the application, edits made to link chart data (i.e. the nodes and links data rendered on the view) are propagated by hidden joins to the underlying graph datasets being visualized in the link chart. The intent being that as, or if, the user makes edits to the link chart, the changes are propagated to the underlying graph data to keep it in-sync&#42; This propagation of edits from the node and link data can cause row events to fire multiple times when data edits occur, depending on which dataset the addin subscribes to: the link chart feature layer datasource (containing either nodes or links) or the actual graph datasource itself (containing the underlying entity or relationship features or rows). To avoid receiving multiple row events for individual link chart edits, addins should subscribe to row events using the graph datasources rather than the link chart node or link datasources. 

Note: Generic addin code can end up with a node or link datasource unintentionally - depending on the implementation. For example:

```cs
 //within a QTR

 //Addin uses some generic code to retrieve a dataset, "Fruit_Locations", in this
 //case, to register for row events
 var kg_layer = mv.Map.GetLayersAsFlattenedList().OfType<KnowledgeGraphLayer>()
                    .First();

 var fl_fruit = kg_layer.GetLayersAsFlattenedList()
                    .First(l => l.Name == "Fruit_Locations") as FeatureLayer;
 var fruit_dataset = fl_fruit.GetTable();


 //Subscribe to row events - behavior of row events can change depending
 //on whether fruit_dataset is a link chart node entity dataset or a graph
 //entity dataset.
 ArcGIS.Desktop.Editing.Events.RowChangedEvent.Subscribe( (args) => {
       ...
 }, fruit_dataset);
 ArcGIS.Desktop.Editing.Events.RowCreatedEvent.Subscribe( (args) => {
       ...
 }, fruit_dataset);
 ArcGIS.Desktop.Editing.Events.RowDeletedEvent.Subscribe( (args) => {
       ...
 }, fruit_dataset);
 
```

If an addin is not specifically targeting the link chart datasets as the source for the row events, an issue can occur here:


```cs
 var fl_fruit = kg_layer.GetLayersAsFlattenedList()
                    .First(l => l.Name == "Fruit_Locations") as FeatureLayer;//What is this layer?
 var fruit_dataset = fl_fruit.GetTable();//What is this table?

```

If the application context is a link chart view when this code is executed, `kg_layer.GetLayersAsFlattenedList().First(...)` will return a LinkChartFeatureLayer. The cast "as FeatureLayer" will succeed as LinkChartFeatureLayer is derived from FeatureLayer and the call to `fl_fruit.GetTable()` will also succeed returning the link chart data source containing the node features (used by the link chart) and _not_ the underlying graph datasource. The addin will then be registering for row events on the link chart node dataset rather than the graph dataset. The addin is likely now going to receive multiple row events triggered by the hidden join behavior of the link chart.

Instead, if the intent of the addin is to receive just the events for edits to the underlying graph dataset then the addin code should retrieve the relevant knowledge graph dataset directly or add additional logic to guard against retrieving LinkChartFeatureLayers when the link chart is the active view. For example:

```cs

 //Retrieve the relevant graph dataset "directly" - regardless of application context
 using(var kg = kg_layer.GetDatastore()) {
   //Get the fruit locations
   var fruit_dataset = kg.OpenDataset<Table>("Fruit_Locations");
   //register for events
   ...
 }

 //Or, check for LinkChartFeatureLayer
 var fl_fruit = kg_layer.GetLayersAsFlattenedList()
                    .First(l => l.Name == "Fruit_Locations") as FeatureLayer;
 if (fl_fruit is LinkChartFeatureLayer) {
   //get dataset from the KG
   ...
 }

 //Or check application context
 if (mv?.Map?.IsLinkChart) {
  //context is a link chart, query the KG directly for datasets

 }
  //etc, etc.

```

Additional information on link charts and link chart editing within Pro can be found here: [https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/edit-a-knowledge-graph-in-a-link-chart.htm](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/edit-a-knowledge-graph-in-a-link-chart.html) and here: [What is a link chart?](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/what-is-a-link-chart.html)

## KnowledgeGraph Construction Tools

When the active view is a link chart, a schematic representation of the entities and relates in a knowledge graph is displayed. Entities are represented by "nodes" with point geometries and relationships are represented by "links" which run between nodes and have line geometries. Construction tools specific to link charts are used to create the data in this view. These construction tools are associated with the categories of `esri_editing_construction_knowledge_graph_entity` or `esri_editing_construction_knowledge_graph_relationship` instead of the standard `esri_editing_construction_point`, `esri_editing_construction_polyline` or `esri_editing_construction_polygon` categories used with geometry types on a map. 

Custom construction tools for link charts can be created.  Use the ArcGIS Pro Construction Tool template in Visual Studio to create a construction tool for entities or relates. Configure the SketchType property in the tool constructor to the correct geometry that you wish to sketch (rectangle, circle, polygon, point, line etc) and set the categoryRefID tag in the config.daml file for your tool to esri_editing_construction_knowledge_graph_entity or esri_editing_construction_knowledge_graph_relationship depending upon the type the tool is to be associated with.

General information about developing custom construction tools can be found here [Construction Tools](ProConcepts-Editing#construction-tools).  See the [ProGuide Knowledge Graph Construction Tools](ProGuide-Knowledge-Graph-Construction-Tools) for samples of entity and relate tools for use in a link chart.

## KnowledgeGraph Schema Editing

Changes to knowledge graph entity and relationship types' schemas can be made using the "standard" [SchemaBuilder](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic40912.html) class and relevant schema [description](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic25506.html) objects. A general overview of DDL and SchemaBuilder can be found in [ProConcepts DDL](ProConcepts-DDL). Modifying knowledge graph datastore schemas are supported with SchemaBuilder using the same patterns as with a geodatabase. With SchemaBuilder, addins can:

 * Create, Modify, and Delete Entity and Relationship types via [KnowledgeGraphEntityTypeDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic25432.html) and [KnowledgeGraphRelationshipTypeDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic25478.html) classes.
 * Add and Modify kg type properties via the [KnowledgeGraphPropertyDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic25460.html)&#42;
 * Add and Delete attribute indexes using the [AttributeIndexDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15844.html) and [TableDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic40950.html) (and/or  * FeatureClassDescription) classes (same as would be used against a geodatabase).
 * Create and Delete domains using [CodedValueDomainDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic40797.html) and [RangeDomainDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic40891.html) with TableDescription or FeatureClassDescription (same as would be used against a geodatabase).

The general pattern for using SchemaBuilder with knowledge graph datastores, same as with geodatabase datastores, is as follows:

```cs
 //On the QueuedTask...

 //1. Instantiate a SchemaBuilder instance w/ the KG to be modified
 var sb = new SchemaBuilder(kg);

 //2. Instantiate and configure the relevant description object(s) needed for the schema change(s)
 var prop_descs = new List<KnowledgeGraphPropertyDescription>();
 
 prop_descs.Add(new KnowledgeGraphPropertyDescription(...));
 prop_descs.Add(
  KnowledgeGraphPropertyDescription.CreateStringProperty("foo", 10));

 var entityDesc = new KnowledgeGraphEntityTypeDescription(
			entity_name, prop_descs, new ShapeDescription(...));
 var relateDesc = new KnowledgeGraphRelationshipTypeDescription(relate_name, ...); 

 var entityDesc2 = new KnowledgeGraphEntityTypeDescription(
                    kg.GetDefinition<TableDefinition>(entity_name2));

 //3. Configure the relevant schema builder operations
 sb.Create(entityDesc);
 sb.Modify(relateDesc);
 sb.Delete(entityDesc2);

 //4. Execute the builder*
 kg.ApplySchemaEdits(sb); //Extension method on the KG is preferred
 // or use sb.Build(); - however does not refresh/invalidate the KG UI.
 
```

Note: Entity and relationship types contain a number of predefined fields such as object id and global id, and for relationships only, an origin and destination id. These fields do not have to be included in the input type description passed to the "Create". They will always be automatically be added to the new object schema. Shape, however, does have to be explicitly defined as including a shape column (or not) is optional at the discretion of the user/addin.

&#42; Depending on the current application context, addins may want the knowledge graph UI to refresh to show schema updates. To refresh the UI, use the [ApplySchemaEdits](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic26096.html) extension method to apply schema changes rather than the "standard" `sb.Build()`. If using `sb.Build()`, the knowledge graph UI, if active, may show messages similar to this:

![kg_data_model_out_of_sync](https://Esri.github.io/arcgis-pro-sdk/images/Common/kg_out_of_sync_msg.png "Knowledge graph data model out of sync")

The message alerts the user that the UI is aware that the underlying datamodel has changed but not what the change is/was and needs to be refreshed. To manually refresh the UI at any time, users will execute the `Refresh All` button on the investigation tab.

![kg_refresh_all_btn](https://Esri.github.io/arcgis-pro-sdk/images/Common/kg_refresh_all_btn.png "Knowledge graph refresh all button")

From within core host applications, `sb.Build()` will always be used as application context and UI refresh considerations are moot. For code snippets illustrating various common schema builder operations (create, modify, and delete), consult the [ProSnippets KnowledgeGraph Schema Edits](ProSnippets-KnowledgeGraph#schema-edits) section.

### Additional Considerations For Modifying Fields and Properties

SchemaBuilder provides a series of "Modify" overloads for this purpose. Fields/Properties can be added, deleted, and/or modified using `schemaBuilder.Modify(...)` (it is probably more accurate to describe "modify" as a "redefine" of the schema rather than a "modify" per se). Adds, deletes, modifies are applied, via the schema builder, by comparing the input description passed to Modify with the relevant object's schema and altering the schema, as needed, so that the two match. The general logic is as follows:

 * Fields/properties defined in the type description but not present on the object's schema are _added_.
 * Fields/properties present on the object's schema but not present in the type description are _deleted_.&#42;
 * Fields/properties defined in the type description with a different definition to that on the object schema are _modified_.&#42;&#42;
 * Fields/properties defined in the type description with the same definition to that on the object schema are ignored - i.e. are a no-op.

&#42;This can catch a lot of users out when the intent is just to add new fields. The addin code adds the new fields in to the description but forgets to add the existing fields (to prevent them from being deleted). Adding fields requires including the existing fields in the description in addition to the new ones to be added (think "redefine" schema rather than "modify"). Conversely to delete fields, simply exclude them from the input description. In other words include all fields you want to _keep_ in the description and exclude those you do not.

There are caveats. Certain fields/properties are protected in a knowledge graph. They **cannot** be deleted or modified. These fields include Object id, Global Id, and Shape. Relationship types also have a source and destination id field that cannot be deleted or modified either. Addins do not have to explicitly include protected fields in the type description for a Modify. Protected field adds, modifies and deletes will always be ignored whether present in the type description for Modify or not. Note also - If a new entity or relationship type is being created, the required protected fields are always added automatically. They do not have to be defined in the description.

&#42;&#42;Knowledge graph schemas are pretty limited in what modifications can be made to a field/property schema definition. Excluding protected fields whose schema cannot be modified, schema modifications in a knowledge graph are limited to changing an alias name and field length if the field is an empty text field. Additionally, a field can be modified to add or remove a domain and/or to add or remove an attribute index.

### Additional Considerations For Adding Indexes to Fields and Properties

Attribute indexes can be added to knowledge graph types using the [AttributeIndexDescription](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic15844.html) via a modify operation (in-conjunction with the underlying kg type's `TableDefinition`. When defining a new attribute index, the index must be **_Ascending_**. The index may also be, optionally, unique. Attempting to define a descending attribute index on a knowledge graph dataset will fail.

```cs
 var attr_index_desc = new AttributeIndexDescription(
  "Attrib_Index_1", kg_entity_table_desc, new List<string> { fld_to_be_indexed.Name }) {
    IsAscending = true, //Must be _true_
    IsUnique = true //optional - unique if all values are to be unique - otherwise leave as false
 };

```

Refer to the snippet [Create Attribute Indexes on KG Schemas with SchemaBuilder](ProSnippets-KnowledgeGraph#create-attribute-indexes-on-kg-schemas-with-schemabuilder) for an example.

## Additional Reading

 * [ArcGIS Knowledge](https://enterprise.arcgis.com/en/knowledge/) home page.
 * [ArcGIS Pro Knowledge - getting started](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/get-started-with-arcgis-knowledge.html)
 * [Query a knowledge graph](https://enterprise.arcgis.com/en/knowledge/latest/introduction/query-a-knowledge-graph.html) - includes use of date-time values and spatial operators. Pro specific [query help](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/query-the-contents-of-a-knowledge-graph.html)
 * [Search the knowledge graph](https://doc.esri.com/en/arcgis-pro/latest/help/data/knowledge/search-the-knowledge-graph.html)
 * [NoSQL user-managed data stores](https://enterprise.arcgis.com/en/portal/11.1/use/data-store-items.html)
 * [Neo4j](https://neo4j.com/) home page.
 * [Cypher Property Graph Query Language](https://github.com/opencypher/openCypher/tree/master#the-cypher-property-graph-query-language) github
 * [openCypher query language](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf) - downloadable pdf.
 * [Apache Lucene - Query Parser](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html) syntax.
 * Neo4j [Cypher](https://neo4j.com/developer/cypher/intro-cypher/) query language.
 * [ArcGIS Enterprise Query a knowledge graph](https://enterprise.arcgis.com/en/knowledge/latest/introduction/query-a-knowledge-graph.html)


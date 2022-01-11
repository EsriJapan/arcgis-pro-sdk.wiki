<!-- ArcGIS Pro is an asynchronous application. Developers writing add-ins must be prepared to write asynchronous code. This concept document covers various of the asynchronous programming techniques that can be employed in your add-ins. This concept document compliments the information found in [ProConcepts Framework working with multithreading in arcgis pro](ProConcepts-Framework#working-with-multithreading-in-arcgis-pro). Developers should familiarize themselves with the content in "ProConcepts Framework working with multithreading in arcgis pro" _first_. -->
ArcGIS Pro は非同期アプリケーションです。アドインを作成する開発者は、非同期での実装を準備する必要があります。このコンセプト ドキュメントでは、アドインで使用できる様々な非同期プログラミングの手法について説明します。このコンセプト ドキュメントは [ProConcepts Framework working with multithreading in arcgis pro](ProConcepts-Framework#working-with-multithreading-in-arcgis-pro) の情報を補完するものです。開発者は、_最初_ に上記コンテンツの内容を理解する必要があります。

<!-- This concept document is **not**, however, a multi-threaded or asynchronous programming "intro" or tutorial. It is focused on the Pro APIs and their use in add-ins. For general information on [asynchronous programming](https://docs.microsoft.com/en-us/dotnet/standard/async) and related topics, add-in developers are encouraged to read some of the many tutorials and primers on the subject available online. -->
ただし、このコンセプト ドキュメントは、マルチスレッドまたは非同期プログラミングのイントロダクションやチュートリアルではありません。これは、ArcGIS Pro API とアドインでの使用に焦点を当てています。  [非同期プログラミング](https://docs.microsoft.com/en-us/dotnet/standard/async) および関連トピックに関する一般的な情報については、オンラインで入手可能なチュートリアルと入門書を読むことをお勧めします。

```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/18/2020
ArcGIS Pro:    2.9
Visual Studio: 2017, 2019
 ```

********

<!-- **In this topic** -->
**トピック**

 <!-- * [Overview](#overview) -->
 * [概要](#概要)
 <!-- * [Threads in ArcGIS Pro](#threads-in-arcgis-pro) -->
 * [ArcGIS Pro のスレッド](#arcgis-pro-のスレッド)
   * [QueuedTask](#queuedtask)
   * [BackgroundTask](#backgroundtask)
   * [System.Threading.Tasks.Task](#systemthreadingtaskstask)
 <!-- * [API Characteristics](#api-characteristics) -->
 * [API の特徴](#api-の特徴)
 <!-- * [Using Asynchronous Methods](#using-asynchronous-methods) -->
 * [非同期メソッドの使用](#非同期メソッドの使用)
   * [Async と await](#async-と-await)
   <!-- * [Returned Values from Asynchronous Functions] -->
   * [非同期関数からの戻り値](#非同期関数からの戻り値)
   <!-- * [Exception Handling](#exception-handling) -->
   * [例外処理](#例外処理)
   <!-- * [Progress and Cancellation](#progress-and-cancellation) -->
   * [進行状況とキャンセル](#進行状況とキャンセル)
 <!-- * [Synchronous methods](#synchronous-methods) -->
 * [同期メソッド](#同期メソッド)
   <!-- * [Using QueuedTask](#using-queuedtask) -->
(#calling-asynchronous-methods-within-a-queuedtask)
   * [QueuedTask の使用](#queuedtask-の使用)
   <!-- * [Exception Handling](#exception-handling-1) -->
   * [例外処理](#例外処理-1)
   <!-- * [Returning Values from a QueuedTask](#returning-values-from-a-queuedtask) -->
   * [QueuedTask からの戻り値](#queuedtask-からの戻り値)
   <!-- * [Calling Asynchronous Methods Within a QueuedTask] -->
   * [QueuedTask 内での非同期メソッドの呼び出し](#queuedtask-内での非同期メソッドの呼び出し)
 <!-- * [Developing Custom Methods](#developing-custom-methods) -->
 * [カスタム メソッドの開発](#カスタム-メソッドの開発)
   <!-- * [Synchronous methods](#synchronous-methods-1) -->
   * [同期メソッド](#同期メソッド-1)
     <!-- * [Thread Checks](#thread-checks) -->
     * [スレッドのチェック](#スレッドのチェック)
   <!-- * [Updating the UI](#updating-the-ui) -->
   * [UI の更新](#ui-の更新)
   <!-- * [Asynchronous Method Alternatives](#asynchronous-method-alternatives) -->
   * [非同期メソッドの代替](#非同期メソッドの代替)
 <!-- * [Using BackgroundTask](#using-backgroundtask) -->
 * [BackgroundTask の使用](#backgroundtask-の使用)
*********



<!-- ## Overview -->
## 概要

<!-- ArcGIS Pro is an asynchronous application. ArcGIS Pro leverages asynchronicity for many reasons but, for add-in developers, the primary purpose of the asynchronous API is to allow add-ins to do "work" whilst allowing the Pro UI to remain responsive. "Responsive" , in this context, means allowing the UI to draw content and refresh its UI while processing is going on in the background. Contrast this with the Arcmap experience where the UI "freezes" and can become _non_-responsive during long running operations. The primary purpose of the asynchronous API is not really to provide parallelism or concurrency* to add-in developers. As we will see, use of ArcGIS Pro's primary worker thread, via the API, prevents concurrency by queuing all submitted background operations (whether from add-ins or Pro code) so that they run in sequential order. More on this in the following sections. -->
ArcGIS Pro は非同期アプリケーションです。 ArcGIS Pro は多くの理由で非同期性を利用しますが、アドイン開発者にとって非同期 API の主な目的は、ArcGIS Pro の UI の応答性を維持しながらアドインが "作業" を行えるようにすることです。ここでの "応答性" とは、バックグラウンドで処理が行われている間に UI がコンテンツを描画したり更新したりできることを意味します。一方 ArcMap では、長時間の処理中に UI が "フリーズ" し、応答性が低下することがあります。非同期 API の主な目的は、アドイン開発者に並列性や並行性&#42; を提供することではありません。後述するように、API を介した ArcGIS Pro のプライマリ ワーカー スレッドを使用すると、(アドインまたは Pro コードからの) すべての送信されたバックグラウンド操作をキューに入れて、それらが順次実行されるようにすることで、同時実行を防げます。これについては、以下のセクションで詳しく説明します。

<!-- >&#42;Concurrent background operations can now be supported at **2.6** with [BackgroundTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29050.html)
<br/> -->
>&#42;バージョン **2.6** で [BackgroundTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29050.html) を使用したバックグラウンドでの同時処理をサポートしました。

<br/>
<br/>

<!-- ## Threads in ArcGIS Pro -->
## ArcGIS Pro のスレッド

<!-- Generally speaking, add-in developers in Pro only need to contend with two threads: the user interface thread and a specialized worker thread provided by the application accessed via "[QueuedTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10992.html)". At 2.6, however, access to a third background thread (actually a background thread _pool_) has been introduced for use by add-in developers called [BackgroundTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29050.html). QueuedTask and BackgroundTask both use Microsoft’s .NET Task Parallel Library **_TPL_** and the associated programming pattern known as the Task Asynchronous Pattern **_TAP_**.  Even though QueuedTask and BackgroundTask are modeled after the [System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=netframework-4.8) class, they have some important differences described below: -->
通常、ArcGIS Pro のアドイン開発者は、2 つのスレッドにのみ対応する必要があります。UI スレッドと、"[QueuedTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10992.html)" を介してアクセスされる、アプリケーションが提供する特殊なワーカー スレッドの 2 つです。ただし、バージョン 2.6 では、[BackgroundTask](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29050.html) と呼ばれる、アドイン開発者が使用するための 3 つ目のバックグラウンド スレッド (実際にはバックグラウンド スレッド _プール_) へのアクセスが導入されました。QueuedTask とBackgroundTask はどちらも Microsoft の .NET タスク並列ライブラリ **_TPL_** と、タスク非同期パターン **_TAP_** と呼ばれるプログラミング パターンを使用します。QueuedTask と BackgroundTask は [System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=netframework-4.8) クラスをモデルにしていますが、以下のようないくつかの重要な違いがあります:

 <!-- * QueuedTask and BackgroundTask make use of [single-threaded apartments](https://docs.microsoft.com/en-us/windows/win32/com/single-threaded-apartments) which are compatible for use with COM components and components that have thread affinity&#42;.
 * QueuedTask and BackgroundTask execute operations on Pro's managed thread pools, not on the Microsoft _Task_ thread pool.
 * QueuedTask operations are queued and performed in a FIFO sequence to prevent logical conflicts. This ensures the proper ordering of calls, reduces the risk of conflicts, and allows the maintenance of a consistent application state. As separate operations on the QueuedTask do not execute in parallel, it lowers the difficulty of authoring Tasks as compared to using the Microsoft `System.Threading.Tasks.Task` (and, Pro's BackgroundTask). -->
 * QueuedTask と BackgroundTask は、COM コンポーネントおよびスレッド アフィニティを持つコンポーネントとの使用に互換性のある [シングル-スレッド アパートメント](https://docs.microsoft.com/en-us/windows/win32/com/single-threaded-apartments) を使用しています&#42;。
 * QueuedTask と BackgroundTask は、Microsoft の _Task_ スレッド プールではなく、ArcGIS Pro のマネージド スレッド プール上で操作を実行します。
 * QueuedTask の処理は、論理的な競合を防ぐためにキューに入り FIFO シーケンスで実行されます。これにより、呼び出しの適切な順序が保証され、競合のリスクが軽減し、一貫したアプリケーションの状態を維持できます。QueuedTask 上の別々の処理は並列に実行されないため、Microsoft の "System.Threading.Tasks.Task" (および ArcGIS Pro の BackgroundTask) を使用する場合と比較して、タスク作成の難易度が軽減されます。

<!-- >&#42;BackgroundTask is not really intended for use with objects that have thread affinity however, thread affinity can be provided using a [TaskPriority](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29020.html) of type `TaskPriority.single`. -->
>&#42;BackgroundTask は、スレッド アフィニティを持つオブジェクトでの使用を想定していませんが、"TaskPriority.single" 型の [TaskPriority](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic29020.html) を使用してスレッド アフィニティを提供できます。


<!-- ### QueuedTask -->
### QueuedTask

<!-- The QueuedTask class is the de-facto *primary* mechanism for add-in developers to use to run their add-in code asynchronously. QueuedTask runs all its operations on the primary worker thread for the Pro application, sometimes referred to as the **M**ain **C**IM **T**hread, or "MCT".  -->
QueuedTask クラスは、アドイン開発者がアドイン コードを非同期に実行するために使用する事実上の主要なメカニズムです。QueuedTask は、すべての処理を ArcGIS Pro アプリケーションのプライマリ ワーカースレッドで実行します。これは、MCT (**M**ain **C**IM **T**hread) と呼ばれることもあります。

<!-- The majority of the Pro application state is maintained by what is called the CIM or Cartographic Information Model. The CIM consists of numerous models which describe the complete state of the opened project including its content, organization, and representation of maps, layouts, layers, styles, symbols, and so forth. Access to the CIM is controlled by the MCT, which is, in turn, accessed through the QueuedTask. The MCT ensures that changes to CIM application state are synchronized across all the threads in the CIM thread pool and that the Pro UI is updated accordingly. Application enabled/disabled state of the UI is also automatically controlled during MCT Task execution and critical phases in the application such as view creation and application shutdown are coordinated with the MCT as well. -->
ArcGIS Pro アプリケーションのステートの大部分は、CIM (**C**artographic **I**nformation **M**odel) と呼ばれるモデルによって維持されています。CIM は、マップ、レイアウト、レイヤー、スタイル、シンボルなどのコンテンツ、構成、表現を含む、開かれたプロジェクトの完全な状態を記述する多数のモデルで構成されています。CIM へのアクセスは MCT によって制御され、MCT は QueuedTask を介してアクセスされます。MCT は、CIM アプリケーションの状態の変更が CIM スレッド プールのすべてのスレッド間で同期され、それに応じて ArcGIS Pro の UI が更新されるようにします。UI のアプリケーションの有効/無効状態も MCT タスクの実行中に自動的に制御され、ビューの作成やアプリケーションのシャットダウンなど、アプリケーションの重要なフェーズも MCT で調整されます。

<!-- In most all cases, add-in developers will be using the QueuedTask *exclusively* when executing asynchronous operations in their custom add-in code. -->
ほとんどの場合、アドイン開発者は、カスタム アドイン コードで非同期操作を実行する際に、QueuedTask を *排他的* に使用します。

<!-- ### BackgroundTask -->
### BackgroundTask

<!-- Even though most all GIS operations in ArcGIS Pro will be performed on the QueuedTask, there are a small number of cases where operations may be suitable to be performed non-modally on a background thread (compatible with use of COM components). These operations may be long running and the add-in developer would like to avoid tying up the QueuedTask for their duration as well as leaving the Pro UI enabled. For this reason, at *2.6*, the BackgroundTask has been added to the public API. In general, BackgroundTask is not for use by operations that access application state. It's usage and restrictions are covered in the [Using BackgroundTask](#using-backgroundtask) section. -->
ArcGIS Pro のほとんどの GIS 操作は QueuedTask 上で実行されますが、操作をバックグラウンド スレッド上でノンモーダルに実行することが適している場合もあります (COM コンポーネントの使用と互換性があります)。このような操作は長時間行われる可能性があり、アドイン開発者は、ArcGIS Pro の UI を有効にしたまま、その間 QueuedTask を拘束することを避けたいと考えています。このため、バージョン *2.6* では、BackgroundTask がパブリック API に追加されました。BackgroundTask は一般的にアプリケーションの状態にアクセスする操作では使用できません。BackgroundTask の使用方法や制限事項については、[Using BackgroundTask](#using-backgroundtask) のセクションで説明しています。

<!-- ### System.Threading.Tasks.Task -->
### System.Threading.Tasks.Task

<!-- Developers are not precluded from using the System.Threading.Tasks.Task within add-ins however developers should be aware that the "System" task is not compatible for use with COM components (which underlay the majority of the Pro APIs). Operations suitable for use with "System" task would be operations that contain only 3rd party code, perhaps to communicate with a proprietary web service or some other 3rd party application end-point that is inherently asynchronous and does not require access to the Pro application state. Operations used with a "System" task should be non-modal in nature and do not require the application busy state disabling the Pro UI (as is the case with QueuedTask). Use of "System" task in add-ins, given the availability of the BackgroundTask, should be rare and their use is outside the scope of this document. -->
開発者は、アドインの中で System.Threading.Tasks.Task を使用することを妨げられませんが、"System" タスクは (ArcGIS Pro API の大部分を支える) COM コンポーネントとの使用には互換性がないことに注意する必要があります。"System" タスクでの使用に適した操作はサード パーティのコードのみを含む操作であり、おそらく独自の Web サービスや本質的に非同期で ArcGIS Pro アプリケーションの状態にアクセスする必要のない他のサード パーティのアプリケーション エンド ポイントと通信するためのものでしょう。"System" タスクで使用される操作は、本質的に非モーダルである必要があり、アプリケーションのビジー状態で ArcGIS Pro の UI を無効にする必要はありません (QueuedTask の場合と同様)。BackgroundTask が利用可能であることを考えると、アドインでの "System" タスクの使用はまれであり、それらの使用はこのドキュメントの範囲外です。

<br/>
<br/>

<!-- ## API Characteristics -->
## API の特徴

<!-- Developers who have already tackled some Pro add-in development will probably have realized that the majority of the Pro API is _synchronous_ and not "_**a**_"-synchronous. This may seem counter-intuitive for an asynchronous application to have a predominantly synchronous API, however, application workflows are typically sequential in nature with the component steps executed "in order" (eg a feature selection followed by an attribute change followed by a save). The workflow, itself, is typically what is executed asynchronously - as a single unit of work or "operation". The API is also quite granular and fine grained which is also better suited to a synchronous API as using asynchronous methods can be more challenging. Pro API methods, therefore, predominantly fall into two categories: -->
すでに ArcGIS Pro のアドイン開発に取り組んだことのある開発者は、ArcGIS Pro の API の大部分が同期型ではなく非同期型であることに気づいたことでしょう。非同期アプリケーションが主に同期 API を持っていることは直感的に理解しにくいかもしれませんが、アプリケーションのワークフローは一般的に "順番に" 実行されるコンポーネントのステップで構成されています (例: 機能選択、属性変更、保存)。ワークフロー自体は、通常、非同期的に実行されるもので、単一の作業単位または "操作" として実行されます。また、API は非常に細かく、非同期メソッドの使用はより困難になる可能性があるため、同期 API にも適しています。したがって、ArcGIS Pro API のメソッドは主に 2 つのカテゴリに分類されます:

 <!-- * A small number of asynchronous methods that can be called on any thread. Methods of this type are named using an Async suffix and usually return Tasks ("usually" because they can also return void). In most cases, a synchronous version of an asynchronous method is also provided. Asynchronous methods tend to be coarse-grained in nature and can often be used "stand-alone". -->
 * どのスレッドからでも呼び出すことができる少数の非同期メソッドです。このタイプのメソッドは Async という接尾語を使って命名され、通常はタスクを返します ("通常" というのは void を返すこともあるため)。ほとんどの場合、非同期メソッドの同期バージョンも用意されています。非同期メソッドは粗い粒度のものが多く "単独" で使用できることがよくあります。

 <!-- * A very large number of synchronous methods that should be called on a Pro worker thread only - mostly the MCT via QueuedTask. This is the majority of API methods. Attempting to call synchronous methods from the UI thread that require a QueuedTask will result in a `CalledOnWrongThreadExcetpion`. -->
 *  ArcGIS Pro のワーカー スレッドでのみ呼び出されるべき非常に多くの同期メソッド - 主に QueuedTask 経由の MCT。これは API メソッドの大部分です。UI スレッドから QueuedTask を必要とする同期メソッドを呼び出そうとすると `CalledOnWrongThreadExcetpion` が発生します。

<!-- There is also a third and fourth category: -->
また、3 つ目と 4 つ目のカテゴリーがあります:
 <!-- * A handful of methods (both asynchronous and synchronous) that must be called on the GUI thread (typically they need to create or refresh Pro UI elements) and synchronous methods that have no thread affinity (eg many Geometry methods and methods that use cached application state or "snapshots" such as `map.GetLayersAsFlattenedList()`). Note: methods with no thread affinity are suitable for use with the BackgroundTask (in addition to the UI and QueuedTask). -->
 * GUI スレッドで呼びだす必要があるメソッド (通常 ArcGIS Pro の UI 要素を作成または更新)、またスレッド アフィニティのない同期メソッド (多くのジオメトリ メソッドや、キャッシュされたアプリケーションの状態や "スナップショット" を使用するメソッド（`map.GetLayersAsFlattenedList(), etc..`）などいくつかのメソッド (非同期と同期の両方) があります。注記：スレッド アフィニティのないメソッドは (UI や QueuedTask に加えて) BackgroundTask での使用に適しています。

<br/>
<br/>

<!-- ## Using Asynchronous Methods -->
## 非同期メソッドの使用

<!-- Asynchronous methods, in the Pro API, are designed to be called safely from the UI thread* (though they can also be called on the QueuedTask or even BackgroundTask). Asynchronous methods can be identified by the "Async" suffix in their method name and have a return type of **Task** (e.g. PanToSelected<i>Async</i>, Redraw<i>Async</i>, SetViewingMode<i>Async</i>) . Asynchronous methods tend to be coarse-grained in nature and typically encapsulate a "canned" workflow or operation. In most cases, an asynchronous method in the API will have a synchronous counterpart though the majority of API methods, as previously mentioned, are synchronous only. -->
ArcGIS Pro API の非同期メソッドは、UI スレッド* から安全に呼び出されるように設計されています (ただし、QueuedTask や BackgroundTask からも呼び出せます)。非同期メソッドは、メソッド名に "Async" というサフィックスが付いており、戻り値のタイプが **Task** であることで識別できます (例: PanToSelected <i>Async</i>、Redraw<i>Async</i>、SetViewingMode<i>Async</i>)。非同期メソッドは性質上、粗い粒度になる傾向があり、通常 "定型化された" ワークフローや操作をカプセル化します。ほとんどの場合、API の非同期メソッドは同期対応のものを持っていますが、前述のように API メソッドの大半は同期のみです。

<!-- Let's use an example workflow to illustrate usage of Pro API asynchronous methods. In the code below, we are using the API to run a GP Tool "SelectLayerByAttribute" to select a county named "Kent CC" in the "TerritorialStats_3" layer. Next, we execute a zoom to the extent of the selected feature(s) (with a time delay to provide an animation effect on the zoom in). The asynchronous methods are being invoked directly from the UI: -->
ワークフローの例を使用して、ArcGIS Pro API の非同期メソッドの使い方を説明しましょう。以下のコードでは、API を使用して GP ツール "SelectLayerByAttribute" を実行し、"TerritorialStats_3" レイヤーで "KentCC" という名前の郡を選択しています。次に、選択されたフィーチャの範囲にズームを実行します (ズームインの際にアニメーション効果を出すために時間遅延を設けています)。非同期メソッドは UI から直接呼び出されています:
```cs
internal class SelectCountyAsyncButton : Button {

  //select the county of Kent. Zoom to its extent
  protected override void OnClick() {
    //Create the GP parameters
    var values = new string[] { "TerritorialStats_3", "NEW_SELECTION", "name = 'Kent CC'" };
    //Execute the GP Tool
    Geoprocessing.ExecuteToolAsync("SelectLayerByAttribute_management", values);
    //Zoom to the result
    MapView.Active.ZoomToSelectedAsync(new TimeSpan(0, 0, 3));
  }
}
```

<!-- When executing this code, we notice inconsistencies in its behavior. Sometimes, even though county always gets selected, the Pro extent does not change as the add-in does *not* zoom in (feature selection is _supposed to be_ followed by a zoom to the extent of the selected feature). Other times the code works correctly with the feature selected followed by the expected zoom. This inconsistency is especially true the first time the code is executed when the underlying GP environment appears to be initializing. -->
このコードを実行すると、動作に矛盾が生じます。郡のフィーチャが選択されているにもかかわらずズームインせず、ArcGIS Pro の範囲が変更されない場合があります (フィーチャ選択の後に、選択されたフィーチャの範囲へズームします)。また、選択されたフィーチャーに期待通りに拡大され、コードが正しく動作する場合もあります。コードが最初に実行された際に、基盤となる GP 環境が初期化されているように見えると、この矛盾が特に顕著になります。

<!-- The issue is that the call to "ExecuteToolAsync" executes asynchronously (as the name suggests) returning control immediately to the caller, sometimes before the selection is initiated. The add-in proceeds with code execution and calls "ZoomToSelectedAsync", the second asynchronous method in the workflow which, depending on the internal execution characteristics of ExecuteToolAsync, may execute its zoom logic _before_ the selection is performed. So even though the _expected_ sequence of the workflow (as written _in the code_) is for the selection first, and the zoom second, because of the asynchronous nature of these methods, the zoom can be performed first and the selection _second_ (in which case there is no "zoom in"). -->
問題は、"ExecuteToolAsync" の呼び出しが非同期で実行され (名前が示すように) フィーチャが選択される前に、呼び出し元にすぐに制御が返されることです。アドインはコードの実行を続行し、ワークフローの 2 番目の非同期メソッドである "ZoomToSelectedAsync" を呼び出します。このメソッドは、ExecuteToolAsync の内部実行特性に応じて、フィーチャ選択が実行される前にズームロジックを実行する場合があります。そのため、(コードに書かれているように) ワークフローの _期待される_ 処理順序が、最初に選択、次にズームであるにもかかわらず、メソッドが非同期のため、ズームが最初に実行され、選択が 2 番目に実行される可能性があります (この場合 "ズームイン" はされません)。

<!-- What we need is a consistent way to invoke asynchronous methods such that they execute in a repeatable, and consistent fashion *and* in the intended order. In our case, we want to execute the GP "selection" tool first, have it complete, and _then_ execute the zoom to selection. How to invoke asynchronous methods in a consistent fashion is the topic of the next section. -->
私たちが必要としているのは、非同期メソッドを呼び出す一貫した方法であり、それらが繰り返し、一貫した方法で実行され、意図した順序で実行されることです。今回のケースでは、まず GP の "選択" ツールを実行し、それが完了してから、"選択範囲へのズーム" を実行します。非同期メソッドを一貫性のある方法で呼び出す方法については、次のセクションで説明します。

<!-- >&#42;As mentioned in the summary of API characteristics there are a few asynchronous methods that *must* be called on the UI for thread affinity reasons - but they are rare. -->
>&#42;API の特徴の概要で述べたように、スレッド アフィニティの理由から UI 上で呼び出す必要がある非同期メソッドがいくつかありますが、それはまれです。

<!-- ### Async and await -->
### Async と await

<!-- To recap: To ensure our GP execute tool and zoom to selection methods execute in the correct sequence, we need a way to wait for the first method (actually the returned **Task**) to complete before proceeding to the second method and so on. Moreover, we would like to wait for the first method to complete without _blocking_ or "freezing" the UI. Luckily .NET provides just such a built-in language feature for this purpose called ["async" and "await"](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/). -->
要約: GP ツールの実行と選択範囲へのズームメソッドが正しい順序で実行されるようにするには、最初のメソッド (実際には返された **Task**) が完了するのを待ってから、2 番目のメソッドに進むなどの方法が必要です。さらに、UI をブロックしたり "フリーズ" させずに最初のメソッドが完了するのを待ちことが大事です。.NET にはこのような目的のために、["async" と "await"](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/) と呼ばれる機能を提供しています。

<!-- The **async** modifier is used to mark a method as asynchronous and denotes that the same method will be using the **await** operator internally. The await operator is "added" to each asynchronous method whenever the caller wants to do a _non-blocking_ wait while allowing the asynchronous method to "complete" (specifically, to allow the returned _task_ to complete). As each "awaited" call is non-blocking, the calling thread - typically the UI thread for add-ins - can remain responsive throughout the asynchronous method's execution.  -->
**async** 修飾子は、メソッドを非同期としてマークするために使用され、同じメソッドが内部敵に **await** 演算子を使用することを示します。await 演算子は、呼び出し側が非同期メソッドの "完了" (具体的には、返された _task_ が完了するまで) の間、 _non-blocking_ 待機をしたいときに、各非同期メソッドに "追加 "されます。 各 "waited" コールはノンブロッキングのため、呼び出し側のスレッド (通常はアドインの UI スレッド) は、非同期メソッドの実行中もレスポンスを維持できます。

<!-- The await operator, as we will see, is an incredibly powerful and versatile construct for asynchronous programming and it is always paired with as async modifier on the containing method. Our modified example using async and await is shown below: -->
後述するように、await 演算子は非同期プログラミングのための非常に強力で多彩な構成要素であり、包含するメソッドの async 修飾子と常にペアになっています。async と await を使った例を以下に示します:

```cs
internal class SelectCountyAsyncButton : Button {

  //select the county of Kent. Zoom to its extent
  //Note the addition of the 'async'
  protected async override void OnClick() {/
    //Create the GP parameters
    var values = new string[] { "TerritorialStats_3", "NEW_SELECTION", "name = 'Kent CC'" };
    //Execute the GP Tool - we await it's execution.
    //UI remains responsive
    await Geoprocessing.ExecuteToolAsync("SelectLayerByAttribute_management", values);
    //Zoom to selection only when ExecuteToolAsync has completed
    await MapView.Active.ZoomToSelectedAsync(new TimeSpan(0, 0, 3));
  }
}

```

<!-- With the addition of the async and await (i.e. the "non-blocking" wait), the improved code now executes as expected. The selection completes first while the add-in does a non-blocking wait. The Pro UI remains responsive (it is not frozen or "blocked"). The zoom to select executes second and consistently zooms to the extent of the selected feature. -->
async と await (つまり "ノンブロッキング" な待機) を追加することで、改良されたコードは期待通りに実行されるようになりました。フィーチャ選択は最初に完了し、アドインはノンブロッキングで待機します。ArcGIS Pro の UI は応答性を維持しています (フリーズしたり "ブロック" されたりしません)。ズームは 2 番目に実行され、選択フィーチャの範囲に一貫してズームします。

<!-- ### Returned Values from Asynchronous Functions -->
### 非同期関数からの戻り値

<!-- Asynchronous functions return values to the caller using a return type of Task&lt;result&gt; (read as "Task of 'result'" or "Task of type of 'result'") where "result" represents the type of the returned value. The returned value is contained within the task's [Task.Result](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1.result) property (note: for an asynchronous function that returns just 'Task' there is no returned result and Task.Result is null). -->
非同期関数は、Task&lt;result&gt; ("'result' の Task" または "'result' 型の Task" と読み替えられます) という戻り値の型を使って、呼び出し元に値を返します (result は戻り値の型を表します)。 戻り値は、タスクの [Task.Result](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1.result) プロパティに格納されています。(注記: "Task" のみを返す非同期関数の場合、返される結果はなく、Task.Result は null です)。

<!-- Task.Result should **not** normally be accessed directly until the task has completed. Task.Result is a **blocking** property. Accessing it before the task is finished will block the caller until the task completes and the result value becomes available. Luckily, the keyword **await** we are using to perform a non-blocking wait on the task has the additional benefit of automatically resolving the returned value without having to extract it from the returned Task.Result property. -->
タスクが完了するまでは、通常 Task.Result に直接アクセスしてはいけません。Task.Result は **ブロッキング** プロパティです。タスクが完了する前にアクセスすると、タスクが完了して結果の値が利用可能になるまで呼び出し側がブロックされます。幸いなことに、タスクをノンブロッキングで待機するために使用しているキーワード **await** には、返された Task.Result プロパティから戻り値を抽出しなくても、戻り値を自動的に解決するという利点があります。

<!-- This is illustrated in the example below: -->
これは、以下の例で示されています。

```cs
 //Assume this async function returns an int representing some kind of count
 //Note the return type of 'Task<int>'- "Task of 'int'"
 public Task<int> GetCountOfFeaturesAsync(FeatureLayer featureLayer) { ... }

 //We are calling 'GetCountOfFeaturesAsync' from the UI...perhaps via a button click

 //Attempt 1 - add-in consumes the method to "get" the count...
 //no await is being used
 var count = GetCountOfFeaturesAsync(parcelLayer);
 //This compiles but use of "var" masks the fact that our "count" local
 //variable is actually set to Task<int> -not- int. The method is also not
 //being awaited...most likely, the add-in developer forgot to add the await...

 //Attempt 2 - using Task.Result directly
 var task = GetCountOfFeaturesAsync(parcelLayer);
 var count = task.Result;
 //This approach works - but - should generally be avoided. Accessing
 //Task.Result before the task has finished _blocks_ the UI

 //Attempt 3 - using await
 var count = await GetCountOfFeaturesAsync(parcelLayer);
 //This is the preferred method. Await does a non-blocking wait _and_ resolves
 //the Task.Result automatically. 'count' will contain the returned value when the
 //task completes.
```

<!-- ### Exception Handling -->
### 例外処理

<!-- Part of the problem faced by the .NET Task infrastructure is how to propagate an unhandled exception back to the calling thread (typically the UI). To propagate an exception, the Task infrastructure wraps it in an [AggregateException](https://docs.microsoft.com/en-us/dotnet/api/system.aggregateexception?view=netframework-4.8) class. AggregateExceptions can also be nested if an attached child Task throws an exception that is propagated to its parent Task (which wraps _that_ AggregateException in its own AggregateException and so on) but this is a very unlikely scenario for an add-in given that most add-ins will not be using a "System" Task but the Pro "QueuedTask" which runs all its operations on a single thread. -->
.NET タスク インフラストラクチャ が直面する問題の 1 つは、未処理の例外を呼び出し元のスレッド (通常は UI) に戻す方法です。タスク インフラストラクチャはその例外を [AggregateException](https://docs.microsoft.com/en-us/dotnet/api/system.aggregateexception?view=netframework-4.8) クラスでラップすることでスレッドに戻します。アタッチされた子タスクが親タスクに伝播される例外が発生した場合、AggregateExceptions をネストすることもできます (AggregateException を独自のAggregateException などでラップします)。ただし、ほとんどのアドインは "System" タスクではなく、すべての処理を 単一のスレッドで実行する ArcGIS Pro の "QueuedTask" を使用しているため、アドインでこのようなシナリオが発生する可能性は非常に低いと言えます。

<!-- The unhandled exception(s) wrapped in the AggregateException are contained in its **AggregateException.InnerExceptions** property.  AggregateException.InnerExceptions can be enumerated to access the original exception(s) that were thrown. However, unless the caller is _awaiting_ the task that is running (or using Task.Wait which is a blocking wait), the AggregateException from the Task will **not** be propagated to the caller until the Task is garbage collected. This can lead to some seemingly strange behavior where an operation has since completed (eg from a Button click) and a second or two later, the AggregateException is thrown.  -->
AggregateException にラップされた未処理の例外は、**AggregateException.InnerExceptions** プロパティに含まれています。AggregateException.InnerExceptions を列挙することで、発生元の例外にアクセスできます。ただし、呼び出し側が実行中のタスクを _待機_ していない限り (あるいは Task.Wait を使ってブロッキング待ちをしていない限り)、タスクからの AggregateException は、タスクがガベージ コレクションされるまで呼び出し側には **伝わりません**。これにより、操作が完了した後 (例: ボタンのクリック) 1～2秒後に AggregateException が発生するという、一見奇妙な動作が発生する可能性があります。

<!-- Fortunately, await, once again, comes to the rescue. When a task is being awaited, any unhandled exception gets propagated back to the caller while the operation is executing and is automatically extracted from the `AggregateException.InnerExceptions` property by the await and thrown. This means add-in code using async and await can use normal try/catch semantics to handle exceptions thrown from asynchronous methods in the usual way.   -->
タスクが await されている場合、未処理の例外は、操作の実行中に呼び出し側に伝わり、await によって自動的に `AggregateException.InnerExceptions` プロパティから抽出され、発生します。つまり、async と await を使用するアドイン コードは、通常の try/catch を使用して、非同期メソッドから発生した例外を通常の方法で処理できます。

<!-- The following code example illustrate some different scenarios and related exception behaviors from asynchronous methods in an add-in: -->
以下のコード例では、アドインの非同期メソッドによる様々なシナリオと関連する例外動作を示しています。

```cs

 //We are calling 'DoWorkAsync' from the UI thread via a button click

 //Scenario 1. The Task is not awaited...the "catch" will never catch an exception.
 //Not recommended
 try {
   DoWorkAsync(...);
 }
 catch(Exception ex) {
   //This code will never be hit
   ...
 }
 //Because we are not awaiting the asynchronous method, the add-in code will
 //exit the scope of the try/catch the moment after DoWorkAsync() is called. Any
 //exception thrown within DoWorkAsync will be propagated _after_ the returned task
 //is garbage collected (which could be at a much later point in time depending on
 //how long DoWorkAsync runs before failing ...)

 ...

 //Scenario 2. use Task.Wait. Not recommended as it is a blocking wait
 try {
  DoWorkAsync(...).Wait();//ditto for DoWorkAsync().Result
 }
 catch(AggregateException ae) {
   //access unhandled exception(s) via the InnerExceptions property...
   foreach(var ex in ae.InnerExceptions) {
     ...
 //Because we are waiting for the task to complete, the add-in remains
 //within the scope of the try/catch. We can catch AggregateException and
 //enumerate 'InnerExceptions' to retrieve the thrown exception.
 //However, we are blocking the UI
 ...

 //Scenario 3. Await the Task. This is the recommended approach.
 try {
  await DoWorkAsync(...);//non-blocking wait
 }
 catch(InvalidOperationException ioe) {
   //await "unwraps" the unhandled exception which we can catch
   //directly
     ...
 //Because we are awaiting the task, we remain within the scope
 //of the try/catch while DoWorkAsync() is executing and can catch
 //the relevant exception type(s). Notice we do not need to
 //handle 'AggregateException'...

```

<!-- ### Progress and Cancellation -->
### Progress and Cancellation

<!-- Use of Progressors and _Cancelable_Progressors are covered in detail within [ProConcepts-Framework, Progress and Cancellation](ProConcepts-Framework#progress-and-cancellation). This section primarily augments that material with a discussion on the use of CancellationTokenSource and CancellationToken. -->
プログレッサとキャンセラブル プログレッサの使用については、[ProConcepts-Framework, Progress and Cancellation](ProConcepts-Framework#progress-and-cancellation) で詳しく説明しています。このセクションでは、主に CancellationTokenSource と CancellationToken の使用について説明し、その資料を補完します。

<!-- Note: The default for showing no progress or no cancellation with an asynchronous method that requires a Progressor parameter is to use the built-in static [Progressor.None](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10977.html) (or CancelableProgressor.None). Additionally, display of the progressor is suppressed whenever running in the debugger to prevent the progressor dialog interfering with the Visual Studio debugger UI thread and vice versa. The display of the progressor can be controlled with an overload of the ProgressorSource [constructor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10989.html) that takes a `delayedShow` parameter. Setting "delayedShow=**true**" delays dialog visibility if the Task completes quickly. Setting "delayedShow=**false**" (default) means there is no delay and the progressor is shown immediately. -->
注記: Progressor パラメーターを必要とする非同期メソッドで進捗状況を表示しない、またはキャンセルしない場合のデフォルトは、組み込みの静的な [Progressor.None](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10977.html)(または CancelableProgressor.None) を使用します。また、プログレッサ ダイアログが Visual Studio デバッガーの UI スレッドに干渉するのを防ぐために (その逆も同様に)、デバッガーで実行している際はプログレッサの表示が抑制されます。プログレッサの表示は、ProgressorSource [コンストラクタ](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10989.html) をオーバーロードし `delayedShow` パラメーターを扱うことで制御できます。"delayedShow = **true**" を設定すると、タスクが早く完了した場合にダイアログの表示を遅らせることができます。"delayedShow = **false**" (デフォルト) を設定すると、遅延がなく、ダイアログがすぐに表示されます。

<!-- **CancellationTokenSource and CancellationToken** -->
**CancellationTokenSource と CancellationToken**

<!-- The .NET TAP API provides a non-visual, built-in cancellation mechanism that uses a [CancellationTokenSource and a CancellationToken](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads). The CancellationTokenSource provides the cancellation "trigger" or initiator whereas the CancellationToken provides the listener to allow cancellable methods to 'observe' if, or when, they have been cancelled. The CancellationTokenSource contains its associated CancellationToken within a `CancellationTokenSource.Token` property. -->
.NET の TAP API では、[CancellationTokenSource and a CancellationToken](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads) を使った、非視覚的な組み込みのキャンセル メカニズムを提供します。CancellationTokenSource は、キャンセルの "トリガー" またはイニシエーターを提供し、一方、CancellationToken は、キャンセル可能なメソッドがキャンセルされたかどうかを "監視" するためのリスナーを提供します。CancellationTokenSource には、`CancellationTokenSource.Token` プロパティに関連する CancellationToken が含まれています。

<!-- To use a CancellationTokenSource, add-ins either instantiate a CancellationTokenSource directly, usually holding on to it as a class-level instance variable, or instantiate a CancelableProgressorSource which comes with a ready-made CancellationTokenSource property "built-in". The add-in can pass the CancellationTokenSource.Token to any asynchronous method that consumes it* (and that the add-in may wish to cancel). The add-in cancels the source by calling `CancellationTokenSource.Cancel()`. This sets the [CancellationToken.IsCancellationRequested](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.iscancellationrequested?view=netframework-4.8) property **true** allowing listeners (the executing asynchronous operation(s) in this case) to determine whether or not they have been cancelled. -->
CancellationTokenSource を使用するには、アドインは CancellationTokenSource を直接インスタンス化し、通常はクラス レベルのインスタンス変数として保持するか、CancellationTokenSource プロパティが "組み込み" されている CancelableProgressorSource をインスタンス化します。アドインは、アドインは、CancellationTokenSource.Token を消費する任意の非同期メソッドに渡すことができます*(そしてアドインがキャンセルしたい場合があります)。アドインは、`CancellationTokenSource.Cancel()` を呼び出してソースをキャンセルします。これにより、[CancellationToken.IsCancellationRequested](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.iscancellationrequested?view=netframework-4.8) プロパティが **true** に設定され、リスナー (この場合は実行中の非同期操作) がキャンセルされたかどうかを判断できるようになります。

<!-- It is the asynchronous operation's responsibility to periodically check the CancellationToken's cancellation status. Cancelled operations can choose to simply exit or, more commonly, they perform necessary clean-up and throw an [OperationCancelledException](https://docs.microsoft.com/en-us/dotnet/api/system.operationcanceledexception?view=netframework-4.8) which add-ins should be prepared to catch and handle. -->
CancellationToken のキャンセル ステータスを定期的にチェックするのは、非同期オペレーションの責任です。キャンセルされたオペレーションは、単に終了するか、より一般的には、必要なクリーンアップを実行して [OperationCancelledException](https://docs.microsoft.com/en-us/dotnet/api/system.operationcanceledexception?view=netframework-4.8) をスローするかを選択できます。アドインはこれをキャッチして処理する準備が必要です。

<!-- Add-ins should dispose of the CancellationTokenSource after use, especially if it has been cancelled. Once cancelled, a CancellationTokenSource cannot be "un-cancelled" and re-used. The general pattern looks like this: -->
アドインは、特にキャンセルされている場合は、使用後に CancellationTokenSource を破棄する必要があります。 キャンセルされると、CancellationTokenSource を "キャンセル解除" して再利用できません。一般的なパターンは次のようになります:

```cs
 //class level variable - perhaps in the module or view model of a dockpane
 private CancellationTokenSource _cts = null;

 //A cancel command bound to a "Cancel" button on a dialog or dockpane
 public ICommand CancelCmd {
      get  {
        if (_cancelCmd == null) {
          _cancelCmd = new RelayCommand(() => {
	   //Request cancellation.
	   _cts?.Cancel();
           }, () => _cts != null, true, false);
        }
        return _cancelCmd;
   ...

 //Runs the cancellable operation - called directly from a 'Start'
 //button or similar...
 private async void DoWorkAsync() {
    _cts = new CancellationTokenSource();
    try {
      await RunCancelableProgressAsync(_cts.Token);
    }
    catch (OperationCanceledException e) {
      //we were cancelled - take appropriate action
    }
    finally {
      _cts = null;//Dispose of any old source
    }
 }

 //The Cancellable operation elsewhere in the add-in...
 //Consumes a CancellationToken
 public Task RunCancelableProgressAsync(CancellationToken token) {
    return QueuedTask.Run(()=> {
      ...
      while(stillWorking) {
        //Doing work
        ...
        //Check cancellation
        if (token.IsCancellationRequested) {
           //we are cancelled - so we can either simply exit....
           stillWorking = false;//or "break", etc.
           ...
           //...or... we can terminate throwing an
          //OperationCanceledException
          token.ThrowIfCancellationRequested();
        }
      }
   }
 }

```

<!-- >&#42;Note: cancelable async functions that consume a CancelableProgressorSource can always grab the CancellationTokenSource from the progressor to obtain the CancellationToken. -->
>&#42;注記: CancelableProgressorSource を消費するキャンセル可能な非同期関数は、常にプログレッサから CancellationTokenSource を取得して、CancellationToken を取得できます。

<br/>
<br/>

<!-- ## Synchronous methods -->
## 同期メソッド

<!-- The majority of methods in the Pro API are synchronous and most all of the Pro synchronous methods require that they are run on the special Pro worker thread called the MCT. Synchronous methods that require the Pro worker thread are marked, in Intellisense, and the API reference, with "This method must be called on the MCT. Use QueuedTask.Run". -->
ArcGIS Pro API のメソッドの大部分は同期型で、同期型メソッドのほとんどすべては、MCT と呼ばれる特別な ArcGIG Pro のワーカー スレッド上で実行する必要があります。ArcGIS Pro ワーカー スレッドを必要とする同期メソッドは、Intellisense および API リファレンスで、"This method must be called on the MCT. Use QueuedTask.Run (このメソッドは MCT で呼び出す必要があります。QueuedTask.Run を使用してください)" と記載されています。

![call_on_mct.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/call_on_mct.png)

<!-- This tells the developer that the method must be executed (within an operation) within the context of a QueuedTask.Run. The QueuedTask.Run (and BackgroundTask.Run) returns a task to the caller when it is invoked that can be awaited while it completes. -->
これは、QueuedTask.Run のコンテキスト内でメソッドを (操作の中で) 実行する必要があることを開発者に通知しています。QueuedTask.Run (および BackgroundTask.Run) は、呼び出された際に呼び出し元にタスクを返し、完了するまで待機できます。

<!-- The initial mistake add-in developers can make when first working with the Pro API is to attempt to call synchronous methods directly in their add-in logic without wrapping them in a QueuedTask.Run. This will result in a `ArcGIS.Core.CalledOnWrongThreadException` exception* when the first API method that requires the MCT is called. This error is easily fixed by wrapping the appropriate methods in a QueuedTask.Run which is the subject of the next section. -->
アドイン開発者が ArcGIS Pro API を初めて使用する際に陥りやすいミスは、同期メソッドを QueuedTask.Run でラップせずに、アドイン ロジック内で直接呼び出すことです。これにより、MCT を必要とする最初の API メソッドが呼び出されたときに、`ArcGIS.Core.CalledOnWrongThreadException` 例外* が発生します。このエラーは、適切なメソッドをQueuedTask.Run でラップすることで簡単に修正できます。次のセクションで説明しています。

<!-- >&#42; It is not intended that the CalledOnWrongThreadException occur in production code. The exception is provided as a debugging aid to inform developers that they are using the wrong thread to invoke the method. It is assumed that this condition would be fixed in the normal course of development. -->
>&#42; CalledOnWrongThreadException が本番環境で発生することは意図していません。この例外は、メソッドの呼び出しに間違ったスレッドを使用していることを開発者に知らせるためのデバッグ補助として提供されています。この状態は、通常の開発過程で修正されることを想定しています。

<!-- ### Using QueuedTask -->
### QueuedTask の使用

<!-- The most common syntax for invoking synchronous methods with a QueuedTask.Run is to use what is known as an "anonymous" function or delegate or "[lambda](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions)". A lambda that does not return a value is defined as an ['Action'](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=netframework-4.8) whereas a lambda that does return a value is defined as a ['Func'](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=netframework-4.8). QueuedTask.Run (and BackgroundTask.Run) accept both types meaning that add-in developers can choose to return a value from their lambdas to the caller, or not, as needed*. Lambdas can also be parameterized to accept arguments though that is not common. -->
QueuedTask.Runを使用して同期メソッドを呼び出すための最も一般的な構文は、"無名" 関数やデリゲート、または "[ラムダ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions)" と呼ばれるものを使用することです。値を返さないラムダは ['Action'](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=netframework-4.8) として定義され、値を返すラムダは ['Func'](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=netframework-4.8) として定義されます。QueuedTask.Run (および BackgroundTask.Run) は両方のタイプを受け入れます。つまり、アドイン開発者は、必要に応じて、ラムダから呼び出し元に値を返すかどうかを選択できます*。ラムダは、引数を受け入れるようにパラメーター化できますが、それは一般的ではありません。

<!-- The general syntax for using a lambda with the QueuedTask* is as follows (although not explicitly mentioned, the "general" syntax is pretty much the same for use with a BackgroundTask.Run as well): -->
QueuedTask* でラムダを使用するための一般的な構文は次のとおりです (明示的には言及されていませんが、"一般的な" 構文は、BackgroundTask.Run で使用する場合もほぼ同じです):

```cs

 Task t = QueuedTask.Run(() => {
    //code goes here
    ...
 });

 //Though this is the more common syntax - rather than assigning the returned
 //task into a local variable we simply await it - same as we did with asynchronous
 //methods in the preceding section
 await QueuedTask.Run(() => {
    //code goes here
    ...
 });

```
<!-- The lambda is defined by the `() => { ... }` syntax placed within the scope of the QueuedTask.Run. Parameters, if there were any, would be added to the "()" parentheses of the lambda like so: `(x_val, y_val) => { ... }`. Notice that a type specifier is not required for the parameters. It is inferred from their _type_. As we have seen with asynchronous methods, the returned task can be awaited. -->
ラムダは、QueuedTask.Run のスコープ内に配置された `() => {...}` 構文によって定義されます。パラメーターがある場合は、ラムダの "()" 括弧に次のように追加されます: `(x_val, y_val) => {...}`。パラメータに型指定は必要ないことに注意してください。型指定はパラメーターの _type_ から推測されます。非同期メソッドで見てきたように、返されるタスクを待つことができます。

<!-- >&#42;Add-in developers do not always have to "package" their add-in into a lambda. Custom methods can also be used in-lieu of anonymous delegates. A lambda is simply convenient because it keeps the "worker code" within the same function rather than being 'housed' in a separate method. -->
>&#42;アドイン開発者は、必ずしもアドインをラムダに "パッケージ化" する必要はありません。匿名デリゲートの代わりにカスタム メソッドを使用することもできます。ラムダが便利なのは、"ワーカー コード" を別のメソッドに "格納" するのではなく、同じ関数内に維持できるからです。

<!-- We will use the following example workflow to illustrate the use of QueuedTask.Run. We assume an add-in developer has implemented the following code to select all selectable features within the current map extent whenever the containing 'SelectFeaturesButton' is clicked: -->
以下のワークフロー例を使用して、QueuedTask.Run の使用方法を説明します。アドイン開発者が、"SelectFeaturesButton" がクリックされるたびに、現在のマップ範囲内の選択可能なフィーチャをすべて選択するための、以下のコードを実装していることを前提としています。

```cs
///<summary>Select all visible and selectable features within the "middle" of
///the current view extent</summary>
internal class SelectFeaturesButton : Button {

  protected override void OnClick() {
     Envelope selExtent = null;
     if (MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.Map) {
        var extent = MapView.Active.Extent;
        selExtent = extent.Expand(-0.25, -0.25, true);
        MapView.Active.SelectFeatures(selExtent);
     }
     else if (MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneGlobal ||
      MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneLocal) {
        //get the extent in pixels
        var sz = MapView.Active.GetViewSize();
        var builder = new EnvelopeBuilder() {
            XMin = 0,
            YMin = sz.Height,
            XMax = sz.Width,
            YMax = 0
        };
        selExtent = builder.ToGeometry().Expand(-0.25, -0.25, true);
        MapView.Active.SelectFeatures(selExtent);
     }
  }
}

```

<!-- When the add-in developer does an initial debug of the code, the developer immediately gets a CalledOnWrongThreadException exception thrown: -->
アドイン開発者がコードの初期デバッグを行うと、すぐに CalledOnWrongThreadException 例外が発生します:

![call_on_mct2.png](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Framework/call_on_mct2.png)


<!-- On examination of the code, we notice that the developer forgot to wrap his or her add-in code in a QueuedTask. Therefore the add-in is (accidentally) attempting to execute all of the Pro API methods on the UI thread which causes the exception to be thrown. MapView.Active.SelectFeatures, the EnvelopeBuilder property setters, and EnvelopeBuilder.ToGeometry method all require the use of the MCT and must be invoked within a QueuedTask.Run. Executing any one of them on the UI thread will throw a CalledOnWrongThreadException. -->
コードを確認すると、開発者がアドインのコードを QueuedTask でラップするのを忘れていることがわかります。そのため、アドインは (誤って) UI スレッド上で ArcGIS Pro API のメソッドをすべて実行しようとしてしまい、これが例外発生の原因となっています。MapView.Active.SelectFeatures、EnvelopeBuilder の setter プロパティ、および EnvelopeBuilder.ToGeometry メソッドは、すべて MCT を使用する必要があり、QueuedTask.Run 内で呼び出す必要があります。これらのいずれかを UI スレッド上で実行すると、CalledOnWrongThreadException が発生します。

<!-- To fix this oversight, the developer add-in developer changes his or her code to use a QueuedTask.Run for all methods that require it, wrapping each respective call in its own lambda: -->
この問題を解決するために、アドイン開発者は、QueuedTask.Run を必要とするすべてのメソッドに QueuedTask.Run を使用するようにコードを変更し、それぞれの呼び出しを独自のラムダでラップします:

```cs
///<summary>Select all visible and selectable features within the "middle" of
///the current view extent</summary>
internal class SelectFeaturesButton : Button {

  //Notice addition of 'async' and 'await'...
  protected async override void OnClick() {
      Envelope selExtent = null;
     if (MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.Map) {
        var extent = MapView.Active.Extent;
        selExtent = extent.Expand(-0.25, -0.25, true);
        //SelectFeatures must be run on the MCT.
        await QueuedTask.Run(() => {
           MapView.Active.SelectFeatures(selExtent);
        });
     }
     else if (MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneGlobal ||
      MapView.Active.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneLocal) {
        //get the extent in pixels
        var sz = MapView.Active.GetViewSize();
        //EnvelopeBuilder must be run on the MCT.
        await QueuedTask.Run(()=> {
          var builder = new EnvelopeBuilder() {
            XMin = 0,
            YMin = sz.Height,
            XMax = sz.Width,
            YMax = 0
           };
           selExtent = builder.ToGeometry().Expand(-0.25, -0.25, true);
        });
        //SelectFeatures must be run on the MCT.
        await QueuedTask.Run(() => {
           MapView.Active.SelectFeatures(selExtent);
        });
     }
  }
}

```

<!-- "Technically", with regards to the above example, the developer has now satisfied the requirements of the API by using a QueuedTask.Run to submit the relevant operations that require it to the MCT. The code executes "as advertised". However, this implementation is not optimal. Even though the API states that these methods do indeed _require_ the use of the MCT, it does not literally mean that each method requires the use of the MCT _individually_ (i.e. within separate lambdas). -->
"技術的には"、上記の例に関して、開発者は QueuedTask.Run を使用して API の要件を満たし、それを必要とする関連操作を MCT に送信します。ただし、この実装は最適ではありません。API は、これらのメソッドが実際に MCT の使用を "必要" だと述べていますが、各メソッドが個別に (つまり個別のラムダ内で) MCT の使用を必要とすることを文字通り意味するわけではありません。

<!-- Instead, we should consolidate the sequence of API methods into a single lambda (whenever possible) like so: -->
代わりに、API メソッドのシーケンスを (可能な限り) 単一のラムダに統合する必要があります:

```cs
 //Avoid this...
 await QueuedTask.Run(() => {
    method1(...);
 });
 await QueuedTask.Run(() => {
    method2(...);
 });
 await QueuedTask.Run(() => {
    method3(...);
 });

 //Prefer this...
 await QueuedTask.Run(() => {
    method1(...);
    method2(...);
    method3(...);
 });

```

<!-- There is also a small overhead associated with constructing a QueuedTask.Run which, although minimal, can add up when the QueuedTask is being invoked within a loop. This is another reason to favor consolidation of code into a single lambda: -->
また、QueuedTask.Run を構築する際にわずかなオーバーヘッドが発生しますが、ループ内で QueuedTask が呼び出されている場合には、このオーバーヘッドが大きくなる可能性があります。これも、コードを 単一のラムダにまとめることを推奨する理由です:

```cs
 //Avoid this...
 foreach(var some_item in ...) {
   await QueuedTask.Run(() => { //QTR inside the loop
     //do work
   });
 }

 //Prefer this...
 await QueuedTask.Run(() => { //QTR outside the loop
    foreach(var some_item in ...) {
     //do work
    }
 });
```


<!-- Another modification we can make is to capture the state of the active view **before** we invoke the lambda: -->
もう一つの修正点は、ラムダを起動する **前** にアクティブなビューの状態をキャプチャすることです:

```cs
  var mv = MapView.Active;//capture the active view state
  //use "mv"...
```

<!-- Though straightforward in appearance, use of `MapView.Active` could occasionally result in an exception within the application.  Conceivably, previously queued operations may be running on the MCT when our selection logic is invoked, and these need to complete before our operation can start executing. -->
見た目にはわかりやすいですが、`MapView.Active` を使用すると、アプリケーション内で例外が発生することがあります。おそらく、選択ロジックが呼び出されたときに、以前にキューに入れられた操作が MCT で実行されている可能性があり、操作の実行を開始する前にこれらを完了する必要があります。

<!-- Even though this is an edge case, it is possible for the application state to change between the time our add-in code is invoked and the QueuedTask.Run actually runs. For example, the active view may get changed to a table or the view pane may be closed before our lambda executes. If so, `MapView.Active` could become null resulting in an exception. Although not technically _required_, it can help to rugged-ize your add-in code by using local variables to capture snapshots of the application state. Application state captured in local variables before the lambda is called won’t change out from under you. -->
これはエッジ ケースですが、アドイン コードが呼び出されてから、QueuedTask.Run が実際に実行されるまでの間に、アプリケーションの状態が変化する可能性があります。例えば、ラムダが実行される前に、アクティブなビューがテーブルに変更されたり、ビュー ペインが閉じられたりする場合があります。 その場合、`MapView.Active` が null になり、例外が発生する可能性があります。技術的には _必須_ ではありませんが、ローカル変数を使用してアプリケーションの状態のスナップショットをキャプチャすることにより、アドイン コードを堅牢にできます。ラムダが呼び出される前にローカル変数にキャプチャされたアプリケーションの状態は、あなたの下から変更されることはありません。

<!-- This is the code example, now consolidated into a single lambda and application state captured into a local variable: -->
これはコードの例ですが、単一のラムダに統合され、アプリケーションの状態がローカル変数に取り込まれています:

```cs
///<summary>Select all visible and selectable features within the "middle" of
///the current view extent</summary>
internal class Button1 : Button {

  //Notice addition of 'async' and 'await'...
  protected async override void OnClick() {
      Envelope selExtent = null;
      var mv = MapView.Active;//capture the Mapview state...add null check if needed

     //Consolidate the code into a single QueuedTask.Run.
     await QueuedTask.Run(() => {
       if (mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.Map) {
          var extent = mv.Extent;
          selExtent = extent.Expand(-0.25, -0.25, true);
          mv.SelectFeatures(selExtent);
       }
       else if (mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneGlobal ||
         mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneLocal) {
          //get the extent in pixels
          var sz = mv.GetViewSize();
          var builder = new EnvelopeBuilder() {
            XMin = 0,
            YMin = sz.Height,
            XMax = sz.Width,
            YMax = 0
          };
          selExtent = builder.ToGeometry().Expand(-0.25, -0.25, true);
          mv.SelectFeatures(selExtent);
       }
    });//end of the QueuedTask.Run lambda
  }
}

```

<!-- Note: as there is no code following the QueuedTask.Run in our example, the 'await' is not strictly necessary. Notice too that the OnClick returns **void** but can still be marked "async". Asynchronous methods that are marked void are very common when associated with events or methods tied directly to the UI (as it the case here). -->
注記: この例では QueuedTask.Run の後にコードがないため、"await" は厳密には必要ありません。また、OnClick は **void** を返しますが、"async" と表示できます。void とマークされた非同期メソッドは、UI に直接関連付けられたイベントやメソッドに関連付けられており、非常によく見られます (今回のケースのように)。

<!-- ### Exception Handling -->
### 例外処理

<!-- Exception handlers within a lambda need no special treatment. Unless an asynchronous method is executing within a lambda that is not being awaited, the normal pattern of try/catch/finally can be used as needed. To catch an exception outside the lambda, the QueuedTask.Run or BackgroundTask.Run should be awaited within a try/catch block same as was previously described for dealing with exceptions from asynchronous methods. -->
ラムダ内の例外ハンドラーは特別な処理を必要としません。ラムダ内で、待機していない非同期メソッドが実行されていない限り、必要に応じて try/catch/finally の通常のパターンを使用できます。ラムダの外で例外をキャッチするには、前述の非同期メソッドからの例外処理と同様に、try/catch ブロック内で待ち受ける必要があります。ラムダの外で例外をキャッチするには、QueuedTask.Run または BackgroundTask.Run を、前述の非同期メソッドからの例外処理と同様に、try/catch ブロック内で待ち受ける必要があります。

```cs
  await QueuedTask.Run(()=> {
     //"normal" try/catch inside the lambda
     try {
       ...
     }
     catch(InvalidOperationExcepion ioe) { ... }
  });


  try {
   //QTR is awaited!...
   await QueuedTask.Run(()=> ....);
  }
  catch(ArgumentNullException ane) {
    ... etc ...

```

<!-- ### Returning Values from a QueuedTask -->
### QueuedTask からの戻り値

<!-- QueuedTask.Run (and BackgroundTask.Run) provides overloads for lambdas with and without return values (i.e. 'Func' and 'Action' delegates respectively). To return a value from the lamda, therefore, add-in developers simply add the requisite 'return' statement(s), within the lamda, where needed. Return values, as previously discussed in the [Returned Values from Asynchronous Functions](#returned-values-from-asynchronous-functions) section are made available in the Task.Result property which can be 'unwrapped' via an await statement. To assign the returned value into a variable _from_ the Task.Result, add-in developers should use the await operator: -->
QueuedTask.Run (および BackgroundTask.Run) は、戻り値のあるラムダとないラムダ (それぞれ "Func" と "Action" のデリゲート) のオーバーロードを提供します。ラムダから値を返すには、アドインの開発者は、必要な "return" ステートメントをラムダ内の必要な場所に追加するだけです。戻り値は、[非同期関数からの戻り値](#非同期関数からの戻り値) のセクションで説明したように、Task.Result プロパティに格納されており、await ステートメントによって "アンラップ" できます。Task.Result から返された値を変数に代入する場合、アドイン開発者は await 演算子を使用する必要があります。

```cs

 //no return value. QueuedTask is being awaited
 await QueuedTask.Run(() => {
    //do work
 });

 //the value in item_count is returned in the Task.Result.
 //It is assigned into the local variable 'result' when
 //the task completes
 var result = await QueuedTask.Run(() => {
    //do work - return a value
    return item_count;
 });

 //Be aware of this, notice - no await
 //'result' will be assigned a value of type Task<int> and _not_
 //int which may not be what the add-in developer was expecting...
 var result = QueuedTask.Run(() => {
    //do work - return a value
    return item_count;
 });

 //to get the result the task still needs to be awaited...
 var count = await result;

```

<!-- ### Calling Asynchronous Methods Within a QueuedTask -->
### QueuedTask 内での非同期メソッドの呼び出し

<!-- Depending on the characteristics of the given workflow implemented in a lambda, there may be a need to call an asynchronous method _within_ the lambda. The same rules apply as for invoking an asynchronous method from the UI thread. Namely, the asynchronous method should be awaited if the intent is to do a non-blocking wait while the method completes. Using an await requires an 'async' modifier be placed on the QueuedTask.Run lambda*: -->
ラムダで実装されているワークフローの特性によっては、ラムダ内で非同期メソッドを呼び出す必要がある場合があります。UI スレッドから非同期メソッドを呼び出す場合と同じルールが適用されます。つまり、メソッドが完了するまでノンブロッキングの待機の実行が目的の場合は、非同期メソッドを待機する必要があります。await を使用するには、QueuedTask.Run のラムダ* に 'async' 修飾子を付ける必要があります:

```cs

 //execute a QueuedTask that contains an asynchronous method
 //note the 'async' modifier on the lambda
 await QueuedTask.Run( async () => {
    ...
    //async method within the lambda is awaited...
    var result = await FooAsync(...);
   ...
 });

```

<!-- >&#42;Nested QueuedTasks, within a "parent" QueuedTask, are in-lined meaning they act as if they were each an **ordinary synchronous function**  and async and await (on nested QueuedTasks) are not actually needed (recall - all QueuedTasks run on the MCT, one at a time, in order of execution. Nested QueuedTasks are no different). However, unless you are confident that a nested asynchronous method is using a QueuedTask, there is no downside to using async and await repetitively 'recipe-style' except in the slightly more complex syntax that results in the enclosing lambda from their use. -->
>&#42;ネストされた QueuedTask は、"親" の QueuedTask の中で、あたかもそれぞれが **通常の同期関数** であるかのように動作し (ネストされた QueuedTask の) asyncや await は実際には必要ありません (すべての QueuedTask は MCT 上で 1 つずつ、順番に実行されます。ネストした QeuedTask も同様です)。ただし、ネストされた非同期メソッドが QueuedTask を使用していると確信できない限り、"async" と "await" を繰り返し 'recipe-style' で使用することにマイナス面はありません。

<br/>
<br/>

<!-- ## Developing Custom Methods -->
## カスタム メソッドの開発

<!-- Add-in developers often find it useful to create their own libraries of classes and methods - especially utility and helper functions that wrap re-usable workflows. The suggested pattern for add-in developers is to follow the same conventions as the API - namely: write predominantly synchronous methods and provide asynchronous alternatives as needed. -->
アドイン開発者は、クラスやメソッド、特に再利用可能なワークフローをラップするユーティリティやヘルパー関数の独自のライブラリを作成すると便利です。アドイン開発者に推奨されるパターンは、API と同じ規則に従うことです。つまり、主に同期メソッドを記述し、必要に応じて非同期の代替メソッドを提供します。

<!-- Assume, for the following discussion, that we have the same selection and zoom workflow from the previous section that we want to 'convert' into a synchronous and asynchronous method. -->
以下の説明では、前のセクションで説明した、選択とズームのワークフローを、同期と非同期メソッドに "変換" することを想定しています。

<!-- ### Synchronous Methods -->
### 同期メソッド

<!-- To be synchronous, an add-in method ideally does not contain any asynchronous code* and cannot return a type of Task. -->
アドインのメソッドが同期型であるためには、理想的には非同期型のコード* を含まず、Task 型を返すことはできません。

<!-- This is our initial workflow consolidated into a synchronous method. It has three parameters, one of type MapView and the other two are for how the extent will be expanded. The method returns the selection results to the caller: -->
これは、同期メソッドに統合された最初のワークフローです。これには 3 つのパラメーターがあります。1 つは MapView 型で、他の 2 つは選択範囲の拡張についてです。このメソッドは、選択結果を呼び出し元に返します:

```cs

 //Synchronous utility method
 public Dictionary<BasicFeatureLayer,List<long>> SelectFeaturesWithViewExtent(
                                                 MapView mv, double ratio, bool asRatio) {
   Envelope selExtent = null;
   //null check
   if (mv == null) throw new ArgumentNullException(nameof(mv));

   if (mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.Map) {
      selExtent = mv.Extent.Expand(ratio, ratio, asRatio);
   }
   else if (mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneGlobal ||
      mv.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneLocal) {
      //get the extent in pixels
      var sz = mv.GetViewSize();
      var builder = new EnvelopeBuilder() {
            XMin = 0,
            YMin = sz.Height,
            XMax = sz.Width,
            YMax = 0
      };
      selExtent = builder.ToGeometry().Expand(ratio, ratio, asRatio);
   }
   return mv.SelectFeatures(selExtent);
}

```

<!-- There is nothing particularly unique about this code and it can be incorporated into other workflows, as needed, in the usual way - except - it can only be invoked as part of an operation running within a QueuedTask.Run because of the requirements of the underlying Pro API it is consuming. -->
このコードは特にユニークなものでははなく、必要に応じて他のワークフローに組み込むことができます。ただし、消費している基本的な ArcGIS Pro API の要件により、QueuedTask.Run 内で実行される操作の一部としてのみ呼び出すことができます。

<!-- >&#42;This is more a rule of thumb than an absolute. The key is that a method cannot, under any circumstance, be marked as 'async' to be considered synchronous. Therefore, a synchronous method can execute asynchronous code, but to remain synchronous, it just can't await it. -->
>&#42;これは絶対的なものではなく、経験則に近いものです。重要なのは、どのような状況でも、メソッドを "非同期" としてマークして同期と見なすことはできないということです。 したがって、同期メソッドは非同期コードを実行できますが、同期を維持するために、それを待つことはできません。

<!-- #### Thread Checks -->
#### スレッドのチェック

<!-- We may want to add a thread check to our synchronous function, as it is scoped public, if we will not be the only consumer. It is not **required** for custom methods to perform a thread check as the synchronous API methods will take care of throwing an exception if they are called on the wrong thread _anyway_ - however it can provide a useful self-documenting clue to another add-in developer browsing the code. -->
唯一のスレッド消費者ではない場合は、スコープがパブリックであるため、同期関数にスレッド チェックを追加することをお勧めします。同期 API メソッドは、間違ったスレッドで呼び出された場合に例外をスローするように対処するので、カスタム メソッドがスレッド チェックを実行することは **必須** ではありませんが、コードを参照する他のアドイン開発者にとって、自己文書化のための有用な手がかりとなります。


<!-- The QueuedTask provides two static properties add-ins can use to check the thread the code is currently executing on: [QueuedTask.OnGUI](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14880.html) and [QueuedTask.OnWorker](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11011.html) to determine if we are on the UI or MCT respectively. Either will work for our purposes. If we are not on the MCT we will throw a CalledOnWrongThreadException making the thread affinity requirements of our method clear to other developers. Usually, the thread check goes first: -->
QueuedTask には、コードが現在実行されているスレッドをチェックするためにアドインが使用できる 2 つの静的プロパティがあります: [QueuedTask.OnGUI](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14880.html) と [QueuedTask.OnWorker](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic11011.html) で、それぞれ UI と MCT のどちらにいるかを判断します。今回の目的ではどちらでも構いません。MCT 上にいない場合は、CalledOnWrongThreadException をスローして、他の開発者にこのメソッドのスレッド アフィニティ要件を明らかにします。通常、スレッド チェックは最初に行います:

```cs

 public Dictionary<BasicFeatureLayer,List<long>> SelectFeaturesWithViewExtent(
                                           MapView mv, double ratio, bool asRatio) {
   Envelope selExtent = null;

   //self-documenting thread check
   if (!QueuedTask.OnWorker) {
     throw new ArcGIS.Core.CalledOnWrongThreadException();
   }

   //null check
   if (mv == null) throw new ArgumentNullException(nameof(mv));
   ...
}

```

<!-- ### Updating the UI -->
### UI の更新

<!-- In certain cases, custom methods need to update UI element content (such as controls showing progress) on the UI. In WPF, UI element content can only be updated from the UI thread*. THerefore, if our custom method is executing on a background thread (such as QueuedTask or BackgroundTask) we must properly invoke the code that does the update on the UI thread. WPF provides a [Dispatcher](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher?view=netframework-4.8) class specifically for this purpose. -->
特定のケースでは、カスタム メソッドは UI の UI 要素のコンテンツ (進行状況を表示するコントロールなど) を更新する必要があります。 WPF では、UI 要素のコンテンツは UI スレッド* からのみ更新できます。したがって、カスタム メソッドがバックグラウンド スレッド (QueuedTask や BackgroundTask など) で実行されている場合は、UI スレッドで更新を行うコードを適切に呼び出す必要があります。 WPF は、この目的のために特別に[Dispatcher](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher?view=netframework-4.8) クラスを提供します。

<!-- A Dispatcher can be accessed off any WPF UI element but as most of our add-in code will probably be running in a non-visual class like a view model or add-in Module, it will have no ready access to a WPF UI element instance (to access a Dispatcher). However, the Pro application instance _is_ readily available via `FrameworkApplication.Current` and its Dispatcher can conveniently be used for this purpose: -->
Dispatcher は WPF の 任意の UI 要素からアクセスできますが、ほとんどのアドイン コードは、ビュー モデルやアドイン モジュールなどの非ビジュアルクラスで実行される可能性があるため、WPF の UI 要素にすぐにアクセスできません。 インスタンス (Dispatcher にアクセスするため)。 ただし、ArcGIS Pro アプリケーション インスタンスは `FrameworkApplication.Current` を介してすぐに利用でき、その Dispatcher はこの目的に便利に使用できます:

```cs
 //access the Pro application dispatcher to invoke UI updates
 var dispatcher = FrameworkApplication.Current.Dispatcher;
 ...
```

<!-- The WPF Dispatcher object provides two primary method for updating UI elements - [Dispatcher.BeginInvoke](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.begininvoke?view=netframework-4.8) which is asynchronous and [Dispatcher.Invoke](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.invoke?view=netframework-4.8) which is synchronous (and blocks). `BeginInvoke` schedules the given action for execution on the UI and immediately returns control to the add-in. BeginInvoke should not be awaited (as that will "convert" your synchronous method to an asynchronous one). It is, basically, a fire and forget mechanism. If it is important that the UI be exactly in-sync with the add-in code then use `Invoke`. Invoke blocks the caller until the UI has been updated. In practice the use of Invoke should probably be rare. -->
WPF の Dispatcher オブジェクトは、UI 要素を更新するための 2 つの主要なメソッドを提供します - 非同期の [Dispatcher.BeginInvoke](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.begininvoke?view=netframework-4.8) と同期の [Dispatcher.Invoke](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.invoke?view=netframework-4.8) です (そして、ブロックされます)。`BeginInvoke` は、指定されたアクションを UI で実行するようにスケジュールし、すぐに制御をアドインに戻します。BeginInvoke を待機する必要はありません (同期メソッドを非同期メソッドに "変換" するため)。これは基本的に、実行したら忘れるというメカニズムです。UI がアドインのコードと正確に同期していることが重要な場合は、`Invoke` を使用してください。Invoke は、UI が更新されるまで呼び出し元をブロックします。実際には、Invoke を使用することはほとんどないでしょう。

<!-- If your add-in code that does the UI update can run both on the UI and/or a Pro background thread you can test whether or not an Invoke is required using `Dispatcher.CheckAccess()`. [CheckAccess](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.checkaccess?view=netframework-4.8) checks whether or not the current thread is the same thread that is associated with the Dispatcher (the UI thread in our case). If CheckAccess returns true then invoke is **not** needed (as we are on the UI thread). If it return false then an invoke is needed (as we are **not** on the UI thread). -->
UI の更新を行うアドイン コードが UI または ArcGIS Pro バックグラウンド スレッドの両方で実行できる場合は、`Dispatcher.CheckAccess()` を使用して Invoke が必要かどうかをテストすることができます。[CheckAccess](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcher.checkaccess?view=netframework-4.8) は、現在のスレッドが、Dispatcher に関連付けられているスレッド (ここでは UI スレッド) と同じかどうかをチェックします。CheckAccess が true を返した場合、invoke は **必要ありません** (UI スレッドにいるため)。CheckAccess が false を返した場合、invoke が必要になります (**UI スレッドにいないため**)。


<!-- The completed logic looks like this*: -->
完成したロジックは以下のようになります*:

```cs
  //Assume this method does the relevant UI update...
  private void UpdateProgress(...) {
    //whatever "update progress" means - change a counter, text, etc
    ...
    NotifyPropertyChanged("ProgressValue");//Assuming something is bound to this
  }

  //Our method that needs to update the UI
  public void DoWork(...) {
    ...
    //this code is running synchronously but on which thread?
    //check UI access...
    if (FrameworkApplication.Current.Dispatcher.CheckAccess()) {
      //this means we are on the UI thread already
      UpdateProgress(...);//no invoke necessary
    }
    else {
      //this means we are on another thread (usually the MCT)
      //we must invoke progress via the Dispatcher
      FrameworkApplication.Current.Dispatcher.BeginInvoke(
                  (Action)(() => UpdateProgress(...))); //Fire and forget...
    }
    ...
```

<!-- >&#42;For simply communicating "progress" to the user, the [progressor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10970.html) classes provide a pure callback mechanism to update progress at nominal frequencies. -->
>&#42;"進行状況" をユーザーにシンプルに伝達するために、[progressor](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10970.html) クラスは、公称周波数で進行状況を更新するための純粋なコールバック メカニズムを提供します。

<!-- Notice this example is using BeginInvoke (asynchronous) and is *not* awaiting it. The syntax for using BeginInvoke can be somewhat intimidating. The main issue is that, typically, if we want to use the overload that excepts just the anonymous delegate (i.e. our "() => ... " lambda) we have to provide an explicit cast of the lambda to type "Action" otherwise the code will not compile. The cast looks like this: `(Action)(...lambda goes here...)` which leads to the final syntax of `(Action)(() => UpdateProgress(...))`. -->
この例は BeginInvoke (非同期) を使用しており、それを待機していないことに注意してください。BeginInvoke を使用するための構文は、やや複雑になる可能性があります。 主な問題は、通常、匿名デリゲートのみを除くオーバーロードを使用する場合 (つまり、 "() => ..." ラムダ) です。"Action" と入力するには、ラムダの明示的なキャストを提供する必要があります。そうしないと、コードがコンパイルされません。キャストは次のようになります: `(Action)(... lambda going here ...)` これは `(Action)(() => UpdateProgress(...))` の最終的な構文につながります。

<!-- Add-ins can consolidate the UI update logic into a utility method which has the added benefit of simplifying the syntax like so: -->
アドインは、UI の更新ロジックをユーティリティ メソッドに統合することができ、次のように構文を単純化できるという利点があります:

```cs
  //Utility method to consolidate UI update logic
  public void RunOnUIThread(Action action) {
    if (FrameworkApplication.Current.Dispatcher.CheckAccess())
       action();//No invoke needed
    else
       //We are not on the UI
       FrameworkApplication.Current.Dispatcher.BeginInvoke(action);
  }

 //Assume this method does the relevant UI update...
  private void UpdateProgress(...) { ... }

  //Our method that needs to update the UI
  public void DoWork(...) {
    ...
    //Use the utility method...
    Module1.Current.RunOnUIThread(() => UpdateProgess(50, "working..."));
    ...

```

<!-- >&#42;All WPF UI content derives from [DispatcherObject](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcherobject?view=netframework-4.8). DispatcherObjects can only be accessed from the thread on which they were created - often referred to as the owning thread. In most cases, the owning thread for UI content is the UI thread. -->
>&#42;すべての WPF の UI コンテンツは、[DispatcherObject](https://docs.microsoft.com/en-us/dotnet/api/system.windows.threading.dispatcherobject?view=netframework-4.8) から派生しています。 DispatcherObjects には、それらが作成されたスレッドからのみアクセスできます。多くの場合、所有スレッドと呼ばれます。ほとんどの場合、UI コンテンツの所有スレッドは UI スレッドです。


<!-- ### Asynchronous Method Alternatives -->
### 非同期メソッドの代替

<!-- To follow the Pro API pattern, we can choose to provide an asynchronous alternative to our custom "select" method which will allow it to be safely called from the UI thread. In designing our asynchronous method we wrap the synchronous method within a QueuedTask and change the returned type to be a type of "Task". We will add an "Async" suffix to the method name to further differentiate it from its synchronous counterpart though this is not required and is a convention only. Our asynchronous method is implemented as follows: -->
ArcGIS Pro APIのパターンに従うと、カスタムの "select "メソッドに非同期の代替手段を提供し、UI スレッドから安全に呼び出せるようにすることができます。これにより、UI スレッドから安全に呼び出すことができます。非同期メソッドの設計では、同期メソッドを QueuedTask でラップし、返される型を "Task "に変更します。メソッド名に "Async "というサフィックスを付けて、同期メソッドとの差別化を図っていますが、これは必須ではなく、あくまでも慣例です。この非同期メソッドは次のように実装されています:

```cs

  //recall: synchronous method signature
  public Dictionary<BasicFeatureLayer,List<long>> SelectFeaturesWithViewExtent(
       MapView mv, double ratio, bool asRatio) { ... }

  //Asynchronous alternative that wraps the synchronous method
  public Task<Dictionary<BasicFeatureLayer,List<long>>> SelectFeaturesWithViewExtentAsync(
      MapView mv, double ratio, bool asRatio)
  {
       //Wrap the synchronous method in a QueuedTask
       return QueuedTask.Run(() => SelectFeaturesWithViewExtent(mv, ratio, asRatio));
  }

```

<!-- By writing our custom add-in code as predominantly synchronous methods we can easily provide asynchronous alternatives, as needed, simply by wrapping the synchronous methods within a QueuedTask.Run. SelectFeaturesWithViewExtentAsync can now be safely called from the UI thread. -->
カスタム アドインのコードを主に同期メソッドとして記述することで、QueuedTask.Run で同期メソッドをラップするだけで、必要に応じて非同期の代替手段を簡単に提供できます。SelectFeaturesWithViewExtentAsync を UI スレッドから安全に呼び出すことができるようになりました。

<br/>
<br/>

<!-- ## Using BackgroundTask -->
## BackgroundTask の使用

<!-- Most all GIS operations in ArcGIS Pro will be performed on the QueuedTask. However, there are a small number of cases where operations may be suitable to be performed non-modally on a background thread (compatible with use of COM components). These operations may be long running and the add-in developer would like to avoid tying up the QueuedTask for their duration as well as leaving the Pro UI enabled. BackgroundTask executes operations on the Pro background thread pool, which prior to *2.6*, has not been made available to the public API. -->
ArcGIS Pro のほとんどすべての GIS 操作は、QueuedTask で実行されます。ただし、操作をバックグラウンド スレッド上でノンモーダルに実行することが適している場合がいくつかあります (COM コンポーネントの使用と互換性があります)。これらの操作は長時間実行される可能性があり、アドイン開発者はその間 QueuedTask を拘束することを避け、ArcGIS Pro の UI を有効にしたままにしておきたいと考えています。BackgroundTask は、ArcGIS Pro のバックグラウンド スレッド プールで処理を実行しますが、これはバージョン *2.6* 以前はパブリック API では利用できませんでした。

<!-- The Pro background thread pool is divided into normal and high priority parts. The normal priority pool is intended for most operations and is appropriate for moderate to long running operations. The high priority pool is strictly reserved for short duration operations which are computational in nature and do not involve I/O operations. If you are unable to reliably determine if a particular request will be short or long, assume long and use the normal priority pool. Background operation priority is specified via a `ArcGIS.Core.Threading.Tasks.TaskPriority` parameter passed as the first argument to BackgroundTask.Run(). -->
ArcGIS Pro のバックグラウンド スレッド プールは、通常の部分と優先度の高い部分に分けられます。通常の優先度のプールは、ほとんどの操作を対象としており、中程度から長時間実行される操作に適しています。優先度の高いプールは、I/O 操作を伴わない計算機的な性質を持つ短時間の操作のために厳密に確保されています。特定のリクエストが短いか長いかを確実に判断できない場合は、長いと仮定して通常の優先度プールを使用してください。バックグラウンド操作の優先度は、BackgroundTask.Run() の第一引数として渡される  `ArcGIS.Core.Threading.Tasks.TaskPriority` パラメーターで指定します。

<!-- To determine if an operation is suitable for use with the BackgroundTask, as opposed to the QueuedTask, it should meet the following criteria: -->
操作が QueuedTask ではなく BackgroundTask での使用に適しているかどうかを判断するには、次の基準を満たす必要があります:

 <!-- * The operation does not access or alter any Pro state (i.e. no CIM state so no reading/writing of layers, map, styles, layouts, or other project content). It is safe to _read_ the state at the very beginning of the operation but a background operation cannot assume that the application state will remain static once it has started (as it can when within a QueuedTask).
 * The operation does not require any input from the user once running (though a background task can still convey _progress_ to the user through the UI) -->
 * 操作は ArcGIS Pro の状態にアクセスしたり変更したりしません (つまり、CIM の状態がないため、レイヤー、マップ、スタイル、レイアウト、またはその他のプロジェクトコンテンツの読み取り/書き込みはありません)。操作の最初の段階で状態を _読み取る_ ことは安全ですが、バックグラウンド操作では、アプリケーションの状態が一旦開始された後も静的なままであると仮定することはできません(QueuedTask 内の場合と同様)。
 * この操作は、実行中にユーザーからの入力を必要としません (ただし、バックグラウンド タスクは、UI を通じてユーザーに _進行状況_ を伝えることができます)。

<!-- A BackgroundTask is significantly different from a QueuedTask. Whereas QueuedTask queues operations onto a single thread (the MCT) and executes submitted operations in FIFO order, BackgroundTask runs submitted operations **concurrently** using whichever thread is available in the Pro background thread pool. Shared add-in state between concurrently executing background tasks must be protected with the appropriate locks, mutexes, etc, to prevent corruption. During the lifetime of a background operation users are free to unload the current project, change active views, and make alterations to the application. Background operations should be robust enough to handle such cases. Nested BackgroundTasks, if such should occur, are **not** in-lined. Contrast this with QueuedTask where nested QueuedTasks are in-lined (onto a single thread) and execute as if they were synchronous functions. -->
BackgroundTask は QueuedTask とは大きく異なります。QueuedTask は操作を 単一のスレッド (MCT) にキューを追加し、送信された操作を FIFO 順に実行しますが、BackgroundTask は、ArcGIS Pro のバックグラウンド スレッド プールで使用可能なスレッドを使用して、送信された操作を **同時に** 実行します。同時に実行されるバックグラウンド タスク間で共有されるアドインの状態は、破損を防ぐために、適切なロック、ミューテックスなどで保護する必要があります。バックグラウンド操作が行われている間、ユーザーは自由に現在のプロジェクトをアンロードしたり、アクティブなビューを変更したり、アプリケーションに変更を加えたりすることができます。バックグラウンド操作は、そのような場合にも対応できるように堅牢である必要があります。ネストされた BackgroundTask は、もしそのようなことがあったとしても、**インライン化されません**。これを、ネストされた QueuedTasks が (単一のスレッドに) インライン化され、同期関数であるかのように実行される QueuedTask と比較してください。

<!-- Although BackgroundTask is not really intended for use with objects that have thread affinity, thread affinity can be provided by using a [TaskPriority](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic28935.html) of type `TaskPriority.single` when invoking the lambda in BackgroundTask.Run to executes Tasks on a consistent thread: -->
BackgroundTask は、スレッド アフィニティを持つオブジェクトでの使用を想定していませんが、BackgroundTask.Run でラムダを呼び出す際に `TaskPriority.single` 型の [TaskPriority](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic28935.html) を使用することで、スレッド アフィニティを提供し、一貫したスレッドでタスクを実行できます:

```cs

   //Use TaskPriority.single for background operations with thread affinity
   await ArcGIS.Core.Threading.Tasks.BackgroundTask.Run(
          TaskPriority.single, () => {
            //Do Work
            ...
    }, BackgroundProgressor.None);

```

<!-- In the following example, a utility method uses the BackgroundTask to generate a series of Preview Images from a collection of StyleItems. As application state is not being changed there is no need to tie up the QueuedTask with this operation. Additionally, as generation of preview images can be expensive, the BackgroundTask is being run using the default priority of `TaskPriority.normal`: -->
以下の例では、ユーティリティ メソッドが BackgroundTask を使用して、StyleItems のコレクションから一連のプレビュー画像を生成しています。アプリケーションの状態は変更されていないため、QueuedTask をこの操作と結び付ける必要はありません。 さらに、プレビュー画像の生成にはコストがかかる可能性があるため、BackgroundTask はデフォルトの優先度である `TaskPriority.normal` を使用して実行されています:

```cs
using System.Windows.Media;
using System.Windows.Media.Imaging;
using ArcGIS.Core.Threading.Tasks;
...

//Generate preview images for the input style items
internal Task<List<ImageSource>> GeneratePreviewImagesAsync(IList<StyleItem> styleItems) {

  //Application state is not affected so let's use a background thread...
  //This is potentially long running so leave the priority at 'normal'
  return BackgroundTask.Run(() => {
     //make each image a little bigger (just for purposes of visibility)
     var scale = new ScaleTransform() {
       ScaleX = 2,
       ScaleY = 2
     };
     var preview_images = new List<ImageSource>();
     foreach (var style_item in styleItems) {
        //If PreviewImage is null, a PreviewImage will be generated
        var bmsource = (BitmapSource)style_item.PreviewImage;
        //scale up the image and save it
        preview_images.Add(new TransformedBitmap(bmsource, scale));
     }
     return preview_images;
  }, BackgroundProgressor.None);
}


//Usage...
var styles = Project.Current.GetItems<StyleProjectItem>().ToList();
var theStyle = styles.First(style => style.Name == "ArcGIS 2D");

//Get all the point symbols from the 2D style
var point_symbols = await QueuedTask.Run(() => theStyle.SearchSymbols(StyleItemType.PointSymbol, ""));

//Generate preview images for each in the background
var preview_images = await GeneratePreviewImagesAsync(point_symbols);

```


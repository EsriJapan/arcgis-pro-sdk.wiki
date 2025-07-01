```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          04/25/2025
ArcGIS Pro:    3.5
Visual Studio: 2022
```

<!-- This ProGuide explains the step by step process on how to declare a button. However this is for reference only. **The recommended approach is to run the [button item template](home#arcgis-pro-sdk-for-net-templates).**  -->
ProGuide では、ボタンを宣言する方法を段階的に説明しています。ただし、あくまでも参考情報のため、**[ボタン アイテム テンプレート](home#arcgis-pro-sdk-for-net-テンプレート)を使用する方法を推奨しています。** 

<!-- ##### In this topic -->
##### トピック

<!-- 
 * [How to declare a button](#how-to-declare-a-button)
 * [Control the enabled state of a button using a condition](#control-the-enabled-state-of-a-button-using-a-condition)
 * [Show custom text on a tooltip when the button is disabled](#show-custom-text-on-a-tooltip-when-the-button-is-disabled)
 * [Set the extended caption for a button](#set-the-extended-caption-for-a-button)
 * [Add a key tip to a button](#add-a-key-tip-to-a-button)
 * [Add a menuKeytip to a button](#add-a-menukeytip-to-a-button)
 * [Preload a button](#preload-a-button)
 * [Delegate Commands](#delegate-commands)
 * [Change a button caption](#change-a-button-caption)
 * [Change a button condition](#change-a-button-condition)
 * [Remove a button](#remove-a-button)
 * [Position a button into a group owned by a different module](#position-a-button-into-a-group-owned-by-a-different-module)
 * [Access a button at runtime](#access-a-button-at-runtime)
 * [Change the button image at runtime](#change-the-button-image-at-runtime)
 * [Execute a button at runtime](#execute-a-button-at-runtime)
 * [Create a checked button](#create-a-checked-button) -->
 * [ボタンの宣言方法](#ボタンの宣言方法)
 * [condition を使用してボタンの有効状態を制御](#condition-を使用してボタンの有効状態を制御)
 * [ボタンの無効時にツールチップにカスタム テキストを表示](#ボタンの無効時にツールチップにカスタム-テキストを表示)
 * [ボタンの拡張キャプションを設定](#ボタンの拡張キャプションを設定)
 * [ボタンにキー チップを追加](#ボタンにキー-チップを追加)
 * [ボタンにメニュー キー チップを追加](#ボタンにメニュー‐キー-チップを追加)
 * [ボタンのプリロード](#ボタンのプリロード)
 * [コマンドのデリゲート](#コマンドのデリゲート)
 * [ボタンのキャプションを変更](#ボタンのキャプションを変更)
 * [ボタンの condition を変更](#ボタンの-condition-を変更)
 * [ボタンの削除](#ボタンの削除)
 * [別のモジュールが所有するグループにボタンを配置](#別のモジュールが所有するグループにボタンを配置)
 * [プラグラム実行時にボタンにアクセス](#プラグラム実行時にボタンにアクセス)
 * [プログラム実行時にボタンの画像を変更](#プログラム実行時にボタンの画像を変更)
 * [プログラム実行時にボタンを実行](#プログラム実行時にボタンを実行)
 * [チェック ボタンの作成](#チェック-ボタンの作成)

***

<!-- ### How to declare a button -->
### ボタンの宣言方法
<!-- Buttons are the least complex of all controls and are declared in DAML using the _button_ element within the _controls_ container.  -->
ボタンはすべてのコントロールの中で最もシンプルで、_controls_ コンテナ内の _button_ 要素を使用して DAML で宣言します。

<!-- A button is declared using the **id**, **caption**, **className** and **tooltip** attributes. You can also specify the **largeImage** and **smallImage** attributes if your button is to have an image associated with it. -->
ボタンは、**id**、**caption**、**className**、**tooltip** 属性を使用して宣言します。ボタンに画像を関連付ける場合は、**largeImage** と **smallImage** 属性を指定します。

<!-- The button is referenced on a group using the _button_ control with the **refID** attribute.   -->
ボタンは、_button_ コントロールの **refID** 属性を使用して group で参照します。

```xml
<groups>
   <group id="MyGroup" caption="Group 1">
      <button refID="ProAppModule_Button1" size="large" />
   </group>
</groups>
<controls>
   <button id="ProAppModule_Button1" caption="Button 1" className="MyCustomButton" 
  largeImage="GenericButtonBlue32" smallImage="GenericButtonBlue16">
      <tooltip heading="Tooltip Heading">Show a message box with the project URI<disabledText />
      </tooltip>
   </button>
</controls>
```

<!-- The button implementation is specified with the **className** attribute. The MyCustomButton class specified above inherits from the **ArcGIS.Desktop.Framework.Contracts.Button** base class. Override the virtual methods **OnClick** and **OnUpdate** to perform whatever custom behavior is desired. -->
ボタンの実装は、**className** 属性で指定します。上記の MyCustomButton クラスは、**ArcGIS.Desktop.Framework.Contracts.Button** 基底クラスを継承します。仮想メソッド **OnClick** と **OnUpdate** をオーバーライドして、必要なカスタム動作を実行します。

```c#
internal class MyCustomButton : ArcGIS.Desktop.Framework.Contracts.Button
{
   protected override void OnClick()
   {
      string uri = ArcGIS.Desktop.Core.Project.Current.URI;
      ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show($"Project uri {uri}"); 
   }

   protected override void OnUpdate()
   {
      // TODO - add specific code here to control enabled state
   }
}
```

<!-- ### Control the enabled state of a button using a condition -->
### condition を使用してボタンの有効状態を制御

<!-- In most instances, the enabled state of a button relies upon certain conditions within the application. For example, the Add Data button is only enabled when a map pane is opened. Use the **condition** attribute to assign a predefined condition. For more information about defining states and conditions within DAML, see that section. -->
ほとんどの場合、ボタンの有効状態は、アプリケーション内の特定の condition (条件) に依存します。例えば、[データの追加] ボタンは、マップ ペインが開いている時にのみ有効になります。定義済みの条件を割り当てるには、**condition** 属性を使用します。DAML での state (状態) と condition (条件) の定義の詳細については、そのセクションを参照してください。

```xml
<button id="ProAppModule_Button1" caption="Button 1" className="Button1"
  largeImage="GenericButtonBlue32" smallImage="GenericButtonBlue16" condition="esri_mapping_mapPane">
   <tooltip heading="Tooltip Heading">Show a message box with the project URI<disabledText />
   </tooltip>
</button>
```

<!-- ### Show custom text on a tooltip when the button is disabled -->
### ボタンの無効時にツールチップにカスタム テキストを表示

<!-- In addition to controlling the enabled state of a button, you can also add a custom message on the tooltip to explain why the button is disabled. This is achieved using the **disabledText** attribute of the button's tooltip. -->
ボタンの有効状態を制御するだけでなく、ツールチップにカスタム メッセージを追加して、ボタンが無効になっている理由を説明することもできます。これは、ボタンのツール チップの **disabledText** 属性を使用して行います。

```xml
<controls>
  <!-- add your controls here -->
   <button id="ProAppModule_Button1" caption="Button 1" className="Button1" loadOnClick="true" 
        smallImage="GenericButtonBlue16" largeImage="GenericButtonBlue32">
          <tooltip heading="Tooltip Heading">Show a message box with the project URI
          <disabledText>Text that is shown when the button is disabled</disabledText></tooltip>
   </button>
</controls>
```

![Disabled tooltip](https://Esri.github.io/arcgis-pro-sdk/images/HowtoWorkwithButtons/disabled_tool_tooltip2.png)

<!-- ### Set the extended caption for a button -->
### ボタンの拡張キャプションを設定

<!-- Many captions are ambiguous and duplicated many times, for example, Format. To resolve this, use the **extendedCaption** attribute on controls to provide more details. You do not need to provide an extended caption if there are no name collisions and the meaning of the control is clear based on the regular caption.
The **extendedCaption** appears alongside the caption—in parentheses—in the Customize and Task dialog boxes. -->
フォーマットなど、多くのキャプションはあいまいで何度も複製されます。 これを解決するには、コントロールの **extendedCaption** 属性を使用して、より詳細な情報を提供します。名前の衝突がなく、通常のキャプションに基づいてコントロールの意味が明確な場合は、拡張キャプションを提供する必要はありません。
**extendedCaption** 属性は、[カスタマイズ] や [タスク] ダイアログ ボックスでキャプションと一緒に括弧で囲まれて表示されます。

<!-- ### Add a key tip to a button -->
### ボタンにキー チップを追加

<!-- The ribbon control allows keyboard access to ribbon tabs, groups and items by means of Key Tips. Use the **keyTip** attribute to add a key tip to your custom button (and tab).  You will need to ensure that the key tip chosen for each of your controls is unique amongst all controls on the tab on which it appears.  -->
リボン コントロールでは、キー チップを使ってリボンのタブ、グループ、アイテムにキーボードでアクセスすることができます。**keyTip** 属性を使用して、カスタム ボタン (およびタブ) にキー チップを追加します。各コントロールに設定したキー チップは、表示されているタブ上のすべてのコントロール間で一意であることを確認する必要があります。

```xml
<controls>
  <!-- add your controls here -->
   <button id="ProAppModule_Button1" caption="Button 1" className="Button1" loadOnClick="true" 
        smallImage="GenericButtonBlue16" largeImage="GenericButtonBlue32"
        keyTip="CB">
          <tooltip heading="Tooltip Heading">Show a message box with the project URI
          <disabledText>Text that is shown when the button is disabled</disabledText></tooltip>
   </button>
</controls>
```

<!-- Using the ALT key you can see the key tips associated with various tabs and buttons.  -->
ALT キーを使用すると、様々なタブやボタンに関連するキー チップを確認できます。

<!-- Key tips for the application (using ALT) -->
アプリケーションのキー チップ (ALT を使用)
![keytips](https://Esri.github.io/arcgis-pro-sdk/images/HowtoWorkwithButtons/keytips2.png)

<!-- Key tips for the Add-Intab (using ALT+Z)<br> -->
アドインタブのキー チップ (ALT + Z を使用)<br>
![keytips_ViewTab](https://Esri.github.io/arcgis-pro-sdk/images/HowtoWorkwithButtons/keytips_ViewTab2.png)

<!-- ### Add a menuKeytip to a button
The **menuKeytip** attribute may be used to assign underline access keys to allow for single-key execution of a button appearing in either a context menu or ribbon menu.

![image](https://user-images.githubusercontent.com/126819295/232160359-38692020-d29c-4eef-8dbd-400c64ec7cd2.png)


To ensure that underline access keys display, in the ArcGIS Pro Options dialog box menu, under Application, click User Interface, and check the "Show keyboard shortcuts in context menus when available" check box.

Valid values for the **menuKeytip** attribute are limited to a single character. It is acceptable to have more than one menu item use the same shortcut letter; in these cases, instead of invoking the menu item, the menu will cycle through the duplicates and the ENTER key is used to invoke the selection. Those with older codebases using the **keytip** attribute to implement menu shortcuts should consider updating to the **menuKeytip** attribute as it was added for cases where **keytip** is not compatible with the menu.

For cases where a button may appear on both the Ribbon and inside of menus, **keytip** and **menuKeytip** attributes can be used together. In this scenario, one can define both attributes in the button element so that when the button appears on the ribbon surface, the **keytip** definition will be used; when it appears in a menu, **menuKeytip** will be used to assign an access key. -->

### ボタンにメニュー キー チップを追加

**menuKeytip** 属性は、コンテキストメニューやリボンメニューに表示されるボタンをシングルキーで実行できるようにするために、下線付きのアクセスキーを割り当てるために使われます。

![image](https://user-images.githubusercontent.com/126819295/232160359-38692020-d29c-4eef-8dbd-400c64ec7cd2.png)

アンダーライン アクセス キーを確実に表示するには、ArcGIS Pro の [オプション] ダイアログ ボックスの [アプリケーション] メニューで [ユーザー インタフェイス] をクリックし、[ショートカット メニューにキーボード ショートカットが存在する場合は表示] チェック ボックスをオンにします。

**menuKeytip** 属性の有効な値は 1 文字に制限されています。複数のメニュー項目が同じショートカット文字を使用することは許容されます; このような場合、メニューを呼び出す代わりに、メニューは重複する項目を循環し、ENTERキーは選択項目を呼び出すために使用されます。メニューのショートカットを実装するために**keytip** 属性を使用している古いコードベースの人は、**keytip** がメニューと互換性がない場合のために追加されたので、**menuKeytip** 属性へのアップデートを検討する必要があります。

ボタンがリボンとメニューの両方に表示される場合、**keytip**　属性と **menuKeytip**　属性を一緒に使うことができます。このシナリオでは、ボタン要素に両方の属性を定義することができ、ボタンがリボン表面に表示されるときには、**keytip** 定義が使用され、メニュー内に表示されるときには、**menuKeytip**　が使用されてアクセスキーが割り当てられます。

```xml
<controls>
  <!-- add your controls here -->
   <button id="ContextMenuShortcut_Button" caption="Custom Button" className="Button1" loadOnClick="true" menuKeytip="M" 
           smallImage="GenericButtonBlue16" largeImage="GenericButtonBlue32" />
</controls>
```

<!-- ### Preload a button -->
### ボタンのプリロード

<!-- The **loadOnClick** attribute determines when the button should be created by the framework. By default, controls appear enabled, but are not actually instantiated until they are clicked. This JIT strategy improves resource utilization and startup time by deferring the instantiation of controls until they are initiated by the end user. The default value of the **loadOnClick** attribute is true. Change this attribute to false to preload the button. -->
**loadOnClick** 属性は、フレームワークがボタンを作成するタイミングを決定します。デフォルトでは、コントロールは有効になっているように見えますが、クリックされるまで実際にはインスタンス化されません。この Just-In-Time 方式は、コントロールのインスタンス化をエンド ユーザーによって開始されるまで延期することにより、リソースの使用率と起動時間を改善します。**loadOnClick** 属性のデフォルト値は true です。ボタンをプリロードするには、この属性を false に変更します。

<!-- ### Delegate Commands -->
### コマンドのデリゲート
<!-- Modules support DelegateCommands which are a pattern for simplifying the creation of buttons in the ribbon. Instead of writing a complete button plug-in class that inherits from the abstract button class, you can instead declare that your button is really just a _static_ method on the module class.  -->
モジュールは、リボン内のボタンの作成を簡素化するためのパターンである DelegateCommands をサポートしています。抽象ボタン クラスを継承する完全なボタン プラグイン クラスを作成する代わりに、ボタンが実際にはモジュール クラスの単なる _static_ メソッドであることを宣言できます。

<!-- In the sample below we are implementing a DelegateCommand using a static method (on the Module1 class) named `OnCustomButtonClick`. In the DAML, the button element's className attribute holds the id of the Module plus the name of the static method to call separated by a colon ':'. -->
以下のサンプルでは、`OnCustomButtonClick` という名前の静的メソッド (Module1 クラス上) を使用して DelegateCommand を実装しています。DAML では、ボタン要素の className 属性は、Module クラスの ID と、呼び出す静的メソッドの名前をコロン ":" で区切って保持します。

```xml
<insertModule id="MyAddIn_Module" className="Module1" autoLoad="false" caption="Module1">
   <tabs>...</tabs>
   <groups>...</groups>
   <controls>
      <button id="MyAddIn_Module_Button" className="MyAddIn_Module:OnCustomButtonClick" caption="Button1"             largeImage="GenericButtonBlack32" smallImage="GenericButtonBlack16">
    <tooltip>Tooltip text</tooltip>
</button>
   </controls>
</insertModule> 
```

<!-- In Module1.cs, our static method `OnCustomButtonClick` implements the OnClick handler:  -->
Module1.cs では、静的メソッド `OnCustomButtonClick` が OnClick ハンドラーを実装しています。

```c#
internal class Module1 : Module {
   //Delegate command OnClick handler
   internal static void OnCustomButtonClick() {
        System.Diagnostics.Debug.WriteLine("Button clicked");
   }
```

<!-- Note that DelegateCommand “response” methods should normally be private or internal. -->
DelegateCommand の "response" メソッドは、通常、private または internal である必要があることに注意してください。

<!-- DelegateCommands can additionally support OnUpdate functionality via a static property that returns **bool**. The property must have the same name as the DelegateCommand OnClick method with the prefix **_Can_**.  -->
DelegateCommands は、**bool** を返す静的プロパティを介して OnUpdate 関数を追加でサポートできます。プロパティは、接頭辞 **_Can_** が付いた DelegateCommand の OnClick メソッドと同じ名前である必要があります。

<!-- In this example, the OnClick method is called OnCustomButtonClick so the property must be called **_Can_**OnCustomButtonClick.  -->
この例では、OnClick メソッドは OnCustomButtonClick と呼ばれるため、プロパティは **_Can_** OnCustomButtonClick と呼ばれる必要があります。

```c#
internal class Module1 : Module {
   private static bool _isEnabled = true;

   //Delegate command OnClick handler
   internal static void OnCustomButtonClick() {
        System.Diagnostics.Debug.WriteLine("Button clicked");
   }

   //Delegate command OnUpdate implementation
   internal static bool CanOnCustomButtonClick {
      get {
          //Module1 code must keep '_isEnabled' current
          return _isEnabled;
      }
   }
```
<!-- Note that this DelegateCommand pattern is only suitable for buttons that appear on the ribbon. Delegate commands are also documented in the [ProConcepts Framework](ProConcepts-Framework#delegate-commands). -->
この DelegateCommand パターンは、リボンに表示されるボタンにのみ適していることに注意してください。デリゲート コマンドは、[ProConcepts フレームワーク](ProConcepts-Framework＃delegate-commands) にも記載されています。

<!-- ### Change a button caption -->
### ボタンのキャプションを変更
<!-- Update operations can be achieved using the update prefix. In the example below, the caption of a previously inserted button is updated using the _updateButton_ element. Note also the **refID** attribute that is used to reference existing objects. Updates should exist within an _updateModule_ element, referencing the appropriate module to which the button belongs.  -->
更新操作は、接頭辞 update を使用して実行できます。以下の例では、以前に挿入されたボタンのキャプションを、_updateButton_ 要素を使用して更新しています。既存のオブジェクトを参照するために使用する **refID** 属性にも注意してください。更新は、ボタンが属する適切なモジュールを参照して、_updateModule_ 要素内に存在する必要があります。

```xml
<updateModule refID="acme_MainModule">
   <controls>
      <updateButton refID="esri_SubSystem_Button1" caption="New Caption"/>
   </controls>
</updateModule>
```

<!-- ### Change a button condition -->
### ボタンの condition を変更
<!-- Not all attributes can be updated. Altering a button's condition is not possible.  Conditions can only be set through an insert DAML declaration. -->
すべての属性を更新できるわけではありません。ボタンの condition を変更することはできません。condition は、DAML 宣言を介してのみ設定できます。

<!-- ### Remove a button -->
### ボタンの削除
<!-- Delete operations can be achieved using the delete prefix. In the example below, a previously inserted button is removed from the UI using the _deleteButton_ element. Note also the **refID** attribute that is used to reference existing objects. -->
削除操作は、接頭辞 delete を使用して実行できます。以下の例では、以前に挿入されたボタンを、_deleteButton_ 要素を使用して UI から削除しています。 既存のオブジェクトを参照するために使用される **refID** 属性にも注意してください。

```xml
<updateModule refID="acme_MainModule">
   <controls>
      <deleteButton refID="esri_SubSystem_Button1"/>
   </controls>
</updateModule>
```

<!-- ### Position a button into a group owned by a different module -->
### 別のモジュールが所有するグループにボタンを配置

<!-- Use the _updateGroup_ and _insertButton_ elements to add a button into a group owned by a different module. As this is an update operation your DAML needs an _updateModule_ element, referencing the appropriate module to which the group belongs. The **placeWith** and **insert** attributes allow you to position your item relative to another within the group. The insert attribute can have values of "before" or "after".  -->
_updateGroup_ 要素と _insertButton_ 要素を使用して、別のモジュールが所有するグループにボタンを追加します。これは更新操作のため、DAML にはグループが属する適切なモジュールを参照する _updateModule_ 要素が必要です。**placeWith** と **insert** 属性を使用すると、グループ内の別のアイテムを基準にしてアイテムを配置できます。insert 属性は、"before" または "after" の値を持つことができます。

```xml
<modules>
   <updateModule refID="esri_mapping">
      <groups>
         <updateGroup refID="esri_mapping_selectionGroup">
            <insertButton refID="esri_editing_ShowAttributes" size="middle"
                                placeWith="esri_mapping_clearSelectionButton" insert="before" />
         </updateGroup>      
      </groups>    
   </updateModule>    
</modules>
```

<!-- ### Access a button at runtime -->
### プログラム実行時にボタンにアクセス

<!-- All controls can be accessed and updated at runtime using the **FrameworkApplication.GetPlugInWrapper** function and the controls identifier. -->
**FrameworkApplication.GetPlugInWrapper** 関数とコントロール識別子を使用して、実行時にすべてのコントロールにアクセスして更新できます。

```c#
protected override void OnClick()
{
   IPlugInWrapper wrapper = FrameworkApplication.GetPlugInWrapper("acme_ZoomBtn");
   wrapper.Caption = "New Caption";
   wrapper.Tooltip = "New Tooltip";
}
```

### プログラム実行時にボタンの画像を変更

<!-- The button image(s) can be changed at runtime via its inherited SmallImage and LargeImage properties off the base `ArcGIS.Desktop.Framework.Contracts.Plugin` class. Simply assign a different image source into either of the image properties to change them. In this example, the large image of a button is being toggled between the Pro SDK `BexDog32` and `MarsCat32` images on each consecutive button click.-->
ボタン画像は、基底クラス `ArcGIS.Desktop.Framework.Contracts.Plugin` から継承された `SmallImage` および `LargeImage` プロパティを介して実行時に変更可能です。画像プロパティのいずれかに異なる画像ソースを割り当てることで、画像を置き換えることができます。この例では、ボタンの大画像が、連続するボタンクリックごとに Pro SDK の `BexDog32` と `MarsCat32` 画像の間で切り替わっています。

```cs
internal class Button3 : Button
{
   static int count = 0;
   protected override void OnClick()
   {
     if (count % 2 == 0)
       this.LargeImage = new BitmapImage(
          new Uri(
            @"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/BexDog32.png"));
     else
      this.LargeImage = new BitmapImage(
          new Uri(
            @"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/MarsCat32.png"));
     count++;
     ...
```
<!-- ### Execute a button at runtime -->
### プログラム実行時にボタンを実行

```c#
protected override void OnClick()
{
   IPlugInWrapper wrapper = FrameworkApplication.GetPlugInWrapper("esri_mapping_zoomToSelectionButton");
   var command = wrapper as ICommand; // tool and command(Button) supports this

   if ((command != null) && command.CanExecute(null))
      command.Execute(null);
}
```

<!-- ### Create a checked button -->
### チェック ボタンの作成

<!-- Define the button in DAML as normal. Override the **OnClick** event in your button class to alter the **IsChecked** runtime property to set the checked state. -->
DAML でボタンを通常通りに定義します。ボタン クラスの **OnClick** イベントをオーバーライドして、**IsChecked** ランタイム プロパティを変更してチェック状態を設定します。

```xml
<button id="AppCustomization_CheckedButton" caption="Lock" className="MyCheckedButton" loadOnClick="false" >
   <tooltip heading="Checked button"></tooltip>
</button>
```
```c#
internal class MyCheckedButton : Button
{
   public MyCheckedButton()
   {
      IsChecked = false;
      Caption = "Lock";
      SmallImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
 @"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericUnLockNoColor16.png"));
      LargeImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
 @"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericUnLockNoColor32.png"));
   }

   protected override void OnClick()
   {
      IsChecked = !IsChecked;

      if (IsChecked)
      {
         //Toggle the small and large button images on the ribbon to reflect
         //the changed state of the button
         Caption = "Unlock";
         SmallImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
 "pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericLockNoColor16.png"));
         LargeImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
 "pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericLockNoColor32.png"));
      }
      else
      {
         Caption = "Lock";
         SmallImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
@"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericUnLockNoColor16.png"));
         LargeImage = new System.Windows.Media.Imaging.BitmapImage(new Uri(
@"pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/GenericUnLockNoColor32.png"));
      }
   }      
}
```
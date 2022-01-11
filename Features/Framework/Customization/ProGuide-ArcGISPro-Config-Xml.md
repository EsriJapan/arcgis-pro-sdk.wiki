
![Deprecated](https://Esri.github.io/arcgis-pro-sdk/images/Common/deprecated.png "Deprecated")**This feature will be deprecated in 2.1. Please use [Configurations](ProConcepts-Configurations) instead**

```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          9/28/2021
ArcGIS Pro:    2.9
Visual Studio: 2017, 2019
```

This ProGuide explains how to use the Splashscreen and DAML customization options in the `ArcGISPro.Config.xml` file. The `ArcGISPro.Config.xml` must be located in the same folder as the ArcGISPro.exe executable (which, by default, is `C:\Program Files\ArcGIS\Pro\bin\ArcGISPro.exe`). Please refer to the [ArcGISPro.Config.xml reference](ArcGIS-Pro-Config-XML-Reference)

##### In this topic

[How to Customize the Splash Screen](#how-to-customize-the-splash-screen)<br/>
[How to Apply a DAML Customization](#how-to-apply-a-daml-customization)<br/>


***

### How to Customize the Splash Screen

You can change the ArcGIS Pro application splash screen to your own custom splash screen by following these steps

<b>Step 1.</b><br/>

Create a new class library dll in Visual Studio. Call it SplashScreen

<div><span title="New Project SplashScreen" style="width: 80%; height: 80%"><img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGISProConfigXML/NewProject.png"></span></div>

<b>Step 2.</b></br>

Add a folder called "Images" to your project

<b>Step 3.</b></br>

Add your splash screen png under the Images folder.  Ensure the Build Action for the png file is set to Resource. If you do not have a splash screen image run Pro and hit "Print Screen" to capture the stock splash screen. You can then edit that file in MSPaint, SnagIt, or whichever image editing software you use.

In this example, the splash screen is called `MySplash.png`.

<div><span title="Solution Explorer MySplash.png" style="width: 80%; height: 80%"><img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGISProConfigXML/SolutionExplorer.png"></span></div>

<b>Step 4.</b></br>

Build the project

<b>Step 5.</b></br>

Create a text file called **ArcGISPro.Config.xml**.

Add the following xml into the file.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ArcGIS.Custom
  xmlns="http://schemas.esri.com/ArcGIS/Custom"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  appName="Custom SplashScreen Example">

     <!-- Change the assembly path attribute to point to the location of 
          your SplashScreen.dll file-->
     <SplashScreen assembly="C:\Data\SplashScreen\bin\Debug\SplashScreen.dll" image="Images/MySplash.png"/>
  
</ArcGIS.Custom>
```

The assembly attribute of the SplashScreen element should reflect the full path to _your_ local SplashScreen.dll. If you already have an ArcGISPro.Config.xml then add just the &lt;SplashScreen ...&gt; element into the file. The image attribute is the pack URI to the splash screen image within the assembly. Consult the [ArcGISPro.Config.xml reference](ArcGIS-Pro-Config-XML-Reference) for more information.

<b>Step 6.</b></br>

Save ArcGISPro.Config.xml to your ArcGIS Pro bin folder. Note: the file <u>must</u> be named exactly ArcGISPro.Config.xml **and** it <u>must</u> be located in the **bin** folder.

<b>Step 7.</b></br>

Run ArcGIS Pro. You should see your splash screen at start up.

<div><span title="MySplash.png" style="width: 80%; height: 80%"><img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGISProConfigXML/MySplash.png"></span></div>

If you do not see your splash screen when you start ArcGIS Pro, double check the contents of your ArcGISPro.Config.xml file to ensure that you have the assembly name, image path and image name specified correctly. Check that you set the Build Action of your splash screen png to "Resource".

<p/>
### How to Apply a DAML Customization

<b>Step 1.</b></br>

Edit your DAML customization file. The DAML file can be located anywhere on your local system or network file share.

In this example, we are adding a &quot;**Favorites**&quot; tab to ArcGIS Pro. Copy and paste the DAML into a new text file called `CustomizePro.daml`. Note: the name is totally arbitrary.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ArcGIS xmlns="http://schemas.esri.com/DADF/Registry"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://schemas.esri.com/DADF/Registry">

  <dependencies>
    <dependency name="ADMapping.daml" />
  </dependencies>
  
  <modules>
    <insertModule id="Customize_Pro_Daml">
      <tabs>
        
        <tab id="my_favorites" caption="Favorites">
          <group refID="DAML_Group1" />
          <group refID="DAML_Group2" />
		  <group refID="esri_mapping_navigateGroup" />
		  <group refID="esri_mapping_inquiryGroup" />
        </tab>
      </tabs>
      
      <groups>
        <group id="DAML_Group1" caption="Group 1">
          <toolPalette refID="esri_mapping_newMapPalette" />
          <button refID="esri_core_saveProjectButton" />
          <button refID="esri_core_saveProjectAsButton" />
          <gallery refID="esri_mapping_bookmarksNavigateGallery" />
          <button refID="esri_mapping_mapContextMenu_ExportMap" />
        </group>
		
        <group id="DAML_Group2" caption="Group 2">
          <toolPalette refID="esri_mapping_selectToolPalette" />
          <button refID="esri_mapping_clearSelectionButton" />
          <button refID="esri_geoprocessing_selectByAttributeButton" />
          <button refID="esri_geoprocessing_selectByLocationButton" />
        </group>
      </groups>
      
    </insertModule>
  </modules>
</ArcGIS>
```

<b>Step 2.</b></br>

Create a text file called **ArcGISPro.Config.xml**.

Add the following xml into the file.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ArcGIS.Custom
  xmlns="http://schemas.esri.com/ArcGIS/Custom"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  appName="Custom DAML Example">

     <!-- Change the DAML path attribute to point to the location of 
          your CustomizePro.daml file-->
     <DAML path="C:\Data\DAMLOnly\CustomizePro.daml"/>
  
</ArcGIS.Custom>
```

The path attribute of the DAML element should reflect the full path to _your_ local CustomizePro.daml file. If you already have an ArcGISPro.Config.xml then add just the &lt;DAML ...&gt; element into the file. Consult the [ArcGISPro.Config.xml reference](ArcGIS-Pro-Config-XML-Reference) for more information.

<b>Step 3.</b></br>

Save ArcGISPro.Config.xml to your ArcGIS Pro bin folder. Note: the file <u>must</u> be named exactly ArcGISPro.Config.xml **and** it <u>must</u> be located in the **bin** folder.

<b>Step 4.</b></br>

Run Pro and Open any Project. You should now have a Favorites Tab on the Ribbon bar. Click on the Tab to show the ribbon.

![Favorites Tab](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGISProConfigXML/FavoritesTab.png "Favorites Tab")

<br/>
If you are missing a Favorites tab, check:

* The name and location of your ArcGISPro.Config.xml file.
* The path and name of the DAML file containing your Favorites tab
   * Make sure the path in the DAML element is correct
* The DAML syntax in your DAML file. It must be valid XML.
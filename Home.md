# Welcome to the Futurez.XrmToolbox.Controls wiki!

This wiki provides some details behind the [Futurez Consulting](http://www.FuturezConsulting.com) controls toolkit for [XrmToolbox](http://www.XrmToolbox.com) plugins.  The first release contains the Entities list view control.  More controls to come!

In the meantime, please provide any feedback such as questions, bugs, or general feedback in the [Issues](https://github.com/jamesnovak/Futurez.XrmToolbox.Controls/issues) section of this repository.

## Entities List Control

## **Overview**
The [Futurez.XrmToolbox.Controls/tree/master/Futurez.XrmToolbox.Controls](https://github.com/jamesnovak/Futurez.XrmToolbox.Controls/tree/master/Futurez.XrmToolbox.Controls) solution contains the EntitiesListControl WinForm User Control. This control loads a list of Entities for the current connection and exposes properties, methods, and events to the parent XrmToolbox plugin control. This is intended to encapsulate the loading and displaying of Entities on the current connection instance and allow users to select one or more Entities. Once selected, the hosting XrmToolbox plugin control will have access to the entities loaded, those selected within the control, etc.

The EntitiesListControl can be placed on the XrmToolbox plugin control with little setup.  At a minimum, the Initialize method must be called on the control to pass the parent XrmToolbox plugin control and the active IOrganizationService connection information.  For example:

    EntitiesListControl.Initialize(this, Service);

Once initialization is complete, the control can operate somewhat independently. The EntitiesListControl contains a toolbar that allows user to load a list of Entities, check/uncheck items in the list, and filter against a text string.

If your plugin requires some control over how the list operates, the properties and methods offer some control. You can hide the toolbar and perform these actions using the public methods on your control.  For example, if you hide the toolbar, you can programmatically load the list of Entities with the following line of code: 

    EntitiesListControl.LoadData();

In addition to the toolbar display, the public properties provide control over display and behavior.  For example, you can hide the checkboxes for single selection and show a "compact" view of only the Display Name and Schema Name for each Entity. You can also filter the list of Entities being returned through filter criteria added upon initialization.  This allows excluding Entities from the list should that meet your needs.  For example: 

    // initialize the user control with the connection and parent reference
    EntitiesListControl.Initialize(this, Service);

    // apply some Entity Filters.  Do not load entities from the futz_ publisher.
    EntitiesListControl.EntityFilters.Add(new FilterInfo() {
         FilterMatchType = EnumFilterMatchType.StartsWith,
         FilterString = "futz_"
         });

Public events also allow the parent XrmToolbox plugin to capture user driven and automated events within the control.  For example, you can capture the completion of the Initialize() or LoadData() completion events that you call manually.  Or you can track the changes in the selected Entity in the list with the SelectedItemChanged event.

All of the public methods, properties, and events are listed in the **Interface** section below.

The solution contains an additional XrmToolbox project for testing named [Futurez.XrmToolbox.TestPlugin](https://github.com/jamesnovak/Futurez.XrmToolbox.Controls/tree/master/Futurez.XrmToolbox.TestPlugin). This is a shell XrmToolbox plugin project that references the EntitiesListControl demonstrates how to programmatically load the control, apply some filters, and capture the exposed events.  The control interface provides options to view the control properties at runtime for testing. The project is currently fairly simple but it will given an idea of how to set up the control.  Additional updates will occur to the testing plugin as new controls are released.

## **Dependencies**
The projects have a dependency on the XrmToolbox NuGet package v1.2018.6.25.  You can download it from the Visual Studio online templates or directly at this link: [XrmToolBoxPackage/1.2018.6.25](https://www.nuget.org/packages/XrmToolBoxPackage/1.2018.6.25)

## **Interface**
Below is some generated notes from the Visual Studio documentation XML file.  (I modified a nice XSLT from Gary Gocek ([http://www.gocek.org/software/visual-studio-xml-doc.xsl](http://www.gocek.org/software/visual-studio-xml-doc.xsl)) to generate some Markdown.)

More details will be provided as testing continues and code is updated.

## _Properties_
Public properties available on the EntitiesListControl.  
#### `ColumnDisplayMode` 
_Summary:_ Display additional column details or Name and Entity Logical Name only 

#### `Checkboxes` 
_Summary:_ Flag indicating whether to display Checkboxes in the ListView control 

#### `EntityTypes` 
_Summary:_ Defines which Entity types should be loaded on retrieve. 

#### `EntityFilters` 
_Summary:_ List of Entities to excluded upon retrieval. 

#### `RetrieveAsIfPublished` 
_Summary:_ Flag indicating whether to retrieve the metadata that has not been published 

#### `GroupByType` 
_Summary:_ Flag indicating whether to group the Entities by System or Custom type 

#### `DisplayToolbar` 
_Summary:_ Toggle the display of the toolbar within the control 

#### `CheckedEntities` 
_Summary:_ List of all checked EntityMetadata objects in the ListView 

#### `SelectedEntity` 
_Summary:_ The currently selected EntityMetadata object in the ListView 

#### `AllEntities` 
_Summary:_ List of all loaded EntityMetadata objects for the current connection 

## _Methods_
Public methods for actions available on the EntitiesListControl 

#### `Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Initialize the control with the parent XrmToolbox control and the active Organization Service

_Param:_ **parent** - Reference to the containing XrmToolbox control

_Param:_ **service** - reference to the active IOrganizationService

_Exception:_  (T:System.InvalidOperationException) Will be thrown if either parameter is null.

#### `LoadData()` 
_Summary:_ Load the Entities using the current IOrganizationService. The call is asynchronous and will leverage the WorkAsync object on the parent XrmToolbox control 

_Exception:_  (T:System.InvalidOperationException) Will be thrown if the Initialize has not been called.

#### `ClearData()` 
_Summary:_ Clear out the saved entities list and update the ListView 

#### `UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Update the active connection and IOrganizationService reference for the control This will clear the current list of EntityMetadata objects in the ListView.

_Param:_ **newService** - New active instance of the IOrganizationService

#### `FilterEntitiesList(System.String)` 
_Summary:_ Filter the entities list against the provided string 

#### `Close()` 
_Summary:_ Close the control and release all resources 

#### `CheckAll()` 
_Summary:_ Check all items in the ListView 

#### `CheckNone()` 
_Summary:_ Uncheck all items in the ListView 

## _Events_
Events raised by both user interaction or the completion of certain actions.
#### `ProgressChanged` 
_Summary:_ Event fired when the progress changes for an async event 

#### `InitializeComplete` 
_Summary:_ Event fired when Initialize() completes 

#### `LoadDataComplete` 
_Summary:_ Event that fires when LoadData() completes 

#### `ClearDataComplete` 
_Summary:_ Event that fires when ClearData() completes 

#### `CloseComplete` 
_Summary:_ Event that fires when Close() completes 

#### `SelectedItemChanged` 
_Summary:_ Event that fires when the Selected Item changes 

#### `CheckedItemsChanged` 
_Summary:_ Event that fires when the list of Checked Items changes 

#### `FilterEntitiesListComplete` 
_Summary:_ Event that fires when FilterEntitiesList() completes 


## Helper Classes
Some additional helper classes used in the configuration 

### Class: FilterInfo
#### `FilterInfo` 
_Summary:_ Class that provides a method for capturing general filter criteria 

#### `FilterString` 
_Summary:_ Text that will be matched on the filter 

#### `FilterMatchType` 
_Summary:_ The type of matching that should be performed. 

### Class: ListViewItemComparer
#### `ListViewItemComparer` 
_Summary:_ Helper class that will allow the ListView to sort without crashing!  ListView Item Compare taken from XrmToolbox: [ListViewItemComparer.cs](https://github.com/MscrmTools/XrmToolBox/blob/master/Plugins/MsCrmTools.MetadataDocumentGenerator/Helper/ListViewItemComparer.cs)

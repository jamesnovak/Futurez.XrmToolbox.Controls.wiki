# Welcome to the Futurez.XrmToolbox.Controls wiki!
This wiki provides some details behind the controls toolkit for [XrmToolbox](http://www.XrmToolbox.com) plugins.  The first release contains the Entities list view control.  More to come!

# Entities List Control

## **Overview**
Below is some generated notes from the Visual Studio documentation XML file.  I modified a nice XSLT from Gary Gocek ([http://www.gocek.org/software/visual-studio-xml-doc.xsl](http://www.gocek.org/software/visual-studio-xml-doc.xsl))

The Futurez.XrmToolbox.Controls namespace contains the EntitiesListControl WinForm User Control.  This control will load a list of Entities for the current connection and expose properties, methods, and events to the parent XrmToolbox plugin control.  This is intended to encapsulate the loading and displaying of Entities on the current connection instance and allow users to select one or more Entities.  Once selected, the hosting XrmToolbox plugin control will have access to the entities loaded, those selected within the control, etc.

The EntitiesListControl can be placed on the XrmToolbox plugin control with little setup.  At a minimum, the Initialize method must be called on the control to pass the parent XrmToolbox plugin control and the active IOrganizationService connection information.  For example:
`EntitiesListControl.Initialize(this, Service);`

Once initialization is complete 

The solution contains an additional XrmToolbox project for some really simple testing. This demonstrates how to programmatically load the control, apply some filters, and capture the exposed events. 


## **Dependencies**
The projects have a dependency on the XrmToolbox NuGet package v1.2018.6.25.  You can download it directly here: [XrmToolBoxPackage/1.2018.6.25](https://www.nuget.org/packages/XrmToolBoxPackage/1.2018.6.25)

## _Events_

### Class: EntitiesListControl
#### `ProgressChanged` 
_Summary:_ Event fired when the progress changes for an async event 

### Class: EntitiesListControl
#### `InitializeComplete` 
_Summary:_ Event fired when Initialize() completes 

#### `LoadDataComplete` 
_Summary:_ Event that fires when () completes 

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

#### `SelectedItemChangedEventArgs` 
_Summary:_ Event Arguments for the Selected Item Changed event that provides the new Selected EntityMetadata object 

#### `SelectedItemChangedEventArgs.Entity` 
_Summary:_ The new Selected EntityMetadata object 

#### `SelectedItemChangedEventArgs.#ctor(Microsoft.Xrm.Sdk.Metadata.EntityMetadata)` 
_Summary:_ Constructor 
_Param:_ **entity** - 

## _Properties_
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

## __Methods__

#### `Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Initialize the control with the parent XrmToolbox control and the active Organization Service 
_Param:_ **parent** - Reference to the containing XrmToolbox control
_Param:_ **service** - reference to the active IOrganizationService

#### `Close()` 
_Summary:_ Close the control and release all resources 

#### `ClearData()` 
_Summary:_ Clear out the saved entities list and update the ListView 

#### `LoadData()` 
_Summary:_ Load the Entities using the current IOrganizationService. The call is asynchronous and will leverage the WorkAsync object on the parent XrmToolbox control 

#### `UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Update the active connection and IOrganizationService reference for the control This will clear the current list of EntityMetadata objects in the ListView. 
_Param:_ **newService** - New active instance of the IOrganizationService

#### `EntitySelectedDelegate` 
_Summary:_ Event handler definition for the EntitySelected change event 
_Param:_ **entity** - List of selected EntityMetadata objects

#### `LoadEntitiesCompleteDelegate` 
_Summary:_ Event handler definition for the LoadEntitiesComplete change event 
_Param:_ **entites** - List of all loaded EntityMetadata objects

#### `PopulateListView()` 
_Summary:_ Load the Entities into the list view, binding the columns based on the control properties 

#### `SetUpListViewColumns()` 
_Summary:_ Set up the list view columns based on the ColumnDisplayMode and Groups options 

#### `ToolStripTextFilter_TextChanged(System.Object,System.EventArgs)` 
_Summary:_ Handle the filter text changed event. Apply current filter text to the ListView 
_Param:_ **sender** - event sender object
_Param:_ **e** - event args object

#### `ToolButtonLoadEntities_Click(System.Object,System.EventArgs)` 
_Summary:_ Hanlde the LoadEntites tool button click and load all entities from the connected instance 
_Param:_ **sender** - event sender object
_Param:_ **e** - event args object

#### `FilterEntitiesList(System.String)` 
_Summary:_ Filter the entities list against the provided string 

### Class: ConfigurationInfo
#### `FilterEntity(System.String)` 
_Summary:_ Helper method that will tell whether to filter a given Entity based on its Logical Name 
_Param:_ **logicalName** - Entity Logical Name
_Returns:_ 

#### `FilterItem(System.String,System.Collections.Generic.List{Futurez.Xrm.XrmToolbox.Controls.FilterInfo})` 
_Summary:_ Iterate through all of the filters for the specific item, return true if it matches one of the filter criteria 
_Param:_ **matchName** - Item to be matched, such as Attribute Schema Name or Entity Logical Name
_Param:_ **filters** - Filter Info collection

### Class: ListViewItemComparer
#### `ListViewItemComparer` 
_Summary:_ ListView Item Compare taken from XrmToolbox: [ListViewItemComparer.cs](https://github.com/MscrmTools/XrmToolBox/blob/master/Plugins/MsCrmTools.MetadataDocumentGenerator/Helper/ListViewItemComparer.cs)


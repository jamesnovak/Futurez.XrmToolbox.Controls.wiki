# Welcome to the Futurez.XrmToolbox.Controls wiki!
This wiki provides some details behind the controls toolkit for [XrmToolbox](http://www.XrmToolbox.com) plugins.  The first release contains the Entities list view control.  More to come!

# Entities List View control 
## **Overview**

## _Interface_
### Class: EntitiesListControl
#### `ProgressChanged` 
_Summary:_ Event fired when the progress changes for an async event 


### Class: EntitiesListControl
#### `InitializeComplete` 
_Summary:_ Event fired when Initialize() completes 


### Class: EntitiesListControl
#### `LoadDataComplete` 
_Summary:_ Event that fires when () completes 


### Class: EntitiesListControl
#### `ClearDataComplete` 
_Summary:_ Event that fires when ClearData() completes 


### Class: EntitiesListControl
#### `CloseComplete` 
_Summary:_ Event that fires when Close() completes 


### Class: EntitiesListControl
#### `SelectedItemChanged` 
_Summary:_ Event that fires when the Selected Item changes 


### Class: EntitiesListControl
#### `CheckedItemsChanged` 
_Summary:_ Event that fires when the list of Checked Items changes 


### Class: EntitiesListControl
#### `FilterEntitiesListComplete` 
_Summary:_ Event that fires when FilterEntitiesList() completes 


### Class: EntitiesListControl
#### `SelectedItemChangedEventArgs` 
_Summary:_ Event Arguments for the Selected Item Changed event that provides the new Selected EntityMetadata object 


### Class: EntitiesListControl
#### `SelectedItemChangedEventArgs.Entity` 
_Summary:_ The new Selected EntityMetadata object 


### Class: EntitiesListControl
#### `SelectedItemChangedEventArgs.#ctor(Microsoft.Xrm.Sdk.Metadata.EntityMetadata)` 
_Summary:_ Constructor 
_Param:_ **entity** - 


### Class: EntitiesListControl
#### `ColumnDisplayMode` 
_Summary:_ Display additional column details or Name and Entity Logical Name only 


### Class: EntitiesListControl
#### `Checkboxes` 
_Summary:_ Flag indicating whether to display Checkboxes in the ListView control 


### Class: EntitiesListControl
#### `EntityTypes` 
_Summary:_ Defines which Entity types should be loaded on retrieve. 


### Class: EntitiesListControl
#### `EntityFilters` 
_Summary:_ List of Entities to excluded upon retrieval. 


### Class: EntitiesListControl
#### `RetrieveAsIfPublished` 
_Summary:_ Flag indicating whether to retrieve the metadata that has not been published 


### Class: EntitiesListControl
#### `GroupByType` 
_Summary:_ Flag indicating whether to group the Entities by System or Custom type 


### Class: EntitiesListControl
#### `DisplayToolbar` 
_Summary:_ Toggle the display of the toolbar within the control 


### Class: EntitiesListControl
#### `CheckedEntities` 
_Summary:_ List of all checked EntityMetadata objects in the ListView 


### Class: EntitiesListControl
#### `SelectedEntity` 
_Summary:_ The currently selected EntityMetadata object in the ListView 


### Class: EntitiesListControl
#### `AllEntities` 
_Summary:_ List of all loaded EntityMetadata objects for the current connection 


### Class: EntitiesListControl
#### `#ctor()` 
_Summary:_ Constructor 


### Class: EntitiesListControl
#### `Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Initialize the control with the parent XrmToolbox control and the active Organization Service 
_Param:_ **parent** - Reference to the containing XrmToolbox control
_Param:_ **service** - reference to the active IOrganizationService


### Class: EntitiesListControl
#### `Close()` 
_Summary:_ Close the control and release all resources 


### Class: EntitiesListControl
#### `ClearData()` 
_Summary:_ Clear out the saved entities list and update the ListView 


### Class: EntitiesListControl
#### `LoadData()` 
_Summary:_ Load the Entities using the current IOrganizationService. The call is asynchronous and will leverage the WorkAsync object on the parent XrmToolbox control 


### Class: EntitiesListControl
#### `UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)` 
_Summary:_ Update the active connection and IOrganizationService reference for the control This will clear the current list of EntityMetadata objects in the ListView. 
_Param:_ **newService** - New active instance of the IOrganizationService


### Class: EntitiesListControl
#### `EntitySelectedDelegate` 
_Summary:_ Event handler definition for the EntitySelected change event 
_Param:_ **entity** - List of selected EntityMetadata objects


### Class: EntitiesListControl
#### `LoadEntitiesCompleteDelegate` 
_Summary:_ Event handler definition for the LoadEntitiesComplete change event 
_Param:_ **entites** - List of all loaded EntityMetadata objects


### Class: EntitiesListControl
#### `PopulateListView()` 
_Summary:_ Load the Entities into the list view, binding the columns based on the control properties 


### Class: EntitiesListControl
#### `SetUpListViewColumns()` 
_Summary:_ Set up the list view columns based on the ColumnDisplayMode and Groups options 


### Class: EntitiesListControl
#### `ToolStripTextFilter_TextChanged(System.Object,System.EventArgs)` 
_Summary:_ Handle the filter text changed event. Apply current filter text to the ListView 
_Param:_ **sender** - event sender object
_Param:_ **e** - event args object


### Class: EntitiesListControl
#### `ToolButtonLoadEntities_Click(System.Object,System.EventArgs)` 
_Summary:_ Hanlde the LoadEntites tool button click and load all entities from the connected instance 
_Param:_ **sender** - event sender object
_Param:_ **e** - event args object


### Class: EntitiesListControl
#### `ListViewEntities_ItemChecked(System.Object,System.Windows.Forms.ItemCheckedEventArgs)` 
_Summary:_ Handle the ListView Item Checked event and set the selected list of items 
_Param:_ **sender** - event sender object
_Param:_ **e** - event args object


### Class: EntitiesListControl
#### `ListViewEntities_ItemSelectionChanged(System.Object,System.Windows.Forms.ListViewItemSelectionChangedEventArgs)` 
_Summary:_ Handle the item selection change for the list view 
_Param:_ **sender** - 
_Param:_ **e** - 


### Class: EntitiesListControl
#### `ListViewEntities_ColumnClick(System.Object,System.Windows.Forms.ColumnClickEventArgs)` 
_Summary:_ Handle the column click for the list view 
_Param:_ **sender** - 
_Param:_ **e** - 


### Class: EntitiesListControl
#### `ListViewEntities_KeyUp(System.Object,System.Windows.Forms.KeyEventArgs)` 
_Summary:_ Handle keyboard select all / none 
_Param:_ **sender** - 
_Param:_ **e** - 


### Class: EntitiesListControl
#### `ToggleMainControlsEnabled(System.Boolean)` 
_Summary:_ Toggle main ui elements disabled while we show the results 
_Param:_ **enabled** - 


### Class: EntitiesListControl
#### `SortEntitiesList()` 
_Summary:_ Sort the current list of Entities in the ListView 


### Class: EntitiesListControl
#### `SortEntitiesList(System.Int32)` 
_Summary:_ Sort the current list of Entities in the ListView 
_Param:_ **column** - ListView column index to be sorted


### Class: EntitiesListControl
#### `UpdateSelectedItemsList()` 
_Summary:_ Update the list of selected items based on the list of Checked items in the ListView 


### Class: EntitiesListControl
#### `CheckAllNone(System.Boolean)` 
_Summary:_ Toggle all or none checked in the main list view 
_Param:_ **checkAll** - flag indicating whether to check all items in the ListView


### Class: EntitiesListControl
#### `FilterEntitiesList(System.String)` 
_Summary:_ Filter the entities list against the provided string 


### Class: EntitiesListControl
#### `FilterEntitiesList()` 
_Summary:_ Filter the entities list using the text in the text box. 


### Class: EntitiesListControl
#### `ResetGroups(System.Collections.Generic.List{System.Windows.Forms.ListViewItem})` 
_Summary:_ Reset the groups on the list view control 
_Param:_ **items** - 


### Class: EntitiesListControl
#### `components` 
_Summary:_ Required designer variable. 


### Class: EntitiesListControl
#### `Dispose(System.Boolean)` 
_Summary:_ Clean up any resources being used. 
_Param:_ **disposing** - true if managed resources should be disposed; otherwise, false.


### Class: EntitiesListControl
#### `InitializeComponent()` 
_Summary:_ Required method for Designer support - do not modify the contents of this method with the code editor. 


### Class: ConfigurationInfo
#### `FilterEntity(System.String)` 
_Summary:_ Helper method that will tell whether to filter a given Entity based on its Logical Name 
_Param:_ **logicalName** - Entity Logical Name
_Returns:_ 


### Class: ConfigurationInfo
#### `FilterItem(System.String,System.Collections.Generic.List{Futurez.Xrm.XrmToolbox.Controls.FilterInfo})` 
_Summary:_ Iterate through all of the filters for the specific item, return true if it matches one of the filter criteria 
_Param:_ **matchName** - Item to be matched, such as Attribute Schema Name or Entity Logical Name
_Param:_ **filters** - Filter Info collection


### Class: OpenFileNameEditor
#### `OpenFileNameEditor` 
_Summary:_ Helper class that will display the Open File Dialog in the Property Grid thanks to: https://stackoverflow.com/questions/1858960/how-can-i-get-a-propertygrid-to-show-a-savefiledialog 


### Class: ListViewItemComparer
#### `ListViewItemComparer` 
_Summary:_ ListView Item Compare taken from XrmToolbox: [ListViewItemComparer.cs](https://github.com/MscrmTools/XrmToolBox/blob/master/Plugins/MsCrmTools.MetadataDocumentGenerator/Helper/ListViewItemComparer.cs) 

### Dependencies

### Additional Notes
The solution contains an additional XrmToolbox project for some really simple testing.  This demonstrates how to programmatically load the control, apply some filters, and capture the exposed events.




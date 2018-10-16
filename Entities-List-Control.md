## Entities List Control

## **Overview**
The [Futurez.XrmToolbox.Controls](https://github.com/jamesnovak/Futurez.XrmToolbox.Controls/tree/master/Futurez.XrmToolbox.Controls) solution contains the EntitiesListControl WinForm User Control. This control loads a list of Entities for the current connection and exposes properties, methods, and events to the parent XrmToolbox plugin control. This is intended to encapsulate the loading and displaying of Entities on the current connection instance and allow users to select one or more Entities. Once selected, the hosting XrmToolbox plugin control will have access to the entities loaded, those selected within the control, etc.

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


## **Interface**
Below is some generated notes from the Visual Studio documentation XML file.  (I modified a nice XSLT from Gary Gocek ([http://www.gocek.org/software/visual-studio-xml-doc.xsl](http://www.gocek.org/software/visual-studio-xml-doc.xsl)) to generate some Markdown.)



### _Properties_
Public properties available on the EntitiesListControl.

#### `ColumnDisplayMode`
_Summary:_ Display additional column details or Name and Entity Logical Name only

#### `Checkboxes`
_Summary:_ Flag indicating whether to display Checkboxes in the ListView control

#### `EntityTypes`
_Summary:_ Defines which Entity types should be loaded on retrieve.

#### `EntityFilters`
_Summary:_ List of Entities to excluded upon retrieval.

#### `EntityRequestFilters`
_Summary:_ List of EntityFilters to be applied on the

#### `RetrieveAsIfPublished`
_Summary:_ Flag indicating whether to retrieve the metadata that has not been published

#### `GroupByType`
_Summary:_ Flag indicating whether to group the Entities by System or Custom type

#### `DisplayToolbar`
_Summary:_ Toggle the display of the toolbar within the control

#### `ListFilterString`
_Summary:_ Filter string for the toolbar

#### `ListSortOrder`
_Summary:_ Current SortOrder for the Entity List View

#### `ListSortColumn`
_Summary:_ Current SortColumn index for the Entity List View

#### `CheckedEntities`
_Summary:_ List of all checked EntityMetadata objects in the ListView

#### `SelectedEntity`
_Summary:_ The currently selected EntityMetadata object in the ListView

#### `AllEntities`
_Summary:_ List of all loaded EntityMetadata objects for the current connection


### _Methods_
Public methods for actions available on the EntitiesListControl

#### `Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Initialize the control with the parent XrmToolbox control and the active Organization Service
_Param:_ **parent** - Reference to the containing XrmToolbox control
_Param:_ **service** - reference to the active IOrganizationService
_Exception:_ (T:System.InvalidOperationException) Will be thrown if the Initialize has not been called.

#### `Close()`
_Summary:_ Close the control and release all resources

#### `ClearData()`
_Summary:_ Clear out the saved entities list and update the ListView

#### `LoadData()`
_Summary:_ Load the Entities using the current IOrganizationService. The call is asynchronous and will leverage the WorkAsync object on the parent XrmToolbox control
_Exception:_ (T:System.InvalidOperationException) Will be thrown if the Initialize has not been called.

#### `UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Update the active connection and IOrganizationService reference for the control This will clear the current list of EntityMetadata objects in the ListView.
_Param:_ **newService** - New active instance of the IOrganizationService

#### `FilterEntitiesList(System.String)`
_Summary:_ Filter the entities list against the provided string

#### `CheckAll()`
_Summary:_ Check all items in the ListView

#### `CheckEntities(System.Collections.Generic.List{System.String})`
_Summary:_ Check all items in the ListView

#### `CheckNone()`
_Summary:_ Uncheck all items in the ListView

#### `PopulateListView()`
_Summary:_ Load the Entities into the list view, binding the columns based on the control properties

#### `SortEntitiesList(System.Int32,System.Windows.Forms.SortOrder)`
_Summary:_ External method to allow sorting of the Entities List
_Param:_ **sortColumn** - 
_Param:_ **sortorder** - 

### _Events_
Public events for actions available on the EntitiesListControl

#### `ProgressChanged`
_Summary:_ Event fired when the progress changes for an async event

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


## Helper Classes and Enums
Some additional helper classes used in the configuration 

#### `EnumLoggingLevel.EnumLoggingLevel`
_Summary:_ Logging level for general actions in the code

#### `EnumEntityTypes.EnumEntityTypes`
_Summary:_ Types of Entities that should be retrieved

#### `ListViewColumnDisplayMode.ListViewColumnDisplayMode`
_Summary:_ Display mode for the List View control

#### `EnumFilterMatchType.EnumFilterMatchType`
_Summary:_ Type of filter action to be applied for Filter Text

### Class ConfigurationInfo

#### `ConfigurationInfo`
_Summary:_ Helper class to capture general configuration settings

#### `FilterEntity(System.String)`
_Summary:_ Helper method that will tell whether to filter a given Entity based on its Logical Name
_Param:_ **logicalName** - Entity Logical Name
_Returns:_ 

#### `FilterItem(System.String,System.Collections.Generic.List{Futurez.XrmToolbox.Controls.FilterInfo})`
_Summary:_ Iterate through all of the filters for the specific item, return true if it matches one of the filter criteria
_Param:_ **matchName** - Item to be matched, such as Attribute Schema Name or Entity Logical Name
_Param:_ **filters** - Filter Info collection

#### `EntityTypes`
_Summary:_ Which Entity types should be loaded on retrieve.

#### `EntityFilters`
_Summary:_ List of filters to be applied to Entity retrieval and generation. These are Entities that you want to be excluded from the list and not generated in the template.

#### `EntityRequestFilters`
_Summary:_ List of EntityFilters to be applied on the

#### `RetrieveAsIfPublished`
_Summary:_ Flag indicating whether to retrieve the metadata that has not been published

#### `ColumnDisplayMode`
_Summary:_ Display additional column details or Name and Entity Logical Name only

#### `LoggingLevel`
_Summary:_ Toggle to enable logging while generating the templates


### Class: FilterInfo
#### `FilterInfo`
_Summary:_ Class that provides a method for capturing general filter criteria

#### `FilterString`
_Summary:_ Text that will be matched on the filter

#### `FilterMatchType`
_Summary:_ The type of matching that should be performed.

#### `ToString()`
_Summary:_ Helper method for formatting the display of the filter criteria

### Class: ListViewItemComparer

### `ListViewItemComparer`
_Summary:_ ListView Item Compare taken from XrmToolbox: https://github.com/MscrmTools/XrmToolBox/blob/master/Plugins/MsCrmTools.MetadataDocumentGenerator/Helper/ListViewItemComparer.cs
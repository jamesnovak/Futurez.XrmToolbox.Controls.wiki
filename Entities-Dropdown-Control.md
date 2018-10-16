#### `EntitiesDropdownControl.EntitiesDropdownControl`
_Summary:_ Shared XrmToolbox Control that will load a list of entities into a Dropdown control

#### `EntitiesDropdownControl.#ctor()`
_Summary:_ Constructor

#### `EntitiesDropdownControl.SelectedEntity`
_Summary:_ The currently selected EntityMetadata object in the ListView

#### `EntitiesDropdownControl.AllEntities`
_Summary:_ List of all loaded EntityMetadata objects for the current connection

#### `EntitiesDropdownControl.ProgressChanged`
_Summary:_ Event fired when the progress changes for an async event

#### `EntitiesDropdownControl.InitializeComplete`
_Summary:_ Event fired when Initialize() completes

#### `EntitiesDropdownControl.LoadDataComplete`
_Summary:_ Event that fires when () completes

#### `EntitiesDropdownControl.ClearDataComplete`
_Summary:_ Event that fires when ClearData() completes

#### `EntitiesDropdownControl.CloseComplete`
_Summary:_ Event that fires when Close() completes

#### `EntitiesDropdownControl.SelectedItemChanged`
_Summary:_ Event that fires when the Selected Item changes

#### `EntitiesDropdownControl.SelectedItemChangedEventArgs`
_Summary:_ Event Arguments for the Selected Item Changed event that provides the new Selected EntityMetadata object

#### `EntitiesDropdownControl.SelectedItemChangedEventArgs.Entity`
_Summary:_ The new Selected EntityMetadata object

#### `EntitiesDropdownControl.SelectedItemChangedEventArgs.#ctor(Microsoft.Xrm.Sdk.Metadata.EntityMetadata)`
_Summary:_ Constructor
_Param:_ **entity** - 

#### `EntitiesDropdownControl.ClearData()`
_Summary:_ Clear all loaded data in your control

#### `EntitiesDropdownControl.Close()`
_Summary:_ Close the control and release anything that might be hanging around

#### `EntitiesDropdownControl.Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Initialize the control with parent and service references
_Param:_ **parent** - 
_Param:_ **service** - 

#### `EntitiesDropdownControl.LoadData()`
_Summary:_ Load the list of entities

#### `EntitiesDropdownControl.UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Handle the updated connection
_Param:_ **newService** - Reference to the new IOrganizationService

#### `EntitiesDropdownControl.components`
_Summary:_ Required designer variable.

#### `EntitiesDropdownControl.Dispose(System.Boolean)`
_Summary:_ Clean up any resources being used.
_Param:_ **disposing** - true if managed resources should be disposed; otherwise, false.

#### `EntitiesDropdownControl.InitializeComponent()`
_Summary:_ Required method for Designer support - do not modify the contents of this method with the code editor.

#### `FilterInfo.FilterInfo`
_Summary:_ Class that provides a method for capturing general filter criteria

#### `FilterInfo.FilterString`
_Summary:_ Text that will be matched on the filter

#### `FilterInfo.FilterMatchType`
_Summary:_ The type of matching that should be performed.

#### `FilterInfo.ToString()`
_Summary:_ Helper method for formatting the display of the filter criteria
_Returns:_ 

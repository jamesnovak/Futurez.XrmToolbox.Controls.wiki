## Entities Dropdown Control
Shared XrmToolbox Control that will load a list of entities into a Dropdown control
![Entities Dropdown Control](https://i0.wp.com/futurezconsulting.com/wp-content/uploads/2018/10/Entity-Dropdown-Control.png)

### _Properties_
Public properties available on the EntitiesDropdownControl.

#### `SelectedEntity`
_Summary:_ The currently selected EntityMetadata object in the ListView

#### `AllEntities`
_Summary:_ List of all loaded EntityMetadata objects for the current connection

### _Methods_
Public methods for actions available on the EntitiesDropdownControl

#### `ClearData()`
_Summary:_ Clear all loaded data in your control

#### `Close()`
_Summary:_ Close the control and release anything that might be hanging around

#### `Initialize(XrmToolBox.Extensibility.PluginControlBase,Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Initialize the control with parent and service references
_Param:_ **parent** - 
_Param:_ **service** - 

#### `LoadData()`
_Summary:_ Load the list of entities

#### `UpdateConnection(Microsoft.Xrm.Sdk.IOrganizationService)`
_Summary:_ Handle the updated connection
_Param:_ **newService** - Reference to the new IOrganizationService

#### `Dispose(System.Boolean)`
_Summary:_ Clean up any resources being used.
_Param:_ **disposing** - true if managed resources should be disposed; otherwise, false.

### _Events_
Events raised by both user interaction or the completion of certain actions.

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

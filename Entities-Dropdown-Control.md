## Entities Dropdown Control
Shared XrmToolbox Control that will load a list of entities into a Dropdown control
## **Overview**
The [Futurez.XrmToolbox.Controls](https://github.com/jamesnovak/Futurez.XrmToolbox.Controls/tree/master/Futurez.XrmToolbox.Controls) solution contains the EntitiesDropdownControl WinForm User Control. This control loads a list of Entities for the current connection into a standard Dropdown and exposes properties, methods, and events to the parent XrmToolbox plugin control. This is intended to encapsulate the loading and displaying of Entities on the current connection and allow users to select an Entity from the list. Once selected, the hosting XrmToolbox plugin control will have access to the loaded Entities list and the selected Entity within the control.

The EntitiesDropdownControl can be placed on the XrmToolbox plugin control with little setup.  At a minimum, the Initialize method must be called on the control to pass the parent XrmToolbox plugin control and the active IOrganizationService connection information.  For example:

    EntitiesDropdownControl.Initialize(this, Service);

Once initialization is complete, the control can operate somewhat independently. The EntitiesDropdownControl contains a button that allows user to reload a list of Entities.

All public methods, properties, and events are listed in the following section.

## **Interface**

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

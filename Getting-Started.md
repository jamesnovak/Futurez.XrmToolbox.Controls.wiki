# Using the Shared XrmToolbox Controls
The XrmToolbox controls can now be installed using NuGet.  
The current package can be found on NuGet here: https://www.nuget.org/packages/Futurez.XrmToolbox.Controls/

When starting a new XrmToolbox plugin project, you can install the controls for immediate use.

## NuGet Package Manager for Solution 
Search for the NuGet package by name: Futurez.XrmToolbox.Controls
This package has a dependency on the XrmToolBoxPackage.

![Search NuGet](https://futurezconsulting.com/wp-content/uploads/2018/10/Search-Nuget-Solution-Packages.png)

## Command Line Installation
Installation using the command line (current version): 
`Install-Package Futurez.XrmToolbox.Controls -Version 1.2018.10.2`

## References and Toolbox
Once installed, you will see your solution references updated items in your Visual Studio toolbox pane:

<div style="vertical-align:top">
<img align="top" src="https://futurezconsulting.com/wp-content/uploads/2018/10/Updated-References.png" /> 
<img align="top" src="https://futurezconsulting.com/wp-content/uploads/2018/10/Toolbox-Available-Controls.png" /> 
</div>

## Usage
Each control provides custom properties and methods and you can review control specific wiki pages for those details. But all controls in the library implement a common interface, IXrmToolboxControl. The interface includes the following methods and events:

#### Methods
These methods allow you to interact with the control programmatically.

`void Initialize(PluginControlBase parent, IOrganizationService Service);` - pass a reference to your host control to the child control, sharing the connection information and async worker objects

`void LoadData();` - Load any data required for the child control

`void ClearData();` - Clear any data loaded in the child control

`void Close();` - Perform any cleanup before close

`void UpdateConnection(IOrganizationService newService);` - Update the Service reference when the connection changes (taken from IPlugin)

#### Events
Each child control will raise these events according to their implementation.  The parent control can register for these events as needed.
`event EventHandler InitializeComplete` - Initialization of the control is complete

`event EventHandler LoadDataComplete` - LoadData method has completed

`event EventHandler<ProgressChangedEventArgs> ProgressChanged` - Notify the parent of the Progress Change event

`event EventHandler ClearDataComplete` - ClearData method has completed 

`event EventHandler CloseComplete` - Close method has been completed.
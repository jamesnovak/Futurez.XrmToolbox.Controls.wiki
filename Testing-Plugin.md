## Test Plugin
Included in the solution is a plugin shell for testing the Shared Controls.  This is a simple plugin that allows you to edit some of the public properties at runtime for testing.

![Control Tester Plugin](https://futurezconsulting.com/wp-content/uploads/2018/10/Control-Tester-Plugin.png)

This plugin project includes a reference to the Shared Controls project.  It is intended to test the load and initialization of the Shared Controls though it now only includes the single Entity List View control as a test.

In the left hand pane, you will see the Entities List View Control.

In the center pane, you can view either the properties of the Entity List View control itself or the selected Entity within the Entity List View.  If you view the control properties, you can change some of the properties at runtime.  For example, you can toggle the display mode from Compact to Expanded and see the change in the available columns, or you can toggle the toolbar hidden or shown.

In the right most pane, you can view the events that will fire from the Entity List View.  For example, InitializeComplete, ClearDataComplete, etc. 

As more controls are added, this project will be updated.

## To Deploy
This is an XrmToolbox plugin, so it should be deployed into the Plugins folder of your XrmToolbox installation.  The build process should ILmerge the Shared Controls assembly so the test Plugin will be self contained. 

Once you reload XrmToolbox, you will see the tester plugin in your list: 
<img align="middle" src="https://futurezconsulting.com/wp-content/uploads/2018/10/Control-Tester-Plugin-in-List.png" />
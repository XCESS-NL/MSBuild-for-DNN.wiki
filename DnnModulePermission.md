Used for extended permissions for the extension. Add an attribute to the View control to have the build extension add a \<Permissions\> tag to the manifest file.### Usage    [DnnModulePermission(string code, string key, string name)]### Attributes|	Attribute	|	Type	|	Description	||:--- |:--- |:--- || code| string | module defintiion name  || key | string | Key used for the extended permission || name | string | Friendly name of the permission |### References### TypesNone ### Example
	[DnnModulePermission("YOUR_MODULE", "PERMISSION_NAME", "Friendly Permission Name")] 
	partial class YourView
	{
		//View control
	}
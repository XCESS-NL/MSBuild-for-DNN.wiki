Each control that must be included in the manifest file, must have its properties filled. To do this you can add the DnnModuleControlProperties attribute to the class. This attribute will take the propperties as input. When the attribute is not added to a UserControl, it will still be added to the resources.zip file, but it will not be a Control in the module definition.

### Usage
    [DnnModuleControl(controlKey, name, controlType)]

### References

### Types and properties

controlKey: 

    DnnModuleControlKeys.Edit
    DnnModuleControlKeys.Settings
    DnnModuleControlKeys.View

controlType: Specifies the  control types available

    public enum DnnControlType
    {
        SkinObject,
        Anonymous,
        View,
        Edit,
        Admin,
        Host
    }
 
### Example

    [DnnModuleControl(DnnModuleControlKeys.View, "Test View", DnnControlType.View)]
    public partial class View : UserControl
        { ...
        }

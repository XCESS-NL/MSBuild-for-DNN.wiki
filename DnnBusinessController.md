The businesscontroller contains information about the implemented interfaces. This will also generate the \<Supported Features\>
    tag. When the module implements the IUpgradeable interface it will also need an \<eventmessage\>
        tag in the manifest file.

        Specifies name of the package

        ### Usage

        DnnBusinessController

        ### Types

        None

        ### Example


        [DnnBusinessController]
        public class FeatureController : ISearchable, IUpgradeable
        {
        #region Implementation of ISearchable

        public SearchItemInfoCollection GetSearchItems(ModuleInfo ModInfo)
        {
        ...
        }

        #endregion

        #region Implementation of IUpgradeable

        public string UpgradeModule(string Version)
        {
        ...
        }

        #endregion
        }

### References

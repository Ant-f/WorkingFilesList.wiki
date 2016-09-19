* **WorkingFilesList**

  Files to build the Visual Studio extension.

  * **WorkingFilesList.Ioc**

    IoC related files, exclusive of the modules themselves.

    * **WorkingFilesList.Ioc.Modules**

      Ninject modules specifying bindings for interfaces and implementations within the `WorkingFilesList.ToolWindow` project.

  * **WorkingFilesList.Resources**

    Icons for the extension, exclusive of those used within the tool window.

* **WorkingFilesList.ToolWindow**

  Project containing files to build the tool window itself.

  * **WorkingFilesList.ToolWindow.Design**

    Files that support the design of the tool window, but are not used in the build process.

    * **WorkingFilesList.ToolWindow.Design.ClassDiagram**

      Visual Studio class diagrams of selected classes within the project.

    * **WorkingFilesList.ToolWindow.Design.DesignTimeData**

      Data that is used (only) at design time within the Visual Studio XAML designer, to aid the layout/design process.

  * **WorkingFilesList.ToolWindow.Factory**

    Data-object factories that encapsulate object-setup logic.

  * **WorkingFilesList.ToolWindow.Interface**

    Interfaces for classes within `WorkingFilesList.ToolWindow`.

  * **WorkingFilesList.ToolWindow.Model**

    Data model classes that contain minimal logic, e.g. to raise `PropertyChanged` where necessary.

    * **WorkingFilesList.ToolWindow.Model.SortOption**

      Data model classes representing the user-selectable options for sorting/ordering the files displayed within the tool window.

  * **WorkingFilesList.ToolWindow.Repository**

    Repositories for retrieving/storing settings made within the tool window.

  * **WorkingFilesList.ToolWindow.Service**

    Logic-encapsulating services used to perform various tasks within the tool window; generally stateless.

    * **WorkingFilesList.ToolWindow.Service.EventRelay**

      Services that subscribe to events from the Visual Studio extensibility model, and invoke methods on relevant services/view model objects with the received event data when raised.

    * **WorkingFilesList.ToolWindow.Service.Locator**

      Service locator classes, used to facilitate data binding in XAML.

  * **WorkingFilesList.ToolWindow.View**

    Classes corresponding to the views of data within the tool window.

    * **WorkingFilesList.ToolWindow.View.Controls**

      Custom controls used within the tool window.

      * **WorkingFilesList.ToolWindow.View.Controls.Command**

        Implementations of `System.Windows.Input.ICommand` that view objects of custom controls can data bind to.

    * **WorkingFilesList.ToolWindow.View.Converter**

      Implementations of `System.Windows.Data.IValueConverter` used in the View layer to convert data in data bindings.

    * **WorkingFilesList.ToolWindow.View.Icon**

      Icons used on buttons in the tool window.

    * **WorkingFilesList.ToolWindow.View.Theme**

      XAML resource dictionaries containing custom WPF styles and templates.

  * **WorkingFilesList.ToolWindow.ViewModel**

    View model classes for data bind within the View layer; classes may or may not contain state.

    * **WorkingFilesList.ToolWindow.ViewModel.Command**

      Implementations of `System.Windows.Input.ICommand` for data binding from the view layer.

    * **WorkingFilesList.ToolWindow.ViewModel.UserPreference**

      View model classes related to and representing user preferences within the tool window, e.g. sorting-order of files that are open for editing; whether or not to associate projects with colours, etc.

      * **WorkingFilesList.ToolWindow.ViewModel.UserPreference.UpdateReaction**

        Classes containing logic to be run as a reaction to updating specific user preferences.

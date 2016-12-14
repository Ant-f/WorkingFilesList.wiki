# WorkingFilesList
Files to build the extension and integrate it into Visual Studio.

* **ClassDiagram:**
  _Class diagrams for selected classes in the solution. Not used in the build process._

* **WorkingFilesList.Ioc:**
  _IoC related files, exclusive of the modules themselves._

  * **WorkingFilesList.Ioc.Modules:**
    _Ninject modules specifying bindings for interfaces and implementations within
    the solution._

* **WorkingFilesList.Resources:**
    _Icons for the extension, exclusive of those used within the tool window._



# WorkingFilesList.Core
Code used by within both `WorkingFilesList.ToolWindow` and `WorkingFilesList.OptionsDialoguePage`

* **WorkingFilesList.Core.Controls:**
  _Contains code for the `NumericUpDown` control._

  * **WorkingFilesList.Core.Controls.Command:**
    _Commands for the buttons on the `NumericUpDown` control._

* **WorkingFilesList.Core.Interface:**
  _Interfaces used in both `WorkingFilesList.ToolWindow` and `WorkingFilesList.OptionsDialoguePage`_

* **WorkingFilesList.Core.Model:**
  _Data model classes that contain minimal logic, e.g. to raise `PropertyChanged`
  where necessary._

  * **WorkingFilesList.Core.Model.SortOption:**
    _Data model classes representing the user-selectable options for sorting/ordering
    the files displayed within the tool window._

* **WorkingFilesList.Core.Service**

  * **WorkingFilesList.Core.Service.Locator:**
    _Service locator; used to facilitate data binding in XAML, and also where
    constructor injection is not possible (e.g. the constructor of `OptionsPage`)_

* **WorkingFilesList.Core.Theme:**
  _XAML resource dictionaries containing custom WPF styles and templates._



# WorkingFilesList.OptionsDialoguePage
Code to add a page to the Visual Studio `Tools -> Options` dialogue.

* **WorkingFilesList.OptionsDialoguePage.Factory:**
_Object factories, the use of which facilitate unit testing other components._

* **WorkingFilesList.OptionsDialoguePage.Interface:**
  _Interfaces for classes within `WorkingFilesList.OptionsDialoguePage`._

* **WorkingFilesList.OptionsDialoguePage.Service:**
  _Logic-encapsulating stateless services used to perform various tasks within
  the options page._

* **WorkingFilesList.OptionsDialoguePage.View:**
  _UI Layout for the options-page controls._

* **WorkingFilesList.OptionsDialoguePage.ViewModel:**
  _View model classes for data binding within the View layer._

  * **WorkingFilesList.OptionsDialoguePage.ViewModel.Command:**
    _`System.Windows.Input.ICommand` implementations for data binding from the
    view layer._



# WorkingFilesList.ToolWindow
Files to build the tool window itself.

* **WorkingFilesList.ToolWindow.Design.DesignTimeData:**
    _Data that is used (only) at design time within the Visual Studio XAML
    designer, to aid the layout/design process._

* **WorkingFilesList.ToolWindow.Factory:**
  _Data-object factories that encapsulate object-setup logic._

* **WorkingFilesList.ToolWindow.Interface:**
  _Interfaces for classes within `WorkingFilesList.ToolWindow`._

* **WorkingFilesList.ToolWindow.Repository:**
  _Repositories for retrieving/storing settings made within the tool window._

* **WorkingFilesList.ToolWindow.Service:**
  _Logic-encapsulating services used to perform various tasks within the tool window;
  generally stateless._

  * **WorkingFilesList.ToolWindow.Service.EventRelay:**
    _Services that subscribe to events from the Visual Studio extensibility model,
    and invoke methods on relevant services/view model objects with the received
    event data when raised._

  * **WorkingFilesList.ToolWindow.Service.DocumentIcon:**
    _Contains file-type icons._

* **WorkingFilesList.ToolWindow.View:**
  _Classes corresponding to the views of data within the tool window._

  * **WorkingFilesList.ToolWindow.View.Controls:**
    _Custom controls used within the tool window._

    * **WorkingFilesList.ToolWindow.View.Controls.Command:**
      _Implementations of `System.Windows.Input.ICommand` that view objects of
      custom controls can data bind to._

  * **WorkingFilesList.ToolWindow.View.Icon:**
    _Icons used on buttons in the tool window._

  * **WorkingFilesList.ToolWindow.View.Theme:**
  _XAML resource dictionaries containing custom WPF styles and templates used
  exclusively in `WorkingFilesList.ToolWindow`._

* **WorkingFilesList.ToolWindow.ViewModel:**
  _View model classes for data bind within the View layer; classes may or may not contain state._

  * **WorkingFilesList.ToolWindow.ViewModel.Command:**
    _Implementations of `System.Windows.Input.ICommand` for data binding from the view layer._

  * **WorkingFilesList.ToolWindow.ViewModel.UserPreference:**
    _View model classes related to and representing user preferences within the tool
    window, e.g. sorting-order of files that are open for editing; whether or not
    to associate projects with colours, etc._

    * **WorkingFilesList.ToolWindow.ViewModel.UserPreference.UpdateReaction:**
      _Classes containing logic to be run as a reaction to updating specific user preferences._

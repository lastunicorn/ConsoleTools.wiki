## What is it?

ConsoleTools is a set of tools and "controls" for the .net Console that help reading and displaying data from/to the user.

_**Note**: Until reaching the version 1.0.0 the controls will NOT ensure backwards compatibility._


## Bugs and feature requests

For any bug or feature request please add a **[new issue](https://github.com/lastunicorn/ConsoleTools/issues/new)** on **GitHub**.


## Controls
This is a list of most important controls that are provided by this library.
There is a DataGrid control that can display tabular data, there is a progress bar, a spinner, menus, etc.

All controls have configurable top and bottom margins and paddings.

### [[DataGrid|DataGrid]]
Displays tabular data. Optionally, it can display a title, column headers, different types of borders, cell margins, etc.

[[/images/data-grid-example-result.png|DataGrid Example Result]]

### [[Yes/No Question|YesNoQuestion Control]]
Asks a question to the user and expects a yes/no answer.

[[/images/yes-no-cancel-control-example-result.png|YesNoCancel Example Result]]

### [[Progress Bar|ProgressBar]]
Displays a progress bar, to show the amount of finished work.

[[/images/progress-bar-example-result.png|ProgressBar Example Result]]

### [[Spinner|Spinner]]
A "loading" control to be displayed while running an asynchronous jobs for which the remaining work cannot be estimated.

### [[Scroll Menu|ScrollMenu]]
A menu where the user can navigate through the items with up/down keys.

[[/images/scrollable-menu-example-result.png|ScrollMenu Example Result]]

### [[TextMenu|TextMenu]]
A menu where the user selects an item by typing its id.

[[/images/text-menu-example-result.png|TextMenu Example Result]]

### [[Prompter|Prompter]]
Displays a prompter and waits for the user to type a command.

### [[Pause Control|Pause]]
Custom text, custom unpause key, the usual top and bottom margins.

[[/images/pause-control-quick-example-result.png|Pause Control Quick Example Result]]

### Read/Write value
Reads or writes a value from/to the console.
[[Read Value|ValueInput Control]] - [[Write Value|ValueOutput Control]]

[[/images/text-input-control-instance-example-result.png|TextInput Control Instance Example Result]]

[[/images/text-output-control-instance-example-result.png|TextOutput Instance Example Result]]

### Read/Write list of values:
Reads or displays a list of values from/to the user.
[[Read List of Values|ListInput Control]] - [[Write List of Values|ListOutput Control]]

[[/images/list-input-control-quick-example-result.png|ListInput Quick Example Result]]

### Other controls:
- [[ControlRepeater|ControlRepeater]] - Repeatedly display a specific control until it is closed.
- [[Sound|Sound]] - A class that helps you make short sounds on specific frequencies.
- [[Guardian|MachineLevelGuardian]] - A class that helps you prevent multiple instances of the same application.
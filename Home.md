## What is it?

ConsoleTools is a set of tools and "controls" for the .net Console that help reading and displaying data from/to the user.

_**Note**: Until reaching the version 1.0.0 the controls will NOT ensure backwards compatibility._


## Bugs and feature requests

For any bug or feature request please add a **[new issue](https://github.com/lastunicorn/ConsoleTools/issues/new)** on **GitHub**.


## Contents

ConsoleTools contains the following controls:
- Data read/write
  - [[DataGrid|DataGrid]] - Displays tabular data.
  - [[TextBlock|TextBlock]] - Displays a multi-line text.
  - [[Yes/No Question|YesNoQuestion Control]] - Asks a question to the user and expects a yes/no answer.
  - ValueView{T} - [[Read Value|ValueInput Control]] and [[Write Value|ValueOutput Control]] - Reads/Writes a value from/to the user.
  - ListView{T} - [[Read List of Values|ListInput Control]] and [[Write List of Values|ListOutput Control]] - Reads/Displays a list of values from/to the user.
- Progress
  - [[Progress Bar|ProgressBar]] - Displays a progress bar, to show the amount of finished work.
  - [[Spinner|Spinner]] - A "loading" control for the jobs when you cannot estimate the remaining work.
- Menus (Command Providers)
  - [[Scroll Menu|ScrollMenu]] - A menu where the user can navigate through the items with up/down keys
  - [[TextMenu|TextMenu]] - A menu where the user selects an item by typing its id.
  - [[Prompter|Prompter]] - Displays a prompter and waits for the user to type a command.
- Miscellaneous
  - [[Pause Control|Pause]] - Displays a pause text and waits for the user to press a key.
  - [[HorizontalLine|HorizontalLine]] - Creates a horizontal line by repeating a character.
  - [[ControlRepeater|ControlRepeater]] - Repeatedly display a specific control it is closed.
  - [[Sound|Sound]] - A class that helps you make short sounds on specific frequencies.
  - [[Guardian|MachineLevelGuardian]] - A class that helps you prevent multiple instances of the same application.


## Inheritance diagram

[[/images/controls-diagram.png|Controls Diagram]]

- _**Firefox:** Right-click on diagram -> View Image_
- _**Chrome:** Right-click in diagram -> Open image in new tab_
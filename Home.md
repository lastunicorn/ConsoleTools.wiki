ConsoleTools is... well... a set of tools and "controls" for the .net Console.

It provides controls like:
- Data I/O
  - [[Table|Table]] - Displays tabular data.
  - [[Input Value|TextInputControl]] - Reads a value from the user.
  - [[Input List of Values|ListInputControl]] - Reads a list of values of the same type from the user.
  - [[Output Value|TextOutputControl]] - Displays a value to the user.
  - [[Output List of Values|ListOutputControl]] - Displays a list of values to the user.
  - [[Yes/No Control|YesNoControl]] - Asks a question to the user and expects a yes/no answer.
  - [[Pause Control|Pause]] - Displays a pause text and waits for the user to press a key.
- Progress
  - [[Progress Bar|ProgressBar]] - Displays a progress bar, to show the amount of finished work.
  - [[Progress Spinner|ProgressSpinner]] - A "loading" control for the jobs when you cannot estimate the remaining work.
- Menus (Command Providers)
  - [[Selectable Menu|SelectableMenu]] - A menu where the user can navigate through the items with up/down keys
  - [[TextMenu|TextMenu]] - A menu where the user selects an item by typing its id.
  - [[Prompter|Prompter]] - Displays a prompter and waits for the user to type a command.
- Miscellaneous
  - [[Sound|Sound]] - A class that helps you make short sounds on specific frequencies.
  - [[Guardian|MachineLevelGuardian]] - A class that helps you prevent multiple instances of the same application.
  - [[Console MVC Framework|Console MVC]] - A small framework that helps you structure the presentation level of the console application
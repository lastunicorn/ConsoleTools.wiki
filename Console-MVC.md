- Provides an easy way to implement execution flows for each command.
- Configurable CommandProvider (the module used to receive commands from the user)
	- can be a prompter where the user types a command.
	- can be a menu from which the user selects an item.
- Routing table - to associate a command text with a controller (execution flow).
- Optional service provider - If none is provided, the controllers must have parameterless constructors.
	Exceptions: Without a service provider, the controller's constructors can still have as parameters the ConsoleApplication, the ICommandProvider and the ICommand.

Todo:
- Ctrl+C handling
- Ctrl+Z handling

Note:
- This small framework is likely to be moved in a separate project.
- This MVC framework for Console is copying the idea from ASP.NET MVC, but it is not quite an MVC pattern. The name may change in the future.
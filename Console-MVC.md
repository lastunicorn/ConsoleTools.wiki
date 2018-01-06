# Description
Provides an easy way to implement execution flows for commands.

# Features
- **Configurable `CommandProvider`** (the module used to receive commands from the user)
	- can be a prompter where the user types a command.
	- can be a menu from which the user selects an item.
- **Routing table** - Associates a command text with a controller (action).
- **Optional service provider** - If not provided, the controllers must have parameterless constructors.
	Exceptions: Without a service provider, the controller's constructors can receive as parameters the folowing types: `ConsoleApplication`, `ICommandProvider` and `ICommand`.

# In the future
- Ctrl+C handling
- Ctrl+Z handling

# Notes
- This small framework is likely to be moved in a separate project.
- This MVC framework for Console is copying the idea from ASP.NET MVC, but it is not quite an MVC pattern. The name may change in the future.
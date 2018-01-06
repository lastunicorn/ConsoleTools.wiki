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

# Example
```c#
ConsoleApplication consoleApplication = new ConsoleApplication();

consoleApplication.Routes.AddRange(new[]
{
    new Route("whales", typeof(WhalesController)),
    new Route("prompter", typeof(PrompterController)),
    new Route("exit", typeof(ExitController))
});

consoleApplication.Run();
```
WhalesController:
```c#
internal class WhalesController : IController
{
    public void Execute(ReadOnlyCollection<UserCommandParameter> parameters)
    {
        // Display a table of whales
        // ...
    }
}
```
PrompterController:
```c#
internal class PrompterController : IController
{
    private readonly Prompter prompter;

    public PrompterController(ICommandProvider prompter)
    {
        if (prompter == null) throw new ArgumentNullException(nameof(prompter));
        this.prompter = prompter as Prompter;
    }

    public void Execute(ReadOnlyCollection<UserCommandParameter> parameters)
    {
        ChangePrompter();
    }

    private void ChangePrompter()
    {
        TextInputControl<string> textInputControl = new TextInputControl<string>("New Prompter Text:");
        prompter.PrompterText = textInputControl.Read();
    }
}
```
ExitController:
```c#
internal class ExitController : IController
{
    private readonly ConsoleApplication consoleApplication;

    public ExitController(ConsoleApplication consoleApplication)
    {
        if (consoleApplication == null) throw new ArgumentNullException(nameof(consoleApplication));
        this.consoleApplication = consoleApplication;
    }

    public void Execute(ReadOnlyCollection<UserCommandParameter> parameters)
    {
        AskToExit();
    }

    private void AskToExit()
    {
        YesNoControl yesNoControl = new YesNoControl("Are you sure you want to exit?")
        {
            DefaultOption = YesNoAnswer.Yes
        };

        YesNoAnswer answer = yesNoControl.ReadAnswer();

        if (answer == YesNoAnswer.Yes)
        {
            CustomConsole.WriteLine();
            CustomConsole.WriteLine("Bye!");
            consoleApplication.Exit();
        }
        else
        {
            CustomConsole.WriteLine();
        }
    }
}
```
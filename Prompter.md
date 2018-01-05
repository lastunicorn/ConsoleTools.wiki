# Description
- Displays a prompter and waits for the user to write a command.
- Useful when writing a stateful cli application in which the user can write commands to the console.

# Features
- Read a single command or run in a loop, to read commands until the Stop method is called.
- Customizable prompter text.
- Customizable prompter glyph.
- Customizable amount of space before and after the prompter.
- EnsureBeginOfLine - If the cursor is not at the begin of the line when the prompter must be displayed, the prompter is displayed on the next line.

# Example
Note: For a complete example please see the demo project.
```c#
private static void StartDemo()
{
    prompter = new CommandProviders.Prompter();
    prompter.NewCommand += HandleNewCommand;

    prompter.Run();
}

private static void HandleNewCommand(object sender, NewCommandEventArgs e)
{
    try
    {
        IController controller = CreateController(e.Command);
        controller.Execute(e.Command.Parameters);
    }
    catch (Exception ex)
    {
        CustomConsole.WriteError(ex);
    }
    finally
    {
        CustomConsole.WriteLine();
    }
}

private static IController CreateController(CliCommand command)
{
    switch (command.Name)
    {
        case "q":
        case "quit":
        case "exit":
            return new ExitController(prompter);

        case "help":
            return new HelpController();

        case "whale":
        case "whales":
            return new WhaleController();

        case "prompter":
            return new PrompterController(prompter);

        default:
            return new UnknownCommandController(command);
    }
}
```
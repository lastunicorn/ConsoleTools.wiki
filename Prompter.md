# Description
- Displays a prompter and waits for the user to write a command.
- Useful when writing a stateful CLI application in which the user can write commands to the console.

# Features
- **Read one command** - Read a single command, parses and returns it.
- **Read infinite commands** - Reads commands in a loop until the Stop method is called.
- **Customizable prompter text**
- **Customizable prompter glyph**
- **Customizable amount of space before and after the prompter**
- **Display at the begin of line** - If the cursor is not at the begin of the line, the prompter is displayed on the next line.

# Example
## Read until Stop()
_**Note**: For a complete example please see the demo project._
```c#
private static void RunDemo()
{
    Prompter prompter = new Prompter();
    prompter.NewCommand += HandleNewCommand;

    prompter.Run();
}

private static void HandleNewCommand(object sender, NewCommandEventArgs e)
{
    try
    {
        CliCommand command = e.Command;
        // Do something based on the command.
    }
    catch (Exception ex)
    {
        CustomConsole.WriteError(ex);
    }
}
```
## Read one
```c#
private static void RunDemo()
{
    Prompter prompter = new Prompter();
    CliCommand = command = prompter.RunOnce();
}
```
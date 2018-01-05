Description:
- Displays a prompter and waits for the user to write a command.
- Useful when writing a stateful cli application in which the user can write commands to the console.

Features:
- Read a single command or run in a loop, to read commands until the Stop method is called.
- Customizable prompter text.
- Customizable prompter glyph.
- Customizable amount of space before and after the prompter.
- EnsureBeginOfLine - If the cursor is not at the begin of the line when the prompter must be displayed, the prompter is displayed on the next line.
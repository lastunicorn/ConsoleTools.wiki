# Description
Displays a message to the Console and waits for the user to press any key.

# Features
- **Custom text message**
- **Custom key that unlocks the pause** - Or any key if none is provided.
- **Hide cursor while pausing**
- **Erase after close** - The pause text will be erased after the user presses the unlock key.

# Example
## Static method (quick)
```c#
Pause.QuickDisplay();
```
Result:

[[/images/pause-control-quick-example-result.png|Pause Control Quick Example Result]]

## Instance (more power)
```c#
Pause pause = new Pause
{
    Text = "Press P key to continue...",
    HideCursor = true,
    UnlockKey = ConsoleKey.P
};
pause.Display();
```
Result:

[[/images/pause-control-instance-example-result.png|Pause Control Instance Example Result]]
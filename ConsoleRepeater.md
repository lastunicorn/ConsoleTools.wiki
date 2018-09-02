# Description
Displays a control repeatedly until the it is explicitly stopped.

# Features
- **It is a Control, too** - The ControlRepeater is itself a Control and it has the same base behavior as any other control.
- **IRepeatableSupport** - If the child Control implements the IRepeatableSupport interface additional support is offered.

# Example
_This example shows the ControlRepeater used to display a TextMenu._
```c#
ControlRepeater menuRepeater = new ControlRepeater
{
    Control = new TextMenu
    {
        Title = new TextBlock
        {
            Text = "Demo Application",
            ForegroundColor = ConsoleColor.Cyan,
            MarginBottom = 1
        },
        MarginTop = 1,
        MarginBottom = 1,
        EraseAfterClose = true
    }
};

menuRepeater.Display();

// Later...
menuRepeater.RequestClose();
```
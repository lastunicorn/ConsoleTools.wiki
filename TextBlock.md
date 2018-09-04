# Description
This control displays a multiline text to the console.

# Features
- **Multiline text**
- **Left, Top, Right and Bottom Margins**
- **Foreground and Background colors**

# Example
```c#
TextBlock textBlock = new TextBlock
{
    Text = "This is a demo for the TextBox control.",
    MarginTop = 1,
    MarginBottom = 1,
    ForegroundColor = ConsoleColor.Cyan
};
textBlock.Display();
```
# Description
Displays a value to the Console output.

# Features
- **Custom label** - The label displayed before the value.
- **Custom space amount between label and value**
- **Writes any type of values** - The ToString method is called to convert the value to a text.
- **Custom color for the label** - Specify the foreground and background colors for the label.

# Example
## Static method (quick)
```c#
ValueOutput.QuickWrite("Name:", "John Doe");
```
Result:

[[/images/text-output-control-quick-example-result.png|TextOutput Quick Example Result]]

## Instance (more power)
```c#
ValueOutput valueOutput = new ValueOutput();

valueOutput.LabelForegroundColor = ConsoleColor.DarkGreen;

valueOutput.Write("First Name:", "John");
valueOutput.Write("Last Name:", "Doe");
valueOutput.Write("Age:", "25");
```
Result:

[[/images/text-output-control-instance-example-result.png|TextOutput Instance Example Result]]
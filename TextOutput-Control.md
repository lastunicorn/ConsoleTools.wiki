# Description
Displays a value to the Console output.

# Features
- **Custom label** - The label displayed before the value.
- **Custom space amount between label and value**
- **Writes any type of values** - The ToString method is called to convert the value to a text.
- **Custom color for the label** - Specify the foreground and background colors for the label.

# Example
```c#
TextOutput textOutput = new TextOutput();

textOutput.Write("First Name:", "John");
textOutput.Write("Last Name:", "Doe");
textOutput.Write("Age:", "25");
```
Result:

[[/images/text-output-control-example-result.png|TextOutput Example Result]]
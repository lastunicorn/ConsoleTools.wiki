# Description
Displays a value to the Console output.

# Features
- Custom label - The label displayed before the value.
- Custom space amount between label and value.
- Writes any type of values. The ToString method is called to convert the value to a text.
- Custom color for the label.

# Todo
- Accept format-args values. (?) Do I need this?
- Custom background color for the label.

# Example
```c#
TextOutputControl textOutputControl = new TextOutputControl();

textOutputControl.Write("First Name:", "John");
textOutputControl.Write("Last Name:", "Doe");
textOutputControl.Write("Age:", "25");
```
Result:

[[/images/text-output-control-example-result.png|TextOutputControl Example Result]]
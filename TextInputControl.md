# Description
- Reads a value from the Console input.

# Features
- Custom label - Displays a label at the top of the list.
- Custom space amount between label and value.
- Custom default value to be used if the user types Enter (string empty).
- Custom type error message - When the input string cannot be converted into the requested type.
- Generic control - Reads any type of data.
- Custom color for the label.

# Todo
- Custom background color for the label.

# Example
```c#
TextInputControl<string> firstNameInputControl = new TextInputControl<string>("First Name:");
string firstName = firstNameInputControl.Read();
```
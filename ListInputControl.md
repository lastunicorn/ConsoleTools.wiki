# Description
Reads a list of values from the Console input.
It stops when an empty string is encountered.

# Features
- Optional label - Displays a label at the top of the list.
- Customizable bullet - The bullet that is displayed in front of each item.
- Customizable space amount after the bullet.
- Customizable items indentation.
- Generic control - Reads any type of data.
- Custom error message for type validation - When the value cannot be converted into the requested type.
- Custom color for the label.

# Todo
- Custom validation mechanism.
- Custom background color for the label.

# Example
```c#
ListInputControl<string> beveragesInputControl = new ListInputControl<string>("What are your prefered beverages?");
List<string> beverages = beveragesInputControl.Read();
```
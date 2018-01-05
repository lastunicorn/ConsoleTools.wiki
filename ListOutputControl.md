# Description
Displays a list of items to the Console output.

# Features
- Optional label - Displays a label at the top of the list.
- Custom bullet - The bullet that is displayed in front of each item.
- Custom space amount after the bullet.
- Custom items indentation.
- Custom color for the label.

# Todo
- Custom background color for the label.

# Example
```c#
ListOutputControl listOutputControl = new ListOutputControl();

string[] colorNames = Enum.GetNames(typeof(ConsoleColor));
listOutputControl.Write("Colors:", colorNames);
```
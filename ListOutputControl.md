# Description
Displays a list of items to the Console output.

# Features
- **Optional label** - Displays a text label at the top of the list.
- **Custom color for the label** - The label can be written with different foreground color.
- **Custom bullet** - Displays custom bullet in front of each item.
- **Custom space amount after the bullet** - Can specify the amount of space to be displayed between the bullet and the value.
- **Custom items indentation** - Specify the amount of space left empty in front of the items.

# In the future
- Custom background color for the label.

# Example
```c#
ListOutputControl listOutputControl = new ListOutputControl();

string[] colorNames = Enum.GetNames(typeof(ConsoleColor));
listOutputControl.Write("Colors:", colorNames);
```
Result:

[[/images/list-output-control-example-result.png|ListOutputControl Example Result]]
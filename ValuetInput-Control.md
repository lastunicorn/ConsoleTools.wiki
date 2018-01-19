# Description
Reads a value from the Console input.

# Features
- **Custom label** - Displays a label before the user types the value.
- **Custom space amount between label and value**
- **Optional default value** - Specify a value to be used if the user press Enter without typing anythig (string empty).
- **Custom error message for type conversion** - When the input string cannot be converted into the requested type.
- **Generic control** - Reads any type of data.
- **Custom label color** - Specify the foreground and background colors for the label.

# Example
## Static method (quick)
```c#
string firstName = ValueInput<string>.QuickRead("First Name:");
```
Result:

[[/images/text-input-control-quick-example-result.png|TextInput Control Quick Example Result]]

## Instance (more power)
```c#
ValueInput<string> firstNameInput = new ValueInput<string>("First Name:");
firstNameInput.LabelForegroundColor = ConsoleColor.Cyan;

string firstName = firstNameInput.Read();
```
Result:

[[/images/text-input-control-instance-example-result.png|TextInput Control Instance Example Result]]

## With default value
```c#
ValueInput<int> numberInput = new ValueInput<int>("Number:");
numberInput.AcceptDefaultValue = true;
numberInput.DefaultValue = 42;

int number = numberInput.Read();
```
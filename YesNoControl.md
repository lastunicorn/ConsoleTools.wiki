# Description
The control displays a question and expects an answer of "yes" or "no".

# Features
TBD

# Example
This is a simple yes/no control with no default value.
```c#
YesNoControl yesNoControl = new YesNoControl("Do you want to continue?");
YesNoAnswer answer = yesNoControl.ReadAnswer();
```
This is a yes/no/cancel control with default value 'Yes'.
```c#
YesNoControl yesNoControl = new YesNoControl("Do you want to continue?")
{
    AcceptCancel = true,
    DefaultOption = YesNoAnswer.Yes
};
YesNoAnswer answer = yesNoControl.ReadAnswer();
```
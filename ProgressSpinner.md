# Description
Displays a progress-like visual bar that moves continuously. It can be used for background jobs for which the remaining work cannot be predicted.

# Features
- Supports templates that control the aspect of the spinner (the displayed text for each frame).
- Can change the interval time of the frames.

# Note:
It does not support changing colors while spinning.

# Example
```c#
StickTemplate spinnerTemplate = new StickTemplate(),

using (ProgressSpinner progressSpinner = new ProgressSpinner(spinnerTemplate))
{
    progressSpinner.StepMiliseconds = SpinnerStepMilliseconds;
    progressSpinner.Text = "Doing some work";

    progressSpinner.Start();

    try
    {
        // Simulate work
        Thread.Sleep(TimeSpan.FromSeconds(5));
    }
    finally
    {
        progressSpinner.Stop();
        CustomConsole.WriteLineSuccess("[Done]");
        CustomConsole.WriteLine();
        CustomConsole.WriteLine();
    }
}
```
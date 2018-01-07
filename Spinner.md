# Description
Displays a progress-like visual bar that moves continuously. It can be used for background jobs for which the remaining work cannot be predicted.

# Features
- **Custom label** - Displays a custom text label in front (left) of the spinner.
- **Optional label** - The label is optional. It can be hidden.
- **Visual Template** - Supports templates that control the aspect of the spinner (the displayed text for each frame).
- **Custom Speed** - Can change the time interval by which the frames are updated, speeding up or slowing down the animation.

# Note
The Visual templates provides, for each frame the text to be displayed. It does not provide any color.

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
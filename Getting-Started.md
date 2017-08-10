# Getting Started
_See the [Sample plugin](https://github.com/LaughingLeader/duality-editor-buttons/tree/master/Sample/CorePlugin) for an example of how to use this plugin. The code provided here won't have the proper namespaces and using directives._

To start, you'll need to implement three different interfaces in three separate classes:
* [IButtonContainer](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonContainer.cs)
> The container holding all the buttom rows, and the property that displays all the buttons.
* [IButtonRow](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonRow.cs)
>Each row of buttons. Also stores how the row is aligned, the background, and the height percentage.
* [IButtonValue](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonValue.cs)
>The actual button. Stores size settings, the label string, the method invoked when clicked on, and button color data.

Buttons are created from classes that implement the *IButtonContainer* interface. IButtonRow holds the list of buttons, and IButtonValue holds the individual button settings.

So to begin, simply implement each interface:

**[EditorButtonContainer.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Sample/CorePlugin/Buttons/EditorButtonContainer.cs)**

**[EditorButtonRow.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Sample/CorePlugin/Buttons/EditorButtonRow.cs)**

**[EditorButton.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Sample/CorePlugin/Buttons/EditorButton.cs)**

Then, in a _Component_, add an **EditorButtonContainer** property and implement the rows and buttons.

**ButtonComponent.cs**
```
[EditorHintCategory("Buttons")]
public class ButtonComponent : Component, ICmpInitializable
{
	[DontSerialize] private EditorButtonContainer singleRowButtonContainer;

	public EditorButtonContainer SingleRowButtonContainer { get => singleRowButtonContainer; set => singleRowButtonContainer = value; }

	public void ButtonHit()
	{
		Log.Editor.Write($"Button was hit!");
	}

	public void OnInit(Component.InitContext context)
	{
		if (context == InitContext.Activate)
		{
			if (singleRowButtonContainer == null)
			{
				singleRowButtonContainer = new EditorButtonContainer("My Buttons", ButtonRowAlign.Center);
				singleRowButtonContainer.ShowPropertyName = true;
				singleRowButtonContainer.Rows.First().Background = new SolidBackground(ColorRgba.Green);

				var testButton = new EditorButton("My Button", ButtonHit, 0.60f);

				singleRowButtonContainer.Rows.First().Buttons.Add(testButton);
			}
		}
	}

	public void OnShutdown(Component.ShutdownContext context) { }
}
```

Now add the ButtonComponent to a GameObject inside the Duality Editor, and your button should be visible!

See also:
* [Button Colors & Backgrounds](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Button-Colors-&-Backgrounds)
* [Tips](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Tips)
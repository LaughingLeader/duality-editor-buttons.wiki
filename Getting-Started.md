_See the [Sample plugin](https://github.com/LaughingLeader/duality-editor-buttons/tree/master/Sample/CorePlugin) for a practical example of how to use this plugin._

## Button Classes
**[EditorButtonContainer.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/EditorButtonContainer.cs)**
> The container holding all the button rows, header settings, and a few other customization options.

**[EditorButtonRow.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/EditorButtonRow.cs)**
> Each row of buttons. Also stores how the row is aligned, the background, row sizing, and the scaling of buttons.

**[EditorButton.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/EditorButton.cs)**
>The actual button. Stores size settings, the label string, the method invoked when clicked on, and button color data.

## Implementation
Buttons need to be attached to Components to work.
Here's a simple example:
```csharp
using Duality;
using Duality.Drawing;
using Duality.Editor;
using EditorButtons.Buttons;
using EditorButtons.Buttons.Backgrounds;
using EditorButtons.Editor;

namespace ButtonSample
{
	[EditorHintCategory("Buttons")]
	public class SimpleButtonComponent : Component, ICmpInitializable
	{
		[DontSerialize] private EditorButtonContainer buttonContainer;

		public EditorButtonContainer Z_ButtonContainer
		{
			get => buttonContainer;
			set => buttonContainer = value;
		}

		public void ButtonHit()
		{
			Log.Editor.WriteWarning($"Button was hit!");
		}

		public void OnInit(Component.InitContext context)
		{
			if (context == InitContext.Activate)
			{
				if (buttonContainer == null)
				{
					var testButton1 = new EditorButton("Test Button 1", ButtonHit);
					var testButton2 = new EditorButton("Test Button 2", ButtonHit, 0.50f);

					var singleRow = new EditorButtonRow(0.75f, testButton1, testButton2);
					singleRow.Background = new SolidBackground(ColorRgba.Green);

					buttonContainer = new EditorButtonContainer("Buttons", ButtonRowAlign.Center, singleRow);
				}
			}
		}

		public void OnShutdown(Component.ShutdownContext context)
		{
		}
	}
}
```
* Button containers will be organized in the Object Inspector in alphabetical order, so you can name your properties accordingly to better position the buttons among your Component properties.
* Rows have a width percentage, and buttons can individually scale as well. If you don't want automatic row scaling, set buttonRow.ScaleMode to ButtonRowScaleMode.Manual.

## Interfaces
You can implement three different interfaces to create your own customized button classes:
* [IButtonContainer](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonContainer.cs)
> The container holding all the button rows, header settings, and a few other customization options.
* [IButtonRow](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonRow.cs)
>Each row of buttons. Also stores how the row is aligned, the background, and the height percentage.
* [IButtonValue](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonValue.cs)

Buttons are created from classes that implement the *IButtonContainer* interface. IButtonRow holds the buttons, and IButtonValue holds the individual button settings.

### See also:
* [Button Colors & Backgrounds](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Button-Colors-&-Backgrounds)
* [Tips](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Tips)
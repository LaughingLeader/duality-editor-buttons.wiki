# Getting Started
_See the [Sample plugin](https://github.com/LaughingLeader/duality-editor-buttons/tree/master/Sample/CorePlugin) for an example of how to use this plugin. The code provided here won't have the proper namespaces and using directives._

To start, you'll need to implement three different interfaces in three separate classes:
* [IButtonContainer](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonContainer.cs)
> The container holding all the buttom rows, and the property that displays all the buttons.
* [IButtonRow](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonRow.cs)
>Each row of buttons. Also stores how the row is aligned, the background, and the height percentage.`
* [IButtonValue](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonValue.cs)
>The actual button. Stores size settings, the label string, the method invoked when clicked on, and button color data.`

Buttons are created from classes that implement the *IButtonContainer* interface. IButtonRow holds the list of buttons, and IButtonValue holds the individual button settings.

So to begin, simply implement each interface:

**EditorButtonContainer.cs**
`public class EditorButtonContainer : IButtonContainer`
`{`
	`public ButtonRowAlign DefaultAlign { get; set; }`
	`public bool ShowPropertyName { get; set; } = false;`
	`public bool Collapsible { get; set; } = true;`
	`public string HeaderName { get; set; }`
	`public List<IButtonRow> Rows { get; set; }`
	`public int ButtonSpacingX { get; set; }`

	`public bool Dirty { get; set; }`

	`public EditorButtonContainer(string Name = "", ButtonRowAlign Align = ButtonRowAlign.Left, int SpacingX = 1)`
	`{`
		`DefaultAlign = Align;`
		`HeaderName = Name;`
		`Rows = new List<IButtonRow>();`

		`IButtonRow row0 = new EditorButtonRow(DefaultAlign);`
		`Rows.Add(row0);`
		`ButtonSpacingX = SpacingX;`
	`}`
`}`

**EditorButtonRow.cs**
`public class EditorButtonRow : IButtonRow`
`{`
	`public float HeightPercentage { get; set; } = 1;`
	`public IButtonBackground Background { get; set; }`
	`public ButtonRowAlign Align { get; set; }`
	`public List<IButtonValue> Buttons { get; set; }`

	`public void Add(IButtonValue button)`
	`{`
		`Buttons.Add(button);`
	`}`

	`public EditorButtonRow(ButtonRowAlign align = ButtonRowAlign.Left)`
	`{`
		`Align = align;`
		`Buttons = new List<IButtonValue>();`
	`}`
`}`

**EditorButton.cs**
`public class EditorButton : IButtonValue`
`{`
	`private string label;`
	`private ButtonColors colors = null;`

	`public float WidthPercentage { get; set; }`
	`public float HeightPercentage { get; set; }`
	`public string ButtonLabel { get { return label; } }`

	`public Action OnClick { get; set; }`

	`public ButtonColors Colors { get => colors; set => colors = value; }`

	`public List<GameObject> AdditionalUpdates { get; set; }`

	`public EditorButton(string Label, Action OnButtonHit, float WidthPerc, params GameObject[] GameObjectsToRefresh)`
	`{`
		`OnClick = OnButtonHit;`
		`WidthPercentage = WidthPerc;`
		`HeightPercentage = 1;`
		`label = Label;`

		`if (GameObjectsToRefresh != null)`
		`{`
			`AdditionalUpdates = GameObjectsToRefresh.ToList();`
		`}`
		`else`
		`{`
			`AdditionalUpdates = new List<GameObject>();`
		`}`
	`}`

	`public EditorButton(string Label, Action OnButtonHit, float WidthPerc, float HeightPerc, params GameObject[] GameObjectsToRefresh)`
	`{`
		`OnClick = OnButtonHit;`
		`WidthPercentage = WidthPerc;`
		`HeightPercentage = HeightPerc;`
		`label = Label;`

		`if (GameObjectsToRefresh != null)`
		`{`
			`AdditionalUpdates = GameObjectsToRefresh.ToList();`
		`}`
		`else`
		`{`
			`AdditionalUpdates = new List<GameObject>();`
		`}`
	`}`
`}`

Then, in a Component, add a EditorButtonContainer property and implement the rows and buttons.
*ButtonComponent.cs*
`[EditorHintCategory("Buttons")]`
`public class ButtonComponent : Component, ICmpInitializable`
`{`
	`[DontSerialize] private EditorButtonContainer singleRowButtonContainer;`

	`public EditorButtonContainer singleRowButtonContainer => singleRowButtonContainer;`

	`public void ButtonHit()`
	`{`
		`Log.Editor.Write($"Button was hit!");`
	`}`

	`public void OnInit(Component.InitContext context)`
	`{`
		`if (context == InitContext.Activate)`
		`{`
			`if (testList == null) testList = new List<int>();`

			`if (singleRowButtonContainer == null)`
			`{`
				`singleRowButtonContainer = new EditorButtonContainer("My Buttons", ButtonRowAlign.Center);`
				`singleRowButtonContainer.ShowPropertyName = true;`
				`singleRowButtonContainer.Rows.First().Background = new SolidBackground(ColorRgba.Green);`

				`var testButton = new EditorButton("My Button", ButtonHit, 0.60f);`

				`singleRowButtonContainer.Rows.First().Buttons.Add(testButton);`
			`}`
		`}`
	`}`

	`public void OnShutdown(Component.ShutdownContext context) { }`
`}`

Now add the ButtonComponent to a GameObject inside the Duality Editor, and your button should be visible!
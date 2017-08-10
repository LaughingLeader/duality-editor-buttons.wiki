If you want your buttons to update immediately when a setting is changed, one property will help you with that.

## Dirty
Located in [IButtonContainer.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/IButtonContainer.cs), the Dirty property will trigger the redrawing of the button container in [ButtonContainerPropertyEditor.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Editor/PropertyEditors/ButtonContainerPropertyEditor.cs), which will reset Dirty back to false after repainting.
```
bool Dirty { get; set; }
```

A simple way to implement this behavior is to set Dirty to true when certain properties are changed:
### ButtonComponent.cs
```
public int Indent
{
	get
	{
		if (buttonContainer != null) return buttonContainer.Indent;
		return -1;
	}
	set
	{
		if (buttonContainer != null)
		{
			if (buttonContainer.Indent != value)
			{
				buttonContainer.Indent = value;
				OnContainerPropertyChanged();
			}
		}
	}
}

private void OnContainerPropertyChanged()
{
	if(buttonContainer != null)
	{
		buttonContainer.Dirty = true;
	}
}
```

### [HeaderChanger.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Sample/CorePlugin/Buttons/HeaderChanger.cs)
```
private HeaderSettings target;

//Method set in ButtonComponent.cs
private Action OnPropertyChanged;

public string PropertyLabel
{
	get
	{
		return target.PropertyLabel;
	}
	set
	{
		if (target.PropertyLabel != value)
		{
			target.PropertyLabel = value;
			//Trigger Dirty = true in ButtonContainer
			OnPropertyChanged?.Invoke();
		}
	}
}

public ColorRgba Color
{
	get
	{
		return target.Color;
	}
	set
	{
		if (target.Color != value)
		{
			target.Color = value;
			//Trigger Dirty = true in ButtonContainer
			OnPropertyChanged?.Invoke();
		}
	}
}
```


Ideally you'll want to trigger Dirty when a change actually happens, to avoid redrawing the buttons constantly.
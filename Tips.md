## Button Actions
* The methods buttons call are a simple `Action` property (specifically myButton.OnClick). So your methods in turn should be a void function, like so:
```
public void MyButtonClick
{
   Log.Editor.Write("myButton was clicked!");
}
```
`myButton.OnClick = MyButtonClick;`

## Dirty
Getting a button container to redraw (without switching to a different GameObject) is done by simply setting myButtonContainer.Dirty to true. Example:
```
private EditorButtonContainer myButtonContainer;
private EditorButtonRow myRow;

public ContentRef<Pixmap> BackgroundImage
{
	get => bgImage;
	set
	{
		if (bgImage != value)
		{
			bgImage = value;

			if (bgImage != null)
			{
				myRow.Background = new TextureBackground(bgImage, BgWrapMode.Tile);
			}
			else
			{
				myRow.Background = null;
			}

			myButtonContainer.Dirty = true;
		}
	}
}
```
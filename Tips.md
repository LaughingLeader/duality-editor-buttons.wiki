## Button Actions
* The methods buttons call are a simple `Action` property (specifically myButton.OnClick). So your methods in turn should be a void function, like so:
```
public void MyButtonClick
{
   Log.Editor.Write("myButton was clicked!");
}
```
`myButton.OnClick = MyButtonClick;`


## Container Customization
Property | Description
------------ | -------------
HeaderSettings | The header settings, which is the area above the buttons. See: [Header Settings](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Header-Settings)
Indent | The amount of spacing between the side of the Object Inspector and the rows of buttons.
Collapsible | Enables the ability to collapse and hide buttons. 

Collapsible Example:

![Collapsing Button Containers](http://i.imgur.com/ks47fVA.gif)

## Row Customization
Property | Description
------------ | -------------
Align | The alignment of the buttons (Left, Center, Right).
Background | The background of the row. See: [Backgrounds](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Button-Colors-&-Backgrounds#backgrounds)
ButtonSpacing | The spacing between buttons.
HeightPercentage | The height percentage of the row, relative to the height of the rendered area. Values are from 0-1.

## Button Customization
Property | Description
------------ | -------------
WidthPercentage | How wide the button is. Values from 0-1.
HeightPercentage | How tall the button is. Values from 0-1.
ButtonLabel | The text displayed on the button.
OnClick | The method invoked when the button is clicked.
Colors | The colors of the button. See: [Button Colors](https://github.com/LaughingLeader/duality-editor-buttons/wiki/Button-Colors-&-Backgrounds#colors)
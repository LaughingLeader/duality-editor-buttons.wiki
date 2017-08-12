### Colors

Buttons have a _Colors_ property, which holds six colors:
```
public ColorRgba ColorInner { get; set; }
public ColorRgba ColorBorder { get; set; }
public ColorRgba ColorHighlight { get; set; }
public ColorRgba ColorText { get; set; }
public ColorRgba ColorGrayText { get; set; }
```
* **ColorInner** is the inner color of the button when not highlighted.
* **ColorBorder** is the color of the button's border.
* **ColorHighlight** is the inner color of the button when highlighted.
* **ColorText** is the color of the button's text.
* **ColorGrayText** is the color of the button's text when the button is disabled.

A collection of common colors (in ColorRgba form) exists in [CommonColors.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Misc/CommonColors.cs).

### Backgrounds
Button rows can have a background. The types of backgrounds available are:
```
Solid
LinearGradient
PathGradient
Hatch
Texture
```
While the actual classes for these background styles are:
```
SolidBackground
LinearBackground
HatchBackground
PathBackground
TextureBackground
```

#### Example usage:
```
//Add an empty row for adding "blank" space.
var emptyRow = new EditorButtonRow();
emptyRow.Background = new SolidBackground(ColorRgba.LightGrey);

var linearBG = new LinearBackground(ColorRgba.White.WithAlpha(180), ColorRgba.Black.WithAlpha(140), 
BgGradientMode.Vertical, new Point2(0, 10), new Point2(200, 100));

var row1 = new EditorButtonRow(ButtonRowAlign.Center);
row1.Background = linearBG;

var row2 = new EditorButtonRow(ButtonRowAlign.Right);
row2.Background = new HatchBackground(BgHatchStyle.Sphere, ColorRgba.Blue);

//Set this somewhere.
var ContentRef<Pixmap> bgImage; 

var row3 = new EditorButtonRow(ButtonRowAlign.Left);
row3.Background = new TextureBackground(bgImage, BgWrapMode.Tile);
```
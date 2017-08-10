The header is the top of the button container, and has a few customization options.

**[HeaderSettings.cs](https://github.com/LaughingLeader/duality-editor-buttons/blob/master/Core/Editor/HeaderSettings.cs)**

Property | Description
------------ | -------------
HeaderLabel | The header text. Displays above the buttons.
PropertyLabel | The property text. Displays to the left side of the buttons if ShowPropertyLabel is true, and also displays on the header.
Color | The header background color.
Height | The height of the header. Setting to 0 will hide the header.
Style | The style of the header (Flat, Simple, Emboss, SmoothSunken)
Icon | The ContentRef<Pixmap> to display as an icon. May take a bit of tweaking to get right, as currently it fills the left side of the header, and pushes the header text (with chosen background color) to the right.
ShowPropertyLabel | Shows or hides the property text. If shown, the buttons are pushed into the right column, and can scale (width-wise) like other properties.
ShowHeaderLabel | Shows or hides the header label. Also hides the header, if not visible.


***
### Example:
![Header Settings Example](https://i.imgur.com/PtGruxB.gif)
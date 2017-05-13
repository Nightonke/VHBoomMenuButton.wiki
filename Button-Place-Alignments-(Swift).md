<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/buttonPlaceAlignment.png">

Place all the buttons to anywhere on screen.

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Button-Place-Alignments-(Objective-C)">Objective-C</a></p>

### Button Place Alignments

In version 2.0.0 or above, the place-alignment of boom-buttons on the screen(or its parent-view) is able to customized. This is helpful when BMB is used in pad(picture above). You can set this attribute by:
```
bmb.buttonPlaceAlignmentEnum = .bottomLeft
```
Check [ButtonPlaceAlignmentEnum](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwift/BoomMenuButton/BoomButton/ButtonPlaceAlignmentEnum.swift) for all the supported alignment-enums.

### More Accurate
Boom-buttons is able to customize the margin between surroundings. For example:
```
bmb.buttonTopMargin = 20
bmb.buttonBottomMargin = 20
bmb.buttonLeftMargin = 20
bmb.buttonRightMargin = 20
```
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/buttonPlaceAlignmentMoreAccurate.png">
How to change the size or margins of dots on BMB?

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Attributes-for-BMB-or-Pieces-on-BMB-(Objective-C)">Objective-C</a></p>

### Attributes for BMB
We always talk about the attributes for boom-buttons of BMB, how about BMB itself?

#### For BMB Itself
##### For shadow:
```
bmb.hasShadow = true
bmb.shadowColor = UIColor.darkGray
bmb.shadowPathRect = CGRect.init(x: 0, y: 0, width: 60, height: 60)
bmb.shadowOffsetX = 2
bmb.shadowOffsetY = 2
bmb.shadowRadius = 5;
```
##### For button:
```
bmb.normalColor = UIColor.white
bmb.highlightedColor = UIColor.lightGray
bmb.unableColor = UIColor.black
```
BMB can be set to `unable` state by `bmb.isUserInteractionEnabled = false`
##### For Draggable-BMB:
```
bmb.draggable = true
bmb.edgeInsetsInSuperView = CGRect.init(x: 20, y: 20, width: 20, height: 20)
```
The effect of [draggable-BMB](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/DraggableVC.swift) looks like below:  
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/Draggable.gif" width="500">

#### For Pieces on BMB
For pieces lay on BMB:
```
bmb.dotRadius = 2
bmb.hamWidth = 30
bmb.hamHeight = 2
bmb.pieceCornerRadius = 1
bmb.pieceHorizontalMargin = 2
bmb.pieceVerticalMargin = 2
bmb.pieceInclinedMargin = 2
```
You can change the dots on BMB to small squares by setting the `pieceCornerRadius` property, which is useful when the boom-buttons are in square-shape:  
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/SquareAndPieceCornerRadius.gif" width="500">  
Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/SquareAndPieceCornerRadiusVC.swift) for more information.

#### For Boom-Buttons on BMB
```
bmb.buttonHorizontalMargin = 20
bmb.buttonVerticalMargin = 20
bmb.buttonInclinedMargin = 20
```

#### For Background Color When Booming
```
bmb.dimColor = UIColor.darkGray
```
You can also add a blur-effect to background, check [wiki](https://github.com/Nightonke/VHBoomMenuButton/wiki/Blur-Background-&-Tip-(Swift)) for details.
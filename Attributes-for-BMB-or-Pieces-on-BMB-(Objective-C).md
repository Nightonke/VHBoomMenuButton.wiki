How to change the size or margins of dots on BMB?

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Attributes-for-BMB-or-Pieces-on-BMB-(Swift)">Swift</a> | Objective-C</p>

### Attributes for BMB
We always talk about the attributes for boom-buttons of BMB, how about BMB itself?

#### For BMB Itself
##### For shadow:
```
bmb.dotRadius = 2;
bmb.hamWidth = 30;
bmb.hamHeight = 2;
bmb.pieceCornerRadius = 1;
bmb.pieceHorizontalMargin = 2;
bmb.pieceVerticalMargin = 2;
bmb.pieceInclinedMargin = 2;
bmb.buttonHorizontalMargin = 20;
bmb.buttonVerticalMargin = 20;
bmb.buttonInclinedMargin = 20;
bmb.dimColor = [UIColor darkGrayColor];
```
##### For button:
```
bmb.normalColor = [UIColor whiteColor];
bmb.highlightedColor = [UIColor lightGrayColor];
bmb.unableColor = [UIColor blackColor];
```
BMB can be set to `unable` state by `bmb.userInteractionEnabled = NO;`
##### For draggable-BMB:
```
bmb.draggable = YES;
bmb.edgeInsetsInSuperView = UIEdgeInsetsMake(20, 20, 20, 20);
```
The effect of [draggable-BMB](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/DraggableVC.m) looks like below:  
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/Draggable.gif" width="500">

#### For Pieces on BMB
For pieces lay on BMB:
```
bmb.dotRadius = 2;
bmb.hamWidth = 30;
bmb.hamHeight = 2;
bmb.pieceCornerRadius = 1;
bmb.pieceHorizontalMargin = 2;
bmb.pieceVerticalMargin = 2;
bmb.pieceInclinedMargin = 2;
```
You can change the dots on BMB to small squares by setting the `pieceCornerRadius` property, which is useful when the boom-buttons are in square-shape:  
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/SquareAndPieceCornerRadius.gif" width="500">  
Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/SquareAndPieceCornerRadiusVC.m) for more information.

#### For Boom-Buttons on BMB
```
bmb.buttonHorizontalMargin = 20;
bmb.buttonVerticalMargin = 20;
bmb.buttonInclinedMargin = 20;
```

#### For Background Color When Booming
```
bmb.dimColor = [UIColor darkGrayColor];
```
You can also add a blur-effect to background, check [wiki](https://github.com/Nightonke/VHBoomMenuButton/wiki/Blur-Background-&-Tip-(Objective-C)) for details.
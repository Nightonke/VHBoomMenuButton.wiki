<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/Share.gif">

Make a share-style BMB.

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Share-Style-(Objective-C)">Objective-C</a></p>

### Share Style
BMB is able to act as a share-action-button. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/ShareVC.swift) for details.

1. Set the piece-place-enum of BMB to share-style.
    ```
    bmb.piecePlaceEnum = .share
    ```
2. Add builders.  
 **Notice that the number of builders must in range [3, +∞]. And you should use `bmb.buttonPlaceEnum.buttonNumber()` as a loop count.** Because `bmb.piecePlaceEnum.pieceNumber()` could NOT know the number of the pieces when the piece-place-enum is `.share`.

    ```
    for _ in 0..<bmb.buttonPlaceEnum.buttonNumber() {
        bmb.addBuilder(BuilderManager.textInsideCircleButtonBuilder())
    }
    ```

3. **(Optional)** Customize your share style BMB.  

    ```
    bmb.shareLineLength = 25
    bmb2.shareLineWidth = 3
    bmb2.dotRadius = 6
    bmb.shareLine1Color = UIColor.black
    bmb.shareLine2Color = UIColor.black
    ```

### More Boom-Buttons
You can add boom-buttons as many as possible by [customizing positions](https://github.com/Nightonke/VHBoomMenuButton/wiki/Custom-Position-(Swift)).
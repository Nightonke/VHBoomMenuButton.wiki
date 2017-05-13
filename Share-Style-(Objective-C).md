<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/Share.gif">

Make a share-style BMB.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Share-Style-(Swift)">Swift</a> | Objective-C</p>

### Share Style
BMB is able to act as a share-action-button. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/ShareVC.m) for details.

1. Set the piece-place-enum of BMB to share-style.
    ```
    bmb.piecePlaceEnum = VHPiecePlaceShare;
    ```
2. Add builders.  
 **Notice that the number of builders must in range [3, +∞]. And you should use `bmb.buttonNumber` as a loop count.** Because `bmb.pieceNumber` could NOT know the number of the pieces when the piece-place-enum is `VHPiecePlaceShare`.

    ```
    for (int i = 0; i < bmb.buttonNumber; i++)
    {
        [bmb addBuilder:[BuilderManager textInsideCircleButtonBuilder]];
    }
    ```

3. **(Optional)** Customize your share style BMB.  

    ```
    bmb.shareLineLength = 25;
    bmb.shareLineWidth = 3;
    bmb.dotRadius = 6;
    bmb.shareLine1Color = [UIColor blackColor];
    bmb.shareLine2Color = [UIColor blackColor];
    ```

### More Boom-Buttons
You can add boom-buttons as many as possible by [customizing positions](https://github.com/Nightonke/VHBoomMenuButton/wiki/Custom-Position-(Objective-C)).
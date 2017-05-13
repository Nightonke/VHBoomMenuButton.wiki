<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton.gif">

Add text outside circle buttons with a text outside and an image inside for each to BMB.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Outside-Circle-Button-(Swift)">Swift</a> | Objective-C</p>

### Create BMB
As mentioned in [Basic Usage](https://github.com/Nightonke/VHBoomMenuButton/wiki/Basic-Usage-(Objective-C)), BMB must know the kind of boom-buttons and how it should place the boom-buttons on itself and screen.
```
bmb.buttonEnum = VHButtonTextOutsideCircle;
bmb.piecePlaceEnum = VHPiecePlaceDOT_3_1;
bmb.buttonPlaceEnum = VHButtonPlaceSC_3_1;
```
For more information and pictures about [piece-place-enum](https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Outside-Circle-Button-(Objective-C)#piece-place-enum-for-text-outside-circle-button) and [button-place-enum](https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Outside-Circle-Button-(Objective-C)#button-place-enum-for-text-outside-circle-button), check the lists below.

### Add Builders
The builder of text outside circle button has lots of methods to customize the boom-buttons. **Needn't to set every attributes for boom-buttons, just customize what you want.** For example:
```
for (int i = 0; i < bmb.pieceNumber; i++)
{
    VHTextOutsideCircleButtonBuilder *builder = [VHTextOutsideCircleButtonBuilder builder];
    builder.normalImageName = @"butterfly";
    builder.normalText = @"Text Outside";
    [self.bmb addBuilder:builder];
}
```
In the above loop, the value of `bmb.pieceNumber` is `3`, because the `piecePlaceEnum` is set to `VHPiecePlaceDOT_3_1`. So we provide `3` builders for the `3` boom-buttons, with the same image `butterfly` and same text `Text Outside`.

If you wanna customize more properties for boom-buttons:
```
for (int i = 0; i < self.bmb.pieceNumber; i++)
{
    VHTextOutsideCircleButtonBuilder *builder = [VHTextOutsideCircleButtonBuilder builder];
    
    // Event block when the boom-button corresponding the builder itself is clicked.
    builder.clickedBlock = ^(int index) {
        // the boom-button is clicked
    };
    
    // Whether the boom-button is unable (for click event).
    builder.unable = NO;
    
    // Whether the image in boom-button plays a rotation animation.
    builder.rotateImage = YES;

    // Whether the text plays rotation animation when booming and rebooming.
    builder.rotateText = NO;
```
#### Piece
```
    // The color of the corresponding piece.
    // If the color of piece is nil (by default), then BMB will use the color of boom-button
    // at normal state (if the boom-buttons is unable, then use color at unable state) to draw the piece.
    // If the color of piece is different from boom-button's, then BMB will play a discoloration
    // animation when booming or rebooming.
    builder.pieceColor = UIColor.whiteColor;
```
#### Shadow
```
    // Whether the boom-button has a shadow effect.
    builder.hasShadow = YES;
    
    // The rect of shadow path of boom-button.
    builder.shadowPathRect = CGRectMake(2, 2, 76, 76);
    
    // The offset (in points) of shadow in x axis.
    builder.shadowOffsetX = 0;
    
    // The offset (in points) of shadow in y axis.
    builder.shadowOffsetY = 8;
    
    // The blur radius (in points) used to render the boom-button's shadow.
    builder.shadowRadius = 4;
    
    // The color of the boom-button's shadow.
    builder.shadowColor = UIColor.darkGrayColor;
```
#### Image
```
    // The name of the image on the boom-button at normal state.
    builder.normalImageName = @"butterfly";
    
    // The image on the boom-button at normal state.
    builder.normalImage = [UIImage imageNamed:@"butterfly"];
    
    // The name of the image on the boom-button at highlighted state.
    builder.highlightedImageName = @"bear";
    
    // The image on the boom-button at highlighted state.
    builder.highlightedImage = [UIImage imageNamed:@"bear"];
    
    // The name of the image on the boom-button at unable state.
    builder.unableImageName = @"bat";
    
    // The image on the boom-button at unable state.
    builder.unableImage = [UIImage imageNamed:@"bat"];
    
    // The tint color of image on boom-button at normal state.
    builder.normalImageTintColor = UIColor.redColor;
    
    // The tint color of image on boom-button at highlighted state.
    builder.highlightedImageTintColor = UIColor.yellowColor;
    
    // The tint color of image on boom-button at unable state.
    builder.unableImageTintColor = UIColor.blueColor;
    
    // The frame of the image view on boom-button.
    builder.imageFrame = CGRectMake(10, 10, 60, 60);
    
    // The image size of the image view on boom-button.
    builder.imageSize = CGSizeMake(60, 60);
```
#### Text
```
    // The text on boom-button at normal state.
    builder.normalText = @"Text Outside";
        
    // The text on boom-button at highlighted state.
    builder.highlightedText = @"Highlighted Text";
        
    // The text on boom-button at unable state.
    builder.unableText = @"Unable";
        
    // The attributed text on boom-button at normal state.
    builder.normalAttributedText = [[NSAttributedString alloc] initWithString:@"Text"];
        
    // The attributed text on boom-button at highlighted state.
    builder.highlightedAttributedText = [[NSAttributedString alloc] initWithString:@"Text"];
        
    // The attributed text on boom-button at unable state.
    builder.unableAttributedText = [[NSAttributedString alloc] initWithString:@"Text"];
        
    // The color of text on boom-button at normal state.
    builder.normalTextColor = [UIColor whiteColor];
        
    // The color of text on boom-button at highlighted state.
    builder.highlightedTextColor = [UIColor yellowColor];
        
    // The color of text on boom-button at unable state.
    builder.unableTextColor = [UIColor darkGrayColor];
        
    // The frame of text on boom-button.
    builder.textFrame = CGRectMake(15, 52, 50, 20);
        
    // The font of text on boom-button.
    builder.textFont = [UIFont systemFontOfSize:10];
        
    // The alignment of text on boom-button.
    builder.textAlignment = NSTextAlignmentCenter;
        
    // The line break mode of text on boom-button.
    builder.textLineBreakMode = NSLineBreakByCharWrapping;
        
    // The maximum number of lines to use for text on boom-button.
    builder.textLines = 2;
        
    // The color of shadow for text on boom-button.
    builder.textShadowColor = [UIColor darkGrayColor];
        
    // The shadow offset (in points) on x axis for text on boom-button.
    builder.textShadowOffsetX = 2;
        
    // The shadow offset (in points) on y axis for text on boom-button.
    builder.textShadowOffsetY = 2;
```
#### Button
```
    // The color of boom-button at normal state.
    builder.normalColor = UIColor.whiteColor;
    
    // The color of boom-button at highlighted state.
    builder.highlightedColor = UIColor.greenColor;
    
    // The color of boom-button at unable state.
    builder.unableColor = UIColor.blackColor;
    
    // The corner radius (in points) of boom-button.
    builder.cornerRadius = 5;
    
    // Width (in points) of the boom-button (including the text label).
    builder.width = 80;

    // Height (in points) of the boom-button (including the text label).
    builder.height = 96;
    
    // Whether the boom-button is in a circular shape. If not, then the simple-circle-button
    // looks like a simple-square-button. Only after the 'round' property is false does
    // the corner-radius property work.
    builder.round = YES;
    
    [self.bmb addBuilder:builder];
}
```
### Piece Place Enum for Text Outside Circle Button
All piece-place-enum and button-place-enum can be found in [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/TextOutsideCircleButtonVC.swift).

1. `PiecePlaceEnum.dot_1`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_1.png" width="91">
1. `PiecePlaceEnum.dot_2_m`   
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_2_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_2_2.png" width="91">
1. `PiecePlaceEnum.dot_3_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_3_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_3_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_3_3.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_3_4.png" width="91">
1. `PiecePlaceEnum.dot_4_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_4_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_4_2.png" width="91">
1. `PiecePlaceEnum.dot_5_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_5_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_5_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_5_3.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_5_4.png" width="91">
1. `PiecePlaceEnum.dot_6_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_3.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_4.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_5.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_6_6.png" width="91">
1. `PiecePlaceEnum.dot_7_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_3.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_4.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_5.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_7_6.png" width="91">
1. `PiecePlaceEnum.dot_8_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_3.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_4.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_5.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_6.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_8_7.png" width="91">
1. `PiecePlaceEnum.dot_9_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_9_1.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_9_2.png" width="91"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/PiecePlaceEnum/dot_9_3.png" width="91">
1. `PiecePlaceEnum.share`  
    `PiecePlaceEnum.share` places the pieces as a share-style on BMB. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/ShareVC.swift) and [wiki](https://github.com/Nightonke/VHBoomMenuButton/wiki/Share-Style-(Swift)) for more information.
1. `PiecePlaceEnum.custom`  
    `PiecePlaceEnum.custom` enables developers to customize the number and the positions of boom-buttons. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/CustomPositionVC.swift) and [wiki](https://github.com/Nightonke/VHBoomMenuButton/wiki/Custom-Position-(Swift)) for more information.

### Button Place Enum for Text Outside Circle Button

All piece-place-enum and button-place-enum can be found in [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/TextOutsideCircleButtonVC.swift).

1. `ButtonPlaceEnum.sc_1`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_1.png" width="100">
1. `ButtonPlaceEnum.sc_2_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_2_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_2_2.png" width="100">
1. `ButtonPlaceEnum.sc_3_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_3_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_3_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_3_3.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_3_4.png" width="100">
1. `ButtonPlaceEnum.sc_4_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_4_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_4_2.png" width="100">
1. `ButtonPlaceEnum.sc_5_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_5_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_5_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_5_3.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_5_4.png" width="100">
1. `ButtonPlaceEnum.sc_6_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_3.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_4.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_5.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_6_6.png" width="100">
1. `ButtonPlaceEnum.sc_7_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_3.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_4.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_5.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_7_6.png" width="100">
1. `ButtonPlaceEnum.sc_8_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_3.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_4.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_5.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_6.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_8_7.png" width="100">
1. `ButtonPlaceEnum.sc_9_m`  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_9_1.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_9_2.png" width="100"><img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/sc_9_3.png" width="100">
1. `ButtonPlaceEnum.horizontal`  
    `ButtonPlaceEnum.horizontal` place all the boom-buttons in a horizontal line.  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/horizontal.png">
1. `ButtonPlaceEnum.vertical`  
    `ButtonPlaceEnum.vertical` place all the boom-buttons in a vertical line.  
    <img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TextOutsideCircleButton/vertical.png">
1. `ButtonPlaceEnum.custom`  
    `ButtonPlaceEnum.custom` enables developers to customize the number and the positions of boom-buttons. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/CustomPositionVC.swift) and [wiki](https://github.com/Nightonke/VHBoomMenuButton/wiki/Custom-Position-(Swift)) for more information.
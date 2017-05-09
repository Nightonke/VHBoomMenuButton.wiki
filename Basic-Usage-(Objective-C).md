How to use BMB in just several lines of code?

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Basic-Usage-(Swift)">Swift</a> | Objective-C</p>

### Create BMB

From version 2.0.0, BMB can be used directly in .storyboard or .xib. Add a view to view-controller and then change the `Class` to `VHBoomMenuButton` in identity inspector. Of course, BMB can be also added by frame-initialization method:
```
VHBoomMenuButton *bmb = [[VHBoomMenuButton alloc] initWithFrame:CGRectMake(0, 0, 60, 60)];
```
And, don't forget to import BMB:
```
#import <VHBoomMenuButton/VHBoomMenuButton.h>
```
After adding a BMB in your view-controller, now you should tell BMB what kind of boom-buttons(the sub-buttons when booming) that you expect to boom by setting [VHButtonEnum](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButton/BoomMenuButton/VHButtonEnum.h) property.

1. `VHButtonSimpleCircle` corresponding to [Simple Circle Button](https://github.com/Nightonke/VHBoomMenuButton/wiki/Simple-Circle-Button-(Objective-C))
2. `VHButtonTextInsideCircle` corresponding to [Text Inside Circle Button](https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Inside-Circle-Button-(Objective-C))
3. `VHButtonTextOutsideCircle` corresponding to [Text Outside Circle Button](https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Outside-Circle-Button-(Objective-C))
4. `VHButtonHam` corresponding to [Ham Button](https://github.com/Nightonke/VHBoomMenuButton/wiki/Text-Outside-Circle-Button-(Objective-C))
```
bmb.buttonEnum = VHButtonSimpleCircle;
```
Then you need to tell BMB how it should place pieces on itself. Click the links for 4 kinds of buttons above to check different piece-place-enums.
```
bmb.piecePlaceEnum = VHPiecePlaceDOT_3_1;
```
Now tell BMB how to place the buttons on the screen when booming. Click the links for 4 kinds of buttons above to check different button-place-enums.
```
bmb.buttonPlaceEnum = VHButtonPlaceSC_3_3;
```

### Add Builders

You have set enough properties for BMB itself, now add builders for customizing boom-buttons to BMB. There are 4 different builders for the 4 kinds of boom-buttons above. For instance, use [SimpleCircleButtonBuilder](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButton/BoomMenuButton/BoomButton/VHSimpleCircleButtonBuilder.h) for `VHButtonSimpleCircle`. Click the links for 4 kinds of buttons above to find out how to use builders.
```
for (int i = 0; i < bmb.pieceNumber; i++)
{
    VHSimpleCircleButtonBuilder *builder = [VHSimpleCircleButtonBuilder builder];
    builder.normalImageName = @"PictureName";
    [bmb addBuilder:builder];
}
```
And now your BMB is ready for a boom.

### Attention

You must keep the number of piece-place-enum, number of button-place-enum and number of builders being the same.

The name of piece-place-enum is `XXX_N_M`, where `XXX` is name(`DOT` or `HAM`), `N` is number and `M` represents different types. Similarly, the name of button-place-enum is `YYY_N_M`. You must keep the first `N` equals to the second one. But you needn't keep the two `M` same(The code above is an example: `VHPiecePlaceDOT_3_1` and `VHButtonPlaceSC_3_3`). Unless the piece-place-enum is `VHPiecePlaceShare` or `VHPiecePlaceCustom`. Check [Share Style](https://github.com/Nightonke/VHBoomMenuButton/wiki/Share-Style-(Objective-C)) and [Custom Position](https://github.com/Nightonke/VHBoomMenuButton/wiki/Custom-Position-(Objective-C)) for more details. 

And the number of builders must be `N`. Any breaking-rules-code will get an assert.
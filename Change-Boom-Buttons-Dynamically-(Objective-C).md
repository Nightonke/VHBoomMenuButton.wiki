Change boom-buttons dynamically.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Change-Boom-Buttons-Dynamically-(Swift)">Swift</a> | Objective-C</p>

### Change Contents from Builders
The properties of boom-buttons are able to changed from builders. For instance:
```
[bmb boomButtonAtIndex:0].normalImageName = @"The new image name";
```
Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/ChangeBoomButtonVC.m) for details.

### Change Contents from Raw Widget
You can get the children views or button-layer of a boom-button by the following codes. Notice that the boom-buttons may not be created by BMB, so the method `- (VHBoomButton *)boomButtonAtIndex:(NSUInteger)index` may return nil.
```
[bmb boomButtonAtIndex:0].imageView
[bmb boomButtonAtIndex:0].buttonLayer
[bmb boomButtonAtIndex:0].label
[bmb boomButtonAtIndex:0].subLabel
```
<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/BlurBackgroundAndTip.gif">

Blur background when booming.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Blur-Background-&-Tip-(Swift)">Swift</a> | Objective-C</p>

### Blur Background
The background when booming can have a blur effect by:
```
bmb.backgroundBlurred = YES;
bmb.blurEffect = [UIBlurEffect effectWithStyle:UIBlurEffectStyleExtraLight];
```
Check [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/BlurBackgroundAndTipVC.m) for details.

### Tip
You can add a text on background which is called `tip` in BMB:
```
bmb.tip = @"Select an animal to feed!";
```
Try to customize the label of tip if you want:
```
// The margin (in points) between label of tip and the highest boom-button (if tipBelowButtons is NO) or the lowest boom-button (if tipBelowButtons is false).
bmb.tipButtonMargin = 30;
// Whether the tip string is put below the boom-buttons on background.
bmb.tipBelowButtons = YES;

bmb.tipLabel.textColor = [UIColor darkGrayColor];
bmb.tipLabel.font = [UIFont systemFontOfSize:15];
```

### Fade Views in Background
You can add views to perform fade-in and fade-out animations when booming and rebooming to background by:
```
[self.bmb addViewToBackground:addedView];
```
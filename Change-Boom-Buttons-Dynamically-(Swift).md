Change boom-buttons dynamically.

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Change-Boom-Buttons-Dynamically-(Objective-C)">Objective-C</a></p>

### Change Contents from Builders
The properties of boom-buttons are able to changed from builders. For instance:
```
(bmb.builder(at: 0) as? SimpleCircleButtonBuilder)?.normalImageName = "The new image name"
```
Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/ChangeBoomButtonVC.swift) for details.

### Change Contents from Raw Widget
You can get the children views or button-layer of a boom-button by the following codes. Notice that the boom-buttons may not be created by BMB, so the method `boomButton(at index: Int) -> BoomButton?` may return nil.
```
bmb.boomButton(at: 0)?.imageView
bmb.boomButton(at: 0)?.label
bmb.boomButton(at: 0)?.subLabel
bmb.boomButton(at: 0)?.buttonLayer
```
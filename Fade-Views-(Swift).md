<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/FadeViews.gif">

Add faded views on BMB.

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Fade-Views-(Objective-C)">Objective-C</a></p>

### Fade Views on BMB
Sometimes you may wanna add an image or text to BMB. This can be achieved by:
```
let imageView: UIImageView = UIImageView.init(frame: CGRect.init(x: 10, y: 10, width: 40, height: 40))
imageView.image = UIImage.init(named: BuilderManager.imageName())
bmb.addFadeView(imageView)
```
The fade-views added to BMB will perform fade-in and fade-out animations when booming and rebooming. When BMB has a fade-view, you may want to remove the pieces. BMB does not provide any methods to remove pieces, but there is a trick to do so:
```
bmb.dotRadius = 0
```
Check [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/FadeViewsVC.swift) for more details.
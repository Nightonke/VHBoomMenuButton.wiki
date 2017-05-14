Delay, duration, rotate-degrees, frames...

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Other-Animations-Attributes-for-Buttons-(Objective-C)">Objective-C</a></p>

### Other Animation Attributes
Set other animation attributes by:
```
bmb.boomDelay = 0
bmb.reboomDelay = 0
bmb.boomDuration = 1
bmb.reboomDuration = 1

bmb.delay = 0
bmb.duration = 1

bmb.rotateDegree = 8 * CGFloat.pi
bmb.frames = 80  // The higher, the smoother animations the higher performances needed

// Whether the BMB booms its boom-buttons in the whole screen. If false, then BMB booms boom-buttons in its superview.
bmb.isBoomInWholeScreen = true

// Whether use a 3D transform animation when booming or rebooming.
bmb.use3DTransformAnimation = false
```
[3D Animation Demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/ThreeDAnimationVC.swift) shows the difference of 3D animation.
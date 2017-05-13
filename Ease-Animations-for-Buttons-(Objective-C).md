<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/Ease.gif">

Use different and cute ease-animations for buttons.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Ease-Animations-for-Buttons-(Swift)">Swift</a> | Objective-C</p>

### Ease Animation
Ease animation, in other words, time interpolator, defines the rate of change of an animation. This allows animations
to have non-linear motion, such as acceleration and deceleration. Check [cubic-bezier](http://cubic-bezier.com/) to have some funs about ease animations.

In BMB, for each boom-button, there are 6 kinds of animations when booming or re-booming. You can set different eases for animations by names of supported eases, or customize your own ease.

1. Move animation when booming.  
    ```
    bmb.boomMoveEaseName = VHEaseInBack;
    ```
    The default value is `VHEaseOutBack`

2. Rotate animation when booming.
    ```
    bmb.boomRotateEaseName = VHEaseInBack;
    ```
    The default value is `VHEaseOutBack`

3. Scale animation when booming.
    ```
    bmb.boomScaleEaseName = VHEaseLinear;
    ```
    The default value is `VHEaseOutBack`

4. Move animation when re-booming.
    ```
    bmb.reboomMoveEaseName = VHEaseInBack;
    ```
    The default value is `VHEaseInBack`

5. Rotate animation when re-booming.  
     ```
     bmb.reboomRotateEaseName = VHEaseInBack;
     ```
    The default value is `VHEaseInBack`

6. Scale animation when re-booming.
    ```
    bmb.reboomScaleEaseName = VHEaseInBack;
    ```
    The default value is `VHEaseInBack`

You can change movement, scale and rotation animations’ ease name with a line of code:
```
bmb.boomEaseName = VHEaseOutCirc;
bmb.reboomEaseName = VHEaseOutCirc;
```
Or if you want a customized ease:
```
@interface CustomTimeInterpolator : NSObject<VHTimeInterpolator>

@end

@implementation CustomTimeInterpolator

- (CGFloat)interpolation:(CGFloat)offset
{
    return offset < 0.5 ? offset : MIN(offset * 1.5, 1);
}

@end
...
bmb.boomEase = [CustomTimeInterpolator new];
```
Check [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/EaseVC.m) for more details.

### Ease Enum
There are 31 kinds of ease animations. Check the [Ease](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButton/BoomMenuButton/Animation/Ease.h) file to try all the enums.

<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/ease.png">
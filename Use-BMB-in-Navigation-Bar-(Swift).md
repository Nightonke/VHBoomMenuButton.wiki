<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/NavigationBar.gif">

How to put BMB in navigation bar?

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Use-BMB-in-Navigation-Bar-(Objective-C)">Objective-C</a></p>

### Use BMB in Navigation Bar

BMB is easy to use in navigation bar to act as a menu button. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/NavigationBarVC.swift) for more details.

1. Create a BMB
    ```
    let bmb: BoomMenuButton = BoomMenuButton.init(frame: CGRect.init(x: 0, y: 0, width: 44, height: 44))
    ...
    bmb.hasBackground = false  // remove the background effect of BMB when used in navigation bar
    ...
    ```
2. Put it in navigation bar:
    ```
    self.navigationItem.rightBarButtonItems = [nagativeSpacer, UIBarButtonItem.init(customView: bmb)]
    ```
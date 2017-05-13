<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/NavigationBar.gif">

How to put BMB in navigation bar?

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Use-BMB-in-Navigation-Bar-(Swift)">Swift</a> | Objective-C</p>

### Use BMB in Navigation Bar

BMB is easy to use in navigation bar to act as a menu button. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/NavigationBarVC.m) for more details.

1. Create a BMB
    ```
    VHBoomMenuButton *bmb = [[VHBoomMenuButton alloc] initWithFrame:CGRectMake(0, 0, 44, 44)];
    ...
    bmb.hasBackground = NO;  // remove the background effect of BMB when used in navigation bar
    ...
    ```
2. Put it in navigation bar:
    ```
    self.navigationItem.rightBarButtonItems = @[[[UIBarButtonItem alloc] initWithCustomView:bmb]];
    ```
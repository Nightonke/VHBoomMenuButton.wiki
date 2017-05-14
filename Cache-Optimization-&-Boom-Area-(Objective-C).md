What if I want BMB to boom in just its parent-view?

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Cache-Optimization-&-Boom-Area-(Swift)">Swift</a> | Objective-C</p>

### Cache Optimization
In BMB, cache optimization is apply for avoiding re-create boom-buttons every time it booms. With cache optimization, boom-buttons will not be removed so that they are not necessary to re-create, which can optimize the resource. The default value for cache optimization is `NO`, you can turn it off by:
```
bmb.cacheOptimized = NO;
```
Notice that when BMB is used [in table-view](https://github.com/Nightonke/VHBoomMenuButton/wiki/Use-BMB-in-Table-View-(Objective-C)), cache optimization is turned off automatically.

### Boom Area
Sometimes, maybe you want BMB to boom in its parent-view. Use the following code to do that:
```
bmb.isBoomInWholeScreen = NO;
```

<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/boomArea.png" width="500">

The above BMB booms in its parent-view, and the below one booms in the whole screen.
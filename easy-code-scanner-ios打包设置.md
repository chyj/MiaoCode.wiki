### 1.设置IOS摄像头权限
#### Unity -> Build Setting -> PlayerSetting -> IOS -> Configuration -> Camera Usage Description
### 2.Xcode设置
#### Build Settings -> Enable C++ Exception（设为YES）
#### Build Phases -> Compile Sources -> EZCodeScannerViewController.mm（标记 -fno-objc-arc）[解决realese报错]
#### Build Settings -> Objective-C Automatic Reference Counting(设为NO)[解决ARC报错]

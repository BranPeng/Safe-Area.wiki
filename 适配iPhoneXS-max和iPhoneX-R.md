```
经测试发现iOS12修改了非刘海屏safeArea的值! 拿iPhone6竖屏情况下为例iOS11中返回的safeAreaInsets为（0，0，0，0）；iOS12中返回的safeAreaInsets为（20，0，0，0）；是的这个top-20是状态栏。这里大家要注意下，不应该盲目使用safeAreaInsets，而是使用我下面类似的判断刘海屏的方法来区分刘海屏后再决定是否使用safeAreaInsets；

```

### 三款手机的屏幕大小

![](https://upload-images.jianshu.io/upload_images/1079376-b3db7fd942d0d79f?imageMogr2/auto-orient/strip%7CimageView2/2/w/761/format/webp)

上面是像素单位，然后我们找到对应的倍数，换算成-点pt；

![](https://upload-images.jianshu.io/upload_images/1079376-05f266304a753799?imageMogr2/auto-orient/strip%7CimageView2/2/w/640/format/webp)

最后得到：

* **  iPhone XS 375 * 812pt**

* **  iPhone XR 414 * 896pt**

* **  iPhone Xs Max 414 * 896pt**

总结一下，因为X已经都是陪过了XS基本上就是忽略不管了，而新出的XR和XS Max虽然屏幕像素不同（一个LCD屏幕一个OLED屏幕）所以一个2x一个3x最终得到的pt大小是一样的（这里可以看出苹果果然没白给你便宜）。加上iOS11开始引入了safeAreaInsets，如果之前使用了这个属性，我们几乎不需要对项目中的页面做调整，那么最后只剩下一部要做 添加两个尺寸的**启动图**。

### 添加启动图

**为什么要添加启动图？**

当我们在XR的模拟器直接跑之前的老项目(已经适配过iPhoneX)，做如下打印，你会发现：
![](https://upload-images.jianshu.io/upload_images/1079376-a9ba4fce7f78ac38?imageMogr2/auto-orient/strip%7CimageView2/2/w/669/format/webp)

这里解释下。你是否还记得iPhoneX刚出来的时候跑没有适配过的项目，会导致app打开屏幕上下各有几十像素的黑屏？原因是因为没有假如iPhoneX的启动页！同理我们需要先引入启动页。

![](https://upload-images.jianshu.io/upload_images/1079376-2232bf81f3aff349?imageMogr2/auto-orient/strip%7CimageView2/2/w/820/format/webp)

[图片官网地址](https://developer.apple.com/design/human-interface-guidelines/ios/icons-and-images/launch-screen/)

这是启动图尺寸，直接照着像素单位切图即可。

需要注意的是，当你的老项目用`Xcode10`打开后，打开`Images.xcassets`文件夹，再到`LaunchImage`文件夹下时，找不到以上两个新机型的占位框，最简单的办法就是右键添加一个新的`LaunchImage`，然后删除老的`LaunchImage`，记得新建的文件夹要改名`LaunchImage`哦。

![](https://upload-images.jianshu.io/upload_images/1079376-bb6e0ba32fbca9fe?imageMogr2/auto-orient/strip%7CimageView2/2/w/738/format/webp)

新建的`LaunchImage`会出现两个新机型的占位框：

![](https://upload-images.jianshu.io/upload_images/1079376-3f24d5e670b8f230?imageMogr2/auto-orient/strip%7CimageView2/2/w/290/format/webp)

启动页添之后，再做打印，就会的到正确的屏幕尺寸了！

![](https://upload-images.jianshu.io/upload_images/1079376-a2f9717451f6c8fb?imageMogr2/auto-orient/strip%7CimageView2/2/w/541/format/webp)

### 页面适配

由于从iOS11开始引入了`safeAreaInsets`这个应该是老话题了，所以这里稍微提供下我自己的心得吧。

代码中时常需要用到`safeAreaInsets`或者判断`刘海屏`等工具，所以我习惯在项目中写一个`UIManager`的单例，这里面除了提供一些适配需要的属性，还可以写一下`tableView`适配等。
```
@interface DDUIManager : NSObject

@property (nonatomic, assign, readonly) UIEdgeInsets safeAreaInset;
/*
 * 是否是刘海屏
 * */
@property (nonatomic, assign, readonly) BOOL isHairHead;

+ (instancetype)sharedManager;

@end

```

```

@implementation DDUIManager

- (UIWindow *)keyWindow {
    return [UIApplication sharedApplication].keyWindow;
}

- (UIEdgeInsets)safeAreaInset {
    if (@available(iOS 11.0, *)) {
        if (self.keyWindow) {
            return self.keyWindow.safeAreaInsets;
        }
    }
    return UIEdgeInsetsZero;
}

- (BOOL)isHairHead {
    if (UIInterfaceOrientationIsLandscape([UIApplication sharedApplication].statusBarOrientation)) {
        return self.safeAreaInset.left > 0.0f;
    }else {
        // ios12 非刘海屏状态栏 20.0f
        return self.safeAreaInset.top > 20.0f;
    }
}

@end
```

这样写除了使用方便以外，还避免了一部分关于系统的条件编译等，因为`safeAreaInset`是`iOS11`才出的.而且在`else`中会返回`UIEdgeInsetsZero`,使得使用时可以省去一些`if-else`语句，例如：
![](https://upload-images.jianshu.io/upload_images/1079376-428f20a9f1ca583b?imageMogr2/auto-orient/strip%7CimageView2/2/w/842/format/webp)

# App 本地化

[TOC]

## 一. 语言配置

无论本地化文本、图片、xib/storyboard，都需要配置本地化的语言，操作步骤如图：
    ![AppLocalize_01](https://i.imgur.com/VoVUL1v.png)
点击“+”之后弹出对话框如图：
    ![AppLocalize_02](https://i.imgur.com/66uhTdC.png)
Main.storyboard和LaunchScreen.storyboard至少选择一个，如果选择的文件无用，那么在Finish之后删除即可。否则添加语言配置不成功。

## 二. 应用程序名称

1. 在语言配置好之后，新建资源文件（文件名必须为InfoPlist.strings)：Xcode -> File -> New File -> Resource -> Strings File。

1. 本地化资源文件：选中InfoPlist.strings文件 -> File Inspection（Xcode右侧面板的文件检查器) -> Localize 如图：
    ![图例](https://i.imgur.com/3o43NoA.png)

1. 生成相应的语言文件：选中InfoPlist.strings文件 -> File Inspection（Xcode右侧面板的文件检查器) -> 勾选相应的语言文件，InfoPlist.strings下会多出相应的语言文件 如图：
   ![图例](https://i.imgur.com/k2DKdzZ.png)

1. 在相应的语言文件中添加本地化的文本（key/value形式）， 如图：
    ![图例](https://i.imgur.com/dd9qCVl.png)
    ![图例](https://i.imgur.com/7rZaTAM.png)

1. App启动时根据系统语言加载相应语言的InfoPlist.strings， 本地化处理过的文本可以进行相应语言的显示。

1. 如果前5步之后仍不能达到效果,编辑Info.plist，添加一个新的属性Application has localized display name, 设置其类型为Boolean，并将其value设置为YES。

## 三. 文本

1. 在语言配置好之后，新建资源文件（文件名：系统默认Localizable.strings)：Xcode -> File -> New File -> Resource -> Strings File，文本显示时，默认文件名用NSLocalizedString(key, comment)，如果自定义文件名需用NSLocalizedStringFromTable(key, tbl, comment)，其中tbl即为文件名。

1. 本地化资源文件：选中Localizable.strings文件 -> File Inspection（Xcode右侧面板的文件检查器) -> Localize 如图：
    ![图例](https://i.imgur.com/zyTUhaj.png)

1. 生成相应的语言文件：选中Localizable.strings文件 -> File Inspection（Xcode右侧面板的文件检查器) -> 勾选相应的语言文件，Localizable.strings下会多出相应的语言文件 如图：
   ![图例](https://i.imgur.com/Rq6qtEC.png)

1. 在相应的语言文件中添加本地化的文本（key/value形式）， 如图：
    ![图例](https://i.imgur.com/vGsQIBw.png)
    ![图例](https://i.imgur.com/EB4OG1B.png)

1. 项目中应用：NSLocalizedString(key, comment)或者NSLocalizedStringFromTable(key,文件名, comment)，key即Localizable.strings中自己定义的key,comment即备注，可为nil。如图
   ![图例](https://i.imgur.com/OGCoQW6.png)

1. App启动时根据系统语言加载相应语言的Localizable.strings， 本地化处理过的文本可以进行相应语言的显示。系统根据某个key在Localizable.strings获取对应的字符串时，如果没有找到，那么就会以key作为value返回。

1. Edit Scheme -> Options -> Application Language 可以修改此项目的语言环境，不需要每次修改设备的语言环境。如图：
   ![图例](https://i.imgur.com/jsN7jpK.png)

## 四. 图片

由于iOS中不支持Assets.xcassets的本地化，图片的本地化主要有两种方式：①本地化图片名字，② 本地化图片文件

* 本地化图片名字（参考本地化文本）,代码如下：
    ``` objc
    NSString *imageName = NSLocalizedString(@"icon", nil);
    UIImage *image = [UIImage imageNamed:imageName];
    ```
* 本地化图片文件
    1. 本地化资源文件：选中图片 ->  File Inspection（Xcode右侧面板的文件检查器) -> Localize 如图：
        ![图例](https://i.imgur.com/h1c5chL.png)
    1. 生成相应的语言文件：选中图片文件 -> File Inspection（Xcode右侧面板的文件检查器) -> 勾选相应的语言文件，图片文件下会多出相应的语言文件 如图：
        ![图例](https://i.imgur.com/mP7m3rP.png)
    1. 选中图片文件 -> Show In Finder，发现本地化的文件根据语言类型分别在不同的目录中，针对图片可以进行替换
        ![图例](https://i.imgur.com/cjKHLnY.png)

    1. 图片替换之后，启动时会根据语言环境加载相应的图片资源。
    1. Edit Scheme -> Options -> Application Language 可以修改此项目的语言环境，不需要每次修改设备的语言环境。如图：
        ![图例](https://i.imgur.com/jsN7jpK.png)

## 五. 启动图

   iOS 启动图配置有三种方式：①导入图片文件，并且配置Info.plist,② Launch Image Source (Assets),③ LaunchScreen File。但是第② 种暂不支持本地化。

* 引入图片文件且配置Info.plist：首先将Launch Screen File置空，不选择Launch Image Source (Asset)。此方法类似图片的本地化，额外的需要在Info.plist文件中配置，此方法需要图片较多，以一种设备大小举例如下：

   ``` xml
   <key>UILaunchImages</key>
    <array>
        <dict>
            <key>UILaunchImageMinimumOSVersion</key>
            <string>8.0</string>
            <key>UILaunchImageName</key>
            <string>bubble_mine_green</string>
            <key>UILaunchImageOrientation</key>
            <string>Portrait</string>
            <key>UILaunchImageSize</key>
            <string>{414, 736}</string>
        </dict>
    </array>
   ```

*注意：目前手机只有iPhone plus(5.5)和iPhone X 支持横屏启动图配置，其它设备默认加载竖图，具体查看Assets中的LaunchImages可配置的启动图。如果要想所有设备支持横屏启动图，需要用LaunchScreen（iOS 8以上系统）*

* LaunchScreen File
    1. 本地化资源文件：选中LaunchScreen.storyboard ->  File Inspection（Xcode右侧面板的文件检查器) -> Localize 如图：
    ![图例](https://i.imgur.com/uTbzlUG.png)
    1. 生成相应的语言文件：选中图片文件 -> File Inspection（Xcode右侧面板的文件检查器) -> 勾选相应的语言文件，图片文件下会多出相应的语言文件 如图：
        ![图例](https://i.imgur.com/iX7sVVd.jpg)

    1. 如果显示的是字符串文件而不是xib或者storyboard,那么可在File Inspection（Xcode右侧面板的文件检查器) ->localization -> 右边箭头切换，如图
        ![图例](https://i.imgur.com/cTVeJKk.png)
    1. 根据需要在不同的LaunchScreen.storyboard中设置启动图。如果为修改某一文本的话，可留下base,把其它环境切换修改为字符串（.strings）类型,在语言环境字符串文件中设置显示的文本。



## 六. xib/storyboard
     本地化方法类似LaunchScreen File，但是xib/storyboard 元素较多，内容也较复杂。每次控件内容的修改都要同步到其它语言环境上，致此，有两个方法
     1.可以在修改其中一种语言环境界面上的元素之后（最好暂存一下，以防后续操作失败），去不断的勾选另外语言环境的文件类型切换，去重新生成，如图
        ![图例](https://i.imgur.com/cTVeJKk.png)
    

     1. 用工具根据一种语言环境，生成另一种语言环境
     进入第一个xib文件的目录：
/Users/egembeddedeggeneral/Documents/EG/CamToScan/CamToScan/ViewController/en.lproj
2. 用ibtool产生一个.strings文件：
ibtool --generate-stringsfile MainTabViewController.strings MainTabViewController.xib
3. 修改.strings文件中的字符串
4. 用ibtool把新的字符串文件写入新的xib文件：
ibtool --strings-file MainTabViewController.strings --write ../zh-Hans.lproj/MainTabViewController.xib MainTabViewController.xib


## 七. 工程目录下文件目录
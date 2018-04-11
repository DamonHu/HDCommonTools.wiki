HDCommonTools+Appstore是控制程序和Appstore的交互，比如弹出评分和弹出指定id的appstore介绍。

HDCommonTools + Appstore is to control the program and Appstore interaction, such as pop-up rating and pop-up appstore introduction id.

因为在应用内弹出评分和指定id的appstore介绍的功能是在iOS 10.3之后添加的，所以提供了以下弹出类型选择。

The following pop-up type options are provided because the functionality of the appstore in-app pop-up rating and the specified id is added after iOS 10.3.

**注意：如果选择了强制在app中弹窗，由于iOS 10.3之前的版本并没有对应的api，会出现没有反应的效果。**

**Note: If you choose to force pop-ups in the app, there will be no response due to the lack of api in iOS 10.3.**

```
///评分样式类型 Scoring style type
typedef NS_ENUM(NSUInteger, HDScoreType) {
    kHDScoreTypeInAppStore,  //强制跳转到appsStore中评分。 Forced jump to appsStore
    kHDScoreTypeInApp,      //强制在app中弹出评分弹窗，ios10.3版本以下无反应。 Force the score pop-up window in app, the score will not respond when lower than the ios10.3 version
    kHDScoreTypeAuto         //10.3版本以下去appStore评分，10.3版本以上在app中弹出评分弹窗。jump to appsStore when lower than the ios10.3 version and the score pop-up window in app when higher than the ios10.3 version
};

///打开指定软件的appstore样式类型 Open the Appstore style type of the specified software
typedef NS_ENUM(NSUInteger, HDJumpStoreType) {
    kHDJumpStoreTypeInAppStore,  //强制跳转到appsStore。 Forced jump to appsStore
    kHDJumpStoreTypeInApp,      //强制在app中弹出appStore，ios10.3版本以下无反应。Force the score pop-up window in app, the score will not respond when lower than the ios10.3 version
    kHDJumpStoreTypeAuto         //10.3版本以下跳转appStore，10.3版本以上在app中弹出Appstore。jump to appsStore when lower than the ios10.3 version and the score pop-up window in app when higher than the ios10.3 version
};
```

`kHDScoreTypeInAppStore`和 `kHDJumpStoreTypeInAppStore`在所有版本都支持，但是便捷性没有`kHDScoreTypeInApp `和`kHDJumpStoreTypeInApp `这两个表现形式好。

`kHDScoreTypeInAppStore` and` kHDJumpStoreTypeInAppStore` are supported in all versions, but convenience is not as good as `kHDScoreTypeInApp` and `kHDJumpStoreTypeInApp`.

为了所有的版本机型都可以去评分或者看介绍，推荐使用`kHDScoreTypeAuto`和`kHDJumpStoreTypeAuto `，但是如果是为了统一的样式，可以根据需要去选择强制跳转到appsStore或强制在app中弹出appStore。

For all versions of models can go to the score or see the introduction, we recommend `kHDScoreTypeAuto` and` kHDJumpStoreTypeAuto `, but if it is for a unified style, you can choose to force jump to the appsStore or force pop-up appStore app.

注意：在评分时，如果选择了`kHDScoreTypeInApp`，会自动弹出自己软件的评分按钮，`AppleID`这时候设置是无效的

Note: in the score, if you select `kHDScoreTypeInApp`, will automatically pop up the score button of their software,` AppleID` this time set is invalid

## Examples

```
//应用内Appstore评分 Force the score pop-up window in app"
[[HDCommonTools sharedHDCommonTools] giveScoreWithAppleID:@"1193575039" withType:kHDScoreTypeInApp];

//跳转Appstore评分 Forced jump to appsStore to give score
[[HDCommonTools sharedHDCommonTools] giveScoreWithAppleID:@"1193575039" withType:kHDScoreTypeInAppStore];

//应用内弹出appstore介绍 Force the score pop-up window in app
[[HDCommonTools sharedHDCommonTools] openAppStoreWithAppleID:@"1193575039" withType:kHDJumpStoreTypeInApp];

//跳转到appstore看介绍 Jump to the appstore to see the introduction
[[HDCommonTools sharedHDCommonTools] openAppStoreWithAppleID:@"1193575039" withType:kHDJumpStoreTypeInAppStore];                    
```
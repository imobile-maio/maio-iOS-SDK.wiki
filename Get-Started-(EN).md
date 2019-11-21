## 1. Xcode SDK Settings

#### 1.1 Create a project in Xcode

This example will be based on creating a Single View Application.

1.1.1 Open Xcode and create a new Single View Application.  
![](https://github.com/imobile-maio/maio-iOS-SDK/blob/wiki/doc/images/_1.png)  

1.1.2 Enter the required and optional information. This example uses the following
<table>
  <tr>
    <th>Item</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>Product Name</td>
    <td>Sample01</td>
  </tr>
  <tr>
    <td>Organization Name</td>
    <td>yourcompany</td>
  </tr>
  <tr>
    <td>Company Identifier</td>
    <td>com.yourcompany</td>
  </tr>
  <tr>
    <td>Device Family</td>
    <td>Universal</td>
  </tr>
</table>

![](https://github.com/imobile-maio/maio-iOS-SDK/blob/wiki/doc/images/_2.png)


#### 1.2 Import maioSDK into the project

1.2.1 Unzip maioSDK.  

1.2.2 Using Finder locate Maio.framework from the unzipped maioSDK and drag & drop it to Xcodes Project Navigator.

1.2.3 When the dialog pops up check "Destination: Copy items if needed".

![](https://github.com/imobile-maio/maio-iOS-SDK/blob/wiki/doc/images/_3.png)  

1.2.4 maioSDK will be added to the drag & drop location.

![](https://github.com/imobile-maio/maio-iOS-SDK/blob/wiki/doc/images/_4.png)

## 2. Displaying Ads
The below is based on the premise that you have completed [1. Xcode SDK Settings].
#### 2.1 Code implementation example

- Add initilization code.
```objective-c
// AppDelegate.m

// import Maio.framework
#import <Maio/Maio.h>


- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;

    // Sets SDK to test mode. Comment out when it is time to release your app.
    [Maio setAdTestMode: YES];

    // Start maio SDK initilization.
    // Change MAIO_MEDIA_ID to media ID from Maio's Dashboard.
    [Maio startWithMediaId: @"MAIO_MEDIA_ID" delegate: viewController];
}
```

- Setup delegates.
```objective-c
// viewController.h

// Setup delegates.
// By setting delegates you can capture events from Maio SDK.
@interface ViewController : UIViewController <MaioDelegate>
```

- Display ad button and reward after ad has finished implementation.
```objective-c
// viewController.m

@implementation viewController


// Press button to show ad.
- (IBAction) onOpenAd : (id) sender {
    // If canShow equals YES a video ad will be displayed.
    if([Maio canShow]) {
        [Maio showWithViewController:self];
    }
}

// Called when video finished playing.
// ”skipped” equals ”NO” means the user did not watch the add all the way till the end.
//  Use this delegate to give the user reward for watching the video.
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {

}


@end
```

## 3. Set delegates to capture SDK events.

By setting delegates you can capture events from Maio SDK.
Reference [2.1 Code implementation example] for how to setup delegates.

- Called when SDK has inititialized

```objective-c
/**
  *
  */
- (void) maioDidInitialize {
    
}
```

- Called when SDK status change from Can Show video to Cannot Show Video event

```objective-c
/**
  * 
  *
  * @param zoneId NSString Status changed zoneId
  * @param BOOL newValue Current Status. `YES` = Can Show Video `NO` = Cannot Show Video
  */
- (void) maioDidChangeCanShow: (NSString *) zoneId newValue: (BOOL) newValue {
    
}
```

- Called when video is about to play.

```objective-c
/**
  * 
  * Only called once, not called on replays.
  *
  * @param zoneId NSString ZoneId for ad being played
  */
- (void) maioWillStartAd: (NSString *) zoneId {
    
}
```

- Called when video finished playing.

```objective-c
/**  
  * Only called once, not called on replays.
  *
  * @param zoneId NSString ZoneId for ad being played
  * @param playtime NSInteger Amount of seconds video was actually played
  * @param skipped BOOL If video was skipped `YES` else `NO`
  * @param rewardParam NSString Reward parameter (when ad type is Reward Video)  
  */
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime 
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {
    
}
```

- Called when end card is clicked.

```objective-c
/**
  * End card leads to AppStore/External link redirect.
  *
  * @param zoneId NSString ZoneId for ad being clicked
  */
- (void) maioDidClickAd: (NSString *) zoneId {
    
}
```

- Called when the ad is closed.

```objective-c
/**  
  *
  * @param zoneId NSString ZoneId for closed ad
  */
- (void) maioDidCloseAd: (NSString *) zoneId {
}
```

- Called when there is an SDK error.

```objective-c
/**  
  *
  *  @param zoneId NSString ZoneId that caused error
  *  @param reason MaioFailReason Reason for error
  *  https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference-(EN)#maiofailreason-enum-1
  */
- (void) maioDidFail: (NSString *) zoneId reason: (MaioFailReason) reason {
    NSLog(@"%d", reason);
}
```

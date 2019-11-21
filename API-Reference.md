### Maio Class
[+ sdkVersion](#-sdkversion)  
[+ startWithMediaId:delegate:](#-startwithmediaiddelegate)  
[+ setAdTestMode:](#-setadtestmode)  
[+ setDelegate:](#-setdelegate)  
[+ canShow](#-canshow)  
[+ canShowAtZoneId:](#-canshowatzoneid)  
[+ show DEPRECATED](#-show-deprecated)  
[+ showAtZoneId: DEPRECATED](#-showatzoneid-deprecated)  
Advanced  
[+ startWithNonDefaultMediaId:delegate:](#-startwithnondefaultmediaiddelegate)  
[+ showWithViewController:](#-showwithviewcontroller)  
[+ showAtZoneId:vc:](#-showatzoneidvc)


### MaioDelegate Protocol
[- maioDidInitialize](#--maiodidinitialize)  
[- maioDidChangeCanShow:newValue:](#--maiodidchangecanshownewvalue)  
[- maioWillStartAd:](#--maiowillstartad)  
[- maioDidFinishAd:playtime:skipped:rewardParam:](#--maiodidfinishadplaytimeskippedrewardparam)  
[- maioDidClickAd:](#--maiodidclickad)  
[- maioDidCloseAd:](#--maiodidclosead)  
[- maioDidFail:reason:](#--maiodidfailreason)  

### [MaioFailReason Enum](#maiofailreason-enum-1)

### MaioInstance Class
Advanced  
[mediaId](#mediaid)  
[adTestMode](#adtestmode)  
[delegate](#delegate)  
[- canShow](#--canshow)  
[- canShowAtZoneId:](#--canshowatzoneid)  
[- show DEPRECATED](#--show-deprecated)  
[- showAtZoneId: DEPRECATED](#--showatzoneid-deprecated)  
[- showWithViewController:](#--showwithviewcontroller)  
[- showAtZoneId:vc:](#--showatzoneidvc)


## Maio Class

#### + sdkVersion
maio SDK のバージョンを返します。
##### Version
v1.0.7 以降

##### Declaration
```objc
+ (NSString *)sdkVersion
```

***
#### + startWithMediaId:delegate:
SDK の初期化を開始します。
##### Declaration
```objc
+ (void)startWithMediaId:(NSString *)mediaId delegate:(id<MaioDelegate>)delegate
```
##### Parameters
* *mediaId*

  管理画面にて発行されるアプリ識別子
* *delegate*

  SDK からの通知を受け取るデリゲート。通知を受け取る必要がない場合は nil を渡します。

##### Example
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 広告の配信テスト設定を行います。
    [Maio setAdTestMode:YES];
    
    // SDK の初期化を開始します。
    [Maio startWithMediaId:MAIO_MEDIA_ID delegate:nil];
    
    return YES;
}
```

***
#### + setAdTestMode:
広告の配信テストを行うかどうかを設定します。
##### Declaration
```objc
+ (void)setAdTestMode:(BOOL)adTestMode
```
##### Parameters
* *adTestMode*

  広告のテスト配信を行う場合には YES、それ以外なら NO。  
  アプリ開発中は YES にし、ストアに提出する際には NO にして下さい（既定値は NO）。

##### Example
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 広告の配信テスト設定を行います。
    [Maio setAdTestMode:YES];
    
    // SDK の初期化を開始します。
    [Maio startWithMediaId:MAIO_MEDIA_ID delegate:nil];
    
    return YES;
}
```

***
#### + setDelegate:
maio SDK からの通知を受け取るデリゲートをセットします。
##### Declaration
```objc
+ (void)setDelegate:(id<MaioDelegate>)delegate
```
##### Parameters
* *delegate*

  maio SDK から通知を受け取るデリゲート

***
#### + canShow
既定のゾーンの広告表示準備が整っていれば YES、そうでなければ NO を返します。
##### Declaration
```objc
+ (BOOL)canShow
```

##### Example
```objc
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShow]) {
        [Maio showWithViewController:self];
    }
}
```

***
#### + canShowAtZoneId:
指定したゾーンの広告表示準備が整っていれば YES、そうでなければ NO を返します。
##### Declaration
```objc
+ (BOOL)canShowAtZoneId:(NSString *)zoneId
```
##### Parameters
* *zoneId*

  広告の表示準備が整っているか確認したいゾーンの識別子

##### Example
```objc
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShowAtZoneId:ZONE_ID]) {
        [Maio showAtZoneId:MAIO_ZONE_ID vc:self];
    }
}
```

***
#### + show DEPRECATED
既定のゾーンの広告を表示します。  
※v1.5.0からは非推奨です。[`showWithViewController:`](#-showwithviewcontroller)を使用してください。
##### Declaration
```objc
+ (void)show
```

***
#### + showAtZoneId DEPRECATED
指定したゾーンの広告を表示します。  
※v1.5.0からは非推奨です。[`showAtZoneId:vc:`](#-showatzoneidvc)を使用してください。
##### Declaration
```objc
+ (void)showAtZoneId:(NSString *)zoneId
```
##### Parameters
* *zoneId*

  広告を表示したいゾーンの識別子

***
#### + startWithNonDefaultMediaId:delegate:
**上級者向けメソッド**  
既定でない maio MediaId を使用して SDK の初期化を開始します。  
主にサードパーティライブラリによって組み込まれる際に使用されます。
##### Version
v1.1.0 以降
##### Declaration
```objc
+ (MaioInstance *)startWithNonDefaultMediaId:(NSString *)mediaEid delegate:(id<MaioDelegate>)delegate
```
##### Parameters
* *mediaId*

  管理画面にて発行されるアプリ識別子
* *delegate*

  SDK からの通知を受け取るデリゲート。通知を受け取る必要がない場合は nil を渡します。


***
#### + showWithViewController:
**上級者向けメソッド**  
遷移元となる UIViewController を明示的に指定して、既定のゾーンの広告を表示します。
##### Version
v1.0.1 以降
##### Declaration
```objc
+ (void)showWithViewController:(UIViewController *)vc;
```
##### Parameters
* *vc*

  広告表示時に遷移元となる UIViewController インスタンス

##### Example
```objc
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShow]) {
        [Maio showWithViewController:self];
    }
}
```

***
#### + showAtZoneId:vc:
**上級者向けメソッド**  
遷移元となる UIViewController を明示的に指定して、指定したゾーンの広告を表示します。
##### Version
v1.0.1 以降
##### Declaration
```objc
+ (void)showAtZoneId:(NSString *)zoneEid vc:(UIViewController *)vc;
```
##### Parameters
* *zoneId*

  広告を表示したいゾーンの識別子
* *vc*

  広告表示時に遷移元となる UIViewController インスタンス

##### Example
```objc
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShowAtZoneId:ZONE_ID]) {
        [Maio showAtZoneId:MAIO_ZONE_ID vc:self];
    }
}
```

## MaioDelegate Protocol

#### - maioDidInitialize
全てのゾーンの広告表示準備が完了したら呼ばれます。
##### Declaration
- (void)maioDidInitialize

***
#### - maioDidChangeCanShow:newValue:
広告の配信可能状態が変更されたら呼ばれます。
##### Declaration
```objc
- (void)maioDidChangeCanShow:(NSString *)zoneId newValue:(BOOL)newValue
```
##### Parameters
* *zoneId*

  広告の配信可能状態が変更されたゾーンの識別子
* newValue

  変更後のゾーンの状態。YES なら配信可能

##### Example
```objc
- (void)maioDidChangeCanShow:(NSString *)zoneId newValue:(BOOL)newValue {
    // 広告が表示可能ならトリガーを有効化
    if ([ZONE_ID isEqualToString:zoneId]) {
        self.startButton.enabled = newValue;
    }
    else if ([ZONE_ID_2 isEqualToString:zoneId]) {
        self.start2Button.enabled = newValue;
    }
}
```

***
#### - maioWillStartAd:
広告が再生される直前に呼ばれます。  
最初の再生開始の直前にのみ呼ばれ、リプレイ再生の直前には呼ばれません。
##### Declaration
```objc
- (void)maioWillStartAd:(NSString *)zoneId
```
##### Parameters
* *zoneId*

  広告が表示されるゾーンの識別子

***
#### - maioDidFinishAd:playtime:skipped:rewardParam:
広告の再生が終了したら呼ばれます。  
最初の再生終了時にのみ呼ばれ、リプレイ再生の終了時には呼ばれません。
##### Declaration
```objc
- (void)maioDidFinishAd:(NSString *)zoneId playtime:(NSInteger)playtime skipped:(BOOL)skipped rewardParam:(NSString *)rewardParam
```
##### Parameters
* *zoneId*

  広告を表示したゾーンの識別子
* *playtime*

  動画の再生時間（秒）
* *skipped*

  動画がスキップされていたら YES、それ以外なら NO
* *rewardParam*

  ゾーンがリワード型に設定されている場合、予め管理画面にて設定してある任意の文字列パラメータが渡されます。それ以外の場合は nil

##### Example
```objc
- (void)maioDidFinishAd:(NSString *)zoneId playtime:(NSInteger)playtime skipped:(BOOL)skipped rewardParam:(NSString *)rewardParam {
    // TODO: ユーザへのリワード付与処理
}
```

***
#### - maioDidClickAd:
広告がクリックされ、ストアや外部リンクへ遷移した時に呼ばれます。
##### Declaration
```objc
- (void)maioDidClickAd:(NSString *)zoneId
```
##### Parameters
* *zoneId*

  広告がクリックされたゾーンの識別子

***
#### - maioDidCloseAd:
広告が閉じられた際に呼ばれます。
##### Declaration
```objc
- (void)maioDidCloseAd:(NSString *)zoneId
```
##### Parameters
* *zoneId*

  広告が閉じられたゾーンの識別子

***
#### - maioDidFail:reason:
SDK 内でエラーを検知した際に呼ばれます。  
発生タイミングは不定ですので、ログ出力やエラー計測以外の**具体的な処理（ビジネスロジック等）を行わないで**下さい。
##### Declaration
```objc
- (void)maioDidFail:(NSString *)zoneId reason:(MaioFailReason)reason
```
##### Parameters
* *zoneId*

  エラーに関連するゾーンの識別子。  
ネットワークエラーなどゾーンに紐づかないエラーの場合には nil が入ります。
* *reason*

  エラーの理由を示す列挙値


## MaioFailReason Enum
maio SDK のエラー種別（アプリ側への通知内容）

* *MaioFailReasonAdStockOut*

  広告在庫切れ
* *MaioFailReasonNetworkConnection*

  ネットワーク接続エラー
* *MaioFailReasonNetworkClient*

  HTTP status 4xx クライアントエラー
* *MaioFailReasonNetworkServer*

  HTTP status 5xx サーバーエラー
* *MaioFailReasonSdk*

  SDK エラー
* *MaioFailReasonDownloadCancelled*

  クリエイティブダウンロードのキャンセル
* *MaioFailReasonVideoPlayback*

  動画再生エラー
* *MaioFailReasonUnknown*

  不明なエラー


## MaioInstance Class
**上級者向けクラス**  
#### Version
v1.1.0 以降

#### mediaId
設定した maio MediaId を返します。
##### Declaration
```objc
@property (nonatomic, readonly) NSString *mediaId
```

***
#### adTestMode
広告の配信テストを行うかどうかを取得または設定します。
##### Declaration
```objc
@property (nonatomic) BOOL adTestMode
```

***
#### delegate
maio SDK からの通知を受け取るデリゲートを取得または設定します。
##### Declaration
```objc
@property (nonatomic) id<MaioDelegate> delegate
```

***
#### - canShow
##### Declaration
```objc
- (BOOL)canShow
```

***
#### - canShowAtZoneId:
##### Declaration
```objc
- (BOOL)canShowAtZoneId:(NSString *)zoneId
```

***
#### - show DEPRECATED
※v1.5.0からは非推奨です。[`showWithViewController:`](#--showwithviewcontroller)を使用してください。

##### Declaration
```objc
- (void)show
```

***
#### - showAtZoneId DEPRECATED
※v1.5.0からは非推奨です。[`showAtZoneId:vc:`](#--showatzoneidvc)を使用してください。

##### Declaration
```objc
- (void)showAtZoneId:(NSString *)zoneId
```

***
#### - showWithViewController:
##### Declaration
```objc
- (void)showWithViewController:(UIViewController *)vc;
```

***
#### - showAtZoneId:vc:
##### Declaration
```objc
- (void)showAtZoneId:(NSString *)zoneEid vc:(UIViewController *)vc;
```

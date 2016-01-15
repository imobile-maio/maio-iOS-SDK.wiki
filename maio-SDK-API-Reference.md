# maio SDK API リファレンス
### Maio Class
[+ startWithMediaId:mediaId delegate:delegate](#startWithMediaIdmediaId-delegatedelegate)  
[+ setAdTestMode:adTestMode](#setAdTestModeadTestMode)  
[+ setDelegate:delegate](#setDelegatedelegate)  
[+ canShow](#canShow)  
[+ canShowAtZoneId:zoneId](#canShowAtZoneIdzoneId)  
[+ show](#show)  
[+ showAtZoneId:zoneId](#showAtZoneIdzoneId)  

### MaioDelegate Protocol
[- maioDidInitialize](#maioDidInitialize)  
[- maioDidChangeCanShow:zoneId newValue:newValue](#maioDidChangeCanShowzoneId-newValuenewValue)  
[- maioWillStartAd:zoneId](#maioWillStartAdzoneId)  
[- maioDidFinishAd:zoneId playtime:playtime skipped:skipped rewardParam:rewardParam](#maioDidFinishAdzoneId-playtimeplaytime-skippedskipped-rewardParamrewardParam)  
[- maioDidClickAd:zoneId](#maioDidClickAdzoneId)  
[- maioDidCloseAd:zoneId](#maioDidCloseAdzoneId)  
[- maioDidFail:zoneId reason:reason](#maioDidFailzoneId-reasonreason)  

### [MaioFailReason Enum](#MaioFailReason-Enum)


## Maio Class

#### + (void)startWithMediaId:(NSString *)mediaId delegate:(id<MaioDelegate>)delegate
SDK のセットアップを開始します。
##### パラメータ
* mediaId

  管理画面にて発行されるアプリ識別子
* delegate

  SDK からの通知を受け取るデリゲート。通知を受け取る必要がない場合は nil を渡します。

##### 使用例
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 広告の配信テスト設定を行います。
    [Maio setAdTestMode:YES];
    
    // SDK のセットアップを開始します。
    [Maio startWithMediaId:MAIO_MEDIA_ID delegate:nil];
    
    return YES;
}
```

===
#### + (void)setAdTestMode:(BOOL)adTestMode
広告の配信テストを行うかどうかを設定します。
##### パラメータ
* adTestMode

  広告のテスト配信を行う場合には YES、それ以外なら NO。  
  アプリ開発中は YES にし、ストアに提出する際には NO にして下さい（既定値は NO）。

##### 使用例
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 広告の配信テスト設定を行います。
    [Maio setAdTestMode:YES];
    
    // SDK のセットアップを開始します。
    [Maio startWithMediaId:MAIO_MEDIA_ID delegate:nil];
    
    return YES;
}
```

===
#### + (void)setDelegate:(id<MaioDelegate>)delegate
maio SDK からの通知を受け取るデリゲートをセットします。
##### パラメータ
* delegate
  maio SDK から通知を受け取るデリゲート

===
#### + (BOOL)canShow
既定のゾーンの広告表示準備が整っていれば YES、そうでなければ NO を返します。

##### 使用例
```objective-c
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShow]) {
        [Maio show];
    }
}
```

===
#### + (BOOL)canShowAtZoneId:(NSString *)zoneId
指定したゾーンの広告表示準備が整っていれば YES、そうでなければ NO を返します。
##### パラメータ
* zoneId
  広告の表示準備が整っているか確認したいゾーンの識別子

##### 使用例
```objective-c
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShowAtZoneId:ZONE_ID]) {
        [Maio showAtZoneId:ZONE_ID];
    }
}
```

===
#### + (void)show
既定のゾーンの広告を表示します。

##### 使用例
```objective-c
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShow]) {
        [Maio show];
    }
}
```

===
#### + (void)showAtZoneId:(NSString *)zoneId
指定したゾーンの広告を表示します。
##### パラメータ
* zoneId
  広告を表示したいゾーンの識別子

##### 使用例
```objective-c
- (IBAction)onOpenAd:(id)sender {
    // 動画広告を表示
    if ([Maio canShowAtZoneId:ZONE_ID]) {
        [Maio showAtZoneId:ZONE_ID];
    }
}
```

## MaioDelegate Protocol

#### - (void)maioDidInitialize
全てのゾーンの広告表示準備が完了したら呼ばれます。

===
#### - (void)maioDidChangeCanShow:(NSString *)zoneId newValue:(BOOL)newValue
広告の配信可能状態が変更されたら呼ばれます。
##### パラメータ
* zoneId

  広告の配信可能状態が変更されたゾーンの識別子
* newValue

  変更後のゾーンの状態。YES なら配信可能

##### 使用例
```objective-c
- (void)maioDidChangeCanShow:(NSString *)zoneId newValue:(BOOL)newValue {
    // 広告が表示可能ならトリガーを有効化
    if ([ZONE_ID isEqualToString:zoneId]) {
        self.startButton.enabled = canShow;
    }
    else if ([ZONE_ID_2 isEqualToString:zoneId]) {
        self.start2Button.enabled = canShow;
    }
}
```

===
#### - (void)maioWillStartAd:(NSString *)zoneId
広告が再生される直前に呼ばれます。  
最初の再生開始の直前にのみ呼ばれ、リプレイ再生の直前には呼ばれません。
##### パラメータ
* zoneId

  広告が表示されるゾーンの識別子

===
#### - (void)maioDidFinishAd:(NSString *)zoneId playtime:(NSInteger)playtime skipped:(BOOL)skipped rewardParam:(NSString *)rewardParam
広告の再生が終了したら呼ばれます。  
最初の再生終了時にのみ呼ばれ、リプレイ再生の終了時には呼ばれません。
##### パラメータ
* zoneId

  広告を表示したゾーンの識別子
* playtime

  動画の再生時間（秒）
* skipped

  動画がスキップされていたら YES、それ以外なら NO
* rewardParam

  ゾーンがリワード型に設定されている場合、予め管理画面にて設定してある任意の文字列パラメータが渡されます。それ以外の場合は nil

### 使用例
```objective-c
- (void)maioDidFinishAd:(NSString *)zoneId playtime:(NSInteger)playtime skipped:(BOOL)skipped rewardParam:(NSString *)rewardParam {
    // TODO: ユーザへのリワード付与処理
}
```

===
#### - (void)maioDidClickAd:(NSString *)zoneId
広告がクリックされ、ストアや外部リンクへ遷移した時に呼ばれます。
##### パラメータ
* zoneId

  広告がクリックされたゾーンの識別子

===
#### - (void)maioDidCloseAd:(NSString *)zoneId
広告が閉じられた際に呼ばれます。
##### パラメータ
* zoneId

  広告が閉じられたゾーンの識別子

===
#### - (void)maioDidFail:(NSString *)zoneId reason:(MaioFailReason)reason
SDK でエラーが生じた際に呼ばれます。
##### パラメータ
* zoneId

  エラーに関連するゾーンの識別子
* reason

  エラーの理由を示す列挙値


## MaioFailReason Enum
maio SDK のエラー種別（アプリ側への通知内容）

* MaioFailReasonAdStockOut

  広告在庫切れ
* MaioFailReasonNetworkConnection

  ネットワーク接続エラー
* MaioFailReasonNetworkClient

  HTTP status 4xx クライアントエラー
* MaioFailReasonNetworkServer

  HTTP status 5xx サーバーエラー
* MaioFailReasonSdk

  SDK エラー
* MaioFailReasonDownloadCancelled

  クリエイティブダウンロードのキャンセル
* MaioFailReasonVideoPlayback

  動画再生エラー
* MaioFailReasonUnknown

  不明なエラー
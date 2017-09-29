## Vocabulary
<dl>
<dt>Media</dt>
<dd>App that will run ads</dd>
<dt>Zone</dt>
<dd>A zone is a virtual spot that ads will be displayed in (multiple zones possible). Can be divided by category, position etc.</dd>
<dt>Frequency/Recency limit</dt>
<dd>Cap used to determine how many times in a set period to show a user an ad, and how long to wait before showing the same ad.</dd>
</dl>

## Ads are not displaying
It takes a little bit of time for the SDK to initialize. 
Also another way of troubleshooting is checking for error codes (https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference-(EN)#maiofailreason-enum-1) 

## zoneID とは
zoneID は、広告が表示される枠（ゾーン）の識別子です。  
現状、１アプリにつき１つの zoneID を付与しております。

## デリゲートメソッドを実装したのに呼ばれません
[MaioDelegate](https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference#maiodelegate-protocol-1) の設定が完了していない可能性がございます。  
[2. 広告の表示方法](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started#2-%E5%BA%83%E5%91%8A%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95) の記載の通りデリゲートが設定されているかご確認ください。

## 新規 mediaID ( zoneID ) 発行の方法
現在管理画面を個別で発行させて頂いており、管理画面より新規の mediaID が発行可能でございます。  
管理画面を作成させていただくにあたり、弊社担当者に以下情報をお伝えくださいませ。

### 【必要情報】  
- \* 管理画面ご登録名
- \* ログイン用メールアドレス
- アプリ名
- ストアURL
- URLスキーム

\* は必須になります。  
未リリースの場合は決定している範囲で構いません。

## maio SDK の容量( SDK を アプリ に組み込んだ時のアプリの容量の増加分 )
1.5 MB 程です。

## maio の対応 iOS バージョン
iOS 6.0 から対応しております。

## 在庫切れなどによる動画広告の再生可否を確認するには、どうすればよいでしょうか
以下のメソッドでご確認いただけます。

- [maioDidChangeCanShow:newValue:](https://github.com/makeanimpressionon/maio-iOS-SDK/wiki/API-Reference#--maiodidchangecanshownewvalue) 再生可能な広告の有無を受動的にチェックするイベント。
- [canShow](https://github.com/makeanimpressionon/maio-iOS-SDK/wiki/API-Reference#-canshow) 再生可能な広告の有無を能動的にチェックするメソッド。

どちらをご使用いただいても問題ありませんので、アプリ側のシナリオに適したメソッドを選択ください。

尚、これらのメソッドは既定のゾーンの広告表示準備が整っていれば `YES` 、そうでなければ `NO` を返します。
`NO` のケースは、在庫が無い（キャンペーンが1件も割り当てられなかった）場合のほか、フリークエンシー／リーセンシーによる制限による場合や広告のダウンロード中である場合も含まれます。 

※ [maioDidInitialize](https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference#--maiodidinitialize) イベントは、広告表示準備の完了を通知しているため、再生可能な広告が無い場合も呼ばれます。

## SDK の初期化完了までにかかる時間はどの程度でしょうか
SDK の初期化時には最初のクリエイティブをダウンロードする為、CDN のスループットにもよりますが、Wi-Fi 環境で 3 秒程度を想定しています。  

## 初期化完了までに 20 秒以上かかる事はあるのでしょうか
通常 Wi-Fi 環境下で初期化に 20 秒かかる想定はしておりませんが、端末環境によっては起こる可能性がございます。

## ゾーンを複数設定した場合、一部のゾーンのみ在庫が切れることはありますか
ゾーンごとにキャンペーンの管理をしているため、こちらはあり得ます。  
例えば片方のゾーンは案件数が多く、もう片方のゾーンは案件数が少ないといったような状況下で、案件の少ないゾーンのみ在庫切れが発生するといったところです。

## ゾーンを指定して動画再生は可能でしょうか
[showAtZoneId:](https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference#--showatzoneid) メソッドを使用する事で、ゾーンを指定して動画広告を再生する事が可能です。
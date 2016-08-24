## 用語
<dl>
<dt>メディア</dt>
<dd>アプリです。</dd>
<dt>ゾーン</dt>
<dd>広告が表示される仮想的な枠です。複数設定する事で、集計単位を分ける事等ができます。</dd>
</dl>

## FAQ

### 広告が表示されません
SDK のセットアップから広告の配信準備が完了するまで、少々時間が必要です。  
しばらく経過しても広告が再生できない場合には、原因を特定するために [エラーコード](https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference#maiofailreason-enum-1) をご参照ください。

### zoneID について
zoneID は、広告が表示される枠（ゾーン）の識別子です。  
現状、１アプリにつき１つの zoneID を付与しております。

### デリゲートメソッドを実装したのに呼ばれない
MaioDelegate の設定が完了していない可能性がございます。  
[2. 広告の表示方法](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started#2-%E5%BA%83%E5%91%8A%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95) の記載の通りデリゲートが設定されているかご確認ください。

### 新規の mediaID ( zoneID )を発行する
現在管理画面を個別で発行させて頂いており、管理画面より新規の mediaID が発行可能でございます。  
管理画面を作成させていただくにあたり、弊社担当者に以下情報をお伝えくださいませ。

#### 【必要情報】  
- \* 管理画面ご登録名
- \* ログイン用メールアドレス
- アプリ名
- ストアURL
- URLスキーム

\* は必須になります。  
未リリースの場合は決定している範囲で構いません。

### maio SDK の容量( SDK を アプリ に組み込んだ時のアプリの容量の増加分 )
1.56 MB

### maio の対応 iOS バージョン
iOS6.0 から対応しております。

### 在庫切れなどによる動画広告の再生可否を確認するには、どうすればよいでしょうか
以下のメソッドでご確認いただけます。

再生可能な広告の有無を受動的にチェックするメソッド
[maioDidChangeCanShow:newValue:][API Reference](https://github.com/makeanimpressionon/maio-iOS-SDK/wiki/API-Reference#--maiodidchangecanshownewvalue)

再生可能な広告の有無を能動的にチェックするメソッド
[canShow][API Reference](https://github.com/makeanimpressionon/maio-iOS-SDK/wiki/API-Reference#-canshow)

どちらをご使用いただいても問題ございませんので、アプリ側のシナリオに適したメソッドを選択くださいませ。

尚、これらのメソッドは既定のゾーンの広告表示準備が整っていれば YES 、そうでなければ NO を返します。
NO のケースは、在庫が無い（キャンペーンが1件も割り当てられなかった）場合のほか、                                
フリークエンシー／リーセンシーによる制限による場合や広告のダウンロード中である場合も含まれます。 

※[maioDidInitialize]メソッドは、広告表示準備の完了を通知しているため、再生可能な広告が無い場合も呼ばれます。
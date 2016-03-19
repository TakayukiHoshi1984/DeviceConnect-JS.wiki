
## 目次
|API|機能概要|
|:--|:--|
|[VideoChat Get Profile API](#videochat_get_profile)|プロフィール情報を取得する。|
|[VideoChat Update Profile API](#videochat_update_profile)|プロフィール情報を更新する。|
|[VideoChat Get Address API](#videochat_get_address)|接続先のアドレス一覧を取得する。|
|[VideoChat Call API](#videochat_call)|VideoChatの接続を行う。|
|[VideoChat Stop Call API](#videochat_stop_call)|接続中のビデオチャットの切断を行う。|
|[VideoChat Incoming Event API](#videochat_incoming)|他デバイスからの着信イベントを受領する。|
|[VideoChat OnCall Event API](#videochat_oncall)|通話開始イベントを受領する。|
|[VideoChat Hangup Event API](#videochat_hangup)|切断イベントを受領する。|

## 機能概要
スマートデバイスが持つビデオチャットを操作する機能を提供する。

## 参考API
なし

## <a name="videochat_get_profile">VideoChat Get Profile API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Profile API|2.0.0|同期I/F|

### 概要
プロフィール情報を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/videochat/profile|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|名前|name|string|-|デバイス自身の名前|
|アドレスID|addressId|string|-|デバイス自身のアドレスID|


### リクエストサンプル
```
GET http://localhost:4035/gotapi/videochat/profile?accessToken=xxxxx&serviceId=xxxxx&config=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "name":"WebRTC Service",
    "addressId": "xxxxx"
}
```

## <a name="videochat_update_profile">VideoChat Update Profile API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Update Profile API|2.0.0|同期I/F|

### 概要
プロフィールを更新する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/videochat/profile|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|名前|name|string|-|デバイスに付ける新規の名前|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/videochat/profile
```

|PUTデータ|
|:--|
|accessToken=xxxxx&serviceId=xxxxx&name=xxxx&config=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="videochat_get_address">VideoChat Get Address API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Address API|2.0.0|同期I/F|

### 概要
接続先のアドレス一覧を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/videochat/address|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|アドレスID|addressId|string|○|指定しない場合は、接続できるすべてのアドレスを返却する<br>指定した場合は、接続先アドレスに対応する情報のみ取得できる|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>number</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>アドレス一覧</td>
    <td colspan="2" text-align="center">addresses</td>
    <td>array</td>
    <td>-</td>
    <td>アドレス一覧を格納する配列</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td></td>
    <td>name</td>
    <td>string</td>
    <td>-</td>
    <td>デバイス名</td>
  </tr>
  <tr>
    <td>接続先アドレスID</td>
    <td></td>
    <td>addressId</td>
    <td>string</td>
    <td>-</td>
    <td>接続先のアドレス</td>
  </tr>
  <tr>
    <td>状態</td>
    <td></td>
    <td>status</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスの状態
      <ul>
        <li>idle: 待機状態</li>
        <li>calling: 発信状態</li>
        <li>talking: 通話中</li>
      </ul>
    </td>
  </tr>
</table>

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/videochat/address?accessToken=xxxxx&serviceId=xxxxx&config=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "addresses": [
        {
            "name": "Sample 1",
            "addressId": "xxxxxx",
            "status": "idle"
        },
        {
            "name": "Sample 2",
            "addressId": "xxxxx",
            "status": "calling"
        },
        {
            "name": "Sample 3",
            "addressId": "xxxxx",
            "status": "talking"
        }
    ]
}
```

## <a name="videochat_call">VideoChat Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Call API|2.0.0|同期I/F|

### 概要
VideoChatの接続を行う。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/videochat/call|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|接続先アドレスID|addressId|string|-|接続先のアドレス|
|映像リソースURI|video|string|○|<ul><li>true: デバイス標準のカメラから取得できる映像を利用する。</li><li>false: 映像リソースを利用しない。<li>URI: 指定されたURIの映像リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|音声リソースURI|audio|string|○|<ul><li>true: デバイス標準のマイクから取得できる映像を利用する。</li><li>false: 音声リソースを利用しない。</li><li>URL: 指定されたURIの音声リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|
|出力設定|outputs|string|○|<ul><li>HOST表示: host</li><li>アプリケーション表示:app</li></ul>ホストデバイスの画面上に表示する場合はhostを指定する。省略された場合はhost指定として動作する。アプリケーション等でURIを参照して表示する場合は、appを指定する。|
|サンプリング周波数|audioSampleRate|number|○|<ul><li>48000</li><li>44100</li><li>32000</li><li>22050</li></ul>サンプリング周波数を設定する。省略された場合は48000。|
|量子化ビット数|audioBitDepth|string|○|<ul><li>PCM_8BIT</li><li>PCM_16BIT</li><li>PCM_FLOAT</li></ul>量子化ビット数を設定する。省略された場合はPCM_FLOAT。|
|チャンネル数|audioChannel|string|○|<ul><li>Monaural</li><li>Stereo</li></ul>チャンネル数を設定する。省略され場合は、Monaural。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
POST  http://localhost:4035/gotapi/videochat/call
```

|POSTデータ|
|:--|
|serviceId=xxxxx&accessToken=xxxxx&addressId=xxxxx&config=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="videochat_stop_call">VideoChat Stop Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Stop Call API|2.0.0|同期I/F|

### 概要
接続中の Video Chat の切断を行う。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/videochat/call|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|接続先アドレスID|addressId|string|-|接続先のアドレス|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
DELETE  http://localhost:4035/gotapi/videochat/call?accessToken=xxxxx&serviceId=xxxxx&addressId=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```


## <a name="videochat_incoming">VideoChat Incoming Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Incoming Event API|2.0.0|同期I/F|

### 概要
他デバイスからの着信イベントを受領する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/videochat/incoming|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|セッションキー|sessionKey|string|-|セッションキー|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/videochat/incoming
```

|PUTデータ|
|:--|
|accessToken=xxxxx&serviceId=xxxxx&sessionKey=xxxxx&config=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

### メッセージ

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2">incoming</td>
    <td>object</td>
    <td>-</td>
    <td>発信元デバイスの情報を格納したオブジェクト。</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td></td>
    <td>name</td>
    <td>string</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>接続先アドレスID</td>
    <td></td>
    <td>addressId</td>
    <td>string</td>
    <td>-</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "servieId":  "xxxxx",
    "sessionKey" : "xxxxx",
    "profile" : "videochat",
    "attribute" : "incoming",
    "incoming" : {
        "name": "xxxx",
        "addressId": "xxxx"
    }
}
```

## <a name="videochat_oncall">VideoChat OnCall Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat OnCall Event API|2.0.0|同期I/F|

### 概要
通話開始イベントを受領する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/videochat/oncall|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|セッションキー|sessionKey|string|-|セッションキー|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/videochat/oncall
```

|PUTデータ|
|:--|
|accessToken=xxxxx&serviceId=xxxx&sessionKey=xxxxx&config=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

### メッセージ

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="4" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="4">oncall</td>
    <td>array</td>
    <td>-</td>
    <td>通話を開始したデバイスの情報の配列。</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td rowspan=30></td>
    <td colspan=3>name</td>
    <td>string</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>接続先アドレスID</td>
    <td></td>
    <td colspan=3>addressId</td>
    <td>string</td>
    <td>-</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>

  <tr>
    <td>相手局リソース情報</td>
    <td colspan=3>remote</td>
    <td>array</td>
    <td>○</td>
    <td>相手局リソース情報</td>
  </tr>
  <tr>
    <td>映像関連情報</td>
    <td rowspan=6></td>
    <td colspan=2>video</td>
    <td>array</td>
    <td>○</td>
    <td>映像関連情報</td>
  </tr>
  <tr>
    <td>映像リソースURI</td>
    <td rowspan=5></td>
    <td colspan=1>uri</td>
    <td>string</td>
    <td>○</td>
    <td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>映像リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>フレームレート</td>
    <td colspan=1>frameRate</td>
    <td>number</td>
    <td>○</td>
    <td>映像リソースのフレームレート。</td>
  </tr>
  <tr>
    <td>幅</td>
    <td colspan=1>width</td>
    <td>number</td>
    <td>○</td>
    <td>通知時点での幅（可変）</td>
  <tr>
    <td>高さ</td>
    <td colspan=1>height</td>
    <td>number</td>
    <td>○</td>
    <td>通知時点での高さ（可変）</td>
  </tr>
  <tr>
    <td>音声関連情報</td>
    <td rowspan=7></td>
    <td colspan=2>audio</td>
    <td>array</td>
    <td>○</td>
    <td>音声関連情報</td>
  </tr>
  <tr>
    <td>音声リソースURI</td>
    <td rowspan=6></td>
    <td colspan=1>uri</td>
    <td>string</td>
    <td>○</td>
    <td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>音声リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>サンプルレート</td>
    <td colspan=1>sampleRate</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのサンプルレート。</td>
  </tr>
  <tr>
    <td>チャンネル数</td>
    <td colspan=1>channels</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのチャンネル数。</td>
  <tr>
    <td>サンプルサイズ</td>
    <td colspan=1>sampleSize</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのサンプルサイズ。</td>
  </tr>
  <tr>
    <td>ブロックサイズ</td>
    <td colspan=1>blockSize</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのブロックサイズ。</td>
  </tr>
  <tr>
    <td>自局リソース情報</td>
    <td colspan=3>local</td>
    <td>array</td>
    <td>○</td>
    <td>自局リソース情報</td>
  </tr>
  <tr>
    <td>映像関連情報</td>
    <td rowspan=6></td>
    <td colspan=2>video</td>
    <td>array</td>
    <td>○</td>
    <td>映像関連情報</td>
  </tr>
  <tr>
    <td>映像リソースURI</td>
    <td rowspan=5></td>
    <td colspan=1>uri</td>
    <td>string</td>
    <td>○</td>
    <td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>映像リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>フレームレート</td>
    <td colspan=1>frameRate</td>
    <td>number</td>
    <td>○</td>
    <td>映像リソースのフレームレート。</td>
  </tr>
  <tr>
    <td>幅</td>
    <td colspan=1>width</td>
    <td>number</td>
    <td>○</td>
    <td>通知時点での幅（可変）</td>
  <tr>
    <td>高さ</td>
    <td colspan=1>height</td>
    <td>number</td>
    <td>○</td>
    <td>通知時点での高さ（可変）</td>
  </tr>
  <tr>
    <td>音声関連情報</td>
    <td rowspan=7></td>
    <td colspan=2>audio</td>
    <td>array</td>
    <td>○</td>
    <td>音声関連情報</td>
  </tr>
  <tr>
    <td>音声リソースURI</td>
    <td rowspan=6></td>
    <td colspan=1>uri</td>
    <td>string</td>
    <td>○</td>
    <td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>音声リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>サンプルレート</td>
    <td colspan=1>sampleRate</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのサンプルレート。</td>
  </tr>
  <tr>
    <td>チャンネル数</td>
    <td colspan=1>channels</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのチャンネル数。</td>
  <tr>
    <td>サンプルサイズ</td>
    <td colspan=1>sampleSize</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのサンプルサイズ。</td>
  </tr>
  <tr>
    <td>ブロックサイズ</td>
    <td colspan=1>blockSize</td>
    <td>number</td>
    <td>○</td>
    <td>音声リソースのブロックサイズ。</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "servieId":  "xxxxx",
    "sessionKey" : "xxxxx",
    "profile" : "videochat",
    "attribute" : "oncall",
    "oncall" : [
        {
            "name": "xxxx",
            "addressId": "xxxx"
        }
    ]
}
```

## <a name="videochat_hangup">VideoChat Hangup Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Hangup Event API|2.0.0|同期I/F|

### 概要
切断イベントを受領する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/videochat/hangup|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイスのID|
|セッションキー|sessionKey|string|-|セッションキー|
|コンフィグ|config|string|○|必要に応じてAPIキーなどを格納する任意の文字列。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/videochat/hangup
```

|PUTデータ|
|:--|
|accessToken=xxxxx&serviceId=xxxxx&sessionKey=xxxxx&config=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

### メッセージ

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2">hangup</td>
    <td>array</td>
    <td>-</td>
    <td>発信元デバイスの情報を格納したオブジェクト</td>
  </tr>
  <tr>
    <td>接続先アドレスID</td>
    <td></td>
    <td>addressId</td>
    <td>string</td>
    <td>-</td>
    <td>発信元デバイスのアドレス</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "servieId":  "xxxxx",
    "sessionKey" : "xxxxx",
    "profile" : "videochat",
    "attribute" : "hangup",
    "hangup" : {
        "addressId": "xxxx"
    }
}
```
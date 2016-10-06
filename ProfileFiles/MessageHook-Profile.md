## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Message Hook Get Channel API](#message_hook_get_channel)|チャンネル一覧を取得する。|
|[Message Hook Send Message API](#message_hook_send_meessage)|メッセージを投稿する。|
|[Message Hook Received Message API](#message_hook_received_meessage)|投稿されたメッセージを受信する。|
|[Message Hook Get Message API](#message_hook_get_meessage)|直近に投稿されたメッセージを取得する。|

## 機能概要
メッセージ送受信の機能を提供するAPI。

## <a name="message_hook_get_channel">Message Hook Get Channel API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Get Channel API|2.0.0|同期I/F|

### 概要
チャンネル一覧を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/messageHook/channel|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>
    <th><b>論理名</b></th>
    <th colspan="2" text-align="center"><b>物理名</b></th>
    <th><b>データ型</b></th>
    <th><b>省略</b></th>
    <th><b>設定値</b></th>
  </tr>

  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>number</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>

  <tr>
    <td>バージョン</td>
    <td colspan="2" text-align="center">version</td>
    <td>string</td>
    <td>-</td>
    <td>Managerのバージョン</td>
  </tr>

  <tr>
    <td>プロダクト</td>
    <td colspan="2" text-align="center">product</td>
    <td>string</td>
    <td>-</td>
    <td>Managerの名前</td>
  </tr>

  <tr>
    <td>チャンネル</td>
    <td colspan="2" text-align="center">channels</td>
    <td>array</td>
    <td>-</td>
    <td>チャンネルを格納する配列</td>
  </tr>

  <tr>
    <td>チャンネル識別子</td>
    <td rowspan=3></td>
    <td>id</td>
    <td>string</td>
    <td>-</td>
    <td>チャンネルを識別するID</td>
  </tr>

  <tr>
    <td>チャンネル名</td>
    <td>name</td>
    <td>string</td>
    <td>-</td>
    <td>チャンネルの名前</td>
  </tr>

  <tr>
    <td>チャンネルタイプ</td>
    <td>type</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>
</table>

### リクエストサンプル
```
GET http://localhost:4035/gotapi/messageHook/channel?serviceId=XXXX
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    “result”:0,
    “channels” : [
         {
             “id” : “xxxxxxxx”,
             “name” : “名前”,
             “type” : “slack”
         },
         {
             “id” : “xxxxxxxx”,
             “name” : “名前”,
             “type” : “slack”
         }
    ]
}
```

## <a name="message_hook_send_meessage">Message Hook Send Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Send Message API|2.0.0|同期I/F|

### 概要
メッセージを投稿する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/messageHook/message|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|
|チャンネルID|channelId|string|-|メッセージの投稿先チャンネルID。|
|テキスト|text|string|○|送信する文言。<br>リソースURIが指定されていない時は省略できない。|
|リソースURI|resource|string|○|画像、音声、映像などのリソースへのURI。<br>テキストが指定されていない時は省略できない。|
|マイムタイプ|mimeType|string|○|送信するリソースのタイプ。<br>リソースURIが指定されている時は省略できない。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|バージョン名|version|string|-|Managerのバージョン名|
|プロダクト名|product|string|-|Managerのプロダクト名|


### リクエストサンプル
```
POST http://localhost:4035/gotapi/messageHook/message?servieId=XXXX&channelId=channel1&text=メッセージ
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result": 0
}
```

## <a name="message_hook_received_meessage">Message Hook Received Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Received Message API|2.0.0|非同期I/F(イベントI/F)|

### 概要
メッセージを受信する。

### イベント情報
イベント名|Content-Type|
|:--|:--|
|/gotapi/messageHook/message|application/json|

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
    <td>メッセージ</td>
    <td colspan="2" text-align="center">message</td>
    <td>object</td>
    <td>-</td>
    <td>メッセージ情報</td>
  </tr>

  <tr>
    <td>メッセンジャータイプ</td>
    <td rowspan="8"></td>
    <td>messagerType</td>
    <td>string</td>
    <td>-</td>
    <td>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>

  <tr>
    <td>送信元ID</td>
    <td>from</td>
    <td>number</td>
    <td>-</td>
    <td>送信元ID</td>
  </tr>

  <tr>
    <td>チャンネルID</td>
    <td>channelId</td>
    <td>string</td>
    <td>-</td>
    <td>チャンネルを識別ID</td>
  </tr>

  <tr>
    <td>タイムスタンプ</td>
    <td>timeStamp</td>
    <td>int</td>
    <td>-</td>
    <td>投稿した時間</td>
  </tr>

  <tr>
    <td>メッセージ</td>
    <td>text</td>
    <td>string</td>
    <td>○</td>
    <td>送られてきたメッセージ。<br>リソースURIが指定されていない時は省略されない。</td>
  </tr>

  <tr>
    <td>リソースURI</td>
    <td>resource</td>
    <td>string</td>
    <td>○</td>
    <td>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。。</td>
  </tr>

  <tr>
    <td>マイムタイプ</td>
    <td>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>

  <tr>
    <td>メッセージタイプ</td>
    <td>messageType</td>
    <td>string</td>
    <td>○</td>
    <td>normal, direct, mention の文字列（複数になる場合がある”direct, mention”など）<br>
・normal: 通常メッセージ<br>
・direct: ダイレクトメッセージ<br>
・mention: メンション付きメッセージ<br>
＃メンション付きのメッセージtextはメンション部分が削除されます。</td>
  </tr>

</table>

### メッセージサンプル
```
{
    “message” : {
         “messengerType”: “xxxx”,
         “from” : “abcdef”,
         “timeStamp” : 1234567890,
         “channelId” : “1”,
         “text” :  “ライトをつけて”,
         “resource” : “http://org.deviceconnect/test.png“,
         “mimeType” : “image/png”,
         “messageType” : “direct”
     }
}
```

##  <a name="message_hook_get_meessage">Message Hook Get Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Get Message API|2.0.0|同期I/F|

### 概要
直近に受信したメッセージの一覧を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/messageHook/message|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>
    <th><b>論理名</b></th>
    <th colspan="2" text-align="center"><b>物理名</b></th>
    <th><b>データ型</b></th>
    <th><b>省略</b></th>
    <th><b>設定値</b></th>
  </tr>

  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>number</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>

  <tr>
    <td>バージョン</td>
    <td colspan="2" text-align="center">version</td>
    <td>string</td>
    <td>-</td>
    <td>Managerのバージョン</td>
  </tr>

  <tr>
    <td>プロダクト</td>
    <td colspan="2" text-align="center">product</td>
    <td>string</td>
    <td>-</td>
    <td>Managerの名前</td>
  </tr>

   <tr>
    <td>メッセージ</td>
    <td colspan="2" text-align="center">messages</td>
    <td>array</td>
    <td>-</td>
    <td>メッセージ情報</td>
  </tr>

  <tr>
    <td>メッセンジャータイプ</td>
    <td rowspan="8"></td>
    <td>messagerType</td>
    <td>string</td>
    <td>-</td>
    <td>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>

  <tr>
    <td>送信元ID</td>
    <td>from</td>
    <td>number</td>
    <td>-</td>
    <td>送信元ID</td>
  </tr>

  <tr>
    <td>チャンネルID</td>
    <td>channelId</td>
    <td>string</td>
    <td>-</td>
    <td>チャンネルを識別ID</td>
  </tr>

  <tr>
    <td>タイムスタンプ</td>
    <td>timeStamp</td>
    <td>number</td>
    <td>-</td>
    <td>投稿した時間</td>
  </tr>

  <tr>
    <td>メッセージ</td>
    <td>text</td>
    <td>string</td>
    <td>○</td>
    <td>送られてきたメッセージのテキスト。<br>リソースURIが指定されていない時は省略されない。</td>
  </tr>

  <tr>
    <td>リソースURI</td>
    <td>resource</td>
    <td>string</td>
    <td>○</td>
    <td>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>

  <tr>
    <td>マイムタイプ</td>
    <td>mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>

  <tr>
    <td>メッセージタイプ</td>
    <td>messageType</td>
    <td>string</td>
    <td>○</td>
    <td>normal, direct, mention の文字列（複数になる場合がある”direct, mention”など）<br>
・normal: 通常メッセージ<br>
・direct: ダイレクトメッセージ<br>
・mention: メンション付きメッセージ<br>
＃メンション付きのメッセージのtextはメンション部分が削除されます。</td>
  </tr>

</table>

### リクエストサンプル
```
GET http://localhost:4035/gotapi/messageHook/message?serviceId=XXXX
```

### レスポンスサンプル
```
{
    “result” : 0,
    “messages” : [
        {
            “messengerType”: “facebook”,
            “from” : “abcdef”,
            “timeStamp” : 1234567890,
            “channelId” : “1”,
            “text” :  “ライトをつけて”,
            “resource” : “http://www.gclue.io/a.png“,
            “mimeType” : “image/png”,
            “messageType” : “direct”
        }
    ]
}
```

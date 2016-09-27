## API仕様
本ページではDevice Connect RESTful APIの共通仕様について定義する。

## リクエスト
### 概要
ProfileのAPI仕様書において、リクエストのRESTは、Architectural Styles and the Design of Network-based Software Architectures CHAPTER 5 Representational State Transfer (REST)に基づいたフォーマットで定義している。

### 共通パラメータ
アプリケーションはリクエストを送信する際、下記のパラメータを含めること。

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|アクセストークン|accessToken|string|右記参照|Authorization Create Access Token APIで取得したアクセストークン。Availability APIのみ省略可。それ以外のAPIでは必須。|

### 注意事項
+ サービスIDを除くリクエストパラメータは、URLエンコードすること。
+ マルチパートで送信できるファイルは1つのみなので、その点を考慮した実装をすること。
+ HTTPリクエストにマルチパートとuriパラメータを同時に指定した場合、マルチパートが優先され、uriパラメータによるファイル指定は無視されます。
+ 各プロファイルにアクセスするために、リクエストのパラメータとしてアクセストークンが必要になります。ただし、Authorizationプロファイル、SystemプロファイルとService Discoveryプロファイルは、例外的にアクセストークン無しでもアクセスすることができます。

### HTTPメソッド一覧
|HTTPメソッド|
|:--|
|GET|
|PUT|
|POST|
|DELETE|


### リクエスト例
```
Service Discovery API

GET http://localhost:4035/serviceDiscovery&accessToken=xxxxxxx

Notification API

POST http://localhost:4035/notification/notify?serviceId=取得済みサービスID&type=3&body=文字列&accessToken=xxxxxx
```

## レスポンス
### 概要
ProfileのAPI仕様書において、以下のようなレスポンス、メッセージは本資料下部の例のようなJSONとして返される。
各Profileで対応できないレスポンスのパラメータは、省略すること。
例えば、下記の例で言うとmimeTypeを判別できないデバイスの場合には、mimeTypeが省略されたレスポンスが返される。

### 共通パラメータ
Device Connect Managerはレスポンスを返却する際に下記のパラメータを含める。デバイスプラグイン側で含める必要はない。

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|マネージャ名|product|string|-|Device Connect Managerの名前。|
|バージョン|version|string|-|Device Connect Managerのバージョン名。|
|HMAC|hmac|string|右記参照|Device Connect Managerの正当性を示すための署名。アプリケーションが事前にHMAC生成鍵を送信していなかった場合は省略される。|

### 仕様例

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>イベントオブジェクト</td>
    <td colspan="2" text-align="left">playStatus</td>
    <td>object</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>
    <td>メディアID</td>
    <td rowspan="5"></td>
    <td text-align="right">mediaId</td>
    <td>String</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>マイムタイプ</td>
    <td text-align="right">mimeType</td>
    <td>String</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>再生状態</td>
    <td text-align="right">status</td>
    <td>String</td>
    <td>・"play" 再生<br>・"mute" ミュート<br>・"unmute" ミュート解除<br>・"pause" 一時停止<br>・"resume" 一時停止解除</td>
  </tr>
  <tr>
    <td>トラック番号</td>
    <td text-align="right">trackNo</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>トラック内の再生位置</td>
    <td text-align="right">pos</td>
    <td>number</td>
    <td>トラックの再生位置を秒単位で返す。</td>
  </tr>
</table>

### JSON例
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "playStatus":{
        "mediaId":"mid001",
        "mimeType":"audio/mp3",
        "status":"play",
        "trackNo":5,
        "pos":80
    }
}

```


## エラーレスポンス
### 概要
ProfileのAPI仕様書において、リクエストに対するレスポンスは result が 0以外 のとき、以下の項目を含む。

### レスポンスの共通パラメータ
|論理名|物理名|データ型|説明|
|:--|:--|:--|:--|
|エラーコード|errorCode|int|エラー番号|
|エラーメッセージ|errorMessage|NSString*|エラー内容|

### エラー一覧
|エラーコード|エラー内容|
|:--|:--|
|1|原因不明のエラー|
|2|未サポートプロファイルエラー|
|3|未サポートアクション(HTTPメソッド)エラー|
|4|未サポートアトリビュートエラー|
|5|デバイスID未設定エラー|
|6|デバイス発見失敗エラー|
|7|タイムアウトエラー|
|8|未知のインターフェースへのアクセスエラー|
|9|バッテリー低下による操作不能エラー|
|10|不正なリクエストパラメータエラー|
|11|認証エラー|
|12|アクセストークン有効期限切れエラー|
|13|アクセストークン未設定エラー|
|14|スコープ外へのアクセスエラー|
|15|認証時にクライアントIDを発見できなかったエラー|
|16|デバイス状態異常エラー|
|17|サーバー状態異常エラー|

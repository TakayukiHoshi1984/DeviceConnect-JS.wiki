## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Authorization Create Client API](#authorization_create_client)      |クライアントを作成する。|
|[Authorization Create Access Token API](#authorization_access_token)|アクセストークンを作成する。|

## 機能概要
Local OAuthのクライアントを操作する機能を提供するAPI。

## 参考API
OMA Generic Open Terminal API ver 1.0

##  <a name="authorization_create_client">Authorization Create Client API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Client API|2.0.0|同期I/F|

### 概要
Device Connect ManagerにLocal OAuthを行うためのクライアントの作成要求を行う。<br>
同じオリジンから送信された場合には、以前のクライアントを削除して新たにクライアントを作成する。<br>
それに伴い、クライアントに紐づいていたアクセストークンもすべて破棄される。<br>


### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/authorization/grant|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|クライアントID|clientId|string|-|クライアントを識別するためのID.|

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/authorization/grant
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "clientId": "d94da8f1-3826-4ed5-a729-2d9499e842c9"
}
```

##  <a name="authorization_access_token">Authorization Create Access Token API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Access Token API|2.0.0|同期I/F|

### 概要
DeviceConnectManagerにLocal OAuthを行うためのアクセストークンの作成要求を行う。<br>
各プロファイルにアクセスするためには、このAPIで作成したアクセストークンが必要になる。<br>
また、アクセストークンには有効期限が存在するので、有効期限が切れた場合には再度アクセストークンを作成し直す必要がある。


### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/authorization/accesstoken|




|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|クライアントID|clientId|string|-|Authorization Create Client APIで取得したclientIdを使用する。|
|スコープ|scope|string|-|使用するプロファイルの一覧をカンマ区切りで定義する。例)"file,notification,vibration"|
|アプリケーション名|applicationName|string|-|承認確認画面に表示するアプリケーション名を指定する。<br>例:「Twitterイベントプラグイン」と指定した場合は、「TwitterイベントプラグインがdConnectにアクセスする許可をしますか？」と確認メッセージが表示される。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|


<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="left">result</td>
    <td>number</td>
    <td>0: 正常応答<br>0以外: 異常応答</td>
  </tr>
  <tr>
    <td>アクセストークン</td>
    <td colspan="2" text-align="left">accessToken</td>
    <td>string</td>
    <td>アクセストークン。<br>各プロファイルにアクセスする場合に必要になる。</td>
  </tr>
  <tr>
    <td>スコープ配列</td>
    <td colspan="2" text-align="left">scopes</td>
    <td>array</td>
    <td>スコープの有効期限一覧を格納する配列</td>
  </tr>
  <tr>
    <td>スコープ</td>
    <td rowspan="2"></td>
    <td text-align="right">scope</td>
    <td>string</td>
    <td>スコープのプロファイル名。</td>
  </tr>
  <tr>
    <td>スコープの有効期限</td>
    <td text-align="right">expirePeriod</td>
    <td>number</td>
    <td>アクセストークンの有効期限。スコープ毎に設定されている。
アクセストークンが作成されてから使用できる間の時間(秒)を返す。
この時間を過ぎるとアクセストークンが使用できなくなる。</td>
  </tr>
  <tr>
    <td>失効日時</td>
    <td colspan="2" text-align="left">expire</td>
    <td>number</td>
    <td>スコープ毎のアクセストークンの失効時刻のうち、直近の時刻(UNIX時間)。</td>
  </tr>

</table>

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/authorization/accesstoken?clientId=d94da8f1-3826-4ed5-a729-2d9499e842c9&scope=file,notification,vibration&applicationName=Twitterイベントプラグイン
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "accessToken": "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "scopes":[
    {
        "scope": "file",
        "expirePeriod": 15552000
    },
    {
        "scope": "creditcard",
        "expirePeriod": 0
    }
    ],
    "expire": xxxxxxxxxx
}
```

## 目次
|API|機能概要|
|:--|:--|
|[System API](#system_api)|スマートフォンのシステム情報を提供するAPI Device Connect ManagerのバージョンやサポートするAPI一覧、インストールされているデバイスプラグイン一覧などのアプリケーション情報を取得する。|
|[Device System Wakeup API](#system_device_wakeup)|デバイスプラグインの機能を有効にする。デバイスプラグインによっては、設定画面が起動してデバイスとの接続を行う。|
|[System Events Unregister API](#system_events_unregister)|指定されたセッションキーに紐づくイベントを一挙に解除する。|
|[System Show Keyword API](#system_keyword)|Device Connect Managerに対し、ユーザーが登録したキーワードの表示要求をする。|

## 機能概要
スマートフォンまたは周辺機器（デバイスプラグイン）のシステム情報を提供するAPI。

## 参考API
なし


## <a name="system_api">System API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System API|2.0.0|同期I/F|

### 概要
スマートフォンのシステム情報を提供するAPI
Device Connect ManagerのバージョンやサポートするAPI一覧、インストールされているデバイスプラグイン一覧などのアプリケーション情報を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/system	|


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
    <td>バージョン</td>
    <td colspan="2" text-align="center">version</td>
    <td>string</td>
    <td>-</td>
    <td>Device Connect Manager バージョンの文字列。</td>
  </tr>
  <tr>
    <td>サポートプロファイルリスト</td>
    <td colspan="2" text-align="center">supports</td>
    <td>string[]</td>
    <td>-</td>
    <td>サポートしているI/Fのプロファイル名一覧を格納する。</td>
  </tr>
  <tr>
    <td>プラグイン一覧</td>
    <td colspan="2" text-align="center">plugins</td>
    <td>object[]</td>
    <td>-</td>
    <td>サポートしているプラグインの一覧を格納する。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="5"></td>
    <td>id</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスプラグインを識別するID。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>name</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスプラグイン名</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>version</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスプラグインのバージョン名</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>supports</td>
    <td>string[]</td>
    <td>-</td>
    <td>デバイスプラグインのサポートするプロファイル名の配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>packageName</td>
    <td>string</td>
    <td>○</td>
    <td>デバイスプラグインのパッケージ名。</td>
  </tr>

</table>

### リクエストサンプル

```
GET  http://localhost:4035/gotapi/system?accessToken=yyyyy
```

### レスポンスサンプル

```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "version":"1.0",
    "supports":[
        "authorization",
        "availability",
        "servicediscovery",
    	"serviceinfomation",
        "system"
    ],
   "plugins": [
       {
           "id": "xxx1.localhost.deviceconnect.org",
           "name": "Exampleデバイスプラグイン",
           "version": "1.0.0",
           "supports": [
               "authorization",
               "battery",
               "servicediscovery",
               "serviceinfomation",
               "system"
           ],
           "packageName": "com.example.deviceplugin"
       },
       {
           "id": "xxx2.localhost.deviceconnect.org",
           "name": "Sampleデバイスプラグイン",
           "version": "1.0.0",
           "supports": [
               "authorization",
               "light",
               "servicediscovery",
               "serviceinfomation",
               "system"
           ],
           "packageName": "com.sample.deviceplugin"
       }
   ]
}
```



## <a name="system_device_wakeup">Device System WakeUp API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Device System WakeUp API|2.0.0|同期I/F|

### 概要
デバイスプラグインの機能を有効にする。
デバイスプラグインによっては、設定画面が起動してデバイスとの接続を行う。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/system/device/wakeup|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|プラグインID|pluginId|string|-|取得対象デバイスプラグイン|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/system/device/wakeup					```
```

|PUTデータ|
|:--|
|pluginId=xxxxx.localhost.deviceconnect.org&accessToken=yyyy|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="system_events_unregister">System Events Unregister API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System Event Unregister API|2.0.0|同期I/F|

### 概要
指定されたセッションキーに紐づくイベントを一挙に解除する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/system/events|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|セッションID|sessionKey|string|-|イベントセッションID|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル

```
DELETE  http://localhost:4035/gotapi/system/events?sessionKey=xxx&accessToken=xxxxx
```

### レスポンスサンプル

```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="system_keyword">System Show Keyword API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System Show Keyword API|2.0.0|同期I/F|

### 概要
Device Connect Managerに対し、ユーザーが登録したキーワードの表示要求をする。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/system/keyword|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル

```
PUT  http://localhost:4035/gotapi/system/keyword
```

### レスポンスサンプル

```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

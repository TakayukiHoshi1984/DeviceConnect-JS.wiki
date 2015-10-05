## 目次
|API|機能概要|
|:--|:--|
|[Illuminance API](#illuminance)|スマートデバイスが計測した照度を取得する。|

## 機能概要
スマートデバイスが計測した照度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="illuminance">Illuminance API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Illuminance API|2.0.0|同期I/F|

### 概要
スマートデバイスの照度を取得する機能を提供する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/illuminance|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|照度|illuminance|number|-|照度センサーが検知した照度を通知する。単位はルクス(lx)。|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/illuminance?servieId=localhost.dconnect.com&accessToken=xxxx
```
### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "illuminance":250
}
```

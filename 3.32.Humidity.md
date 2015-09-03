## 目次
|API|機能概要|
|:--|:--|
|[Humidity API](#humidity)|スマートデバイスが計測した湿度を取得する。|

## 機能概要
スマートデバイスが計測した湿度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="humidity">Humidity API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Humidity API|2.0.0|同期I/F|

### 概要
スマートデバイスの湿度を取得する機能を提供する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/humidity|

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
|湿度|humidity|number|-|湿度センサーが検知した湿度を通知する。0.0 ~ 1.0で単位は100%。|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/humidity?servieId=localhost.dconnect.com&accessToken=xxxx
```
### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "humidity":0.6
}
```

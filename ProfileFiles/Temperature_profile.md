## 目次
|API|機能概要|
|:--|:--|
|[Temperature API](#temperature)|スマートデバイスが計測した温度を取得する。|

## 機能概要
スマートデバイスが計測した温度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="temperature">Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度を取得する機能を提供する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/temperature|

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
|温度|tempareture|number|-|温度センサーが検知した室温の温度を通知する。|
|タイプ|type|number|-|摂氏か華氏かのType<br>1:摂氏<br>2:華氏|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/temperature?servieId=localhost.dconnect.com&accessToken=xxxx
```
### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "temperature":25,
    "type":1
}
```
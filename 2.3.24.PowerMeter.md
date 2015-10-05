## 目次
|API|機能概要|
|:--|:--|
|[PowerMeter Get Power State API](#powermeter_get_power_state)|スマートデバイスの電源状態を取得する。|
|[PowerMeter Power On API](#powermeter_power_on)|スマートデバイスの電源を付ける。|
|[PowerMeter Power Off API](#powermeter_power_off)|スマートデバイスの電源を消す。|
|[PowerMeter Get Integrated Power Value API](#powermeter_get_integrated_power_value)|スマートデバイスが計測した積算電力量を取得する。|
|[PowerMeter Get Instantaneous Power Value API](#powermeter_get_instantaneous_power_value)|スマートデバイスが計測した瞬間電力量を取得する。|

## 機能概要
スマートデバイスが計測した電力を取得する機能を提供するAPI。

## 参考API
なし

## <a name="powermeter_get_power_state">PowerMeter Get Power State API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Power State API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/powermeter|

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
|電源状態|powerstate|string|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|


### リクエストサンプル
```
GET http://localhost:4035/gotapi/powermeter&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "powerstate":"ON"
}
```

## <a name="powermeter_power_on">PowerMeter Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/powermeter|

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

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/powermeter
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="powermeter_power_off">PowerMeter Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/powermeter|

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

### リクエストサンプル
```
DELETE  http://localhost:4035/gotapi/powermeter
```

|DELETEデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="powermeter_get_integrated_power_value">PowerMeter Get Integrated Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Integrated Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した積算電力量を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/powermeter/integratedpowervalue|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|取得日付|date|string|○|RFC 3339 例: "2014-01-01T00:00:00+0900"|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|積算電力量|integratedpowervalue|array|-|サイズが24のnumberの配列。各値は積算電力量を表す実数。単位はWh。時間順に格納されているため、最初の要素は24時間前のもの。<br>たとえば2015-08-24T15:14:00+0900と指定すると、<br> 0 : 2015-08-23T15:00 ~ 15:59<br>:<br>23 :2015-08-24T14:00 ~ 14:59<br>各要素の値は上記の各時間帯に対応する。|


### リクエストサンプル
```
GET http://localhost:4035/gotapi/powermeter/integratedpowervalue&serviceId=localhost.deviceconnect.org&accessToken=xxxxx&date=2014-01-01T00:00:00+0900
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "integratedpowervalue":[0,5,10,0,0,1,5,4,3,4,2,4,0,5,10,0,0,1,5,4,3,4,2,4]
}
```

## <a name="powermeter_get_instantaneous_power_value">PowerMeter Get Instantaneous Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Instantaneous Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した瞬間電力量を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/powermeter/instantaneouspowervalue|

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
|瞬間電力量|instantaneouspowervalue|number|-|瞬間電力量を表す実装。単位は1W。|


### リクエストサンプル
```
GET http://localhost:4035/gotapi/powermeter/instantaneouspowervalue&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "instantaneouspowervalue":60
}
```

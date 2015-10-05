## 目次
|API|機能概要|
|:--|:--|
|[WIFI Connect API](#connect_wifi_get)|スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。|
|[WIFI Connect API](#connect_wifi_put)|スマートデバイスのWIFI機能有効状態を有効に設定する。|
|[WIFI Connect API](#connect_wifi_delete)|スマートデバイスのWIFI機能有効状態を無効に設定する。|
|[WIFI Connect Status Change Event API](#connect_wifi_event)|スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Connect API](#connect_bluetooth_get)|スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。|
|[Bluetooth Connect API](#connect_bluetooth_put)|スマートデバイスのBluetooth機能有効状態を有効に設定する。|
|[Bluetooth Connect API](#connect_bluetooth_delete)|スマートデバイスのBluetooth機能有効状態を無効に設定する。|
|[Bluetooth Connect Status Change Event API](#connect_bluetooth_event)|スマートデバイスのBluetooth機能有効状態(ON/OFF)の変化通知を受領する。Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Discoverable Status API](#connect_bluetooth_discoverable_put)|スマートデバイスのBluetooth検索可能状態を有効に設定する。|
|[Bluetooth Discoverable Status API](#connect_bluetooth_discoverable_delete)|スマートデバイスのBluetooth検索可能状態を無効に設定する。|
|[NFC Connect API](#connect_nfc_get)|スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。|
|[NFC Connect API](#connect_nfc_put)|スマートデバイスのNFC機能有効状態を有効に設定する。|
|[NFC Connect API](#connect_nfc_delete)|スマートデバイスのNFC機能有効状態を無効に設定する。|
|[NFC Connect Status Change Event API](#connect_nfc_event)|スマートデバイスのNFC機能有効状態(ON/OFF)の変化通知を受領する。NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[BLE Connect API](#connect_ble_get)|スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。|
|[BLE Connect API](#connect_ble_put)|スマートデバイスのBLE機能有効状態を有効に設定する。|
|[BLE Connect API](#connect_ble_delete)|スマートデバイスのBLE機能有効状態を無効に設定する。|
|[BLE Connect Status Change Event API](#connect_ble_event)|スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|

## 機能概要
スマートデバイスとのネットワーク接続情報を提供するAPI

## 参考API
無し


## <a name="connect_wifi_get">WIFI Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connect/wifi|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|WIFI機能有効状態|enable|boolean|-|WIFI機能有効状態。<BR>ON : true<BR>OFF : false|


### リクエストサンプル

```
GET http://localhost:4035/gotpai/connect/wifi?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル

```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "enable": true
}
```


## <a name="connect_wifi_put">WIFI Connect API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connect/wifi|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT http://localhost:4035/gotapi/connect/wifi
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
    "result": 0
}
```


## <a name="connect_wifi_delete">WIFI Connect API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connect/wifi|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connect/wifi?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="connect_wifi_event">WIFI Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connect/onwifichange|application/json|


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
    <td colspan="2" text-align="center">connectStatus</td>
    <td>object</td>
    <td>-</td>
    <td>接続状態データ(object)</td>
  </tr>
  <tr>
    <td>WIFI機能有効状態</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>WIFI機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>

### メッセージ
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":  "device1.localhost.deviceconnect.org",
    "api" : "gotapi",
    "profile" : "connect",
    "attribute" : "onwifichange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "connectStatus" : {
        "enable": true
    }
}
```


## <a name="connect_bluetooth_get">BluetoothConnect API GET

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connect/bluetooth|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|Bluetooth機能有効状態|enable|boolean|-|Bluetooth機能有効状態<br>ON: true<br>OFF: false|


### リクエストサンプル
```
GET http://localhost:4035/gotapi/connect/bluetooth?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "enable": true
}
```


## <a name="connect_bluetooth_put">BluetoothConnect API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connect/bluetooth|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT http://localhost:4035/gotapi/connect/bluetooth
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
    "result": 0
}
```


## <a name="connect_bluetooth_delete">BluetoothConnect API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connect/bluetooth|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connect/bluetooth?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="connect_bluetooth_event">Bluetooth Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)	|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connect/onbluetoothchange|application/json|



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
    <td colspan="2" text-align="center">connectStatus</td>
    <td>object</td>
    <td>-</td>
    <td>Bluetooth機能有効状態データ(object)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>Bluetooth機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>



### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":  "device1.localhost.deviceconnect.org",
	"api" : "gotapi",
    "profile" : "connect",
    "attribute" : "onbluetoothchange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "connectStatus" : {
        "enable": true
    }
}
```


## <a name="connect_bluetooth_discoverable_put">Bluetooth Discoverable API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connect/bluetooth/discoverable|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
PUT http://localhost:4035/gotpai/connect/bluetooth/discoverable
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
    "result": 0
}
```


## <a name="connect_bluetooth_discoverable_delete">Bluetooth Discoverable API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connect/bluetooth/discoverable|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|



### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connect/bluetooth/discoverable?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="connect_nfc_get">NFC Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connect/nfc|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|NFC機能有効状態|enable|boolean|-|NFC機能有効状態。<br>ON : true<br>OFF : false|


### リクエストサンプル
```
GET http://localhost:4035/gotpai/connect/nfc?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "enable": true
}
```


## <a name="connect_nfc_put">NFC Connect API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connect/nfc|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
PUT http://localhost:4035/gotapi/connect/nfc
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
    "result": 0
}
```


## <a name="connect_nfc_delete">NFC Connect API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connect/nfc	|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connect/bluetooth/discoverable?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="connect_nfc_event">NFC Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connect/onnfcchange|application/json|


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
    <td colspan="2" text-align="center">connectStatus</td>
    <td>object</td>
    <td>-</td>
    <td>NFC機能有効状態データ(object)</td>
  </tr>
  <tr>
    <td>NFC機能有効状態</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>NFC機能有効状態。<br>ON: true<br>OFF: false</td>
  </tr>
</table>


### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":  "device1.localhost.deviceconnect.org",
	"api" : "gotapi",
    "profile" : "connect",
    "attribute" : "onnfcchange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "connectStatus" : {
        "enable": true
    }
}
```



## <a name="connect_ble_get">BLE Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connect/ble|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|BLE機能有効状態|enable|boolean|-|BLE機能有効状態。<br>ON : true<br>OFF : false|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/connect/ble?serviceId=localhost.deviceconnect.org&accessToken=xxxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "enable": true
}
```


## <a name="connect_ble_put">BLE Connect API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connect/ble|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT http://localhost:4035/gotapi/connect/ble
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
    "result": 0
}
```


## <a name="connect_ble_delete">BLE Connect API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connect/ble	|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connect/ble?deviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="connect_ble_event">BLE Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。
BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connect/onblechange|application/json|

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
    <td colspan="2" text-align="center">connectStatus</td>
    <td>object</td>
    <td>-</td>
    <td>BLE機能有効状態データ(object)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>BLE機能有効状態。<br>ON: true<br>OFF: false</td>
  </tr>
</table>


### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":  "device1.localhost.deviceconnect.org",
	"api" : "gotapi",
    "profile" : "connect",
    "attribute" : "onblechange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "connectStatus" : {
        "enable": true
    }
}
```

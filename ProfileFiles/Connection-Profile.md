## 目次
|API|機能概要|
|:--|:--|
|[WIFI Connection API](#Connection_wifi_get)|スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。|
|[WIFI Connection API](#Connection_wifi_put)|スマートデバイスのWIFI機能有効状態を有効に設定する。|
|[WIFI Connection API](#Connection_wifi_delete)|スマートデバイスのWIFI機能有効状態を無効に設定する。|
|[WIFI Connection Status Change Event API](#Connection_wifi_event)|スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Connection API](#Connection_bluetooth_get)|スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。|
|[Bluetooth Connection API](#Connection_bluetooth_put)|スマートデバイスのBluetooth機能有効状態を有効に設定する。|
|[Bluetooth Connection API](#Connection_bluetooth_delete)|スマートデバイスのBluetooth機能有効状態を無効に設定する。|
|[Bluetooth Connection Status Change Event API](#Connection_bluetooth_event)|スマートデバイスのBluetooth機能有効状態(ON/OFF)の変化通知を受領する。Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_put)|スマートデバイスのBluetooth検索可能状態を有効に設定する。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_delete)|スマートデバイスのBluetooth検索可能状態を無効に設定する。|
|[NFC Connection API](#Connection_nfc_get)|スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。|
|[NFC Connection API](#Connection_nfc_put)|スマートデバイスのNFC機能有効状態を有効に設定する。|
|[NFC Connection API](#Connection_nfc_delete)|スマートデバイスのNFC機能有効状態を無効に設定する。|
|[NFC Connection Status Change Event API](#Connection_nfc_event)|スマートデバイスのNFC機能有効状態(ON/OFF)の変化通知を受領する。NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[BLE Connection API](#Connection_ble_get)|スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。|
|[BLE Connection API](#Connection_ble_put)|スマートデバイスのBLE機能有効状態を有効に設定する。|
|[BLE Connection API](#Connection_ble_delete)|スマートデバイスのBLE機能有効状態を無効に設定する。|
|[BLE Connection Status Change Event API](#Connection_ble_event)|スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|

## 機能概要
スマートデバイスとのネットワーク接続情報を提供するAPI

## 参考API
無し


## <a name="Connection_wifi_get">WIFI Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connection/wifi|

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
GET http://localhost:4035/gotpai/connection/wifi?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル

```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0,
    "enable": true
}
```


## <a name="Connection_wifi_put">WIFI Connection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connection/wifi|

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
PUT http://localhost:4035/gotapi/connection/wifi
```
|PUTデータ|
|:--|
|serviceId=localhost.deviceConnection.org&accessToken=xxxxx|

### レスポンスサンプル

```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_wifi_delete">WIFI Connection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connection/wifi|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connection/wifi?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_wifi_event">WIFI Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connection/onWifiChange|application/json|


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
    <td colspan="2" text-align="center">ConnectionStatus</td>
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
    "product":"Device Connection Manager",
    "version":"x.x",
    "serviceId":  "device1.localhost.deviceConnection.org",
    "api" : "gotapi",
    "profile" : "Connection",
    "attribute" : "onWifiChange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "ConnectionStatus" : {
        "enable": true
    }
}
```


## <a name="Connection_bluetooth_get">BluetoothConnection API GET

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connection/bluetooth|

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
GET http://localhost:4035/gotapi/connection/bluetooth?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0,
    "enable": true
}
```


## <a name="Connection_bluetooth_put">BluetoothConnection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connection/bluetooth|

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
PUT http://localhost:4035/gotapi/connection/bluetooth
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceConnection.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_bluetooth_delete">BluetoothConnection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connection/bluetooth|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/connection/bluetooth?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_bluetooth_event">Bluetooth Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)	|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connection/onBluetoothChange|application/json|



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
    <td colspan="2" text-align="center">ConnectionStatus</td>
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
    "product":"Device Connection Manager",
    "version":"x.x",
    "serviceId":  "device1.localhost.deviceConnection.org",
	"api" : "gotapi",
    "profile" : "Connection",
    "attribute" : "onBluetoothChange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "ConnectionStatus" : {
        "enable": true
    }
}
```


## <a name="Connection_bluetooth_discoverable_put">Bluetooth Discoverable API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connection/bluetooth/discoverable|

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
PUT http://localhost:4035/gotpai/connection/bluetooth/discoverable
```
|PUTデータ|
|:--|
|serviceId=localhost.deviceConnection.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_bluetooth_discoverable_delete">Bluetooth Discoverable API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connection/bluetooth/discoverable|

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
DELETE http://localhost:4035/gotapi/connection/bluetooth/discoverable?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_nfc_get">NFC Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connection/nfc|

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
GET http://localhost:4035/gotpai/connection/nfc?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0,
    "enable": true
}
```


## <a name="Connection_nfc_put">NFC Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connection/nfc|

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
PUT http://localhost:4035/gotapi/connection/nfc
```
|PUTデータ|
|:--|
|serviceId=localhost.deviceConnection.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_nfc_delete">NFC Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connection/nfc	|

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
DELETE http://localhost:4035/gotapi/connection/bluetooth/discoverable?serviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_nfc_event">NFC Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connection/onNfcChange|application/json|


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
    <td colspan="2" text-align="center">ConnectionStatus</td>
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
    "product":"Device Connection Manager",
    "version":"x.x",
    "serviceId":  "device1.localhost.deviceConnection.org",
	"api" : "gotapi",
    "profile" : "Connection",
    "attribute" : "onNfcChange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "ConnectionStatus" : {
        "enable": true
    }
}
```



## <a name="Connection_ble_get">BLE Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/connection/ble|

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
GET http://localhost:4035/gotapi/connection/ble?serviceId=localhost.deviceConnection.org&accessToken=xxxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0,
    "enable": true
}
```


## <a name="Connection_ble_put">BLE Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/connection/ble|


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
PUT http://localhost:4035/gotapi/connection/ble
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceConnection.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_ble_delete">BLE Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/connection/ble	|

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
DELETE http://localhost:4035/gotapi/connection/ble?deviceId=localhost.deviceConnection.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connection Manager",
    "version":"x.x",
    "result": 0
}
```


## <a name="Connection_ble_event">BLE Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。
BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/connection/onBleChange|application/json|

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
    <td colspan="2" text-align="center">ConnectionStatus</td>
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
    "product":"Device Connection Manager",
    "version":"x.x",
    "serviceId":  "device1.localhost.deviceConnection.org",
	"api" : "gotapi",
    "profile" : "Connection",
    "attribute" : "onBleChange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "ConnectionStatus" : {
        "enable": true
    }
}
```

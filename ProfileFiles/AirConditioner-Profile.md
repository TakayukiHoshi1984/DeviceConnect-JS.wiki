
## 目次
|API|機能概要|
|:--|:--|
|[AirConditioner Get Power Status API](#airConditioner_get_power_status)|スマートデバイスの電源状態を取得する。|
|[AirConditioner Power On API](#airConditioner_power_on)|スマートデバイスの電源を付ける。|
|[AirConditioner Power Off API](#airConditioner_power_off)|スマートデバイスの電源を消す。|
|[AirConditioner Get Operation Power Saving API](#airConditioner_get_operation_power_saving)|スマートデバイスの節電動作設定を取得する。|
|[AirConditioner Set Operation Power Saving API](#airConditioner_set_operation_power_saving)|スマートデバイスの節電動作設定を設定する。|
|[AirConditioner Get Operation Mode Setting API](#airConditioner_get_operation_mode_setting)|スマートデバイスの運転モード設定を取得する。|
|[AirConditioner Set Operation Mode Setting API](#airConditioner_set_operation_mode_setting)|スマートデバイスの運転モード設定を設定する。|
|[AirConditioner Get Room Temperature API](#airConditioner_get_room_temperature)|スマートデバイスの室温計測値を取得する。|
|[AirConditioner Get Temperature  API](#airConditioner_get_temperature_)|スマートデバイスの温度設定値を取得する。|
|[AirConditioner Set Temperature  API](#airConditioner_set_temperature_)|スマートデバイスの温度設定値を設定する。|
|[AirConditioner Get Air Flow  API](#airConditioner_get_air_flow_)|スマートデバイスの風量設定値を取得する。|
|[AirConditioner Set Air Flow  API](#airConditioner_set_air_flow_)|スマートデバイスの風量設定値を設定する。|
|[AirConditioner Get ECHONET Lite Property API](#airConditioner_get_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。（必須プロパティのみ）|
|[AirConditioner Set ECHONET Lite Property API](#airConditioner_set_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。（必須プロパティのみ）|

## 機能概要
スマートデバイスが持つエアーコンディショナー機器を操作する機能を提供するAPI。

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="airConditioner_get_power_status">AirConditioner Get Power Status API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Power Status API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner|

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
GET http://localhost:4035/gotapi/airConditioner&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "powerstate":"ON"
}
```

## <a name="airConditioner_power_on">AirConditioner Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner|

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
PUT  http://localhost:4035/gotapi/airConditioner
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_power_off">AirConditioner Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/airConditioner|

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
DELETE  http://localhost:4035/gotapi/airConditioner
```

|DELETEデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_get_operation_power_saving">AirConditioner Get Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/powersaving|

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
|節電動作設定|powersaving|string|-|PowerSaving：節電動作中<br>Normal：通常動作中<br>Unknown：不明|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/powersaving&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
     "result":0,
    "powersaving":"PowerSaving"
}
```

## <a name="airConditioner_set_operation_power_saving">AirConditioner Set Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner/powersaving|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|節電動作設定|powersaving|string|-|PowerSaving：節電動作中<br>Normal：通常動作中|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/airConditioner/powersaving
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx&powersaving=PowerSaving|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_get_operation_mode_setting">AirConditioner Get Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/modesetting|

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
|運転モード設定|modesetting|string|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/modesetting&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "modesetting":"PowerSaving"
}
```

## <a name="airConditioner_set_operation_mode_setting">AirConditioner Set Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を設定する

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner/modesetting|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|運転モード設定|modesetting|string|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/airConditioner/modesetting
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx&modesetting=Automatic|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_get_room_temperature">AirConditioner Get Room Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Room Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの室温計測値を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/roomtemperature|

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
|室内温度計測値|roomtemperature|number|-|-127〜125 (℃)|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/roomtemperature&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
     "result":0,
    "roomtemperature":24
}
```

## <a name="airConditioner_get_temperature_">AirConditioner Get Temperature  API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Temperature  API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/temperature|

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
|温度設定値|temperature|number|-|0〜50 (℃)|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/temperature&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
	"result":0,
    "temperature":24
}
```

## <a name="airConditioner_set_temperature_">AirConditioner Set Temperature  API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Temperature  API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner/temperature|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|温度設定値|temperature|number|-|0〜50 (℃)|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

## リクエストサンプル
```
PUT  http://localhost:4035/gotapi/airConditioner/temperature
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx&temperature=24|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_get_air_flow_">AirConditioner Get Air Flow  API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Air Flow  API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/airflow|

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
|風量設定値|airflow|number|-|0.0〜1.0|
|風量自動モード設定|airflowauto|boolean|-|“true” : 自動モード有効<br>“false” : 自動モード無効|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/airflow&serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "airflow":0.2,
    "airflowauto":true
}
```

## <a name="airConditioner_set_air_flow_">AirConditioner Set Air Flow  API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Air Flow  API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner/airflow|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|風量設定値|airflow|number|○(注1)|0.0〜1.0|
|風量自動モード設定|airflowauto|boolean|○(注2)|“true” : 自動モード有効<br>“false” : 自動モード無効|
※(注1) 風量自動モード設定を"true"設定した時のみ省略可。<br>
※(注2) 省略時及びfalse設定時は、「風量設定値」が反映される。

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/airConditioner/airflow
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx&airflow=0.2&airflowauto=true|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="airConditioner_get_echonet_lite_property">AirConditioner Get ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get ECHONET Lite  Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/airConditioner/enlproperty|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|取得プロパティのEPC|epc|string|-|取得するプロパティのEPCをカンマ区切りで列挙。10進または16進(0xXX)の値|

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
    <td>プロパティ</td>
    <td colspan="2" text-align="center">properties</td>
    <td>array</td>
    <td>-</td>
    <td>プロパティを格納する配列</td>
  </tr>
  <tr>
    <td>EPC</td>
    <td rowspan=2></td>
    <td >epc</td>
    <td>string</td>
    <td>-</td>
    <td>EPC</td>
  </tr>
  <tr>
    <td>設定値</td>
    <td >value</td>
    <td>string</td>
    <td>-</td>
    <td>設定内容</td>
  </tr>
</table>


### リクエストサンプル
```
GET http://localhost:4035/gotapi/airConditioner/enlproperty&serviceId=localhost.deviceconnect.org&accessToken=xxxxx&epc=128,129
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "properties":[
        {
           “epc”:"128",
            "value":"48"
        },
        {
           “epc”:"129",
            "value":"0"
        }
     ]
}
```

## <a name="airConditioner_set_echonet_lite_property">AirConditioner Set ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set ECHONET Lite Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/airConditioner/enlproperty|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|EPC|epc|string|-|EPC|
|設定値|value|string|-|設定内容|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/airConditioner/enlproperty
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&accessToken=xxxxx&epc=128&value=49|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

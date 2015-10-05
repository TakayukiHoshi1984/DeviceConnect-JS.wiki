## 目次
|API|機能概要|
|:--|:--|
|[Health HeartRate API](#health_heartrate)|デバイスの心拍数計測イベントを通知する。|


## 機能概要
デバイスのHealth関連のイベントを通知するための機能。

## 参考API
[https://www.bluetooth.org/en-us/specification/assigned-numbers/health-device-profile](https://www.bluetooth.org/en-us/specification/assigned-numbers/health-device-profile)


## <a name="health_heartrate">Health HeartRate API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Health HeartRate API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスの心拍数計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/health/heartrate|application/json|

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
    <td>心拍数</td>
    <td colspan="2" text-align="center">heartRate</td>
    <td>number</td>
    <td>-</td>
    <td>心拍数</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId": “device1.localhost.deviceconnect.org",
    “api”: “gotapi”,
    "profile" : “health”,
    "attribute" : "heartrate",
    "heartRate" : 90.1
}
```

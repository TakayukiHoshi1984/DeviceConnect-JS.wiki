## 目次
|API|機能概要|
|:--|:--|
|[Magnetometer Event API](#magnetometer)|磁力センサー値を通知する。|
|[Dice Event API](#dice)|ダイスの目を通知する。|

## 機能概要
 Dice+が搭載しているいくつかのセンサー検知を通知するAPI。

## 参考API
なし

## <a name="magnetometer"> Magnetometer Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Magnetometer Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
磁力センサー値を通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/dice/magnetometer/onmagnetometer|application/json|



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
    <td colspan="2" text-align="center">magnetometer</td>
    <td>object</td>
    <td>-</td>
    <td>磁力センサーオブジェクト</td>
  </tr>
  <tr>
    <td>マイクロテスラのX軸の値</td>
    <td rowspan=5></td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>マイクロテスラのX軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
    <td>マイクロテスラのY軸の値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>マイクロテスラのY軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
    <td>マイクロテスラのZ軸の値</td>
    <td >z</td>
    <td>number</td>
    <td>-</td>
    <td>マイクロテスラのZ軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
    <td>フィルタタイプ</td>
    <td >filter</td>
    <td>number</td>
    <td>-</td>
    <td>この磁力計の読み出しのためのフィルタタイプ<br>1:RawFilter<br>2:LowPassFilter</td>
  </tr>
  <tr>
    <td>インターバル</td>
    <td >interval</td>
    <td>number</td>
    <td>-</td>
    <td>計測のインターバル<br>(単位: ミリ秒)</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":"localhost.deviceconnect.org",
    "api" : "gotapi",
    "profile":"dice",
    "interface":"magnetometer",
    "attribute":"onmagnetometer",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "magnetometer" : {		"x": 1.402,
		"y": 1.033,
	   "z" : 0.5,	   "filter":2,	   "interval":500
	 }
}
```


## <a name="dice">Dice Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Dice Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
ダイスの目を通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/dice/onlocator|application/json|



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
    <td colspan="2" text-align="center">dice</td>
    <td>object</td>
    <td>-</td>
    <td>ダイスオブジェクト</td>
  </tr>
  <tr>
    <td>ダイスの目</td>
    <td rowspan=1></td>
    <td >pip</td>
    <td>number</td>
    <td>-</td>
    <td>ダイスの目</td>
  </tr>

</table>


### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":"localhost.deviceconnect.org",
    "api" : "gotapi",
    "profile":"dice",
    "attribute":"ondice",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "dice":{
        "pip":1
    }
}
```

## 目次
|API|機能概要|
|:--|:--|
|[Key Down Event API](#key_down)|デバイスのキーが押されたことを通知する。|
|[Key Up Event API](#key_up)|デバイスのキーが離されたことを通知する。|

## 機能概要
デバイスのキーイベントが操作されたことを通知する機能。

## 参考API
なし


## <a name="key_down">Key Down Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Key Down Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのキーが押されたことを通知する。
### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/keyevent/ondown|application/json|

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
    <td colspan="2" text-align="center">keyevent</td>
    <td>object</td>
    <td>-</td>
    <td>KeyEvent(object)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td>id</td>
    <td>number</td>
    <td>-</td>
    <td>押されたKeyのID。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >config</td>
    <td>string</td>
    <td>○</td>
    <td>押されたKeyのConfig</td>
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
    "profile" : “keyevent”,
    "attribute" : "ondown",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "keyevent" : {
        “id":525,
        "config":"play"
     }
}
```

## <a name="key_up">Key Up Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Key Up Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのキーが話されたことを通知する。
### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/keyevent/onup|application/json|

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
    <td colspan="2" text-align="center">keyevent</td>
    <td>object</td>
    <td>-</td>
    <td>KeyEvent(object)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>押されたKeyのID。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >config</td>
    <td>string</td>
    <td>○</td>
    <td>押されたKeyのConfig</td>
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
    "profile" : “keyevent”,
    "attribute" : "onup",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "keyevent" : {
        “id":525,
        "config":"play"
     }
}
```
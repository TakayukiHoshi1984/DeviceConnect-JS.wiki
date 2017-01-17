## 目次
|API|機能概要|
|:--|:--|
|[Stress Estimation API](#stressEstimation)|デバイスのストレス推定計測イベントを通知する。|


## 機能概要
デバイスのストレス推定のイベントを通知するための機能。

## 参考API
### HitoeSDK
https://dev.smt.docomo.ne.jp/?p=docs.api.page&api_name=iot_control&p_name=sdk#tag01

## <a name="stressEstimation">Stress Estimation API</a>
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Stress Estimation API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのストレス推定計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/stressEstimation/onStressEstimation|application/json|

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

    <td>StressEstimationオブジェクト</td>
    <td colspan="2" text-align="center">stress</td>
    <td>object</td>
    <td>-</td>
    <td>検出値、検出したデバイスの情報を取得する。</td>
  </tr>
  <tr>

    <td>LFHF値</td>
    <td rowspan="50"></td>
    <td >lfhf</td>
    <td>number</td>
    <td>-</td>
    <td>ターゲットデバイスによって測定されたLFHF値</td>
  </tr>
    <tr>

    <td>ストレス推定のタイムスタンプ</td>
    <td >timeStamp</td>
    <td>number</td>
    <td>-</td>
    <td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td>
  </tr>
  <tr>

    <td>ストレス推定のタイムスタンプ文字列</td>
    <td >timeStampString</td>
    <td>string</td>
    <td>-</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>

</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "serviceId": “device1.localhost.deviceconnect.org",
    “api”: “gotapi”,
    "profile" : “stressEstimation”,
    "attribute" : "onStressEstimation",
         “stress”: {
             “lfhf”:0.82,
              “timeStamp”:1431856940275,
              “timeStampString”: "20150517100220.000-0000" 
        }
}
```

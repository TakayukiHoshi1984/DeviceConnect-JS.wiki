## 目次
|API|機能概要|
|:--|:--|
|[Touch API](#touch)|デバイスでタッチ(touchstart,touchendされた後)されたことを通知する。|
|[Touch Start API](#touch_start)|デバイスでタッチが開始されたことを通知する。|
|[Touch End API](#touch_end)|デバイスでタッチが終了されたことを通知する。|
|[Double Tap API](#double_tap)|デバイスでダブルタップされていることを通知する。|
|[Touch Move API](#touch_move)|デバイスでタッチされ続けていることを通知する。|
|[Touch Cancel API](#touch_cancel)|デバイスでタッチがキャンセルされたことを通知する。|

## 機能概要
スマートデバイス上でのタッチイベントを通知するAPI。

## 参考API
http://www.w3.org/TR/2013/REC-touch-events-20131010/


## <a name="touch">Touch API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたことを通知する。
### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ontouch|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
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
    "profile" : “touch”,
    "attribute" : "ontouch",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "touch" : {
         "touches": [
		 {
			 “id”:0,
			 “x”:4,
			 “y":5
		 },
		 {
			 “id”:1,
			 “x":54,
			 “y":55
		 },
 	]
    }
}
```


## <a name="touch_start">Touch Start API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Start API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチが開始されたことを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ontouchstart|application/json|


### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy", "serviceId": “device1.localhost.deviceconnect.org",
    “api”: “gotapi”,
    "profile" : “touch”,
    "attribute" : "ontouchstart",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "touch" : {
       "touches": [
            {
                “id”:0,
                “x”:4,
                “y":5
            },
           {
                “id”:1,
                “x":54,
                “y":55
            },
       ]
    }
}
```

## <a name="touch_end">Touch End API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch End API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチが終了されたことを通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ontouchend|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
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
    "profile" : “touch”,
    "attribute" : "ontouchend",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "touch" : {
       "touches": [
            {
                “id”:0,
                “x”:4,
                “y":5
            },
            {
               “id”:1,
               “x":54,
               “y":55
            },
       ]
    }
}
```

## <a name="double_tap">Double Tap API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Double Tap API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでダブルタップされたことを通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ondoubletap|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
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
    "profile" : “touch”,
    "attribute" : "ondoubletap",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
   "touch" : {
       "touches": [
           {
               “id”:0,
               “x”:4,
               “y":5
           },
           {
               “id”:1,
               “x":54,
               “y":55
           },
      ]
   }
}
```

## <a name="touch_move">Touch Move API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Move API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチされ続けていることを通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ontouchmove|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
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
   "profile" : “touch”,
   "attribute" : "ontouchmove",
   "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
   "touch" : {
   "touches": [
           {
               “id”:0,
               “x”:4,
               “y":5
           },
           {
               “id”:1,
               “x":54,
               “y":55
           },
      ]
   }
}
```

## <a name="touch_cancel">Touch Cancel API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Cancel API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチがキャンセルされたことを通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/touch/ontouchcancel|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)。</td>
  </tr>
  <tr>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>object[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>number</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >x</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >y</td>
    <td>number</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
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
    "profile" : “touch”,
    "attribute" : "ontouchcancel",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "touch" : {
         "touches": [
            {
                “id”:0,
                “x”:4,
                “y":5
            },
            {
                “id”:1,
                “x":54,
                “y":55
            },
         ]
     }
}
```

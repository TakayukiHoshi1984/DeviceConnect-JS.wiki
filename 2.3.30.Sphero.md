## 目次
|API|機能概要|
|:--|:--|
|[Quaternion Event API](#quaternion)|Spheroの四元数を通知するイベント。|
|[Locator Event API](#locator)|Spheroの位置と速度を通知するイベント。|
|[Collision Event API](#collision)|Spheroの衝突を通知するイベント。|

## 機能概要
 Spheroが搭載しているいくつかのセンサー検知を通知するAPI。

## 参考API
なし

## <a name="quaternion">Quaternion Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Quaternion Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの四元数を通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/sphero/quaternion/onquaternion|application/json|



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
    <td colspan="2" text-align="center">quaternion</td>
    <td>object</td>
    <td>-</td>
    <td>四元数オブジェクト</td>
  </tr>
  <tr>
    <td>q0</td>
    <td rowspan=5></td>
    <td >q0</td>
    <td>number</td>
    <td>-</td>
    <td>i軸</td>
  </tr>
  <tr>
    <td>q1</td>
    <td >q1</td>
    <td>number</td>
    <td>-</td>
    <td>j軸</td>
  </tr>
  <tr>
    <td>q2</td>
    <td >q2</td>
    <td>number</td>
    <td>-</td>
    <td>k軸</td>
  </tr>
  <tr>
    <td>q3</td>
    <td >q3</td>
    <td>number</td>
    <td>-</td>
    <td>s軸</td>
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
    "profile":"sphero",
    "interface":"quaternion",
    "attribute":"onquaternion",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "quaternion":{
        "q0":0.122,
        "q1":0.222,
        "q2":0.44,
        "q3":0.33,
        "interval":500,
    }
}
```


## <a name="locator">Locator Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Locator Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの位置と速度を通知するイベント。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/sphero/locator/onlocator|application/json|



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
    <td colspan="2" text-align="center">locator</td>
    <td>object</td>
    <td>-</td>
    <td>Spheroの位置座標オブジェクト</td>
  </tr>
  <tr>
    <td>位置のx座標</td>
    <td rowspan=4></td>
    <td >positionX</td>
    <td>number</td>
    <td>-</td>
    <td>位置のx座標<br>(単位: cm)</td>
  </tr>
  <tr>
    <td>位置のy座標</td>
    <td >positionY</td>
    <td>number</td>
    <td>-</td>
    <td>位置のy座標<br>(単位:cm)</td>
  </tr>
  <tr>
    <td>速度のx座標</td>
    <td >velocityX</td>
    <td>number</td>
    <td>-</td>
    <td>速度のx座標<br>(単位:cm/s)</td>
  </tr>
  <tr>
    <td>速度のy座標</td>
    <td >velocityY</td>
    <td>number</td>
    <td>-</td>
    <td>速度のy座標<br>(単位:cm/s)</td>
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
    "profile":"sphero",
    "interface":"locator",
    "attribute":"onlocator",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "locator":{
        "positionX":1,
        "positionY":2.5,
        "velocityX":0.44,
        "velocityY":0.33
    }
}
```


## <a name="collision">Collision Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Collision Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの衝突を通知するイベント。


### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/sphero/collision/oncollision|application/json|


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

    <td>イベントオブジェクト</td>
    <td colspan="3" text-align="center">collision</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>

    <td >衝突加速度</td>
    <td rowspan="12"></td>
    <td colspan="2">impactAcceleration</td>
    <td>object</td>
    <td>○</td>
    <td>加速度のオブジェクト</td>
  </tr>
  <tr>

    <td>x軸成分</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>number</td>
    <td>○</td>
    <td>x軸方向への加速度(cm/s2)</td>
  </tr>
  <tr>

    <td>y軸成分</td>
    <td >y</td>
    <td>number</td>
    <td>○</td>
    <td>y軸方向への加速度(cm/s2)</td>
  </tr>
  <tr>

    <td>z軸成分</td>
    <td >z</td>
    <td>number</td>
    <td>○</td>
    <td>￼z軸方向への加速度(cm/s2)</td>
  </tr>

  <tr>

    <td >衝突軸</td>
    <td colspan="2">impactAxis</td>
    <td>object</td>
    <td>○</td>
    <td>￼衝突軸のオブジェクト</td>
  </tr>
  <tr>

    <td>x軸成分</td>
    <td rowspan="2"></td>
    <td >x</td>
    <td>boolean</td>
    <td>○</td>
    <td>￼衝突軸を示すために使用されるx座標</td>
  </tr>
  <tr>

    <td>y軸成分</td>
    <td >y</td>
    <td>boolean</td>
    <td>○</td>
    <td>￼衝突軸を示すために使用されるy座標</td>
  </tr>
  <tr>

    <td >衝突力</td>
    <td colspan="2">impactPower</td>
    <td>object</td>
    <td>○</td>
    <td>￼衝突力値のオブジェクト</td>
  </tr>
  <tr>

    <td>x軸成分</td>
    <td rowspan="2"></td>
    <td >x</td>
    <td>number</td>
    <td>○</td>
    <td>￼衝突力値を有するx座標</td>
  </tr>
    <tr>

    <td >y軸成分</td>
    <td >y</td>
    <td>number</td>
    <td>○</td>
    <td>￼衝突力値を有するy座標</td>
  </tr>

  <tr>

    <td>衝突速度</td>
    <td colspan="2">impactSpeed</td>
    <td>number</td>
    <td>○</td>
    <td>￼￼衝突速度(単位: cm/s)</td>
  </tr>
  <tr>

    <td >タイムスタンプ</td>
    <td colspan="2">impactTimestamp</td>
    <td>number</td>
    <td>○</td>
    <td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td>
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
    "profile" : "sphero",
    "interface" : "collision"
    "attribute" : "oncollision",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
	“collision”: {
		 “impactAcceleration”:{
			“x”:”0.55”,
			“y”:”1.00”,
			“z”:”0”,
		 }
	}

}
```

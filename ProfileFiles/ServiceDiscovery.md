## 目次
|API|機能概要|
|:--|:--|
|[Service Discovery API](#network_service_discovery)|スマートデバイスの検索を行う。|
|[Service Discovery Status Change  Event API](#network_service_discovery_event)|スマートデバイスの接続状態変更通知を受領する。|

## 機能概要
スマートデバイス検索機能を提供するAPI。

## 参考API
http://www.w3.org/TR/2013/WD-discovery-api-20130924/

## 備考
W3Cではスマートデバイス検知の開始、終了毎にイベント関数(onservicefound、onservicelost)を用意しているが、Device Connectではイベント通知を受け取るのにイベント登録を行う必要があるため、一つのAPIとしてまとめる方がより汎用的と考え、"Service Discovery Status Change Event API"を定義する。

## <a name="network_service_discovery">Service Discovery API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Service Discovery API|2.0.0|同期I/F|

### 概要
スマートデバイス検索機能を提供するAPI。
Device Connect Managerに接続されているスマートデバイス一覧を取得する。
取得できる情報には、スマートデバイスへの接続するネットワーク、オンライン状態やデバイス固有のコンフィグ情報が格納されている。




### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/servicediscovery|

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
    <td>デバイス一覧</td>
    <td colspan="2" text-align="center">services</td>
    <td>object[]</td>
    <td>-</td>
    <td>デバイスデータ(object)の配列。</td>
  </tr>
  <tr>
    <td>デバイスID</td>
    <td rowspan="5"></td>
    <td >id</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスを識別するID。</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td >name</td>
    <td>string</td>
    <td>-</td>
    <td>デバイス名。</td>
  </tr>
  <tr>
    <td>デバイスタイプ</td>
    <td >type</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスへの接続するネットワークを示す。<br>WiFi<br>BLE<br>NFC<br>Bluetooth</td>
  </tr>
  <tr>
    <td>ネットワーク接続状態</td>
    <td >online</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスのオンライン状態を示す<br>true: オンライン<br>false: オフライン</td>
  </tr>
  <tr>
    <td>コンフィグ</td>
    <td >config</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/servicediscovery?accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "services":[
        {
            "id":"device1.localhost.deviceconnect.org",
            "name":"SW2",
            "type":"Bluetooth",
            "online":true,
            "config":""
        },
        {
            "id":"device2.localhost.deviceconnect.org",
            "name":"Hue",
            "type":"WiFi",
            "online":false,
            "config":""
        }
    ]
}
```



## <a name="network_service_discovery_event">Service Discovery Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Service Discovery Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Device Connect Managerが接続できる周辺機器と接続を開始または解除したことを、イベントプラグインまたは周辺機器に通知するためのイベントです。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/servicediscovery/onservicechange|application/json|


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
    <td colspan="3" text-align="center">networkService</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(object)</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td rowspan="7"></td>
    <td colspan="2" text-align="center">services</td>
    <td>object[]</td>
    <td>-</td>
    <td>デバイスデータ(object)の配列。</td>
  </tr>
  <tr>
    <td>デバイスID</td>
    <td rowspan="6"></td>
    <td >id</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスを識別するID。</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td >name</td>
    <td>string</td>
    <td>-</td>
    <td>デバイス名。</td>
  </tr>
  <tr>
    <td>デバイスタイプ</td>
    <td >type</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスへの接続するネットワークを示す。<br>WiFi<br>BLE<br>NFC<br>Bluetooth</td>
  </tr>
  <tr>
    <td>接続状態</td>
    <td >state</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスの接続状態を示す<br>true: 接続可能<br>false: 接続不可能</td>
  </tr>
    <tr>
    <td>ネットワーク接続状態</td>
    <td >online</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスのオンライン状態を示す<br>true: オンライン<br>false: オフライン</td>
  </tr>
  <tr>
    <td>コンフィグ</td>
    <td >config</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":"device1.localhost.deviceconnect.org",
    "api" : "gotapi",
    "profile":"servicediscovery",
    "attribute":"onservicechange",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "networkService":{
            "id":"device1.localhost.dconnect.com",
            "name":"SW2",
            "type":"Bluetooth",
            "state":true,
            "online":true,
            "config":""
    }
}
```

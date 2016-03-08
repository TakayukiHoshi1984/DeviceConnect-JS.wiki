## 目次
|API|機能概要|
|:--|:--|
|[MediaStream Recording MediaRecorder API](#mediastream_mediarecorder)|スマートデバイスから使用可能なレコーダーの一覧を取得する。|
|[MediaStream Recording Take Photo API](#mediastream_takephoto)|スマートデバイスに対して写真撮影依頼を送る。|
|[MediaStream Recording Record API](#mediastream_record)|スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。|
|[MediaStream Recording Pause API](#mediastream_pause)|スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。|
|[MediaStream Recording Resume API](#mediastream_resume)|スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。|
|[MediaStream Recording Stop API](#mediastream_stop)|スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。|
|[MediaStream Recording MuteTrack API](#mediastream_mutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。|
|[MediaStream Recording UnmuteTrack API](#mediastream_unmutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。|
|[MediaStream Recording Options API GET](#mediastream_options_get)|スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。|
|[MediaStream Recording Options API PUT](#mediastream_options_put)|スマートデバイスに対して、オプション(マイムタイプ、画像の横幅、画像の縦幅)を設定する。サポートされていないオプションが指定された場合には、エラーのレスポンスを返し、元々設定されていたオプションを維持する。|
|[MediaStream Recording Take a Picture Event API](#mediastream_onphoto_event)|スマートデバイスの写真撮影通知を受信する。|
|[MediaStream Recording Preview API PUT](#mediastream_preview_put)|スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。MotionJPEGとしてデータを取得する。|
|[MediaStream Recording Preview API DELETE](#mediastream_preview_delete)|スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を終了する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。|
|[MediaStream Recording Status Change Event API](#mediastream_change_event)|スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知を受信する。|

## 機能概要
スマートデバイスによる写真撮影、動画録画または音声録音などの操作を行う。

## 参考API
http://www.w3.org/TR/2013/WD-mediastream-recording-20130205/

## 備考
W3Cではスマートデバイスの動画撮影または音声録音の開始、終了、一時停止、再開、ミュート、ミュート解除、エラー発生、警告発生の通知毎にイベント関数(onrecording、onstop、onpause、onresume、onmutetrack、onunmutetrack、onerror、onwarning)を用意しているが、これらの情報は動画撮影または音声録音の状態変化という一つのイベントにまとめる方が汎用的と考え、"MediaStream Recording Status Change Event API"を定義する。


## <a name="mediastream_mediarecorder">MediaStream Recording MediaRecorder API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MediaRecorder API|2.0.0|同期I/F|

### 概要
スマートデバイスから使用可能なレコーダーの一覧を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/mediastream_recording/mediarecorder|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="3" text-align="center">result</td>
    <td>number</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">recorder</td>
    <td>object[]</td>
    <td>-</td>
    <td>カメラデータ(object)の配列</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="16"></td>
    <td colspan="2">id</td>
    <td>string</td>
    <td>-</td>
    <td>カメラを識別するID。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">name</td>
    <td>string</td>
    <td>-</td>
    <td>カメラの名前。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">state</td>
    <td>string</td>
    <td>-</td>
    <td>"inactive": 停止中<br>"recording": レコーディング中<br>"paused": 一時停止中</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">imageWidth</td>
    <td>number</td>
    <td>○</td>
    <td>レコーダーの現在の横幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">imageHeight</td>
    <td>number</td>
    <td>○</td>
    <td>レコーダーの現在の縦幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">previewWidth</td>
    <td>number</td>
    <td>○</td>
    <td>プレビューの現在の横幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">previewHeight</td>
    <td>number</td>
    <td>○</td>
    <td>プレビューの現在の縦幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">previewMaxFrameRate</td>
    <td>number</td>
    <td>○</td>
    <td>現在のプレビューのフレームレートの最大値。単位はfps。録音の場合は
省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">audio</td>
    <td>object</td>
    <td>○</td>
    <td>音声に関する情報。省略可。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="4"></td>
    <td>channels</td>
    <td>number</td>
    <td>-</td>
    <td>音声のチャンネル数。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>sampleRate</td>
    <td>number</td>
    <td>-</td>
    <td>音声のサンプルレート。単位はHz。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>sampleSize</td>
    <td>number</td>
    <td>-</td>
    <td>音声のサンプルサイズ。単位はビット。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>blockSize</td>
    <td>number</td>
    <td>-</td>
    <td>音声のブロックサイズ。単位はバイト。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">mimeType</td>
    <td>string</td>
    <td>-</td>
    <td>レコーダーのエンコードするタイプ。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td colspan="2">config</td>
    <td>string</td>
    <td>-</td>
    <td>カメラに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

### リクエストサンプル

```
GET  http://localhost:4035/gotapi/mediastream_recording/mediarecorder?serviceId=localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "recorders":[
        {
            "id":"camera01",
            "name":"Camera",
            "state":"inactive",
            "imageWidth":480,
            "imageHeight":960,
            "previewWidth":240,
            "previewHeight":480,
            "previewMaxFrameRate":30,
            "mimeType":"image/jpeg",
            "config":""
        },
        {
            "id":"audio",
            "name":"Microphone",
            "state":"recording",
            "audio": {
                "channels":1,
                "sampleRate":44100,
                "sampleSize":8,
                "blockSize":4096
            },
            "mimeType":"audio/wav"
        }
    ]
}
```


## <a name="mediastream_takephoto">MediaStream Recording Take Photo API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take Photo API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して写真撮影依頼を送る。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/mediastream_recording/takephoto|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|URI|uri|string|-|撮影を行った写真のContentProviderのURI|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|

### リクエストサンプル

```
POST http://localhost:4035/gotapi/mediastream_recording/takephoto					
```

|POSTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx|

### レスポンスサンプル

```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "uri":"http://localhost:8080/files?url=content%3a%2f%2fimg%2ftest%2ejpeg",
    "path":"/private_dir/img/test.jpeg"
}
```


## <a name="mediastream_record">MediaStream Recording Record API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Record API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。
MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/mediastream_recording/record	|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。。|
|タイムスライス|timeslice|long|○|動画・音声入力などから得られた1フレームを新たに出力先メディアに書き出すまでの待ち時間。単位はミリ秒。1000/timesliceが出力メディアの固定フレームレート（フレーム/秒）に相当する。省略された場合には、デバイス毎の挙動でフレーム書き出しを行う。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|URI|uri|string|-|撮影、録音を行ったファイルのContentProviderのURI|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|

### リクエストサンプル
```
POST  http://localhost:4035/gotapi/mediastream_recording/record					
```
|POSTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "uri":"http://localhost:4035/files?url=content%3a%2f%2fimg%2ftest%2emp4"
    "path":"/img/test.mp4"
}
```


## <a name="mediastream_pause">MediaStream Recording Pause API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Pause API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/pause|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/mediastream_recording/pause
```

|PUTデータ|
|:--|
|serviceId=localhost.dconnect.com&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```


## <a name="mediastream_resume">MediaStream Recording Resume API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Resume API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/authorization/create_client|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/mediastream_recording/resume
```

|PUTデータ|
|:--|
|serviceId=localhost.dconnect.com&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```


## <a name="mediastream_stop">MediaStream Recording Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/stop|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル

```
PUT  http://localhost:4035/gotapi/mediastream_recording/stop
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="mediastream_mutetrack">MediaStream Recording MuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/mutetrack|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/mediastream_recording/mutetrack
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="mediastream_unmutetrack">MediaStream Recording UnmuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording UnmuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/unmutetrack|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/mediastream_recording/unmutetrack
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```

## <a name="mediastream_options_get">MediaStream Recording Options API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/mediastream_recording/options|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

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
    <td>撮影時の解像度</td>
    <td colspan="2" text-align="center">imageSizes</td>
    <td>object[]</td>
    <td>○</td>
    <td>レコーダーのサポートする画像の解像度の一覧。録音の場合は省略可。プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >width</td>
    <td>number</td>
    <td>-</td>
    <td>画像の横幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >height</td>
    <td>number</td>
    <td>-</td>
    <td>画像の縦幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>プレビュー時の解像度</td>
    <td colspan="2" text-align="center">previewSizes</td>
    <td>object[]</td>
    <td>○</td>
    <td>プレビューで利用可能な解像度の一覧。録音の場合、またはプレビューを
提供しない場合は省略可。プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >width</td>
    <td>number</td>
    <td>-</td>
    <td>画像の横幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >height</td>
    <td>number</td>
    <td>-</td>
    <td>画像の縦幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td colspan="2" text-align="center">mimeType</td>
    <td>string[]</td>
    <td>-</td>
    <td>動画録画・音声録音するときのエンコードするタイプの一覧</td>
  </tr>

</table>

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/mediastream_recording/optinos?serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "imageSizes": [
        {"width":480, "height":240},
        {"width":960, "height":480},
        {"width":1920, "height":960}
    ],
    "previewSizes": [
        {"width":480, "height":240},
        {"width":960, "height":480}
    ],
  　"mimeType": [
        "image/png",
        "video/mp4"
    ]
}
```


## <a name="mediastream_options_put">MediaStream Recroding Options API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを設定する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/options|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|
|撮影時の横幅|imageWidth|number|○|単位はピクセル。previewHeightを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|撮影時の縦幅|imageHeight|number|○|単位はピクセル。previewWidthを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|プレビュー時の横幅|previewWidth|number|○|単位はピクセル。。previewHeightを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|プレビュー時の縦幅|previewHeight|number|○|単位はピクセル。previewWidthを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|プレビュー時の最大フレームレート|previewMaxFrameRate|number|○|単位はfps。範囲は0.0より大きい小数値。|
|MIMEタイプ|mimeType|string|-|動画録画・音声録音するときのエンコードするタイプ。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/mediastream_recording/optinos
```

|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&imageWidth=960&imageHeight=480&previewWidth=480&previewHeight=240&previewMaxFrameRate=15.0&mimeType=image%2Fpng&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0
}
```



## <a name="mediastream_onphoto_event">MediaStream Recording Take a Picture Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take a Picture Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの写真撮影通知を受信する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/mediastream_recording/onphoto|application/json|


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
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>string</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>string</td>
    <td>-</td>
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>string</td>
    <td>-</td>
    <td>onphoto</td>
  </tr>
  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>string</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">photo</td>
    <td>object</td>
    <td>-</td>
    <td>写真データ(object)</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td rowspan=2></td>
    <td >path</td>
    <td>string</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>string</td>
    <td>-</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
</table>

### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "serviceId":"localhost.deviceconnect.org",
	"api" : "gotapi",
    "profile":"mediastream_recording",
    "attribute":"onphoto",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "photo":{
        "path":"/private_dir/img/test.jpeg",
        "mimeType":"image/jpeg"
    }
}
```



## <a name="mediastream_preview_put">MediaStream Recording Preview API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Preview API PUT|2.0.0|同期I/F(イベントI/F)|

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。MotionJPEGでデータを受信する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/mediastream_recording/preview|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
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
    <td>URI</td>
    <td colspan="2" text-align="center">uri</td>
    <td>string</td>
    <td>-</td>
    <td>MotionJPEGのURI</td>
  </tr>
  <tr>
    <td>音声配信情報</td>
    <td colspan="2" text-align="center">audio</td>
    <td>object</td>
    <td>○</td>
    <td>音声配信に関する情報。音声のみの配信をサポートしない場合は省略可。</td>
  </tr>
  <tr>
    <td>音声配信URI</td>
    <td></td>
    <td >uri</td>
    <td>number</td>
    <td>-</td>
    <td>音声配信URI。</td>
  </tr>
</table>


### リクエストサンプル
```
PUT http://localhost:4035/gotapi/mediastream_recording/preview					
```
|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,
    "uri":"http://localhost:9000/xxxxx"
}
```

## <a name="mediastream_preview_delete">MediaStream Recording Preview API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Preview API DELETE|2.0.0|同期I/F(イベントI/F)|

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を終了する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/mediastream_recording/preview|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|ターゲット|target|string|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
DELETE http://localhost:4035/gotapi/mediastream_recording/preview?serviceId=localhost.deviceconnect.org&target=camera01&accessToken=xxxxx					
```


### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "result":0,

}
```
## <a name="mediastream_change_event">MediaStream Recording Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知を受信する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/mediastream_recording/onrecordingchange|application/json|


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
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>string</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>string</td>
    <td>-</td>
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>string</td>
    <td>-</td>
    <td>onrecordingchange</td>
  </tr>


  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>string</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">media</td>
    <td>object</td>
    <td>-</td>
    <td>メディアデータ(object)</td>
  </tr>
  <tr>
    <td>状態</td>
    <td rowspan=4></td>
    <td >status</td>
    <td>string</td>
    <td>-</td>
    <td>状態を識別する文字列。動画撮影、音声録音の状態を表す。<br>"recording" : 開始<br>"stop" : 終了<br>"pause" : 一時停止<br>"resume" : 再開<br>"mutetrack" : ミュート<br>"unmutetrack" : ミュート解除<br>"error" : エラー発生<br>"warning" : 警告発生</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td >path</td>
    <td>string</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>string</td>
    <td>-</td>
    <td>録画・録音が開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>エラーメッセージ</td>
    <td >errorMessage</td>
    <td>string</td>
    <td>-</td>
    <td>エラー、警告内容を伝える文字列。状態が error、warning の時のみ付加される。省略可能。</td>
  </tr>
</table>


### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "serviceId":"localhost.deviceconnect.org",
    "api" : "gotapi",
    "profile":"mediastream_recording",
    "attribute":"onrecordingchange",
    "sessionKey":"0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "media":{
        "status":"recording",
        "path":"/img/test.mp4",
        "mimeType":"video/mp4"
    }
}
```

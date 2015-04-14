
## 目次
|API|機能概要|
|:--|:--|
|[FileDescriptor Open API](#filedescriptor_open)|スマートデバイスのファイルを開くように要求する。ここで使用するメディアIDは、File APIで取得できる。|
|[FileDescriptor Close API](#filedescriptor_close)|スマートデバイスのファイルを閉じるように要求する。|
|[FileDescriptor Read API](#filedescriptor_read)|スマートデバイスのファイルを指定したサイズ分取得する。スマートデバイスのファイルが読み込み完了していない場合には、再度このAPIを呼び出して取得を行う。|
|[FileDescriptor Write API](#filedescriptor_write)|ススマートデバイスのファイルへの書き込みを要求する。|
|[FileDescriptor WatchFile Event API](#filedescriptor_watch)|スマートデバイスのファイルの更新時間が変化したことを通知する。スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。|

## 機能概要
スマートフォンまたは周辺機器から他方のスマートデバイスに対してのファイルディスクリプタ操作機能を提供するAPI。

## 参考API
http://nodejs.org/api/fs.html



## <a name="filedescriptor_open">FileDescriptor Open API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Open API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを開くように要求する。
ここで使用するメディアIDは、File APIで取得できる。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/file_descriptor/open|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|フラグ|flag|string|-|"r"読み込みのみ<br>"rw" 読み込み＆書き込み"|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
GET  http://localhost:4035/gotapi/file_descriptor/open?serviceId=localhost.deviceconnect.org&path=%2Fdir%2Ffile1.txt&flag=r&accessToken=xxxxx					
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="filedescriptor_close">FileDescriptor Close API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Close API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを閉じるように要求する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/file_descriptor/close|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT http://localhost:4035/gotapi/file_descriptor/close
```
|PUTデータ|
|:--|
|serviceId=localhost.deviceconnect.org&path=%2Fdir%2Ffile1.txt&accessToken=xxxxx|


### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="filedescriptor_read">FileDescriptor Read API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Read API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを指定したサイズ分取得する。
スマートデバイスのファイルが読み込み完了していない場合には、再度このAPIを呼び出して取得を行う。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/file_descriptor/read		|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|読み込みサイズ|length|long|-|一度の読み込みで取得する最大サイズ。length > 0|
|読み込み開始位置|position|long|○|読み込みファイルの開始位置を指定する。省略された場合には、現在ファイルが読み込んでいる位置から読み込む。position >= 0"|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|データサイズ|size|number|-|読み込んだデータのサイズ|
|データ|fileData|string|-|読み込んだデータをdata。URI schemeの形式で設定する|
	

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/file_descriptor/read?serviceId=localhost.deviceconnect.org&path=%2Fdir%2ffile1.txt&length=100&position=0&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0,
    "size": 100,
    "fileData": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg=="
}
```


## <a name="filedescriptor_write">FileDescriptor Write API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Write API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルへの書き込みを要求する。	

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/file_descriptor/write|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象スマートデバイス|
|ファイルパス|path|string|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|ファイルのbinary|media|multipart|-|テキスト、画像、動画、音声ファイルなどをmultipartで送ることができる。|
|ファイルオフセット|position|long|○|ファイルの書き込み開始位置を指定する。省略された場合には、現在ファイルが書き込んでいる位置から書き込む。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT http://localhost:4035/gotapi/file_descriptor/write
```
|Multipartボディ|
|:--|
|Content-Type: multipart/form-data; boundary=--BOUNDARY1234567890<br>----BOUNDARY1234567890<br>Content-Disposition: form-data; name="accessToken"<br><br>xxxxx<br>----BOUNDARY1234567890<br>Content-Disposition: form-data; name="serviceId"<br><br>localhost.deviceconnect.org<br>----BOUNDARY1234567890<br>Content-Disposition: form-data; name="path"<br><br>/dir/file1.txt<br>----BOUNDARY1234567890<br>Content-Disposition: form-data; name="media"; filename="some_file.txt"<br>Content-Type: text/plain<br><br>Hello World!<br>----BOUNDARY1234567890--|

boundaryに指定はない。

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result": 0
}
```


## <a name="filedescriptor_watch">FileDescriptor WatchFile Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor WatchFile Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのファイルの更新時間が変化したことを通知する。
スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/file_descriptor/onwatchfile|application/json|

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
    <td colspan="2" text-align="center">file</td>
    <td>object</td>
    <td>-</td>
    <td>ファイルデータ(object)</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td rowspan=3></td>
    <td >path</td>
    <td>string</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >curr</td>
    <td>string</td>
    <td>-</td>
    <td>現在の更新時間（RFC 3339）。<BR>例: "2014-01-01T00:00:00+0900"</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >prev</td>
    <td>string</td>
    <td>-</td>
    <td>以前の更新時間（RFC 3339）。<BR>
   例: "2014-01-01T00:00:00+0900"</td>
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
    "profile" : "file_descriptor",
    "attribute" : "onwatchfile",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "file" : {
        "path": "/dir/file1.txt",
        "curr": "2014-05-02 T10:32:10+0900",
        "prev": "2014-05-01 T10:32:10+0900"
    }
}
```
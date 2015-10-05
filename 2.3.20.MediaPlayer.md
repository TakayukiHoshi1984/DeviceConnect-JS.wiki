## 目次
|API|機能概要|
|:--|:--|
|[Media Player Media API](#media_player_media_put)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）を変更する。メディア再生中にmediaIdを再指定した場合は、新たに指定されたメディアの再生が始まる事とする。|
|[Media Player Media API](#media_player_media_get)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の情報を取得する。|
|[Media Player MediaList API](#media_player_list)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の一覧を取得する。|
|[Media Player Status API](#media_player_status)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態（音声・映像の再生・一時停止・ミュート）を取得する。再生中のメディアが無い場合はエラーを返却する。|
|[Media Player Play API](#media_player_play)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。再生中のメディアが無い場合はエラーを返却する。停止状態以外の状態で呼び出された場合はエラーを返却する。|
|[Media Player Stop API](#media_player_stop)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を停止に変更する。再生中のメディアが無い場合はエラーを返却する。再生中以外の状態で呼び出された場合はエラーを返却する。|
|[Meida Player Pause API](#media_player_pause)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を一時停止に変更する。再生中のメディアが無い場合はエラーを返却する。再生中以外の状態で呼び出された場合はエラーを返却する。|
|[Media Player Resume API](#media_player_resume)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。再生中のメディアが無い場合はエラーを返却する。一時停止以外の状態で呼び出された場合はエラーを返却する。|
|[Media Player Seek API](#media_player_seek_put)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を変更する。再生中のメディアが無い場合はエラーを返却する。|
|[Media Player Seek API](#media_player_seek_get)|スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を取得する。再生中のメディアが無い場合はエラーを返却する。|
|[Media Player Volume API](#media_player_volume_put)|スマートデバイスのメディアプレイヤーの再生音量を変更する。システム全体の音量を変更したい場合はSettingsプロファイルのVolume Settings APIを用いる事。|
|[Media Player Volume API](#media_player_volume_get)|スマートデバイスのメディアプレイヤーの再生音量を取得する。システム全体の音量を取得したい場合はSettingsプロファイルのVolume Settings APIを用いる事。|
|[Media Player Mute API](#media_player_mute_put)|スマートデバイスのメディアプレイヤー再生音量のミュートを有効にする。|
|[Media Player Mute API](#media_player_mute_delete)|スマートデバイスのメディアプレイヤー再生音量のミュートを解除する。|
|[Media Player Mute API](#media_player_mute_get)|スマートデバイスのメディアプレイヤー再生音量のミュート状態を取得する。|
|[Media Player Status Change Event API](#media_player_status_change_event)|スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知を受領する。再生位置の変化はイベント通知対象ではないが、先述のコンテンツ再生状態の変化通知の際、再生位置が併せて通知される。|

## 機能概要
スマートデバイス上のメディアの再生状態の変更要求を通知するAPI。

## 参考API
なし

## <a name="media_player_media_put">Media Player Media API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Media API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）を変更する。
メディア再生中にmediaIdを再指定した場合は、新たに指定されたメディアの再生が始まる事とする。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/media	|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|メディアID|mediaId|string|-|メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|

### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/media_player/media
```
|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&mediaId=12345&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_media_get">Media Player Media API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Media API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の情報を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/media	|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|メディアID|mediaId|string|-|メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。|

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
    <td>マイムタイプ</td>
    <td colspan="2" text-align="center">mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>メディアのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>タイトル名</td>
    <td colspan="2" text-align="center">title</td>
    <td>string</td>
    <td>○</td>
    <td>楽曲名や動画名等。</td>
  </tr>
  <tr>
    <td>タイプ名</td>
    <td colspan="2" text-align="center">type</td>
    <td>string</td>
    <td>○</td>
    <td>タイトルの種別。「Music」（楽曲名）、「Movie」（動画名）など。</td>
  </tr>

  <tr>
    <td>言語</td>
    <td colspan="2" text-align="center">language</td>
    <td>string</td>
    <td>○</td>
    <td>言語。BCP47で定義されている文字列を設定する。(例)「ja」「en-us」</td>
  </tr>
  <tr>
    <td>説明文</td>
    <td colspan="2" text-align="center">description</td>
    <td>string</td>
    <td>○</td>
    <td>内容についての説明。</td>
  </tr>
  <tr>
    <td>画像URI</td>
    <td colspan="2" text-align="center">imageUri</td>
    <td>string</td>
    <td>○</td>
    <td>アルバムカバーや動画サムネイルなどの画像へのURI。</td>
  </tr>
  <tr>
    <td>曲の長さ</td>
    <td colspan="2" text-align="center">duration</td>
    <td>number</td>
    <td>-</td>
    <td>秒単位。</td>
  </tr>
  <tr>
    <td>制作者情報</td>
    <td colspan="2" text-align="center">creators</td>
    <td>object</td>
    <td>○</td>
    <td>製作者情報。</td>
  </tr>
  <tr>
    <td>制作者名</td>
    <td rowspan="2"></td>
    <td >creator</td>
    <td>string</td>
    <td>○</td>
    <td>制作を行った個人や法人の名称（楽曲のアーティスト名、動画の制作監督名、配給会社名など）。</td>
  </tr>
  <tr>
    <td>役割</td>
    <td >role</td>
    <td>string</td>
    <td>○</td>
    <td>制作者の役割。「Artist」アーティスト名。「Lyrics」作詞者名。「Composer」作曲者名。「Film distributer」映画配給会社名。※上記以外の文字列を自由に設定してもよい。※W3Cでは明確な定義が無い。</td>
  </tr>
  <tr>
    <td>キーワード</td>
    <td colspan="2" text-align="center">keywords</td>
    <td>string[]</td>
    <td>○</td>
    <td>内容についての各種キーワードをstring配列で返す。</td>
  </tr>
  <tr>
    <td>ジャンル</td>
    <td colspan="2" text-align="center">genres</td>
    <td>string[]</td>
    <td>○</td>
    <td>ジャンルをstring配列で返す。</td>
  </tr>
</table>

※W3C参考資料には他にも多数のプロパティが定義されているが、ここでは一部を抜粋した。					
    (参考)メディアリソースのプロパティ一覧					
	[http://www.w3.org/TR/2014/REC-mediaont-api-1.0-20140313/#Properties](http://www.w3.org/TR/2014/REC-mediaont-api-1.0-20140313/#Properties)			
※トラックについて					
    (参考1)トラックのイメージ図。					
	[Media Capture and Streams - 4. Stream API - 4.1 Introduction](http://www.w3.org/TR/mediacapture-streams/#introduction)				
    (参考2)W3Cのトラック(MediaStreamTrack)の説明。					
	[Media Capture and Streams - 4. Stream API - 4.3 MediaStreamTrack](http://www.w3.org/TR/mediacapture-streams/#mediastreamtrack)				


### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_player/media?serviceId=xxxxx.localhost.deviceconnect.org&mediaId=12345&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "mimeType":"audio/mpeg",
    "title" : "Artificial Horizon",
    "type" : "Album title",
    "language" : "en-us",
    "description" : "This is description.",
    "imageUri" : "file:///path/to/albumArt.png",
    "duration":192,
    "creators":
    [
      {
        "creator" : "William Shakespeare",
        "role" : "artist"
      }
    ],
    "keywords": [ "keyword1", "keyword2", "keyword3" ],
    "genres": [ "sports", "j-pops", "rock" ]
}
```

## <a name="media_player_list">Media Player Media List API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player MediaList API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の一覧を取得する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/media_list|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|メディアID|mediaId|string|-|メディアを識別するID。メディアIDはFile Profileで取得する。|
|検索条件|query|string|○|例) sound|検索する文字列。部分一致検索を行い、一致対象はレスポンスパラメータのタイトル名（title）、制作者名（creators/creator）。	|
|検索するMIMEタイプ|mimeType|string|○|例) video%2F|検索するメディアの種別（MIMEタイプ）。部分一致検索を行う。|
|検索結果の並び順|order|string|○|例）duration,asc|検索結果の並び順。辞書順ソートの基準にするレスポンスパラメータの物理名と昇順・降順をカンマ区切りで指定する。物理名を最初に指定し、次に昇順はascを、降順はdescを指定する。省略時は、order=title,ascをしたのと同等となる。|
|一覧の開始エントリ位置オフセット|offset|number|○|全検索結果エントリの内、取得する一覧の開始エントリの位置を指定する。省略時は全検索結果の先頭エントリからの取得となり、offset=0と同義。レスポンスパラメータの count と併用して、検索結果のページングを実現する。|
|一覧エントリ数の上限|limit|number|○|取得する一覧のエントリ数の上限。省略もしくは0が指定された場合、全検索結果エントリを返却する。レスポンスパラメータの count と併用して、検索結果のページングを実現する。|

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
    <td>全検索結果の件数</td>
    <td colspan="3" text-align="center">count</td>
    <td>number</td>
    <td>-</td>
    <td>全検索結果の件数。リクエストパラメータの offset および limit と併用して、検索結果のページングを実現する。</td>
  </tr>
  <tr>
    <td>検索にヒットしたメディアの情報</td>
    <td colspan="3" text-align="center">media</td>
    <td>object</td>
    <td>-</td>
    <td></td>
  </tr>
  <tr>
    <td>メディアID</td>
    <td rowspan="13"></td>
    <td colspan="2" text-align="center">mediaId</td>
    <td>string</td>
    <td>-</td>
    <td>メディアを識別するID。</td>
  </tr>
  <tr>
    <td>マイムタイプ</td>
    <td colspan="2" text-align="center">mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>メディアのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>タイトル名</td>
    <td colspan="2" text-align="center">title</td>
    <td>string</td>
    <td>○</td>
    <td>楽曲名や動画名等。</td>
  </tr>
  <tr>
    <td>タイプ名</td>
    <td colspan="2" text-align="center">type</td>
    <td>string</td>
    <td>○</td>
    <td>タイトルの種別。「Music」（楽曲名）、「Movie」（動画名）など。</td>
  </tr>

  <tr>
    <td>言語</td>
    <td colspan="2" text-align="center">language</td>
    <td>string</td>
    <td>○</td>
    <td>言語。BCP47で定義されている文字列を設定する。(例)「ja」「en-us」</td>
  </tr>
  <tr>
    <td>説明文</td>
    <td colspan="2" text-align="center">description</td>
    <td>string</td>
    <td>○</td>
    <td>内容についての説明。</td>
  </tr>
  <tr>
    <td>画像URI</td>
    <td colspan="2" text-align="center">imageUri</td>
    <td>string</td>
    <td>○</td>
    <td>アルバムカバーや動画サムネイルなどの画像へのURI。</td>
  </tr>
  <tr>
    <td>曲の長さ</td>
    <td colspan="2" text-align="center">duration</td>
    <td>number</td>
    <td>-</td>
    <td>秒単位。</td>
  </tr>
  <tr>
    <td>制作者情報</td>
    <td colspan="2" text-align="center">creators</td>
    <td>object</td>
    <td>○</td>
    <td>製作者情報。</td>
  </tr>
  <tr>
    <td>制作者名</td>
    <td rowspan="2"></td>
    <td >creator</td>
    <td>string</td>
    <td>○</td>
    <td>制作を行った個人や法人の名称（楽曲のアーティスト名、動画の制作監督名、配給会社名など）。</td>
  </tr>
  <tr>
    <td>役割</td>
    <td >role</td>
    <td>string</td>
    <td>○</td>
    <td>制作者の役割。「Artist」アーティスト名。「Lyrics」作詞者名。「Composer」作曲者名。「Film distributer」映画配給会社名。※上記以外の文字列を自由に設定してもよい。※W3Cでは明確な定義が無い。</td>
  </tr>
  <tr>
    <td>キーワード</td>
    <td colspan="2" text-align="center">keywords</td>
    <td>string[]</td>
    <td>○</td>
    <td>内容についての各種キーワードをstring配列で返す。</td>
  </tr>
  <tr>
    <td>ジャンル</td>
    <td colspan="2" text-align="center">genres</td>
    <td>string[]</td>
    <td>○</td>
    <td>ジャンルをstring配列で返す。</td>
  </tr>
</table>

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_player/media_llist?serviceId=xxxxx.localhost.deviceconnect.org&mimeType=audio％２Fmp3&limit=10&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "count”:2,
    "media":
    [
      {
        "mimeType":"audio/mpeg",
        "title" : "Artificial Horizon",
        "type" : "Album title",
        "language" : "en-us",
        "description" : "This is description.",
        "imageUri" : "file:///path/to/albumArt_1.png",
        "duration":192,
        "creators":
        [
          {
            "creator" : "William Shakespeare",
            "role" : "artist"
          }
        ],
        "keywords": [ "keyword1", "keyword2", "keyword3" ],
        "genres": [ "sports", "j-pops", "rock" ]
      },
      {
        "mimeType":"audio/mp3",
        "title" : "Natural Vertical",
        "type" : "Album title",
        "language" : "en-us",
        "description" : "This is description.",
        "imageUri" : "file:///path/to/albumArt_2.png”,
        "duration":192,
        "creators":
        [
          {
            "creator" : "Vilhelmina Gunslinger",
            "role" : "artist"
          }
        ],
        "keywords": [ "keyword1", "keyword2", "keyword3" ],
        "genres": [ "sports", "world", "classical" ]
      }
    ]
}
```

## <a name="media_player_status">Media Player Status API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Status API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態（音声・映像の再生・一時停止・ミュート）を取得する。
再生中のメディアが無い場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/play_status|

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
|再生状態|status|string|-|・"play" 再生<br>・"stop" 停止<br>・"pause" 一時停止|



### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_play/play_status?serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "status": "play"
}
```

## <a name="media_player_play">Media Player Play API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Play API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。
再生中のメディアが無い場合はエラーを返却する。
停止状態以外の状態で呼び出された場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/play|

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
PUT  http://localhost:4035/gotapi/media_player/play
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_stop">Media Player Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を停止に変更する。
再生中のメディアが無い場合はエラーを返却する。
再生中以外の状態で呼び出された場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/stop|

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
PUT  http://localhost:4035/gotapi/media_player/stop
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_status_pause">Media Player Pause API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Pause API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を一時停止に変更する。
再生中のメディアが無い場合はエラーを返却する。
再生中以外の状態で呼び出された場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/pause	|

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
PUT  http://localhost:4035/gotapi/media_player/pause
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_resume">Media Player Resume API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Resume API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。
再生中のメディアが無い場合はエラーを返却する。
一時停止以外の状態で呼び出された場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/resume|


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
PUT  http://localhost:4035/gotapi/media_player/resume
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```


## <a name="media_player_seek_put">Media Player Seek API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Seek API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を変更する。
再生中のメディアが無い場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/seek|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|再生位置|pos|number|-|秒単位。最大値はMedia API（GET）やMediaList APIで取得できるパラメータ duration に相当する。<br>範囲(0 ≤ pos ≤ duration)|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/media_player/seek
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_seek_get">Media Player Seek API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Seek API|2.0.0|同期I/F|

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を取得する。
再生中のメディアが無い場合はエラーを返却する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/seek|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|再生位置|pos|number|-|秒単位。最大値はMedia API（GET）やMediaList APIで取得できるパラメータ duration に相当する。<br>範囲(0 ≤ pos ≤ duration)|

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_player/seek?serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "pos": 180
}
```

## <a name="media_player_volume_put">Media Player Volume API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Volume API|2.0.0|同期I/F|

### 概要
スマートデバイスのメディアプレイヤーの再生音量を変更する。
システム全体の音量を変更したい場合はSettingsプロファイルのVolume Settings APIを用いる事。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/volume|


|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|
|設定したいメディア再生音量|volume|number|-|メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= voleme <= 1.0)|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|



### リクエストサンプル
```
PUT  http://localhost:4035/gotapi/media_player/volume
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_volume_get">Media Player Volume API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Volume API|2.0.0|同期I/F|

### 概要
スマートデバイスのメディアプレイヤーの再生音量を取得する。
システム全体の音量を取得したい場合はSettingsプロファイルのVolume Settings APIを用いる事。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/volume|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|設定したいメディア再生音量|volume|number|-|メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= voleme <= 1.0)|

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_player/volume?serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "volume" : 0.7
}
```

## <a name="media_player_mute_put">Media Player Mute API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Mute API|2.0.0|同期I/F|

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュートを有効にする。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|PUT|/gotapi/media_player/mute|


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
PUT  http://localhost:4035/gotapi/media_player/mute
```

|PUTデータ|
|:--|
|serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx|

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_mute_delete">Media Player Mute API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Mute API|2.0.0|同期I/F|

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュートを解除する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|DELETE|/gotapi/media_player/mute|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|


### リクエストサンプル
```
DELETE  http://localhost:4035/gotapi/media_player/mute?serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0
}
```

## <a name="media_player_mute_get">Media Player Mute API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Mute API|2.0.0|同期I/F|

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュートを解除する。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/media_player/mute|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|string|-|取得対象デバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答<br>0以外:異常応答|
|ミュート状態|mute|boolean|-|再生音量のミュート状態を表す。<br>true: ミュート有り<br>false: ミュート無し|

### リクエストサンプル
```
GET  http://localhost:4035/gotapi/media_player/mute?serviceId=xxxxx.localhost.deviceconnect.org&accessToken=xxxxx
```

### レスポンスサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "result":0,
    "mute" : false
}
```

## <a name="media_player_status_change_event">Media Player Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Media Player Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知を受領する。
再生位置の変化はイベント通知対象ではないが、先述のコンテンツ再生状態の変化通知の際、再生位置が併せて通知される。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|onstatuschange|application/json|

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
    <td>media_player</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>string</td>
    <td>-</td>
    <td>onstatuschange</td>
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
    <td colspan="2" text-align="center">mediaPlayer</td>
    <td>object</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>
    <td>状態</td>
    <td rowspan="5"></td>
    <td >status</td>
    <td>string</td>
    <td>-</td>
    <td>メディアプレイヤーの状態。<br>"play" 再生<br>"stop" 再生停止<br>"mute" ミュート<br>"unmute" ミュート解除<br>"pause" 一時停止<br>"resume" 一時停止解除<br>"media" 再生コンテンツ変更<br>"volume" 音量変更<br>"complete" 再生完了</td>
  </tr>
  <tr>
    <td>メディアID</td>
    <td >mediaId</td>
    <td>string</td>
    <td>-</td>
    <td>メディアを識別するID。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>string</td>
    <td>○</td>
    <td>メディアのマイムタイプ。</td>
  </tr>
  <tr>
    <td>再生位置</td>
    <td >pos</td>
    <td>number</td>
    <td>○</td>
    <td>トラックの再生位置を秒単位で返す。</td>
  </tr>
  <tr>
    <td>メディア再生音量</td>
    <td >volume</td>
    <td>number</td>
    <td>○</td>
    <td>メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= volume <= 1.0)</td>
  </tr>
</table>


### メッセージサンプル
```
{
    "product":"Device Connect Manager",
    "version":"x.x",
    "hmac":"yyyyy",
    "serviceId":  "device1.localhost.deviceconnect.org",
	"api" : "gotapi"
    "profile" : "media_player",
    "attribute" : "onstatuschange",
    "sessionKey" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
    "mediaPlayer" : {
        "status": "play",
        "mediaId": "mediafile1",
        "mimeType":"audio/mpeg",
        "pos": 0,
        "volume":0.7
    }
}
```

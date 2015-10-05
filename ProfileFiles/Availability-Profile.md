## 目次
|API|機能概要|
|:--|:--|
|[Availability API](#availability)|Device Connect Managerが起動しているかどうかを確認する。|

## 機能概要
ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する機能を提供する。

## 参考API
Generic Open Terminal API ver 1.0 Availability API

## <a name="availability">Availability API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Availability API|2.0.0|同期I/F|

### 概要
<p>ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する。</p>
<p>
レスポンスが返ってきた場合、Device Connect Managerは起動している。
レスポンスのタイムアウトが発生した場合、その時点ではDevice Connect Managerは起動していないものと見なす。
</p>
<p>
本APIはDevice Connect Manager自身によって実装される。デバイスプラグインが本APIを実装する必要はない。
</p>

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|GET|/gotapi/availability|

### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|number|-|0:正常応答|

### リクエストサンプル
```
GET http://localhost:4035/gotapi/availability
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
## 用語
|用語|説明|
|:--|:--|
|d-Connect|Device Connectの略称。|
|Device Connectシステム|スマートフォン、周辺機器をP2P通信(例:Bluetooth, WiFi, NFC)で接続し、対向機の機器種別を意識せずシームレスに操作する機能を提供するアーキテクチャ。|
|Device Connect API|スマートフォン、周辺機器の機器種別を意識することなく、同一I/Fでスマートフォン、周辺機器を制御する機能を提供するAPI。Device Connect RESTful API、Device Connect Android Intent API、Device Connect iOS Message APIが実装としてあるが、それぞれ互換性がある。|
|Device Connect RESTful API|RESTfulで定義されたDevice Connect API|
|Device Connect Android Intent API|Andorid Intent で定義されたDevice Connect API|
|Device Connect iOS Message API|iOS DConnectMessage で定義されたDevice Connect API|
|Device Connect Manager|Device ConnectシステムをAndroid・iOSなどのスマートフォン上で実現するアプリケーション。周辺機器の間に存在し、機器種別を意識する必要のないAPIをUIアプリ、周辺機器に提供する。|
|デバイスプラグイン|Device Connect Managerと連携してデバイスを操作、および、イベントを送信するアプリケーション。スマートフォン内で周辺機器毎のAndroidではアプリケーションとして構成され、iOSでは、frameworkとして構成される。|
|デバイス|Device Connect ManagerとP2P接続する機器。(例:スマートウォッチ、NFC歩数計、Bluetooth体重計など)|
|周辺機器|デバイスと同義。|
|Device Connectメッセージ	Device|Connect Manager、デバイスプラグイン間で相互に送受信するパッケージされたデータ。メッセージは送信先デバイス、データ種別、データ本体を含み、一方から他方へ送信することを目的として定義される。リクエストメッセージ、レスポンスメッセージ、イベントメッセージが存在し、Android場合にはIntent、iOSの場合にはDConnectMessageとして実装される。|
|イベント|デバイスプラグインから非同期で通知されるメッセージ。例えば、ネットワーク検知情報、センサーイベント情報、楽曲再生状態変更(再生/一時停止/再開/停止)情報などの通知情報を指す。|
|サービスID|デバイスごとに割り振られるID。|
|プラグインID|デバイスプラグインごとに割り振られるID。|
|Local OAuth|OAuthを参考に、ローカルだけでユーザ認可を行う認可システム。|
|標準プロファイル|Device Connect APIにおける機能別に定義されたAPI群。servicediscovery、system、vibrationなど。|
|独自拡張プロファイル|Device Connect APIで定義していないプロファイルのこと。デバイス毎に固有な機能を提供する。|
|UIアプリ|Device Connect APIを使用するアプリケーションの総称。|

## 目次

1. [[AirConditioner]]
1. [[Authorization]]
1. [[Availability]]
1. [[Battery]]
1. [[Camera]]
1. [[Canvas]]
1. [[Connect]]
1. [[DeviceOrientation]]
1. [[Dice]]
1. [[DriveController]]
1. [[Event]]
1. [[File]]
1. [[FileDescriptor]]
1. [[Health]]
1. [[HumanDetect]]
1. [[Humidity]]
1. [[Illuminance]]
1. [[KeyEvent]]
1. [[Light]]
1. [[MediaPlayer]]
1. [[MediaStreamRecording]]
1. [[Notification]]
1. [[Phone]]
1. [[PowerMeter]]
1. [[Proximity]]
1. [[RemoteController]]
1. [[ServiceDiscovery]]
1. [[ServiceInformation]]
1. [[Settings]]
1. [[Sphero]]
1. [[System]]
1. [[Temperature]]
1. [[Touch]]
1. [[TV]]
1. [[Vibration]]

## Profile説明一覧

|プロファイル|機能概要|提供機能例|
|:--|:--|:--|
|AirConditioner|エアーコンディショナー機器の操作機能を提供するprofile|・運転モードを取得/設定<br>・温度設定値の取得/設定|
|Authorization|Local OAuthのクライアント操作機能を提供するProfile|・クライアント/アクセストークンの作成|
|Availability|ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する機能を提供するAPI|・起動しているかを確認|
|Battery|バッテリー情報取得機能を提供するProfile|・バッテリー残量の取得<br>・充電ケーブルの接続/接続解除イベント通知|
|Camera|ズーム操作機能を提供するProfile|・現在の倍率の取得<br>・レンズのズームイン・アウト|
|Canvas|画像の描画・削除機能を提供するProfile|・画像を描画<br>・描画した画像の削除|
|Connect|ネットワーク接続情報を提供するProfile|・Wi-Fi/Bluetooth/NFC機能を有効にする|
|DeviceOrientation|センサー情報取得機能を提供するProfile|・加速度センサーやジャイロセンサーの値を取得|
|Dice|Dice+が搭載するセンサー情報取得機能を提供するProfile|・磁力センサー値を通知<br>・ダイスの目を通知|
|DriveController|駆動指示機能を提供するProfile|・指定した方向に移動させる<br>・停止させる<br>・指定した向きに回転させる|
|Event|各ProfileのイベントAPIを取り扱う抽象Profile|・イベントAPIを登録する<br>・イベントAPIを解除する|
|File|ファイル操作機能を提供するProfile|・ファイルの送信/受信<br>・ディレクトリの作成/削除|
|FileDescriptor|ファイルディスクリプタ操作機能を提供するProfile|・ファイルを開く/閉じる<br>ファイルの書き込み/読み込み|
|Health|Health関連のイベント通知機能を提供するProfile|・心拍数計測イベントを通知|
|HumanDetect|画像による人体検出機能を提供するProfile|・人体/手/顔の検出|
|Humidity|湿度を取得する機能を提供するProfile|・湿度を取得|
|Illuminance|照度を取得する機能を提供するProfile|・照度を取得|
|KeyEvent|キーイベント操作通知機能を提供するProfile|・キーが押されたことを通知<br>・キーが離されたことを通知|
|Light|ライト機能を提供するProfile|・ライトの点灯/消灯|
|MediaPlayer|メディアの再生状態の変更機能を提供するProfile|・メディアの再生/停止<br>・再生位置や音量の変更|
|MediaStreamRecording|写真撮影、動画録画、音声録音の操作機能を提供するProfile|・写真を撮影<br>・動画を撮影<br>・音声を録音|
|Notification|ノーティフィケーションの操作機能を提供するProfile|・ノーティフィケーションの表示/消去|
|Phone|通話および操作機能を提供するProfile|・電話発信<br>設定変更(サイレント/マナー等)|
|PowerMeter|電力量を取得する機能を提供するProfile|・瞬間/積算電力量を取得|
|Proximity|近接センサー情報取得機能を提供するProfile|・物の検知の通知<br>・人の検知の通知|
|RemoteController|赤外線などの信号の送受信機能を提供するProfile|・赤外線信号等の取得<br>・赤外線信号などの送信|
|ServiceDiscovery|デバイス検索機能を提供するProfile|・デバイスの検索<br>・デバイスの接続状態変更通知|
|ServiceInformation|デバイスの情報を提供するProfile|・デバイスのサポートするProfileの一覧を取得<br>・ネットワークへの接続状態を取得|
|Settings|各種設定状態の取得および設定機能を提供するProfile|・音量の取得/設定<br>・日時の取得/設定|
|Sphero|Spheroが搭載しているセンサー検知を通知するProfile|・四元数を通知<br>・位置と速度を通知<br>・衝突を通知|
|System|デバイスのシステム情報取得機能を提供するProfile|・Managerのバージョンやプラグインの一覧を取得|
|Temperature|温度を取得する機能を提供するProfile|・温度を取得|
|Touch|タッチイベントを通知する機能を提供するProfile|・タッチを通知|
|TV|TV機器を操作する機能を提供するProfile|・チャンネルの変更<br>・ミュートのオン/オフ|
|Vibration|バイブレーション操作機能を提供するProfile|・バイブ鳴動依頼を送る|

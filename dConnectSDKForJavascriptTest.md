## 目次
* [1. dConnectSDKForJavascriptTestテストの準備](#section1)
  * [1.1 Javascriptの修正](#section1.1)
      * [1.1.1 共通部分](#section1.1.1)
      * [1.1.2 Theta](#section1.1.2)
      * [1.1.3 WebRTC](#section1.1.3)
  * [1.2 テスト用HTMLファイルの配置](#section1.2)
      * [1.2.1 Androidの場合](#section1.2.1)
      * [1.2.2 iOSの場合](#section1.2.2)
* [2. dConnectSDKForJavascriptTestテストの開始](#section2)
  * [2.1 Androidの場合](#section2.1)
  * [2.2 iOSの場合](#section2.2)
* [3. 直接WiFi接続を行うデバイスのテスト](#section3)
  * [3.1 テストページの表示](#section3.1)
  * [3.2 WiFiの接続](#section3.2)
  * [3.3 テストの実行](#section3.3)
* [4. テスト結果の取得](#section4)
  * [4.1 Androidの場合](#section4.1)
  * [4.2 iOSの場合](#section4.2)


## <a name="section1">1. dConnectSDKForJavascriptTestテストの準備<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>

### <a name="section1.1">1.1 Javascriptの修正<br>
#### <a name="section1.1.1">1.1.1 共通部分<br>
{レポジトリフォルダ}/dConnectSDKForJavascriptTest/dconnect-test-util.jsをテキストエディタで開きます。<br>
以下の二つのパラメータを必要に応じて修正してください。<br>

```
var DEVICE_CONNECT_HOST = "localhost";
var TEST_TIMEOUT = 20000;
```

PC上のブラウザからテストする場合には、DEVICE\_Connect\_HOSTにはテストする端末のIPアドレスを指定してください。<br>

※PCのchromeブラウザでは、外部IPへのXMLHttpRequestの通信が連続で行えずにエラーになりますので、ご注意ください。

テスト項目がタイムアウトするまでの時間を設定する場合は、TEST\_TIMEOUTをミリ秒単位で時間を設定してください。<br>

#### <a name="section1.1.2">1.1.2 THETA<br>
{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/theta_omnidirectional_image_test.htmlをテキストエディタで開きます。<br>
以下のパラメータに全天球画像が配置してあるURLを指定してください。

```
   /**
    * THETAデバイスプラグインに送信する全天球画像のURI.
    */
   var OMNI_IMG_URI = '';
```

#### <a name="section1.1.3">1.1.3 WebRTC<br>

{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/webrtc_test.htmlをテキストエディタで開きます。<br>
以下のパラメータにSkywayのAPI_Keyなどを指定してください。

```
   /**
   * SkyWayを使用する場合のAPI KEYを定義する。
   */
  var API_KEY = "[ YOUR API KEY ]";
  
  /**
   * ドメイン名を定義する。
   */
  var DOMAIN = "[ YOUR DOMAIN ]";
  
  /**
   * VideoChat Call APIのパラメータvideoに設定するURI。
   * 
   * MotionJPEG、PNG、JPEGの画像へのURIを設定すること。
   */
  var VIDEO_URI = "[ YOUR VIDEO URI ]";

  /**
   * VideoChat Call APIのパラメータaudioに設定するURI。
   * 
   * サンプルレート: 48kHZ、チャンネル: モノラル、ビット深度: 32bit-floatの音声データへのURIを設定すること。
   */
  var AUDIO_URI = "[ YOUR AUDIO URI ]";
```




### <a name="section1.2">1.2 テスト用HTMLファイルの配置<br>

#### <a name="section1.2.1">1.2.1 Androidの場合<br>
以下のコマンドでAndroidのsdcardにtestフォルダを作成してください。既にフォルダが存在する場合、作り直す必要はありません。<br>

```
$ adb shell
$ cd sdcard
$ mkdir test
```

以下のコマンドで、DeviceConnect-JS/dConnectSDKForJavascriptTestフォルダの中身をすべて、Android端末の/sdcard/testに転送してください。<br>

```
$ adb push ./dConnectSDKForJavascriptTest /sdcard/test
```
無事転送が完了すれば、テスト用HTMLファイルの配置は完了です。

#### <a name="section1.2.2">1.2.2 iOSの場合<br>
iOSの場合は、dConnectBrowserからHTMLを読み込むために、Webサーバーが必要になります。<br>
用意したWebサーバ上に、dConnectSDKForJavascriptTestフォルダ内のファイルを配置してください。<br>

これで、テスト用HTMLファイルの配置は完了です。

## <a name="section2">2. dConnectSDKForJavascriptTestテストの開始<br>

前提条件として、テストを行う各デバイスが接続されていることを確認して下さい。<br>

### <a name="section2.1">2.1 Androidの場合<br>
Android端末のChromeブラウザから、以下のURLを開いてください。<br>
```
file:///sdcard/test/index.html
```

<a href="img_dConnectSDKForJavascriptTest/image01.png" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image01.png" border="0"
 width="250" height="350" alt="" /></a>

テストを行うデバイスのリンクをクリックすると、そのデバイスに対してのテストが開始されます。

※PC上のブラウザからテストを行うときは、スマートフォン上のDevice Connect ManagerのAllow External IPの設定をONにしてください。<br>

<a href="img_dConnectSDKForJavascriptTest/image02.png" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image02.png" border="0"
 width="350" height="274" alt="" /></a>

### <a name="section2.2">2.2 iOSの場合<br>
iOS端末にインストールされている、dConnectBrowserから、以下のURLを開いてください。{IP_ADDRESS}の部分には、用意したサーバーに指定されたIPアドレスを入力してください。<br>

```
http://{IP_ADDRESS}/test/index.html
```
テストを行うデバイスのリンクをクリックすると、そのデバイスに対してのテストが開始されます。


## <a name="section3">3. 直接WiFi接続を行うデバイスのテスト実行方法<br>
SonyCameraおよび、Thetaはスマートフォンと直接WiFi接続を行うため、ネットワークに接続した状態でテストを行うことができません。<br>
そのため、以下のような手順でテストを行う必要があります。
### <a name="section3.1">3.1 テストページの表示<br>
まず、SonyCameraのQUnitが実行されるページを表示します。<br>
<br>
SonyCameraを使用したテストの場合は、{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/sony_camera_test.html を使用します。<br>
<br>
Thetaを使用したテストの場合、目的に応じて以下ファイルを参照ください。
* 全天球イメージの確認：{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/theta_omnidirectional_image_test.html
* 動画撮影機能の確認：{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/theta_record_test.html
* 静止画撮影機能の確認：{レポジトリフォルダ}/dConnectSDKForJavascriptTest/tests/theta_takepicture_test.html

以降の手順については、Thetaの場合もSonyCameraと同様の手順となります。
 
### <a name="section3.2">3.2 デバイスとの接続<br>
SonyCameraなどとWiFiを接続します。<br>

### <a name="section3.3">3.3 テストの実行<br>
テスト画面に戻り、「〜と接続したら押してください」というボタンをクリックするとテストが開始されます。<br>
<a href="img_dConnectSDKForJavascriptTest/image06.jpg" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image06.jpg" border="0"
 width="320" height="568" alt="" /></a><br>



## <a name="section4">4. テスト結果の取得<br>

Android側は、PC側ChromeのWebインスペクタを使用すればテスト結果のXMLをログとして取得することができる。<br>
しかし、iOS側はPC側のSafariのWebインスペクタではテスト結果を取得することができないため、dConnectDeviceHostを使用してスマートフォンのストレージに保存し、その結果を取り出すという方法によりテスト結果を取得できる。
### <a name="section4.1">4.1 Androidの場合<br>
 スマートフォンのSDカードの中で、「org.deviceconnect.android.deviceplugin.host」にアクセスする。<br>
 その中に、QUnit実行が完了した場合、「デバイスプラグイン_test_日付.xml」というファイルが出来ている。<br>
 このファイルをツールにかけたりすることによって、HTMLファイルへの変換をすることができる。<br>
 
### <a name="section4.2">4.2 iOSの場合<br>
iOSの場合は、Xcodeを使用する必要がある。<br>
メニューの「Window>Devices」をクリックする。<br>

<a href="img_dConnectSDKForJavascriptTest/image03.png" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image03.png" border="0"
 width="539" height="301" alt="" /></a><br>

<br>
その中から、「dConnectBrowserForIOS9」をダブルクリックしてください。すると、以下のような画面が表示されるので、「Library/Application Support/DPHostDevicePlugin」を開くと、QUnit実行後に保存されたファイルがあるはずです。<br>

<a href="img_dConnectSDKForJavascriptTest/image04.png" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image04.png" border="0"
 width="539" height="301" alt="" /></a><br>

このファイルを取得するには、「dConnectBrowserForIOS9」を選択した状態で、Windowの一番下にある設定ボタンをクリックします。その中から、「Download Container」を選択することでPC上の任意の場所にアプリ内のデータを保存することができます。<br>
そのデータの中に、先ほどのテストデータが入っていますので、それを適宜取り出し、ファイルをツールにかけ、適宜HTMLファイルへ変換してください。<br>

<a href="img_dConnectSDKForJavascriptTest/image05.png" target="_blank">
<img src="img_dConnectSDKForJavascriptTest/image05.png" border="0"
 width="243" height="83" alt="" /></a><br>

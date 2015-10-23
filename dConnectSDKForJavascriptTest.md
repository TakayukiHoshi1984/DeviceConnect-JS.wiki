## 目次
* [1. dConnectSDKForJavascriptTestテストの準備](#section1)
  * [1.1 Javascriptの修正](#section1.1)
  * [1.2 テスト用HTMLファイルの配置](#section1.2)
      * [1.2.1 Androidの場合](#section1.2.1)
      * [1.2.2 iOSの場合](#section1.2.2)
* [2. dConnectSDKForJavascriptTestテストの開始](#section2)
  * [2.1 Androidの場合](#section2.1)
  * [2.2 iOSの場合](#section2.2)


## <a name="section1">1. dConnectSDKForJavascriptTestテストの準備<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>

### <a name="section1.1">1.1 Javascriptの修正<br>
{レポジトリフォルダ}/js/dconnect-test-util.jsをテキストエディタで開きます。<br>
以下の二つのパラメータを必要に応じて修正してください。<br>

```
var DEVICE_CONNECT_HOST = "localhost";
var TEST_TIMEOUT = 20000;
```

PC上のブラウザからテストする場合には、DEVICE\_Connect\_HOSTにはテストする端末のIPアドレスを指定してください。<br>

※PCのchromeブラウザでは、外部IPへのXMLHttpRequestの通信が連続で行えずにエラーになりますので、ご注意ください。

テスト項目がタイムアウトするまでの時間を設定する場合は、TEST\_TIMEOUTをミリ秒単位で時間を設定してください。<br>

### <a name="section1.2">1.2 テスト用HTMLファイルの配置<br>

#### <a name="section1.2.1">1.2.1 Androidの場合<br>
以下のコマンドでAndroidのsdcardにtestフォルダを作成してください。既にフォルダが存在する場合、作り直す必要はありません。<br>

```
$ adb shell
$ cd sdcard
$ mkdir test
```

以下のコマンドで、{レポジトリフォルダ}/jsフォルダの中身をすべて、Android端末の/sdcard/testに転送してください。<br>

```
$ adb push ./js /sdcard/test
```
無事転送が完了すれば、テスト用HTMLファイルの配置は完了です。

#### <a name="section1.2.2">1.2.2 iOSの場合<br>
iOSの場合は、dConnectBrowserからHTMLを読み込むために、Webサーバーが必要になります。<br>
用意したWebサーバ上に、jsフォルダ内のファイルを配置してください。<br>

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

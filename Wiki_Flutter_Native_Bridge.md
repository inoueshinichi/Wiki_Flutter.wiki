# Dart/Flutter Native Bridge
+ AndroidとiOSでフローが若干異なる

## 参考
+ https://qiita.com/glassmonkey/items/51d150da15ceeaea2960
+ https://github.com/flutter/flutter/blob/master/examples/platform_channel_swift/ios/Runner/AppDelegate.swift

## ブリッジの例
+ Audio/VideoなどのメディアのEncode/Decode/再生/停止
+ Runtime Permissionの表示や設定確認
+ Bluetoothや加速度センサなどのハードセンサアクセス
+ WebViewの利用
+ ストレージアクセス

## DartによるNativeブリッジのポイント
+ API連携が楽
+ 標準で非同期処理(同期処理は非同期処理の待ちで実現される)
+ AndroidのJNI(Java/Kotlin)からC/C++を呼び出すプロセスに似ている(I/F)

```
Flutter Architecture
====================================
= Dart Flutter App
====================================
= Framework Part
= [    Material   ] [  Cupertino ]
= [       Widget                 ]
= [      Rendering               ]
= [Animation] [Painting] [Gesture]
= [           Foundation         ]
====================================

============================================================
= Engin C/C++ 
============================================================
= [Service Protocol] [Composition] [Platform Channel]
= [Dart Isolate Setup] [Rendering] [System.Event]
= [Dart VM Management]
= [Frame scheduling] [Asset Resolution]
= [Frame Piping] [Text Layout]
= [3rd-OSS, Dart VM, Skia, Vulkan, ....]
= [Embedder] [Native Plugin] [Packaging] [Event Loop Interpo]
= [Render Surface Setup] [Vsync Waiter] [Thread Setup]
=============================================================
```

### 基本
1. Platform側: MethodCall(Kotlin)/FlutterMethodCall(Swift)のMetMethodCallHandlerでコールバックを登録
2. Dart側: MethodChannelのinvokeMethodで呼び出したいメソッド名とデータをセットして非同期にコール
3. Platform側: 受け取った(メソッド名,データ)を見て, 対象の処理を実施してResultの`success`または`error`をコールする
4. Dart側: 非同期コールの結果を確認
```
|---------| [2] invokeMethod() @ MethodChannel        |-----------| [1] SetMethodHandler() @ MethodCall/FlutterMethodCall  |----------|
| Flutter |------------------------------------------>| Flutter   |<-------------------------------------------------------| Platform |
| App     | [5] Result(success/error/notImplemented)  | Framework | [3] HandlerMethodCall()                                | (Native) |
| Dart    |<------------------------------------------| Part      |------------------------------------------------------->|          |
|         |                                           |           | [4] Result(success/error/notImplemented)               |          |
|---------|                                           |-----------|<-------------------------------------------------------|----------|
```


## Method Channel
+ Nativeの関数を呼び出すブリッジ
+ 呼び出し先メソッド名とデータの2つを引数として渡す
+ Method ChannelをBinaryMessageという形式に変換して, Flutter Engineとメッセージパッシングする
+ Flutter FrameworkとFlutter Engineの境界面でAPIコールが非同期のメッセージパッシングに変わる
+ Flutter Engineは, データを受け取るとそのデータをMethod ChannelのAPIの形式に変更し, NativeプラットフォームのAPIをコールする.
+ 上記を実現しているのが[Platform Channels]
```
==================================
= Flutter App Dart [Dart App Code]
==================================
                ↓ Method Channel
==================================
= Framework Dart [BinaryMessager]
==================================
                ↓ Platform Message
==================================
= Engine C/C++ [Platform Channels]
= [Embedder                      ]
==================================
                ↓ 
==================================
= Platform (Native)
==================================

```

### フロー
1. MethodChannelで通信チャネルを作成
2. メソッド名は一意 : `パッケージ名/チャネル名`
3. invokeMethodで非同期コールして, PlatformのMethodCall/FlutterMethodCallを呼び出す
4. Platform側の通信チャネルとメソッド名はDart側と同じにする
5. Dart側のinvokeMethod()の第二引数はmethodCall.argumentsから取得する

```
// Dart
import 'package:flutter/services.dart';

class _MyPageState extends State<MyPage> {
  static const MethodChannel _channel = const MethodChannel('jp.tiny-tank.mobile/method_channel');

  static Future<dynamic> get _list async {
    final Map params = <String, dynamic>{
      'name': 'My name is tiny.tank(T.T)',
      'age': 25,
    };
    final List<dynamic> list = await _channel.invokeMethod('get-list', params);
    return list;
  }

  @override
  void initState() {
    super.initState();
    // Dart -> Platform
    _list.then((value) => print(value)).onError((e) => print(e));
  }
}


// Kotlin
class MainActivity : FlutterActivity() {

  companion object {
    private const val CHANNEL = "jp.tiny-tank.mobile/method_channel"
    private const val METHOD_GET_LIST = "get-list"
  }
  
  lateinit var channel: MethodChannel
  
  override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine)
  {
    GeneratePluginRegistrant.registerWith(flutterEngine)

    this.channel = MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)

    this.channel.setMethodCallHandler { 
      methodCall: MethodCall, result: MethodCall.Result ->  
        if (methodCall.method == METHOD_GET_LIST) {
          val name = methodCall.arguments<String>("name").toString()
          val age = methodCall.arguments<Int>("age")
          Log.d("Android", "name=$name, age=$age)
          val list = listof("data0", "data1", "data2")
          result.success(list) // @UiThread void sccess(@Nullable Object result)
          // result.error(errorCode: "ERROR_CODE",
                          errorMessage: "Detailed message",
                          errorDetails: null) // error @ Android
        }
        else {
          result.notImplemented()
        }
      }
    }
  }
} // MainActivity


// Swift
import UIKit
import Flutter

@main
@objc class AppDelegate: FlutterAppDelegate {
  var chanenl: FlutterMethodChannel!
  
  let CHANNEL: String = "jp.tiny-tank.mobile/method_channel"
  let METHOD_GET_LIST: String = "get-list"
  
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?
  ) -> Bool {
    GeneratedPluginRegistrant.register(with: self)
    
    //let controller: FlutterViewController = window?.rootViewController as! FlutterViewController
    guard let controller = window?.rootViewController as? FlutterViewController else {
      fatalError("rootViewController is not type FlutterViewController")
    }
  
    channel = FlutterMethodChannel(name: CHANNEL,
                                   binaryMessanger: controller as FlutterBinaryMessenger)
    
    channel.setMethodCallHandler({
      (methodCall: FlutterMethodCall, result: FlutterResult) -> Void in
        if methodCall.method == CHANNEL {
          let arguments : Dictionary<String,String> = methodCall.arguments as! Dictonary<String,String>
          let name: String = arguments["name"]
          let age: Int = arguments["age"] as Int
          val list: [String] = ["data0", "data1", "data2"]

          // success @ iOS
          result(list)
          // error @ iOS
          result(FlutterError(code: "ERROR_CODE",
                             message: "Detailed message",
                             details: nil))
 
        } else {
          result(FlutterMethodNotImplemented)
        }
    
    return super.application(application,
                             didFinishLaunchingWithOptions: launchOptions)
  }
} // AppDelegate

```
### Kotlin (MethodChannel.Resultクラス)
+ result.success(~): @UiThread Void success(@Nullable Object result)
+ result.error(): @UiThread Void error(String errorCode, @Nullable String errorMessage, @Nullable Object errorDetails)
+ result.notImplemented(): @UiThread Void notImplemented()

### Swift (FlutterResult関数)
+ result(~): success
+ result(FlutterError): error
+ result(FlutterMethodNotImplemented): notImplemented



## EventChannel
+ 加速度センサやプラットフォームイベントのサイクル変化など
+ プラットフォーム側で定期的, 若しくは突発的に発生するイベントを
+ Flutter側に通知するためのAPI
+ AndroidとiOSで若干フローが異なる


### Dart側
1. EventChannelのインスタンスを生成して, receiveBroadcastStream()でStreamSubscriptionインスタンスを生成
2. StreamSubscriptionインスタンスのlisten()メソッドでプラットフォームからのイベント受信用のリスナーを登録する
3. 受信終了時は, StreamSubscriptionのcancel()メソッドを呼ぶ

### Platform側
1. EventChannelインスタンスを生成
2. EventChannelのsetStreamHandler()でDart側からのイベント受信用リスナーを登録する
3. onListner()メソッドで, その引数のEventSinkをローカルに保存.
4. EventSinkのsuccess, error, notImplementedでイベント送信
5. すべてのイベント送信完了後, endOfStream()を呼び出す.

### 基本フロー
1. 作成したチャネルのrecieveBroadcastStreamでStreamSubscriptionインスタンスを取得する
2. 上記のlisten()メソッドでイベント受信用コールバックを登録
3. listen()メソッドのcancelOnError引数は, Platform側からの送信イベントがエラー時に自動的に通信終了(cancel)か否かに使う.
4. `StreamSubscription<T> listen(void onData(T event), { Function onError, Function onDone, bool cancelOnError });`
5. `<StreamSubscription>.cancel()'で, Platform側にキャンセルを伝える. Platform側も通知を受取, 通信が完全に終了する.

```
// Dart
class _MyPageState extends State<MyPage> {
  static const EventChannel _channel = const EventChannel("jp.tiny-tank.mobile/event_chanel");
  late StreamSubscription _streamSubscription;
  late String _platformMessage;
  
  void _enableEventReciever() {
    _streamSubscription = _channel.receiveBroadcastStream()
                            ..listen((dynamic event) {
                              print('Received event: $event');
                              setState(() {
                                _platformMessage = event;
                              });
                            },
                             onError: (dynamic error) {
                               print('Recieved error: ${error.message}');
                             },
                             cancelOnError: true);
  }
  
  void _disableEventReciever() {
    if (_streamSubscription != null) {
      _streamSubscription.cancel();
      _streamSubscription = null;
    }
  }
  
  @override
  void initState() {
    super.initState();
    _enableEventReciever();
  }
  
  @override
  void dispose() {
    _disableEventReciever();
    super.dispose();
  }
} // Dart


// Kotlin
class MainActivity : FlutterActivity() {
  
  companion object {
    private const val CHANNEL = "jp.tiny-tank.mobile/event_channel"
  }
  
  lateinit var channel: EventChannel
  var eventSink: EventSink? = null
  
  override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine) {
  
    GeneratedPluginRegistrant.registerWith(flutterEngine)
    
    this.channel = EventChannel(flutterEngine.dartExecutor.binaryMessager, CHANNEL)

    this.channel.setStreamHandler(object: StreamHandler {
      override fun onListen(arguments: Any?, events: EventSink)
      {
        eventSink = events
        Log.d("Android", "EventChannel onListen called")
    
        Handler().postDelayed({
          eventSink?.success("Android")
          eventSink?.endOfStream()
          eventSink?.error("error code", "error message", "error details")
        }, /*delay*/500)
      }
    
    override fun onCancel(arguments: Any?)
    {
      Log.w("Android", "EventChannel onCancel called")
    }
  
 } // MainActivity

// Swift
import UIKit
import Flutter

@main
@objc class AppDelegate: FlutterDelegate {
  var channel: FlutterEventChannel!
  var eventSink: FlutterEventSink?
  static let CHANNEL: String = "jp.tiny-tank.mobile/event_channel"

  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionKey: Any]?
  ) -> Bool {
    
    GeneratedPluginRegistrant.register(with: self)
    
    //let controller: FlutterViewController = window?.rootViewController as! FlutterViewController
    guard let controller = window?.rootViewController as? FlutterViewController else {
      fatalError("rootViewController is not type FlutterViewController")
    }
    
    channel = FlutterEventChannel(name: CHANNEL,
                                  binaryMessenger: controller as FlutterBinaryMessenger)
    
    channel.setStreamHandler(SwiftStreamHandler())

    return super.application(application,
                             didFinishLaunchingWithOptions: launchOptions)
  }
} // AppDelegate

class SwiftStreamHandler: NSObject, FlutterStreamHandler {
                     
    func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
        // iOSでchannel設定成功であることを通知
        // Flutter側で設定成功通知を受け取っての処理は行っていない
        self.eventSink = events

        print("iOS", "EventChannel onListen called")

        DispatchQueue.main.asyncAfter(deadline: .now() + 0.5) {
          // print("500ミリ秒後の処理")
          
          // success
          self.eventSink?("iOS")
             
          // error
          self.eventSink?(FlutterError(code: "error code", 
                                       message: "error message", 
                                       details: "error details"))
          
          // EndOfStream
          self.eventSink?(FlutterEndOfEventStream)
        }

        return nil
    }

    func onCancel(withArguments arguments: Any?) -> FlutterError? {
      print("iOS", "EventChannel onCancel called")
      return nil
    }
} // SwiftStreamHandler

```
+ EventSinkのerrorをコールするとDart側のStreamSubscriptionのonErrorがコールされる.
+ Kotlin: `void error(String errorCode, String errorMessage, object errorDetails)`
+ Swift: `FlutterError(


## MessageChannel(BasicMessageChannel)
+ 双方向でデータの送受信をするAPI
+ Request-Response形式の単純なやり取り
+ 最も低レベルなDart-Native間の通信API
+ シリアル通信的な感じ?

### 送信側
1. BasicMessageChannelインスタンスを生成
2. BasicMessageChannelのsend()メソッドを実行

### 受信側
1. BasicMessageChannelのMessageHandlerでイベントリスナーを登録
2. データ受信時に登録したイベントリスナーのBasicMessageChannelのMessageHandlerのonMessageがコールバックされる
3. ↑にレスポンス情報を入れて返す


```
// Dart -> Platform
|---------| [2] send() @ BasicMessageChannel          |-----------| [1] SetMessageHandler() @ BasicMessageChannel  |----------|
| Flutter |------------------------------------------>| Flutter   |<-----------------------------------------------| Platform |
| App     | [5] Reply Future<String>                  | Framework | [2] send() @ BasicMessageChannel               | (Native) |
| Dart    |<------------------------------------------| Part      |----------------------------------------------->|          |
|         |                                           |           | [4] Reply(String)                              |          |
|---------|                                           |-----------|<-----------------------------------------------|----------|

// Dart <- Platform
|---------| [1] SetMessageHandler() @ BasicMessageChannel |-----------| [2] send() @ BasicMessageChannel               |----------|
| Flutter |---------------------------------------------->| Flutter   |<-----------------------------------------------| Platform |
| App     | [3] send() @ BasicMessageChannel              | Framework | [5] Reply Future<String>                       | (Native) |
| Dart    |<----------------------------------------------| Part      |----------------------------------------------->|          |
|         | [4] Reply(String)                             |           |                                                |          |
|---------|---------------------------------------------->|-----------|                                                |----------|
```

### DartとPlatform

#### BasicMessageChannel(Dart)
+ 第二引数は送信データのコーデックタイプを指定. Frameworkの内部的にはバイナリデータとして扱われるため, その情報を指定する.
```
// Dart
BasicMessageChannel BasicMessageChannel(
  String name, 
  MessageCodec<T> codec, 
  { BinaryMessager binaryMessager })
```

| タイプ | 内容 |
| :-- | :-- |
| BinaryCodec | ByteDataのデータ送信時 |
| JsonMessageCodec | JSON形式のデータ送信時 |
| StandardMessageCodec | 通常はこちら(プリミティブ型) |
| StringCodec | Stringデータ送信時 |

#### send()
```
Future<T> send(T message) async {
  return codec.decodeMessage(
    await binaryMessager.send(
      name, codec.encodeMessage(message)));
}
```

#### BasicMessageChannel(Platform)
+ 第三引数は, String型を受信時は, StringCodec.INSTANCEを指定する
```
// Platform
BasicMessageChannel BasicMessageChannel(BinaryMessager messager, String name, MassageCodec<T> codec)
```

```
// Dart
class _MyPageState extends State<MyPage> {
  static const _channel = BasicMessageChannel("jp.tiny-tank.mobile/message_channel", StringCodec());

  String _platformMessage;

  void _sendMessage() async {
    final String reply = await _channel.send("Hello world from Dart");
    print(reply);
  }

  @override
  void initState() {
    super.initState();
    // Receive message from platform
    _channel.setMessageHandler((String message) async {
      print('Received message: $message');
      return 'Reply from Dart';
    });
    // Send message to platform
    _sendMessage();
}


// Kotlin
class MainActivity : FlutterActivity() {

  companion object {
    private const val CHANNEL = "jp.tiny-tank.mobile/message_channel"
  }
  
  override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine)
  {
    GeneratedPluginRegistrant.registerWith(flutterEngine)
    
    val channel = BasicMessageChannel(flutterEngine.dartExecutor.binaryMessage,
                                      CHANNEL, 
                                      StringCodec.INSTANCE)

    // Receive messages from Dart
    channel.setMessageHandler {
      message, reply -> 
        Log.d("Android", "Receive message=$message)
      reply.reply("Reply from Android")
    }

    // Send message to Dart
    Handler().postDelayed({
      channel.send("Hello world from Android") {
        reply -> Log.d("Android", "$reply")
      }
    }, 500)
  }
}

// Swift
import UIKit
import Flutter

@main
@objc class AppDelegate: FlutterDelegate {
  var channel: FlutterMessageChannel!
  static let CHANNEL: String = "jp.tiny-tank.mobile/message_channel"
  
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionKey: Any]?
  ) -> Bool {

    GeneratedPluginRegistrant.register(with: self)
    
    //let controller: FlutterViewController = window?.rootViewController as! FlutterViewController
    guard let controller = window?.rootViewController as? FlutterViewController else {
      fatalError("rootViewController is not type FlutterViewController")
    }
    
    channel = FlutterMessageChannel(binaryMessenger: controller as FlutterBinaryMessenger,
                                    name: CHANNEL,
                                    codec: FlutterStringCodec)

    // Receive messages from Dart
    channel.setMessageHandler({
      (message: String, reply: Any?) -> void in
        print("iOS", "Receivie message=\(message)")
        reply.reply("Reply from iOS")
    })

    DispatchQueue.main.asyncAfter(deadline: .now() + 0.5) {
      // print("500ミリ秒後の処理")
      channel.send("Hello world from iOS")
      
    }
    
    return super.application(application, 
                             didFinishLaunchingWithOptions: launchOptions)
  }
} // AppDelegate
```
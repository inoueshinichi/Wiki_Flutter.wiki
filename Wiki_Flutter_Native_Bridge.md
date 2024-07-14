# Dart/Flutter Native Bridge

## 参考
+
+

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

### 基本フロー
+ AndroidとiOSでフローが若干異なる
1. Platform側: MethodChannelのSetMethodCallHandlerでコールバックを登録
2. Dart側: MethodChannelのinvokeMethodで呼び出したいメソッド名とデータをセットして非同期にコール
3. Platform側: 受け取った(メソッド名,データ)を見て, 対象の処理を実施してResultの`success`または`error`をコールする
4. Dart側: 非同期コールの結果を確認
```
|---------| [2] invokeMethod() @ MethodChannel        |-----------| [1] SetMethodHandler() @ Method Channels  |----------|
| Flutter |------------------------------------------>| Flutter   |<------------------------------------------| Platform |
| App     | [5] Result(success/error/notImplemented)  | Framework | [3] HandlerMethodCall()                   | (Native) |
| Dart    |<------------------------------------------| Part      |------------------------------------------>|          |
|         |                                           |           | [4] Result(success/error/notImplemented)  |          |
|---------|                                           |-----------|<------------------------------------------|----------|
```

## Android

### Kotlin
#### 通信型
| Dart | Kotlin |
| :-- | :-- |
| null | null |
| bool | Boolean |
| int(<=32bit) | Int |
| int(>32bit) | Long |
| double | Double |
| String | string |
| Uint8List | ByteArray |
| Int32List | IntArray |
| Int64List | LongArray |
| Float32List | FloatArray |
| Float64List | DoubleArray |
| List | List |
| Map | HashMap |


### Java

## iOS

### Objective-C

### Swift
#### 通信型
| Dart | Swift |
| :-- | :-- |
| null | nil (NSNull when nested) |
| bool | NSNumber (value: Bool) |
| int(<=32bit) | NSNumber (value: Int32) |
| int(>32bit) | NSNumber (value: Int64) |
| double | NSNumber (value: Double) |
| String | |
| Uint8List | |
| Int32List | |
| Int64List | |
| Float32List | |
| Float64List | |
| List | |
| Map | |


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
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
+ 標準で非同期対応
+ AndroidのJNI(Java/Kotlin)からC/C++を呼び出すプロセスに似ている(I/F)

```
Flutter Arch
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

=====================================================
= Engin C/C++ 
=====================================================
= [Service Protocol] [Composition] [Platform Channel]
= [Dart Isolate Setup] [Rendering] [System.Event]
= [Dart VM Management]
= [Frame scheduling] [Asset Resolution]
= [Frame Piping] [Text Layout]
= [3rd-OSS, Dart VM, Skia, Vulkan, ....]
= [Embedder] [Native Plugin] [Packaging] [Event Loop Interpo]
= [Render Surface Setup] [Vsync Waiter] [Thread Setup]
=====================================================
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




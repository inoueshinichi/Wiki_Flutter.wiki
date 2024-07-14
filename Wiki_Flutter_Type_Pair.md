# Dartと各種プラットフォーム対応する型の一覧

## 参考
+ 
+ 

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
| String | String |
| Uint8List | FlutterStandardTypedData(bytes:Data) |
| Int32List | FlutterStandardTypedData(int32:Data) |
| Int64List | FlutterStandardTypedData(int64:Data) |
| Float32List | FlutterStandardTypedData(float32:Data) |
| Float64List | FlutterStandardTypedData(float64:Data) |
| List | Array |
| Map | Dictionary |


### C
#### 通信型
| Dart | C(GObject) |
| :-- | :-- |
| null | FlValue() |
| bool | FlValue(bool) |
| int | FlValue(int64_t) |
| double | FlValue(double) |
| String | FlValue(gchar*) |
| Uint8List | FlValue(uint8_t*) |
| Int32List | FlValue(int32_t*) |
| Int64List | FlValue(int64_t*) |
| Float32List | FlValue(float*) |
| Float64List | FlValue(double*) |
| List | FlValue(FlValue) |
| Map | FlValue(FlValue, FlValue) |

### C++
#### 通信型
| Dart | C++ |
| :-- | :-- |
| null | EncodableValue() |
| bool | EncodableValue(bool) |
| int(<=32bits) | EncodableValue(int32_t) |
| int(>32bits) | EncodableValue(int64_t) |
| double | EncodableValue(double) |
| String | EncodableValue(std::string) |
| Uint8List | EncodableValue(std::vector<uint8_t>) |
| Int32List | EncodableValue(std::vector<int32_t>) |
| Int64List | EncodableValue(std::vector<int64_y>) |
| Float32List | EncodableValue(std::vector<float>) |
| Float64List | EncodableValue(std::vector<double>) |
| List | EncodableValue(std::vector<EncodableValue>) |
| Map | EncodableValue(std::map<EncodableValue, EncodableValue>) |

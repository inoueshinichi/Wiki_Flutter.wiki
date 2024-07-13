# Flutterのファイルアクセス

## 参考
+
+

## 非同期ファイルアクセス
+ 非同期ファイルアクセスは基本`try-catch-finally`を使う

### 文字列として読み込み
+ `Future<File> writeAsString(<String>)`
```
// 基本1
try {
  var value = await <File>.readAsString();
} catch (e) {
  ...
} finally {
 ...
}

// 基本2
var readFileFuture = Future<File>.then((String value) => value);
```

## 同期ファイルアクセス
```
try {
  var value = <File>.readAsStringSync();
} catch (e) {
  ...
}
```

## Path Provider パッケージ
+ `$ flutter pub add path_provider`
```
アプリのファイルを保存する場所を調べる機能を提供する.
スマホの場合, 適当な場所に保存しようとしても失敗する.
あらかじめわりあてられている場所に保存する必要がある.
```

### 例
```
import 'package:path_provider/path_provider.dart';
import 'dart:io';

final Directory directory = await getApplicationDocumentsDirectory();

final filePath = await File(directory.path + '/' + 'your_path');
```
+ `Future<Directory> getApplicationDocumentsDirectory()`


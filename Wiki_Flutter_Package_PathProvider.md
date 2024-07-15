# Path Provider パッケージ

## 参考
+ 
+ 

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


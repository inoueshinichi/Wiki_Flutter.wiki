# Assetsの扱い方

## 参考
+ 
+ 

## Assetsの読み込み
```
import 'package:flutter/service.dart';

Future<String> getDataAsset(String path) {
  // AssetBundleクラスのインスタンスが代入されたトップレベルプロパティで,
  // アプリケーションに用意されているリソースを管理する.
  return await rootBundle.loadString(path);
}
```


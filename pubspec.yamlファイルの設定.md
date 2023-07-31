# 主要部分を抜粋

## バージョン管理
```
version: 1.0.0+1
```
+ メジャー.マイナー.パッチ
+ `+`でビルド番号を指定できる. デフォルトは`1`
+ コマンドでビルドするときに`--build-name`,`--build-number`で上書きできる.
+ build-nameは, Androidでは**versionName**として, iOSでは**CFBundleShortVersionString**として利用される.
+ build-numberは, Androidでは**versionCode**として, iOSでは**CFBundleVersion**として利用される.

# 主要部分を抜粋

## バージョン管理
```
version: 1.0.0+1 // 書式 [build-name]+[build-number]
```
+ メジャー.マイナー.パッチ
+ `+`でビルド番号を指定できる. デフォルトは`1`
+ コマンドでビルドするときに`--build-name`,`--build-number`で上書きできる.

### 各Platformでの利用のされ方

| Flutter | Android | iOS |
| :-- | :-- | :-- |
| build-name | versionName | CFBundleShortVersionString |
| build-number | versionCode | CFBundleVersion |

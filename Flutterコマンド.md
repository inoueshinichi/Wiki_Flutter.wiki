# Flutterコマンドの基本

## 参考
+


## 環境構築

### Flutter SDKにパスを通す
```
$ echo "export PATH=\"\$PATH:your/path/to/flutter/bin\"" >> ~/.bash/profile
$ source ~/.bash_profile
```

### 基本
+ `$ flutter doctor`

### Android SDKの登録
+ `$ flutter config --android-studio-dir {android_studio_dir}`

### Android SDKのライセンスに同意する
+ `$ flutter doctor --android-licenses`

### Xcode付属のコマンドラインツールの登録
```
$ sudo Xcode-select --switch /Applications/Xcode.app/Contents/Developer
$ sudo xcodebuild -runFirstLaunch
$ sudo xcodebuild -license // ライセンスに同意
```

## プロジェクトの作成
+ `$ flutter create {project_name}`

### オプション
| オプション | 説明 |
| :-- | :-- |
| `-i [swift|objc]` | iosディレクトリでのSwift/Objective-Cサポートの有無. swiftを指定すると`AppDelegate.swift`が生成される. |
| `-a [kotlin|java]` | androidディレクトリでのKotlin/Javaサポートの有無. kotlinを指定すると`MainActivity.kt`が生成される. |
| `--androidX` | androidのsupport librariesでAndroidXを使う. 殆のFlutterライブラリ(Pluginパッケージ)では, AndroidXに対応しているので, オプションをつけることを推奨. |
| `--org {applicaiton-id}` | AndroidならパッケージやapplicationId, iOSならBundle Identifierとして利用される. e.g. `com.shinichi.inoue` |
| `--description` | pubspec.yamlのdescriptionやREADME.mdに記述される. |

## プロジェクトのビルド＆実行
+ `$ flutter run your/path/to/project`

## パッケージをインストールする
+ `$ flutter pub add {package_name}`




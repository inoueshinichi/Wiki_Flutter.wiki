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

## プロジェクトのビルド＆実行
+ `$ flutter run your/path/to/project`

## パッケージをインストールする
+ `$ flutter pub add {package_name}`




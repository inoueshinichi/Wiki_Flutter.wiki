# androidの適用バージョンの管理

## 参考
+ android minSdkVersion https://it-dxblog.com/flutter-error-min-sdk/


### MinSdkVersion 16 エラー
+ `uses-sdk:minSdkVersion 16 cannot be smaller than version 19 declared in library`
+ FireBaseなどのライブラリを導入した場合に, FlutterデフォルトのAndroidのMinSdkVersionが古すぎてエラーが発生する


#### 解決方法
+ android/app/build.grandleを編集する
+ 2つの方法が存在する.
+ 方法2.は, 他ライブラリ(e.g. preference_share etc.)での後方性互換で問題が発生するので方法1.を使う.

##### 1. minSdkVersionをハードコーディングで編集
```
defaultConfig {
  // TODO: Specify your own unique Application ID (https://~)
  applicationId "com.example.~" // アプリケーションID
  
  // AndroidSDKの最低サポートバージョン
  minSdkVersion flutter.minSdkVersion // ← minSdkVersion 23 等に変更
  
  // AndroidSDKのターゲットバージョン
  targetSdkVersion flutter.target.SdkVersion
  
  // バージョンコード
  versionCode flutterVersionCode.toInteger()

  // バージョン名
  versionName flutterVersionName

  // Firebase用
  multiDexEnabled true 
}
```
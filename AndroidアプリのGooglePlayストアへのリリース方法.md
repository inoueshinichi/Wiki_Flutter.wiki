# アプリのストアへのリリース方法の基本
+ GooglePlayストアへのAndroidのリリース方法

## 参考
+ アプリへの署名(Google) https://developer.android.com/studio/publish/app-signing?hl=ja
+ FlutterでビルドするAndroidアプリの名前変更 https://dev-yakuza.posstree.com/flutter/app-name/

## AndroidアプリのGooglePlayストアへのリリース方法
1. キーストアとアップロード鍵の生成
2. アップロード鍵でアプリに署名する (Local環境からGooglePlayストアへのアップロードのための署名)
3. GooglePlayアプリ署名を設定する (GooglePlayストアからユーザーがアプリをダウンロードするための署名)
4. Androidアプリ名の変更(デフォルトがRunner)
5. アプリをGooglePlayストアにアップロードする
6. アプリのリリースを準備して公開

### 1. キーストアとアップロード鍵の生成
+ キーストア・・・GooglePlayストアからユーザーがアプリをダウンロードするための署名. Javaキーストアとも言う. (*.jks または *.keystore)

キーストアの生成<br>
+ keytoolコマンドを使用する
`$ keytool -genkey -v -keystore {your/path/to/keystore/***.jks} -keygen RSA -keysize 2048 -validity 10000 -alias {your_app_identifier}`

### 2. アップロード鍵でアプリに署名する
+ Local環境からGooglePlayストアへのアップロードのための署名
+ your_flutter_project/android/key.propertiesファイルを生成
```
// key.properties
storePassword={store_password}
keyPassword={key_password}
keyAlias={your_app_identifier}
storeFile={your/path/to/keystore/***.jks}
```

キーストア生成時に求められる情報の一覧<br>
| 属性 | 例 |
| :-- | :-- |
| ストアパスワード | ******** |
| 名前 | Shinichi |
| 組織単位 | Inoue |
| 組織 | Shinichi.Inoue |
| 地域 | **** |
| 県名 | Fukuoka |
| 国コード | JP |


### 3. GooglePlayアプリ署名を設定する
+ your_flutter_project/android/app/build.gradleに設定を追加する
```
// android/app/build.gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
  keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

(~省略~)

android {

 (~省略~)
 
 signingConfigs {
   release {
     keyAlias keystoreProperties['keyAlias']
     keyPassword keystoreProperties['keyPassword']
     storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile'] : null
     storePassword keystoreProperties['storePassword']
   }
 }

 (~省略~)
 
 buildTypes {
   release {
     signingConfig signingConfigs.release
   }
 }

(~省略~)

}
```

### 4. アプリをGooglePlayストアにアップロードする
工事中<br>

### 5. アプリのリリースを準備して公開
工事中<br>


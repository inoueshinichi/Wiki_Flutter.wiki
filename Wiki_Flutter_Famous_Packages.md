# Flutter/Dartの主要パッケージ

## 参考
+ pub.dev: https://pub.dev
+

## パッケージのインストール方法
+ prod系: `$ flutter pub add {package}:{version}`
+ dev系； `$ flutter pub add --dev {package}:{version}`

## パッケージ一覧
| パッケージ名 | dev | 用途 | URL |
| :-- | :-- | :-- | :-- |
| intl | x | 日時フォーマット | - |
| build_runner | ◯ | コードジェネレータ | - |
| flutter_gen_runner | ◯ | コードジェネレータ | - |
| flutter_svg | x | SVG形式画像 | - |
| flutter_localizations | x | ローカライゼーション/多言語対応 | - |
| http | x | http通信(REST API) | - |

### flutter_svg
+ pubspec.yamlに下記を追加
```
flutter_gen:
  integrations:
    flutter_svg: true
```

### flutter_localizations:
+ `$ flutter_localizations --sdk=flutter`
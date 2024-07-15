# FlutterのKeyの使い方

## 参考
+ 
+ 

## Elementが再利用される条件
+ Widgetのインスタンスが同じ
+ Widget型が同じでKeyが同じ
+ GlobalKeyが同じ

## Keyの種類
| 種類 | 内容 |
| :-- | :-- |
| ValueKey | コンストラクタ引数に与えられた値で識別するKey |
| ObjectKey | コンストラクタ引数に与えられたオブジェクトで識別するKey |
| UniqueKey | インスタンス毎に一意に識別するKey |
| GlobalKey | Widgetの階層を越えて一意に識別するKey. 異なる画面で特定のWidgetの状態を一致させる場合やアニメーション, Formで使う |

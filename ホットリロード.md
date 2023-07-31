# ホットリロード



## ホットリロードが適用されないシーン
+ initState()メソッドの変更
+ 列挙型を暮らすに変更する. もしくはその逆.
+ ジェネリック型の型宣言の変更
+ Stateに依存する変更. e.g. StatelessWidgetからStatefulWidgetに変更
+ staticフィールドの変更
+ main()メソッドの処理を変更
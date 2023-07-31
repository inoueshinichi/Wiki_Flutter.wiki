# 画面遷移方法
+ 2つの方法がある.
1. Navigatorクラスの利用
2. Named Routes機能の利用


## 1.Navigatorクラスの利用
+ UIスタック方式
+ `Navigator.push()`で新しいルートを追加
+ `Navigator.pop()`で元のルートに戻る
+ `static Future<T> push<T extends Object>(BuildContext context, Route<T> route)`
+ `Route<T>`は自分でクラスを作成することもできるが, 9割がたMaterialPageRouteクラスを利用すれば良い.
+ Routeクラスは画面を抽象化したもの.
+ スタックに保存されるのは, Routeクラス.
+ Android/iOS用の戻るボタンが自動で付与される.

### push()
```
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) {
    return DestinationPage();
  });
);
```

### pop()
+ 画面遷移時に変数値の受け渡しがない限り記述しなくて良い(自動でFlutterが行ってくれる)


## 2.Named Routes機能の利用
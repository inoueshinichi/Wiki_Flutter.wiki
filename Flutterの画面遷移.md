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


#### 使用例

```
// main.dart

import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: FirstPage(),
    );
  }
}

class FirstPage extends StatelessWidget {
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('First Page')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) {
                return SecondPage();
            }),
          );
        },
        child: Text('Next Page'),
      ),
    );
  }
}

class SecondPage extends StatelessWidget {
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Second Page')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.pop(context);
          },
          child: Text('Go back'),
        ),
      ),
    );
  }
}
```

### モーダルに画面遷移する場合
+ `fullscreenDialog: true`と設定する

```
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) {
      return SecondPage();
    },
    fullscreenDialog: true
  ),
);
```

## 2.Named Routes機能の利用
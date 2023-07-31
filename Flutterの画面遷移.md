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


### 画面間のデータの受け渡し
+ FirstPageからSecondPageにデータを渡す場合, SecondPageのインスタンス化時にコンストラクタに引数を渡す.
+ SecondPageからFirstPageにデータを渡す場合, Navigator.pop()の第2引数にデータを渡す. Navigator.push()メソッドの戻り値から, async/awaitで同期的にデータを受け取る.

#### FirstPage -> SecondPage にデータを渡す

```
// FirstPage

Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) {
      return SecondPage('messageFromFirst'); // インスタンス化時のコンストラクタ引数としてデータを渡す
    },
    fullscreenDialog: true
  ),
);

// SecondPage

class SecondPage extends StatelessWidget {
  final String messageFromFirst;
  SecondPage(this.messageFromFirst);

  ...
}
```

#### SecondPage -> FirstPage にデータを渡す

```
// SecondPage

Navigator.pop<String>(context, 'SecondPageから戻った');


// FirstPage

onPressed: () async {
  var message = await Navigator.push(
    context,
    MaterialPageRoute(
      builder: (context) {
        return SecondPage();
      },
      fullscreenDialog: true,
    ),
  );
  print(message);
},
```


## 2.Named Routes機能の利用
+ 各画面にURLと同じ記法のパスをつけて管理する.
+ ルーティング定義は1ヶ所で行う.

### ルーティング定義

```
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => FirstPage(),
    '/second': (context) => SecondPage(),
  },
);
```

### FirstPage -> SecondPageは, pushNamed()を使用する

```
// FirstPage

onPressed: () {
  Navigator.pushNamed(context, '/second');
},
```

### SecondPage -> FirstPageは, pop()を従来どおり使用する


### 画面間のデータのデータの受け渡し
+ データを渡す方法は, 1種類.
+ データを受け取る方法は, 2種類.

#### データを渡す方法
+ pushNamed()メソッドのarguments引数でデータを指定

```
// FirstPage

Navigator.pushNamed(
  context,
  '/second',
  arguments: 'messageFromFirst',
);
```

#### データを受け取る方法

##### 1. ModalRouteクラスを使用する

```
// SecondPage

class SecondPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    var messageFromFirst = ModalRoute.of(context).settings.arguments;
    print(mesageFromFirst);
  }
}
```

##### 2. onGenerateRouteプロパティを使い, SecondPageのコンストラクタで渡す方法

```
// App

Widget build(BuildContext context) {
  return MaterialApp(
    title: 'Flutter Demo',
    theme: ThemeData(
      primarySwatch: Colors.blue,
    ),
    initialRoute: '/',
    routes: {
      '/': (context) => FirstPage(),
    },
    onGenerateRoute: (settings) {
      if (settings.name == '/second') {
        var messageFromFirst = settings.arguments;
        return MaterialPageRoute(
          builder: (context) {
            return SecondPage(messageFromFirst);
          },
        );
      }
      return null;
    },
  );
}
```

## Navigatorクラスのその他のメソッド

### maybePop()メソッド
+ ルートのスタックが残り1つの場合に役立つメソッド.
+ 残り1つになるまではpopする. 最後の1つの場合は,何もしない.
+ `Navigator.maybePop(context);`

### canPop()メソッド
+ ルートのスタックが残り1つの場合に警告を出したい場合に使える.
```
if (!Navigator.canPop(context)) {
  // TODO 警告表示など
} else {
  Navigator.pop(context);
}
```

### pushReplacement()メソッド / pushReplacementNamed()メソッド
+ FirstPage -> SecondPage -> ThirdPage と画面遷移するパターンを考える.
+ 「SecondPage -> ThirdPage」の画面遷移時に, pushReplacement()またはpushReplacementNamed()を使用した場合, pop()時にFirstPageに1つ跨ぎで画面遷移が戻る.
+ 画面遷移のルーティングが, 「FirstPage -> SecondPage -> ThirdPage」から「FirstPage -> ThirdPage」に置き換わる.

### popAndPushNamed()メソッド
+ FirstPage -> SecondPage -> ThirdPage　と画面遷移するパターンを考える.
+ 「FirstPage -> SecondPage -> ThirdPage」とThirdPageに遷移後に, `Navigator.popAndPushNamed(context, '/');`とする.
+ UIスタックが「FirstPage -> SecondPage -> FirstPage」となる. (ThirdPageがUIスタックから消える)

### pushAndRemoveUntil()メソッド / pushNamedAndRemoveUntil()メソッド
+ FirstPage -> SecondPage -> ThirdPage　と画面遷移するパターンを考える.
+ 「FirstPage -> SecondPage -> ThirdPage」とThirdPageに遷移後に, pushAndRemoveUntil()またはpushNamedAndRemoveUntil()を呼び出す.
+ `Navigator.pushNamedAndRemoveUntil(context, '/', (Route<dynamic> route) => false);`
+ ThirdPageからFirstPageに画面遷移して, UIスタックがFirstPageだけになる(SecondPageとThirdPageが消える)
+ 第3引数には`RoutePredicate`を指定する(クロージャー). このクロージャーの戻り値がbool型で,削除しない条件を指定する. (今回の場合, 必ずfalseを返しているので全部消える)
+ 第3引数で指定したルートまでpopして, 第2引数のルートに遷移する. 

#### 例1
1. FirstPage -> SecondPage -> ThirdPage -> FourthPage と遷移する. (UIスタック)
2. FourthPageで`Navigator.pushNamedAndRemoveUntil(context, '/third', ModalRoute.withName('/'));`を実行する.
3. UIスタックが 「FirstPage -> ThirdPage」になる. (FourthPageからThirdPageに遷移し, ThirdPageより親側の画面の中で, 第3引数でtrueより根に近い画面達が残る.)

#### 例2
1. FirstPage -> SecondPage -> ThirdPage -> FourthPage と遷移する. (UIスタック)
2. FourthPageで`Navigator.pushNamedAndRemoveUntil(context, '/third', ModalRoute.withName('/second'));`を実行する.
3. UIスタックが 「FirstPage -> SecondPage -> ThirdPage」になる.

#### 例3
1. FirstPage -> SecondPage -> ThirdPage -> FourthPage と遷移する. (UIスタック)
2. FourthPageで`Navigator.pushNamedAndRemoveUntil(context, '/second', ModalRoute.withName('/'));`を実行する.
3. UIスタックが 「FirstPage -> SecondPage」になる.


### popUntil()メソッド
1. FirstPage -> SecondPage -> ThirdPage -> FourthPage と遷移する. (UIスタック)
2. FourthPageで`Navigator.popUntil(context, ModalRoute.withName('/second'));`を実行する.
3. UIスタックが 「FirstPage -> SecondPage」になる.


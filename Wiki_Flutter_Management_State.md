# 状態管理の基本
UIは「buildメソッドの戻り値」の結果によって決定され,<br>
「buildメソッドが状態を参照する」ことで,<br>
その時点でのUI構築結果を計算する.<br>
UIを動的に変化させたい場合は,<br>
状態を変更した上でbuildメソッドを呼び出しなおす(リビルドする)ことで実現する.<br>

## 「宣言的」なUI構築
+ 「UI=f(State)」の考え方に従う.
+ UIは常にbuildメソッドの戻り値によってのみ決定する.
+ すべてのUIパーツに対する操作は一度「状態を表す値の更新」という処理に一本化され, その上でbuildメソッドにより更新後の値が参照され, 画面全体が最新のものになる.

### メリット
+ どのような経緯があったとしても, 状態とbuildメソッドを確認すれば最終的に構築されるUIが明確になる.
+ UIを動的に変更するための経路が, 状態の変更とリビルドに一本化される.

## 状態管理手法
| 手法 | 公式/3rd | 説明 |
| :-- | :-- | :-- |
| StatefulWidget | 公式 | StateクラスとsetState()による方法 |
| InheritedWidget | 公式 | O(1)で子孫ウィジェットから参照する. dependOnInheritedWidgetOfExactType()とgetElementForInheritedWidgetOfExactType() |
| StreamBuilder| | 公式 | BLoC (Business Logic of Component)の基礎. デフォルトで非同期処理に対応. |
| Providerパッケージ | 公式認(3rd) | InheritedWidgetによる状態管理手法をラッピング |
| Reduxパターン | React系 | 一箇所で状態管理. データの更新方向が一方通行. |
| Riverpotパッケージ | 3rd | 状態管理手法を完全にFlutterの規則から切り離した独自の手法. React志向. 日本の開発だとこれが多い. |

## StatefullWidgetによる状態管理
+ StatufullWidgetを継承したウィジェットクラスは不変なオブジェクト(Stateless)
+ 必ず1対1でStateオブジェクトを生成するメソッドを持つ.
+ buildメソッドはStateオブジェクトが担当する.
+ Stateオブジェクトは, 状態を持つ(可変)であるため任意のフィールドに任意の値を保持, 更新できる.
+ 状態更新時のリビルドを発生させるにはStateオブジェクトが持つsetStateメソッドを呼び出す.
+ setStateメソッドには, 状態を変化させる処理を持った関数オブジェクトを渡す.

```
<StatefulWidget> --- <State>・・・状態管理
                        ↑
                  <ChildWidget>
                        ↑
                  <AncestorWidget>・・・setState()

-------------------------------------------------
<StatefulWidget> --- <State>・・・状態管理
       ↑                ↑
  this.child       widget.child・・・setState()
```

### コード例
```
// Widgetはいつ何時でも状態を持たない
class MyWidget extends StatefulWidget {
  const MyWidget({Key? key}) : super(key: key);

  @override
  State<MyWidget> createState() => _MyState();
}

// Stateオブジェクトが状態を持つ
class _MyState extends State<MyWidget> {
  // ユーザーが入力した文字列(状態)
  var inputText = '';

  @override
  Widget build(BuildContext context) {
    run MaterialApp(
        ...
    );
  }
}

// 以下, ...のどこか

// 状態変化
TextField(
  onChanged: (text) {
    // 入力内容が変化するたびに呼び出される
    inputText = text;
  }
),

~~

// 状態更新
setState(() => {

});

```

## InheritedWidgetによる状態管理
```
   <StatefulWidget> ---- <State>・・・状態管理
                            ↑ dependOnInheritedWidgetOfExactType() / getElementForInheritedWidgetOfExactType()
                    <InheritedWidget>
                       ↑         ↑
                     <UI_A>.     |
                                 |
                               <UI_*>

```

### InheritedWidgetの取得方法
| メソッドシンボル | 計算時間 | リビルド ｜ 戻り値 | 利用可能タイミング |
| :-- | :-- | :-- | :-- |
| findAncestorWidgetOfExactType | O(n) | x | Widgetのサブクラス | initState()呼び出し後 |
| dependOnInheritedWidgetOfExactType | O(1) | ⚪︎ | InheritedWidgetのサブクラス | - |
| getElementforInheritedWidgetOfExactType | O(1) | x | InheritedElementクラス | - |

### findAncestorWidgetOfExactType
+ 祖先に当たるWidgetを検索
+ 計算時間O(n)
+ `T? findAncestorWidgetOfExactType<T extends Widget>()`

### dependOnInheritedWidgetOfExactType
+ 祖先のInheritedWidgetを検索
+ 計算時間O(1)
+ `T? dependOnInheritedWidgetOfExactType<T extends InheritedWidget>()`

### getElementForInheritedWidgetOfExactType
+ 祖先のInheritedWidgetに対応するElementを取得
+ 計算時間O(1)
+ `Element<T extends InheritedWidget>? getElementForInheritedWidgetOfExactType()`

## StreamBuilderによる状態管理(BLoC)
+ BLoCクラスとしてロジックをUIと分離する.
+ BLoCでは, StreamControllerの*.sink.add()を用いて, streamに状態変数を書き込む.
+ BLoCでは, stream変数(Stream<T>)を外部公開する.
+ BLoCでは, stream変数を更新する非同期関数を定義しておく.



## Providerパッケージによる状態管理

## Riverpodパッケージによる状態管理
# Dart言語の基本
+
+

## 参考
+ DartPad: https://dartpad.dartlang.org/

## 勘所
### finalは宣言時に初期化しなくてもOK
```
final int number;
```

### lateはコンパイラの対象から外れる
+ 使用されるかわからない変数や初期化のコストが高い場合に効果的

### イミュータブルなList
```
final baseList = [0,1,2,3];
final fixedLengthList = List.umodifiable(baseList);
```

### タプル Record
+ イミュータブル
+ 名前付きフィールド
+ 位置フィールド

```
// 名前付きフィールド
final ({int price, String name}) record = (price: 300, name: 'tiny-tank');

// 位置フィールド
final (int price, String name) record = (300, 'tiny-tank');

// 名前付きフィールド + 位置フィールド
final record1 = (price: 300, name: 'tiny-tank', 34);
final (int age, { int: price, String: name }) record2 = redord1;
```

### dynamicよりObject?またはObjectを積極的に使用する
+ dynamicはコンパイラチェックが一切関与しない.

### カスケード記法
```
final sb = String.Buffer()
             ..write("Hello"); // StringBuffer()

print(sb.toString())
```

### スプレッド演算子
```
final list1 = [0,1,2,3];
final list2 = [-1, ...list1]; // [-1,0,1,2,3]
```



## 数値型
+ `int`と`double`は, `num`のサブタイプ.
```
// num
num one = 1;
one = 1.1;

/* string -> num -> string */

// int -> string
var one = int.parse('1');
assert(one == 1);

// double -> string
var onePointOne = double.parse('1.1');
assert(onePointOne == 1);

// 1 -> string
String oneAsStr = 1.toString();

// π -> string
String piAsStr = 3.14159.toStringAsFixed(2);
assert(piAsStr == '3.14');
```

# コレクション
+ 純粋な順序つくコレクションはListクラスのみ

## Listクラス
```
// 1
var list = <int>[];
list.add(100);
list.add(200);
list[1] = 101;
assert(list[0] == 100);
assert(list.elementAt(1) == 101);

// 2
var list_1 = <int>[];
var list_2 = List<int>();
List<int> list_3 = [];

// 3
var num_iter = Iterable<int>.generate(3).toList();
print(num_iter); // [0,1,2]

// 4
var str_iter = List<String>.generate(10, (i) => "a" + i.toString());
print(str_iter); // [a0,a1,a2]
```

## Set(LinkedHashSet)クラス
+ デフォルトでは, 順序付き
```
// 1
Set set = {};
set.add(1000);
assert(set.elementAt(0) == 1000);

// 2 SetとMapの注意
Set v1 = const {}; // Set
var v2 = const {}; // Map

// 3
Set<String> set_str_1 = const {};
var set_str_2 = const <String>{};

// エラー
var set_str_3 = const Set<String>();
```

## Map(LinkedHashMap)
```
// 1
var map = Map<String, int>();
map['foo'] = 100;
assert(map['foo'] == 100);

// 指定がない場合, nullが返る
assert(map['baz'] == null);
```

## Runes
+ Dart文字列は一連のUTF-16コード
+ 文字列内で32bitUnicode値を表現する特殊な構文
+ Runes = 4バイト

```
main() {
  var clapping = '\{1f44f}'; // 3bytes コードポイント -> Runes
  print(clapping); // 👏
  print(clapping.codeUnits);
  print(clapping.runes.toList());

  Runes input = Runes(
    '\u{2665} \u{1f605} \u{1f60e} \u{1f47b} \u{1f596} \u{1f44d}');

  print(String.fromCharCodes(input));
}
```

## Symbol
+ Flutterでは, Dartのリフレクション機能が使えない.
+ Function.apply()関数で名前付きパラメータを指定する場合に利用できる.
+ Symbolは`#`で始まる

```
// 1
var function = (String first, {String second, String third}) { 
  print(first + second! + third!);
};

Function.apply(function, ["a"], {#second: "b", #third: "c"});
```

## 関数

### 引数: 名前付きパラメータ 
```
void enableFlags({bool? bold, bool? hidden}) { ... }

enableFlags(bold: true, hidden: false); // bold: true, hidden: false
enableFlags(bold: true); // bold: true, hidden: null
```

### 引数: @requiredアノテーション
+ 指定制約をつける
```
const Scrollbar({
  Key key,
  @required Widget child,
});

Scrollbar(child: someWidget);
Scrollbar(key: key, child: someWidget);
```

### 引数: オプショナルパラメータ
```
void enableFlags(bool bold, [bool? hidden]) { ... };

enableFlags(true);
enableFlags(true, true);
```

### 引数: デフォルトパラメータ
```
void enableFlags({bool? bold = false, bool? hidden = false}) { ... };

enableFlags();
```

## 匿名関数 = Function型の関数オブジェクト
+ (引数の型 変数名) { return 戻り値; }
```
// 型推論
var hello = (name) { return `Hello, ${name}`; }
print(hello("dead"));

// 型推論に頼らない
String Function(String name) hello = (name) { return `Hello, ${name}!`; };
print(hello("line"));
```

## ジェネレータ
1. 同期ジェネレータ: Iterable型
2. 非同期ジェネレータ: Stream型

### ジェネレータのメリット
+ 遅延評価による1つの値生成のためメモリ効率が良い
+ 複雑な処理(繰り返しなど)を効率的に記述できる

### 同期ジェネレータ(Iterable)
```
Iterable<int> getRange(int start, int end) async {
  print('Called getRange()');
  for (int i = start; i < end; i++) {
    print('[Before] yield');
    yield i;
    print('[After] yield');
  }
}

main() {
  final numbers = getRange(0, 10);
  for (int val in numbers) {
    print('before print val');
    print(val);
    print('after print val');
  }
}
```

### 非同期ジェネレータ
```
// async/awaitを用いる基本パターン
Future<int> fetchElem(int val) {
  return Future.delayed(Duration(seconds: 1))
           .then((_) {
             return val * 2;
  });
}

Stream<int> fetchDouble(int start, int end) async* {
  for (int i = start; i < end; i++) {
    yield await fetchElem(i);
  }
}

// 再帰を用いるパターン(yield*を用いる)
Stream<int> fetchDoubleRecursive(int start, int end) async* {
  if (start < end) {
    yield await fetchElem(start);
    yield* fetchDouble(start + 1, end);
  }
}
```
+ 仕様としてストリームが開いている間ずっと値が流れる.

### StreamControllerを用いたStream操作
```
var controller = StreamController<int>();
var stream = controller.stream;
var subscription_1 = stream.listen(
    (data) => print(`listen_with_sub1: $data`),
    onError: (error) { /*エラー処理* print('[ERROR]' sub1 gets error.'},
    cancelOnError: false,
    onDone: () { /*完了したときに呼ばれる*/ print('[DONE] sub1 finish listening.'); }
);

var subscription_2 = stream.listen(
    (data) => print(`listen_with_sub2: $data`),
    onError: (error) { /*エラー処理*/ print('[DONE] sub2 gets error.'},
    cancelOnError: false,
    onDone: () { /*完了したときに呼ばれる*/ print('[DONE] sub2 finish listening.'); }
);

// ストリームに値を投入@別のどこかで実行
controller.sink.add(1);

// 待ち
await Future.delayed(Duration(seconds: 1));
subscription_1.cancel();
subscription_2.cancel();

// ストリームを閉じる
controller.close();
```

## Future
+ 非同期処理の結果を含めた状態を管理するクラス
```
// 1
Future<User> fetchUser(int userId) { ... }

// 2 
Future<Company> fetchCompany(int companyId) { ... }

print('1');

repository.fetchUser(100).then((User user) {
  // 成功した処理
  print('3');
  return repository.fetchCompany(User.companyId);
}).then((Company company) {
  // 成功した処理
  print('4');
}).catchError((error) {
  // エラー処理
  print('4');
}).whenComplete(() {
  print('5');
});

print('2');
```

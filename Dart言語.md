# Dart言語の基本
+
+

## 参考
+ DartPad: https://dartpad.dartlang.org/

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

## 純粋な順序付きコレクションはListクラスのみ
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


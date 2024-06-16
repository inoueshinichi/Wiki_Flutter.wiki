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


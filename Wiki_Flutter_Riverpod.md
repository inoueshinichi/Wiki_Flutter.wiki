# Riverpodによる状態管理

## 参考
+ 
+ 

## Riverpod パッケージ
+ 依存性の注入によるサービスロケータパターン

### 主機能
| 機能 | 内容 |
| :-- | :-- |
| Provider | 状態のキャッシュ |
| RefとWidgetRef | 状態の提供 |
| ConsumerWidget | 状態を使う |
+ ConsumerWidgetのbuild()メソッドの引数は, WidgetRefが渡されて, それを介して状態を取得する.
+ Providerの状態が変化するとbuild()メソッドが再度呼び出される.

## 最小構成のRiverpod
```
final greetProvider = Provider((ref: Ref) {
  return 'Hello Flutter';
});

class MyTestPage extends ConsumerWidget {
  const MyTestPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final greet = ref.watch(greetProvider);
    return Center(child: Text('${greet}');
  }
}
```

## NotifierとNotifierProviderを用いたRiverpod
+ build()メソッドで初期値を与える
+ 任意の更新関数を定義する
+ 状態変数はstate
```
// Provider
class CounterNotifier extends Notifier<T> {
  @override
  T build() => 0; // 初期値
  
  // 更新関数
  void increment() {
    state = state + 1;
  }
}

// NotifierProvider
final counterNotifierProvider = NotifierProvider<CounterNotifier, int>() { return CounterNotifier(); });

// Consumer
class MyTestPage extends ConsumerWidget {
  const MyTestPage({super.key, required this.title});
  
  final String title;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final counter = ref.watch(counterNotifierProvider);
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: Text(title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text("You have pushed the button this many times"),
            Text('$counter',
                 style: Theme.of(context).textTheme.headlineMedium,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          ref.read(counterNotifierProvider.notifier).increment();
        },
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```


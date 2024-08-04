# Providerによる状態管理
+ Google標準
+ Googleもメインでこの方法を利用している

## Providerの適用スコープ
```
void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),
    ),
  );
}
```

## Providerへのアクセス
| Method | Content |
| :-- | :-- |
| ref.watch(SomeProvider) | 値の変化を監視. 値が変化したら対象のWidgetをリビルド. |
| ref.read(SomeProvider) | 値を監視せず, その時のProviderにアクセスして値を参照. リビルドはしない. |
| ref.listen(SomeProvider, (prev, next) { ... }) | 値の変化を監視をする. リビルドはしない. |

```
// ref.watch
Consumer(
  builder: (BuildContext context, WidgetRef ref, Widget child) {
    ref.watch(SomeProvider);
  },
);

// ref.read
Consumer(
  builder: (BuildContext context, WidgetRef ref, Widget child) {
    ref.read(SomeProvider);
  },
);

// ref.listen
Consumer(
  builder: (BuildContext context, WidgetRef ref, Widget child) {
    ref.listen(SomeProvider, (pref, next) {
      ...
    },
  ),
);
```

## Providerへのアクセス時に使用するクラス
| Widget | Content |
| :-- | :-- |
| StatelessWidget | - |
| Consumer | Providerアクセスの最小単位 |
| ConsumerWidget | StatelessWidget + Consumer. Widget全体がリビルド対象になるので注意. |
| StatefulWidget | - |
| State<StatefulWidget> | - |
| ConsumerState<StatefulWidget> | - |


### Stateless系
#### StatelessWidget & Consumer
```
class SomeStatelessWidget extends StatelessWidget {
  const SomeStatelessWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return Consumer(
      builder: (BuildContext context, WidgetRef ref, Widget child) {
        return Text(ref.watch(SomeProvider));
      },
    ); // Consumer
  }
}
```

#### ConsumerWidget
+ Widget全体がリビルド対象になるので注意.
+ 一部だけリビルドで再描画する場合は, 個別にConsumerを使う方針がベスト.
```
class SomeConsumerWidget extends ConsumerWidget {
  const SomeConsumerWidget({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    ~~~
    ref.watch(SomeProvider); // 値の変化を監視. 値が変化したらSomeConsumerWidget全体をリビルド
    ~~~
    ref.read(SomeProvider); // 値を監視せず, その時点のProviderが提供する状態にアクセスする. リビルドしない.
  }
}
```

### Stateful系
#### StatefulWidget & State
```
class SomeStatefulWidget extends StatefulWidget {
  const SomeStatefulWidget({super.key});
  
  @override
  State<SomeStatefulWidget> createState() => SomeState;
}

class SomeState extends State<SomeStatefulWidget> {
  
  @override
  void initState() {
    super.initState();
  }
  
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
  }
  
  @override
  void didUpdateWidget(SomeStatefulWidget oldWidget) {
    super.didUpdateWidget(oldWidget)
  }
  
  @override
  void dispose() {
    super.dispose();
  }
  
  @override
  Widget build(BuildContext context) {
    return Consumer(
      builder: (BuildContext context, WidgetRef ref, Widget child) {
        return Text(ref.watch(SomeProvider);
      },
    );
  }
}
```

#### ConsumerState
+ 元々のStateクラスによる状態管理
+ Providerによる状態管理
+ 上記の2つの状態管理手法が混ざる
```
class SomeStatefulWidget extends StatefulWidget {
  const SomeStatefulWidget({super.key});
  
  @override
  ConsumerState<SomeStatefulWidget> createState() => SomeConsumerState;
}

class SomeConsumerState extends State<SomeStatefulWidget> {
  const SomeConsumerState({super.key});
  
  @override
  void initState() {
    super.initState();
    ref.read(SomeProvider);
  }
  
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
  }
  
  @override
  void didUpdateWidget(SomeStatefulWidget oldWidget) {
    super.didUpdateWidget(oldWidget);
  }

  @override
  void dispose() {
    super.dispose();
  }
  
  @override
  Widget build(BuildContext context, WidgetRef ref, Widget child) {
    return Text(ref.watch(SomeProvider);
  }
}
```

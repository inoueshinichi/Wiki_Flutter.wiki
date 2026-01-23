# Flutterにおける状態管理

## 状態管理手法
+ Riverpod
+ Redux


## Reduxパターン
### プラグイン(パッケージ)
+ redux
+ flutter_redux

### Reduxの3原則
1. 状態(state)は, アプリケーション内に一つだけにする.
2. 状態(state)は, Immutable.
3. 状態(state)は, 副作用がない純粋関数(reducer)を通してのみ, 新たな状態(state)として更新できる.

### 状態(state)
+ ルートState名は, AppState. ※ 慣習的
+ Flutterでは, AppStateクラスを作成して様々なStateをコンポジットとして運用するシングルトンクラスを作る.

```
@immutable
class AppState {
  const AppState({...});
}
```

### 状態更新関数(reducer)
+ 指示(action)毎に状態(state)を更新する役割.
+ 指示(action)の種類によって異なる処理を行い, 更新した新たなstateインスタンスを戻り値として返す.
+ 引数は, 状態(state)と指示(action)の2つ.

### 指示(action)
+ 状態(state)の変更を指示するもの. 列挙型やclass方など様々. 
+ Flutterではシングルトンクラスであり, Viewからのユーザー入力を保持したインスタンスをactionとする.

### データストア(store)
+ 状態や更新関数を管理するクラス. AppStateやReducerを保持する.
+ Reduxでは, 中心となる役割. Reduxに該当するクラスのメソッドを大量に呼び出すことになる.
+ store.dispatch(action)で, stateの変更を指示する.
+ store.onChange.listen(listener)でUIに状態変更を知らせる.
+ flutter_reduxプラグインでは, これを呼ばずにStoreProviderウィジェットで実装する.
+ onChangeの他にonPause,onResume,onCancelで後処理を実行する.

### 前処理(middleware)
+ reducer実行前にいれる処理
+ 複数のmiddlewareを登録できる
+ 副作用のある処理である非同期処理を記述する場所でもある

### データフロー図
```
    ----------------------
    |                    ↓
    |            -----[Store]-----
 [Action]       |        ↓       |
    |           | |→[Middleware] |
    |           | |      ↓       |
  [View]        | |  [Reducer]   |
    ↑           | |      ↓       |
    |           | ----[State]    |
    |           ---------|--------
    |                    |
    ----------------------
```

### コード例
```
// State
@immutable
class AppState {
  final bool isLoading;
  final int counter;

  const AppState({
    this.isLoading = false,
    this.counter = 0,
  });

  AppState copyWith({ bool isLoading, int counter }) {
    return AppState(
      isLoading : isLoading ?? this.isLoading,
      counter : counter ?? this.counter
    );
  } // copyWith

  @override
  int get hashCode => isLoading.hashCode ^ counter.hashCode;

  @override
  bool operator == (object other) =>
    identical(this, other) ||
    other is AppState &&
    runtime == other.runtime &&
    isLoading == other.isLoading &&
    counter == other.counter;

  @override
  String toString() {
    return `AppState(counter: $counter, isLoading: $isLoading)`;
  }
} // AppState


// Action
class LoadingAction {}
class LoadCompleteAction {}
class CountUpAction {
  final int counter;
  const CountUpAction(this.counter);
}
class CountUpSuccessedAction {
  final int increaseCount;
  const CountUpSuccessedAction(this.increaseCount);
}

// Reducer
AppState appStateReducer(AppState state, action) {
  return AppState(
    isLoading: loadingReducer(state.isLoading, action),
    counter: counterReducer(state.counter, action),
  );
}

// Actionクラスで戻り値のtrue/falseが決まる
final loadingReducer = combineReducers<bool>([
  TypedReducer<bool, LoadingAction>((state, action) => true),
  TypedReducer<bool, LoadCompleteAction>((state, action) => false),
]);

final counterReducer = combineReducers<int>([
  TypedReducer<int, CountUpSucceededAction>((state, action) {
    int increaseCount = action.increaseCount;
    return state + increaseCount;
]);

// Store
// ライブラリ内でStoreクラスが用意されているので, それをWidget内でインスタンス化する.
// reducerやmiddlewareプロパティでそれぞれの初期状態を指定できる.
class TopPage extends StatelessWidget {
  final CountRepositiory _repository;
  final Store<AppState> store;

  TopPage(this._repository)
    : store = Store<AppStore>(
      appStateReducer,
      initialState: const AppState(),
      middleware: counterMiddleware(_repository),
  );

 ~~略~~

} // UI widget

// Middleware
// 非同期処理の呼び出しをする
// CountRepositoryクラスのfetch()メソッドが成功すると, その結果とともに
// CountUpSuccededActionクラスをdispatchして, 成功/失敗にかかわらず
// LoadCompleteActionをReducerに渡す.

List<Middleware<AppState>> counterMiddleware(CountRepository repository) {
  return [
    TypedMiddleware<AppState, CountUpAction>(_fetch(repository))
  ];
} // counterMiddleware

void Function(Store<AppState> store,
              CountUpAction action,
              NextDispatch next) {
  return (store, action, next) {
    next(action);
    next(LoadingAction());

    // 非同期
    repository.fetch().then((increaseCount) {
      store.dispatch(CountUpSuccededAction(increaseCount));
    }).catchError((error) {
      print(error);
    }).whenComplete(() {
      next(LoadingCompleteAction());
    });
 };
}

// UI
// UIでリスナーを購読・解除するのが通常のReduxパターン.
// しかし, flutter_reduxプラグインは, 違う仕組みで動く.
// 自分で購読と解除をする必要がない.
// 階層の最上位でStoreProviderウィジェットをインスタンスして, storeに渡す.
class TopPage extends StatelessWidget {
  final CountRepository _repository;
  final Store<AppState> store;

  TopPage(this._repository)
    : store = Store<AppState>(
      appStateReducer,
      initialState: const AppState(),
      middleware: counterMiddleware(_repository)
  );
  
  @override
  Widget build(BuildContext context) {
    return StoreProvider(
      store: store,
      child: Stack(
        children: <Widget>[
          Scaffold(
            appBar: AppBar(
              title: const Text("Redux"),
            ),
            body: Column(
              mainAxisAlignment: MainAxisAlignment.SpaceEvenly,
              children: <Widget>[
                _WidgetA(),
                _WidgetB(),
                _WidgetC(),
              ],
            ), // Column
          ),
          const LoadingWidget4(),
      ],
    ),
  ); // StoreProvider
}

class _WidgetA extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    print("called _WidgetA #build()");
    return Center(
      child: StoreConnector<AppState, int>(
        converter: (store) => store.state.counter,
        builder: (context, counter) {
          return Text(
            `$counter`,
            sty;e: Theme.of(context).textTheme.headlineMidium,
          );
        },
      ),
    );
  }
} // _WidgetA

class _WidgetB extends StatelessWidget {
  ...
}

class _WidgetC extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    print("called _WidgetC #build()");
    return ElevatedButton(
      onPressed: () {
        var store = StoreProvider.of<AppState>(context);
        store.dispatch(CountUpAction(store.state.counter));
      },
      child: Icon(Icons.add),
    );
  }
} // _WidgetC

class LoadingWidget4 extends StatelessWidget {
  const LoadingWidget4();

  @override
  Widget build(BuildContext context) {
    return StoreConnector<AppState, bool>(
      distinct: true,
      converter: (store) => store.state.isLoading,
      builder: (context, isLoading) {
        return (isLoading)
          ? const DecoratedBox(
              decoration: BoxDecoration(
                color: Color(0x44000000),
              ),
              child: Center(
                child: CircularProgressIndicator(),
              ),
            )
          : const SizedBox.shrink();
      },
    );
  } // build
} // LoadingWidget4


```
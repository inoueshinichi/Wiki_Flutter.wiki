# Flutterで使用する主要なUIウィジェット
+ Flutter Studio: https://flutterstudio.app/
+ Dart Pad: https://dartpad.dev

## 参考
+ 
+ 

## BuildContext
+ 対応するウィジェットのツリーを管理するインスタンス

## AppBar
```
* leading
* actions
| ◯ [title] [◯,◯] |
| [   button    ] |
```

## ボタン系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| TextButton | - | - |
| ElevatedButton | - | - |
| IconButton | - | - | - |
| FloatingActionButton | - | - |
| RawMaterialButton | - | - |
| PopupMenuButton | PopupMenuEntry, PopupMenuItem | - |

## 入力系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| TextField | 値管理は, TextEditingControllerで行う. | - |
| CheckBox | - | - |
| Switch | - | - |
| Radio | - | - |
| Slider | - | - |
| DropdownButton | 各アイテムはDropdownMenuItemを使う | - |

## ダイアログ系
+ showDialog関数: `showDialog(...).then<void>(...)`
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| AllertDialog | - | - |
| SimpleDialog | - | - |

## レイアウト系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| Row | - | - |
| Column | - | - |
| Center | - | - |
| Align | - | - |
| Pandding | - | - |

## コンテナ系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| Container | - | - |
| SizedBox | - | - |
| PrefferedSize | - | - |

## ナビゲーター系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| BackButton | - | - |
| ButtonNavigationBar | - | - |
| ButtonNavigationItem | - | - |

## リスト系
| 名前 | 機能  | URL |
| :-- | :-- | :-- |
| ListView | - | - |
| ListTitle | - | - |

### ListView
```
ListView(
  shrinkWrap: bool,
  padding: <EdgeInsets>,
  children: <Widget>[...],
)
```

### ListTitle
```
ListTitle(
  leading: <Icon>,
  title: <Widget>
  selected: bool,
  onTap: () => ...,
  onLongPress: () => ...,
)
```

## SingleChildScrollView
+ 一つのWidgetを内部に持たせるコンテナ.
+ そのWidgetの幅に応じて, 自動的にスクロール表示できる.

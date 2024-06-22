# Flutterで使用する主要なUIウィジェット
+ Flutter Studio: https://flutterstudio.app/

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


# Dart/Flutterによるネットワークアクセス方法

## 参考
+ 
+ 


## HttpClientクラス
```
import 'dart.io';

HttpClientRequest httpCliReq = await HttpClient();

// Httpアクセスは, *.get()を使う
httpCliReq.get('host', port, 'URL/path');

// Httpsアクセスは, *.getUrl()を使う
final Uri uri = Uri.parse('your_uri');
httpCliReq.getUrl(uri);

httpCliReq.close();
```

## httpライブラリ?
+ Rest API (GET, POST, PUT, DELETE)
```
http.get(Uri.https('${ドメイン}'、'${パス}', /*クエリ*/{ <Map> });
http.post(Uri.https('${ドメイン}'、'${パス}', /*ボディ*/ body: /*クエリ*/{ <Map> });
http.put(Uri.https('${ドメイン}'、'${パス}', /*ボディ*/ body: /*クエリ*/{ <Map> });
http.delete(Uri.https('${ドメイン}'、'${パス}', /*ボディ*/ body: /*クエリ*/{ <Map> });
```


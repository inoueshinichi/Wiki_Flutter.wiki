# Dart/Flutterによるネットワークアクセス方法

## 参考
+ 
+ 


## HttpClientRequest
+ HttpClientクラスを用いる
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

## HttpClientResponse
+ HttpClientResponseクラスからUTF-8形式のコンテンツを得る
+ サーバーから送られてきたコンテンツを取り出す際は, エンコーディングを揃えるが実質UTF-8
+ `Stream<String> <HttpClientResponse>.transform(utf8.decoder).join()`
+ UTF-8からUTF-16

```
import 'dart:convert';
import 'dart:io';

void getData() async {
  var http = await HttpClient();
  HttpClientRequest httpCliReq = await http.get(`home.tiny-tank.jp`, 80, '/your/url/path');
  HttpClientResponse httpCliRes = await httpCliReq.close();
  final Stream<String> stream = await httpCliRes.transform(utf8.decoder).join();

}
```

## application/json; charset=utf-8によるHTTP通信
+ HttpClient
+ HttpClientRequest
+ HttpClientResponse
```
class Album {
  final int id;
  final String title;
  final int userId;
  
  Album({
    required this.id,
    required this.title,
    required this.userId
  });
  
  // factory
  factory Album.fromJson(Map<String, dynamic> json) {
    return Album(id: json['id'] as int,
                 title: json['title'] as String,
                 userId: json['userId'] as int);
  }
}
```

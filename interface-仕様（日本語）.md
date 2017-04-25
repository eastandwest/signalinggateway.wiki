# これは何？

SSGのインタフェース仕様を定めたもの。SSGは、内部的にマイクロサービスアーキテクチャーとなっており、以下の4つのマイクロサービスで構成されている。

* Profile Manger
  - デバイスのプロファイル情報を格納。起動時に ``conf/profile.yaml`` を読み込む（初回起動時には、uuidを自動生成し、yamlの中に保存する）
* Signaling Controller
  - SkyWayとJanusのシグナリングメッセージを制御する
* DataChannel Controller
  - JanusのDataChannelと3rd partyアプリ間のデータ通信を制御する
* SSG Manager
  - SSGの全体情報を管理する。Webインタフェースを持つ

これらのインタフェースをまとめたもの、なお、内部インタフェースにはRESTが用いられている。

# インタフェース定義

## browser interface

browser interfaceからは、 Signaling Controller で処理されるシグナリングメッセージと、Plugin Connector(DataChannel Controllerの内部オブジェクト）で処理されるデータチャネル経由での制御メッセージの二つのインタフェースを持つ。

* シグナリングメッセージ

skywayのインタフェースがそのまま利用される（ただし、 ``connect()`` のserializationは ``none` のみ）。例えば、データチャネルを結ぶ場合は、

```
const peer = new Peer()
const conn = peer.connect('PEERID', {serialization: 'none'})
conn.on('connect', () => conn.send('hello world'))
```

となる。

* 制御メッセージ

デバイスのプロファイル取得およびカメラストリームの取得要求の二つ。

**プロファイル取得**

request

DataChannelを用い、 ``SSG:profile/get`` を送信する。

response

``fetch('http://localhost:PORT_PROFILE_MANAGER/profile')`` した後、response(PROFILE_OBJECT)を以下のフォーマットに接頭辞 SSG: を付与して、
以下のJSON serializeしたものが返される。

```
{
  "type": "response",
  "target": "profile",
  "method": "get",
  "status": 200,
  "body" : PROFILE_OBJECT
}
```


**ストリーム取得**

request

DataChannelを用い、 ``SSG:stream/start,MYPEERID`` を送信する。

response

``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/stream?method=start')`` して実行。返信は、以下をserializeして接頭辞 SSG: を付与

```
{
  "type": "response",
  "target": "stream",
  "method": "start",
  "status": 200 
}
```


**ストリーム停止**

request

DataChannelを用い、 ``SSG:stream/stop`` を送信する。

response

``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/stream?method=stop')`` して実行。返信は、以下をserializeして接頭辞 SSG: を付与

```
{
  "type": "response",
  "target": "stream",
  "method": "stop",
  "status": 200 
}
```

## 3rd party interface

デバイス内の3rd partyアプリとのインタフェース。ExtInterface Connector（DataChannel Controllerから呼ばれる）とtcp 15000で接続する。バイナリーインタフェース

* ブラウザとのデータ送受信

ブラウザ -> 3rd party

```
[handle_id(uint64)]+[Binary Data]
```

3rd party -> ブラウザ

```
[handle_id(uint64)]+[Binary Data]
```

基本的にはrequest & responseの形態となっており、ブラウザから渡された handle_id を付与してデータを返す形のメッセージ形式となる。ただし、

0x00000000 は、以下に示す制御メッセージとして、0xffffffff は、接続中の全ブラウザに対してメッセージを送るhandle_idとして用いられる。

* 制御メッセージ

上述の通り、handle_id 0x00000000 を付与すると制御メッセージとして扱われる。現状サポートしているのは、skyway2 room apiへのjoin&leave

**room join**

request

```
0x00000000 + new Buffer('SSG:room/join,ROOM_NAME')
```

response

``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/room?method=join')`` して実行。その結果に基づき、
``0x00000000``の後に、以下の　JSON文字列が返される

```
{
  "type": "response",
  "target": "room",
  "method": "user_join",
  "status": 200,
  "body": {
    "src": "JOINED PEER ID",
    "roomName": "ROOM NAME",
    "ssg_peerid": "SSG PEER ID"
  }
}
```

**room leave**

request

```
0x00000000 + new Buffer('SSG:room/leave,ROOM_NAME')
```

response

``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/room?method=leave')`` して実行。その結果に基づき、
``0x00000000``の後に、以下の　JSON文字列が返される

```
{
  "type": "response",
  "target": "room",
  "method": "user_leave",
  "status": 200,
  "body": {
    "src": "LEFT PEER ID",
    "roomName": "ROOM NAME",
    "ssg_peerid": "SSG PEER ID"
  }
}
```

## management interface

http://:3000のREST IF。GETのみサポート

GET
* /profile -> profile情報（json）
  - ``fetch('http://localhost:PORT_PROFILE_MANAGER/profile')``
* /sessions -> session情報(json)
  - ``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/sessions')``
* /session/:id -> 特定IDのセッション情報
  - ``fetch('http://localhost:PORT_SIGNALING_CONTROLLER/session/:id')``


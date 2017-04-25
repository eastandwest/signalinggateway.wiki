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

これらのインタフェースをまとめたもの、外部インタフェースと内部インタフェース（redisを用い、内部連携する）の二つ

# 外部インタフェース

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

内部的に、Profile Managerよりデータを取得した後、接頭辞 SSG: を付与して、以下のJSON文字列が返される。

```
{
  "type": "response",
  "target": "profile",
  "method": "get",
  "body" : PROFILE_OBJECT
}
```

**ストリーム取得**

request

DataChannelを用い、 ``SSG:stream/start,MYPEERID`` を送信する。

response

なし

**ストリーム停止**

request

DataChannelを用い、 ``SSG:stream/stop`` を送信する。

response

なし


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

``0x00000000``の後に、以下の　JSON文字列が返される

```
{
  "type": "response",
  "target": "room",
  "method": "user_join",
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

``0x00000000``の後に、以下の　JSON文字列が返される

```
{
  "type": "response",
  "target": "room",
  "method": "user_leave",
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
/profile -> profile情報（json）
/sessions -> session情報(json)
/session/:id -> 特定IDのセッション情報

# 内部インタフェース

各マイクロサービス間は、redisによりメッセージングされる

## channel name

* Profile Manager : PROFILE_MANAGER
* Signaling Controller : SIGNALING_CONTROLLER
* Plugin Connector : PLUGIN_CONNECTOR
* ExtInterface Connector : EXTINTERFACE_CONNECTOR
* SSG Manager: SSG_MANAGER

## redis フォーマット

以下のJSON文字列となる


```
{
  "src": "SRC_CHANNEL_NAME",
  "dst": "DST_CHANNEL_NAME",
  "type": "request or response",
  "transaction_id" : "TRANSACTION ID",
  "payload" : "PAYLOAD OBJECT"
}
```

なお、redisの通信部は ssgbus オブジェクトとして抽象化され

```
const ssgbus = new SSGBUS("SRC_CHANNEL_ID")
ssgbus.send(dstchannelid, data)
  .then(payload => console.log(payload))
```

といった形で使われる

## payload format

* profile/get

source: Plugin Connector or SSG Manager
destination : Profile Manager

request

```
{
  "target": "profile",
  "handle_id": handle_id,
  "method": "get"
}
```

response

```
{
  "target": "profile",
  "handle_id": handle_id,
  "status": 200
  "body": PROFILE_OBJECT
}
```

* stream/start

source: Plugin Connector
destination : Signaling Controller

request

```
{
  "target": "stream",
  "method": "start",
  "peerid": "SRC_PEERID"
}
```

response

N/A

* stream/stop

source: Plugin Connector
destination : Signaling Controller

request

```
{
  "target": "stream",
  "method": "stop",
  "peerid": "SRC_PEERID"
}
```

response

N/A

* room/join

source: ExtInterface Connector
destination : Signaling Controller

request

```
{
  "target": "room",
  "method": "join",
  "name": "ROOM_NAME"
}
```

response

```
{
  "target": "room",
  "status": 200
  "body": USER_JOIN_RESPONSE_OBJECT
}
```

room join response object

* room/leave

source: ExtInterface Connector
destination : Signaling Controller

request

```
{
  "target": "room",
  "method": "leave",
  "name": "ROOM_NAME"
}
```

response

```
{
  "target": "room",
  "status": 200
  "body": USER_LEAVE_RESPONSE_OBJECT
}
```

## sessions/get

source: SSG Manager
destination : Signaling Controller

request

```
{
  "target": "sessions",
  "method": "get"
}
```

response

```
{
  "target": "sessions",
  "status": 200
  "body": SESSIONS_OBJECT
}
```

## sessions/get/:id

source: SSG Manager
destination : Signaling Controller

request

```
{
  "target": "session",
  "method": "get",
  "id": "SESSION_ID"
}
```

response

```
{
  "target": "session",
  "status": 200
  "body": SESSION_OBJECT
}
```




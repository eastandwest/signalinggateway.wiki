# External

## Janus Gateway --- Plugin Connector

**Binary encapsulation**

### Data to 3rd party app

```
@param {uint64} handle_id - handle_id for the DataChannel session. Assigned by Janus Gateway
@param {*} data - arbitrary data
```

### Control message to SSG

```
@param {uint64} handle_id - handle_id for the DataChannel session. Assigned by Janus Gateway
@param {string} message - control message start with 'SSG:'
```

### Control message

- stream

start and stop media stream from Janus

**request**

|method|message|parameter|
|---|---|---|
|start|SSG:stream/start,&lt;src&gt;|@param {string} src - source peer id|
|stop|SSG:stream/stop|N/A|

**response**

not implemented yet.

- profile

get profile data from SSG

**request**

|method|message|parameter|
|---|---|---|
|get|SSG:profile/get|N/A|

**response**

```
{
  "type": "response",
  "target": "profile",
  "method": "get",
  "body": <object below>
}
```

response body

```
@property {string} name - device name
@property {string} uuid - device uuid
@property {string} peerid - SSG peerid
@property {object[]} topics - collection of topics
@property {string} topic.name - name of topic (e.g. UUID/temperature)
@property {string} topic.title - title of topic (e.g. temperature)
@property {string} topic.type - json|number|string
@property {object[]} topic.properties -  when type is json, properties of json message will be described here
@property {string} topic.property.name - name of property
@property {string} topic.property.description - description of property
```

## 3rd party app --- ExtInterface Connector

**Binary encapsulation**

### Data to Peer

```
@param {uint64} handle_id - handle_id for the DataChannel session. Assigned by Janus Gateway
@param {*} data - arbitrary data
```

### Control message to SSG

```
@param {uint64} handle_id - 0x0000000000000000
@param {string} message - control message. In request, it is starting with 'SSG:'
```

### Control message

- room

join and leave room (only mesh room is supported)

**request**

|method|message|parameter|
|---|---|---|
|join|SSG:room/join,&lt;roomName&gt;|@param {string} roomName - room name|
|leave|SSG:room/leave,&lt;roomName&gt;|@param {string} roomName - room name|

**response**

JSON serialized object shown below

* user_join

```json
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

* user_leave
```json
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

# Internal

## Connector --- Controller

```
@property {string} type - "data" or "control"
@property {string} handle_id - hex transformed handle_id (16bytes)
@property {object|binary} payload - when type is 'control', this is ctrl - redis format object.
```

## Controller --- redis

* subscribed topic

|name|topic|
|---|---|
|SignalingController|CONTROLLER_SIGNALING|
|DataChannelController|CONTROLLER_DATACHANNEL|
|ProfileManager|MANAGER_PROFILE|

* message format

```
@property {string} type - "request" or "response" or "notify"
@property {string} target - "stream" or "room" or "profile"
@property {string} method - "start"|"stop"|"join"|"leave"|"user_join"|"user_leave|peerid_connect"
@property {*} body - arbitrary data
```
# overview

The feature to response meta data of SSG.

# interface

* request

send `SSG:profile/get` from browser via data channel

* response

```json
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

## sequence 

1. load `profile.conf` on init stage. and subscribe `MANAGER_PROFILE`. At the 1st time, Manager make uuid. Then set it to profile.yaml.
2. when skyway connection established, skyway connector will emit `notify` message to above topic.
3. on received above message, ProfileManager will store `peerid`
4. when DataChannelController received `SSG:profile/get` message, it will emit `request profile` message to `MANAGER_PROFILE`
5. on received above message, ProfileManager will response `profile object` to `CONTROLLER_DATACHANNEL`
6. on received above message, DataChannelController will relay above message to client via DataChannel
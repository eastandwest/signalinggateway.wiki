# External

## Janus Gateway -> Plugin Connector

Binary encapsulation

### Data to 3rd party app

```
@param {uint64} handle_id - handle_id for the DataChannel session. Assigned by Janus Gateway
@param {*} data - arbitrary data
```

### Control packet to SSG

```
@param {uint64} handle_id - handle_id for the DataChannel session. Assigned by Janus Gateway
@param {string} message - control message start with 'SSG:'
```

### Control message

- stream
 - start and stop media stream from Janus

**request**

|method|message|parameter|
|---|---|---|
|start|SSG:stream/start,<src>|@param {string} src - source peer id|
|stop|SSG:stream/stop|N/A|

**response**

not implemented yet.

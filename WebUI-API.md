> [!IMPORTANT] 
> WebUI and stream authentication will be enabled by default to prevent unintentional access. 
> 
> Please see the [Authentication](https://github.com/mrlt8/docker-wyze-bridge/wiki/Authentication) page for more information.


## Camera/Streams

### Stream state/details

```text
http://localhost:5000/api
http://localhost:5000/api/<camera-name>
http://localhost:5000/api/<camera-name>/state
```


### Start/Stop Stream

```text
http://localhost:5000/api/<camera-name>/start
http://localhost:5000/api/<camera-name>/stop
```

### Enable/Disable Stream

```text
http://localhost:5000/api/<camera-name>/enable
http://localhost:5000/api/<camera-name>/disable
```

### Camera controls/commands

(see [Camera Commands](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Commands#topics) page for available commands)

Get value:
```text
http://localhost:5000/api/<cam-name>/<topic>
```

Set value:
```text
http://localhost:5000/api/<cam-name>/<topic>/<payload>
```

See [REST API](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Commands#rest-api) section for more info

## Bridge Controls

### Submit 2FA code

```text
http://localhost:5000/mfa/123456
```

### Server Sent Event 
```text
http://localhost:5000/api/sse_status
```


### Restart camera connections
```text
http://localhost:5000/restart/cameras
```

### Restart rtsp-simple-server
```text
http://localhost:5000/restart/rtsp_server
```

### Restart All
(restarts camera connections and rtsp-simple-server)
```text
http://localhost:5000/restart/all
```
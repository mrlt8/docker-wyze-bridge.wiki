## Camera/Streams

### Stream status/details

```text
http://localhost:5000/api
http://localhost:5000/api/<camera-name>
http://localhost:5000/api/<camera-name>/status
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

### Camera controls:

(see [Camera Control](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Commands) for available commands)
```text
http://localhost:5000/api/<camera-name>/<command>
```

## Bridge Controls

### Submit a Two-Factor Authentication (2FA) code:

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
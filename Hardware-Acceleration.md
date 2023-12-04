# Raspberry Pi

Notes:

* Works with standard docker images - e.g. `latest`
* Compatibility issues with Homebridge #552

```yaml
image: mrlt8/wyze-bridge:latest
devices:
    - /dev:/dev
environment:
    - ROTATE_DOOR=True
    - H264_ENC=h264_v4l2m2m
```

# Nvidia GPU

> [!IMPORTANT]
> Requires docker image with alternate build of ffmpeeg  - e.g. `latest-hw`

```yaml
image: mrlt8/wyze-bridge:latest-hw
devices:
    - /dev:/dev
environment:
    - ROTATE_DOOR=True
    - H264_ENC=h264_nvenc
```
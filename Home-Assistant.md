# Use as an Add-on

## Install
1. Add the docker-wyze-bridge repo:

   [![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmrlt8%2Fdocker-wyze-bridge)

4. Install Docker Wyze Bridge as an add-on 🎉

## Config
Once installed, you'll need to add the email and password associated with your wyze account on the configuration tab before starting the container.

## Additional Info

### 2FA Verification
If you have Multi-Factor Authentication enabled on your wyze account ("Two-Step Verification" in the wyze app), you'll need to enter your verification code when you login. 

To have the container read the code, add your code to the text file: `/config/wyze-bridge/mfa_token.txt`.

### Still Images/Snapshots
The add-on should automatically grab a thumbnail for each of your cameras from wyze and save it to `/config/www/cam-name.jpg` which should be accessible at `http://127.0.0.1:8123/local/cam-name.jpg`

The add-on will use `SNAPSHOT: API` by default which will pull the image from the wyze api once, but you can set `SNAPSHOT: RTSP` if you want it to capture the image directly from the RTSP stream every 180 seconds.

### MQTT 

MQTT discovery will be enabled by default if available. This can be disabled by setting `MQTT_HOST: false`

### Additional ENV Options 
Additional environmental options can be passed to the container by going to the add-on's **Configuration** tab, selecting the ellipsis on the right side of Options, and selecting **Edit in YAML**. 

**Note: Formatting in HA is slightly different than the standard docker-compose yml.**

in Home Assistant, USE:
```yaml
FILTER_NAMES: Front Door, porch
```
instead of the standard:
```yaml
- FILTER_NAMES=Front Door, porch
```

# Adding Cameras
## Generic Camera
Your cameras can be added to Home Assistant using the [generic camera platform](https://www.home-assistant.io/integrations/generic/).
- **still_image_url**: `http://127.0.0.1:8123/local/cam-name.jpg`
- **stream_source**: `rtsp://127.0.0.1:8554/cam-name`

## FFmpeg Camera
The [FFmpeg Camera platform](https://www.home-assistant.io/integrations/camera.ffmpeg/) can also be used with the advantage of automatically generating an updated thumbnail.
- **input**: `rtsp://127.0.0.1:8554/cam-name`

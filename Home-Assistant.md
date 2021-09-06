# Use as an Add-on

## Install
1. From the **Supervisor** main panel open the **Add-on store**
2. Select the **three dots** on top right and **Repositories** from the drop down menu
3. Add this URL:
`https://github.com/mrlt8/docker-wyze-bridge`
4. You should now be able to install Docker Wyze Bridge as an add-on

## Config
Once installed, you'll need to add the email and password associated with your wyze account on the configuration tab before starting the container.

## Additional Info

### 2FA Verification
If you have Multi-Factor Authentication enabled on your wyze account ("Two-Step Verification" in the wyze app), you'll need to enter your verification code when you login. 

To have the container read the code, add your code to the text file: `/config/wyze-bridge/mfa_token.txt`.

### Still Image
The add-on should automatically grab a thumbnail for each of your cameras from wyze and save it to `/config/www/cam-name.jpg` which should be accessible at `http://127.0.0.1:8123/local/cam-name.jpg`

The add-on will use `API_THUMB` by default which will pull the image from the wyze api once, but you can enable `RTSP_THUMB` if you want it to capture the image directly from the RTSP stream every 180 seconds.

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

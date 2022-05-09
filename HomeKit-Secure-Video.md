Support for HomeKit Secure Video with local object and face recognition, and encrypted iCloud recording can be enabled for the wyze cams with [scrypted](https://github.com/koush/scrypted):

## Setup

1. Install [Scrypted](https://github.com/koush/scrypted/wiki/Installation:-Docker-Compose)
2. Open `https://your-scrypted-ip:10443/`
3. Install the `@scrypted/homekit` Plugin from the available plugins tab
4. Install the `@scrypted/rtsp` Plugin and **Add RTSP Camera** for each of your cameras
    * Fill out **RTSP Stream URL** with the uri to your camera: `rtsp://127.0.0.1:8554/cam-name`
        * _If you're running wyze bridge on a different machine_, replace `127.0.0.1` with the appropriate IP.
        * _If not using audio in wyze bridge,_ tick **No Audio** 
    * Save (the rest of the fields can be left blank)
5. Install the `@scrypted/opencv` plugin.
6. Install the `@scrypted/prebuffer-mixin` plugin.
    * This is optional but highly recommended. It keeps a short video loop of the stream in memory leading up to the motion.  
7. Pair with the Scrypted Server accessory using your HomeKit app on iOS or Mac.
8. Enable recording on the cameras in HomeKit.
    * Troubleshooting: Reload the HomeKit Plugin and/or restart Scrypted if streaming works, but recording events do not.


## Additional Information 

* Certain features may require a higher tier of [iCloud storage](https://support.apple.com/guide/icloud/icloud-homekit-secure-video-mme054c72692/icloud).
* [Face Recognition in HomeKit](https://support.apple.com/guide/iphone/face-recognition-iph04af43727/ios) 
* [People, animals, vehicles, and package notification config](https://support.apple.com/guide/iphone/configure-cameras-iph7bc5df9d9/ios) 
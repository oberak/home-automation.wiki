## Enable camera
```
$ sudo raspi-config 
>>>  Interfacing Options > Camera > Enable
$ sudo reboot
```

## Install gstreamer
```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
$ sudo apt-get install gstreamer1.0
$ sudo apt-get install gstreamer-tools
$ sudo rpi-update # to make sure the v4L2 drive is available.
$ sudo modprobe bcm2835-v4l2 # to load it and create /dev/video0
```
## auto create /dev/video0
```
$ sudo vi /etc/modules

# Add this line (vi command: i)
bcm2835-v4l2
# vi command: esc -> :wq -> enter
```

## livecam source(file name: livecam.js)
```javascript
var LiveCam = require('livecam');

var webcam_server = new LiveCam
({
    // address and port of the webcam UI
    'ui_addr' : '192.168.123.180', // your ip
    'ui_port' : 8088,

    'broadcast_addr' : '192.168.123.180', // your ip
 
    'start' : function() {
        console.log('WebCam server started!');
    },
    'webcam' : {
        //'grayscale' : true,
        //'width' : 0,// 640, //1024,
        //'height' : 0,//360,//768,
        //'fake' : false,
        'framerate' : 25
    }
});
webcam_server.broadcast();
```

## Run & confirm
```
$ npm install livecam
$ sudo node livecam
```
  * Confirm: http://192.168.123.180:8080  # yourIP:port

## Insert in page
```html
<iframe src="http://192.168.123.157:8088/" frameborder="0" style="overflow: hidden; height: 100%;
            width: 100%; position: absolute;" height="100%" width="100%"></iframe>
```
## Enable camera
```
$ sudo raspi-config 
>>>  Interfacing Options > Camera > Enable
$ sudo reboot
```

## Live Stream
```
$ sudo apt-get uninstall gstreamer1.0
$ raspivid -t 0 -w 800 -h 600 -fps 30 -hf -vf -b 50000000 -o - 
  | gst-launch-1.0 -e -vvvv fdsrc ! h264parse ! rtph264pay pt=96 config-interval=5 
  ! udpsink host=192.168.153.157 port=5000
## check host ip

$ sudo rpi-update # to make sure the v4L2 drive is available.
$ sudo modprobe bcm2835-v4l2 # to load it and create /dev/video0
```
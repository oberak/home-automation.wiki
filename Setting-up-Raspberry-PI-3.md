# Setting up Raspberry pi 3

***
## Components
* Raspberry Pi 3 x 1
* Mirco SD Card 8GB x 1
* Power, Monitor, Keyboard, Mouse, WI-FI

## Install Raspbian(O/S)
* Download : https://www.raspberrypi.org/downloads/
* Image writer download & install: https://etcher.io/
  * Write Raspbian image to Micor SD Card using Image writer

## Raspberry Pi config
### Connect Wi-fi
### Enable SSH
```
$ sudo raspi-config
    >> Interfacing Options > SSH > Enable
$ ifconfig # check IP address
$ connect to pi@[your IP]   using default password "raspberry"
```
### Cannot connect error
```
Go to terminal
$ open.ssh
If same ip address=> delete
```
### Allow 80 port for Node.js
```
$ sudo setcap 'cap_net_bind_service=+ep' /usr/bin/nodejs
```
### Set root password
```
$ sudo passwd root
  Input New Password: ptntu.org
```

## Static IP

```
$ vi /etc/dhcpcd.conf

# insert this ( vi command: i )
interface wlan0
static ip_address=192.168.123.1/24
static routers=192.168.123.254
# web-server 192.168.123.1, stream-server: 192.168.123.2

# write and quit ( :wq )
$ sudo reboot
```

## Install Ftp server
```
$ sudo apt-get install vsftpd
$ sudo vi /etc/vsftpd.conf
    write_enable=YES
    local_umask=022
    chroot_local_user=YES
    chroot_list_enable=YES
    chroot_list_file=/etc/vsftpd.chroot_list
$ sudo vi /etc/vsftpd.chroot_list
    pi
$ sudo service vsftpd restart
$ sudo systemctl enable vsftpd  # auto start
```

## Insatll Node.js
```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade
$ sudo apt-get install npm
$ sudo npm cache clean -f
$ sudo npm install -g n
$ sudo n stable
```

## Install BCM2835 library
```
$ wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.52.tar.gz
$ tar xvfz bcm2835-1.52.tar.gz
$ cd bcm2835-1.52
$ ./configure
$ make
$ sudo make install
```

## Install MongoDB (Only web-server)
```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install mongodb-server
# Check service
$ sudo service --status-all

# Run&stop MongoDB
$ sudo service mongodb start
$ sudo service mongodb stop
```
[MongoDB Server Version Compatibility](https://mongoosejs.com/docs/compatibility.html)
## Enable camera (only stream server)
```
$ sudo raspi-config 
>>>  Interfacing Options > Camera > Enable
$ sudo reboot
# check camera
$ raspistill -o sample.jpg
```

## Install Gstreamer (only stream server)
```
$ sudo apt-get install gstreamer1.0
# sudo apt-get install gstreamer-tools
# cf: libgstreamer1.0-dev, libgstreamer-plugins-*1.0-dev
# sudo apt-get remove gstreamer1.0
# sudo apt-get remove gstreamer-1.0
# sudo apt-get install gstreamer0.10-plugins-good
$ sudo rpi-update # to make sure the v4L2 drive is available.
$ sudo modprobe bcm2835-v4l2 # to load it and create /dev/video0

# check
$ gst-launch-1.0 --version
$ ls /dev/video0
```
## auto create /dev/video0 (only stream server)
```
$ sudo vi /etc/modules

# Add this line (vi command: i)
bcm2835-v4l2
# vi command: esc -> :wq -> enter
```

## Deploy home-automation
```
$ git clone https://github.com/oberak/home-automation.git

$ cd home-automation
$ npm install

# check ip & port
./config.js
```

## Run server
```
# web server
$ sudo npm start

# stream server with RFID
$ sudo npm run stream
```


# Raspbian Installation

* add empty file ssh in the SD card
* connect raspberry directly to PC through network cable
* from PC get connected through ssh pi@raspberrypi.local (default user/pass - pi/raspberry)
* sudo raspi-config ==> interface options ==> vnc
* choose display resolution node 16
* open vnc client on PC with IP : raspberrypi.local
* disable wifi/BT
```
sudo nano /boot/config.txt
[all]
dtoverlay=disable-wifi
dtoverlay=disable-bt
```
### Change Raspberry Pi Password on the Command-line
* From a command line prompt type passwd followed by the Enter key.
* Type the current password followed by the Enter key.
* Type the new password followed by the Enter key.
* Re-enter the new password followed by the Enter key.
* Your password has now been changed.

# motioneyeos
* https://github.com/ccrisan/motioneyeos/releases

### RPI 4
1. write version 20201026 on SD card
2. copy from SD card root folder file start.elf on PC computer
3. write version 20200606, on SD card, and copy to root folder the file start.elf (from PC), and rename the existing file start4.elf into start4.elf.old
4. boot with LAN, do not configure ant network setting 
5. When you are connected first time with LAN, in the GUI configuration you can activate wifi and define a static IP (static ip works only with 20200606)
* do not use "Fast Network Camera mode"
* Do not add empty ssh file, motioneyeos already has ssh
* עד כאן ל RPI4
* to check that your static ip is correctly in the system run
```
cat /data/etc/static_ip.conf
```
### RPI Zero
* ---> PI ZERO ONLY! configure wifi in motioneyeos: https://github.com/ccrisan/motioneyeos/wiki/Wifi-Preconfiguration
* create new file wpa_supplicant.conf (must be created only directly on memory card, not in command line, from windows computer and make sure to have UNIX LF)
```
country=IL
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
 scan_ssid=1
 ssid="YOUR_NETWORK_NAME"
 psk="YOUR_NETWORK_PASSWORD"
}
```
* If the previous version does not work use this one

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=il

network={
  ssid="SSID"
  psk="password"
  key_mgmt=WPA-PSK
}
```
### Gui access after first installation
* http://your_raspberry_lan_ip without https
* default user/pass = admin/

### Add cam in the menu
```
 network camera
 rtsp://my_ip:554//h264Preview_01_sub
 username + password
```

# pi-hole
* install: curl -sSL https://install.pi-hole.net | bash
* http://pi.hole/admin or http://localhost/admin
* change ui pwd in command line only :`pihole -a -p`
* change page on forbidden domain: http://knowcitrix.com/pihole-custom-block-page/

# Potatoe
* http://share.loverpi.com/board/libre-computer-project/libre-computer-board-aml-s905x-cc/image/ubuntu/README.php
* use image ubuntu-22.04.1-preinstalled-desktop-arm64+aml-s905x-cc.img.xz
* add ssh:
```
sudo apt update && sudo apt upgrade -y
sudo apt install openssh-server
sudo systemctl enable ssh // auto-start
sudo systemctl status ssh // checks status
sudo ufw allow ssh  // it opens the FW rule
sudo apt autoremove // remove unused libs
```
### motioneye installation
* https://www.youtube.com/watch?v=b_FoMNQq5TU
* https://github.com/motioneye-project/motioneye/wiki/%28Install-On-Ubuntu-%2820.04-or-Newer%29

```
sudo -i 
apt update && sudo apt upgrade -y
apt-get install ssh curl motion ffmpeg v4l-utils -y
reboot
apt-get install python3 -y
 curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py
 python2 get-pip.py
....
```
* after all the installation instructions open http://ip:8765/
* sudo apt remove libreoffice*
* sudo apt remove thunderbird*
* Add static ip on eth0 with network manager gui, do not add default gateway, and the ip MUST be a different range than the wifi 

#Add vnc ubuntu
* https://www.youtube.com/watch?v=63uppKZ_Alk
* https://leesiropi.blogspot.com/2019/12/installsetup-xfce-and-tightvnc-to.html
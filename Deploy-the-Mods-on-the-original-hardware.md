# How to deploy the DGTCentaurMods on the original hardware


I'll show how I managed to run the Mods on the original Raspberry Pi Zero. No need to search for a Zero W or Zero 2W. Anyway, I had to use some additional hardware. I am not sure if the additional Pi Zero was necessary, but I don't how if its pins 8 and 10 (i.e. GPIO 14 and 15) would not interfere with the board. It was safer to me to experiment on an external Pi. The original Pi Zero is soldered to the board and it cannot be unplugged easily. 

I mainly followed the instructions given in [the powershell installation script](tools/card-setup-tool/DGTCentaurModsInstaller.ps), but had to change and adjust it sometimes.

## Disclaimer
If you would like to reproduce these steps, do it at your own risk; I take no responsibility for any damages. If you do not understand the following steps, do not repeat them blindly, as you can destroy your board or your PC. 

I'm writing this tutorial from notes after finishing the whole process, and there may be some mistakes. If you notice any, please let me know.

## Additional hardware
- a USB-UART converter working on 3.3V (beware, some work on 5V, they might fry up your Pi!)
- cables and goldpins to connect the converter to the Pi
- a 16 GB micro SD card
- another Pi Zero 
- a USB WiFi-BlueTooth dongle, or at least a USB WiFi dongle (without BT)

## Images
At the end of this there are images of the hardware

### Development environment
I use a PC running current Linux Mint. All the following commands are run in bash.

## Prepare the environment

Dump the original Centaur microSD. After inserting the card into a PC reader, check the location of the filesystmes in `/dev/` (e.g. `sudo dmesg|tail` or `lsblk`)
set the location to `SDX` variable. It should be a three-letter name (e.g. `sdg`, not `sdg1` nor `/dev/sdg`).

```bash
SDX="WRITE HERE SOMETHING LIKE sdd or sdg, see above"
sudo dd if=/dev/${SDX} of=./centaur.img bs=1M status=progress #count=400
# I confirmed with fdisk that far less than 400 MB of the card was used, so I also used count=400 flag

# unzip partitions
7z x ./centaur.img 1.img 2.img 
7z x '-xr!settings' 1.img home/pi/centaur 
7z x 2.img "epaper*" "*.dat" "*.info" -o./home/pi/centaur/settings
rm 1.img 2.img   

# clone the repo
git clone https://github.com/EdNekebno/DGTCentaurMods
PSScriptRoot=./DGTCentaurMods/tools/card-setup-tool
# download released deb file
VERSION="1.2.1"
DEB_FILE="dgtcentaurmods_${VERSION}_armhf.deb"
wget "https://github.com/EdNekebno/DGTCentaurMods/releases/download/v${VERSION}/${DEB_FILE}"

# do not close the terminal session
```

###  Prepare a fresh operating system
Detach the original microSD from a PC, all the following steps concern the new one.

Insert a new card to a PC card-reader, use `rpi-imager` to upload an operating system. I used rpi-imager version 1.7.3 with the following settings:
- Raspberry Pi OS Lite (32 bit)
- check "set hostname: `dgt`" (if you leave it blank, it will be set later automatically to `dgtcentaur` or something like this)
- check "Enable SSH", select an appropriate authentication method
- chech "Set username and password"
	- username must be `pi`, choose any password
- check "Configure wireless LAN"
	- if your PC is connected to a 5G network, change SSID to a 2.4 one!
- check "Set locale settings"

When the upload of the system is finished, go back to the terminal and once again check and select the location of the Rasbian filesystems (e.g. `sudo dmesg|tail` or `lsblk`):
```bash
SDX="WRITE HERE SOMETHING LIKE sdd or sdg, see above"
# mount a boot partition and a filesystem partition
BootDrive=/mnt/dgt_boot
DGTDrive=/mnt/dgt_drive
sudo mkdir -p "$BootDrive" && sudo mount /dev/${SDX}1 "$BootDrive"
sudo mkdir -p "$DGTDrive" && sudo mount /dev/${SDX}2 "$DGTDrive"

#copy all the files
# do not append `add2firstrun.txt` file to firstrun.sh, we'll run the commands  manually below
# no need to copy `firstboot.py`, we'll run it manually later

sudo cp -r ./home/pi/centaur "$DGTDrive"/home/pi/
sudo cp -r "$PSScriptRoot"/lib "$DGTDrive"/home/pi
sudo cp ${DEB_FILE} "$DGTDrive"/home/pi

# fix file and directory permissions
sudo chmod +r "$DGTDrive"/home/pi/centaur
sudo find  "$DGTDrive"/home/pi/centaur -type d -exec chmod +x "{}" ";" 
sudo chmod +x "$DGTDrive"/home/pi/centaur/centaur

# enable UART communication through GPIO 14 and GPIO 15
echo  'enable_uart=1' | sudo tee -a ${BootDrive}/config.txt

# We're done.
sudo umount  "$DGTDrive"  "$BootDrive"
```

## Boot the system for the first time
For the first time I used the "external" Pi Zero (not connected to a DGT). 
-  connect  RX, TX, GND of the Pi to TX, RX and GND of the USB-UART converter   
    - RX of the converter to TX of the Pi, and vice versa. GND to GND. Do not connect the power lines. There is no need to solder pins, just put the pins inside the Pi's holer, they are layered with copper and this is enough to transmit
    - beware voltage, do not use 5V!
- plug in the WiFi card to the Pi (middle plug)
- plug in the USB-UART converter to the PC
- run `minicom` (setting up the program is out of this scope)
- power on the Pi (lateral plug)

First messages appeared after one minute, and after a few minutes, I was able to log in.


### Set-up WiFi
This is probably the toughest stage, as there are lots of various devices. I'll just reproduce the steps I needed to run WiFi

```bash
sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
sudo systemctl start  wpa_supplicant@wlan0.service
sudo systemctl enable  wpa_supplicant@wlan0.service
```
If you are lucky, the above commands are enough and you are connected. 

The WiFi dongle (without bluetooth) worked out of box. It uses a `r8188eu` driver and its ID is `0bda:8179`. Most of USB-Ethernet adapters should do the job, too.

The other dongle (with bt) did not work initially. ~Someone at aliexpress wrote that this needs `rtl8821cu` driver, so I finally could do~: EDIT: these steps were sufficient only to get working wifi, I still haven't figured out, how to enable BlueTooth. Still working on it.
```bash
# here, we use the first dongle, which works out of box:
apt update && apt upgrade && reboot
apt install linux-headers build-essential bc git dkms
# find the most current link in https://github.com/morrownr/8821cu
git clone https://github.com/morrownr/8821cu-20210118
cd  8821cu-20210118
# this is probably unnecessary, as bc is already installed
# sed -i  -e 's/__DATE__/"__DATE__"/'  -e 's/__TIME__/"__TIME__"/' core/rtw_debug.c 
./ARM_RPI.sh
./install-driver.sh
# or: `make && make install` if you do not want to use DKMS
```
The whole compilation lasted around 1h!

After it is finished, `poweroff`, switch dongles, disconnect UART connecion, and voilà!

#### WARNING
Do not hot-plug in any USB dongle, as the Pi cannot handle it (temporary decrease of voltage) and it reboots immediately.

## Boot the system with working WiFi
If the network on the Pi is correctly setup, you can ssh to it `ssh pi@dgt.local` . At this point we can install the Mods. 
```bash
sudo -i
cd /home/pi
chown -R pi: .   #not sure if necessary
chmod -R a+r .   #not sure if necessary
apt update && apt upgrade -y
apt install -y python3-pip
apt install -y libopenjp2-7-dev libtiff5 libopenjp2-7
python3 -m pip install pillow==8.3.2 pyserial spidev
apt update
apt full-upgrade -y
#these are dependencies of the following deb:
apt install ntp ssmtp libopenjp2-7-dev libtiff5 python3-pip git authbind libopenjp2-7 libbluetooth-dev bluez-tools libopenblas-dev python3-dbus python3-gi python3-gi-cairo gir1.2-gtk-3.0

chmod 777 ./dgtcentaurmods_1.2.1_armhf.deb
apt -y install ./dgtcentaurmods_1.2.1_armhf.deb
# The Pi Zero default UART device is `ttyAMA0`, not `ttyS0`, we need to fix this
# /dev/serial0 links to the available device
sed -i -e 's@/dev/ttyS0@/dev/serial0@' /opt/DGTCentaurMods/board/board.py
# if there were no errors, finally:
poweroff
```

## Start the DGT board
Now we can switch the microSD from the external Pi to the DGT board. Booting the system lasts around 2 minutes. I noticed that if the board runs on battery only, the "ghosting" on the e-ink occurs sometimes. It isn't present with external charger (plugged in to the board, not the Pi).

## Soldering
According to [a few sources](https://raspberrypi.stackexchange.com/questions/56732/), we can solder the cord directly onto the Pi to close everything aesthetically.
- PP22 - D+
- PP23 - D-
- PP1 - Vcc
- PP6 - Gnd

When the additional USB socket is used, we cannot plug in anything to the original micro-USB socket anymore!

## Images of my hardware
- a converter (the jumper allows for choosing between 3.3 and 5V)
[[images/converter-usb-uart.jpg]]

- everything connected together
[[images/everything-connected.jpg]]

- a WiFi-BT dongle (the cheapest one found online)
[[images/dongle-wifi-bt.jpg]]

- a WiFi-only dongle (BPI-WF810S 2.0)
[[images/dongle-wifi.jpg]]

- an additional Pi Zero (exactly the same as the original)
[[images/pi-zero.jpg]]

- original Pi front side
[[images/original-pi-zero.jpg]]

- original Pi back side
[[images/original-pi-zero-back.jpg]]

- usb socket soldered to the Pi
[[images/usb_port_soldered.jpg]]

- e-ink error (eithout external power supply)
[[images/eink-error.jpg]]

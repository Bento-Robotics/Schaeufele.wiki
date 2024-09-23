#OS
Latest version of Pi OS Lite (64-bit)

# Software
All software runs in the ROS container, [rosbox](https://github.com/Bento-Robotics/rosbox).
Only the configuration changes between robots.

## Installation
```shell
# On Robot:
sudo apt install docker docker-compose git systemd-networkd -y
git clone https://github.com/Bento-Robotics/Schaeufele.git
sudo ./Schaeufele/system-files/setup.sh #sets up networking with Networkmanager 
cd Schaeufele/container
docker-compose up #alternatively run `sudo usermod -aG $USER docker` beforehand and restart, otherwise this command requires sudo
```


# Changing parameters
You can configure the ROS nodes through the parameter files.  
e.g. if your cameras are under/overexposing or your motors don't build torque.  
You can find them under [`container/launch-content/parameters/`](https://github.com/Bento-Robotics/Bento-Box/blob/main/container/launch-content/parameters/),  
and this is how you can change them on the robots:
```shell
nano ~/Bento-Box/container/launch-content/parameters/xxx.yaml
```

## Apply parameter changes
The files in the `launch-content` folder aren't used immediately,  
you have to restart the container for the changes to take effect.
```shell
docker restart schaeufele-ros
```


# CAN
TBD, for now follow https://github.com/EduArt-Robotik/edu_drive_ros2/#setting-up-a-raspberry-pi45-from-scratch


# PCIe Wi-Fi
[Geerling's article](https://www.jeffgeerling.com/blog/2020/wifi-6-gets-134-gbps-on-raspberry-pi-cm4)

## On Pi
1. do `sudo apt update && sudo apt upgrade -y`  
2. run `sudo rpi-update` to make sure kernel matches git version (aka version we are compiling)
3. temporarily set `PermitRootLogin yes` in `/etc/ssh/sshd_config` (please change back when you are done)
4. run `sudo apt install firmware-iwlwifi` for Intel  
or `sudo apt install firmware-misc-nonfree` for MediaTek

5. **restart!**


> [!TIP]
> If you want to disable the pi's onboard wifi/bt add  
>`dtoverlay=disable-wifi` and/or `dtoverlay=disable-bt` to `/boot/firmware/config.txt`

> [!IMPORTANT]
> For RZ608 (MT76) you need to add `dtoverlay=pcie-32bit-dma` to `/boot/firmware/config.txt`

## On PC
1. Set up [build environment](https://github.com/Bento-Robotics/rpi-kernel-crosscomp) for compilation.  

2. In menuconfig navigate to `Device Drivers > Network device support > Wireless LAN`

- For intel AX210 set `Intel > "Intel Wireless WiFi Next Gen AGN (iwlwifi)" > "Intel Wireless WiFi MVM Firmware support" (under the iwlwifi option, once selected)`
![](images/intel-iwlwifi-support-kernel-menuconfig.jpg)

- For AMD RZ608 set `MediaTek > MediaTek MT7921E (PCIe)`
![](images/mediatek-mt7921e-menuconfig.png)


3. Now [follow build environment guide](https://github.com/Bento-Robotics/rpi-kernel-crosscomp#install-kernel-modules-and-dtbs-via-sshfs) to install Kernel to Raspi

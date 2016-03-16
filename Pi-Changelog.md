# Configured Fresh Raspian Install

Configured via `raspi-config` on initial boot:
- Ran Expand Filesystem to ensure the entire SD card was available to the OS
- Internationalization Options
  - Set Locale to `en_US.UTF-8`
  - Set Timezone to `US` > `Eastern`
- Enabled the Rasperry Pi Camera
- Advanced Settings
  - Enabled I2C
  - Set Hostname to `pi3`

# Set up wireless networking

Installed `wicd-curses` with `apt-get`.

Connected to the network with 'Use DHCP Hostname' enabled and set to `johnny5`.

Also installed `nmap` with `apt-get`.

##Configured users

Created a password for `root` user.

Created new user named `johnny` and added to sudoers file using `visudo`.

Left default `pi` user as backup.

# OLD J5 STEPS

##Had some trouble getting I2C working

Added the following two lines to `/etc/modules`.
```
i2c-bcm2708
i2c-dev
```

Checked that there was no `/etc/modprobe.d/raspi-blacklist.txt` file blacklisting I2C.

Added/uncommented the following two lines in `/boot/config.txt`.
```
dtparam=i2c1=on
dtparam=i2c_arm=on
```

Installed `i2c-tools` and `python-smbus` with `apt-get`.

##Setting up feed and test page

Installed `python-pip` with `apt-get`.

Installed `virtualenv` with `pip`.

Installed `screen` with `apt-get`.

Additional changes described in issue [#1](https://github.com/gavincabbage/johnny5/issues/1).

##Installed OpenCV

Used [these instructions](http://www.pyimagesearch.com/2015/07/27/installing-opencv-3-0-for-both-python-2-7-and-python-3-on-your-raspberry-pi-2/).

Installing version 3 didn't work, so I [installed version 2](http://www.pyimagesearch.com/2015/02/23/install-opencv-and-python-on-your-raspberry-pi-2-and-b/).

##Prevent USB Wifi Dongle from Sleeping

Add the following line to `/etc/modprobe.d/8192cu.conf`.

```
options 8192cu rtw_power_mgnt=0 rtw_enusbss=0
```

##Install Node and Bower

This was total nonsense, but after days of trying in vain I got `nvm` installed and `johnny5/web` running on Node v0.12.7 on the Pi. But now you can run `/usr/.nvm/nvm.sh` in order to use `nvm`.

##Added Ping Cron Job

Added a cron job running every minute which pings the router. **This is an attempt to fix dropped wifi connections- whether or not it works is TBD.**
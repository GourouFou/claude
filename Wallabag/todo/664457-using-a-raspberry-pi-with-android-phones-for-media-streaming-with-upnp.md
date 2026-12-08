---
title: "Using a Raspberry Pi with Android phones for media streaming with UPnP"
url: "http://blog.scphillips.com/2013/01/using-a-raspberry-pi-with-android-phones-for-media-streaming/"
domain: "blog.scphillips.com"
created_at: "2017-05-23T02:18:08+0200"
updated_at: "2017-05-23T02:18:08+0200"
language: ""
reading_time: 8
wallabag_id: 664457
status: unread
tags: []
---

# Using a Raspberry Pi with Android phones for media streaming with UPnP

Source : [blog.scphillips.com](http://blog.scphillips.com/2013/01/using-a-raspberry-pi-with-android-phones-for-media-streaming/)

### Getting the Pi on the wireless network

You can of course skip this if you’re just going to plug it in with an ethernet cable.

Different wireless dongles use different drivers and different home networks have different security settings. It’s therefore pretty tricky to describe how to do this in a generic way but I can give you some pointers.

The lsusb command shows you what USB devices are plugged in. The 4th one on the list below is the Wi-Fi dongle.

``` code
$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 0424:9512 Standard Microsystems Corp.
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp.
Bus 001 Device 004: ID 148f:5370 Ralink Technology, Corp. RT5370 Wireless Adapter
```

I didn’t have to edit the `/etc/network/interfaces` file. It was already how I needed it, namely:

``` code
auto lo

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp
```

Amongst other things, this says that the wireless dongle can be plugged in and out when you like, it is configured with DHCP (so it gets an IP address and hostname automatically from your router) and that the password and other security settings for your Wi-Fi can be found in the `/etc/wpa_supplicant/wpa_supplicant.conf` file.

By typing the command `sudo vi /etc/wpa_supplicant/wpa_supplicant.conf` you can edit the file (replace `vi` with `nano` if you like your text editors to help you out a bit). For me I needed to add these lines:

``` code
network={
  ssid="your_ssid_goes_here"
  scan_ssid=1
  proto=RSN
  key_mgmt=WPA-PSK
  pairwise=TKIP
  psk="this is where your secret passphrase goes"
}
```

Your configuration depends on what Wi-Fi security settings you have on your router: the above work for “WPA2 personal” with “TKIP+AES” for the WPA algorithm with a WPA shared key. There’s more info to be found by typing `man wpa_supplicant.conf`.

At this point, typing `ifconfig` will show you the configuration of “eth0” (the ethernet interface with the cable in), “lo” (a dummy interface) and “wlan0”: the new wireless interface.

``` code
wlan0 Link encap:Ethernet HWaddr 00:01:02:03:04:05
      UP BROADCAST MULTICAST MTU:1500 Metric:1
      RX packets:0 errors:0 dropped:0 overruns:0 frame:0
      TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
      collisions:0 txqueuelen:1000
      RX bytes:0 (0.0 B) TX bytes:0 (0.0 B)
```

At this point you should probably also configure your router to provide the Pi with an IP address via DHCP (it may do this automatically). I use [DD-WRT](http://www.dd-wrt.com) on my router which lets me assign it a static IP address and a hostname as well. Again, it’s a bit beyond the scope of this post to explain all that but you may need the Wi-Fi dongle’s MAC address which is called the “HWaddr” in the `ifconfig` output.

If you then do a `sudo ifdown wlan0` and a `sudo ifup wlan0` to take the interface down and bring it up again then with any luck, on executing `ifconfig` again you’ll see an additional line showing that your router has assigned an IP address to the Wi-Fi dongle:

``` code
wlan0 Link encap:Ethernet HWaddr 00:01:02:03:04:05
      inet addr:192.168.1.99 Bcast:192.168.1.255 Mask:255.255.255.0
      etc, etc... (addresses changed to protect the innocent)
```

#### Installing software on the Pi

Now the Raspberry Pi is on the wireless network, you can disconnect it from the TV and keyboard and put it next to the Hi-Fi. Connect it to the auxiliary input of the Hi-Fi with a stereo audio cable (3.5mm jack like headphones use) and power it up again.

Log in to the Pi from another computer using SSH (username “pi”, password “raspberry”). I use [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) from my Windows laptop which does the job nicely. You can then type in comfort at your laptop rather than sitting on the floor by the TV. Incidentally, with PuTTY you paste by clicking with the right mouse button (and copy just by highlighting with the left). If you’re on a Windows machine therefore you can copy and paste from this blog post using Ctrl-C to copy and right-click in PuTTY to paste.

The first thing to complete the set-up of the Pi and update all the packages already installed on the Pi to the latest versions:

``` code
$ sudo raspi-config
$ sudo apt-get update
$ sudo apt-get upgrade
```

The first command runs a config utility that lets you choose your country, keyboard, etc and also lets you choose to stop the Pi booting straight into a desktop which we don’t want. The next gets the latest list of packages and the third command updates existing packages to the latest versions found on that list. This will take a little while.

We then need to install [gmrender-resurrect](https://github.com/hzeller/gmrender-resurrect) which is a UPnP “renderer”. That is, it plays (renders) music files when told to via the UPnP protocol. It is not provided as a pre-built package so we also have to compile it and manually install all the prerequisites.

``` code
# install all the packages we'll need

$ sudo apt-get install git automake libglib2.0-dev gstreamer0.10-alsa gstreamer0.10-tools libgstreamer0.10-dev libupnp-dev libxml2-dev gstreamer0.10-ffmpeg gstreamer0.10-plugins-base gstreamer0.10-plugins-good gstreamer0.10-fluendo-mp3 gstreamer0.10-pulseaudio pulseaudio

# Now get the latest gmrender-ressurect using git

$ cd
$ git clone https://github.com/hzeller/gmrender-resurrect.git
$ cd gmrender-resurrect

# build and install gmrender

$ ./autogen.sh
$ ./configure LIBS=-lm
$ make
$ sudo make install
```

`gmrender` uses GStreamer to play sound and GStreamer uses ALSA. For some reason, the sound quality through GStreamer at this point is really bad. To get it sounding good we need to direct the sound through the PulseAudio system (which then uses ALSA). To make GStreamer use PulseAudio rather than directly using ALSA you need to do the following configuration:

``` code
$ gconftool-2 -t string --set /system/gstreamer/0.10/default/audiosink pulsesink
$ gconftool-2 -t string --set /system/gstreamer/0.10/default/audiosrc pulsesrc
```

Note that these commands are executed as the “pi” user and only apply to the “pi” user. If you later run `gmrender` (or GStreamer directly) as another user (such as root) then the sound quality will be bad again as PulseAudio won’t be in the stack.

To get PulseAudio to start on boot and to allow the “pi” user to access it, two more changes are required:

1.  Edit `/etc/default/pulseaudio` and change the first uncommented line to `PULSEAUDIO_SYSTEM_START=1`. This is not recommended but it works in this case.
2.  Execute the command `sudo adduser pi ``pulse-access` to add the pi user to the pulse-access group so that it is permitted to use PulseAudio.

You’ll also need to turn the volume up on the Pi. To do this, run `alsamixer` and press the up arrow cursor key until the volume display gets to the top (if this isn’t doing anything then it may be muted: press “M”). Then press the Esc key to exit. To then save this configuration for the next time the Pi boots, type `sudo alsactl store` which updates the `/var/lib/alsa/asound.state` file.

2013-01-91 Edit: I’ve written much more about [configuring ALSA on the Raspberry Pi](http://blog.scphillips.com/posts/2013/01/sound-configuration-on-raspberry-pi-with-alsa/) here.

To make gmrender start when the Pi is turned on, create the file `/etc/init.d/gmediarenderer` (as root) with the following contents (e.g. using vi or nano):

``` code
#!/bin/sh

### BEGIN INIT INFO
# Provides: gmediarender
# Required-Start: $remote_fs $syslog $all
# Required-Stop: $remote_fs $syslog
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: Start GMediaRender at boot time
# Description: Start GMediaRender at boot time.
### END INIT INFO

USER=root
HOME=/root
export USER HOME
case "$1" in
start)
echo "Starting GMediaRender"
start-stop-daemon -x /usr/local/bin/gmediarender -c pi:audio -S -- -f "Raspberry" -d
;;
stop)
echo "Stopping GMediaRender"
start-stop-daemon -x /usr/local/bin/gmediarender -K
;;
*)
echo "Usage: /etc/init.d/gmediarender {start|stop}"
exit 1
;;
esac
exit 0
```

Then do:

``` code
$ sudo chmod 755 /etc/init.d/gmediarenderer
$ sudo update-rc.d gmediarenderer defaults
```

Reboot (either `sudo shutdown ``-r`` now` or just turn it off and on again) and you should have a working system.

#### Installing software on Android devices

If you have an Android phone then go to Google Play and install [BubbleUPnP](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp). It is a UPnP renderer and control point and also works with the OpenHome protocol. In other words, it will play music (and videos and pictures) from the media server and can also tell the Pi to play music. As it uses the OpenHome system, playlists and so on are shared between all Android devices connected to the system. The app has some limitations (not too restrictive) and [you can pay £3](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp.unlocker) to have it unrestricted which is well worth it whether you need to or not if you ask me.

If you don’t have an Android phone, just go and buy a second-hand one for £50, don’t bother sticking a SIM card in it and just use it as a remote control!

Once installed on the phone, run BubbleUPnP and go to the “Devices” page. You should see under “Renderers” the “Local renderer” (your phone), “Raspberry” and “Raspberry (OpenHome)”. “Raspberry” will work as the renderer but choosing that bypasses the OpenHome goodness already described. So, choose “Raspberry (OpenHome)” and under the “Libraries” select your media server. You will also see “Local Media Server” there (your phone’s files) and perhaps some other computers on your network.

Finally, go to the “Library” page, choose some music and play it: it should come out of the Hi-Fi!

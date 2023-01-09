# Android
- AllConnect, Successfully streams Youtube, local videos
- AllStream, Streams perfectly, controls the volume.
- iMediaShare, Works great as a controller, successfully streams local videos from the phone
- Streambels, another Android app works fine as a controller
- [MediaHouse (free)](https://play.google.com/store/apps/details?id=com.dbapp.android.mediahouse&hl=de): works fine, also detects [uShare](http://ushare.geexbox.org/) on Linux as media server
- [BubbleUPnP](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp) works well with [minidlna](http://sourceforge.net/projects/minidlna/) as well as [BubbleUPnP](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp) itself as the server 
- BubbleUPnP with [Gerbera](https://github.com/v00d00/gerbera/) (MediaTomb fork) works fine.
- [BubbleUPnP](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp) works well with [Serviio](https://serviio.org/).
- I tried all above except the first one, UPnP Monkey is the best one.It supports multiple renders simultaneously https://play.google.com/store/apps/details?id=at.bcoder.upnpmonkey&hl=en
- DroidUPnP works fine, it's open source and can be installed from F-Droid. 
    [DroidUPnP SourceCode](https://github.com/trishika/DroidUPnP/),
    [DroidUPnP PlayStore](https://play.google.com/store/apps/details?id=org.droidupnp&hl=de), 
    [DroidUPnP F-Droid](https://f-droid.org/en/packages/org.droidupnp/)
- Neutron Music Player.
- [Hi-Fi Cast](https://play.google.com/store/apps/details?id=com.findhdmusic.app.upnpcast) with [MinimServer](https://minimserver.com/) works well.
- [Go2TV](https://github.com/alexballas/go2tv) successfully streams local media from the phone

# Windows
- Windows Media 'Play To' feature works fine as well.  It allows you to play multiple audio tracks to multiple devices, but not in sync.
- Windows 8/8.1 will show devices and can play both audio and video.  Some apps like Xbox Music won't show the device even though it's installed when they play certain DRM protected content.
- Windows 8.1 RT with Marvell AVASTAR Wireless-N Network controller drivers V14.62.17215.91 won't properly receive UDP packets and therefore uPNP packets, so won't find the devices.
- Foobar2000 with [UPnP/DLNA Renderer, Server, Control Point](https://www.foobar2000.org/components/view/foo_upnp) component.
- [MusPnp](https://github.com/phpbg/muspnp/)
- [Go2TV](https://github.com/alexballas/go2tv)

# Mac OSX
- Linn Kinsky - works quite well as DLNA Controller. Browse music provided by a DLNA music server (like minidlna), or your local Files. ITunes plug in didn't work with me. Understands OpenHome.
- Linn Kazoo. Works also pretty fine. But has less functionality than Kinsky.
- [MusPnp](https://github.com/phpbg/muspnp/)
- [Go2TV](https://github.com/alexballas/go2tv)

# iOS
- Kinsky works very well. Like Kinsky for Mac OSX (See above.)
- MediaController works as DLNA server, renderer and Controller. Serve your local music files via the DLNA protocol, control a renderer or render music on your iPhone. Works good with the gmediarender-resurrect. Does not understand OpenHome.

# BlackBerry OS
- Native music player. Playback works; no volume control on the client side.

# Linux OS
- Music server (Ubuntu 18.04 LTS OS) running Logitech Media Server (v7.9.2) with the UPnP/DLNA Bridge plugin (v1.25.1) installed. Client device (Ubuntu 16.04 LTS) using gmediarender, configured to use ALSA to send music to a USB DAC / headphone amp.
- Volumio 3 (Debian Buster) with Plugin miniDLNA works good with the gmediarender-resurrect. (https://github.com/quatmo/gmrender-volumio/)
- MoodeAudio 7.6 (Debian Buster) with active miniDLNA works good with the gmediarender-resurrect. (https://github.com/quatmo/gmrender-volumio/)
- [MusPnp](https://github.com/phpbg/muspnp/)
- [Go2TV](https://github.com/alexballas/go2tv)

# Home Assistant Operating System
- Home Assistant version core-2021.2.3. Used as a media player entity. Volume, play and pause all work. It also works tts.
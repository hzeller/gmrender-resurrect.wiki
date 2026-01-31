# Android
| Name | Links | Notes |
|------|-------|-------|
| AllConnect           | | Successfully streams YouTube & local videos. |
| AllStream            | | Streams perfectly, controls the volume. |
| BubbleUPnP           | [Play Store](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp) | <br>Works well with [ReadyMedia (miniDLNA)](https://sourceforge.net/projects/minidlna/), [Gerbera](https://github.com/gerbera/gerbera), and [Serviio](https://serviio.org/). <br>Also works as a media server. |
| DroidUPnP            | [F-Droid](https://f-droid.org/en/packages/org.droidupnp/)<br>[Github](https://github.com/trishika/DroidUPnP/)<br>[~~Play Store~~](https://play.google.com/store/apps/details?id=org.droidupnp&hl=de) | Works fine. Open source and can be installed from F-Droid. |
| DS Audio             | [Play Store](https://play.google.com/store/apps/details?id=com.synology.DSaudio) | Using Audio Station as server. |
| Go2TV                | [Github](https://github.com/alexballas/go2tv) | Streams local media from the phone. |
| Hi-Fi Cast           | [Play Store](https://play.google.com/store/apps/details?id=com.findhdmusic.app.upnpcast) | Works well with [MinimServer](https://minimserver.com/) and [Gerbera](https://github.com/gerbera/gerbera). |
| iMediaShare          | [Play Store](https://play.google.com/store/apps/details?id=com.bianor.amspersonal) | Works great as a controller. Streams local videos from the phone. |
| MediaHouse (free)    | [~~Play Store~~](https://play.google.com/store/apps/details?id=com.dbapp.android.mediahouse) | Works fine.<br> Detects [uShare](https://ushare.geexbox.org/) on Linux as media server. |
| Neutron Music Player | | |
| Streambels           | | Works fine as a controller. |
| UPnP Monkey          | [~~Play Store~~](https://play.google.com/store/apps/details?id=at.bcoder.upnpmonkey) | Supports multiple renders simultaneously. |
| RadioUpnp            | [Play Store](https://play.google.com/store/apps/details?id=com.watea.radio_upnp) | Works fine. Streaming internet radio. |
| Symfonium            | [Official page](https://symfonium.app/) | Streams music perfectly |
| WiiM Home App        | [Official page](https://wiimhome.com/app) | Streams music perfectly as DLNA Out MP3 128kbps/320kbps or FLAC 24-bit/48kHz |

# iOS
| Name | Links | Notes |
|------|-------|-------|
| Kinsky | | Works very well. Like Kinsky for Mac. |
| MediaController | | Works as DLNA server, renderer and controller. Serves local music files. |

# Windows
| Name | Links | Notes |
|------|-------|-------|
| Foobar2000 | [Website](https://www.foobar2000.org) | Use [UPnP/DLNA Renderer, Server, Control Point](https://www.foobar2000.org/components/view/foo_upnp) component. |
| Go2TV | [Github](https://github.com/alexballas/go2tv) | |
| MusPnp | [Github](https://github.com/phpbg/muspnp/) | |
| Windows Media 'Play To' | N/A | Allows you to play multiple audio tracks to multiple devices, but not in sync. |
| Windows 8/8.1 | N/A | Shows devices and can play both audio and video. Some apps like Xbox Music won't show the device even though it's installed when they play certain DRM protected content. | |

**Note**: Windows 8.1 RT with Marvell AVASTAR Wireless-N Network controller drivers V14.62.17215.91 won't properly receive UDP packets and therefore UPnP packets, so won't find the devices.

# Mac
| Name | Links | Notes |
|------|-------|-------|
| Go2TV | [Github](https://github.com/alexballas/go2tv) | |
| Linn Kazoo | [App Store](https://apps.apple.com/gb/app/linn-kazoo/id848937349) | Works also pretty fine. But has less functionality than Kinsky. |
| Linn Kinsky | | Works quite well as DLNA Controller. Browse music provided by a DLNA music server (like minidlna), or your local Files. iTunes plug in didn't work with me. |
| MusPnp | [Github](https://github.com/phpbg/muspnp/) | |

# Linux
| Name | Links | Notes |
|------|-------|-------|
| eezUPnP | [Website](http://www.eezupnp.de/) | Version 3.1.0.201710202124 works on a Raspberry Pi 3. |
| Go2TV | [Github](https://github.com/alexballas/go2tv) | |
| MusPnp | [Github](https://github.com/phpbg/muspnp/) | |
| Volumio 3 | [Website](https://volumio.com/en/) | Works well with miniDLNA plugin on Debian Buster.<br> See also: https://github.com/quatmo/gmrender-volumio/ |
| MoodeAudio | [Website](https://moodeaudio.org/) | Tested with v7.6 on Debian Buster. |
| Upplay | [Website](https://www.lesbonscomptes.com/upplay/index.html) | Works pretty well aside from some buffering issues. Tested with Control Point and Renderer on the same machine, Arch Linux, Upplay version 1.9.4. |

# Misc
| Platform | Name | Links | Notes |
|----------|------|-------|-------|
| Home Assistant OS | Media Player Entity | [Website](https://www.home-assistant.io/integrations/media_player/) | Tested with 2021.2.3 & 2023.1.7. Volume, play, pause and TTY all function. |
| BlackBerry OS | Native Music Player | | Playback works. No volume control. |
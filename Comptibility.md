<p><b>Android</b>
<ul>
<li>Streambels, another Android app works fine as a controller</li>
<li>iMediaShare, Works great as a controller, successfully streams local videos from the phone</li>
<li>AllConnect, Successfully streams Youtube, local videos</li>
<li>AllStream, Streams perfectly, controls the volume.</li>
<li>[MediaHouse \(free\)](https://play.google.com/store/apps/details?id=com.dbapp.android.mediahouse&hl=de): works fine, also detects [uShare](http://ushare.geexbox.org/) on Linux as media server</li>
<li>BubbleUPnP https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp Works well with minidlna as the server http://sourceforge.net/projects/minidlna/</li>
<li>I tried all above except the first one, UPnP Monkey is the best one.It supports multiple renders simultaneously https://play.google.com/store/apps/details?id=at.bcoder.upnpmonkey&hl=en</li>
<li>DroidUPnP works fine, it's open source and can be installed from F-Droid. 
    [DroidUPnP SourceCode](https://github.com/trishika/DroidUPnP/)
    [DroidUPnP PlayStore](https://play.google.com/store/apps/details?id=org.droidupnp&hl=de)
    [DroidUPnP F-Droid](https://f-droid.org/repository/browse/?fdfilter=droidupnp&fdid=org.droidupnp)</li>
</ul>
</p>

<p><b>Windows</b>
<ul>
<li>Windows Media 'Play To' feature works fine as well.  It allows you to play multiple audio tracks to multiple devices, but not in sync.</li>
<li>Windows 8/8.1 will show devices and can play both audio and video.  Some apps like Xbox Music won't show the device even though it's installed when they play certain DRM protected content.</li>
<li>Windows 8.1 RT with Marvell AVASTAR Wireless-N Network controller drivers V14.62.17215.91 won't properly receive UDP packets and therefore uPNP packets, so won't find the devices.</li>
</ul>
</p>

<p><b>Mac OSX</b>
<ul>
<li>Linn Kinsky - works quite well as DLNA Controller. Browse music provided by a DLNA music server (like minidlna), or your local Files. ITunes plug in didn't work with me. Understands OpenHome.</li>
<li>Linn Kazoo. Works also pretty fine. But has less functionality than Kinsky.</li>
</ul>
</p>
<p><b>iOS</b>
<ul>
<li>Kinsky works very well. Like Kinsky for Mac OSX (See above.)</li>
<li>MediaController works as DLNA server, renderer and Controller. Serve your local music files via the DLNA protocol, control a renderer or render music on your iPhone. Works good with the gmediarender-resurrect. Does not understand OpenHome.</li>
</ul>
</p>
<p><b>BlackBerry OS</b>
<ul>
<li>Native music player. Playback works; no volume control on the client side.</li>
</ul>
</p>
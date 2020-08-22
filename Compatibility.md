## Tested Controllers with gmrender-resurrect

This is a table of UPnP/DLNA controllers tested with gmrender-resurrect. Please enter the version of your controller and the gmrender version (please do a fresh 'git pull' and compilation to make sure you
test the latest version of gmrender resurrect).

You can determine the gmrender version by invoking

    $ src/gmediarender --version
    gmediarender 0.0.7-git; 2013-06-02_6870ac2
    ...

The version number in this case is **2013-06-02_6870ac2** (this contains the abbreviated git commit hash which helps to track down exact version numbers in case of failures).

If you find that there are problems with your renderer, please also file an issue, so that we can work to
fix the issue.

| Controller; Version; OS       | gmrender version   | OK ?| Remarks
| ----------------------------- | ------------------ | --- | ---------------------------------------------
| BubbleUPnP; 1.6.10.1; Android | 2013-06-02_6870ac2 | YES | Controller supports Gapless.
| Foobar2000; 1.2.6 with foo_out_upnp 1.0 beta 4; Windows 7           | ?                  | YES   |  Need to set 24bit in output devices              
| Leia; 0.6 alpha 2; Linux 64bit| 2013-10-29_e2eb785 | YES | Project seems abandoned
| Kinsky; 4.3.14; Android| 2013-10-29_e2eb785 | YES | Plays only first track in list
| AllCast; 1.0.3.2; Android| 2013-10-29_e2eb785 | YES? | Plays only media (pictures not supported)
| 2player; 2.0.77; Android | 2013-09-18_6d66c7b | YES | Controlling audio playback works
| HTC one native DLNA support; ; Android | 2014-02-05_4534644 | NO| Not visible
| BubbleUPnP; 1.8.4; Android | 2014-02-05_4534644 | YES| Impressed, it's perfect!!!
| UPnPlay; 0.0.84; Android | 2014-03-01_61f5a8f | YES | Audio works well
| ControlDLNA; 0.5.3; Android | 2014-02-05_4534644 | YES | Open Source Control Point
| UPnP Monkey;1.2; Android | 2014-03-01_61f5a8f | YES | Works perfect with audio! Free + no restrictions as in BubbleDLNA! Nice GUI. 
| Samsung Stock Music  Player App;6.0.1; Android | 2014-03-01_61f5a8f | YES | Streams Music from Smartphone to gmediarenderer.
| Kinsky;4.3.21;iOS | 	2015-05-06_aa3d02c | YES | DLNA Controller. Understands OpenHome. You need a music server like minidlna. Cant play locally stored music
|MediaConnect;3.1.2;iOS | 2015-05-06_aa3d02c | YES | DLNA Controller, Server and Renderer. Use your iPhone as Renderer, Server and/or Controller. Does not understand OpenHome. 
|Audio Station;6.5.3;Synology DSM | 2020-01-09_26d8f7e | YES | As DLNA Renderer, using Audio Station as server, DS Audio from Android as controller. Headless on Raspbian (libupnp-1.8.4; glib-2.58.3; gstreamer-1.14.4). Like a charm
| eezUPnP; 3.1.0.201710202124; linux.manjaro | 0.0.8_git2020-01-09_26d8f7e | YES| Using it headless on rpi 3, with minimserver running on the same rpi. starting with init.d
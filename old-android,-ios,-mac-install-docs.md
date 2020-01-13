Unused pages from the "install" namespace: android, ios, mac

# Android

## Version info

Once upon a time we had a Market version based on a port of sdl 1.2 to
android. While still up, this <span class="underline">branch</span> has
been <span class="underline">discontinued for years</span>.

Builds are compiled and uploaded periodically to
[sourceforge](http://sourceforge.net/projects/gemrb/files/Other%20Binaries/android/).
You can build it yourself too — check the README in the [android/
folder](https://github.com/gemrb/gemrb/tree/master/android).

## Requirements

  - Android 2+ (builds default to API level 17)
  - (a computer to transfer the games/demo from)

## Installation

1.  enable installing unofficial APKs on your device
2.  download the gemrb APK (see build link above)
3.  install gemrb via a file or APK manager
4.  optionally set up bigger fonts, either by using one of the mods or
    by using arbitrary vector [fonts](/plugins/ttf)

## Troubleshooting

Nothing special — check the logs; use alogcat if needed, search around.
[Common problems](/fap).

## Game Data Installation

While gemrb comes with a minimal demo and a minimal test mode, they are
not interesting to players. You will want to get either one of the games
or the bg2 demo.

Before continuing, you will likely want to install the
[widescreen](http://www.gibberlings3.net/widescreen/) mod and any other
community additions that you fancy.

Copy your prefered game to the device and then
<span class="underline">edit the GemRB.cfg</span>, so we will know where
to find it. This can be tricky, as the actual path can differ from
device to device\[1\], so don't just blindly copy it from the net\!

Read more about all of this [here](/installation#installing_the_games).

## Known issues

  - you usually need the widescreen mod to use the whole screen
      - you sometime need to compensate for the fixed toolbar on the
        phone, reducing the target resolution
  - gemrb is slow
  - [TODOs](/todo#mobile)
  - lacking contributors interested in android / mobile ([join
    us](/contribute))

<!-- end list -->

1.  eg. /mnt/sdcard/app-data/net.sourceforge.gemrb
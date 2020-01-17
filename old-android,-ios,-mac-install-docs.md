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

# iOS (iPhone/iPad/iPod Touch)

## Version info

Builds are compiled and uploaded automatically to
[sourceforge](http://sourceforge.net/projects/gemrb/files/Buildbot%20Binaries/Apple/IOS/).
Complete source to the iOS version of GemRB is contained within the
GemRB git repository. Anyone with an Apple developer certificate and
Xcode can download the source and compile themselves without the need to
jailbreak.

## Requirements

  - Jailbroken (or a dev certificate) iOS 4.3 or higher
  - iPhone/iPod touch require a retina display. (iPhone/iTouch 4 or
    above)
  - Computer with iTunes.

## Installation

1.  Jailbreak your device (or have a developer certificate. see below)
2.  Double click GemRB.ipa to add the application into iTunes.
3.  Use either iTunes+AppSync or Installous to install GemRB onto your
    device.
4.  ~~load the config file via iTunes file sharing to GemRB.~~ GemRB
    auto generates config files now.
5.  Follow the directions for "Game Data Installation" (see below)

## Alternate Installation (Codesign the app)

**Note: an Xcode project with an iOS target is available in the git
source and you can compile your own build. However, some iOS
customizations are not in the master repo and you will have to build all
dependent libraries yourself. SDL still has some bugs in source that are
patched in the iOS official distribution.**

The following assumes that you have a valid Apple iOS developer
certificate. As such it does not require a jailbroken device.

1.  Download GemRB.ipa as per instructions above.
2.  Download the AppResigner AppleScript from
    [GitHub](https://github.com/gorbster/AppResigner)
3.  Expand GemRB.ipa (rename to .zip), locate GemRB.app and drag it on
    AppResigner. Choose the appropriate developer identity when asked.

**Option 1**

1.  Drag the newly code-signed app on the Xcode Organizer and over your
    iOS device.

**Option 2**

1.  Replace Payload/GemRB.app with the re-signed application as an IPA
    by replacing GemRB.app with the one from AppResigner
2.  make sure no hidden files exist in Payload (I'm looking at you
    .DS\_Store\!)
3.  re-zip Payload with the iTunesArtwork and iTunesMetadata.plist
4.  rename the extension to .ipa
5.  follow the standard install instructions using your IPA.

## Troubleshooting

See [this](http://gibberlings3.net/forums/topic/22624-a) forum thread
for help.

GemRB for iOS can redirect stderr and stdout to a file (GemRB.log) in
the GemRB "Documents" folder by enabling "Debug" mode. Connect your
device to iTunes and download that file to your computer to open and
read in a text editor for troubleshooting. This file is truncated each
time you run GemRB.

## Game Data Installation

**You don't need widescreen mod to play fullscreen on iOS\!** All the
original data is in 4:3 ratio, iOS will scale everything to fullscreen
for you. You may widescreen if you wish, but you should only go up to
1024x768, otherwise things will be too small to play.

Its possible that widescreen mod will cause graphical corruption in the
intro videos, but it is negligible.

use iTunes to load games, configuration files, and ~~saves~~.

using iTunes File Sharing you can load files with the ".cfg" extension
to GemRB's documents; you can select which of these files to load at
runtime.

iTunes can also be used to upload games. simply create a zip archive of
the game directory and rename the file extension to the ***lowercase***
GameType for the game (ie BG1, BG2, IWD, PST...). When you run GemRB
after uploading a game you can choose to install the game which will
unzip the archive to "Library/GameType" and copy the default
configuration file and name it "foldername.gametype.cfg". This config
file will contain automatically generated paths to the data. If you
install a file that already exists the old one will be overwritten so
beware.

##### Crating Your Archive

These are some simple methods for crating a compatible archive, thought
far from the only way:

  - Mac: right click your game folder and select "Compress"
  - Windows: ???
  - Unix/Linux: from a command line *zip -r GameName.Gametype
    GameDirectory*

Be sure to rename the extension to the ***lowercase*** game type.

Depending on your IE game and what device you are using (iPad vs iPhone)
you will need to change your config resolution. If you don't have the IE
game modded with the widescreen mod the maximum resolution you can set
for iPhone (assuming your IE game supports it) is 800x600 and the
maximum for ipad (no widescreen mod required) is 1024x768.

## Features Unique to iOS

Any of these could be implemented on other platforms, although, some of
the code behind it is not in the GemRB branch. (I will share if asked
for it)

  - [Touch gestures](/input/touch)
  - per-pixel scrolling of TextAreas
  - [TTF font support](/plugins/ttf)
  - [Cocoa Application Wrapper](/cocoa) with special iOS features.
  - load games/config/saves via iTunes.

![ios sim](https://github.com/gemrb/gemrb.github.io/blob/master//assets/img/screenshots/ios_simulator_nov_19_2011_7.55.00_pm.png)
![ios kb](https://github.com/gemrb/gemrb.github.io/blob/master//assets/img/screenshots/ios-kboard.png)

## Known bugs

  - ~~resuming GemRB sometimes causes the audio to pause~~ fixed via
    hack. Still would like to find a proper fix.
  - possible crash issue regarding file handles when starting a new game
    (BG1)

## Known Issues (and bugs outside our control i.e. SDL bugs)

  - GameType=auto does not work. this is because iOS doesn't have a full
    python install. you could make it work your self by editing the
    info.plist and setting a PYTHON\_HOME environment variable to a path
    to a full python install from Cydia.
  - Its possible that widescreen mod will cause graphical corruption in the intro videos, but it is negligible.

## Known Issues With GemRB's SDL 2 driver (affects only builds after 0.7.0-292)
  * Cursors and tooltips dont work.
  * Modal windows don't have the darkening effect on the background interface.
  * gamma setting doesnt work.
  * Game Rendering is extremely inefficient (tho this was a problem before when using the compatibility layer too)

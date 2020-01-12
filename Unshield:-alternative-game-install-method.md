Table of contents:
- [Installing Baldur's Gate 1 data with unshield](#installing-baldur-s-gate-1-data-with-unshield)
  * [Preparation](#preparation)
  * [Install Required Data](#install-required-data)
    + [Extract Data](#extract-data)
    + [Re-Order Data](#re-order-data)
  * [Install Extra Data (optional)](#install-extra-data--optional-)
  * [Installing Tales of the Sword Coast (optional)](#installing-tales-of-the-sword-coast--optional-)
  * [Installing the Official patch](#installing-the-official-patch)
  * [Lower casing file names & checking for duplicate files](#lower-casing-file-names---checking-for-duplicate-files)
  * [Done](#done)
- [Installing the (BG2) data with unshield](#installing-the-data-with-unshield)
  * [Preparations](#preparations)
  * [Extraction](#extraction)
  * [Cleanup and reordering](#cleanup-and-reordering)
  * [Full Install](#full-install)
    + [TOB](#tob)
  * [Write permissions](#write-permissions)
  * [Installing the Official patches](#installing-the-official-patches)
  * [Lower casing file names & checking for duplicate files](#lower-casing-file-names---checking-for-duplicate-files-1)



# Installing Baldur's Gate 1 data with unshield

This page details the necessary steps to install the data for Baldur's
Gate 1 to use with GemRB. This guide is for the original English 5CD
version, but should be easily adapted for the DVD or other versions.

**Note about file name case:** You may run into problems on a case
sensitive file system, if some files are not overwritten when they are
supposed to. One way to make sure they do, is to lower case everything.
But that might break some external tools (e.x. NearInfinity is said to
have problems). If you're going to use such tools, drop the -L option
below for unshield. If you're making a Linux-only install with
Linux-only file operations, the file case **might** always match (at
least on the international DVD, there are a few files with same name but
different case, that should get overwritten). If you copy things from a
Windows installation, you are more likely to run into problems with file
name cases. For regular gaming, lower casing everything is safest.

## Preparation

Create a new directory for the Baldur's Gate data.

``` bash
mkdir bg1
cd bg1
```

## Install Required Data

### Extract Data

Insert CD 1. To extract the necessary data, enter the following
commands:

``` bash
unshield -L x /media/cdrom/data1.cab
# In the international version, extracted from the cab into Enlish/dialog.tlk (or your chosen language)
cp /media/cdrom/dialog.tlk . 
```

### Re-Order Data

Some of the files in the .cab files are extracted to the wrong place.
Move them with the following commands (for intl. version replace English
with your chosen language):

``` bash
mv minimumdata/* . && rmdir minimumdata

# At least when installing from my DVD, I needed to overwrite some files in the music dir with this command. I compared the contents to a wine install and they are identical.
mv recommended_music/music/* music/ && rm -r recommended_music

mv english_sounds/sounds/* sounds/ && rm -r english_sounds

cp -R english/* . && rm -r english
```

## Install Extra Data (optional)

If you want to play Baldur's Gate without need for the CDs, there are
some extra files to install.

Insert each CD in order (including CD 1), for each one entering the
following command (in the DVD version, they are all in the root of the
DVD):

``` bash
unshield -L x /media/cdrom/data*.cab
```

After extracting the .cab above, at least on my system some directories
(maybe files, too?) are read-only, so write permissions are needed, too.
The first command gives recursive write permissions from the current
directory (**beware** and make sure you're in the right directory\!).

``` bash
chmod -R u+rwX .
cp -R /media/cdrom/CD?/* .
```

## Installing Tales of the Sword Coast (optional)

If you have Tales of the Sword coast, you most probably want to install
it, too. It is quite straightforward (these are from memory / my bash
history, please test\!):

``` bash
unshield -L x /media/cdrom/data1.cab

# copy some files from CD:
cp -R  /mnt/cdrom/override/* override/.
cp -R /mnt/cdrom/cd6/* .

# Re-arrange some files
cp -R minimumdata/* . && rm -R minimumdata/
cp -R english/* . && rm -R english
```

If you wish to save HD space, you might not want to copy cd6/\* - but
who want's to play with the CD in the drive these days, HD's are huge
compared to what they used to be...

## Installing the Official patch

Most (all?) DVD/CD versions are not patched to the latest version (the
GOG version includes the latest patches AFAIK). You probably want the
patch to play (even with GemRB) and most definately if you want to
install any mods.

To install the patch without wine, you first need to extract the
self-extracting .exe file and then use unshield to extract the rest. 7z
seems to be able to extract the patches.

For TOSC - assuming you start in the BGI+TOSC directory, with the
official patch file (.exe):

``` bash
# Let's make a temporary dir to keep things dity
mkdir temp && cd temp
7z x ../BGTalesUS5512.exe # Replace with your INTERNATIONAL or UK patch 
unshield -L x data1
cp -R minimumdata/* ..
# note the international patch does not contain dialog.tlk
cp dialog.tlk ..
cd ..
rm -R temp
```

## Lower casing file names & checking for duplicate files

Just to be on the safe side, make everything lower case if you're on
Linux (or any OS / FS that is case sensitive) - or at least test for
duplicates (you might not want to make the actual renaming, if you
suspect a tool you're going to use will break). You should not get any
file name clashes\!

``` bash
convmv --lower -r . # if there are no errors / surprises, run:
convmv --lower --notest -r .
```

Of course you need to install convmv if you don't have it (or use some
other way to rename the files into lower case).

## Done

All of the data should now have been installed. Via these instructions,
CD1-5 are copied in to the data and movies folders, so those entries can
be commented out in the .cfg.

# Installing the data with unshield

This page will show you how to install BG2 and/or TOB. For instructions
on installing BG1, go to the page [unshield-bg1](unshield-bg1).

**Note about file name case:** You may run into problems on a case
sensitive file system, if some files are not overwritten when they are
supposed to. One way to make sure they do, is to lower case everything.
But that might break some external tools (e.x. NearInfinity is said to
have problems). If you're going to use such tools, drop the -L option
below for unshield. If you're making a Linux-only install with
Linux-only file operations, the file case **might** always match (at
least on the international DVD, there are a few files with same name but
different case, that should get overwritten). If you copy things from a
Windows installation, you are more likely to run into problems with file
name cases. For regular gaming, lower casing everything is safest.

## Preparations

Create the target directory and move there:

``` bash
mkdir bg2
cd bg2
```

## Extraction

Then run each .cab file through unshield. We pass the -L switch to make
all the files lowercase, since \*nix systems are case sensitive and some
files come in differently cased names (they wouldn't get overwritten
properly if you installed TOB). Example:

``` bash
# only the first bg2 cab needs to be extracted (verified)
unshield -L x /mnt/cdrom/DATA1.CAB
```

## Cleanup and reordering

You're left with a bunch of subfolders under the target directory. Do
the following to make it look more like an actual installation:

``` bash
# first remove some useless files
find _support* _engine* -delete

for i in hd0_*; do 
  mv "$i" "${i#hd0_}"
done

# For some versions (the inernational DVD version) there's no dir named 'sound', but instead sound_english.
mv sound sounds

mv cab/* .
rmdir cab

test -d cache100 && rm -r cache100 # contains a binary identical file as cache/cache150.txt, which, I believe, is a placeholder and can be deleted
rm -r mplayer # spam

# for an English (default) installation
cp -r english/* . && rm -r english

rm -r *french* *german* *spanish* *italian*
```

\*NOTE\*: If you have multiple dirs named like english\_data,
english\_sound etc., run also

``` bash
for i in english_*; do
  j="${i#english_}"
  if [[ -d $j ]]; then
    mv "$i"/* "$j"
  else
    mv "$i" "$j"
  fi
done
```

Or, you might have sound\_English, data\_English, cab\_ and
characters\_English:

``` bash
for i in *_english; do
  j="${i%%_english}"
  if [[ -d $j ]]; then
    mv "$i"/* "$j"
  else
    mv "$i" "$j"
  fi
done
mv sound sounds 
rmdir *_english
```

At least on the international DVD release, some files are still on the
DVD, that would be copied over by the windows installer (you might want
to use a temporary folder and lower case all file names, and then copy
over, to ensure files get overwritten if / when needed).

``` bash
cp -R /media/cdrom/Extra/* .
rm -R override/PreviewFiles

cp -R /media/cdrom/English .
cp -R English/Data/* data/. && rm -R English/Data
```

## Full Install

Some modifications require a full install. Also HDs are large, swapping
CDs is lame. Do the following commands:

``` bash
cp -R /media/cdrom/CD? .
## Organize to resemble a windows install (might be needed for mod compatibility, but GemRB should find the files even without this)
mv CD?/[Dd]*/[!aA]* data/.
```

### TOB

If you'll be installing TOB too, make sure you first extract the BG2
cabinet file. Similarly as with BG2, only the first TOB cabinet needs to
be extracted:

``` bash
unshield -L x /mnt/cdrom/DATA1.CAB
```

also do the following:

``` bash
find _support* _engine* -delete

cp -r hd025music/* music && rm -r hd025music

mv minimum_25_data_english/* minimum_25_data
rmdir minimum_25_data_english

cp -r minimum_25_data/* data && rm -r minimum_25_data

mv sound/* sounds

mv hd0/* .
rmdir hd0

cp -r hd0_override/* override && rm -r hd0_override

# for an English (default) installation
cp -r hd0_english/* . && rm -r hd0_english

rm -r *french* *german* *spanish* *italian*
```

Some files are still on the international CD (would be copied by the
windows installer, too). Again, you might want to use a temporary
folder, lower case everything and then copy over to make sure files get
overwritten.

``` bash
cp -R /media/cdrom/Extra/* . 
```

Copy the CD5 folder to HD (optional, but most probably you want to do
this, unless you want to keep the CD in the drive):

``` bash
cp -R /media/cdrom/CD? .
```

## Write permissions

When copying files from CD, some folders and / or files are read only.
If you get errors when installing mods, this might be the reason. Simply
run:

``` bash
chmod -R u+rwX .
```

## Installing the Official patches

Most (all?) DVD/CD versions are not patched to the latest version (the
GOG version includes the latest patches AFAIK). You probably want the
patch to play (even with GemRB) and most definately if you want to
install any mods.

To install the patch without wine, you first need to extract the
self-extracting .exe file and then use unshield to extract the rest. 7z
seems to be able to extract the self-extracting InstallShield exe files.

For ToB (SoA would be probably very similar) - assuming you start in the
ToB directory, with the official patch (.exe):

``` bash
# Let's make a temporary dir to keep things dity
mkdir temp && cd temp
# Do not use 26499, use 26498 (reason: mod compatibility, also 26499 is beta directx support patch only).
7z x ../BGII-ThroneofBhaal_Patch_26498_ENGLISH.exe # Replace with your INTERNATIONAL patch
unshield -L x data1
cp -R main/* ..
cd ..
rm -R temp
```

## Lower casing file names & checking for duplicate files
Just to be on the safe side, make everything lower case if you're on Linux (or any OS / FS that is case sensitive) - or at least test for duplicates (you might not want to make the actual renaming, if you suspect a tool you're going to use will break). You should not get any file name clashes!

<code bash>
convmv --lower -r . # if there are no errors / surprises, run:
convmv --lower --notest -r .
</code>

Of course you need to install convmv if you don't have it (or use some other way to rename the files into lower case). But convmv is a handy tool, you will find use for it sooner or later!

===== End =====
That's it, you're ready to run gemrb with BG2 or TOB. Don't forget to set CD5 in gemrb.cfg accordingly.

If you were installing from the DVD version and you have the wrong language, try copying the contents of the relevant dirs over the installation.
# Install Instructions
- [XnView (32-bit)](#xnview-32-bit)
- [XnView (64-bit)](#xnview-64-bit)
- [XnViewMP (32-bit)](#xnviewmp-32-bit)
- [XnViewMP (64-bit)](#xnviewmp-64-bit)
- [Susie (32-bit)](#susie-32-bit)
  - [Hamana](#hamana)
- [Imagine (32-bit)](#imagine-32-bit)
- [Imagine (64-bit)](#imagine-64-bit)

## XnView (32-bit)
http://www.xnview.com/

1. Download `BPG-xnview-XXXX.7z`
1. Extract files into `[program dir]\Plugins`
1. Rename or delete `[program dir]\Plugins\bpgdec.exe`
1. Download `BPG-dll-XXXX.7z`
1. Extract files into `[program dir]` (along with xnview.exe)
1. Edit `[program dir]\Plugins\Xbpg.ini` to change [encoding options](#encoding-options)

## XnView (64-bit)
http://www.xnview.com/

1. Download `BPG-xnview-XXXX-x64.7z`
1. Extract files into `[program dir]\Plugins`
1. Rename or delete `[program dir]\Plugins\bpgdec.exe`
1. Download `BPG-dll-XXXX-x64.7z`
1. Extract files into `[program dir]` (along with xnview.exe)
1. Edit `[program dir]\Plugins\Xbpg.ini` to change [encoding options](#encoding-options)

## XnViewMP (32-bit)
http://www.xnview.com/

1. Download `BPG-xnview-XXXX.7z`
1. Extract files into `[program dir]\plugins`
1. Rename or delete `[program dir]\plugins\bpgdec.exe`
1. Check if `avutil-55.dll` & `swscale-4.dll` exist in `[program dir]`
   1. If not, download `BPG-dll-XXXX.7z` and extract files into `[program dir]` (along with xnviewmp.exe)
1. Edit `[program dir]\plugins\Xbpg.ini` to change [encoding options](#encoding-options)

## XnViewMP (64-bit)
http://www.xnview.com/

1. Download `BPG-xnview-XXXX-x64.7z`
1. Extract files into `[program dir]\plugins`
1. Rename or delete `[program dir]\plugins\bpgdec.exe`
1. Check if `avutil-55.dll` & `swscale-4.dll` exist in `[program dir]`
   1. If not, download `BPG-dll-XXXX-x64.7z` and extract files into `[program dir]` (along with xnviewmp.exe)
1. Edit `[program dir]\plugins\Xbpg.ini` to change [encoding options](#encoding-options)

## Susie (32-bit)
http://www.digitalpad.co.jp/~takechin/

1. Download `BPG-susie-XXXX.7z`
1. Extract files into the plugin directory of your image viewers
1. Download `BPG-dll-XXXX.7z`
1. Extract files into the directory where the *.exe file exists

### Hamana
http://www.softpedia.com/get/Multimedia/Graphic/Graphic-Viewers/Hamana.shtml

A fast image viewer which supports Susie.

1. Download `BPG-susie-XXXX.7z`
1. Extract files into the `[program dir]`\DefaultSPIs
1. Download `BPG-dll-XXXX.7z`
1. Extract files into `[program dir]` (along with hamana.exe)

## Imagine (32-bit)
http://www.nyam.pe.kr/dev/imagine/

1. Download `BPG-imagine-XXXX.7z`
1. Extract files into `[program dir]\Plugin`
1. Download `BPG-dll-XXXX.7z`
1. Extract files into `[program dir]` (along with Imagine.exe)

## Imagine (64-bit)
http://www.nyam.pe.kr/dev/imagine/

1. Download `BPG-imagine-XXXX-x64.7z`
1. Extract files into `[program dir]\Plugin`
1. Download `BPG-dll-XXXX-x64.7z`
1. Extract files into `[program dir]` (along with Imagine64.exe)

# Encoding options
Most of image viewers have no GUI for custom plugins, so you need an encoding option file.
You can specify different options for 8-bit & 24-bit images.
The line started with `24:` indicates the options for 24-bit images, and `8:` for 8-bit images.

Supported options (see: [bpgenc](http://bellard.org/bpg/)):
- `-q (0~51)` set quantizer parameter (smaller gives better quality, default=`29`)
- `-f (420|422|444)` set the preferred chroma format (default=`420`)
- `-loseless` enable lossless mode (default=off)
- `-m (1~9)` select the compression level (1=fast, 9=slow, default=`8`)


Example:
```
8:-q 30
24:-q 25
```
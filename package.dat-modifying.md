## Package.dat (& toc.dat) modifying

Since every other version of this game contain its data very different way, it was a major headache to guess how to unpack vita version.

In PC version, for example, you can see many different folders with regular MT Framework files, such as ARC (.dds textures) and SNGW (.ogg sounds)

But in nativePSVita folder you can see only package.dat with size of 2,28 GB and toc,dat with size of 2.2 MB.

After two weeks of exploring, man, im tired.But that`s what I got so far.

## Total info

Unknown reason why toc.dat exists.

package.dat is zlib archive that contains everything, except .mp4 video files.

The reason why Capcom packed it like that was that PSV use exFAT, which have no data cache and very large cluster size.So unpacked archive with exact same amount of data wii be around 8 GB instead of 2.28 on vita only because there is 69K of separate 1KB files.

Each file have its signature (so you can find them through hex editor), but they have no names.

So there comes current limitation: **modded files has to be equal or less size than original ones.**

##Perform unpack of package.dat & package2.dat

1. Download QuickBMS on http://aluigi.altervista.org/quickbms.htm

2.Download QuickBMS REV2 script on http://aluigi.altervista.org/bms/resident_evil_rev2_vita.bms to quickbms folder.Also place package.dat here

3.Perform quickbms.exe resident_evil_rev2_vita.bms package.dat c:\output_folder

C:\output_folder - folder with unpacked files.

## Modifying sounds

Sounds store in WAV format, with RIFF signature.Most of them have 12KHz frequency and 36Kbps for mono and 72 Kbps for stereo bitrate.

It IS pretty compressed and sounds bad ingame, but currently there is no room for improvement.

_Usage:_

1.Perform Unpack (with the guide upper on the page).

2.Extract all .wav files somewhere else or remove unnecessary files.

3.As files have no real names, you have to guess which file you want to modify.

4.Use MPC-HC player to open these files.

5.As you found file you need to replace, open the old one with HxD, open package.dat, and search for this sound inside package.dat since it is uncompressed.
6.Convert new sound to .wav 

7.Change all old bytes (or less) with your new sound.

Maybe someday Ill write a python script for this.

## Modifying textures

Textures in .tex format (.dds), already separate from .arc, that`s the problem.

Separate by bytes in HEX:

0x0 - 0x4 (TEX. , archived - tEx of TeX) - signature of texture file (unknown?)

TEX files separated by 2 types: 

some of them comes with tEx or TeX header and nex to it some trash unknown bytes.

But in some cases there is regular "TEX.к" headers (use 54 45 58 00 9D), and after 8 bytes offset there is its size (height x width).

Uncompressed automatically:

0x5 - 0x1B - unknown raw data (maybe texture dimensions? idk lol)

0x1C - end - Texture itself (pixel data in DXT1?) - for 512 (513)K

0x3C - end - Texture itself (pixel data in DXT1?) - for 42 (43)K - currently known as 128x64

0x3C - end - Texture itself (pixel data in DXT1?) - for 21 (22)K - currently known as 64x64

0x38 - end - Texture itself (pixel data in DXT1?) - for 10 (11)K - currently known as 64x32 - some can use 0x3C

0x68 - end - Texture itself (pixel data in DXT1?) - for 2 (3)K - currently known as 32x16 - some can use 0x3C

The problem is strange sequence of bytes inside, and I still can`t figure it out. :C It looks like it IS broken and compressed inside archive, so you cant just guess everything by how it looks.Example of title screen texture:

![](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/fuckingtex.jpg) 
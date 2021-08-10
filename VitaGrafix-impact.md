## VitaGrafix usage with Revelations 2

As you may know, vitagrafix patch for Revelations 2 (and we talking about patch v1.04 ver) exists for a long time.However, most of players finds it unplayable because of low FPS Drops.

Well, thing are a bit more complicated.

Let`s check the beginning of campaigh.

Game is patched to v1.04, CPU/GPU is under max overclock (494/222/222/166 for CPU/ES4/BUS/XBR).

Game will be launched in two resolutions for test purposes: 960x544 and 480x272 (four times lower).

Also, as game filter even IB with linear filtering, I disabled any filtration (SCE_GXM_TEXTURE_FILTER_LINEAR -> SCE_GXM_TEXTURE_FILTER_POINT) using https://github.com/swosho/Vita-Bilinear (recompiled)

### Note that with modified version these drops related with resolution may disappear.

***

![](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/sample1.png)

Noticeable FPS drop in first cutscene in full resolution, but game still playable.No problems.CPU is not overloaded too.

![](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/sample2.png)


Heavy FPS drop with unknown reason.Lower resolution doesnt help at all.I mean, even when I set 16 by 9 (pixels) fps here is still the same.

One interesting thing about it that overclocking or downclocking ES4 here have no impact, but downclocking BUS (CPU <-> DRAM) from 222 to 111 can cause drop up to 10 FPS.

CPU is not overloaded too.
![](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/sample3.png)

Noticeable FPS drop in first cutscene in full resolution, but game still playable.No problems.CPU is not overloaded too.

![](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/sample4.png)

Heavy FPS drop with full resolution.30 FPS in half res, but there are much places with same drops not related with resolution.

## FPS

Patching FPS is another pain in ass.

sceDisplaySetFrameBuf_withWait() or patching SetFrameBuf to NOP doesnt work -> game use its own custom FPS limitation system.
## PCSF00728, patch 1.04

Known & working values:

- 0:0xCCFE76 - IB width adress (used in vitagrafix successfully) (value range: 16 - 960, default 720)

- 0:0xCCFE7E - IB height adress (used in vitagrafix successfully) (value range: 9 - 544, default 408)

Values with no effect:

0:0xD0E734 0x40000 - sceKernelChangeThreadCpuAffinityMask - as I can see, value of 80000 can add additional CPU core for internal job system.However, nor ThreadOptimizer, nor manual value changes takes no effect.

_Can be usable in some cases, i.e. for example in_
![there](https://github.com/mrdivdiz/Revelations2Fix/blob/main/images-wiki/img1.png)
![there](https://static.wikia.nocookie.net/residentevil/images/5/53/Resident_evil_revelations_2.0.0_cinema_1280.0.jpg/revision/latest?cb=20140902100629)
Where high CPU overload caused by AI can drop FPS from 30 to ~25 or even lower.


0:0xCBA2F6 - sceKernelChangeThreadPriority


Unknown values:

Parameter Buffer size?

sceGxmGetRenderTargetMemSizes???
#0:0xBF7436 uint32(0x93F0 + 4 * 1024 * 1024)
#-1 mb endless loading
#+1 no effect
#+4 no effect
#0:0xBF7436 uint32(0x8060 + 4 * 1024 * 1024) 
#-1 no effect
#-4 no effect
#+4 no effect
#0:0xBF743E uint32(0x8225 + 4 * 1024 * 1024) 
#-4 crash at cutscene
#-2 no effect
#+4 no effect
#0:0xBF7442 uint32(0xC20 + 4 * 1024 * 1024) 
#-4 no effect
#+4 no effect
#0:0xBF73B8 uint32(0x93F0 - 4 * 1024 * 1024) 
#+4 no effect
#-4 no effect
#0:0xBF73BC uint32(0x8060 - 4 * 1024 * 1024)  
#+4 no effect
#0:0xBF73C0 uint32(0x8225 + 12 * 1024 * 1024)  
#0:0xBF73C4 uint32(0xC20 + 4 * 1024 * 1024) 


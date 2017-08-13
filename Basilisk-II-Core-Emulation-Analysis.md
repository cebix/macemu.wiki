Emulation core refers to M68k CPU guest instruction translate into non-M68k CPU host instruction (Intel X86, AMD64, ARM and PPC). Besides CPU core emulation, we have a [separate page](Basilisk-II-Peripheral-Hardware-Emulation-Analysis) to describe 68k Macintosh peripheral hardware emulation such as timer, ethernet, audio and etc.

## History

```
The fact described below is purely based on: 
If it is on the Internet it must be true.
```

Basilisk II CPU emulation was first started by Christian Bauer. From the initial source code, it has an original root from another M68k Amiga emulation project called [UAE](https://en.wikipedia.org/wiki/UAE_(emulator)). By performing diff between early commit set **2bebaceabc7646d** in macemu git repo and [UAE v0.8.10 source code](https://sourceforge.net/projects/uae-archive/files/source%20code/), we can find that the files build68k.c, cpuopti.c, gencpu.c and table68k are almost identical. For further reading on UAE, you can go to UAE People Section in [WinUAE documentation](http://www.vware.at/winuaehelp/).

From code commit history, Gwénolé Beauchesne is the key contributor to Basilisk II CPU emulation. He added JIT translation (a.k.a dynamic binary translation) to speed up emulation. TODO...

## Source Code
For non-M68k CPU emulation, the source code is under **src/uae_cpu** folder.'



TODO -- overview of Glue/Adapter, UAE CPU, FPU and JIT.

## Addressing
TODO

## Static Analysis
TODO

## Dynamic Analysis
TODO

## Bibliography
1. 
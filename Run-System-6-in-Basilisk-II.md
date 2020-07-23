What
====

BII has been enhanced its support for System 6.

- Load System from a large emulated hard disk.
- Set the guest OS screen resolution at any arbitrary combination rather than `512x342`.

How
===

- Build BII with memory banks addressing. See [the compilation guide](Basilisk-II-Compilation-Guide). Enabling with SDL2 is highly recommended due to its GPU hardware acceleration, scale the guest OS screen at any factor and better key code mapping.
- Use Mac SE ROM with MD5 hash `9fb38bdcc0d53d9d380897ee53dc1322`.
- RAM size is limited to 4MiB. Below is my sample configuration `.basilisk_ii_prefs`.

```
displaycolordepth 1
disk /home/Ricky/repo/68K.Mac/BasilikII/DiskImage/MacImage.6.0.8.dsk
extfs /home/Ricky/repo/68K.Mac/Apps
screen win/1280/500
seriala /dev/ttyS0
serialb /dev/ttyS1
udptunnel false
udpport 6066
rom /home/Ricky/repo/68K.Mac/BasilikII/ROM/MacSE.ROM
bootdrive 0
bootdriver 0
ramsize 4194304
frameskip 1
modelid 5
cpu 0
fpu false
nocdrom true
nosound true
noclipconversion false
nogui true
jit false
jitfpu true
jitdebug false
jitcachesize 8192
jitlazyflush true
jitinline true
keyboardtype 5
keycodes false
keycodefile /home/Ricky/repo/68K.Mac/BasilikII/keycodes
mousewheelmode 1
mousewheellines 3
dsp /dev/dsp
mixer /dev/mixer
ignoresegv false
idlewait true
```

Demo
====

- [A screen cast demo of scaling guest OS in Basilisk II with SDL2 for System 6](https://youtu.be/br5Hjt9F6X4)
- [A screen cast demo of System 6 ROM patch with arbitrary resolution](https://youtu.be/aXzM8t_u3zI)
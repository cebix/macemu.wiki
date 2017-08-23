Table of Contents
=================

   * [Assumption](#assumption)
   * [Disassemble original 68k Mac ROM](#disassemble-original-68k-mac-rom)
      * [Disassemble with cxmon](#disassemble-with-cxmon)
         * [Build cxmon](#build-cxmon)
         * [Use cxmon](#use-cxmon)
      * [Disassemble with radare2](#disassemble-with-radare2)
         * [Build radare2](#build-radare2)
         * [Use radare2](#use-radare2)
   * [Mac ROM in Basilisk II emulation](#mac-rom-in-basilisk-ii-emulation)
      * [Initialization](#initialization)
      * [Patching](#patching)
      * [Execution](#execution)


# Assumption
The analysis below is based on the study of Performa old world ROM with md5 hash `af343f3f1362bf29cefd630687efaa25`. I found that Performa ROM works great for System 7 and Mac OS 8.1.


# Disassemble original 68k Mac ROM
Assuming you get Mac ROM binary file for BII from somewhere, the next step is to poke around it. ROM file is a collection of data and M68 machine code that performs hardware test at boot time, provides low level common routine such A-Trap and etc.

For emulation purpose, BII patches original ROM so that it can handle hardware interrupt, A-Trap and etc with emulated devices. I will demo disassemble Mac ROM with cxmon and radare2.


## Disassemble with cxmon


### Build cxmon
```bash
$ cd macemu/cxmon
$ ./bootstrap
$ ./configure
$ make
$ sudo make install
```


### Use cxmon
The command below disassemble ROM file and dump the text into an external file. 

```bash
cxmon -m ‘[ 0 “PERFORMA.ROM”’ ‘d68 0 fffff’ > PERFORMA.ROM.DISAM
```
You can also run cxmon in standalone interactive mode or even enable `--with-mon` option in BII build to debug at runtime. Please refer to [cxmon help](https://github.com/cebix/macemu/blob/master/cxmon/README)


## Disassemble with radare2


### Build radare2
Build radare2 from [git repo](https://github.com/radare/radare2). You also need to build [acr](https://github.com/radare/acr).


### Use radare2
There are long document of radare2. TLDR;  Here is an example:

```bash
[Ricky@xps ROM.Disas]$ radare2 PERFORMA.ROM 
 -- Switch between print modes using the 'p' and 'P' keys in visual mode
[0x00000000]> e asm.arch=m68k
[0x00000000]> pd 10 arch=m68k
            0x00000000      066842140000   addi.w 0x4214, 0x0(a0)
            0x00000006      002a067c4efa   ori.b 0x7c, 0x4efa(a2)
        |   0x0000000c      00804efa007c   ori.l 0x4efa007c, d0
        |   0x00000012      32f10100       move.w (a1, d0.w), (a1)+
        |   0x00000016      00000044       ori.b 0x44, d0
        |   0x0000001a      0007ec10       ori.b 0x10, d7
        |   0x0000001e      4efa1220       jmp 0x1220(pc)
        |   0x00000022      000d2da0       invalid
        |   0x00000026      4efa22e8       jmp 0x22e8(pc)
        |   0x0000002a      4efa0060       jmp 0x60(pc)
```
 

# Mac ROM in Basilisk II emulation


## Initialization
**TODO** add more

## Patching
After BII loads ROM from file into memory, it patch ROM in `PatchRom()` function from file src/rom_patches.cpp.

**TODO** add more


## Execution
Emulation starts at relative address `0x2a` i.e (MacROMBaseMac + 0x2a) in patched ROM. **TODO** add more

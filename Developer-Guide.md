Table of Contents
=================

   * [Introduction](#introduction)
   * [Basilisk II](#basilisk-ii)
      * [Basilisk II Source Code](#basilisk-ii-source-code)
      * [Basilisk II Emulation](#basilisk-ii-emulation)
      * [Basilisk II Technical Document](#basilisk-ii-technical-document)
   * [SheepShaver](#sheepshaver)
   * [Emulation](#emulation)
      * [68K instruction set and architecture](#68k-instruction-set-and-architecture)
      * [Power PC instruction set and architecture](#power-pc-instruction-set-and-architecture)
      * [Macintosh OS Internals](#macintosh-os-internals)
      * [Emulation and Virtualization in general](#emulation-and-virtualization-in-general)
      * [Dynamic Binary Translation](#dynamic-binary-translation)
   * [External Resource](#external-resource)
   * [Credits](#credits)

# Introduction

This is the developer guide for macemu project Basilisk II and SheepShaver. It is intended to serve as a centralized place for Macintosh enthusiasts to share their findings and knowledge of Motorola 68K and IBM Power PC emulation.

Neither Basilisk II nor SheepShaver have good technical documentation. For example, with SheepShaver, unless you dig very deep into the code or search on the Internet, you have no clue what guest CPU it is trying to emulate. This posed a serious problem for maintaining these emulators in the future.

All notes and insights are welcome, regardless of the level of technical knowledge. We believe that everyone knows a little bit here and there. Given enough time and involvement from the community, we will gain a bigger and better picture of what is going on inside Basilisk II and SheepShaver.


# Basilisk II

## Basilisk II Source Code
* [Structure Overview](Basilisk-II-Source-Code-Overview)
* [Compilation Guide](Basilisk-II-Compilation-Guide)

## Basilisk II Emulation
* [CPU Core Emulation Analysis](Basilisk-II-Core-Emulation-Analysis)
* [ROM Analysis in Basilisk-II Emulation](ROM-Analysis-in-Basilisk-II-Emulation)
* [Peripheral Hardware Emulation Analysis](Basilisk-II-Peripheral-Hardware-Emulation-Analysis)

## Basilisk II Technical Document
* [Basilisk II original technical manual, Christian Bauer](http://basilisk.cebix.net/TECH)
* [Technical details of sheep_net module in Linux, Ricky Zhang](https://github.com/cebix/macemu/blob/master/BasiliskII/src/Unix/Linux/NetDriver/README.md)

# SheepShaver
* TODO

# Emulation

## 68K instruction set and architecture
* [Motorola M68000 Family Programmer's Reference Manual](http://www.nxp.com/docs/en/reference-manual/M68000PRM.pdf)
* [Assembly Language Programming for the 68000 Family](http://dev-docs.atariforge.org/files/Asm_Lang_Prog_68K_Family.pdf)

## Power PC instruction set and architecture
* TODO

## Macintosh OS Internals
* Inside Macintosh Volume VI. This books provides details in System 7.

## Emulation and Virtualization in general
* [A Youtube video explains how emulation works](https://www.youtube.com/watch?v=QIUVSD3yqqE&feature=youtu.be&t=4m23s)

## Dynamic Binary Translation
* [QEMU, a Fast and Portable Dynamic Translator, Fabrice Bellard](https://www.usenix.org/legacy/event/usenix05/tech/freenix/full_papers/bellard/bellard.pdf)
* [Porting the QEMU virtualization software to MINIX 3, Erik van der Kouwe.](http:/www.minix3.org/theses/kouwe-qemu.pdf) Note Section 2 Virtualization provides a good survey on virtualization and binary translation.
* [QEMU Tiny Code Generator technical doc.](http://wiki.qemu.org/Documentation/TCG) Note this design is **not** employed in Basilisk II emulation core.

# External Resource
* [macemu upstream Git repo](https://github.com/cebix/macemu)
* [emaculation forum](http://www.emaculation.com/forum/)

# Credits
Contributor to the developer guide:
* [Ricky Zhang](https://github.com/rickyzhang82)
* [Mike](https://github.com/barbeque)
*
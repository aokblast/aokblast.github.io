---
title: "2026 Final Summary of My Open-Source Contributions"
date: "2026-12-28"
draft: false
summary: ""
description: ""
toc: false
readTime: true
math: false
tags: []
showTags: true
---

I am trying to start writing some blog posts from next year. The first thing I want to do is to record my OSS contributions every year.

This year, I mainly worked on Compiler (LLVM) and Operating System (FreeBSD). Due to military duty, I was off from the beginning of this year till Lunar New Year.

# LLVM

Let's start from the compiler side. I worked on various LLVM components, ranging from middle end optimization, compiler-rt, and binutils to LLDB.

## Middle End

For the middle end, I worked on passes like SCCP, LICM, and GVN.

### GVN

GVN contains a lot of code. There are two GVN passes in LLVM (GVN.cpp and NewGVN.cpp). The internal algorithms are different. One is hash based and the other is equality based.
Currently, NewGVN is not enabled in the default pipeline and contains many miscompilations. In normal GVN, we have two variants, one is MDA based, the other is MSSA based.
The MDA based one is now used in the default pipeline. We are moving toward the MSSA based one, which can (theoretically) provide a much bigger compile-time improvement. I have some patches under review to fill the gap between MSSA and MDA. I hope we can enable MSSA based GVN starting from next year.

I list some points that might be worth noticing:

1. [Totally retire pre-optimized MemoryUse in MSSA](https://github.com/llvm/llvm-project/pull/240516)
2. [Scan clobbering memory dependency in the local block for MSSA](https://github.com/llvm/llvm-project/pull/248803)
3. [More precise AA result for lifetime tagging](https://github.com/llvm/llvm-project/pull/247924)

### SCCP

Constant propagation in LLVM is very textbook-style, which basically works on a lattice. Some improvements are missing (FP constant range and monotonic LCSSA detection). I think I will start working on this from next year.

1. [Fill some gaps in structure support](https://github.com/llvm/llvm-project/pull/225946)
2. [Undef and poison check in structure (benefits freeze) for ValueTracking](https://github.com/llvm/llvm-project/pull/226748)
3. [Disable byval ptr propagation](https://github.com/llvm/llvm-project/pull/244824), hard to trigger + miscompilation

## Clang Front End

Not so much, but basically fixing some special C++ cases.

1. [Handle alias template correctly when there is no valid substitution](https://github.com/llvm/llvm-project/pull/227501)
2. [Sync the behavior of nothrow new with the standard](https://github.com/llvm/llvm-project/pull/226753)
3. [Fix for a very weird `# 0` line marker in C](https://github.com/llvm/llvm-project/pull/227559)

## LLDB

Basically maintaining and reviewing FreeBSD support (userspace and kernel space) in upstream.

The only cross-platform thing is that I implemented [auxiliary library support in LLDB](https://github.com/llvm/llvm-project/pull/208905) by modeling it as ReExported symbols.

This is not that good since, generally, MachO provides a per-symbol ReExport list, while in ELF it is just a DT entry saying that a library can override symbols. ReExported symbols in LLDB were initially for MachO support, and there was no other consumer before my patch. This is not a 100% match. But it causes no problems now, so it might be a possible architectural improvement for LLDB next year.


## Binutility

### readelf

Implement the [PN\_XNUM extension in ELF](https://github.com/llvm/llvm-project/pull/165278). This is basically Solaris stuff that makes ELF support more than 65535 segments.

This is required for FreeBSD as our coredump file maps each mmap into its own segment.

jh7370 says that we don't want to support it in other binutils tools (objcopy or nm). So there will be no future improvement for this. Only the LLVM binary and readelf parts are done.

There is a pending patch that tries to deduplicate error reports in LLVM, but basically the only consumer is readelf now. Not sure whether it is worth pushing or not.

### strings

strings is a very interesting one. I tried to [use a block buffer](https://github.com/llvm/llvm-project/pull/163073) to make strings use 1/1000 of the memory with a 1.3x speedup.

This is totally competitive programmer style coding with many rounds of communication. It is now in a very strange shape. There are some follow-ups that make llvm-strings support multiple kinds of Unicode (even in big endian ...) using CRTP based on my shitty strings function.

## Behavior changes for FreeBSD

1. [FreeBSD now points to ld.lld by default](https://github.com/llvm/llvm-project/pull/190596), which prevents it from being preempted by GNU ld or gold
2. [PIE is now enabled by default](https://github.com/llvm/llvm-project/pull/206139), matching what we have in base
3. [Raise the minimum requirement of FreeBSD to Pentium 4 by default](https://github.com/llvm/llvm-project/pull/183554), which makes SSE2 a requirement


# FreeBSD

I mainly worked on the USB stack, pthread library, bhyve, and x86 drivers.

## USB stack

The main work for this year on FreeBSD USB is to support 3.1 and 3.2 stuff in kernel and userspace. Descriptor parsing, speed reporting to xHCI and userspace, and userspace support are needed. The patch set can be traced from [the commit history of USB 3.1 and 3.2 changes](https://github.com/freebsd/freebsd-src/commits/5cc08734add2c758b225a190a562101ac1878437/).

Some other related improvements:

1. [TRB construction refactor in xHCI](https://github.com/freebsd/freebsd-src/commit/e0b235ecd4fa9a67578be68057dbcad797f96397)
2. [Don't allocate all 255 devices for a controller](https://github.com/freebsd/freebsd-src/commit/b68b746e1a2643ef9df2456c0d5a19910bfdc26b)
3. [Do a fast mapping from stream id -> slot](https://github.com/freebsd/freebsd-src/commit/f8a67d6ff5e7c89ee2ffd4b05a68d2f2b29db1a1)
4. [Cleanroom libusb 1.0.27 implementation](https://github.com/freebsd/freebsd-src/commit/34bb38445b0713f2a5ca5678852de0d4b0bb015a). This is a huge gap to fill for the entire 10+ years missing in libusb
5. [Do not trigger enumeration of all ports at once in hub](https://github.com/freebsd/freebsd-src/commit/ac536ca9166fa023a21ffa4e41e52588ecaa47c6)

## Pthread library (libthr)

Multiple bug fixes (races) and some performance improvements:

1. [Cache pshared key](https://github.com/freebsd/freebsd-src/commit/7806832f23fb31d28386d42692b221776c9f4ee4)
2. [Reorder mutex to prevent false sharing](https://github.com/freebsd/freebsd-src/commit/99edcc3bd52614c6cf972ea8424a7807ed3fe1e3)

## Misc

1. [Add ACPI fan driver](https://github.com/freebsd/freebsd-src/commit/116216477e8a8acad97daf3d7f3dba2a3917db01)
2. Some hwpstate, CPPC driver improvements: [CPPC support on AMD](https://github.com/freebsd/freebsd-src/commit/3e6e4e4a0d42fa24f3b2a1c087e9ad25f9594081), [hwpstate_amd refactor](https://github.com/freebsd/freebsd-src/commit/191f47bcd65097599a962b46ae293e5ebe4e5b67), [8-bit scale on Intel](https://github.com/freebsd/freebsd-src/commit/8452afeb5682052b2533363ee3351d6d0e183e60)
3. Bug fixes for [Hyper-V](https://github.com/freebsd/freebsd-src/commit/5b1f1fd624352840cd9666447ff9cdebeaf910d4) and [nested page over LA57](https://github.com/freebsd/freebsd-src/commit/ef26f64c11220ea303de16d088c585f9d2908b0f)
4. [Double buffer in bootloader](https://github.com/freebsd/freebsd-src/commit/32da2f23ae4d18888d34682b0ddb49ec80c0bb26)
5. [Jump to UEFI setup in loader](https://github.com/freebsd/freebsd-src/commit/9bf34822462933f11dccc7554f76d9727144fa48)
6. [Kernel tty response support](https://github.com/freebsd/freebsd-src/commit/15f3cd95eb44208c2f5405fb9ccab5e8baccfee2)


## Something for next year

I also have some POC work over the GPIO PIC interface and bhyve virtio-1.0. For GPIO, a device can have its interrupt wired to a GPIO controller instead of its parent (for example, an IIC touchpad), and we cannot set that up correctly on x86 now. My POC models the GPIO controller as a PIC, like what we do for MSI, and amdgpio is the first consumer. For bhyve, the POC adds the virtio 1.0 PCI transport and enables it on the existing devices.

Also, kernel control flow integrity (KCFI) from clang needs to be merged. It doesn't need LTO, so it is a good fit for our kernel. Some function signature mismatches need to be fixed along the way.

CPUFreq needs to support a CPPC based interface. The current one is built around a list of frequencies, but CPPC works on an abstract performance scale, so the two don't match well. I have some work on parsing the ACPI \_CPC object as the first step.

Leak Sanitizer support for FreeBSD. LSan can call dl\_iterate\_phdr recursively from different sanitizer contexts, so our libc needs some changes first.

Bolt runtime bootup. Some FreeBSD fixes are already in upstream, and the runtime is the next part.


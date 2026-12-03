---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
title: "KernelSU Support"
---
[ <-- Back](../)
# KernelSU support for Exynos 7420
KernelSU is a kernel root soultion. This is different from Magisk you install via a ZIP.

KernelSU can be harder for apps to detect, meaning you have a greater chance of passing Play Integrity and root checks.

You cannot use Magisk and KernelSU together.

This is possible due to GitHub user @backslashxx porting KernelSU to legacy kernels.

# How to use KernelSU
Because this is an unofficial port, we cannot just use the regular KernelSU manager. You will have to download backslashxx's modified manager instead.

We require v3.1.0 for the version currently baked into my ROMs. This can be found here:

[v3.1.0 32302 KernelSU Manager Download (Mirrored from @backslashxx)](https://github.com/fakemanoan/LineageOS-Releases/releases/download/KernelSU_Legacy_3.1.0_32302/KernelSU_v3.1.0_32302-release.apk)

After you install the manager above, you can use KernelSU as normal. 

KernelSU is built into all of my ROMs by default. I currently do not offer a boot image without KernelSU. 

SusFS is NOT implemented

# What can be done with root?
You can do some essential things:
- Bypass Google's Play Integrity checks, unlocking some apps, RCS messaging and GPay
- Use apps that require root
- Undervolt with an appropriate kernel (not supported)

# Disclaimer
Having root access on your phone can be dangerous. Only install trusted modules. There have been many instances of malicious root modules wiping or bricking devices, so be careful. 
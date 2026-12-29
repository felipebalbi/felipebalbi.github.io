+++
title = "Programming the Atari 130XE, part 1: Setting up the workstation"
date = 2027-03-24T09:00:00
draft = true
description = """
Learning to program on the Atari 130XE as if it were 1985. First up,
getting the machine ready to write, assemble and debug its own software.
"""
[taxonomies]
tags = ["atari", "6502", "retrocomputing", "mac65"]
+++

I want to learn how to program the Atari 130XE as if it were 1985.
And when I say *on the Atari*, I mean I want to sit down at the 130XE,
type in my source, assemble it, run it and figure out what I did wrong
using the very same machine.

This is the first in a series of posts documenting how I get on. Today
I'm going to set up the workstation and find out whether I can pick up
where I left off after switching the Atari off for the night.

<!-- more -->

<style>
  article p > a > img:only-child { margin-inline: auto; }
</style>

## Why 1985?

That's the year Atari introduced the 130XE. What I'd like to know is
how people actually developed software on it back then. Suppose I've
just found a bug in the debugger. How do I get back to the offending
line in the editor, make a change and try it again? How much of my work
survives the trip?

I could answer a fair number of questions about the 6502 with a
cross-assembler on my laptop. I'd still have no idea what it was like
to spend an evening going back and forth between MAC/65 and DDT.

The 130XE itself is bone stock. I'll happily plug modern peripherals
into it where they make life easier. FujiNet, for example, lets me keep
a pile of disks on an SD card. I have no particular desire to find out
how many evenings I can lose to a bad floppy. I do want to know what
I need to save before I let the assembler loose in RAM.

## What am I trying to build?

Eventually, I'd like to have a little virtual pet running on the 130XE.
It'll need to eat, sleep and occasionally remind me that I've forgotten
to feed it. Before I get that far, I have a few questions.

How do I draw the pet? What would an editor for those drawings look like
on the Atari? How do I get a sound out of POKEY, and how do I get that
sound to happen at the right point in an animation?

By the time I've drawn the first frame I suspect I'll already want a
better way to draw the second. So the graphics editor gets to be part
of the project too. I suspect this is going to take a while.

[![Atari 130XE with COLOR in the editor and the manual beside it.][desk]][desk]

That's my development machine. A stock 130XE, 128 KiB of RAM, the
original MAC/65 cartridge and a hard copy of my *MAC/65 & DDT Companion*.
If you squint at the screen you can see practically the entire program
we'll use to check the setup. Please don't squint. I've put the
[screen captures and disks](#downloads) at the end.

## Two versions of MAC/65

I have two versions of the editor here. The original cartridge runs
MAC/65 3.6. The other is my own MAC/65 2027 build running on a modified
A8PicoCart. Here's the latter waiting for me to type something.

[![The 130XE at the MAC/65 Release 2027 Edit prompt.][editor]][editor]

That little “3.6 base” on the screen matters to me. Most of my changes
are to the user interface. I'd like someone with the original cartridge
to be able to follow along. If a particular exercise depends on something
I've changed, that's worth finding out and writing down.

The cartridge includes DDT, a debugger. Having the editor, assembler
and debugger available together means I can stop, look at memory and
go back to the source without fetching another tool from disk.

What if I want to go back to DOS to have a look at the directory?

This is one thing I rather like about SpartaDOS X. On my setup I can
type `DOS` in MAC/65, poke around at the DOS prompt, type `CAR` and
there's my source, right where I left it. SDX saves the cartridge's
working memory to disk on the way out and restores it on the way back.

DOS XL 2.30 has a `CAR` command too. In fact, when I press **T** in the
DOS XL menu, the menu types `CAR` for me. If all I've done is look at
the directory, I can go straight back to editing. Where did DOS XL put
my source while I was away?

It left it in RAM. MAC/65 gets a warm start and keeps the lines already
in memory. Load another program into that space and the story changes.
My *MAC/65 & DDT Companion* covers this under “Warm Start” in the
introduction. The DOS XL manual describes `CAR` in section 5.2.

Either way, I can spend all evening going back and forth and still have
no source file I can put on a fresh work disk. I'll come back to that
distinction when I try to save the program.

## Two drives and a very small filing system

For the exercise below I'm using DOS XL 2.30, the same version I used
in Appendix D of the Companion. Here's how I've divided the work.

| Drive | Contents | Access |
| --- | --- | --- |
| `D1:` | DOS XL 2.30 | Read-only for these experiments |
| `D2:` | Whatever I'm working on | Read/write while developing |

The nice thing about having a second drive is that I can make a complete
mess of my work disk and still boot the machine. I also get to leave the
DOS disk alone when I start something new.

For now I'm using FujiNet. An ATR is a disk image, so I can keep a
directory on the SD card for each phase of the project. The Atari sees the files
inside the mounted image. Moving that image into a different directory
on the SD card changes the path I give FujiNet. I still type `DIR D2:`
on the Atari.

When I was using SDX I thought I had to open the FujiNet web interface
on every boot and click **Mount All Disks**.
I'd click it, look at the [Mount List][slots] and see precisely what I
saw before clicking it.
The Atari would boot. Very scientific.

Here's the setting I was missing on my FujiNet, running v1.6.1.

[![FujiNet Boot Settings with Mount All selected.][auto]][auto]

Under **Boot Settings**, I selected **Mount All** for the CONFIG boot
mode and saved it. Now I can turn the machine on and boot normally.
The Mount List tells me which disks I've picked. Boot Settings answers
the much more interesting question of whether I have to get up and
find another computer before I can use this one.

There's another distinction that's easy to lose when dealing with
images. Creating an image gives you a disk of a particular geometry.
Formatting it under DOS gives you somewhere to put files. I formatted
one blank double-sided, double-density image with DOS XL 2.30 and kept
it. Each new phase gets a copy. The COLOR work disk below is a separate,
single-sided double-density image.

I also have an Indus GT, for which I'll use DOS XL 2.35I1, and I'm
waiting for the boards for RSDRIVE, my own drive emulator. One thing
I want to try there is creating a blank image on the drive itself,
formatting it on the Atari and seeing what comes back after a cold
boot. I'll report what actually happens when I've assembled the board.

## Does the whole thing work?

I used Appendix D of my retypeset *MAC/65 & DDT Companion*, pages 129–134,
as an acceptance test. Six bytes change the background behind the
text and returns. You can tell from across the room whether it ran.

I did the exercise on the Atari. For the close-ups below I used
`atari800` emulating an NTSC 130XE. The photographs show the actual
desk. The emulator saves you the pleasure of trying to read hexadecimal
numbers off a photograph of my monitor.

With the DOS XL boot disk in the first drive and a writable work disk
in the second, I pressed **T** at the DOS XL menu to enter the cartridge.
I typed in the example, assembled it into RAM and went into DDT.

For a quick check with the supplied disk, use `LOAD #D2:COLOR.M65` at
the Edit prompt, then `LIST`. You should see seven lines. If you spot a
color you don't like, you're in good company.

Here's where I stopped.

[![DDT stopped at the return with the accumulator holding $44.][ddt]][ddt]

The program writes to a byte in RAM called `COLOR2`. The operating
system copies that byte to the video hardware during vertical blank.
If you want to follow that last hop, see the discussion of color
registers and their shadows in chapter 3 of *De Re Atari*.

The interesting number is `$4005`. That's the address of the return
instruction. By then the program has written the color. I can inspect
the registers and switch back to the program's screen with **SELECT**.

Why stop there? I told DDT where to start executing. Who called the
routine? Nobody. So where, exactly, would it return to? I eventually
tried stepping over that instruction. That deserves its own post.

## Four files for six bytes

Back in the editor I saved the source, exported a text copy and asked
the assembler for both a listing and a DOS command. Here's what DOS XL
had to say about the earlier work disk.

[![DOS XL listing four COLOR files on drive two.][dir]][dir]

| File | What I use it for |
| --- | --- |
| `COLOR.M65` | Reload the tokenized source with `LOAD` and keep editing. |
| `COLOR.SRC` | Read the numbered ATASCII text or bring it in with `ENTER`. |
| `COLOR.LST` | Check the addresses and bytes alongside the source. |
| `COLOR.COM` | Run the program from the DOS XL prompt. |

I managed to save the same file twice under different names. I used
`SAVE` twice. Changing the extension
to `.SRC` did absolutely nothing to persuade MAC/65 to write text.
When I checked the files on the revised disk, both contained the same
61 bytes. The command I wanted for the text copy was `LIST`.

After fixing it, I had 117 bytes of text and 61 bytes of tokenized
source. Look at the directory again. **One sector each.** I could
have stared at that directory all afternoon and learned nothing about
whether I'd fixed the problem.

For the last check I wanted the editor completely out of the picture.
I booted DOS XL without a cartridge, left the menu with **Q** and
**RETURN**, and typed `D2:COLOR.COM` at the `D1:` prompt.

[![The DOS XL prompt returns against a red background.][red]][red]

That was supposed to be green.

I'd typed `$44` for the color. The tutorial finishes with `$C4`.
The assembler had done exactly what I'd asked. Better yet, I now had
a fairly good way of telling whether I was looking at my own disk or
following the example in the book. I've kept the red version for you.

Next time I'll pick one of those seven lines and follow an edit from
the keyboard to RAM. In particular, how does a line I can read turn
into a file I can't, and how does MAC/65 get it back again?

<!-- Before publishing, confirm permission to distribute the DOS XL boot
disk. If needed, remove the boot ATR from the bundle and its link below. -->

## Downloads

To reproduce the red screen, mount the boot disk as `D1:` and the COLOR
disk as `D2:`. Both can be read-only for that test. Make a writable copy
of the work disk before saving your own changes. The blank disk is an
alternative for typing everything in yourself.

- [DOS XL 2.30 boot disk][boot]
- [COLOR work disk with all four files][work]
- [Blank DSDD disk formatted by DOS XL 2.30][blank]

The directory and red screen above come from the earlier run. The work
disk here includes the corrected text export and the hexadecimal origin
used in the DDT screenshot. The debugger experiments below include a
later in-memory edit. The saved program still uses `$44`.

### Workstation photographs

[Boot menu][menu] · [Original editor][orig] · [Release 2027][editor] ·
[COLOR on the 130XE][desk]

### Setup and emulator captures

[FujiNet slots][slots] · [Boot settings][auto] · [Directory][dir] ·
[Source][src] · [Assembly][asm] · [Breakpoint][ddt] · [DOS result][red]

### Debugger notebook

These are the uncropped screens from the follow-up experiments. The stack and
zero-page experiments were separate runs. Check the stack pointer
before comparing addresses across runs.

- Editor: [before][before], [memory use][size], [after][after],
  [assembly][assembly].
- DDT: [entry][ddt0], [after load][load], [after store][store],
  [later stop][ret].
- Stack: [before in hex][pre], [before in disassembly][pred],
  [zero-page stop][zero], [after in hex][post], [after in disassembly][postd].
- Zero page: [before in hex][hex3], [before in disassembly][dis3],
  [stop in hex][stop3], [stop in disassembly][end3].

[desk]: 130xe-color-source.jpg
[editor]: 130xe-mac65-2027-editor.jpg
[auto]: fujinet-boot-mount-all.png
[slots]: fujinet-mount-list.png
[ddt]: color-ddt-breakpoint-ntsc.png
[dir]: dos-xl-230-directory-d2-ntsc.png
[red]: dos-xl-230-color-ntsc.png
[boot]: dos-xl-230-boot.atr
[blank]: dos-xl-230-blank-dsdd.atr
[work]: mac65-appendix-d-color-dd.atr
[menu]: 130xe-dos-xl-menu.jpg
[orig]: 130xe-mac65-editor.jpg
[src]: color-mac65-source-ntsc.png
[asm]: color-mac65-assembly-ntsc.png
[before]: before.png
[size]: size.png
[after]: after.png
[assembly]: assembly.png
[ddt0]: ddt.png
[load]: ddt-after-load.png
[store]: ddt-after-store.png
[ret]: ddt-after-return.png
[pre]: stack-before-hex.png
[pred]: stack-before-dis.png
[zero]: zero-page-stop.png
[post]: stack-after-hex.png
[postd]: stack-after-dis.png
[hex3]: run3-before-hex.png
[dis3]: run3-before-dis.png
[stop3]: run3-stop-hex.png
[end3]: run3-stop-dis.png

[Next · Part 2, What did MAC/65 assemble?][next]

[next]: @/posts/atari-native-02-mac65/index.md

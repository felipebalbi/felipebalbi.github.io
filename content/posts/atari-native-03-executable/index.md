+++
title = "Programming the Atari 130XE, part 3: Where did the other six bytes go?"
date = 2027-04-07T09:00:00
draft = true
description = """
COLOR.COM takes twelve bytes on disk and six in RAM. I went looking for
the other six and found out why my debugger insists on staying blue.
"""
[taxonomies]
tags = ["atari", "6502", "retrocomputing", "mac65"]
+++

At the end of [part 2][previous] I left you with two return instructions
and a program that only had room for one. The second `RTS` was still
sitting at `$4005`, exactly where I'd put it the last time I assembled
the longer version. MAC/65 had finished writing at `$4004`. DDT was
quite happy to carry on reading.

This time I've got the opposite problem. I've loaded a twelve-byte file
and I can only account for six bytes.

<!-- more -->

<style>
  article p > a > img:only-child { margin-inline: auto; }
</style>

[Previous · Part 2, What did MAC/65 assemble?][previous]

## Back to red

I'm back to the original [work disk][work] from part 1, with DOS XL 2.30
in D1 and the work disk in D2. I'm using atari800 and MAC/65 2027 for
these screenshots. If you still have the zero-page experiment in the
editor, save anything you want to keep before starting over.

I could load `COLOR.M65` and assemble it again. What I'd like to know is
what I got when I ran `D2:COLOR.COM` from DOS. For that I want the copy
I put on disk all the way back in part 1.

At the Edit prompt I typed [`BLOAD #D2:COLOR.COM`][bload], then `DDT`.
In DDT I used `E 4000` to look at the start of the program and `W` to
switch between hex and disassembly.

[![DDT shows six program bytes at the start of the first row.][ram]][ram]

There's `A9 44 8D C6 02 60`. You can even tell I've got the version
that turned the screen red. And if you look up at the top left, the
program counter is still at `$BE9D`. Looking at `$4000` in DDT and
getting the processor to start there are two separate operations.

I'll come back to the missing six bytes. First I'd like to see how far
I can get with the six I've got.

## Whose blue is it?

For this run I assembled the original source in memory so DDT could
show me the names I'd given the addresses. I set the program counter
to `$4000` and stopped there.

[![DDT highlights the load at START with the accumulator at 51.][start]][start]

There are two perfectly good answers on that screen to the question
“What's in the accumulator?” if, like me, you get a little ahead of
yourself. There's a `44` right there beside the highlighted instruction.
Up at the top, next to `A`, there's a `51`.

Which one would you expect to see change when I press **N**?

[![The PC has reached 4002 and the accumulator holds 44.][store]][store]

The processor has consumed two bytes. The accumulator now holds `$44`
and the program counter points at the store. This seems like a good
time to have a look at the place I'm about to write to.

I typed `E 02C6` and switched to hex. Keep an eye on the first byte
in the first row and on the program counter at the top.

[![Before the store, PC is 4002 and location 02C6 holds 92.][before]][before]

Now press **N** once more.

[![After the store, PC is 4005 and location 02C6 still holds 92.][after]][after]

Well, that was disappointing.

The program counter has advanced three bytes. The accumulator still
holds `$44`, which is fine. I can even see the address I wanted in the
instruction I just stepped over. So why on earth is there still a
`$92` at `$02C6`?

I'd seen the screen flash red and go straight back to blue. I was
sitting there looking at a blue screen trying to figure out who'd
put blue back into the background color register.

I wonder what DDT uses for its background.

## A shadow of a shadow

Section 8.5 of my *MAC/65 & DDT Companion* lists the locations DDT
saves before putting up its own screen. Sure enough, there's `COLOR2`.
That's the operating system's RAM copy of a hardware color register.
Now I want to know where DDT keeps *its* copy.

I had a look at the source for my 2027 cartridge. DDT has a table of
offsets into page two. Count from zero and `$C6` is entry nine. The
corresponding save area starts at `$03FD`. Add nine and you get
`$0406`. Once DDT has saved those bytes it writes `$92` to `COLOR2`
for its own screen. When I let the program continue it restores the
saved values.

I was still stopped at `$4005`. All I had to do was type `E 0406`.

[![DDT shows 44 at 0406 with the PC still at 4005.][saved]][saved]

There it is. I hadn't executed another instruction of my program
between those two screenshots. I'd just moved the window.

If you're using a different cartridge, check your version before
looking for that byte. The address and the blue background here are
from my 2027 build.

I'm going to stop before `RTS`. I've already found out the hard way
that setting the program counter to `$4000` leaves me with an awkward
question when I get to `$4005`. Where am I returning to?

## Twelve bytes, please

Back to the file. I went looking through the DOS XL disk and found
another debugger, BUG/65. It took me a while to get the two debuggers
to agree on one thing.

[![BUG/65 reads COLOR.COM from D2 and displays six bytes.][bug]][bug]

Exactly the same six bytes.

By now I should probably have learned to pay a little more attention
to the command I was typing. Both `BLOAD` and BUG/65's `R` understand
Atari binary files. I'd asked two different loaders to load my file
and both had obliged.

BUG/65 also has a command called `R%` that reads a disk sector. There's
a small inconvenience. It only reads from drive one. I swapped the
disks, looked up the first sector of `COLOR.COM` on my copy of the
work disk and asked BUG/65 to read sector 7 into `$4000`.

I got `I/O ERROR - 143`.

Sector 1 worked. I dumped the first twelve bytes of the boot sector,
then tried sector 7 again. Same error. This time I had a look at
`$4000` anyway.

[![BUG/65 shows two different dumps despite error 143.][sector]][sector]

Start at the bottom of that screen. Read the last two bytes on the
`4000` row and then the four on the `4008` row. Do you
recognize the program?

| File offset | Bytes | Meaning |
| --- | --- | --- |
| `$00` | `FF FF` | Binary file marker |
| `$02` | `00 40` | First address to load, `$4000` |
| `$04` | `05 40` | Last address to load, `$4005` |
| `$06` | `A9 44 8D C6 02 60` | All six bytes of the program |

I'd managed to confuse myself by picking `$4000` twice. The first
time, I'd chosen it as the address where I wanted my program to run.
The second time, I'd picked it as a convenient place to put a disk
sector. That's how the very same load instruction ended up at `$4000`
in DDT and at `$4006` in the sector dump.

There's one more address I'd expected to find in there. How did DOS XL
know where to start executing the program? I had a look at the DOS XL
2.30 command processor. It hangs on to the starting address of the first
segment. If the file supplies an explicit run address, DOS can use that.
Our file has just the one segment and no extra vectors. When I typed
`D2:COLOR.COM` in part 1, DOS XL took the `00 40` we'd just found in
the header and started executing at `$4000`.

## About that error

Error 143 means the serial data checksum failed. By the time the Atari
can check the sum, it's already put bytes in the buffer. I compared
those first twelve bytes with the archived file. Every one matched.

On this double-density work disk the first three sectors are 128 bytes
each. Sector 7 is 256 bytes. If BUG/65 expected 128 bytes, it would
take the next byte as the checksum. On my disk that byte is `$00`.
The checksum of the first 128 bytes is `$2A`. That would explain the
error. I still need to check what transfer length BUG/65 requested.

In the meantime, suppose I want to have a look at another file.
Do I really have to find out which sector it's on, swap disks and
hope I get enough of it into RAM before the read fails?

I think I need a hex dump utility.

[previous]: @/posts/atari-native-02-mac65/index.md
[work]: ../atari-native-01-setup/mac65-appendix-d-color-dd.atr
[bload]: color-load-bload.png
[ram]: color-load-ddt.png
[start]: color-shadow-start.png
[store]: color-shadow-store.png
[before]: color-shadow-before.png
[after]: color-shadow-after.png
[saved]: color-shadow-saved.png
[bug]: color-load-bug65.png
[sector]: color-load-sector7.png

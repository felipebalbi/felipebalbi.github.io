+++
title = "Programming the Atari 130XE, part 2: What did MAC/65 assemble?"
date = 2027-03-31T09:00:00
draft = true
description = """
I saved the same file twice by mistake. Then I changed one line in MAC/65
and tried to predict which bytes I'd find in RAM.
"""
[taxonomies]
tags = ["atari", "6502", "retrocomputing", "mac65"]
+++

I had two copies of my source code on disk. One was called `COLOR.M65`
and the other was called `COLOR.SRC`. I wanted a copy I could load back
into MAC/65 and another I could read as text.

Both files started with `FE FE`.

I'd used `SAVE` twice. Apparently, I expected MAC/65 to take a hint from
the file name.

<!-- more -->

<style>
  article p > a > img:only-child { margin-inline: auto; }
</style>

[Previous · Part 1, Setting up the workstation][previous]

## Seven lines in one sector

How many times had I typed `LIST` by then? Every time I did, MAC/65
sent a perfectly good text copy of my source to the screen.

It hadn't occurred to me to ask where else I could send it.

[`LIST` always has a destination][manual]. If I leave it out, MAC/65
uses the screen. Give it `LIST #D2:COLOR.SRC` and the same listing
goes to a file on drive 2.

[manual]:
  https://www.atarimania.com/documents/MAC-65-Reference-Manual.pdf#page=24

So what happens if I ask for the screen explicitly? I tried `LIST #E:`
and MAC/65 cleared the screen and started listing from the top. Plain
`LIST` had been quite happy to carry on just below the command I'd typed.

It turns out that `LIST` uses the editor channel that's already open.
With `LIST #E:`, MAC/65 opens `E:` again on a separate channel.

At some point I'm going to have to sit down and study the MAC/65 source
code. I was only trying to save a file. :)

After I went back and used `LIST` for `COLOR.SRC`, I had 117 bytes of
numbered text, with an Atari end-of-line character (`$9B`) after each
line. The tokenized copy I'd made with `SAVE` took 61 bytes. You'd have
a hard time telling the difference from the DOS directory. Each file
still occupied one sector.

If you're following along with the [work disk][work] from [part 1][previous],
you can use
`LOAD #D2:COLOR.M65` to pick up where I left off. To bring the text
back into the editor, use `ENTER #D2:COLOR.SRC`.

That accounts for two of the four files on my disk. `COLOR.LST` is the
assembly listing and `COLOR.COM` is the file I ran from DOS. I'd like
to see how much of that listing I can work out for myself before I
type `ASM`.

## Where's line 50?

I'm using atari800 for the screenshots. Here's what I get when I
assemble the little program from Appendix D of the MAC/65 manual.

[![MAC/65 assembly listing with the symbol table below it.][before]][before]

It took me considerably longer to set up the machine than it takes
to get to the end of this program.

Find line 50 on the right and read across to the left. There's `4000`,
followed by `A944`. If I want to find line 50 in DDT, which number do
I give it?

Line 20 is where I chose `$4000` as the starting address. Line 40
gives that address a name, `START`. By the time MAC/65 gets to line
50 it still hasn't emitted a single byte.

Line 30 is particularly easy to misread. There's an address there too,
`$02C6`. All I've done is give an existing location a name, `COLOR2`.
That's where the Atari operating system keeps the shadow of the
[color register][colors] I used in part 1. Have a look at the symbol table
at the bottom of the screen. Both names are there.

[colors]: https://www.atariarchives.org/dere/chapt03.php#H3_1

Line 10 is the one I care about when I go into DDT. With `.OPT OBJ`
and a plain `ASM`, MAC/65 writes the bytes to RAM and prints the
listing on the screen. I can now go and look at `$4000` to see if
those bytes actually made it there.

## Which 44?

I changed the color on line 50 from `$44` to `$53` and assembled
again. Here's the [listing from that run][immediate].

| Address | Original | After editing line 50 |
| --- | --- | --- |
| `$4000` | `A9 44` | `A9 53` |
| `$4002` | `8D C6 02` | `8D C6 02` |
| `$4005` | `60` | `60` |

The `#` in front of the value tells MAC/65 I want to load the
accumulator with that value. The 6502 calls this *immediate addressing*.
The first byte, `$A9`, tells the processor to load the accumulator and
where to get the value. The value itself follows immediately at `$4001`.

I'd already seen the listing by the time I worked out that only one
byte had changed. Let's have another go at that.

## Leave line 60 alone

I loaded the original program again, so we're back to `$44`. This time
I'll change the value of `COLOR2` from `$02C6` to `$02C5`. That's the
address of `COLOR1`, which makes my choice of name on line 30 a bit
unfortunate. I'll live with it for the next few minutes.

[![The previous assembly above the result of LIST 30.][edit]][edit]

I quite like this screen. At the top you can still see what MAC/65
made of line 30 last time around. At the bottom you can see what I've
just asked it to assemble next.

Which byte would you change at `$4000` through `$4005`?

My bet was `$4003`. We're still storing the accumulator at an absolute
address, so I'd keep the opcode `$8D`. The 6502 takes the low byte of
the address first, which puts `$C5` immediately after the opcode.
The high byte is still `$02`.

[![Assembly showing 8D C5 02 on line 60.][after]][after]

And here's the same program in DDT's hex memory display. Start at
`$4000` and count across four bytes, including the one under the cursor.

[![DDT showing A9 44 8D C5 02 60 in RAM.][ram]][ram]

There's my `$C5`. Now, how much of that reasoning still holds if I
pick an address that fits in a single byte?

## One byte shorter

I picked `$42` for this one. I'm going to leave the processor stopped
at `$4000`. All I want to do here is assemble the program and look at
the bytes.

The first 256 bytes of memory, `$0000` through `$00FF`, are called
*zero page*. If the processor already knows which page I mean, I can
save a byte on the address. How do I tell it I mean zero page?

Well, that's part of what the opcode tells it. I expected MAC/65 to
choose `$85` for the zero-page form of `STA` and put `$42` right after
it. That would bring the return instruction, `RTS`, back one byte to
`$4004`.

[![MAC/65 lists 85 42 at 4002 and 60 at 4004.][zp]][zp]

Have another look at line 60 in all three versions of the store. I
haven't touched that line once. MAC/65 has produced three different
sequences of bytes for it.

Now have a look at what DDT makes of the very same stretch of RAM.

[![DDT disassembles consecutive returns at 4004 and 4005.][ddt]][ddt]

If MAC/65 assembled just one `RTS`, why does DDT show two?

[previous]: @/posts/atari-native-01-setup/index.md
[work]: ../atari-native-01-setup/mac65-appendix-d-color-dd.atr
[before]: color-c5-asm-before.png
[immediate]: assembly.png
[edit]: color-c5-list-30.png
[after]: color-c5-asm-after.png
[ram]: color-c5-memory.png
[zp]: color-42-asm.png
[ddt]: color-42-disassembly.png

[Next · Part 3, Where did the other six bytes go?][next]

[next]: @/posts/atari-native-03-executable/index.md

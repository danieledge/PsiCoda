# Linux on the 5mx: what two days added

*2 December 2026.*

On Monday Linux got to a shell on my real 5mx. Since then I've been asking what it would take to make that something you'd want to use, not just something that starts. I'm calling it Quill for now. The name isn't final.

The short version is that a lot has happened in the emulator, nothing new has been tried on the real machine yet, and I'd rather say that plainly than let the list below sound further along than it is.

## What I want it to be

A real alternative to EPOC on the 5mx, one you could choose to run every day. That means a Linux with its own versions of everything Psion shipped, set out so that it feels like the machine's own system: the same menu key, the same sidebar, the same shortcuts. It won't run EPOC programs. Your files will come across, but the programs are new.

A terminal, an editor, files, agenda and contacts come first, because they're what I'd use most. The rest of Psion's list follows in order. It isn't an alternative until it can do what EPOC does, and it should do some things EPOC never could.

## The look

I drew the screens before writing any more code. The home screen has the clock, the battery, what's next in the diary and your recent files on the left, and the programs on the right. The silkscreen icons under the screen can be set to open any program you like.

![Home screen, a drawing](../img/2026-12-02-quill/home-design.png)

The terminal has tabs along the top and the usual keys along the bottom.

![Terminal with tabs, a drawing](../img/2026-12-02-quill/terminal-design.png)

Both of these are drawings made to the screen's real size and four greys. They are not photos. The first version of the program that draws them is built and runs in the emulator, and it is being brought up to match.

To find out whether the greys and the small text read on the real glass, I've put together a set of pictures to open on the 5mx at 1:1. Until I've looked at them on the machine, the drawings are a guess.

## Under it

All of this is in the emulator, and I'll try it on the real machine in stages:

- Reading files from the card, sound, standby and writing to the card all work.
- The serial port was dropping bytes at 460800 baud. A lock in the kernel's serial code was held for about a millisecond per frame. Changing that fixed it, with no overruns in 489 KB.
- The kernel is 4.3 MB. With a shell and the first version of the interface running, about 5.5 MB is free out of the 12.9 MB.
- A trimmed kernel gives back about 630 KB. I also have a faster memory copy, about six times quicker than the C library's.
- A compact card works as a serial port in the emulator. WiFi cards are further off. The Atom bridge is the likelier way onto a network.

## What I measured

I tried some programs to see what the machine can carry. A small editor needs under 100 KB. Doom runs at about three frames a second in the emulator, so it's not playable yet. The C compiler, tcc, works for whole numbers and I haven't proved it for fractions. Looking up words in a dictionary takes about 55 ms.

## What isn't known

I haven't run any of the interface on the real 5mx. Standby is the one I'm most unsure about, because Psion's battery life comes from how carefully it sleeps. Memory is tight too, and I can't yet explain 660 KB of difference between two kernel builds.

## Next

Getting the home screen, terminal, editor, files, agenda and contacts working together, then trying them on the real machine.

This is the last entry before I split the diary in two, one for Coda and one for Quill.

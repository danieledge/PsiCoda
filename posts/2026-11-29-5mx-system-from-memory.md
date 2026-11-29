# A 5mx running a system from memory

*29 November 2026.*

The netBook loads its operating system from the CF card, which is how I can change it for Coda. The Series 5mx keeps its system on a chip that can't be rewritten. I'd taken it that on a 5mx I could only add programs.

Today my 5mx started a changed copy of its system from memory. I only changed one thing, the name on the Control panel button.

![The 5mx's System screen with the Control panel button reading Test ROM, circled in red](../img/2026-11-29-5mx-from-memory/test-rom-circled.png)

*This picture is from the emulator.*

## How it works

My program copies parts of the system from the chip into memory and changes the copies. Then it restarts the machine into them. Anything I haven't copied is still read from the chip. The chip isn't written to, and pressing reset brings back the normal 5mx.

## Where the 5mx Pro comes in

The 5mx Pro is a version of the 5mx that loads its system from a card into memory. Psion's start-up code therefore has to be able to start a system that is already in memory.

The ordinary 5mx has that code too. The [Wuffs write-up on building a Psion emulator](https://wuffs.org/blog/building-a-psion-emulator) spotted it and guessed it was for the Pro. I disassembled it, and then the Pro's loader. The Pro starts its system this way.

My program does what the Pro's loader does, but from a 5mx that is already running. It doesn't need a Pro or any soldering. Linux has been started from EPOC on these machines for years. I'm using a similar idea to start EPOC.

<details>
<summary><b>Technical detail: starting from memory</b></summary>

- The ROM begins with two jump instructions. The first is the normal start after a reset. The second starts a system that is already in memory.
- The second one expects the memory management unit to be off and the processor in supervisor mode. A list on the stack gives the size of the system, where each part of it is and where the free memory is.
- The start-up code stores that list, skips its memory detection and then continues as normal.
- The system is mapped one megabyte at a time from the list. A megabyte can be in memory or still on the chip, so only the changed ones need copying.
- The first megabyte has to be copied. The chip is at address zero, and zero marks the end of the list.
- The copies have to be at the bottom of memory. Anywhere else, the new system crashes during start-up.
- A software restart goes back into the copy, because Psion's restart routine remembers where the system is. A reset or a total loss of power goes back to the chip. I've only seen the software restart in the emulator.
</details>

## Testing it

Before switching, the program checks the system version, the batteries, the files open on the card and the free memory. If anything is wrong it stops without changing anything. It also asks twice, because switching empties C:.

I ran a second program on my 5mx first. It only reads, and it records the system version and the memory layout. The system was identical to my test copy. The memory was laid out differently from the emulator's, so I changed the emulator to match.

Testing that layout turned up a bug. On a second attempt, the new system could read data left in memory by the first one and think it was restarting. I fixed that before running it on the real machine.

<details>
<summary><b>Technical detail: the switch</b></summary>

- Two of the system's sixteen megabytes are copied. The copy is made on the Psion from its own chip, so none of Psion's software is shipped with the program.
- Interrupts are turned off. The serial ports, sound, screen and timers are then shut down in the same order as Psion's restart.
- The write buffer is drained and the cache is emptied. The cache is write-through, so there is nothing to write back.
- The memory management unit is turned off by code that has the same address before and after.
- The copies are moved to the bottom of memory. The area where the new system keeps its main data is cleared, which fixes the bug above.
- The processor jumps to the second start.
- The program beeps once and then twice along the way, to show how far it got if the screen stays blank.
</details>

## The catches

- C: is emptied when you switch, because it is held in memory. Pressing reset empties it again. You need to save it to a card first and restore it afterwards.
- Each changed megabyte uses a megabyte of memory. My test used 2 MB of 16.
- After a reset you have to run the program again.

## What it could be used for

Coda on a 5mx has so far been a set of programs. Starting from memory means the built-in parts can be changed too. That includes the System screen (the order of the Extras bar, Open with and finding files), Psion's own programs, the start-up pictures and the core of the system.

I haven't built any of that yet. It has started once, on one machine, with one version of the system. I don't know how it behaves over several days, with the serial port, if a card is taken out, or on another 5mx. I'm also trying a second method that changes small parts of the system while it is running and keeps C:. That has only run in the emulator.

There's nothing to download. A fault in this kind of code can freeze the machine and lose everything on C:. I'll post again when there is more to show.

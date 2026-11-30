# Coda on a real 5mx, and Linux

*30 November 2026.*

Today was the first day I ran Coda's changes on my real 5mx. Nearly everything until now had been in an emulator, so I expected surprises. I got a few.

## What worked

I turned the changes on by hand, then used a new Turn on all command that switches the lot on in one go. Word's toolbar now has the new widgets in its clock box: battery, free memory and the connection. Their settings window opens and fits the real screen. Tab opens the file manager once the launcher is running.

![The Toolbar settings window on the 5mx](../img/2026-11-30-5mx-real-hardware/toolbar-settings-5mx.jpg)

## What I got wrong

Removing a change while the machine was on restarted it. It was a change to code the screen uses all the time. I couldn't make it happen in the emulator, so there's no longer a way to remove a change. A reset takes them all off.

After a restart the 5mx can read the card but doesn't notice the programs on it until something makes it look again. The emulator never did that. Asking it to scan the card again fixes it, and on my machine the count of card programs went from 0 of 21 to 21 of 21.

I had also been restarting with Coda's own restart, which the machine records as a system fault. I don't think it is a crash, but I've stopped using it. The next version's install ends by asking you to press the reset button.

## Linux

I also started Linux on the 5mx. It's a 6.18 kernel with a platform of my own for the machine's chip, started from the Psion system. It got to a shell. The screen and the keyboard worked, and `free` showed about 8 MB free of the 12.9 MB Linux sees. Typing `reboot` brought the Psion system back.

![Linux's start-up text on the 5mx](../img/2026-11-30-5mx-real-hardware/linux-boot-5mx.jpg)

It's an early test. This version has no card driver, so everything it uses is held in memory. It doesn't do the network, sleep or sound yet. Leaving the Psion system clears the internal disk, so I back that up first. The start-up beeps came out like key clicks, which I'll fix.

## Next

A single install file that sets everything up, and more testing on the real machine.

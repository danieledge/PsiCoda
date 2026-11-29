# The first Coda build for the 5mx

*29 November 2026.*

There's now a first build of Coda for the 5mx. I'm about to try it on mine.

## How it works

The 5mx's system is on a chip, so I can't swap it out like on the netBook. Earlier today I [got my 5mx to start a changed system from memory](2026-11-29-5mx-system-from-memory.md). For everyday use Coda does something simpler. It changes some parts of the system while the machine is on. Your files stay put, nothing restarts and pressing reset undoes it. You can switch each change on by itself.

## What's in it

It's most of the netBook's programs and a lot of its changes, redrawn for 640 by 240 in 16 greys.

- Word and Sheet open and save .docx, .xlsx and other formats. Sheet has a Data menu.

![A .docx file open in Word on the 5mx, with headings, bold and italic text and a list](../img/2026-11-29-5mx-first-build/word-docx-2x.png)

![Sheet on the 5mx with its Data menu open](../img/2026-11-29-5mx-first-build/sheet-data-menu-2x.png)

- Tab opens a file manager and deleted files go to a Bin. Shift+Fn+Enter lets you pick which program opens a file.

![The file manager on the 5mx showing the Bin](../img/2026-11-29-5mx-first-build/files-bin-2x.png)

- The Infrared icon now offers Email, Save as PDF and Copy to card as well as Infrared.

![The Share list over a Word file on the 5mx](../img/2026-11-29-5mx-first-build/share-2x.png)

- You can reorder the Extras bar. Agenda has Quick add. Alarms can stop on their own and you get a list of the ones you missed.
- There's email and calendar, a web browser, SSH, a PDF reader, a launcher, Linux, grey themes and extra typefaces.
- You can back up C: to the card and restore it.

Quick add turns a line of text into an Agenda entry:

![Agenda's Quick add dialog turning the words lunch sam 1pm into an entry for tomorrow](../img/2026-11-29-5mx-first-build/quick-add-2x.png)

And this is Alpine Linux running on it:

![A shell on the 5mx showing Alpine Linux and 16 MB of memory](../img/2026-11-29-5mx-first-build/linux-2x.png)

I also hit a bug in Psion's own code for writing to cards, which can restart the machine. That was in the emulator. The build fixes it.

## Testing

Nearly all the testing so far has been in an emulator set up like my 5mx. On the real machine I've only run a few early tests, including the start from memory. Now I'm going to install it all from a card, switch the changes on one at a time and see what happens.

A few things didn't make it. The netBook's start menu and Linux system rely on how the netBook boots. Some icons and the start-up pictures are fixed on the 5mx's chip. I'm still finishing Coda's Sketch.

More once I've used it for a bit.

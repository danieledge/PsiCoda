# Coda for the Psion netBook

Finishing what Psion didn't.

The Psion netBook came out in 1999 and its software never quite got finished. Coda is my edition of its operating system, with the rough edges I keep tripping over sorted out one at a time. This is the diary of that work. Each entry has screenshots of the bit that changed, cropped and blown up, with Psion's original next to mine where there is one.

The website, with an install guide, is at [danieledge.github.io/coda](https://danieledge.github.io/coda/). If Coda is useful to you, you can [buy me a coffee](https://buymeacoffee.com/danedge).

This repository is just the writing and the pictures: no ROM files and no source code. To try Coda, [download Coda Beta 1](https://danieledge.github.io/coda/download.html). It is an early beta, so back up your card first. The source of several of Coda's programs is public on GitHub, including [PsiTerm](https://github.com/danieledge/psiterm), [PsiMail](https://github.com/danieledge/psimail), [PsiWeb](https://github.com/danieledge/psiweb), [PsiLinux](https://github.com/danieledge/psilinux) and [PsiMemMan](https://github.com/danieledge/psimemman). [How Coda is made](posts/2026-11-17-how-coda-is-made.md) explains how it's built and tested.

## Key features

- **PsiHub.** Press Ctrl+Menu in any program and a small panel pops up. With nothing typed it flips between programs, most recent first. Start typing and it finds programs, settings, files and commands, and learns what you use. [More](posts/2026-11-14-psihub-and-psistart.md)
- **A Linux terminal.** PsiLinux runs Alpine Linux on the netBook, in colour. Type `term` into PsiHub and you're at a shell. [More](posts/2026-11-14-terminal.md)
- **Office files on the netBook.** Word opens and saves .docx, .doc, .rtf, .odt and .txt, and Sheet .xlsx, .xls, .ods and .csv. Tap one on the System screen and it opens. [More](posts/2026-11-16-office-files-and-record.md)
- **Print to PDF.** "PDF file" is in every program's list of printers, and printing to it saves a PDF beside the document, with real text. [More](posts/2026-11-16-print-to-pdf.md)
- **PsiAmp**, an MP3 and WAV player in the look of the classic skinned players. It floats over the program in use, and Ctrl+Fn+A brings it up from anywhere. Coda and EPOC skins, and classic .wsz skins of your own. [More](posts/2026-11-16-psiamp-open-with-and-more.md)
- **Open with.** File > Open with… on the System screen, or Fn+Shift+Enter on a file, picks the program it opens in, and can remember the choice. [More](posts/2026-11-16-psiamp-open-with-and-more.md#open-with)
- **Calc, Sketch and Record made again for the whole screen**, with Psion's menus, keys and files. Sketch has all 256 colours, Record a waveform and selections. [More](posts/2026-11-15-psisketch.md)
- **Sketch and Record in your documents.** Insert > Object and Insert sketch put Coda's Sketch or a Record sound inside Word, Jotter and Agenda. Psion's own two are hidden to start with, and their old objects still open. [More](STATUS.md#added)
- **Agenda in plain English.** Ctrl+Y in Agenda (or PsiHub) and type "lunch with Sam fri 1pm": the entry is made, repeats, alarms and birthdays too. Calendars you can hide, entry details, time zones that follow summer time, and a Snooze that goes up to a day. [More](posts/2026-11-16-agenda-quick-add.md)
- **PsiFiles, a file manager.** Tab or Ctrl+Q on the System screen opens it: a tree of the disks, thumbnails, previews, copies that are checked before they take their name, a Bin and Undo. Delete on the System screen goes to the Bin too, the disk list shows each disk's picture and what's in the Bin, and Find on the System screen opens Files' Find, with `*` and `?`, where to look and which program's files. [More](posts/2026-11-17-files-clips-sharing-agenda.md#psifiles)
- **Share.** The Infrared icon now offers Email, Save as PDF, Copy to card and Infrared for the file in front of you. [More](posts/2026-11-17-files-clips-sharing-agenda.md#share)
- **More free memory.** Two Coda images on the card: a small one that keeps what you don't use all the time on the card, for about 20.1 MB free at the System screen instead of 15.6 MB, and a full one that needs no card. PsiBoot's Switch image picks between them and Psion's own, and shows how its backup of C: is going, with Stop. [More](posts/2026-11-18-down-to-9-mb.md)
- **Free memory at a glance.** The toolbar's free memory line turns amber when memory is low and red when it's very low. Tap it for a Free memory dialog that closes programs, puts them to sleep, empties the internal disk's Bin or moves files to the card. Control panel > Memory shows where the memory has gone, and sets the levels at which Coda tidies the programs behind you, puts them to sleep and warns you. When memory is very low, Coda puts the programs behind you to sleep by itself. [More](posts/2026-11-18-memory-back-and-alarm.md#the-free-memory-line)
- **A memory and task manager.** PsiMemMan opens on a plain list of your programs: Enter switches to one and Del closes it, saving first, as Psion's own list did. Behind Memory & tasks it shows what is using the memory, with a graph over time, and every program and process with the memory it holds, to switch to, close or end. Tap the program's name at the top of the toolbar, press Ctrl+J on the System screen, or type "tasks" in PsiHub. [More](STATUS.md#on-the-card-not-in-the-rom)
- **Memory given back.** PsiMail, PsiWeb, PsiPDF, PsiAmp and Files give memory back when Coda asks, and behind other programs PsiMail's engine rests and PsiWeb and PsiPDF sleep. Before a program runs out, Coda empties what can be rebuilt, such as PsiWeb's pictures, and tries again. [More](STATUS.md#added)
- **Clips.** Ctrl+Fn+V in any program pastes something you copied earlier, or a text you saved. [More](posts/2026-11-17-clips.md)
- **Calendar and contacts sync.** Sync in the Control panel keeps Agenda and Contacts in step with online calendars and address books. [More](posts/2026-11-17-files-clips-sharing-agenda.md#calendar-and-contacts-sync)
- **Alarms that stop by themselves**, missed alarms listed at switch-on, and a chime, all in Time's Preferences. [More](posts/2026-11-17-files-clips-sharing-agenda.md#alarms)
- **Saving as you go.** Word and Sheet save your changes every 5 minutes. [More](posts/2026-11-16-first-impressions.md)
- **Proper replacements for the old programs.** PsiMail instead of Psion's Email, PsiWeb instead of the web browser, PsiTerm instead of the old Comms terminal. PsiMail and PsiWeb ask how you get online the first time and set themselves up. PsiWeb opens on a speed dial, has a Reader style, starts as Text only without a helper and can fetch the next page while you read; PsiMail shows new mail at once, every folder, today's events and your week. PsiProxy, a free helper on a computer at home, makes pages small and opens sites built by scripts. [More](posts/2026-11-12-the-starting-point.md#what-replaced-what), [what's new in them](STATUS.md#replaced)
- **Seven colour themes**, picked in the Control panel with a preview. The toolbar name box, the Documents bar, the wallpaper and both clocks all follow along. [More](posts/2026-11-14-colour-everywhere.md)
- **A clock you can read**, cream rather than yellow by default. [More](posts/2026-11-14-the-clock.md)
- **Toolbar widgets and clock faces.** Choose up to six widgets above the clock on every toolbar: the battery, free memory, whether you're online, free space, the date, the week, the moon, the next alarm, brightness or contrast. The block fills the room each toolbar leaves, with a meter for the battery and one for the memory, and steps down when room is short. A tap on the clock goes to the next face: analogue, digital, this month, the moon, sunrise and sunset, the date large, or a widget drawn large. [More](posts/2026-11-17-toolbar-widgets.md)
- **SerialBoost**, which runs the serial port at 230,400 bps, twice what Psion allowed. On by default, as Serial speed in the Control panel. [More](posts/2026-11-14-small-additions.md#serialboost)
- **PsiView**, which shows each photo in 256 colours picked for that photo. [More](posts/2026-11-14-pictures-and-colour-tests.md)
- **A tidy up of the bits that were rushed in 1999**, from the fizzy dotted desk behind Calc to Time's lurid world map. [More](posts/2026-11-14-the-review.md)

Every change is listed in [STATUS.md](STATUS.md), with a screenshot.

## The netBook

It's a clamshell with a 640 x 480 colour screen, a 190 MHz StrongARM, 32 MB of memory and a CompactFlash slot, running EPOC Release 5, the same system as the Series 5mx.

The handy thing is that it has no flash ROM. At every cold start the bootloader copies the whole operating system off the card into memory, from a file called `OS.IMG`. So a new edition is just a new file on the card, and Psion's own can sit next to it for when I break something.

## Why it felt unfinished

EPOC was written for the Series 5: 640 x 240 and 16 greys. The netBook doubled the height and went to 256 colours, and a lot of the system was carried across as it was. You notice. Some programs still draw a 240 line layout in the middle of a 480 line screen. Icons are greyscale or dithered. The contrast setting shows you 15 greys on a colour panel. Time's world map is bright green on navy. The clock is yellow with a name on it you can't read. None of it stops the machine working, but together it feels half done.

## The name

A coda is the closing passage that finishes a piece of music. Until 14 November 2026 this was called the "Psi edition", and older screenshots still say so. [Why Coda](posts/2026-11-14-the-name-coda.md)

## Entries

| Date | Entry |
|---|---|
| 12 November 2026 | [The starting point: a first image, and what replaced what](posts/2026-11-12-the-starting-point.md) |
| 13 November 2026 | [Themes, and a tap on the program's name](posts/2026-11-13-themes-and-the-name-tap.md) |
| 14 November 2026 | [PsiHub and PsiStart](posts/2026-11-14-psihub-and-psistart.md) |
| 14 November 2026 | [Colour everywhere](posts/2026-11-14-colour-everywhere.md) |
| 14 November 2026 | [The clock](posts/2026-11-14-the-clock.md) |
| 14 November 2026 | [The toolbar](posts/2026-11-14-the-toolbar.md) |
| 14 November 2026 | [Wallpapers](posts/2026-11-14-wallpapers.md) |
| 14 November 2026 | [Icons](posts/2026-11-14-icons.md) |
| 14 November 2026 | [Fonts](posts/2026-11-14-fonts.md) |
| 14 November 2026 | [The review of rushed parts](posts/2026-11-14-the-review.md) |
| 14 November 2026 | [Pictures and colour tests](posts/2026-11-14-pictures-and-colour-tests.md) |
| 14 November 2026 | [Small additions](posts/2026-11-14-small-additions.md) |
| 14 November 2026 | [A Linux terminal](posts/2026-11-14-terminal.md) |
| 14 November 2026 | [The name: Coda](posts/2026-11-14-the-name-coda.md) |
| 14 November 2026 | [Safer backups](posts/2026-11-14-safer-backups.md) |
| 15 November 2026 | [PsiCalc](posts/2026-11-15-psicalc.md) |
| 15 November 2026 | [PsiSketch](posts/2026-11-15-psisketch.md) |
| 15 November 2026 | [Record and Spell](posts/2026-11-15-record-and-spell.md) |
| 16 November 2026 | [First impressions](posts/2026-11-16-first-impressions.md) |
| 16 November 2026 | [Office files, the new Record, and PsiMail on the netBook](posts/2026-11-16-office-files-and-record.md) |
| 16 November 2026 | [Print to PDF](posts/2026-11-16-print-to-pdf.md) |
| 16 November 2026 | [PsiAmp, Open with and more](posts/2026-11-16-psiamp-open-with-and-more.md) |
| 16 November 2026 | [Agenda: Quick add and search](posts/2026-11-16-agenda-quick-add.md) |
| 17 November 2026 | [Clips](posts/2026-11-17-clips.md) |
| 17 November 2026 | [Files, clips, sharing and a smarter Agenda](posts/2026-11-17-files-clips-sharing-agenda.md) |
| 17 November 2026 | [Toolbar widgets and clock faces](posts/2026-11-17-toolbar-widgets.md) |
| 17 November 2026 | [How Coda is made](posts/2026-11-17-how-coda-is-made.md) |
| 18 November 2026 | [A setback: running out of memory](posts/2026-11-18-a-setback-memory.md) |
| 18 November 2026 | [Memory back, and an alarm of its own](posts/2026-11-18-memory-back-and-alarm.md) |
| 18 November 2026 | [Down to 9 MB](posts/2026-11-18-down-to-9-mb.md) |
| 25 November 2026 | [Coda Beta 1.07: minor bug fixes](posts/2026-11-25-beta-1-07.md) |
| 29 November 2026 | [A 5mx running a system from memory](posts/2026-11-29-5mx-system-from-memory.md) |
| 29 November 2026 | [The first Coda build for the 5mx](posts/2026-11-29-5mx-first-build.md) |
| 30 November 2026 | [Coda on a real 5mx, and Linux](posts/2026-11-30-5mx-real-hardware.md) |
| 2 December 2026 | [Linux on the 5mx: what two days added](posts/2026-12-02-quill-linux.md) |


## Thanks

Coda starts from c1.60a, the 2005 bug-fix patch for the netBook's last image, by Poke of Patisoners (Brno, Czech Republic). It fixed colour icons on the System screen, the installer's icon, the OPL toolbar's battery and the console's text selection, and added a colour console and the Z: drive in the file list.

## Adding an entry

Note to self, for keeping this going:

1. Take screenshots, crop to the bit that changed and scale it up 2x with nearest neighbour. Put Psion's version next to it if there is one.
2. Save them as palette PNGs in `img/YYYY-MM-DD-slug/`, and keep them small.
3. Write `posts/YYYY-MM-DD-slug.md`: what bugged me and what I did.
4. Add a row to STATUS.md for each change and the post to the table above.
5. Before committing, check the text and every image for names, addresses and paths that shouldn't be public.

British English, short sentences, no dashes.

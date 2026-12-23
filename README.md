# MyDOS/80

MyDOS/80 is a new, experimental disk operating system for the TRS-80
Model III and for the Model 4 running in its Model III mode, designed
and developed by Jim McCusker. This repository is its
public home: evaluation releases, documentation, and the place to report
what you find.

> **The MyDOS/80 source code is not published here** and is not licensed
> under an open-source license. This repository distributes evaluation disk
> images and documentation only.

**Evaluation license, in short** ([NOTICE.md](NOTICE.md) is the full
text): you may download and run MyDOS/80, keep personal backup copies
and make modified personal copies of its disk images for personal,
non-commercial evaluation, education and testing, in emulators or on
real hardware. Reviews, screenshots, videos and test results are
welcome. You may not redistribute it, in original or modified form,
set up mirrors, or distribute it commercially without my prior written
permission: please link to this repository's Releases page instead.

> [!CAUTION]
> **If you use any 0.10 evaluation release, RC3 to RC7, including the current RC7:** read the [data-integrity advisory of 2026-12-23](advisories/DATA_INTEGRITY_ADVISORY_2026-12-23.md) before you write to a disk that holds files you care about. All advisories: [advisories](advisories/README.md).

> [!CAUTION]
> **If you have 0.10 RC5** (no longer distributed): read its [safety
> advisory](https://github.com/jmccusker/mydos80/blob/main/advisories/RC5_SAFETY_ADVISORY_2026-12-12.md) before you use it on a disk that holds
> files you care about. Do not run FSCK -R on such a disk or on a disk
> another system uses, do not use COPY
> to take a fragmented native file to another drive, and do not rely on
> NCP's "Target unchanged". 0.10 RC6 corrected these defects, and 0.10 RC7
> keeps the corrections: please use the current release instead.

## Status

MyDOS/80 is in development. **The current evaluation release is 0.10 RC7**
(see its release page). Commands, screens and the native disk format may
still change.

| | |
|---|---|
| Current release | 0.10 RC7, the only evaluation release available; 0.10 RC6 (2026-12-13), 0.10 RC5 (2026-12-03, see the caution above) and 0.10 RC4 (2026-11-23) are superseded and no longer distributed; 0.10 RC3 was withdrawn on 2026-11-22 |
| Tested in | 71 scripted sessions in a patched build of trs80gp 2.5.8 (by George Phillips and Peter Phillips) on Linux, 17 of them also in the public trs80gp 2.5.8; five more, through the Windows launcher, in the public Windows build on Windows 11 |
| Real hardware | On one real Model 4P (a Gotek as drive 0, a one-sided floppy drive as drive 1) the Model 4P system disk of RC7 was started and used as it ships: commands and programs, the 80 x 24 command line, COPY, a full disk, files in many pieces (FSCK -R left them whole), and FORMAT. On the same machine, test disks of RC7's code showed the quicker commands, the Model III ROM image loaded without a restart, and FORMAT -G on one side. The Model III disks and the optional packages of the DOS Modules disks were not tried on real hardware. |
| Not tested | two-sided physical floppies; 80-track drives; drives 2 and 3 of a real machine; a Model III or a Model 4 GA with this release; a physical hard disk; recovery after a power loss; anything on the DOS Modules disks on real hardware |
| Machines | Model III; Model 4 and 4P in Model III mode (there the 4P needs its Model III ROM image loaded first; no ROM is included). A separate Model 4P system disk starts MyDOS/80 on the 4P by itself, without that ROM image. |

## What it does

- **Its own filesystem, MNFS**, with directories, longer names, file dates
  and writes designed to leave the disk consistent if interrupted.
- **Traditional TRS-80 disks**: reads LDOS 5, TRSDOS 1.3, TRSDOS 6 /
  LS-DOS 6, NEWDOS/80 and MultiDOS disks, and lets you change disks without
  restarting; with the optional package DOSPLUS also DOSPLUS, TRSDOS 6.0
  and 6.1, MultiDOS 1.6 to 2.0, RAPIDOS and Super Utility+ data disks.
  Writing is limited and experimental: files on LDOS 5 and TRSDOS 1.3
  disks can be written in drives 0 to 3; TRSDOS 6 / LS-DOS 6, NEWDOS/80,
  MultiDOS and DOSPLUS disks only after you add an optional package from
  the Modules-DOS disk (MultiDOS 1.6 to 2.0: data disks only; RAPIDOS and
  Super Utility+ disks stay read only). The optional package CPM copies
  files off Montezuma Micro CP/M 2.2 disks.
- **A modular system**: a small essential core, with optional packages
  (the clock, time zones, screen savers, the MED editor, native tools and
  more) installed from a module disk with `SETUP`, with two drives or one,
  or with the full-screen `SETUP MENU` (two drives), which also installs
  what each package needs.
- **A shell** with HELP, DIR, CD, TYPE, COPY, MKDIR, REN, DEL, ASSIGN,
  command history and name completion; up to eight drives.
- **Programs**: native MyDOS/80 programs and simple traditional /CMD
  programs.

## The evaluation release

Each release is a ZIP file on this repository's **Releases** page.
0.10 RC7 holds:

- twenty-one disk images (DMK): a two-sided system disk with every
  supported package installed, a two-sided one with the standard packages,
  a one-sided one and the Model 4P's own; module disks for the two-sided,
  the one-sided and the Model 4P system disks, and for each a second one
  with the experimental packages for other DOSes' disks, CP/M disks and
  FORMAT -G; native
  sample and practice disks, sample disks in five traditional formats (made with my own
  tools, holding only text files), and four example disks that show how
  errors are reported, how a damaged system disk is recovered, and a disk of
  files stored in many pieces (7 and 66);
- two books (searchable PDF): the *User's Manual* and *Under the Hood*
  (the system architecture), documentation edition 1.13,
  written for this release;
- a Quick Start, guided tests, release notes, known limitations, a
  feedback form, and a Windows launcher that starts trs80gp on fresh,
  checked copies of the disks.

Its boot screen reads "MYDOS/80 EVALUATION RELEASE 0.10 RC7 - not for
real work".

No ROM images and no other publishers' DOS files are included.

### Getting started

1. Download the release ZIP from **Releases** and check its SHA-256
   against the one on the release page.
2. Get trs80gp 2.5.8, by George Phillips and Peter Phillips, from its
   authors' site, http://48k.ca/trs80gp.html
   (one download with the Windows, Linux and macOS builds).
3. Unpack the release and read `QUICK_START.txt`: which disk goes in
   which drive, how to start it on Windows (the launcher) or on Linux
   and macOS, and the first commands. `GUIDED_TESTS.txt` then walks
   through the system with the expected result of every step, and
   `KNOWN_LIMITATIONS.txt` says what does not work yet.

The public trs80gp 2.5.8 has a known floppy-timing fault that can show
as an occasional "Disk read error" (`KNOWN_LIMITATIONS.txt`). The macOS
steps follow trs80gp's own documentation and were not run (I had no Mac
to test on). The Guided Tour book of RC3 has not been redone.

## Please read: experimental software

> **Never perform write, delete, format or other destructive experiments
> using irreplaceable DMK, HFE, VHD or physical media.** Use disposable
> copies. Writing is experimental in this release, and every disk image in
> it is expendable.

trs80gp writes every change straight back into the image file you give it,
so always start it on copies (the Windows launcher makes them for you).

> **Windows: trs80gp may occasionally crash when it closes.** In one of
> RC4's eight scripted Windows sessions the public trs80gp 2.5.8 closed
> with a Windows error at the very end, after everything had been saved;
> it did not recur in three repetitions or in the five Windows
> sessions each of RC5 and RC6, and the disks were identical in every run. It is a fault of
> the emulator on Windows, not of MyDOS/80.
> If trs80gp closes with an error, start it again on the same run folder
> (`Start-MyDOS80.ps1 -RunFolder <folder>`) and check your files with
> DIR. Keep using disposable copies of the disk images.

### Real hardware

On one real Model 4P (a Gotek as drive 0, a one-sided floppy drive as drive
1) the Model 4P system disk of RC7 was started and used as it ships:
commands and programs, the 80 x 24 command line, COPY, a full disk, files
in many pieces (FSCK -R left them whole), and FORMAT. On the same machine,
test disks of RC7's code showed the quicker commands, the Model III ROM
image loaded without a restart, and FORMAT -G on one side. The Model III
disks and the optional packages of the DOS Modules disks were not tried on
real hardware.

**Not tested:** two-sided physical floppies, 80-track drives, drives 2 and
3 of a real machine, a Model III or a Model 4 GA with this release, a
physical hard disk, recovery after a power loss, and anything on the DOS
Modules disks on real hardware.
On real hardware prefer the one-sided system disk, use only disposable
floppies (writing an image erases the whole disk), never an original or
irreplaceable disk, and please tell me exactly what happened, especially
if it failed.

### The MNFS developer package

MyDOS/80's own filesystem, MNFS, has a separate developer package with a
specification, a reference reader and test disk images:
https://github.com/jmccusker/mnfs

## Reporting problems and results

Every report helps, and **a failure or an unexpected result is just as
useful to me as a success**.

Open an issue in this repository and choose the matching form: a bug
report, a feature request, or a hardware compatibility report. For a
question, open a blank issue. [REPORTING.md](REPORTING.md) says what makes a
report easy to reproduce.

Please do not attach or upload ROM images or copies of commercial DOS
disks, even when they are part of a problem. Describe them instead (name,
version, where they came from).

## About

MyDOS/80 is designed and developed by Jim McCusker using AI-assisted
software development tools. Copyright © 2026 Jim McCusker. All rights
reserved; see [NOTICE.md](NOTICE.md). The software is provided "as
is", without warranty of any kind, to the extent permitted by applicable
law.

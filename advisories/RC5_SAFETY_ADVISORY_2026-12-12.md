# MyDOS/80 0.10 RC5: safety advisory, December 12, 2026

**Revision 4, December 13, 2026.** [0.10 RC6](https://github.com/jmccusker/mydos80/releases/tag/v0.10.0-eval-rc6)
is published and corrects these problems (the last section says how far); RC5's download has been
removed. **If you still have RC5 or disks it wrote, everything below still applies to them.** Nothing
else has changed. Earlier revisions are kept:
[revision 1](https://github.com/jmccusker/mydos80/blob/5b684999fd8c95fd88a4405a9999a5cd37d8473b/advisories/RC5_SAFETY_ADVISORY_2026-12-12.md),
[revision 2](https://github.com/jmccusker/mydos80/blob/fc77615dfc90579c6affa6bfa3fb72ed7c62990c/advisories/RC5_SAFETY_ADVISORY_2026-12-12.md),
[revision 3](https://github.com/jmccusker/mydos80/blob/a26c9fc9b29d9b5627557ce87c4f16113c35c331/advisories/RC5_SAFETY_ADVISORY_2026-12-12.md).

This advisory extends the warning posted with the RC5 release. Everything in that warning still
applies.

## In short: what not to do

1. **Do not run FSCK -R on a native (MNFS) disk that holds valuable files.** This matters most if
   FSCK reports "Pairs with no valid copy" together with "Leaked clusters". FSCK -R can cut a good
   file short and then print "Result: clean".
2. **Do not use COPY to take a fragmented native file to another drive.** It can fail with "Disk
   damaged", and in one case it can copy wrong data with no error.
3. **Do not trust NCP's failure messages**, "Target unchanged" and "Target not saved". Check the
   target yourself.
4. **Do not change a disk or a Gotek image while a program is using it**, and do not swap between
   two copies of one volume between the steps of one job.
5. **Do not take a missing "Result:" line from FSCK as "clean".**
6. **Do not run FSCK -R on a disk of another system** (LDOS, TRSDOS and so on), least of all on one
   that was a MyDOS/80 disk before. FSCK -R can write the old MyDOS/80 volume back over it. Look at
   the disk with DIR first. That DIR calls a disk MNFS does not mean that a repair is safe: rule 1
   still applies.
7. **Use FSCK -T and MKFS -T only in drives :0 and :1.** In /FD2 and /FD3 they do not work:
   FSCK -T calls a good disk damaged, and MKFS -T stops part way.

If you meet one of these: keep the original disk or disk image as it is, and write-protect it. Do
not run FSCK -R, FORMAT or MKFS on it. Then follow "Getting your files back" below.

The filesystem defects in problems 1, 2, 3, 5 and 6 were shown in a simulator, problem 7 in an
emulator; none of them on real hardware.
The one hardware observation, in problem 4, is about changing a Gotek image during a command. RC5's
own files are unchanged. Use 0.10 RC6 instead.

## Getting your files back

1. **Preserve the original.** Change nothing on it. Write-protect the disk, or make the image file
   read only.
2. **Make an image or a copy of the whole disk if you can,** and keep it apart. Where practical,
   work from that copy and leave the original alone. Do not have the copy and the original in use in
   one session (problem 4).
3. **Use a separate destination:** another native disk, freshly made with MKFS, with enough free
   space for all the files. Never write the recovered files to the original or to an older copy of
   it.
4. **Copy fragmented files with NCP, not COPY.** NCP is on the full RC5 system disk
   (`MyDOS80-System.dmk`) and on both Modules disks. It is not on the Standard or SingleSided system
   disks.
5. **Check every recovered file** (see "Checking your copies").

NCP is a way round the COPY defect described here: in our tests it read valid, fragmented files
correctly. **It is not a recovery tool for a damaged filesystem.** If NCP reports an error, if files
or directories are missing, or if the disk may really be damaged, stop, keep the original, and
contact me.

## How these problems were found

I give the evidence for each problem, so you can weigh it. The words used:

- **Simulator, RC5's own code**: RC5's shipped disk image, run in a development-computer simulator
  of the machine (not an emulator and not hardware).
- **Later build, same code**: a development build made after RC5 whose code is the same as RC5's for
  the part in question. I compared the source files with RC5's.
- **Read from the code**: I read RC5's source; the case was not run.
- **Hardware**: one observation on a real Model 4P with a Gotek, on a development build made after
  RC5.

## 1. FSCK -R on a file in many pieces (data loss)

**What happens.** RC5's FSCK can follow a file through at most 64 separate pieces ("extents"). If a
good file has more, FSCK takes the chain for broken. It reports "Pairs with no valid copy" and
"Leaked clusters", and suggests FSCK -R. FSCK -R then cuts the file to its first six pieces and
frees the rest. In the test, a file of 35,840 bytes was left with 3,584 bytes, and FSCK -R ended
with "Result: clean". A file of 64 pieces was checked clean; one of 65 was not.

**When.** No disk change is needed. It takes a badly fragmented disk: many files deleted and written
again. NCP -A (append) can also push a file past 64 pieces: one append took a file from 64 to 67.

**How to recognise it.** FSCK without -R shows "Pairs with no valid copy" and "Leaked clusters" on a
disk where nothing went wrong. The same report can also mean real damage, so keep the disk either
way.

**What to do.**
- FSCK without -R writes nothing. It is safe to run, but what it says may be wrong.
- Do not run FSCK -R on a native disk with files you want to keep, whatever FSCK reports. Follow
  "Getting your files back".
- Do not run FORMAT or MKFS on the original disk, even if FSCK's text says "then MKFS". Only
  consider that after the copies are checked and you no longer need the original.
- Even in a later release, FSCK -R can cut a file whose chain is really broken. Copy first.

**How it was found.** Simulator, RC5's own code: RC5's shipped disk, then a disk made by RC5's own
COPY and NCP -A. Repeated with a later build with the same code. Not run on real hardware.

## 2. COPY from a fragmented native file to another drive

**What happens.** COPY of a native file with more than 6 pieces, from one drive to another, can fail
with "Disk damaged (both copies of a block)", although the file and the disk are good. RC5 reads a
later part of the file's chain from the target drive instead of the source drive. This happens for a
target of any format: native, LDOS 5, TRSDOS 6, TRSDOS 1.3, NEWDOS/80 and MultiDOS were all shown.
It depends on the file: some files of 7 or more pieces copy.

**The silent case.** If the target is an older copy of the same disk, and it holds matching chain
data at that place, COPY can copy wrong data and say nothing. FSCK then finds the target clean.

**How to recognise it.** The loud case: "Disk damaged" from COPY, while FSCK without -R on the
source says it is clean. The silent case has no sign. Never copy onto an older copy of the same
disk, and check every copy.

**What to do.** Use NCP instead of COPY for such files, onto a separate, freshly made native disk. If
COPY says "Disk damaged", do not follow the User's Manual's advice to run FSCK -R: the disk may be
good (problem 1). In our tests COPY within one drive, and TYPE, read such files correctly.

**How it was found.** The loud failure: simulator, RC5's own code (a 7-piece file; 6 pieces work).
The traditional targets and the silent case: later build, same code (the code that causes it is in
RC5). Not run on real hardware.

## 3. NCP: failure messages and partly written targets

**What happens.** When a copy fails, RC5's NCP gives the target up and prints "Target unchanged", or
"Target not saved" after a failed final write. Neither is established:
- NCP does not check that giving the target up worked, and it cannot see that a disk was changed.
- With no disk change at all, for a target that needs more than ten separate pieces of new space,
  MyDOS/80 saves the part written so far by itself. An error after that leaves a target that is
  neither the old file nor the new one. In the test, a write-protect during that save left a
  2,560-byte target. NCP cannot tell, and still says "unchanged".
- After a failed copy to a new name, the new target exists, empty.

**What to do.** After any NCP error, or any disk change during a copy, look at the target with DIR
and compare it with the original. Do not rely on NCP's completion message either when recovering
files (see "Checking your copies").

**How it was found.** Later build, same code: RC5's NCP program, byte for byte, in the whole system
with write errors injected. The missing check of the result is read from the code.

## 4. Disks or images changed during work, and copies of one volume

**What happens.** RC5 looks at a disk again when a command starts using it, and is designed to notice
a disk with another identity there. That is not a guarantee. It worked in our simulator and emulator
tests, and once on a Model 4P with a Gotek running a later build. It depends on what the drive, the
controller and the disks show, and other hardware was not tested. RC5 cannot reliably notice a
change in the middle of a command, and it does not compare a disk's contents: it knows a native disk
by its volume ID and some identity evidence. So:
- A disk or image changed while COPY, DEL, FORMAT, MKFS, FSCK or a program is working can receive
  part of the job, with no error. In particular test cases the rest of a COPY (28 writes), of a DEL
  (8 writes), a whole FSCK -R repair (8 blocks) and a whole MKFS (16 blocks) went to the other disk;
  at other moments it was one block, or one run of up to 8. **These numbers are what those tests
  showed. They are not upper limits:** a larger file, another disk or another moment can give more.
- FORMAT checks the disk before its question and again after you answer YES, and then relies on it.
- COPY from a source changed during the copy can make a file from two sources and still say it
  succeeded.
- FSCK can report "damaged" or "clean" about a mixture of two disks. On real hardware, switching a
  Gotek image during FSCK gave no error from the drive; FSCK finished on a mixture and reported the
  disk damaged, suggesting FSCK -R.

**Copies of one volume.** If you have two copies of one native volume (a backup image and the
original, or two images made from one another) and you swap one for the other, RC5 can take the copy
for the original. This can happen between two shell commands, while a native program such as NCP is
opening a file, and when a program reads a file it opened earlier. If the swap comes while a file is
being opened for writing, the whole file can be written to the copy, and it can replace another file
there. Once a file is open for writing, RC5 is designed to compare the state of the disk before it
writes and to refuse a copy whose state differs. Two copies that still have the same state cannot be
told apart, and a change just after the comparison is not seen.

**What to do.**
1. Change disks or Gotek images only at the command prompt, with nothing running and the drive light
   off.
2. If you changed one during a command: stop. Keep both disks or images as they are, and make
   copies. Do not trust the screen.
3. Run FSCK without -R on each, one at a time, with nothing changed. Repeat a surprising "damaged".
4. Do not run FSCK -R on a result obtained during a change. Consider repair only on a copy.
5. Treat a file copied while its source changed as suspect and copy it again.
6. Do not keep two differing copies of one native volume among the disks you swap in one session.
   Keep one original and label copies.

**What is not claimed.** No version of MyDOS/80 can prevent every write to a disk changed at the
wrong moment. For traditional formats (LDOS, TRSDOS, NEWDOS/80, MultiDOS, DOSPLUS) the shell's COPY,
DEL, REN and ATTRIB make one call per command, so the copies-of-one-volume weakness is not reached
by them; that does not make a change during such a command safe. The effect of a change in the
middle of a sector write has not been measured.

**How it was found.** The hardware observation: one Model 4P, one Gotek, one test, on a development
build made after RC5 whose FSCK has the same code and no added protection. The write windows and the
copy-of-one-volume cases: later builds, same code, in the test harness. FORMAT and COPY's source
change: read from the code. Other Gotek models, other firmware and real floppy drives were not
tested.

## 5. FSCK's missing Result line

**What happens.** When FSCK finds only problems that FSCK -R does not repair, RC5's FSCK prints the
problem lines and then returns to the prompt, with no "Result:" line. (The verdict text is lost
inside the program.) The text in RC5's notes, "Result: damaged in ways FSCK does not repair",
appears only in one case, a root directory that cannot be rebuilt.

**What to do.** Read a missing Result line as "not clean". Look at the lines above it. Keep the
disk, copy your files off with NCP, and check the copies.

**How it was found.** Simulator, RC5's own code (a disk with a file size past its pieces); the cause
is read from the code.

## 6. FSCK -R on a disk that another system uses now (data loss)

**What happens.** A native volume keeps a second copy of its first block in the disk's last block.
If the disk is used for another system later, and was not completely formatted in between, that old
copy can still be there. RC5's FSCK accepts it even when DIR shows the disk as, for example, LDOS 5.
If enough of the old volume has also survived, FSCK -R repairs the old volume: it writes over the
first block of the disk and others, and ends with "Result: clean". The other system's disk can then
no longer be used as such.

**When.** It takes a disk that still holds most of an old MyDOS/80 volume: for example a disk image
in which a program wrote only the sectors that the new system needs. A complete format of all tracks
by the other system removes the old copy. In our tests with little of the old volume left, FSCK -R
wrote nothing.

**How to recognise it.** DIR shows another system's disk, but FSCK reports an MNFS volume, with an
old volume name and "(read from its backup superblock)".

**What to do.**
- Run DIR on the disk first. If DIR shows another system, do not run FSCK -R on it.
- DIR is only a first look. If it shows an MNFS disk, that does not make FSCK -R safe: do not run it
  on a disk that holds valuable files (problem 1).
- If it has happened, stop. Keep the disk and make an image of it. Not much is overwritten (8 blocks
  in our test; another disk can differ), so some files may be recoverable with the other system's
  tools, from a copy.

**How it was found.** Simulator, RC5's own code (an LDOS 5 disk over an old native volume). Later
build, same code: TRSDOS 6, NEWDOS/80 and MultiDOS disks were overwritten too; on a TRSDOS 1.3 disk
nothing was written. Not run on real hardware.

## 7. FSCK -T and MKFS -T in drives :2 and :3

These are the tools for traditional disks. They are not on RC5's system disks; you have them only if
you installed them with SETUP ADD.

**What happens.** RC5 can handle the special marks of a traditional disk's directory only in the
first two drives.
- **FSCK -T** of a good disk in /FD2 or /FD3 says "The GAT cannot be read: not checked further" and
  "Result: damaged". It writes nothing, with -R either.
- **MKFS -T** in /FD2 or /FD3, after you have typed YES, stops with "MKFS failed after 1 blocks
  written". It was going to erase the disk, but it has changed only two blocks. An old LDOS disk can
  then no longer be read. An old native disk still lists its files, but a file that used the second
  block is wrong, and FSCK -R does not show it.

**What to do.** Use both tools only in :0 or :1. If FSCK -T called a disk in /FD2 or /FD3 damaged,
check it again in :1. After a failed MKFS -T do not run FSCK -R and do not trust the files on that
disk: copy what you need to another disk and compare it with another copy.

**How it was found.** RC5's own disks in the public trs80gp 2.5.8. In drive :1 both tools worked.
Not run on real hardware.

## What is not affected, as far as shown

- FSCK without -R writes nothing. Its findings can be wrong (problems 1, 4, 5 and 6).
- COPY within one drive, TYPE, and NCP's reading of a fragmented file: no failure was shown.

"As far as shown" means in the simulator and the test harness. None of this has been run on
hardware.

## Checking your copies

Do not rely on NCP finishing, or on its messages. After recovery: compare the sizes, then the
contents of each file with the original by a second route (for example read the files off both disk
images on a PC and compare them, or open and use each file), and run FSCK without -R on the new
disk. A clean FSCK result says that the disk's structure is in order, not that each file's contents
are right. Keep the original disk until you have done this.

## What no longer holds in RC5's own texts

RC5's published texts cannot be changed. Please read these sentences as corrected here.

| RC5 text, and where | Read it as |
|---|---|
| "a changed disk is refused before any write" (release page, README, RELEASE_NOTES) | RC5 is designed to notice a disk with another identity when a command starts. It can miss a disk changed while a command or program works, and another copy of the same volume. |
| "FSCK repairs what an interruption leaves" (README); "an interrupted write leaves only what FSCK repairs" (release page, RELEASE_NOTES) | FSCK -R is meant to repair that, but in RC5 it can also cut good files that are in more than 64 pieces. Do not run it on a disk with valuable files. |
| "It repairs what it can do without guessing" (KNOWN_LIMITATIONS); "FSCK -R repairs in a fixed, safe order" (User's Manual, section 9.3) | Not safe for files in more than 64 pieces. |
| "'Result: damaged. FSCK -R repairs it': run FSCK -R with writing armed" (User's Manual, section 9.3), and every other place that tells you to run FSCK -R | Do not run it on a disk with valuable files. Follow "Getting your files back". |
| "Disk damaged (both copies of a block)": "Run FSCK :d, then FSCK -R :d if it offers a repair; copy what you can first" (User's Manual, error messages) | Do not run FSCK -R. After COPY from a fragmented file this message can appear although the disk is good. |
| "Result: damaged in ways FSCK does not repair. Copy your files off, then MKFS" and "The verdict and what FSCK does are correct" (KNOWN_LIMITATIONS); the same verdict in both manuals | RC5 prints this verdict only for a top directory that cannot be rebuilt. For other damage it does not repair, it prints no Result line. Do not run MKFS on the original. |
| "a disk exchanged in the middle of an operation is never written to" and "A disk swapped for a copy, or for any other disk, is never written to" (System Architecture, chapters 10, 11 and 21) | It can be written to: at an operation's first writes, between a check and the write after it, and, for another copy of the volume, while a program opens a file. |
| "a diverged copy of the same volume (same ID, different history) is refused with nothing written" (System Architecture, section 21.2) | RC5 is designed to refuse it once an operation has been planned. A copy that is put in earlier, or while a program opens a file, can be taken for the original. |
| "On any error NCP DISCARDs its write handle, so the target stays exactly as it was, and says 'Target unchanged'" (System Architecture, NCP) | NCP does not know that. After any error, check the target (problem 3). |
| "You may change a floppy at the prompt at any time" (User's Manual, section 4.7) | Only when no command or program is running and the drive light is off, and not between two copies of one volume. |

## Corrections and RC5's files

Corrections for the FSCK extents, COPY's source, FSCK's verdict line, FSCK on other systems' disks,
the traditional tools' drives and NCP's messages are in 0.10 RC6. Disks changed during a command
are noticed much more often there, not always: rule 4 still applies to RC6. FSCK -R of RC6 still cuts a
file whose chain really is broken: copy your files off first. RC5's files were not changed; its
download was removed on December 13, 2026. If you need help with a disk, contact me.

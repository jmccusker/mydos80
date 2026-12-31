# MyDOS/80 0.10 evaluation releases RC3 to RC7: known ways to lose files, and how to avoid them

**Data-integrity advisory, December 23, 2026.** 0.10 RC8 is the current release. RC3 to RC7 are no longer offered, but everything said about them applies if you have them or disks they wrote.

**Revision 6, December 31, 2026.** 0.10 RC8 is published. New part "What 0.10 RC8 corrects"; section 4 and the statements about real computers take in a later test of a changed Gotek image during writing; the statements about which release is current and section 10's last line are updated. Nothing else has changed.

**Revision 5, December 28, 2026.** Changes to revision 4: section 2 has a new part on the line `Run FSCK -R again`, which can lose files if the disk was changed during a repair; new section 10 (on a Model 4P with `ROM AUTO ON`, the first program after a start can fail), with a row for it in the release table and step 9 in "What to do now"; step 5 names that line, and the statements about real hardware and "Which disks" take the new section in.

**Revision 4, December 26, 2026.** Changes to revision 3: new section 9 (a rare fault in RC5 to RC7 that can run the wrong code during a write command), with a row for it in the release table and a sentence in "Which disks".

**Revision 3, December 26, 2026.** Changes to revision 2: `MKFS` can erase a disk put in while it asks `Type YES to erase` (section 4, with notes in step 7, sections 5 and 8 and "Which disks").

**Revision 2, December 26, 2026.** Changes to the text of December 23: new section 8 (two copies of one disk taken for each other); section 4 has new results for `DEL`, `COPY`, `MKDIR` and moving a file with such copies, for the native 4P disk, for LDOS 5 and TRSDOS 1.3 disks, for the disk you copy from, for `SETUP ADD`, for two disks that are not copies of each other, and from a test on a real computer; section 5 has a new result for `MKFS :0`; in "What to do now", step 7 is extended and step 8 is new; the release table has a row for section 8 and a new entry for section 4 on the native 4P disk; "Which disks" names section 8 and the other formats; the statements about real hardware in the introduction, the evidence table and sections 4 and 8 are updated. Nothing else has changed.

**For:** everyone testing MyDOS/80 0.10. RC3 to RC7 are **evaluation releases**: they are for testing, and not meant for the only copy of anything. RC8 is the current one. It is also an evaluation release, not for the only copy of anything, and parts of this advisory still apply to it.

**How we know.** We found these faults by review, and confirmed each one by running the released system disks in a simulated TRS-80, unless a section says otherwise.
Two things must be kept apart:

- **On a real computer, with a test program:** writing went on into a disk exchanged quickly by hand, and into another Gotek image selected during writing, with no error (section 4). The program used MyDOS/80's disk code without its disk identity checks, so this shows damage to a real disk at that level.
- **In simulation only:** every failure of an RC3 to RC7 command described here. **None has been reproduced on a real computer**, and we do not know how likely any of them is there. RC1 and RC2 were not tested.
- **Section 10 is different:** that fault was seen on a real Model 4P, with a later, unreleased build. RC6 and RC7 themselves were not tried on a real computer for it.

## What the evidence is

| Level | What it means here | What rests on it |
|---|---|---|
| Host simulation | A program on a PC executes the Z80 code and models the machine and its floppy controller. The released disks were used. | Everything in this advisory marked *tested* or *shown*, unless it says otherwise. |
| Emulator | An independent TRS-80 emulator. | One result: the disk write in section 7, with prepared memory and one instruction changed. |
| Physical hardware | A real TRS-80. | **Damage confirmed at diagnostic level only:** a test program without the disk identity checks wrote into a floppy disk exchanged quickly by hand, and into a Gotek image selected during writing, on one Model 4P (section 4). **No failure of an RC3 to RC7 command** described here has been reproduced on a real computer, and the precautions were not tried on one for these faults. Two other observations on one Model 4P: a write-protect tab made the drive refuse a write (one test), and an earlier build's clock survived a RESET (section 6). The start fault of section 10 was seen with a later, unreleased build. |

**What this text does not promise.** The steps below lower the risk of losing files. They do not bring lost files back. Files that are already missing, cut short or replaced may be gone for good; we know of no general way to recover them. If that has happened, write-protect the disk and stop using it for anything new.

**Which disks.** Sections 1 to 5 and 8 concern disks in MyDOS/80's own format (MNFS). Section 4 also concerns disks in other formats that MyDOS/80 writes (shown for LDOS 5 and TRSDOS 1.3), and any disk put in the drive while `MKFS` runs. Section 7 can affect any disk in drive :0. Section 9 concerns the code that writes, for any disk format. Section 10 concerns only a Model 4P started from its own system disk.

## What 0.10 RC8 corrects

Take RC8's whole system disk and Modules disks; never copy MyDOS/80's own files between RC7 and RC8 disks. Data disks made with RC7 can be used as they are. RC8 does not bring back what an earlier release lost. A disk whose top directory `FSCK -R` of RC7 or older rebuilt is less protected: copy its files to a new disk.

The corrections were shown in simulation on a PC, and some were also tried in the trs80gp emulator with this release's disk images; an emulator is not a real computer. On a real Model 4P, with copies of this release's Model 4P system disk holding a serial test program: a name meant the file of exactly that name, and two files got different short names; `MKFS` refused a disk whose contents had been changed under it to stand for another disk; with a program's file open, a disk's contents replaced by a changed copy had the next write refused (that one on a copy of the disk which also had the program file-writing modules installed in place of WILD and FREE; in both, the PC driving the test wrote the change: no floppy was exchanged). Writing stayed off after `WRITES OFF`, RESET and a reload. With the drive door opened and the same floppy left in, `FSCK` and `FSCK -R` reported failed reads and changed nothing, and a `COPY` said "Drive timed out" and, once it had written, "NOT VERIFIED".

| Section | In RC8 |
|---|---|
| 1. Newer files lost after an interrupted write | corrected in part: a disk whose first block is old but still valid is still accepted, and writing to it can then lose the newer files (rare) |
| 2. `FSCK -R` damages files | several causes are corrected; others remain. Copy your files off before any repair |
| 3. A command uses a different file than you typed | corrected: a name means the file of exactly that name. `TYPE` and `RUN` still find a file by its hidden short name typed with a slash |
| 3. Two files get the same hidden short name | corrected |
| 4. Disk changed during a write | reduced, not corrected: blocks can still reach the other disk, and with disks that look alike, or with `MKFS`, `SETUP` or `FORMAT`, a whole operation can run on it |
| 5. One drive: the command runs on the system disk | corrected at the `Put your disk back` prompt, and `MKFS :0` no longer erases the MyDOS disk after failed reads. With the MyDOS disk in, `COPY` and `DEL` with `*` or `?` work on the MyDOS disk, and `COPY` replaces files of the same names without asking |
| 6. Writing comes back on after `WRITES OFF` | corrected |
| 7. Start-up fault | corrected |
| 8. Two copies of one disk taken for each other | corrected in part: they are told apart more often, not always |
| 9. A write command runs the wrong code | corrected for the writing code; some other parts kept in memory are still checked by a short value only |
| 10. First program after a start fails | corrected |

**One check is weaker in RC8 than in RC7:** plain `FORMAT` no longer checks the disk before every track. It checks at a few points and does not see every change: a disk or Gotek image put in while it works can be formatted over, also when `FORMAT` says "Formatted". Do not change it until `FORMAT` has finished.

**Changing disks with RC8.** Change a disk or a Gotek image only at the command prompt, or when MyDOS/80 itself asks you to (its one-drive prompts, such as "Put your disk back in :0"): then change only the disk it asks for. Never change one unasked while a command runs. The volume name MyDOS/80 shows does not prove which disk is in: go by the disk's label or the image file you selected, and then by the files you know are on it; if you cannot tell, write nothing to it. After a write that ended with a drive or disk error, do not just type the command again: make sure of the disk, run `FSCK` without `-R`, and look at the files first. A floppy exchanged while a command was reading or writing was not tried with any RC8 command on real hardware, and neither was a Gotek image changed while one of MyDOS/80's commands wrote; what the test program did with a Gotek is in section 4.

Steps 1 to 5, 7 and 8 of "What to do now" still apply to RC8. Step 5 for RC8: do not run `FSCK -R` until you have copied off every file you can read, also when the screen says `FSCK -R repairs it`; make sure which disk is in by its label or image file and its files, not by the volume name shown. Step 6 is needed for a disk you also use with RC7 or earlier. Step 9 is not needed with RC8.

## What to do now

1. **Keep a second copy** of every file you care about, on another disk.
2. **Write-protect every disk that need not change**, above all the MyDOS/80 system disk. The `WRITES OFF` setting is not a substitute (sections 6 and 7).
3. **If writing to a disk was interrupted or ended with a drive error, copy the files you can still read to another disk** before you write to it again (section 1).
4. **Check a copy before you delete the original** ("How to check a copy", below). `COPY` ending without a message, `FSCK` saying `Result: clean` and the right size in `DIR` do not prove that the contents are right.
5. **Do not run `FSCK -R`**, also not when the screen says `FSCK -R repairs it` or `Run FSCK -R again` (section 2). `FSCK` without `-R` is safe: it does not write.
6. **Use plain names**: at most 8 letters and digits, starting with a letter, and an extension of at most 3 letters or digits, for example `CHAP01.TXT`. This protects you only where *every* name already in that directory is plain too, and where you type the directories in the path exactly as `DIR` lists them (section 3).
7. **Change disks only when MyDOS/80 shows its command prompt (ending in `$`), or when it asks you to put a disk in** (section 4). This includes the disk you copy from. Never change one while a command or program is running, even if it is only waiting for a key or an answer: end it first (section 8). **`Type YES to erase` is such a question. Do not change the disk there: press BREAK, change the disk at the `$` prompt, and type `MKFS` again.**
8. **Do not swap between two copies of one disk** (section 8). Every copy of a disk image counts, also two copies of a disk from the release. Restarting MyDOS/80 does not make two copies different. Setting the clock helps in some cases, but does not replace this step.
9. **Model 4P's own disk with `ROM AUTO ON`: type `DIR` before you run any program**, after every start and every RESET (section 10).

**How to check a copy.** RC3 to RC7 have no command that compares two files.
- Text: `TYPE` the original and then the copy, each to its end (ENTER shows the next screen), and compare the two texts. Looking at the copy alone is not a comparison. *Tested, RC3 to RC7: with one block of the copy wrong, `COPY` had said nothing and `FSCK` said `Result: clean`, but `TYPE` showed it. An unreadable block ended `TYPE` with `Disk read error (CRC)`.*
- Programs and data: open the copy in the program that uses it. `COPY` the copy once more to a new name: a block that cannot be read stops it with an error (*tested, RC3 to RC7*). That shows the copy can be read, not that it is right.
- If you cannot check a file fully, keep the original.
- RC5 only: `COPY` of a file stored in many pieces to an *older copy of the same disk* could copy wrong data without a message (RC6 release notes, 1.2). Corrected in RC6.

| Section | RC3 | RC4 | RC5 | RC6 | RC7 | Native Model 4P disk (RC6, RC7) |
|---|---|---|---|---|---|---|
| 1. Newer files lost after an interrupted write | yes | yes | yes | yes | yes | yes |
| 2. `FSCK -R` damages files | yes | yes | yes | yes | yes | yes |
| 3. A command uses a different file than you typed | yes | yes | yes | yes | yes | yes |
| 3. Two files get the same hidden short name | no | yes | yes | yes | yes | yes |
| 4. Disk changed during a write | yes | yes | yes | yes | yes | yes (RC7; RC6 not tested) |
| 5. One drive: the command runs on the system disk | no | no | no | yes | yes | not tested |
| 6. Writing comes back on after `WRITES OFF` | no | no | no | yes | yes | yes |
| 8. Two copies of one disk taken for each other | not tested | not tested | not tested | yes | yes | yes (RC7; RC6 not tested) |
| 7. Start-up fault | not seen in the source; not run | same | same | same | yes; a disk write only with specially prepared memory | start-up goes on; no write found |
| 9. A write command runs the wrong code (rare) | no | no | yes | yes | yes | yes (RC7; RC6 not run) |
| 10. First program after a start fails (`ROM AUTO ON`) | no | no | no | no | no | yes (RC7); RC6 only if the ROM image was not switched in |

The Model III columns were tested with the one-sided system disk (RC3: its only system disk). The two-sided disks and the DOS Modules disks carry the same programs but were not run.

## 1. After an interrupted write, newer files can vanish later

**What happens.** The first block of an MNFS disk describes the disk; the last block holds a spare copy. When new files need more room in the disk's table of files, MyDOS/80 enlarges the table and writes both blocks. If it is
stopped between the two, the spare copy stays old. The disk goes on working and nothing is said. If the first block later fails to read just once, at the moment a new file is being made, MyDOS/80 uses the old copy without saying so.
The files added since the interruption are then lost.

**When.** First, one of these while something is being written: a power failure, the drive door opened, a drive error. Then one failed read of the first block, or its permanent loss. On RC4 to RC7, two power failures at the wrong moments are enough on their own; on RC3 the newest files can then no longer be reached.
A reset was not tested; treat it like a power failure.

**How much.** Four files on our one-sided test disk. The table grows in larger steps on fuller and larger disks, so more files can be at risk there; that is calculated, not tested.

**What to do.**
- If `COPY`, `REN`, `MKDIR` or a program that saves files was interrupted or ended with a drive error, copy the files to another disk before you write to that disk again, and check the copies. This works only while the files can still be read. *Tested, RC3 to RC7, on a disk whose first block was still good: three files, the newest included, copied off correctly, and the disk was not changed.* If the first block can no longer be read, the newest files may be lost.
- `FSCK` without `-R` shows the state: `1 Superblock problems`, then `Result: damaged. FSCK -R repairs it`. **Do not follow that last line**; copy the files off. *Tested, RC3 to RC7 and both 4P disks: shown, nothing written.*
- Until you have copied the files, write-protect the disk. *Tested, RC3 to RC7: every change was refused.*

## 2. Do not use `FSCK -R`

**What happens.** If the drive fails to read for a moment while `FSCK -R` runs, the repair takes the unread part for damaged and "repairs" a good disk. Files and directories get short names or move to the top level, files are cut short, some can no longer be
found. On a disk in the state of section 1 whose first block is lost, it removes the newest files even if every other read is good. **It can end with `Result: clean` all the same.**

**If a repair stops, do not follow its advice to run it again.** When `FSCK -R` cannot go on, it says `The repair stopped:` and then `Run FSCK -R again (an interrupted repair leaves only what it can finish)`. That is wrong if another disk is in the drive by then. One block meant for the first disk may already be on the other one, and a second `FSCK -R` can take that block for the other disk's own and remove files there. The screen may say `The volume cannot be read again (another disk?)`, but it can also show only an error number.

*Shown, RC7, Model III one-sided disk, in simulation:* a damaged MyDOS/80 (MNFS) disk was exchanged for another one just before one of the repair's writes, and the other disk stayed in. We tried 18 such moments with two other disks, 36 cases. The repair stopped with that advice each time, with one block written to the other disk. Following the advice lost files there in 4 of the 36 cases: 4 of 21 files and directories (twice), 11 of 37 and 20 of 37. In two of the four, the case with 20 included, it ended with `Result: clean`. `FSCK` without `-R` wrote nothing in any case, but it advised `FSCK -R` for the wrong disk every time. In the case with 20 lost it also showed the *first* disk's volume name for the other disk, so **the name on the screen does not tell you which disk is in the drive: look at the disk itself.**

In the simulation the exchange took no time and fell exactly before a write. We do not know how likely that is on a real computer. It has not been tried on one, nor with the other system disks of RC7. The message is in the source of RC3 to RC6 too; those were not run for this.

**What to do.**
- Do not run `FSCK -R`. Use `FSCK` without `-R` to look at a disk. *Tested, RC3 to RC7: with the same failed reads, plain `FSCK` wrote nothing.*
- If a repair has stopped, or a disk was changed while `FSCK -R` ran: do not run it again. Take the disk out and write-protect **both** disks, the one you were repairing and the one that was put in. Copy the files you can still read from each to another disk, and compare them with your second copy. *These steps follow from how the fault works; they were not tested for it.*
- `No MNFS filesystem here (no valid superblock)` can simply mean the drive was not ready (RC4 to RC7; RC3 lists damage instead). Close the door and run `FSCK` again. **Do not format the disk because of this message.**
- If you have used `FSCK -R`, compare names, places, sizes and contents with your second copy. What `FSCK -R` has cut off or removed may not be recoverable.

## 3. A command can use a different file than the one you typed

**What happens (RC3 to RC7).** A file or directory whose name is longer than 8 + 3, has characters other than letters and digits, or starts with a digit also gets a hidden short name. `STORY.TXTOLD` gets `STORY.TXT`; `CHAPTER10.TXT` may get `CHAPTER1.TXT`; `1ST.TXT` gets `F1ST.TXT`.
`DIR` does not show it. If you type a name that no file has, but that is another file's hidden short name, MyDOS/80 uses that other file and says nothing.

- **Keeping an old version:** `REN STORY.TXT STORY.TXTOLD`, then `COPY` a new `STORY.TXT` to the same directory. The new text replaces the old version you kept. There is no message.
- **Copying a set of files:** `CHAPTER1.TXT`, `CHAPTER10.TXT` and `CHAPTER2.TXT`, copied one after another into an empty directory, leave two files. `CHAPTER10.TXT` then holds the text of `CHAPTER2.TXT`; the copy of chapter 10 is gone.
- `DEL`, `DEL -D` and `REN` can delete or rename a different file or directory, and `COPY` can copy the wrong one.

**What to do.** *Tested, RC3 to RC7.*
- Use plain names: at most 8 letters and digits, starting with a letter, and an extension of at most 3 letters or digits. **What matters is what is already on the disk, not only the name you type.** You are not affected if every file and directory already in that directory has a plain name, and you type every directory in the path exactly as `DIR` lists it. If `CHAPTER10.TXT` is already there, the plain name `CHAPTER1.TXT` can still reach it.
- For the directories in a path: with a directory `NOTES FOR ME` on the disk, `COPY KEEP.TXT /FD1/NOTESFOR/X.TXT` put the file into `NOTES FOR ME`. Look at each directory with `DIR` first, and type its name exactly as listed.
- Otherwise type names exactly as `DIR` lists them, for the file you copy from as well. (RC4 to RC7: see also the next part.)
- Before you `COPY` to a new name, `TYPE` that name. `File not found` means it is free. Anything else, **also no output at all** (an empty file), means the name is taken: choose another. If you give `COPY` only a directory, `TYPE` that directory's path with the file's name.
- Copying several files into an empty directory: the 8 + 3 names first, then the longer ones. If the directory already has files, check each name with `TYPE` as above. Compare `DIR` of both places before you delete originals.

**Also, RC4 to RC7: two files can get the same hidden short name.** This starts when you `REN` or move a file or directory, and the next change to that disk is a `COPY` or `MKDIR` of a *similar* name in the same directory, where the new name is not a plain 8 + 3 name as above.
Similar means the same first 8 letters and digits, and the same first 3 of the extension. A restart in between makes no difference. Example: `REN "MY LONG STORY.TXT" "MY LONG STORY OLD.TXT"`, then `COPY` a new `MY LONG STORY.TXT`. Plain 8 + 3 names are not affected.

Nothing is lost when this happens, and nothing is shown. In some directories, however, a name typed exactly as `DIR` lists it then reaches the *other* file of the two: `DEL CHAPTER1.TXT` deleted `CHAPTER10.TXT`.

- `FSCK` without `-R` shows the state: `Duplicate aliases (not repaired)`. The two files are the one you renamed and the one made next.
- To clear it, `REN` the file with the longer name, typing that name in full, for example `REN CHAPTER10.TXT CHAP10.TXT`. Then run `FSCK` again: `Result: clean`. Do this before you use `DEL`, `REN` or `COPY` on the other one. *Tested, RC4 to RC7 and the RC7 4P disk; both files were right afterwards.*
- `MKFS` is not needed, although RC6 and RC7 print `Copy your files off, then MKFS`.

## 4. Do not change a disk while MyDOS/80 writes to it

**What happens.** If the disk in a drive is exchanged for another MNFS disk while a command is writing, blocks meant for the first disk reach the second. Files on the second disk can be lost, and the command can end without a message.

*Shown, RC7, native 4P disk, two different disks:* with an exchange before one of `COPY`'s last writes, the names of the files on the other disk were lost, without a message.

*Shown, RC7, Model III, two disks that are not copies of each other:* RC7 checks the disk after its first write, but the check is weak: about 1 in 256 unrelated MyDOS/80 (native) disk identities may pass it, even though they differ. This is not a 1-in-256 chance at each exchange: whether it passes depends on what the two disks hold, so two disks that pass can do so every time they are exchanged, and two that do not are caught by it. With such a disk, made for the test, exchanged just before the first write, `DEL`, `COPY` and `REN` ran completely on the wrong disk and files there were lost, without a message; `MKFS` erased it and said `Done`. With the other native disks we tried, one block was written and a message appeared. `MKFS` has a further gap: it knows the disk it has read only by its first and its last sector. **If you change the disk while `Type YES to erase` is on the screen, and both sectors are the same on the two disks, `MKFS` erases the new disk and says `Done`**, however long you wait. This is common with data disks of one DOS, and with copies of one MyDOS/80 disk, also after different files were saved on them. *Shown, RC7, Model III disk, in simulation:* two LDOS 5 data disks with the same disk name and date and other files (plain `MKFS` and `MKFS -T LDOS5`, in :0 and :1); other pairs in :1, with plain `MKFS` and the other `MKFS -T` types. Unrelated MyDOS/80 disks were refused there and nothing was written. If the exchange falls just before the first write, the last sector alone decides: a blank disk was exchanged for a disk with data and an unused last sector, and `MKFS` erased that disk and said `Done`.

**When.** A disk changed, or another image selected on a floppy emulator, before the prompt is back. In the simulation the exchange took no time.

*Observed on a real Model 4P, with a test program, not with MyDOS/80's commands:* the program used MyDOS/80's code for reading and writing the disk, but without the checks of the disk's identity. One floppy drive was tested; it ejects the disk about an inch when its door opens, and the disk was exchanged by hand. In all three quick exchanges (about 3 seconds) the program went on writing into the other disk and no error was reported. In one of the three each block was also read back, and that did not show it: a read-back reads what was just written to the new disk. In one slower exchange a read ended with a time-out. The program then went on, and 186 blocks were written to the other disk. A time-out is not detection of a changed disk: it says nothing about which disk is in the drive afterwards. This was not a demonstration with RC7's commands: what they do during a change on a real computer has not been tested. Other drives and the Model III were not tested.

*Observed later (December 30, 2026) on the same Model 4P, with the same kind of test program:* it wrote 240 blocks while the Gotek was turned back and forth between two images. 74 blocks went to the other image, with no error. In a second run, which also read each block back, 72 did. **Verifying what was written does not protect.** Other floppy emulators were not tested, and neither was an RC3 to RC8 command during a change of image on a real computer.

**If the two disks are copies of one disk** (section 8), RC7 notices less. *Shown, RC7, Model III and 4P disks:* with an exchange just before `DEL` starts to write, the file was deleted on the other disk without a message, and that disk's record of free space was then wrong: in one arrangement it listed space as free that a file was still using, so a later write could overwrite that file (that overwriting was not run). `FSCK` without `-R` showed the damage (`Clusters in use but marked free`).
*Shown, RC7, Model III:* with an exchange while `COPY` was saving a new file, at some points `COPY` wrote its data into the middle of a file on the other disk without a message, and one block then belonged to two files.
A clock that was set did not prevent damage during `DEL` or `COPY`; it only made more of the cases end with a message.

*Shown, the RC7 build for Model III:* with two such copies, the clock not set and the exchange while the command was running, `DEL`, `COPY` (to a new name, over an existing file, and into a directory), `MKDIR`, and `REN` used to move a file into a directory each wrote to the other disk without a message at some points. In some of these cases files the command never named were lost or altered. We did not test these with the clock set, apart from `DEL` and `COPY` above. Treat every command that writes the same way: the disk must stay in until the prompt is back.

**Disks in other formats.** *Shown, RC7, Model III, with two different LDOS 5 disks and two different TRSDOS 1.3 disks:* `COPY`, `DEL` and `REN` also wrote to the other disk after an exchange. Usually the command then ended with `Another disk is in the drive: CD or ASSIGN again`, which does not say that the other disk may be damaged. With the exchange just before the last write there was no message; for `COPY`, in our test, one file of the other disk was then lost on LDOS 5 and five on TRSDOS 1.3. The other formats were not tested.

**The disk you copy from.** *Shown, RC7, Model III:* another disk was in the source drive for a moment while `COPY` ran, then the first one was back. At many points the copy then held parts of both disks' files, there was no message, and the disk with the copy had no error a check could find. When the other disk stayed in, `COPY` stopped with a message and left no copy, except at the very start, when it copied the other disk's file.

**`SETUP ADD`.** *Shown, RC7, Model III, the system disk in :0 exchanged for another system disk that already had the package:* at many points `SETUP` then removed the package's files from the disk now in the drive and said `Not added (its new files removed)`. It goes by the name, so a file of yours with the same name would go too (by reading the program). At some points it said `SETUP done` although it had written to the other disk; with two copies of one release disk, a file that was not part of the package was lost in this way.

**What to do.** Change disks or images only when the prompt is back, or when MyDOS/80 asks for a disk. *Tested, RC3 to RC7: after a change at the prompt, the next commands worked correctly on the new disk.* Write-protect the disks you only read. At `Type YES to erase`, if the wrong disk is in, press BREAK (`Stopped: nothing written`), change the disk at the `$` prompt and type `MKFS` again. *Tested, RC7, drive :1.*

## 5. One drive: press the key only when your own disk is in (RC6, RC7)

**What happens.** With one drive, MyDOS/80 asks `Put your disk back in :0, then press a key`. If the MyDOS/80 disk is still in the drive when you press the key, the command runs on that disk without a word: `DEL ONE.TXT` deletes `ONE.TXT` there, if it has one.

**`MKFS :0` can erase the MyDOS/80 disk.** Normally it refuses: `This is the MyDOS system disk: not erased`. *Shown, RC7, Model III:* when the first five reads after the key failed ("sector not found" or CRC error) and the later ones were good, it said that it found no filesystem or a damaged first block, and after `YES` it erased the system disk. With one to four or six to twelve failed reads it did not. RC6 was not tested.

**What to do.** Look at the drive before you press the key, and again before you type `YES`; if the wrong disk is in, press BREAK first; do not change it at that question (section 4). *Tested: with the right disk in, the command worked on the right disk.* Write-protect the system disk: *tested in RC6 and RC7 with another command that writes: refused.*

## 6. `WRITES OFF` does not always last (RC6, RC7)

**What happens.** Writing can turn itself on again after you typed `WRITES OFF`. The commands that lead to it are ordinary ones:

1. `WRITES ON`, then start a program, for example `MED`.
2. Press RESET while the program waits for a key. MyDOS/80 starts again, with writing off.
3. Type `WRITES OFF`. (Another command, such as `TIME`, has the same effect here.)
4. Take the MyDOS/80 disk out of :0, and type a program's name or a mistyped command. MyDOS/80 says it `cannot reload MYDOS/SYS` and asks for its disk. Put it back and press a key.

Writing is now **on**. The top line shows `W`, and `WRITES` answers `WRITES ON`. `MKDIR` then wrote to a disk (RC6 and RC7, Model III and native 4P disks). We have not shown a loss of files from this: it removes a protection you asked for.

It did not happen without the RESET, without taking the disk out, or when the command in step 4 was `DIR`, `TYPE`, `COPY`, `DEL` or `FSCK` (tested on the Model III disks). A faulty program that damages MyDOS/80's memory can take the place of the RESET. By reading the program, a read error on :0 can take the place of
the exchanged disk; that was not run.

**The simulation assumes that RESET leaves the computer's memory as it was. This sequence was not tried on a real computer.** On one real Model 4P an earlier build kept its clock across a RESET at the prompt, so memory did survive there; for a real Model III we do not know. A RESET during a disk transfer was not tested.

**Correction to the release texts.** `KNOWN_LIMITATIONS.txt` of RC6 and RC7 says that after this reload "writing is off again". That is wrong in the case above. Look for the `W`.

**What to do.**
- After `cannot reload MYDOS/SYS`, look for the `W` in the top right corner. If you did not ask for it, type `WRITES OFF` again. *Tested on the Model III and native 4P disks of RC6 and RC7: it stays off.*
- Write-protect a disk that must not change. *Tested on the same disks: every write was refused.*

**Also, RC3 to RC7:** one of two internal copies of the setting can stay on while the screen correctly says `WRITES OFF`. On the five Model III system disks no command we tried wrote anything in that state. The parts that would write then are in none of the public packages.

## 7. RC7 on a Model III disk: a start-up fault

**What happens.** If RC7 has to print certain messages while it starts, it overwrites part of its own start-up code, and the computer then runs whatever its memory holds. The start can halt, restart, or reach a prompt that is not reliable. **We cannot exclude that it writes to the disk in drive :0.**

**When.** The message `Storage extension XDEV/MOD not installed` (that file is missing, unreadable or from another release), or a read error on drive :0 just after the system has loaded. A start without these is not affected. The native 4P disk goes on to a working prompt; we found no write there.

**How strong the evidence is.**
- *Shown, with the released RC7 files in simulation:* the start-up code is overwritten and control is lost.
- *Shown only with made-up memory contents, in simulation:* some random contents led to commands to write or format a sector. With memory all zeros, all ones or in simple patterns the computer halted and wrote nothing.
- *A write to the disk itself:* produced once, in an emulator, with memory prepared for it **and one instruction of the program changed**. Without that change the same test restarted the computer and wrote nothing.
- *Not known:* what a real computer's memory holds at that moment, and so whether a write can happen there. It has not been tried on a real computer.
- RC3 to RC6: the cause is not in their source. They were not run for this.

**What to do.** *None of this was tested for this fault; it follows from how the fault works.*
- Write-protect the system disk. `WRITES OFF` does not help here.
- Do not delete or replace `XDEV/MOD` on a system disk.
- If you see that message: type nothing, switch the computer off (not just RESET), and start from a fresh copy of the system disk.

## 8. Two copies of one disk can be taken for each other (RC6, RC7)

**In short.** Seen only in host simulation. It needs two copies of one disk and a disk change at the wrong moment. Setting the clock helps in some cases and does not protect completely.

**What happens.** MyDOS/80 recognizes a disk by an identity and by a mark that changes with every change to the disk. If you copy a whole disk, both copies have the same identity and the same mark. The mark also takes in the date and time at which MyDOS/80 makes the change, if the clock is set. If you then make *the same kind of change to the same names* on both, for example save a file
`DATA.TXT` once on each, the marks can stay equal although the contents differ. They stay equal if the clock was not set, or showed the same time, at both changes. MyDOS/80 then cannot tell the two disks apart. If a program has a file open and you exchange one copy for the other, the program can go on writing with what it remembers of the first disk.

**Demonstrated in host simulation.**

*Shown, with a test program on the released RC7 disks (Model III and 4P), and on an RC6 system rebuilt from its source:* the program opened `DATA.TXT`, 200 bytes, to add to it, and waited for a key. The disk was exchanged for the other copy, where `DATA.TXT` had 5,000 bytes. The program wrote 300 bytes. Afterwards that file had 500 bytes; the rest was gone. **No error was given, and `FSCK` said `Result: clean`** (RC7's `FSCK`, Model III). A program
that was only reading could, in some cases, go on with the other disk's text.

**Circumstances needed.** All of these together:
- two copies of one disk: a copied image file, or two copies of the same disk from the release;
- the same changes, in the same order, to the same names on both since they were copied, but with different contents;
- the clock not set, or set in one of the ways below that do not help;
- the exchange made while a program has a file open or is running with one. In our tests of exchanges at the prompt nothing went wrong.

Commands with a disk change while they run are described in section 4; for `DEL` and `COPY`, a set clock did not prevent the damage.

**Which programs.**
- *Shown:* `NCP -A` (add to a file), if the disk is exchanged while it runs: 5,000 bytes became 480, and it said `280 bytes copied`. `NCP` without `-A` did not lose a file silently in the same test.
- *By reading the programs, not by a test:* no program in the RC7 package keeps a file open while it waits for a key. The `MED` editor closes its file after loading and after saving. So the case with the key needs a program of your own or from someone else.
- *Shown:* `TYPE` stops after each screen with the file open. After an exchange at that pause it went on with the other disk's text. It only reads; nothing on the disks changes.

**Not tested on real hardware.** None of the cases in this section was tried on a real computer, with a real drive or with a floppy emulator. One test without MyDOS/80's identity checks showed that writing can go on into the new disk during a quick exchange in one real floppy drive (section 4). We have no report of it happening. We do not know how often anyone has two such copies in use.

**Practical precautions.**
- **End the program before you change the disk**, and change disks only at the prompt. *Tested, RC7 on Model III: two such copies exchanged at the prompt; after each of four commands, `DEL`, `REN` and `COPY` did on the second disk exactly what they do when it was in the drive from the start.*
- **Do not swap between two copies of one disk.** Restarting MyDOS/80, or switching the computer off, does not make two copies different: what MyDOS/80 compares is stored on the disks. (The RC7 file `KNOWN_LIMITATIONS.txt` warns against two copies among the disks you swap in one session.) To have two working disks, make each with `FORMAT` or `MKFS` and `COPY` the files, instead of copying the whole disk. *Tested, RC7 on Model III, with a disk that had its own identity: the exchange was refused, and nothing was written.* *By reading the program, not by a test: `FORMAT` and `MKFS` make a new identity from the computer's timing as they read the disk. We have no test showing that two disks made separately always get different identities, so this is not guaranteed.*
- **If you must copy a whole disk, mark each copy straight away**, before any other change: make a directory with a different name on each, for example `MKDIR /FD1/COPYA` on one and `MKDIR /FD1/COPYB` on the other. *Tested, RC7 on Model III, clock not set: every exchange was refused and nothing was written. Use a different name on each copy; the same name on both does not help. It also helps copies you have already changed, from then on. A new copy of a marked disk needs its own mark. Marks do not make it safe to change a disk while a command is running (section 4).* These marks do not help with `MKFS`: it can still take one copy for the other (section 4).

**Does setting the clock help? Only partly. It is not complete protection.** What counts is the clock at the moment MyDOS/80 *writes a change* to each copy, for example when it saves a file. The clock at the moment you *exchange* the disks does not matter.
- Written at different times by the clock: the marks differ, and MyDOS/80 can tell the copies apart. It keeps the time in steps of 2 seconds. Copies that differ once stayed different after a later equal change without the clock (*tested*).
- Written with the clock not set, or showing the same time: the marks stay equal. Setting the clock afterwards does not change that.

Even when MyDOS/80 can tell two disks apart while a program waits, an exchange while a command is writing can do damage, and the weak check made then may accept about 1 in 256 unrelated disk identities (section 4).

*Tested on the released RC7 disks, with a program that has a file open:*

| The clock when the two copies were changed | Result of the exchange |
|---|---|
| `DATE` and `TIME` set, changes at really different times (Model III and 4P) | refused; nothing written |
| Set for the change to one copy, not for the other | refused; nothing written |
| Not set (Model III and 4P) | file damaged, no message |
| Only `DATE` typed, the same date | file damaged, no message |
| The same date and time typed again after each start, and the change made equally soon after (within the same 2 seconds; Model III and 4P) | file damaged, no message |
| Set only afterwards, when the copies had already been changed | file damaged, no message |

MyDOS/80 does not know the time after the computer has been switched off: type `DATE` and `TIME` again each time, with the real time. After a RESET the clock can be kept (it says so at the start) and is then a little slow. **Treat the clock as an addition to the steps above, not as a replacement.**

## 9. Rarely, a write command can run the wrong code (RC5, RC6, RC7)

**What happens.** To write faster, MyDOS/80 keeps its disk-writing code in memory between commands and checks it with a short checksum before using it again. Commands such as `DIR`, `TYPE` and `HELP` use the same memory. In a rare case what they leave there has the same checksum, and the next command that writes runs it instead, with writing to the disk on.

**When.** A command that writes, then something else that uses the same memory, such as `DIR`, `TYPE` or `HELP`, then another command that writes, with no program run in between. From the program code, the idle screen saver uses that memory too, so a long pause between two write commands may be enough; this was not shown.

The chance that other contents of that memory happen to have the same checksum is estimated at 1 in 65,536; this is a calculation, not a measurement. It is not a fresh chance each time you type the same commands: what is in that memory decides it (names and text from the disk, and what earlier commands left there), so a sequence that fails can fail again while that stays the same.

*Shown, in simulation,* with `DEL`, `DIR`, `DEL` and file names chosen to cause the fault (and, on RC7, `TYPE` of a chosen one-line file):

| Disk tried | What happened |
|---|---|
| RC5, Model III, one-sided | no restart and no message: the prompt returned, and the file was still there |
| RC6 and RC7, Model III, one-sided | the computer restarted |
| RC7, native 4P | stray characters on the screen, then the prompt; the file was not deleted |

In none of these runs did the wrong code change a disk sector. That does not show that it can never damage a disk. The code is also on the other system disks of RC5, RC6 and RC7, which were not run. RC3 and RC4 do not have it. Not tried on a real computer.

**What to do.** From the program code, running a program that ends normally and returns you to the prompt, between two commands that write, makes MyDOS/80 load its writing code afresh. This was not tested with the released disks, does not cover a program that fails to load, and is not a guarantee; we know of no other way. Keep a backup. Suspect this fault if, during a command that writes, the computer restarts or shows stray characters, or if the command returns without having done its work (check with `DIR`). Then **write-protect the affected disk first**. Then check it: a MyDOS/80 (MNFS) disk with `FSCK` (without `-R`), a disk in another format with that format's own disk-checking utility. Compare the files that matter with your backup before you remove the protection or write to it again.

## 10. Model 4P: the first program after a start can fail (RC6, RC7)

**In short.** We have not found that this loses files. It can stop the computer, and it can happen again after every RESET.

**Who is affected.** Only a Model 4P started from its own system disk (`MyDOS80-System-4P-Native.dmk`), with a Model III ROM image file that you copied there yourself **and** `ROM AUTO ON`. As shipped, `ROM AUTO` is OFF. The Model III system disks are not affected. RC5 and earlier are not affected (by reading the source).

**What happens.** The start-up load of the ROM image overwrites a part of MyDOS/80 that stays marked as present. If the first thing you do is run a program, by its name or with `RUN`, the computer runs bytes of the ROM image instead.

*Shown, the published RC7 4P disk with TRSDOS 6.2.1's ROM image, in simulation:* `HELLO` typed first did not run, and the computer did not come back to the prompt. The same happened when BREAK was pressed during the load, and with an image MyDOS/80 does not recognize. With LS-DOS 6.3.1's image there was an error message and no program.

*Shown, the published RC6 4P disk, in simulation:* affected only if the image was not switched in: you pressed BREAK during the load, or the image was not recognized or not supported. The computer then ran away, or the program did not start.

*Seen on a real Model 4P, with a later, unreleased build:* a program typed first gave `Error 8F`, and in one case the keyboard then stayed dead until RESET. After `DIR` the same program ran. In simulation, RC7 behaves worse than that build did.

**Disks.** None of the simulation runs wrote to a disk. Writing is off at every start, and the command that turns it on also avoids the fault. In RC7 the computer can go on running bytes that are not a program, so we cannot say what they do with every ROM image. If it happens, press RESET.

**What to do.**
- After every start and every RESET, type `DIR` before you run any program. At `-- More --`, press BREAK. *Tested, published RC7 4P disk, in simulation:* after `DIR` (BREAK or ENTER at `More`), and also after `TYPE`, `CLS`, `HELP` or `DATE`, a program ran, and ran again. An empty line is not enough (in simulation, on the later build).
- Or turn `ROM AUTO OFF`, and type `ROM LOAD` when you need the ROM. The setting is saved on the system disk, so the disk must be writable and `WRITES ON` for that change. *Tested, published RC7 4P disk, in simulation:* with `ROM AUTO OFF` a program typed first ran, and so did one after a typed `ROM LOAD`.

*On a real computer:* with that later build, `DIR` first let the program run. Neither step above has been tried on a real computer with RC7.

0.10 RC8 corrects this.

---

Please report what you see: [how to report](../REPORTING.md).

MyDOS/80 is designed and developed by Jim McCusker using AI-assisted software development tools. Evaluation software; see [NOTICE.md](../NOTICE.md).

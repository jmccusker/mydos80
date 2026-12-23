# MyDOS/80 0.10 evaluation releases RC3 to RC7: known ways to lose files, and how to avoid them

**Data-integrity advisory, December 23, 2026.** 0.10 RC7 is the only release still offered for download. RC3 to RC6 are no longer offered, but everything said about them applies if you have them or disks they wrote.

**For:** everyone testing MyDOS/80 0.10. RC3 to RC7 are **evaluation releases**: they are for testing, and not meant for the only copy of anything. RC7 is the current one. Corrections are being prepared for the next.

**How we know.** We found these faults by review, and confirmed each one by running the released system disks in a simulated TRS-80, unless a section says otherwise.
**None of the losses has been reproduced on a real computer.** We do not know how likely any of them is there. RC1 and RC2 were not tested.

## What the evidence is

| Level | What it means here | What rests on it |
|---|---|---|
| Host simulation | A program on a PC executes the Z80 code and models the machine and its floppy controller. The released disks were used. | Everything in this advisory marked *tested* or *shown*, unless it says otherwise. |
| Emulator | An independent TRS-80 emulator. | One result: the disk write in section 7, with prepared memory and one instruction changed. |
| Physical hardware | A real TRS-80. | No fault or loss described here has been reproduced on one, and the precautions were not tried on one for these faults. Two related observations from earlier tests on one Model 4P: a write-protect tab made the drive refuse a write (one test), and an earlier build's clock survived a RESET (section 6). |

**What this text does not promise.** The steps below lower the risk of losing files. They do not bring lost files back. Files that are already missing, cut short or replaced may be gone for good; we know of no general way to recover them. If that has happened, write-protect the disk and stop using it for anything new.

**Which disks.** Sections 1 to 5 concern disks in MyDOS/80's own format (MNFS). Section 7 can affect any disk in drive :0.

## What to do now

1. **Keep a second copy** of every file you care about, on another disk.
2. **Write-protect every disk that need not change**, above all the MyDOS/80 system disk. The `WRITES OFF` setting is not a substitute (sections 6 and 7).
3. **If writing to a disk was interrupted or ended with a drive error, copy the files you can still read to another disk** before you write to it again (section 1).
4. **Check a copy before you delete the original** ("How to check a copy", below). `COPY` ending without a message, `FSCK` saying `Result: clean` and the right size in `DIR` do not prove that the contents are right.
5. **Do not run `FSCK -R`.** `FSCK` without `-R` is safe: it does not write (section 2).
6. **Use plain names**: at most 8 letters and digits, starting with a letter, and an extension of at most 3 letters or digits, for example `CHAP01.TXT`. This protects you only where *every* name already in that directory is plain too, and where you type the directories in the path exactly as `DIR` lists them (section 3).
7. **Change disks only at the prompt, or when MyDOS/80 asks for a disk** (section 4).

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
| 4. Disk changed during a write | yes | yes | yes | yes | yes | not tested |
| 5. One drive: the command runs on the system disk | no | no | no | yes | yes | not tested |
| 6. Writing comes back on after `WRITES OFF` | no | no | no | yes | yes | yes |
| 7. Start-up fault | not seen in the source; not run | same | same | same | yes; a disk write only with specially prepared memory | start-up goes on; no write found |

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

**What to do.**
- Do not run `FSCK -R`. Use `FSCK` without `-R` to look at a disk. *Tested, RC3 to RC7: with the same failed reads, plain `FSCK` wrote nothing.*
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

**When.** A disk changed, or another image selected on a floppy emulator, before the prompt is back. In the simulation the exchange took no time. Whether a real drive or floppy emulator lets a write through during a change was not tested.

**What to do.** Change disks or images only when the prompt is back, or when MyDOS/80 asks for a disk. *Tested, RC3 to RC7: after a change at the prompt, the next commands worked correctly on the new disk.* Write-protect the disks you only read.

## 5. One drive: press the key only when your own disk is in (RC6, RC7)

**What happens.** With one drive, MyDOS/80 asks `Put your disk back in :0, then press a key`. If the MyDOS/80 disk is still in the drive when you press the key, the command runs on that disk without a word: `DEL ONE.TXT` deletes `ONE.TXT` there, if it has one.

**What to do.** Look at the drive before you press the key; BREAK stops. *Tested: with the right disk in, the command worked on the right disk.* Write-protect the system disk: *tested in RC6 and RC7 with another command that writes: refused.*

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

---

Please report what you see: [how to report](../REPORTING.md).

MyDOS/80 is designed and developed by Jim McCusker using AI-assisted software development tools. Evaluation software; see [NOTICE.md](../NOTICE.md).

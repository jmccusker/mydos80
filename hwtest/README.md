# MyDOS/80 HWLINK Tester (Linux; TRS-80 Model III, Model 4, Model 4P)

The HWLINK Tester is a Linux program that checks a real **TRS-80 Model
III, Model 4 or Model 4P** over a serial cable and writes one plain-text
report you can send back, with its own findings: what looks wrong or
unusual, and why. It is MyDOS/80's way of collecting real-hardware
evidence from TRS-80 owners. Designed and developed by Jim McCusker.

| Release | Machines | Download | SHA-256 |
|---|---|---|---|
| **0.4.0-E04** (current: **start here**) | Model 4P; Model III; Model 4 in Model III mode | [hwtest-v0.4.0-e04](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.4.0-e04): `mydos80-hwtest-0.4.0-E04.tar.gz` | `b1fcd940c7217768830aecd2e2ae3ec6a18793756eb95f832fc61bf3d9569b56` |
| 0.3.0-E03 (still available, unchanged) | Model 4P; Model III; Model 4 in Model III mode | [hwtest-v0.3.0-e03](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.3.0-e03): `mydos80-hwtest-0.3.0-E03.tar.gz` | `5981dc675ba9af5869c27f1f7e2fb9d857eb1f910cdbf74594c019a49c733e8a` |
| 0.2.0-E02 (still available, unchanged) | Model 4P | [hwtest-v0.2.0-e02](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.2.0-e02): `mydos80-hwtest-0.2.0-E02.tar.gz` | `2e8752e31b06cdcf333e8639b34316c37cc25096e2508ea9c6b94c5c9ca9da16` |
| 0.1.0-E01 (still available, unchanged) | Model 4P | [hwtest-v0.1.0-e01](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.1.0-e01): `mydos80-hwtest-0.1.0-E01.tar.gz` | `8cc92f455d47de644b7f00cadf9c278482cbb2c43a3224d98d3d058224eaf803` |

**New testers: start with E04.** E01, E02 and E03 remain available
unchanged, but they are **not prerequisites**: E04 does everything they
do, with the corrections below. A test series you started with an
earlier release may be finished with that release first (section 14).

This guide is written for E04. What a release added is marked **E04**,
**E03** or **E02**; for a Model 4P, sections 1 to 8a apply to the earlier
releases as well (read their version for `0.4.0-E04`).

**New in E04**, a corrective release of E03 (nothing else changes):

- **Model III and Model 4: hold BREAK while you switch on or reset.**
  Hold BREAK down, keep holding it while you switch on (or press and
  release RESET), and release it when `Cass?` appears (`Cass ?` on a
  Model 4). E03 said to press BREAK at `Diskette?`: that does nothing,
  because the ROM reads BREAK only once, just after a reset (section 8b).
- **Model 4P: unchanged.** The ROM serial loader, entered by holding
  RIGHT SHIFT at RESET, exactly as in E01 to E03 (section 8a).
- **Seek checks say what they verified.** Each seek is *verified*,
  *verified after a retry*, *off-track* (failed: the head landed on
  another cylinder) or *unchecked* (no sector ID could be read). An
  unchecked seek is never counted as passed: the check is then
  INCOMPLETE, with a note (section 8c). On a Model III or Model 4 the
  stepping and seek checks now give PASS, FAIL or INCOMPLETE (E03 showed
  OBSERVED). A seek check run on its own first returns the head to
  track 0.
- In reports of emulator runs, the write-protect reading is marked as
  not reliable; real machines are read as before.

**Native Model 4 mode is still not supported** (section 9), and
**physical-hardware validation is still pending**: no release has yet
run on a real Model III, Model 4 or Model 4P.

> **EXPERIMENTAL. NOT YET VALIDATED ON PHYSICAL HARDWARE.** E04 has passed
> its tests against a *simulated* Model 4P, Model III and Model 4 on
> Ubuntu 22.04, Ubuntu 24.04 and Fedora 45, and its corrected Model III
> start, with a complete session including the floppy controller, has run
> on the trs80gp emulator, but it has not yet run with a real serial
> adapter on a real Model III, Model 4 or Model 4P. The first
> real runs are exactly what it is for. If the tester stops with a
> message, or a test fails, that is a useful result: please report it.

> **READ ONLY.** The tester never writes to, formats or creates a floppy
> disk: the release contains no program that could. It loads small test
> programs into the TRS-80's memory (through the 4P's ROM serial loader,
> or through a short BASIC program you type on a Model III or Model 4).
> Nothing is installed on the TRS-80; RESET or power-off removes them. It
> never uses a hard disk, a FreHD or other storage. On the PC it needs no
> administrator rights, installs nothing system-wide and never runs
> `sudo` itself.

Contents: [1 What you need](#1-what-you-need) ·
[2 Download and verify](#2-download-and-verify) ·
[3 Unpack, and the optional installer](#3-unpack-and-the-optional-installer) ·
[4 Check the computer: preflight](#4-check-the-computer-preflight) ·
[5 The self-test (no hardware)](#5-the-self-test-no-hardware) ·
[6 Serial ports and permissions](#6-serial-ports-and-permissions) ·
[7 Connecting the TRS-80](#7-connecting-the-trs-80) ·
[8 Running the test](#8-running-the-test) ·
[9 Supported and unsupported machines (E03)](#9-supported-and-unsupported-machines-e03) ·
[10 Findings, follow-ups and comparisons](#10-findings-follow-ups-and-comparisons) ·
[11 If the connection is lost](#11-if-the-connection-is-lost) ·
[12 Your report: finding and sending it](#12-your-report-finding-and-sending-it) ·
[13 More commands and options](#13-more-commands-and-options) ·
[14 Moving from an earlier release to E04](#14-moving-from-an-earlier-release-to-e04) ·
[15 Troubleshooting](#15-troubleshooting) ·
[16 Uninstalling](#16-uninstalling) ·
[17 Status, validation and limitations](#17-status-validation-and-limitations)

## 1. What you need

| | |
|---|---|
| Linux | **Fedora** or **Ubuntu** (other distributions may work, untested). Tested: Ubuntu 22.04.5, Ubuntu 24.04, Fedora 45 |
| Python | the system's own `python3`, version **3.10 or later**. Fedora and Ubuntu desktops have it already (Ubuntu 22.04: 3.10; 24.04: 3.12; Fedora 45: 3.15). Check with `python3 -V` |
| Not needed | **no Git, no pip, no virtual environment, no compiler, no assembler**, no other packages. The tester uses only Python's standard library, and every Z80 program is prebuilt in the package |
| Serial | an **RS-232** serial port or USB-to-RS-232 adapter (FTDI, Prolific, CH340 ...). **Not** a "USB-TTL" board or cable with 3.3 V or 5 V logic: that must never be connected to a TRS-80 |
| Cable | a **null-modem** cable (or a straight cable plus a null-modem adapter) to the TRS-80's DB-25 RS-232 port |
| The TRS-80 | one of the machines below. Its floppy drives may stay empty; disks are optional and only read |

| Machine | How the tester starts it | Needs |
|---|---|---|
| **Model 4P** | its ROM serial loader (hold RIGHT SHIFT at RESET), as in E01 to E03 | the 4P's standard boot ROM |
| **Model III** (since E03) | a 14-line BASIC program you type at ROM BASIC, after holding BREAK through RESET | 48 KB of RAM; the RS-232 option board |
| **Model 4 / Gate Array Model 4** (since E03) | the same BASIC program, in the Model 4's **Model III mode** | 64 KB or 128 KB of RAM; the RS-232 port (an option board on the 1983 Model 4, built in on the Gate Array Model 4) |

**Native Model 4 mode is not supported** in E04 (80x24 video, the
128 KB banks, the 4 MHz FAST clock): a Model 4 is tested in its Model III
mode only. Section 9 lists what else is not supported and why.

If `python3` is missing (unusual on a desktop): Fedora `sudo dnf install
python3`, Ubuntu `sudo apt install python3`. The tester's launcher says
so too.

## 2. Download and verify

From the [E04 release page](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.4.0-e04)
download both files into one folder, for example `~/Downloads`:

- `mydos80-hwtest-0.4.0-E04.tar.gz`
- `mydos80-hwtest-0.4.0-E04.tar.gz.sha256`

Or in a terminal:

    cd ~/Downloads
    curl -LO https://github.com/jmccusker/mydos80/releases/download/hwtest-v0.4.0-e04/mydos80-hwtest-0.4.0-E04.tar.gz
    curl -LO https://github.com/jmccusker/mydos80/releases/download/hwtest-v0.4.0-e04/mydos80-hwtest-0.4.0-E04.tar.gz.sha256

Then check it:

    sha256sum -c mydos80-hwtest-0.4.0-E04.tar.gz.sha256

It must print `mydos80-hwtest-0.4.0-E04.tar.gz: OK`. If not, download it
again.

## 3. Unpack, and the optional installer

    tar xzf mydos80-hwtest-0.4.0-E04.tar.gz
    cd mydos80-hwtest-0.4.0-E04
    ./mydos80-hwtest version

`version` prints `MyDOS/80 HWLINK Tester 0.4.0-E04 (packaged)`. The tester
runs from this folder as it is; nothing else is needed.

**Optional:** `./install.sh` copies the folder to
`~/.local/share/mydos80-hwtest/0.4.0-E04/` and creates the command
`~/.local/bin/mydos80-hwtest`, so you can type `mydos80-hwtest` from
anywhere. It asks before doing anything, needs no password and changes
nothing outside your home directory. (If `~/.local/bin` is not yet on
your `PATH`, it says so: log out and in again, or use the full path.) If
you installed an earlier release before, see
[section 14](#14-moving-from-an-earlier-release-to-e04) first.

In the rest of this guide, `./mydos80-hwtest` means "in the unpacked
folder"; after `./install.sh` you can type `mydos80-hwtest` instead.

## 4. Check the computer: preflight

    ./mydos80-hwtest preflight

It checks, and changes nothing: your Linux and Python, every file of the
package against its checksums, that no disk-write program is present, the
results folder (`~/mydos80-hwtest-results/`) and free space, and each
serial port (section 6). Each line starts with `OK` or `!!`. The last line
is either `READY: you can run the test.` or `NOT READY yet: see above.`,
followed, when something needs doing, by what you may need to do (the
tester never does it for you).

Without a serial adapter plugged in, `NOT READY` with `Serial ports: none
found` is expected.

## 5. The self-test (no hardware)

    ./mydos80-hwtest selftest                    # a simulated Model 4P
    ./mydos80-hwtest selftest --machine m3       # E03: a simulated Model III
    ./mydos80-hwtest selftest --machine m4       # E03: a simulated Model 4 (Model III mode)

The self-test runs the **whole** test, exactly as it would run on the
machine, against a simulated TRS-80 built into the tester (through a
Linux pseudo-terminal). No serial port is opened and no hardware is used.
It takes about 2 minutes; the steps scroll past, marked `(automatic)`
where you would normally act. It must end with:

    SELF-TEST PASSED -- MyDOS/80 HWLINK Tester 0.4.0-E04
    Report: /home/YOU/mydos80-hwtest-results/DATE-TIME-selftest/REPORT.txt

`--full` adds a simulated disk with known faults in the simulated drive
:1 (about 8 minutes for the 4P; about 12 for the Model III, whose
double-density reads use the WAIT modules). Its report is a good preview
of a real one: the FINDINGS section shows the faults it found, and the
automatic follow-up's answers. A Model 4 self-test report also says once,
as INFO, that native Model 4 mode was not tested (by design; it is not a
fault).

## 6. Serial ports and permissions

    ./mydos80-hwtest ports

lists every serial port with its driver and, for USB adapters, the make
and model, and whether you may use it. USB adapters appear as
`/dev/ttyUSB0` or `/dev/ttyACM0`, built-in ports as `/dev/ttyS0`; stable
names that do not change when you replug things are listed under
`/dev/serial/by-id/` (shown as "also ...").

To open a serial port your user must normally be in the group that owns
it, `dialout` on Fedora and Ubuntu. If the preflight or `ports` says the
port is not usable for that reason, it shows the command:

    sudo usermod -aG dialout $USER

Run it only if you agree (it needs your password and lets your user use
serial ports), then **log out and log in again** (or restart) and run the
preflight again. The tester never runs it for you.

Two other programs can get in the way; the preflight names them if they
are running:
- **brltty** (on some Ubuntu systems) claims CH340/CH341 USB adapters as
  Braille displays, so the adapter appears and disappears. If you do not
  use a Braille display: `sudo apt remove brltty`.
- **ModemManager** may probe a new port for a few seconds after it
  appears: wait 30 seconds after plugging the adapter in.

## 7. Connecting the TRS-80

- **Power the TRS-80 off** while connecting the cable.
- Use a **null-modem** cable (or a straight cable plus a null-modem
  adapter) between the PC's serial port and the TRS-80's DB-25 RS-232
  port.
- Leave **all floppy drives empty** to start with (on a Model III or
  Model 4 this is required for the BASIC start, section 8b). The tester
  asks later whether you want a disk read.
- Switch the TRS-80 on.

**Model 4P.** Its RS-232 port is a **DB-25 wired as DTE**, like a PC's
port. The 4P's ROM serial loader waits for its CD input (DB-25 pin 8):
the PC's DTR must reach it, which most null-modem cables do.

  | Signal from | PC (DE-9) | 4P (DB-25) |
  |---|---|---|
  | PC transmit | 3 TxD | 3 RD |
  | 4P transmit | 2 RxD | 2 TD |
  | ground | 5 GND | 7 SGND |
  | PC DTR | 4 DTR | **8 CD** (and 6 DSR) |
  | 4P DTR | 1 DCD and 6 DSR | 20 DTR |
  | PC RTS | 7 RTS | 5 CTS |
  | 4P RTS | 8 CTS | 4 RTS |

Optional cable check, which **sends nothing** to the TRS-80:

    ./mydos80-hwtest line-check /dev/ttyUSB0

(your device name). It opens the port with the 4P loader's settings
(19200 baud, 8 data bits, odd parity, 2 stop bits, no flow control),
switches DTR and RTS on, reads the modem lines and listens for 3 seconds.
With the 4P on and a cable that carries its DTR back, `CD` or `DSR` shows
`1`. Not all cables do; the test may still work. (On a Model III or Model
4 the test itself runs at 9600 baud; the tester sets that.)

## 8. Running the test

    ./mydos80-hwtest

opens the menu. **E03:** choose **7 = choose the machine** first (Model
4P, Model III or Model 4; the menu's heading shows the current choice),
then **4 = RUN THE ... TEST**. Or directly:

    ./mydos80-hwtest run --machine 4p      # Model 4P (the default)
    ./mydos80-hwtest run --machine m3      # E03: Model III
    ./mydos80-hwtest run --machine m4      # E03: Model 4 / Gate Array Model 4, Model III mode

In every case you first **choose the port** (the list from section 6, or
type it), read the summary of what the test does, and confirm. Give the
machine a short name (for example `4P-A` or `M3-A`) and optional notes
(its configuration, the cable, anything unusual). Please type no
personal information.

### 8a. Model 4P: the ROM serial loader

Unchanged since E01: hold RIGHT SHIFT at RESET. (The BREAK-held start
of section 8b is for the Model III and Model 4 only.)


1. **First serial-loader operation (the UART probe).** When the tester
   says *ENTER THE 4P SERIAL LOADER*:
   - on the 4P, **hold down RIGHT SHIFT, press and release RESET, and keep
     RIGHT SHIFT held for about 5 seconds**;
   - the 4P should show *Not Ready* or *Ready* (the loader is waiting for
     the PC);
   - press **ENTER** on the PC. The 4P then shows *Found Baud Rate* and
     *Loading*, the probe runs (the 4P's screen does not change), and the
     PC reports the serial chip's status bits.

   If the 4P starts anything else or shows its usual disk prompt, RIGHT
   SHIFT was not seen: try again. If it still does not enter the loader,
   hold **RIGHT SHIFT and BREAK together** while pressing RESET.

2. **Second serial-loader operation (the diagnostics program).** The
   tester asks for the same again: RIGHT SHIFT + RESET, *Ready*/*Not
   Ready*, ENTER. After *Loading*, the 4P shows the tester's dashboard,
   with the version and the machine on its top line (`MYDOS/80 HWTEST
   0.4.0-E04 4P`) and a table of tests that changes as they run. **From
   now on, do not press RESET or BREAK on the 4P** until the end.

Then continue with section 8c.

### 8b. Model III and Model 4: the BASIC start (E03; start corrected in E04)

These machines have no serial loader in ROM. The tester starts them with
a **14-line BASIC program** that you type at ROM BASIC once per session.
It loads a 122-byte receiver, which then takes the diagnostics over the
serial line at 9600 baud.

1. **Get the program** for this release (before or during the test):

       ./mydos80-hwtest basic-loader --machine m3 --out loader.txt

   (or `--machine m4`; the menu's entry 8 shows it too). Print
   `loader.txt` or keep it on screen: the program with that machine's
   steps. The same program, with the steps for both machines, is in the
   package as `docs/BASIC_LOADER.txt` and here:
   [E04/BASIC_LOADER.txt](E04/BASIC_LOADER.txt). Use the program of the
   release you run: its DATA lines are that release's receiver, and the
   checksum in line 20 catches a typing mistake.
2. Start `./mydos80-hwtest run --machine m3` (or `m4`) and follow it.
3. **On the TRS-80 (E04: hold BREAK through the reset):** with **no
   disk in the drives**, **hold BREAK down and keep holding it** while you
   switch on (or press and release RESET). Release BREAK when *Cass?*
   appears (a Model 4, which starts its Model III ROM, shows *Cass ?*).
   At *Cass?* press **ENTER**. At *Memory Size?* type **28671** and
   ENTER.

   Why: the ROM reads BREAK only **once**, just after a reset. BREAK
   pressed later, at *Diskette?*, does nothing (E03's instruction to do
   that was wrong). If *Diskette?* appears, hold BREAK and press RESET
   again.
4. At *READY*, **type the program** exactly, each line ending with
   ENTER.
5. When the tester asks, type **RUN**. The TRS-80's screen stays as it is
   for a few seconds, then the tester's dashboard appears; its top line
   names the version and the machine (`MYDOS/80 HWTEST 0.4.0-E04 M3` or
   `M4`). **From now on, do not press RESET or BREAK** until the end.

*TYPING MISTAKE* after RUN means a DATA line differs: LIST it, correct
it, RUN again. *?SN ERROR* means a mistake in lines 10-30. After a lost
connection, RUN the program again (LIST shows whether it survived);
after a reset, first return to BASIC with BREAK held through the reset
(step 3).

What differs from the 4P: the link runs at 9600 baud; the serial chip's
status bits are the documented ones (there is no probe); the RAM test
leaves 4400h-70FFh (BASIC and the receiver) alone; double-density floppy
data is moved by WAIT states at the 2 MHz clock (the Model III's own
mechanism). This is the first real test of that mechanism: a LOST DATA
read is reported and retried, never hidden. The tester does not identify
the machine: it uses the one you name, and measures the clock and the
memory map.

### 8c. The test (all machines)

1. **System tests** (about 3 minutes): CPU clock, CPU instruction check,
   memory map, video RAM (test patterns on the screen for a few seconds),
   the clock-status port, RAM. **Keyboard:** when asked, press ENTER on
   the PC, then press a few keys on the TRS-80 one at a time (not BREAK)
   during the time the tester gives.

2. **Floppy (read only).** The tester asks what is in each drive. You may
   leave all drives empty, or insert a disk you do not mind being read
   (write-protected if possible: tab over the notch; door closed). For
   each drive it measures selection, READY, index pulses, rotation and
   the motor; only where a disk is seen to turn does it move the head (at
   the slowest step rate), survey what is recorded on both sides at both
   densities, and read every sector it found (only a status per sector
   comes back to the PC; disk contents never do). Each drive: about 1
   minute empty, a few minutes with a disk.

   **Seek accuracy (E04).** With a disk, each seek is checked by reading
   the next sector ID and comparing its cylinder with the target. The
   report counts every class, for example `Seek accuracy: PASS: 80 seeks:
   80 verified (1 after a retry), 0 unchecked, 0 off-track`:

   | | |
   |---|---|
   | verified | the sector ID read after the seek names the target cylinder |
   | verified after a retry | the first ID read was lost or damaged; a second or third read succeeded |
   | off-track (failed) | the ID names another cylinder: the seek check FAILs |
   | unchecked | no ID could be read (a damaged or unformatted track, another density). Never counted as passed: the check is **INCOMPLETE**, with a NOTE; this is not a fault |

3. **Follow-up (automatic).** The tester reads its own results so far and
   runs the read-only checks that settle what is uncertain (section 10).
   Nothing is asked; it usually takes seconds to a few minutes.

4. **The end.** The tester asks whether the dashboard was readable, then
   shows **`TESTING COMPLETE`** and the path of your report; the TRS-80
   shows *TESTING COMPLETE* too. You may now switch it off.

Ctrl-C on the PC stops at any time; everything so far is kept and
reported. A complete test takes about 15-40 minutes.

## 9. Supported and unsupported machines (E03)

    ./mydos80-hwtest machines

lists the supported machines and modes (`4p`, `m3`, `m4`), and what is
not supported and why:

| Not supported in E04 | Why |
|---|---|
| **Native Model 4 mode** | it needs a write to the Model 4's memory-map port (84h), which the tester makes only after the machine is identified; E04 tests a Model 4 in its Model III mode |
| Model I | no RS-232 board at the Model III's ports as standard, and a different memory map |
| Model 4P by the BASIC start | use the 4P's ROM serial loader (section 8a); the BASIC start needs the Model III ROM image, which a 4P loads only from a disk |
| 16 KB Model III or Model 4 | the diagnostics need 48 KB (Model III) or 64 KB (Model 4) |
| no RS-232 port | HWLINK needs it (an option board on the Model III and the 1983 Model 4) |
| a replacement ROM | if the ROM is not the documented one and the BASIC start does not appear, stop and report the screen |
| Model 4D, Student Station, other variants | not covered by the sources yet |

Naming an unsupported configuration (`--machine m4-native`, `m1` or
`4p-basic`) prints its explanation, **tests nothing, opens no port and
exits with status 3**: it is never reported as a hardware failure, and
nothing is wrong with the machine. A Model 4 report likewise says once,
as INFO, that native Model 4 mode was not tested. Some explanations name
the project's internal records (for example `KU-114` or
`docs/HWLINK_MODEL4.md`); those are development notes, not files in the
package. E04's explanation for native Model 4 mode still says "E03 tests
a Model 4 in its Model III mode": the same is true of E04.

## 10. Findings, follow-ups and comparisons

**Findings (E02).** Near the top of `REPORT.txt`, after the summary, the
FINDINGS section is the tester's own reading of the results. Each
finding has a severity:

| | |
|---|---|
| FAULT | something a working machine does not do (a RAM bit that fails, a CPU result that differs, a controller register that does not hold its value) |
| WARNING | unexpected, with more than one possible cause (a drive's speed, retransmissions on the link, an unreadable sector) |
| NOTE | unusual but explainable (a key held down, the 2 MHz clock, an answer you gave that the measurement disagrees with) |
| INFO | a measurement the project is collecting (for example the 4P's serial-loader messages, its UART bits, a drive's rotation and index pulse), or a scope note such as "native Model 4 mode was not tested" (and, **E04**, in reports of emulator runs only, that the emulator's write-protect reading is not reliable) |

Each one gives the measured values and its possible causes; none names a
chip or a board location (a failing RAM bit is reported as a data bit
and an address range). On a healthy machine with empty drives you should
see nothing, or NOTE and INFO lines only (a Model III or Model 4 shows a
NOTE for its 2 MHz clock). **E04:** a seek check with unchecked seeks
gives a NOTE and the check INCOMPLETE, not a FAULT.

**Automatic follow-up (E02).** Where one more read-only measurement would
settle a finding, the tester runs it straight away in the same session:
for example ten reads of a sector that failed, a fresh survey of a track
with missing sector headers, a RAM range tested again with more passes,
the clock measured again. At most two rounds of twelve checks; a check is
never repeated. The answer appears under the finding it followed up
("follow-up result: ..."). `--no-adaptive` turns this off;
`./mydos80-hwtest followup DIR` runs the follow-up checks of an earlier
result in a new session (it asks you to confirm the same disk is in the
drive, and checks it).

**Comparison with the emulator.** After the findings the report compares
your machine with what the trs80gp emulator measured during the
project's emulator tests (its 4P, or, since E03, its Model III), each value
with its reference. Where your real machine differs from the emulator is
exactly the kind of result the project is looking for.
`./mydos80-hwtest compare DIR --reference trs80gp` (4P) or
`--reference trs80gp-m3` (Model III) shows it on its own.

**Fidelity (E03).** `./mydos80-hwtest fidelity A [B ...]` lines up the
same measurements over several results (real machines, the emulator, the
self-test) and the recorded emulator values, and classifies each
difference (SAME, DIFFERS, ONE RUN, NOT MEASURED). With `--markdown
FILE` it writes a report without labels, notes, device names or paths,
which you may share (see the package's
[SHARING_REPORTS.txt](E04/SHARING_REPORTS.txt)).

## 11. If the connection is lost

A loose cable, a RESET pressed by mistake, or a USB adapter that
disconnects does not end the test (since E02; since E03 on every machine).
The tester asks whether to reconnect; then:

1. it tries the TRS-80 as it is (a cable that came loose: the
   diagnostics are still running);
2. if it does not answer, it asks you to start it again: on a 4P, the
   serial loader (RIGHT SHIFT + RESET, as in section 8a); on a Model III
   or Model 4, RUN the BASIC program again (section 8b; if the machine was
   reset, start it again with BREAK held through the reset); it reloads the
   diagnostics;
3. it continues where it stopped. What finished is not run again, and
   before a drive is tested further its disk is identified again (by its
   sector headers and a few sectors' checksums): if the disk is not the
   one tested before, that drive is not tested further and the report
   says so.

At most two reconnections; after that the test ends as LINK LOST, and the
report keeps and analyses everything that ran.

## 12. Your report: finding and sending it

Every test, self-test included, is one folder:

    ~/mydos80-hwtest-results/DATE-TIME-NAME/
        REPORT.txt          the report to send (plain UTF-8 text)
        summary.json, analysis.json, steps.jsonl, transcript.jsonl, ...

At the end the tester prints the full path of `REPORT.txt`. To find it
later:

    ls -t ~/mydos80-hwtest-results/              # newest first
    ls ~/mydos80-hwtest-results/*/REPORT.txt     # every report

In a desktop file manager: your home folder, then
`mydos80-hwtest-results` (it is not hidden), then the folder with the
date, time and your machine's short name. The menu's **show the last
report** prints the newest report on screen.

`REPORT.txt` holds the evidence class (REAL-HARDWARE for a real
machine), the result, the tester version, **the machine and its mode**
(E03), your Linux and Python versions, the serial adapter's driver and
make, each test's outcome (**E04:** the seek classes), the findings, the floppy measurements and any
problems. It ends with a block of letters between `BEGIN MYDOS80-HWTEST
DATA` and `END`: the same measurements in a form the analysis tools read
(plus the disk's sector-header layout and per-sector read states).
Please leave it in. The report holds **no ROM content, no disk content
and no user or computer name**; it does include the short name and notes
you typed. Open it in any text editor before you send it.

**Sending it.** Every result is welcome, and **a failure or an unexpected
result is just as useful as a success**; a test that stopped early still
has a report: send it. Open a
[new issue](https://github.com/jmccusker/mydos80/issues/new/choose) here
and choose **HWLINK tester report**. Attach `REPORT.txt` (drag it into
the text box), and say which machine, Linux, serial adapter and cable you
used and anything you saw or heard. A photo of the TRS-80's final screen
is welcome. Issues are public: the report contains nothing personal, but
check your notes. (Testers working with Jim directly may send it to him
instead.) `./mydos80-hwtest bundle DIR` packs a whole results folder as
`DIR.tar.gz`, only if Jim asks for the detailed records.

## 13. More commands and options

| Command | |
|---|---|
| `./mydos80-hwtest machines` | **E03.** The supported machines and modes, and what is not supported and why (section 9) |
| `./mydos80-hwtest basic-loader --machine m3` (or `m4`) `[--out FILE]` | **E03.** The BASIC program that starts a Model III or Model 4 (section 8b), shown or saved |
| `./mydos80-hwtest run --machine 4p` (or `m3`, `m4`) | **E03.** The machine to test (default `4p`) |
| `./mydos80-hwtest selftest --machine 4p` (or `m3`, `m4`) `[--full]` | **E03.** The self-test for that machine (section 5) |
| `./mydos80-hwtest fidelity A [B ...] [--markdown FILE]` | **E03.** The same measurements over several results and the recorded emulator values; `--markdown`: a shareable report (section 10) |
| `./mydos80-hwtest drives` | **E02.** Which physical drive answers to each drive number (read only): the tester runs each drive for about 3 seconds while you watch the drive lights, then you put any disk into the drive that lit and take it out again; nothing is read from the disk |
| `./mydos80-hwtest analyze DIR` | **E02.** The findings of a result: a results folder, or a `REPORT.txt` on its own (E01's to E03's too; **E04** shows their seek classes, derived from their counts). Several at once: what changed between runs |
| `./mydos80-hwtest followup DIR` | **E02.** A new session running DIR's follow-up checks (section 10) |
| `./mydos80-hwtest compare A B` | what differs between two results (folders, or `REPORT.txt` files), and which findings appear in one only |
| `./mydos80-hwtest compare A --reference R` | one result against recorded values: `trs80gp` (the emulator's 4P), `trs80gp-m3` (**E03**, its Model III), `virtual4p` or `virtual-m3` (**E03**) (the simulator's models) |
| `./mydos80-hwtest report DIR` | rebuild DIR's REPORT.txt (an E01, E02 or E03 folder's too, with findings and, **E04**, the seek classes) |
| `./mydos80-hwtest run --drives 0,1,2,3` | **E02.** The drive numbers to test (0-3; a 4P has two) |
| `./mydos80-hwtest run --cylinders 80` | **E02.** Survey 80 cylinders: **only for drives you know are 80-track** |
| `./mydos80-hwtest run --no-adaptive` | **E02.** No automatic follow-up |
| `--results DIR` (before the command) | another results folder than `~/mydos80-hwtest-results` |

<a id="13-moving-from-e01-to-e02"></a>
<a id="14-moving-from-e01-or-e02-to-e03"></a>

## 14. Moving from an earlier release to E04

(This section also answers the E02 and E03 release pages' links "Moving
from E01 to E02" and "Moving from E01 or E02 to E03": the steps are the
same for every older release.)

**New testers start with E04**; the earlier releases are not needed
first.

**There is no hurry.** If you are part-way through a series of tests with
E01, E02 or E03, finish it with that release first if you like: all
three stay available unchanged, and their results remain fully useful.
For a Model 4P, E04 runs the same test as E03 (only the seek check's
reporting is corrected). Two things to know if you keep using E03:

- **On a Model III or Model 4, use E04's start** (section 8b): hold BREAK
  through the reset. E03's own instruction (BREAK at *Diskette?*) does
  not work; E03's BASIC program itself is fine.
- E03's seek line ("N seeks, 0 off-track") can include seeks that were
  not checked. E04 reads E03 results with the corrected classes:
  `./mydos80-hwtest report DIR` or `analyze DIR` on the E03 folder.

Your results are safe: every release keeps them in
`~/mydos80-hwtest-results/`, and no installer or uninstaller ever touches
that folder. E04 can analyse E01, E02 and E03 results (`./mydos80-hwtest
analyze DIR` or `report DIR` on their folders, or `analyze` on their
`REPORT.txt`).

- **If you ran an earlier release from its unpacked folder:** just unpack
  E04 next to it (sections 2 and 3). The folders are independent; delete
  the old one when you no longer need it.
- **If you installed an earlier release with `./install.sh`:** first
  remove that installation (your results are kept), then install E04:

      ~/.local/share/mydos80-hwtest/0.3.0-E03/uninstall.sh     # or 0.2.0-E02, 0.1.0-E01
      cd ~/Downloads/mydos80-hwtest-0.4.0-E04
      ./install.sh

  (Installing E04 over an older installation also works: the
  `mydos80-hwtest` command then starts E04. But do not run the older
  release's uninstaller after that: it removes the command link whichever
  release it points to. If you want to remove the old release then,
  delete `~/.local/share/mydos80-hwtest/0.3.0-E03` (or `0.2.0-E02`,
  `0.1.0-E01`) by hand.)

`mydos80-hwtest version` tells you which release the command starts.

## 15. Troubleshooting

| What you see | What to do |
|---|---|
| `python3 is not installed` / `needs Python 3.10 or later` | install your distribution's `python3` (section 1) |
| `Package files: ... checksum differs`, or *The tester's files are damaged* | download the release again (section 2) and unpack it into a new folder |
| `Serial ports: none found` | plug the adapter in, wait 5 seconds, run `./mydos80-hwtest ports`; if it appears and disappears, see brltty (section 6) |
| a port `NOT USABLE` ... group `dialout` | section 6: join the group, then log out and in |
| *you are in the group ... but not in this login session yet* | log out and log in again |
| *in use by ...* | close that program (a terminal program, ModemManager) |
| *Not supported in this release (nothing was tested, nothing is wrong with the machine)* | you named an unsupported configuration (section 9); use `--machine 4p`, `m3` or `m4` |
| **4P:** *Not Ready* and stays | the PC's DTR is not reaching the 4P's pin 8: check the cable (section 7); `line-check` shows the lines |
| **4P:** `no answer to 55h in 30 s` | the 4P was not in the serial loader: RIGHT SHIFT + RESET again (or RIGHT SHIFT + BREAK + RESET), then ENTER |
| **4P:** it boots something or shows a disk prompt | RIGHT SHIFT not held in time, or a disk in drive :0: empty the drives, try again |
| **4P:** `the UART profile cannot configure the stub` | your 4P's serial chip behaves differently from what the release supports: stop and send the report (it says what was measured) |
| **Model III / 4:** *Diskette?* | BREAK pressed now does nothing (the ROM reads it only once, just after a reset). Hold BREAK, press and release RESET, release BREAK at *Cass?* (*Cass ?* on a Model 4); no disk in the drives |
| `Seek accuracy: INCOMPLETE` (E04) | some seeks could not be checked (no sector ID could be read: a damaged or unformatted track, another density); not a fault. The NOTE in the findings says how many |
| **Model III / 4:** *TYPING MISTAKE* | a DATA line differs from the printed program: LIST it, correct it, RUN again; use this release's program |
| **Model III / 4:** *?SN ERROR* | a mistake in lines 10-30 |
| **Model III / 4:** RUN, then nothing on the PC | check the cable; the program sends "R" about twice a second and the tester waits up to two minutes |
| **Model III / 4:** *OM ERROR* or a crash at RUN | less than 48 KB (Model III) or 64 KB (Model 4), or Memory Size was not 28671 |
| *Error* on the TRS-80 | the tester retries up to three times by itself |
| *The connection to the ... was lost* | answer yes to reconnect and follow the screen (section 11) |
| *the disk is not the one tested before* | a disk was changed while the connection was down: that drive's remaining tests were skipped; its earlier results stand |
| a drive: *READY but no index pulse* | reported as ambiguous (no disk, door open, or a drive that always reports READY); nothing more is done with that drive |
| the keyboard test saw no key | press keys during the time the tester gives (it says how long) |
| the command `mydos80-hwtest` starts the wrong release, or is gone | section 14; `./install.sh` in the E04 folder (after its `uninstall.sh` if it says the copy exists) |
| `SELF-TEST FAILED` | send the self-test's `REPORT.txt` |

The package's `docs/TROUBLESHOOTING.txt` and `docs/USER_MANUAL.txt` (also
here: [E04 troubleshooting](E04/TROUBLESHOOTING.txt),
[E04 manual](E04/USER_MANUAL.txt), [E03](E03/USER_MANUAL.txt), [E02](E02/USER_MANUAL.txt),
[E01](E01/USER_MANUAL.txt)) have more.

**Stop at once** (Ctrl-C, then switch the TRS-80 off) and report if there
is smoke, a smell of burning or unusual heat; if a drive's motor runs or
its head loads for more than a few seconds while the drives are empty;
or if the laptop asks to install a driver or shows a dialog you do not
expect.

## 16. Uninstalling

If you used `./install.sh`:

    ~/.local/share/mydos80-hwtest/0.4.0-E04/uninstall.sh

It asks first, then removes the installed copy and the
`~/.local/bin/mydos80-hwtest` command. If you did not install, simply
delete the unpacked `mydos80-hwtest-0.4.0-E04` folder. Either way **your
results in `~/mydos80-hwtest-results/` are kept**; delete that folder
yourself if you no longer want them.

## 17. Status, validation and limitations

- **Experimental; not validated on physical hardware** (above). Evidence
  so far: simulator (all three machines) and the trs80gp emulator. None
  is real-hardware evidence; physical-hardware validation is pending.
- **Validated for E04** (the exact release tarball, extracted fresh and
  run as an ordinary user): Ubuntu 24.04.5 (Python 3.12), Ubuntu 22.04.5
  (Python 3.10) and Fedora 45 (Python 3.15), 53 cases on each of the
  last two with identical results: everything validated for E01 to E03
  (start-up, preflight, port discovery, the machine list and the
  unsupported-machine explanations, the menu's machine choice, the BASIC
  program, the self-tests for all three machines including the full
  Model III self-test with the WAIT modules, reports, the findings and
  follow-up, the shareable fidelity export, installation and removal,
  the error cases, the absence of any write program) with E03's results,
  plus E04's four: the BREAK-held start text (and no document still
  saying "press BREAK at Diskette?"), the seek line naming every class,
  the stepping and seek verdicts PASS, and the release notes. The
  development tree's 545 automated HWLINK tests pass at the same source.
- **Emulator (trs80gp):** the corrected start (BREAK held through a
  reset) reaches *Cass?* on the Model III, Model 4 and Gate Array Model 4
  ROMs with the floppy controller present; a complete Model III session
  with the controller ran: the typed start, the system tests, a disk's
  survey, its sector reads by the WAIT modules (equal to the disk image)
  and the seek checks (80 of 80 verified). The Model 4 and Gate Array
  Model 4 typed start ran without the controller (E03). The emulator's
  write-protect reading can show another drive's state; reports of
  emulator runs say so.
- **Not yet tested:** a real serial adapter; a real Model III, Model 4
  or Model 4P; the BASIC start on a real machine (only one Model III ROM
  revision and two Model 4 ROMs were read for the start instruction);
  WAIT-state floppy transfers on real hardware; write protect on a real
  controller. The test itself, `line-check`, `drives` and the serial
  driver details can only be exercised with real hardware.
- **Limitations:** native Model 4 mode is not tested (section 9); on a
  Model III or Model 4 the serial chip's status bits are the documented
  ones (no probe) and the machine is the one you name; with WAIT
  transfers a first byte arriving just after a wait times out can be lost
  (a few percent of sector-ID reads in the simulator's model, about 1 %
  on the emulator): the read is retried and the report counts it; write
  protect is read when a drive is selected, and whether a real
  controller always shows the selected drive's state at once is still to
  be confirmed; the 4P's UART probe stops the test if its serial chip
  behaves in a way the release does not support; the keyboard test sees
  only the keys you press in its window.
- What is in each package, how it was built and validated, and every
  file's checksum: [E04/PACKAGE.md](E04/PACKAGE.md), [E03/PACKAGE.md](E03/PACKAGE.md),
  [E02/PACKAGE.md](E02/PACKAGE.md), [E01/PACKAGE.md](E01/PACKAGE.md). The
  packages' own documents: E04
  [Getting started](E04/GETTING_STARTED.txt),
  [User manual](E04/USER_MANUAL.txt),
  [BASIC start](E04/BASIC_LOADER.txt),
  [Troubleshooting](E04/TROUBLESHOOTING.txt),
  [Sharing reports](E04/SHARING_REPORTS.txt),
  [Tester guide](E04/TESTER_GUIDE.txt),
  [Release notes](E04/RELEASE_NOTES.txt); E03
  [Getting started](E03/GETTING_STARTED.txt),
  [User manual](E03/USER_MANUAL.txt),
  [BASIC start](E03/BASIC_LOADER.txt),
  [Troubleshooting](E03/TROUBLESHOOTING.txt),
  [Sharing reports](E03/SHARING_REPORTS.txt),
  [Tester guide](E03/TESTER_GUIDE.txt),
  [Release notes](E03/RELEASE_NOTES.txt); E02
  [Getting started](E02/GETTING_STARTED.txt),
  [User manual](E02/USER_MANUAL.txt),
  [Tester guide](E02/TESTER_GUIDE.txt),
  [Release notes](E02/RELEASE_NOTES.txt); E01
  [Getting started](E01/GETTING_STARTED.txt),
  [User manual](E01/USER_MANUAL.txt),
  [Tester guide](E01/TESTER_GUIDE.txt),
  [Release notes](E01/RELEASE_NOTES.txt).

The tester is covered by the MyDOS/80 evaluation licence,
[NOTICE.md](../NOTICE.md) (also in the package): personal, non-commercial
evaluation, education and testing; please link to the release page rather
than redistributing it. Designed and developed by Jim McCusker using
AI-assisted software development tools. Copyright © 2026 Jim McCusker. All
rights reserved. Provided "as is", without warranty of any kind, to the
extent permitted by applicable law.

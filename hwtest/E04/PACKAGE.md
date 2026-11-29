# HWLINK Tester 0.4.0-E04: the package

| | |
|---|---|
| Release | [hwtest-v0.4.0-e04](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.4.0-e04) (pre-release, experimental) |
| Asset | `mydos80-hwtest-0.4.0-E04.tar.gz`, 269,039 bytes |
| SHA-256 | `b1fcd940c7217768830aecd2e2ae3ec6a18793756eb95f832fc61bf3d9569b56` (also `mydos80-hwtest-0.4.0-E04.tar.gz.sha256`) |
| Version | 0.4.0-E04: shown by `mydos80-hwtest version`, on the TRS-80's dashboard (with the machine: `MYDOS/80 HWTEST 0.4.0-E04 M3`) and in every report |
| Built from | MyDOS/80 development repository commit `75c9dab08460af4a7a158524a3549e855af96913` (recorded in the package's `VERSION` file); release candidate RC1 |
| Machines | Model 4P (ROM serial loader, RIGHT SHIFT at RESET); Model III (typed BASIC start, BREAK held through RESET); Model 4 and Gate Array Model 4 in Model III mode (the same). Native Model 4 mode is **not** supported |
| What changed | a corrective release of E03: the Model III / Model 4 start instruction, the seek checks and their reporting ([release notes](RELEASE_NOTES.txt)) |
| Previous | E03 (0.3.0-E03), E02 (0.2.0-E02) and E01 (0.1.0-E01): unchanged and still available, not needed first: [E03/PACKAGE.md](../E03/PACKAGE.md), [E02/PACKAGE.md](../E02/PACKAGE.md), [E01/PACKAGE.md](../E01/PACKAGE.md) |

## What is in it

The same files as E03 (the same file list). Changed against E03: the two
seek modules (FDCSEEK and FDCSEEKW, six images, module version 2), the
tester's seek classes, verdicts and reports (`lib/hwlink/diag/floppy.py`,
`server.py`, `fdcplan.py`, `lib/hwlink/tester/report.py`, `analyze.py`,
`machines.py`, `virtual4p.py`, the simulator `lib/hwlink/fdcsim.py`), the
start texts and the documents, and the version strings. The BASIC
program and its 122-byte receiver (`data/m3boot.bin`) are byte-identical
to E03's; the other 36 module images are byte-identical to E03's.

| Path | |
|---|---|
| `mydos80-hwtest` | the launcher (POSIX sh): finds `python3` 3.10+, runs the tester isolated from your Python settings (`-I`), writes no `.pyc` files |
| `install.sh`, `uninstall.sh` | optional per-user installation into `~/.local` (asks first; no `sudo`) |
| `lib/` | the tester: Python 3, standard library only (41 files, readable source) |
| `data/` | the prebuilt Z80 programs, each checked against `data/catalog.json` before use: the 4P UART probe, the Model III/4 BASIC receiver (`m3boot.bin`, 122 bytes), the diagnostics stub (the default build and 19 variants for other serial status bits) and the diagnostic modules (42 files: 14 modules for each of 3 memory slots) |
| `docs/` | [Getting started](GETTING_STARTED.txt), [User manual](USER_MANUAL.txt), [BASIC start](BASIC_LOADER.txt), [Troubleshooting](TROUBLESHOOTING.txt), [Sharing reports](SHARING_REPORTS.txt), [Tester guide](TESTER_GUIDE.txt), [Release notes](RELEASE_NOTES.txt) (copies here, byte-identical) |
| `README.txt`, `NOTICE.md`, `VERSION`, `SHA256SUMS` | the getting-started text, the evaluation licence, the version and source commit, every file's checksum |

The diagnostic modules, all **read only** (E03's set). The capabilities
are the ones each module's header declares; the PC checks them before
every upload:

| Module | Checks | Declared capabilities |
|---|---|---|
| SYSINFO | the memory page map (write-and-restore of single bytes), the CPU clock | mem-read, probe, timing |
| CPUKAT | ALU, rotate and shift results and their documented flags against a reference | mem-read |
| RAMTEST | free RAM (March C-) | mem-read, mem-write (RAM only) |
| VRAM | video RAM (saved, tested, restored) | mem-read, vram |
| KEYS | the keyboard matrix (keys you press) | kbd, mem-read, timing |
| RTC | the clock-status port E0h | io-status, mem-read |
| FDCID | the floppy controller's registers | fdc-read, mem-read |
| FDCDRV | a drive's selection, READY, index pulses, rotation, motor | fdc-read, mem-read, timing |
| FDCSEEK | head stepping and track 0; seek accuracy by READ ADDRESS. **E04 (version 2):** each seek verified, verified after a retry (a lost or damaged ID read up to three times), off-track or unchecked; RESTORE before a seek-only run | fdc-read, mem-read |
| FDCSCAN | what is recorded on each track (READ ADDRESS) | fdc-read, mem-read |
| FDCREAD | sector reads: a status and a CRC per sector come back, never the data | fdc-read, mem-read |
| FDCSEEKW | FDCSEEK with WAIT-state transfers (Model III, Model 4); **E04:** version 2 as FDCSEEK | fdc-read, fdc-wait, mem-read |
| FDCSCANW | FDCSCAN with WAIT-state transfers; a LOST DATA read is retried and counted | fdc-read, fdc-wait, mem-read |
| FDCREADW | FDCREAD with WAIT-state transfers; LOST DATA is reported, never hidden | fdc-read, fdc-wait, mem-read |

**No disk-write capability.** No write, format or image-creation module
is in the package (none of the development system's FDCFMT, FDCWRITE,
FDCPUT, FDCPUTW or FDCTRK), nor the development image writer; no module
declares the floppy-write capability, and every image passes the
read-only static check; the PC checks every module before upload; the
tester's session never authorizes a write drive. No ROM content is in
the package or read by it, and no Z80 source.

## How it was built and validated

Built on Ubuntu 24.04.5 with Python 3.12.3 and SjASMPlus 1.24.0 by the
development repository's `tools/make_hwtest_package.py`, which assembles
the Z80 programs, checks every module and its declared capabilities
against the release's read-only set, copies the tester's source and
checks that every import inside it resolves there, checks every Python
file for Python 3.10 compatibility, checks the licence and attribution
texts, runs the publication privacy scan over every file, and writes the
tarball reproducibly (a second build from the same commit gave the same
bytes).

Validation of this exact tarball (evidence: simulator only; no serial
adapter and no real TRS-80):

| Where | What |
|---|---|
| Ubuntu 24.04.5 (Python 3.12.3) | extracted fresh, run with an empty environment: version, preflight, the self-tests for the Model 4P, the Model III and the Model 4, `basic-loader` (equal to the packaged `docs/BASIC_LOADER.txt`), the full self-tests for the 4P and the Model III (seek accuracy `PASS: 80 seeks: 80 verified (0 after a retry), 0 unchecked, 0 off-track`, stepping PASS), `fidelity --markdown`: all PASSED; the reports name the three machines and hold no path; the folder unchanged afterwards |
| Ubuntu 22.04.5 (Python 3.10.12) and Fedora 45 (Python 3.15.2) | minimal environments from the same official images as E01 to E03 (downloaded again and verified against the publishers' checksum files), plus `python3` only, run as an ordinary user: 53 cases each, identical. The 49 cases of E01 to E03 with E03's results, and E04's 4: the start text "Hold BREAK down" in `basic-loader` for the Model III and Model 4 and in `docs/BASIC_LOADER.txt`, and no document still saying "At 'Diskette?' press BREAK"; seek accuracy PASS naming every class, stepping PASS, no "OBSERVED"; both WAIT seek verdicts PASS; the release notes' NEW IN E04. A missing Python gives the install hint (exit status 2); nothing changed outside the tester's home |
| the development tree | the HWLINK regression, 545 automated tests PASS at the same source, including the seek classes over the simulator, E01 to E03 results and the recorded emulator runs |
| emulator (development tree, not this tarball) | on the trs80gp emulator: the corrected start (BREAK held through a reset) reaches *Cass?* on the Model III, Model 4 and Gate Array Model 4 ROMs with the floppy controller present; a complete Model III session with the controller (the typed start, the system tests, a disk's survey, 691 WAIT sector reads equal to the disk image, FDCSEEKW 80 of 80 verified) (EMULATOR evidence). The emulator's write-protect reading can show another drive's state: an emulator fidelity finding, marked as INFO in reports of emulator runs |
| the public download | byte-identical to the tested tarball |

Not yet exercised: a real serial adapter; a real Model III, Model 4 or
Model 4P; the start on other Model III ROM revisions; WAIT-state floppy
transfers and write protect on real hardware.

## Source

The tester's application source is the readable Python in `lib/`. The Z80
sources of the probe, receiver, stub and modules, and the build system,
are part of the MyDOS/80 development repository, which is not public; the
release records their commit, and the binaries' checksums let any later
build be compared. Some tester messages name internal records (for
example `KU-114` or `docs/HWLINK_MODEL4.md`): these are the development
repository's notes, not files in the package.

## The package's file checksums

The package's own `SHA256SUMS` (check it after unpacking with
`sha256sum -c SHA256SUMS`; the preflight does the same):

```
5ec9f4aeeb2020f66a8288963c406b0b81aa19b04a09f46e2e22a35d68223c3f  NOTICE.md
0a6415b05687b27661c0a0d544279317d088a7a738787b05f5e4f266c4a90939  README.txt
e2b600f6abd9d1bdf7a740e0608f2b191e1629362fc045238d7f92839c5c01e4  VERSION
81854cde1da34e106147c2544791505ce02eaa6548276e5b7dbdef32d79c5fd2  data/catalog.json
fbb0daed3ee76ae44b318fcbe7106b400fb2bbad9bc458b1821d3c0be8bc0486  data/m3boot.bin
d5464a55ed2ea62e1fba393a5ba2e3b326f624e896ec9289acaecc98f08ac078  data/modules/cpukat-8000.bin
c44d8b2a3aa25f5f2327739f13d7a9b8466401f56ec6d9e65cc358703c11e7c2  data/modules/cpukat-A000.bin
822cc4e18e6cd843c006bf79d62ec64df9c28cad73f700d28aaa8b05fb73be33  data/modules/cpukat-C000.bin
d080793ed6059e3f1fa909ffb58dcff7bccedec60f5bfcb3d17b80298b5e54e7  data/modules/fdcdrv-8000.bin
1ca820e7cfcc3914415642d61624b7cb9117fc33bf5a01f93691587ee6b64b3d  data/modules/fdcdrv-A000.bin
6dbff50de14c3dcfaef4d56f3e5bcfd1dc66fd96b8cb866867daed0b1282e6fd  data/modules/fdcdrv-C000.bin
7c03d22421b2883131e87ec5f53596929c12bcc45b4b38550459b3dd93e5f358  data/modules/fdcid-8000.bin
ca1a275237fa6e772ef437f9bfe7cf2484b4389e4f9c8ef39cb59243ebe376a8  data/modules/fdcid-A000.bin
e049f00d24cab77a2d7faadca6e27d03424bd51db45ae6406fb3c38015a09ccf  data/modules/fdcid-C000.bin
9de50d5257f85c2fd870a5ee8a622c12247ac3c505a866710c227fcd8fcf8db7  data/modules/fdcread-8000.bin
9fcbf475273801875bd1b62613cb1f5e8dcccf912e7dcc8f1878a13728ed30cf  data/modules/fdcread-A000.bin
4b9f031cbf9ba52448f225980f749bd000d184b27177d77394113e6adf2174f0  data/modules/fdcread-C000.bin
b72fabfaef42bc7d003c015bdcc1150ea9b8517f0bb3596dbee4467060a3f26f  data/modules/fdcreadw-8000.bin
7928a1ede631690ae9255f15e6fdec3bc8b080260c4f82cd18387f1e7dd8818b  data/modules/fdcreadw-A000.bin
8317854e792e7b36ccf35a310315f9325ac22f9b41a476da89ed82c5be138a1a  data/modules/fdcreadw-C000.bin
cb481e0e3e00a61df1bbeec834653f0e6cbeb2c86d2d894a8e62759d76f24928  data/modules/fdcscan-8000.bin
2ac39f240f390bf7286a814038ff04c7603c4351b1c1801cb17417ee6f34da16  data/modules/fdcscan-A000.bin
2e0b5545e50df65203f8760ad867e27d25b5748747f05b7b9dd84b01939e44d8  data/modules/fdcscan-C000.bin
838de38c026f2429b9ee09f24b54e6e687d9228f6cf0f4e5bf3e2155409334a2  data/modules/fdcscanw-8000.bin
3696a5d783d931bd924ebc96f73960b84f5894a10cc19e691969fb0a858e4824  data/modules/fdcscanw-A000.bin
36a7f70c947b1a51f606dc09532e59873ba2887cb8b6a966754aaea808ae52a2  data/modules/fdcscanw-C000.bin
a2ac3f2c7f0cc24a498875ad9807dc712ec8200aa95e2b4cbed2aee7bb38bbb7  data/modules/fdcseek-8000.bin
9b8e10293c56ca2142e75cc8780f9c96879eeeecdc77d79af09eaefd41498a0d  data/modules/fdcseek-A000.bin
815654689f092e48a0b92af9f36dc64a993fa0504f06263746874c8e88a9de95  data/modules/fdcseek-C000.bin
cd70e32953e596f5a797c5083b5ebdfb64b9706cc3524d5eb252b9b67b439924  data/modules/fdcseekw-8000.bin
3f6c5ccc891fbd942653bc324f31c880be75181a792903b6ea4204654bed137c  data/modules/fdcseekw-A000.bin
ef582f653a6768c1dcc4e972e30852d1e10c849112ef585534b1962261372731  data/modules/fdcseekw-C000.bin
772d1fa474475c3c93bee545e1fdb56783e717de02cc0243c6ee783cd85b7f34  data/modules/keys-8000.bin
532a5c4ea4493763e8254a4a4ff3384e520825670099a9223e606dba4e030ce8  data/modules/keys-A000.bin
12c0ed58c3fe352d834f1cf4485a50ea0781895b76ef981fd46e53d847fb56a8  data/modules/keys-C000.bin
c8672baecfa8c64928c0cd6532dd2515127fbffce1c5cf5be97165b5cfeba5f9  data/modules/ramtest-8000.bin
2b0d5844d0fcc2b67dee5d056984793a95d4b821d6e4da4a6646c3f80e64cdac  data/modules/ramtest-A000.bin
86ec530f83b41ca9dace063183d71737418c47254379959b44117ebb9cade6b6  data/modules/ramtest-C000.bin
6b3fd9a5592f10cd6a88186540bce5cc453f29f573f529bec40a04157a8821a8  data/modules/rtc-8000.bin
5702fbae2d24fac51c4888fad13ff6a9b942c2ef3bc0065c4629c8b48ecb7125  data/modules/rtc-A000.bin
aa246914f68f9755cec2b89177c253ef461cd46ee017e24e5be674dae4429129  data/modules/rtc-C000.bin
c0c01209913d6a0f3fc103b44505bd8c940b9067ce3ec8049b50c464d8415cf8  data/modules/sysinfo-8000.bin
4d116bbf5ce33a3ce00da28847c198087e636dfba33317ad15e4579b1608a616  data/modules/sysinfo-A000.bin
294b19ec8f1beff7329e94b452933f77453a56ec431e956a4694ed5caa6f7745  data/modules/sysinfo-C000.bin
8552f6fad3d2a36974c30bb7c06a65a9c7c0edd238e02da92e7d240266aaaf44  data/modules/vram-8000.bin
333e21a8e0cb641529ac1192a1e89e6fd3807f505eab00a3e33e996b28ce9a8e  data/modules/vram-A000.bin
bd3fdd6b86072e762f318ba74dcbffd2a1dcf0d1965fc0a70bc885837c3d987c  data/modules/vram-C000.bin
f05c9f93e2a0692e5eb5c1659bed1a9612dd3dc05fedb9a119e8dc51aac0c5ed  data/probe2.rom
5fae4fe76cc05083d9ca5d55e9fd426f9db82381c9d2258190b8dbfaa041eb1d  data/stub/stub-dr0-thre1.rom
d29ae61f4ae16e62885c8610d284a37cb16277750e5bbf7751cdde11fdc804e6  data/stub/stub-dr0-thre2.rom
d11e9d97f231af6d46c62a9dd4e1ecd5c34af103e37425e60f8b10700d632716  data/stub/stub-dr0-thre6.rom
b5541eb8532720b72df6ea7b3d4dc99d8a167e0d338aee7da6bd6107046734eb  data/stub/stub-dr0-thre7.rom
0095fe69b61a2bcb96147707bce495ffb6d4dd9847ae434feed1f3ea502c99ec  data/stub/stub-dr1-thre0.rom
a18fbdcdf9b90fadd5765b49292672c29975fd1255687cd489f358160b9a2768  data/stub/stub-dr1-thre2.rom
25cd94c8500ac40925f4fbd22dbd1c20c43b72dac1529d1e4f9113c72d8db8e2  data/stub/stub-dr1-thre6.rom
82e6d9868a3f75e160f7ba48fb531e377f630e61436dce77632ccac1ce242b03  data/stub/stub-dr1-thre7.rom
c74397c5774852d656d7968baa40e5062af10f9086120e3782300c3cbccd7ebc  data/stub/stub-dr2-thre0.rom
389ab1e50d4c2300b778fdee91187787dcd155d205b651982a4e1e5cf7d68e86  data/stub/stub-dr2-thre1.rom
438d05b1249e9c29186c2cb0aa3322b9e0de39cdf140345a9bba5280060b2414  data/stub/stub-dr2-thre6.rom
de06f5b2c762513a16fae3b0108a503341b5be2792cd07ddc3a5d095cb68610f  data/stub/stub-dr2-thre7.rom
57b592085aff1e27a30743f420dd725954a4ea1aaeb4f4682c50232aeae66dfe  data/stub/stub-dr6-thre0.rom
9620c281d02bd464a47f76b1076fbc4bffcd0660540547c21d6bdfbabdfe3584  data/stub/stub-dr6-thre1.rom
e8409197ba9f438922343f04aa2514cacf928d8abac0b6d26fbd6523e88e26a6  data/stub/stub-dr6-thre2.rom
ca5185f75f091a388e4b6817b01d0e8525e8211028958c3932ffa127e602bba7  data/stub/stub-dr6-thre7.rom
33c2e47556ad4269fe2f3e756e5c1a21b9b3d907839e3680ff09031a4cd46a7e  data/stub/stub-dr7-thre0.rom
a3b4f8c9443235e57a840c8c15065bae861e8b180f2d56dbf9de3f4fae568384  data/stub/stub-dr7-thre1.rom
fb605fae6e6a8567739e7a3510b76fe7d182bfeb7b8201b98347624cc8f9c05a  data/stub/stub-dr7-thre2.rom
c69175210e4f7183270e5163584971c9616dbc67af8daaabaef800a2cd907cfd  data/stub/stub-dr7-thre6.rom
4ea80e3603f84d3d58f99699e03c5b8b530fe84ad582f6290472478997ee7234  docs/BASIC_LOADER.txt
0a6415b05687b27661c0a0d544279317d088a7a738787b05f5e4f266c4a90939  docs/GETTING_STARTED.txt
92a0bc487be27236fdf0461385958ad77d74851f9e56b0de592b5c0a79e2a1fc  docs/RELEASE_NOTES.txt
ba75dd279de9bc99c20274d81cd91e19fa146d87b410e34b0a048c742c2ad054  docs/SHARING_REPORTS.txt
ef101fcf08fb64b8db5b828130e16f6566d06567964be1ba36321c53c6da670f  docs/TESTER_GUIDE.txt
e82369f10f0d5d20af3425a5cf12a1fc5e1ef4a1550a9f88d0e5493a91d2bb34  docs/TROUBLESHOOTING.txt
1826ff0c44dfe9029ca6d64f9f6af9eaefe09d06399bffcf513b9cb8a7e144ab  docs/USER_MANUAL.txt
eaf304fe4afe9b99ba92ddbff8216560fd8c3b7454110df084b35a0a7aefa8f6  install.sh
2d91dd40ea292c075bb7c1be7447c7a973d26487fa15a681d6c519f08829d738  lib/cmdfile.py
a43b82687847931284778968e942bce3eb6f8de639f7fceaf3ba7fc2f0e620c7  lib/hwlink/__init__.py
506ae91466f585796ad30083f4a1e84026d46a28c1f514789f507ad3b0623915  lib/hwlink/crc.py
5a9e1d7895566a74533e48525754e12094f1cf05a51b33f831137b9957a0c24c  lib/hwlink/diag/__init__.py
1c9bb7b4089e3d2ceb42c76bade0992fd76e8a7a3e22ff4a9708d43cec1a5703  lib/hwlink/diag/build.py
de8b7f1bade08f0562744dd9855f7c9a85fde3743534f0f6f29d3fa21825d629  lib/hwlink/diag/dashboard.py
6321d61e2a900894ebbcdd43d2c9912b514b21c52f7ecb73a4bf96b7a3316499  lib/hwlink/diag/desc.py
e2fee3598d360fc966450e66cad943af677597a6bf7f70e14471092e4cfe199b  lib/hwlink/diag/fdcplan.py
a55b415b4f47823e6eabcacb00d7b46ad2bbeedaba8ba02307cd86c1586da444  lib/hwlink/diag/floppy.py
cbe1ebce662d8392982aa88d78398e0e0560a88b402225090eb9744c2589bc34  lib/hwlink/diag/modfmt.py
d6f8099dc02ea32e9c3638503316faeb9987864eee9ba740360a0b4f242f872e  lib/hwlink/diag/modules.py
f3c8e5635a1101efd7310d46b0d69edf2ad15ed5de0ae0a6357c28965ba8ee06  lib/hwlink/diag/runner.py
043c2e4d2b61714b9e281d42d114113e12eaf778ea5e242e4190578f62fe585e  lib/hwlink/diag/server.py
263d120713bbe7499810c62771811d37ee16ab98de337251f7a6d80b114fbd5e  lib/hwlink/fdcsim.py
969f2fe896b9e9348f20516ec5e5e74afa35b918b32e05c1e68a88e4cf19fbaa  lib/hwlink/frame.py
0fd5a31073ba646ba13ee822ad6624277a3e488e0509b580ecb02bc92b3210f7  lib/hwlink/hwprofile.py
73077937dd5ae48271bf41227d74698b8b2083d885a2c7e9ba9f7e44208e0d3d  lib/hwlink/link.py
01f785610978da9c5028a23d98adfe372f6c15b0a4d2f59e3e3e315ab0833491  lib/hwlink/m3boot.py
dfb07b1808158d7bd0c8b09124247262713ee6a3526ac7fdc8e1084cdd4214af  lib/hwlink/policy.py
4edd3c79413292d5f8454e68c42649c2e712c592202d99577990afe651d52e08  lib/hwlink/probe.py
352ba229cb876874123a7f8cd415a40bffb19a169c0594bff5932bc94b9705c5  lib/hwlink/rom4p.py
7cdb10dcb7ecfac0fba2391ee5d3290b70106862771fd2cf535ebde61621aca6  lib/hwlink/romboot.py
920a2d89cb341333151185a937fd59fc27f8ff9ab740f168cd3aa626ea2ac621  lib/hwlink/sim.py
c5fc44bc54a79ae8c697f4ce6c56c36d2b3c586055f32a55619fcf2be38d27a3  lib/hwlink/target.py
a30e46542e3ab3e27f65353fb39f70c23819f972f2c2a7c46810e28a15225f8b  lib/hwlink/tester/__init__.py
559c02c250bc753bf8d3087e6fb7bd9beb7cc336ae56c908cfd4c69142ca8d12  lib/hwlink/tester/analyze.py
88380bc2bf8769e24764b8e9ab0ad4d61c3573945d91c731996b949cca7846dc  lib/hwlink/tester/app.py
ef0cd0bdd69de310e05d5767d964a67981d73216a3575f634c5ba41d3f6d12a7  lib/hwlink/tester/bundle.py
e4b310c03f8712f89849e1fea075278730a0684fd6e750fb5771a5c2b1dd4b9c  lib/hwlink/tester/catalog.py
bd30eaa1ec9832b42ae51e2e3d144310768a11a2a1377640c99b1ea8df4b59f1  lib/hwlink/tester/fidelity.py
9c9b960901ce4af750b180e34a15c21424b7dc7b7c5e94b34183662fe724d6ee  lib/hwlink/tester/flow.py
aed91e89c89041f5f9b99a45a0477149ede87a1976eca890e138a8121ac13e33  lib/hwlink/tester/machines.py
a0b177d14944b50ebb72655f23ed3f6dd36457e6373982e163577f481b62d7b3  lib/hwlink/tester/media.py
d42ec827917b3b9d95472c3a7098fa24fcb54b0e7a040ca58dc97c150592ce05  lib/hwlink/tester/report.py
7a0e2b19778da078d8652d5767ff94f7efaa1e12825621038e9c37902aa7cd4f  lib/hwlink/tester/serialport.py
c70fbef198c18bf1e43c86441eda1172c9c86df1a24f84d953708b1a686e6261  lib/hwlink/tester/ui.py
23194d9113ea775929ef0bc7f2127e9820d04058aca20a9529b9687c11ef8d43  lib/hwlink/tester/virtual4p.py
df226315257249c1ffe1b5963f0e065e6841ce22927a49e6f8cf6abdabae07e5  lib/hwlink/transport.py
9937f9349c697e2598c500f8dfa99ce1f5b1ccc04bba91f54091101c0c9f288d  lib/track_profiles.py
9ef094de4add4739cdb2840d856026e731909d2527d0386858f384761f4d5ca2  lib/z80dis.py
31261268216a670a10ffb5a17bc43427f3f63b48ee65aec73dbd753379ff9b35  lib/z80sub.py
a13bd64768a7bc4b23678ce2128c3a2ff8cd2387874b74f604186c9fdc11e025  mydos80-hwtest
f6f39431b6c34737c08a4ed214bff1bd0a45232c95ee48a543583098dd259767  uninstall.sh
```

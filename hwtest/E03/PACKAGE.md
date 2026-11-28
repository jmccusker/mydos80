# HWLINK Tester 0.3.0-E03: the package

| | |
|---|---|
| Release | [hwtest-v0.3.0-e03](https://github.com/jmccusker/mydos80/releases/tag/hwtest-v0.3.0-e03) (pre-release, experimental) |
| Asset | `mydos80-hwtest-0.3.0-E03.tar.gz`, 264,327 bytes |
| SHA-256 | `5981dc675ba9af5869c27f1f7e2fb9d857eb1f910cdbf74594c019a49c733e8a` (also `mydos80-hwtest-0.3.0-E03.tar.gz.sha256`) |
| Version | 0.3.0-E03: shown by `mydos80-hwtest version`, on the TRS-80's dashboard (with the machine: `MYDOS/80 HWTEST 0.3.0-E03 M3`) and in every report |
| Built from | MyDOS/80 development repository commit `b41a79adb5d0cdcdc4978a9fc4aeffe63f835f57` (recorded in the package's `VERSION` file); release candidate RC2 |
| Machines | Model 4P (ROM serial loader); Model III (typed BASIC start); Model 4 and Gate Array Model 4 in Model III mode (typed BASIC start). Native Model 4 mode is **not** supported |
| Previous | E02 (0.2.0-E02) and E01 (0.1.0-E01): unchanged and still available, [E02/PACKAGE.md](../E02/PACKAGE.md), [E01/PACKAGE.md](../E01/PACKAGE.md) |

## What is in it

| Path | |
|---|---|
| `mydos80-hwtest` | the launcher (POSIX sh): finds `python3` 3.10+, runs the tester isolated from your Python settings (`-I`), writes no `.pyc` files |
| `install.sh`, `uninstall.sh` | optional per-user installation into `~/.local` (asks first; no `sudo`) |
| `lib/` | the tester: Python 3, standard library only (41 files, readable source). New in E03: `hwlink/tester/machines.py` (the machine profiles: 4P, Model III, Model 4, and the unsupported configurations with their explanations), `hwlink/tester/fidelity.py` (the `fidelity` comparison and its shareable Markdown form), `hwlink/m3boot.py` (the typed BASIC start) |
| `data/` | the prebuilt Z80 programs, each checked against `data/catalog.json` before use: the 4P UART probe, the Model III/4 BASIC receiver (`m3boot.bin`, 122 bytes), the diagnostics stub (the default build and 19 variants for other serial status bits) and the diagnostic modules (42 files: 14 modules for each of 3 memory slots) |
| `docs/` | [Getting started](GETTING_STARTED.txt), [User manual](USER_MANUAL.txt), [BASIC start](BASIC_LOADER.txt), [Troubleshooting](TROUBLESHOOTING.txt), [Sharing reports](SHARING_REPORTS.txt), [Tester guide](TESTER_GUIDE.txt), [Release notes](RELEASE_NOTES.txt) (copies here, byte-identical) |
| `README.txt`, `NOTICE.md`, `VERSION`, `SHA256SUMS` | the getting-started text, the evaluation licence, the version and source commit, every file's checksum |

The diagnostic modules, all **read only** (E02's eleven, plus three that
read double-density floppies at the Model III's 2 MHz clock by WAIT
states). The capabilities are the ones each module's header declares;
the PC checks them before every upload:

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
| FDCSEEK | head stepping and track 0; seek accuracy by READ ADDRESS | fdc-read, mem-read |
| FDCSCAN | what is recorded on each track (READ ADDRESS) | fdc-read, mem-read |
| FDCREAD | sector reads: a status and a CRC per sector come back, never the data | fdc-read, mem-read |
| FDCSEEKW | **E03.** FDCSEEK with WAIT-state transfers (Model III, Model 4) | fdc-read, fdc-wait, mem-read |
| FDCSCANW | **E03.** FDCSCAN with WAIT-state transfers; a LOST DATA read is retried and counted | fdc-read, fdc-wait, mem-read |
| FDCREADW | **E03.** FDCREAD with WAIT-state transfers; LOST DATA is reported, never hidden | fdc-read, fdc-wait, mem-read |

**No disk-write capability.** No write, format or image-creation module
is in the package (none of the development system's FDCFMT, FDCWRITE,
FDCPUT, FDCPUTW or FDCTRK), nor the development image writer; no module
declares the floppy-write capability; the PC checks every module before
upload; the tester's session never authorizes a write drive. No ROM
content is in the package or read by it.

## How it was built and validated

Built on Ubuntu 24.04.5 with Python 3.12.3 and SjASMPlus 1.24.0 by the
development repository's `tools/make_hwtest_package.py`, which assembles
the Z80 programs, checks every module and its declared capabilities
against the release's read-only set, copies the tester's source and
checks that every import inside it resolves there, checks every Python
file for Python 3.10 compatibility, checks the licence and attribution
texts, runs the publication privacy scan over every file, and writes the
tarball reproducibly.

Validation of this exact tarball (evidence: simulator only; no serial
adapter and no real TRS-80):

| Where | What |
|---|---|
| Ubuntu 24.04.5 (Python 3.12.3) | extracted fresh, run with an empty environment: version, preflight, the self-tests for the Model 4P, the Model III and the Model 4, `basic-loader` (equal to the packaged `docs/BASIC_LOADER.txt`), the full self-tests for the 4P and the Model III (with the WAIT modules), `fidelity --markdown`: all PASSED; the reports name the three machines and hold no path; the folder unchanged afterwards |
| Ubuntu 22.04.5 (Python 3.10.12) and Fedora 45 (Python 3.15.2) | minimal environments from the same official images as E01 and E02 (downloaded again and verified against the publishers' checksum files), plus `python3` only, run as an ordinary user: 49 cases each, identical. E01's and E02's 37 cases with E02's results (checksum, unpack, no Git/pip/assembler, missing and too-old Python, preflight, ports, the menu, missing and forbidden port, unwritable results folder, damaged copy refused, the self-tests, report, compare, bundle, analyze, follow-up, installer declined / done / repeated, uninstall with results kept, the folder unchanged) and E03's 12 (`machines`; native Model 4 mode and the Model I explained with exit status 3 before any port is opened; the menu's machine choice; `basic-loader` equal to the packaged document; the Model III, Model 4 and full Model III self-tests PASSED, the last with the WAIT modules; the Model 4 report says once that native mode was not tested, and shows no fault; the dashboard title with the version and machine; `fidelity` with no path; no simulator-only writer in the package); nothing changed outside the tester's home |
| the development tree | the HWLINK regression, 509 automated tests PASS at the same source |
| emulator (development tree, not this tarball) | the Model III BASIC start and the system tests COMPLETE on the trs80gp emulator's Model III without a floppy controller (EMULATOR evidence) |
| the public download | byte-identical to the tested tarball |

Not yet exercised: a real serial adapter; a real Model III, Model 4 or
Model 4P; WAIT-state floppy transfers on real hardware.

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
89a47254bbae10c51a78a027f60db2c96c30b3da3f56f738244cad652a4e81e1  README.txt
b783a82bff76b66b31ea5da78960a98faeb98774c93bf7e4a92fabf125163a77  VERSION
e0e590a4331e48461a0be6b6d11207380f5e9aace91ff9c6f8dd34268a392c36  data/catalog.json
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
a8360146a19c9a0428d92c88b1519d4aa88e614c395275a785ad9fbe76194c48  data/modules/fdcseek-8000.bin
24b2a531dd2cfca8c77181481843968db76c1981f995490d0e9b56b08cfaabde  data/modules/fdcseek-A000.bin
b11b462d93f48020f8c32a24fea41334cba820a049e6ef9f6c8e4469b7c7f3e5  data/modules/fdcseek-C000.bin
338c2c4a7778ffec31ec78b9587dad03d3f3eb0064451e8063b9464a04454988  data/modules/fdcseekw-8000.bin
3b983966f971ef5739b4d816e4712bb0680dc875f03e7ae386487195ed71c5a0  data/modules/fdcseekw-A000.bin
726d0bb750a8403409432d0db50834ef4ece4a42ab96fbc5bc740990552f7306  data/modules/fdcseekw-C000.bin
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
769718a7b90deba2f2a69d397ce6a5cb093db354f5f7cb1dc9af9a31b1ad5c1c  docs/BASIC_LOADER.txt
89a47254bbae10c51a78a027f60db2c96c30b3da3f56f738244cad652a4e81e1  docs/GETTING_STARTED.txt
e802c86eb3e4eaa83481c0fcbf1317f94206e963800b6e295c00afd33b018881  docs/RELEASE_NOTES.txt
a3aa81ae4f7cb9a1b7d526d4b3dfe9990b0b4f063d5d528fb3f0046ef57ad95c  docs/SHARING_REPORTS.txt
097f6d35e80cfd4aefe547eced0c7611000c480008922f11c8e2994a12fa224b  docs/TESTER_GUIDE.txt
7e4675afbffa28afd13dba2d0e01c1dcccb1f122b9e7f0e5697e3c9ac92e4857  docs/TROUBLESHOOTING.txt
16b3340d4d8cc8aaf713d22bfc883aacb75ae8438740cada38593dd84e8bfc68  docs/USER_MANUAL.txt
172082dbd35bf29fe8a56e0d5d74d1c3efad15d77b56f67f6f27bc81573fdff4  install.sh
2d91dd40ea292c075bb7c1be7447c7a973d26487fa15a681d6c519f08829d738  lib/cmdfile.py
a43b82687847931284778968e942bce3eb6f8de639f7fceaf3ba7fc2f0e620c7  lib/hwlink/__init__.py
506ae91466f585796ad30083f4a1e84026d46a28c1f514789f507ad3b0623915  lib/hwlink/crc.py
5a9e1d7895566a74533e48525754e12094f1cf05a51b33f831137b9957a0c24c  lib/hwlink/diag/__init__.py
1c9bb7b4089e3d2ceb42c76bade0992fd76e8a7a3e22ff4a9708d43cec1a5703  lib/hwlink/diag/build.py
de8b7f1bade08f0562744dd9855f7c9a85fde3743534f0f6f29d3fa21825d629  lib/hwlink/diag/dashboard.py
6321d61e2a900894ebbcdd43d2c9912b514b21c52f7ecb73a4bf96b7a3316499  lib/hwlink/diag/desc.py
21f00f276819d936bd92bbb22eac503f8c1e0f60e58124f6110a253c5ece2b00  lib/hwlink/diag/fdcplan.py
b4c83e7f8fff18734c03c652e6ae0a65c46d776e68af0e577ee3d70cadb26b68  lib/hwlink/diag/floppy.py
cbe1ebce662d8392982aa88d78398e0e0560a88b402225090eb9744c2589bc34  lib/hwlink/diag/modfmt.py
d6f8099dc02ea32e9c3638503316faeb9987864eee9ba740360a0b4f242f872e  lib/hwlink/diag/modules.py
f3c8e5635a1101efd7310d46b0d69edf2ad15ed5de0ae0a6357c28965ba8ee06  lib/hwlink/diag/runner.py
5bad1643297495b94a3a041597b3cbf84c21d53ee70776f747362b635fa7eacb  lib/hwlink/diag/server.py
6efbd114e6e5b6fceac5d1459259006b3bf9883b2f23b1aa15e91d1431b5f416  lib/hwlink/fdcsim.py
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
ca6f4a335377dcd5a0d5c51aa4f72f16e554adc42b98c47b0f72a14e75c1bf00  lib/hwlink/tester/__init__.py
e14873b104247843421815102e54261f99b7553dd60818e6c749a8561d58462d  lib/hwlink/tester/analyze.py
88380bc2bf8769e24764b8e9ab0ad4d61c3573945d91c731996b949cca7846dc  lib/hwlink/tester/app.py
ef0cd0bdd69de310e05d5767d964a67981d73216a3575f634c5ba41d3f6d12a7  lib/hwlink/tester/bundle.py
e4b310c03f8712f89849e1fea075278730a0684fd6e750fb5771a5c2b1dd4b9c  lib/hwlink/tester/catalog.py
bd30eaa1ec9832b42ae51e2e3d144310768a11a2a1377640c99b1ea8df4b59f1  lib/hwlink/tester/fidelity.py
9c9b960901ce4af750b180e34a15c21424b7dc7b7c5e94b34183662fe724d6ee  lib/hwlink/tester/flow.py
88ba3ed42fa76be340c548c52621e79aa493384fbbde74865d12d3ba13121df6  lib/hwlink/tester/machines.py
a0b177d14944b50ebb72655f23ed3f6dd36457e6373982e163577f481b62d7b3  lib/hwlink/tester/media.py
980e54ec5dcd232faa6aff6d6f506f544e1f00dc941a9dcdd77521fdd682c939  lib/hwlink/tester/report.py
7a0e2b19778da078d8652d5767ff94f7efaa1e12825621038e9c37902aa7cd4f  lib/hwlink/tester/serialport.py
c70fbef198c18bf1e43c86441eda1172c9c86df1a24f84d953708b1a686e6261  lib/hwlink/tester/ui.py
904ae5271d1f9caa0be275b79233ed7ec0eec1a4de1b82a5c63ee43e5cc61fde  lib/hwlink/tester/virtual4p.py
df226315257249c1ffe1b5963f0e065e6841ce22927a49e6f8cf6abdabae07e5  lib/hwlink/transport.py
9937f9349c697e2598c500f8dfa99ce1f5b1ccc04bba91f54091101c0c9f288d  lib/track_profiles.py
9ef094de4add4739cdb2840d856026e731909d2527d0386858f384761f4d5ca2  lib/z80dis.py
31261268216a670a10ffb5a17bc43427f3f63b48ee65aec73dbd753379ff9b35  lib/z80sub.py
a1d7c1ab5a85800b69700e0c52274b54d4d9509f05d7db9156d0bbaa40752816  mydos80-hwtest
eea1c150e86771b7cea518f42b393c906383aeb7c5e08b1447dc08e1c2025ae1  uninstall.sh
```

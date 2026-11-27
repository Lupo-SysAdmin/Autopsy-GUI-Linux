[![Español](https://img.shields.io/badge/Language-Espa%C3%B1ol-39D3C5?style=for-the-badge)](VALIDATION.es.md)

# Validation

## 4.23.1-4 — stable core workflow

Revision 4 passed the complete local suite on Ubuntu 24.04.5, Kali 2026.3 and Parrot 7.4 on November 9, 2026 UTC. Tests now check both the platform startup log and the case log, and exercise the production launcher without a Java agent. The complete private Temurin 21 JDK includes `jdk.unsupported.desktop`, fixing JavaFX Swing interoperability errors found after revision 3. The original Autopsy desktop icon is retained.

[Results and candidate hash](qa/2026-11-09-rev4.json), [logs and package inventories](qa/2026-11-09-rev4.logs.tar.gz), [runtime manifest](qa/4.23.1-4-tested-runtime.json), and [TSK JAR member hashes](qa/4.23.1-4-tsk-jar-members.json) record the local evidence. The release's validation JSON records the final DEB hash, host installation, and remote Actions outcome. Final documentation packaging is checked against the tested application bytes, permissions and symlinks; TSK JAR members are compared individually because assembly changes ZIP timestamps. Build-info metadata is excluded.

| Platform | Search | Report |
| --- | --- | --- |
| Ubuntu | [Screenshot](screenshots/ubuntu-4.23.1-4-keyword.png) | [Screenshot](screenshots/ubuntu-4.23.1-4-report.png) |
| Kali | [Screenshot](screenshots/kali-4.23.1-4-keyword.png) | [Screenshot](screenshots/kali-4.23.1-4-report.png) |
| Parrot | [Screenshot](screenshots/parrot-4.23.1-4-keyword.png) | [Screenshot](screenshots/parrot-4.23.1-4-report.png) |

## 4.23.1-3 — historical case tests

All three disposable distributions passed the complete suite again on November 9, 2026 UTC, including the new ZIP, encrypted ZIP, and encrypted 7z tests under the private Java 21 runtime. SevenZip also passed all 17 upstream test groups, serially. [Results and candidate package hash](qa/2026-11-09-rev3.json), [logs and package inventories](qa/2026-11-09-rev3.logs.tar.gz), and the [tested runtime manifest](qa/4.23.1-3-tested-runtime.json) identify the evidence. The final packaging adds documentation/notices; application/runtime contents, permissions, and symlink targets are checked against that manifest. The TSK JAR is compared member by member because adding the JNI changes ZIP timestamps between builds; its classes, native code, notices and member list are identical. Only `build-info.json` build metadata and the requested desktop icon replacement are excluded. The original icon frames are checked separately against the upstream ICO, without changing pixels. Source/notice materials are documented in the [redistribution record](REDISTRIBUTION-REVIEW.md).

Stable scope means the tested amd64 case/ingest/search/report and package lifecycle workflow. It does not mean every optional module or evidence format is supported. Container GUI tests use Xvfb; complete distro desktops, native Wayland, large cases, and upstream database-version migrations remain outside that matrix. Remote Actions and host installation are separate checks; consult the release notes for their final outcomes.

## Earlier validation

Test session: November 8, 2026 (America/New_York), November 9 UTC. The earlier revisions below were experimental; revision 3 results are recorded first.

Revision `4.23.1-1`, SHA-256 `a9f107bc7065519c3ff4d3c9bb45463a68f73f4584e7acda7393c67e128ac307`, passed clean APT installation, private JNI, exact EXT4/NTFS/E01 recovery, case reopening, GUI startup, legacy-command coexistence, a synthetic revision upgrade, removal, purge, reinstall, and case preservation on all three official container images:

| Platform | Image digest |
| --- | --- |
| Ubuntu 24.04.5 | `sha256:fe81560990fae86dc4743202b2cb4d3df98d0bcf949173cecef15ce1127ef852` |
| Kali Rolling 2026.3 | `sha256:6ec743d9fc5cd397451eeddeff3869bcfab5de9bd5dec5b1f34cbfbd80313073` |
| Parrot Security 7.4 | `sha256:2dcefa48d3c4ae6b1a1a1391ae2a0ae6115a3c194b3677b3f0487f0e3996c9cd` |

The deeper GUI tests then found four packaging issues addressed in revision `4.23.1-2`:

1. Windows-only aLEAPP, iLEAPP and YARA enabled by default cancelled ingest. New Linux profiles disable them; existing preferences are preserved.
2. Solr attempted to create logs/PID files below root-owned `/opt`. The launcher now uses writable per-user paths and binds HTTP to localhost.
3. The bundled Linux artifact parser lacked executable permission. Packaging restores it and includes its native dependency check.
4. Newer Debian/Kali packages split PhotoRec out of `testdisk`. The dependency now requires `photorec` or a pre-split `testdisk (<< 7.2-1~)`, including installations with Recommends disabled.

The installed GUI regression checks creation of a case with spaces/accents, default ingest plus Keyword Search, the exact expected `evidence.txt` search hit and its contents in the generated HTML report. The final DEB `4.23.1-2` passed the entire suite on all three systems with exit code 0. Its SHA-256 is `440c828dc8d25773fbcdd7c9a07a4979bb3632c1149300b1dc78a2488f49bafe`. See the [machine-readable result](qa/2026-11-09.json) and [logs and package inventories](qa/2026-11-09.logs.tar.gz). See [reproduction instructions](TESTING.md).

These were real root-owned DEB installations, with the application run as an unprivileged account under Xvfb, in disposable containers inside a KVM Ubuntu VM. Host packages were not changed. This replaces the earlier rootless Ubuntu bootstrap attempt, which was not valid clean-install evidence. It does not certify complete distro desktops, Wayland, large cases, all modules, or forensic accuracy beyond the fixtures. The upgrade test changes the Debian revision, not the upstream database format. No production evidence was used.

Known upstream limitations include Windows-only modules, portions of Recent Activity, and missing OpenCV 2.4.13 native face detection. Optional multimedia/OCR modules have not been comprehensively tested. The startup log contains JavaFX/logging/GTK warnings; a successful main window alone is not evidence that every feature works. Remote CI results must be checked after upload; local tests do not imply a GitHub Actions run occurred.

## Screenshots

| System | Keyword search | HTML report |
| --- | --- | --- |
| Ubuntu | [PNG](screenshots/ubuntu-4.23.1-2-keyword.png) | [PNG](screenshots/ubuntu-4.23.1-2-report.png) |
| Kali | [PNG](screenshots/kali-4.23.1-2-keyword.png) | [PNG](screenshots/kali-4.23.1-2-report.png) |
| Parrot | [PNG](screenshots/parrot-4.23.1-2-keyword.png) | [PNG](screenshots/parrot-4.23.1-2-report.png) |

<a id="validation--validación"></a>
<a id="4231-4--stable-core-workflow--flujo-principal-estable"></a>
<a id="4231-3--historical-case-tests--pruebas-anteriores-de-casos"></a>
<a id="earlier-validation--validación-anterior"></a>
<a id="american-english"></a>
<a id="español-latinoamericano"></a>
<a id="screenshots--capturas"></a>

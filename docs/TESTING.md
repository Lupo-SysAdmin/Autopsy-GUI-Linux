[![Español](https://img.shields.io/badge/Language-Espa%C3%B1ol-39D3C5?style=for-the-badge)](TESTING.es.md)

# Test suite

Run lifecycle tests **only in disposable containers**: they install and remove packages. On an amd64 Linux host with Docker, after building the DEB:

```bash
mkdir -p build/qa-results/ubuntu
docker run --name autopsy-qa-ubuntu --shm-size=1g \
  -v "$PWD:/src:ro" -v "$PWD/dist:/artifacts:ro" \
  -v "$PWD/build/qa-results/ubuntu:/results" \
  ubuntu:24.04 bash /src/tests/container-qa.sh
```

Repeat with distinct container/output names for `kalilinux/kali-rolling:latest` and `parrotsec/core:latest`. Save image digests, package hashes, `/results/lifecycle.log`, package inventories and GUI evidence. Containers use root for APT and a separate unprivileged account for Autopsy. Tests use only generated fixtures.

The suite validates clean install, legacy `/usr/bin/autopsy` coexistence, private JNI, exact recovery from RAW/ext4, RAW/NTFS and E01, persistent cases with spaces and accented characters, GUI case creation and ingest, keyword hit, HTML report contents, synthetic package upgrade, removal, purge, reinstall, and case preservation. The synthetic upgrade changes the Debian revision only; it does not prove migration between different upstream Autopsy database formats.

`GuiProbe.java` is a test-only Swing agent; it is never shipped in the application or loaded by the production launcher. It exercises UI controls and observes the component tree. Screenshots and actual report contents supplement its assertions. `gui-startup.sh` remains a smaller troubleshooting test.

Containers under Xvfb do not certify a complete distribution desktop, Wayland, GPU/video/face-detection modules, all evidence formats, large cases, or forensic correctness beyond the known fixtures. A passing GitHub Actions configuration is not evidence of a completed remote run. CI builds the DEB and uploads QA evidence. Binary release assets are published separately with the sources and notices documented in the [redistribution record](REDISTRIBUTION-REVIEW.md).

## Archive regression

`tests/archive-qa.sh` uses the installed Java 21 runtime and SevenZip JNI to recover exact content and accented filenames from ZIP, encrypted ZIP, and encrypted 7z fixtures. It requires `7z` and a JDK 21 or newer for test compilation. It refuses stale fixture archives. Upstream SevenZip's 17 test groups run **serially** during the build because their initialization tests share a JNI extraction cache.

The complete suite also runs `gui-startup.sh` without instrumentation and rejects severe errors in the NetBeans platform startup log. The builder checks for `jdk.unsupported.desktop`.

<a id="test-suite--suite-de-pruebas"></a>
<a id="american-english"></a>
<a id="español-latinoamericano"></a>
<a id="archive-regression--regresión-de-archivos-comprimidos"></a>

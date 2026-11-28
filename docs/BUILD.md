[![Español](https://img.shields.io/badge/Language-Espa%C3%B1ol-39D3C5?style=for-the-badge)](BUILD.es.md)

# Build and release

Release-specific fixes: the 4.23.1 ZIP contains TSK classes with class-file major version 65 (Java 21), even though the upstream installation script says Java 17. This integration therefore bundles Java 21. The TSK 4.15.0 source tarball also omits `tsk/pool/tsk_lvm.hpp`; the unchanged header from the same official tag is provided in `packaging/upstream/` under its original CPL-1.0 license.

The TSK JAR is modified by adding `NATIVELIBS/amd64/linux/libtsk_jni.so` and a modification notice; upstream Java classes are retained. Its loader requires this embedded location. `LD_LIBRARY_PATH` resolves the private `libtsk.so` dependency. The launcher gives JNI a private cache directory. `etc/autopsy.conf` is adjusted to remove the Windows-relative JRE location and development profile name.

1. Review `versions.lock.json`. Upstream ZIP/source/runtime checksums are pinned from official release metadata. Update all compatible components together; never silently resolve `latest` during a build.
2. Build in `packaging/Dockerfile` (Ubuntu 24.04 amd64). `build-native.sh` compiles TSK and JNI; it uses the official ZIP's matching Java JAR to avoid an uncontrolled Maven dependency resolution.
3. `package.py` extracts the ZIP, removes standalone Windows binary extensions, installs private native libraries/runtime under `/opt/autopsy-gui`, and writes the desktop launcher. It retains upstream notices. Native dependencies are calculated with `dpkg-shlibdeps`. Inspect `build/shlibdeps.log`; private TSK/JVM libraries may lack distro metadata, but unresolved external libraries must be fixed.
4. Run package checks and the native test in `tests/NativeSmoke.java`. Test GUI startup and real ingest separately. There are no post-install downloads or package-manager calls from maintainer scripts.
5. Test clean installation, upgrade, removal, and coexistence with legacy Autopsy on each target distribution. Dependency ABI differences may require separate builds. Do not label an untested OS supported.
6. Publish a stable release only after all required validation passes and the source/notice bundle is verified. Upload all `dist/` files, including sources. Attach build logs, dependency inventory, checksums, and the release commit. Signing releases is recommended; hashes alone are not signatures.

GitHub Actions builds on manual dispatch and pushes to `main`; it runs the full container suite and uploads QA evidence only. Binary release publication is a separate step and must include the corresponding source assets. It does not publish a release or push changes. Native dependencies come from the builder's distro. Build source is repeatable, but OS dependencies/container tags are not immutable snapshots.

## SevenZip and source bundles

`build-sevenzip.sh` builds the matching Sleuth Kit fork with the pinned build-only Temurin 8 JDK and C++98, runs all 17 upstream test groups serially, and verifies 76 identical Java classes. The application continues to run under Temurin 21. `bundle-third-party.py` verifies every source/redistributable hash. Embedded notices are collected without altering their text. See `third-party-sources.lock.json` and the redistribution record.

The build creates the SevenZip API JAR before parallel native/test compilation because upstream omits that dependency from the test target.

<a id="build-and-release--construcción-y-publicación"></a>
<a id="american-english"></a>
<a id="español-latinoamericano"></a>
<a id="sevenzip-and-source-bundles--sevenzip-y-archivos-de-fuentes"></a>

## CI downloads and documentation changes

CI reuses a download cache keyed by both lockfiles. Every reused archive is still verified against its pinned SHA-256 before building. Verified downloads are saved before compilation so a later build failure does not discard them. No compiled package is restored from this cache.

Downloads allow eight retries for transient errors (including HTTP 429), with curl's exponential backoff and Retry-After handling. Connection timeout is 30 seconds; the retry window and each request are limited to 600 seconds. A failed download or hash mismatch still fails the job.

Pushes and pull requests that only change root README/CHANGELOG/THIRD_PARTY Markdown files, Markdown under docs/, or packaging/upstream/README files skip the build. Code, packaging, lockfiles, license notices and workflow changes still run validation. Manual workflow_dispatch remains available for any documentation-only commit.

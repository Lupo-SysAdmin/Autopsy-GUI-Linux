[![Español](https://img.shields.io/badge/Language-Espa%C3%B1ol-39D3C5?style=for-the-badge)](CHANGELOG.es.md)

# Changelog

## 4.23.1-4

- Bundle the complete private Temurin 21 JDK: the reduced JRE omitted `jdk.unsupported.desktop`, required by JavaFX Swing integration.
- Check the platform startup log in addition to the case log, and test the production launcher without a Java agent.
- Preserve the original Autopsy desktop icon and all redistribution source/notice materials.

## 4.23.1-3 — internal candidate

- Use the original Autopsy desktop icon in six native sizes.

- Add pinned corresponding sources, original notices, and redistribution evidence for bundled libraries.
- Rebuild SevenZip's Linux native library from the matching Sleuth Kit fork; preserve the original Java API.
- Include complete JAI redistributables and the required codec companion; retain LICENSE4J's publisher terms.
- Add Java 21 archive extraction tests with passwords and accented filenames.

## 4.23.1-2 — experimental

- Initialize Linux ingest profiles with the three Windows-only modules disabled; preserve existing preferences.
- Move Solr logs/PID files into the user profile and bind its HTTP listener to localhost.
- Restore execution permission for the bundled Linux artifact parser and account for its native dependencies.
- Handle the split PhotoRec package on newer distributions, including installs without Recommends.
- Add installation/lifecycle, RAW/NTFS/E01 recovery, GUI case/search/HTML-report tests for Ubuntu, Kali and Parrot.
- Document remaining redistribution review before binary publication.

## 4.23.1-1 — experimental

- New independent Linux integration by Lupo-SysAdmin, based on the official Autopsy 4.23.1 ZIP.
- Native TSK/JNI 4.15.0 build, private Temurin 21 runtime, desktop entry and diagnostic launcher.
- Debian package assembly, pinned upstream hashes, source-release artifacts, and CI installation matrix.
- American English and Latin American Spanish documentation, upstream attribution, and explicit validation status.

<a id="changelog--historial-de-cambios"></a>
<a id="español-latinoamericano"></a>
<a id="4231-3--internal-candidate--candidato-interno"></a>
<a id="american-english"></a>

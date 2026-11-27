[![Español](https://img.shields.io/badge/Language-Espa%C3%B1ol-39D3C5?style=for-the-badge)](THIRD_PARTY.es.md)

# Third-party software

The repository's Apache-2.0 license applies to original Linux integration code, scripts, and documentation by Jan Herrera (Lupo-SysAdmin). It does not relicense bundled software or grant trademark rights.

| Component | Origin and licensing |
| --- | --- |
| Autopsy and its original GUI | [sleuthkit/autopsy](https://github.com/sleuthkit/autopsy), Apache-2.0; bundled libraries have their own licenses |
| The Sleuth Kit 4.15.0 | [Official source](https://github.com/sleuthkit/sleuthkit/releases/tag/sleuthkit-4.15.0); mixed licenses, including CPL/IBM, GPL and permissive notices; preserve the upstream `licenses/` directory |
| Eclipse Temurin 21 | [Official release](https://github.com/adoptium/temurin21-binaries/releases/tag/jdk-21.0.13%2B9); GPLv2 with Classpath Exception and third-party notices in `runtime/legal/` |
| NetBeans, JavaFX, Solr and other ZIP contents | Upstream licenses/notices and JAR metadata remain in the application payload; Apache-2.0 is not a blanket license for these contents |
| System libraries | Installed by APT; their distribution packages supply licensing and source information |

The build ships the TSK, Temurin, and additional third-party source archives beside the binary. Publish them with the integration source and SHA256SUMS. The redistribution record documents the review and evidence; it is not a legal certification of upstream's entire dependency tree.

No endorsement by Autopsy, Sleuth Kit Labs, Eclipse, Debian, Kali, Parrot or Ubuntu is implied. Do not describe Lupo-SysAdmin as the author of Autopsy's original interface or Linux support.

## Revision 4.23.1-3

Additional corresponding sources and notices are now supplied through `third-party-sources.lock.json` and the release's `autopsy-third-party-sources-4.23.1.tar.gz`. See the [component redistribution record](docs/REDISTRIBUTION-REVIEW.md) for exact versions, binary correspondence, license choices, and proprietary JAI/LICENSE4J terms. The original notices are retained; Apache-2.0 applies only to this project's original work. Never distribute the DEB release without its accompanying source assets.

The desktop icon uses the original Autopsy artwork from the official ZIP. PNG frames preserve its pixels and dimensions; see `licensing/autopsy-icon.json`. Original copyrights and trademark ownership remain with their owners.

<a id="third-party-software--software-de-terceros"></a>
<a id="american-english"></a>
<a id="español-latinoamericano"></a>
<a id="revision-4231-3--revisión-4231-3"></a>

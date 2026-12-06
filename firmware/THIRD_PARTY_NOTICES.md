# Third-Party Notices

This local build contains code and assets with their own upstream terms. It is
not described as wholly Apache-2.0. The licenses/ directory preserves available
license and notice files from the local source and dependency trees, including:

- Read Pico firmware and panel waveforms: the existing Apache-2.0 files.
- epdiy: the existing LGPL-3.0-or-later fork notice and modification list.
- The built-in ChillDuanSans font subset: the existing SIL OFL text.
- TinyUSB, cJSON, pypinyin, SQLite, UI icon and other dependency notices.
- ESP-IDF: its existing root license.

EegoRead-derived files retain their original provenance and
LicenseRef-EegoRead-Unspecified source annotations at baseline
32341ecbefe74a11df3fa53ba92e9d7c6894cf6e. No new license grant is asserted here.
The local firmware ZIP is not a corresponding-source distribution or an
attestation that public distribution requirements have been satisfied.

White OS 1.1.6 additionally contains an offline lexicon filtered and normalized
from the Android Open Source Project PinyinIME dictionary (Apache-2.0); see
the bundled AOSP notice and source reference. This build does not include MuPDF or CrossPDF.

The included LZ4 codec retains its bundled license.

The additional temperature-band panel waveform data in this release is used
under redistribution permission confirmed by the maintainer. The permission
is for redistribution with White OS; no general relicensing of third-party
waveform data is asserted. Factory VCOM calibration remains device-specific.

The release asset whiteos-1.1.6-epdiy-relink.tar.gz carries epdiy's modified
source, LGPL/GPL notices, and the compiled application link materials and
instructions needed to replace the epdiy library. It does not include
White OS core source. Edits to the LGPL-covered library and reverse
engineering to debug those edits are not prohibited by this distribution.

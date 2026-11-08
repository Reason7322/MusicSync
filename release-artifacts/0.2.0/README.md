# MusicSync 0.2.0 release artifacts

Both native Fedora RPMs are committed to Git and retained side by side:

- Fedora 44: `musicsync-0.2.0-1.fc44.x86_64.rpm` — SHA-256 `5ac38a90ffb670cd477193a5a055c72e3d65be4bab4849710f4292501042ef7e`
- Fedora 45: `musicsync-0.2.0-1.fc45.x86_64.rpm` — SHA-256 `31aa1100d759bf592fb2aaa91303b65ef110fee5da0aa5ccaa7f48435f6033e8`

The Fedora 45 RPM was rebuilt on 2026-11-08 in a Fedora 45 container from the accepted MusicSync 0.2.0 source (commit `aaa391470d57a2e13a384cfca2058df8529a4034`), using `packaging/rpm/musicsync.spec`. The RPM payload places Python modules under `/usr/lib/python3.15/site-packages/musicsync` instead of Fedora 44's Python 3.14 path. The source code was not changed for this rebuild.

The accepted V19 AppImage, Fedora 44 source RPM, and corresponding-source archive remain local in this directory and excluded from Git. The AppImage SHA-256 is `3800b283bd287d09093176fb924e22a3314a1eb1ba7ada2161346faef41a9180`. The accompanying manifests and checksums remain versioned here.

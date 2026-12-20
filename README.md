# FAAC with DRM support

This is [FAAC](https://github.com/FreewareAdvancedAudio/faac), the AAC encoder, with support for
Digital Radio Mondiale (DRM). It starts at `17da360` of 2026-03-12, the last commit before DRM was
removed (`72ee46a`).

The DRM mode had been broken since the encoder was rewritten in October 2017: releases up to 1.31.1
build `libfaac_drm`, but real audio can not be decoded. It is repaired here, and stereo, which
did not work in earlier versions, works too.

It encodes plain AAC, mono and stereo, at 12 and 24 kHz. For HE-AAC (SBR), parametric stereo and
xHE-AAC use [fdk-aac_drm](https://github.com/Drm-tools/fdk-aac_drm).
[Dream](https://github.com/Drm-tools/dream) loads the library `libfaac_drm` when it starts.

    meson setup build --buildtype=release
    ninja -C build
    sudo ninja -C build install

See `README` for the licences and the original text.

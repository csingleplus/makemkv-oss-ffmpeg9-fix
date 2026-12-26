# MakeMKV-OSS 2.1.1 — FFmpeg 9 / libavcodec 63 build fix

A minimal, version-guarded patch for `libffabi/src/ffabi.c` that fixes the
build failure of MakeMKV-OSS 2.1.1 against FFmpeg 9.x (libavcodec 63 and later).

- Note: Will be in the next MakeMKV-OSS release. This patch is only necessary for
  FFmpeg 9.0/libavcodec63 builds with 2.1.1 or lower, though untested below 2.1.1

## Diagnosis

FFmpeg 9 removed the `AVCodec.ch_layouts`, `AVCodec.sample_fmts` and
`AVCodec.supported_samplerates` fields (deprecated since FFmpeg 7.1); codec
capabilities are now only reachable through `avcodec_get_supported_config()`.

## Compatibility

| FFmpeg / libavcodec | Effect of this patch |
|---|---|
| ≤ 8.x (≤ 62) | original code path, untouched — builds and behaves exactly as before |
| 9.x (≥ 63) | uses `avcodec_get_supported_config()`; output verified equivalent |

The new API is only referenced when `LIBAVCODEC_VERSION_MAJOR >= 63`, so no
older FFmpeg version is affected in any way.

## The failure it fixes

Building the unpatched MakeMKV-OSS 2.1.1 against FFmpeg 9 (e.g. Arch, Fedora 45, kali-rolling, a custom build using libavcodec 63):

```
# make
libffabi/src/ffabi.c: In function 'set_codec_info_extended':
libffabi/src/ffabi.c:542:22: error: 'AVCodec' has no member named 'ch_layouts'
  542 |     if (NULL != codec->ch_layouts) {
      |                      ^~
libffabi/src/ffabi.c:543:26: error: 'AVCodec' has no member named 'ch_layouts'
  543 |         while (0 != codec->ch_layouts[count_ch_layouts_in].nb_channels)
      |                          ^~
libffabi/src/ffabi.c:561:45: error: 'AVCodec' has no member named 'ch_layouts'
  561 |         if (AV_CHANNEL_ORDER_NATIVE != codec->ch_layouts[i].order) continue;
      |                                             ^~
libffabi/src/ffabi.c:562:56: error: 'AVCodec' has no member named 'ch_layouts'
  562 |         channel_layouts[count_ch_layouts_out++] = codec->ch_layouts[i].u.mask;
      |                                                        ^~
libffabi/src/ffabi.c: In function 'ffm_audio_get_codec_information':
libffabi/src/ffabi.c:589:31: error: 'AVCodec' has no member named 'supported_samplerates'
  589 |     info->sample_rates = codec->supported_samplerates;
      |                               ^~
libffabi/src/ffabi.c:593:22: error: 'AVCodec' has no member named 'ch_layouts'
  593 |     if (NULL == codec->ch_layouts) {
      |                      ^~
libffabi/src/ffabi.c:612:14: error: 'AVCodec' has no member named 'sample_fmts'
  612 |     if (codec->sample_fmts) {
      |              ^~
libffabi/src/ffabi.c:614:22: error: 'AVCodec' has no member named 'sample_fmts'
  614 |             if (codec->sample_fmts[i]==AV_SAMPLE_FMT_NONE)
      |                      ^~
libffabi/src/ffabi.c:616:77: error: 'AVCodec' has no member named 'sample_fmts'
  616 |         info->sample_formats[i]=(uint8_t)back_translate_sample_fmt(codec->sample_fmts[i]);
      |                                                                             ^~
make: *** [Makefile:84: tmp/libffabi/src/ffabi.c.o] Error 1
```

## How to apply

From the MakeMKV-OSS 2.1.1 source tree root:

```
patch -p1 < 0001-libffabi-use-avcodec_get_supported_config-for-FFmpeg-9.patch
```

One file, no dependencies. This is a plain unified diff (not mail format): use `patch`

## What it changes

- `set_codec_info_extended()` is decoupled from the `AVCodec` struct — the
  signature becomes `(info, name, ch_layouts, count)` instead of `(info, codec)`.
- `ffm_audio_get_codec_information()` queries the three capability lists via
  `avcodec_get_supported_config()` under the `>= 63` guard and keeps the
  original field access otherwise.

## Verified

- Clean builds against libavcodec 62 (FFmpeg 8.x) and 63 (FFmpeg 9 nightly),
  zero warnings with stock Makefile flags
- Codec-info parity: `sample_rates`, `channel_layouts` and `sample_formats` for
  aac/ac3/dca/flac/opus identical between patched and unpatched FFmpeg 8.0 builds
- Real disc rips (UHD, AACS/LibreDrive) on both stacks

## Context

The same build failure has been discussed since August 2026 in the makemkv
forum thread ["Build fails with FFmpeg 9.0"](https://forum.makemkv.com/forum/viewtopic.php?t=42238).
This patch was posted there in December 2026 at ["Fix for failure to build on Kali Linux/FFmpeg 9.0/libavcodec63](https://forum.makemkv.com/forum/viewtopic.php?t=43096), but for some reason I can't see the attachment. This repository is its permanent home.

## License

Derivative work of MakeMKV-OSS `libffabi/src/ffabi.c` (© GuinpinSoft inc),
which is licensed under the GNU Lesser General Public License v2.1 or later.
This patch is offered under the same license (LGPL-2.1-or-later).

## Author

[csingleplus](https://github.com/csingleplus)

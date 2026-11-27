# Sing2gether FFmpeg for macOS

LGPL builds of [FFmpeg](https://ffmpeg.org) for macOS (Apple Silicon and Intel). The game Sing2gether downloads them only when a player asks for it, through its one-click tool setup.

- **Licence:** FFmpeg is licensed under the GNU LGPL 2.1 or later. These builds contain no GPL or non-free parts.
- **Built in:** libogg, libvorbis, libtheora, LAME, FreeType, FriBidi, HarfBuzz, libass and dav1d, all linked statically. Each archive has a `licenses` folder with every licence text and copyright notice.
- **Source code:** each release has `sources.tar`. It holds the exact source archives (with their SHA-256 in `SOURCES.txt`) and the build script used.
- **Checksums:** the release notes list the SHA-256 of each build. The game checks it before it runs anything.

The builds are made by GitHub Actions from the Sing2gether build script. Nothing here is changed by hand.

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project. This repository is not affiliated with the FFmpeg project.

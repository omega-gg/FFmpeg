# FFmpeg build: the `sk_` symbol prefix

The plan behind our symbol prefix, as adopted (December 2026, FFmpeg 9.0.3).
[implementation.md](../implementation.md), Symbols, describes what the build does.

## Context

Our FFmpeg (omega-gg/FFmpeg, 9.0.3 and its patches) already ships under its own *file* names
(`libsk-avcodec`, `sk-avcodec.framework`), but it exported FFmpeg's *symbol* names
(`avcodec_open2`, `av_malloc`, `avpriv_*`…), the same as Qt Multimedia's FFmpeg (also 9.0.x, same
majors and symbol version nodes `LIBAVCODEC_63`). So the two got conflated:

- **iOS:** Qt's FFmpeg frameworks and ours are on the same app link; the linker binds Sky's
  `avcodec_open2` to whichever library comes first.
- **Android:** ELF resolves `avcodec_open2@LIBAVCODEC_63` through the global scope in load order,
  so Sky, or our libavformat calling our libavutil, can land in Qt's libraries.

Goal: every symbol our libraries export becomes `sk_<name>`, nothing is left behind, the code is
strictly the stock code (a rename only), a resync stays a routine step, and Sky calls the `sk_`
symbols explicitly, which leaves FFmpeg's names to Qt's FFmpeg should Sky ever call it.

## Facts that shape the design (9.0.3)

- Exports are already restricted to the patterns of each library's `.v` file (`av_*`,
  `avcodec_*`, `avpriv_*`, `avsubtitle_free`, `avfilter_*`, `av*`, `swr_*`, `swresample_*`,
  `sws_*`, `swscale_*`) on every platform: version script (Linux, Android),
  `-exported_symbols_list` built from it (Apple), `.def` from it through `compat/windows/makedef`
  (Windows). `ff_*` internals are never exported.
- The 9.0.3 release exports 1,106 distinct names over all platforms: win64 and linux64 export the
  same 1,095; Android adds `av_jni_*app_ctx` and `avpriv_strtod`; Apple adds 8 VideoToolbox names
  (`av_map_videotoolbox_*`, `av_vt_pixbuf_set_attachments`); AMF and Vulkan only on win64 and
  linux.
- No assembly file defines or references an exported name (x86 `cglobal` adds `ff_`).
- One source escapes a macro rename: `libavutil/intmath.c` undefines `av_log2` and
  `av_log2_16bit` to define them. (`file_open.h` maps `avpriv_open`… to `ff_*` on msvcrt,
  `parseutils.c` only under `TEST`, `ops_asmgen.c` is a host tool: no effect.)
- No exported name is also a struct field; in the public headers, they only appear as
  declarations, in macros that call them (`avio_print`) and in comments.

## Approach: a compile-time mapping header

`sk_ffmpeg.h` is one `#define <name> sk_<name>` per exported name, generated from `symbols.txt`.
FFmpeg compiles every C file with it (`-include`), so definitions and calls are renamed
together. The `.v` patterns get the `sk_` prefix, so exactly those names are exported.

The header stays inside FFmpeg's build. The headers we deploy are rewritten to declare the `sk_`
names themselves, so Sky calls `sk_avcodec_open2` explicitly, and a stock name doesn't compile.

### Performance identical to stock FFmpeg

The rename happens before compilation, so the compiler sees the same program with longer names.

- Same source, same flags, same toolchain: the compiler emits the same instructions. A call to
  `sk_av_malloc` is the same call instruction as one to `av_malloc`, through the same PLT, GOT or
  import table slot. No wrapper, thunk, alias or extra indirection exists anywhere.
- Where FFmpeg redefines a name itself (`intmath.h` maps `av_log2` to `ff_log2`, `file_open.h`
  maps `avpriv_open` to `ff_open` on msvcrt), its own `#define` still wins, as in stock.
  `sk-intmath.patch` only renames the two function definitions, whose bodies stay the same.
- What does change is data that isn't executed: each exported name is 3 bytes longer in the
  symbol and export tables (about 3 KB per platform), read once when the library loads; and the
  few `__func__` strings of exported functions (`avformat_find_stream_info` logs its name).
- Sky's side is a textual rename of the calls: same instructions there too.

CI proves it on every build (below).

### FFmpeg repository

- **`symbols.txt`:** the 1,106 names, sorted, one per line, from the 9.0.3 release archives (PE
  exports of the win64 DLLs, ELF dynamic symbols of linux64 and Android x86_64, the Mach-O
  symbol names of macOS filtered to the export patterns).
- **`patches/sk-intmath.patch`:** in `libavutil/intmath.c`, after its `#undef`s and its
  `common.h`, `#define av_log2 sk_av_log2` (and `av_log2_16bit`) and their two prototypes, so
  they are declared and defined under the prefix (`common.h` only declares them when they are
  not macros). In `libavutil/intmath.h`, `#undef` of both before its own `#define av_log2
  ff_log2`, which would otherwise warn of a redefinition in every file.
- **`build.sh`:**
  - `FFmpeg_build="2"`: the symbols change, so the 9.0.3 in use keeps its binaries; the release
    is `9.0.3-2`.
  - After the patches: `sk_ffmpeg.h` from `symbols.txt`, and the `.v` patterns prefixed
    (`av_*;` becomes `sk_av_*;`; `global:`, `local:` and `*;` stay).
  - `makeFfmpeg`: configure and make in a folder, with the cflags given; `buildFfmpeg` gives it
    `-include sk_ffmpeg.h`.
  - Deploy: the listed names renamed in every deployed header. Static inline helpers
    (`av_q2d`, `av_make_q`) are not exported, not listed, and keep their names.
- **`check.py`:** calls the `sk_` names.

### CI proves it on every build

Each check fails the job, so a release is only published when all pass:

| Check | Where | Proves |
|---|---|---|
| **Objects:** no external symbol, defined or referenced, matching `^_?(av\|swr_\|sws_\|swresample_\|swscale_)` (`checkSymbols -g` over the objects) | `build.sh`, every target (win64, macOS ×2, iOS ×2, linux64, 4 Android ABIs) | nothing left behind, nothing calls a stock name |
| **Exports:** the FFmpeg names each library exports are all `sk_`, and there are some (`checkSymbols`: `nm -D` on ELF, `nm -gU` on Mach-O, the import libraries on Windows) | `build.sh`, every target | the libraries can't collide with Qt's |
| **Identical code:** FFmpeg built a second time, stock (without the header), with the same configure line in another folder; each object's disassembly (`objdump -d`, bytes and instructions) compared with the prefixed one's, the `sk_` of names left out (`compareStock`) | `build.sh`, linux64 | the rename changes no instruction: performance identical to stock |
| **Works:** `python3 check.py deploy/lib` loads the libraries through the `sk_` names and finds the key decoders, encoders, demuxers, filters and protocols | workflow, linux64 and macOS jobs | the renamed libraries work |

### Resync with a new FFmpeg release

1. Bump `FFmpeg_version` as usual; `sk-intmath.patch` must still apply.
2. Push to a branch: each platform's check lists the new exported names it finds unprefixed,
   ready to paste; add them to `symbols.txt`, push again.
3. Names FFmpeg removed can stay (a `#define` of an unused name does nothing) or be dropped.
4. A new `#undef` of an exported name inside FFmpeg shows up in the same check, fixed like
   `sk-intmath.patch`.

### 3rdparty and Sky

- **3rdparty `generate.sh`, Sky `configure.sh` and `deploy.sh`:** `FFmpeg_version="9.0.3-2"`,
  once the release exists. `configure.sh` copies the archive's `include/*` into
  `include/ffmpeg`, so the renamed headers arrive with it.
- **Sky's 7 FFmpeg files** (`WFfmpegPlayer`, `WFfmpegRelay`, `WFfmpegEncoder`, `WFfmpegGraph`,
  `WFfmpegDownload`, `WBackendFfmpeg`, `WControllerMedia`): every call of a listed name becomes
  `sk_<name>`, the same rename with `symbols.txt`. Inline helpers keep their names.
- Sky moves to `9.0.3-2` in the same push as the renamed calls: the old names are gone from our
  libraries, and the headers no longer declare them.

## Verification

1. **CI:** the five builds pass with every check above.
2. **Exports, from the `9.0.3-2` archives:** every exported name is `sk_`-prefixed, and the set
   equals 9.0.3's with `sk_` added (1,095 on win64 and linux64, 1,089 on Android x86_64). Same
   `LIBAVCODEC_63` version nodes.
3. **Identical code against the 9.0.3 release:** each library's code section compared with the
   stock release's on win64 and linux64; `check.py` load time on win64 as before (42 ms); Sky's
   `SkMedia` code section the same size before and after the call rename.
4. **Sky links only to ours:** a stock call doesn't compile, and `libSkMedia` imports only `sk_`
   FFmpeg names.
5. **Runtime (resync.md, step 5):** frames against the `ffmpeg` command line, YouTube with its
   separate audio, 0.5x and 2x, exact seeks and seek spam, 4K HDR with hardware decoding; on
   Android and iOS with Qt Multimedia loaded (MotionMonkey), the conflation case.

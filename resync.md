# FFmpeg build: resync

How to move the build to a new FFmpeg release, and then Sky onto the new build.

## 1. Pick the release

The build uses FFmpeg's releases only, listed on https://ffmpeg.org/download.html#releases.

- **A point release** (9.0.2 to 9.0.3) only has bug and security fixes: steps 2 and 3 are
  usually empty, go to step 4.
- **A new major or minor release** (9.0 to 9.1 or 10.0) has new features and API changes: do
  every step.

Set it as `FFmpeg_version` in `build.sh`, with `FFmpeg_build` empty. The source is the release
tarball from ffmpeg.org, whose `VERSION` file names the libraries' version.

## 2. Check what changed

Between the old release and the new one, in an FFmpeg clone:

    git clone https://github.com/FFmpeg/FFmpeg
    git -C FFmpeg diff n<old>..n<new> -- doc/APIchanges
    git -C FFmpeg diff n<old>..n<new> -- configure

Look for:

- **Library major bumps** (`LIBAVCODEC_VERSION_MAJOR` and so on, in each `version_major.h`): the
  file names change (`sk-avcodec-63.dll` becomes `-64`), so Sky's `deploy.sh` and anything
  naming them must follow.
- **APIs Sky uses** that are deprecated or removed. Sky's FFmpeg code is
  `SkMedia/src/ffmpeg/WFfmpegPlayer.cpp` and `SkMedia/src/media/WBackendFfmpeg.cpp`.
- **Configure options** renamed or removed, used in `FFmpeg_flags` and the `FFmpeg_<platform>`
  lists of `build.sh`.
- **New minimum versions** of outside libraries (`check_pkg_config` / `require_pkg_config`
  lines: Vulkan headers, ffnvcodec, AMF, dav1d, libass, SRT, mbedTLS).
- **Our patches** (`patches/*.patch`, implementation.md): each must still apply to the new
  release, or go when FFmpeg has the change. `patch -p1 --dry-run` in the new source tells;
  see below to check each one.
- **Our symbols** (`symbols.txt`, see implementation.md, Symbols): nothing to look for by hand.
  The build of step 4 stops on each platform with the new names FFmpeg exports, under
  `STOCK SYMBOLS`; add them to `symbols.txt` and push again. Names FFmpeg removed can stay, a
  `#define` of an unused name does nothing. An FFmpeg file that undefines an exported name
  stops the build the same way, and gets a patch like `sk-intmath.patch`.
- **New hardware APIs** worth enabling (in `HWACCEL_AUTODETECT_LIBRARY_LIST`): autodetection
  is off, so a new API needs its `--enable-` flag.

### Checking our patches

`patch -p1 --dry-run` only tells whether a patch applies. When one doesn't, or when FFmpeg
reworked the code around it, check whether the bug is still there before porting the patch:

| Patch | Code to look at | What shows the bug |
|---|---|---|
| `tls-schannel-revocation.patch` | `libavformat/tls_schannel.c`, the credential flags around `SCH_CRED_REVOCATION_CHECK_CHAIN` | an https source with the revocation servers out of reach (a VPN, a corporate proxy) fails with `0x80092012` |
| `scale-d3d11-input-view.patch` | `libavfilter/vf_scale_d3d11.c`, the `FourCC` of `inputViewDesc` | a 10-bit video decoded with d3d11va on an Iris Xe logs `Failed to create input view: HRESULT 0x887A0004` for every frame |
| `scale-d3d11-single-textures.patch` | `libavfilter/vf_scale_d3d11.c`, its output pool (`initial_pool_size`, textures in an array) | a 10-bit video decoded with d3d11va: Sky logs `Cannot bring the frames to 8 bits` |
| `scale-d3d11-visible-area.patch` | the same file, the input size and `VideoProcessorSetStreamSourceRect` | a paused 4K 10-bit frame on d3d11va is squeezed, with black rows at the bottom |
| `scale-d3d12-color-space.patch` | `libavfilter/vf_scale_d3d12.c`, the color spaces of the processor's input and output | a 10-bit HDR video in an MSVC Sky with `QSG_RHI_BACKEND=d3d12` shows green frames |

A patch FFmpeg made unnecessary goes, with its row in implementation.md. The Windows tests
need an NVIDIA or Intel GPU for the single textures patch, which is where D3D11 refuses the
texture arrays, an Iris Xe for the input view one, and NVIDIA for the `scale_d3d12` one, where it
was found.

## 3. Bump the outside libraries if needed

Each version is one line in the Settings of `build.sh`. Before bumping, check:

- **mbedTLS:** stay on 3.6 until FFmpeg's TLS code supports 4.x (see implementation.md). It is
  https on Linux and Android and SRT's encryption everywhere; check that Windows and Apple's
  configure summaries still list `schannel` and `securetransport`.
- **nv-codec-headers:** a major version raises the minimum NVIDIA driver.
- **NDK:** match the NDK of Sky's Qt (3rdparty's `generate.sh`, `Qt6_ndk`).
- **llvm-mingw:** a recent release keeps the mingw-w64 headers current for new Direct3D APIs.
- **meson options:** a new release can rename them. The build fails on an unknown option,
  which shows it.

## 4. Build and publish

1. Push to a branch other than master: GitHub Actions builds the five platforms, without
   publishing anything.
2. Check each job, and each archive's `configure/*.txt`: the outside libraries and the
   platform's hardware must all be listed as enabled. The jobs also check the symbols on every
   platform, the instructions against a stock build on linux64, and run `check.py` on linux64
   and macOS: any of them failing fails the job.
3. Run `python check.py <folder>` on each desktop archive you can (see implementation.md,
   Debugging a build), and update the Measured table in implementation.md.
4. Merge into master. Once its five builds pass, the release job publishes
   `FFmpeg-<platform>.zip` as the release named `FFmpeg_version`, and tags the commit with it.
   A push that only changes the docs (`*.md`, `doc/`) builds and publishes nothing.

### Changing a published version

Every push to master that changes the build updates the current release in place: its
archives are replaced and its tag moves to that commit. The old archives are gone afterwards,
and anyone who downloaded them before keeps the old content under the same name.

- **While nothing depends on it:** push the fix, the release updates itself.
- **Once it is in use** (3rdparty or Sky builds point to it): publish under a new name instead.
  Set `FFmpeg_build` in `build.sh` to `2`, then `3` and so on, in the same push: the release
  becomes `<FFmpeg_version>-2` and the one in use keeps its binaries; 3rdparty then moves to
  that name. Moving to a new FFmpeg release, set `FFmpeg_build` back to empty.
- **A rebuild without a change** (a runner fix, a failed job): run the workflow by hand on
  master (Actions, build, Run workflow); it publishes as a push does.

## 5. Move Sky onto it

- **3rdparty's `generate.sh`:** set `FFmpeg_version` to the release name (with its `-2` when
  `FFmpeg_build` was set); it downloads
  `https://github.com/omega-gg/FFmpeg/releases/download/<version>/FFmpeg-<platform>.zip` into
  `<platform>/FFmpeg/<version>`.
- **Sky's `configure.sh` and `deploy.sh`:** set the same `FFmpeg_version`.
- **Sky's code** calls the exported functions by their `sk_` name (`sk_avcodec_open2`), the
  static inline helpers by theirs (`av_q2d`): the deployed headers only declare those.
- **An update in place** keeps the name, so nothing changes there: run 3rdparty's
  `generate.sh` again to get the new archives.
- **Rebuild Sky and test the FFmpeg engine:**
  - frames at given times equal the ones the `ffmpeg` command line extracts;
  - YouTube playback with its separate audio, to the end;
  - speeds 0.5x and 2x, exact seeks paused and playing, seek spam;
  - 4K and HDR playback with hardware decoding.

## What Sky expects from each archive

The layouts and names are in implementation.md, under Archives. They must stay the same from
one version to the next, apart from the library major numbers.

# FFmpeg observations

What was seen, measured and tried with our builds, as recorded.
[implementation.md](../implementation.md) describes the build and the patches; this file holds the
evidence behind some of them.

## TLS

### HLS over https with mbedTLS (Android, 2026-12-11)

MotionMonkey 2.2.0-3 (Qt 6.10.1, FFmpeg 9.0.2) on a Galaxy S21 Ultra (SM-G998U1, Android 15):
YouTube live streams (HLS) failed to play, each segment refused by mbedTLS:

```
[tls] mbedtls_ssl_get_verify_result reported problems with the certificate verification, returned flags: 8
[tls] The certificate is not correctly signed by the trusted CA.
[hls] Failed to open segment 2986351 of playlist 0
```

Sky passed a `ca_file` (`WFfmpegPlayer::getOptions`, the 145 certificates of
`/system/etc/security/cacerts` gathered in one file, Google Trust Services' roots among them), so
the playlist itself opened. The segments did not get it: the HLS demuxer opens them with the
options `ffio_copy_url_options` (`libavformat/aviobuf.c`) copies from its own source, `headers`,
`user_agent`, `cookies`, `http_proxy`, `referer`, `rw_timeout` and `icy`, never `ca_file`. Without
a CA, mbedTLS trusts nothing. With Sky's own I/O on a source that can't seek, it copies none of
them (`Disabling http_persistent due to custom io_open`). The same goes for every demuxer that
opens sources itself, on Linux too.

Adding `ca_file` through an `io_open` callback in Sky made the streams play; the patch
(`tls-mbedtls-system-certificates.patch`) does it in the TLS layer instead, for every connection.

On that phone, `/system/etc/security/cacerts` holds 145 certificates and Conscrypt's
`/apex/com.android.conscrypt/cacerts` 120. Each file is a PEM certificate followed by its text
form, which mbedTLS skips.

### Casting HLS to a Chromecast (Android, 2026-12-11)

Same phone, MotionMonkey casting a Twitch live stream (HLS) to a Chromecast: the Chromecast
showed MotionMonkey but no video. The relay that feeds it (`WFfmpegRelay`, which opens its input
through `WFfmpegDownload`) failed on every segment as above, then stopped:

```
[tls] The certificate is not correctly signed by the trusted CA.
[hls] Failed to open segment 5171 of playlist 0
[hls] Failed to reload playlist 0
[hls] Error when loading first segment '...'
WAbstractBackend::stopError: FFmpeg player error.
```

Sky's `io_open` callback only covered `WFfmpegPlayer`, not the relay nor the downloads. It also
costs the HLS demuxer its persistent connections, each segment opening a new TLS connection:

```
[hls] Disabling http_persistent due to custom io_open.
[hls] Disabling http_multiple due to custom io_open.
```

Loading the certificates in the TLS layer (`tls-mbedtls-system-certificates.patch`) covers every
path without a callback, so Sky can drop it.

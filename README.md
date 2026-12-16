# jellyfin-cix — Jellyfin with CIX VPU Hardware Transcoding

Docker image (linux/arm64) built from upstream Jellyfin plus CIX code patches and
CIX proprietary ffmpeg/VPU binaries, providing hardware-accelerated transcoding
on CIX SoCs (CIX P1 / CP8180).

## ⚠️ Host Requirements — Read First

**The VPU only works when the host kernel and CIX drivers are correctly matched:**

- Kernel: a CIX kernel with `CONFIG_ARCH_CIX=y` (e.g. Armbian `*-edge-cix-p1`). Stock kernels have no mvx VPU driver.
- **CIX VPU driver (DKMS) + mvx firmware must be installed and version-matched** — the kernel module (`cix-vpu-driver`), the CSF firmware files under `/lib/firmware/`, and the userspace ffmpeg come from the same CIX SDK generation. Mixing generations is unsupported and typically fails silently or with cryptic V4L2 errors.
- Verify on the host before deploying: `ls /dev/video0 /dev/video1 /dev/dma_heap/system` and `dmesg | grep -i mvx` should show the mvx decoder/encoder.
- The GPU driver mode (`mali_kbase` vs `panthor`) does **not** affect VPU transcoding — video encode/decode is handled entirely by the VPU. Either mode works.

## Features

- Decode via CIX VPU (mvxdec, V4L2 M2M): h264 / hevc / vp8 / vp9 / mpeg2 / mpeg4 / h263, up to 8K
- Encode via CIX VPU (mvxenc): h264 / hevc
- **AV1 hardware decode** (verified on hardware, 2026-11-04): `av1_v4l2m2m` only exists in the bundled CIX ffmpeg — neither Debian's ffmpeg nor upstream jellyfin-ffmpeg has it. Works without VAAPI or GPU.
- **10-bit sources are hardware-encoded too**: the pipeline drops to 8-bit (`format=nv12`) before mvxenc, no software-encode fallback needed
- **VPU hardware scaling (DSL)**: for progressive sources at 1/2 or 1/4 target size, the VPU downscales during decode (`-dsl_ratio`), zero CPU scale cost (10-bit Main10 supported; interlaced sources stay on CPU)
- ffmpeg = **sky1-ffmpeg 8.0.1-dsl1** (open-source ffmpeg-sky1 + mvx `dsl_ratio` private uAPI integration); cix-ffmpeg 7.1.2 kept as fallback
- **CIX VPU** option injected into the dashboard hardware acceleration dropdown
- Follows upstream automatically: every stable Jellyfin release builds `<version>-cix` and `latest`
- CIX SoCs only (for RK3588 use upstream Jellyfin's rkmpp acceleration)

## Tested Capability Matrix (CIX P1/CP8180 hardware, 2026-11-04)

Verification: frame-exact byte comparison of hardware decode vs CPU decode; encode output round-trip + PSNR against source.

### Decode

| Codec | Tested coverage | Result |
|---|---|---|
| H264 Baseline/Main/High | L3.0 → **L5.2 @ 4K60** | bit-exact (full H264 spec range) |
| HEVC Main / Main10 | L4.1 → **L5.2 @ 4K60** (incl. 10-bit) | bit-exact |
| HEVC 8K | L6.1 @ 7680×4320 | decodes fine |
| **AV1 Main** | 640×360 / **1080p** | decodes, ~29x realtime |
| VP8/VP9/MPEG/VC1/H263 | claimed by driver | not individually tested |

4K30 throughput: h264 ≈ 6.5x, hevc ≈ 7.2x realtime.

### Encode

| Codec | Tested coverage | Result |
|---|---|---|
| H264 | 720p / **4K30** | works, level tagged correctly, PSNR 38–49dB |
| HEVC | 720p / 4K30 / **4K60** | works; note stream **level is always tagged 3.0** (driver quirk) |
| AV1 | — | no VPU encoder hardware (decode still hardware; transcode falls back to CPU encode) |

## Known Limitations

- **HEVC encode is 8-bit only**: decode of 10-bit is unaffected
- **No AV1 encoder**: AV1 sources decode in hardware, encode falls back to CPU
- **Filters run on CPU**: deinterlace (yadif) and scale have no hardware unit; noticeable CPU usage on 1080i sources, negligible on 1080p progressive
- **HEVC encode streams always carry level 3.0** (driver quirk): fine for Jellyfin clients, some strict external players may reject
- If you need full-GPU-pipeline transcoding (incl. filters), use the official Jellyfin image with NVIDIA instead

## Running

The image bundles CIX ffmpeg and all runtime dependencies. The container needs the VPU devices:

> Host debugging note: `/usr/share/cix/bin/ffmpeg` has no built-in RPATH; running it bare
> gets hijacked by Debian libav and reports `Unknown decoder 'av1_v4l2m2m'` (not "unsupported").
> Prefix with `LD_LIBRARY_PATH=/usr/share/cix/lib`. Inside the container this is already handled.

```bash
docker run -d \
  --name jellyfin \
  --device /dev/video0 --device /dev/video1 \
  --device /dev/dma_heap/system \
  -v jellyfin-config:/config \
  -v /path/to/media:/media \
  -p 8096:8096 \
  <registry>/jellyfin-cix:latest
```

After the first start, in **Dashboard → Playback → Transcoding**:

1. Hardware acceleration: **CIX VPU**
2. Enable hardware decoding for: **H264, HEVC** (10-bit HEVC / AV1 are wired separately, no manual step)
3. Enable hardware encoding

> ⚠️ Do **not** change the **ffmpeg path** in the dashboard: the image points
> `JELLYFIN_FFMPEG` at the CIX ffmpeg (visible in the startup log as
> `FFmpeg: /usr/bin/ffmpeg`). Reverting to the bundled jellyfin-ffmpeg keeps
> h264/hevc working but **silently kills AV1 hardware decode** — hard to diagnose.

## Repository Layout

```
├── jellyfin/            # submodule → upstream jellyfin (tracks latest stable)
├── jellyfin-web/        # submodule → upstream jellyfin-web (@v12.4, for the future front-end build)
├── patches/             # CIX patches (git am onto the upstream tag at build time)
├── debs/                # CIX proprietary binary debs + SHA256SUMS
├── Dockerfile           # runtime image assembly (no compilation stage)
└── .github/workflows/   # CI: build & push / upstream tracking
```

Maintenance details (CI config, release flow, patch chain, known issues) are in
[AGENT.md](AGENT.md). 本项目的中文说明见 [README.zh-CN.md](README.zh-CN.md).

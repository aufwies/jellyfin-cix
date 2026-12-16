# jellyfin-cix — CIX VPU 硬件加速版 Jellyfin

基于上游 Jellyfin + CIX 代码补丁 + CIX 专有 ffmpeg/VPU 二进制构建的 Docker 镜像
（linux/arm64），在 CIX 芯片（CIX P1 / CP8180）上提供硬件转码加速。

[English](README.md)

## ⚠️ 宿主机要求 —— 务必先读

**VPU 只在宿主机内核与 CIX 驱动正确匹配时才能工作：**

- 内核：带 `CONFIG_ARCH_CIX=y` 的 CIX 内核（如 Armbian `*-edge-cix-p1`）。原版内核没有 mvx VPU 驱动。
- **CIX VPU 驱动（DKMS）与 mvx 固件必须安装且版本匹配** —— 内核模块（`cix-vpu-driver`）、`/lib/firmware/` 下的 CSF 固件、用户态 ffmpeg 三者必须出自同一代 CIX SDK。跨代混装不受支持，典型症状是静默失败或莫名其妙的 V4L2 报错。
- 部署前在宿主机验证：`ls /dev/video0 /dev/video1 /dev/dma_heap/system` 存在，且 `dmesg | grep -i mvx` 能看到 mvx 解码/编码器。
- GPU 驱动模式（`mali_kbase` 或 `panthor`）**不影响** VPU 转码 —— 视频编解码完全由 VPU 负责，两种模式均可。

## 特性

- 解码走 CIX VPU（mvxdec，V4L2 M2M）：h264 / hevc / vp8 / vp9 / mpeg2 / mpeg4 / h263，最高 8K
- 编码走 CIX VPU（mvxenc）：h264 / hevc
- **AV1 硬解可用（2026-11-04 真机验证）**：`av1_v4l2m2m` 仅存在于镜像内置的 CIX 版 ffmpeg（Debian ffmpeg 与 Jellyfin 官方自带的 jellyfin-ffmpeg 都没有它），不依赖 VAAPI/GPU
- **10bit 源也走 VPU 硬编**：转码管线自动降 8bit（format=nv12）后直入 mvxenc，无需软编兜底
- **VPU 硬件缩放（DSL）**：逐行源目标=源 1/2 或 1/4 时，解码同时由 VPU 顺手缩小（`-dsl_ratio`），CPU scale 归零（10bit Main10 同样支持；隔行源除外，维持 CPU）
- ffmpeg 本体 = **sky1-ffmpeg 8.0.1-dsl1**（开源 ffmpeg-sky1 + mvx dsl_ratio 私有 uAPI 集成）；镜像内保留 cix-ffmpeg 7.1.2 作回退
- 控制台硬件加速下拉中已注入 **CIX VPU** 选项
- 版本自动跟随上游：Jellyfin 每发布一个稳定版，镜像自动构建 `<版本>-cix` 与 `latest`
- 仅适用于 CIX 芯片（RK3588 等平台请直接用官方 Jellyfin 的 rkmpp 加速）

## 实测能力矩阵（CIX P1/CP8180 真机，2026-11-04）

校验方法：硬解抽帧与 CPU 软解同帧逐字节比对；编码产物回环 + 对源 PSNR。

### 解码

| 编解码 | 实测覆盖 | 结果 |
|---|---|---|
| H264 Baseline/Main/High | L3.0 → **L5.2 @ 4K60** | 全部位精确（H264 标准封顶全覆盖） |
| HEVC Main / Main10 | L4.1 → **L5.2 @ 4K60**（10bit 含） | 全部位精确 |
| HEVC 8K | L6.1 @ 7680×4320 | 正常出帧 |
| **AV1 Main** | 640×360 / **1080p** | 正常解码，~29x 实时 |
| VP8/VP9/MPEG/VC1/H263 | 驱动声明支持 | 未逐项实测 |

4K30 吞吐：h264 ≈ 6.5x、hevc ≈ 7.2x 实时。

### 编码

| 编解码 | 实测覆盖 | 结果 |
|---|---|---|
| H264 | 720p / **4K30** | 正常，level 标注正确，PSNR 38–49dB |
| HEVC | 720p / 4K30 / **4K60** | 正常出流；注意码流 **level 恒标 3.0**（驱动瑕疵） |
| AV1 | — | VPU 无编码器硬件（解码不受影响，转码编码回退 CPU） |

## 已知限制

- **HEVC 编码仅 8bit**：10bit 源解码不受影响，Main10 硬解正常
- **AV1 无编码器**：AV1 源解码硬解、输出转码时编码回退 CPU
- **滤镜链走 CPU**：去隔行（yadif）、缩放（scale）无硬件单元，1080i 源转码 CPU 占用明显；1080p 逐行源无此开销
- **HEVC 编码码流 level 恒标 3.0**（驱动瑕疵）：Jellyfin 自家客户端回放无碍，个别严格校验 level 的外部播放器可能拒收
- 需要全 GPU 链转码（含滤镜）时，直接用官方 Jellyfin 镜像 + NVIDIA，不必在本项目上扩展

## 运行

镜像已内置 CIX ffmpeg 与全部运行时依赖，容器需挂载 VPU 相关设备：

> 宿主机调试提示：`/usr/share/cix/bin/ffmpeg` 未内置 RPATH，裸跑会被 Debian libav 劫持，
> 表现为 `Unknown decoder 'av1_v4l2m2m'`（并非不支持）。必须加前缀
> `LD_LIBRARY_PATH=/usr/share/cix/lib`；容器内不受影响。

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

首次启动后，在 **控制台 → 播放 → 转码** 中：

1. 硬件加速选 **CIX VPU**
2. 勾选硬件解码编解码器：**H264、HEVC**（10bit HEVC / AV1 已单独开关联动，无需手动）
3. 确认启用硬件编码

> ⚠️ 请勿在控制台修改 **ffmpeg 路径**：镜像已通过 `JELLYFIN_FFMPEG` 环境变量指向 CIX 版
> ffmpeg（启动日志可见 `FFmpeg: /usr/bin/ffmpeg`）。若改回镜像自带的 jellyfin-ffmpeg，
> h264/hevc 硬解依旧正常，但 **AV1 硬解会静默失效**，症状隐蔽难排查。

## 目录

```
├── jellyfin/            # submodule → 上游 jellyfin（自动跟踪最新稳定版）
├── jellyfin-web/        # submodule → 上游 jellyfin-web（@v12.4，前端正路构建备用）
├── patches/             # CIX 代码补丁（构建时 git am 到上游 tag）
├── debs/                # CIX 专有二进制 deb + SHA256SUMS
├── Dockerfile           # 运行时镜像组装（无编译阶段）
└── .github/workflows/   # CI：构建推送 / 上游跟踪
```

CI 配置、发布流程、镜像源映射等维护细节见 [AGENT.md](AGENT.md)。

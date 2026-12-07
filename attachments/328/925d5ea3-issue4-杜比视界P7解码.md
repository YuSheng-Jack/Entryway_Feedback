# [Bug] 杜比视界 P7：同一个解码器，Entryway 0.16×（CPU 244%），Kodi 1.00×

## 环境

同前：MiTV-MFTR0 / MT9653 / 32 位 / Android 14 / Entryway 1.0.17 / Emby DirectPlay / Wi-Fi 6。
片源：`海洋奇缘2.2024 [2160p H.265 TrueHD 7.1]`，MKV 48.2 GB，HEVC Main10 3840×2160，
**Dolby Vision dvhe.07.06（P7）**，标称码率 64.5 Mbps。

## 对照（同机、同片、同解码器）

| | Entryway 1.0.17（Exo） | Kodi |
|---|---|---|
| 视频解码器 | `OMX.MS.DOLBY_VISION.DVHE.ST.Decoder`（route=NATIVE_DV） | **同一个** `OMX.MS.DOLBY_VISION.DVHE.ST.Decoder` |
| 渲染路径 | Exo `MediaCodecVideoRenderer`（未看到 tunneled 标记） | `CRendererMediaCodecSurface`（surface 直出） |
| 播放推进 | **0.16×** | **1.00×**（每 4 秒 +4 秒，零停顿） |
| 取流均值 | 13.2 Mbps（峰值 143.6） | 63.1 Mbps（42→63 稳定爬升） |
| 进程 CPU | 均值 121% / 峰值 **244%** | — |
| `DequeueBuffer time out` | **137 次** | 0 |
| `DefaultLoadControl` 警告 | 0 | 0 |

Kodi 侧证据（`kodi.log`）：

```
CDVDVideoCodecAndroidMediaCodec::Open Testing codec: OMX.MS.DOLBY_VISION.DVHE.DTR.Decoder
  → error: profile not supported: 256
CDVDVideoCodecAndroidMediaCodec::Open Testing codec: OMX.MS.DOLBY_VISION.DVHE.STN.Decoder
  → error: profile not supported: 256
CDVDVideoCodecAndroidMediaCodec::Open Using codec: OMX.MS.DOLBY_VISION.DVHE.ST.Decoder
Instancing CRendererMediaCodecSurface
CRendererMediaCodecSurface::Configure
```

同一个 `DVHE.ST` 解码器：Kodi 拿 Surface 直出 → 1.00×；Entryway 这条路只有 0.16×，CPU 打到 2.4 核。
播放期间 `picture_mode` 由 9 变为 5（电视进了 DV 图像模式），说明电视侧 DV 通路是通的。

## 判断

不是网络（Entryway 起播前 20 秒就冲到 83–99 Mbps）、不是片源、不是电视硬件（Kodi 同解码器 1.00×）。
**问题在 Entryway 的 DV 渲染/上屏路径**：`DequeueBuffer time out` 137 次说明渲染端持续拿不到帧。

## 想确认

1. DV 片源是否走了 tunneled playback / 直接 Surface 输出？Kodi 走的是 `CRendererMediaCodecSurface`。
2. 对 `OMX.MS.DOLBY_VISION.*` 是否需要在 `MediaCodecVideoRenderer` 里显式启用 tunneled 模式（MTK 的 DV 解码器通常要求 tunneled）？
3. `DefaultRenderersFactory` 里是否可以考虑：DV 片源优先 tunneled + surface；失败再降到 copy 路径，而不是一开始就 software-fallback（见 issue 1）。

## 附件

- `20261118-203738_4k原盘缓冲.zip`（Entryway 段：20:38:20–20:44:30）
- Kodi 对照是本机实时采样（`Player.GetProperties` + `wlan0` 字节计数），需要原始 CSV 我可以补

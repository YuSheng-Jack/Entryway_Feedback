# [Bug] mpv 拿不到 Surface 只能软件拷贝；播放器反复重建导致黑屏 + 画面卡顿（声音正常）

## 环境

同 issue 1：MiTV-MFTR0 / MT9653 / 32 位 / Android 14 / Entryway 1.0.17 / Emby DirectPlay / Wi-Fi 6（RSSI −13，573 Mbps）。

片源：`hvc1.2.4.L153.90`，3840×1600@60，HEVC Main10，`range=1`（HDR），平均码率 16.6 Mbps。

## 现象

1. 播放中**黑屏一下，画面回来后持续卡顿，声音一直正常**；
2. mpv 内核在 4K60 10bit 片源上掉帧，且画面明显不是 10 bit 输出。

## 证据 A：mpv 没有 Surface，被迫走 ByteBuffer 拷贝

```
11-18 20:26:36.202 V mpv: [ffmpeg/video:error] hevc_mediacodec: Both surface and native_window are NULL
11-18 20:26:36.236 V mpv: [ffmpeg/video:v] hevc_mediacodec: Requesting P010 ByteBuffer output for the 10-bit stream
11-18 20:26:36.317 V mpv: [ffmpeg/video:v] hevc_mediacodec: MediaCodec started successfully: codec = OMX.MS.HEVC.Decoder, ret = 0
11-18 20:35:20.494 V mpv: [vd:v] Decoder format: 3840x1600 [0:1] nv12 bt.2020-ncl/bt.2020/pq/limited
11-18 20:35:25.227 I OpenEmbyMpvPlaybackEngine: mpv-decoder ... hwdec=mediacodec-copy codec=hevc pixels=nv12 vo=gpu
```

`Both surface and native_window are NULL` → 只能申请 `P010 ByteBuffer` → 实际落到 `hwdec=mediacodec-copy`
（解码器出帧后拷贝到 GPU）且 `pixels=nv12`（**10 bit 降为 8 bit**，源是 PQ/BT.2020）。

## 证据 B：播放器在反复重建（黑屏的直接来源）

```
11-18 20:26:36.586 I PlayerScreen: Stop snapshot engine=MPV playing=false clockMs=1333082
11-18 20:26:38.305 I ExoPlayerImpl: Init 82c1320
11-18 20:29:25.667 I EntrywayTier: Exo tier=HIGH requested=268435456 targetBytes=178956970
11-18 20:29:25.668 I ExoPlayerImpl: Init fa04548
11-18 20:29:26.576 I PlayerScreen: Stop snapshot engine=MPV playing=false clockMs=5149
11-18 20:29:27.704 I ExoPlayerImpl: Init 1d57a75
11-18 20:29:27.789 I ExoPlayerImpl: Release fa04548
11-18 20:29:33.076 I ExoPlayerImpl: Init 9a47d4d
11-18 20:29:33.502 I PlayerScreen: Stop snapshot engine=EXO playing=false clockMs=119908
11-18 20:29:33.504 I ExoPlayerImpl: Release 1d57a75
11-18 20:29:34.142 I ExoPlayerImpl: Init 1ef6299
```

- **8 秒内 3 次「Init → Stop → Release」**，每次都会重建视频链路（Surface/SurfaceView 被拆），对应观感就是黑屏一下
- 整段 6 分钟日志里累计 **16 次 `ExoPlayerImpl: Init`、8 次 `PlayerScreen: Stop snapshot`**
- 伴随 `Surface: freeAllBuffers: 7 buffers were freed while being dequeued!`

## 证据 C：同段一分钟内的渲染/解码计数

| 指标 | 20:29 这一分钟 |
|---|---|
| `OMX.MS.HEVC.Decoder: discardBuffer` | **447** |
| `RenderInspector: DequeueBuffer time out` | **218** |
| `MS_OMX_HEVCDEC: Error Code 0 0 N 0` | 6（成簇出现，见备注） |
| 进程 CPU 峰值 | 157–303% |

备注：`Error Code: 0 0 1/2/3/4/6 0` 总是**成簇**出现在拆/建解码器的瞬间（几十毫秒内），
更像是组件销毁时把错误表整体打印，**不建议当成独立故障**；主证据用上面三行计数。

## 想确认

1. mpv 分支能不能拿到 Surface/`native_window`？（拿不到就只能拷贝，4K60 必掉帧，10 bit 必降 8 bit）
2. 播放器为什么在播放中反复 Init/Release？是内部重试、还是解码失败触发重建？重建前是否有机会复用 Surface？
3. `MPV` → `EXO` 的一次切换里 `Stop snapshot engine=MPV playing=false` 是主动停止，日志里没有任何 `PlaybackException`，能否补充这条路径的原因日志？

## 附件

- `20261118-202549_v1_0_17-exo跳mpv.zip` → 6.5 MB，含 6 分钟完整日志（已脱敏）
- 关键时间窗：20:26:34–20:26:40、20:29:25–20:29:36

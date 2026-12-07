# [1.0.19] 长时间暂停后恢复，快进到缓冲范围外 → 完全不取流（0 Mbps，约 44 秒不建连接）

## 设备 / 版本

- 设备：xiaomi MiTV-MFTR0（小米 S Pro 系列，Android 14 / SDK 34 / armeabi-v7a，32 位）
- App：Entryway-TV **1.0.19**（versionCode 63）
- 播放内核：ExoPlayer / Media3 **1.10.1**
- 解码器：`OMX.MS.HEVC.Decoder`
- 缓冲：HIGH 档 `targetBytes=178,956,970`（170.7MB），界面显示 `60s/120s`，本次已缓冲 **108.8s**

## 片源

《两京十五日》S01E01，4K HEVC Main10 / 25fps / **12.8Mbps** / HDR Vivid（CUVA 005.1）/ EAC3 5.1，DirectPlay（无转码）。

## 现象

暂停 11 分 31 秒后恢复播放，播放约 15 秒，然后快进到**已缓冲范围之外**（缓冲只到 108.8s，快进目标 198.8s）：

- 画面停住，取流 **0**
- **约 44 秒内没有建立任何新的媒体 HTTP 连接**（wlan0 5 秒只有 11,123 字节 = 0.018 Mbps）
- 拖回缓冲内（约 109.8s）后，连接才恢复，播放正常

11 分 31 秒的暂停本身恢复是正常的（21:29:00 恢复，约 2 秒出第一帧）。问题出现在**恢复后快进到缓冲外**时。

## 时间线（2026-11-30，UTC+8）

| 时间 | 事件 |
|---|---|
| 21:17:20 | 起播（DirectPlay，4K HDR Vivid 12.8Mbps） |
| 21:17:29 | 暂停，位置 93.7s |
| 21:29:00.070 | 恢复播放（暂停 11m31s），首帧正常（约 2s） |
| 21:29:10.425 | 一次短暂的 pause/start（正常抖动） |
| 21:29:15.441-16.930 | **连续三次 seek**：AudioTrack pause/flush、MediaCodec flush+start ×3（两个解码器），之后停止 |
| 21:29:17-21:30:00 | **完全静默**：没有 socket、没有解码事件、没有错误日志；wlan0 仅 0.018 Mbps；Emby 位置停在 108.8s |
| 21:30:00.853 | 才出现第一组 `tagSocket`（新的 HTTP 连接） |
| 21:30:18 | 路由器侧首次看到新的 115 CDN 连接（16.7MB） |
| 21:30:46.795 | `PlayerScreen: Stop snapshot reason=reload` → 播放器被释放并重建（伴随 mali/EGL 分配报错） |
| 21:30:47.9 | 新解码器启动，播放恢复 |

## 日志摘录（已脱敏，完整文件见附件）

```
11-30 21:29:00.070 I/AudioTrack(15156): [MITVLOG][MITV-Audio] start(88): prior state:STATE_PAUSED
11-30 21:29:10.425 I/AudioTrack(15156): [MITVLOG][MITV-Audio] pause(88): prior state:STATE_ACTIVE
11-30 21:29:11.431 I/AudioTrack(15156): [MITVLOG][MITV-Audio] start(88): prior state:STATE_PAUSED
11-30 21:29:15.441 I/AudioTrack(15156): [MITVLOG][MITV-Audio] pause(88): prior state:STATE_ACTIVE
11-30 21:29:15.446 I/MediaCodec(15156): [0xd6ccac00]=== MediaCodec::flush ===
11-30 21:29:15.455 I/MediaCodec(15156): [0xd6ccac00]=== MediaCodec::start ===
11-30 21:29:15.456 I/MediaCodec(15156): [0xc350d000]=== MediaCodec::flush ===
11-30 21:29:15.464 I/MediaCodec(15156): [0xc350d000]=== MediaCodec::start ===
...（同样的 flush/start 在 21:29:16.6 和 21:29:16.8 又各来一轮）
11-30 21:29:16.930 I/AudioTrack(15156): [XIAOMI]{  545}[~AudioTrack][448] ~AudioTrack(90), releasing session id 545
            ← 从这里到 21:30:00.853 之间没有任何 player / socket 日志
11-30 21:30:00.853 D/TrafficStats(15156): tagSocket(107) with statsTag=0xffffffff, statsUid=-1
11-30 21:30:00.967 D/TrafficStats(15156): tagSocket(107) ...
...
11-30 21:30:46.204 E/mali_winsys(15156): [allocate_native_buffer(): 1888]Unable to get mapper or externalbuffer services!
11-30 21:30:46.204 E/mali_winsys(15156): [get_native_buffer(): 2734] allocate detile buffer fail!
11-30 21:30:46.204 D/skia    (15156): Could not create EGL image, err = (0x3003)
11-30 21:30:46.795 I/PlayerScreen(15156): Stop snapshot reason=reload engine=EXO playing=false clockMs=137594 ...
11-30 21:30:47.437 I/MediaCodec(15156): [0xd6ccac00]=== MediaCodec::init OMX.MS.HEVC.Decoder ===
11-30 21:30:47.914 I/AudioTrack(15156): [MITVLOG][MITV-Audio] start(96): prior state:STATE_STOPPED
```

播放器自己的信息面板（21:29:50 现场）：

```
缓冲 60s/120s · 已缓冲 108.8s
ExoPlayer / OMX.MS.HEVC.Decoder
4K HDR 10 HEVC Main 10 150 12.8 Mbps 25 fps
```

## 复现步骤

1. 播放任意 4K 剧集，等缓冲到约 100 秒（或看信息面板「已缓冲」到上限）
2. 暂停 10 分钟以上
3. 恢复播放，然后快进到**已缓冲范围之外**（例如从 100s 拖到 200s）
4. 现象：取流 0，约 44 秒不建连接；拖回缓冲内恢复

## 怀疑点 / 建议作者加日志

- **暂停恢复后，progressive-range 的 3 个 worker 是否还在运行？** seek 超出缓冲后，是否重新发起了 Range 请求？当前日志完全看不到 worker 的启停和 HTTP 请求。
- 21:29:15-16 的连续三次 `MediaCodec flush/start` 之后，播放器进入静默；直到 21:30:00 才建连接，21:30:46 又整体 `reload` 播放器。看起来像是 seek 后的重建路径没有接上取流。
- 21:30:46 的 `mali_winsys` / `EGL image` 分配失败可能是 reload 时的副作用，也可能是触发 reload 的原因，请一并看一下。
- 建议在 seek/reload 路径打印：`DataSource.open` 的目标 offset、worker 启动/停止、HTTP 状态码/耗时。

## 备注

- 同一晚 4K DV P7（《海洋奇缘2》64.5Mbps）和 4K60 DV P5（《敦煌英雄》40.4Mbps）播放均正常，排除解码器、带宽和 CDN 问题。
- 暂停 11 分钟本身恢复正常；问题只在「恢复后快进到缓冲外」时出现。

# [Bug] 首次打开默认走 mpv software-fallback，而同一秒前 Exo 已判定 capability=SUPPORTED

## 环境

- 设备：Xiaomi MiTV-MFTR0（小米电视 S Pro 75 Mini LED），MTK **MT9653**，纯 32 位（`ro.product.cpu.abilist=armeabi-v7a,armeabi`）
- 系统：Android 14（SDK 34）
- 客户端：**com.entryway.tv 1.0.17（versionCode 61）**，targetSdk 36
- 服务端：Emby 4.10.0.40，`PlayMethod=DirectPlay`（无转码）
- 网络：Wi-Fi 6，RSSI −13 dBm，Link speed 573 Mbps
- App 设置：性能模式「自动」（档位日志显示 `tier=HIGH`），缓冲大小未手改

## 现象

一部**从未播放过**的剧集，点开起播、全程未手动切换内核，结果**直接落在 mpv**；
播放器内手动切一次内核后变 Exo，且同一集用 Exo 播不卡。

## 关键日志（同一进程 pid=18041，同一部片）

```
11-18 20:35:14.652 I EntrywayTier: Exo tier=HIGH requested=268435456 targetBytes=178956970 bitrate=null
11-18 20:35:14.652 I ExoPlayerImpl: Init c4bcc8f
11-18 20:35:14.917 I EntrywayTier: Exo finalized requested=268435456 targetBytes=178956970 bitrate=16555774
11-18 20:35:14.996 I ExoPlayerImpl: Release c4bcc8f
11-18 20:35:16.998 I EntrywayTier: playback-info sources=1 requested=false hevc/3840x1600@60.0/range=1
11-18 20:35:17.003 I EntrywayTier: playback action=DIRECT reason=verified-hardware-profile-size-rate capability=SUPPORTED mime=video/hevc profile=main10 size=3840x1600@60.0
11-18 20:35:17.199 I OpenEmbyMpvPlaybackEngine: Light mpv renderer for GPU Mali-G52
11-18 20:35:17.203 I EntrywayTier: mpv tier=HIGH cache=MpvBudget(requestedBytes=268435456, totalBytes=247052288, aheadBytes=247052288, backBytes=0, ...)
11-18 20:35:17.234 I EntrywayTier: mpv software-fallback=true size=3840x1600@60.0 tier=HIGH
11-18 20:35:17.235 I OpenEmbyMpvPlaybackEngine: mpv-decoder session=146695494 ... positionMs=0
11-18 20:35:20.493 I OpenEmbyMpvPlaybackEngine: mpv-decoder event=hardware-decoding-selected count=1
11-18 20:35:20.494 V mpv: [vd:v] Decoder format: 3840x1600 [0:1] nv12 bt.2020-ncl/bt.2020/pq/limited
11-18 20:35:25.227 I OpenEmbyMpvPlaybackEngine: mpv-decoder ... hwdec=mediacodec-copy codec=hevc pixels=nv12 vo=gpu cacheSeconds=2.09
```

间隔 **231 ms**：`capability=SUPPORTED`（20:35:17.003）→ `mpv software-fallback=true`（20:35:17.234）。
说明不是「Exo 起播失败后回退」，而是**起播决策时直接选了软件回退分支**。

## 想确认

1. `mpv software-fallback=true` 的判定条件是什么？在 `action=DIRECT / capability=SUPPORTED` 时为何仍判需要软件回退？
   （是 32 位 ABI、RAM 阈值、4K60 特判，还是历史解码失败记录？）
2. 该判定是否会持久化？为什么手动切 Exo 后，下一次首发仍回到 mpv？
3. mpv 分支能否拿到 Surface？日志见下一条 issue：`Both surface and native_window are NULL` → 只能 `P010 ByteBuffer` → `mediacodec-copy` + `pixels=nv12`（10 bit 被降 8 bit）。

## 附件

- `20261118-203420_首次打开默认mpv.zip` → `SUMMARY.md` / `logcat_masked.txt` / `samples.csv`
- 时间点：电视时间 20:35:14–20:35:26（本机时钟与电视差 −3 s）

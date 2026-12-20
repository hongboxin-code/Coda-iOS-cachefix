# Coda 0.1.7 + 缓存完成后自动切本地文件播放

这个仓库只放补丁和云端编译流程，不含上游源码：构建时把 `Wow-CaiCai/Coda` 拉到固定提交、打上补丁再编。

- 上游提交：`1e8deb626ff2b2d270bd967a2a9e1c8f674b8c4c`（0.1.7）
- 补丁：`patch/coda-cache-to-local.patch`
- 产物：`Coda-iOS-0.1.7-cachefix-unsigned.ipa`（未签名），见 Actions 产物或 Releases 的 `ipa-latest`

## 补丁做了什么

边播边缓存写完整首歌之后，`StreamingAudioCacheWriter` 原来只是把文件提交进 `AudioCache`，没有任何回调；`PlayerService` 的播放源只在载入那一刻决定一次，于是当次播放会一直挂在在线流上，要等下次点开才命中缓存。

现在提交成功时回调 `onCommitted`，`PlayerService.streamCacheCompleted` 在当前播放位置静默切到缓存文件，之后的续播/重播都走本地。

## 为什么更快（只改实现，不改功能）

流式播放时，每首歌都要走 URLSession 拉流、把 AVFoundation 的加载请求翻成 HTTP Range、边播边往稀疏文件写盘，还会持续产生 `loadingRequest` 与 `loadedTimeRanges` 回调。缓存写完后切到 `file://`，这些全部消失：本地随机读、seek 立即响应、不再和封面解码抢磁盘 I/O，CPU 与唤醒次数随之下降。

功能、界面、听到的声音都没有变化，变的只是播放时数据从哪来：从「边拉边写」换成「刚写完的那份本地文件」。音乐是长时间连续播放的，所以这一项体现在整体流畅度上，而不只是某一处界面。

## 切换守卫

下列情况不切，避免出现可听见的断点（切换内部会重建播放条目）：

- 剩余不足 10 秒；
- 正在切音质、有拖动（pendingSeek）、AutoMix 交接中；
- 试听片段；
- 当前已经在放本地文件。

切换失败回退到在线加载；自动切换不弹提示（`announces: false`），只有用户主动切换才提示。

## 与上游的差异

只改两个文件：

- `Sources/Coda/Core/Player/PlayerService.swift`
- `Sources/Coda/Core/Player/StreamingAudioCacheWriter.swift`

这两个文件在上游 0.1.7 的 blob 为 `952f12e` 与 `05d0ff4`，与 `zhay1/Coda-Public` 的同名文件字节一致，因此补丁对两者通用。

## 安装

未签名 IPA 需自签：爱思助手（工具箱 › IPA 签名）、AltStore / SideStore、ESign 都可以。

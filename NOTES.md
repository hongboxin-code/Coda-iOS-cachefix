# Coda 0.1.7 + 缓存完成后自动切本地文件播放

这个仓库只放补丁和云端编译流程，不含上游源码：构建时把 `Wow-CaiCai/Coda` 拉到固定提交、打上补丁再编。

- 上游提交：`1e8deb626ff2b2d270bd967a2a9e1c8f674b8c4c`（0.1.7）
- 补丁：`patch/coda-cache-to-local.patch`
- 产物：`Coda-iOS-0.1.7-cachefix-unsigned.ipa`（未签名），见 Actions 产物或 Releases 的 `ipa-latest`

## 补丁做了什么

边播边缓存写完整首歌之后，`StreamingAudioCacheWriter` 原来只是把文件提交进 `AudioCache`，没有任何回调；`PlayerService` 的播放源只在载入那一刻决定一次，于是当次播放会一直挂在在线流上，要等下次点开才命中缓存。

现在提交成功时回调 `onCommitted`，`PlayerService.streamCacheCompleted` 在当前播放位置静默切到缓存文件，之后的续播/重播都走本地；快播完（剩余 <10 秒）、正在切音质、有拖动、AutoMix 交接、试听时跳过，切换失败回退到在线加载。

## 安装

未签名 IPA 需自签：爱思助手（工具箱 › IPA 签名）、AltStore / SideStore、ESign 都可以。

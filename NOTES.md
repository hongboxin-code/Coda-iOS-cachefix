# Coda 0.1.7 未签名 IPA（已退回打补丁之前）

这个仓库只放云端编译流程，**不含上游源码**：构建时把 `Wow-CaiCai/Coda` 拉到固定提交，直接编未签名的 IPA。

- 上游提交：`1e8deb626ff2b2d270bd967a2a9e1c8f674b8c4c`（0.1.7）
- 产物：`Coda-iOS-0.1.7-unsigned.ipa`（未签名），见 Actions 产物或 Releases 的 `ipa-latest`

## 当前状态

原先的「缓存完成后自动切到本地文件播放」补丁已**退回**，代码与安装包一致，均为上游 0.1.7 原样，没有任何修改。

退回原因：实测这个方案不够理想——切换瞬间会重建播放条目（`installResolvedAsset` 内部 `clearEngine`），在部分场景下能听到短暂断点；为避开断点而加的守卫（剩余 <10 秒、切音质、拖动、AutoMix 交接、试听）又让它在最需要的时候不生效，收益不稳定。

保留此仓库作为「干净基线」的未签名打包入口，后续如需尝试别的优化，可以在此基础上单独开分支。

## 想找回之前的补丁

历史里仍在，随时可取：

```sh
git log --oneline                     # 67098e5 / 1dcfc54 / d1b469c
git show 1dcfc54:patch/coda-cache-to-local.patch > /tmp/cache-to-local.patch
```

## 安装

未签名 IPA 需自签：爱思助手（工具箱 › IPA 签名）、AltStore / SideStore、ESign 都可以。

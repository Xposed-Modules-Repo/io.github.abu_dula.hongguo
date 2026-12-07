# ACE短剧标签

> 红果短剧观影标签增强 · 新版 libxposed API 102
> 宿主：红果免费短剧 `com.phoenix.read`
> 当前版本：v0.8.4 (98)

## 它做什么

看短剧时，把「这一集好不好看」变成所有观众的共同记忆——不屏蔽、不跳过、不修改宿主任何行为。

- **分享面板打标**：点分享即可对当前短剧投出「推荐 / 不推荐 / 反驳」
- **左上角他人评价**：刷到剧集时，左上角浮现其他观众的真实评价
- **内置标签库**：多选标签一键提交，不用手打
- **深浅色主题**：跟随系统，两套配色都单独调过
- **横屏铺满**：0.8.4 起全屏播放按屏幕比例铺满，不留黑边

## 安装

1. 设备已 Root，并安装 LSPosed（Modern API 102+）
2. 下载下方 Releases 里的 APK 安装
3. LSPosed 中启用模块，作用域勾选《红果免费短剧》`com.phoenix.read`
4. 强制停止并重开宿主

## 信息

| 项 | 值 |
|---|---|
| 模块 id | `ace-drama-tag` |
| applicationId | `io.github.abu_dula.hongguo` |
| minApiVersion / targetApiVersion | 102 / 102 |
| staticScope | false |

## 隐私

只展示用户主动提交的评价内容，不采集设备信息，不修改宿主播放与推荐逻辑。

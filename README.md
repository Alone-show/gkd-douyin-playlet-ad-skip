# 抖音短剧广告自动跳过（GKD 订阅）

抖音短剧播放到广告时，底部会出现「上滑继续观看短剧」。本订阅在提示出现后自动上滑一格，直接进入下一集，不用再手动划。

广告有强制观看时长时，读秒期间的上滑会被 App 拦下；规则每 1.5 秒重试一次，读秒一结束就划走，不会多划一集。

## 订阅地址

```
https://raw.githubusercontent.com/Alone-show/gkd-douyin-playlet-ad-skip/main/gkd.json5
```

GKD → 订阅 → 右上角 `+` → 输入上面的链接。

## 适用范围

| 项 | 值 |
| --- | --- |
| 应用 | 抖音 `com.ss.android.ugc.aweme` |
| 界面 | `com.ss.android.ugc.aweme.playlet.videodetail.PlayletVideoPlayActivity` |
| 触发条件 | 可见节点文本为「上滑继续观看短剧」或「上滑继续看短剧」 |
| 动作 | 从屏幕 (0.5W, 0.7H) 上滑到 (0.5W, 0.3H)，200ms |
| 实测环境 | 抖音 40.7.0 / Android 17（vivo V2419A）+ GKD 1.13.2 |

## 更新

1. 修改 `gkd.json5`；
2. 把 `gkd.json5` 和 `gkd.version.json5` 里的 `version` 同时 +1（GKD 只在新版本号更大时替换旧订阅）；
3. 提交并 push，随后在 GKD 里刷新订阅（或等自动检查更新）。

`gkd.version.json5` 只包含 `id` 和 `version`，用于轻量检查更新，不下载完整订阅。

## 已知限制

- 广告读秒未结束时上滑会被 App 忽略，属预期行为；规则会重试。
- 如果某类广告播完后直接自动续播、根本不出现上滑提示，本规则不会触发。
- 横屏全屏播放若走别的 Activity，需要在组上补 `activityIds`。
- 未覆盖抖音极速版 `com.ss.android.ugc.aweme.lite`。
- 和别的订阅里「刷到推广视频时上滑」这类规则可能叠加；若出现一次划两格，先停用重复的那一组。
- 规则组默认启用；如与其它规则冲突，可在 GKD 里单独关闭。

## 免责声明

仅供个人学习与研究使用，使用风险自负。

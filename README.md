# 个人自用 GKD 订阅

基于 [Lin-arm/GKD_subscription](https://github.com/Lin-arm/GKD_subscription) **v658** 精简的个人自用订阅。

## 订阅链接

```txt
https://raw.githubusercontent.com/<你的GitHub用户名>/<仓库名>/main/gkd.json5
```

GKD → 订阅 → 右下角 `+` → 粘贴链接导入。默认只开启「开屏广告」，其他类别按需开启，不要全部打开。

## 相对原版的改动

| 项目 | 原版 | 本订阅 |
| --- | --- | --- |
| 应用数 | 1021 | 949 |
| 规则组 | 2567 | 2226 |
| 规则条目 | 4035 + 26 旧格式 | 3610 + 25 旧格式 |
| 文件大小 | 1.42 MB | 1.01 MB |

- **移除订阅自动更新**：删除 `checkUpdateUrl`、`supportUri`，不再依赖 `gkd.version.json5`，导入后不会自动联网检查更新。
- **移除全部外部链接**：删除 `exampleUrls`、`snapshotUrls`、`excludeSnapshotUrls` 共 5852 处，规则不引用任何在线快照。
- **移除更新部分**：「更新提示」分类项、243 个应用规则组、1 个全局组，以及 6 个自动跳转/进入更新页面的功能组。
- **移除高危功能类规则 91 组**：自动支付/面容支付、免密开通、自动安装 APK、无视风险安装、删除订单、勾选云端删除、自动登录与授权、USB/无线调试、屏幕共享、远程协助、自动处方、自动确认删除等。
- 保留「关闭自动更新提示」「不开启自动更新」等安全向规则。

## 如何更新

修改规则后把顶部 `version` 加 1，在 GKD 订阅页下拉刷新即可。因为已移除 `checkUpdateUrl`，GKD 不会自动检查更新。

如果以后想恢复自动更新，重新加上：

```json5
checkUpdateUrl: './gkd.version.json5',
```

并额外提交一个 `gkd.version.json5`（包含 `version`、`versionCode` 等字段）。

## 已知问题（原版遗留）

- 25 个规则组的 `rules` 仍是旧版字符串格式，可能不会生效。
- 3 个「壳 App」占位组的 `rules` 为 `[{}]`，没有实际规则。
- 1 个组（`com.kmxs.reader`）的 `rules` 是对象而非数组，可能被 GKD 忽略。
- 「开屏广告-全局」选择器较宽泛，个别 App 可能误点，可在 GKD 中单独关闭该全局组。

## 来源与声明

- 规则来源：[Lin-arm/GKD_subscription](https://github.com/Lin-arm/GKD_subscription)，其上游依次为 [AIsouler/GKD_subscription](https://github.com/AIsouler/GKD_subscription)、[gkd-kit/subscription](https://github.com/gkd-kit/subscription)。
- 原仓库未提供 LICENSE，并注明「仅供学习交流使用」「禁止在国内平台传播」。
- 本仓库仅为个人自用备份与裁剪，请勿公开传播或用于商业用途；若要公开仓库，请自行评估原作者的声明与版权要求。
- 规则仅供学习交流，使用风险自负。

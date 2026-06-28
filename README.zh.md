# ccswitch-hud

> **CC Switch + HUD** — Claude Code 状态栏插件，实时显示 CC Switch 当前提供商、模型名称、账户余额。点击提供商名称即可跳转充值。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 效果预览

```
「DeepSeek」· v4-pro · API剩余使用量 ██████████░░ 30.6% · 余额 ¥29.45 (≈ 6.63M tokens)
Context █████░░░░░ 45% · Usage ██░░░░░░░░ 25%
```

| 元素 | 说明 |
|------|------|
| `「DeepSeek」` | **可点击超链接**（OSC 8），Ctrl+Click 跳转充值页面 |
| `v4-pro` | 当前活跃模型名称 |
| `API剩余使用量 ██░░` | 青色进度条，满值为用户设定的预算金额 |
| `余额 ¥29.45` | 实时余额，支持 USD / CNY 自动适配 |
| `(≈ 6.63M tokens)` | 根据余额、实时汇率和模型定价，折算为可购买 token 数（保留 3 位有效数字） |
| Context / Usage 行 | 来自 claude-hud 原版，完整保留 |

## 功能特性

- **实时余额查询**：自动从 CC Switch 数据库读取 API Key，调用厂商官方 API 查询余额
  - ✅ DeepSeek
  - ✅ Kimi / Moonshot
  - ✅ SiliconFlow
  - ✅ OpenRouter
  - ⚠️ 智谱 GLM / 阿里百炼 / MiniMax（无公开 REST API，显示「余额请查看控制台」）
- **实时汇率换算**：3 级降级（open.er-api.com → jsDelivr CDN → 硬编码 7.0），4 小时缓存，无需 API key
- **Token 折算**：内置各厂商最新定价表（2026 年 6 月版）+ 实时汇率，精确计算余额可购买 token 数
- **预算进度条**：首次使用强制设置预算满值（如 100 元），青色进度条直观显示额度剩余比例
- **完整 claude-hud 功能**：Context 进度条、Usage 用量、Tool 活动、Agent 状态、Todo 进度、Git 分支等全部保留
- **安全设计**：API Key 仅从 CC Switch 本地数据库读取，仅在内存中持有，仅向厂商官方 API 域名发起 HTTPS 请求，**禁止写入任何文件**

## 系统要求

- Claude Code v1.0.80+
- Node.js 18+（Windows 需 Node.js LTS）
- CC Switch 桌面版（本地运行中）

## 安装

### 方式一：本地安装（离线）

1. 将 `ccswitch-hud-plugin` 文件夹复制到：

   ```
   ~/.claude/plugins/cache/claude-community/ccswitch-hud/0.1.0/
   ```

2. 打开 Claude Code，运行：

   ```
   /ccswitch-hud:setup
   ```

3. 重启 Claude Code

### 方式二：从 GitHub 安装（待发布）

```bash
claude /plugin install ccswitch-hud
```

## 首次使用

重启 Claude Code 后，HUD 第一行会显示：

```
「DeepSeek」· v4-pro · 请运行 /ccswitch-hud:set-budget <金额> 设置预算
```

运行命令设置预算满值（进度条的参照值）：

```
/ccswitch-hud:set-budget 100
```

设置后，进度条立刻生效：

```
「DeepSeek」· v4-pro · API剩余使用量 ██████████░░ 30.6% · 余额 ¥29.45 (≈ 6.63M tokens)
```

## 命令

| 命令 | 功能 |
|------|------|
| `/ccswitch-hud:setup` | 一键安装 statusLine 配置 |
| `/ccswitch-hud:configure` | 配置显示选项 |
| `/ccswitch-hud:set-budget <金额>` | 设置余额进度条满值（如 `100` 表示 100 元） |

## 配置

配置文件位置：`~/.claude/plugins/ccswitch-hud/config.json`

```json
{
  "language": "zh",
  "display": {
    "showCcswitch": true,
    "ccswitchShowTokens": true,
    "ccswitchBudget": 100
  }
}
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `language` | `"zh"` | 语言（`zh` ↔ `en`） |
| `display.showCcswitch` | `true` | 是否显示 ccswitch 信息行 |
| `display.ccswitchShowTokens` | `true` | 是否显示 Token 折算数 |
| `display.ccswitchBudget` | `null` | 余额进度条满值（`null` 时强制提示设置） |
| `display.ccswitchLowBalanceThreshold` | `10` | 余额低于此值时数字变红 |
| `display.ccswitchBalanceCacheMs` | `30000` | 余额缓存时间（毫秒） |

> **提示**：claude-hud 原有的全部配置项同样可用（`showProject`、`showContextBar`、`showTools` 等），详见 [claude-hud 文档](https://github.com/jarrodwatts/claude-hud)。

## 支持的厂商

| 厂商 | 余额 API | 充值链接 |
|------|---------|----------|
| **DeepSeek** | ✅ REST | `platform.deepseek.com/top_up` |
| **智谱 GLM** | ⚠️ 无公开 API | `open.bigmodel.cn/usercenter/proxy-mgmt` |
| **阿里百炼** | ⚠️ 无公开 API | `dashscope.console.aliyun.com/overview` |
| **MiniMax** | ⚠️ 无公开 API | `platform.minimaxi.com/user-center/basic-information/accountInfo` |
| **Kimi / Moonshot** | ✅ REST | `platform.moonshot.cn/console/billing` |
| **SiliconFlow** | ✅ REST | `cloud.siliconflow.cn/account/balance` |
| **OpenRouter** | ✅ REST | `openrouter.ai/credits` |

## 架构

```
CC Switch（桌面客户端）
  └── ~/.cc-switch/
        ├── cc-switch.db（SQLite）
        │     ├── providers 表 — name, settings_config（含 api_key, model 等）
        │     └── model_pricing 表 — 各模型输入/输出价格
        └── settings.json — 当前活跃 Provider UUID
              │
              ▼
ccswitch-hud（statusLine，每 ~300ms 刷新一次）
  ├── db-reader.js        — 解析 SQLite（纯 JS 文本匹配，零原生依赖）
  ├── balance.js          — REST API 余额查询（仅向白名单域名发起 HTTPS）
  ├── exchange-rate.js    — 实时汇率（3 级降级，免 key）
  ├── pricing.js          — 内置定价表 + Token 折算
  └── render/lines/ccswitch.js — OSC 8 超链接 + 青色进度条渲染
```

## 常见问题

**Q: 为什么智谱 / 百炼 / MiniMax 显示"余额请查看控制台"？**

A: 这些厂商没有公开的 REST 余额查询 API。你仍然可以点击提供商名称跳转充值页面，但余额需要登录控制台手动查看。

**Q: 进度条没有出现？**

A: 首次使用需要运行 `/ccswitch-hud:set-budget <金额>` 设置预算满值。

**Q: 切换提供商后余额不更新？**

A: HUD 每 ~300ms 自动刷新一次，切换提供商后几乎立刻就能看到新提供商的信息。

**Q: 余额金额为什么会变红？**

A: 余额低于 `ccswitchLowBalanceThreshold`（默认 10 元 / 美元）时会变红提醒。

**Q: API Key 会泄漏吗？**

A: 不会。Key 仅从 CC Switch 本地数据库读取到内存，仅向各厂商官方 API 域名发起 HTTPS 余额查询请求，不写入任何文件，不打印到任何日志。

**Q: 会影响 claude-hud 原有功能吗？**

A: 不会。ccswitch-hud 是 claude-hud（v0.3.0）的超集，所有原有功能完整保留。

## License

MIT — 基于 [claude-hud](https://github.com/jarrodwatts/claude-hud)（Jarrod Watts, MIT License）

## 鸣谢

- [claude-hud](https://github.com/jarrodwatts/claude-hud) — 优秀的 Claude Code HUD 插件
- [CC Switch](https://github.com/farion1231/cc-switch) — 跨平台 AI CLI 配置管理工具
- [open.er-api.com](https://open.er-api.com) — 免费汇率 API

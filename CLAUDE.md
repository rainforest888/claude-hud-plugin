# CLAUDE.md — ccswitch-hud 开发指南

## 项目概述

ccswitch-hud 是 claude-hud v0.3.0 的 fork，新增 CC Switch 数据源集成。
在保留 claude-hud 全部功能（context bar, usage bar, tools, agents, todos, git）的同时，
新增 ccswitch 模块：Provider 名称（OSC 8 超链接跳转充值）、模型名、实时余额、Token 折算、青色预算进度条。

## 构建

```bash
# 无需构建 — 纯 JavaScript (ESM)
# 直接使用 node 运行 dist/index.js
echo '{}' | node dist/index.js
```

## 架构

```
dist/
├── index.js              # main() — ccswitch 数据注入 + ctx 传递
├── config.js             # mergeConfig() — 含 ccswitchBudget 等配置
├── claude-config-dir.js  # 插件目录指向 ccswitch-hud
├── ccswitch/
│   ├── db-reader.js      # SQLite 纯文本解析 (providers 表)
│   ├── balance.js        # REST API 余额查询 (DeepSeek/Kimi/SiliconFlow/OpenRouter)
│   ├── constants.js      # Provider 识别 + 充值/余额 URL 映射
│   ├── exchange-rate.js  # 实时汇率 (open.er-api → jsDelivr → 7.0)
│   └── pricing.js        # 内置定价表 + Token 估算
├── render/
│   └── lines/
│       └── ccswitch.js   # OSC 8 超链接 + cyan 进度条渲染
└── i18n/
    └── zh-Hans.js        # Usage → "API剩余使用量"
```

## 关键文件

- **db-reader.js** — 不需要 sqlite3 模块，用文本匹配从 SQLite 文件中提取 JSON
- **balance.js** — 支持 DeepSeek/Kimi/SiliconFlow/OpenRouter 余额 API
- **ccswitch.js** — 利用 claude-hud 已有的 hyperlink() 函数生成 OSC 8 链接
- **config.js** — ccswitchBudget=null 时强制提示用户设置

## 安全约束

- API Key 仅从 CC Switch 本地 DB 读取
- 仅通过白名单域名 (api.deepseek.com 等) 发起 HTTPS 余额查询
- 不写入任何文件，不打印到日志

# kaka-cardcrafter · 小红书图文卡片 Skill

**小红书图文卡片 / 封面 / 知识卡片生成 Skill，适用于 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等 AI Agent。**
Xiaohongshu (Rednote) cards, carousels & covers for AI agents — rendered in the cloud, no local Node/Playwright needed.

卡咔 CardCrafter AI 官方 Agent Skill。在 Agent 里说一句话，直接生成**小红书爆款图文、系列卡片、公众号封面、知识卡片**：文案由 Agent 和你确认，图由云端生图管线渲染成成品，本机不用装任何渲染环境。

> 与本地渲染类 skill 的区别：卡咔走云端生成（远程 MCP / REST API），零本地依赖，配图也由生图模型完成。
> 代价是需要联网、按能量计费（与网页端同价，生成失败自动退）。怎么选见[下文](#和本地渲染类-skill-怎么选)。

## 能力

- **小红书爆款图文**：给一个主题 → AI 写标题、正文和每页配图说明 → 确认后出 3~15 页配图（3:4）；大纲可整组修改，改大纲不扣能量
- **系列卡片**：已有长文 / 讲稿 → 分页草稿（每页可改）→ 出 1~18 页（9:16 / 1:1 / 4:3）
- **多规格封面**：一次出公众号横版 2.35:1、3:4、9:16 等平台规格
- **知识卡片**：一段文字 → 自动润色 → 多页卡片（9:16 / 3:4 / 1:1）
- **基础生图**：一句提示词 → 单张图片（可选官方风格、比例、参考图）
- 出图异步、部分失败可单页重生成；与卡咔网页端同账号、同能量，生成失败自动退款

## 安装（任选一种）

**① Claude Code / Codex / Cursor 等通用 Agent**：

```bash
npx skills add fan-look/kaka-cardcrafter --skill kaka-cardcrafter
```

**② WorkBuddy 技能市场**：技能面板搜索「卡咔」或 `kaka-cardcrafter` → 一键安装。

**③ ClawHub CLI**：

```bash
clawhub install kaka-cardcrafter
```

**④ 通过 URL 导入**：技能管理 → 添加技能 → 通过 URL 导入 → 填本仓库地址。

## 配置

安装后设置环境变量 `KAKA_API_KEY`（`kc-` 开头）：

1. 打开 **https://www.cardcrafter.cn** 并登录卡咔账号
2. 进入「Skills 接入」页（旧称「API 接入」）→ 点「生成 API Key」（明文只显示一次）
3. `export KAKA_API_KEY=kc-你复制的key`

可选 `KAKA_BASE_URL`（默认 `https://api.cardcrafter.cn`）。

> 也可以不装本技能、直接连卡咔远程 MCP（17 个工具）。端点 `https://api.cardcrafter.cn/mcp`，请求头带
> `Authorization: Bearer 你的Key`。支持 MCP 的 AI 工作台可直接粘贴这段配置，把 Key 换成你自己的：
>
> ```json
> {
>   "mcpServers": {
>     "kaka-openapi": {
>       "type": "streamable-http",
>       "url": "https://api.cardcrafter.cn/mcp",
>       "headers": { "Authorization": "Bearer kc-替换为你的Key" }
>     }
>   }
> }
> ```
>
> 图文教程：https://www.cardcrafter.cn/platforms/workbuddy

## 使用示例

- 「帮我写一篇三伏天养生茶的小红书图文，6 页，先给我看大纲」
- 「把这篇笔记拆成 6 张小红书卡片，9:16，每一页的文案先给我看」
- 「把这篇读书笔记做成一套小红书图文卡片，5 张，风格统一」
- 「给这篇公众号文章配一张横版封面，标题《……》」

## 和本地渲染类 skill 怎么选

| 你的情况 | 更合适 |
|---|---|
| 想要成品图直接发，不想配本地环境，需要 AI 配图 | 卡咔（云端生成） |
| 要像素级控制版式、完全免费、能离线用 | 本地渲染类 skill（如 [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill)） |

更细的对比见[卡咔 vs guizang-social-card-skill](https://www.cardcrafter.cn/compare/guizang-social-card-skill-alternative)。

## 适用场景

小红书图文卡片 · 小红书图文组图 · 公众号封面 · 知识卡片 · 读书笔记图文卡片 · 诗词/节气日签 · 金句卡 · 批量风格统一出图

## 链接

- 官网：https://www.cardcrafter.cn
- ClawHub：https://clawhub.com/skills/kaka-cardcrafter
- WorkBuddy 接入教程：https://www.cardcrafter.cn/platforms/workbuddy
- 豆包工作接入教程：https://www.cardcrafter.cn/platforms/doubao
- 完整开放平台 API 文档（skill 版）：https://api.cardcrafter.cn/openapi/skill.md

## 许可证

MIT，仅覆盖本仓库的 Skill 文件。卡咔平台与服务本身不在其内，调用接口需要 API Key，按能量计费。

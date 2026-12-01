# 一菲AI · 实战 AI 效率 Skill 总纲仓 (`yifei-ai-skills`)

欢迎来到 **一菲AI** 的官方开源 Skill 仓库！

这里持续收录我们在 AI 短视频创作、零成本工作流、办公提效与自动化实践里**亲测跑通、拿来就能用**的实用 Skill。每发布一期新视频，我们都会把对应的免费引流版 Skill 和避坑指南同步更新到这里。

> **适配工具**：Claude Code、Codex、Cursor、Antigravity 等所有主流支持 `SKILL.md` 的 AI 助手。

---

## 📦 已上架免费 Skill 目录

| Skill 名称 | 一句话作用 | 成本说明 | 适用人群 | 目录 |
|---|---|---|---|---|
| **`yifei-colabflow`** | 用 Google AI Pro 自带额度（Flow 1,000 积分/月 + Colab 200 单元/月），**零本地剪辑软件、额外花费 ¥0** 全自动生成「主角不跑脸 + 自然中文旁白 + 毫秒级中文字幕」电影感短片 | 额外人民币 **¥0**（实测 3 镜 21.5 秒短片仅耗 30 Flow 积分 + 0.05 Colab 单元） | 已有 Google AI Pro 订阅、想 0 成本出动画短片的新手与自媒体创作者 | [skills/yifei-colabflow](./skills/yifei-colabflow) |

---

## 🚀 30 秒安装用法（零代码，直接发给你的 AI 助手）

把下面这句话直接发给你的 AI 助手即可：

> 帮我安装 `https://github.com/wangheather662-cmd/yifei-ai-skills` 仓库里的 `skills/yifei-colabflow` Skill。如果我本机还没装 `google-colab-cli` 和 `gflow-cli`，请按 `README.md` 一步步帮我装好、执行 `gflow telemetry off` 关闭遥测，并引导我完成本人 Google 账号授权。

装好后，以后做短片只需要说一句人话，例如：
- `用 yifei-colabflow 帮我做一个深夜雨天、橘猫在暖灯小店挂牌迎客的 22 秒配音字幕短片。`

---

## 🤝 开源协议与致谢

- 本仓库根协议采用 **MIT License**。
- `skills/yifei-colabflow` 基于开源项目 [`Yinmu/dunseek-colabflow-skill`](https://github.com/Yinmu/dunseek-colabflow-skill)（MIT License, Copyright (c) 2026 Yinmu）二创增强，完整保留原版 MIT 许可声明，并补充了一菲AI 亲测实录、中文保姆级排错（`--timeout 300`、`PyAV/CUDA → FFmpeg 纯 PCM + CPU int8`）与交付质检清单。

---

## 🌟 更多一菲AI 实战资源

- 关注 **一菲AI**（小红书 / 抖音「一菲AI版」/ 微信视频号「一菲AI版」），视频评论区扣对应关键词即可领取配套保姆级图文教程与进阶实操工具包。
- 如果这个仓库帮到了你，欢迎点一颗右上角的 **⭐ Star** 支持我们持续更新！

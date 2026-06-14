# Human-Readable AI

**让 AI 输出的中文内容对人类友好** — 基于研究的 Claude Code 格式化 skill。

## 是什么

一份 AI 输出格式化指南，通过 Claude Code skill 机制自动注入，引导模型生成层次分明、可扫描、人读友好的中文 Markdown 内容。

研究来源：Plain Language 国际标准（US Plain Writing Act、UK Plain English Campaign）、中文排版国标（GB/T 15834-2011、W3C CLReq）、认知科学（Cowan 工作记忆、Mayer 多媒体学习、Sweller 认知负荷）、金融写作实践（Minto 金字塔原理、Bloomberg Way、MECE 法则）、眼动追踪研究（NN Group、Weinreich、Pirolli 信息觅食理论）。

## 解决什么问题

- ①②③ 内联序号 → Markdown 有序/无序列表
- 大段文字无层次 → 标题导航 + 一段一意
- 数据对比不用表格 → 表头标注单位的对比表
- 关键信息淹没 → 战略性加粗 + 多层入口
- 中英文标点混用 → 全角标点 + 中西文间距
- AI 腔空洞词 → 具体数据替代模糊形容词

## 安装

```bash
cd ~/.claude/projects
git clone <repo-url> human-readable-ai

# 让 Claude Code 自动加载
mkdir -p ~/.claude/skills/human-readable-ai
cp CLAUDE.md ~/.claude/skills/human-readable-ai/CLAUDE.md
```

## 适用范围

虽然最初为投资分析报告设计，格式化规则适用于任何需要结构化 Markdown 输出的中文 AI 对话：
- 投资 / 行业分析报告
- 技术调研 / 竞品分析
- 会议纪要 / 项目总结
- 教学材料 / 知识科普

## License

MIT

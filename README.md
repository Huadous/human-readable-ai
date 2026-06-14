# Human-Readable AI

<p align="center">
  <strong>让 AI 输出的中文内容对人类友好。</strong><br>
  一份基于学术研究的 Claude Code 格式化技能，引导模型生成层次分明、可扫描、人读友好的中文 Markdown 内容。
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/platform-Claude%20Code-blue" alt="Platform: Claude Code"></a>
</p>

---

## 动机

AI 生成的中文长文普遍存在可读性问题：

| 问题 | 表现 | 本技能的对策 |
|------|------|-------------|
| **序号混乱** | ①②③④⑤ 内联序号，难以扫读 | Markdown 有序/无序列表 |
| **缺乏层次** | 大段文字堆砌，无标题导航 | `##`/`###` 标题体系，一段一意 |
| **弃用表格** | 有数据对比却用散文描述 | 表头标注单位的对比表格 |
| **重点淹没** | 关键结论与背景信息同等权重 | 战略性加粗 + 多层入口设计 |
| **标点混用** | 中英文标点随意切换 | 全角标点 + 中西文间距规范 |
| **AI 腔** | 空洞总结、过度转折、模糊形容词 | 具体数据替代，冗余词裁剪 |

这些问题并非审美偏好——研究表明，读者仅阅读页面 **20-28%** 的文字，**79%** 的用户只扫描不阅读，前 **10 秒** 决定去留。对于投资分析、行业研究等内容，糟糕的排版直接导致信息传达失败。

## 研究基础

本技能综合了六个研究维度的发现，详见 [`RESEARCH.md`](./RESEARCH.md)：

| 维度 | 关键来源 |
|------|---------|
| **Plain Language** | US Plain Writing Act、UK Plain English Campaign、SEC Plain English Handbook |
| **中文排版** | GB/T 15834-2011、W3C Chinese Layout Requirements |
| **信息设计** | Tufte 数据展示、Mayer 多媒体学习原则、Cowan 工作记忆模型 |
| **金融写作** | Minto 金字塔原理、The Bloomberg Way、MECE 法则 |
| **AI 输出质量** | Anthropic 提示工程研究、格式漂移修复、可读性对比实证 |
| **可扫描性** | Nielsen Norman Group 眼动追踪、Pirolli 信息觅食理论 |

## 安装

本技能通过 Claude Code 的 `~/.claude/skills/` 目录自动加载。

```bash
# 克隆项目
git clone <repo-url> ~/.claude/projects/human-readable-ai

# 注册为 Claude Code 技能
mkdir -p ~/.claude/skills/human-readable-ai
cp ~/.claude/projects/human-readable-ai/CLAUDE.md ~/.claude/skills/human-readable-ai/
```

无需额外配置。Claude Code 启动时自动发现并加载所有 skill。

## 在项目中声明依赖

在你项目的 `skills/CLAUDE.md` 中注明：

```markdown
| 技能 | 来源 | 说明 |
|------|------|------|
| **human-readable-ai** | 全局 skill | 中文 AI 输出可读性格式化 |
```

该技能会作为系统提示词注入到所有 Claude Code 对话中，引导模型遵循格式化规范。

## 项目结构

```
human-readable-ai/
├── CLAUDE.md       # 运行时技能文件（97 行），注入到 Claude Code
├── RESEARCH.md     # 完整研究归档（226 行），六个维度的发现与参考文献
├── README.md       # 本文件
└── LICENSE         # Apache 2.0
```

## 适用范围

虽然最初为投资分析场景设计，格式化规则适用于任何需要结构化 Markdown 中文输出的 AI 对话：

- 投资 / 行业分析报告
- 技术调研 / 竞品分析
- 会议纪要 / 项目总结
- 教学材料 / 知识科普

## 贡献

欢迎通过 Issue 和 Pull Request 贡献改进：

1. 阅读 [`RESEARCH.md`](./RESEARCH.md) 了解现有研究基础
2. 提出新规则时附上研究依据或实证来源
3. 保持 CLAUDE.md 在 120 行以内（控制 token 开销）

## License

Licensed under the Apache License, Version 2.0.

Copyright (c) 2025 Human-Readable AI contributors.

You may obtain a copy of the License at <http://www.apache.org/licenses/LICENSE-2.0>.

Unless required by applicable law or agreed to in writing, this work is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations.

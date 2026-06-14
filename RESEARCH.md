# Human-Readable AI — 研究归档

本文档记录 CLAUDE.md 背后引用的全部研究依据，按维度分类。用于后续迭代参考和交流用。

---

## 一、Plain Language（简明语言）

### 来源
- US Plain Writing Act (2010)：联邦机构公文必须清晰易读
- UK Plain English Campaign：15-20 词/句，80-90% 主动语态，用"你""我们"直接对话，避免名词化
- SEC Plain English Handbook：三层信息披露框架
- Nielsen Norman Group 低读写能力用户研究（2005）

### 核心发现
1. **倒金字塔结构**：结论先行 → 影响 → 证据 → 背景。每层（全文→章节→段落）都适用。即使读者不读完，也能获取核心信息。
2. **Flesch-Kincaid 可读性公式不可靠**：与人类可读性判断的 Pearson 相关系数仅 0.16（2025 年研究）。Dale-Chall（0.37）和 Coleman-Liau（0.36）稍好。现代 LLM（Llama 3.3 70B: 0.56）显著超越传统公式。目标：公众 8 年级水平，高风险人群 6 年级。
3. **渐进披露（Progressive Disclosure）**：摘要→正文→附录，最多两级展开。每层独立可用。
4. **为低读写用户优化也惠及高读写用户**：NNG 研究显示任务成功率从 46%→82%（低读写）和 68%→93%（高读写），任务时间从 22.3 分钟降至 9.5 分钟。

### 具体规则
| 规则 | 说明 |
|------|------|
| 句长控制 | 平均 15-20 词，不超过 25 词 |
| 一段一意 | 首句即要点，3-5 句为一段 |
| 主动语态 | 80-90% 主动动词 |
| 删除冗余词 | in order to→to, due to the fact that→because, utilize→use |
| 避免名词化 | "讨论了 X"而非"就 X 进行了讨论" |
| 正面表述 | 说是什么，不说不是什么 |
| 具体示例 | "假设投资者 Alice 买入 100 股……"而非"在股东收购股权的情况下……" |
| 对话式写作 | 用日常用语（buy 非 purchase，help 非 assist） |
| 避免比喻语言 | "drive change""going forward""leverage"过于模糊且具文化特定性 |
| 行宽 50-70 字符 | 单列布局，避免全大写，避免两端对齐 |

---

## 二、Chinese Typography（中文排版）

### 来源
- GB/T 15834-2011：中华人民共和国标点符号用法国家标准
- W3C Chinese Layout Requirements (CLReq)：中文排版国际规范
- W3C Chinese Layout Gap Analysis：浏览器中文排版支持缺陷分析
- 中文数字阅读行为研究（微信阅读 vs 纸本阅读对比实验）

### 核心发现
1. **全角标点是强制规范**：中文必须使用全角标点（，。、；：？！），省略号六点（……），破折号两字线（——）。
2. **中文没有斜体传统**：强调使用着重号（着重号）或黑体加粗。中文也无需字间距——字符设计就是无缝方块。
3. **最佳行宽**：纯中文 42-48 字/行，中英混排 70-75 字符/行。行高 1.6-1.8 倍字号（中文需比英文更高的行高，因为汉字填满 em 方块）。
4. **中西文混排间距规则**：中文与英文/数字之间插入空隙。"在 GitHub 上"非"在GitHub上"，"花了 5000 元"非"花了5000元"。例外：°和%（90°、15%）。
5. **中文读者行为与西方不同**：从左上角进入页面（非中心），比西方读者更认真阅读正文，偏好高信息密度（约 2× 内容/屏），强烈偏好红色而非粗体标注关键词。
6. **字体栈**：拉丁字体在前，中文字体在后。推荐：`-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif`。
7. **配色**：避免纯黑（#000）纯白（#FFF）。推荐暖灰底（#fafafa）+ 暖灰字（#1d1d1f），减轻 CJK 字符密集排列的视觉疲劳。

### 具体规则
| 规则 | 说明 |
|------|------|
| 行宽 | 中文 42-48 字/行，混排 70-75 字符 |
| 行高 | 正文 1.6-1.8×，标题 1.0-1.2× |
| 字号 | ≥14px（16px 更佳） |
| 中西间距 | 中文与英文/数字间留空（°和%例外） |
| 标点 | 全角标点，顿号（、）用于列举，六点省略号，两字线破折号 |
| 强调 | 红字（#C00000）标注关键词优于粗体 |
| 标题 | 宋体粗体（主标题）、黑体（二级）、仿宋（三级） |
| 首行缩进 | 正文 2em，非空行分段落 |
| 对齐 | 两端对齐（text-align: justify） |
| 移动端 | 最小 14px，text-size-adjust: none |

---

## 三、Information Design（信息设计）

### 来源
- Edward Tufte：数据墨比（data-ink ratio）
- Ben Shneiderman：信息可视化 Mantra（"Overview first, zoom and filter, then details-on-demand"）
- Gestalt 心理学原理（Moore & Fitz, 1993）
- Mayer 多媒体学习理论：信号原则（d=0.46）、分段原则（d=0.70）、连贯原则（d=0.70）
- Cowan 工作记忆模型（2001）：真实中央容量 4±1 块
- Sweller 认知负荷理论：注意力分散效应、冗余效应
- Barbara Minto 金字塔原理 / SCQA 框架（McKinsey）

### 核心发现
1. **三层信息架构**：概览→正文→附录，对应 Shneiderman 的 Overview→Zoom→Details。Mayer 分段原则（d=0.70）证实分段自定节奏显著改善记忆。
2. **格式塔原则直接适用于文档**：接近性（相关内容分组，间距小于无关内容）、相似性（同类元素样式一致）、连续性（逻辑流 A→B→C，不插入无关材料）。
3. **工作记忆限制 4±1**：列表不超过 5 项，超则分组或排序。这是 Cowan 2011 年修正 Miller 1956 年 7±2 的结果。
4. **SCQA 叙事框架**：Situation（公认事实）→ Complication（变化/问题）→ Question（自然疑问）→ Answer（结论先给）。McKinsey 数十年的实战验证。
5. **BLUF（Bottom Line Up Front）**：结论前置提高理解和记忆，但前提是读者已有上下文。对陌生话题，"先问题后答案"更有效。
6. **表格 vs 文字 vs 图表**：取决于读者任务——表格适合精确值提取和比较，文字适合因果解释，图表适合趋势识别。840 人实验（DeSanctis）发现混合格式（表+图）错误率最低。
7. **信号提示改善理解**：标题、前导组织、过渡语有强实证支持。Ausubel 前导组织（135 项研究元分析）对学习和保持有正向促进效应。
8. **专业知识逆转效应**：新手需要整合定义和明确指引，专家需要最小冗余。同一文档可能需要针对不同读者做不同格式化。

### 具体规则
| 规则 | 说明 |
|------|------|
| 三层架构 | 摘要 → 正文（标题即论点）→ 附录 |
| SCQA 开头 | 每份报告/每章以情境-矛盾-问题-回答开头 |
| 列表 ≤5 项 | 基于 Cowan 4±1 工作记忆限制 |
| 每节独立可用 | 含描述性标题、内部连贯内容、节间过渡 |
| 标题为主导航 | 视觉上有别于正文，层级样式严格一致，前置关键词 |
| 消除无信息文本 | 删除开场白、冗余重述、填充语 |
| 接近性分组 | 相关内容间距 < 无关内容间距 |
| 相似性信号 | 同类元素相同视觉处理，不同类内容不同格式 |
| 逻辑连续性 | 不插入无关材料打断连接的思想 |
| 金字塔论证结构 | 主 claim → 3-5 支持论点（MECE）→ 证据 |
| 每段首句即要点 | 仅读摘要+每段首句即可理解全文 |

---

## 四、Financial Writing（金融写作）

### 来源
- CFA Institute Research Challenge 投研报告标准
- Barbara Minto: The Pyramid Principle
- The Bloomberg Way (Wiley)
- Reuters Handbook of Journalism
- Sonkin & Johnson: Pitch the Perfect Investment
- Eshraghi & Taffler：金融叙事体裁研究
- ADViCE 分析框架（AnalystSolutions）
- The Investment Writing Handbook (Kedem)

### 核心发现
1. **投研报告标准结构**：封面→投资摘要→公司概况→行业分析→财务分析→估值→风险因素→附录。前两页最关键——多数基金经理不会读超过第 2 页。
2. **论点先行**：在建模之前先形成观点。回答："市场对这家公司的定价是对的还是错的，为什么？"
3. **MECE 原则**：Mutually Exclusive（不重叠）+ Collectively Exhaustive（无遗漏）。用问题树分解：收入=价格×量，成本=固定+变动，竞争地位=壁垒+定价权+份额。
4. **Bloomberg 式导语**：第 1 段（Lede）最核心结论一句 25-40 词→第 2 段最关键的支撑事实→第 3 段（Nut Graf）"为什么重要"→第 4 段次要事实。
5. **30 秒挂钩**：我能赚多少？市场何时发现？为什么当前定价错误？最大亏损多少？
6. **"脆"的语言 vs"软"的语言**：用"我们预测""我们估算"（脆/决断），避免"可能""或许""似乎"（软/迟疑）。
7. **金融叙事四体裁**：史诗（51-66%，英雄主角克服挑战）和悲剧（26-35%，主角面临衰落）主导卖方研究。
8. **FaVeS 差异化**：每份分析必须明确与市场共识的差异点——财务预测差异？估值方法差异？情绪差异？无差异即无价值。
9. **格式化惯例**："At a Glance"框、"Key Takeaways"要点框（每节 3-5 条）、"Why It Matters"标注、每文字页一条引用标注、牛/基/熊情景表、风险矩阵（概率×影响网格）。

### 格式化模板
1. At a Glance 框：代码/价格/目标价/评级/市值/关键倍数（6-8 个数据点）
2. 每节开头要点框：3-5 条完整断言要点，语法一致
3. Why It Matters 标注：每项主要发现后 1-2 句投资含义
4. 情景表：乐观/基准/悲观 × 假设/概率/影响
5. 估值敏感度表：目标价 vs WACC × 终端增长率
6. 风险矩阵：概率（低/中/高）× 影响（低/中/高）

---

## 五、AI Output Quality（AI 输出质量）

### 来源
- Anthropic Claude 官方文档（XML 标签系统提示组织）
- Geng et al. (2025): The Control Illusion — 控制错觉论文
- Sclar et al. (2023): Prompt Format Sensitivity — 提示格式敏感性
- Voronov et al. (ACL 2024): Mixture-of-Formats — 格式混合方法
- Vansteenhuyse (2026): AI vs Human Readability — 可读性对比
- Fernandes et al. (2026): Chain-of-Thought Trust Calibration
- SuperML / MarTech 格式漂移修复实践

### 核心发现
1. **XML 标签是 Claude 原生范式**：内部测试显示一致性提升 20-40%。标签创建明确的注意力边界，解决"迷失在中间"问题。
2. **2-4 个示例为实证最优**：超 4 个导致模型过拟合表面形式。Mixture-of-Formats（每示例不同格式）将性能分布缩减 46%。
3. **系统/用户提示层级不可靠**：控制错觉论文发现模型遵循系统级格式约束仅 10-64%（当与用户指令冲突时）。小模型（<10B 参数）将格式指令放在用户消息中有效 8 倍。
4. **AI 生成文本可读性明显较差**：Flesch-Kincaid 等级 ~4.5 级高于人类写作（16.61 vs 12.12），Gunning-Fog 指数更高（20.10 vs 14.18），特征标记词："delve"（增 3.4×）、"underscoring"（增 10×）。
5. **思维链可视化的信任校准问题**：完整推理痕迹损害任务性能（vs 纯答案），摘要痕迹提升信任而不损害性能。自信语气抑制错误检测。
6. **格式漂移是公认的普遍失败模式**：修复三件套——(1) 首尾重复格式指令，(2) 添加示例展示精确格式，(3) 格式违规时验证重试。
7. **提示格式敏感性**：语义等价的提示格式产生最大 76 个准确度点的差异。分隔符选择单独导致 22% 任务的强差异。

### 提示工程建议
| 建议 | 说明 |
|------|------|
| XML 标签组织 | `<instructions>` / `<context>` / `<examples>` / `<output_format>` |
| 首尾重复格式要求 | 利用首尾效应对抗"丢失在中间" |
| 2-4 个示例 | 示例间变换措辞防过拟合 |
| 硬约束置顶 | 关键格式规则不放提示中间 |
| 禁止 AI 腔标记词 | delve, underscoring, notably, furthermore, moreover, consequently |
| 格式漂移修复 | 增加示例 > 增加文字约束 |
| 负例限 1-2 个 | 超 2 个负例会引导模型模仿坏模式 |
| 部署前 5+ 输入测试 | 格式合规率 >80% 才上线 |

---

## 六、Scannability（可扫描性）

### 来源
- Nielsen Norman Group 眼动追踪研究（2006，232 人）
- Weinreich et al. (2008, ACM TWEB)：59,573 页面浏览的仪器化研究
- Morkes & Nielsen (1997, 1998)：简洁+可扫描+客观语言的可用性实验
- Pirolli & Card (1999, Psychological Review)：信息觅食理论
- Jakob Nielsen (2011)：Microsoft Research 20 亿驻留时间数据
- Reder (CMU, 1977-1982)：摘要学习实验
- Faraday (2001)：眼动追踪——粗体、标题、项目符号
- Poynter Institute (2002)：照片标题阅读率

### 核心发现
1. **四种扫描模式**：F 模式（纯文字页面，水平阅读顶部后垂直扫描左侧）、layer-cake 模式（最有效——仅扫描标题直到找到感兴趣的）、spotted 模式（在粗体、链接、数字、关键词间跳转）、commitment 模式（真正的线性阅读，罕见）。
2. **用户只读 20-28% 的文字**：Weinreich 在 59,573 页面浏览中仪器化 25 名用户，发现即使假设所有页面时间都在阅读，最多也只读了 28% 的词。111 词以下页面读者约读一半文字。超 1,250 词后阅读变得不规则。
3. **简洁+可扫描+客观语言组合提升 124% 可用性**：Morkes & Nielsen 经典实验——简洁文本（50% 少词）改善 58%，可扫描布局改善 47%，客观语言改善 27%，三者叠加改善 124%。应用到 Sun Microsystems 白皮书后改善 159%。
4. **前 10 秒是关键决策窗口**：基于 205,873 页面的 Microsoft Research 数据，前 10 秒离开概率最高，30 秒后曲线平稳。价值主张必须在 10 秒内传达。
5. **信息觅食理论**：人类信息搜索行为模仿动物觅食，最大化信息价值/成本比。信息气味（标题、链接、粗体、首句）决定读者停留还是离开。
6. **TL;DR 不是懒惰而是理性认知策略**：73% 的 Reddit 用户只看标题就投票。Reder 的 CMU 实验发现摘要学习等于或优于全文学习，优势持续达 1 年。
7. **粗体和项目符号确实有效**：Faraday 眼动追踪发现粗体文字和超链接比普通文字获得更长时间注视，项目符号列表比正文段落更早被扫描（p < .0001）。但大面积粗体失去效果。
8. **移动端阅读**：页面访问时间从桌面 150 秒降至移动端 72 秒。屏幕阅读速度比印刷品慢 20-30%。手机每词比桌面多花 ~30 毫秒。

### 具体规则
| 规则 | 说明 |
|------|------|
| 结论放进前 2-3 句 | 给读者即时信息气味 |
| 标题含信息 | "79% 用户只扫描页面"优于"用户行为研究" |
| 每段粗体 1 个关键短语（1-5 字） | spotted 模式扫描者可重建论证 |
| ≥3 项相关思想→项目符号列表 | 列表比段落更早被注视且注视更久 |
| 一段一意 | 前载首句，3-5 句最多 |
| TL;DR 置顶 | 3-5 句摘要服务略读者和深读者 |
| 所有句子和列表项前载 | 最重要词放开头 |
| 移动端 6-8 年级/桌面端 9 年级 | 短句（≤20 词），主动语态，砍半字数 |
| 多层入口 | 10 秒（标题+TL;DR+粗体）→30 秒（+所有标题）→2 分钟（+首段） |
| 10 秒测试 | 仅看 10 秒应能理解核心论证和最重要证据 |

---

## 参考文献

- Cowan, N. (2001). The magical number 4 in short-term memory. *Behavioral and Brain Sciences*, 24(1), 87-114.
- Minto, B. (1987). *The Pyramid Principle: Logic in Writing and Thinking*. Pitman.
- Mayer, R. E. (2009). *Multimedia Learning* (2nd ed.). Cambridge University Press.
- Nielsen, J. (2006). F-Shaped Pattern For Reading Web Content. *Nielsen Norman Group*.
- Pirolli, P., & Card, S. (1999). Information foraging. *Psychological Review*, 106(4), 643-675.
- Sweller, J. (1988). Cognitive load during problem solving. *Cognitive Science*, 12(2), 257-285.
- Tufte, E. (1983). *The Visual Display of Quantitative Information*. Graphics Press.
- Weinreich, H., et al. (2008). Not quite the average: Web reading. *ACM Transactions on the Web*, 2(1), 1-31.
- GB/T 15834-2011. 中华人民共和国国家标准——标点符号用法.
- W3C. (2020). Requirements for Chinese Text Layout (中文排版需求).
- SEC. (1998). *A Plain English Handbook*. U.S. Securities and Exchange Commission.
- Winkler, M. (2011). *The Bloomberg Way: A Guide for Reporters and Editors*. Wiley.

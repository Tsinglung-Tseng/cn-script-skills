---
name: bio-sci-douyin
description: >
  生命科学抖音口播文案生成器——给定选题方向，通过 Research-Write-Judge 循环自动生成高质量科普口播文案。
  Pipeline: 热点搜索 → 素材提取 → 文案撰写 → 多视角评审(观众画像) → keep/discard → 循环迭代。
  采用 Generator-Judge 架构，多个 subagent 扮演目标受众进行评审。
  当用户提到"写生物文案"、"生命科学科普"、"bio-sci-douyin"、
  "生物口播"、"科普文案迭代" 等时触发。
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - mcp__perplexity-ask__perplexity_ask
  - mcp__xiaohongshu__search_feeds
  - mcp__xiaohongshu__get_feed_detail
---

# Bio-Sci-Douyin: 生命科学抖音口播文案生成器

Pipeline: 热点搜索 → 素材提取 → 文案撰写 → **多视角受众评审** → keep/discard → 循环迭代。

## Phase 1: 项目初始化

Read `phases/setup.md` 并执行。
契约.post: 已确认选题方向、目标时长、特殊要求，配置文件已加载。

## Phase 2: 素材搜索

Read `phases/research.md` 并执行。
契约.post: 已搜索到充足素材（论文/新闻/数据），已提炼出核心信息点和数据钩子。

## Phase 3: 文案撰写

Read `phases/write.md` 并执行。
契约.post: 已生成完整口播文案初稿。

## Phase 4: 多视角受众评审

**不使用单一评审。** 改用 **Claude subagent 并行评审**，每个 subagent 扮演一类目标受众。

### 默认评审团

每轮分两批评审：

**第一批（并行，3 个 Claude subagent）**：用 `Agent` tool 单条消息发出 3 个并行调用：

1. **生物专业大学生** — 检验科学准确性、术语使用、信息深度是否足够
2. **25岁职场白领（非理科背景）** — 检验通俗性、趣味性、是否能听懂并愿意看完
3. **抖音爆款操盘手** — 检验钩子强度、节奏感、完播率预判、互动引导力

**第二批（并行，2 个专项评审）**：在第一批完成、文案达到 keep 后，用 `Bash` + `Agent` 并行发出：

4. **小红书内容合规评审**（Claude subagent） — 药品提及合规、医疗声称合规、标题党/夸大、用户引导风险、平台通过概率
5. **豆包-中国市场本土化评审**（火山引擎 Doubao Seed 2.0 Pro，通过 Bash curl 调用） — 中国受众共鸣度、话语体系本土化、文化敏感度、平台适配度、竞品差异化、商业化潜力

### Subagent Prompt 模板

每个 subagent 收到以下 prompt（以生物专业大学生为例）：

```
你是一名生物专业大四学生，平时刷抖音关注科普账号。
请以你的视角评审以下抖音口播文案。

文案内容：
<script_content>

从你的视角评价（1-10 分）：
- accuracy: 科学事实是否准确，有无硬伤
- depth: 信息深度是否足够，是否浅尝辄止
- hook_power: 开头是否让你想看完
- pacing: 节奏是否合理，有无拖沓或跳跃
- emotional_arc: 情绪曲线是否引人入胜
- overall: 整体判断

先用 2-3 句第一人称点评（用你的说话风格），然后给出 JSON。
输出格式严格如下：
SCORE_JSON:{"persona":"生物专业大学生","voice":"...","accuracy":N,"depth":N,"hook_power":N,"pacing":N,"emotional_arc":N,"overall":N.N,"improvements":["...","..."]}
```

### 判定规则（两阶段）

**阶段一（3 位受众评审循环）**：
- 3 个 subagent **并行**返回各自评分
- **任一** persona 的 `overall >= 7.5` 且 accuracy >= 7 → **进入阶段二**
- **全部** `overall < 7.5` 或 accuracy < 7 → **discard**，进入改写循环
- 取所有 improvements 的并集作为下一轮改进方向

**阶段二（合规 + 本土化终审）**：
- 文案达到阶段一 keep 后，**并行**启动小红书合规评审 + 豆包本土化评审
- 根据两个终审的 must_fix 建议修改文案
- 修改后直接输出最终版（不再回到阶段一循环）

### 循环规则（阶段一）

1. **读取上一轮反馈**：从 subagent 返回的评分和 improvements
2. **决策**：综合 3 位评审的建议，决定改什么
3. **改写文案**（单变量原则：每次只改一个维度）
4. **启动 3 个 subagent 并行评审**
5. **判定**：any overall ≥ 7.5 且 accuracy ≥ 7 → 进入阶段二
6. **回到步骤 1**

### 迭代策略

- **Phase A (骨架，第1轮)**：确保结构完整、科学准确
- **Phase B (钩子，第2轮)**：强化开头 3 秒和结尾金句
- **Phase C (节奏，第3轮)**：调整长短句节奏、过渡句
- **Phase D (情绪，第4轮+)**：打磨情绪弧线和数据钩子
- **单变量原则**：每次只改一个维度，方便归因

### 小红书合规评审 Prompt 模板（Claude subagent）

```
你是一名资深小红书内容审核员 + 健康类内容运营专家，熟悉小红书社区规范、广告法、互联网健康信息管理办法，以及平台对医疗/药品/保健类内容的审核红线。

请从以下维度评审这条文案是否适合在小红书发布：

文案内容：
<script_content>

评审维度（每项 1-10 分，10=完全安全，1=必定被拦截）：
1. drug_mention: 是否构成药品推荐/广告？
2. medical_claim: 是否有未经证实的疗效声称？
3. clickbait: 是否使用极限词、绝对化用语？
4. citation: 引用论文是否足够严谨？
5. user_risk: 是否可能引导用户自行购药？缺少免责声明？
6. pass_probability: 综合判断通过概率

先用 3-5 句话总结主要合规风险，再逐项打分，最后给出修改建议。
输出格式严格如下：
COMPLIANCE_JSON:{"platform":"小红书","drug_mention":N,"medical_claim":N,"clickbait":N,"citation":N,"user_risk":N,"pass_probability":N,"must_fix":["..."],"suggest_fix":["..."]}
```

### 豆包-中国市场本土化评审（火山引擎 Doubao Seed 2.0 Pro）

**通过 Bash curl 调用**，使用环境变量 `$ARK_API_KEY`：

```bash
curl -s --max-time 60 "https://ark.cn-beijing.volces.com/api/v3/responses" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "doubao-seed-2-0-pro-260215",
    "input": [
      {"role": "system", "content": [{"type": "input_text", "text": "你是一名中国市场本土化内容专家，深谙中国社交媒体生态（抖音/小红书/视频号）、中国受众审美偏好、中国互联网话语体系。"}]},
      {"role": "user", "content": [{"type": "input_text", "text": "<REVIEW_PROMPT>"}]}
    ]
  }'
```

**Doubao 评审 Prompt**（替换上面的 `<REVIEW_PROMPT>`）：

```
请从中国市场本土化视角评审以下抖音口播文案。

文案内容：
<script_content>

评审维度（每项1-10分）：
1. audience_resonance: 话题是否戳中中国年轻人关注点？
2. localization: 用词、句式、比喻是否符合中国社媒习惯？有无翻译腔？
3. cultural_sensitivity: 有无触发反感的表述（崇洋、贩卖焦虑等）？
4. platform_fit: 在抖音生态的推流潜力？完播率/互动率预判？
5. differentiation: 与头部科普号相比的差异化？
6. commercial_potential: 品牌合作/知识付费等变现可能？

先用3-5句话总体评价，逐项打分，给出3条中国市场优化建议。
最后输出JSON：
LOCAL_JSON:{"persona":"豆包-中国市场本土化专家","audience_resonance":N,"localization":N,"cultural_sensitivity":N,"platform_fit":N,"differentiation":N,"commercial_potential":N,"overall":N.N,"china_tips":["...","...","..."]}
```

**解析 Doubao 响应**：响应格式为 `output[].content[].text`，用 python3 提取：
```bash
| python3 -c "
import sys, json
d = json.load(sys.stdin)
for item in d.get('output', []):
    if item.get('type') == 'message':
        for c in item.get('content', []):
            if c.get('type') == 'output_text':
                print(c['text'])
"
```

### 关键约束

- **accuracy 是硬门槛**：科学事实错误必须在第一轮修复，不能妥协
- **NEVER STOP**：不要暂停问用户是否继续，自主运行直到被打断或达到 keep
- **最多 6 轮**：如果 6 轮后仍未 keep，输出当前最佳版本并标注问题

## Phase 5: 输出与反馈

Read `phases/output.md` 并执行。
契约.post: 文案已格式化输出，反馈已收集，writing-guide 已更新（如需要）。

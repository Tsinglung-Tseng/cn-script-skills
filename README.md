# cn-script-skills

中文社媒文案生成的 Claude Code skill 集合。把研究、写作、评审拆成可循环的 pipeline，让 Claude 帮你把"批量出文案"这件事真正做完。

## 包含的 skills

| Skill | 用途 | 触发场景 |
|---|---|---|
| **douyin-script** | 抖音口播文案批量生成（一次出 10 个角度，每个 3-4 分钟） | "写抖音文案"、"批量口播"、"选题批量写" |
| **bio-sci-douyin** | 生命科学抖音科普口播，Research-Write-Judge 多视角评审循环 | "写生物文案"、"生命科学科普"、"科普文案迭代" |
| **health-script** | 大健康短视频脚本（医生/健康博主人设，小红书/抖音） | "健康脚本"、"养生文案"、"医疗科普脚本" |
| **sci-pop** | 跨平台科普仿写（抖音/小红书/公众号/头条 一稿四投） | "科普文案"、"仿写"、"按这个风格写" |

## 安装

需要 Claude Code 0.x 以上（支持 plugin marketplace）：

```bash
# 添加 marketplace
/plugin marketplace add Tsinglung-Tseng/cn-script-skills

# 安装整个 plugin（含全部 4 个 skill）
/plugin install cn-script-skills@cn-script-skills
```

或本地安装：

```bash
git clone https://github.com/Tsinglung-Tseng/cn-script-skills.git
/plugin marketplace add /path/to/cn-script-skills
/plugin install cn-script-skills@cn-script-skills
```

## 配置

每个 skill 的 `config.md`、`writing-guide.md`、`domains.md` 等文件都是**示例模板**——按你的账号定位、选题范围、写作风格改写就能用。Skill 在每次运行时会重新读取这些文件。

`bio-sci-douyin` 的多视角评审里有一个可选的"豆包本土化评审"（火山引擎 Doubao API），需要环境变量 `ARK_API_KEY`。不设置也能跑，只是少一路评审。

`douyin-script` 的"保存到 Obsidian"步骤需要环境变量 `DOUYIN_NOTES_DIR`（或运行时由你指定路径）。

## 依赖的 MCP

不同 skill 用到的 MCP 工具不同，建议按需开启：

- `mcp__perplexity-ask__perplexity_ask` — Perplexity 联网搜索（4 个 skill 都用得到）
- `mcp__xiaohongshu__*` — 小红书内容抓取（仅 bio-sci-douyin 用作素材源）

没有 MCP 也能跑，只是研究阶段会退化为基于已有知识的生成。

## 设计理念

- **Generator-Judge 循环**：bio-sci-douyin 用多个 subagent 扮演不同受众（生物大学生 / 25 岁白领 / 爆款操盘手 / 平台合规审核员）对文案打分，未达阈值自动改写。
- **Phase 化执行**：每个 skill 拆成 setup / research / write / output 几个 phase 文件，SKILL.md 只做调度。改其中一个 phase 不会影响别的。
- **对标账号驱动**：写作指南里列了对标账号的具体手法（钩子模式、类比工具箱、收尾金句），不是凭空的"写得好一点"。

## License

[CC BY-NC 4.0](LICENSE) — 允许个人/学习/非商业用途自由使用、修改、分发。**禁止商用**。如需商用授权请联系作者。

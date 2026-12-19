# skills

我自己写的 Agent skill，给 Claude Code、Codex 这类编码助手用。

Personal agent skills for Claude Code / Codex. cross-model-review is written in Chinese; engineering-standards and interface-standards are written in English.

## 目录

| skill | 做什么 |
| --- | --- |
| [cross-model-review](cross-model-review/) | 多模型评审：OpenAI 的模型挑刺，Gemini 的模型按 stop-that-shit 判断哪些是真需要、哪些是过度工程，Claude 的模型对照代码核对后合并；每次按当前能派到的模型分配角色。审设计时两边同时派；审代码、PR 时先评审、再筛选。也能比稿：几家各写一版，选底版再嫁接。 |
| [interface-standards](interface-standards/) | 设计、开发、评审界面时用的十条标准：自解释、渐进式披露、空间连续性、键盘优先与指令化、乐观更新、撤销优于确认、边缘状态同等打磨、上下文感知、意图驱动、间距体现结构（4 的倍数、token 化、按元素关系和格式塔原则赋值）。证据来自跑起来的界面：截图和操作路径。每条发现都要写出用户付出的代价，多一步、猜错、找不到位置、看错分组、白等、丢了输入；没有代价的不算问题，简单好用的界面不动。只能手动调用：`/interface-standards 阶段 界面`。 |
| [engineering-standards](engineering-standards/) | 设计、开发、测试、审查、体检时用的十一条结构标准：公理设计矩阵、依赖方向、深模块、限界上下文、非法状态不可表示、状态机、函数式核心、契约、属性测试、架构规则进 CI、失败路径与恢复。每条写明什么时候适用、去代码里收集什么、怎么判断、交出什么产物；每条发现都要带 `文件:行` 和后果。只能手动调用：`/engineering-standards 阶段 对象`，比如 `/engineering-standards review 这次的支付改动`。 |

cross-model-review 的分工思路借鉴自 [@fanxing321 的这条帖子](https://x.com/fanxing321/status/2114668139887968698)：GPT 最悲观，适合挑刺；Gemini 乐观、架构感好，适合判断哪些问题是真问题。角色按厂商分，长短处按具体型号记在 SKILL.md 的「型号档案」里；现有几行来自一位网友 12 月对 GPT-6.3 Astra、Gemini 4 Neon、Claude Opus 5.5 和 Fable 5.2 的实测对比、Devin 12 月对 Gemini 4 Neon 与 Claude Opus 5.5 的生产 A/B 实测，以及 Gemini Helium 发布时的评测和早期社区反馈。「问题要用一次运行证明、按意图判断算不算数」借鉴自 Cursor 的 [interrogate](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md) 和 [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md)；比稿借鉴自 [arena](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md)。

## 安装

```sh
git clone https://github.com/zengyuzhi/skills.git ~/github/skills
mkdir -p ~/.claude/skills ~/.agents/skills
for d in ~/github/skills/*/; do
  ln -sfn "${d%/}" ~/.claude/skills/$(basename "$d")   # Claude Code
  ln -sfn "${d%/}" ~/.agents/skills/$(basename "$d")   # Codex
done
```

链接指向这个仓库，`git pull` 之后就是新版。

## 依赖

cross-model-review 需要：

- [T3 Code](https://github.com/pingdotgg/t3code)：用它的 `delegate_task` 把评审派给别的模型，`orchestrator_capabilities` 查当前的 model id。
- 在 T3 Code 里配好 Codex（OpenAI 的模型）和 Antigravity（Gemini 的模型）两个 provider；缺一家时 skill 会让 Claude 补位并在报告里注明。
- stop-that-shit skill：裁判按它判断要不要。不在这个仓库里；没装时，简报里那句核心规则也够用。

interface-standards 需要能跑起界面、并能操作和截图的浏览器（如 agent-browser）；跑不起来时只能读代码，结论都标「未验证」。其他视觉问题、无障碍和文案交给 impeccable、interface-review、better-writing，分组和排版的具体做法见 better-layout，乐观更新的时序问题交给 tear。

engineering-standards 没有依赖。它会提到 clean-architecture、codebase-design、domain-modeling 三个 skill，装了能查到更细的做法，没装也能用。

engineering-standards 的十条标准整理自 Nam Pyo Suh 的公理设计、设计结构矩阵（DSM）、John Ousterhout 的《软件设计哲学》、领域驱动设计、Yaron Minsky 的「让非法状态不可表示」、Alexis King 的「Parse, don't validate」、Gary Bernhardt 的「Functional core, imperative shell」、Bertrand Meyer 的契约式设计、属性测试和《演进式架构》里的适应度函数。接口承诺分级、谁说了算、失败路径与恢复、例外只减不增、腐化体检和「测试要先看它失败一次」借鉴自 lencx 的 [keel](https://github.com/lencx/skills/tree/main/skills/keel) 和 [coding-protocol](https://github.com/lencx/skills/tree/main/skills/coding-protocol)（MIT）。

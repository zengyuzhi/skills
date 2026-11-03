# skills

我自己写的 Agent skill，给 Claude Code、Codex 这类编码助手用。

Personal agent skills for Claude Code / Codex. Written in Chinese.

## 目录

| skill | 做什么 |
| --- | --- |
| [cross-model-review](cross-model-review/) | 多模型评审：Astra（GPT）挑刺，Argon（Gemini）按 stop-that-shit 判断哪些是真需要、哪些是过度工程，协调者对照代码核对后合并。审设计时两边同时派；审代码、PR 时先评审、再筛选。 |

cross-model-review 的分工思路借鉴自 [@fanxing321 的这条帖子](https://x.com/fanxing321/status/2114668139887968698)：GPT 最悲观，适合挑刺；Gemini 乐观、架构感好，适合判断哪些问题是真问题。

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
- 在 T3 Code 里配好 Codex（Astra）和 Antigravity（Argon）两个 provider。
- stop-that-shit skill：Argon 按它判断要不要。不在这个仓库里；没装时，简报里那句核心规则也够用。

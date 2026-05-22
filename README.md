# hermes-prompt-optimizer

Hermes Agent Skill - 将任何粗糙的提示词转化为高质量可直接使用的prompt。

## 来源
从 [github/awesome-copilot](https://github.com/github/awesome-copilot) 的 prompt-optimizer skill 适配而来。

## 触发条件
用户说"优化prompt"、"改进我的提示"、"帮我写一个更好的提示"时自动激活。

## 核心规则
1. **永远不使用占位符** — 输出必须是可直接复制粘贴使用的完整prompt
2. **不管用户给什么都输出成品** — 有内容就内嵌，无内容就写自包含指令

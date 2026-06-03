# Copywriting Library Curator Skill

一个用于生成、扩充、筛选和校准中文文艺短句语库的 Codex Skill。

它适合用于灵感类小程序、状态记录工具、朋友圈文案工具、标签驱动的句子生成器，以及任何需要「短句语库 + 情绪标签 + 审美筛选」的产品。

这个 skill 源自小程序「瞬间 / 重叠瞬间」v1.0.0 的产品实践。

## 它解决什么问题

很多文案生成很容易变成：

- 鸡汤
- 说教
- 讨好
- 矫揉造作
- 空泛文艺
- 标签和句子情绪不匹配

这个 skill 会要求 Codex 在生成语句库时先处理分类、调性、标签匹配和质量筛选，而不是直接批量生成句子。

## 适合场景

- 生成文艺短句语库
- 扩充灵感卡片内容
- 为小程序或 App 设计句子分类
- 让句子匹配时间、天气、心境、场景等标签
- 筛掉说教、鸡汤、模板化朋友圈文案
- 设计彩蛋语句、颜文字、引用语句和署名规则
- 检查候选池数量，避免用户频繁刷新后很快重复

## 安装

把 `copywriting-library-curator` 文件夹复制到你的 Codex skills 目录：

```text
~/.codex/skills/copywriting-library-curator
```

Windows 通常是：

```text
C:\Users\<你的用户名>\.codex\skills\copywriting-library-curator
```

重启 Codex 后即可使用。

## 使用示例

```text
使用 copywriting-library-curator skill，为我的小程序生成 100 条文艺短句语库。
维度是时间、天气、姿态。不要鸡汤、不要说教、不要矫揉造作。
```

```text
使用文案语库生成与筛选 skill，检查这批语句是否符合「深夜 / 雨声 / 放手」的情绪。
不符合的删掉，并说明原因。
```

```text
用这个 skill 扩充语库，每个 type 至少 30 条，同时报告各类数量和候选池风险。
```

更多示例见 [examples/prompt-examples.md](examples/prompt-examples.md)。

## 目录结构

```text
copywriting-library-curator-skill/
├─ copywriting-library-curator/
│  ├─ SKILL.md
│  ├─ agents/
│  │  └─ openai.yaml
│  └─ references/
│     └─ quality-rubric.md
├─ examples/
│  └─ prompt-examples.md
├─ LICENSE
└─ README.md
```

## License

MIT


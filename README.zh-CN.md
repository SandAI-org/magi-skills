# MAGI Skills

[English](README.md) · 简体中文

**MAGI-2 视频提示词指南**是一个 Agent Skill，把一句创意、详细分镜、参考素材或生成反馈整理成可直接复制的 MAGI-2 视频提示词。它负责撰写、检查和修改提示词，不生成视频，也不需要 VidMuse CLI、登录、模型权重或 API 密钥。

## 从本地仓库试用

在仓库根目录运行以下命令，只确认安装器能识别 Skill，不安装：

```sh
npx skills add . --list
```

如果要安装，在目标项目中运行以下命令，将路径替换为仓库的实际绝对路径：

```sh
npx skills add /path/to/magi-skills --skill magi2-prompt-guide-skill
```

在安装器中选择要用的 Agent。也可以将[完整 Skill 目录](skills/magi2-prompt-guide-skill/)放进目标 Agent 的技能位置，保留目录名以及 `references/` 文件。支持 ZIP 导入的界面可用完整 ZIP，压缩包顶层是 `magi2-prompt-guide-skill/` 文件夹。

## 怎么用

> 给我一份 12 秒、在暗色橱窗里揭晓产品的 MAGI-2 提示词。一镜到底，在产品完整出现的那一拍给一声清楚的音效。

默认提供进阶分镜、运镜和声音设计。只要事件和过程时可指定基础版；已有底片时也可以只要求改某个细节。提示词语言按要求输出，片中台词和画面文字可以保留另一种语言。

- [Agent 入口](skills/magi2-prompt-guide-skill/SKILL.md)
- [中文示例](skills/magi2-prompt-guide-skill/references/examples.zh-CN.md) · [English examples](skills/magi2-prompt-guide-skill/references/examples.en.md)
- [MAGI-2 模型介绍](https://sand.ai/blog/magi-2/)

## 双语维护

入口和流程参考是共同规则；示例可以各自保留自然的表述和详略，模型能力与输入模式以实际界面为准。改版时分别检查中文需求、英文需求，以及「英文提示词、中文台词」的混合需求。对照素材用途、时长和锁定项，不做逐句翻译对齐。示例用于说明写法，不代表已通过视频生成验收。

# ![MAGI Skills · MAGI-2 视频提示词指南](assets/readme/hero.webp)

[English](README.md) · **简体中文**　|　[安装](#安装) · [提示词示例](skills/magi2-prompt-guide-skill/references/examples.zh-CN.md) · [认识 MAGI-2](https://sand.ai/blog/magi-2/)

把一句创意、一份分镜、几张参考图，或看完成片后的修改意见交给 Agent。**MAGI-2 视频提示词指南**会把它们写成一份可以复制到 MAGI-2 的文字提示词。撰写和检查提示词无需 API 密钥、账号登录、模型权重或 VidMuse CLI。

## 试写一个 12 秒的橱窗镜头

> 给我一份 12 秒、在暗色橱窗里揭晓产品的 MAGI-2 提示词。一镜到底，在产品完整出现的那一拍给一声清楚的音效。

假设橱窗里放着一瓶香水，可以这样安排镜头。生成时将时长也设为 **12 秒**，与提示词的时间线对齐。

| 时间 | 画面与声音 |
| --- | --- |
| **0–4 秒** | 从暗处的橱窗玻璃近景开始。一束窄光擦过方形香水瓶的棱边，只留轻微的街道环境声。 |
| **4–8 秒** | 镜头连续向右滑动，玻璃上的倒影逐渐移开。到**第 8 秒**，瓶身标签刚好完整露出，同时响起一声玻璃轻鸣。 |
| **8–12 秒** | 镜头缓缓停稳，焦点留在标签上。让余音自然消散，街声重新清晰起来。 |

默认的**进阶模式**会安排动作、运镜、节奏和声音。用**基础模式**时，写清主体、所处环境，以及画面发生了什么变化。已有底片需要**局部修改**时，说明要改的细节，以及哪些画面或声音要保留。如果为橱窗镜头附上产品图，可以指定只参考瓶型和标签，灯光另按提示词安排。也可以要求用英文写提示词，同时保留中文台词或画面文字。

[查看完整中文示例](skills/magi2-prompt-guide-skill/references/examples.zh-CN.md) · [Read the English examples](skills/magi2-prompt-guide-skill/references/examples.en.md)

## 安装

先在本地仓库根目录列出安装器能识别的技能：

```sh
npx skills add . --list
```

然后进入要使用技能的项目，把下面的路径替换为本地仓库的实际绝对路径，运行：

```sh
npx skills add /path/to/magi-skills --skill magi2-prompt-guide-skill
```

按提示选择 Agent，再把上面的橱窗需求发给它。

<details>
<summary>手动安装与 ZIP 导入</summary>

将[完整技能目录](skills/magi2-prompt-guide-skill/)复制到 Agent 的技能目录，保留文件夹名称和 `references/` 下的文件。如果通过 ZIP 导入，压缩包的顶层文件夹须为 `magi2-prompt-guide-skill/`。

</details>

## 双语维护

[技能入口](skills/magi2-prompt-guide-skill/SKILL.md)及其流程参考定义了两种语言共用的规则。更新示例时，分别检查中文需求、英文需求，以及「英文提示词、中文台词」的混合需求。两种语言可各自采用自然的表达，重点核对素材用途、时间安排、须保留的细节和台词语言。示例用于演示提示词写法，成片效果有待实际生成验证。

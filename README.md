# ![MAGI Skills · MAGI-2 Prompt Guide](assets/readme/hero.webp)

**English** · [简体中文](README.zh-CN.md)　|　[Install](#installation) · [Prompt examples](skills/magi2-prompt-guide-skill/references/examples.en.md) · [About MAGI-2](https://sand.ai/blog/magi-2/)

Give your agent a scene idea, a storyboard, reference material, or feedback on a render. **MAGI-2 Prompt Guide** turns it into a text prompt you can copy into your MAGI-2 workflow. Writing or reviewing a prompt requires no API key, sign-in, model weights, or VidMuse CLI.

## Try a 12-second reveal

> Write a MAGI-2 prompt for a 12-second, single-take video of a product emerging from a dark shop window. Time the reveal to one clear sound cue.

For a perfume bottle, the shot could unfold like this. Set the generation duration to **12 seconds** to match the timeline.

| Time | Picture and sound |
| --- | --- |
| **0–4 s** | Start close to the dark glass. A stripe of light catches the edge of a square bottle. Keep the street ambience low. |
| **4–8 s** | Slide the camera right in the same take. The window reflection slips off the bottle until the whole label is visible. At **8 s**, land one glass chime on the reveal. |
| **8–12 s** | Ease the camera to a stop. Hold the label in focus as the chime decays into the street ambience. |

The default **advanced mode** plans action, camera movement, timing, and sound. In **basic mode**, describe the subject, the setting, and what changes. For a **targeted edit**, describe the change and name what to preserve in the source footage. If you supply a reference, name what it controls. For the shop window, a product photo could define the bottle shape and label while the prompt directs the lighting. You can request an English prompt and keep the dialogue or on-screen text in Chinese.

[Read the complete English examples](skills/magi2-prompt-guide-skill/references/examples.en.md) · [查看完整中文示例](skills/magi2-prompt-guide-skill/references/examples.zh-CN.md)

## Installation

From the root of your local checkout, list the skills the installer can discover:

```sh
npx skills add . --list
```

From the project where you want to use the skill, substitute the absolute path to your checkout and run:

```sh
npx skills add /path/to/magi-skills --skill magi2-prompt-guide-skill
```

Select your agent when prompted, then try the shop-window request above.

<details>
<summary>Manual installation and ZIP import</summary>

Copy the entire [skill directory](skills/magi2-prompt-guide-skill/) to your agent’s skill location. Keep its folder name and the files under `references/`. For ZIP import, the archive’s top-level folder must be `magi2-prompt-guide-skill/`.

</details>

## Maintaining both languages

The [skill entry point](skills/magi2-prompt-guide-skill/SKILL.md) and its workflow references define the shared rules. When updating the examples, check a Chinese brief, an English brief, and an English prompt with Chinese dialogue. Wording can vary by language. Compare reference roles, timing, what must stay fixed, and spoken language. The examples illustrate prompt design. Render quality is unverified.

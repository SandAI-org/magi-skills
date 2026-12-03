# MAGI Skills

English · [简体中文](README.zh-CN.md)

**MAGI-2 Prompt Guide** is an Agent Skill for writing, reviewing, and revising MAGI-2 video prompts. It accepts anything from a one-line idea to a detailed brief, reference assets, or feedback on a render. It returns text, not a generated video. It requires no VidMuse CLI, account sign-in, model weights, or API key.

## Try a local checkout

From the repository root, discover the Skill without installing it:

```sh
npx skills add . --list
```

To install only this Skill, run the following from the project where you want to use it. Replace the path with the absolute path to this checkout:

```sh
npx skills add /path/to/magi-skills --skill magi2-prompt-guide-skill
```

The installer lets you select the Agent. Alternatively, copy the entire [skill directory](skills/magi2-prompt-guide-skill/) into the target Agent's skill location, keeping the folder name and the files under `references/`. For an interface that imports Skill ZIPs, use a ZIP whose top-level directory is `magi2-prompt-guide-skill/`.

## Use it

> Write a MAGI-2 prompt for a 12-second, single-take video of a product emerging from a dark shop window. Time the reveal to one clear sound cue.

Advanced planning is the default. Ask for basic mode if you only want story and events, or for a targeted edit if you want to protect the rest of the source footage. Ask for the prompt in either language; dialogue and on-screen text can use a different language.

- [Agent entry point](skills/magi2-prompt-guide-skill/SKILL.md)
- [English examples](skills/magi2-prompt-guide-skill/references/examples.en.md) · [中文示例](skills/magi2-prompt-guide-skill/references/examples.zh-CN.md)
- [MAGI-2 model introduction](https://sand.ai/blog/magi-2/)

## Maintain both languages together

The entry point and workflow references are the shared rules. Localized examples can differ in wording and level of detail, but not in model assumptions. For changes, compare Chinese input, English input, and an English-prompt request that preserves Chinese dialogue. Check asset roles, timing, required locks, and spoken language, not literal translation. The included examples illustrate prompt design and do not assert a successful render.

# AI Image Editing Tools

A curated index of GitHub projects that give AI agents reliable, programmatic ways to edit, transform, and manipulate images — skills, CLIs, MCP servers, and SDKs.

**Last Updated:** 2026-04-26
**Entries:** 8

---

## Scope

**OUT OF SCOPE:** Models (foundation models, weights, checkpoints).

**FOCUS:** Tooling (MCPs, Agent Skills, CLIs) intended to provide reliable ways for AI agents — framework-agnostic and framework-specific — to apply image edits including upscaling, cropping, inpainting, format conversion, color manipulation, palette extraction, etc.

**DEFINING FEATURE:** Built **for agents with human users** — not for human UIs. Inclusion criterion is whether the project exposes a stable, agent-callable surface (skill, CLI, MCP, SDK) rather than a GUI workflow.

**In scope:** skills, CLIs, MCPs.

---

## Table of Contents

- [CLIs](#clis)
- [MCPs](#mcps)
- [Skills](#skills)
- [Excluded by Scope](#excluded-by-scope)

---

## CLIs

### ImageMagick

ImageMagick is a free, open-source software suite for creating, editing, converting, and displaying images. It supports 200+ formats and offers powerful command-line tools and APIs for automation, scripting, and integration across platforms.

![Stars](https://img.shields.io/github/stars/ImageMagick/ImageMagick?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ImageMagick/ImageMagick?style=flat) ![Language](https://img.shields.io/github/languages/top/ImageMagick/ImageMagick?style=flat)

⭐ 16267 · Last updated: 2026-04-26 · [ImageMagick/ImageMagick](https://github.com/ImageMagick/ImageMagick)

---

## MCPs

### vulca

Agent-native image-editing SDK for Claude Code. 21 MCP tools + /decompose skill — semantic layer splits, L1–L5 cultural scoring, region inpaint. Powered by ComfyUI, Gemini, or mock.

![Stars](https://img.shields.io/github/stars/vulca-org/vulca?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vulca-org/vulca?style=flat) ![Language](https://img.shields.io/github/languages/top/vulca-org/vulca?style=flat)

⭐ 7 · Last updated: 2026-04-26 · [vulca-org/vulca](https://github.com/vulca-org/vulca)

---

## Skills

### banana-claude

AI image generation skill for Claude Code -- Creative Director powered by Gemini

![Stars](https://img.shields.io/github/stars/AgriciDaniel/banana-claude?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AgriciDaniel/banana-claude?style=flat) ![Language](https://img.shields.io/github/languages/top/AgriciDaniel/banana-claude?style=flat)

⭐ 361 · Last updated: 2026-04-13 · [AgriciDaniel/banana-claude](https://github.com/AgriciDaniel/banana-claude)

### cc-nano-banana

A Claude Code skill to generate images with Nano Banana

![Stars](https://img.shields.io/github/stars/kkoppenhaver/cc-nano-banana?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kkoppenhaver/cc-nano-banana?style=flat) ![Language](https://img.shields.io/github/languages/top/kkoppenhaver/cc-nano-banana?style=flat)

⭐ 286 · Last updated: 2026-02-19 · [kkoppenhaver/cc-nano-banana](https://github.com/kkoppenhaver/cc-nano-banana)

### Generative-Media-Skills

Multi-modal Generative Media Skills for AI Agents (Claude Code, Cursor, Gemini CLI). High-quality image, video, and audio generation powered by muapi.ai.

![Stars](https://img.shields.io/github/stars/SamurAIGPT/Generative-Media-Skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SamurAIGPT/Generative-Media-Skills?style=flat) ![Language](https://img.shields.io/github/languages/top/SamurAIGPT/Generative-Media-Skills?style=flat)

⭐ 3107 · Last updated: 2026-04-26 · [SamurAIGPT/Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills)

### nano-banana-2-skill

AI image generation CLI powered by Gemini 3 Pro. Green screen transparency, reference images, style transfer. Also a Claude Code plugin.

![Stars](https://img.shields.io/github/stars/kingbootoshi/nano-banana-2-skill?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kingbootoshi/nano-banana-2-skill?style=flat) ![Language](https://img.shields.io/github/languages/top/kingbootoshi/nano-banana-2-skill?style=flat)

⭐ 360 · Last updated: 2026-04-02 · [kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill)

### pexo-skills

A collection of open-source Agent Skills for content creation — images, audio, and video.

![Stars](https://img.shields.io/github/stars/pexoai/pexo-skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/pexoai/pexo-skills?style=flat) ![Language](https://img.shields.io/github/languages/top/pexoai/pexo-skills?style=flat)

⭐ 731 · Last updated: 2026-04-09 · [pexoai/pexo-skills](https://github.com/pexoai/pexo-skills)

### skills

Agent skill to extract color palettes from images — screenshots, Figma exports, design mockups. Installable via npx skills add pascalorg/image-analysis

![Stars](https://img.shields.io/github/stars/pascalorg/skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/pascalorg/skills?style=flat) ![Language](https://img.shields.io/github/languages/top/pascalorg/skills?style=flat)

⭐ 66 · Last updated: 2026-04-03 · [pascalorg/skills](https://github.com/pascalorg/skills)

---

## Excluded by Scope

Repos noted here were submitted for inclusion but fall outside this index's scope. Listed for transparency.

- [T8RIN/ImageToolbox](https://github.com/T8RIN/ImageToolbox) — Human GUI Android app — out of scope (this index targets agent-callable tooling, not human UIs).
- [jd-opensource/JoyAI-Image](https://github.com/jd-opensource/JoyAI-Image) — Model — out of scope (this index excludes models).

---

## License

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

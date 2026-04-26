# AI Image Editing Tools

A curated index of GitHub projects that give AI agents reliable, programmatic ways to edit, transform, and manipulate images — skills, CLIs, MCP servers, and SDKs.

**Last Updated:** 2026-04-26
**Entries:** 19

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

### imagegen-mcp

MCP server for OpenAI Image Generation & Editing — text-to-image, image-to-image (with mask), no extra plugins.

![Stars](https://img.shields.io/github/stars/spartanz51/imagegen-mcp?style=flat) ![Last commit](https://img.shields.io/github/last-commit/spartanz51/imagegen-mcp?style=flat) ![Language](https://img.shields.io/github/languages/top/spartanz51/imagegen-mcp?style=flat)

⭐ 33 · Last updated: 2025-05-02 · [spartanz51/imagegen-mcp](https://github.com/spartanz51/imagegen-mcp)

### imagesorcery-mcp

An MCP server providing tools for image processing operations

![Stars](https://img.shields.io/github/stars/sunriseapps/imagesorcery-mcp?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sunriseapps/imagesorcery-mcp?style=flat) ![Language](https://img.shields.io/github/languages/top/sunriseapps/imagesorcery-mcp?style=flat)

⭐ 306 · Last updated: 2025-09-23 · [sunriseapps/imagesorcery-mcp](https://github.com/sunriseapps/imagesorcery-mcp)

### nanobanana-mcp

Gemini Vision & Image Generation MCP for Claude Desktop and Claude Code

![Stars](https://img.shields.io/github/stars/YCSE/nanobanana-mcp?style=flat) ![Last commit](https://img.shields.io/github/last-commit/YCSE/nanobanana-mcp?style=flat) ![Language](https://img.shields.io/github/languages/top/YCSE/nanobanana-mcp?style=flat)

⭐ 27 · Last updated: 2026-03-03 · [YCSE/nanobanana-mcp](https://github.com/YCSE/nanobanana-mcp)

### openai-gpt-image-mcp

A Model Context Protocol (MCP) tool server for OpenAI's GPT-4o/gpt-image-1 image generation and editing APIs.

![Stars](https://img.shields.io/github/stars/SureScaleAI/openai-gpt-image-mcp?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SureScaleAI/openai-gpt-image-mcp?style=flat) ![Language](https://img.shields.io/github/languages/top/SureScaleAI/openai-gpt-image-mcp?style=flat)

⭐ 101 · Last updated: 2025-05-31 · [SureScaleAI/openai-gpt-image-mcp](https://github.com/SureScaleAI/openai-gpt-image-mcp)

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

### claude-banana

AI agent that turns your rough ideas into perfect image generation prompts. 7-component formula, 70+ creative techniques, 9 domain modes.

![Stars](https://img.shields.io/github/stars/Hainrixz/claude-banana?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Hainrixz/claude-banana?style=flat) ![Language](https://img.shields.io/github/languages/top/Hainrixz/claude-banana?style=flat)

⭐ 56 · Last updated: 2026-03-25 · [Hainrixz/claude-banana](https://github.com/Hainrixz/claude-banana)

### claude-image-gen

AI-powered image generation using Google Gemini, integrated with Claude Code via Skills or Claude.ai via MCP (Model Context Protocol).

![Stars](https://img.shields.io/github/stars/guinacio/claude-image-gen?style=flat) ![Last commit](https://img.shields.io/github/last-commit/guinacio/claude-image-gen?style=flat) ![Language](https://img.shields.io/github/languages/top/guinacio/claude-image-gen?style=flat)

⭐ 33 · Last updated: 2026-03-15 · [guinacio/claude-image-gen](https://github.com/guinacio/claude-image-gen)

### Claude-Image-Production-Plugin

Claude Code plugin for image processing, photo editing, batch image operations, and visual media management.

![Stars](https://img.shields.io/github/stars/danielrosehill/Claude-Image-Production-Plugin?style=flat) ![Last commit](https://img.shields.io/github/last-commit/danielrosehill/Claude-Image-Production-Plugin?style=flat) ![Language](https://img.shields.io/github/languages/top/danielrosehill/Claude-Image-Production-Plugin?style=flat)

⭐ 1 · Last updated: 2026-04-23 · [danielrosehill/Claude-Image-Production-Plugin](https://github.com/danielrosehill/Claude-Image-Production-Plugin)

### claude-skills

Claude Code skills for image processing with GIMP, Inkscape, ImageMagick, FFmpeg, ExifTool and more

![Stars](https://img.shields.io/github/stars/ramon-webdevpro-nl/claude-skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ramon-webdevpro-nl/claude-skills?style=flat) ![Language](https://img.shields.io/github/languages/top/ramon-webdevpro-nl/claude-skills?style=flat)

⭐ 0 · Last updated: 2026-04-21 · [ramon-webdevpro-nl/claude-skills](https://github.com/ramon-webdevpro-nl/claude-skills)

### Generative-Media-Skills

Multi-modal Generative Media Skills for AI Agents (Claude Code, Cursor, Gemini CLI). High-quality image, video, and audio generation powered by muapi.ai.

![Stars](https://img.shields.io/github/stars/SamurAIGPT/Generative-Media-Skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SamurAIGPT/Generative-Media-Skills?style=flat) ![Language](https://img.shields.io/github/languages/top/SamurAIGPT/Generative-Media-Skills?style=flat)

⭐ 3107 · Last updated: 2026-04-26 · [SamurAIGPT/Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills)

### higgsfield-claude-skills

19 Claude Code skills for Higgsfield AI — automate image generation, Seedance 2.0 video creation, and full UGC ad pipelines with Playwright browser automation

![Stars](https://img.shields.io/github/stars/AKCodez/higgsfield-claude-skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AKCodez/higgsfield-claude-skills?style=flat) ![Language](https://img.shields.io/github/languages/top/AKCodez/higgsfield-claude-skills?style=flat)

⭐ 61 · Last updated: 2026-04-13 · [AKCodez/higgsfield-claude-skills](https://github.com/AKCodez/higgsfield-claude-skills)

### nano-banana-2-skill

AI image generation CLI powered by Gemini 3 Pro. Green screen transparency, reference images, style transfer. Also a Claude Code plugin.

![Stars](https://img.shields.io/github/stars/kingbootoshi/nano-banana-2-skill?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kingbootoshi/nano-banana-2-skill?style=flat) ![Language](https://img.shields.io/github/languages/top/kingbootoshi/nano-banana-2-skill?style=flat)

⭐ 360 · Last updated: 2026-04-02 · [kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill)

### nano-banana-skills

Nano Banana Pro/2 agent skills, local alternative for Lovart. Canva + Cursor. AI agent with ability to design, edit and generate images, posters, storyboards, etc.

![Stars](https://img.shields.io/github/stars/muhammad-ahmed-ghani/nano-banana-skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/muhammad-ahmed-ghani/nano-banana-skills?style=flat) ![Language](https://img.shields.io/github/languages/top/muhammad-ahmed-ghani/nano-banana-skills?style=flat)

⭐ 1 · Last updated: 2026-03-25 · [muhammad-ahmed-ghani/nano-banana-skills](https://github.com/muhammad-ahmed-ghani/nano-banana-skills)

### nano-banana-skills

Nano Banana Pro Skills

![Stars](https://img.shields.io/github/stars/ShinChven/nano-banana-skills?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ShinChven/nano-banana-skills?style=flat) ![Language](https://img.shields.io/github/languages/top/ShinChven/nano-banana-skills?style=flat)

⭐ 58 · Last updated: 2026-02-26 · [ShinChven/nano-banana-skills](https://github.com/ShinChven/nano-banana-skills)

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

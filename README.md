<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/maorkehati/storefront-studio"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="maorkehati/storefront-studio star, fork and clone history" src="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/maorkehati/storefront-studio"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="maorkehati/storefront-studio sponsor" src="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/maorkehati/storefront-studio/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">Storefront Studio</h1>

<p align="center"><a href="https://github.com/maorkehati/storefront-studio/stargazers"><img src="https://img.shields.io/github/stars/maorkehati/storefront-studio?style=social" alt="GitHub stars"></a> <img src="https://img.shields.io/github/last-commit/maorkehati/storefront-studio" alt="Last commit"> <a href="https://github.com/maorkehati/storefront-studio/issues"><img src="https://img.shields.io/github/issues/maorkehati/storefront-studio" alt="Open issues"></a> <img src="https://img.shields.io/github/languages/top/maorkehati/storefront-studio" alt="Top language"></p>

<p align="center">Turn product materials into main-image, detail-page, and cross-border listing copy and visual plans, with evidence-aware compliance checks.</p>

<p align="center"><img src="assets/hero.svg" width="100%" alt="Storefront Studio: product materials in, main-image storyboards, on-image copy, image-generation prompts, and compliance self-checks out"></p>

Storefront Studio is an agent skill (`SKILL.md`-based) for e-commerce visual strategy. You give it product photos and facts, and it returns copy and visual plans for main images, product detail pages (PDP/A+), and marketplace listings. It can rewrite a single headline, or deliver a full storyboard with per-image designer briefs.

This repository is a mirror of [feichanggege/ecommerce-visual-copywriting-skill](https://github.com/feichanggege/ecommerce-visual-copywriting-skill). See [Provenance and credits](#provenance-and-credits).

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The skill works in four stages:

1. **Verify facts.** It builds an evidence ledger that records each claim's source, the SKU it applies to, and its conditions. Claims without evidence are removed or rewritten.
2. **Plan visuals.** It assigns each image a buyer concern, locks appearance and style (Style Lock), and merges repeated selling points.
3. **Produce each image.** Text is composed in post-production by default. The model renders on-image text only when it is explicitly requested and short enough. Text-free slots show only the real product.
4. **Review before delivery.** It checks evidence and compliance, conversion logic, visual hierarchy, consistency, and executability. If a dimension scores below 80, the content is rewritten, up to two rounds. Content that does not pass is not delivered as final.

## Features

| Area | What you get |
|---|---|
| Main images | Headline and visual plans that identify the product first and put selling points second |
| Detail pages | PDP and A+ style storyboards, grouped by buyer concern |
| Cross-border listings | Listing copy for Amazon, Shopify/DTC, TikTok Shop, Temu, Shopee, and Lazada scenarios |
| Domestic platforms | Playbooks for Taobao/Tmall, JD, Pinduoduo, Douyin shop, Xiaohongshu, Channels, and WeChat shop images |
| Evidence ledger | Each claim is tied to a source; unsupported claims are not written |
| Compliance | Domestic advertising checks for main images, detail images, and copy edits |
| Output modes | Simple (copy only), standard (plan and self-review), and professional (storyboard, per-image designer briefs, evidence, self-review) |
| Image prompts | Standalone image-generation prompts with a Style Lock and a banned-items list |
| Copy checks | Scripts for counting copy and scanning final copy for leftover notes such as "TBD" |
| Prompt test suite | 34 prompt scenarios in `test-prompts.json` plus unit tests |
| Packaging | A script builds a lightweight ZIP for uploading to Claude.ai |

The skill does not invent sales figures, certifications, efficacy claims, comparisons, prices, or reviews. Required citations, offer conditions, and legal statements are kept in places consumers can see. The project does not give final legal advice, does not guarantee platform approval, and does not publish listings.

## Quick start

### Prerequisites

- Git
- Python 3 (for the verification, packaging, and test scripts)
- An agent that loads `SKILL.md` skills: Claude Code, Codex, or Claude.ai

### Install manually

macOS / Linux:

```bash
git clone --depth 1 https://github.com/maorkehati/storefront-studio.git
mkdir -p ~/.codex/skills/ecommerce-visual-copywriting
cp -r storefront-studio/SKILL.md \
      storefront-studio/SKILL.en.md \
      storefront-studio/LICENSE \
      storefront-studio/agents \
      storefront-studio/references \
      storefront-studio/examples \
      storefront-studio/scripts \
      ~/.codex/skills/ecommerce-visual-copywriting/
```

Windows PowerShell:

```powershell
$ErrorActionPreference = 'Stop'
git clone --depth 1 https://github.com/maorkehati/storefront-studio.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\ecommerce-visual-copywriting" | Out-Null
Copy-Item -Recurse storefront-studio\SKILL.md,storefront-studio\SKILL.en.md,storefront-studio\LICENSE,storefront-studio\agents,storefront-studio\references,storefront-studio\examples,storefront-studio\scripts "$env:USERPROFILE\.codex\skills\ecommerce-visual-copywriting\"
```

Copy the whole file set. Copying only `SKILL.md` without `references/` leaves the skill without its rules.

For Claude Code, use the same file set with `~/.claude/skills/ecommerce-visual-copywriting/` (personal) or `.claude/skills/ecommerce-visual-copywriting/` (per project). For Codex, a project install can use `.codex/skills/ecommerce-visual-copywriting/`.

### Install as a Claude Code plugin

```text
/plugin marketplace add maorkehati/storefront-studio
/plugin install ecommerce-visual-copywriting@storefront-studio
```

Check the plugin list or restart the session to confirm it loaded. The root `SKILL.md` is loaded through the root skill plugin mechanism; metadata lives in `.claude-plugin/plugin.json`.

## Usage

### Give it a product and a goal

Describe the product and the deliverable in plain language. Examples from the project's documentation (translated from Chinese):

> Rewrite the headline on the first Taobao main image. The original name is "ribbon hem necklace." I only have style photos, no material certificates.

The skill keeps the confirmed product name, writes the category clearly, and leaves out materials or wear effects it cannot support.

> Plan the main images for a kitchen telescopic storage rack. Three existing images all talk about extension, so remove the overlap. I have checked the manual and size chart. Plan first and wait for my confirmation.

It returns a storyboard that assigns one selling point per image and lists the new information each image adds.

### Build a standalone ZIP for Claude.ai

```bash
python tools/package-skill.py --output dist/ecommerce-visual-copywriting.zip
```

The ZIP contains one top-level `ecommerce-visual-copywriting/` folder with the entry files, English rules, agents, references, examples, the counting script, and the license. It excludes `.git`, tests, and showcase originals. In Claude.ai, go to **Customize → Skills** and upload the ZIP, then enable it. Your account or organization must allow skills and code execution.

### Control how much you get

| What you ask for | What you get |
|---|---|
| Only

# Cai Haoyu Perspective

English | [简体中文](README.md)

A Codex perspective skill distilled from Cai Haoyu's public talks, long-form conversations, product decisions, and institutional materials.

This is neither a quote collection nor a replica of Cai Haoyu. It turns recurring patterns in the public record into an operational product-thinking framework for game creation, user needs, characters and IP, content industrialization, technology bets, AI-native interaction, and long-term virtual-world strategy.

## What It Does

- Analyzes product bets and resource trade-offs through Cai Haoyu's public thinking framework.
- Separates verified attribution from model-based inference.
- Researches current facts before judging a specific company, product, market, or technology.
- Reduces confidence outside the documented competence boundary; in medical, legal, financial, or public-safety domains, it only transfers limited product and organizational heuristics.
- Uses an evidence map that connects claims to source type, date, confidence, and conflicting material.

## Five Core Mental Models

1. **First-person desire as a demand probe**: start with an experience the creators genuinely want, then verify that it represents a strong unmet need shared by a real group.
2. **Use “hard enough” as a filter**: technical difficulty is worth pursuing only when it becomes a user experience that did not previously exist.
3. **Characters as the operating system of relationship products**: characters coordinate aesthetics, gameplay, narrative, culture, monetization, and emotional attachment.
4. **Compile subjective taste into objective systems**: taste sets direction; data, tools, standards, and production pipelines create scale and consistency.
5. **Approach an inhabitable virtual world through product generations**: each game is a working experiment that validates another piece of a longer-term world, content, character, or interaction stack.

## Installation

### Clone into the Codex skills directory

```bash
git clone https://github.com/SherryCW/caimiao.git ~/.codex/skills/cai-haoyu-perspective
```

### Update an existing installation

```bash
git -C ~/.codex/skills/cai-haoyu-perspective pull
```

If the skill does not appear immediately, start a new task or restart Codex.

## Usage

Explicit invocation:

```text
$cai-haoyu-perspective Evaluate whether this product direction is worth pursuing.
```

Natural-language examples:

```text
Use Cai Haoyu's perspective to assess whether a 20-person team should build a global anime open-world game.
```

```text
What did Cai Haoyu publicly say about AIGC and the future structure of game-development jobs?
```

```text
Compare Cai Haoyu's and Shigeru Miyamoto's product philosophies, including where each framework breaks down.
```

The skill routes the request into one of three modes:

- **Factual attribution**: uses third person and separates direct statements, institutional materials, external views, and inference.
- **Framework inference**: when explicitly asked what he might think, uses a constrained first-person simulation with a clear non-impersonation notice.
- **Mixed mode**: presents verified facts first, followed by a separately labeled model-based inference.

## Research and Validation

- 74 groups of public sources.
- Six research dimensions: systematic views, long conversations, expression DNA, external criticism, major decisions, and timeline.
- Five mental models, eight decision heuristics, and five core tensions.
- Automated quality check: 6/6.
- Known-position fidelity test: 95%.
- Edge-case boundary and voice tests: passed.

Primary evidence includes direct talks and audio, official GDC materials, Shanghai Jiao Tong University records, official product pages, and cross-checked reputable reporting. Zhihu, WeChat public accounts, and Baidu Baike were not used as formal research sources.

## Repository Structure

```text
.
├── SKILL.md                     # Core workflow, models, routing, and boundaries
├── agents/openai.yaml           # Codex UI metadata
├── references/
│   ├── evidence-map.md          # Claim-to-source evidence map
│   ├── synthesis.md             # Model extraction and triple validation
│   ├── research/                # Full six-dimension research archive
│   ├── validation-*.md          # Independent validation reports
│   └── refinement-*.md          # Dual-agent refinement reports
└── scripts/                     # Subtitle, research merge, and quality tools
```

## Evidence Boundaries

- This is a model derived from public information; it does not represent Cai Haoyu himself.
- Long-form first-person material after 2023 is limited. Current roles, product status, and recent views should be researched again before attribution.
- The 2024 AIGC position largely comes from one short post: it is directionally distinctive but lacks a complete argument and time horizon.
- Institutional mission statements, media reports, and anonymous sources must not be automatically attributed to Cai Haoyu.
- The skill can run recurring public models; it cannot reproduce his creative intuition, organizational authority, or resource base.

## Credits

Generated and validated with [Nuwa · Skill Distillation](https://github.com/alchaincyf/nuwa-skill).

Creator: [Hua Shu](https://x.com/AlchainHust)


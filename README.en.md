![eg_captcha — CAPTCHA Knowledge Base & Real-Sample Archive](docs/screenshots/banner-en.webp)

# eg_captcha — CAPTCHA Knowledge Base & Real-Sample Archive

**Language / 语言**: **English** · [简体中文](README.md)

![vendors](https://img.shields.io/badge/vendors-19-brightgreen?style=flat-square)
![vendor types](https://img.shields.io/badge/vendor_types-94-blue?style=flat-square)
![type pages](https://img.shields.io/badge/type_pages-87-9cf?style=flat-square)
![cases](https://img.shields.io/badge/cases-1021-blueviolet?style=flat-square)
![code](https://img.shields.io/badge/runnable_code-0-red?style=flat-square)
![review](https://img.shields.io/badge/review-98_pending-orange?style=flat-square)
![license](https://img.shields.io/badge/license-CC_BY--NC--SA_4.0-lightgrey?style=flat-square)
[![live viewer](https://img.shields.io/badge/live-viewer-5eead4?style=flat-square)](https://eg-captcha-viewer.jimmysmileltl.workers.dev/)

> **19 vendors · 94 vendor×type combinations · 87 type pages · 1,021 real CAPTCHA samples · 0 executable code**
>
> A **CAPTCHA knowledge base** that shares knowledge, not weapons: real samples, challenge prompts, solving approaches, costs, solver status and failure records for slider, click, grid, rotate, audio and behavioral CAPTCHAs, organized by vendor and type. The documentation has two layers: `docs/<vendor>.md` is the vendor index; `cases/<vendor>/<type>/README.md` is the type page (may contain `text` pseudocode/formulas, never runnable scripts).
>
> Sample copyrights belong to their respective vendors; samples are for research and education only, no commercial use. Rights holders may request removal via an Issue.
>
> **Note**: the detailed documents under `docs/` and `cases/` are written in Simplified Chinese. This English README mirrors the Chinese [README.md](README.md) for navigation and overview.

**Browse samples online**: [eg-captcha-viewer.jimmysmileltl.workers.dev](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) — the home page groups all vendor×type combinations (94, including 7 documented-only); type pages link to official demos; the detail page shows the raw sample on the left and the solving result on the right, with audio playback, manual review and ↑↓ navigation.

> **Access note (mainland China)**: the online viewer is deployed on Cloudflare Workers (`*.workers.dev`); some networks in mainland China may not reach it or may be slow. If it does not open, start from [docs/types.md](docs/types.md), or clone this repository and browse samples and docs locally.

> ⭐ If this repo saves you time collecting CAPTCHA samples or choosing an approach, hit Star so more people can find it.

## Table of Contents

- [What is this](#what-is-this)
- [Core data](#core-data)
- [Quick navigation](#quick-navigation)
- [Vendor overview](#vendor-overview)
- [Solving methods and cost](#solving-methods-and-cost)
- [Repository structure and doc layers](#repository-structure-and-doc-layers)
- [What a single case contains](#what-a-single-case-contains)
- [Online viewer and demo entry points](#online-viewer-and-demo-entry-points)
- [Using as a Claude Code Skill](#using-as-a-claude-code-skill)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Boundaries and license](#boundaries-and-license)
- [Keywords](#keywords)
- [Further reading](#further-reading)

## What is this

`eg_captcha` is a **zero-executable-code CAPTCHA knowledge base and sample archive**: 19 mainstream and long-tail CAPTCHA vendors, 94 vendor×type combinations, and 1,021 real CAPTCHA samples from public demos, trial pages or public challenge pages — each with source, type, method and status. To ask "what does this CAPTCHA look like, how do I recognize it, what does it cost, can it be solved, where does it fail", start from the type page; to ask "which CAPTCHA types does this vendor have and how strong is it overall", start from the vendor index.

| It is | It is not |
|---|---|
| A public CAPTCHA sample and method archive | A solver, SDK or script library |
| A vendor × type × method × cost index | Runnable code or commands |
| Cases with sources, status and review records | Keys, tokens, signature implementations, full bypass steps |
| A knowledge base for selection, teaching and team sharing | Captcha-solving APIs or CAPTCHA bypass services |

**Why bookmark it**

- **19 vendors, one map**: GeeTest, NetEase Yidun, Tencent Captcha, Shumei, Dingxiang, Tianai, Baidu, China UnionPay, Qingtongbu, KgCaptcha, Meituan Yoda, Amazon AWS WAF, reCAPTCHA, hCaptcha, HUMAN Security, DataDome, MTCaptcha, Bilibili, Xiaohongshu/Rednote — mainstream and long-tail alike.
- **1,021 real samples, not hand-drawn diagrams**: slider, jigsaw, rotate, angle, curve, text/icon/word-order clicks, spatial reasoning, grids, voice/audio, scratch cards, obstacle avoidance, PoW/token/invisible, and more.
- **Method + cost together**: `CV` / `DET` / `OCR` / `VLM` / `ASR` / `PROTO` / `ACT` / `AUDIO`, whether a multimodal LLM is involved, and when to switch routes at scale.
- **Failures are archived too**: 18 types have no solver (11 with cases, 7 documented-only), 6 are weak, 6 partially solved, 2 browser-only; why something was not solved is often more informative than "solved".
- **0 executable code, easy to share**: no solvers, tokens, keys, raw requests or commands; type pages only contain `text` pseudocode/formulas — safe for internal sharing, classrooms and teams.
- **Ready for AI**: bundled Claude Code skill queries by vendor/type/method without stuffing the whole repo into context.

**Who it is for**: crawler/reverse engineers, security researchers and risk-control teams, QA, researchers and students, AI-agent builders.
**Not for**: people looking for a ready-made captcha API or bypass service; anyone who wants to use or redistribute samples commercially.

## Core data

| Metric | Value |
|---|---|
| Vendors | 19 |
| Vendor×types | 94 (87 with cases + 7 documented-only) |
| Cases | 1,021 (571 `sample-only` + 388 `result-pending-review` + 62 `solved`) |
| Manual review | 866 reviewed (798 pass / 17 partial / 51 fail); 98 pending / 57 not applicable |
| Type pages | 87 (one per vendor×type with cases) |
| Vendor indexes | 19 (plus type list, methodology and demos: 22 docs in total) |
| Type-level solvers | 60 exists / 2 mixed / 18 none (incl. 7 documented-only) / 6 weak / 6 partial / 2 browser |
| Executable code | 0 (no py/js/html/sh; type pages only include `text` pseudocode/formulas) |
| Repository size | ~474 MiB (mostly images, audio and process diagrams) |

> These numbers are not KPIs: `sample-only` only means samples exist, and `result-pending-review` does not mean passed. Accuracy figures come from source records; manual review verdicts are stored separately in each case's `review` field, with unreviewed cases as `pending` / `not-applicable`.

## Quick navigation

| I want to | Go to |
|---|---|
| Browse all CAPTCHA samples quickly | [Online sample viewer](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) (browse by type, side-by-side, audio) |
| Try CAPTCHAs for real | [Popular demo entry points](#popular-demo-entry-points); full list in [docs/demos.md](docs/demos.md) |
| Check a type's prompt / approach / results | [docs/types.md](docs/types.md) or [Vendor overview](#vendor-overview) → `cases/<vendor>/<type>/README.md` |
| Check a vendor's CAPTCHA types and overall strength | [Vendor overview](#vendor-overview) → `docs/<vendor>.md` |
| See all 87 type pages | [docs/types.md](docs/types.md) (grouped by interaction family; vendor names link to type pages) |
| Choose a method / compare costs | [Solving methods and cost](#solving-methods-and-cost) below; details in [docs/00-methodology.md](docs/00-methodology.md) |
| Find unsolved / weak types | The "Failure and boundaries" / "Why there is no result" sections of type pages |
| Backfill manual review | [skill/eg-captcha/references/review-workflow.md](skill/eg-captcha/references/review-workflow.md) |
| Let Claude use this knowledge | [Using as a Claude Code Skill](#using-as-a-claude-code-skill) |
| Contribute / add a vendor | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Vendor overview

The 19 vendors are listed below; "Types" includes documented-only types, and "Cases" is the actual number of sample groups under `cases/`. Full type tables, representative samples and vendor-level conclusions for each vendor are in its `docs/<vendor>.md`.

| Vendor | Types | Cases | Method focus | Vendor index |
|---|---:|---:|---|---|
| GeeTest | 4 | 48 | CV / PROTO | [GeeTest index](docs/geetest.md) |
| NetEase Yidun | 12 | 120 | CV / DET+OCR+VLM / DET+CV+OCR / DET+OCR+CV | [NetEase Yidun index](docs/yidun.md) |
| Tencent Captcha | 5 | 48 | CV / DET+OCR+VLM | [Tencent Captcha index](docs/tencent.md) |
| Shumei | 5 | 56 | CV / DET+OCR+VLM / DET+OCR+CV | [Shumei index](docs/shumei.md) |
| Dingxiang | 13 | 156 | CV / VLM / CV+VLM / CV+OCR / AUDIO | [Dingxiang index](docs/dingxiang.md) |
| Tianai | 14 | 156 | CV / CV+ACT / VLM / VLM+ACT / DET+OCR+VLM | [Tianai index](docs/tianai.md) |
| China UnionPay | 5 | 48 | CV / VLM / PROTO+ACT | [UnionPay index](docs/cup.md) |
| Qingtongbu | 6 | 84 | CV / DET+OCR+CV / CV+ACT / NONE (rotate) | [Qingtongbu index](docs/qingtongbu.md) |
| KgCaptcha | 5 | 72 | DET+CV+OCR (text-click) / DET+OCR+CV (word-order) / others NONE | [KgCaptcha index](docs/kgcaptcha.md) |
| Meituan Yoda | 5 | 60 | CV / DET+OCR (partial) | [Meituan Yoda index](docs/meituan.md) |
| Amazon AWS WAF | 3 | 24 | VLM / ASR / PROTO | [Amazon AWS WAF index](docs/amazon.md) |
| Google reCAPTCHA | 4 | 36 | VLM / ASR / PROTO | [Google reCAPTCHA index](docs/recaptcha.md) |
| hCaptcha | 3 | 36 | NONE (VLM suggested) | [hCaptcha index](docs/hcaptcha.md) |
| HUMAN Security | 3 | 8 | ACT / NONE | [HUMAN Security index](docs/human-security.md) |
| DataDome | 2 | 13 | AUDIO+ASR / NONE | [DataDome index](docs/datadome.md) |
| MTCaptcha | 1 | 12 | ASR+OCR+VLM | [MTCaptcha index](docs/mtcaptcha.md) |
| Baidu | 1 | 12 | CV+PROTO | [Baidu index](docs/baidu.md) |
| Bilibili | 2 | 18 | CV (GeeTest v3 word / v4 icon-pixel) | [Bilibili index](docs/bilibili.md) |
| Xiaohongshu / Rednote | 1 | 14 | CV+ACT+PROTO (dual-gap / curve mapping) | [Xiaohongshu index](docs/xiaohongshu.md) |

> 7 documented-only types: Yidun `invisible` / `sms`, Tencent `invisible`, UnionPay `slide-no-image`, Tianai `pow`, Amazon `token`, reCAPTCHA `token` (v3). All 94 vendor×type combinations are in [docs/types.md](docs/types.md).

**Representative sample thumbnails** (click to open the type page; one per vendor, full galleries in `docs/<vendor>.md`):

| GeeTest | NetEase Yidun | Tencent Captcha | Shumei |
|---|---|---|---|
| [<img src="cases/geetest/slide/001/bg.png" width="150" alt="GeeTest slider puzzle CAPTCHA sample">](cases/geetest/slide/README.md) | [<img src="cases/yidun/jigsaw/001/bg.jpg" width="150" alt="NetEase Yidun jigsaw slider CAPTCHA sample">](cases/yidun/jigsaw/README.md) | [<img src="cases/tencent/slide/001/bg.png" width="150" alt="Tencent Captcha slider puzzle sample">](cases/tencent/slide/README.md) | [<img src="cases/shumei/slide/001/bg.jpg" width="150" alt="Shumei slider puzzle CAPTCHA sample">](cases/shumei/slide/README.md) |

| Dingxiang | Tianai | China UnionPay | Qingtongbu |
|---|---|---|---|
| [<img src="cases/dingxiang/slide/001/bg.webp" width="150" alt="Dingxiang slider puzzle CAPTCHA sample">](cases/dingxiang/slide/README.md) | [<img src="cases/tianai/slide/001/bg.jpg" width="150" alt="Tianai slider puzzle CAPTCHA sample">](cases/tianai/slide/README.md) | [<img src="cases/cup/slide/001/bg.png" width="150" alt="China UnionPay slider puzzle CAPTCHA sample">](cases/cup/slide/README.md) | [<img src="cases/qingtongbu/slide/001/bg.jpg" width="150" alt="Qingtongbu slider puzzle CAPTCHA sample">](cases/qingtongbu/slide/README.md) |

| KgCaptcha | Meituan Yoda | Amazon AWS WAF | Google reCAPTCHA |
|---|---|---|---|
| [<img src="cases/kgcaptcha/slide/001/bg.png" width="150" alt="KgCaptcha slider puzzle CAPTCHA sample">](cases/kgcaptcha/slide/README.md) | [<img src="cases/meituan/slide/001/bg.jpg" width="150" alt="Meituan Yoda slider puzzle CAPTCHA sample">](cases/meituan/slide/README.md) | [<img src="cases/amazon/grid/001/bg.jpg" width="150" alt="Amazon AWS WAF grid CAPTCHA sample">](cases/amazon/grid/README.md) | [<img src="cases/recaptcha/grid-independent/001/bg.jpg" width="150" alt="Google reCAPTCHA independent-tile grid sample">](cases/recaptcha/grid-independent/README.md) |

| hCaptcha | HUMAN Security | DataDome | MTCaptcha |
|---|---|---|---|
| [<img src="cases/hcaptcha/area-select/001/bg.png" width="150" alt="hCaptcha area-select CAPTCHA sample">](cases/hcaptcha/area-select/README.md) | [<img src="cases/human-security/press-hold/001/bg.png" width="150" alt="HUMAN Security press-hold challenge sample">](cases/human-security/press-hold/README.md) | [<img src="cases/datadome/slide/001/bg.png" width="150" alt="DataDome slider challenge sample">](cases/datadome/slide/README.md) | [<img src="cases/mtcaptcha/text/001/bg.gif" width="150" alt="MTCaptcha text CAPTCHA sample">](cases/mtcaptcha/text/README.md) |

| Baidu | Bilibili | Xiaohongshu / Rednote |
|---|---|---|
| [<img src="cases/baidu/rotate/001/bg.png" width="150" alt="Baidu rotate CAPTCHA sample">](cases/baidu/rotate/README.md) | [<img src="cases/bilibili/icon-click/001/bg.jpg" width="150" alt="Bilibili icon-click CAPTCHA sample">](cases/bilibili/icon-click/README.md) | [<img src="cases/xiaohongshu/slide/001/bg.png" width="150" alt="Xiaohongshu dual-gap slider CAPTCHA sample">](cases/xiaohongshu/slide/README.md) |

## Solving methods and cost

| Method | Uses LLM? | Suited for | Representative types / vendors | Cost |
|---|---|---|---|---|
| `CV` | No | gaps, edges, geometry, templates | GeeTest slide / Yidun jigsaw / Dingxiang jigsaw / Yidun word-group | Lowest; cheaper at scale |
| `DET` | No | icons, grids, character boxes | Yidun text-click / Tencent text-click / Tianai icon-click | Medium; needs weights/labels |
| `OCR` | No | text clicks, fonts, word order | Yidun text-click / Tencent text-click / MTCaptcha (OCR fallback) | Low–medium |
| `VLM` | **Yes** | semantic clicks, spatial reasoning, grids, long tail | reCAPTCHA grid / Amazon grid / hCaptcha area-select (suggested) | **Cheapest to start; billed per call** |
| `ASR` | No | audio dictation, voice verification | Amazon audio / reCAPTCHA audio / DataDome audio | Medium |
| `AUDIO` | No | energy VAD, MFCC templates, audio DSP | Dingxiang voice / DataDome audio | Low–medium |
| `PROTO` | No | board enumeration, tokens, PoW | GeeTest gobang / Amazon token / reCAPTCHA v3 | Low |
| `ACT` | No | trajectories, press-hold, invisible | UnionPay no-image / HUMAN press-hold | Low |
| `NONE` | — | Not attempted; suggested route in parentheses | KgCaptcha / hCaptcha / Qingtongbu | — |

**Rule of thumb**: coordinates first CV/DET, text first OCR/DET, semantics and long tail first VLM, audio first AUDIO/ASR, no visible prompt first PROTO/ACT.

**Cost notes**: VLM needs no training data or labels and is great for semantic, long-tail and grid challenges; CV is cheaper and more stable at scale. A common combination is CV/OCR for localization and VLM only for disagreements or semantic points (e.g. `DET+OCR+VLM`). Full taxonomy, evidence levels, status definitions and failure attribution are in [docs/00-methodology.md](docs/00-methodology.md).

## Repository structure and doc layers

```text
eg_captcha/
├── README.md                  # Chinese README: overview, stats and navigation
├── README.en.md               # English README (this page)
├── CHANGELOG.md               # Full changelog
├── CONTRIBUTING.md            # Curation rules, case contract, doc rules
├── NOTICE.md                  # Sources, copyright and disclaimer
├── LICENSE                    # CC BY-NC-SA 4.0
├── docs/
│   ├── screenshots/           # README banner (banner*.webp) and online-viewer screenshots
│   ├── <vendor>.md            # Vendor index (19 files): type table, samples, conclusions
│   ├── types.md               # Full type list: grouped by interaction family, links to 87 type pages
│   ├── demos.md               # Official / third-party demo entry points
│   └── 00-methodology.md      # Methodology: taxonomy, method tags, status and evidence
├── cases/<vendor>/<type>/
│   ├── README.md              # Type page: prompt / samples / difficulties / approach / results / failures
│   └── <NNN>/                 # Single case: meta.json + media + optional answer/result/annotated image
└── skill/eg-captcha/          # Claude Code retrieval skill (Markdown only)
    ├── SKILL.md
    └── references/            # Repo map, method/cost, review workflow
```

**How to read the two doc layers**:

| I want to check | Go to |
|---|---|
| What a type looks like, how it is solved, results and failure modes | **Type page** `cases/<vendor>/<type>/README.md` |
| Which types a vendor has, method focus and overall strength | **Vendor index** `docs/<vendor>.md` |
| Which types exist across the repo and how they are grouped | [docs/types.md](docs/types.md) |
| Method tags, cost, status, evidence levels, failure attribution | [docs/00-methodology.md](docs/00-methodology.md) |
| A single sample's source, method, solver and review fields | `cases/<vendor>/<type>/<NNN>/meta.json` |

## What a single case contains

Using `cases/geetest/slide/001` as an example:

| Raw sample | Solved annotation |
|---|---|
| <img src="cases/geetest/slide/001/bg.png" width="260" alt="GeeTest slide 001 raw CAPTCHA sample"> | <img src="cases/geetest/slide/001/annotated.png" width="260" alt="GeeTest slide 001 solved annotation"> |

| File | Purpose |
|---|---|
| `README.md` (type directory) | Type page: prompt, representative samples, approach/pseudocode, results and review, failure boundaries |
| `meta.json` | Source, type, variant, media, `method`, `solver`, `review` |
| `bg.*` / `aux-01.*` / `audio.*` | Raw main image, auxiliary image, audio |
| `restored.*` / `solved.*` | Restored background, final result / merged preview (source visualization, not re-verified) |
| `denoised.*` / `split.*` | Denoising comparison, character / icon splits |
| `mark.*` / `trajectory.*` / `process-NN-*.*` | Location marks, solving trajectory, source solver process images (ordered by `meta.process`) |
| `annotated.png` | Answer visualization; only for cases with results (`result-pending-review` / `solved`) |
| `answer.txt` / `result.json` | Answer and raw result; only for cases with results (`result-pending-review` / `solved`) |

Case `001`: `CV` (masked gradient + NCC), 12/12 offline, no online submission record, review `pass` (12/12 passed). Full breakdown in the [GeeTest slide type page](cases/geetest/slide/README.md); `sample-only` cases only have `meta.json` + media, no answer files.

## Online viewer and demo entry points

The [online CAPTCHA sample viewer](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) browses all cases by type, raw data on the left and final results on the right, with audio playback, manual review and ↑↓ navigation; type pages link to official demos.

### UI screenshots

| Home: browse by vendor × type | Type page: all cases of a type and official demos |
|---|---|
| [<img src="docs/screenshots/viewer-home.png" width="430" alt="eg_captcha online viewer home: 19 vendors, 94 vendor×types, 1,021 samples">](docs/screenshots/viewer-home.png) | [<img src="docs/screenshots/viewer-type.png" width="430" alt="eg_captcha online viewer type page: GeeTest slide 12 cases and official demo">](docs/screenshots/viewer-type.png) |

| Case detail: raw sample on the left, final result and answer on the right |
|---|
| [<img src="docs/screenshots/viewer-detail.png" width="880" alt="eg_captcha online viewer case detail: Xiaohongshu dual-gap slider raw data vs solved result, answer and manual review">](docs/screenshots/viewer-detail.png) |

### Popular demo entry points

| Vendor / service | Entry | Available types |
|---|---|---|
| GeeTest | <https://www.geetest.com/en/adaptive-captcha-demo> | slide / icon / gobang / iconcrush |
| NetEase Yidun | <https://dun.163.com/trial/jigsaw> | slider, invisible, inference jigsaw |
| Google reCAPTCHA | <https://www.google.com/recaptcha/api2/demo> | image / audio / v3 |
| hCaptcha | <https://accounts.hcaptcha.com/demo> | area-select / binary / drag-drop |
| Dingxiang | <https://www.dingxiang-inc.com/business/captcha> | 13 challenge types |
| Cap.guru / 2Captcha | <https://test.cap.guru/demo/hcap#hcap2> · <https://2captcha.com/demo> | hCaptcha / reCAPTCHA / GeeTest, etc. |

> Full official/third-party entry points and notes on vendors without public demos are in [docs/demos.md](docs/demos.md). Third-party demos are only for experiencing challenge formats and do not imply endorsement.

## Using as a Claude Code Skill

With `skill/eg-captcha` installed, Claude consults this repo first for CAPTCHA method selection, cost and samples instead of making up "this CAPTCHA can be solved by model X". The skill is pure Markdown: no solver code, no Python environment needed.

**Option 1: use in-repo (no copy)** — have Claude read `skill/eg-captcha/SKILL.md` directly, or say "use the eg-captcha skill" in your prompt.

**Option 2: install globally (recommended for long-term use)** — copy the whole `skill/eg-captcha/` directory into Claude Code's global skills directory:

- Windows: `%USERPROFILE%\.claude\skills\eg-captcha`
- macOS / Linux: `~/.claude/skills/eg-captcha`

Restart the Claude Code session after copying; `eg-captcha` should appear in the available skills list. When installed globally, the skill needs to locate the repository: set the `EG_CAPTCHA_ROOT` environment variable to the repo root, or write the path into `references/local-path.md` in the global skill directory (that file is not distributed with the repo, avoiding personal paths in git).

**Usage**: ask trigger-word questions such as "What method does eg_captcha use for GeeTest slide, and what is the cost?", or call `/eg-captcha` explicitly. It only reads README, `docs/` and `cases/`, and covers method selection, cost and review backfill; for actual solver code use `captcha-solver`.

## FAQ

### What is eg_captcha? Can it solve CAPTCHAs for me?

`eg_captcha` is a **zero-executable-code CAPTCHA knowledge base**, not a solving tool. It contains no solvers, APIs, tokens, signatures or calling code; type pages only contain non-executable `text` pseudocode/formulas. It helps you judge the challenge type, recognition method, cost and credibility; for implementation, write your own or use the corresponding solver project.

### Which CAPTCHA vendors and types are covered?

19 vendors, 94 vendor×type combinations, 87 type pages, 1,021 samples. They cover slider puzzles, jigsaw, rotate, angle, curve, text/icon/word-order clicks, spatial reasoning, grids, voice/audio, scratch cards, obstacle avoidance, PoW/token/invisible, etc. Full list in [docs/types.md](docs/types.md); vendor indexes in [Vendor overview](#vendor-overview).

### Why do some types have no solver?

Some are server-side risk control or have no visible prompt; some are not worth the effort; some were not attempted in the source project. The type table marks them `NONE(...)` with a suggested route, usually starting with VLM.

### Are the accuracy numbers trustworthy?

Accuracy figures in the docs come from source records and have not been re-verified by this repo; manual review verdicts are stored separately in each case's `meta.json` `review` field. Currently 98 results await manual review and 57 cases have no result to review; `sample-only` only means samples exist, not solved; `result-pending-review` does not mean passed either.

### Can the CAPTCHA samples be used commercially? What about copyright?

No. CAPTCHA sample copyrights belong to their respective vendors; they are for research and education only, and commercial use or redistribution is prohibited. The documentation is under CC BY-NC-SA 4.0; samples are not covered by the document license.

### How is this different from CAPTCHA solver or model repositories?

Most other repositories ship solvers or models; this one provides a readable knowledge index: samples, methods, costs and failure reasons — even "not solved" is archived — good for selection, teaching and team sharing. The English community project [FuckCaptcha](https://github.com/vsmutok/FuckCaptcha) focuses on identification signals, difficulty ratings and the tooling ecosystem, complementing this repo; overlapping vendor indexes and type pages include external references.

### How do I contribute a new vendor or type?

Follow section 9 of [CONTRIBUTING.md](CONTRIBUTING.md): collect assets → cases (`meta.json` + media) → type page `cases/<vendor>/<type>/README.md` → vendor index `docs/<vendor>.md` → `docs/types.md` / README / skill stats → viewer build. Public sources only; no executable code; cover first, solvers later. Found an error or want to add something? Open an Issue.

## Changelog

Full history (76 entries, since 2026-11) in [CHANGELOG.md](CHANGELOG.md).

- **2026-12-16**: Added bilingual README banners at the top (`docs/screenshots/banner.webp` / `banner-en.webp`): dark gradient with a real CAPTCHA sample collage and stats (19 vendors / 94 vendor×types / 87 type pages / 1,021 samples / 0 executable code).
- **2026-12-16**: Added this English README ([README.en.md](README.en.md)), synced with the Chinese README; both READMEs now have a language switcher at the top (简体中文 / English).
- **2026-12-16**: Added external references for overlapping types based on the English community project FuckCaptcha: 10 overlapping vendor indexes gained "identification signals" (script/container/domain/cookie clues, version tiers and token lifecycle); 55 type pages gained guide links in section 8 (37 overlapping-vendor type pages + 16 generic Slider/Text/Audio type pages + 2 Bilibili GeeTest variant pages); docs/types.md, docs/bilibili.md, README and NOTICE updated accordingly.
- **2026-12-14**: Full re-run of KgCaptcha word-order `kgcaptcha/word-order` (24 groups); after denoise enhancement, 5 answers confirmed correct by the user (22/24 answered). See the [type page](cases/kgcaptcha/word-order/README.md).
- **2026-12-13**: Added 14 Xiaohongshu dual-gap slider `xiaohongshu/slide` cases (`solved`); Tencent spatial, Dingxiang word-order, Dingxiang voice and KgCaptcha word-order upgraded to zero-LLM local solvers.
- **2026-12-05**: NetEase Yidun spatial `yidun/spatial` switched to a zero-LLM local CV solver, 12/12 offline correct.
- **2026-11-25**: Google reCAPTCHA image challenge verified with a local VLM loop online; NetEase Yidun word-group locked "the recognition layer is the ceiling".

## Boundaries and license

- The repository contains no source code, scripts, SDKs, keys, tokens or raw requests; for actual solving, use the corresponding solver project.
- Documentation is under CC BY-NC-SA 4.0; CAPTCHA sample copyrights belong to their respective vendors; samples are for research and education only, and commercial use or redistribution is prohibited. Samples are not covered by the document license.
- This repo is published as a "public non-commercial research archive", not open-source software in the OSI sense.
- Full sources, removal channels and disclaimer are in [NOTICE.md](NOTICE.md).

## Keywords

**Chinese**: 验证码、验证码识别、验证码样本、验证码数据集、滑块验证码、点选验证码、九宫格验证码、旋转验证码、音频验证码、行为验证码、人机验证、风控、极验、网易易盾、腾讯云验证码、数美、顶象、天爱、中国银联、企讯通、凯格、美团 Yoda、百度、哔哩哔哩 B站、HUMAN Security、DataDome、MTCaptcha、小红书。

**English**: CAPTCHA, CAPTCHA dataset, CAPTCHA samples, CAPTCHA recognition, CAPTCHA solver benchmark, slider CAPTCHA, click CAPTCHA, grid CAPTCHA, audio CAPTCHA, reCAPTCHA, hCaptcha, GeeTest, AWS WAF, DataDome, MTCaptcha, visual reasoning, multimodal LLM.

## Further reading

| Document | Contents |
|---|---|
| [Online sample viewer](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) | Browse by type, raw on the left / result on the right, audio and manual review |
| [docs/types.md](docs/types.md) | Full type list (by interaction family; vendor names link to type pages) |
| [docs/00-methodology.md](docs/00-methodology.md) | Method tags, cost, evidence levels, failure archive |
| [docs/demos.md](docs/demos.md) | All official / third-party demo entry points |
| [FuckCaptcha](https://github.com/vsmutok/FuckCaptcha) | English community CAPTCHA field guide (CC0 1.0): identification signals, difficulty ratings and the open-source/commercial tooling ecosystem for 40+ types; complements this repo, and overlapping vendor indexes and type pages link to it |
| [README.md](README.md) | Chinese README (default) |
| [CHANGELOG.md](CHANGELOG.md) | Full changelog (76 entries) |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Directory / naming / case contract / doc rules |
| [NOTICE.md](NOTICE.md) | Sources, copyright, disclaimer, removal channels |
| [skill/eg-captcha/SKILL.md](skill/eg-captcha/SKILL.md) | Claude Code skill |

---

**Found this useful? Hit Star ⭐; found an issue? Open an Issue; want to add a vendor/type? See [CONTRIBUTING.md](CONTRIBUTING.md).**

![eg_captcha — 验证码知识库与真实验证码样本档案](docs/screenshots/banner.webp)

# eg_captcha — 验证码知识库与真实验证码样本档案

**语言 / Language**：**简体中文** · [English](README.en.md)

![vendors](https://img.shields.io/badge/vendors-19-brightgreen?style=flat-square)
![vendor types](https://img.shields.io/badge/vendor_types-94-blue?style=flat-square)
![type pages](https://img.shields.io/badge/type_pages-87-9cf?style=flat-square)
![cases](https://img.shields.io/badge/cases-1021-blueviolet?style=flat-square)
![code](https://img.shields.io/badge/runnable_code-0-red?style=flat-square)
![review](https://img.shields.io/badge/review-98_pending-orange?style=flat-square)
![license](https://img.shields.io/badge/license-CC_BY--NC--SA_4.0-lightgrey?style=flat-square)
[![live viewer](https://img.shields.io/badge/live-viewer-5eead4?style=flat-square)](https://eg-captcha-viewer.jimmysmileltl.workers.dev/)

> **19 家厂商 · 94 个厂商×类型 · 87 个类型页 · 1021 组真实验证码样本 · 0 可执行代码**
>
> 一个不发放武器、只沉淀知识的**验证码知识库（CAPTCHA knowledge base）**：按厂商与类型整理滑块验证码、点选验证码、九宫格、旋转、音频与行为验证码的真实样本、题面、求解方法、成本、求解器状态与失败档案。文档分两层：`docs/<vendor>.md` 是厂商索引，`cases/<vendor>/<type>/README.md` 是类型详解（可含 `text` 伪代码/公式，不含可运行脚本）。
>
> 样本版权归各厂商，仅用于研究与教学，禁止商用；权利人可通过 Issue 要求删除。

**在线浏览验证码样本**：[eg-captcha-viewer.jimmysmileltl.workers.dev](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) — 首页按类型聚合（94 个厂商×类型，含 7 个仅文档），类型页附官方体验入口；详情页左原始样本、右求解结果，支持音频播放、人工审核与 ↑↓ 切换案例。

> **国内访问提示**：在线浏览器部署在 Cloudflare Workers（`*.workers.dev`），中国大陆部分网络可能无法直连或速度较慢；如打不开，可直接从 [docs/types.md](docs/types.md) 进入类型页，或在克隆本仓库后本地查看样本与文档。

**English**：[README.en.md](README.en.md) — A zero-code CAPTCHA knowledge base: 19 vendors, 94 vendor×type combinations, 1,021 real samples, method/cost tags and honest failure records.

> ⭐ 如果这个库帮你省下收集验证码样本或技术选型的时间，点个 Star，让更多人找到它。

## 目录

- [这是什么](#这是什么)
- [核心数据](#核心数据)
- [快速导航](#快速导航)
- [厂商总览](#厂商总览)
- [验证码求解方法与成本](#验证码求解方法与成本)
- [仓库结构与文档层级](#仓库结构与文档层级)
- [单组案例包含什么](#单组案例包含什么)
- [在线浏览器与体验入口](#在线浏览器与体验入口)
- [作为 Claude Code Skill 使用](#作为-claude-code-skill-使用)
- [English Overview](#english-overview)
- [常见问题](#常见问题)
- [更新日志](#更新日志)
- [边界与许可](#边界与许可)
- [关键词](#关键词)
- [延伸阅读](#延伸阅读)

## 这是什么

`eg_captcha` 是一个**无可执行代码的验证码知识库与样本档案**：收录 19 家主流与长尾验证码厂商、94 个厂商×类型组合、1021 组来自公开 demo、体验页或公开挑战页的真实验证码样本，每组都有来源、类型、方法与状态。查找「某个验证码长什么样、用什么方法识别、成本如何、能不能解、哪里会失败」，从类型页进；查找「某厂商有哪些验证码类型、整体强弱」，从厂商索引进。

| 是 | 不是 |
|---|---|
| 公开验证码样本与方法档案 | 求解器、SDK、脚本库 |
| 厂商 × 类型 × 方法 × 成本索引 | 可直接运行的代码或命令 |
| 带来源、状态、审查记录的案例 | 密钥、token、签名实现、完整绕过步骤 |
| 适合选型、教学、团队分享的知识库 | 打码 API 或验证码绕过服务 |

**为什么值得收藏**

- **19 家厂商，一张地图**：极验、网易易盾、腾讯云、数美、顶象、天爱、百度、中国银联、企讯通、凯格、美团、Amazon AWS WAF、reCAPTCHA、hCaptcha、HUMAN Security、DataDome、MTCaptcha、哔哩哔哩 B站、小红书，主流与长尾都在。
- **1021 组真实样本，不是手绘示意图**：覆盖滑块、拼图、旋转、角度、曲线、文字/图标/语序点选、空间推理、九宫格、语音/音频、刮刮卡、障碍躲避、PoW/Token/无感等题型。
- **方法 + 成本，一起给**：`CV` / `DET` / `OCR` / `VLM` / `ASR` / `PROTO` / `ACT` / `AUDIO`，标明是否借助多模态 LLM，以及量大时该不该换路线。
- **失败也归档**：18 个类型没有求解器（11 个有案例，7 个仅文档）、6 个效果差、6 个部分进展、2 个只能靠浏览器；为什么没解，往往比“能解”更有信息量。
- **0 可执行代码，分享无压力**：没有 solver、token、密钥、原始报文或命令；类型页只含 `text` 伪代码/公式，适合在公司内部、课堂和团队里传阅。
- **AI 也能直接用**：自带 Claude Code skill，按厂商/类型/方法检索，不用把整库塞进上下文。

**适合谁**：爬虫/逆向工程师、安全研究与风控、QA、研究者与学生、做 AI Agent 的工具作者。
**不适合谁**：想直接拿现成打码 API 或绕过服务的人；想商用或再分发样本的人。

## 核心数据

| 指标 | 数值 |
|---|---|
| 厂商 | 19 家 |
| 厂商×类型 | 94 个（87 个有案例 + 7 个仅文档） |
| 案例 | 1021 组（571 个纯样本 `sample-only` + 388 个结果待审 `result-pending-review` + 62 个已解 `solved`） |
| 人工审核 | 866 组已审（通过 798 / 部分正确 17 / 未通过 51）；待审 98 / 不适用 57 |
| 类型页 | 87 篇（每个有案例的厂商×类型一篇） |
| 厂商索引 | 19 篇（另有类型清单、方法论、体验入口，共 22 篇 docs） |
| 类型级求解器 | 有 60 / 混合 2 / 无 18（含 7 个仅文档类型）/ 效果差 6 / 部分进展 6 / 需浏览器 2 |
| 可执行代码 | 0（无 py/js/html/sh；类型页仅 `text` 伪代码/公式） |
| 仓库体积 | 约 474 MiB（以图片、音频与过程图为主） |

> 这些数字不是 KPI：`sample-only` 只代表有样本，`result-pending-review` 也不代表已通过。准确率来自源记录；人工审核结论单独记录在每个案例的 `review` 字段，未审案例为 `pending` / `not-applicable`。

## 快速导航

| 你想 | 去哪里 |
|---|---|
| 快速浏览全部验证码样本 | [在线验证码样本浏览器](https://eg-captcha-viewer.jimmysmileltl.workers.dev/)（按类型浏览、左右对照、音频） |
| 实际体验验证码 | [热门体验入口](#热门体验入口)；完整列表见 [docs/demos.md](docs/demos.md) |
| 查某个类型的题面 / 思路 / 结果 | 从 [docs/types.md](docs/types.md) 或[厂商总览](#厂商总览)进入 `cases/<vendor>/<type>/README.md` |
| 查某家厂商的验证码类型与整体强弱 | 从[厂商总览](#厂商总览)进入 `docs/<vendor>.md` |
| 查全部 87 个类型页 | [docs/types.md](docs/types.md)（按交互族分组，厂商名直达类型页） |
| 选方法 / 看成本 | 下方[验证码求解方法与成本](#验证码求解方法与成本)；完整口径见 [docs/00-methodology.md](docs/00-methodology.md) |
| 找没解 / 效果差的类型 | 类型页的“失败与边界”“为什么没有结果”节 |
| 回填人工审查 | [skill/eg-captcha/references/review-workflow.md](skill/eg-captcha/references/review-workflow.md) |
| 让 Claude 用这套知识 | [作为 Claude Code Skill 使用](#作为-claude-code-skill-使用) |
| 参与整理 / 新增厂商 | [CONTRIBUTING.md](CONTRIBUTING.md) |

## 厂商总览

19 家厂商如下；「类型」含 documented-only 类型，「案例」为 `cases/` 下的实际样本组数。每家厂商的完整类型表、代表样本与厂商级结论见对应 `docs/<vendor>.md`。

| 厂商 | 类型 | 案例 | 方法重点 | 厂商索引 |
|---|---:|---:|---|---|
| 极验 GeeTest | 4 | 48 | CV / PROTO | [极验 GeeTest 验证码索引](docs/geetest.md) |
| 网易易盾 | 12 | 120 | CV / DET+OCR+VLM / DET+CV+OCR / DET+OCR+CV | [网易易盾验证码索引](docs/yidun.md) |
| 腾讯云验证码 | 5 | 48 | CV / DET+OCR+VLM | [腾讯云验证码索引](docs/tencent.md) |
| 数美 | 5 | 56 | CV / DET+OCR+VLM / DET+OCR+CV | [数美验证码索引](docs/shumei.md) |
| 顶象 | 13 | 156 | CV / VLM / CV+VLM / CV+OCR / AUDIO | [顶象验证码索引](docs/dingxiang.md) |
| 天爱 | 14 | 156 | CV / CV+ACT / VLM / VLM+ACT / DET+OCR+VLM | [天爱验证码索引](docs/tianai.md) |
| 中国银联 | 5 | 48 | CV / VLM / PROTO+ACT | [中国银联验证码索引](docs/cup.md) |
| 企讯通 | 6 | 84 | CV / DET+OCR+CV / CV+ACT / NONE（rotate） | [企讯通验证码索引](docs/qingtongbu.md) |
| 凯格 | 5 | 72 | DET+CV+OCR（文字点选）/ DET+OCR+CV（语序点选）/ 其余 NONE | [凯格验证码索引](docs/kgcaptcha.md) |
| 美团 Yoda | 5 | 60 | CV / DET+OCR（部分进展） | [美团 Yoda 验证码索引](docs/meituan.md) |
| Amazon AWS WAF | 3 | 24 | VLM / ASR / PROTO | [Amazon AWS WAF 验证码索引](docs/amazon.md) |
| Google reCAPTCHA | 4 | 36 | VLM / ASR / PROTO | [Google reCAPTCHA 验证码索引](docs/recaptcha.md) |
| hCaptcha | 3 | 36 | NONE（建议 VLM） | [hCaptcha 验证码索引](docs/hcaptcha.md) |
| HUMAN Security | 3 | 8 | ACT / NONE | [HUMAN Security 验证码索引](docs/human-security.md) |
| DataDome | 2 | 13 | AUDIO+ASR / NONE | [DataDome 验证码索引](docs/datadome.md) |
| MTCaptcha | 1 | 12 | ASR+OCR+VLM | [MTCaptcha 验证码索引](docs/mtcaptcha.md) |
| 百度 Baidu | 1 | 12 | CV+PROTO | [百度验证码索引](docs/baidu.md) |
| 哔哩哔哩 B站 | 2 | 18 | CV（极验 v3 word / v4 icon-pixel） | [哔哩哔哩 B站验证码索引](docs/bilibili.md) |
| 小红书 rednote | 1 | 14 | CV+ACT+PROTO（双缺口 / 曲线映射） | [小红书验证码索引](docs/xiaohongshu.md) |

> 7 个仅文档（documented-only）类型：易盾 `invisible` / `sms`、腾讯 `invisible`、银联 `slide-no-image`、天爱 `pow`、Amazon `token`、reCAPTCHA `token`（v3）。全量 94 个厂商×类型见 [docs/types.md](docs/types.md)。

**代表样本缩略图**（点击进入对应类型页；每家一张，完整图库见 `docs/<vendor>.md`）：

| 极验 | 网易易盾 | 腾讯云 | 数美 |
|---|---|---|---|
| [<img src="cases/geetest/slide/001/bg.png" width="150" alt="极验 GeeTest 滑动拼图验证码样本">](cases/geetest/slide/README.md) | [<img src="cases/yidun/jigsaw/001/bg.jpg" width="150" alt="网易易盾 滑块拼图验证码样本">](cases/yidun/jigsaw/README.md) | [<img src="cases/tencent/slide/001/bg.png" width="150" alt="腾讯云 滑动拼图验证码样本">](cases/tencent/slide/README.md) | [<img src="cases/shumei/slide/001/bg.jpg" width="150" alt="数美 滑动拼图验证码样本">](cases/shumei/slide/README.md) |

| 顶象 | 天爱 | 中国银联 | 企讯通 |
|---|---|---|---|
| [<img src="cases/dingxiang/slide/001/bg.webp" width="150" alt="顶象 滑动拼图验证码样本">](cases/dingxiang/slide/README.md) | [<img src="cases/tianai/slide/001/bg.jpg" width="150" alt="天爱 滑动拼图验证码样本">](cases/tianai/slide/README.md) | [<img src="cases/cup/slide/001/bg.png" width="150" alt="中国银联 滑动拼图验证码样本">](cases/cup/slide/README.md) | [<img src="cases/qingtongbu/slide/001/bg.jpg" width="150" alt="企讯通 滑动拼图验证码样本">](cases/qingtongbu/slide/README.md) |

| 凯格 | 美团 Yoda | Amazon AWS WAF | Google reCAPTCHA |
|---|---|---|---|
| [<img src="cases/kgcaptcha/slide/001/bg.png" width="150" alt="凯格 滑动拼图验证码样本">](cases/kgcaptcha/slide/README.md) | [<img src="cases/meituan/slide/001/bg.jpg" width="150" alt="美团 Yoda 滑动拼图验证码样本">](cases/meituan/slide/README.md) | [<img src="cases/amazon/grid/001/bg.jpg" width="150" alt="Amazon AWS WAF 九宫格验证码样本">](cases/amazon/grid/README.md) | [<img src="cases/recaptcha/grid-independent/001/bg.jpg" width="150" alt="Google reCAPTCHA 独立子图九宫格验证码样本">](cases/recaptcha/grid-independent/README.md) |

| hCaptcha | HUMAN Security | DataDome | MTCaptcha |
|---|---|---|---|
| [<img src="cases/hcaptcha/area-select/001/bg.png" width="150" alt="hCaptcha 区域点选验证码样本">](cases/hcaptcha/area-select/README.md) | [<img src="cases/human-security/press-hold/001/bg.png" width="150" alt="HUMAN Security 按压验证样本">](cases/human-security/press-hold/README.md) | [<img src="cases/datadome/slide/001/bg.png" width="150" alt="DataDome 滑块验证码样本">](cases/datadome/slide/README.md) | [<img src="cases/mtcaptcha/text/001/bg.gif" width="150" alt="MTCaptcha 字符验证码样本">](cases/mtcaptcha/text/README.md) |

| 百度 | 哔哩哔哩 B站 | 小红书 |
|---|---|---|
| [<img src="cases/baidu/rotate/001/bg.png" width="150" alt="百度 旋转验证码样本">](cases/baidu/rotate/README.md) | [<img src="cases/bilibili/icon-click/001/bg.jpg" width="150" alt="哔哩哔哩 B站 图标点选验证码样本">](cases/bilibili/icon-click/README.md) | [<img src="cases/xiaohongshu/slide/001/bg.png" width="150" alt="小红书 双缺口滑块验证码样本">](cases/xiaohongshu/slide/README.md) |

## 验证码求解方法与成本

| 方法 | 用 LLM？ | 适合 | 代表类型 / 厂商 | 成本 |
|---|---|---|---|---|
| `CV` | 否 | 缺口、边缘、几何、模板 | 极验 slide / 易盾 jigsaw / 顶象 jigsaw / 易盾 word-group | 最低；量大更省 |
| `DET` | 否 | 图标、网格、字符框 | 易盾 text-click / 腾讯 text-click / 天爱 icon-click | 中；需权重/标注 |
| `OCR` | 否 | 文字点选、字体、语序 | 易盾 text-click / 腾讯 text-click / MTCaptcha（OCR 兜底） | 低-中 |
| `VLM` | **是** | 语义点选、空间推理、网格、长尾 | reCAPTCHA grid / Amazon grid / hCaptcha area-select（建议） | **起步最便宜；按调用计费** |
| `ASR` | 否 | 音频听写、语音验证 | Amazon audio / reCAPTCHA audio / DataDome audio | 中 |
| `AUDIO` | 否 | 能量 VAD、MFCC 模板、音频 DSP | 顶象 voice / DataDome audio | 低-中 |
| `PROTO` | 否 | 棋盘枚举、token、PoW | 极验 gobang / Amazon token / reCAPTCHA v3 | 低 |
| `ACT` | 否 | 轨迹、按压、无感 | 银联 no-image / HUMAN press-hold | 低 |
| `NONE` | — | 未做，括号内为建议路线 | 凯格 / hCaptcha / 企讯通 | — |

**选型口诀**：坐标题先 CV/DET，文字题先 OCR/DET，语义与长尾题先 VLM，声音题先 AUDIO/ASR，无题面题看 PROTO/ACT。

**成本判断**：VLM 不需要训练数据和标注，适合语义题、长尾题、网格题；量大时 CV 更便宜、更稳定。常见组合是 CV/OCR 先定位，VLM 只对分歧点或语义点调用（如 `DET+OCR+VLM`）。完整的分类法、证据等级、状态口径与失败归因见 [docs/00-methodology.md](docs/00-methodology.md)。

## 仓库结构与文档层级

```text
eg_captcha/
├── README.md                  # 项目总览、统计与导航（本页）
├── CHANGELOG.md               # 完整更新日志
├── CONTRIBUTING.md            # 整理规则、案例契约、文档规则
├── NOTICE.md                  # 来源、版权与免责声明
├── LICENSE                    # CC BY-NC-SA 4.0
├── docs/
│   ├── screenshots/           # README 横幅（banner*.webp）与在线浏览器界面截图
│   ├── <vendor>.md            # 厂商索引（19 篇）：类型总表、代表样本、厂商级结论
│   ├── types.md               # 全量类型清单：按交互族分组，链接到 87 个类型页
│   ├── demos.md               # 官方 / 第三方体验入口
│   └── 00-methodology.md      # 方法论总纲：分类、方法标签、状态与证据
├── cases/<vendor>/<type>/
│   ├── README.md              # 类型页：题面 / 样本 / 难点 / 思路 / 结果 / 失败
│   └── <NNN>/                 # 单组案例：meta.json + 媒体 + 可选答案/结果/标注图
└── skill/eg-captcha/          # Claude Code 检索 skill（纯 Markdown）
    ├── SKILL.md
    └── references/            # 仓库索引、方法成本、审查流程
```

**两层文档怎么读**：

| 你想查 | 去哪里 |
|---|---|
| 某个类型长什么样、怎么解、结果如何、哪里会失败 | **类型页** `cases/<vendor>/<type>/README.md` |
| 某厂商有哪些类型、方法重点、整体强弱 | **厂商索引** `docs/<vendor>.md` |
| 全库有哪些类型、按交互族怎么分类 | [docs/types.md](docs/types.md) |
| 方法标签、成本、状态、证据等级、失败归因 | [docs/00-methodology.md](docs/00-methodology.md) |
| 单组样本的来源、方法、求解器与审查字段 | `cases/<vendor>/<type>/<NNN>/meta.json` |

## 单组案例包含什么

以 `cases/geetest/slide/001` 为例：

| 原始样本 | 求解标注 |
|---|---|
| <img src="cases/geetest/slide/001/bg.png" width="260" alt="极验 GeeTest slide 001 原始验证码样本"> | <img src="cases/geetest/slide/001/annotated.png" width="260" alt="极验 GeeTest slide 001 求解标注图"> |

| 文件 | 作用 |
|---|---|
| `README.md`（类型目录） | 类型页：题面、代表样本图库、思路/伪代码、结果与审查、失败边界 |
| `meta.json` | 来源、类型、变体、媒体、`method`、`solver`、`review` |
| `bg.*` / `aux-01.*` / `audio.*` | 原始主图、辅助图、音频 |
| `restored.*` / `solved.*` | 背景还原图、最终结果 / 拼合效果图（源目录可视化，未复核） |
| `denoised.*` / `split.*` | 去噪对照图、字符 / 图标拆分图 |
| `mark.*` / `trajectory.*` / `process-NN-*.*` | 定位标记、求解轨迹、源求解器过程图（按 `meta.process` 顺序展示） |
| `annotated.png` | 答案可视化，有结果的案例（`result-pending-review` / `solved`）才有 |
| `answer.txt` / `result.json` | 答案与原始结果，有结果的案例（`result-pending-review` / `solved`）才有 |

案例 `001`：`CV`（masked 梯度 + NCC），12/12 离线，无线上记录，审查 `pass`（12/12 通过）。完整拆解见 [极验 GeeTest 滑动拼图类型页](cases/geetest/slide/README.md)；`sample-only` 案例只有 `meta.json` + 媒体，没有答案文件。

## 在线浏览器与体验入口

[验证码样本在线浏览器](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) 按类型浏览全部案例，左侧原始数据、右侧最终结果，支持音频播放、人工审核与 ↑↓ 切换；类型页附官方体验入口。

### 界面截图

| 首页：按厂商 × 类型浏览 | 类型页：同类型全部案例与官方体验入口 |
|---|---|
| [<img src="docs/screenshots/viewer-home.png" width="430" alt="eg_captcha 在线验证码样本浏览器首页：19 家厂商、94 个厂商×类型、1021 组样本">](docs/screenshots/viewer-home.png) | [<img src="docs/screenshots/viewer-type.png" width="430" alt="eg_captcha 在线浏览器类型页：极验 GeeTest 滑动拼图 12 组案例与官方体验入口">](docs/screenshots/viewer-type.png) |

| 案例详情：左侧原始验证码样本，右侧最终求解结果与答案 |
|---|
| [<img src="docs/screenshots/viewer-detail.png" width="880" alt="eg_captcha 在线浏览器案例详情页：小红书双缺口滑块的原始数据与求解结果对照、答案与人工审核">](docs/screenshots/viewer-detail.png) |

### 热门体验入口

| 厂商 / 服务 | 入口 | 可体验 |
|---|---|---|
| 极验 GeeTest | <https://www.geetest.com/en/adaptive-captcha-demo> | slide / icon / gobang / iconcrush |
| 网易易盾 | <https://dun.163.com/trial/jigsaw> | 滑动拼图、无感、推理拼图 |
| Google reCAPTCHA | <https://www.google.com/recaptcha/api2/demo> | 图片 / 音频 / v3 |
| hCaptcha | <https://accounts.hcaptcha.com/demo> | area-select / binary / drag-drop |
| 顶象 | <https://www.dingxiang-inc.com/business/captcha> | 13 种验证方式 |
| Cap.guru / 2Captcha | <https://test.cap.guru/demo/hcap#hcap2> · <https://2captcha.com/demo> | hCaptcha / reCAPTCHA / GeeTest 等 |

> 完整官方/第三方入口、无公开 demo 的厂商说明见 [docs/demos.md](docs/demos.md)。第三方 demo 仅用于体验题面形态，不代表本库推荐其服务。

## 作为 Claude Code Skill 使用

装了 `skill/eg-captcha` 后，Claude 会先查本库再回答验证码方法选型、成本与样本问题，而不是凭记忆编“这个验证码用某某模型就能解”。该 skill 是纯 Markdown，不含求解器代码，也不需要 Python 环境。

**方式一：仓库内使用（不复制）** — 让 Claude 直接读取 `skill/eg-captcha/SKILL.md`，或在提问时说明“使用 eg-captcha skill”。

**方式二：安装到全局（推荐长期使用）** — 把 `skill/eg-captcha/` 整个目录复制到 Claude Code 的全局 skills 目录：

- Windows：`%USERPROFILE%\.claude\skills\eg-captcha`
- macOS / Linux：`~/.claude/skills/eg-captcha`

复制后重启 Claude Code 会话，可用 skill 列表中应出现 `eg-captcha`。安装在全局时，skill 需要知道仓库位置：设置环境变量 `EG_CAPTCHA_ROOT` 指向本仓库根目录，或在全局 skill 的 `references/local-path.md` 写明路径（该文件不随仓库分发，避免写入个人路径）。

**使用**：直接问带触发词的问题，例如“eg_captcha 里极验 slide 用什么方法？成本怎么样？”，或显式调用 `/eg-captcha`。它只读 README、`docs/` 与 `cases/`，负责方法选型、成本与审查回填；实际编写求解器代码请用 `captcha-solver`。

## English Overview

**eg_captcha** is a zero-executable-code **CAPTCHA knowledge base and real-sample archive**. It covers 19 CAPTCHA vendors (GeeTest, NetEase Yidun, Tencent Captcha, Shumei, Dingxiang, Tianai, UnionPay, Qingtongbu, KgCaptcha, Meituan Yoda, Amazon AWS WAF, Google reCAPTCHA, hCaptcha, HUMAN Security, DataDome, MTCaptcha, Baidu, Bilibili, Xiaohongshu/Rednote), 94 vendor×type combinations and 1,021 real samples across slider, click, grid, rotate, audio and behavioral CAPTCHAs. Every type page documents the challenge prompt, sample images, solving approach (CV / DET / OCR / VLM / ASR / PROTO / ACT), cost notes, solver status, manual review results and failure modes — without solver code, SDKs, tokens or credentials. Browse samples in the [online viewer](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) or query the repository with the bundled Claude Code skill.

Full English README: [README.en.md](README.en.md)（完整英文版，含目录、厂商总览、方法成本、FAQ 与延伸阅读）。

## 常见问题

### eg_captcha 是什么？能直接帮我过验证码吗？

`eg_captcha` 是一个无可执行代码的**验证码知识库**，不是求解工具。它不含求解器、API、token、签名或调用代码；类型页只有不可执行的 `text` 伪代码/公式。它帮你判断验证码题型、识别方法、成本与可信度；需要实现请自行编写或使用对应的 solver 项目。

### 收录了哪些验证码厂商和类型？

19 家厂商、94 个厂商×类型组合、87 个类型页、1021 组样本。覆盖滑动拼图、拼图、旋转、角度、曲线、文字/图标/语序点选、空间推理、九宫格、语音/音频、刮刮卡、障碍躲避、PoW/Token/无感等类型；完整清单见 [docs/types.md](docs/types.md)，厂商索引见[厂商总览](#厂商总览)。

### 为什么有的类型没有求解器？

有的是服务端风控或无题面，有的是投入产出不划算，有的是源项目没做。类型表用 `NONE(...)` 标注，并给出建议路线，通常先试 VLM。

### 准确率数字可信吗？

文档里的准确率来自源记录，未经本库复核；人工审核结论单独记录在每个案例的 `meta.json` 的 `review` 字段。当前 98 个结果待人工审查、57 个案例无结果可审；`sample-only` 只代表有样本，不代表已解；`result-pending-review` 也不代表已通过。

### 验证码样本可以商用吗？版权如何？

不能。验证码样本版权归各厂商，仅用于研究与教学，禁止商用与再分发；文档采用 CC BY-NC-SA 4.0，样本不在文档许可范围内。

### 和 CAPTCHA solver / 模型仓库有什么区别？

其他仓库多半直接给求解器或模型；这里给可读的知识索引：样本、方法、成本、失败原因，连“没解出来”也归档，适合选型、教学和团队分享。英文社区项目 [FuckCaptcha](https://github.com/vsmutok/FuckCaptcha) 侧重识别信号、难度评级与工具生态，与本库互补；重合厂商的索引与类型页已附外部参考。

### 怎么贡献新厂商或新类型？

按 [CONTRIBUTING.md](CONTRIBUTING.md) 第九节：素材归集 → 案例（`meta.json` + 媒体）→ 类型页 `cases/<vendor>/<type>/README.md` → 厂商索引 `docs/<vendor>.md` → `docs/types.md`/README/skill 统计 → viewer 构建。只收公开来源；不写可执行代码；先补覆盖，再谈求解器。发现错误或想补充，直接开 Issue。

## 更新日志

完整历史（76 条，2026-11 至今）见 [CHANGELOG.md](CHANGELOG.md)。

- **2026-12-16**：README 顶部新增中英文横幅图（`docs/screenshots/banner.webp` / `banner-en.webp`）：深色渐变 + 真实验证码样本拼贴，标注 19 家厂商 / 94 厂商×类型 / 87 类型页 / 1021 组样本 / 0 可执行代码。
- **2026-12-16**：新增英文版 README [README.en.md](README.en.md)，与中文 README 同步；两份 README 顶部支持语言切换（简体中文 / English）。
- **2026-12-16**：参考英文社区项目 FuckCaptcha 为重合类型补外部参考：10 家重合厂商索引加「识别信号」（脚本/容器/域名/Cookie 线索、版本分档与 token 生命周期），55 个类型页第八节加指南链接（37 个重合厂商类型页 + 16 个通用 Slider/Text/Audio 类型页 + 2 个 B站极验变体页），docs/types.md、docs/bilibili.md、README 与 NOTICE 同步说明。
- **2026-12-14**：凯格语序点选 `kgcaptcha/word-order` 全量 24 组统一重跑，去噪增强后 5 组答案经用户确认正确（22/24 出答案）。详见[类型页](cases/kgcaptcha/word-order/README.md)。
- **2026-12-13**：新增小红书双缺口滑块 `xiaohongshu/slide` 14 组（`solved`）；腾讯空间推理、顶象语序点选、顶象语音、凯格语序点选升级为零 LLM 本地求解器。
- **2026-12-05**：网易易盾空间推理 `yidun/spatial` 改为零 LLM 本地 CV 求解器，12/12 离线全对。
- **2026-11-25**：Google reCAPTCHA 图片题完成本地 VLM 闭环线上复核；网易易盾语序选词锁定“识别层是天花板”。

## 边界与许可

- 仓库内没有源码、脚本、SDK、密钥、token 或原始报文；需要实际求解请使用对应的求解器项目。
- 文档采用 CC BY-NC-SA 4.0；验证码样本版权归各厂商，仅用于研究与教学，禁止商用与再分发。样本不在文档许可范围内。
- 本库按“公开非商业研究档案”发布，不是 OSI 许可意义上的开源软件。
- 完整来源、删除渠道与免责声明见 [NOTICE.md](NOTICE.md)。

## 关键词

**中文**：验证码、验证码识别、验证码样本、验证码数据集、滑块验证码、点选验证码、九宫格验证码、旋转验证码、音频验证码、行为验证码、人机验证、风控、极验、网易易盾、腾讯云验证码、数美、顶象、天爱、中国银联、企讯通、凯格、美团 Yoda、百度、哔哩哔哩 B站、HUMAN Security、DataDome、MTCaptcha、小红书。

**English**：CAPTCHA, CAPTCHA dataset, CAPTCHA samples, CAPTCHA recognition, CAPTCHA solver benchmark, slider CAPTCHA, click CAPTCHA, grid CAPTCHA, audio CAPTCHA, reCAPTCHA, hCaptcha, GeeTest, AWS WAF, DataDome, MTCaptcha, visual reasoning, multimodal LLM.

## 延伸阅读

| 文档 | 内容 |
|---|---|
| [在线验证码样本浏览器](https://eg-captcha-viewer.jimmysmileltl.workers.dev/) | 按类型浏览、左原始/右结果、音频与人工审核 |
| [docs/types.md](docs/types.md) | 全量类型清单（按交互族，厂商名直达类型页） |
| [docs/00-methodology.md](docs/00-methodology.md) | 方法标签、成本、证据等级、失败档案 |
| [docs/demos.md](docs/demos.md) | 全部官方 / 第三方体验入口 |
| [README.en.md](README.en.md) | English README（与中文版同步，顶部可切换语言） |
| [FuckCaptcha](https://github.com/vsmutok/FuckCaptcha) | 英文社区验证码类型指南（CC0 1.0）：40+ 类型的识别信号、难度评级与开源/商业工具生态；与本库互补，重合厂商的索引与类型页已附外部参考 |
| [CHANGELOG.md](CHANGELOG.md) | 完整更新历史（76 条） |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 目录 / 命名 / 案例契约 / 文档规则 |
| [NOTICE.md](NOTICE.md) | 来源、版权、免责、删除渠道 |
| [skill/eg-captcha/SKILL.md](skill/eg-captcha/SKILL.md) | Claude Code skill |

---

**觉得有用？点右上角 Star ⭐；发现问题？提 Issue；想补充厂商/类型？看 [CONTRIBUTING.md](CONTRIBUTING.md)。**

# MTCaptcha — 厂商索引

> 厂商：MTCaptcha | 来源：<https://service.mtcaptcha.com/mtcv1/demo/> | 1 个类型（有案例）| 12 组案例
>
> 字符识别厂商，每组题同时提供 350×100 的单帧 GIF 与 4.77–6.76 秒、16 kbps 音频。本库的求解路线是 **音频优先**：Whisper large-v3-turbo + distil 二次意见，OCR 兜底、VLM 仲裁；开发集 26/26（源记录）。
>
> 返回 [README](../README.md) · [全量类型](types.md) · [方法论](00-methodology.md) · 详细内容在类型页（下方表内链接）。

## 一、类型总表

| 类型 | 中文 | 变体 | 样本 | 方法 | 求解器 / 源记录 | 审查 | 说明与详情 |
|---|---|---|---:|---|---|---|---|
| `text` | 字符识别 | standard | 12 | ASR+OCR+VLM | 有求解器（exists）· 高 | pending 12 | 音频单模态 large-v3-turbo + distil；12 本地 + 14 oracle 真值 26/26（开发集）；OCR 兜底。[类型页](../cases/mtcaptcha/text/README.md) |

> 方法标签：`CV`=传统视觉；`DET`=目标检测；`OCR`=文字识别；`VLM`=多模态 LLM；`ASR`=语音识别；`PROTO`=协议/枚举；`ACT`=行为/轨迹；`AUDIO`=音频信号；`NONE`=无求解器（括号内为建议路线）。准确率一律为**源记录**，不代表本库已复核；审查统计按案例 `meta.review` 现算（截至 2026-11-21）。

## 二、方法重点

- **音频优先**：源记录的主力是 Whisper `large-v3-turbo`，再用 distil 模型做二次意见；两次一致才高置信，分歧才进入 OCR/VLM。
- **OCR 是兜底**：`bg.gif` 为 350×100，字符叠加在照片/纹理背景上，大小写与数字可混合；单看图像 OCR 不够稳定。
- **VLM 只做仲裁**：融合路径标为 `ASR+OCR+VLM`，但 VLM 不承担主识别，只对分歧候选选最终串。
- **双模态样本**：12 组都同时有 `bg.gif` 与 `audio.mp3`；音频 4.77–6.76 秒、16 kbps，是主路径。
- **结果口径**：26/26 是 12 组本地 + 14 组 oracle 真值的开发集结果，源记录明确「待独立批次验证」「整体弱标签待审」。

## 三、类型页导读

| 类型 | 类型页重点 |
|---|---|
| `text` | 三种首帧形态、音频优先流程、26/26 的开发集口径、OCR 兜底与 VLM 仲裁、弱标签边界 |

## 四、代表样本

每类取 1 组，点击「详情」进入类型页；完整样本见 `cases/mtcaptcha/`。

| 类型 | 方法 | 代表样本 | 详情 |
|---|---|---|---|
| `text` | ASR+OCR+VLM | <img src="../cases/mtcaptcha/text/001/bg.gif" width="240" alt="MTCaptcha 字符识别 001"> | [详情](../cases/mtcaptcha/text/README.md) |

> 001 的首帧是青绿色砖墙背景上的 `MQZMI`；每组另带 `audio.mp3`，音频是主识别路径。

## 五、厂商级结论

- **单类型、双模态**：本库只收录 `text` 一个类型；图像与音频是同一挑战的两条输入，不是两道题。
- **差异在字符层**：长度与字符集不固定（001 为 5 字母、004 为 4 字母、008 为 4 字母 + 1 数字），背景与描边也各不相同。
- **有源结果但未复核**：12 组 `review=pending`，本库没有逐组答案或 `result.json`；26/26 只能标「源记录（开发集）」。
- **难点**：背景纹理、字符遮挡、字符集/长度规则未记录、音频与图像字符是否一致未记录；不能把 26/26 当泛化或线上通过率。
- **后续优先**：独立批次验证与逐组人工复核；在此之前保持 `unverified`。
- **识别信号（借鉴 [FuckCaptcha · MTCaptcha](https://github.com/vsmutok/FuckCaptcha/blob/main/docs/captchas/mtcaptcha.md)，英文，CC0 1.0）**：脚本 `service.mtcaptcha.com/mtcv1/client/mtcaptcha.min.js`（或 `service2.mtcaptcha.com/.../mtcaptcha2.min.js`）；全局 `mtcaptchaConfig`（含 `sitekey`）；容器 `<div class="mtcaptcha"></div>`；隐藏输入 `mtcaptcha-verifiedtoken`；JS API `mtcaptcha.getVerifiedToken()`。FuckCaptcha 另列 checkbox、image-grid 与 invisible 模式（本库未收录），难度 ★★☆☆☆；token 仅数分钟有效且只能校验一次（防重放）。

## 六、审查与证据

| 类型 | 样本 | 求解器 | 审查 | 证据等级 |
|---|---:|---|---|---|
| `text` | 12 | exists · 高 | pending 12 | unverified（开发集，非独立批次） |

> 26/26 是开发集口径（12 组本地 + 14 组 oracle 真值），不是本库 12 组的逐组通过数；12 组没有 `answer.txt` / `result.json`，审查全部 `pending`。

## 七、使用建议

- 先看类型页第 3 节的首帧形态与音频属性，再决定走 ASR 还是 OCR；不要只看 GIF 调 OCR。
- 音频单模态已是主路径；二次意见用于置信度，不是「多模型投票越多越好」。
- 引用 26/26 必须带「源记录（开发集）」；独立批次验证前不要写成线上通过率。
- 引用数据时以 `meta.json` 为准；本索引的统计截至 2026-11-21。

## 八、来源

来源：<https://service.mtcaptcha.com/mtcv1/demo/>。样本采集日期见各案例 `meta.json`（`unknown`）；样本版权归 MTCaptcha 所有，仅用于研究与教学展示。

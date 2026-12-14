# 凯格 — 厂商索引

> 厂商：凯格 | 来源：<https://www.kgcaptcha.com/> | 5 个类型（全部有案例）| 72 组案例
>
> 题型覆盖滑动拼图、文字点选、语序点选、字体识别与空间推理。`text-click` 与 `word-order` 各有一条纯本地零 LLM 路线，其余 3 类只有样本。
>
> 返回 [README](../README.md) · [全量类型](types.md) · [方法论](00-methodology.md) · 详细内容在类型页（下方表内链接）。

## 一、类型总表

| 类型 | 中文 | 变体 | 样本 | 方法 | 求解器 / 源记录 | 审查 | 说明与详情 |
|---|---|---|---:|---|---|---|---|
| `slide` | 滑动拼图 | classic | 12 | NONE(CV) | 无求解器（none）· 未知 | 9 通过 / 3 不适用 | 仅采集；334×180 白色剪影 + 72×180 拼图条带；建议 CV 边缘/模板。[类型页](../cases/kgcaptcha/slide/README.md) |
| `text-click` | 文字点选 | classic | 12 | DET+CV+OCR | 有求解器（weak）· 低 | 5 通过 / 7 未通过 | 全本地 v2：DBNet + 颜色拆分 + Canny 边缘候选 + 多字体×24 角度 chamfer + RapidOCR 加分；形近/中空仍错。[类型页](../cases/kgcaptcha/text-click/README.md) |
| `word-order` | 语序点选 | classic | 24 | DET+OCR+CV | 有求解器（exists）· 10 高 / 7 中 / 5 低 / 2 未给出（离线） | 17 通过 / 5 未通过 / 2 待审 | 零 LLM：平色连通域 + 尺寸先验 + 同色胶囊重建（救回被背景线切断的描边字）定位字框，多角度 OCR，三字词库 130,988 条 + 成语主库/补充库统一定序；22/24 出答案；014/017/018/019/020 经用户确认正确。[类型页](../cases/kgcaptcha/word-order/README.md) |
| `font` | 字体识别 | classic | 12 | NONE(OCR+VLM) | 无求解器（none）· 未知 | 9 通过 / 3 不适用 | 仅采集；5–6 个汉字，标注用 `DIFF` 指出字体不同者；建议 OCR + VLM。[类型页](../cases/kgcaptcha/font/README.md) |
| `spatial` | 空间推理 | classic | 12 | NONE(VLM) | 无求解器（none）· 未知 | 12 不适用 | 仅采集；颜色/角度/距离/大小写关系题；建议 VLM 空间推理。[类型页](../cases/kgcaptcha/spatial/README.md) |

> 方法标签：`CV`=传统视觉；`DET`=目标检测；`OCR`=文字识别；`VLM`=多模态 LLM；`NONE`=无求解器（括号内为建议路线）。准确率一律为**源记录**；审查统计按案例 `meta.review` 现算（截至 2026-12-14）。
>
> 阅读提示：`slide` / `font` 的「9 通过」针对样本或参考图，不代表求解准确率——这两类没有求解器。`text-click` 的 5/7 对应 2026-11-20 更新之前的版本，010/012 的修正结果尚未复核。`word-order` 的 10 高 / 7 中 / 5 低 / 2 未给出是离线自评置信度，未实机提交；014/017/018/019/020 的答案与语序已由用户确认（2026-12-14）；2026-12-14 人工复核 009/010/012/016 通过、002/004/007/011/021 未通过，013/015 拒答无结果保持待审。

## 二、证据与文件

| 类型 | 每组文件 | 机器可读答案 | 本库实测 |
|---|---|---|---|
| `slide` | `meta.json` + `bg.png` + `aux-01.png` + `solved.png` | 无 | 无求解器；`solved` 仅参考 |
| `text-click` | `meta.json` + `bg.png` + `denoised.png` + `mark.png` + `annotated.png` | 无 | 本地 v2，审查 5/12 |
| `font` | `meta.json` + `bg.png` + `annotated.png` | 无 | 无求解器 |
| `spatial` | `meta.json` + `bg.png` + `annotated.png` | 无 | 无求解器 |
| `word-order` | `meta.json` + `bg.png` + `denoised.png` + `mark.png` + `ocr.png` + `annotated.png` + `answer.txt` + `result.json` | 有（离线） | 零 LLM，22/24 出答案（013–024 为盲测批），审查 17 通过 / 5 未通过 / 2 待审 |

- `word-order` 的 `annotated.png` 是求解器语序标注，`answer.txt` / `result.json` 为离线结果（`unverified`），不是线上判定；`denoised.png` / `mark.png` / `ocr.png` 分别记录去噪、定位与逐框读字票数，未解出的 013/015 只有这 3 张过程图。
- 其余 4 类无 `answer.txt` / `result.json`；它们的 `annotated.png` 是人工标注，不是求解器输出。
- `text-click` 的 `mark.png` / `annotated.png` 记录候选与命中，但同样没有逐组答案文件，无法离线重算准确率。

## 三、代表样本

每类取 1 组，点击「详情」进入类型页；完整样本见 `cases/kgcaptcha/`。

| 类型 | 方法 | 代表样本 | 详情 |
|---|---|---|---|
| `slide` | NONE(CV) | <img src="../cases/kgcaptcha/slide/001/bg.png" width="150" alt="凯格滑动拼图 001"> | [详情](../cases/kgcaptcha/slide/README.md) |
| `text-click` | DET+CV+OCR | <img src="../cases/kgcaptcha/text-click/001/bg.png" width="150" alt="凯格文字点选 001"> | [详情](../cases/kgcaptcha/text-click/README.md) |
| `word-order` | DET+OCR+CV | <img src="../cases/kgcaptcha/word-order/003/annotated.png" width="150" alt="凯格语序点选 003 求解标注"> | [详情](../cases/kgcaptcha/word-order/README.md) |
| `font` | NONE(OCR+VLM) | <img src="../cases/kgcaptcha/font/001/bg.png" width="150" alt="凯格字体识别 001"> | [详情](../cases/kgcaptcha/font/README.md) |
| `spatial` | NONE(VLM) | <img src="../cases/kgcaptcha/spatial/001/bg.png" width="150" alt="凯格空间推理 001"> | [详情](../cases/kgcaptcha/spatial/README.md) |

## 四、厂商级结论

- **两条纯本地路线**：`text-click` 用 DBNet + 颜色拆分 + 多字体 chamfer + RapidOCR 加分（审查 5/12）；`word-order` 用平色连通域 + 尺寸先验 + 同色胶囊重建定位、多角度 OCR 读字、词库指派定序（22/24 出离线答案，审查 17 通过 / 5 未通过 / 2 待审）。
- **`word-order` 的答案不一定是成语**：008–010、012 都是三字词（赶时髦、一指禅、应用文、露一手），只查四字成语库会在这些组全错；求解器因此引入 130,988 条三字词库（剔除纯数词串），与 29,502 条新华成语 + 16,274 条补充库统一指派打分。
- **`word-order` 的关键是词库先验与去噪**：3–4 个字常只有 2–3 个读得准，靠词库约束收敛语序；补充库需超过主库最优一段门槛才采用（005 旱涝保收、006 鞭打快牛由补充库命中）。**2026-12-14 的去噪增强（同色胶囊源 + 墨色-背景差惩罚）解决了盲测批的主要失分点**：此前 014 的 败 输给渐变条伪框、020 的 顶 被蓝色波线切断只剩残片，现分别恢复并给出用户确认正确的 败家子 / 顶梁柱；同批 017/018/019 也转为正确（不二门/解人颐/烧冷灶）。三字库同时补齐 解人颐/烧冷灶/顶梁柱/不二门 等缺收词（130,988 条），22/24 出答案，013/015 仍拒答。
- **其余 3 类是样本级覆盖**：`slide` 有 `solved` 参考图但没有机器可读答案；`font` / `spatial` 只有题面与标注，没有 `answer.txt` / `result.json`。
- **题面风格统一**：图片尺寸小（slide/text-click/font/word-order 334×180，spatial 300×150），背景用照片/渐变，目标与干扰同场，适合作为轻量 CV 与 VLM 的对照样本。
- **建议路线清楚但未落地**：slide 用 CV 边缘/模板；font 用 OCR + VLM；spatial 用 VLM。它们都没有本库实测，不能标准确率。
- **证据边界**：全部 72 组没有线上提交记录；`text-click` 只有复核结论，`word-order` 只有离线自评与目检核对。不要把离线结果、目检结论或源记录准确率当成线上通过率。

## 五、统计口径与维护

- **样本数**：按 `cases/kgcaptcha/<type>/` 下的目录数现算，`word-order` 24 组，其余 4 类各 12 组，共 72 组。
- **审查**：按 `meta.review.state` 计数；`not-applicable` 是「无求解器/未进入审查」，不等同于通过；`word-order` 为 17 通过 / 5 未通过 / 2 待审（22 组有答案案例全部审完，013/015 拒答无结果）。
- **准确率**：`slide` / `font` / `spatial` 没有可复核的机器答案，写「未知」；`text-click` 只以用户复核的 5/12 表示；`word-order` 写离线自评置信度（10 高 / 7 中 / 5 低 / 2 未给出），不代表线上通过率。014/017/018/019/020 经用户确认答案与语序正确（2026-12-14）；2026-12-14 人工复核 009/010/012/016 通过、002/004/007/011/021 未通过，013/015 保持待审；确认不是服务端判定。
- **更新方式**：新增案例时同步补 `meta.json`、`bg.png` 与标注文件；若未来补 `answer.txt` / `result.json`，再在类型页补准确率。
- **不要混用**：`solved.png`（slide 参考图）与求解器结果不是一回事，索引里已分开标注。

## 六、来源

来源：<https://www.kgcaptcha.com/>。样本采集日期见各案例 `meta.json`；样本版权归凯格所有，仅用于研究与教学展示。

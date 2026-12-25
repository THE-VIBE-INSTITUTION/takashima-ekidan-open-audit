# Takashima Ekidan 504-Case Open Audit Dataset (v3)

Open, structured methodology audit of **504 real-world divination cases** (`斷曰` layer) from the **1901 Wang Zhiben Chinese edition of *Zengbu Takashima Ekidan* (《增補高島易斷》)**, curated and audited by **THE VIBE / VibeIChing 萬波易** ([vibeiching.church](https://www.vibeiching.church/)).

> **Full Investigation Report (Chinese):**  
> `https://www.vibeiching.church/zh-hans/YOUR-ARTICLE-SLUG` *(replace after publishing)*  
> **Live Static Mirrors (UTF-8):**  
> - CSV (row-level, 504 rows × 42 cols): `https://www.vibeiching.church/data/takashima-ekidan-audit-v3.csv`  
> - Summary JSON: `https://www.vibeiching.church/data/takashima-ekidan-audit-v3-summary.json`

---

## Key Empirical Findings (v3 Audit, N = 504)

- **Case Length (`斷曰`)**: avg **219** chars / median **178** chars
- **384 Moving-Line Coverage**: **381 / 384** lines covered (`0` cases: 3 lines — `181`, `816`, `873`; `1`: 276; `2`: 89; `3`: 14; `4+`: 2 lines — `616`, `723`)
- **Minimalist Core Dominance**: `core_only` **320 / 504 (63.49%)** · `strict_pure` **284 / 504 (56.35%)**
- **Most Under-rated Secondary Tools**:
  - Line position / correspondence (`uses_yao_wei` OR `uses_ying_yao`): **153 / 504 (30.36%)**
  - Ten Wings (`shiyi_any`): **117 / 504 (23.21%)** — dominated by *Xiao Xiang* (`15.87%`)
  - Six-line time axis (`uses_time_axis`): **54 / 504 (10.71%)**
  - Trigram Five Elements / direction / number / *yaochen* (`uses_bagua_wuxing_dir`): **42 / 504 (8.33%)** (pure Five Elements: `4.17%` — *not* zero)
  - Changing / relating hexagram (`uses_bian_gua`): **41 / 504 (8.13%)** (drops to **2.27%** on line 5)
- **Rare Auxiliary Tools**: `hu_fan_pang` (Nuclear / Inverted / Opposite union): **18 / 504 (3.57%)** (`hu`: 11, `fan`: 7, `pang_tong`: 1) · `inner_outer_role`: **13 (2.58%, 12/13 in state/war/diplomacy)** · `gui_hun`: **10 (1.98%)** · `chai_zi`: **4 (0.79%)** · `xu_gua`: **2 (0.40%)** · `face_reading`: **3 (0.60%)** · Han-era `gua_bian`: **0 (0.00%)**
- **Recorded Outcomes**: `outcome_recorded` **138 (27.38%)** · `miss_or_ignored` **24 (4.76%)**

---

## Coding Convention Warning (VibeCode vs. King Wen)

- `yaoCode` in this dataset uses **VibeIChing 3-digit coordinate notation** (`111`–`886`, based on innate trigram numbers `1=乾, 2=兌, 3=離, 4=震, 5=巽, 6=坎, 7=艮, 8=坤`: tens = upper trigram, ones = lower trigram, third digit = moving line `1`–`6`).
- **Do NOT refer to `yaoCode` as King Wen `Hexagram N`.** See [`DATA_DICTIONARY.md`](./DATA_DICTIONARY.md) for all 42 column definitions.

---

## Data Provenance & Audit Notes

- Separates the **Commentary Layer** (classical notes on *Tuan*/*Xiang*/topical divinations) from the **Actual Case Layer** (`斷曰`, 504 cases) — only the latter is audited here.
- **v3 supersedes earlier `schemaVersion 1.0` inline tags** in `takashima-ekidan.json` (e.g., fixing false positives on static case `132#1` and missed tags on `113#1` and `252#3`). Boundary case `112#1` (quoting *"法同人之卦意"*) is tagged `uses_bian_gua=false` under the strict v3 rule; researchers may inspect and adjust it for sensitivity checks.
- Era comparisons (`M01-19` vs. `M20-32+`) reflect both possible stylistic evolution and sample-selection confounding (early preserved records skew toward major historical events).

---

## Repository Structure

```text
.
├── README.md
├── DATA_DICTIONARY.md
├── LICENSE
└── data/
    ├── takashima-ekidan-audit-v3.csv
    └── takashima-ekidan-audit-v3-summary.json
```

## License & Citation

- **v3 structured audit annotations & documentation**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution required).
- **Underlying 1901 Wang Zhiben Chinese edition text** (if referenced): Public Domain.

```bibtex
@dataset{vibeiching_takashima_audit_v3,
  author    = {{THE VIBE / VibeIChing}},
  title     = {Takashima Ekidan 504-Case Open Audit Dataset (v3)},
  year      = {2026},
  url       = {https://github.com/THE-VIBE-INSTITUTION/takashima-ekidan-open-audit},
  note      = {CC BY 4.0. Canonical site: https://www.vibeiching.church/}
}
```
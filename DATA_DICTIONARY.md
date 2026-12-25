# Data Dictionary — `takashima-ekidan-audit-v3.csv`

- **Rows**: 504 historical cases (`斷曰` layer, 1901 Wang Zhiben Chinese edition of *Zengbu Takashima Ekidan*).
- **Columns**: 42 (UTF-8, comma-separated, boolean values `true`/`false`).

## 1. Identifiers & Metadata (Columns 1–8)

| Column | Type | Description |
| :--- | :--- | :--- |
| `yaoCode` | string/int | **VibeCode 3-digit coordinate** (`111`–`886`): 1st digit = upper trigram (`1乾 2兌 3離 4震 5巽 6坎 7艮 8坤`), 2nd = lower trigram, 3rd = moving line (`1`–`6`). **NOT** King Wen hexagram numbering. |
| `hexName` | string | Traditional Chinese hexagram name (e.g., `乾為天`, `雷風恆`). |
| `yaoPos` | integer | Moving line position (`1`–`6`, bottom to top). |
| `caseIndex` | integer | 1-based case index within the same `yaoCode` (e.g., `1`, `2`, `3`, `4`). |
| `topic` | enum | Primary inquiry domain: `state_war_diplo` (n=169), `business_finance` (n=122), `personal_career_fortune` (n=119), `weather_marriage_misc` (n=37), `health_life_death` (n=34), `dispute_crime_lost` (n=23). |
| `era` | enum | Meiji year bucket: `M01-19` (n=79), `M20-32+` (n=173), `unknown` (n=252). |
| `meijiYear` | integer/empty | Specific Meiji year (1–32+) when stated in the case text; blank otherwise. |
| `charLen` | integer | Character length of the `斷曰` text (avg 219, median 178). |

## 2. Composite Purity Flags (Columns 9–10)

| Column | Type | Exact Definition |
| :--- | :--- | :--- |
| `core_only` | boolean | `true` when ALL 6 structural/transform flags are `false`: `uses_yao_wei`, `uses_ying_yao`, `uses_bian_gua`, `uses_hu_gua`, `uses_fan_gua`, `uses_pang_tong`. |
| `strict_pure` | boolean | `true` when `core_only` is `true` AND ALL 4 extra flags are `false`: `uses_time_axis`, `uses_gui_hun`, `uses_chai_zi`, `uses_xu_gua`. (Still allows Ten Wings, trigram Five Elements/direction/number, inner/outer role mapping, non-time-axis line citations, and face reading.) |

## 3. Core Structural & Transform Techniques (Columns 11–20)

| Column | Type | Description |
| :--- | :--- | :--- |
| `uses_yao_wei` | boolean | Explicitly uses line position correctness/centrality (當位/失位/中正/極位). |
| `uses_ying_yao` | boolean | Explicitly uses resonance/correspondence across lines (應爻/正應/敵應). |
| `uses_bian_gua` | boolean | Explicitly invokes the changing/relating hexagram (之卦/變卦) image or meaning in judgment. |
| `uses_time_axis` | boolean | Maps lines 1–6 sequentially onto months/years as a chronological timeline. |
| `uses_hu_gua` | boolean | Uses nuclear hexagram (互卦, lines 2-3-4 / 3-4-5). |
| `uses_gui_hun` | boolean | Uses returning-soul / wandering-soul lineage indicator (歸魂/遊魂, mostly health/lifespan). |
| `uses_chai_zi` | boolean | Uses Chinese character dissection (拆字). |
| `uses_fan_gua` | boolean | Uses inverted/reversed hexagram (反卦/綜卦). |
| `uses_pang_tong` | boolean | Uses opposite/complementary hexagram (旁通/錯卦/裏卦). |
| `uses_xu_gua` | boolean | Uses sequence of hexagrams (*Xugua*, 序卦). |

## 4. Ten Wings (*Shiyi*) Citations (Columns 21–28)

| Column | Type | Description |
| :--- | :--- | :--- |
| `shiyi_any` | boolean | `true` if any of the 7 Ten Wings columns below is `true`. |
| `shiyi_tuan` | boolean | Cites *Tuanzhuan* (彖傳). |
| `shiyi_daxiang` | boolean | Cites *Daxiang* (大象傳). |
| `shiyi_xiang` | boolean | Cites *Xiaoxiang* (小象傳). |
| `shiyi_xici` | boolean | Cites *Xicizhuan* (繫辭傳). |
| `shiyi_shuogua` | boolean | Cites *Shuoguazhuan* (說卦傳). |
| `shiyi_wenyan` | boolean | Cites *Wenyan* (文言傳). |
| `shiyi_zagua` | boolean | Cites *Zagua* (雜卦傳). |

## 5. Trigram Correspondences (Non-Najia) (Columns 29–33)

| Column | Type | Description |
| :--- | :--- | :--- |
| `uses_bagua_wuxing_dir` | boolean | `true` if any of the 4 trigram correspondence sub-flags below is `true`. |
| `sub_wuxing` | boolean | Uses innate trigram Five Elements interaction (e.g., 乾金/震木/離火/兌金). Not Najia/Liuyao. |
| `sub_direction` | boolean | Uses trigram compass directions (東/西/南/北 etc.). |
| `sub_number` | boolean | Uses trigram numeric values (八卦取數). |
| `sub_yaochen` | boolean | Uses *yaochen* / lunar mansion associations (爻辰/二十八宿). |

## 6. Other Interpretive Features & Unions (Columns 34–42)

| Column | Type | Description |
| :--- | :--- | :--- |
| `uses_inner_outer_role` | boolean | Explicitly assigns inner vs. outer trigrams to two real-world parties (e.g., Japan vs. foreign power). |
| `uses_other_yao_text` | boolean | Quotes text of non-moving lines from the primary hexagram. |
| `other_yao_no_time` | boolean | Quotes non-moving lines *without* forming a chronological time axis. |
| `uses_face_reading` | boolean | Mentions physiognomy/facial appearance (觀相). |
| `uses_gua_bian` | boolean | Uses Han-dynasty hexagram-transformation rules (漢易卦變). `0` in all 504 actual cases. |
| `outcome_recorded` | boolean | Case records a post-casting real-world outcome. |
| `miss_or_ignored` | boolean | Case records an explicit error, partial miss, or client ignoring Takashima's advice. |
| `yao_wei_or_ying` | boolean | Pre-computed union: `uses_yao_wei OR uses_ying_yao` (153 / 30.36%). |
| `hu_fan_pang` | boolean | Pre-computed union: `uses_hu_gua OR uses_fan_gua OR uses_pang_tong` (18 / 3.57%). |

## Known Notes

- **Boundary Case `112#1`**: Quotes *"余乃法同人之卦意"*; tagged `uses_bian_gua=false` in v3. Older `schemaVersion 1.0` JSON tags differ on several rows (`113#1`, `132#1`, `252#3`, etc.) — v3 CSV is the canonical audited table.
- **Unrepresented Lines (3/384)**: `181` (天地否 初六), `816` (地天泰 上六), `873` (地山謙 九三).
- **Static Hexagram**: `132#1` (天火同人 六二, Meiji 3) is recorded without a changing hexagram in the source text.
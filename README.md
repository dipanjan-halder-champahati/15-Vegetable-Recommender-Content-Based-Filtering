# Vegetable Recommender — Content-Based Filtering

A clean, beginner-friendly **Nutrient-Specific Vegetable Recommendation System** built from scratch using **Standardization (`StandardScaler`)** and **Cosine Similarity**. It recommends nutritional substitutes across three distinct analytical lenses: **Macronutrients (`7`)**, **Micronutrients (`14`)**, and **Holistic (`21`)**.

## Project Overview & Objectives

Finding direct dietary substitutes for vegetables requires comparing multiple nutritional dimensions simultaneously. This project:

1. Cleans and audits the raw nutritional dataset (`96` rows × `22` columns) while preserving `dataset/original_dataset.csv` verbatim.
2. Resolves real-world data issues: exact duplicates, `'-'` placeholders, `"kcal/kJ"` energy strings, misspelled column headers, unit label inconsistencies, and physically impossible mass totals.
3. Applies **Median Imputation** and **Z-Score Standardization (`StandardScaler`)** so large-scale nutrients (`vitamin_a_iu` up to `17,033 IU`) do not overwhelm small-scale nutrients (`vitamin_b1_mg` `0.01–0.44 mg`).
4. Builds a tripartite **Content-Based Filtering** system using **Cosine Similarity**:
   - **Engine 1 — Macronutrient Lens (`7` features):** energy, water, protein, fat, carbohydrates, fiber, sugars.
   - **Engine 2 — Micronutrient Lens (`14` features):** calcium, iron, magnesium, phosphorus, potassium, sodium, vitamins A, C, B1, B2, B3, B5, B6, E.
   - **Engine 3 — Holistic Lens (`21` features):** all macronutrients and micronutrients combined.
5. Evaluates recommendations objectively without user-rating ground truth using **Raw ↔ Cooked Counterpart Recall@5**, **Mean Top-5 Cosine Similarity**, **Cross-Engine Overlap@5**, and an **Outlier Sensitivity Check** on `Peanuts, dry-roasted`.

## Repository Structure

```text
15Vegetable Recommender - Content Based Filtering/
├── dataset/
│   └── original_dataset.csv
├── vegetable_recommender.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

All visualizations (`8` embedded PNG charts) are rendered inline via `%matplotlib inline` and `plt.show()` and stored directly inside `vegetable_recommender.ipynb` for offline and GitHub viewing.

## Dataset Description & Verified Data Quality Findings

`dataset/original_dataset.csv` is saved verbatim from the uploaded CSV (**96 rows × 22 columns**: `1` vegetable name column + `21` nutritional dimensions).

| Issue Found in Raw CSV | Details | Action Taken in Notebook |
| --- | --- | --- |
| Exact duplicate rows | **2 duplicates**: `Celery, raw` (rows 13 & 71) and `Celery, cooked` (rows 14 & 72) | Removed duplicates → **94 unique vegetables** |
| Hidden missing values (`'-'`) | `fiber (g)`: `1`, `sugars (g)`: `12`, `vitamin E (mg)`: `12` stored as strings | Converted to `NaN` → **Median Imputation** (`fiber_g`: `2.200`, `sugars_g`: `1.970`, `vitamin_e_mg`: `0.365`) |
| Dual energy format | `energy (kcal/kJ)` stored as `"22/92"` (`Lentils, cooked` had whitespace `"116/ 487"`) | Split on `'/'` to extract numeric `energy_kcal` |
| Header typos & unit label | `magnessium (mg)`, `viatmin B3 (mg)`, and `sodium (g)` (values `0–455` are mg-scale per 100 g) | Renamed cleanly to `magnesium_mg`, `vitamin_b3_mg`, and `sodium_mg` (Z-score scaling is unit-invariant) |
| Impossible macro sum | `Celeriac, raw`: `88.0 + 1.5 + 0.3 + 90.2 = 180.0 g` per `100 g` | Flagged `carbohydrates_g = 90.2` as `NaN` → **Median Imputation** (`6.500 g`) |
| Dietary outlier | `Peanuts, dry-roasted` (`585 kcal`, `49.66 g` fat, `23.68 g` protein, `1.55 g` water) | Retained for dataset fidelity + evaluated in sensitivity check |

## Methodology

1. **Data Cleaning:** Deduplicate → split `energy (kcal/kJ)` → standardize headers → strip non-numeric symbols and cast all 21 nutrients to `float64` → flag physically impossible macro totals → apply **Median Imputation**.
2. **EDA & Visualizations:** Summary statistics, missing/invalid count chart, top-10 nutrient leaders (`energy`, `protein`, `fiber`, `vitamin C`, `vitamin A`, `potassium`), macronutrient histograms, 21×21 correlation heatmap, and 2D PCA projection of standardized nutrient profiles.
3. **Scaling & Vectorization:** Separate `StandardScaler` fits for Macro (`7`), Micro (`14`), and Holistic (`21`) matrices.
4. **Similarity Matrices:** `cosine_similarity` yields three `94 × 94` lookup DataFrames (`macro_sim_df`, `micro_sim_df`, `holistic_sim_df`).
5. **Recommendation Function:** `recommend_vegetables_based_on_liking(vegetable_name, engine="holistic", top_n=5)` supports case-insensitive lookup, excludes the queried vegetable itself, provides partial-match suggestions for generic queries (`"Peppers"`, `"Lettuce"`), and returns an empty DataFrame gracefully for unseen items (`"Dragonfruit"`).

## Actual Results

### Sample Top-5 Recommendations

| Query Vegetable | Lens | #1 Match (Score) | #2 Match (Score) | #3 Match (Score) |
| --- | --- | --- | --- | --- |
| `Beet greens, raw` | Macro | `Broccoli, cooked` (`0.9775`) | `Endive, raw` (`0.9208`) | `Beet greens, cooked` (`0.9035`) |
| `Tomatoes, red, ripe, raw` | Micro | `Lettuce, iceberg...` (`0.9302`) | `Eggplant or Aubergine, cooked` (`0.9184`) | `Onions, cooked` (`0.9079`) |
| `Peppers, sweet, red, raw` | Holistic | `Peppers, sweet, red, cooked` (`0.9403`) | `Peppers, sweet, yellow, raw` (`0.8182`) | `Peppers, sweet, green, cooked` (`0.7659`) |
| `Lettuce, green leaf, raw` | Holistic | `Lettuce, red leaf, raw` (`0.9855`) | `Lettuce, cos or romaine, raw` (`0.9543`) | `Lettuce, butterhead, raw` (`0.8932`) |

### Quantitative Evaluation (`30` Natural Raw ↔ Cooked Pairs = `60` Vegetables)

| Engine | Features | Mean Top-5 Similarity | Min Top-5 Similarity | Counterpart Recall@5 | Hits |
| --- | :---: | ---: | ---: | ---: | :---: |
| Macro | 7 | 0.9235 | 0.5305 | 45.00% | 27 / 60 |
| Micro | 14 | 0.7518 | 0.4297 | 80.00% | 48 / 60 |
| **Holistic** | **21** | **0.7380** | **0.4000** | **86.67%** | **52 / 60** |

### Cross-Engine Agreement (Average Shared Top-5 Items Across All `94` Vegetables)

| Engine Pair | Avg Shared Items (of 5) | Overlap % |
| --- | ---: | ---: |
| Macro vs. Micro | 1.00 | 20.0% |
| Macro vs. Holistic | 1.68 | 33.6% |
| Micro vs. Holistic | 3.43 | 68.5% |

- Low **Macro vs. Micro** overlap (`20.0%`) confirms both lenses offer genuinely distinct dietary perspectives.
- **Holistic** achieves the highest counterpart retrieval (`86.67%`).

### Outlier Sensitivity Check (`Peanuts, dry-roasted`)

Removing `Peanuts, dry-roasted` reduces column standard deviations sharply:
- `total_fat_g`: `5.17 → 0.98` (**−81.0%**)
- `vitamin_b3_mg`: `1.39 → 0.39` (**−71.9%**)
- `energy_kcal`: `67.19 → 37.85` (**−43.7%**)
- `water_g`: `12.74 → 9.24` (**−27.5%**)
- `vitamin_e_mg`: `0.95 → 0.70` (**−26.3%**)
- `protein_g`: `3.33 → 2.52` (**−24.3%**)

Holistic Counterpart Recall@5 improves slightly from **86.67% (`52/60`)** to **88.33% (`53/60`)**.

## Installation & Execution

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Install dependencies:
pip install -r requirements.txt
# Open and run the notebook:
jupyter notebook vegetable_recommender.ipynb
```

### Environment Note
Executed sequentially on Python `3.12.10` using kernel `used-car-rf-venv` (`Python 3.12 (used-car-rf)`) with `pandas==3.1.2`, `numpy==2.5.5`, `matplotlib==3.11.2`, `seaborn==0.13.2`, and `scikit-learn==1.6.1` (`nbclient` execution: **22/22 code cells**, **0 errors**, **0 stderr messages**, **8 embedded PNGs**). `scikit-learn` is pinned below `1.10.0` for Windows Application Control compatibility on this machine.

## Conclusion

The tripartite Content-Based Filtering recommender successfully identifies intuitive, nutritionally grounded vegetable substitutes across **94 unique vegetables** and **21 standardized nutrients**. Combining Macronutrient, Micronutrient, and Holistic lenses lets users tailor substitutions to specific calorie or vitamin/mineral goals, while data cleaning (deduplication, median imputation, and anomaly flagging) ensures reliable cosine similarity rankings. Future enhancements could add dietary/allergen filters, portion scaling, or a `RobustScaler` option to reduce sensitivity to extreme outliers like `Peanuts`.

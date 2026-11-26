# Preprocessing and Baseline Report

## Overview

- Dataset: Arabic medical questions with their corresponding clinic category.
- Training samples loaded: 58135
- Validation samples: 7267
- Categories: 10
- Raw label strings: 14 (spelling variants of the 10 categories)
- Training samples after cleaning and deduplication: 58101
- Baseline objective: predict the clinic category from the question text.

> Note: the results below reflect the current preprocessing code, including numeric masking. Re-executing the notebook produced slightly different counts and scores than the notebook's previously saved outputs.

The preprocessing is split into two independent parts:

1. **Label-only normalization** maps spelling variants to the canonical categories in `label_mapping.csv`.
2. **Question cleaning** removes noise and normalizes formatting, but intentionally preserves the original Arabic orthography.

## Preprocessing Pipeline

### Label Normalization

Labels are normalized by removing hamza variants (`إ`, `أ`, `آ`, `ٱ` → `ا`), unifying `ى` → `ي` and `ة` → `ه`, and collapsing whitespace. This maps the 14 raw strings onto the 10 canonical categories. This step changes labels only, never the question text.

| normalized | label_id | canonical |
|---|---:|---|
| امراض العيون | 0 | أمراض العيون |
| الامراض الجلديه | 1 | الأمراض الجلدية |
| الطب العام | 2 | الطب العام |
| امراض نسائيه | 3 | أمراض نسائية |
| امراض الغدد الصماء | 4 | أمراض الغدد الصماء |
| امراض الاطفال | 5 | أمراض الأطفال |
| ارتفاع ضغط الدم | 6 | ارتفاع ضغط الدم |
| صحه الاسنان | 7 | صحة الأسنان |
| امراض الدم | 8 | أمراض الدم |
| امراض الجهاز التنفسي | 9 | أمراض الجهاز التنفسي |

Validation of the mapping:

| Check | Value |
|---|---:|
| Raw category strings in train | 14 |
| Normalized unique categories | 10 |
| Categories missing from `label_mapping.csv` | 0 |

### Question Cleaning

Cleaning is limited to noise and formatting so that the lexical content of each question is retained. Letter unification (alef/ya/ta-marbuta) is **not** applied to questions, to preserve the original spelling.

| Step | Operation |
|---|---|
| Unicode normalization | NFC normalization |
| Whitespace noise | Replace CR/LF/TAB with a single space |
| URLs | Remove URL-like tokens |
| Emails | Remove email-like tokens |
| Digits | Convert Arabic-Indic and Persian digits to ASCII |
| Phone numbers | Remove candidates containing 8–15 digits |
| Decimal commas | Convert `digit،digit` to `digit.digit` |
| Tatweel | Remove `U+0640` |
| Tashkeel | Remove diacritics (`U+064B`–`U+065F`, `U+0670`) |
| Elongation | Collapse runs of 3+ identical Arabic letters to one |
| Script boundaries | Insert a space between glued Arabic/Latin text |
| Arabic punctuation | Map `؟ ، ؛ ۔ ٪` to ASCII equivalents |
| Repeated punctuation | Collapse repeated `?` and `!` |
| Latin text | Lowercase Latin words |
| Numbers | Replace numeric sequences with `NUM`, keeping trailing punctuation |
| Whitespace | Collapse and strip |

Before/after examples:

| BEFORE | AFTER |
|---|---|
| السلام عليكم، السكر التراكمي ٦،٢٤ والآن ٥،٥ وتحليل TSH 7.1 | السلام عليكم, السكر التراكمي NUM والآن NUM وتحليل tsh NUM |
| حبوب levothyrox 100 و epixx 500mg | حبوب levothyrox NUM و epixx NUM mg |
| اتصل بي على 0791234567 | اتصل بي على |
| وزن الطفل ٢،٨٠٠ كغ | وزن الطفل NUM كغ |
|

Phone-like sequences (8–15 digits) are removed entirely, while remaining numeric sequences are masked to `NUM` (trailing punctuation is preserved). This avoids memorizing individual lab values and doses while keeping the fact that a number appeared in the question.

### Post-cleaning Validation

After applying `clean_text` to the full training set, residual noise checks returned zero rows for:

| Check | Rows remaining |
|---|---:|
| Newlines (`\r`, `\n`) | 0 |
| Tashkeel / tatweel | 0 |
| Arabic-Indic digits | 0 |
| Latin digits | 0 |
| 3+ repeated Arabic letter runs | 0 |
| Glued Arabic/Latin scripts | 0 |

### Deduplication

Duplicate questions were detected on the cleaned text. Because numeric values are masked to `NUM`, questions that differ only in a lab value or dose can collapse to the same string; questions with conflicting labels are removed entirely, then remaining exact duplicates are dropped keeping the first occurrence.

| Metric | Value |
|---|---:|
| Rows before deduplication | 58135 |
| Removed duplicate/conflicting rows | 34 |
| Rows after deduplication | 58101 |

### Final Training Label Distribution

| Category | Samples |
|---|---:|
| أمراض العيون | 7981 |
| أمراض الأطفال | 7980 |
| الأمراض الجلدية | 7967 |
| الطب العام | 7950 |
| أمراض نسائية | 7947 |
| أمراض الغدد الصماء | 7457 |
| ارتفاع ضغط الدم | 3996 |
| صحة الأسنان | 3276 |
| أمراض الدم | 1932 |
| أمراض الجهاز التنفسي | 1615 |
| **Total** | **58101** |

The class imbalance observed in EDA remains: the majority class has about 4.9× more samples than the minority class, and the six largest classes hold roughly 7,450–8,000 samples each.

## Baseline Model

### Features and Tokenizer

The baseline uses TF-IDF over word unigrams and bigrams:

| TF-IDF Parameter | Value |
|---|---|
| Tokenizer | Custom Arabic tokenizer |
| `ngram_range` | (1, 2) |
| `min_df` | 2 |
| `max_df` | 0.95 |
| `sublinear_tf` | True |
| `lowercase` | False |

The custom tokenizer:

- Extracts Arabic, Latin, and numeric tokens.
- Drops tokens with length ≤ 1.
- Removes NLTK Arabic stopwords, but keeps negation words (`لا`, `لم`, `لن`, `ما`, `ليس`, `ليست`, `غير`, `ولا`, `وما`, `فما`).
- Keeps the `NUM` tag.
- Applies the ISRI stemmer to Arabic tokens.
- Lowercases Latin tokens.

Stemming and stopword removal are applied only inside the vectorizer, so the cleaned question text remains human-readable and reusable.

| Feature matrix | Value |
|---|---:|
| Training documents | 58101 |
| TF-IDF features | 135724 |

### Models

Two class-weighted linear baselines were trained and compared on the validation set:

- Logistic Regression (`max_iter=10`, `class_weight='balanced'`)
- Linear SVC (`max_iter=10`, `class_weight='balanced'`)

Both models emitted convergence warnings because `max_iter=10` is low, so the reported scores are a lower bound for these configurations. No `random_state` is fixed, so Linear SVC aggregate scores vary slightly between runs and per-class scores can vary a little more.

### Results Summary

| Model | Macro-F1 | Accuracy |
|---|---:|---:|
| Logistic Regression | 0.7622 | 0.7849 |
| **Linear SVC** | **0.8342** | **0.8558** |

Linear SVC is the best baseline, improving macro-F1 by about 7.2 points and accuracy by about 7.1 points over Logistic Regression.

### Per-class Results (Linear SVC)

| Category | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| أمراض العيون | 0.9196 | 0.9399 | 0.9296 | 998 |
| الأمراض الجلدية | 0.8550 | 0.8996 | 0.8767 | 996 |
| الطب العام | 0.7323 | 0.6985 | 0.7150 | 995 |
| أمراض نسائية | 0.9168 | 0.9205 | 0.9187 | 994 |
| أمراض الغدد الصماء | 0.8457 | 0.8348 | 0.8402 | 932 |
| أمراض الأطفال | 0.8944 | 0.8899 | 0.8921 | 999 |
| ارتفاع ضغط الدم | 0.8444 | 0.8360 | 0.8402 | 500 |
| صحة الأسنان | 0.9535 | 0.9535 | 0.9535 | 409 |
| أمراض الدم | 0.6450 | 0.6157 | 0.6300 | 242 |
| أمراض الجهاز التنفسي | 0.7438 | 0.7475 | 0.7457 | 202 |
| **Macro average** | **0.8351** | **0.8336** | **0.8342** | **7267** |
| **Weighted average** | **0.8545** | **0.8558** | **0.8550** | **7267** |

For reference, per-class F1 for both models:

| Category | Logistic Regression F1 | Linear SVC F1 |
|---|---:|---:|
| أمراض العيون | 0.8874 | 0.9296 |
| الأمراض الجلدية | 0.8073 | 0.8767 |
| الطب العام | 0.6003 | 0.7150 |
| أمراض نسائية | 0.8654 | 0.9187 |
| أمراض الغدد الصماء | 0.7812 | 0.8402 |
| أمراض الأطفال | 0.8201 | 0.8921 |
| ارتفاع ضغط الدم | 0.7719 | 0.8402 |
| صحة الأسنان | 0.9149 | 0.9535 |
| أمراض الدم | 0.5651 | 0.6300 |
| أمراض الجهاز التنفسي | 0.6080 | 0.7457 |

### Confusion Matrix

![Confusion matrix - Linear SVC](/experiments/images/confusion_matrix_LinearSVC.png)

Error analysis:

- **الطب العام (general medicine) is the main confusion sink.** It has the lowest recall among the large classes (0.6985). Of its 995 validation samples, 695 are correct; the main leaks are 76 to endocrine, 42 to blood pressure, 40 to dermatology, 37 to blood diseases, 30 to respiratory, 28 to eyes, and 23 to gynecology.
- **Minority classes have the lowest performance**, driven by both fewer samples and label overlap: blood (F1 0.6300) and respiratory (F1 0.7457). Blood samples leak mainly into general medicine (42) and blood pressure (11); respiratory leaks mostly into general medicine (35).
- Most other classes are strong and well separated: dental (0.9535), eyes (0.9296), gynecology (0.9187), pediatrics (0.8921), and dermatology (0.8767).
- The general medicine confusion is semantically expected: many questions contain symptoms that could belong to a specialty, and general medicine acts as a catch-all.

### Learning Curve

![Learning curve - Linear SVC](/experiments/images/learning_curve_LinearSVC.png)

| Training samples | Train macro-F1 | Validation macro-F1 |
|---:|---:|---:|
| 5,810 | 0.9995 | 0.8051 |
| 14,525 | 0.9986 | 0.8245 |
| 29,050 | 0.9969 | 0.8316 |
| 43,575 | 0.9952 | 0.8319 |
| 58,101 | 0.9939 | 0.8337 |

The training score stays near 1.0 while validation macro-F1 is about 0.834, a gap of roughly 0.16. Validation performance rises sharply up to about 30k samples and then mostly plateaus, with only a small gain at the full training size. This suggests that the linear TF-IDF model has largely saturated the available signal; more data alone is unlikely to close the gap, and better regularization/feature engineering or a stronger model is needed. The near-perfect training score also indicates overfitting despite class weighting.

## Summary

- Label normalization reduced 14 raw category strings to 10 canonical labels.
- Question cleaning removed URLs, emails, phone numbers, tashkeel, tatweel, newlines, digit-script variants, and elongation noise while preserving original question orthography; remaining numbers are masked as `NUM`.
- Deduplication removed 34 duplicate/conflicting rows, leaving 58,101 training samples.
- TF-IDF (word 1–2 grams) with a custom Arabic tokenizer produced 135,724 features.
- Linear SVC is the best baseline: macro-F1 0.8342, accuracy 0.8558.
- Main error source is the general medicine class, followed by the minority blood and respiratory classes.
- The large train/validation gap and the plateaued learning curve motivate stronger models, better regularization/tuning, and targeted handling of general medicine and minority classes.

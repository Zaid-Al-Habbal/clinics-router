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
| `min_df` | 30 |
| `max_df` | 8000 |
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
| TF-IDF features | 6843 |

### Models

Two class-weighted linear baselines were trained and compared on the validation set:

- Logistic Regression (`max_iter=100`, `class_weight='balanced'`)

### Results Summary

TF-IDF matrix: 58101 train docs x 6843 features
| Model | Training documents | Features | Macro-F1 | Accuracy | Best model |
|---|---:|---:|---:|---:|---|
| Logistic Regression | 58,101 | 6,843 | 0.8078 | 0.8329 | Yes |

| Category | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| أمراض العيون | 0.9354 | 0.8998 | 0.9173 | 998 |
| الأمراض الجلدية | 0.8294 | 0.8544 | 0.8417 | 996 |
| الطب العام | 0.6977 | 0.6472 | 0.6715 | 995 |
| أمراض نسائية | 0.9311 | 0.9105 | 0.9207 | 994 |
| أمراض الغدد الصماء | 0.8549 | 0.8026 | 0.8279 | 932 |
| أمراض الأطفال | 0.9043 | 0.8889 | 0.8965 | 999 |
| ارتفاع ضغط الدم | 0.8103 | 0.8200 | 0.8151 | 500 |
| صحة الأسنان | 0.9067 | 0.9267 | 0.9166 | 409 |
| أمراض الدم | 0.4957 | 0.7107 | 0.5840 | 242 |
| أمراض الجهاز التنفسي | 0.6124 | 0.7822 | 0.6870 | 202 |
| Accuracy | — | — | 0.8329 | 7,267 |
| Macro average | 0.7978 | 0.8243 | 0.8078 | 7,267 |
| Weighted average | 0.8393 | 0.8329 | 0.8348 | 7,267 |

For reference, per-class F1 for both models:

| Category | Logistic Regression F1 |
|---|---:|---:|
| أمراض العيون | 0.8874 |
| الأمراض الجلدية | 0.8073  |
| الطب العام | 0.6003  |
| أمراض نسائية | 0.8654  |
| أمراض الغدد الصماء | 0.7812  |
| أمراض الأطفال | 0.8201  |
| ارتفاع ضغط الدم | 0.7719  |
| صحة الأسنان | 0.9149  |
| أمراض الدم | 0.5651  |
| أمراض الجهاز التنفسي | 0.6080 |

### Confusion Matrix

![Confusion matrix - Logistic Regression](/experiments/images/confusion_matrix_LogisticRegression.png)


### Learning Curve

![Learning curve - Logistic Regression](/experiments/images/learning_curve_LogisticRegression.png)

| Training samples | Train macro-F1 | Validation macro-F1 |
|---:|---:|---:|
| 5,810 | 0.97 | 0.7851 |
| 14,525 | 0.92 | 0.7945 |
| 29,050 | 0.89 | 0.801 |
| 43,575 | 0.877 | 0.8019 |
| 58,101 | 0.86 | 0.8087 |

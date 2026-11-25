# EDA Report

- Arabic dataset of medical questions with their corresponding categories.
- MSA and dialects are mixed in the dataset.
- Number of training samples: 58135
- Number of validation samples: 7267
- Number of categories: 10
- Dataset columns: id, question, category

## Category Analysis
- 4 categories are repeated with different syntax:
أمراض الدم ، أمراض الجهاز التنفسي ، صحة الأسنان ، أمراض الأطفال
- 5 dominant categories are:
 "أمراض العيون", "الطب العام", "أمراض نسائي", "الغدد الصماء", "الجلدية"، "أمراض الأطفال"
with about 8000 sample.
- 2 poorest categories are:
"أمراض الدم", "مراض الجهاز التنفسي"

- Category Historgram:

![Category histogram](/experiments/images/categories_histogram.png)

- Category distribution after fixing the spelling mistakes:

![Category histogram](/experiments/images/categories_histogram_after_fix.png)

- Class imbalance is present: 

Class imbalance summary:

| Metric | Value |
|---|---:|
| Class imbalance exists (unequal class counts) | True |
| Number of classes | 10 |
| Labeled training samples | 58110 |
| Missing class labels | 0 |
| Majority class | امراض العيون |
| Majority class samples | 7982 |
| Minority class | أمراض الجهاز التنفسي |
| Minority class samples | 1615 |
| **Majority/minority ratio** | **4.94** |
| **Majority-class baseline (%)** | **13.74** |


## Question Analysis

- Question length distribution (in characters):

| Statistic | Value |
|---|---:|
| Mean | 140.724503 |
| Standard deviation | 72.835212 |
| Minimum | 7 |
| 25th percentile | 86 |
| Median (50th percentile) | 137 |
| 75th percentile | 174 |
| Maximum | 903 |

- Question length distribution (in words):

| Statistic | Value |
|---|---:|
| Mean | 26.824718 |
| Standard deviation | 13.852360 |
| Minimum | 1 |
| 25th percentile | 16 |
| Median (50th percentile) | 26 |
| 75th percentile | 34 |
| Maximum | 168 |

![Question length histogram](/experiments/images/question_word_length.png)

- Number of unique questions: 58110 , SO there are 25 duplicate questions in the training set.

- Most of the repeated question have the same category.
- We will remove the duplicates in the training set to avoid overfitting.

- Latin characters and numbers are used in the questions, but they are not dominant.
    - lab values (TSH 2.63, ferritin 29.16, HbA1c)
    - drug names (levothyrox, methyldopa, روكتان, epixx)
    - imaging (TI-RADS)

- Tashkeel:

| Metric | Value |
|---|---:|
| Questions analyzed | 58110 |
| Questions containing tashkeel | 4454 |
| Questions without tashkeel | 53656 |
| Questions containing tashkeel (%) | 7.66 |
| Total tashkeel marks | 6988 |

- Tatweel ( ســــــــــــلامٌ عليكم):

Overall summary:

| Metric | Value |
|---|---:|
| Questions analyzed | 58110 |
| Questions containing tatweel | 189 |
| Questions without tatweel | 57921 |
| Questions containing tatweel (%) | 0.33 |
| Total tatweel occurrences | 514 |
| Average tatweel per affected question | 2.72 |
| Maximum tatweel in one question | 65 |

- Elongated words ( وشكراااا)

Repeated-letter elongation (minimum run length: 3):
                                    | Metric | Value |
                                    |---|---:|
                                    | Questions analyzed | 58110 |
                                    | Questions with repeated-letter elongation | 304 |
                                    | Questions without repeated-letter elongation | 57806 |
                                    | Questions with elongation (%) | 0.52 |
                                    | Elongated letter runs | 327 |
                                    | Extra repeated letters beyond the first | 834 |
                                    | Longest repeated-letter run | 21 |

- URLs, newlines, HTML/PII noise:

| Metric | Value |
|---|---:|
| Questions analyzed | 58110 |
| Questions containing URLs | 7 |
| URL occurrences | 9 |
| Questions containing newlines | 9179 |
| Newline occurrences | 18775 |
| Questions containing HTML tags/entities | 0 |
| HTML tag occurrences | 0 |
| HTML entity occurrences | 0 |
| Questions with email candidates | 0 |
| Email occurrences | 0 |
| Questions with phone-number candidates | 76 |
| Phone-number candidates | 98 |
| Questions with any checked signal | 9224 |

 Newline types:
 | Newline type | Questions | Occurrences |
 |---|---:|---:|
 | CRLF (`\r\n`) | 6,668 | 13,854 |
 | LF (`\n`) | 2,511 | 4,921 |
 | CR (`\r`) | 0 | 0 |

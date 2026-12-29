# What does automatic PII masking miss?
### An experiment with [Microsoft Presidio](https://github.com/microsoft/presidio) on 127 court cases from the [Text Anonymization Benchmark (TAB)](https://github.com/NorskRegnesentral/text-anonymization-benchmark).

The starting point was Ochs and Habernal, [*The Conundrum of Trustworthy Research on Attacking Personally Identifiable Information Removal Techniques*](https://arxiv.org/abs/2603.08207), who show that some successful attacks on masked text come from incomplete masking. 
Here I test it on 127 court cases.

## Questions

1. Which personal details marked by a human does Presidio leave visible?
2. Can one simple rule close the biggest gap?
3. Is money missed because of the tool or because of settings?

## Method

- **Data:** all 127 cases in TAB's `echr_dev.json`, about the first 600 words of each.
- **Reference:** the first listed annotator, keeping details marked `DIRECT` or `QUASI`.
- **Tool:** Presidio with spaCy's `en_core_web_trf`. 
- **Metric:** a detail is *full* if every character was hidden, *partial* if some were, and *missed* if none were.

## Results

### 1. What stays visible?

| Type | Total | Full | Partial | Missed |
|---|---:|---:|---:|---:|
| DATETIME | 1625 | 1599 | 17 | 9 |
| PERSON | 805 | 97 | 701 | 7 |
| CODE | 423 | 11 | 3 | 409 |
| ORG | 351 | 280 | 58 | 13 |
| LOC | 206 | 185 | 19 | 2 |
| DEM (demographic) | 205 | 77 | 7 | 121 |
| QUANTITY | 125 | 0 | 1 | 124 |
| MISC | 85 | 5 | 7 | 73 |
| **All** | **3825** | **2254 (59%)** | **813 (21%)** | **758 (20%)** |

- **Names look worse than they are.** Only 97 of 805 people were fully hidden, but in at least 689 of the 701 partial matches the only visible text was a title such as "Mr" or "Judge".
- **Codes are the biggest gap.** Presidio missed 409 of 423, including case numbers, which may be enough to find the public judgment.
- In 122 of the 127 documents, at least one direct identifier was missed completely.

### 2. Can one simple rule help?

I added a pattern for case numbers such as `12345/67`. I wrote it after looking at the first 25 cases, so the other 102 are the fairer test.

| Cases | Version | Codes hidden | Documents with a missed direct identifier |
|---|---|---:|---:|
| First 25 | before | 0 of 25 | 25 |
| First 25 | with rule | 25 of 25 | 0 |
| Other 102 | before | 11 of 398 | 97 |
| Other 102 | with rule | 391 of 398 | 1 |

### 3. Is money missed because of the settings?

Partly. My first setup ignored spaCy's `MONEY` label. Turning it on reduced missed quantities from 124 to 53 of 125, with 40 fully and 32 partly hidden. In the cases I looked at, many of the remaining misses were not money, for example prison sentences or numbers of people.

## Obersavations

- Strict matching made name detection look bad when mostly titles were left.
- An average value can make the tool look like it is performing bad when it is not (and viceversa)
- Settings might need specific tuning for the documents being treated


## Limitations

- I used one annotator per case. Annotators can disagree about what needs masking.
- "Partial" does not say how revealing the visible text is. 
- The rule fits the format of this court's case numbers and may not work elsewhere.
- I did not measure how much harmless text Presidio masks unnecessarily.
- Only the first 600 words of each case were checked.
- This measures masking coverage, not the real risk of someone being identified.

## Future work 

If an LLM correctly guesses a masked detail, how much of that comes from the remaining text, how much from incomplete masking, and how much did it already know?

## How to run it

Open `presidio_masking_audit.ipynb` in Google Colab and run it from top to bottom. It installs the requirements and downloads the data. No GPU is needed.

I removed the outputs that showed names or case numbers.

## References

- Ochs, S. and Habernal, I. (2026). The Conundrum of Trustworthy Research on Attacking Personally Identifiable Information Removal Techniques. *Computational Linguistics*, 52(2).
- Pilán, I. et al. (2022). The Text Anonymization Benchmark (TAB): A Dedicated Corpus and Evaluation Framework for Text Anonymization. *Computational Linguistics*, 48(4).

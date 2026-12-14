# Burmese NER lexicons

These UTF-8 lexicons were extracted from the annotated entity spans in the v3.1 train, validation, and test splits. Each nonblank line represents one span occurrence, including repeated mentions within and across the splits. Entries are sorted by Unicode code point, with spaces marking token boundaries.

| File | CoNLL label | Entity span occurrences | Lexicon tokens | Table 7 tokens across splits |
| --- | --- | ---: | ---: | ---: |
| [PERSON.txt](PERSON.txt) | PER | 21,058 | 67,831 | 67,841 |
| [DATE.txt](DATE.txt) | DATE | 15,110 | 33,500 | 33,500 |
| [ORG.txt](ORG.txt) | ORG | 38,456 | 92,810 | 92,810 |
| [LOCATION.txt](LOCATION.txt) | LOC | 49,893 | 101,370 | 101,380 |
| [TIME.txt](TIME.txt) | TIME | 8,105 | 17,863 | 17,864 |
| [NUM.txt](NUM.txt) | NUM | 24,702 | 47,954 | 47,969 |
| **Total** | | **157,324** | **361,328** | **361,364** |

## Annotation quality

Multiple annotators labeled the v3.1 corpus manually. We corrected or removed a small number of entries during review of the public lexicons. Occasional typographical errors, incomplete spans, or inconsistent entity labels may remain.

The corpus extractor follows the project's BIO convention. An `I-` tag opens a span when the preceding tag in the sentence is neither `B-` nor `I-` of the same type. This occurred 3,371 times in train, 333 times in validation, and 400 times in test.

## Table 7 verification

The v3.1 corpus counts below match ACM Table 7 for all three splits. Each entity type's corpus count includes every token tagged `B-` or `I-` for that type. The public lexicons contain 36 fewer tokens than the corpus entity total following manual cleanup.

| Label | Train | Validation | Test |
| --- | ---: | ---: | ---: |
| Sentences | 52,940 | 5,883 | 6,536 |
| Tokens | 1,733,138 | 193,320 | 214,814 |
| O | 1,440,763 | 161,515 | 177,630 |
| LOC | 81,934 | 8,969 | 10,477 |
| ORG | 74,989 | 8,157 | 9,664 |
| PER | 55,031 | 6,049 | 6,761 |
| NUM | 38,915 | 4,040 | 5,014 |
| DATE | 27,006 | 3,013 | 3,481 |
| TIME | 14,500 | 1,577 | 1,787 |

## Reproduce the corpus export

Run from the project root with Python 3.11 or later.

```sh
python -m utils.extract_v31_lexicons --output-dir lexicons_raw
```

This command exports the corpus annotations before manual lexicon cleanup. The script reads `ner_train_v3.1.conll`, `ner_val_v3.1.conll`, and `ner_test_v3.1.conll`. It looks for the complete set in `data/annotated_data/` first and then in `data/`. In the source workspace, the files are in `data/`. Use `--data-dir` to specify another input directory.

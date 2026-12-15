# Burmese Named Entity Lexicon Statistics

## Entity Distribution

| File | Entity Occurrences | Lexicon Tokens | Table 7 Tokens |
|---|---:|---:|---:|
| [PERSON.txt](PERSON.txt) | 21,058 | 67,831 | 67,841 |
| [DATE.txt](DATE.txt) | 15,110 | 33,500 | 33,500 |
| [ORG.txt](ORG.txt) | 38,455 | 92,809 | 92,810 |
| [LOCATION.txt](LOCATION.txt) | 49,893 | 101,370 | 101,380 |
| [TIME.txt](TIME.txt) | 8,105 | 17,863 | 17,864 |
| [NUM.txt](NUM.txt) | 24,702 | 47,954 | 47,969 |
| **Total** | **157,323** | **361,327** | **361,364** |

## File Format

These UTF-8 lexicons were extracted from the annotated entity spans in the v3.1 training, validation, and test splits. Each nonblank line represents one entity span occurrence, including repeated mentions within and across the splits. Entries are sorted by Unicode code point, with spaces marking token boundaries.

## Data Quality and Limitations

The v3.1 corpus was manually annotated by multiple annotators. A small number of entries were corrected or removed during preparation for public release, resulting in minor differences from the token counts reported in Table 7 of the published paper.

Occasional typographical errors, incomplete entity spans, or inconsistent entity labels may remain.

## License

All lexicons are subject to the terms and restrictions specified in [LICENSE.md](../LICENSE.md).

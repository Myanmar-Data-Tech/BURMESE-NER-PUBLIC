# MMDT Burmese NER – Public Research Resources

This repository contains the publicly released research resources associated with our ACM publication on Burmese Named Entity Recognition (NER).

## Released Resources

- Extracted named entity lexicons organized into six entity types:
  - PER – Person
  - ORG – Organization
  - LOC – Location
  - DATE – Date
  - TIME – Time
  - NUM – Number
- Named entity annotation guidelines
- [FAQ.md](FAQ.md)

## Data Quality and Limitations

The lexicons were extracted from the manually annotated v3.1 training, validation, and test splits. Each nonblank line represents one entity span occurrence, including repeated mentions.

A small number of entries were corrected or removed during preparation for public release, resulting in minor differences from the token counts reported in Table 7 of the published paper. Occasional typographical errors, incomplete spans, or inconsistent entity labels may remain.

For detailed lexicon statistics, file format, and data quality
limitations, see [Lexicon Statistics](Lexicons/01_STATISTICS.md).

## License

The released resources are licensed under the Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) license to support academic research and the development of Myanmar language technologies.

## Citation

If you use the named entity lexicons or annotation guidelines
released in this repository, please cite the following publication:

```bibtex
@article{10.1145/3874836,
  author = {Thida, Myo and Thet, Nu Wai and Thwe, Khine Zar and Lwin, Thein Kyaw},
  title = {Burmese Named Entity Recognition: Annotated Corpus and Multilingual Transformer Benchmark},
  year = {2026},
  month = dec,
  publisher = {Association for Computing Machinery},
  journal = {ACM Transactions on Asian and Low-Resource Language Information Processing},
  issn = {2375-4699},
  doi = {10.1145/3874836},
  url = {https://doi.org/10.1145/3874836}
}
```

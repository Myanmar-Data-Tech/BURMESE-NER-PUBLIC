# Data Quality and Known Limitations

## 1. Real-World Data Characteristics

The Burmese NER lexicons were extracted from annotated entity spans across the training, validation, and test splits of the v3.1 corpus.

Since the original corpus was collected from real-world textual sources, the extracted entries may retain characteristics of naturally occurring Burmese text, including:

- Typographical and spelling errors.
- Substitution of visually similar characters.
- Inconsistent character sequences.
- Unicode and legacy Zawgyi encoding inconsistencies.
- Variations in user-generated text.

These characteristics should be considered when using the lexicons for downstream NLP applications.

## 2. Visually Similar Character Substitutions

Burmese contains characters that are visually similar but have different Unicode code points and linguistic functions.

Examples of observed inconsistencies include:

| Character | Variant | Description |
| --- | --- | --- |
| `ဝ` | `၀` | Interchangeable use of the letter Wa and Myanmar digit zero due to visual similarity |
| `ဩ` | `သြ` | Single character replaced by a combination of two characters |
| `ဩဂုတ်` | `သြဂုတ်` | Character sequence variation in the month name August |

Although these characters or character sequences may appear visually similar, they have different computational representations. Such variations can affect tokenization, string matching, lexicon lookup, and named entity recognition.

## 3. Unicode and Zawgyi Inconsistencies

The coexistence of Unicode and legacy Zawgyi encoding in Myanmar's digital content may result in inconsistent character representations in the original corpus.

Although the released lexicon files are stored in UTF-8, individual entries may contain:

- Zawgyi-encoded character sequences.
- Mixed Unicode–Zawgyi text.
- Nonstandard character ordering.
- Inconsistent representations of the same word.

UTF-8 file encoding alone **does not guarantee** conformity with standard Myanmar Unicode encoding conventions.

## 4. Numeric-Only Entity Entries

Some entries in the organization (`ORG`) and location (`LOC`) lexicons may consist entirely of numeric characters.

These entries may originate from sentences in which numbers are used as contextual references to organizations, military units, administrative areas, or other named entities.

For example:

> တပ်မဟာ ၅၊ ၁၊ ၃ တွေမှာ ...

In this context, the numbers may refer to individual military brigades rather than standalone numerical quantities.

## 5. Context-Dependent Entity Classification

Named entity classification in Burmese is highly dependent on sentence context. The same word or character sequence may have different meanings and entity classifications depending on its usage.

The following examples illustrate this ambiguity:

| Example sentence | Entity | Possible label |
| --- | --- | --- |
| ရန်ကုန်ကို သွားမယ်။ | ရန်ကုန် | LOC |
| ကိုရန်ကုန် မနက်ဖြန် လာမယ်။ | ကိုရန်ကုန် | PER |
| ဒီနေ့ လ သာနေတယ်။ | လ | O |
| နောက် လ မှာ ပြန်လာမယ်။ | နောက် လ | DATE |

In the second example, `ကိုရန်ကုန်` may be a person's nickname rather than a reference to a geographical location.

Similarly, `လ` may refer to the moon or a calendar month, depending on the surrounding context.

Because the lexicons contain extracted entity spans without their original sentence contexts, some entries may appear **ambiguous** when examined independently.

The original sentences are not publicly released to protect the **intellectual property rights** associated with the source materials. 
Users should therefore exercise caution when interpreting or reclassifying individual lexicon entries without their original contexts.

## 6. Annotation Quality

The v3.1 corpus was manually annotated by multiple annotators. Although a small number of entries were corrected or removed during the review of the public lexicons, occasional annotation inconsistencies may remain, including:

- Incorrect entity labels.
- Incomplete entity boundaries.
- Inconsistent treatment of similar entities.
- Context-dependent annotation disagreements.

## 7. Recommendations for Users

When using these lexicons for research or application development, users are encouraged to:

- Perform encoding detection and conversion where appropriate.
- Apply Myanmar Unicode normalization.
- Review visually similar character substitutions.
- Consider sentence context before correcting or reclassifying entities.
- Avoid treating lexicon entries as definitive, context-independent entity labels.
- Preserve original entries when conducting reproducibility studies.

## 8. Community Contributions

We welcome contributions from researchers, developers, and the Burmese NLP community to improve the quality of these resources.

Please refer to our [Contribution Guidelines](../CONTRIBUTIONS.md) and use the provided issue [template](../PULL_REQUEST_TEMPLATE.md) when reporting data quality issues or proposing corrections.

All proposed changes will be reviewed by the repository maintainers before being incorporated into future releases.

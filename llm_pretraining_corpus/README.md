# Roadmap: Preparing an LLM Pretraining Corpus

Each stage takes the output of the one before it.

```
Sources -> Extraction -> Cleaning -> Deduplication -> Quality filtering
        -> Safety and licensing -> Mixing -> Tokenization -> Evaluation
```

**How to study:** read stage 0 first, then take one stage at a time and do its practice task before moving on. Short on time? Start with [FineWeb](16_2024_FineWeb.pdf), which covers much of stages 2 to 5.

## Stage 0. Overview

**Question:** What choices exist?

- [ ] [A Survey on Data Selection for Language Models](01_2024_Data_Selection_Survey.pdf)
- [ ] [A Pretrainer's Guide to Training Data](02_2023_Pretrainers_Guide_to_Training_Data.pdf)

**Practice:** List the steps and why each matters.

## Stage 1. Sources

**Question:** Where does text come from?

- [ ] [The Pile](05_2020_The_Pile.pdf)
- [ ] [The BigScience ROOTS Corpus](18_2023_ROOTS_Corpus.pdf)
- [ ] [The Stack](19_2022_The_Stack_Code.pdf)
- [ ] [The Common Pile](22_2025_Common_Pile.pdf)

**Practice:** Pick a small sample of web data.

## Stage 2. Extraction

**Question:** How do you get text out of web pages?

- [ ] [CCNet](03_2019_CCNet.pdf)
- [ ] [FineWeb](16_2024_FineWeb.pdf)

**Practice:** Turn raw HTML into plain text.

## Stage 3. Cleaning

**Question:** What is obviously junk?

- [ ] [Documenting C4](06_2021_Documenting_C4.pdf)
- [ ] [Gopher (MassiveText)](04_2021_Gopher_MassiveText.pdf)
- [ ] [RefinedWeb](07_2023_RefinedWeb.pdf)

**Practice:** Filter by language, length and repetition.

## Stage 4. Deduplication

**Question:** What appears more than once?

- [ ] [Deduplicating Training Data Makes Language Models Better](09_2021_Deduplicating_Training_Data.pdf)
- [ ] [SemDeDup](10_2023_SemDeDup.pdf)

**Practice:** Remove exact duplicates, then near duplicates.

## Stage 5. Quality filtering

**Question:** Which text is worth training on?

- [ ] [Data Selection via Importance Resampling (DSIR)](11_2023_DSIR_Data_Selection.pdf)
- [ ] [When Less is More](12_2023_When_Less_is_More_Pruning.pdf)
- [ ] [QuRating](13_2024_QuRating.pdf)
- [ ] [Textbooks Are All You Need](14_2023_Textbooks_Are_All_You_Need.pdf)

**Practice:** Score documents and compare what gets dropped.

## Stage 6. Safety and licensing

**Question:** What must not be included?

- [ ] [The Stack](19_2022_The_Stack_Code.pdf)
- [ ] [The Common Pile](22_2025_Common_Pile.pdf)

**Practice:** Mask personal data and record licenses.

## Stage 7. Mixing

**Question:** How much of each source?

- [ ] [DoReMi](15_2023_DoReMi_Data_Mixtures.pdf)
- [ ] [Dolma](08_2024_Dolma.pdf)

**Practice:** Set and document the proportions.

## Stage 8. Tokenization

**Question:** How is text turned into tokens?

- [ ] [Subword Units](23_2015_Subword_Units.pdf)
- [ ] [SentencePiece](24_2018_SentencePiece.pdf)

**Practice:** Train a small tokenizer.

## Stage 9. Evaluation

**Question:** Did the data help?

- [ ] [DataComp-LM](17_2024_DataComp_LM.pdf)
- [ ] [Nemotron-CC](20_2024_Nemotron_CC.pdf)
- [ ] [FineWeb2](21_2025_FineWeb2_Multilingual.pdf)

**Practice:** Train tiny models on two versions of the data and compare.

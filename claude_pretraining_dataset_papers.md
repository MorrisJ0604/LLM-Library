# Claude Pretraining Dataset Papers

**Anthropic has not published a paper on Claude's pretraining dataset**, as far as I know and as far as my searches showed. The exact corpus, its mix and its size are not public.

## What Anthropic discloses

The system cards describe training data sources only in general terms: public web data, non-public third-party data, data from labeling services and contractors, data from users who opted in, and internally generated data.

| # | Document | Year | Local PDF | Source |
|---|---|---|---|---|
| 01 | Claude Opus 5 System Card | 2026 | [PDF](papers/system_cards/2026-07_Opus_5.pdf) | [Anthropic](https://www-cdn.anthropic.com/ceaf5c7ff2783855203fde8208ec311252dced5b/Claude%20Opus%205%20System%20Card.pdf) |
| 02 | Claude Sonnet 4.6 System Card | 2026 | [PDF](papers/system_cards/2026-02_Sonnet_4.6.pdf) | [Anthropic](https://www-cdn.anthropic.com/bbd8ef16d70b7a1665f14f306ee88b53f686aa75/Claude%20Sonnet%204.6%20System%20Card.pdf) |

Court records are another source. In *Bartz v. Anthropic* (2025), it came out that Anthropic had used books, both pirated copies and purchased ones it scanned, and the case led to a $1.5 billion settlement over the pirated ones. (This is from my own knowledge, not a search, and no court document is downloaded here.)

## Anthropic research about pretraining data

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 03 | Studying LLM Generalization with Influence Functions | 2023 | Traces model outputs back to training examples | [PDF](papers/pretraining/03_2023_Influence_Functions.pdf) | [arXiv](https://arxiv.org/abs/2308.03296) |
| 04 | Poisoning Attacks on LLMs Require a Near-Constant Number of Poison Samples | 2025 | About 250 malicious documents could backdoor the models tested (with the UK AI Security Institute and the Alan Turing Institute) | [PDF](papers/pretraining/04_2025_Poisoning_Near_Constant_Samples.pdf) | [arXiv](https://arxiv.org/abs/2510.07192) |

## Open pretraining datasets (not Claude's)

| # | Paper | Year | What it covers | Local PDF | Source |
|---|---|---|---|---|---|
| 05 | The Pile | 2020 | A mix of 22 text sources | [PDF](llm_pretraining_corpus/05_2020_The_Pile.pdf) | [arXiv](https://arxiv.org/abs/2101.00027) |
| 06 | Documenting Large Webtext Corpora (C4) | 2021 | What is inside a filtered web crawl | [PDF](llm_pretraining_corpus/06_2021_Documenting_C4.pdf) | [arXiv](https://arxiv.org/abs/2104.08758) |
| 07 | The RefinedWeb Dataset | 2023 | A web-only dataset | [PDF](llm_pretraining_corpus/07_2023_RefinedWeb.pdf) | [arXiv](https://arxiv.org/abs/2306.01116) |
| 08 | Dolma | 2024 | An open corpus with its curation tools | [PDF](llm_pretraining_corpus/08_2024_Dolma.pdf) | [arXiv](https://arxiv.org/abs/2402.00159) |
| 09 | The FineWeb Datasets | 2024 | Filtering and deduplication choices | [PDF](llm_pretraining_corpus/16_2024_FineWeb.pdf) | [arXiv](https://arxiv.org/abs/2406.17557) |
| 10 | DataComp-LM | 2024 | Compares data curation methods | [PDF](llm_pretraining_corpus/17_2024_DataComp_LM.pdf) | [arXiv](https://arxiv.org/abs/2406.11794) |

## Where to start

FineWeb (09), which walks through the processing decisions step by step.

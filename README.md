# Customer engagement and brand advocacy

**[Cluster Computing · 2026](https://doi.org/10.1007/s10586-026-05989-y)** · [Graph splits](#graph-splits) · [Relation counts](#relation-counts) · [License](LICENSE) · [Cite this work](#citation)

Which customer interactions help predict brand advocacy? The Cluster Computing paper investigates this question using temporal knowledge graph embeddings. This repository provides the **training, validation and test triples** cited in the article.

![The follows relation accounts for 1,310 of 2,072 triples. Referrals are the second most frequent relation, with 221 triples.](overview.svg)

## Graph splits

The three tab-separated files contain 2,072 distinct triples, 1,770 distinct subjects, eight predicates and one brand. Read the first line of each file as a header.

| File | Triples | Distinct subjects | Role |
| --- | ---: | ---: | --- |
| [train.txt](train.txt) | 1,325 | 1,194 | Fit parameters and build features |
| [valid.txt](valid.txt) | 332 | 324 | Select model settings |
| [test.txt](test.txt) | 415 | 406 | Evaluate the selected model |

For example, the first training record represents the following directed relationship.

| Subject | Predicate | Object |
| --- | --- | --- |
| `Customer1984` | `refers_family_or_friend` | `Brand1` |

**Temporal scope.** The files have three fields and no timestamp column. They support analysis of the released relationships and partitions. Reconstructing the sequence of events or the observation windows in the paper requires additional inputs. File order alone cannot establish chronology.

## Relation counts

| Predicate | Training | Validation | Test | Total |
| --- | ---: | ---: | ---: | ---: |
| `follows` | 861 | 197 | 252 | 1,310 |
| `refers_family_or_friend` | 139 | 37 | 45 | 221 |
| `attends_event` | 107 | 32 | 39 | 178 |
| `uses_brand_hashtag` | 102 | 37 | 39 | 178 |
| `recommends` | 35 | 9 | 14 | 58 |
| `participate_in_polls` | 32 | 7 | 6 | 45 |
| `mentioned` | 27 | 7 | 9 | 43 |
| `shares` | 22 | 6 | 11 | 39 |
| **Total** | **1,325** | **332** | **415** | **2,072** |

## Check overlap between splits

Run this example with standard Python from the repository root. It compares complete triples and subject identifiers separately.

```python
from itertools import combinations
from pathlib import Path
import csv

def read_split(name):
    with Path(name + ".txt").open(encoding="utf-8-sig", newline="") as f:
        reader = csv.reader(f, delimiter="\t")
        assert next(reader) == ["Subject", "Predicate", "Object"]
        rows = [tuple(row) for row in reader]
    assert all(len(row) == 3 and all(row) for row in rows)
    assert len(rows) == len(set(rows))
    return set(rows)

splits = {k: read_split(k) for k in ("train", "valid", "test")}
subjects = {k: {s for s, p, o in triples} for k, triples in splits.items()}
for a, b in combinations(splits, 2):
    print(a, b, len(splits[a] & splits[b]), len(subjects[a] & subjects[b]))
print("Previously seen test subjects",
      len(subjects["test"] & (subjects["train"] | subjects["valid"])))
```

| Pair | Shared triples | Shared subjects |
| --- | ---: | ---: |
| Training and validation | 0 | 59 |
| Training and test | 0 | 81 |
| Validation and test | 0 | 18 |

## Design an evaluation

- **Previously unseen customers.** Of the 406 test subjects, 95 also occur in training or validation. Consider reporting results separately for the 311 unseen subjects.
- **Advocacy prediction.** Use identifiers as opaque keys. A classifier that reads the `Advocate` prefix could learn the intended outcome from the identifier itself. Define ground truth independently.
- **Link prediction.** All objects are `Brand1`. Ranking candidate brands requires additional objects. The eight predicates provide a basis for studying interaction type instead.

## Citation

Bilal Abu-Salih, Salihah Alotaibi, Albandari Lafi Alanazi, Basima Elshqeirat, Tomayess Issa, Muder Almiani, Mohammed Aljaafari (2026). [Temporal knowledge graph embeddings for brand advocate prediction in microblogging](https://doi.org/10.1007/s10586-026-05989-y). *Cluster Computing*, **29**, 178.

[BibTeX](paper.bib) · [Citation metadata](CITATION.cff)

Record the commit used in your analysis. The figures and counts here refer to [`ecba930b`](https://github.com/b-abusalih/Customer-Engagement/tree/ecba930bfc87ef94fa99114fa99825daeab725d5). [SHA256SUMS](SHA256SUMS) lists the checksums of the original research files.

# FR5 score: Pride and Prejudice, Chapter 1

Scored 2026-11-28. The answer key is `../LABELS.md`: drafted with AI assistance from the chapter text only, without seeing the app's output, then reviewed and edited by the author. The extraction is `extracted-ch01.json` (claude-sonnet-5, v4 prompt, run 2026-11-25).

**Result: FR5 passes both targets.**

| Target (from the spec) | Result | Pass? |
|---|---|---|
| At least 80% of labeled facts extracted correctly | **20 of 25 (80%)** | Yes, exactly at the line |
| At least 85% of named minor characters appear as a subject | **8 of 8 (100%)** | Yes |
| Quotes copied word for word (FR10 cross-check) | 25 of 25 found in the chapter | Yes |

Row 26 (Mr. Bennet · personality · sarcastic, caprice) repeats row 20, so it is counted once. Counting it as its own row gives 21 of 26 (81%), which also passes.

## Row by row

A match means the same subject and the same meaning, even with different wording. "App #" is the fact's position in `extracted-ch01.json`.

| Key row | Fact | App # | Match |
|---|---|---|---|
| 1 | Mrs. Bennet learns Netherfield is let | 1, 9 | Yes (recorded as Mrs. Long telling her, not as a knowledge fact) |
| 2 | Bingley takes Netherfield, possession before Michaelmas | 6, 7 | Yes |
| 3 | Netherfield Park is let | 1, 2 | Yes |
| 4 | Mrs. Bennet wife of Mr. Bennet | 13, 14 | Yes |
| 5 | Bingley is single | 5 | Yes |
| 6 | Bingley has a large fortune, £4–5k a year | 3 | Yes |
| 7 | Bingley is from the north of England | 4 | Yes |
| 8 | Bingley is a young man | — | **Missed** |
| 9 | Bingley came Monday and agreed with Mr. Morris | 6, 8 | Yes |
| 10 | Mrs. Long told Mrs. Bennet the news | 9 | Yes |
| 11 | Mr. Morris made the Netherfield agreement | 8 | Yes |
| 12 | Mrs. Bennet has five grown-up daughters | 15 | Yes |
| 13 | Lizzy daughter of Mr. Bennet | 20 | Yes |
| 14 | Lizzy is quicker than her sisters | 19 | Yes |
| 15 | Lizzy is Mr. Bennet's favourite | — | **Missed** |
| 16 | Jane is the most handsome | 22 | Yes (app says "handsome", without "most") |
| 17 | Lydia is good-humoured | 23 | Yes |
| 18 | Sir William Lucas husband of Lady Lucas | 18 | Yes |
| 19 | The Lucases are determined to visit Bingley | 16, 17 | Yes |
| 20 | Mr. Bennet: quick parts, sarcastic humour, reserve, caprice | 10 | Yes |
| 21 | Mrs. Bennet: mean understanding, little information, uncertain temper | 11 | Yes (the "fancies herself nervous" part is not recorded) |
| 22 | Mrs. Bennet's goal is getting her daughters married | 12 | Yes |
| 23 | The Bennets have been married 23 years | — | **Missed** |
| 24 | Mrs. Bennet was once a beauty | — | **Missed** |
| 25 | Mr. Bennet refuses to visit Bingley | — | **Missed** |
| 26 | Mr. Bennet: sarcastic, caprice | 10 | Duplicate of row 20 |

## Minor characters

All 8 appear as a subject: Mr. Bingley (as "Bingley"), Mrs. Long, Mr. Morris, Sir William Lucas, Lady Lucas, Lizzy, Jane, Lydia.

## What the misses have in common

- **Said in dialogue, not narration (rows 15, 24, 25).** Mr. Bennet's refusal, his favouring Lizzy, and Mrs. Bennet's past beauty all come from what characters say. The prompt's rules lean toward stated narration, so facts that are only spoken are the weak spot.
- **Small details folded into a bigger fact (rows 8, 23).** "Young man" and "three-and-twenty years" sit inside sentences the app did extract, but it kept the main point and dropped the detail.
- **Row 25 matters most.** In Chapter 2, Mr. Bennet reveals he visited Bingley after all. Without the refusal on record, the checker cannot flag that reversal as a change.

## Extras the app found that the key does not have

These are all accurate. They don't count for or against the score.

- Jane daughter of Mrs. Bennet (24), Lydia daughter of Mrs. Bennet (25), Lizzy daughter of Mrs. Bennet (21)
- Mr. Bennet husband of Mrs. Bennet (13), the mirror of row 4

No extracted fact was wrong or invented.

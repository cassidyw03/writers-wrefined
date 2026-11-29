# FR13 timeline check: Pride and Prejudice, Chapter 1

Checked 2026-11-28 against the same extraction used for FR5 (`../fr5/results/extracted-ch01.json`). The timeline was built with the app's own `buildTimeline`, which orders event facts by where their quotes appear in the chapter.

**Spec targets:** the timeline lists at least 85% of the chapter's events, and at least 85% of those are in the order they happen in the text.

| Target | Result | Pass? |
|---|---|---|
| Events listed | **6 of 8 (75%)** | **No** |
| Listed events in text order | **7 of 7 (100%)** | Yes |

## Answer key: the chapter's events, in text order

Drafted from the chapter text, to be reviewed by the author. Rows marked `?` are judgment calls.

| # | Event | On the timeline? | Notes |
|---|---|---|---|
| E1 | Netherfield Park is let | Yes (timeline 1) | |
| E2 | Mrs. Long visits and tells Mrs. Bennet | Yes (timeline 2) | |
| E3 | Bingley comes down on Monday to see Netherfield | Yes (timeline 3) | |
| E4 | Bingley agrees with Mr. Morris to take it | Yes (timeline 3, 4) | |
| E5 | Bingley will take possession before Michaelmas; servants arrive next week | Yes (timeline 5) | |
| E6 | Mrs. Bennet urges Mr. Bennet to visit Bingley | **No** | `?` a request in conversation, but it sets up Chapter 2 |
| E7 | Sir William and Lady Lucas are determined to visit Bingley | Yes (timeline 6, 7) | |
| E8 | Mr. Bennet refuses to visit Bingley | **No** | Also missed in FR5 (key row 25). Chapter 2 reverses it |

## The app's timeline

| # | Subject | Event | Matches |
|---|---|---|---|
| 1 | Netherfield Park | has been let to a new tenant | E1 |
| 2 | Mrs. Long | visited Mrs. Bennet and told her about Netherfield | E2 |
| 3 | Bingley | came to see Netherfield and agreed to take it | E3, E4 |
| 4 | Mr. Morris | agreed with Bingley regarding Netherfield | E4 (same sentence) |
| 5 | Bingley | to take possession of Netherfield before Michaelmas | E5 |
| 6 | Sir William Lucas | determined to visit Bingley | E7 |
| 7 | Lady Lucas | determined to visit Bingley | E7 (same sentence) |

Every entry is a real event, every quote was found, and the order matches the text exactly.

## Why the score depends on the key

- With all 8 events: 6 of 8 (75%), fails.
- If E6 is dropped as conversation rather than an event: 6 of 7 (86%), passes.
- If E6 and E8 are merged into one exchange ("Mrs. Bennet asks him to visit; he refuses"): 6 of 7 (86%), passes.

Dropping or merging E6 only to cross the line would be fitting the key to the result. E8 is a clear miss under any key.

## The pattern

Both misses are things characters *say*, not things the narrator reports. That matches the FR5 misses (rows 15, 24, 25). The extraction prompt treats spoken decisions and refusals as conversation, so the fix belongs in the prompt (count decisions, refusals and plans stated in dialogue as events), followed by a rerun of both FR5 and FR13 on this same chapter.

## Rerun with the v5 prompt (dialogue rules), 2026-11-28

The v5 prompt added dialogue rules. Extraction: `../fr5/results/extracted-ch01-v5.json` (26 facts, 42.6 s, all quotes found).

| Check | v4 (current) | v5 |
|---|---|---|
| FR13 events listed | 6 of 8 (75%) | 6 of 8 (75%) |
| FR13 order | 100% | 100% |
| FR5 labeled facts | 20 of 25 (80%) | 18 of 25 (72%) |
| FR5 minor characters | 8 of 8 | 8 of 8 |
| Wrong or invented facts | 0 | 3 |

What changed in v5:
- **Gained:** Lizzy as Mr. Bennet's favourite (FR5 row 15). Mr. Bennet's refusal was captured, but as an *attribute* ("refuses to visit unless his wife insists", where the "unless" part isn't in the text), so it still doesn't reach the timeline.
- **Lost:** five grown-up daughters (row 12), Sir William husband of Lady Lucas (row 18), Mrs. Bennet's life goal (row 22).
- **New errors:** Mr. Morris "owner of" Netherfield (the text never says this); Lizzy renamed "Elizabeth Bennet", a name that never appears in this chapter; Bingley's origin filed under "also known as".
- **New timeline noise:** two of Mr. Bennet's jokes became events ("jokingly offers his consent…", "sarcastically promises to visit twenty young men…").

**Conclusion:** v5 is worse than v4. Recommend keeping v4. Some of the difference is likely run-to-run variation, since the model does not answer the same way twice.

**Decision (2026-11-28):** v5 reverted. The app stays on the v4 prompt, and FR13 is reported as partly met: 100% of listed events in order, 75% of events listed (target 85%). The miss is an event stated in dialogue, which is a known limitation.

# FR5 answer key: Pride and Prejudice, Chapter 1

**What FR5 measures:** whether the app finds the facts a careful human reader would find.
**Targets:** at least 80% of the facts labeled here appear in the app's extraction, and at least 85% of the named minor characters appear as subjects.

**Label blind.** Do not open `results/extracted-ch01.json` until this file is finished. Seeing the app's answers first would bias the key.

The chapter is `ch01.md` in this folder (about 850 words, roughly 15 minutes to read and label).

---

## What counts as a fact

A fact is **something a later chapter could contradict.** Write each one as **subject · attribute · value**.

| Type | Count it | Skip it |
|---|---|---|
| **attribute** | Lasting traits: looks, age, personality, job, status, other names, where something is | Moods and passing states ("he was pale", "she was annoyed") |
| **relationship** | Lasting links between two named things: family, marriage, servant/master, landlord/tenant, owner, how far apart two places are | One-time interactions (those are events) |
| **event** | Something that changes the story or will likely come up again | Small actions: walking in, sitting down, eating, noticing things |
| **knowledge** | A character knows, learns or suspects something important (a secret, a death, an identity) | Ordinary info: someone's name, what a room looks like |

**Rules of thumb**
- Only write what the text actually says. Don't infer.
- Every **named** person, animal or place gets at least one fact, even from a single mention.
- Use names, not "her husband" or "his wife". Use the name the text uses, like **Mr. Bennet** or **Mrs. Bennet**.
- Skip furniture and scenery unless it seems likely to matter later.
- When unsure, include it and mark it `?` in the Notes column. We'll decide together when scoring.

**Example rows** (from the test manuscript, not this chapter, so the format is clear):

| # | Type | Subject | Attribute | Value | Notes |
|---|---|---|---|---|---|
| ex | attribute | Wren Ashby | eye color | grey | |
| ex | attribute | Wren Ashby | occupation | courier | |
| ex | attribute | Captain Orrin Vael | age | 60 | |

---

## Part 1: Facts

Add as many rows as you need. A short phrase in the Value column is enough; the wording doesn't have to match the app's.

| # | Type | Subject | Attribute | Value | Notes |
|---|---|---|---|---|---|
| 1 | knowledge | Mrs. Bennet | learns | Netherfield Park is let | `?` the rules call shared news "ordinary knowledge", so the app may skip this one |
| 2 | event | Mr. Bingley | event | takes Netherfield Park; takes possession before Michaelmas | fixed from your row: the end of next week is when his servants arrive |
| 3 | attribute | Netherfield Park | status | let at last, to Mr. Bingley | |
| 4 | relationship | Mrs. Bennet | wife of | Mr. Bennet | |
| 5 | attribute | Mr. Bingley | status | single | |
| 6 | attribute | Mr. Bingley | wealth | large fortune, four or five thousand a year | |
| 7 | attribute | Mr. Bingley | origin | from the north of England | |
| 8 | attribute | Mr. Bingley | age | young man | |
| 9 | event | Mr. Bingley | event | came Monday to see Netherfield and agreed with Mr. Morris | `?` might count as a minor action |
| 10 | event | Mrs. Long | event | told Mrs. Bennet that Netherfield is let | |
| 11 | attribute | Mr. Morris | role | made the Netherfield agreement with Bingley | the text never says his job (agent or owner) |
| 12 | attribute | Mrs. Bennet | children | five grown-up daughters | |
| 13 | relationship | Lizzy | daughter of | Mr. Bennet | |
| 14 | attribute | Lizzy | personality | quicker than her sisters | |
| 15 | relationship | Lizzy | favourite of | Mr. Bennet | "always giving _her_ the preference" |
| 16 | attribute | Jane | appearance | the most handsome of the daughters | |
| 17 | attribute | Lydia | personality | good-humoured | |
| 18 | relationship | Sir William Lucas | husband of | Lady Lucas | `?` implied by "Sir William and Lady Lucas", not stated outright |
| 19 | event | Sir William and Lady Lucas | event | determined to visit Mr. Bingley | they usually visit no newcomers |
| 20 | attribute | Mr. Bennet | personality | quick parts, sarcastic humour, reserve, caprice | |
| 21 | attribute | Mrs. Bennet | personality | mean understanding, little information, uncertain temper; fancies herself nervous | |
| 22 | attribute | Mrs. Bennet | goal | getting her daughters married; solace is visiting and news | |
| 23 | relationship | Mr. Bennet | married for | twenty-three years to Mrs. Bennet | "three-and-twenty years" |
| 24 | attribute | Mrs. Bennet | appearance | once a beauty | `?` she says she "had my share of beauty" |
| 25 | event | Mr. Bennet | event | refuses to visit Mr. Bingley | matters later: Chapter 2 reveals he went anyway |
| 26 | attribute | Mr. Bennet | personality | sarcastic, caprice | |

---

## Part 2: Named minor characters

List every named character **other than the two main ones in this chapter** (Mr. Bennet and Mrs. Bennet), including anyone only mentioned in passing.

| # | Name | Who or what they are |
|---|---|---|
| 1 | Mr. Bingley | young, single, rich new tenant of Netherfield Park |
| 2 | Mrs. Long | neighbour who brings Mrs. Bennet the news |
| 3 | Mr. Morris | the man Bingley made the Netherfield agreement with |
| 4 | Sir William Lucas | neighbour planning to visit Bingley |
| 5 | Lady Lucas | Sir William's wife, also visiting |
| 6 | Lizzy | Bennet daughter, Mr. Bennet's favourite |
| 7 | Jane | Bennet daughter, the most handsome |
| 8 | Lydia | Bennet daughter, the most good-humoured |

---

## Part 3: When you're done

Tell Claude "FR5 labels are done." Claude will then:
1. Match each of your rows to the app's extracted facts (a match means the same subject and the same meaning, even if worded differently).
2. Score both targets and list every miss and every extra the app found.
3. Go over the `?` rows and borderline matches with you before the numbers are final.
4. Write the scorecard to `results/SCORE-ch01.md`.

# Strategy for Good Article Keypoints

Keypoints are the decisions of an article: who it is for, what it claims and what proves it. If they are weak, good writing will not save the draft. Quality standard: [good-article.md](good-article.md).

## Steps

| # | Step | Output | Move on when |
| --- | --- | --- | --- |
| 1 | Pick a source note | One topic from the Obsidian vault (read only) | You have something to say about it |
| 2 | Name the reader | Who they are and the decision they face | It is narrower than "people interested in AI" |
| 3 | Write the point | One sentence that takes a position | Someone could disagree with it |
| 4 | Collect proof | A [claim table](#claim-table) | Every claim has a status |
| 5 | Add your own value | A test, experience, numbers or a case | A reader cannot get it from a generic AI answer |
| 6 | Order the points | 4 to 6 points: problem, explanation, limits, decision, next step | Headings alone tell the story |
| 7 | Gate | Score below | It passes |

**Do step 5 before drafting.** It is the step most likely to be skipped and the one that makes the article worth reading.

## Claim table

The source of truth is the original: the paper, official documentation, licence text or your own test. Your notes and AI summaries show where an idea came from, not that it is true.

| # | Claim | Source | Status |
| --- | --- | --- | --- |
| 1 | One checkable statement | Link to the original | Supported / Partly / Opinion / Unverified |

| Status | Meaning | In the article |
| --- | --- | --- |
| Supported | The source says it | State it, with the link |
| Partly | The source backs only some of it | Narrow the wording to what is backed |
| Opinion | Your own advice | Write it as your recommendation |
| Unverified | Not checked, or no source found | Check it or remove it |

How to check:

1. Split keypoints into single claims.
2. Open the source itself. A search snippet is not enough.
3. Compare the wording: numbers, scope, date and which models were tested.
4. Change the keypoint to match the source, not the other way round.
5. Note what you did not read, and the date checked.

## Score

Give 1 for each "yes".

1. Is the reader and their problem named?
2. Is the point one sentence with a position?
3. Does every keypoint support that point?
4. Is every factual claim sourced or marked unverified?
5. Is there at least one thing of your own?
6. Are limits or "when not to use it" included?
7. Can the reader do or decide something afterwards?

**Pass: 6 of 7, and questions 4 and 5 must be "yes".**

**Before publishing: no claim may be `Unverified`, whatever the score.** Check it or remove it from the article. Marking it is enough only while drafting.

## Template

```markdown
---
status: idea | keypoints | partly-verified | verified | draft | published
checked:
source:
---

# Title (what the reader gets)

**Reader:**
**Point:**
**My own value:**

## Keypoints
1. Problem:
2. Explanation:
3. Evidence or example:
4. Limits:
5. Decision or next step:

## Claim table
| # | Claim | Source | Status |
| --- | --- | --- | --- |
| 1 |  |  | Unverified |

## Score: _ / 7
```

## Rules

- One file per article: `keypoints-<topic>.md`.
- Never copy a note marked `belum-diverifikasi` as fact. Check the source first.
- Keep private material (credentials, client data, meeting notes) out of articles.
- After publishing, note what readers asked or disputed. Use it for the next topic.

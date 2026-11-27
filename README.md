# Transcript Diff

**Paste two quarters of earnings-call transcripts. Every change in management's wording, marked sentence by sentence.**

Put last quarter's call on the left, this quarter's on the right. Transcript Diff pairs the sentences up, marks what changed word by word, and sorts the rest into what disappeared and what is new. Deterministic alignment, no AI, no account, no server: the same input always gives the same output.

## What it shows you

- **Number lines that changed, first.** Sentences carrying figures sit in their own group at the top. The number rule is stated up front: years, fiscal years, quarter labels, SEC form numbers (10-K, 10-Q, 8-K) and chip model names (H100, B200, GB200) do not count as number signals. Revenue, megawatts and lead-time weeks do
- **Changed sentences, word by word.** Paired sentences are shown old over new, with the changed words marked, so a softened verb or a moved date is visible at a glance
- **Gone and New, grouped by speaker.** What a company said last quarter and stopped saying is one list; what it started saying is another. A topic that vanishes shows up here
- **Word frequency shifts.** The ten words that rose and fell most between the two calls, as a rough topic-drift signal only

Pairing is by sentence similarity. A sentence it cannot pair lands in Gone or New, so read those two groups as candidates to check, not verdicts.

## Also in the file

- Operator script and safe-harbor boilerplate are stripped by default, and everything stripped is listed in an expandable block, so you can check what was removed. A checkbox brings it back
- If a line moves to a different speaker between quarters (the CFO reads what the CEO said last time), a near-identical sentence still pairs up instead of splitting into one gone and one new, and the pair shows both names
- Speaker names are normalised across the two calls, so "Chen" in one transcript and "Daniel Chen" in the other land in the same pile
- Paste one transcript only and it returns the sentence list instead, grouped by speaker with Prepared / Q&A tags and a copy button per sentence
- A copyable plain-text summary of the whole comparison
- Works on English transcripts, and on Chinese-language ones too (the parser is bilingual)

## Use it

- **In the browser, nothing to install:** open the tool page at miaobuilds.com/transcript-diff/
- **As a file:** download `transcript-diff-en.html` from the v1.1 release and open it in any browser

One file, 24 KB. It runs entirely on your machine, makes no network calls, and uploads nothing. Your transcripts never leave your computer.

## The demo

The built-in demo is a fictional company, NorthPeak, Q2 against Q3, with four planted changes: a guidance number that moves, a whole topic (China revenue) that disappears, a promise that softens ("we expect it to expand" becomes "we are working to expand it"), and a new topic (a 400-megawatt power deal) that appears. The demo run reports 4 changed, 3 gone, 3 new, and 6 number-line changes. Load it and check the checker.

## Origin

Tool No.003 from [MiaoBuilds](https://miaobuilds.com). English edition of the KaiWuSuo transcript differ, built in public, one tool at a time.

## License

MIT for this free version.

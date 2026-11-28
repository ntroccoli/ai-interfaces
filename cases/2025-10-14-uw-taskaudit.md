---
title: GPT-4o agents working Android screens through TalkBack catch 48 of 78 errors that show only in use, with far fewer false alarms than a rule-based crawler
label: TaskAudit
date: 2025-10-14
org: University of Washington and Carnegie Mellon University
summary: Agents doing tasks through TalkBack found 48 of 78 author-labelled interaction errors at 0.676 precision; the Groundhog crawler found 20 at 0.142.
source_url: https://arxiv.org/abs/2510.12972
also: [https://arxiv.org/html/2510.12972v2, https://arxiv.org/html/2510.12972v1]
source_type: paper
author_relation: independent
evidence: shown-in-source
case_type: benchmark
ai_role: [check, simulate-user]
subject: 54 screens of 14 Android apps, operated through the TalkBack screen reader
sample: 54 screens of 14 apps; 475 interactions, 78 labelled errors; 292 tasks; component tests on 1,226 elements of 813 screens and 299 tasks on 36 screens; four tools compared
measures: [accessibility, issue-coverage, cost]
checked_against: [people]
cost: about USD 0.61 per screen at August 2025 GPT-4o prices (280 k tokens of input, 16 k tokens of output), 1,129 seconds per screen on average
tools: [modified TalkBack (screen reader proxy), Android emulator with AVD snapshots, adb, PaddleOCR, OmniParser icon detection model, Android Accessibility Scanner, ScreenAudit, Groundhog]
models: [GPT-4o (check/simulate-user)]
period: 2025..2025-10
outcome: completed
status: current
superseded_by:
---

# GPT-4o agents working Android screens through TalkBack catch 48 of 78 errors that show only in use, with far fewer false alarms than a rule-based crawler

TaskAudit, from the team behind [ScreenAudit](2025-04-02-uw-screenaudit.md), looks for what the
authors call functiona11ity errors: barriers that appear only when a control is used through a
screen reader, such as a button TalkBack cannot reach, a field that ignores a double tap or a menu
that opens without a sound ([background](https://arxiv.org/html/2510.12972v2#S2)). GPT-4o turns a
screenshot into one task per control, agents carry each task out by swiping and tapping through a
modified TalkBack without seeing the screen, and a two-stage model check reads the trace for errors
([system](https://arxiv.org/html/2510.12972v2#S4)). On 54 screens of 14 apps, which three authors
labelled by hand, it found 48 of 78 errors, at 0.676 score in precision; the Groundhog crawler found 20 errors
at 0.142 score, while Scanner found 4 errors, ScreenAudit 10 errors
([Table 2](https://arxiv.org/html/2510.12972v2#S5.T2),
[results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3)).

## Source

A paper by six authors (Mingyuan Zhong first, then Xia Chen, Davin Win Kyi, Li Chen, James Fogarty,
then Jacob O. Wobbrock; four at the University of Washington, Xia Chen and Li Chen at Carnegie
Mellon), posted to arXiv on 2025-10-14 and revised on 2026-02-04
([paper](https://arxiv.org/abs/2510.12972)). This case was written from the second version's HTML,
read on 2026-11-28, whose title block names CHI 2026 and an ACM DOI; the first version carries a
blank conference template and names no venue ([v2](https://arxiv.org/html/2510.12972v2),
[v1](https://arxiv.org/html/2510.12972v1)). The evaluation's numbers match across the two
versions; the second adds the funding, the pricing date, how detections were counted, the
reason for adding tab screens, the annotators' calibration and their use of no tool but TalkBack, a
paragraph on Groundhog's higher recall on locatability, the share of misses due to the generator,
more on hybrid use and other assistive technologies, and new sections on cost and on CI. The first describes its ScreenAudit baseline as replicated; the second drops the word. Licence:
CC BY 4.0. The authors built the tool and sell nothing; the second version thanks a Google Research
Award and an Amazon (AWS) research award; Google makes Accessibility Scanner and TalkBack
([acknowledgements](https://arxiv.org/html/2510.12972v2#S8)). The paper shows its counts in tables and
in a chart's alt text and gives the Decision, Reflection and Analyzer prompts (not the generator's),
but links no code, dataset or traces. ScreenAudit, one
baseline, and the dataset's first 14 screens come from the authors' own earlier work.

## What was made or studied

A checker for accessibility errors that a static scan cannot see because they live in behaviour.
The authors sort them into five kinds: locatability (a control the screen reader cannot focus),
actionability (focusable but not activated), label (name and function do not match), feedback
(an action gives no or useless spoken feedback) and navigation (focus order or clutter that blocks
moving through the screen) ([background](https://arxiv.org/html/2510.12972v2#S2)). TaskAudit has a
Task Generator (OCR and an icon detector find candidate controls on a screenshot; GPT-4o names and
sorts them and writes one task with a success test per interactive control), a Task Executor (a
Decision agent and a Reflection agent sharing memory, acting through the screen reader only) and an
Accessibility Analyzer ([generator](https://arxiv.org/html/2510.12972v2#S4.SS1),
[executor](https://arxiv.org/html/2510.12972v2#S4.SS2),
[analyzer](https://arxiv.org/html/2510.12972v2#S4.SS3)). Three experiments test the generator on
crowd-labelled screenshots, the executor on screens with no known errors, and the whole pipeline on
the error dataset ([evaluation](https://arxiv.org/html/2510.12972v2#S5)).

## Who did what

- **AI:** GPT-4o, its version not given, captioned and sorted controls, wrote the task
  specifications, ran the Decision and Reflection agents, and in the Analyzer judged each step
  against heuristics (a keyboard after tapping a field, new announcements after opening a menu)
  before a second prompt asked whether a failure came from the app or from the agent
  ([system](https://arxiv.org/html/2510.12972v2#S4),
  [analyzer](https://arxiv.org/html/2510.12972v2#S4.SS3)).
- **Rule-based tools:** PaddleOCR and the OmniParser icon detector for candidate controls; the
  authors' modified TalkBack from ScreenAudit as the proxy (swipes, double tap, back, typing), with
  up to three rounds of 20 swipe steps to find a target and string matching to return to an element; an
  Android emulator whose snapshot is restored before each task
  ([proxy](https://arxiv.org/html/2510.12972v2#S4.SS2.SSS1),
  [exploration](https://arxiv.org/html/2510.12972v2#S4.SS2.SSS3)). Baselines: Accessibility Scanner,
  ScreenAudit (a model checker of TalkBack transcripts; GPT-4o per its own paper) and Groundhog, a
  crawler that compares touch and screen reader activation
  ([method](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS1),
  [related work](https://arxiv.org/html/2510.12972v2#S3.SS3.SSS3)).
- **People:** three authors each worked every control of the 54 screens by touch and with TalkBack,
  following WCAG-EM after first aligning their method on an extra app; an interaction entered the dataset
  when at least two of them noted it ([dataset](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS2)).
  Three authors then checked every tool's report against that dataset
  ([method](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS1)). Two authors cleaned and compared
  captions in the generator test, and the authors picked 36 screens that seemed free of such errors
  for the executor test ([task identification](https://arxiv.org/html/2510.12972v2#S5.SS1.SSS1),
  [execution](https://arxiv.org/html/2510.12972v2#S5.SS2.SSS1)). The paper names no outside annotator or
  screen reader user; its qualitative analysis was cross-checked against ScreenAudit's expert
  labels ([qualitative](https://arxiv.org/html/2510.12972v2#S6)).

## How it was checked

The main test scores each tool against the 78 errors the authors labelled in 475 interactions: a
report counts when it matches a labelled error, recall is out of all 78 errors, and precision and
recall count only app-level errors, so traces the Analyzer itself blamed on the agent or the setup are
not detections ([dataset](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS2)). Precision was not computed
for Accessibility Scanner or ScreenAudit, which report many issues outside this dataset, and
Groundhog's false positive rate was not computed because it does not list what it cleared
([Table 2](https://arxiv.org/html/2510.12972v2#S5.T2),
[results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3)). Every false positive of both tools, and
every TaskAudit miss, was traced to a cause; Groundhog's misses are given as totals only ([Table 3](https://arxiv.org/html/2510.12972v2#S5.T3)).
The generator was scored against crowd labels of tappable elements and captions from public datasets
(a box counts when over 80% of it overlaps), and the executor by the share of 299 single-control
tasks done ([task identification](https://arxiv.org/html/2510.12972v2#S5.SS1),
[execution](https://arxiv.org/html/2510.12972v2#S5.SS2)).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 54 screens, 14 apps | the error dataset: ScreenAudit's 14 screens plus one screen per navigation tab of each app | reported | [dataset](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS2) |
| 475 interactions, 78 errors | interactions the authors examined and those with an error: locatability 25 errors, actionability 12 errors, label 9 errors, feedback 11 errors, navigation 21 errors | measured | [dataset](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS2) |
| 292 tasks | tasks TaskAudit generated and ran on the 54 screens | measured | [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3) |
| 0.676, 0.615, 0.644 score | TaskAudit precision, recall, F1 (the text gives precision as 66.2%) | measured | [Table 2](https://arxiv.org/html/2510.12972v2#S5.T2) |
| 0.142, 0.256, 0.183 score | Groundhog precision, recall, F1 | measured | [Table 2](https://arxiv.org/html/2510.12972v2#S5.T2) |
| 0.052 and 0.130 score | recall of Accessibility Scanner, which found 4 errors, then of ScreenAudit, with 10 errors; no precision | measured | [Table 2](https://arxiv.org/html/2510.12972v2#S5.T2) |
| 23 false alarms, 118 false alarms | wrong reports by TaskAudit, then by Groundhog | measured | [Table 3](https://arxiv.org/html/2510.12972v2#S5.T3) |
| 9.8% | TaskAudit false positive rate; it matches 23 false alarms against 212 tasks rightly passed (our reading, no formula given) | reported | [Table 3](https://arxiv.org/html/2510.12972v2#S5.T3) |
| 21, 6 and 3 errors | TaskAudit misses: no task generated, Analyzer missed it, agent took an accessible way round | measured | [Table 3](https://arxiv.org/html/2510.12972v2#S5.T3) |
| 12 false alarms, 4 false alarms | TaskAudit false alarms from misread screenshots (two from OCR), then from non-clickable content such as ads | measured | [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3) |
| 46 of 63 reports, 72 of 75 reports | Groundhog's locatability, then actionability reports that were false | measured | [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3) |
| 7 and 2 errors | locatability and actionability errors Groundhog found and TaskAudit missed | measured | [breakdown](https://arxiv.org/html/2510.12972v2#S6) |
| 12 of 21 errors | navigation errors neither tool found | measured | [Figure 8](https://arxiv.org/html/2510.12972v2#S6.F8) |
| 1,129 and 766 seconds | mean analysis time per screen, TaskAudit and Groundhog (SD 904 s and 872 s) | measured | [cost](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3) |
| 0.61 USD | GPT-4o cost per screen at August 2025 prices, from 280 k tokens of input and 16 k tokens of output | reported | [cost](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3) |
| 911 of 1,226 elements | crowd-labelled tappable elements the generator found (74.3%); 851 elements with a matching caption (69.4%) | measured | [task identification](https://arxiv.org/html/2510.12972v2#S5.SS1.SSS3) |
| 287 of 299 tasks | single-control tasks done on 36 screens without known errors (96.0%) | measured | [execution](https://arxiv.org/html/2510.12972v2#S5.SS2.SSS2) |

## What worked

- The agents found errors of all five kinds, including the three kinds Groundhog does not cover,
  which Scanner and ScreenAudit rarely touched: label 7 of 9 errors, feedback 7 of 11 errors,
  navigation 9 of 21 errors ([Figure 8](https://arxiv.org/html/2510.12972v2#S6.F8),
  [Table 4](https://arxiv.org/html/2510.12972v2#S6.T4)).
- Far fewer false alarms than the rule-based crawler on the same screens: 23 alarms against 118 alarms; Groundhog
  flagged hidden elements under overlays, containers meant not to be focusable, and screens that
  differed because of ads or banners ([Table 3](https://arxiv.org/html/2510.12972v2#S5.T3),
  [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3)).
- Acting only through the screen reader, with no screenshots, the executor completed 96.0% of
  single-control tasks on screens without known errors; 7 failures of its 12 came from task descriptions missing a
  detail, such as a search with no query ([execution](https://arxiv.org/html/2510.12972v2#S5.SS2.SSS2)).
- By design, each failed step gets a second prompt that weighs agent mistakes and app state
  changes before it is flagged as an accessibility error; the paper does not count how many it set aside ([analyzer](https://arxiv.org/html/2510.12972v2#S4.SS3)).
- Concrete finds the authors show: a swap button TalkBack could not reach, a field that ignored a
  double tap, a search tab labelled "explore", a menu that opened silently, a screen cluttered with
  focusable airplane icons, and a focus trap ([examples](https://arxiv.org/html/2510.12972v2#S6)).

## What went wrong

- It missed 30 of the 78 errors, 21 of those errors because the generator never wrote a task for the
  control; the authors call task quality a crucial model-dependent limit and suggest running the
  generator several times ([Table 3](https://arxiv.org/html/2510.12972v2#S5.T3),
  [limitations](https://arxiv.org/html/2510.12972v2#S7.SS2)).
- Of its 23 false alarms, 16 alarms came from the generator (12 misread screenshots, two of them OCR
  errors, and 4 non-clickable items such as ads taken for controls; Figure 7 also shows a voice-search
  task the agent cannot do) and 7 alarms from execution: wrong navigation, verbose transcripts, an unreliable proxy
  ([results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3),
  [Figure 7](https://arxiv.org/html/2510.12972v2#S5.F7)).
- Navigation errors were the weakest kind: 12 of 21 errors missed, 6 errors for lack of a task,
  3 errors missed by the Analyzer and 3 errors because the agent found an accessible way round ([breakdown](https://arxiv.org/html/2510.12972v2#S6)).
- The rule-based crawler still found 7 errors of locatability and 2 errors of actionability that the
  agents missed, and
  had higher recall than TaskAudit on locatability; the authors propose combining the two
  ([breakdown](https://arxiv.org/html/2510.12972v2#S6),
  [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3),
  [complementing](https://arxiv.org/html/2510.12972v2#S7.SS1.SSS1)).
- Slow and paid per call: about 19 minutes and USD 0.61 of GPT-4o per screen, against about 13
  minutes for Groundhog; the authors list cost as a limit ([cost](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3),
  [limitations](https://arxiv.org/html/2510.12972v2#S7.SS2)).
- The generator found 74.3% of crowd-labelled tappable elements, 69.4% once its captions had to
  match, and only 69.5% of buttons; its precision was not measured ([task identification](https://arxiv.org/html/2510.12972v2#S5.SS1.SSS3)).
- Execution troubles the authors name: inconsistent interface behaviour, limits of string matching,
  overly long transcripts and an unreliable proxy led to false alarms or missed errors; on the
  error-free screens 5 tasks failed because content refreshed between generation and execution,
  which the system reduces but cannot remove ([limitations](https://arxiv.org/html/2510.12972v2#S7.SS2),
  [execution](https://arxiv.org/html/2510.12972v2#S5.SS2.SSS2)).
- Limits the authors state: no touch exploration, no detection of redundant controls, a Reflection
  agent that judges progress from the next transcript only and misses visual cues, and no comparison
  of other models or agent designs ([limitations](https://arxiv.org/html/2510.12972v2#S7.SS2)).
- The authors' own yardstick and baselines (our reading): the three annotators are authors, three
  authors (the paper does not say whether the same three) scored every tool against those labels,
  and the paper names no outside annotator; the dataset grows from ScreenAudit's 14 screens; ScreenAudit, the authors' own
  tool, is run outside what it was built for and gets no precision; no tool but Groundhog gets a
  precision to set against TaskAudit's ([method](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS1),
  [Table 2](https://arxiv.org/html/2510.12972v2#S5.T2)).
- Reporting slips (our reading): the text gives TaskAudit's precision as 66.2%, but 48 of 71 reports
  make 0.676 score, the table's value; Groundhog's 20 of 138 reports make 0.145 score, not 0.142 score;
  4 errors and 10 errors out of 78 errors make 0.051 score and 0.128 score, not 0.052 score and 0.130
  score; Figure 8's alt text accounts for 11 of the 12 actionability errors and adds up to 47 errors
  found by TaskAudit, not 48 errors ([Table 2](https://arxiv.org/html/2510.12972v2#S5.T2),
  [results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3),
  [Figure 8](https://arxiv.org/html/2510.12972v2#S6.F8)).
- **Not reported:** the GPT-4o version and settings; whether the pipeline ran more than once, and how
  far runs differ; agreement among the three annotators and among the three scorers; how many traces
  were set aside as the agent's or the setup's fault, and so how the 80 tasks not passed map to the 71
  reports; the per-token prices behind the cost per screen;
  per-app results; how the interactions were chosen; whether code, prompts in full, dataset or
  traces are released ([cost](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3)).

## Practices to copy

- [stated] Let the agent act only on what the screen reader announces, with no screenshot; the authors also propose screenshots for the Reflection agent. ([Executor](https://arxiv.org/html/2510.12972v2#S4.SS2))
- [stated] Before a failed step becomes an error, have a second check decide whether the app or the agent caused it. ([Analyzer](https://arxiv.org/html/2510.12972v2#S4.SS3))
- [stated] Restore the same emulator snapshot before each task so every task starts from one state. ([Exploration](https://arxiv.org/html/2510.12972v2#S4.SS2.SSS3))
- [stated] Consider pairing the agent with a mechanical crawler for focus and activation errors (proposed, not tested); the crawler caught some the agents missed. ([Complementing](https://arxiv.org/html/2510.12972v2#S7.SS1.SSS1))
- [ours] Count the controls the task generator never covered: most misses came from tasks never written, not from tasks run badly. ([Results](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3))
- [ours] When a baseline is your own earlier tool, run outside its purpose, say so and report what it can be scored on. ([Table 2](https://arxiv.org/html/2510.12972v2#S5.T2))
- [ours] Have people outside the team label and score at least part of the errors when the authors built the tool under test. ([Method](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS1))

## Context

- Model era: GPT-4o, version not given, priced at August 2025 rates; first posted October 2025, so
  `period: 2025..2025-10` (the paper does not date its runs)
  ([cost](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS3)).
- Same first author and team as [ScreenAudit](2025-04-02-uw-screenaudit.md#what-went-wrong), which
  reads TalkBack transcripts without acting on them; this paper reuses its TalkBack fork, its 14 apps
  and its expert labels for a cross-check ([proxy](https://arxiv.org/html/2510.12972v2#S4.SS2.SSS1),
  [dataset](https://arxiv.org/html/2510.12972v2#S5.SS3.SSS2),
  [qualitative](https://arxiv.org/html/2510.12972v2#S6)). ScreenAudit's own expert study found it weak
  on functionality errors, in line with its 10 of 78 errors here (our reading).
- No author in common with the [UW heuristic review](2025-07-03-uw-synthetic-heuristic-evaluation.md#source)
  or the [UW walkthrough](2025-12-03-uw-synthetic-cognitive-walkthrough.md#source), whose first author is
  Ruican Zhong; those agents walk or review screens as usability evaluators, these act as a screen
  reader user to find accessibility errors.
- The authors suggest running TaskAudit in CI on high-impact flows beside existing checks, and
  adapting it to voice or switch access; neither was tried ([integration](https://arxiv.org/html/2510.12972v2#S7.SS1.SSS4),
  [modalities](https://arxiv.org/html/2510.12972v2#S7.SS1.SSS3)).

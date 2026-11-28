---
title: GPT-4o reading TalkBack's spoken output finds about twice the expert-found screen reader errors of Google's checker, and flags more clean elements
label: ScreenAudit
date: 2025-04-02
org: University of Washington and Carnegie Mellon University
summary: GPT-4o reading TalkBack output found 62% of 163 expert-found errors on 14 Android screens over five prompts (Scanner 31%, axe 17%), with more false alarms.
source_url: https://arxiv.org/abs/2504.02110
also: [https://arxiv.org/html/2504.02110v1]
source_type: paper
author_relation: independent
evidence: shown-in-source
case_type: study
ai_role: [check]
subject: one screen from each of 14 popular Android apps, as the TalkBack screen reader announces it
sample: 14 screens with 306 elements; 6 experts; 163 expert-found errors; 5 prompts, 4 repeat runs of one, 5 models
measures: [accessibility, issue-coverage, run-stability]
checked_against: [people]
cost: unstated
tools: [modified TalkBack (fork of the open-source screen reader), Android Accessibility Scanner, axe for Android (Deque), Android view hierarchy and screenshots, Report Viewer web page]
models: [GPT-4o (2024-08-06) (check), OpenAI o1 (2024-09-12) (check), Claude 3.5 Sonnet (2024-10-22) (check), Gemini 1.5 Pro-002 (check), Llama 3.1 405B Instruct (check)]
period: 2024..2025-04
outcome: completed
status: current
superseded_by:
---

# GPT-4o reading TalkBack's spoken output finds about twice the expert-found screen reader errors of Google's checker, and flags more clean elements

Researchers at the University of Washington and Carnegie Mellon built ScreenAudit, which drives
Android's TalkBack screen reader through one app screen, records what it would say for each element,
and asks GPT-4o to name the screen reader errors in that transcript
([system](https://arxiv.org/html/2504.02110v1#S4)). Six accessibility experts, one of them blind,
audited 14 screens by hand; the authors turned their notes into 163 errors over 306 elements
([dataset](https://arxiv.org/html/2504.02110v1#S5.SS5)). Averaged over five prompts, the model found
62.2% of those errors against 31.3% for Google's Accessibility Scanner and 17.1% for axe, at a
precision of 71.3% against 72.9% and 81.2%
([Table 4](https://arxiv.org/html/2504.02110v1#S6.T4)). On the 143 elements the experts found
clean, the best prompt left 67.1% unflagged; Scanner managed 86.7% and axe 94.9%
([Table 6](https://arxiv.org/html/2504.02110v1#S6.T6)).

## Source

A CHI 2025 paper by five authors (Mingyuan Zhong first, then Ruolin Chen and Xia Chen, then James Fogarty,
then Jacob O. Wobbrock; four at the University of Washington, Xia Chen at Carnegie Mellon), posted to
arXiv on 2025-04-02; only that first version exists, and this case was written from its HTML form,
read on 2026-11-28 ([paper](https://arxiv.org/abs/2504.02110)). The title block gives the CHI '25
venue and its ACM DOI. Licence: CC BY 4.0. The authors built the tool they test and offer no product (our reading);
the work was funded in part by Google, which makes the Accessibility Scanner baseline, TalkBack and
one of the models compared, and by the university's CREATE centre
([acknowledgements](https://arxiv.org/html/2504.02110v1#S9)). The paper gives error counts by category in
one table and scores by tool, prompt, category and model in four more, and gives the final prompt, but links no code, no
dataset and no model outputs. Three figures are images; one of them (correct and wrong calls per
category) shows counts that can be derived from Tables 3 and 6.

## What was made or studied

Whether a language model can catch the screen reader errors that rule checkers miss on Android.
A formative step came first: 36 undergraduate submissions, from an Android course assignment, on
checking their own apps with Accessibility Scanner and TalkBack, which, with prior work, gave five design
implications, of which the tool takes up three: wider coverage, the screen reader's own output in the
tool, and an explanation with a fix for each error ([formative](https://arxiv.org/html/2504.02110v1#S3),
[Appendix B](https://arxiv.org/html/2504.02110v1#A2.SS1)). ScreenAudit then has a Recorder (TalkBack
moved focus element by element, stopping after 40 elements or at the end of the first screen, with
screenshots and the view hierarchy), an Auditor (the model call) and a viewer for reports, which
marks each finding on the screenshot ([recorder](https://arxiv.org/html/2504.02110v1#S4.SS1),
[viewer](https://arxiv.org/html/2504.02110v1#S4.SS3)). The 14 apps were drawn at random from 312 apps
of an earlier study, over nine categories; one app that a screen reader could not operate at all
was dropped ([apps](https://arxiv.org/html/2504.02110v1#S5.SS1)). Five prompts were compared: a
plain one, one adding general guidance the authors wrote, one adding an instruction to read each
element against its neighbours, both together (General_Contextual), and a WCAG-based list with the
neighbour instruction ([prompts](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS2)).

## Who did what

- **AI:** GPT-4o, dated 2024-08-06, read each transcript and returned, per element, the issue, an
  explanation and a suggested fix ([method](https://arxiv.org/html/2504.02110v1#S6.SS1),
  [Appendix C](https://arxiv.org/html/2504.02110v1#A3)). Four other models were run with two of the
  prompts on the same data: o1 from OpenAI, Claude 3.5 Sonnet from Anthropic, Gemini 1.5 Pro-002 from
  Google and `Llama 3.1 405B Instruct` from Meta ([models](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS5)).
- **Rule-based tools:** the authors' fork of TalkBack, which skips speech and steps to the next
  element in about 0.15 seconds each, typically 1.5 to 6.0 seconds per screen
  ([traversal](https://arxiv.org/html/2504.02110v1#S4.SS1.SSS1)); the Android accessibility events
  that trigger new snapshots; Google's Accessibility Scanner and Deque's axe as the baselines (axe
  failed on one screen, which was left out of its scores)
  ([tools](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS1)); mixed logistic regression for the
  tests.
- **People:** six experts (E1 to E6) with 2.5 to 25 years of work on access technology for blind and
  low vision people; each audited 1 to 4 screens, five of them with TalkBack, could see Scanner's report while
  doing so, and only afterwards saw ScreenAudit's report and noted what it missed or got wrong; each
  was paid with a gift card worth 50 USD ([experts](https://arxiv.org/html/2504.02110v1#S5.SS2),
  [procedure](https://arxiv.org/html/2504.02110v1#S5.SS3)). The blind expert, E6, took part remotely
  and was read the transcripts and the report. Two researchers merged the experts' notes per element
  into the error list, and two researchers marked each tool output as consistent with it or not
  ([dataset](https://arxiv.org/html/2504.02110v1#S5.SS5),
  [method](https://arxiv.org/html/2504.02110v1#S6.SS1)). The authors wrote the prompts and the
  general guidance.

## How it was checked

The reference is the expert audit: every element of the 14 screens got a final label, one or more
of five error categories or no error, built by two researchers from the experts' notes and
recorded explanations and checked against WCAG 2.1 and MagentaA11y, with disagreements discussed
([dataset](https://arxiv.org/html/2504.02110v1#S5.SS5)). Each tool's output per element was marked
correct only when it named the labelled issue with a right explanation; the two researchers, authors of
the tool they were scoring, worked alone, then talked until they agreed
([method](https://arxiv.org/html/2504.02110v1#S6.SS1)). Precision, recall and F1 were reported per
tool, and correctness was compared across tools, prompts and runs with mixed logistic regression
and Holm-corrected pairwise tests ([tools](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS1)).
Run-to-run stability came from four more runs of General_Contextual
([consistency](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS3)). The experts' views were coded by
thematic analysis ([feedback](https://arxiv.org/html/2504.02110v1#S5.SS7)).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 14 screens, 306 elements | screens audited (one per app) and the elements on them | reported | [analysis](https://arxiv.org/html/2504.02110v1#S5.SS4) |
| 6 experts | accessibility experts, among them one blind person who uses a screen reader; 15.9 years of experience on average | reported | [experts](https://arxiv.org/html/2504.02110v1#S5.SS2) |
| 1 to 4 screens, 2.3 screens on average | screens each expert audited | reported | [analysis](https://arxiv.org/html/2504.02110v1#S5.SS4) |
| 163 errors | errors in the reference list: missing label 39 errors, label quality 42 errors, structure and grouping 54 errors, heading 16 errors, functionality 12 errors; 143 elements had none | measured | [Table 3](https://arxiv.org/html/2504.02110v1#S5.T3) |
| .622, .713, .664 score | ScreenAudit recall, precision, F1, each averaged over the five prompts | measured | [Table 4](https://arxiv.org/html/2504.02110v1#S6.T4) |
| .313, .729, .438 score | the same for Accessibility Scanner | measured | [Table 4](https://arxiv.org/html/2504.02110v1#S6.T4) |
| .171, .812, .283 score | the same for axe, on 13 screens | measured | [Table 4](https://arxiv.org/html/2504.02110v1#S6.T4) |
| .577 to .699 score | recall of the five prompts; General_Contextual highest at .699, plain prompt lowest | measured | [Table 5](https://arxiv.org/html/2504.02110v1#S6.T5) |
| .669 and .704 score | F1 of the plain prompt and of General_Contextual; the WCAG-based prompt scored .642 | measured | [Table 5](https://arxiv.org/html/2504.02110v1#S6.T5) |
| .723 and .692 score | mean precision and recall of five General_Contextual runs (SD .038 and .023); no detectable difference between runs, p = .52 | measured | [consistency](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS3) |
| 69.2% | the coverage the abstract and discussion quote, set against Scanner's single-run 31.3%; it matches the five-run General_Contextual recall (our reading; the paper does not name its basis) | reported | [paper](https://arxiv.org/abs/2504.02110) |
| 67.1%, 86.7%, 94.9% | error-free elements left unflagged by General_Contextual, Scanner, axe | measured | [Table 6](https://arxiv.org/html/2504.02110v1#S6.T6) |
| 40.5% and 33.3% | label quality and functionality errors General_Contextual found (Scanner 26.2% and 16.7%) | measured | [Table 6](https://arxiv.org/html/2504.02110v1#S6.T6) |
| .337 score | recall of Claude 3.5 Sonnet with either prompt (GPT-4o .577 and .692) | measured | [Table 7](https://arxiv.org/html/2504.02110v1#S6.T7) |
| .380 and .429 score | recall of `Llama 3.1 405B Instruct` with and without the general and neighbour instructions | measured | [Table 7](https://arxiv.org/html/2504.02110v1#S6.T7) |
| 4 issues or more | issues ScreenAudit raised that experts had missed and then confirmed | reported | [introduction](https://arxiv.org/html/2504.02110v1#S1) |
| 36 submissions | student reflections analysed in the formative step, of 41 submissions collected | reported | [Appendix B](https://arxiv.org/html/2504.02110v1#A2.SS1) |
| 0.15 seconds | capture time per element with the TalkBack fork (about 3 seconds with speech) | measured | [traversal](https://arxiv.org/html/2504.02110v1#S4.SS1.SSS1) |

## What worked

- Reading the screen reader's actual output, General_Contextual caught errors in every category more often
  than both rule checkers: on structure and grouping 83.3% with General_Contextual against 20.4% for
  Scanner and 4.0% for axe, on headings 68.8% against 0% for both
  ([Table 6](https://arxiv.org/html/2504.02110v1#S6.T6)). Overall, with the five prompts pooled,
  correctness differed significantly between the tools ([tools](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS1)).
- General guidance plus the neighbour instruction gave the best recall and F1; it and the
  neighbour-only prompt differed significantly from the plain prompt, yet the authors write that
  either addition alone appears not to improve on it (our reading: the test and the text disagree on
  the neighbour-only prompt)
  ([prompts](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS2)).
- Across five runs of the same prompt, correctness did not differ detectably
  ([consistency](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS3)).
- The model used context across elements: it tied a delivery time to its label, flagged a price
  read with no context, a stray "2 Period" in a label that one expert first missed, and a
  repeated action hint another expert had tuned out
  ([observation](https://arxiv.org/html/2504.02110v1#S4.SS2.SSS1),
  [examples](https://arxiv.org/html/2504.02110v1#S5.SS7.SSS3)).
- Experts called the reports consistent, easy to read and useful for developers new to
  accessibility ([feedback](https://arxiv.org/html/2504.02110v1#S5.SS7)).
- Two other models gained from the richer prompt: o1's F1 rose by .086 and Gemini 1.5 Pro's by .058
  ([Table 7](https://arxiv.org/html/2504.02110v1#S6.T7)).

## What went wrong

- More false alarms than the checkers: on error-free elements General_Contextual raised an error on
  about a third (67.1% left unflagged against 86.7% and 94.9%), and the plain prompt on 16.8%; the
  authors suggest feeding rule checker results to the model to lower this
  ([Table 6](https://arxiv.org/html/2504.02110v1#S6.T6),
  [by category](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS4)).
- Weak where meaning or use matters: label quality 35.7% to 50.0% and functionality 16.7% to
  33.3% across the prompts, which the authors think is likely because the tool does not explore
  what elements do and many such errors depend on context
  ([by category](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS4)). It cannot test function at all: a switch
  button that TalkBack could not focus was never seen
  ([limitations](https://arxiv.org/html/2504.02110v1#S5.SS7.SSS4)).
- Context was the main limit the experts named: the tool read the surroundings of elements poorly,
  as they said all current tools do, and the authors call context an unsolved problem for all
  checkers; one grouping and order problem with check-in and check-out dates was missed that way, and
  a heading was reported as a grouping problem without the missing heading (E3 judged the output
  incorrect) ([limitations](https://arxiv.org/html/2504.02110v1#S5.SS7.SSS4),
  [context](https://arxiv.org/html/2504.02110v1#S8.SS2)).
- Without TalkBack knowledge the model raised false positives in early tests: it wanted the state
  word moved from the start of TalkBack's standard announcement, and called plain text unclear
  against what WCAG 4.1.2 asks ([observation](https://arxiv.org/html/2504.02110v1#S4.SS2.SSS1)).
- The WCAG-based prompt did no better than the plain one; the authors suggest the guidelines are too
  abstract for the model ([prompts](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS2)).
- The prompt work carried over to only two of four other models: tuned on GPT-4o, it left Claude 3.5
  Sonnet at recall .337 and
  lowered all three Llama 3.1 scores; the authors name steerability and their GPT-4o-focused process
  as possible reasons ([models](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS5)).
- Coverage limits the authors state: only elements the screen reader can focus are seen (so the one
  sampled app a screen reader could not operate was left out of the study), the traversal stops at
  40 elements or the first screen, only linear swiping is simulated (no touch exploration), one
  screen per app, and no code-level fixes ([limitations](https://arxiv.org/html/2504.02110v1#S8),
  [apps](https://arxiv.org/html/2504.02110v1#S5.SS1)).
- Headline mixing (our reading): the abstract's 69.2% coverage is the five-run mean of the best
  prompt, set against Scanner's single run, while the five-prompt average in Table 4 is 62.2%; the
  introduction pairs that 69.2% recall with 71.3% precision, the five-prompt mean, where the five
  best-prompt runs average 72.3% ([paper](https://arxiv.org/abs/2504.02110),
  [Table 4](https://arxiv.org/html/2504.02110v1#S6.T4),
  [consistency](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS3)).
- The best prompt bought recall with precision: .797 with the plain prompt, .708 with
  General_Contextual in its single run ([Table 5](https://arxiv.org/html/2504.02110v1#S6.T5)).
- Overclaims (our reading): the paper says the tool beats rule checkers in every category, but two
  prompts only tie Scanner on functionality errors at 16.7%; and the introduction reports a strong
  correlation with the experts without giving a statistic
  ([by category](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS4),
  [introduction](https://arxiv.org/html/2504.02110v1#S1)).
- No held-out data (our reading): the prompts were shaped by informal tests, then chosen and scored
  on the same 306 elements; Table 7's GPT-4o row with the best prompt repeats the five-run means
  ([prompt structure](https://arxiv.org/html/2504.02110v1#S4.SS2.SSS2),
  [Table 7](https://arxiv.org/html/2504.02110v1#S6.T7)).
- Thin, tool-aware reference (our reading): with 2.3 screens per expert, most of the 14 screens
  seem to have had a single expert; the experts could see Scanner's report while auditing, and saw
  ScreenAudit's report before the list was built, which may tilt the list toward what the tools
  raise; the paper leaves open whether the issues experts confirmed after seeing ScreenAudit's
  report joined the 163 errors; and the researchers who scored the tools built ScreenAudit
  ([analysis](https://arxiv.org/html/2504.02110v1#S5.SS4),
  [procedure](https://arxiv.org/html/2504.02110v1#S5.SS3)).
- **Not reported:** the API cost and time per screen for the model call; temperature and other
  settings; which expert audited which screen; agreement between the two researchers before
  discussion; how per-element consistent or inconsistent marks were turned into precision; whether the dataset, prompts other than
  General_Contextual, or the TalkBack fork are released; when the studies ran.

## Practices to copy

- [stated] Capture what the screen reader actually announces, by driving it through the screen, and give the model that transcript. ([Recorder](https://arxiv.org/html/2504.02110v1#S4.SS1))
- [stated] Give the model general accessibility guidance and tell it to read each element against its neighbours. ([Prompts](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS2))
- [stated] Run a model checker beside rule checkers, kept for their speed, repeatability and some error kinds such as contrast and target size. ([Design](https://arxiv.org/html/2504.02110v1#S3.SS2.SSS1))
- [stated] Give each finding with the announcement, an explanation and a suggested fix, marked on the screenshot. ([Report Viewer](https://arxiv.org/html/2504.02110v1#S4.SS3))
- [ours] Score a model checker on the clean elements too: there it raised more false alarms than both rule checkers. ([By category](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS4))
- [ours] Re-measure a tuned prompt on each model you switch to; here it helped two models, did nothing for one and hurt another. ([Models](https://arxiv.org/html/2504.02110v1#S6.SS2.SSS5))
- [ours] Keep tool reports from the experts until their own audit is written down, or say which reports they saw. ([Procedure](https://arxiv.org/html/2504.02110v1#S5.SS3))

## Context

- Model era: GPT-4o dated 2024-08-06 as the main model; the comparison adds models dated up to
  2024-10-22; `period: 2024..2025-04` is inferred from those dates and the April 2025 posting, as the
  paper does not date its studies ([method](https://arxiv.org/html/2504.02110v1#S6.SS1),
  [Table 7](https://arxiv.org/html/2504.02110v1#S6.T7)).
- Same team, later work: [TaskAudit](2025-10-14-uw-taskaudit.md#context) has GPT-4o agents carry out
  tasks through the same TalkBack fork, builds its dataset on these same apps, and runs ScreenAudit as
  a baseline on errors that only show in use.
- No author in common with the two other University of Washington cases here,
  [UW heuristic review](2025-07-03-uw-synthetic-heuristic-evaluation.md#source) and
  [UW walkthrough](2025-12-03-uw-synthetic-cognitive-walkthrough.md#source): their first author is
  Ruican Zhong, a different person from Mingyuan Zhong; they are model reviews of usability, this is
  a model checker of screen reader accessibility.
- The authors see the tool as a complement to user testing and to rule checkers, not a replacement,
  and link their result to heuristic evaluation: short heuristics may serve the model better than an
  exhaustive list ([discussion](https://arxiv.org/html/2504.02110v1#S7)).

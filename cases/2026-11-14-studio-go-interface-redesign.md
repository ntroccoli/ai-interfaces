---
title: Agents rebuild studio-go's video UI until its owner approves it; green rule tests and job walks miss what the owner's use finds
label: studio-go
date: 2026-11-14
org: studio-go
summary: Agents rebuilt a video app's UI under rule tests and job walks; the owner approved the final layout, yet each use found gaps no test asked about.
source_url: https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md
also: []
source_type: evidence-file
author_relation: maintainer-own
evidence: assertion-only
case_type: product
ai_role: [design, build, change, check, simulate-user]
subject: the local web UI of a single-owner video pipeline, its pages after a first round of fixes and the clickable mocks of a redesign
sample: 1 web app with 1 user (its owner), 6 jobs, 10 job walks at the end, 40 audit findings, 6 mockups (65 HTML pages at one count, 32 HTML pages later), 1 column-layout mock
measures: [task-cost, function, consistency, contrast, human-preference, cost]
checked_against: [checker, model]
cost: wall time only, between 14 minutes and roughly 2.5 hours per package for the 12 packages after the job walk; tokens and money not recorded for the redesign (only the later starting set's one real run counts its tokens)
tools: [Playwright, headless Chrome, jsdom, Go test suite]
models: [Fable 5.2 (design/check/simulate-user), Opus 5.5 (design/build/change/check), Sonnet 5.5 (build/change/check)]
period: 2026-11
outcome: completed
status: current
superseded_by:
---

# Agents rebuild studio-go's video UI until its owner approves it; green rule tests and job walks miss what the owner's use finds

The maintainer's video pipeline had its local web UI audited and fixed by agents in one night: 40 findings,
12 tested rules and 39 of 40 packages landed; the owner found three misses in minutes. A model playing a newcomer
needed 31 clicks over 14 screens to set up a channel. A scripted walk of each job became a test whose counts may never
rise. The three-pane build brought channel set-up from 12 clicks to 5 clicks, yet the owner's first use found three
more misses, a check met 16 of 52 expectations and the first real change failed. A column layout followed;
it shortened no job, and its rule tests read none of its columns until a fix. After repairs and two rounds on the
look, the owner approved it and the work moved on to the pipeline
([evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md)).

## Source

The maintainer's own project, in a private repository. The source is an evidence file in this collection:
our summary of the project's records (the coordinator's event log, audit and walkthrough reports, the job-walk
test and its baseline, the mock walk reports, the owner's dated decisions, the session status files) and of the
project's written answers to ten questions from this collection, written on 2026-11-14 from copies held in the
maintainer's private archive, and updated on 2026-11-15 from the coordinator's review of the build's first night
and the build's records at that point (per-job counts, the plan, the completed mock's walk), and again on the
afternoon of 2026-11-15 from the records left when the build closed (the count files, status files, the decision log,
the real runs and the test of the finished studio against the owner's expectations), named by the suggestions the
studio-go coordinator sent us; a fourth update, on 2026-11-21, adds the week after the build from the eight things the
coordinator sent us that day and the records they name, archived at the project's commit of that day (one helper script,
not in the history, copied from disk); a fifth, on 2026-11-28, adds how the interface work ended (the column layout
picked after the build, its mock, build and walk, the owner's first try of it and approval, and the samples a new
channel now starts from, built once the work had turned to the pipeline), from the records at the project's commit of that day. The answers, the review and the suggestions come from the coordinator who ran the work;
every project record cited, apart from the owner's words it reports, was written by model sessions (the coordinator on
Fable 5.2, the workers on Opus 5.5 with Sonnet helpers). Nobody outside the project
has checked any of it. It is never independent evidence and does not count toward a lesson's strength. The
evidence file describes how most counts were taken, but the records behind them are not public, so the case is
marked assertion-only.

## What was made or studied

The UI is a Go server with htmx pages, used every day by one person to run a pipeline that makes faceless videos.
Round 1 audited and polished the existing pages. Round 2 starts from the owner's six jobs (set up a channel,
turn an idea into a video, remake a single shot and pick a take, see what runs and waits, reorder and pause the
queue, handle styles): a written design of five places and one gesture for changing anything, then clickable
mocks in three looks, sheets of layout cards and further layouts, of which the owner picked three panes (a rail
holding the menu and the work in progress, then a list, then the chosen item beside it), built in 21 planned
packages by parallel lanes, one per place plus a lane for pipeline and lab work
([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices)).
After the owner's first use, the frame became a run of columns that open to the right as one goes deeper, each
earlier one folding into a named strip to click back to; it was mocked, chosen from stills and built overnight
([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).

## Who did what

- **AI:** a Fable 5.2 coordinator planned, briefed and accepted the work. Sonnet subagents wrote inventories of
  the pages and surveyed prior art per job. Six blind audit seats (five on Opus 5.5, one on Fable 5.2) reported
  alone; a Fable 5.2 session merged them into findings, rules and packages; a fresh-context subagent argued
  against the plan. Workers on Opus 5.5 and Sonnet 5.5 built the packages and reviewed their own code (4 of 28 large packages carry no review record). A Fable session acted as a
  newcomer (named only in the coordinator's handoff); an Opus 5.5 worker wrote the job-walk test; Opus 5.5 sessions built the mocks, Sonnet subagents reviewed mocks, while a Fable 5.2 session drew a second sheet of layout cards. In the round 2 build, a fresh Sonnet subagent argued
  against the plan and Opus 5.5 workers at high effort built the packages
  ([Who did what](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#who-did-what)).
  In the week after the build the coordinator viewed the rendered pages in a browser, with the owner's leave, and judged the look, and
  fresh Opus readers reviewed each large package
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
  Opus 5.5 workers drew the column mock and its stills and built the column layout in 10 packages (2 packages at high
  effort, the rest at medium), and a walk of every place of its demo over HTTP was run by a subagent of the coordinator's session, model and effort not recorded
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- **Rule-based tools:** rule tests (19 test functions for the 12 rules) over templates and handlers, with exception markers that
  briefs told workers only to remove; the scripted job walk over HTTP with a committed baseline; caps on database
  statements per page; jsdom walkers that click some of
  the mocks, and a script that tries every state of the column mock; a contrast script over the mock themes; plan and review-record checks; headless Chrome and Playwright for the newcomer; the Go test suite as the
  merge gate
  ([Who did what](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#who-did-what)).
- **People:** the owner alone: their complaints, their list of jobs, the audit choices, a short use after round 1,
  every choice of look after clicking through the mocks or reading stills, their use of each build, and the approval of
  the finished look. No agent saw a mock rendered; the owner was the first to see one.

## How it was checked

Round 1 was checked by its rule tests (violation counts allowed only to drop), the Go test suite at each merge, and
a read-only check of every finding against main. Round 2 adds two task-cost measures. The newcomer walk ran on a
demo copy in headless Chrome, clicking freely there, and only loaded pages of the real studio; the project's
coordinator later looked up every main finding of the walk in the audit's synthesis. The job-walk test
drives each job over HTTP using nothing but the controls the pages offer, counts screens, clicks and fields typed, and
fails when a job cannot finish or a count goes above its baseline, which was taken after round 1. The mocks state their counts by the same rules:
script-walked for the console and the later layouts, counted by the worker and reviewed for the gallery and
editorial looks. In the round 2 build each job's count is a ceiling a merge may only lower, and the finished
mock's number for that job is what it aims at; the walk runs no scripts, so the rail's controls were drawn by the server to be
counted. Consistency was counted once by text search over the templates. The owner judged the looks; no one has
measured time per job
([The scripted job walk](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk)).
When the build closed, the coordinator wrote 52 lines of what the owner expects per job and moment, from the
owner's recorded words, and two model subagents held the build up to each line, on a real test production and the demo;
the owner tried the build once, and a newcomer agent walked the built demo
([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
For the column layout, a script tried each state of its mock for three jobs; in the build every package kept the job
walks at their counts, the rule tests were made to fail on any place they could not read, and an agent walked each
place of the built demo over HTTP; then the owner used it and judged the look, and from that morning the coordinator
judged it too from the rendered pages
([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 39 of 40 packages | round 1 packages merged overnight with as many as 8 workers in parallel | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-1-audit-and-build) |
| 69 to 40 findings | seat findings merged into problems (33 problems from the seats plus 7 findings added) | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-1-audit-and-build) |
| 44 to 0 violations | the largest rule count before and after round 1 (buttons that show their pending work); ten rules ended at zero; the before counts are taken from the coordinator's log, not re-measured | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#rule-violations-before-and-after-round-1) |
| 3 misses | problems the owner found in about ten minutes of use with every rule test green | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-the-owner-found-after-round-1) |
| 20 of 40 findings | findings fully built at the first check after round 1, with 17 gaps; 25 findings after a second judgement; verdicts by agents | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#findings-built) |
| 105 to 193 controls | collapsible folds in the templates before and after the interface work, with buttons rising from 352 to 468 buttons; a crude text count | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#consistency-counts) |
| 14 screens, 31 clicks | the newcomer setting up a channel after round 1; 25 of those clicks only confirmed what a chat had drafted | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-newcomer-walkthrough) |
| 2 of 6 jobs | jobs the demo did not let the newcomer finish | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-newcomer-walkthrough) |
| 5 of 10 changes | the newcomer's ranked changes absent from the 40-finding audit (1 change mostly absent, 3 changes present, 1 change not checked), by the coordinator's search | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#found-by-the-walk-missed-by-the-audit) |
| 19 to 33 windows | height of a finished video's page | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-newcomer-walkthrough) |
| 10 screens, 12 clicks | the job-walk test's baseline for setting up a channel, taken after round 1 and unchanged since | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job) |
| 1.0x to 2.6x | the newcomer's clicks over the walk test's, in the four jobs both finished (the project gives 1.2x to 2.6x, leaving out a job at 1 click each) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job) |
| 5 screens, 5 clicks | setting up a channel in the console mock (shortest route, script-walked); the editorial mock's own count is the same | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job) |
| 3 screens to 1 screen | remaking one shot: the walk test's baseline (7 clicks) against the picked three-pane mock (6 clicks), the build's target | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job) |
| 12 to 5 clicks | setting up a channel in the job walk, from the baseline after round 1 to the round 2 build at the review (10 screens to 2 screens; switching a pane does not add a screen) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build) |
| 4 of 6 jobs | jobs walking at the completed mock's counts by the process review; the count files at the review's commit show 5 of 6 jobs, with the redo job still above | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build) |
| 15 of 21 packages | round 2 build packages landed between 22:30 and 03:00 with as many as 6 sessions, by the review (16 packages by the coordinator's handoff); 28 items of 42 items done | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build) |
| about 25 requests | round 2 workers pausing for an edit beyond their file list; 3 requests were real design gaps | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build) |
| 8 of 15 files | round 2 status files recording low effort for workers all opened at high effort | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build) |
| 54 runs | repeats of the six job walks while three test processes ran at once, all with identical counts | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk) |
| 0 commits | commits since round 1 began whose message mentions a revert, among 271 commits | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#process-counts) |
| 10 runs | gate runs (7 runs full, 3 runs short) lost because main moved during a worker's gate | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#process-counts) |
| 3 of 4 workers | Sonnet workers with something to send that failed at least once to deliver it (all 13 sessions on Opus or Fable delivered) | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#process-counts) |
| 14 minutes to 2.5 hours | wall time per package after the job walk (12 packages), the upper end rounded | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#cost) |
| 29 cards | layout sketch cards in two sheets, made in one 19-minute session plus part of a second; three full looks needed three sessions | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices) |
| 2 screens, 5 clicks | setting up a channel in the job walk when the build closed; every job's count file holds the completed mock's count, and only job 6's clicks went up, when the job gained blending two styles | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 16 of 52 lines | the owner's expectations, written by the coordinator per job and moment, fully met when two model subagents checked the build (two of them only for part of their scope) | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 2 failed jobs | the first real change on a test video: the final video and a narration line failed, and the queue showed both as finished | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 5 clicks to 5 clicks | remaking an already finished video with its channel's present settings, before and after its form was rewritten in sentences | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 3,972 lines | deleted with the old pages (901 lines added); functions whose only home they were had to be restored | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 426 to 411 tests | page tests after a prune by model helpers of tests pinning words and markup, with some 360 assertion lines cut; the helpers deleted 18 tests, 3 tests of which came back | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 13 of 20 faults | faults planted one at a time after the prune that the tests caught; 4 faults of the 7 faults missed got a test | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 6 cards | sketch cards of a column layout whose three asked click counts barely differed; a fourth count was added | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use) |
| 65 pages | HTML pages in the mock folders at one count; 32 pages after four losing mocks were removed | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices) |
| 15,698 to 153 words | the text of a worker's page put to the owner for one choice (nine variants beside today's for four subjects, most words prompts behind folds) and of the short page the coordinator wrote in its place (two choices of three and two options); our count by a script, folds included | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 3 packages | moved all of a new video's pictures to one image model and, as part of that, built a style picture for each channel; once the owner had picked from a side-by-side, a fifth package removed that part | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 3 findings | a lab drawing other than production would, in two packages, none caught by a test; one was already listed by its builder, two were found by fresh model readers | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 19 hours to 5 hours | time left that a new video's page stated (19 hours 33 minutes against 4 hours 55 minutes) before and after its estimate stopped borrowing the shots of a much longer video; measured on a copy as a run began, by the repairing package (the next row is the first run for real after it) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 4 hours 54 minutes to 4 hours 10 minutes | time to finish that the queue page stated when the remade video resumed, against the time it then took, on the first run for real after the repair; the remake command's dry-run line, summed from past runs, had said about 12 hours 42 minutes | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 50 pixels | sideways scroll of a column with a lab open, found when the coordinator looked after the build, with 94 items (motion graphics) shown as grey squares with no frame; no rule test caught either | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 522,198 checks | states of the column mock tried by its script, for three jobs under every mix of three open options and two window widths; each job's forward clicks were equal whatever the options | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 16 still views | the column options drawn next to each other by the mock's code itself once the owner could not tell them apart by clicking | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 10 packages | built the column layout overnight, from 22:46 to 02:40, all on Opus 5.5; every job walk stayed at its count | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 0 to 299 views | column views of the six places that the rule tests read on the column build's main, before and after a package made a place they cannot read fail; after the fix no more than 8 views of one kind are read under any one column, and columns the test data cannot reach stay unread by the rules | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 205 problems | found by the rule tests on their first full reading of the columns, in 45 views; 6 problems were on the owner's surface, the rest ids and paths in unmarked technical columns | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 7 faults | found by an agent walking each place of the column build's demo over HTTP (about 210 page addresses) with the tests green; each got a test that fails if its repair is undone | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 6 problem groups | the coordinator's sorting of the fixes the owner asked for at their first look at the column build, for 4 packages | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17) |
| 6 clicks to 7 clicks | the remake-a-shot walk's ceiling, raised when the owner chose to have a shot's picture remade before its clip (8 clicks to 9 clicks for two shots together) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21) |
| 44 minutes | the samples for a new channel made once for real on a database copy (18.6 GPU minutes, about 26 model calls); the channel walk stayed at 2 screens and 5 clicks | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-redesign-the-samples-a-new-channel-starts-from-2026-11-21-to-2026-11-28) |

## What worked

- Rule tests carrying an exception marker in each file kept 40 parallel packages in line and turned progress into counts meant only to fall
  ([What worked](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-worked)).
- A fresh-context challenge of the plan caught files shared by two lanes, a dependency pointing the wrong way and a sweep that would have blocked others before
  the build, though it helped more on mechanics than on design ([Round 1](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-1-audit-and-build)).
- The newcomer walk, kept away from the code, measured what the rule tests and the audit did not: page heights, clicks
  per job, four places disagreeing on what was running; half of its ranked changes were new to the audit
  ([Newcomer](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#found-by-the-walk-missed-by-the-audit)).
- The job walk turned each job's screens and clicks into a test that fails when a count rises, ran with identical counts on every repeat, and while being written found a product bug; it misses script-made controls and a button hidden under a bar, its walks cannot run in parallel, and the redo job needs an idle studio
  ([Job walk](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk)).
- Static mocks walked by the same counting rules let the owner pick and correct a look by clicking before any
  production code changed; every mock job came out at or below the walk test except where it added blending two styles, which the old UI could not do; the mocks are partial, and two mock counts leave out steps the console counts
  ([Screens and clicks](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job)).
- In the round 2 build the mock's counts became each job's target and the walk's ceilings held them: by the review most jobs matched it, and a ceiling blocked one attempt to shift where a job begins
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- A second challenge pass found that the walk, which runs no scripts, could not see the script-drawn side bar; the rail was then drawn by the server and the queue jobs could be counted and lowered
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- Old pages kept answering inside the new frame until each place's lane landed, so the product kept working after each merge, with a test that every route answers; the single shared list where lanes register their own entries drew no requests from them
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- The walk's ceilings held through the rest of the build: at the end every job's count file held the completed mock's count, and the three later status files read for this update report the walks unchanged by their work
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- Plain layout cards let the owner choose by naming which cards to see in detail, at a fraction of the sessions full looks took
  ([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices)).
- After the build, a short page that showed only the options of one choice, each in one line of words, was answered with the owner's pick, recorded about five minutes after the page was committed, and later briefs asked for pages like it with a one-file copy for the owner's phone; rule tests kept their counts falling while a look at the rendered pages caught what no rule test did
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- Labs drawing other than production were found three times (twice by fresh model readers, once already listed by the builder), and the repairs made most labs call production's own code, with a test that the render lab's request matches production's byte for byte
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- Stills of each column option at the same moments, the differing part outlined, showed two of the options to be one screen where clicking the mock had shown no difference; the owner then took the coordinator's recommended mix, and two days later, after repairs and two rounds on the look, approved the built look
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- Once the rule tests failed on any place they could not read, their first full reading found 205 problems, and a walk over the built demo's pages found seven faults the green tests had missed; the walk's faults were fixed before the owner first tried it, and of the 205 problems, 199 problems were cleared by marking their columns as technical detail, which the rule exempts
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).

## What went wrong

- Counts that only fall were an instruction, not a guard: 13 packages edited the rule-test file itself, and a guard against it was deferred ([Round 1](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-1-audit-and-build)).
- Every rule test was green while the jobs stayed long: the owner found 3 misses in about ten minutes; the
  rules had checked each page's conformance, never what a job costs, and one rule's test covered only half of the
  rule. No agent had worked through a job in the running UI before the owner did
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- The job baseline was taken only after round 1, so round 1's effect on each job has no measured before and after
  ([Job walk](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk)).
- The plan came from inventories of the existing pages, organised by pipeline step, so it polished that structure
  instead of serving the owner's jobs
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- The coordinator's brief steered workers to fold options rather than remove them (the records word the limit
  more and less broadly), so the 14 controls for changing an episode were only
  regrouped into a menu holding 11 choices; across the templates, folds rose from 105 to 193 folds and buttons from 352 to 468 buttons between the start of the interface work and the latest count, which the project reads as the same pattern
  ([Consistency counts](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#consistency-counts)).
- Every package was judged only by its own brief, and 17 gaps opened between packages; just 20 of the 40 findings
  were complete, and the owner ran into the first gap before anyone checked
  ([What the owner found](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-the-owner-found-after-round-1)).
- The newcomer walk came only after the owner's complaints, and its demo could not finish 2 of 6 jobs until it
  was fixed
  ([Newcomer](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-newcomer-walkthrough)).
- Parallel work cost turns: 10 gate runs wasted because main moved (another record counts 7 green gates), a stale generated stylesheet that broke main
  for everyone, 5 false failures from verifying in the main checkout, and about 20 requests to edit files beyond a
  worker's list
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- Sonnet workers dropped messages (3 of the 4 workers with something to send, at least once), two workers marked
  themselves done before merging, and of the packages over 300 changed lines, 4 out of 28 carry no review record
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- The coordinator guessed instead of measuring first (a slow page blamed on a card that cost 1 to 2 milliseconds), built a
  research button around an outside tool though the app itself already launches agents, overwrote the owner's clipboard in
  a trial, and replaced a skill step proven on 6 runs with one that failed in front of the owner
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- Only the owner's use found several problems: the three misses, a research agent that could not copy out its result, a thumbnail lettered wrongly, and, in the mocks, small text and the wrong typeface
  ([Owner's use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-only-the-owners-use-found)).
- Blind seats, never given the decisions in force, made 3 proposals that contradicted them, which the synthesis and the challenge pass caught; three pages were reviewed by no seat; parts of 4 complaints of the owner's 9 complaints were out of every seat's reach, and one complaint was
  covered by nothing
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- The owner's leave to view pages headlessly was a decision, not a permission rule, so the agent tool's guard
  blocked the mock workers' screenshots; no agent saw any mock rendered, the owner was the first look, and the
  walker behind the first mock counts was committed only later, while the gallery and editorial counts cannot be rerun
  ([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices)).
- Full mocks in several looks did not match how the owner preferred to decide: they picked from layout cards, and two
  of the three full looks were thrown away; "themes" shown as colours missed a request for different layouts
  ([Method](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-method-in-the-projects-own-view)).
- A word was settled without the owner while that very question was waiting for the owner, and some workers guessed the model and
  context lines in their status files
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- Three of the repeated failures still have no automatic check, only a sentence of instructions (four, by the
  record's own table); 2 of the 14 proposals the owner chose failed their own checks in part, and the lessons
  review was the coordinator reviewing its own work
  ([What worked](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-worked)).
- The round 2 plan capped workers at four, yet the same evening 8 packages ran at once at the owner's request; the owner then dropped its waves, each to be followed by their own use, and will test once everything is built
  ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures)).
- In the round 2 build, ownership by file list cost about 25 requests from workers pausing for an edit beyond their list, mostly an entry in a shared list, another file's test fixing markup the package had altered deliberately, or a hook in a package already merged; just 3 requests were real design gaps
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- Status files written by the workers guessed their own effort (8 files of 15 files wrong), the coordinator made three changes of its own without checking them (one left main failing for an hour), a rule against inline shell scripts written down days before was broken again in 16 status files, and the page tests number 422 tests that take four to five minutes per package, with the share that only pins words or markup unmeasured
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- No one viewed any page of the build and no new capability was tried with real models ahead of the owner's test, as the owner chose; in the three panes switching a pane does not add a screen, so the fall in screens is partly a change in what is counted [ours]
  ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build)).
- When the build closed, with every plan item built and every job at its target, the owner's first try (half an hour, an hour or about two hours by three records, which studio-go's coordinator reads as one sitting of about two hours with the findings in its first half hour, no clock time kept; partly on the earlier build) met three problems no test looked for: a form carried over unchanged from the old table, a running video's parts listed out of the order the work makes them, and a run's live squares deleted after the coordinator filed them as a known limit rather than asking
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- Held up to 52 lines of what the owner expects, written per job and moment by the coordinator, the build fully met 16 lines; by the project's sorting most misses were the studio not saying that something finished or failed and why, or code names on the pages, which by its reading no rule test or job walk catches, though a rule test on internal names existed
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- The job walks ran on a demo with a simulated engine; the first real change on a test video then failed twice, once on a mode the video's voice model lacks, and the queue showed both failed jobs as finished, while other panels also reported done or ready wrongly; after the fixes the test video's change round ran through to the end for real that evening, on the build before the column layout; retrying failed work, and the later flow that redraws the picture of a shot ahead of its clip, had been tried on tests and database copies alone by the last handoff
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- The planned newcomer walk of each job as it landed ran once, after the build; that agent, reading pages over HTTP and never shown the old squares, listed none of the three things the owner found [ours]
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- A table drawn from the code had given each of the old studio's routes a home, yet deleting the old pages removed functions that lived inside them, and a run's squares were mapped to a card that shows less without the owner being asked; the deleting package listed the functions and a later package restored most, and a test of a removed page passed because its helper read the redirect's blank reply
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- After model helpers pruned the page tests (2 of the 18 tests they deleted carried behaviour and were restored), 7 of 20 faults planted after the prune went uncaught; by the worker's reading 4 of those faults would not show to a person looking, and each was caught once its fixture gained a case
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- The click counts asked for six sketch cards came out equal or nearly so on every card; only a fourth count, added by the worker, told them apart, and the owner picked one of the two cards with the most clicks on it
  ([Build closed](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#when-the-build-closed-the-owners-first-use)).
- A worker's page put to the owner for one choice held nine variants beside today's for each of four subjects, every picture with its prompt behind a fold; the owner dropped three variants from it by eye, then asked to be told things in very few words, and the record does not say which page that answered
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- Three packages in one afternoon built a style picture for each channel as part of moving every picture to one image model; the owner had seen a style sample alone before the build and raised nothing, then a side-by-side against words alone, drawn by a fourth package, showed objects of that picture carried into the new pictures, the owner chose words alone, and a fifth package removed that part
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- Labs that built their own requests could show pictures a new video would not get, three times, and a lab's test passed because its fixture was never in the state that differed; whether the owner judged any such picture is not recorded
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- A new video's page stated a finish about 19 hours away where the repaired estimate, and the queue's own, said about 5 hours, because its estimate borrowed the shots of the newest finished video of another format; when the video next ran for real, after the repair, the queue page came within 44 minutes of the 4 hours 10 minutes the video took, while the remake command's dry-run estimate, summed from past runs, was about three times too high, a fault still open; the owner had questioned fixed suggestion chips the same for everyone, and no use count backs either kind
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- No rule test caught a column that scrolled sideways with a lab open (against a rule of look the coordinator had written down, and after a round that had measured it gone), grey squares with no frame, a picture and its clip far apart, and a button about 2,400 pixels from its pair; a model's look at the rendered pages found them, and it could not judge lettering
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- On the column build's main the rule tests read none of the six places' column views: they listed pages by the call that draws a single page, so a level or falling count that night meant fewer pages read, not pages that passed; a lane found the hole and a package closed it the same night
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- The column layout shortened no job, by the decision log and by the walks, which kept their counts; what it changed, going deeper and coming back, no job walk counts [ours]
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- The owner, judging on a phone, could not tell most column options apart by clicking the mock, whose first phone copy stopped working at the second action for lack of room, and the layout offers nothing narrower than about 1,000 pixels; their first look at the built layout, after the walk's faults were fixed, still asked for fixes in six groups, from small pictures throughout and text squeezed beside buttons to a queue missing the work in progress (a restart's known effect)
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- The column build left limits the owner was told of: nobody had seen it rendered, the labs sat in a column as before, a shot's sounds stayed under its takes where the design gave them a column, and loading a deep page whole ran 275 database queries against its test's earlier ceiling of 205 queries
  ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17)).
- The samples a new channel now starts from left the channel walk's clicks unchanged while the job now waits for its samples, the last arriving about three quarters of an hour after the first message on its one real run; the walk counts no waiting [ours]
  ([Starting set](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-redesign-the-samples-a-new-channel-starts-from-2026-11-21-to-2026-11-28)).
- **Not reported:** any time per job, for the owner or anyone; how long the owner used the finished studio, or a count of that use; the owner's hours, money, or tokens for this work;
  whether the contradictions the newcomer saw on the
  demo also occur in the real studio; a newcomer walk of any mock; a count from a person other than
  the owner; whether the build's counts hold on real data rather than the demo; mock layouts at phone width;
  contrast or an accessibility check on the product itself; nested frames (the owner's cards within cards) were
  never counted; plan usage per phase
  ([Limits](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#limits-of-this-record)).

## Practices to copy

- [stated] Measure what each of the user's jobs costs in screens and clicks, not only whether pages follow rules. ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures))
- [stated] Have an agent barred from the code do the user's jobs on a demo copy and log every hesitation. ([Newcomer](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-newcomer-walkthrough))
- [stated] Make the demo able to finish every job before walking it, by hand or by script. ([Job walk](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk))
- [stated] Turn the job walk into a test with a committed baseline that a merge may not exceed. ([Job walk](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-scripted-job-walk))
- [stated] Take the job baseline before the first change lands, so the round has a before and after. ([Method](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-method-in-the-projects-own-view))
- [stated] State in the design what each job loses; a brief that only allows folding keeps every option. ([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices))
- [stated] Offer layout ideas as plain cards and build full mocks only of those the owner names. ([Method](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-method-in-the-projects-own-view))
- [stated] Mock each look as static clickable pages, count the jobs with the same rules, and let the owner pick before building. ([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices))
- [stated] Before a mock is built for real, list from the code everything the product now does and where each part lands in the new design. ([Method](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-method-in-the-projects-own-view))
- [stated] Check finished work item by item against the plan; a package passing its own brief is not enough. ([What the owner found](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#what-the-owner-found-after-round-1))
- [stated] Give blind reviewers the decisions already in force. ([Events](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#events-and-failures))
- [stated] Have every session log which model it ran and how many tokens it spent, in its status file, right from the start. ([Method](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-method-in-the-projects-own-view))
- [stated] Take each session's model and effort from the tool that ran it, not from what the session writes about itself. ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build))
- [stated] Draw every control a job needs on the server, or the walker, which runs no scripts, cannot count it. ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build))
- [stated] Keep each old page answering inside the new frame until its replacement lands, and move the page's tests in that same merge. ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build))
- [stated] Let lanes add their own entries to shared lists by registration, and let a package edit one entry of a shared list without asking, naming it in its report. ([Round 2 build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#round-2-build))
- [ours] Report a mock's shortest-route counts beside a newcomer's counts; the two differ and both matter. ([Screens and clicks](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#screens-and-clicks-by-job))
- [ours] Settle in the tool's settings whether agents may take screenshots before a brief asks for them; otherwise expect the owner's look to be the first. ([Mockups](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#mockups-and-the-owners-choices))
- [stated] Put only what the owner chooses between on a choice page, and send it as a single file, pictures inside, that opens on the owner's phone. ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21))
- [stated] Let labs and previews call production's own code, with a test that their request equals production's. ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21))
- [ours] For a change that the owner alone can judge by eye, show its output beside the alternative on one page before the packages that build it; a sample shown alone did not raise the problem. ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21))
- [stated] Make the rule tests fail on any page they should read but cannot, so a new way of drawing pages cannot drop out of them. ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17))
- [stated] When options look alike in use, draw each at the same moments as stills next to each other, the differing part outlined. ([Column layout](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#the-column-layout-and-the-owners-verdict-2026-11-15-to-17))

## Context

- Model era: November 2026, with Fable 5.2, Opus 5.5 and Sonnet 5.5
  ([Who did what](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#who-did-what)).
- The process changes after round 1 came from a review that measured the work with the
  [ai-migrations](https://github.com/ntroccoli/ai-migrations) lessons; the owner picked which proposals to adopt,
  and most had not yet been put to use when that review was written.
- How it ended: the owner approved the look of the column layout on 2026-11-17, said they would check other parts later and that the pipeline would come next; no record names a closing day, and
  studio-go's coordinator, asked on 2026-11-28, called the redesign completed while the look still gets small rounds;
  from 2026-11-21 the work was the pipeline's, and its interface part was the samples a new channel starts from. A sixth look
  round, retrying failed work for real and the owner's first channel made with the samples (not yet made by 2026-11-28) are still open
  ([Still open](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#still-open)).
- Of the eight items the coordinator sent us on 2026-11-21, one was foreseen by the checklist as it stood:
  keeping a job in one flow rather than in the system's stages (Q1, with JOB-1 and JOB-4); what rule tests cannot
  catch and a look must cover fits Q5 only beyond accessibility, which Q5 now says; the other six items had no
  question, and the update of 2026-11-21 adds them to the checklist's questions on finished jobs, controls and the
  build loop [ours]
  ([After the build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-14-studio-go-interface-redesign.md#after-the-build-pages-for-the-owner-labs-and-estimates-2026-11-16-to-21)).
- The maintainer's own project: it shows what one owner met, with models as builders, reviewers and a stand-in
  newcomer.

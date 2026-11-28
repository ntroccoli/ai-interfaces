---
title: A native desktop app's Settings improve on every count and are still rejected; the owner's first use finds faults no count flagged
label: tallyterm
date: 2026-11-21
org: tallyterm
summary: Agents ran the checklist on a Rust desktop app, rebuilt Settings and added 18 looks; counts improved, and the owner's first use found faults none had flagged.
source_url: https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md
also: []
source_type: evidence-file
author_relation: maintainer-own
evidence: assertion-only
case_type: product
ai_role: [design, build, change, check, judge]
subject: the window of a single-owner desktop app for agent sessions (Rust, a toolkit that draws its own pixels): its Settings, session list, hover card and looks
sample: 1 desktop app with 1 user (its owner), 21 jobs, 132 Settings controls before, 19 looks, 3,386 laid-out windows in the bounds test
measures: [task-cost, function, accessibility, contrast, consistency, human-preference, cost]
checked_against: [checker, model]
cost: unstated
tools: [iced_test, tiny-skia, wgpu, cargo test]
models: [Opus 5.5 (design/build/change/check/judge), Sonnet (check)]
period: 2026-11
outcome: ongoing
status: current
superseded_by:
---

# A native desktop app's Settings improve on every count and are still rejected; the owner's first use finds faults no count flagged

The maintainer's desktop app for agent sessions, written in Rust with a toolkit that draws its own pixels, ran this
collection's checklist route through agents: 73 of 216 text pairs under 4.5:1, no Settings control reachable by
keyboard, 132 Settings controls. A week of agent work brought those to 0 of 396 pairs, full Tab reach and 60
controls, yet the owner rejected that Settings screen, and the first use met seven faults no count had flagged. A
second round made looks data; a night reworked all 19 looks from photo values and estimates, tested bounds from the
toolkit's layout tree, and left reviewers saying the looks did not yet read as the real objects
([evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md)).

## Source

The maintainer's own project, in a private repository. The source is an evidence file in this collection: our
summary of the project's records over the week up to 2026-11-28 (the route's step 1 report, the review record and its
baselines, the design pages and choice pages, the packages' status files, the owner's dated decisions and the
coordinator's handoff), written on 2026-11-28 from copies held in the maintainer's private archive at the project's
commit of that day. Four notes the project's coordinator posted to this collection's private tracker were read too,
as a summary; where a record differed, the record was followed. Every record cited, apart from the owner's words it
reports, was written by model sessions (workers on Opus 5.5, Sonnet and Opus subagents); the records do not name the
coordinator's model. Nobody outside the project has checked any of it. It is never independent evidence and does not
count toward a lesson's strength. The records behind the counts are not public, so the case is marked assertion-only.

## What was made or studied

The app is one window: a list of agent sessions on the left, live terminals on the right, used every day by its
owner. The owner asked for a Settings screen with fewer and clearer options, a better list, a better hover over a
session, and different looks for the whole app. The checklist route's first step measured the window read-only; the
redesign then built baselines and a job walk as tests, word contrast, keyboard focus, a hover card, row styles, a
token layer that makes each look an entry of data, twelve looks beyond five pixel ones, Settings twice, a text size
setting, and in a later night reworked every look from photo references and added a new one
([About this file](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#about-this-file)).

## Who did what

- **AI:** Opus 5.5 workers ran the route, built every package and measured; fresh subagents argued against each
  design package (Sonnet in several); fresh Opus reviewers read the look pictures in the owner's place; research
  agents found prior art and reference photos; a coordinator session planned, accepted and took the decisions the
  owner handed over
  ([Who did what](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#who-did-what)).
- **Rule-based tools:** the toolkit's in-process test driver and headless renderer (pixel pictures), the job walk with
  committed counts, contrast tests, a Tab-reach test, a test against style literals in views, a layout-bounds test,
  a test that picks every look after every other, choice pages that check their own numbers, a frame-rate script
  and the project's gate.
- **People:** the owner alone: goals, picks on choice pages, the first use and its faults, and one look at the
  night's pictures. The tests and pictures were drawn headless; only the frame-rate script, and one hand run of the
look-switching walk, ran the real window.

## How it was checked

The route's counts were read from the code and from headless pictures with fake data. After the build, tests on the
toolkit's driver counted Settings controls and Tab reach, a job walk counted clicks and keys for 14 of 21 jobs and
breaks on any change of a count, and the contrast test checks the colour each word is drawn in. The owner judged the build
by using it and the night's looks from pictures; fresh model reviewers listed what still looked unlike the real
objects; frame rates were one run per look per renderer
([Counts](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after)).
Nobody measured time per job, and no person other than the owner used the app.

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 73 of 216 pairs | text colour pairs under 4.5:1 at the review, while the project's contrast test passed (it held coloured words to the 3:1 of marks and did not check faint words, 32 of the 73 pairs) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met) |
| 0 of 396 pairs | word pairs under 4.5:1 after the fix, lowest 4.50:1; the new test breaks on the old colours | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 0 of 132 controls | Settings controls the keyboard could reach at the review (no Tab movement at all) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 175 of 175 stops | Settings focus stops Tab reached after the keyboard package, by a headless test | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 132 to 60 controls | Settings controls on the surface, before and on the rejected sheet; 27 to 14 options | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 8 of 27 options | labelled Settings options that no record shows the owner asking for (one more is asked for only outside the decisions log) | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met) |
| 5 to 14 of 21 jobs | jobs driven by a test, before and after the job walk | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 1 click more | for two of four Settings jobs in the final columns layout against the review's count, accepted with the owner's pick; the other two equal | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after) |
| 7 faults | met in the owner's use on 2026-11-22; none flagged by a count before, by our reading of the records | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner) |
| 241 picks | the test that picks every look after every other on one kept widget tree, added after the app exited while the owner switched looks | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner) |
| 16 of 16 stills | a choice page's stills whose drawn numbers matched its data, computed by a script with a stand-in document, not in a browser | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#pages-that-measure-themselves) |
| 4 pairs | word pairs a looks page found under 4.5:1 beneath its scanlines, though the plain check had passed them | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#pages-that-measure-themselves) |
| 58.4 to 19.5 frames | frames a second scrolling at 3840 by 2160 pixels on the CPU renderer, standard look against the slowest television look (78.4 and 69.2 frames on the GPU renderer), one run each | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#frame-rate-and-memory-per-look) |
| 70.0 to 79.3 MB | memory at a standard start and with every look's tile drawn | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#frame-rate-and-memory-per-look) |
| 3,806 faults | distinct layout faults on the bounds test's first run over 14,976 windows, which per-look pictures at one size had not shown | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout) |
| 1,078 of 3,386 views | views the bounds test first left out, as the worker reported; later laid out too | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout) |
| 3 of 4 agents | research agents that said at first they had no way to view pictures, until told how | reported | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#reference-photos-turned-into-values) |
| 41 frames from 23 frames | frames a second of a television look on the CPU renderer after a design change: its glass highlight over most of the pane became a small glare | measured | [evidence](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#frame-rate-as-an-acceptance-check) |

## What worked

- Reading the project's contrast test before counting showed why the gap had stayed hidden: it held coloured
  words to the 3:1 of marks and never checked faint words; the new test holds words to 4.5:1 and breaks on the old colours
  ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met)).
- Checking each Settings control against the decisions log gave a direct list of options with no recorded ask
  ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met)).
- The job walk, built on the toolkit's in-process test driver, turned the route's static counts into a test that
  fails when a count changes, and it held through two Settings rebuilds, each raise noted with the owner's pick
  ([Counts](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#counts-before-and-after)).
- Choice pages measured what they drew against their own data and were seen to fail when one number changed; every
  such check matched, and the contrast gaps one page had under its scanlines and in a shared template were found by a
  reviewer arguing against it, then checked by the page
  ([Pages](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#pages-that-measure-themselves)).
- Looks as data, through a token layer with a test against literals in views, let eleven looks land in one package
  after the ingredients were drawn
  ([Token layer](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#looks-as-data-through-a-token-layer)).
- Each preview tile drawn by the code of the part it shows, with a pixel test against that part
  ([The build](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#the-build)).
- A bounds test read from the toolkit's layout tree, over every look and size, found thousands of faults the pictures
  had not, and its worker counted what it left out
  ([Bounds](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout)).
- Photo references turned into ratios, offsets and colours labelled seen, stated or estimated, with the builders kept
  away from the photos, and a table of the toolkit's effects, read from its source before any build
  ([Photos](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#reference-photos-turned-into-values)).
- A pass drawing every look with the owner's values found faults that were in no committed picture
  ([Owner's values](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-pass-drawn-with-the-owners-values)).
- Frame rate per look and renderer as an acceptance check, with a stated limit, priced each effect; design changes it
  prompted made three looks faster, while one look later fell past the limit and was reported, not chased
  ([Frame rate](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#frame-rate-as-an-acceptance-check)).

## What went wrong

- The Settings sheet improved every count (fewer controls and options, every word pair at the target, each job equal
  or shorter) and the owner did not like it; its direction and its detail page were the coordinator's picks, built
  before the owner saw them ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner)).
- After a click on a row the keyboard was not in the terminal; the job walk had nothing that checked where the
  keyboard went, and the test driver builds a new widget tree per view, so the lost state could not show; the brief's
  guess at the cause named the wrong package
  ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner)).
- The app exited while the owner switched looks; each look's pictures were drawn once from a clean start, and no test
  went from one look to the next
  ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner)).
- A look labelled with a word that meant something only to its builders passed the internal-name count; five sibling
  looks needed groups the control count could not ask for; text was too small on the owner's screen, which no
  question measures ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner)).
- The first looks page took the owner's one example of a kind for the whole request
  ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner)).
- Per-look pictures at one width and the default text size passed while thousands of layout faults stood at other
  sizes, and the owner was the first to report parts outside their panels
  ([Bounds](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout)).
- The bounds test first left out about a third of its views, so "every size" did not hold until the worker said so
  ([Bounds](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout)).
- A looks page drew effects the toolkit cannot draw, and a colour set in a shared template escaped two looks'
  contrast rules, until a reviewer studied the page's styles
  ([Pages](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#pages-that-measure-themselves)).
- The coordinator misread the owner's settings file and sent a worker to find a fault that did not exist; a new
  effect's place was tied to an older switch and the owner wanted it elsewhere; briefs stated false facts four times
  that week; two builders in the same files cost a rebase with conflicts
  ([What broke](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-broke-or-misled)).
- The route's proposal of a rendered sample before a build, adopted as practice, was not used for the rejected sheet
  or for the night of looks, whose plan to show the owner three finished looks first was dropped
  ([Proposals](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#the-proposals-and-their-fate)).
- After the night's review rounds the reviewers still judged that neither television nor any other three-dimensional look read as the real
  objects, and several values were estimates, not photo readings
  ([Reviewers](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#fresh-reviewers-in-the-owners-place)).
- No accessibility checker could run: the toolkit offers assistive software no tree of controls, and no screen reader
  was tried
  ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met)).
- **Not reported:** time per job for anyone; any person other than the owner; weeks of daily use; tokens, money and
  the owner's hours; the reviewers' exact question; a live window or real key presses in any test; the second
  platform the app targets; GPU frame rates for most looks
  ([Limits](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#limits-of-this-record)).

## Practices to copy

- [stated] Before counting contrast, read the contrast test the project already has and note what it checks, words or marks, and at which ratio. ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met))
- [stated] If the project keeps a log of decisions, mark each control as asked for, with its entry, or as having no recorded ask. ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met))
- [stated] On a native app, drive the job walk with the toolkit's in-process test driver, clicking widgets by the words they show. ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met))
- [stated] Show the owner the detailed design of a whole screen used daily before its build, even when earlier steps may proceed without the owner's eye. ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner))
- [ours] After each click in a job walk that goes on with typing, check where the keyboard focus is. ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner))
- [stated] Where a person switches between states (looks, layouts, modes), test each state after each other on one kept view, not each from a clean start. ([First use](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#first-use-by-the-owner))
- [stated] Keep a choice page's numbers in one data block, have the page measure what it draws against them, and change one number to see it fail. ([Pages](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#pages-that-measure-themselves))
- [stated] Make a look one entry of data that views read through tokens, with a test that fails on a style literal in a view. ([Token layer](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#looks-as-data-through-a-token-layer))
- [stated] Test bounds from the toolkit's layout tree for every look at the person's sizes and the extremes, and report how many views the test leaves out. ([Bounds](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-layout-test-from-the-toolkits-own-layout))
- [stated] Turn reference photos into values labelled seen, stated or estimated, and give builders the values, not the photos. ([Photos](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#reference-photos-turned-into-values))
- [stated] Read from the toolkit's source what it can draw, and at what cost per renderer, before promising or building an effect. ([Toolkit](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#effects-the-toolkit-allows-read-from-its-source))
- [stated] Draw the app with the person's own settings, at the person's window sizes, before calling a look done. ([Owner's values](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#a-pass-drawn-with-the-owners-values))
- [stated] Measure frame rate per look and renderer against a stated limit before a look is accepted. ([Frame rate](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#frame-rate-as-an-acceptance-check))
- [ours] Send model reviewers' points of taste, or points that would change the person's picks, to the person with a picture each, unbuilt. ([Reviewers](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#fresh-reviewers-in-the-owners-place))

## Context

- Model era: November 2026, with Opus 5.5 workers and Sonnet and Opus subagents
  ([Who did what](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#who-did-what)).
- The first case here that is not a web page. Question by question, what the route met in the checklist as it stood
  (the log's entry of 2026-11-21) [ours]
  ([Questions](https://github.com/ntroccoli/ai-interfaces/blob/main/evidence/2026-11-21-tallyterm-interface-redesign.md#what-each-question-met)):
  - Q1: "a full page load" and "the start page" had no meaning in one window; the agent counted clicks and keys
    and guessed the start state; counts came from the code's message handlers.
  - Q2: the stand-in for a browser walk was the toolkit's in-process test driver, which the note never mentions.
  - Q3: no checker can exist while the toolkit exposes no tree of controls; the fallback fitted only in part, and
    the agent listed candidates from the code.
  - Q4: tokens were a struct in code, used pairs came from call sites, and the gap sat in a contrast test the
    project already had and passed, which the route does not ask anyone to read.
  - Q5: the static proxies are web-only; the agent asked whether Tab moves focus at all and which widgets take it.
  - Q6: the decisions log, which the checklist does not name, was a stronger test than "serves no listed job";
    pictures with fake data made the internal-name count a floor.
  - Q7 and Q8: one model adviser's suggestions had been built and builders graded their own pictures, but no item
    was rated by people too; no simulated user of the window; whether a command line counts as the interface is not said.
  - Q9: session logs were off limits, and the note offers nothing cheaper to read; "opens on a phone" cost nothing here.
  - Q10: fit as written.
  - Q11: rebuilding a page where it stands removes controls too; the question names only deleted or replaced pages.
  - The report template's line on a running page (used or not) had no word for pictures drawn headless, and the route does not say
    which wins when a failure it counts as a cost meets an owner's earlier postponement.
- Not yet known: weeks of the owner's daily use, which is what would confirm or break the rebuilds and the looks.
- The maintainer's own project: what one owner met, with models as builders, reviewers and stand-ins for the owner's
  eye.

---
title: A keyboard agent's costs rank terminal-app tasks much as six programmers' do, and AI-built counterparts cost it more to interpret
label: TUINaut
date: 2026-10-04
org: Harbin Institute of Technology in Shenzhen
summary: A DeepSeek agent's key and reasoning costs ranked 84 terminal tasks much as 6 programmers did, completion did not; agent-built apps cost more to interpret.
source_url: https://arxiv.org/abs/2610.05047
also: [https://arxiv.org/html/2610.05047v1, https://github.com/kinesiatricssxilm14/Agent-as-a-User]
source_type: paper
author_relation: independent
evidence: shown-in-source
case_type: study
ai_role: [build, simulate-user]
subject: 15 open-source terminal apps (file managers, database and Docker clients, a Redis browser and others) and 45 counterpart apps built by three coding agents from written specs
sample: 15 reference apps, 84 tasks, 6 participants (504 first attempts), 45 AI-built apps, 3,528 agent attempts (1,260 attempts on the originals in five setups, 2,268 attempts on built apps in three)
measures: [task-cost, function, judge-agreement, run-stability]
checked_against: [people, checker, model]
cost: unstated
tools: [TUINaut, TUINaut-Bench, Claude Code, Codex, DeepSeek Harness, tmux, Docker, shell, filesystem and screen oracles]
models: [deepseek-v4-pro (simulate-user), deepseek-v4-flash (simulate-user), deepseek-v4-flash-vision-exp (simulate-user), Claude-Opus-5 (build), GPT-5.6-Sol (build), DeepSeek-V4-Pro (build)]
period: 2026-05..2026-08
outcome: completed
status: current
superseded_by:
---

# A keyboard agent's costs rank terminal-app tasks much as six programmers' do, and AI-built counterparts cost it more to interpret

Researchers in Shenzhen and Edinburgh put a DeepSeek model in the user's seat of 15 terminal apps,
keyboard only, and set six experienced programmers on the same 84 tasks
([paper](https://arxiv.org/html/2610.05047v1#S1)). Overall success looked alike (people 76.4%,
agent 82.9%), yet which tasks each completed agreed weakly (rank correlation 0.35 score, interval
spanning zero); the costs agreed better: the agent's reasoning tokens against people's time
ranked tasks at 0.62 score, its key events against theirs at 0.77 score
([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1)). Claude Code, Codex and a DeepSeek harness then
each built its own version of every app from a written spec. In all nine stack and setup profiles
the built apps cost the agent more reasoning than the originals, and none won on completion,
reasoning and keys at once ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3)). The paper
reports no person using the built apps beyond installing and launching them.

## Source

A paper by Ruida Hu (first author), Yuanhao Wang, Yakun Zhang and Cuiyun Gao of Harbin Institute of
Technology in Shenzhen, plus Chao Peng of the University of Edinburgh, posted to arXiv on 2026-10-04;
only that first version exists, and this case was written from its HTML form, read on 2026-11-28
([paper](https://arxiv.org/abs/2610.05047)). No venue is named. Licence: CC BY-SA, version 4.0. The authors
sell no model or tool; they test models from DeepSeek, Anthropic and OpenAI. The paper shows four
tables and two charts of results (Figures 6 and 7 are images, read and transcribed for this
case). Its anonymous repository holds the framework, the 84 tasks with their checks, the 15 generation
prompts and the source of the 45 built apps, but no run outputs or participant data
([repository](https://github.com/kinesiatricssxilm14/Agent-as-a-User)); the trajectory site the paper
links was left unread. Three of the authors (Peng, Hu, Gao) also wrote an earlier paper on whether
LLMs can test terminal apps (`arXiv 2608.03743`), cited here for exploration and crash finding; it was
not read here ([related work](https://arxiv.org/html/2610.05047v1#S7.SS2)). An unnamed LLM
helped arrange the authors' material for the 15 generation prompts under one template; two authors then
checked each draft against that material
([prompts](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS3)).

## What was made or studied

Whether a model agent, working a terminal app the way a person does, can measure how hard a task is
to do rather than only whether it gets done. The authors screened 1,980 GitHub repositories of
terminal apps created in 2026, kept the 274 repositories above a floor of fifty stars, tried them by hand and picked 15 apps
that run in Docker, have checkable end states and show their controls on screen
([selection](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS1)). Over two months two authors wrote
84 tasks for them, each with a start script, data, a goal and checks on the final state
([tasks](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS2)). Cost has two parts, after the
keystroke-level model: interpretation (people's time from the first screen to submitting; the
agent's reasoning tokens over all turns) and operation (key events, counting Shift or Ctrl as a key
of its own, for both) ([Agent-KLM](https://arxiv.org/html/2610.05047v1#S2.SS2)). The two measures of
interpretation have different units, so only task rankings are compared
([metrics](https://arxiv.org/html/2610.05047v1#S4.SS3.SSS2)). Three questions: does the agent's
completion and cost track people's (RQ1); does the screen format change that (RQ2); and how usable
are apps that coding agents build (RQ3) ([questions](https://arxiv.org/html/2610.05047v1#S4.SS4)).

## Who did what

- **AI:** the keyboard agent ran `deepseek-v4-pro` and `deepseek-v4-flash` on text screens and
  `deepseek-v4-flash-vision-exp` on screenshots, through DeepSeek's API in August 2026 with thinking on,
  a fresh context per task, four actions (type, press, wait, submit), at most 100 turns and three runs
  per task and setup ([agent settings](https://arxiv.org/html/2610.05047v1#S4.SS2.SSS1)). Claude Code
  with `Claude-Opus-5`, Codex with `GPT-5.6-Sol` and DeepSeek Harness with `DeepSeek-V4-Pro` each built one
  counterpart of every reference app from its spec, 45 apps in all
  ([generation](https://arxiv.org/html/2610.05047v1#S4.SS2.SSS2)). An unnamed LLM helped arrange the
  material of each spec under a shared template
  ([prompts](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS3)).
- **Rule-based tools:** Docker sandboxes and a shared tmux session that carries both people's and the
  agent's keys to the app and reads the screen back; oracle checks on shell state, files and the
  final screen (text present, absent or highlighted), all of which must pass; task-specific tokens
  from a hash on 30 of 84 tasks as an extra guard against a generic or accidental end state passing; a key-counting rule on a US
  QWERTY layout; bootstrap intervals from ten thousand resamples, Spearman and Kendall statistics
  ([verification](https://arxiv.org/html/2610.05047v1#S3.SS2.SSS3),
  [fingerprints](https://arxiv.org/html/2610.05047v1#S3.SS2.SSS1),
  [statistics](https://arxiv.org/html/2610.05047v1#S4.SS3.SSS4)).
- **People:** six participants with over five years of programming each, at home in Linux
  terminals and new to the tasks, did all 84 tasks in shuffled order with the mouse off; each took
  about one to four hours ([human set](https://arxiv.org/html/2610.05047v1#S4.SS1)). Two authors
  screened the 274 repositories, picked the 15 apps and wrote the tasks and specs; a third evaluator
  checked the picked apps ran; the authors checked that each built app installed and launched, and repeated every task five or more times to confirm it can
  be completed ([selection](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS1),
  [tasks](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS2)).

## How it was checked

On the 15 reference apps, people were the yardstick: each task's success rate (people's first
attempts, the agent's three runs) and its median costs were ranked across the 84 tasks and the human
and agent rankings correlated with Spearman's ρ, with 95% bootstrap intervals that resample
repositories, tasks, people and runs ([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1)). Paths were compared
by edit distance and longest common subsequence of key sequences, within people, within agent runs
and across the two ([Table 2](https://arxiv.org/html/2610.05047v1#S5.T2)). Five setups (two models
on plain and on colour-tagged text, one vision model on images) were compared with one another by
Kendall's W and with people by ρ ([RQ2](https://arxiv.org/html/2610.05047v1#S5.SS2)). The 45 built
apps were checked only by the agent and the same oracles, against the agent's results on the
reference apps, in three of the five setups ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3)).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 1,980, 274, 15 repositories | terminal-app repositories found, kept above fifty stars, finally picked | reported | [selection](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS1) |
| 84 tasks | tasks over the 15 apps, 3 to 11 tasks per app in the repository's list | reported | [tasks](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS2), [repository](https://github.com/kinesiatricssxilm14/Agent-as-a-User) |
| 6 participants | experienced programmers who did every task | reported | [human set](https://arxiv.org/html/2610.05047v1#S4.SS1) |
| 3,528 attempts | agent runs: 1,260 attempts on the reference apps in five setups, 2,268 attempts on the built apps in three setups [ours: recomputed] | measured | [results](https://arxiv.org/html/2610.05047v1#S5) |
| 385 of 504 attempts, 76.4% | people's first attempts that passed | measured | [RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1) |
| 209 of 252 runs, 82.9% | plain-text `deepseek-v4-pro` runs that passed | measured | [RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1) |
| 61.90% to 86.90% | first-attempt success of each of the six participants | measured | [Table 1](https://arxiv.org/html/2610.05047v1#S4.T1) |
| 0.35 score, interval -0.03 to 0.57 score | task-level rank correlation of success, people against agent | measured | [Table 1](https://arxiv.org/html/2610.05047v1#S4.T1) |
| 5 tasks and 6 tasks | tasks the agent passed far more often than people, and the reverse | measured | [RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1) |
| 0.62 score, interval 0.20 to 0.75 score | rank correlation of people's time with the agent's reasoning tokens | measured | [Table 1](https://arxiv.org/html/2610.05047v1#S4.T1) |
| 0.77 score, interval 0.46 to 0.88 score | rank correlation of people's key events with the agent's | measured | [Table 1](https://arxiv.org/html/2610.05047v1#S4.T1) |
| 43.45 versus 34.05 events | mean of task-median key events, people against the plain-text Pro agent | measured | [Table 1](https://arxiv.org/html/2610.05047v1#S4.T1) |
| 42.6%, 42.4%, 8.2%, 6.9% | people's key events that were printable, navigation, deletion, control | measured | [Figure 6](https://arxiv.org/html/2610.05047v1#S5.F6) |
| 73.6%, 14.2%, 0.9%, 11.3% | the same shares for the agent | measured | [Figure 6](https://arxiv.org/html/2610.05047v1#S5.F6) |
| 73.86 to 85.71 score | median path similarity between agent runs (on a scale of zero to a hundred), against 28.57 to 62.73 score between people | measured | [Table 2](https://arxiv.org/html/2610.05047v1#S5.T2) |
| 0.15 to 0.39 score | rank correlation of success with people's, across the five setups, no interval clear of zero | measured | [Figure 7](https://arxiv.org/html/2610.05047v1#S5.F7) |
| 0.47 to 0.62 score; 0.71 to 0.78 score | the same for interpretation, then operation, every interval clear of zero | measured | [Figure 7](https://arxiv.org/html/2610.05047v1#S5.F7) |
| 0.76, 0.86, 0.89 score | Kendall's W among the five setups for success, interpretation, operation | measured | [Table 3](https://arxiv.org/html/2610.05047v1#S5.T3) |
| 68.25% | success of the image setup on the reference apps, against 82.94% to 84.13% for the four text setups | measured | [Table 3](https://arxiv.org/html/2610.05047v1#S5.T3) |
| 45 apps | built counterparts, 15 per coding agent | reported | [generation](https://arxiv.org/html/2610.05047v1#S4.SS2.SSS2) |
| 69.44% to 85.71% | agent success on the built apps across the three stacks and three setups | measured | [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4) |
| 9 of 9 comparisons | built-app profiles (stack by setup) whose mean reasoning cost exceeds the reference's | measured | [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4) |
| 3 of 9 comparisons | built-app profiles with fewer key events than the reference; the other 6 comparisons showed more | measured | [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4) |
| +0.21 to +15.20 thousand tokens | rise in mean reasoning per task on the built apps over the reference | measured | [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4) |
| -11.91 points | Codex's success change against the reference under both text setups | measured | [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4) |
| 17.0 versus 67.0 events; 3.0 versus 21.7 thousand tokens | one Redis task on two versions of the app, without and with a stray error message on screen (colour-tagged text with the Pro model, means of three runs) | measured | [case study](https://arxiv.org/html/2610.05047v1#S6.SS1) |

## What worked

- Graded costs said more than pass or fail: tasks that took people longer tended to take the agent
  more reasoning, and tasks that took people more keys generally took the agent more keys, while task-level success
  barely lined up ([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1)).
- The key link was not just long text entry: each class of key (printable, navigation, deletion,
  control) correlated positively between people and agent, and non-printable keys alone still did at
  0.48 score ([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1)).
- The pattern held across all five setups: success never correlated clearly with people's, both
  costs always did, and the setups ranked tasks alike, so one fixed setup can compare apps if its
  absolute values are read only within it
  ([RQ2](https://arxiv.org/html/2610.05047v1#S5.SS2), [Figure 7](https://arxiv.org/html/2610.05047v1#S5.F7)).
- Agent paths resembled people's about as much as people's resembled one another, and more so on
  tasks where people took similar routes ([Table 2](https://arxiv.org/html/2610.05047v1#S5.T2)).
- On the built apps costs told apart what success did not: Claude Code's apps matched or beat the
  originals' success yet cost more reasoning and keys; and fewer keys did not mean easier use, since under
  colour-tagged text Codex's apps needed fewer keys than Claude Code's yet had lower success and more reasoning
  ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3)).
- Three task pairs from the runs tie cost to concrete screen design: a stray failure message beside
  correct data, a rename field that hid its editing keys, and an edit with no confirmation each
  raised keys and reasoning while every run still passed
  ([case study](https://arxiv.org/html/2610.05047v1#S6.SS1)).

## What went wrong

- Success alone misled: about the same overall rate for people and agent, but weak agreement on
  which tasks passed (0.35 score, interval spanning zero), with over- and underestimates cancelling
  in the total ([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1)).
- The agent did not type like people: printable keys were 73.6% of its key events against 42.6% of
  people's, navigation 14.2% against 42.4%, deletion 0.9% against 8.2%, which the authors read as more
  literal input and less moving about and correcting ([Figure 6](https://arxiv.org/html/2610.05047v1#S5.F6)).
- Repeat agent runs were far more alike than people (path similarity 73.86 to 85.71 score against
  28.57 to 62.73 score), and that sameness did not predict which tasks drew human-like agent paths
  ([Table 2](https://arxiv.org/html/2610.05047v1#S5.T2)).
- Richer screens gave no steady gain: colour tags lowered mean costs with every paired interval
  spanning zero, and the screenshot setup completed fewer tasks (68.25%), a drop the authors cannot
  pin on images since the model changed too ([RQ2](https://arxiv.org/html/2610.05047v1#S5.SS2)).
- Every built-app profile cost more reasoning than the reference, operation was mixed, and in no setup
  did a built app beat the reference on success, reasoning and keys at once; Claude Code's apps matched or beat the originals'
  success but still cost more reasoning and keys; Codex's apps passed 11.91 points fewer tasks than the
  originals under both text setups, DeepSeek Harness's 7.94 and 8.73 points fewer
  ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3), [Table 4](https://arxiv.org/html/2610.05047v1#S5.T4)).
- The human measure of interpretation is a proxy: time to submit includes typing and does not
  isolate thought, and time and tokens mean different things
  ([Agent-KLM](https://arxiv.org/html/2610.05047v1#S2.SS2)).
- Limits the authors state: six experienced users of one kind, no counterbalanced task order, no
  satisfaction, confusion, learning or accessibility, evaluators tried as one approach rather than
  ranked, no test of whether the links hold for other evaluators, tasks, users or kinds of interface, 84 tasks that cannot cover every function or kind of
  terminal app, and a deliberately bare agent ([limitations](https://arxiv.org/html/2610.05047v1#S6.SS3)).
- The originals were picked partly because their main features worked and their key operations could
  be found on screen, a filter the built apps never passed, which favours the originals (our reading)
  ([selection](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS1)).
- The built apps were judged only by the agent (our reading): the people calibrated the agent on the
  reference apps, never on the built ones, and the DeepSeek family both measured all apps and built
  15 of the apps ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3)).
- Table 4 gives no intervals (our reading), so the smallest gaps, such as Claude Code's 0.21 thousand
  extra tokens and 0.16 extra key events under plain text, may be noise
  ([Table 4](https://arxiv.org/html/2610.05047v1#S5.T4)).
- People varied widely (our reading): first-attempt success ran from 61.90% to 86.90% and one
  participant's mean time was 206.1 seconds against 32.07 to 103.7 seconds for the others
  ([Table 1](https://arxiv.org/html/2610.05047v1#S4.T1)).
- The released code does not fully match the text (our reading): its generation config names
  Claude Code with a Sonnet model, OpenHands and DeepSeek, but no Codex and no `Claude-Opus-5` or
  `GPT-5.6-Sol` entry (the README names Codex builds and an analysis script an Opus-5 family); the agent's prompt uses one benchmark app's search and install keys as examples;
  and the one spec read (the Redis app) names colon views (`:keys`, `:acl`) reached through a resource
  selector, one piece of interaction design, although the paper says the specs do not expose the
  reference's design ([repository](https://github.com/kinesiatricssxilm14/Agent-as-a-User)).
- Reporting slips (our reading): Claude Code's success gains of 1.58 and 6.35 are called percent but
  are percentage points, and in Figure 7 one estimate (95.08 score) slightly exceeds the top of its own
  interval (95.07 score) ([RQ3](https://arxiv.org/html/2610.05047v1#S5.SS3), [Figure 7](https://arxiv.org/html/2610.05047v1#S5.F7)).
- **Not reported:** API cost and time per run or per build; how long each coding agent took, how many
  tries it had, and whether its own tests passed; whether any person used or inspected the built apps
  beyond install and launch; intervals or tests for Table 4; per-task results in the paper; how the
  three case-study pairs were chosen and which version in each pair is the reference; how
  participants were recruited or paid; agreement between the two authors when picking apps
  ([paper](https://arxiv.org/html/2610.05047v1#S5)).

## Practices to copy

- [stated] Check each task's end state with shell, file and screen checks that ignore who acted, and seed task-specific tokens as an extra guard against a generic state passing. ([Verification](https://arxiv.org/html/2610.05047v1#S3.SS2.SSS3))
- [stated] Count key events by one rule for people and agents, a modifier counted as its own key. ([Agent-KLM](https://arxiv.org/html/2610.05047v1#S2.SS2))
- [stated] Compare an agent's costs with people's by how they rank tasks, not by raw values in different units. ([Metrics](https://arxiv.org/html/2610.05047v1#S4.SS3.SSS2))
- [stated] Fix one screen format and model for an agent comparing apps, and read absolute costs only within that setup. ([RQ2](https://arxiv.org/html/2610.05047v1#S5.SS2))
- [stated] Accept a build on completion and interaction cost together, with tasks saying what users must see, find and get confirmed. ([Developers](https://arxiv.org/html/2610.05047v1#S6.SS2.SSS2))
- [stated] Keep task baselines of completion and cost and rerun them to catch interaction regressions that functional tests miss. ([Developers](https://arxiv.org/html/2610.05047v1#S6.SS2.SSS2))
- [ours] Compare an agent's success with people's task by task; a similar total can hide opposite misses. ([RQ1](https://arxiv.org/html/2610.05047v1#S5.SS1))
- [ours] Before trusting agent costs on AI-built apps, have a few people do some tasks on those apps too; calibration on other apps may not carry over. ([Limitations](https://arxiv.org/html/2610.05047v1#S6.SS3))

## Context

- Model era: DeepSeek V4 models as the user, run in August 2026; `Claude-Opus-5`, `GPT-5.6-Sol` and
  `DeepSeek-V4-Pro` as builders at an undated time before the paper; repositories crawled in May 2026
  ([agent settings](https://arxiv.org/html/2610.05047v1#S4.SS2), [selection](https://arxiv.org/html/2610.05047v1#S3.SS1.SSS1)).
- The first independent case in this collection on a terminal interface; agents had already worked
  live Android apps through a screen reader ([TaskAudit](2025-10-14-uw-taskaudit.md)), while the UW
  walkthrough and heuristic review used screenshots of mobile apps; the
  authors expect the method to carry to web, mobile and desktop apps but have not tested it there
  ([implications](https://arxiv.org/html/2610.05047v1#S6.SS2.SSS1)).
- It sets itself apart from LLM user simulators and judges that rate or report (UXAgent, UXCascade)
  and from benchmarks of agent ability (OSWorld, Terminal-Bench): here the agent's trace is the
  measure, not a score it gives ([related work](https://arxiv.org/html/2610.05047v1#S7)). Compare the
  [UW walkthrough](2025-12-03-uw-synthetic-cognitive-walkthrough.md), where models finished more and
  took fewer steps than people on two mobile apps; here the text setups finished a similar share and
  used fewer keys.

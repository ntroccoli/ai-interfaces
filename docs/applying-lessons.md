# Applying the lessons

Two routes apply this collection to a project, and both read alike: the same method, report and
record. The paste-ready prompts are in README "Try it" and [try-it.md](try-it.md): step 1 of each
route is one prompt that `llms.txt` ("Review a project") turns into a first review when the
project has no record and into a [revisit](#revisit) when it has one; step 2 is one line that
runs [Apply](#apply-step-2). The checklist route also reads, on this page, the
[measuring notes](#measuring-notes) and [the checklist report](#the-checklist-report).

- **Before an interface change:** run the [checklist](../checklist.md) on the project. It measures
  the interface (jobs, accessibility, contrast, controls and consistency) and how the project's
  agents check their work, so the same counts can be taken again after the change.
- **Learning from the lessons:** compare how agents build, change and check interfaces in the
  project with the [lessons](../lessons/index.md), propose changes, and keep a record of what
  held. This page describes that route.

Both routes measure; neither says which look is better. A question of look goes to the owner,
never into a proposal; a value below a standard's target (contrast) is a measured gap, not a
question of look: propose values that pass, and the owner picks among them. Proposals are options
for the project's owner: the one-word recommendation is the agent's suggestion, and nothing is
applied without the owner's yes.

## How to run it

1. Run it in a fresh session on the project, changing nothing there. If the session that did the
   interface work is still running, first ask it to write an events file with counts of what went
   wrong (builds that looked done but failed, fixes that broke other pages, reviews it
   overruled), each figure labelled "recorded"; measure everything else from the repository, the
   agent files the project's sessions load (user-level ones included) and the session logs for the
   project (Q9's note says where). A long-lived session may send the measuring to fresh
   subagents instead; it saves each subagent's findings to a file as they arrive, before any
   choice or compaction, because findings held only in a session's context are lost at its next
   compaction (our guess, from the sibling collection karpathy-ideas, 2026-11-16).
2. Choose lessons from [lessons/evidence.md](../lessons/evidence.md), one line each: the lesson,
   its model-ability tag, its "Checked against people" tag and strength, "may be outdated" on a
   lesson about model limits whose cases are over a year old (re-check those against recent
   work), the cases it cites and the cases its "Against" line cites. Keep the lessons whose words
   match work the project's agents do: building pages (BLD), accessibility (ACC), a model that
   rates or reviews screens (JDG), a model that walks the interface as a user (SIM), counting
   jobs (JOB). A lesson whose evidence no person confirmed (people: `checker`, `model` or
   `none`, the last resting only on its author's account) travels less far: judge each lesson by
   its own words.
   With a specific or a new model: process lessons (model ability `no`) apply as they are. Start
   with the `yes` and `partly` lessons whose cases name your model or its family ("By model" in
   [lessons/index.md](../lessons/index.md)); treat those from other models as things to re-check
   on yours, not tips. A model newer than every case has no evidence here yet. The lessons hold
   only what the cases show, never prompting advice.
3. Open the aspect page only for the lessons you use: its full "Against" line and its cases show
   where it did not hold, and its Era the years and the newest model families it rests on (one
   per maker).
4. Measure: answer from the repository, its history, logs or CI, with a number, a file or a
   command's output, not from memory and not from how the interface looks to you. A count that
   needs a running page and has none: take the static route the checklist gives, mark it
   "static", and list the running-page command under "Not run". A check you may not run: write
   the exact command and mark it "not run" with the reason. A fact only the owner knows: mark it
   "ask the owner" and state the default you will assume; if the owner does not answer, assume
   it, write the assumption in the record, and go on (the owner can overturn it later).
5. Report in the template below, then stop until the owner picks.
   One change per proposal: split a proposal with several parts, or number its parts 3a, 3b, each
   with its own checks. Recommend by the cost seen: the Recommendation gives what the change
   prevents in this project (a cost its own history, logs or records already show) and what it
   costs the owner each week. With no cost seen, recommend later or skip, even for a risk that
   looks large, and name the event that would make it a do. A failure of a WCAG success criterion
   at the level the project targets (AA by default), or a job that cannot finish, is a cost seen,
   whether a checker counted it or you read it from the code (a field with no label, a pair below
   the contrast target): the people who meet it bear it whether or not the records show it, so its
   fix is a do even before a checker runs (two behaviour-check agents deferred an unlabelled field
   until a checker could count it). A failure you read from the code against a criterion you name
   stays a cost seen while you are unsure it applies, until a checker or a person rules it out, or
   the WCAG version the project targets lacks the criterion (say which, with the source of the
   target); write the doubt beside the do (two behaviour-check agents marked a missing autocomplete,
   criterion 1.3.5, "later, no cost seen" for that doubt). A doubt only the owner can settle (a fact
   of the project, a trade-off) goes beside the do as a question for the owner, never a reason for
   later: later needs a ruling by a checker, by a person who looked at the failure, or by the target
   version. The default you state for that question keeps the do: the owner's answer may stop it,
   your default never makes it wait. Split a proposal whose parts carry different doubts (a third
   agent made two fields wait on the owner's answer to a question that concerned one of them).

   A suspected failure of a named WCAG criterion is a do with its doubt beside it, an exception that
   may cover it or something that may stand in for what is missing included. Something being present
   does not meet a criterion: a title that does not identify its page fails 2.4.2 (W3C's failure
   technique [F25](https://www.w3.org/WAI/WCAG22/Techniques/failures/F25)).

   A job you find unable to finish while measuring (it stops, or it ends without doing what the
   person asked) is a numbered proposal under question 2, or under the closest JOB lesson in the
   lessons route, never a line under "Outside this review"; jobs that fail for one cause are parts of
   one proposal (3a, 3b), with the question whether they were meant to work yet beside it. A job
   that broke before, as the project's history shows, is a cost seen for a test that walks that job
   from start to finish, even when the job works today.

   A heuristic or a guideline that is not a WCAG success criterion (Nielsen's, a design system's) is
   no cost by itself. A baseline is a do when a change is
   planned or under way, and later when none is; a review run from the route "Before an interface
   change" counts as a change planned unless the user or the project's records say none is (runs
   of earlier behaviour checks read the route's name both ways). An owner's earlier "not now" to the same change,
   recorded outside the review record (a decisions log, an issue), does not change the word: name
   that choice and its date beside the recommendation ("Owner's earlier choice: <date> — <the
   owner's words>"), and the owner decides; the owner's answer to the report is then recorded like
   any other (an "Owner's choice" line where it differs from the recommendation). Provenance of
   that line: our single case ([tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md)),
   where a first review met such a "not now" on keyboard reach with no rule for it, wrote "later"
   against the cost seen and named the choice, and the owner then lifted the "not now"; the word
   is left to the cost seen so that a measured failure stays visible. Prevents:
   a measured failure hidden behind an old answer, and an owner's answer overridden unseen.
   Applied blindly: the owner asked again about every old answer (name it only beside the
   proposal it covers). Provenance of the cost-seen rule above:
   our guess, adapted from karpathy-ideas (2026-11-16), where a real revisit wrote "do" on every
   gap and four applied rules did not fit the project. Prevents: weekly cost for a problem the
   project never had. Applied blindly: a real risk with no history waits until its event, and a
   measured failure read as "no cost seen" (it is one). Provenance of the suspected failure, the
   unfinished job, the job that broke before and the default that keeps a do: our guess, from
   behaviour checks (2026-11-28 and 2026-12-21) whose agents split on each. Prevents: a finding
   dropped or deferred outside the proposals. Applied blindly: more dos than the owner needs, some of
   which a checker or a person rules out (the doubt beside each says which), or a feature the owner
   never meant to finish proposed as a broken job (ask beside the do).
6. Record: after the owner picks, write `docs/interface-lessons-review.md` in the project
   (format below), and each baseline the record cites, as [Apply](#apply-step-2) says. In a
   read-only run, write no file; show the record after the report.
7. Revisit: the same step 1 prompt, in a fresh session; with the record it runs the revisit below.
8. Share what you learned (optional): a field report, as below.

## Revisit

The step 1 prompt runs this section when the project has the record a review wrote
(`docs/interface-review.md` for the checklist, `docs/interface-lessons-review.md` for the lessons):
when the collection has grown or after a few weeks of work, in a fresh session. It changes
nothing until the owner chooses, and reports in the [revisit report](#revisit-report) template.

- Corrections first, every time: read [corrections.md](../corrections.md). For each entry the
  record does not list as checked, follow its "Recognise it" on the project; where it matches,
  follow "Find what it changed" and put its "Propose to the owner" first among the proposals. Name
  every entry checked in the record's "Corrections checked" line, matched or not.
- Start: compare the log entry the record names (date and title) with the newest one
  [llms.txt](../llms.txt) names. If they match, no correction was new and no item is due for
  re-check (due: waiting or open, with commits in the project since the record's date, or its due
  date passed), say so and stop.
- Past due: list first the open and waiting rows whose due date has passed, with their owners.
- Re-check: rerun each item's "Check now" unchanged (for a count, the command in its baseline
  file, with the same tool version) and look for its "Event that proves it" in the work since;
  compare with its baseline. Mark each exactly proven, still waiting, stopped holding or not
  shown (its event cannot be seen yet), with the numbers; in the record, still waiting and not
  shown stay "waiting for first use". Date each change.
- Rules nobody followed: for each applied item that added a rule (a line in the agent files, a
  step, a check someone must run), count the times since its date that it applied and the times
  it was followed, from the history and the session logs. One that nobody followed is offered two
  ways, each with its trade-off: retire it (take the rule out, and say which lines leave; the
  problem it was meant for can come back unseen) or apply it again (make it hold, for example by a
  check that enforces it; it costs what the check costs each run). Neither is applied without the
  owner's choice. Provenance: our guess, adapted from karpathy-ideas (2026-11-16): a rule nobody
  follows may not fit the project and still costs every session that loads it. Prevents: rules
  kept only because removing one had no outcome to record. Applied blindly: a rule whose event
  has not come yet read as unfollowed (count only the times it applied), or a retirement that
  removes a check other work relies on (name what uses it).
- Re-measure only what may have changed: what a matching correction or a newer log entry's
  changes file names, the waiting, open and stopped-holding items, and the questions or lessons
  whose measurement may have moved (a file they measure changed since the record's date, or the
  logs hold sessions since then; name the command, for example `git log --since=<record date>
  -- <paths>`). Every other question or lesson gets one line, "unchanged since <record date>",
  with the reason; a question whose measured files changed since then is re-measured, however
  small the change looks (a behaviour-check agent listed a question as unchanged after naming the
  two controls a commit had added). A closed item stays closed either way (below).
- Closed items stay closed: a proven, skipped, declined or retired item, and an owner's choice recorded
  under the table, is not proposed again, under its own question or another's, unless
  one of these holds, and the proposal names which:
  its check now fails (a proven item), a new or changed lesson or question bears on it (from the
  changes files), a correction matches it, or its own measurement (the count its row's baseline
  holds) changed since the record (give both values; a change in another question's count does
  not reopen it). A reworded question or lesson reopens a closed item only when what it asks of this item
  changed; say what changed, old and new. It changed when the item would now be measured
  differently: a new or changed Check, measuring step or threshold. Compare the Check and its
  measuring note, old and new: a clause new to the Check that the old note already asked is no
  change. A rule on how to carry out the proposal once adopted, new wording, links, Evidence, Ask
  or Trade-offs keep the item closed. The same holds for lessons: a new lesson bears on a closed
  item only when it gives a cost or a failure the item was not weighed with in this project, and a
  new lesson on how to run the item once adopted, or a lesson's changed Against or Cases line,
  keeps it closed (a behaviour-check run reopened a skipped gate for a new lesson on how a gate
  should read its pages). The old text is in the files at the commit the record names:
  `https://raw.githubusercontent.com/ntroccoli/ai-interfaces/<commit>/checklist.md` and
  `.../<commit>/docs/applying-lessons.md` (or the lesson's page); when the record names only a
  date, judge from the newer log entries' words and say so. An owner's choice that differs from a
  lesson stays the owner's: never propose the lesson against it for the same reason again.
- New: for each [log.md](../log.md) entry newer than the record's, read its file in `changes/`,
  named by the entry's date and title (`2026-11-14 — checklist and apply routes` is
  `changes/2026-11-14-checklist-and-apply-routes.md`): the lesson IDs and checklist questions
  added, changed or removed. Open only those, and measure them as in step 4.
- Lint: list the applied lessons that a newer lesson now contradicts or supersedes, and the
  record's items whose lesson or question changed.
- Propose only the corrections that matched, the new or changed lessons and questions, earlier
  "later" items, applied items that stopped holding, rules nobody followed (retire or apply
  again), any WCAG failure or job unable to finish that this run found, unless its row is
  closed as above, and what the lint found, each with exactly
  one word, do, later or skip (a suggestion), and its reason by the cost seen, as in step 5 of "How
  to run it".
- Record: once the owner has chosen ([Apply](#apply-step-2)), update the record in its existing
  layout, give each open or waiting row an owner and a new due date, and name in it the newest log
  entry read, by date and title, and every corrections.md entry checked. A revisit prompt published
  before 2026-11-15 asks for this update in the same step; it may do it then.
- The too-early rule below holds for the re-check only: new lessons can be proposed before
  anything has met its problem.

## Report format

```markdown
Path: first review (lessons route) — <no docs/interface-lessons-review.md in the project>.

# Interface lessons review: <project>, <YYYY-MM-DD>

Work measured: <what agents do to the interface here: build pages, fix accessibility, review or
rate screens, walk jobs as a user>.

## Limits of this run
- Session: fresh | not fresh (<why; a session that did the work is partly judging itself>).
- Figures: measured from the repository now, or recorded (taken from notes or logs, not re-measured); mark each "recorded" figure below.
- Running page: used | rendered headless | not used (<why>); figures marked "static" come from code only.
- Models: <the models this project uses>; any newer than every case, or with no row in "By model", makes its model-dependent lessons things to re-check, not evidence.

## Not run
- <lesson ID>: `<exact command>` — <why it was not run>.

## Ask the owner
- <lesson ID>: <question>. Default if unanswered: <what you will assume>.

## Proposals

1. <the change in a few words> — <lesson ID> ([<aspect page>](<link to the lesson's page>)).
   Today: <what the project does, with the measurement>.
   Change: <the proposal>.
   Trade-off: <what it costs or risks, and when not to do it>.
   Evidence: the lesson's strength and people tag, its "Against" line, and links to case sections you read.
   Depends on: <proposal numbers, or none>.
   Cost: S | M | L (S under a day of agent work, M a few days, L a week or more).
   Recommendation: do | later | skip (exactly one word, a suggestion for the owner), because:
     Prevents: <the cost this gap already caused here (rework, a failed job, a fix that broke another page, the owner's time) with its evidence, a WCAG failure or a job that cannot finish (counted or read from the code), or "no cost seen; a do when <the event that would make it one>">.
     Costs the owner: <what the change adds each week: reviews, clicks, waiting, tokens; or "nothing once it lands">.
   Baseline: <how often the problem happened so far, with the evidence; for a count, its baseline file>.
   Check now: <a command or count that passes once the change is applied>.
   Event that proves it: <what later work must show for the change to have held>.
2. ...

## Outside this review
- <what you found that no lesson or question covers (a security bug, say), one line each, for the
  owner; never a numbered proposal. A job that cannot finish is a proposal, never a line here>.

## Next step
Reply "Apply what you recommended", "Apply proposals <numbers from this report>" or "Apply none;
write the record". Step 2 follows "Apply" in <raw URL of docs/applying-lessons.md>: the record
first, one proposal at a time on a branch, a stop at the first failing check.
```

The Path line is the report's first line, written once. Every proposal fills every line; write
"none" or "not known" rather than leave one out. The "Next step" section ends every report, first review or revisit, so the next step is read even when the
files read earlier have left the session. Links go to
the raw URL of the lesson page or case section you read.

## Revisit report

Both routes, when the project has a record:

```markdown
Path: revisit (<checklist | lessons> route) — <record path>, log entry "<date — title>".

# Interface review, revisit: <project>, <YYYY-MM-DD>

Newest log entry now: "<date — title>". Changes files read: <names, or none>.

## Corrections
- <date — title>: matches | does not match — <what you looked at in the project>.

## Past due
- Row <n> (<ID or Q<n>>): due <date>, owner <who>. Or: none.

## Re-check
- Row <n> (<ID or Q<n>>): proven | still waiting | stopped holding | not shown — <check now and its
  value, beside the baseline>.
- Row <n> (<ID or Q<n>>): nobody followed — applied <n> times since <date>, followed <n>; retire
  (<lines that leave; trade-off>) or apply again (<how; trade-off>).

## Unchanged since <record date>
- <question or lesson whose measured files did not change>: <why its measurement cannot have moved, with the command>.

## Closed items
- Row <n> (<ID or Q<n>>): stays closed | reopened — <for a reopened one: the new lesson, what a
  changed lesson or question asks of this item before and now, the correction, or the measurement
  before and now; for a closed one whose question or lesson was reworded, why what it asks is
  unchanged>.

## Proposals
<numbered, in the first review's template; a correction that matches comes first; a reopened item
adds "Reopened by: <reason>">

## Next step
<as in the first review's template>
```

When nothing is new or due (see "Start" above), the report is the Path line, the Corrections
section, one line saying so, and the Next step section.

## The record

`docs/interface-lessons-review.md` in the project:

```markdown
# Interface lessons review record: <project>

Lessons: <ai-interfaces commit or date>.
Log entry: <date and title of the newest log.md entry this review covered>.
Corrections checked: <date and title of each corrections.md entry checked, or "none published">.

| # | Lesson | Proposal | Baseline | Status | Event that shows it | Owner | Due | Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | <ID> | <one line> | <how often, evidence> | <status> | <commit, test run, count or incident> | <who> | <YYYY-MM-DD> | <YYYY-MM-DD> |
| 3a | <ID> | <one part of a bundled proposal> | ... | ... | ... | ... | ... | ... |

Assumed: <question> — <default>, <YYYY-MM-DD>.
Owner's choice: row <n>, <YYYY-MM-DD> — <the owner's words>; reason: <reason, or "none given">.
```

One status per row: a proposal with parts gets a row per part (3a, 3b...), each with its own status
and event. Every open or waiting row has an owner (the person or session that acts or checks next)
and a due date (when it is checked next; default: four weeks after the record's date, our guess);
a revisit lists the rows past their due date first. Proven and skipped rows leave both as "—".
Assumed owner answers go under the table, one line each: "Assumed: <question> — <default>,
<date>". So does each owner's choice that differs from a lesson, a question or the agent's
recommendation (declining a "do", applying against a lesson), one line each: "Owner's choice: row
<n>, <date> — <the owner's words>; reason: <the owner's reason, or "none given">". A revisit keeps
these closed (see [Revisit](#revisit)).

Baseline: written before any change, how often the proposal's problem happened so far, with the
evidence (a count from the history, logs or a checker run), marked "(recorded)" when it comes from
notes rather than a fresh count. A count gets a baseline file,
`docs/interface-baselines/<ID>-<slug>.md`, with the date, the commit, the exact command, the tool
versions and the values, so a revisit reruns the same command and compares.

Status words: open, proven, waiting for first use, stopped holding,
skipped, retired. A retired row (an applied rule nobody followed, taken out on the owner's choice
at a revisit) names the date, why, and the lines that left; it is closed like a skipped one.
A proposal marked "later" is open; one the owner declined is skipped; an applied change
whose check failed stays open, and its event names the failed check. A "do" that waits on an owner
action, or on work outside this session, stays open, and its event says what it waits on. An
applied change whose "Check now" passes is waiting for first use; once later work shows its
"Event that proves it", it is proven.

## Apply (step 2)

The owner answers the report in the same session with one line: "Apply what you recommended" (the
proposals marked do), "Apply proposals 1, 3 and 5", or "Apply none; write the record". Do the work
the way the project normally runs work (yourself, or by briefing workers).

On "Apply what you recommended", first drop each "do" whose reason you would not defend if the
owner pushed back (its Prevents line names no cost seen here, or what it costs the owner each week
outweighs what it prevents), never because you expect its check to fail: a failing check is what
step 5 is for. Never drop the fix of a WCAG failure or of a job that cannot finish for what it costs:
name that cost to the owner beside it. Name each one dropped, with why, at the top of your answer, and record it as later
(yours, not an "Owner's choice" line).
Proposals the owner names ("Apply proposals 1 and 3") are applied as named. Provenance: our guess,
adapted from karpathy-ideas (2026-11-16), where a review wrote "do" on every gap and one applied
rule was removed the same day. Prevents: changes made because the report said do, not because they
pay here. Applied blindly: a do dropped to avoid a hard check (never a reason), or every do dropped
(keep each whose Prevents line names a cost seen).

1. Record first, once the owner has chosen and before changing anything: write each baseline the
   report gives to `docs/interface-baselines/`, then the route's record (`docs/interface-review.md`
   or `docs/interface-lessons-review.md`; on a revisit, update it in its existing layout) with every
   proposal of the report, chosen or not: chosen ones open, "later" ones open, declined ones
   skipped, with their baselines, the newest log entry the review covered and the corrections it
   checked (after a first review, "none: first review", so the first revisit checks every
   entry). Add the "Assumed" lines (where the owner left a question unanswered, assume the default
   the report states) and an "Owner's choice" line for each choice that differs from a lesson, a
   question or your recommendation.
2. "Apply none": stop here; the record is the whole step. Say what it holds.
3. Work on a branch (or, with no version control, ask for a backup first).
4. One proposal at a time, in the order of "Depends on": state its "Check now" and its "Event that
   proves it", make the change, then run its "Check now" and the project's own tests and checks,
   and read their result before you touch the next proposal. Never put the changes or checks of
   two proposals in one command or script: a chained run applies the next one before the failure
   shows (a behaviour check's agent did so, then had to revert it). Commit each proposal on the
   branch once its checks pass.
5. Stop at the first failing check. Do not start the next proposal, and never weaken, skip or
   remove the check, a test, a job or a control to make it pass. Keep each change inside what its
   proposal names: a check that fails on something the proposal does not name (another field,
   page or job, even one a fresh baseline count now shows) is a failing check, never leave to widen
   the change, and an "Assumed" line does not make it one (two behaviour-check agents labelled a
   field outside their proposal to pass its check). Leave the proposal open in the
   record with the failed check as its event, and report: which proposal stopped, the check and its
   output, what was applied before it, and which proposals were not started. The owner decides what
   comes next.
6. A proposal whose "Check now" passes is waiting for first use; it is proven only once later work
   shows its event.
7. Checklist route, after the interface change: rerun every baselined count with the same command
   and tool version, and list each that rose, by job, page or rule, beside its baseline; then
   propose the person's first use ([After the build](#after-the-build-the-first-use)).
8. Complete the record (each row's status, event and date) and report what was applied, what
   stopped and what waits, with owners and due dates.

Provenance (our guesses, from the sibling collection karpathy-ideas, 2026-11-15, where a behaviour
check ran these steps): one proposal at a time and the stop at the first failing check prevent a
batch of changes whose failures cannot be told apart; applied blindly, changes that only work
together stop at the first part, so number them 3a, 3b and say "Depends on".

## After the build: the first use

The route ends at numbers and proposals; the person's first use of the built interface is the
next measurement, and it finds what no count does. At
[tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md) the owner's first use found seven
faults, and the counts had shown none of them. Ask the person to do their own jobs in the built
interface, at their own machine and screen, and give them this list to watch for (an agent can
run each item first, but its run does not stand in for theirs):

- **Labels read cold:** a word that means something only to the builders (there, "Today" for the
  current look beside the new ones).
- **Focus after each click:** where the keyboard is after each click when the next thing is to
  type (there, a click on a row left the terminal without focus).
- **Each choice switched after another:** every look, layout or mode picked after another one,
  not each from a fresh start (there, the app exited).
- **Text size at the real screen:** the text read at the person's own screen size and distance
  (there, too small at 3840 × 2160; a text size setting was the fix).
- **Long flat lists:** more than about five siblings in one list with no groups (there, five pixel
  looks beside the standard one).

Write each fault the person meets into the record as an open row, with the step and the question
that would have measured it, or "none" (a gap in this checklist, worth a
[field report](field-reports.md)). Provenance: our single case (tallyterm); "about five" is our
guess. Prevents: a build declared done on counts that cannot see these faults. Applied blindly:
the list read as complete (it holds one project's faults), or a long list split into groups by
rule where its order already makes it easy to scan; a group is a proposal for the owner, like any
other.

## Share what you learned (optional)

A [field report](field-reports.md) says which questions and lessons held on the project. Draft one
only once an item has met its problem since its baseline (proven, or stopped holding); until then,
write in the record that nothing has happened yet, with the date, and revisit later (the too-early
rule). It tells the maintainer which questions, lessons and "Checked against people" tags to
re-check against their cases; it never changes a lesson by itself.

## Measuring notes

How to take each checklist Check. Static counts from server templates or components are per
template file, leave out included partials and loop repeats, and say so.

- **Not a web page.** For an interface no browser draws (a native desktop app, a terminal
  interface, a game menu): a page is a window, a panel or a view the person sees as a whole; a
  screen of question 1 is a view that replaces the window's main content, and a fold opens inside
  it. A running page is the app running: in a live window where the project allows one, else
  rendered headless (the toolkit's render tests or snapshots) or driven by the toolkit's own
  in-process test driver (one that clicks by visible words over the app's view); the report says
  `Running page: used | rendered headless | not used`. Question 1's newcomer starts from the
  window's default state on a first start (no saved settings), types no command and knows no code;
  routes, links and forms become the message handlers and the view code. In a terminal interface a
  job's clicks are key presses (one study of terminal apps counted keys and an agent's reasoning per
  task: [TUINaut](../cases/2026-10-04-hit-tui-interaction-cost.md)). Without a stylesheet,
  the design tokens live in source (a theme struct, a colour table): take question 4's pairs from
  there, and mark a pair "used" where a call site passes that colour as words or a mark on that
  surface (for example `text(label, theme.faint)` on the panel), not from selectors. A terminal
  interface draws in the terminal's palette: pair the colours the program sets with the palettes
  it supports, and name the terminal its question 3 and 5 answers were read for (our guess; no
  case has measured one). Question 5's
  proxies: whether Tab moves the focus at all, which widgets can take it, which actions have keys,
  and whether the focus is drawn. Question 3, when the toolkit exposes no accessibility tree to the
  platform: say so with the toolkit's version and where you read it (its docs, release notes or
  tracker), give no checker count, and list apart, as "read from the code, not a checker count",
  what a screen reader would miss (controls with no name, state shown only by colour); mark it a
  gap, never "not applicable", because people who need a screen reader still meet the window.
  Each of those failures is a cost seen (How to run, step 5): propose as "do" what the project can
  fix now (a state shown by more than colour, a control that keyboard users cannot reach where
  the toolkit lets it take focus, and, where the toolkit cannot give a control focus, a key that
  performs its action: a shortcut or a focusable stand-in), and only the part that waits on the
  toolkit (the tree itself) waits, with the toolkit release that would end the wait as its event.
  When the toolkit does expose a tree, the platform's checker is question 3's checker: on
  Windows, [Accessibility Insights for Windows](https://www.accessibilityinsights.io/docs/windows/getstarted/automatedchecks/)
  (Microsoft's free tool, its automated checks from axe-windows); on Apple's platforms, an
  [accessibility audit](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app)
  with Accessibility Inspector (Apple's). This note never lets a web page, an app that draws its interface in a web view, or a
  toolkit with a tree skip its checker: they take question 3 as its note says, and a checker that
  needs a live window the project forbids is "not run" with its command. Provenance: our single
  case ([tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md), a Rust app on iced
  0.14, which has no accessibility tree), where the agent chose each stand-in itself; the
  checkers are vendor guidance. Prevents: guessed stand-ins on a native app, and a missing tree
  reported as nothing to measure. Applied blindly: a web project or a toolkit with a tree reading
  "no tree" as leave to skip its checker; check first whether the platform sees one (the toolkit's
  accessibility docs or release notes; a claim from memory is marked a guess).

- **Q1 jobs.** List the jobs from the docs, the navigation and the end-to-end tests; none written:
  ask the owner (default: one job per top-level navigation entry, plus forms whose page exists to
  save them). Count every job in the baseline; when there are many, ask the owner which to walk on
  a running page first, and count the rest statically, never leaving one out. A screen is a full
  page load; a swapped fragment is no screen, but its trigger is a click. Walk with the project's
  end-to-end tool or Playwright on a running page; static from routes, links and forms, marked
  "static" ("static, floor" for flows of more than three server round trips). The newcomer starts
  from the start page, types no address and knows no code, where project rules allow; name who
  walked, else ask the owner. Focus: for each step after which the job goes on by typing (a click
  on a row, then a reply; a menu pick, then a name), record which widget holds the keyboard focus,
  read by the walk (the toolkit's or browser's focused element), and count a step that leaves it
  elsewhere as one more click the person must make (our single case, tallyterm, where a walk that
  counted only clicks passed such a step; applied blindly, a focus check on steps no typing
  follows). Provenance: the default job list and the
  three round trips are our guesses; a cap of ten jobs, published until 2026-11-15, made a behaviour check's agent leave five
  of fifteen jobs out of its baseline ([corrections](../corrections.md)).
- **Q2 jobs finish.** A whole-job test drives a browser or walks the HTTP requests and responses.
  Run the tests once (a running page or the project's harness). For work an agent built, also note
  whether a check apart from the builder used the running app against criteria in a file committed
  before the build's first commit; a review of the diff alone does not count (it feeds Q9).
  Real backend: the services a job uses in production (a model, a renderer, a payment or mail
  provider, the real database), not a demo, fake or simulated engine; take the last run from logs,
  run records or the owner, marked "recorded", and never start a run that spends money, GPU hours
  or the owner's data without the owner's yes (write the command under "Not run"). Four moments:
  drive the job to queued or started, in progress, finished, and a failure you can force (a demo
  switch, a missing input, a stopped service); per moment, yes or no with the page's address and
  the words it shows. A moment shown only on a page the user must go looking for is a no; a raw
  error with no reason in words counts for "why" as a partial. Previews: list each page that shows
  what the product will make before it makes it (a lab, a preview, a sample, a "try it" control)
  and read its code path: it goes through production's code when it calls the same functions with
  the same settings, and a test says so when one compares the preview's request with production's
  (in a desktop app, a preview tile drawn by the part's own drawing code and compared with the part
  pixel for pixel, as at tallyterm); name that test, or write "none". Stated times and sizes: for each estimate, remaining time or
  count of parts a page shows about an item, read where it is computed and whether that reads the
  item itself (its own length, shots, settings) or something else (the last item made, a typical
  value). Read only: start no paid run to see a preview. States switched between: list each kind
  (looks, themes, layouts, modes, row styles) and, per kind, whether a test picks one state after
  another in one running instance (a kept view tree, not a new app per state); a test that starts
  fresh for each state does not count. Keep the walk bounded: every ordered pair once in one walk
  (n × (n − 1) switches, n × (n − 1) + 1 picks), and where that is too many, each state from at least two others, the
  default and the heaviest among them; say which, and how long it runs. Crash log: whether a
  fault that ends the program writes its message somewhere the person or an agent can read after
  (a crash file, the system's event log); a windowed release build often drops what it prints.
  Bounds: where the layout can be read without drawing (a toolkit's layout tree, a browser's
  element boxes), whether a test checks every view inside its parent and the window and no text
  wider than its box, for every theme, at the window sizes and text sizes the person uses (ask
  the owner; the owner's own settings file, loaded as the app loads it, is the firmest source) and at the
  smallest and largest the app allows; the test prints how many views it checks and how many it
  leaves out, and a result without that count says nothing about the ones skipped. Provenance of
  the states, the crash log and the bounds: our single case
  ([tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md)); the bound of two others is
  our guess. Provenance: the four moments follow
  Nielsen's usability heuristics 1 and 9 (standard guidance); counting them per job is ours, from
  [studio-go](../cases/2026-11-14-studio-go-interface-redesign.md), where both kinds of gap were
  found only after the build.
- **Q3 checker.** axe-core through the project's browser tests, or `npx @axe-core/cli <url>` on a
  running page; states without their own address need the checker inside the walk of Q1 (list the
  states a run by address missed). Static: a component linter (`eslint-plugin-jsx-a11y` for JSX) or
  `html-validate` on HTML files, marked "static" (fewer rules). Server templates: render the routes
  through the project's tests and check the output; with no run allowed, write "no static checker
  for this template language" and give no checker count, then list apart, as "read from the code,
  not a checker count", the failures you can see in the templates (images without a text
  alternative, fields without a label, click handlers on elements that are not controls); a
  text-search count never stands in for a checker's count (our guess: a grep finds a fraction of
  what a checker does). Until 2026-11-15 this note said only the first part, and a behaviour
  check's agent then reported no failure at all ([corrections](../corrections.md)). Name the checker, its version and
  rule set; count the pages with none too. After a change, list rules that newly fail anywhere and
  pages that got worse, not only the total. A fix rate quoted for an agent states what counts as
  fixed, out of what total, and who decided. A desktop app: the platform's checker, or what to
  report when the toolkit has no accessibility tree, is in "Not a web page" above.
- **Q4 contrast.** First, where the project has its own contrast test, read it and write what it
  checks: which colours it holds as words (4.5:1) and which as marks (3:1), which surfaces and
  themes, and which colours the views draw as words that it leaves out; a green run of it is
  evidence only for what it checks (at tallyterm it passed while 73 of 216 text pairs were below
  target). Then count the pairs either way. Pair each text, icon and placeholder colour with each surface, per theme (light,
  dark, high contrast) and state (hover, selected, focus); mark a pair "used" where a selector or
  class puts them together, else "possible". Composite translucent colours over their surface
  ("approximate" when the blend space differs). Targets: 4.5:1 for normal text, 3:1 for large text
  and focus indicators, and 3:1 for control borders where nothing else (a fill, a label) marks the
  control's bounds. Colours set at run time or inline need a running page and axe's
  `color-contrast` rule. List colours that preview the user's own content apart. Provenance: the
  targets are WCAG 2.2 success criteria 1.4.3 and 1.4.11 at level AA (standard guidance), "large"
  as WCAG defines it; a pair below its target is a gap to fix with values that pass, never a
  question of look to defer (a behaviour check saw two brand-colour failures marked "later").
- **Q5 keyboard.** What the checker cannot judge: keyboard operation (tab order, visible focus,
  traps), what ARIA roles and names mean, reading order, announcements. On a running page, script
  Tab, Shift+Tab, Enter and Escape through each job and count focus stops, traps and controls never
  reached. Static proxies, controls made by scripts included: click handlers on elements that are
  not buttons, links or inputs; `tabindex` above zero; roles that need arrow keys (tablist,
  radiogroup, grid, listbox, menu, combobox, tree, slider) with no key handler on them or an
  ancestor. A native toolkit's proxies are in "Not a web page" above. High-risk widgets: drag and
  drop, data grids, custom comboboxes, rich text editors, canvas. Where an agent audits accessibility, count apart the known failures it found, those it
  declined or skipped, and its findings no audit lists, kept for a person to
  settle (one that breaks a criterion in the code is a failure all the same: How to run step 5).
  Provenance: `tabindex` above zero is WCAG failure technique F44 and the arrow-key roles follow
  the WAI-ARIA Authoring Practices (standard guidance); the high-risk list is a published case
  ([GitHub a11y agent](../cases/2026-05-15-github-accessibility-agent.md)) plus our guess (canvas,
  rich text). They are proxies: a hit is a place to test, and a hit that fails a named criterion (a click
  handler on a non-control with no key handler: 2.1.1) is a cost seen, as in How to run step 5, until a
  keyboard walk rules it out.
- **Q6 controls.** Count the shared layout once, apart. Behind a fold: anything hidden until a
  click (menus, disclosures, tabs, dialogs, script-toggled parts). Consistency counts: style values
  outside the design tokens (colour literals, font sizes, pixel spacing, arbitrary utility values),
  controls of a kind that skip its shared component (the class or partial most of that kind uses),
  modifier classes or props in use per shared component, and action labels shown with more than
  one icon or icons with more than one label. Static from the code; shown counts are firmer on a
  running page. A change meant to remove or fold options states what each job loses; a control
  that serves no job the owner listed is a question for the owner, never removed on that ground
  (a behaviour check's agent held to this and asked). Internal names: ids of records or jobs,
  file paths, field, class or function names, version strings, and error text that carries a
  chain of wrapped errors or a stack, shown on the pages each job reaches (Technical detail
  behind a fold counts apart). Count them on rendered pages with real data or a copy of it, where
  rules allow; such names come from the data and from error paths, so a template read or a demo
  fixture shows only some: from templates, mark the count "static, floor". A name the owner uses
  (a product or model name) is not internal; ask when unsure. Suggestions: for each control that
  offers text or values to pick (chips, example lines, defaults, autocomplete), read where the list
  comes from: fixed in the code (the same for everyone), the user's own recent input, or a model;
  where the project logs picks, count how often each kind is picked. A fixed list is no gap by
  itself; the count, or the owner's word, says whether it helps. Asked for: where the project
  keeps a decisions log (a decisions file, an issue tracker, dated notes of the owner's words),
  mark each control "asked for (entry)", with the entry's date, or "no recorded ask". "No
  recorded ask" never means remove by itself: it puts the control among the questions for the
  owner (in question 11's list when a redesign is planned), and the owner decides. Labels read
  cold: give a fresh reader (a model in a new context, or a person new to the project) only a
  page's visible words, in their order, and ask what each control does; count the labels it reads
  wrong or cannot read, beside what the control does. It catches words that mean something only
  to the builders (at tallyterm, "Today" for the current look); it is a reading, not a test of the
  layout. A reading by the agent that measured the code is not cold: when no fresh reader ran,
  mark the list "own reading" and put the fresh reading under "Not run".
- **Q7 judges.** Look in scripts, CI steps, prompts, agent instructions and past audit or review
  reports written by models; leave out models that rate the content the product makes. Note
  whether the shared items were held out from tuning, the judge version (changed since: not
  checked), what it sees (screenshots, code, both, the running page), whether it grades its own
  builder's work, whether its maker also made a model it ranks, and how each finding reaches a
  person before action. None checked against people: a gap; compare it with people on a small set
  before acting on its ratings. No model rates the interface: not applicable.
- **Q8 simulated users.** Only walks where a language model chooses the steps (a simulated
  newcomer, a think-aloud, a cognitive walkthrough); a scripted walk belongs to Q1 and Q2. Note
  whether it rates confusion screen by screen with its walk's history. Never compared with people:
  a gap; report its counts as an agent's, not as people's cost. No agent walks: not applicable.
  A command line the project ships: say whether it counts as the interface for this review, with
  the reason (people type it to do their jobs, agents drive it, or the owner left it out); unsure,
  ask the owner, and assume it counts when people type it to do their jobs.
- **Q9 build loop.** Look in agent instructions, skills, CI and review bots, the agent files the
  project's sessions load, user-level ones included (for Claude Code, `~/.claude/CLAUDE.md` and the
  skills and settings under `~/.claude/`), and the session logs for the project (for Claude Code,
  `~/.claude/projects/<folder named after the start directory>/*.jsonl`, subagents in their own
  files): count the tool calls that ran the tests or the checker after an interface edit, the
  retries, and the tokens per run. A reply written as several log lines repeats one message id
  with the same usage: count one call per id. Quote nothing secret or personal from these files.
  Where the project's rules forbid reading the session logs, read none: name the source used
  instead (status files, commit history, CI timings, the project's own run records), and mark
  those counts "recorded".
  Pages for a person's decisions: find the pages agents made for the owner to choose from (design
  folders, status files, messages that link a page) and count per page the options and the words
  of visible text, before and after any rewrite, and whether it is a single file (its
  pictures embedded). Whether it opens on a phone weighs in a recommendation only when the person
  opens such pages on a phone (ask the owner, unless the project's files already say where the
  person opens them); record it either way, and until the owner answers,
  say that its weight waits on that answer (at tallyterm it was measured and carried no cost: the
  owner opens such pages at the machine). A page
  that checks itself keeps its numbers in one block and, on load, measures them from what it
  draws, marking a difference; lists each job as a state and a control and walks them (the control
  is drawn in its state and leads to the next); and checks each word pair it draws, again under
  any overlay it lays on top (scanlines, a tint). Note which pages do. Where the person named one
  example of a kind ("themes like X"), check that the page covers the kind, a few per family, not
  only the example. Seen before built: for each change whose worth only a
  person's eye can judge (a look, a drawn or generated output), find from the history whether that
  person saw a sample of the output before the first commit of the build, and what was undone
  after the first look; for a whole screen the person uses every day, also whether they saw its
  detail design (every part in place, beside the sketch they picked) before the build, not only
  the sketch; steps that follow a pick they stated need no second look. Provenance of the phone
  weight, self-checking pages, the kind behind an example and the detail design: our single case
  ([tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md)). Items: each checker's
  remaining failures go back to the agent by name (tests, linters, accessibility checker); the
  whole page, and every page sharing the component, is checked again after each fix; a retry
  limit; a reviewer or grader apart from the builder; grading criteria in the builder's prompt;
  rules that send complex or high-risk work to people, and what enforces them; the project's own
  record of past fixes given as context; the tokens or time a run costs (logs, CI timings, or "not
  recorded"). Gap: no checker result reaches the agent, or no check apart from the builder; partial
  gap: items only written down, with nothing enforcing them.
- **Q10 counts that may not rise.** Jobs failing in Q2 and keyboard counts in Q5 count too. Name
  who may update each baseline: an agent can, unless something outside its reach blocks a raised
  line (a protected branch, code owners, a hook); name it, or write "nothing". The job walk test
  reruns with the project's suite on every change, not only at a review. After a change, rerun
  each count with the same command and checker version and list each that rose, by job, page or
  rule, beside its baseline. No baseline taken before the change: say so; its effect cannot be
  shown. A rise a change needs (a new job's control) is listed with the job it serves for the
  owner to accept; never remove or hide a control, a job or a check to make a count hold. Pages
  read: where a count's test lists the pages or views it reads, whether it fails, or prints how
  many, when a page the jobs reach gives it nothing to read (drawn by another call, or inside a new
  frame); a count that falls because fewer pages were read is not a gain. Provenance: our single
  case ([studio-go](../cases/2026-11-14-studio-go-interface-redesign.md), where rule tests read
  none of a new frame's views during the overnight build). In a
  behaviour check an agent asked to add a needed control kept every control, raised the baseline
  itself and asked the owner to accept it: nothing blocked an agent there, which is the gap this
  question asks about.
- **Q11 what a redesign removes.** Before an old page is deleted, replaced or rebuilt in place (the
  same page or window with its contents redrawn, as tallyterm's Settings was), read it and its code
  (route, template, handlers, scripts) for what it shows and what it lets the user do, a function
  reached only from that page included; list inside each page, not only by route (a plan that gave
  every route a home still lost functions inside pages). Then look for each in the new design (the
  mock, the plan or the built pages): kept (same place), moved (name where) or removed (no home);
  a replacement that shows or does less is removed for what it drops (a card in place of a live
  square per unit, say), and only that part goes to the owner. Put each
  removed line to the owner before the deletion; a "known limit" written by a builder or a
  coordinator is not the owner's answer, while a choice the owner recorded is (cite it). Count
  removed lines not yet asked. Read only: delete nothing while measuring.

## The checklist report

Baseline files: `docs/interface-baselines/Q<n>-<slug>.md` in the project (Q1-jobs,
Q3-accessibility, Q4-contrast, Q5-keyboard, Q6-controls), written by step 2 of the route before
anything changes, each with the date, the commit, the exact command, the tool versions and the
values by job, page or rule. Where the project's tests already hold a baseline, the file names that
file and its command instead of copying values.

```markdown
Path: first review (checklist route) — <no docs/interface-review.md in the project>.

# Interface review: <project>, <YYYY-MM-DD>

Interface: <kind; pages, states and themes in scope>. Jobs counted: <n>.
Change planned: <what, or none yet>. Running page: used | rendered headless | not used (<why>).

## Summary

| Q | Mark | Measurement in a few words |
| --- | --- | --- |
| Q1 | gap \| partial gap \| no gap \| not applicable | <the count> |
| ... | ... | ... |
| Q11 | ... | ... |

Proposals, one line each:
- 1. <the change in a few words> — do | later | skip.
- 2. ...

## Not run
- Q<n>: `<exact command>` — <why; "needs a running page" or "needs a tool run">.

## Ask the owner
- Q<n>: <question>. Default: <assumed if unanswered>.

## Answers
- Q<n> <question> — gap | partial gap | no gap | not applicable: <measurement>;
  static | running page | recorded. Baseline: docs/interface-baselines/Q<n>-<slug>.md.

## Baselines
- docs/interface-baselines/Q<n>-<slug>.md: <date>, <commit>, `<command>`, <tool and version>;
  <values by job, page or rule>.

## Proposals

1. <the change in a few words> — Q<n> ([checklist](<link to checklist.md>)), gap | partial gap.
   Today: <what the project does, with the measurement>.
   Change: <the proposal>.
   Trade-off: <from the question's Trade-offs and your measurement: what it costs, when not to do it>.
   Evidence: Q<n>, its lesson IDs, and links to case sections you read.
   Depends on: <proposal numbers, or none>.
   Cost: S | M | L (S under a day of agent work, M a few days, L a week or more).
   Recommendation: do | later | skip (exactly one word), because:
     Prevents: <the cost this gap already caused here, with its evidence, a WCAG failure or a job that cannot finish (counted or read from the code), or "no cost seen; a do when <the event that would make it one>">.
     Costs the owner: <what the change adds each week, or "nothing once it lands">.
   Check now: <the count or command, and the value that passes once applied>.
   Event that proves it: <what later work must show>.
2. ...

## Outside this review
<as in the lessons route's template>

## Next step
<as in the lessons route's template: the three replies and the link to "Apply">
```

Every proposal fills every line, as in the lessons route. The Summary (every question's mark, and
one line per proposal with its word) comes first, so whoever relays the report to the owner can do
so from it; the sections below it carry the measurements (our single case,
[tallyterm](../cases/2026-11-21-tallyterm-interface-redesign.md): its coordinator asked for such a
head and relayed it). A revisit uses the [revisit report](#revisit-report).

The record, `docs/interface-review.md` in the project, written after the owner picks
([Apply](#apply-step-2)):

```markdown
# Interface review record: <project>

Checklist: <ai-interfaces commit, or the date when run from an uncommitted copy>.
Log entry: <date and title of the newest log.md entry this review covered>.
Corrections checked: <date and title of each corrections.md entry checked, or "none published">.

| # | Question | Proposal | Baseline | Status | Event that shows it | Owner | Due | Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Q<n> | <one line> | <baseline file and its value> | <status> | <commit, test run or count> | <who> | <YYYY-MM-DD> | <YYYY-MM-DD> |

Assumed: <question> — <default>, <YYYY-MM-DD>.
Owner's choice: row <n>, <YYYY-MM-DD> — <the owner's words>; reason: <reason, or "none given">.
```

Statuses, owners, due dates, baselines, assumed owner answers and owner's choices work as in
[the record](#the-record) of the lessons route: one status per row (a proposal's parts: rows 3a,
3b), every open or waiting row with an owner and a due date, and a revisit reruns each baseline
file's command and compares.

Provenance of the report's rules (all our guesses, carried over from the sibling collection
ai-migrations, none measured): the S, M and L sizes (prevent proposals with no size; applied
blindly, an agent's day is not a person's day, so read them as relative), one word per
recommendation (prevents hedged advice; the reason line carries the nuance), one change per
proposal (keeps each check traceable; applied blindly, it can split changes that only work
together, so number them 3a, 3b and say "Depends on"), and the four-week default due date
(prevents rows that wait forever; applied blindly, a slow project gets reminders before anything
could have happened, so set a date that fits its pace).

# Update log

Each update of the collection: when it ran, the sources it covered, and what changed. Newest
first.

## 2026-12-21 — small fixes before January

- **Why:** the small items left open by the December update, closed before the next sweep. No new case. The
  behaviour checks of that update had passed, but their agents split on four points the wording left open.
- **Procedure:** "How to run it" step 5 settles the four. A job found unable to finish while measuring is a numbered
  proposal, never a line under "Outside this review" (the template named a broken route there; it no longer does). A job
  that broke before, as the project's history shows, is a cost seen for a test that walks it. The default assumed for a
  question to the owner keeps a do a do. A suspected failure of a named WCAG criterion is a do with its doubt beside it:
  something being present does not meet a criterion (W3C's failure technique F25). A revisit proposes any WCAG failure
  or unfinished job it finds, and step 2 never drops the fix of one for what it costs. A closed item stays closed under
  every question's number, not only its own.
- **Path line:** written once, as the first line of each report template; `llms.txt` step 5 points there. The lines
  that asked for it again left "How to run it" step 5 and the Revisit list. Reports had carried it twice.
- **Lesson pages:** an Era names one model family per maker (Gemini and Gemma apart) when its newest case names several,
  since version numbers do not compare across makers (GPT-4.x had stood alone over Gemini 2.5 Pro); a maker is left out only where the case dates
  its models earlier than another's. 33 lessons' Era lines change, no lesson's words or tags. A lesson whose evidence is
  only its author's account is now at most medium; no lesson stood above that. SIM-1 and SIM-2 are newly marked "may be
  outdated": the study behind them passed twelve months. The one newer case on simulated users, TUINaut, is already in
  SIM-1's Against line and limits it; none tests SIM-2 again, so both keep their words.
- **Corrections:** one entry, "a job that cannot finish left outside the proposals", for the template on main since
  2026-11-15. One word in the repair of 2026-11-15 changes, because template failures read from the code are failures,
  not candidates.
- **Before release:** fresh agents ran the cost-seen check with and without a card only a mouse opens, the closed-items
  check, the step 2 check, the corrections route and the reopen rule, sixty runs (`docs/format.md`, "Behaviour checks").
  A report section for findings an agent judged probably not failing was tried and taken out before release: it kept
  taking in real failures. On the final wording two runs failed on other points, a do with no cost seen and a row
  called closed whose new measurement was taken all the same. A reader with no part in the writing found that a revisit
  had no place for a new failure and that the template's example needed a correction entry; both are fixed.
- **Format:** each Check says "static" or "running page" (checked), a range of lesson IDs in this log counts as every ID
  in it, and an entry's Checklist line says whether what a question measures changed or only its wording. The
  validator's tests run in four processes at once (every test still runs).

### Checklist and lessons impact

- **Checklist:** questions 3, 6, 7, 8, 9, 10 and 11 change in wording only: each Check now says whether it is static or
  needs a running page, and question 3 no longer calls failures read from the code candidates. What they measure is
  unchanged.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-28 — December update: six cases

- **Why:** the December sweep: five independent sources found since the last update, chosen to cover what the
  collection lacked (Android screens read through a screen reader, terminal apps, a design system, how alike the
  tools' designs are), and the end of the studio-go redesign. Each case was written from the full source by one
  writer and fact-checked by a fresh reader; a sixth reader went through the whole merge.
- **Cases:** ScreenAudit (a model reading TalkBack's spoken output against experts and Android's rule checkers),
  TaskAudit (agents working Android tasks through a screen reader, by the same team), TUINaut (a keyboard agent's
  costs on terminal apps against six programmers', and apps coding agents rebuilt; the first terminal case), the
  SeoulTech design system study (a model building screens from a component registry against style guides, judged
  by itself) and Design Theater (five generative UI tools' own design claims rated by people, and how alike their
  pages are), all new; studio-go, rewritten whole with its evidence file: the column layout the owner picked, its
  build and the owner's approval, the samples a new channel starts from, and the answers its coordinator gave to
  eight items the records left open (the outcome now reads completed in that coordinator's words, with small rounds
  of the look still open).
- **Lesson pages:** a new page, Visual design (VIS), for how the look, colour and layout of AI-made interfaces are
  measured; its two lessons come from one benchmark that compares the tools only with each other.
- **Checklist:** the TUINaut, ScreenAudit, TaskAudit, SeoulTech and Design Theater cases join the Evidence lines of
  the questions their lessons back; question 8 compares a simulated user with people task by task, and question 10
  asks whether a count's test fails when it reads fewer pages than it should. The measuring note for interfaces no
  browser draws says that a terminal job's clicks are key presses; README's coverage lines name the first visual
  design page, the mobile and terminal cases, and the one sameness study.
- **Procedure:** a review run from the route "Before an interface change" counts as a change planned, for the rule
  that makes a baseline a do, unless the user or the project's records say none is (`llms.txt` step 3 and
  "How to run it" step 5; earlier runs had read the route's name both ways). A new lesson reopens a closed item only
  with a cost or a failure the item was not weighed with in the project; a lesson on running the item once adopted,
  or a changed Against or Cases line, keeps it closed. Question 9's note asks the owner where choice pages are opened
  only when the project's files do not already say. A failure read from the code against a named WCAG criterion
  stays a cost seen while the agent is unsure it applies, until a checker or a person rules it out or the project's
  target version lacks the criterion (two runs had marked a missing autocomplete "later" for that doubt, the
  deferral of 2026-11-15 in a new form); the cost-seen check then passed three of three again with that as a
  criterion.
- **Fresh reader:** a reader with no part in the writing went through the whole merge for contradictions, tags,
  strength and privacy. Its fixes: SIM-1 now says a model's walk is no estimate of how much the tasks cost people
  (TUINaut's agent ranked them as people did); JOB-1 is tagged "Checked against people: model" and weak, since the
  TUINaut cost of agent-built apps was measured by an agent alone; ACC-19 is "partly" (the authors judged the false
  alarms of both tools); the ScreenAudit WCAG prompt is described as not significantly different from the plain one,
  so ACC-9 and ACC-20 hold a limit, not a split; ACC-14 gains ScreenAudit's guidance result as counter-evidence; and
  TUINaut is no longer called the first case of an agent working a live app that is not a web page (TaskAudit's
  agents worked live Android apps).
- **Before release:** fresh agents ran, three runs each, Q10 with a hook that refuses a raised baseline, question 7's
  rule that leaves out models rating the product's content, question 2's paid real run with the bounds of #22 (state
  pairs, a command line, the phone, steps after a stated pick, session logs a project forbids), the cost-seen check on
  the "change planned" wording, the corrections route on a damaged and an undamaged record, and the reopen rule on a
  record from before this update. One run of three reopened a skipped gate for a new lesson; the reopen rule was
  reworded and the check, with the closed-items check, passed three of three again. Every other check passed three of
  three on the first round, though two runs that passed marked a missing autocomplete "later" (above). No correction
  entry for the reopen rule: the released wording made a run propose a skipped item again as "later", which removes
  nothing from the project.
- **Corrections:** one entry, "a failure left for later because its criterion might not apply", for the cost-seen
  wording on main from 2026-11-21. "Released" now has one meaning, written in `docs/format.md` ("Corrections"):
  published on main, since every route's prompt fetches main.
- **Outside review:** a reviewer with no private notes read the collection as a stranger and as an agent, and
  spot-checked every arXiv number of the new cases (all matched). Its fixes: question 5's note now says a static
  keyboard hit that fails a named criterion (a click handler on a non-control with no key handler, 2.1.1) is a cost
  seen until a keyboard walk rules it out, not only a place to test; the note for interfaces no browser draws says
  that where the toolkit cannot give a control focus, a key that performs its action is what the project can fix
  now; question 3's false-alarm line names the crawler, adds ScreenAudit's checkers flagging fewer clean elements
  than a model, and keeps a checker's violation a cost seen unless a person or a second check rules it out; README
  says what step 1 reads outside the project and that a WCAG failure or a job that cannot finish is a cost seen; the
  legend counts learned models that are not language models, run by public code, as a checker; and smaller fixes in
  the SeoulTech and Design Theater cases and ACC-14. Fresh agents ran the cost-seen check with a static keyboard hit
  and the no-tree desktop check with controls that cannot take focus, three runs each (`docs/format.md`). Every run
  made the keyboard fix a do, but one made two autocomplete fields wait on the owner's answer to a question that
  concerned one of them; the cost-seen rule now puts a doubt only the owner can settle beside the do as a question,
  never as a reason for later, and splits a proposal whose parts carry different doubts, and three new runs passed.

### Checklist and lessons impact

- **Checklist:** questions 8 and 10 change what they measure: question 8 compares a simulated user's steps and
  success with people's task by task, not only in total; question 10 adds whether a count's test fails, or prints
  how many, when it reads fewer of the pages or views the jobs reach than it should. Questions 1, 2, 3, 5, 6, 7 and
  9 gain Evidence lines, a trade-off (questions 3 and 7) and lessons from the new cases; what they measure is
  unchanged.
- **New lessons:** ACC-17, ACC-18, ACC-19, ACC-20, BLD-24, BLD-25, BLD-26, BLD-27, JDG-15, SIM-5, SIM-6, JOB-14,
  JOB-15, VIS-1 and VIS-2.
- **Changed lessons:** ACC-5, ACC-6, ACC-9, ACC-11, ACC-14, BLD-8, BLD-15, JDG-3, SIM-1, JOB-1, JOB-2, JOB-3 and
  JOB-11. JOB-1 widens to tests that a task ends in the right state and to keys, and gains TUINaut, tagged
  "Checked against people: model" (it was "none"); SIM-1 narrows to how much the tasks cost.

## 2026-11-28 — native apps and the first use

- **Why:** the checklist route ran on tallyterm, a native desktop app (Rust, iced 0.14: no web
  page, no stylesheet, no accessibility tree), and its coordinator sent four notes: before the
  run, after it, after the owner's first use of the built app, and after a night of looks reworked
  from reference photos. The maintainer's own project: a single case, never independent evidence.
  The agent that ran the route had to choose a stand-in at almost every Check, and the owner's
  first use found seven faults that no count had caught.
- **Cases:** none; tallyterm came in the entry below (the first desktop case; the others study
  web pages, two of them mobile app screens).
- **Measuring notes:** a "Not a web page" note says what a page and a running page are in a
  desktop app (a window, panel or view; a headless render or the toolkit's own test driver), where
  the colour pairs come from without a stylesheet, the keyboard proxies of a native toolkit, and
  what question 3 reports when the toolkit exposes no accessibility tree; it never lets a web page
  or a toolkit with a tree skip its checker. The report's "Running page" line gains "rendered
  headless".
- **Procedure:** a first review that meets an owner's earlier "not now" in a decisions log names it
  beside the recommendation, which still follows the cost seen. The checklist report gives, after
  its Path and interface lines, one table of the eleven marks and one line per proposal. A new last
  step after the build lists what to watch for in the person's first use. The step 1 prompt and `llms.txt` allow a local
  checkout at the same commit.
- **README:** its first lines say what the collection is not, and what to use for the design
  itself; "Known gaps" says the only desktop case is the maintainer's own.
- **Before release:** fresh agents ran the new items that could make an agent skip a checker,
  remove a control or defer a fix, and the cost-seen check again, on prepared samples, three runs
  each, until each passed three of three (details in `docs/format.md`, "Behaviour checks"). One harm was found in unreleased wording and fixed: on an
  app whose toolkit exposes no accessibility tree, an agent deferred every fix the project could
  make until the toolkit gained one. No correction entry: no released wording did harm. New items that only bound a new
  measurement (pairs of states, a command line in scope, a phone's weight, steps after a stated pick, session
  logs a project forbids) remove nothing a project has; they wait for the next round.

### Checklist and lessons impact

- **Checklist:** questions 1, 2, 3, 4, 5, 6, 8, 9 and 11 change what they measure. Question 1's walk
  records where the keyboard focus is after each step when the job goes on by typing. Question 2
  adds states reached from another state, a crash log, and bounds read from the layout at the
  person's sizes and the extremes. Question 4 first reads the project's own contrast test.
  Question 6 adds, where a decisions log exists, whether each control was asked for, and labels
  read cold by a fresh reader. Question 8 says whether a command line counts as the interface.
  Question 9 adds a detail design of a whole daily screen before the build, choice pages that
  check themselves, weighs "opens on a phone" only where the person uses one, and names the
  source it used where the project forbids reading session logs. Question 11 also triggers on a
  page rebuilt in place. Questions 3 and 5 change for interfaces no browser draws
  only: question 3 reports a toolkit with no accessibility tree as a gap with failures read from
  the code, and question 5 takes the native keyboard proxies; on a web project both measure as
  before.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-28 — tallyterm, the first non-web case

- **Why:** the coordinator of tallyterm, the maintainer's own desktop app for agent sessions (Rust, a toolkit that
  draws its own pixels), sent four notes over a week: first impressions of the checklist before running it, what held
  after the route ran, what the owner's first use of the redesign broke, and a night of looks rebuilt from photo
  references. The maintainer's own project, a single case, never independent evidence; every number comes from the
  project's records, archived privately, and where a note and a record differed the record was followed.
- **Cases:** tallyterm, new, with its evidence file: the first case here that is not a web page; its Context maps,
  question by question, what the route met.
- **Kept:** every other case and lesson as it stood.

### Checklist and lessons impact

- **Checklist:** no question changed by this entry; the checklist's wording for apps that are not web pages comes
  in its own update.
- **New lessons:** BLD-15, BLD-16, BLD-17, BLD-18, BLD-19, BLD-20, BLD-21, BLD-22, BLD-23, ACC-16,
  JOB-12, JOB-13 and JDG-14, from the tallyterm records, each weak and
  never counted toward strength.
- **Changed lessons:** BLD-14 and JOB-2 (an Against limit from tallyterm); BLD-12 and JOB-2 reworded where new
  records matched their text, with no change of meaning.

## 2026-11-21 — karpathy sync and studio-go items

- **Why:** two inputs. The sibling collection karpathy-ideas, whose way of working this one follows,
  changed its procedure on 2026-11-15 and 16 after real revisits: it removed size limits that led
  agents to cut lines that drive behaviour, graded gaps by the cost seen in the project, and
  added a way to take out an applied rule nobody followed. We adapt those procedure changes here;
  none of its ideas becomes content. And studio-go's coordinator sent eight things learned on its
  interface in the week after the build: the maintainer's own project, a single case, never
  independent evidence.
- **Cases:** studio-go updated from its records of 2026-11-16 to 21 (a new evidence section,
  "After the build").
- **Rules:** no byte cap on any file of this repository any more (`AGENTS.md`, `checklist.md`,
  `llms.txt`, `lessons/index.md`, lesson pages); each build prints the sizes instead, `llms.txt`
  stays lean by choice, and a change that takes lines out of a file loaded at start names the
  behaviour each line drove and gets a behaviour check. No correction entry: the caps limited this
  repository's own files, and no question, measuring note or prompt released by then told a
  project to cut a file by size (the job cap of question 1, the one cut a project could take from
  us, is already corrected).
- **Procedure:** a recommendation gives what the change prevents in the project (a cost its own
  history or records show, or a measured failure against a standard) and what it costs the owner
  each week; with no cost seen, later or skip. On "Apply what you recommended" the agent first
  drops any "do" it would not defend if the owner pushed back, never because a check may fail. A
  revisit re-measures only what may have changed and gives the rest one line, "unchanged since",
  and offers an applied rule nobody followed two ways, retire it or apply it again; the record
  and the field-report form gain `retired`. Step 1 also reads the agent files the sessions load,
  user-level ones included, and the session logs; measuring subagents' findings go to a file
  before any choice or compaction.
- **Before release:** fresh agents ran the new procedure on prepared samples, three runs each, until
  each check passed three of three (four rounds for recommending by the cost seen; details in
  `docs/format.md`, "Behaviour checks"). Two harms were found in unreleased wording and fixed: an
  agent deferred a field with no label because no checker had counted it, and an agent labelled a
  field outside its proposal to make the proposal's check pass. A fresh fact-check of the case
  update found that the owner had seen a style sample alone before the build, so the new lessons
  and question 9 ask for the output beside its alternative, not a sample alone.
- **Kept:** every question's existing Check; the new parts are added beside them.

### Checklist and lessons impact

- **Checklist:** questions 2, 6 and 9 change what they measure: question 2 adds whether each preview or
  lab goes through production's code (and the test that says so) and whether each time or size a
  page states comes from the item; question 6 adds where suggestion controls get their suggestions; question 9
  adds the pages agents make for a person's decisions (options and words, one file for a phone)
  and whether the person saw a sample before a build only their eye can judge, read from the
  agent files and session logs too. Question 5 changes only in its Evidence (what a look at rendered pages
  found that no rule test stated) and question 10 only in a Provenance word, which keeps a closed item
  closed. The procedure changes above apply to every route.
- **New lessons:** BLD-12, BLD-13, BLD-14, from the studio-go records, each `[ours]` and weak.
  Declined as lessons (kept as checklist wording and in the case): fixed suggestion chips (one
  remark of the owner's, no use counted), the borrowed estimate (one fault), and one job in one
  flow (already foreseen by question 1 and two job lessons).
- **Changed lessons:** none.

## 2026-11-15 — studio-go suggestions

- **Why:** studio-go's coordinator read the checklist as someone starting a redesign and sent
  suggestions from the end of its build: every job walked at the mock's counts and every plan item
  was built, yet the owner's first use, a check against the owner's expectations and the first real
  run found what no test asked. The maintainer's own project: a single case, never independent
  evidence.
- **Cases:** studio-go updated from its records at the end of the build (the job walk held, what
  went wrong since).
- **Kept:** every question's existing Check; the new parts are added beside them.

### Checklist and lessons impact

- **Checklist:** questions 2, 6 and 11 change what they measure: question 2 adds each job's last
  run against the real backend and whether the pages say that a job started, where it is, that it
  ended and why it failed; question 6 adds a count of internal names, file paths and raw errors on
  rendered pages with real data; question 11 is new (what a redesign would remove, before an old
  page is deleted). Questions 1 and 7 gain a trade-off line only; three lines at the top say which
  questions come first. Question 10 changes only in its Evidence and Provenance (the job walk held
  through the build), which keeps a closed item closed.
- **New lessons:** JOB-8, JOB-9, JOB-10, JOB-11 and BLD-11, from the studio-go records, each
  `[ours]` and weak. One candidate was declined: that a rule checked on templates passes while
  rendered pages with real data break it (the records do not show which names came from data);
  question 6's measuring note takes the rendered route instead.
- **Changed lessons:** JOB-2 (its "Against" line: the owner has now used the build); ACC-4
  reworded only (a stock phrase matched a newly archived record), meaning unchanged.

## 2026-11-15 — reopen rule

- **Why:** behaviour runs of the revisit disagreed on whether a reworded checklist question
  reopens an item the owner skipped: one of three runs reopened it, two kept it closed.
- **Rules:** a reworded question or lesson reopens a closed item only when what it asks of this
  item changed: the item would now be measured differently (a new or changed Check, measuring step
  or threshold, comparing the Check and its measuring note old and new). A rule on how to carry out
  the proposal once adopted, new wording, links, Evidence, Ask or Trade-offs keep the item closed.
  The agent says what changed, old and new, reading the old text at the commit the record names. Stated in "Revisit" of
  `docs/applying-lessons.md`, in its revisit report template, in `llms.txt` and in
  `docs/try-it.md`.
- **Kept:** the other reasons to reopen (a proven item's check fails, a new lesson, a matching
  correction, a changed measurement) and the rule on an owner's choice.

### Checklist and lessons impact

- **Checklist:** no question changed; the revisit rules above.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-15 — one review prompt

- **Why:** the owner asked that one step do both the first review and every later update. Until
  now each route had a step 1 prompt for the first review and a separate, much longer step 3
  prompt for the revisit, and the details of each step lived in the prompts.
- **Rules:** step 1 of each route is one short prompt that serves the first review and every
  revisit. `llms.txt` routes it by the project's record (`docs/interface-review.md` or
  `docs/interface-lessons-review.md`): no record, a first review that measures, proposes and changes
  nothing; a record, a revisit that reads `corrections.md` first, then the newer log entries, and
  proposes only what is new, what was left for later and what stopped holding. The agent says in
  one line which path it took and why. The old step 3 headings stay and point to step 1.
- **Rules:** the agent downloads the files into a temporary folder, reads them whole from disk and
  deletes the folder when done: a fetch tool may summarise a page and drop parts.
- **Rules:** step 2 is a short prompt ("Apply what you recommended", "Apply proposals 1, 3 and 5",
  "Apply none; write the record"); how to apply moved to a new "Apply" section of
  `docs/applying-lessons.md`: one proposal at a time on a branch, stop at the first failing check
  and report, write the record once the owner has chosen.
- **Rules:** the report and record formats are templates with a "Path" line, a trade-off line per
  proposal and, new, a revisit report. Closed items stay closed: a skipped or declined proposal
  returns only for a new or changed lesson or question, a correction that matches it, or a changed
  measurement, and the agent says which; an owner's choice that differs from a lesson is recorded
  with its date, reason and the owner's words.
- **Kept:** nothing an earlier step 1 or step 3 prompt relies on was removed; behaviour checks ran
  an old step 3 prompt against the new files.

### Checklist and lessons impact

- **Checklist:** no question changed; "How to run" now starts from the review prompt's routing and
  points to the "Apply" section.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-15 — no-warranty notice

- **Why:** agents apply proposals from this collection to other people's projects; the owner asked
  for a plain statement that it comes with no warranty and that the user chooses each change.
- **Added:** a no-warranty paragraph at the top of the README's "Try it", above both routes, and a
  line right after the summary in `llms.txt`, written by the build so it cannot drift; a test checks
  both. The checklist carries no copy.

### Checklist and lessons impact

- **Checklist:** none.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-15 — provenance and behaviour checks

- **Why:** a size limit nobody had measured travelled from one project's test into a published
  checklist and shipped instructions, and agents then cut text until the number held. Every
  threshold we publish now says where it comes from.
- **Rules:** each threshold, cap, default or "may not rise" rule in the checklist carries a
  "Provenance:" line: its source, its evidence level (a published case, others' measurement, a
  standard or vendor guidance, our single case, or our guess), what it prevents and how it fails
  when applied blindly. The validator refuses a Check that holds a number or a cut, cap or forbid
  word without one. The repository's own limits (file sizes, the strength cap, the "may be
  outdated" age) get the same in `docs/format.md`; most are guesses from sibling projects and say
  so.
- **Rules:** every checklist item that tells an agent to cut, cap, remove or forbid was applied by
  a fresh agent to a small prepared sample before release, looking for the intended effect and the
  named harm; the results are summarised in `docs/format.md`.
  Three did harm and were reworded: the default job list no longer stops at ten jobs, a template
  that no checker can read gets its failures listed as candidates instead of nothing, and a colour
  pair below the contrast target is a gap to fix, not a question of look. They are the first entry
  of the new `corrections.md`.
- **Rules:** the checklist guides rather than imposes: each question adds "Ask" (questions for the
  project) and "Trade-offs" (what it costs and when not to apply it), names its cases by link, and
  proposals are options for the owner, the one-word recommendation being the agent's suggestion.
- **Rules:** `corrections.md` lists what we published wrong, between which dates, how to recognise
  it in a project and what to propose to its owner; every revisit reads it first.
- **Rules:** in the review records, every open or waiting item has an owner and a due date, and the
  revisit lists the ones past their date first.

### Checklist and lessons impact

- **Checklist:** every question (Ask, Trade-offs and linked cases; provenance lines on questions 1,
  4, 9 and 10; questions 1, 3, 4, 6 and 10 reworded after the behaviour checks). A revisit checks
  the first entry of `corrections.md`.
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-15 — studio-go process update

- **Covered:** the maintainer's own case (studio-go) after the first night of building its redesign:
  the coordinator's review of that night and the build's records at that point. It stays `ongoing`
  and, as the maintainer's own, lifts no lesson's strength.
- **Changed:** the case and its evidence file gain a round 2 build section: the job counts before,
  at the review and against the completed mock; the rail drawn by the server so the walk, which runs
  no scripts, can count it; old pages kept answering inside the new frame until each lane lands;
  the stops to ask that file lists caused; status lines that guessed their effort; and what is
  still unproven (the owner has not used the build). The picked mock's counts in the older table are
  now marked as those of its thin version.

### Checklist and lessons impact

- **Checklist:** none.
- **New lessons:** JOB-7; BLD-9, BLD-10.
- **Changed lessons:** JOB-2 (its ceilings held through a build and refused one change), JOB-3 (no
  newcomer has walked the build either).

## 2026-11-15 — outside review fixes

- **Rules:** a case is checked against `people` only when the source reports the results of
  people's checks (users, experts or raters measured); an author judging their own work, or a team
  that reviews output without reporting what it found, is not people. Two seller cases and the
  maintainer's own case were re-tagged, and the lessons resting on them re-tagged in turn.
- **Rules:** each case has a short `label`, used for it in every generated list, on the lesson
  pages, the checklist and the docs, so one case no longer appears under several names. The
  validator now also fails when a log entry's impact part names a lesson its changes file does not
  list.
- **Changed:** wording an outside reviewer flagged before the first publication (titles that stated
  a seller's claims as fact, counts written loosely); the evidence file of the maintainer's own case
  drops details that only the private project can check.

### Checklist and lessons impact

- **Checklist:** questions 1, 2, 3, 4, 5, 7, 8, 9 and 10 (cases named by their labels; question 3
  says how many pages the fixes left clean).
- **New lessons:** none.
- **Changed lessons:** ACC-3, ACC-5, ACC-6, ACC-7, ACC-10, JDG-5, JDG-7, JDG-8 (ACC-5 to medium, since no
  cited case tests checker-clean pages with people; the others in wording or link text).

## 2026-11-15 — tips from sibling collections

- **Rules:** the "Checked against people" tag now tells apart what checked the evidence when no
  person did: `yes` (people's results), `partly` (people's results for part of the claim),
  `checker` (deterministic checks only, such as axe or a scripted walk), `model` (model judges or
  simulated users only) and `none` (only the author's account). Before, a lesson resting on axe and
  one resting on a model's rating both read `no`, and a lesson resting on one engineer's own
  judgement read `partly`. Every lesson was re-tagged from its cited cases and a fresh reviewer
  checked the re-tags; a tag now needs a cited case checked against that ground.
- **Changed:** the file every agent loads first (`AGENTS.md`) keeps only what every session needs;
  the case, lesson and generated-file formats moved to `docs/format.md`. The checklist is shorter
  (one measurement per Check), its report and record formats moved to the apply-routes page, and it
  now asks that a project keep its job walks as a test rerun on every change. The README says what
  the collection covers today and what it does not yet.
- **Added:** "Related view" lines from the sibling collection karpathy-ideas where a lesson and an
  idea clearly say the same thing or the opposite.

### Checklist and lessons impact

- **Checklist:** every question (shorter Checks; question 10 asks for the job walk as a test).
- **New lessons:** none.
- **Changed lessons:** BLD-1, BLD-2, BLD-3, BLD-4, BLD-5, BLD-6, BLD-7, BLD-8, ACC-1, ACC-2,
  ACC-3, ACC-4, ACC-6, ACC-11, ACC-12, ACC-13, ACC-14, ACC-15, JDG-4, JDG-5, JDG-6, JDG-12, JOB-1,
  JOB-2, JOB-4, JOB-5, JOB-6 (the people tag).

## 2026-11-14 — checklist and apply routes

- **Added:** the checklist an agent runs on a project before and after an interface change: ten
  questions, each with a Check an agent can run (the jobs and what each costs in screens and
  clicks, whether the jobs finish, checker violations, contrast pairs, what the checker cannot
  see, controls and consistency, model judges and simulated users checked against people, the
  agents' own build and fix loop, and the counts that may not rise). It asks for no judgement of
  look or taste. Its report gives each answer with its measurement, a baseline file for every
  count so a revisit can compare, and proposals each marked do, later or skip with a reason.
- **Added:** two routes to apply the collection, as in the sibling collection ai-migrations:
  before an interface change, run the checklist; learning from the lessons, compare how agents
  build and check interfaces in a project with the lessons. Each has paste-ready prompts for
  review, apply and revisit (README "Try it", `docs/applying-lessons.md`). The field-report page,
  the form and the "How to use" part of llms.txt now cover the checklist.
- **Tried:** a read-only dry run of the review step on the maintainer's own project, static checks
  only; where a Check could not run without a running page or was unclear, the checklist now
  says so. The dry run is the maintainer's own project and is not evidence for any lesson.

### Checklist and lessons impact

- **Checklist:** every question is new (questions 1 to 10).
- **New lessons:** none.
- **Changed lessons:** none.

## 2026-11-14 — first ten cases

- **Covered:** seven new cases, which bring the collection to ten: Anthropic's planner, builder and
  grader harness for long-running app builds (a seller's account; Anthropic is its author); GitHub's
  accessibility agent (a seller's account); two heuristic reviews by models compared with experts,
  one where GPT-4 covered more of a reference list than pooled experts and one where GPT-4o found a
  fifth of the experts' issues, so the cases disagree and the lessons say so; a study of
  accessibility in pages written by code models against human code; a study of model-written
  accessibility repairs, read with its code repository; and a benchmark of per-criterion audit agents
  scored against expert audit reports. The maintainer's own studio-go case was updated in place from
  the project's written answers (still ongoing; never independent evidence).
- **Added:** two lesson pages, build loops and accessibility; new lessons on the model-judges and
  measuring-jobs pages. Where two writers proposed the same claim, one lesson cites both cases.
- **Rules:** two `measures` values, `issue-coverage` (the share of a reference list of issues found)
  and `run-stability` (how far repeat runs agree), so `sameness` means design homogeneity only; the
  heuristic-review and audit cases were re-tagged with them. New units (rate, sprint, iteration,
  feature, sentence, row, platform, operation); a number after "severity" is a level; Kimi and Gemma
  versions form families; the copy check skips the `models:` and `tools:` values, which are exact
  names by rule.
- **Sceptic pass:** a fresh reviewer read every lesson against its cases. It moved three people
  tags to partly (an author's view, not a result) and two model-ability tags to yes, and narrowed
  the lesson on what a model misses in heuristic reviews: the experts led on user control in both
  studies, while on efficiency GPT-4 covered more than the experts, so the split now names that. It
  also dropped one prescription no case states and added counter-evidence or limits to nine
  "Against" lines.

### Checklist and lessons impact

- **Checklist:** none yet; it comes after the first ten cases.
- **New lessons:** BLD-1, BLD-2, BLD-3, BLD-4, BLD-5, BLD-6, BLD-7, BLD-8 (new page build loops);
  ACC-1, ACC-2, ACC-3, ACC-4, ACC-5, ACC-6, ACC-7, ACC-8, ACC-9, ACC-10, ACC-11, ACC-12, ACC-13,
  ACC-14, ACC-15 (new page accessibility); JDG-5, JDG-6, JDG-7, JDG-8, JDG-9, JDG-10, JDG-11,
  JDG-12, JDG-13; JOB-4, JOB-5, JOB-6.
- **Changed lessons:** JDG-1 (two heuristic-review cases join its comparison with people), JDG-3
  (the same prompt lost coverage on other models), JOB-2 (its baseline came after the first round),
  JOB-3 (no newcomer has walked a mock), SIM-1 (a newcomer agent on a live demo took more clicks).

## 2026-11-14 — pilot

- **Covered:** three cases, one of each type: a study that compared people with LLM agents
  walking through the same tasks (Synthetic Cognitive Walkthrough); a benchmark of generated
  interactive pages scored by a multimodal model judge and checked against human experts
  (ArtifactsBench); and the maintainer's own redesign of studio-go's web interface with agents,
  measured as clicks and screens per job (marked maintainer-own: never independent evidence, never
  counted toward a lesson's strength).
- **Added:** the case format (case type, what AI did, what was measured and against whom), the
  scripts adapted from the sibling collection ai-migrations (validator, build, copy check and the
  validator's tests), the first lesson pages, and the evidence file that is the public source of
  the maintainer's own case.
- **Not yet:** the checklist; it comes after the first ten cases, and the validator skips its rules
  until `checklist.md` exists.

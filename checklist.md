# Interface checklist: measure before and after a change

Questions an agent answers about a project's interface before a change made with AI, and again
after it. The questions guide; they impose nothing: what applies is for the project's owner to
decide. Each has a **Check** (one measurement an agent runs), an **Evidence** line (what the cases
show, in our words, with links; "ours" marks our inference), **Ask** (questions for this project),
**Trade-offs** (what it costs, and when not to apply it), a **Provenance** line for each threshold
or rule (its source and evidence level: a published case, others' measurement, a standard or
vendor guidance, our single case, or our guess; what it prevents; how it fails when applied
blindly) and the **Lessons** behind it (`ACC-5`: lesson 5 on the accessibility page; listed in
[lessons/evidence.md](lessons/evidence.md)). Every answer is a count, a file or a command's output.
No question asks which look is better: taste stays with a person.

Where to start: questions 1 and 2 come before any design work, and question 11 before a redesign
deletes, replaces or rebuilds a page; the others measure the interface as it stands and again
after each change.

How to take each measurement (tools, the static route, server templates, examples) is in the
[measuring notes](docs/applying-lessons.md#measuring-notes); read the note of a question before
measuring it. Each Check says "static" (read from files: code, records, history, logs) or "running
page" (needs the served interface: a browser or an HTTP client); without a running page, take the
static route the note gives and mark the answer "static". For a
desktop or other interface no browser draws, read "page" and "running page" as the note
[Not a web page](docs/applying-lessons.md#measuring-notes) says (a window, panel or view; a
headless render or the toolkit's own test driver).

Cases named below, each by its label (all in [index.md](index.md)): [Agentic audit][],
[Anthropic harness][], [ArtifactsBench][], [Brazil heuristic review][], [Concordia repair][],
[Design Theater][], [GitHub a11y agent][], [ScreenAudit][] and [TaskAudit][] (Android apps),
[SeoulTech design system][], [TUINaut][] (terminal apps), [UCI code study][],
[UW heuristic review][], [UW walkthrough][], and the maintainer's own projects [studio-go][] (a
web app) and [tallyterm][] (a native desktop app), never independent evidence.

1. **Which jobs does the interface serve, and what does each cost today?**
   Check: for each job, the screens, clicks or key presses and fields typed by its shortest route
   (a scripted walk on a running page, else static), and again as a newcomer walks it, written to
   a baseline file before any change; and, after each step of a job that goes on by typing, where
   the keyboard focus is (the field the person types into next, or elsewhere).
   Evidence: at [studio-go][] every agent-written rule test passed while jobs stayed long; its job
   walk became a test with a committed baseline, taken only after the first round of changes. In
   the [UW walkthrough][] models finished more tasks in fewer steps than people, so an agent's
   newcomer count is a floor, not people's cost; on terminal apps at [TUINaut][] a keyboard agent
   also pressed fewer keys than six programmers, yet ranked the tasks by cost much as they did.
   There, apps that coding agents built from a spec passed most of the originals' end-state checks
   and still cost an agent user more reasoning in every stack and setup. At [tallyterm][] the walk
   test passed a job whose click left the keyboard focus off the terminal the person typed into
   next; the owner found it in the first use.
   Ask: which jobs do the docs, the navigation and the tests name, and does the owner know others?
   Trade-offs: a scripted walk costs set-up; a static count is a floor for multi-step flows. Not
   needed for a change that touches no job. A count that does not move can hide a gain or a loss
   in finding: where a fold hides a control, also record whether a newcomer found it and how many
   folds it opened ([studio-go][]: a form rewritten in words kept its clicks).
   Provenance: a baseline before any change — our single case ([studio-go][]: taken after its first
   round, whose effect then could not be shown). Prevents: a change whose effect cannot be shown.
   Applied blindly: a baseline of only some jobs leaves the rest unmeasured; list every job. The
   focus after each step — our single case ([tallyterm][]). Prevents: a job whose clicks all count
   and whose typing goes nowhere. Applied blindly: a focus check on steps no typing follows; record
   it only where the job goes on by typing.
   Lessons: JOB-1, JOB-2, JOB-3, JOB-5, JOB-11, JOB-14, SIM-1.
2. **Do the jobs finish, end to end, in the running interface, and do the pages say so?**
   Check: per job of question 1: whether a passing test drives it from start to finish (no test,
   a failing test, or one that does not run, by name); its last run against the real backend
   (date, who, result; "simulated only" is a partial gap); and, on a running page, which of four
   moments a page the user is on states (that it started, where it is, that it ended, why it
   failed), each yes or no with the text and the page, as moments stated of moments; for each
   preview, lab or sample page that shows what the product will make, whether it goes through
   production's code (the test that says its request equals production's, by name, or none); and
   for each time or size a page states about an item (an estimate, a count of its parts), whether
   it is computed from that item. For each kind of state a person switches between (looks,
   layouts, modes): whether a test reaches each state from another one in the same running
   instance, not only from a fresh start, and how it keeps the number of switches bounded; whether
   a fault that ends the program (an app's exit, a server's crash, a script error that stops a
   page) leaves a log someone can read after; and, where the layout can be read (a
   toolkit's layout tree, a browser's element boxes), whether a test finds every view inside its
   parent and no clipped words, for every theme at the person's real window sizes and the
   extremes, and prints how many views it leaves out.
   Evidence: in the [Anthropic harness][] a solo build looked finished while its core feature
   failed; a grading agent that drove the app against agreed criteria caught specific bugs. A
   build that passed its per-feature tests still kept a workflow the screen never explained (ours:
   walk whole jobs after the grader passes). In [Design Theater][] briefs that only implied
   status, undo or error recovery got almost none of them from four of five generative tools. At
   [TUINaut][] a task counted as done only when checks of its end state (shell, files, screen)
   passed, whoever acted. At [studio-go][] every job's walk passed on a demo
   with a simulated engine; a change's first run for real failed twice and the queue called both
   failed jobs finished; the owner's expectations, checked line by line, held in 16 of 52 lines.
   Later there, labs drew other than a new video would three times, found by model readers and
   not by the tests, and a new video's page stated a finish about 19 hours away for a run of about
   5 hours by the repaired estimate, its time borrowed from another, longer video. At
   [tallyterm][] the app exited while the owner picked one look after another: each look's test
   started fresh, and the windowed build kept no panic text, so the fault left nothing to measure
   until a walk through every ordered pair of its 16 looks in one instance reproduced it. There,
   screenshot tests at one default size showed none of the parts out of bounds that a test reading
   the layout tree later found at the owner's sizes and the extremes; that test first left out
   1,078 of its 3,386 views, and said so.
   Ask: does each job's test run on every change, who wrote its criteria, and when did each job
   last run for real? Which pages preview the product's output, and which state a time? Which
   states does the person switch between, and at which window sizes?
   Trade-offs: whole-job tests run slower and break more often than unit tests; a real run may
   cost money, GPU time or the owner's data: run it where the project allows, else ask the owner.
   Provenance: the four moments — standard or vendor guidance (Nielsen's usability heuristics 1
   and 9: visibility of system status; help users recognise errors, diagnose them and recover) and
   our single case ([studio-go][]); "simulated only" as a partial gap — our single case. Prevents: a
   job that passes on a stand-in and fails for real, or ends or fails with nothing on the page
   saying so. Applied blindly: a paid or destructive real run made only to close the gap, or a
   status message added to every page; propose the run to the owner, and count a moment stated on
   any page the user is on. A preview through production's code, and times computed from the item
   — our single case ([studio-go][]: three lab findings in two packages; one borrowed estimate).
   Prevents: a person judging or planning by something the product will not do. Applied blindly: a
   preview made to wait for every production step it does not show, or an estimate dropped
   because it is not exact (an estimate that says it is one is still from the item). Each state
   reached from another, bounded by one walk through every ordered pair once (n × (n − 1)
   switches: 240 for 16 looks there, about 25 seconds), a crash log, and bounds read from
   the layout at the person's sizes and the extremes with a count of what is left out — our single
   case ([tallyterm][]); where every pair is too many, each state reached from at least two
   others, the default and the heaviest among them — our guess. Prevents: a fault in the change
   between states, or at a size nobody drew, found only in use, and an exit that leaves no
   evidence. Applied blindly: a pair walk so long that nobody runs it (bound it as above, and say
   how long it takes), or a bounds test read as covering every size while it skips some (its count
   of what it leaves out is part of its result).
   Lessons: BLD-1, BLD-8, BLD-13, BLD-27, JOB-1, JOB-8, JOB-9, JOB-15.
3. **How many accessibility violations does an automated checker find, by page and by rule?**
   Check: a named rule checker's violations by page, rule and impact, on every page and state the
   jobs reach (running page; static route in the note), written to a baseline file; where the
   toolkit gives the platform no accessibility tree, that fact and the failures read from the code
   instead (the note "Not a web page" says how).
   Evidence: model-written fixes in [Concordia repair][] lowered axe's count on most pages but left
   only about a quarter of pages clean, and some broke other rules (duplicate IDs, ARIA hiding
   focusable content). In the [UCI code study][], asking models for accessible code added
   attributes that broke other rules. The [GitHub a11y agent][] post quotes a fix rate without
   defining it. At [tallyterm][] no checker could run: its toolkit, iced 0.14, gives the
   platform no accessibility tree.
   Ask: which checker and version does the project already run, and on which pages and states?
   Trade-offs: a checker sees only part of what fails (question 5), and a total can fall while one
   rule rises. Failures read from code without a checker run are listed apart from its count; each
   is still a cost seen for the recommendation (How to run, step 7). A count can hold false alarms:
   on live Android apps Groundhog, a crawler that tests focus and activation, raised far more than
   agents running the tasks ([TaskAudit][]), while on Android screens axe and the platform's Scanner
   flagged fewer of the elements experts found clean than a model did ([ScreenAudit][]). A
   checker's violation stays a cost seen unless a person or a second check rules it out.
   Lessons: ACC-2, ACC-3, ACC-4, ACC-13, ACC-17, ACC-19.
4. **How many text and control colour pairs fall below the contrast target, in each theme?**
   Check: first, what any contrast test the project runs checks (which colours as words and which as
   marks, at which ratio, in which themes); then the colour pairs below the WCAG contrast target,
   per theme and state, computed from the design tokens and stylesheets (static), written to a
   baseline file.
   Evidence: in the [UCI code study][] contrast made up most checker violations, and pages
   rewritten by models had fewer than the human code on average, not in every project. Counting
   pairs from the tokens is ours: it reaches themes and states a page checker never rendered. At
   [tallyterm][] its contrast test passed while 73 of 216 text pairs were below 4.5:1: it held
   the colours the views drew as words to 3:1, the target for marks, and left one text colour
   out.
   Ask: which themes and states ship, and is a brand colour behind a failing pair?
   Trade-offs: "possible" pairs no selector combines are not failures today.
   Provenance: 4.5:1 for normal text, 3:1 for large text and for control bounds and focus — standard
   or vendor guidance (WCAG 2.2, success criteria 1.4.3 and 1.4.11, level AA). Prevents: text and
   controls people with low vision cannot read. Applied blindly: AA read as enough where a project
   promises more; a failing pair deferred as a matter of look, when it is a measured gap (propose
   values that pass; the owner picks among them). Reading the project's own test first — our
   single case ([tallyterm][]). Prevents: a green test taken as proof of what it never checks.
   Applied blindly: the project's test trusted in place of the count; it is read to say what it
   covers, and the pairs are counted either way.
   Lessons: ACC-1.
5. **What can the checker not see here, and who covers it?**
   Check: per job, the keyboard traps and the controls a keyboard-only walk does not reach (running
   page; static proxies in the note, a native toolkit's among them), with each high-risk widget
   listed for a person.
   Evidence: a checker-clean page is no proof it works for disabled users: rates count every
   violation alike, and checkers miss ARIA meaning and keyboard use ([UCI code study][],
   [GitHub a11y agent][], [Agentic audit][]). There, one browser agent per WCAG criterion found
   more of the expert-reported failures than axe-core and both keyboard traps the batch models
   missed; its extra findings were never settled by a person. On Android, agents that ran the
   tasks by way of a screen reader found errors that show only in use (unreachable, dead or silent
   controls), which static checks mostly missed ([TaskAudit][]), and a model reading the screen
   reader's output found about twice the expert-listed errors of the platform's checker, with more
   false alarms ([ScreenAudit][]). The [GitHub a11y agent][] keeps off high-risk widgets. Rule tests leave gaps outside accessibility too: at [studio-go][], with its
   rule counts falling, a model's look at the rendered pages found a column that scrolled sideways,
   grey squares with no frame and a button far from its pair, which no rule test caught. At
   [tallyterm][], a desktop app, none of its 132 Settings controls could be reached by keyboard:
   Tab moved no focus, which the native proxies (does Tab move it at all) showed and no checker
   could.
   Ask: which widgets are custom (drag and drop, grids, comboboxes, editors, canvas), and who tests
   them with a keyboard or a screen reader?
   Trade-offs: a scripted keyboard walk finds traps, not whether a screen-reader user understands
   the page.
   Lessons: ACC-5, ACC-7, ACC-8, ACC-10, ACC-11, ACC-15, ACC-17, ACC-18.
6. **How many controls does each page carry, and do the pages agree?**
   Check: per page, the interactive controls shown and those behind a fold, the style values and
   controls that bypass the design tokens and shared components, and the internal identifiers,
   file paths and raw error chains shown on the pages a job reaches (a running page with real
   data; the other counts static, firmer on a running page), written to a baseline file; for each control that offers suggestions (chips, examples,
   defaults), where its suggestions come from: a fixed list, the user's own recent input, or a model;
   where the project keeps a decisions log, each control marked "asked for (entry)" or "no recorded
   ask"; and the labels that a fresh reader, given only a page's words, takes to do something other
   than what they do.
   Evidence: at [studio-go][] agents told only to fold options kept them and added controls, and a
   walk of the jobs found pages that disagreed where an audit from code and screenshots did not.
   There a check of the build found on its pages a source path, a channel id and a raw error. The
   token and component counts are ours, and so is counting names on rendered pages with real data:
   such names come from data and error paths, which a template read does not show. Later there the
   owner asked whether fixed suggestion chips, the same for everyone, helped anyone, and they gave
   way to the owner's own recent wishes; neither kind was counted in use. At [tallyterm][] the
   decisions log showed no recorded ask for 8 of 27 labelled Settings items, and the current look,
   labelled "Today" (the builders' word for it beside the new ones), passed every count and meant
   nothing to the owner when first used. At [SeoulTech design system][] a builder model met more of
   a design system's rules when it installed checked components than when it read style guides,
   judged by the same model from the code; the rules shown on its sample card are mostly sizes and
   colours, which a script reads from the rendered page (ours: count those by script, not by a model).
   Ask: which job does each control serve, and which serve no job the owner listed? Is a fixed
   suggestion ever picked? Does a decisions log record who asked for each control?
   Trade-offs: fewer controls can cost a job more clicks, and a fold hides a control from
   newcomers. A control that serves no listed job is the owner's to decide, not a cut. A fresh
   reader costs one model call or a person's minutes per page.
   Provenance: "asked for" or "no recorded ask", and labels read cold — our single case
   ([tallyterm][]). Prevents: controls kept or labels written only because the builders know why.
   Applied blindly: "no recorded ask" read as a reason to remove; it never is by itself: it puts
   the control among the questions for the owner (in question 11's list when a redesign is
   planned), and the owner decides (a log can miss an ask made aloud).
   Lessons: JOB-4, JOB-6, BLD-25, JDG-15.
7. **Where a model rates, reviews or grades the interface, was it checked against people?**
   Check: for each place a model scores, reviews or grades the interface, the set of items both it
   and people rated: its size, their agreement, and the judge version it was measured on (static).
   Evidence: [ArtifactsBench][] chose its judge by agreement with experts, measured on a subset;
   screenshots and code together agreed with experts more than either alone.
   [UW heuristic review][] and [Brazil heuristic review][] split on a model's coverage of expert
   issues (above pooled experts in one, a fifth in the other); both saw non-issues raised and
   cross-screen problems missed. In the [Anthropic harness][] the builder rated its own work too
   kindly, and its QA agent argued real bugs away until tuned on logs. At
   [SeoulTech design system][] the model that built the screens also judged their rule
   compliance, and no person or script checked a verdict.
   Ask: who acts on the model's findings, and has a person ever rated the same items?
   Trade-offs: people's ratings cost their time; a small shared set is a start. Where the judged
   rules are values a script can measure on the rendered page (sizes, colours), the script is a
   cheaper reference for that part than people (ours). Where no model
   reviews the interface, a model review of the running screens against a named heuristic set is a
   cheap check to add (ours), if a person sorts its non-issues and problems that span screens are
   walked apart (JDG-9, JDG-10).
   Lessons: JDG-1, JDG-2, JDG-3, JDG-4, JDG-5, JDG-6, JDG-7, JDG-9, JDG-10, JDG-11, JDG-13, JDG-15.
8. **Where a model walks the interface as a user, how far do its runs agree, and with people?**
   Check: for each agent walk used as usability evidence, the runs per setup, how far repeat runs
   agree, and whether its steps and success were ever compared with people's on the same tasks,
   task by task and not only in total; where the project also ships a command line, whether it
   counts as the interface here, with the reason (static, from the walks' records).
   Evidence: in the [UW walkthrough][] models finished more tasks, in fewer steps, than people and
   voiced far fewer doubts until asked to rate confusion per screen; screens rated one at a time,
   without the walk's history, gave weak ratings that changed between runs. On terminal apps at
   [TUINaut][] a keyboard agent's success came close to six programmers' in total but matched
   theirs poorly task by task, while its key and reasoning costs ranked the tasks much as their keys
   and time did; richer screen formats gave no steady gain, and changing the setup moved its
   absolute costs. Measuring how far runs agree is ours. At [tallyterm][] a model check drove the product's command line through its
   skills; the review's brief had left the command line out, and nothing in the checklist said
   whether it counted.
   Ask: what decisions rest on the simulated walk, and could people walk the same tasks once?
   Trade-offs: repeat runs cost tokens; one run says little about the next.
   Provenance: saying whether a command line counts, with the reason — our single case
   ([tallyterm][]). Prevents: a review whose scope nobody chose. Applied blindly: a command line
   people use for their jobs left out because the review began with the windows (unsure: ask the
   owner; default, it counts when people type it to do their jobs).
   Lessons: SIM-1, SIM-2, SIM-3, SIM-4, SIM-5, SIM-6, JOB-3.
9. **How do agents here build, fix and check interface work?**
   Check: from files, history and logs (static), which items of the build loop the project has, and
   which something enforces (the list is in the note): checker failures fed back by name, a check apart from the builder, a retry
   limit, rules that send high-risk work to people, and the cost of a run; the pages agents make
   for a person's decisions (options and words per page, before and after a change; whether each
   is a single file, pictures inside, and, where the person opens pages on a phone, whether it
   opens there; whether it checks its own numbers on load; and, where the person named one example
   of a kind, whether the page covers the kind); and, for each change only a person's eye can
   judge, whether that person saw its output beside the alternative before the build started,
   and, for a whole screen they use daily, its detail design too, even after a sketch pick.
   Evidence: in [Concordia repair][] a retry loop, told only of structural failures, cost more and
   fixed no more; a [UCI code study][] loop fed a model-written violation report beat the plain
   prompt on average. [GitHub a11y agent][] runs one reviewer and one fixer, feeds its own archive
   of fixes, and saw its agent try to work round its stop rule. The [Anthropic harness][] criteria
   pulled designs toward one look, its harness cost many times a solo run, and it removed parts one
   at a time when the model changed. At [studio-go][] the owner's picks came from a short page of
   153 words, not from a page of 15,698 words with every prompt, and a mechanism three packages
   had built went after a side-by-side with its alternative, though a sample of it alone had been
   seen first. At [tallyterm][] the owner rejected a Settings screen whose counts had all improved:
   the owner had picked its sketch, but its detail design went to the coordinator alone; once the
   owner saw the detail page of another sketch, that build held. There, "different themes like
   pixelate" drew five pixel looks only, and the owner asked again for themes of other kinds;
   choice pages that measured their own drawings on load caught wrong counts before the owner
   saw them. In [Design Theater][] people rating the pages found many of five generative tools'
   concrete claims about their own design not fully built, claims about interaction most.
   Ask: what does a run cost, and what stops a loop that is not converging? Which decisions went
   to a person this month, on what pages, and what did each build cost that a sample would have
   tested first?
   Trade-offs: each added check costs time and tokens on every run. A sample costs a session before
   each such build; fewer words on a choice page can drop what the person needs to choose.
   Provenance: a retry limit as an item — published case ([Concordia repair][]: more retries cost
   more and fixed no more). Prevents: loops that spend without fixing. Applied blindly: a low
   fixed limit stops a loop that was converging; the question asks whether one exists, not its
   value. Output seen beside its alternative before the build, and choice pages counted in words
   and options — our single case ([studio-go][]). Prevents: builds undone by the first comparison, and choices the person
   cannot make from the page. Applied blindly: a sample asked for work a test can judge, or words
   cut until the options' differences are gone (keep what tells each option apart). A detail
   design of a whole daily screen before the build, a page covering the kind an example names,
   choice pages that check themselves, and "opens on a phone" weighed only where the person uses
   one — our single case ([tallyterm][]). Prevents: a screen rebuilt after a pick that did not
   carry through its detail, a choice among options the person did not mean, and wrong numbers on
   a page the person decides from. Applied blindly: every small step sent back for a look (steps
   that follow a stated pick need none), or a page that draws every member of a kind (a few per
   family). Session logs left unread where the project's rules forbid reading them — our single
   case ([tallyterm][]). Prevents: a review that breaks the rules of the project it measures.
   Applied blindly: the counts dropped instead of taken from another source (name the source
   used, marked "recorded").
   Lessons: BLD-2, BLD-3, BLD-4, BLD-5, BLD-6, BLD-7, BLD-12, BLD-14, BLD-26, ACC-14.
10. **Which counts may not rise, and does anything stop them rising?**
    Check: for each count of questions 1 to 6, whether a test the project reruns on every change
    fails when it rises above a committed baseline, and who may raise that baseline; whether that
    test fails, or prints how many, when it reads fewer of the pages or views the jobs reach than
    it should; the job walk of question 1 is kept as such a test (static, from the tests).
    Evidence: [studio-go][]'s job walk is a test that fails when a job cannot finish or a count
    goes above its committed baseline, taken after the first round; through the redesign's build
    no line rose but one, where the job gained a step its mock planned. Later there a new frame
    left every column view out of the rule tests, whose counts held or fell that night, until a package fixed it,
    while they read none of those views; once an unread page failed the test, its first full reading found 205
    problems. Fixes that lower a total
    can raise single rules ([Concordia repair][], [UCI code study][]). Gating every count, not
    only jobs, is ours.
    Ask: who may raise a baseline here, and does anything outside the agent's reach review it?
    Trade-offs: a gate makes needed growth (a new job's control) wait for a review; without one,
    counts drift unseen.
    Provenance: no count past its baseline — our single case ([studio-go][]: held through one
    build); gating every count is our guess. Prevents: a fix that lowers one count while another rises
    unseen. Applied blindly: a control, job or check removed or hidden to make the number hold; a
    rise a change needs is listed with the job it serves, for the owner to accept. A test that
    fails on pages it should read and cannot — our single case ([studio-go][]). Prevents: a count
    that falls because fewer pages were read. Applied blindly: a test made to fail on pages no
    job reaches; it covers the pages and views the jobs of question 1 reach.
    Lessons: JOB-2, JOB-5, ACC-3, ACC-4, BLD-24.
11. **Before a redesign deletes, replaces or rebuilds a page, what would the user lose?**
    Check: per job, each thing the old pages show or let the user do, inside a page as well as by
    route, marked kept, moved (to where) or removed in the new design, a replacement that shows or
    does less counting as removed for what it drops; and the removed lines not yet put to the
    owner, counted before the old page is deleted, replaced or rebuilt in place (the same page
    with its contents redrawn); static, from the old pages' code and the new design.
    Evidence: at [studio-go][] a table drawn from the code gave every old route a home, yet
    deleting the old pages removed functions that lived inside them (the deleting package listed
    them and a later one restored most), and a run's live squares, given a card that shows less,
    went with a note of a known limit until the owner missed them in the first use. At
    [tallyterm][] no page was deleted: Settings was rebuilt in place, which the question's old
    wording did not reach, and the rebuild dropped parts that the inventory, made ahead anyway,
    had named.
    Ask: which old pages does the redesign replace or rebuild, and who answers for each removed
    line?
    Trade-offs: the list costs a reading of the old pages and their code; a design drawn free of
    them did not thereby reject what it omits. Not needed when no page is deleted, replaced or
    rebuilt.
    Provenance: a removed line goes to the owner before the deletion — our single case
    ([studio-go][]). Prevents: a function lost with a page nobody meant to drop. Applied blindly:
    every small difference sent to the owner, or a deletion held for a line the owner already
    dropped in the design; ask only about removed lines, and cite the owner's earlier choice where
    one covers a line. A rebuild in place as a trigger — our single case ([tallyterm][]). Prevents:
    controls lost in a page that keeps its name. Applied blindly: a page's change called a restyle
    to skip the list; whether a control is lost is what the list finds, so any redraw of a page's
    contents takes it (for a restyle that keeps every control, it is short).
    Lessons: JOB-6, JOB-10.

## How to run this checklist

1. Run it in a fresh session on the project, changing nothing there, from the README's step 1
   prompt: `llms.txt` ("Review a project") makes it a first review when the project has no
   `docs/interface-review.md` and a revisit when it has one. The cases are few and most are single
   studies: read a case's "What went wrong" before relying on it. Measure from the repository, the
   agent files its sessions load (user-level ones included) and the session logs for the project
   (question 9's note). A long-lived session may send the measuring to fresh subagents; save each
   one's findings to a file as they arrive, before any choice or compaction.
2. Measure first: answer each Check with a number, a file or a command's output, never from
   memory or from how the interface looks to you. A count the project already records (a
   committed baseline, a dated report) may be cited with its file, commit and date, marked
   "recorded", with the command that measures it again under "Not run".
3. A check you may not run (no running page, no browser allowed, no tool run): write the exact
   command, mark it "not run" with the reason, take the static route if there is one, and never
   guess its result. Where rules allow a browser only inside tests, propose the Check as a test.
4. A fact only the owner knows (the jobs that matter, who reviews, which themes ship): write the
   question, mark it "ask the owner" and state a default; unanswered, assume it, note it in the
   record, go on.
5. Mark each question "gap", "partial gap", "no gap" or "not applicable", with the measurement.
   Give every count a baseline (date, commit, exact command, tool versions, values by job, page or
   rule).
6. Base proposals on the Evidence lines and, if you can, the cited lessons (their "Against" lines
   and "Checked against people" tags) and the case sections they link, above all "Practices to
   copy", weighing each question's Trade-offs. No proposal says which look is better; a question
   of look goes to the owner. A value below a standard's target is a measured gap, not a question
   of look: propose values that pass, and the owner picks among them. Order proposals by what the
   rest depends on: baselines first (questions 1 and 10), then a judge or simulated user checked
   against people before its ratings are used, then the rest.
7. Report as below, then stop until the owner picks. Proposals are options for the owner; the
   one-word recommendation is your suggestion, given by the cost seen: what the change prevents
   here (a cost the project's history or records show, or a failure of a WCAG criterion or a job,
   counted or read from the code)
   and what it costs the owner each week; with no cost seen, later or skip, naming the event that
   would make it a do
   ([how](docs/applying-lessons.md#how-to-run-it), step 5). A suspected failure of a named WCAG criterion is a do
   with its doubt beside it. A job found unable to finish is a numbered proposal. One change per proposal (or parts 3a, 3b).
   Where the owner earlier said "not now" to the same change outside the record (a decisions
   log), name that choice and its date beside the recommendation; the recommendation still follows
   the cost seen, and the owner decides.
8. Apply only what the owner chose, as [Apply](docs/applying-lessons.md#apply-step-2) says: first
   drop any "do" you would not defend if the owner pushed back (never for a check you expect to
   fail), then the record, one proposal at a time on a branch, and a stop at the first failing
   check. After the build, the person's first use is the next measurement
   ([what to watch for](docs/applying-lessons.md#after-the-build-the-first-use)).
9. Revisit as [applying the lessons](docs/applying-lessons.md#revisit) says, reading
   [corrections.md](corrections.md) first: re-measure only what may have changed, and offer each
   applied rule nobody followed two ways, retire it or apply it again. Share a
   [field report](docs/field-reports.md) once an item has met its problem (optional).

## Report format

Report, record and baseline files follow
[the checklist report](docs/applying-lessons.md#the-checklist-report): each answer with its
measurement, a baseline file per count in `docs/interface-baselines/` (written before anything
changes), a "Path" line and the interface's lines first, then one table of the eleven marks and
one line per proposal,
numbered proposals with a link, a trade-off, a one-word suggestion
(do, later or skip) with what it prevents and what it costs the owner, "Check now" and "Event that
proves it", and the record in
`docs/interface-review.md` once the owner picks, where every open or waiting item has an owner and
a due date. In a read-only run, write no file: the report's Baselines section stands in for them.

[Agentic audit]: cases/2026-09-08-mishra-agentic-a11y-audit.md
[Anthropic harness]: cases/2026-03-24-anthropic-harness-design.md
[ArtifactsBench]: cases/2025-07-07-tencent-artifactsbench.md
[Concordia repair]: cases/2026-05-26-concordia-llm-accessibility-repair.md
[Design Theater]: cases/2026-07-24-northeastern-design-theater.md
[GitHub a11y agent]: cases/2026-05-15-github-accessibility-agent.md
[ScreenAudit]: cases/2025-04-02-uw-screenaudit.md
[SeoulTech design system]: cases/2026-04-13-seoultech-design-system-compliance.md
[TaskAudit]: cases/2025-10-14-uw-taskaudit.md
[TUINaut]: cases/2026-10-04-hit-tui-interaction-cost.md
[UW heuristic review]: cases/2025-07-03-uw-synthetic-heuristic-evaluation.md
[Brazil heuristic review]: cases/2025-06-19-unespar-gpt4o-heuristic-evaluation.md
[UCI code study]: cases/2025-03-20-uci-human-or-llm-accessible-code.md
[UW walkthrough]: cases/2025-12-03-uw-synthetic-cognitive-walkthrough.md
[studio-go]: cases/2026-11-14-studio-go-interface-redesign.md
[tallyterm]: cases/2026-11-21-tallyterm-interface-redesign.md

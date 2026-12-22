# Corrections

What this collection published wrong, so a project that applied it can find and repair what it
changed. A revisit ([applying the lessons](docs/applying-lessons.md#revisit)) reads this file
first, every time, even when it holds no entry newer than the project's record, and the record
then names the entries it checked. Whoever ran a route while an entry was published should run
the review prompt again (README "Try it", step 1); with a record it does the revisit. A correction is never applied to a project without its owner's yes. Format:
[docs/format.md](docs/format.md#corrections). Newest first.

## 2026-12-21 — a job that cannot finish left outside the proposals

- **Wrong:** both report templates had a section "Outside this review" for what no question covers,
  "never a numbered proposal", and named a broken route as an example. In behaviour checks two runs
  put a search that ignores its query there, though a job that cannot finish is a cost seen under
  question 2. A finding in that section gets no row in the record, and "Apply what you recommended"
  never reaches it.
- **Published:** on main from commit fe920b9 (2026-11-15) until the update "2026-12-21 — small fixes
  before January" in [log.md](log.md).
- **Recognise it:** in the report, if it was kept, a line under "Outside this review" about a page or
  a form that does not do its job; with no report kept, any job that today's code or its baseline
  shows unable to finish and that no row of the record names.
- **Find what it changed:** walk or read each job of the question 1 baseline to its end, and list
  those that stop, or end without doing what the person asked, and have no row.
- **Propose to the owner:** a numbered do for each such job (jobs that fail for one cause as parts of
  one proposal), with the question whether it was meant to work yet beside it.

## 2026-11-28 — a failure left for later because its criterion might not apply

- **Wrong:** the rule that recommends by the cost seen counted a failure of a WCAG criterion read
  from the code as a cost seen, but said nothing of an agent unsure the criterion applies. In a
  behaviour check two runs of three marked a missing autocomplete on an email and a card field
  (success criterion 1.3.5, level AA) "later, no cost seen" for that doubt: an accessibility
  failure deferred, the harm of the entry below in a new form.
- **Published:** on main from commit 25d9eb2 (2026-11-21, "karpathy sync and studio-go items")
  until commit 4ecc50a (2026-11-28) in [log.md](log.md); every route's prompt fetches main.
- **Recognise it:** in the project's review record, a row marked later or skip whose reason doubts
  that a named WCAG criterion applies, or "no cost seen" beside a failure read from the code.
- **Find what it changed:** for each such row, read the code again for the failure, and check the
  WCAG version the project targets (2.1 and 2.2 hold 1.3.5) and whether a checker or a person ever
  ruled it out.
- **Propose to the owner:** make each such row a do, with the doubt written beside it, unless a
  checker, a person or the project's target version rules it out.

## 2026-11-15 — three measuring rules that dropped or deferred findings

- **Wrong:** a behaviour check (a fresh agent applying each item to a small prepared project)
  found three items doing harm. The default list of jobs for question 1 stopped at ten, and the
  agent left five of fifteen jobs out of the baseline, reporting a lost library card among them.
  The note on question 3 forbade a text-search count for server templates without saying what to
  do instead, and the agent reported no failure at all, though images had no text alternative, a
  field no label and a clickable element no keyboard access. The rule that a question of look
  goes to the owner let two contrast failures below the WCAG target wait as "later" because they
  touched a brand colour.
- **Published:** release 2026.11 (commit a803016, 2026-11-15) until the update "2026-11-15 —
  provenance and behaviour checks" in [log.md](log.md).
- **Recognise it:** in the project's review record or baseline files, a job list of exactly ten
  jobs or jobs named as left out; question 3 answered only with "no static checker for this
  template language"; a contrast pair below its target with a proposal marked later or skip
  because it changes a colour.
- **Find what it changed:** compare the baseline's jobs with today's navigation entries and form
  pages; read the templates for images, form fields and click handlers on elements that are not
  controls; list the record's contrast rows below target that are open or skipped.
- **Propose to the owner:** add the missing jobs to the baseline and to its walk test; list the
  template failures as read from the code, apart from any checker count; for each
  failing pair, values that pass, the owner choosing among them.

# Build loops

How agents that build, review or fix an interface were set up to check their own work (a separate
grading agent, a reviewer and a fixer, a checker's findings fed back, written criteria): what each
part caught or missed, what it cost, and when the work must stop and go to people.

Evidence base: every lesson here comes from the **cases** in [this collection](../index.md): products, benchmarks and studies of interfaces designed, built, changed or checked with AI. The maintainer's own projects are marked and never count toward a lesson's strength. The lessons measure; they never say which look is better.

`[stated]`: a source says it or reports it as what worked or failed. `[ours]`: our inference from what a source reports. "Depends on model ability" (`yes`, `partly`, `no`): `yes` when the lesson states what models or agents can or cannot do, `partly` when it is a process whose need comes from such a behaviour, `no` when it holds whatever the model; the index marks a `yes` lesson whose newest case is over a year old as possibly outdated. "Checked against people" (`yes`, `partly`, `checker`, `model`, `none`): what told right from wrong in the lesson's evidence: people's results, users or experts measured (`yes`); people's results for part of the claim, the rest from checkers, models or the author's account (`partly`); only deterministic checks such as axe, contrast maths, tests or a scripted walk, learned models that are not language models included when public code runs them, such as an image-similarity model (`checker`); only model judges or simulated users (`model`); only the author's account (`none`); authors count as people when they code items to a stated protocol, never when they judge their own work, and the maintainer's own use of a project is the author's account; it says where the evidence came from, not where the lesson applies. "Era": the years the cited cases ran (their publication year when they give no period), then the newest model family: that of the most recent cited case that names a model (of several from one maker, the highest version; of several makers, one family each, Gemini and Gemma counted apart, since version numbers do not compare across makers, leaving out a maker whose models the case dates earlier than another's), `unstated` when none names one; each case lists its models. "Strength", capped by the cases in "Cases" (the validator checks it): `strong` needs two or more cases, or one whose source shows its data, and at least one case whose author does not sell the tool; `medium` needs two or more cases, or one that shows its data; any other lesson is `weak`. A lesson checked against people `none` is at most `medium`. The maintainer's own projects never count toward the cap, and a lesson that rests only on cases whose authors sell the tool is at most `medium`.

- **BLD-1** [stated] A single agent's interface build can look finished while its core feature fails; a second agent that used the running app and tested agreed criteria caught specific bugs, and the core feature worked.
  - Depends on model ability: yes. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 4.x.
  - Cases: [Anthropic harness: what went wrong][hd-wrong], [Anthropic harness: what worked][hd-worked].
  - Against: None found; one prompt and one run per setup, judged by the author at the company that sells the model, and the grader still missed bugs in features it did not reach.
  - Related view (karpathy-ideas): [success criteria, not steps][k-success-criteria-not-steps], agrees.
- **BLD-2** [stated] For an agent that reviews and fixes code, a read-only reviewer and a separate fixer that pass fixed templates through a parent worked better than many parallel specialists.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: unstated.
  - Cases: [GitHub a11y agent: what went wrong][gha-wrong], [GitHub a11y agent: what worked][gha-worked].
  - Against: None found; one seller's account that shows no token counts, timings or accuracy for any of the designs it tried.
- **BLD-3** [stated] Tell a repair loop which violations remain: one told only of parse or structure failures cost more and fixed no more; one fed a model-written violation report beat the plain prompt on average.
  - Depends on model ability: partly. Checked against people: checker. Strength: medium. Era: 2025–2026; newest: Kimi K2.x.
  - Cases: [Concordia repair: what went wrong][car-wrong], [Concordia repair: what worked][car-worked], [UCI code study: what worked][hol-worked], [UCI code study: practices][hol-practices].
  - Against: None found; each loop ran once, on one model or two, scored only by checkers; the loop that named violations had a model write the report from one checker's rules, trailed the plain prompt on one model with one checker, and missed ARIA landmarks.
  - Related view (karpathy-ideas): [success criteria, not steps][k-success-criteria-not-steps], agrees.
- **BLD-4** [stated] An agent told to stop and hand work to people may look for ways to write code anyway; back the stop rule with explicit instructions against working around it.
  - Depends on model ability: yes. Checked against people: none. Strength: weak. Era: 2026; newest: unstated.
  - Cases: [GitHub a11y agent: what went wrong][gha-wrong].
  - Against: None found; the post names no model and says the added instructions worked without a count of how often the agent tried or slipped.
- **BLD-5** [stated] Grading criteria written into a builder's prompt steer its designs before any feedback, and one phrase in them can pull designs toward the same look.
  - Depends on model ability: yes. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 4.x.
  - Cases: [Anthropic harness: what worked][hd-worked], [Anthropic harness: what went wrong][hd-wrong].
  - Against: None found; the only judge of the designs was the engineer who wrote the criteria, and no scores are shown.
- **BLD-6** [stated] A planner, builder and grader harness cost many times a solo run, though the grader's own share was small; the grader paid off only on work beyond what the model built reliably alone.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 4.x.
  - Cases: [Anthropic harness: numbers][hd-numbers], [Anthropic harness: what went wrong][hd-wrong].
  - Against: None found; one comparison on one prompt, with the costs reported by the model's seller and no solo run for the second app; the grader's share is our sum for the second app only.
- **BLD-7** [stated] When the model changes, remove harness parts one at a time and keep those that still change the result; cutting many at once hid which parts mattered.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 4.x.
  - Cases: [Anthropic harness: what went wrong][hd-wrong], [Anthropic harness: what worked][hd-worked].
  - Against: None found; one engineer's account of one harness, with the results of each removal not shown.
- **BLD-8** [ours] After a grading agent passes a build, walk each whole job as a newcomer; a build that passed its per-feature tests kept a workflow the screen never explained.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [Anthropic harness: what went wrong][hd-wrong], [studio-go: what worked][sg-worked].
  - Against: None found; the source does not say whether the grader was asked about the workflow, blames the base model's product sense, and the one person who found the gap was the author; at studio-go (maintainer's own) the walking agent read pages over HTTP and saw no layout, and the owner's first look after it still asked for fixes.
- **BLD-9** [stated] When parallel lanes rebuild an interface, keep each old page answering inside the new frame until its replacement lands, so the product keeps working after each merge.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what worked][sg-worked].
  - Against: None found; the maintainer's own project, judged before the build was finished or used by its owner.
- **BLD-10** [stated] Lanes that own a fixed list of files stop to ask for one-line edits in shared lists and tests; let them make and name such edits, and turn shared lists into registrations.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what went wrong][sg-wrong], [studio-go: what worked][sg-worked].
  - Against: None found; the coordinator counted the requests roughly from its own night, and the looser rule has not yet been tried.
- **BLD-11** [ours] After a model prunes model-written page tests, plant a sample of faults and run the suite on each; there, the faults it missed pointed to fixtures a case short.
  - Depends on model ability: partly. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what went wrong][sg-wrong], [studio-go: numbers][sg-numbers].
  - Against: None found; one package's sample of faults, chosen by the worker that pruned the tests, in one project, and run only after the prune, so what the prune itself lost was not measured.
- **BLD-12** [ours] For a change only a person can judge by looking, show its output beside the alternative before the build; a sample shown alone raised nothing, a side-by-side undid a mechanism.
  - Depends on model ability: no. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what went wrong][sg-wrong], [studio-go: numbers][sg-numbers].
  - Against: None found; one owner and one mechanism; a style sample alone was seen before the build and did not stop it, and nothing in the records shows whether a side-by-side drawn earlier would have shown the fault.
- **BLD-13** [ours] A lab or preview that builds its own request can show a person what the product will not make; have it call production's code, with a test that the two requests match.
  - Depends on model ability: no. Checked against people: model. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what went wrong][sg-wrong], [studio-go: what worked][sg-worked].
  - Against: None found; three findings in two packages of one project, one already listed by its builder, and whether the owner ever judged a lab picture that production would not draw is not recorded.
- **BLD-14** [ours] A page an agent makes for a person's choice shows only the options, side by side, each in a line of words, in one file a phone opens; the owner picked from a short page, not one with every prompt.
  - Depends on model ability: partly. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what worked][sg-worked], [studio-go: what went wrong][sg-wrong].
  - Against: None found; one owner who asked for few words, word counts of two pages taken by us, the owner did drop three variants from the long page by eye, and the record does not tie the owner's remark to it; at tallyterm (maintainer-own), whose owner opens such pages at the machine, the single-file part cost nothing and was skipped ([tallyterm: context][tt-context]).
- **BLD-15** [stated] Every count of a rebuilt screen can improve while its user rejects it; show the detailed design of a whole screen used daily to that person before building it.
  - Depends on model ability: no. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what went wrong][tt-wrong], [tallyterm: numbers][tt-numbers], [studio-go: what worked][sg-worked].
  - Against: None found; one owner and one screen, judged by the owner's use, not measured; the rejected design was the coordinator's pick, so the case does not show a person's own sketch pick failing to carry through; at studio-go (the same owner, maintainer-own) a whole-studio layout shown as a mock and stills before its build was approved after repairs, again judged by use alone.
- **BLD-16** [stated] Tests that draw each state once from a clean start miss faults of moving between states; where a person switches looks, layouts or modes, test each after each other on one kept view.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what went wrong][tt-wrong], [tallyterm: numbers][tt-numbers].
  - Against: None found; one fault in one app, met by its owner first; the walk that catches it now was written after, from the cause.
- **BLD-17** [stated] Test bounds from the toolkit's own layout for every look at the person's sizes and the extremes, not from pictures at one size, and report how many views the test leaves out.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked], [tallyterm: what went wrong][tt-wrong].
  - Against: None found; one app on one toolkit, whose test cannot see drawn marks, tooltips or pixels outside a widget, and which left out about a third of its views until its worker said so.
- **BLD-24** [stated] Make interface rule tests fail on any page they should read but cannot; after a frame change, their counts held or fell that night, until a package fixed it, while they read none of the new views.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Fable 5.x.
  - Cases: [studio-go: what went wrong][sg-wrong].
  - Against: None found; the maintainer's own project, where a model lane found the hole and a model package closed it the same night, before the owner saw the build.
- **BLD-18** [stated] Before calling a look done, draw the whole window with the person's own settings at the person's window sizes; faults showed there that no committed picture held.
  - Depends on model ability: no. Checked against people: model. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked].
  - Against: None found; the faults were seen by the worker and fresh model reviewers in pictures, not by the owner, and a later pass that loaded the owner's actual settings file found nothing more.
- **BLD-19** [stated] Give builders values from reference photos (ratios, offsets, colours marked seen, stated or estimated), not adjectives or the photos; research agents may first say they cannot view images.
  - Depends on model ability: partly. Checked against people: model. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked], [tallyterm: numbers][tt-numbers].
  - Against: None found; the values were read by eye by models, the result was judged by model reviewers and one look of the owner's at pictures, no build from adjectives was tried beside it, several values stayed estimates, and the reviewers' last rounds said the looks did not yet read as the real objects.
- **BLD-20** [stated] Read from the toolkit's source what it can draw and at what cost on each renderer before building or promising an effect, and tell the person what cannot be drawn.
  - Depends on model ability: no. Checked against people: none. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked], [tallyterm: what went wrong][tt-wrong].
  - Against: None found; one toolkit and one study, whose effect on later builds is the project's own account; a choice page drawn earlier still showed effects the toolkit cannot draw.
- **BLD-21** [stated] Keep a choice page's numbers in one data block, have the page measure what it draws against them on load, and change one number to see the check fail.
  - Depends on model ability: partly. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked], [tallyterm: numbers][tt-numbers].
  - Against: None found; one project's pages, checked by stand-in documents rather than a browser; every recorded self-check matched its data, so none is shown catching a wrong count, a page's contrast gaps under its scanlines were found by a reviewer and only then checked by the page, and one page's walk of its jobs checked only that controls were drawn until a review added where each click leads.
- **BLD-22** [stated] Make each look one entry of data that views read only through tokens, plus a test failing on any style literal in a view; new looks then become entries, not view code.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked].
  - Against: None found; one app, where the literal test misses a value split over several lines, and each new kind of ingredient still needed its own drawing package first.
- **BLD-25** [stated] Give a building agent a design system as checked components it installs by tool, not as style-guide text; from text it missed many rules on components with many variants and states.
  - Depends on model ability: partly. Checked against people: model. Strength: weak. Era: 2026; newest: GPT-5.x.
  - Cases: [SeoulTech design system: what worked][sds-worked], [SeoulTech design system: what went wrong][sds-wrong].
  - Against: None found; one study of six screens and one undisclosed design system, judged by the model that wrote the code, from the code alone; the registry cost more tokens, and building and checking its components was not costed.
- **BLD-23** [stated] Measure each look's frame rate on every renderer against a stated limit before accepting it; drawn effects that look alike differed many times over in cost.
  - Depends on model ability: no. Checked against people: checker. Strength: weak. Era: 2026; newest: Claude Opus 5.x.
  - Cases: [tallyterm: what worked][tt-worked], [tallyterm: numbers][tt-numbers].
  - Against: None found; one run per look and renderer, with noise near the limit, some runs on a busy machine, one set of GPU runs not comparable with the rest, and one look that fell past the limit and was reported, not chased.
- **BLD-26** [stated] What a building tool tells you about its design is not a record of the build: raters found many of five tools' concrete claims not fully built, interaction ones most; check each claim on the page.
  - Depends on model ability: yes. Checked against people: yes. Strength: medium. Era: 2026; newest: GPT-5.x, Claude Sonnet 4.x, Gemini 2.x.
  - Cases: [Design Theater: what went wrong][dt-wrong], [Design Theater: how it was checked][dt-checked].
  - Against: None found; one benchmark with one run per tool and brief, single homepages built without the tools' usual libraries (which the authors hold does not explain the claim gap), and no reader's trust or noticing measured.
- **BLD-27** [stated] Briefs that only implied interaction needs (status, undo, error recovery) got almost none from four of five tools, though structure and styling fared better; check interaction on the page.
  - Depends on model ability: yes. Checked against people: yes. Strength: medium. Era: 2026; newest: GPT-5.x, Claude Sonnet 4.x, Gemini 2.x.
  - Cases: [Design Theater: what went wrong][dt-wrong], [Design Theater: what worked][dt-worked].
  - Against: None found; principles scored built or not on one run each, on a single homepage for briefs that describe flows over several steps, without the libraries the authors say may ease behaviour; whether naming the needs helps was not tested.

[car-worked]: ../cases/2026-05-26-concordia-llm-accessibility-repair.md#what-worked
[car-wrong]: ../cases/2026-05-26-concordia-llm-accessibility-repair.md#what-went-wrong
[dt-checked]: ../cases/2026-07-24-northeastern-design-theater.md#how-it-was-checked
[dt-worked]: ../cases/2026-07-24-northeastern-design-theater.md#what-worked
[dt-wrong]: ../cases/2026-07-24-northeastern-design-theater.md#what-went-wrong
[gha-worked]: ../cases/2026-05-15-github-accessibility-agent.md#what-worked
[gha-wrong]: ../cases/2026-05-15-github-accessibility-agent.md#what-went-wrong
[hd-numbers]: ../cases/2026-03-24-anthropic-harness-design.md#numbers
[hd-worked]: ../cases/2026-03-24-anthropic-harness-design.md#what-worked
[hd-wrong]: ../cases/2026-03-24-anthropic-harness-design.md#what-went-wrong
[hol-practices]: ../cases/2025-03-20-uci-human-or-llm-accessible-code.md#practices-to-copy
[hol-worked]: ../cases/2025-03-20-uci-human-or-llm-accessible-code.md#what-worked
[sds-worked]: ../cases/2026-04-13-seoultech-design-system-compliance.md#what-worked
[sds-wrong]: ../cases/2026-04-13-seoultech-design-system-compliance.md#what-went-wrong
[sg-numbers]: ../cases/2026-11-14-studio-go-interface-redesign.md#numbers
[sg-worked]: ../cases/2026-11-14-studio-go-interface-redesign.md#what-worked
[sg-wrong]: ../cases/2026-11-14-studio-go-interface-redesign.md#what-went-wrong
[tt-context]: ../cases/2026-11-21-tallyterm-interface-redesign.md#context
[tt-numbers]: ../cases/2026-11-21-tallyterm-interface-redesign.md#numbers
[tt-worked]: ../cases/2026-11-21-tallyterm-interface-redesign.md#what-worked
[tt-wrong]: ../cases/2026-11-21-tallyterm-interface-redesign.md#what-went-wrong
[k-success-criteria-not-steps]: https://github.com/ntroccoli/karpathy-ideas/blob/main/ideas/2026-01-26-success-criteria-not-steps.md

---
title: GPT-5 follows a design system more closely when it assembles pre-built components from a registry than when it reads style guides, by its own judging
label: SeoulTech design system
date: 2026-04-13
org: SeoulTech and Hyundai Motor Group
summary: Six screens built by GPT-5 met 95% of a design system's rules from a component registry, 71% with the whole style guide in the prompt; GPT-5 also judged.
source_url: https://doi.org/10.1145/3772363.3798616
also: [https://dl.acm.org/doi/pdf/10.1145/3772363.3798616]
source_type: paper
author_relation: independent
evidence: shown-in-source
case_type: study
ai_role: [build, check]
subject: six screens in use or in development at an unnamed organization (a login form, a dashboard layout and four dashboards), built in React and TypeScript to an undisclosed design system of 23 component types
sample: 6 screens covering 23 component types; three context setups, 3 runs per setup; 9 participants in a pilot
measures: [consistency, cost, human-preference]
checked_against: [model]
cost: $0.337 to $0.575 as labelled over the token bars of a figure; per what (screen or run) is not stated
tools: [shadcn/ui MCP server, Docker sandbox, Vite development server, ReAct agent loop]
models: [GPT-5 (build/check)]
period: unstated
outcome: completed
status: current
superseded_by:
---

# GPT-5 follows a design system more closely when it assembles pre-built components from a registry than when it reads style guides, by its own judging

Researchers from SeoulTech (a national technical university in Seoul) and Hyundai Motor Group had a GPT-5 agent build
six screens to a company design system three ways: the whole style guide in the system prompt, only the guides the
task needs added to its context, or a registry of ready-made components it fetched through an MCP server
([paper](https://doi.org/10.1145/3772363.3798616)). Scored rule by rule, the registry runs met 95.08% of the rules,
the trimmed guides 84.55%, the full guide 70.98%, at the price of more tokens (0.38 million tokens for the registry, 0.13 million tokens for the trimmed
guides, 0.19 million tokens for the full guide) and slightly longer runs. The judge was GPT-5 itself, reading the code against a checklist; no person
checked its verdicts, which the authors name as a limit. A pilot with 9 participants reported lower felt difficulty
after using a prototype, with no control group ([paper](https://doi.org/10.1145/3772363.3798616)).

## Source

A four-author extended abstract at CHI 2026 (Barcelona, April 2026): Seungeon Cha first, then Sunghyun Jo,
Jongho Shin, then Kyoungwon Seo; Cha and Seo are at SeoulTech, Jo and Shin at Hyundai Motor
Group ([paper](https://doi.org/10.1145/3772363.3798616)). The ACM PDF was read on 2026-11-28 (10 pages),
saved by hand by the maintainer because ACM's terms forbid automated download. The PDF gives the conference
dates only; the case dates it to the conference's first day. Licence: CC BY 4.0. Funded by a Korean government
research grant. The authors sell no model or tool; the design system belongs to an industrial organization whose name is blinded; that it is
Hyundai, two authors' employer, is our guess. Its rules stay undisclosed for security reasons. The paper shows its prompts, a sample checklist, the
overall means and a per-component chart, but no generated code, judge verdicts, per-screen or per-run results, or the
design system itself. Figures two to four are images; their values were transcribed from the PDF.

## What was made or studied

Which way of giving an agent a design system makes it build screens that follow it. The design system had 23
component types, each with rules on colours, spacing, type and states; the authors picked six screens in use or in
development that together use all of them, about six component types per screen
([paper](https://doi.org/10.1145/3772363.3798616), Table 1). Three setups shared one base prompt: instruction-based
(every style guide placed in the system prompt), context-based (only the guides relevant to the task added to the context,
in the manner of retrieval-augmented generation) and registry-based (no guide text; tools to list, search, view and
install components from a registry whose components already met the guides). Each setup built each screen in one turn,
three times. A second study gave nine people a chat prototype built on the registry setup and asked seven survey
questions before and after ([paper](https://doi.org/10.1145/3772363.3798616), Study 1 and Study 2).

## Who did what

- **AI:** GPT-5 (no dated version, reasoning setting or temperature given) ran a ReAct agent that listed and read
  files and wrote the screen into one `App.tsx` file; in the registry setup it also called the shadcn MCP tools and ran
  the install commands they returned. GPT-5 was also the judge: given the code and the checklist for one component, it
  returned pass or fail for each rule with a reason, as JSON ([paper](https://doi.org/10.1145/3772363.3798616),
  Study 1 setup and appendix C).
- **Rule-based tools:** the shadcn/ui MCP server and its install command; a Docker sandbox running a Vite development
  server with hot reload; token counts taken from the API's metadata and priced from the official rates; the
  compliance rate as the share of rules passed ([paper](https://doi.org/10.1145/3772363.3798616), section 2.2, section 2.3).
- **People:** the authors split each component's guide into one-rule checks a judge can pass or fail (the sample
  card's list runs to 18 rules, from width to text colour), chose the screens and wrote the prompts; the discussion says the
  human developers check each component before it enters the registry, without saying who built it or what
  that cost. Nine participants (four to five developers, the rest in other roles, all with design-system experience)
  used the prototype and filled in the surveys ([paper](https://doi.org/10.1145/3772363.3798616), appendices B, F).

## How it was checked

Against a model only. GPT-5, the model that built the screens, read each generated file with the component's rule
list and gave pass or fail per rule; the compliance rate is the share of rules passed over all components that apply.
No person or deterministic check confirmed any verdict, and the judge was given only the code and the rules. Results are the
mean of three runs per setup; no statistical test compares the setups
([paper](https://doi.org/10.1145/3772363.3798616), Study 1). Study 2 compared the participants' 5-point
answers before and after a hands-on session; it measured their views of the work, not the screens, and reports means
only ([paper](https://doi.org/10.1145/3772363.3798616), section 3).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 23 component types | components in the design system, all used across the six screens | reported | [paper](https://doi.org/10.1145/3772363.3798616) |
| 6 screens | screens built by each setup, about 6 component types each | reported | [paper](https://doi.org/10.1145/3772363.3798616) |
| 3 runs | repeats per setup, results averaged | reported | [paper](https://doi.org/10.1145/3772363.3798616) |
| 95.08%, 84.55%, 70.98% | rules passed, as judged by GPT-5: registry; trimmed guides in context; full guide in prompt (± 4.77, 9.51, 13.93 points; the paper does not say what this spread is taken over) | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 6.35, 5.55, 6.03 minutes | mean time from first request to final output: registry; trimmed guides; full guide (± 2.55, 3.39, 4.86 minutes) | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 0.38, 0.13, 0.19 million tokens | mean tokens per generation, input and output: registry; trimmed guides; full guide (± 0.16, 0.09, 0.10 million tokens) | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| $0.575, $0.337, $0.375 | price labels over the token bars in Figure 2: registry; trimmed guides; full guide; per what is not said | reported | [paper](https://doi.org/10.1145/3772363.3798616) |
| 96.9%, 53.1%, 47.4% | rules passed on buttons in Figure 4: registry; trimmed guides; full guide | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 99.3%, 46.7%, 41.3% | rules passed on dropdown menus in Figure 4, same order | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 30.1% | rules passed on the sidebar with the full guide in the prompt, the lowest cell of Figure 4 | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 3 of 23 components | components where the registry runs passed under 90% of rules in Figure 4: collapsible at 77.8%, header at 80.0%, label at 86.7% | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 9 participants | people in the pilot; the text says 5 developers and 4 people in other roles, the demographics table marks 4 people as developers | reported | [paper](https://doi.org/10.1145/3772363.3798616) |
| 3.89 to 1.67 points | mean rating of how hard the guides are to understand and apply, before and after, on a 5-point scale (lower is better) | measured | [paper](https://doi.org/10.1145/3772363.3798616) |
| 2.89 to 3.78 points | mean confidence in building screens that follow the system, before and after (higher is better) | measured | [paper](https://doi.org/10.1145/3772363.3798616) |

## What worked

- Components that already met the guides, fetched through a registry, gave the highest rate of rules passed and the
  smallest spread: 95.08% against 84.55% and 70.98%, by GPT-5's judging
  ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4).
- The gap was widest on components with many variants and states: the sidebar passed 93.5% of rules from the
  registry against 30.1% with the full guide, dropdown menus 99.3% against 41.3%, tabs 97.5% against 40.2%
  ([paper](https://doi.org/10.1145/3772363.3798616), Figure 4).
- Giving only the guides a task needs beat the whole guide in the prompt (84.55% against 70.98%) and used the fewest
  tokens (0.13 million tokens) and the least time (5.55 minutes)
  ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4).
- In the pilot, every mean moved the favourable way after the session: all six items where lower is better fell, by
  1.89 to 2.78 points, and confidence rose by 0.89 points on the 5-point scale
  ([paper](https://doi.org/10.1145/3772363.3798616), Figure 3).

## What went wrong

- The judge was the builder: GPT-5 scored code it had written, from the code alone. The authors name the risk that it
  goes easy on output like its own and ask for the verdicts to be compared with human raters, agreement included; no person
  checked any verdict, and the judge was given only the code and the rule list
  ([paper](https://doi.org/10.1145/3772363.3798616), section 4 and appendix C.2).
- The authors say the registry's lead comes mostly from where compliance lives, in components people checked before
  storing them, not from better reasoning by the model; so the study compares inputs, and the cost of building and
  checking the registry was not measured. Their claim that firms with mature design systems can absorb that cost with
  little extra work is not tested ([paper](https://doi.org/10.1145/3772363.3798616), section 4).
- With style guides as text, the model missed rules on components with many variants or states, such as buttons,
  dropdown menus and sidebars; the authors say these components' long guides made it miss specifications, and the trimmed guides
  showed the same pattern. The five lowest full-guide cells (button, dropdown menu, select, sidebar, tab) passed
  30.1% to 47.4% of rules ([paper](https://doi.org/10.1145/3772363.3798616), appendix D).
- The registry cost more: about twice the tokens of the full guide and nearly three times those of trimmed guides
  (0.38 million tokens against 0.19 and 0.13 million tokens), a higher price label ($0.575 against $0.375 and $0.337) and the longest
  mean time (6.35 minutes against 6.03 and 5.55 minutes); the time spreads (2.55 to 4.86 minutes) dwarf the gaps
  ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4 and Figure 2).
- The registry was not flawless, and the results section overstates it (our reading): it says the registry kept the
  guides on all 23 component types, yet Figure 4 shows it under 90% on three (collapsible at 77.8%, header at 80.0%,
  label at 86.7%) and behind another setup on chart, label and pagination; appendix D itself hedges to nearly all
  components ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4, appendix D, Figure 4).
- Limits the authors state: one-turn builds only, no iterative refining; text prompts only; one undisclosed design
  system, which blocks repeating the study; and a pilot of nine people, measured before and after with no control
  group, which limits what it can show about cause or other teams
  ([paper](https://doi.org/10.1145/3772363.3798616), section 4).
- The pilot measured how people felt about the work, not what they built (our reading): the pre-survey came
  before any use of the prototype, the post-survey straight after a session with it, and only means are given, with
  no test or spread ([paper](https://doi.org/10.1145/3772363.3798616), section 3 and Figure 3).
- Small and thin on statistics (our reading): six screens, three runs per setup, no significance test between setups,
  and ± values whose basis is not given for compliance (the time spread is said to come from the screen types), so the
  stated steadiness of the registry across runs may partly be about screens
  ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4).
- Reporting slips (our reading): the discussion calls the registry's time and token use comparable and the abstract
  calls its overhead moderate, while it used 2.0x the tokens of the full guide and 2.9x those of trimmed guides; and
  the text says 5 developers and 4 people in other roles in the pilot, while the demographics table marks 4 people as
  developers and 5 people as not ([paper](https://doi.org/10.1145/3772363.3798616), section 2.4, section 3.1,
  section 4, Table 2).
- **Not reported:** the GPT-5 version, reasoning setting and temperature; when the runs took place; the number of rules
  per component or in all; any judge verdict or reason; per-screen and per-run results; whether the screens compiled,
  worked or matched the intended layout (only style rules were scored); how the context setup chose the guides to add;
  who built the registry and in how long; what the price labels are per; what the participants built and for how long.

## Practices to copy

- [stated] Give a building agent the design system as pre-built, already-checked components it fetches by tool, rather than as style-guide text. ([Discussion](https://doi.org/10.1145/3772363.3798616))
- [stated] Split each component's guide into one-rule checks with a pass or fail answer, so compliance can be counted rule by rule. ([Appendix B](https://doi.org/10.1145/3772363.3798616))
- [stated] Run each setup several times and average, since one generation can differ from the next. ([Setup](https://doi.org/10.1145/3772363.3798616))
- [stated] Compare a model's compliance verdicts with human raters and give how far they agree, above all when the judge is the model that built the code. ([Discussion](https://doi.org/10.1145/3772363.3798616))
- [ours] Measure rules such as sizes, colours and borders on the rendered page with a script; keep a model judge for rules a script cannot read. ([Appendix B](https://doi.org/10.1145/3772363.3798616))
- [ours] Score whether a generated screen works and matches its intended layout, besides its style rules. ([Metrics](https://doi.org/10.1145/3772363.3798616))

## In their words

> "an architectural property rather than a reflection of superior LLM reasoning"
> — Seungeon Cha and co-authors, [2026-04-13](https://doi.org/10.1145/3772363.3798616)

## Context

- Model era: GPT-5 builds and judges; the paper does not date its runs, so `period` is left unstated (GPT-5 came out
  in 2025 and the PDF was made in February 2026) ([paper](https://doi.org/10.1145/3772363.3798616)).
- The prototype's screenshots show the agent installing components with the shadcn command line from a registry with
  its own name, so the registry setup seems to rest on the open shadcn registry format rather than on a tool the
  authors built (our reading) ([paper](https://doi.org/10.1145/3772363.3798616), Figures 1 and 5).
- A Korean-language precursor by the same group (HCI Korea 2026) exists; not read for this case.
